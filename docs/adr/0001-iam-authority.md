# ADR 0001: One IAM authority and community-scoped role grants

- **Status:** Accepted
- **Date:** 2026-12-12
- **Issue:** tsqr-domain#7 (part of #3)
- **Amended by:** [ADR 0003](0003-permission-catalogue-ownership.md) (location of the permission catalogue)

## Context

Identity and access management (IAM) in TownSquare has four role models. None of them is the authority.

- `autheo` stores a `RoleName` on `User`. This value goes into the token.
- `identity` stores a `Role` with `roles_permissions`, and assigns it through `user_roles`. These values never reach the token.
- The static `RolePermissions` map in `tsqr-common` decides the `permission[]` claims in practice. The `PermissionAuthorizationHandler` also grants by role name through this map (S-2). A permission removed in `identity` still passes.
- The tool-lib `MembershipType` in `MembershipRecord` is used by `MemberVerificationService.CanVerifyMember`.

Roles are global. A user with the role `LocationCoordinator` has `communities.manage` for every community. The communities service never reads the `community_id` claim. This is the root cause of V3-7.

A token has one `community_id` claim. `autheo` gets it from the Tool Library at token issue (D-2).

## Decision drivers

- One place must define a role and its permissions.
- A role must apply to one community, not to all communities.
- A change of a role must reach the token without a deploy.
- The JWT contract for downstream contexts must stay the same.
- The design must fit the code that exists today. The outbox has no consumer yet.

## Options considered

| Criterion | A. `identity` is the authority. `autheo` keeps a projection fed by integration events. | B. `identity` is the authority. `autheo` calls `identity` at token issue. |
|---|---|---|
| Failure mode | Login works when `identity` is down. The projection can be stale or wrong. | Login and refresh fail when `identity` is down. |
| Token latency | Local read. | One internal HTTP call for each login or refresh. |
| Time until a grant change shows | After the event arrives, then after the next token. | At the next token. |
| Stores to keep equal | Two (`identity` and the projection in `autheo`). | One (`identity`). |
| Effort | High. `autheo` needs an outbox consumer. No consumer exists. | Low. `autheo` already calls the Tool Library over internal HTTP. |
| Fit with today's code | Weak. | Strong. Same pattern as the call for `community_id`. |

## Decision

1. The `identity` context is the only authority for roles, role grants and permissions. No other context stores a role or maps a role to permissions.
2. We choose option B. `autheo` calls `GET /internal/users/{sub}/grants?communityId={id}` on `identity` with the `X-Internal-Api-Key` header.
3. If the call fails, `autheo` does not issue a token with a wider scope. It fails the login or refresh with HTTP 503 and keeps the old refresh token valid. `autheo` never falls back to the static map.
4. `identity` also owns suspension. `autheo` reads it in the same call and refuses to issue a token to a suspended user.
5. We revisit option A when the outbox has its first consumer (the Notifications context, DDD document §12 item 3) and when D-2 moves membership out of the Tool Library. One projection can then serve both grants and membership.

The pattern is Customer/Supplier between `autheo` (customer) and `identity` (supplier). The JWT stays the Published Language for all downstream contexts.

## Role grant definition

A role grant is the triple (user `sub`, community id, role).

- The community id is an integer (DDD document §10.1). A null community id means a **platform grant**. Only the role `Admin` can be a platform grant. Only a platform grant can carry a platform permission (a permission with the prefix `platform.`, for example `platform.communities.manage`). `identity` refuses to add a platform permission to a role that has a community-scoped grant.
- The triple is unique. A user can hold many grants, also in many communities.
- A role definition is global: a role name maps to a set of permission strings. A grant is scoped.
- Every signed-in user has the implicit baseline role `Regular` in the active community. No stored grant is needed for it. Stored grants exist for `Repairman`, `LocationCoordinator` and `Admin`.
- The role grant is a value object that belongs to the user access data in `identity`. `user_roles` gets a nullable `community_id` column and is the role-grant store.

## Token permissions and the active community

1. The token keeps one `community_id` claim. The contract does not change. D-2 deals with many communities per user later.
2. `autheo` resolves the active community as today (the Tool Library resolver, until D-2). A login or refresh request can send an optional `community_id`. `autheo` accepts it only if the user belongs to that community.
3. `autheo` binds the refresh token to the chosen community. A switch of community is a new token, not an edit of the old one.
4. `autheo` asks `identity` for the grants of (`sub`, active community) and for the platform grants.
5. The `permission[]` claims are the union of the permissions of the roles in these grants and the permissions of the baseline role `Regular`. A permission with the prefix `platform.` comes only from a platform grant, so a platform permission in the token proves a platform grant.
6. The `role` claim stays for display and for the contract. It holds the highest-ranked role of these grants. The order is `Admin`, `LocationCoordinator`, `Repairman`, `Regular`. No service authorises on it, and no service branches on the role name.
7. If the token has no `community_id`, only platform grants apply. Tenant endpoints return 403 (domain rule 2).

