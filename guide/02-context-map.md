# Context map

This file shows the bounded contexts of TSQR, how they connect and how the tenant rules work.

## Subdomains

Domain-Driven Design (DDD) splits a domain into subdomains. A core subdomain sets the product apart. A supporting subdomain helps the core. A generic subdomain is common software, such as sign-in.

| Type | Subdomain | Repository | Main job |
|---|---|---|---|
| Core | Tool Library | `tsqr-tool-lib` | Members reserve, borrow, renew and return shared tools. Fines, queues and repairs keep sharing fair. |
| Supporting | Soup Kitchen | `tsqr-soup-kitchen` | Plans meal events, guests, volunteers and donations. |
| Supporting | Communities | `tsqr-communities` | Holds the geography from Country to Community. |
| Supporting | Learning | `tsqr-learning` | Holds decks and cards with spaced review in Leitner boxes. |
| Generic | Autheo | `tsqr-autheo` | Sign-in, access tokens and password reset. |
| Generic | Identity | `tsqr-identity` | User profiles, suspension, roles and role permissions. |
| Generic | Support | `tsqr-support` | Tickets, incidents and service status. |

## Context map

The arrows show the direction of a dependency. A dashed arrow shows a link that is planned or not complete.

```mermaid
flowchart LR
  GW["Gateway (YARP)"]
  AU["Autheo (sign-in and tokens)"]
  ID["Identity (profiles and roles)"]
  TL["Tool Library (core)"]
  SK["Soup Kitchen (supporting)"]
  CO["Communities (supporting)"]
  LE["Learning (supporting)"]
  SU["Support (generic)"]
  NO["Notifications (future)"]
  MJ["Membership events (no producer yet)"]
  SH["TSQR.Common (shared kernel)"]
  GW -->|"exchanges user token for service token"| AU
  AU -->|"JWT published language (RS256)"| TL & SK & CO & LE & SU & ID
  ID -.->|"planned: identity endpoint not implemented yet"| AU
  MJ -.->|"MemberJoinedCommunity and MemberLeftCommunity (consumer only, no producer yet)"| AU
  TL -.->|"pickup and return reminders (outbox)"| NO
  SH -.->|"shared kernel package"| TL & SK & CO & LE & SU & ID & AU
```

Each context owns its own database. No context reads the database of another context. Autheo reads its own table `community_memberships`. Autheo does not call the Tool Library for the community.

## Users are not members

A user can sign in. A member is a person that a community verified to borrow. The two are separate records.

```mermaid
flowchart LR
  U["User (sub, UUID, in autheo)"] -->|"linked by link-account"| MA["MemberAccounts (tool-lib)"]
  MA -->|"maps sub to MemberId"| M["Member (MemberId, local integer, per community)"]
```

The `sub` claim is the cross-service identity of the user. `Member.Id` is a local integer in the Tool Library. The `MemberAccounts` table maps `sub` to `MemberId`. The caller needs the `members.manage` permission to link an account with `POST /api/members` `link-account`.

## Community as tenant

Each community is a tenant. Tenant rules keep the data of one community apart from the data of other communities.

1. The active community comes only from the signed `community_id` claim.
2. If the claim is missing, the service returns HTTP 403 with the message "A valid community_id claim is required". Services never fall back to community 1.
3. Every read and write filters by tenant. The tenant context is `ITenantContext`.
4. The tenant of an existing aggregate never changes.

## Previous and next

Previous: [01-system-overview.md](01-system-overview.md)

Next: [03-sign-in-and-access.md](03-sign-in-and-access.md)

## Sources

- `tsqr-domain/domain-driven-design.md`
- `tsqr-domain/docs/adr/0001-iam-authority.md`
- `tsqr-autheo/src/TSQR.Autheo.WebApi/Program.cs`
- `tsqr-autheo/src/TSQR.Autheo.WebApi/CommunityMembershipStore.cs`
- `tsqr-autheo` PR #49, #69, #78, #86, #87
- `tsqr-tool-lib/src/TSQR.ToolLibrary.Domain/Aggregates/`
- `tsqr-tool-lib` PR #100, #103, #112, #116, #128, #131, #144, #150, #155, #158, #161, #162
- `tsqr-common/src/TSQR.Common/` (shared kernel, `ITenantContext` in `TSQR.Common.WebApi`)
- `tsqr-gateway/appsettings.json` (ReverseProxy routes)
- `tsqr-gateway` PR #55, #58, #68
- `tsqr-soup-kitchen/Aggregates/EventAggregate/Event.cs`, `tsqr-communities` PR #53
- `tsqr-support/src/*/Domain/Ticket.cs`, `Incident.cs`
- The tenant rules and the "users are not members" rule come from the TSQR workspace `CLAUDE.md` (domain rules 1 and 2).

Checked against the code on `develop` on 2026-12-21. Diagrams are drawn from the code; the layout is an editorial choice.
