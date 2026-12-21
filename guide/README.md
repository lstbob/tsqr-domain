# TSQR domain guide

This guide explains the TownSquare (TSQR) domain for new developers, support users and admin users.

TownSquare (TSQR) is a digital toolkit for neighbourhoods. Communities use it to share physical things and to organise mutual aid. Each community is a tenant. Its data stays separate from the data of other communities. The main product areas are the Tool Library, the Soup Kitchen, the Community Hub, Learning and the Support Portal. The back end is well engineered. The front end is thin, and most screens are placeholders.

## Product areas and platform services

```mermaid
mindmap
  root((TSQR))
    Product areas
      Tool Library core subdomain
      Soup Kitchen
      Community Hub
      Learning
      Support Portal
    Platform services
      Gateway
      Autheo sign-in
      Identity profiles and roles
      Tool Library service
      Soup Kitchen service
      Communities service
      Learning service
      Support service
```

## Reading paths

### New developer

1. [01-system-overview.md](01-system-overview.md)
2. [02-context-map.md](02-context-map.md)
3. [03-sign-in-and-access.md](03-sign-in-and-access.md)
4. [04-tool-library.md](04-tool-library.md)
5. [06-events-and-messaging.md](06-events-and-messaging.md)
6. [07-data-and-operations.md](07-data-and-operations.md)
7. [Domain-Driven Design (DDD)](../domain-driven-design.md)

### Support user

1. [01-system-overview.md](01-system-overview.md)
2. [05-other-contexts.md](05-other-contexts.md)
3. [08-support-and-admin.md](08-support-and-admin.md)
4. [09-glossary.md](09-glossary.md)

### Admin user

1. [01-system-overview.md](01-system-overview.md)
2. [03-sign-in-and-access.md](03-sign-in-and-access.md)
3. [07-data-and-operations.md](07-data-and-operations.md)
4. [08-support-and-admin.md](08-support-and-admin.md)

## Guide files

| File | What it covers |
|---|---|
| [01-system-overview.md](01-system-overview.md) | The parts of TSQR, the containers and how a request moves through them. |
| [02-context-map.md](02-context-map.md) | The subdomains, the bounded contexts, how they connect and the tenant rules. |
| [03-sign-in-and-access.md](03-sign-in-and-access.md) | Sign-in, tokens, permissions, roles and ownership. |
| [04-tool-library.md](04-tool-library.md) | The Tool Library model, the state machines and the business rules. |
| [05-other-contexts.md](05-other-contexts.md) | Soup Kitchen, Communities, Support, Identity and Learning. |
| [06-events-and-messaging.md](06-events-and-messaging.md) | Domain events, integration events, the outbox and RabbitMQ. |
| [07-data-and-operations.md](07-data-and-operations.md) | Databases, schema scripts, migrations and the local stack. |
| [08-support-and-admin.md](08-support-and-admin.md) | The HTTP errors that support users see and the usual causes. |
| [09-glossary.md](09-glossary.md) | The terms of the ubiquitous language and the context of each term. |

Checked against the code on `develop`: 2026-12-21.

## Sources

- `tsqr-domain/domain-driven-design.md`
- `tsqr-deploy/docker-compose.yml`
- `tsqr-common/src/TSQR.Common/Authorization/Permissions.cs`
- `tsqr-common/src/TSQR.Common/Authorization/RolePermissions.cs`
- Brown, P. C., Roediger, H. L., McDaniel, M. A. (2014). *Make It Stick: The Science of Successful Learning*. Harvard University Press.
- Product facts come from the code of the `tsqr-*` repositories on `develop`, checked on 2026-12-21.

Checked against the code on `develop` on 2026-12-21. Diagrams are drawn from the code; the layout is an editorial choice.
