# Data and operations

This page explains where the data lives, how the schema changes, how to start the stack and how the code is tested.

## 1. One server, one database for each service

TownSquare uses one PostgreSQL 16 server. Each service owns one database. A service never reads another service's database.

```mermaid
flowchart LR
  subgraph SRV["PostgreSQL 16 server (postgres)"]
    DB1["tsqr_tool_library"]
    DB2["tsqr_autheo"]
    DB3["tsqr_identity"]
    DB4["tsqr_support"]
    DB5["tsqr_soup_kitchen"]
    DB6["tsqr_communities"]
    DB7["tsqr_learning"]
  end
  S1["tool-lib"] --> DB1
  S2["autheo"] --> DB2
  S3["identity"] --> DB3
  S4["support"] --> DB4
  S5["soup-kitchen"] --> DB5
  S6["communities"] --> DB6
  S7["learning"] --> DB7
  BK["backup job (backup)"] --> SRV
  MQ["RabbitMQ (rabbitmq)"]
  S1 -.->|integration events| MQ
  MQ -.->|integration events| S2
```

| Database | Service (Compose name) |
|---|---|
| `tsqr_tool_library` | Tool Library (`tool-lib`) |
| `tsqr_autheo` | Authentication (`autheo`) |
| `tsqr_identity` | Identity (`identity`) |
| `tsqr_support` | Support (`support`) |
| `tsqr_soup_kitchen` | Soup Kitchen (`soup-kitchen`) |
| `tsqr_communities` | Communities (`communities`) |
| `tsqr_learning` | Learning (`learning`) |

- Each service has one least-privilege PostgreSQL role. The owner role is `tsqr_owner`.
- RabbitMQ carries the integration events. See [events and messaging](06-events-and-messaging.md).
- The `backup` job makes database backups. The restore runbook is tested.
- Containers run as non-root users. Published ports bind to localhost. Secrets are mounted as files.

## 2. Schema scripts

Each schema change is a PostgreSQL init script in `tsqr-deploy/infra`. Follow these rules:

1. Name the script `infra/NN-<service>-<topic>.sql`. Use the next free number.
2. Make the script idempotent. It must be safe to run more than once.
3. Make the script additive. It adds objects and never drops data.
4. Mount the script in `docker-compose.yml`. PostgreSQL runs init scripts only on an empty volume.
5. Add each retrofit script to the upgrade list in `tsqr-deploy/README.md`.

## 3. Migration runner: current state

The team chose DbUp as the migration runner. The decision is in `tsqr-deploy/docs/adr/0001-migration-runner.md`.

- The script `infra/99-schema-baseline.sh` writes the legacy scripts into `"_SchemaVersions"` in every database. The legacy scripts are listed in `migrations/<database>/baseline.txt`.
- New scripts go in `migrations/<database>/NNNN_name.sql`.
- The `migrate` service in Compose is not wired yet. The work is tsqr-deploy#42, in progress.

```mermaid
flowchart TD
  A["Fresh volume"] --> B["Init scripts (infra/NN-*.sql)"]
  B --> C["99-schema-baseline.sh"]
  C --> D["_SchemaVersions in every database"]
  D -.-> E["DbUp runner (tsqr-deploy#42, in progress)"]
```

## 4. Start the stack

Caution: an empty database gets an admin account only when `TSQR_ADMIN_PASSWORD_HASH` is set. Set it before the first start.

1. In the `tsqr-deploy` folder, run `python3 scripts/hash-password.py` to make the password hash.
2. Set the hash as `TSQR_ADMIN_PASSWORD_HASH` in `tsqr-deploy/.env`.
3. Run `cd tsqr-deploy && ./up.sh`.
4. Open `http://localhost:5000` in a browser. The gateway is the single entry point.

End-to-end (e2e) test stacks create their own admin account with a random password for each run.

## 5. Concurrency

Each update and delete uses the PostgreSQL `xmin` system column as the row version. If another change happened first, the service returns HTTP 409. The client reloads the data and tries again. The shared package `TSQR.Common.Persistence` provides the `xmin` repository and `ConcurrencyConflictException`.

## 6. Shared packages

| Package | Content |
|---|---|
| `TSQR.Common` | Entity, value object, aggregate root, typed ids, Result types, permission catalogue (moves to Identity, see [ADR 0003](../docs/adr/0003-permission-catalogue-ownership.md)), messaging contracts |
| `TSQR.Common.WebApi` | JWT validation, `ITenantContext`, permission authorization, Result-to-HTTP mapping |
| `TSQR.Common.Messaging.RabbitMq` | Transport, consumer with inbox and dead-letter queue |
| `TSQR.Common.Persistence` | Dapper unit of work, `xmin` repository, `ConcurrencyConflictException` |

The packages come from GitHub Packages. The `tsqr-identity` service uses a project reference to the source instead.

## 7. Testing model

| Level | What it checks | Where and tool |
|---|---|---|
| Unit | Code without a database | Inside each service |
| Integration | Persistence against a real PostgreSQL | Testcontainers starts a PostgreSQL container |
| End-to-end (e2e) | A service through its public interface | In each service repository: Reqnroll for .NET, Playwright for the UI |

Each service owns its e2e tests. The service pipeline runs its own e2e tests.

Previous: [Events and messaging](06-events-and-messaging.md). Next: [Support and admin users](08-support-and-admin.md).

## Sources

- tsqr-deploy: `docker-compose.yml`, `infra/` (init scripts, `infra/99-schema-baseline.sh`), `migrations/<database>/baseline.txt`, `docs/adr/0001-migration-runner.md`, `README.md`. Pull requests #121, #137, #140, #143, #150, #153, #183, #198, #201. Migration runner work: tsqr-deploy#42.
- tsqr-common: `src/TSQR.Common/Authorization/Permissions.cs`, `RolePermissions.cs`, `src/TSQR.Common/Messaging/`. Pull requests #47, #61, #64, #67, #70, #74, #77.
- Not from a source: the layout of the diagrams and the tables that group the facts.
- Checked against the code on `develop` on 2026-12-21.
