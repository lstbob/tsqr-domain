# Sign-in, tokens and access

This file explains how a user signs in, what an access token contains and how permissions and ownership limit actions.

## Sign-in

A user signs in through autheo. The gateway forwards the login call without a token. Login is an anonymous route.

```mermaid
sequenceDiagram
  actor U as User
  participant GW as Gateway
  participant AU as Autheo
  participant DB as Autheo database
  U->>GW: Call /api/auth/login with credentials
  GW->>AU: Forward the login call
  AU->>DB: Check the password hash
  AU->>DB: Count failed attempts in login_attempts
  AU->>DB: Read the latest joined membership in community_memberships
  AU->>DB: Read the role in Users.RoleName
  AU->>AU: Build the permissions from the role grant source
  AU->>AU: Sign the access token with RS256 and a kid
  AU-->>GW: Access token and refresh token
  GW-->>U: Tokens
```

Autheo takes the community from the latest joined membership that has no leave date. If the user has no membership, the token has no `community_id` claim.

Autheo signs access tokens with RSA signature with SHA-256 (RS256). The key ID (`kid`) names the signing key. Only autheo has the private key. Other services check the token with the public key ring. Autheo refuses the HS256 algorithm outside the Development environment.

## Token exchange

A service does not accept the user token directly. Each service needs a token for its own audience. The gateway gets that token from autheo through `/internal/auth/exchange`.

```mermaid
sequenceDiagram
  participant C as Client
  participant GW as Gateway
  participant AU as Autheo
  participant SV as Service
  C->>GW: Call /api/tools with the user access token
  GW->>GW: Check sign-in (deny by default)
  GW->>AU: Call /internal/auth/exchange with the user token
  AU-->>GW: Service token for the service audience
  GW->>SV: Forward the call with the service token
  SV->>SV: Check the audience and the signature
  SV->>SV: Check community_id and the permission
  SV-->>GW: Result
  GW-->>C: Result
```

## Token claims

| Claim | Value | Use |
|---|---|---|
| `sub` | UUID of the user | The cross-service identity of the user. It is not a member id. |
| `role` | Role name | Shows the role. Do not authorise by role name. |
| `permission[]` | List of permission names | Services check these names for each action. |
| `community_id` | Integer | The active community (tenant). A missing claim gives HTTP 403. |
| `aud` | `tsqr-gateway` or `tsqr-<service>` | The component that accepts the token. |
| `mbr` | Retired | Not issued. Do not use it. |

## Role to permission map

The default source maps each role with `RolePermissions` in TSQR.Common. A check mark (✓) means that the role has the permission.

| Permission | Admin | LocationCoordinator | Repairman | Regular |
|---|---|---|---|---|
| `users.manage` | ✓ | - | - | - |
| `roles.manage` | ✓ | - | - | - |
| `members.register` | ✓ | ✓ | - | - |
| `members.manage` | ✓ | - | - | - |
| `reservations.self-service` | ✓ | ✓ | ✓ | ✓ |
| `reservations.confirm-pickup` | ✓ | ✓ | ✓ | - |
| `reservations.complete` | ✓ | ✓ | - | - |
| `tools.manage` | ✓ | ✓ | - | - |
| `tools.operate` | ✓ | ✓ | ✓ | - |
| `tools.borrow` | ✓ | ✓ | ✓ | ✓ |
| `loans.manage` | ✓ | - | - | - |
| `communities.manage` | ✓ | ✓ | - | - |
| `geography.manage` | ✓ | - | - | - |
| `support.manage` | ✓ | ✓ | - | - |
| `soupkitchen.manage` | ✓ | ✓ | - | - |

Services check permissions, never role names. The catalogue of permission names is in `tsqr-common/src/TSQR.Common/Authorization/Permissions.cs`.

## Credential policy and lockout

- Passwords use Password-Based Key Derivation Function 2 (PBKDF2) with 600 000 iterations.
- A password has at least 12 characters.
- A password reset revokes the refresh tokens of the user.
- Five failed sign-in attempts within 15 minutes lock the account for 15 minutes.
- The failure counter is in the autheo table `login_attempts`.
- A sign-in during a lockout returns HTTP 429. Wait 15 minutes after the fifth failed attempt.

