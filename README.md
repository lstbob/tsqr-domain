# tsqr-domain

This repository holds the product, Domain-Driven Design (DDD) and audit documents of TownSquare (TSQR). The documents describe the platform model and the code at the dates they state.

| Document | Content |
|---|---|
| [`guide/README.md`](guide/README.md) | Start here. Diagrams of the whole domain for new developers, support users and admin users. |
| [`domain-driven-design.md`](domain-driven-design.md) | Subdomains, bounded contexts, aggregates, state machines, domain events and the ubiquitous language. |
| [`townsquare.md`](townsquare.md) | The product, its users, the roles and the known problems. |
| [`docs/adr/0001-iam-authority.md`](docs/adr/0001-iam-authority.md) | Architecture decision: Identity is the one authority for roles. |
| [`docs/adr/0002-identity-owns-email.md`](docs/adr/0002-identity-owns-email.md) | Architecture decision: Identity owns the email, and Autheo keeps a copy from events. |
| [`docs/adr/0003-permission-catalogue-ownership.md`](docs/adr/0003-permission-catalogue-ownership.md) | Architecture decision: each context owns its permission names, and Identity stores the catalogue. Amends ADR 0001. |
| [`personal-data.md`](personal-data.md) | Personal-data inventory with legal basis, retention and erasure rules per context. |
| [`thegoodandthebad.md`](thegoodandthebad.md) | Historical audit, describes the code at its date. |
| [`thegoodandthebad-v2.md`](thegoodandthebad-v2.md) | Historical audit, describes the code at its date. |
| [`thegoodandthebad-v3.md`](thegoodandthebad-v3.md) | Historical audit, describes the code at its date. |
| [`thegoodandthebad-v3.5.md`](thegoodandthebad-v3.5.md) | Historical audit, describes the code at its date. |
| [`analysis.md`](analysis.md) | Historical analysis. |

## Sources

The list comes from the repository content.