## Fate of the four role models

| Model | Fate |
|---|---|
| `autheo` `RoleName` | Removed from `User` after the migration. `autheo` keeps credentials only. Registration assigns no grant. |
| `identity` `Role`, `roles_permissions`, `user_roles` | Kept and extended. `user_roles` carries `community_id`. It is the role-grant store. |
| Static `RolePermissions` in `tsqr-common` | Becomes seed data that creates the default roles in `identity`. It leaves the runtime path. The S-2 fallback in `PermissionAuthorizationHandler` has two steps. Step 1 is a precondition of tsqr-autheo#26: if the token has any `permission[]` claim, the handler ignores the role map. Step 2 removes the fallback after one refresh-token lifetime (7 days). The location of the permission catalogue is decided in [ADR 0003](0003-permission-catalogue-ownership.md). |
| Tool-lib `MembershipType` | Stays in the Tool Library. It is a member category for circulation policy, not an access role. `MemberVerificationService.CanVerifyMember` checks a permission from the token (for example `members.manage`), not the membership type. |

### Migration

The migration has two steps. Each service has its own database, so no script reads the database of another service.

1. An additive, idempotent script `NN-identity-role-grants.sql` in `tsqr-deploy/infra` (next free number) adds the nullable `community_id` column to `user_roles`. It adds a unique constraint on (`sub`, `community_id`, role). It does not drop `Users.RoleName`.
2. A one-time backfill seeds the grants. It runs as an application-level job or an internal endpoint of identity. Autheo exports (`sub`, `RoleName`) for each user whose `RoleName` is not `Regular`, and calls identity. `Admin` becomes a platform grant. The other roles become a grant in the current community of the user. The job gets that community from the existing Tool Library resolver. If the resolver returns no community or fails, the job creates no grant for that user. It writes the `sub` to a report for manual review. It never uses a default community, and it never falls back to community 1. If the resolver fails with an error, the job stops. It does not skip the user and continue.

The backfill must finish before the S-2 fallback is removed and before autheo#26 is switched on.

## Root cause of V3-7

A grant is bound to one community. The token of a coordinator of community A carries `community_id` A. Its permissions come from the grant of community A only.

The communities service allows an update if (target id equals the `community_id` claim AND the token has `communities.manage`) OR the token has `platform.communities.manage`. Only a platform grant can carry `platform.communities.manage`, so a coordinator edits only the own community. A platform `Admin` edits any community. The check uses permissions only, never the role claim (tsqr-communities#29). `platform.communities.manage` is registered in the permission catalogue of `identity` ([ADR 0003](0003-permission-catalogue-ownership.md)).

## Consequences

**Good**

- One place changes a role.
- After S-2 step 2 ships in every service, a removed permission takes effect at the next token (the access token lifetime). Before that, the static map can still grant it.
- Grants are community-scoped. V3-7 and the S-2 widening close.

**Bad**

- Login and refresh need `identity` to be up.
- The internal call adds latency.
- A user can see old permissions until the access token expires.

## Follow-ups

Each item is a separate issue. None is part of the pull request for this ADR.

- tsqr-autheo#26: token permissions from the grants of `identity`.
- `identity`: the grants endpoint and the migration script.
- `tsqr-common`: implement S-2 step 1, then S-2 step 2, and increase the package version.
- `identity` and `tsqr-communities`: register `platform.communities.manage` in the catalogue ([ADR 0003](0003-permission-catalogue-ownership.md)).
- tsqr-communities#29: allow an update by the rule in the section "Root cause of V3-7".
- Tool Library: `CanVerifyMember` by permission.
- `autheo`: suspension check at token issue.
- Documents: update `JWT-CONTRACT.md` for the optional `community_id` request field, and `townsquare.md` §3.4 for the role model.

Status of the decision: decided, not yet implemented.

## Sources

- [`thegoodandthebad-v3.5.md`](../../thegoodandthebad-v3.5.md): D-1, D-2, S-2 and the suggested order of work.
- [`thegoodandthebad-v3.md`](../../thegoodandthebad-v3.md): V3-7.
- [`domain-driven-design.md`](../../domain-driven-design.md): sections 3, 7, 8, 10.2 and 12.

The claims about code in other repositories come from these audits. We did not check them again in the code. The choice of option B and the role order are design decisions of this ADR.