## Where the permissions come from today

Autheo has an `IRoleGrantSource`. Two sources exist.

- Default (`Identity:UseRoleGrants` is false): `StaticRoleGrantSource` reads the role from `Users.RoleName` in autheo. It maps the role with `RolePermissions`.
- Optional (`Identity:UseRoleGrants` is true): autheo calls the identity endpoint `GET /internal/users/{sub}/grants?communityId=` with the `X-Internal-Api-Key` header. The call has a 3-second timeout. The identity side of this endpoint is not implemented yet.

```mermaid
flowchart LR
  AU["Autheo (token issuer)"] --> D{"Identity:UseRoleGrants"}
  D -->|"false (default)"| S["StaticRoleGrantSource"]
  S --> R["Users.RoleName in autheo"]
  R --> RP["RolePermissions in TSQR.Common"]
  D -->|"true"| I["Identity GET /internal/users/{sub}/grants"]
  I --> X["Identity endpoint not implemented yet"]
```

ADR 0001 (Architecture Decision Record) decides that Identity is the one Identity and Access Management (IAM) authority. A role grant is a (sub, community, role) record. The ADR file is `tsqr-domain/docs/adr/0001-iam-authority.md`.

## Who owns the email

Autheo owns the email today, and Identity runs the email change. After the confirmation, Identity calls the internal endpoint `change-email` of Autheo with its own service credential.

[ADR 0002](../docs/adr/0002-identity-owns-email.md) changes this: Identity owns the email, and Autheo keeps a copy from events. A new user sets the password from a link in an email, which also confirms the address. Status: decided, not yet implemented.

## Gateway rules

The gateway denies every route by default. It uses a fallback authorization policy, a rate limiter and a route-contract test. These routes do not need sign-in:

- Login, register, refresh, forgot password and reset password.
- JWKS at `/.well-known/jwks.json`.
- Public support pages: `/api/apps`, `/api/team`, `/api/content/...`, `/api/contact` and `/api/uptime/...`.
- Public community lists and details, and avatars.

All Tool Library routes under `/api/...` need sign-in, including the catalogue. Tickets need sign-in.

## Ownership

Services check the permission first. The Tool Library also checks ownership with `AccessGuard`. A caller acts only on their own loans and reservations. A caller with a staff permission can act on other loans and reservations.

## Previous and next

Previous: [02-context-map.md](02-context-map.md)

Next: [04-tool-library.md](04-tool-library.md)

## Sources

- `tsqr-autheo/src/TSQR.Autheo.WebApi/Controllers/AuthController.cs`
- `tsqr-autheo/src/TSQR.Autheo.WebApi/Program.cs`
- `tsqr-autheo/src/TSQR.Autheo.WebApi/CommunityMembershipStore.cs`
- `tsqr-autheo/src/TSQR.Autheo.WebApi/AccountLockoutOptions.cs`
- `tsqr-autheo` PR #49, #69, #78, #86, #87
- `tsqr-common/src/TSQR.Common/Authorization/Permissions.cs`
- `tsqr-common/src/TSQR.Common/Authorization/RolePermissions.cs`
- `tsqr-common` PR #47, #61, #64, #67, #70, #74, #77
- `tsqr-gateway/appsettings.json` (ReverseProxy routes)
- `tsqr-gateway` PR #55, #58, #68
- `tsqr-tool-lib/src/TSQR.ToolLibrary.WebApi/` (`AccessGuard`)
- `tsqr-tool-lib` PR #100, #103, #112, #116, #128, #131, #144, #150, #155, #158, #161, #162
- `tsqr-domain/docs/adr/0001-iam-authority.md`
- `tsqr-domain/docs/adr/0002-identity-owns-email.md`

Checked against the code on `develop` on 2026-12-21. Diagrams are drawn from the code; the layout is an editorial choice.
