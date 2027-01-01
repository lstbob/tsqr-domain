# ADR 0003: Each context owns its permission names, and Identity stores the catalogue

- **Status:** Accepted
- **Date:** 2027-01-01
- **Issue:** tsqr-domain#26 (part of #3)
- **Amends:** [ADR 0001](0001-iam-authority.md)

The issue title calls this "ADR 0002". That number was already used by [ADR 0002](0002-identity-owns-email.md), so this ADR has the number 0003.

## Context

[ADR 0001](0001-iam-authority.md) keeps the permission catalogue (`Permissions.All`) in `tsqr-common`. The consequences are:

- A new permission of one service needs a release of the shared kernel and an update of every service.
- The names belong to the context that enforces them, for example `tools.*` to the Tool Library. The shared kernel owns them today.
- `Role.AddPermission` in `identity` accepts any string, not only entries of `Permissions.All` ([`thegoodandthebad-v2.md`](../../thegoodandthebad-v2.md)). No place checks a name.
- `Permissions.All` has no Soup Kitchen permission ([`thegoodandthebad-v3.md`](../../thegoodandthebad-v3.md)).

Messaging is not ready for a registration by event: only the Tool Library is connected to RabbitMQ, `identity` has no outbox and no messaging, and all services would share one broker user (see [ADR 0002](0002-identity-owns-email.md)). ADR 0001 already uses internal HTTP with the `X-Internal-Api-Key` header between `autheo` and `identity`.

## Decision drivers

- The context that enforces a permission owns its name.
- A new permission must not need a release of the shared kernel.
- The admin UI must list the permissions that exist.
- `identity` must refuse a name that no context registered.
- The JWT contract must stay the same.
- The design must fit the code that exists today.

## Options considered

| Criterion | A. The catalogue stays in `tsqr-common` | B1. Each service owns its constants and registers them at startup (internal HTTP) | B2. Same, but registration by an integration event |
|---|---|---|---|
| New permission of one service | Release of `tsqr-common`, then an update of every service | A change in that service only | A change in that service only |
| Owner of the name | The shared kernel | The enforcing context | The enforcing context |
| List for the admin UI | A static list from the package | Read from `identity` | Read from `identity` |
| Needs messaging | No | No | Yes. `identity` has none today. |
| Fit with today's code | Strong | Strong. Same call pattern as ADR 0001. | Weak |

## Decision

We choose option B1. The pattern is Customer/Supplier between each service (customer) and `identity` (supplier). The JWT stays the Published Language.

1. **Ownership.** The context that enforces a permission owns its name. It defines the constants in its own code. `Permissions.All` leaves `tsqr-common` after every service has moved. This is a major version of the package.
2. **Storage.** `identity` stores the permissions as strings in a `permissions` table: name, owner context, description, registered at. A name is lower case and dot-separated. The prefix `platform.` keeps the meaning from ADR 0001.
3. **Validation.** `identity` accepts a permission for a role only if it is in the catalogue. The rule of ADR 0001 stays: only a platform grant can carry a `platform.` permission.
4. **Seed.** An additive, idempotent script in `tsqr-deploy/infra` (next free number) seeds the table once from the current `Permissions.All`, so no role loses a permission.

## Registration contract

- At startup each service except `identity` calls `identity` over internal HTTP with the `X-Internal-Api-Key` header. The body lists (name, description) for each permission. The owner context comes from the service name in the request.
- The call is an idempotent upsert. It never deletes a row. Calling it twice changes nothing.
- A name is unique. A second owner for an existing name is refused with HTTP 409.
- `identity` registers its own permissions in process.
- If `identity` is down, the service still starts and retries in the background. Enforcement uses the constants and the `permission` claim, not the catalogue.
- The shared key cannot prove which service calls. The rule "a name has one owner" limits the damage. ADR 0002 step 3 covers RabbitMQ users only, so it does not close this gap. A per-service credential for internal HTTP calls is separate work (see Follow-ups).
- We revisit B2 when `identity` is connected to the broker. An event `PermissionsRegistered` can then replace the call.

## Admin UI

- `identity` exposes `GET /api/permissions`. The list is paginated and can be filtered by owner context. The permission `roles.manage` protects it.
- The gateway routes the path to `identity`.
- The role editor in `tsqr-ui` shows the permissions grouped by owner context.
- A permission does not appear in the list until its service has started once. We accept this.

## What stays shared in `tsqr-common`

- The claim names: `sub`, `role`, `permission`, `community_id`.
- The rule for the `platform.` prefix.
- The authorisation handler and the policy provider. The handler checks only that the `permission` claim holds the required string. It has no list of names.

The JWT contract does not change.

## Amendments to ADR 0001

- The sentence "The permission catalogue (`Permissions.All`) stays in `tsqr-common`" is replaced by a pointer to this ADR.
- `platform.communities.manage` is registered in the catalogue of `identity`, with the owner `communities`.

## Consequences

**Good**

- A new permission changes one service.
- The shared kernel no longer owns names of other contexts.
- `identity` can refuse an unknown permission.
- The admin UI lists what exists, not a static package list.

**Bad**

- The catalogue is data in `identity` and can lag behind the code until a service starts.
- Every service has a startup call to `identity`.
- Until per-service internal API credentials exist, any holder of the shared key can register a name that has no owner yet.

## Follow-ups

Each item is a separate issue. None is part of the pull request for this ADR.

- `tsqr-deploy`: script `NN-identity-permission-catalogue.sql` (table and seed), and the upgrade list in the README.
- `tsqr-identity`: the catalogue table and repository, the internal register endpoint, `GET /api/permissions`, validation when a permission is added to a role, and registration of its own permissions.
- `tsqr-deploy` and `tsqr-identity`: a per-service internal API key or service token for internal HTTP calls. `identity` derives the owner context from it and ignores the service name in the body. Until this ships, the gap in the Registration contract stays open.
- `tsqr-common`: a startup registration helper, and `Permissions.All` removed in a major version after every service has moved.
- `tsqr-tool-lib`, `tsqr-soup-kitchen`, `tsqr-learning`, `tsqr-communities`, `tsqr-support`: own constants, registration at startup and the package update. One issue for each repo. Soup Kitchen also gets the permissions it lacks today.
- `tsqr-gateway`: the route for `/api/permissions`.
- `tsqr-ui`: the role editor reads the list.

Status of the decision: decided, not yet implemented.

## Sources

- [ADR 0001](0001-iam-authority.md) and [ADR 0002](0002-identity-owns-email.md).
- [`thegoodandthebad-v2.md`](../../thegoodandthebad-v2.md) and [`thegoodandthebad-v3.md`](../../thegoodandthebad-v3.md).
- [`domain-driven-design.md`](../../domain-driven-design.md): sections 10.2 and 12.

The claims about code in other repositories come from these documents. We did not check them again in the code. The choice of option B1 is a design decision of this ADR.
