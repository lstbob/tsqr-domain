# System overview

This file describes the parts of TSQR and how a request moves through them.

## What TSQR is

TownSquare (TSQR) is a digital toolkit for neighbourhoods. Communities use it to share physical things and to organise mutual aid. Each community is a tenant. Its data stays separate from the data of other communities.

The back end is well engineered. The front end is thin. Most screens are placeholders.

## System context

The diagram shows the users, the browser apps, the gateway, the services and the shared data stores.

```mermaid
flowchart LR
  M["Member"]
  C["Coordinator"]
  S["Support user"]
  A["Admin"]
  UI["tsqr-ui (Next.js web app)"]
  SUI["tsqr-support-ui (Angular Support Portal)"]
  GW["Gateway (YARP) localhost 5000"]
  AU["Autheo"]
  ID["Identity"]
  TL["Tool Library"]
  SK["Soup Kitchen"]
  CO["Communities"]
  LE["Learning"]
  SP["Support"]
  MQ["RabbitMQ (integration events)"]
  PG[("PostgreSQL 16 (one server)")]
  DB1["tsqr_autheo"]
  DB2["tsqr_identity"]
  DB3["tsqr_tool_library"]
  DB4["tsqr_soup_kitchen"]
  DB5["tsqr_communities"]
  DB6["tsqr_learning"]
  DB7["tsqr_support"]
  M --> UI
  C --> UI
  S --> SUI
  A --> UI
  A --> SUI
  UI --> GW
  SUI --> GW
  GW --> AU
  GW --> ID
  GW --> TL
  GW --> SK
  GW --> CO
  GW --> LE
  GW --> SP
  AU --> DB1
  ID --> DB2
  TL --> DB3
  SK --> DB4
  CO --> DB5
  LE --> DB6
  SP --> DB7
  DB1 --- PG
  DB2 --- PG
  DB3 --- PG
  DB4 --- PG
  DB5 --- PG
  DB6 --- PG
  DB7 --- PG
  TL -.->|"integration events"| MQ
  MQ -.->|"consumer, no producer yet"| AU
```

Members and coordinators use `tsqr-ui`. Support users use `tsqr-support-ui`. Admin users use both browser apps.

## Containers

| Container | Role | Stack | Dev port |
|---|---|---|---|
| `gateway` | Single entry point. Checks sign-in and routes `/api/...` to the services. | .NET 10, YARP | 5000 |
| `autheo` | Sign-in, access tokens, JWKS and the community of a user. | .NET 10, Dapper, Npgsql | 5068 |
| `identity` | User profiles, suspension, roles and avatars. | .NET 10, Dapper, Npgsql | 5069 |
| `tool-lib` | Tool Library, the core subdomain. | .NET 10, Dapper, Npgsql | 5079 |
| `soup-kitchen` | Soup Kitchen events, guests, volunteers and donations. | .NET 10, Dapper, Npgsql | 5080 |
| `communities` | Geography and the community registry. | .NET 10, Dapper, Npgsql | 5090 |
| `learning` | Decks, cards and spaced review. | .NET 10, Dapper, Npgsql | 5100 |
| `support` | Tickets, incidents, service status and the contact form. | .NET 10, Dapper, Npgsql | 5070 |
| `ui` | Main web app. | Next.js, React | 3000 |
| `support-ui` | Support Portal. | Angular | - |
| `postgres` | One PostgreSQL 16 server with one database per service. | PostgreSQL 16 | - |
| `rabbitmq` | Carries integration events. | RabbitMQ | - |
| `backup` | Runs the database backup job with a tested restore runbook. | Backup job | - |

A dash means that the gateway configuration lists no development port for the container. Containers run as non-root users. Published ports bind to localhost. Secrets are mounted as files.

Each service has its own least-privilege PostgreSQL role. A service never reads the database of another service.

## How a request travels

A browser call passes through the gateway first. The gateway checks the sign-in and then asks autheo for a service token. The service checks the permission and the tenant. Then the service reads its own database.

```mermaid
sequenceDiagram
  participant B as Browser
  participant GW as Gateway
  participant AU as Autheo
  participant SV as Service
  participant DB as Service database
  B->>GW: Call /api/tools with the user token
  GW->>GW: Check sign-in and rate limit
  GW->>AU: Exchange the user token at /internal/auth/exchange
  AU-->>GW: Service token for the service audience
  GW->>SV: Forward the call with the service token
  SV->>SV: Check permission and ownership
  SV->>DB: Query filtered by community_id
  DB-->>SV: Rows
  SV-->>GW: Response
  GW-->>B: Response
```

Some public routes exchange the token only when a token is present. Examples are `/api/contact` and `/api/uptime/...`. Sign-in and tokens are described in [03-sign-in-and-access.md](03-sign-in-and-access.md).

## Clean Architecture

Each .NET service uses Clean Architecture with four projects: `Domain`, `Application`, `Infrastructure` and `WebApi`. Dependencies point inward. The `Domain` project depends only on `TSQR.Common`, the shared kernel.

```mermaid
flowchart TB
  WA["WebApi (HTTP endpoints)"] --> APP["Application (use cases)"]
  APP --> DOM["Domain (aggregates and rules)"]
  INF["Infrastructure (database access and messaging)"] --> DOM
  DOM --> COM["TSQR.Common (shared kernel)"]
```

## Previous and next

Previous: [README.md](README.md)

Next: [02-context-map.md](02-context-map.md)

## Sources

- `tsqr-deploy/docker-compose.yml`
- `tsqr-deploy/README.md`
- `tsqr-deploy` PR #121, #137, #140, #143, #150, #153, #183, #198, #201
- `tsqr-gateway/appsettings.json` (ReverseProxy routes)
- `tsqr-gateway` PR #55, #58, #68
- `tsqr-autheo/src/TSQR.Autheo.WebApi/Program.cs`
- `tsqr-autheo/src/TSQR.Autheo.WebApi/Controllers/AuthController.cs`
- `tsqr-common/src/TSQR.Common/Messaging/`
- `tsqr-common` PR #47, #61, #64, #67, #70, #74, #77
- Repository roles and stacks come from the TSQR workspace `CLAUDE.md`.

Checked against the code on `develop` on 2026-12-21. Diagrams are drawn from the code; the layout is an editorial choice.
