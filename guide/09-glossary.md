# Glossary

This page defines the terms of the TownSquare domain. Each term names its context, so one word with two meanings stays clear.

| Term | Context | Meaning |
|---|---|---|
| Access request | Tool Library | A request from a user to become a member. It is Pending, Approved or Denied. |
| Advisory lock | Tool Library | A PostgreSQL lock. The reservation expiry process takes it, so only one instance does the work. |
| Aggregate | Shared | A group of objects that one command loads and saves. Its root is the only entry point. |
| Audience | Platform (autheo) | The name in the `aud` claim of a token. The gateway uses `tsqr-gateway`. Each service uses `tsqr-<service>`. |
| Borrower | Tool Library | The member who borrows a copy in a loan. |
| Community (tenant) | Shared | A neighbourhood community. Each community is a tenant, and its data stays separate from other communities. |
| `community_id` | Shared | The claim in the token that names the active tenant. Without it, the services return 403. |
| Coordinator (LocationCoordinator) | Shared | A role that manages members, tools, reservations, communities, support and the soup kitchen. |
| Dead-letter queue | Platform (RabbitMQ) | The queue for messages that fail after the delivery limit. |
| Domain event | Shared | A fact that an aggregate raises. Its handlers run in the same transaction. |
| Fine | Tool Library | The charge for a late return. The fine is the late days, rounded up, times the late fee per day. The default late fee is 1.00. |
| Fine ledger (FineAccount) | Tool Library | The fine record of one member. Its entries are Accrued, Paid or Waived. |
| Gateway | Platform | The YARP edge proxy on `localhost:5000`. It is the single entry point, and it has no domain logic. |
| Holder | Tool Library | The member who has a copy at the moment. |
| Inbox | Platform | The table of a consumer that records handled events by EventId, so a repeated message is ignored. |
| Incident | Support | A service problem. It is Investigating, Ongoing or Resolved. |
| Integration event | Platform | An event for other services. It goes through the outbox and RabbitMQ. |
| Inventory item (copy) | Tool Library | One physical copy of a tool, for example one drill. Its status is Available, Reserved, Loaned, UnderMaintenance or Lost. |
| Leitner box | Learning | The review stage of a card. A correct answer moves a card to a later box. A wrong answer moves it back. |
| Loan | Tool Library | One borrowing of one copy by one member. Its status is Active, Returned, Overdue, Canceled, Lost or NotReturned. |
| Member | Tool Library | A person that a community verified to borrow. A member has a local integer `Id`, and it is not the `sub`. |
| MemberAccounts | Tool Library | The table that maps a user `sub` to a `MemberId`. |
| Outbox | Platform | The table `OutboxMessages`. An integration event is written there in the same transaction as the change. |
| Permission | Shared | A named right, for example `tools.borrow`. The token carries permissions in the `permission[]` claim. |
| Policy | Tool Library | The lending rules. They set the late fee per day, the loan length, the renewal count and the reservation days. |
| Repairman | Shared | A role that operates tools. It can mark repairs and confirm pickups. |
| Reservation | Tool Library | A place in the queue for one item. Its status is Pending, Confirmed, Active, Cancelled or Completed. |
| Role | Identity, Autheo | A name with a set of permissions. The roles are Admin, LocationCoordinator, Repairman and Regular. |
| Permission catalogue | Identity | The list of known permission strings. Each context owns its names and registers them with Identity. Decided, not yet implemented. See [ADR 0003](../docs/adr/0003-permission-catalogue-ownership.md). |
| Role grant | Identity, Autheo | A grant of a role to a user in one community: `sub`, community and role. The Identity endpoint is not implemented yet. See [ADR 0001](../docs/adr/0001-iam-authority.md). |
| Scarcity | Tool Library | The scarcity level of a tool at one location. The tools API sets and removes it. |
| `sub` | Shared | The canonical user id in the token. It is a UUID. It is the same in every service. |
| Suspend (Tool Library) | Tool Library | A member status. A suspended member can be reinstated, and it returns to Active. |
| Suspend (Identity) | Identity | An account lockout. It has an end time, a reason and the name of the person who locked the account. |
| Suspend (Communities) | Communities | A community status. A suspended community has the status Suspended. |
| Tenant | Shared | The community that owns the data of a request. The tenant comes only from the `community_id` claim. |
| Ticket | Support | A support request. Its status is Open, InProgress, Resolved or Closed. |
| Token exchange | Platform (gateway, autheo) | The gateway trades a user token for a service token at `/internal/auth/exchange`. |
| Tool | Tool Library | The catalogue record of a kind of tool, for example "drill". One tool can have several inventory items. |
| User | Autheo, Identity | A person who can sign in. A user is not a member. |
| Volunteer | Soup Kitchen | A person who helps at a meal event. A member volunteers at most once per event. |
| xmin | Platform (PostgreSQL) | The PostgreSQL system column that holds the row version. A conflict returns HTTP 409. |

Previous: [Support and admin users](08-support-and-admin.md). Next: [Domain guide](README.md).

## Sources

- tsqr-tool-lib: `src/TSQR.ToolLibrary.Domain/Aggregates/`, `src/TSQR.ToolLibrary.Application/Reservation/Expiry/ReservationExpiryProcessManager.cs`, `src/TSQR.ToolLibrary.WebApi/`. Pull requests #100, #103, #112, #116, #128, #131, #144, #150, #155, #158, #161, #162.
- tsqr-common: `src/TSQR.Common/Authorization/Permissions.cs`, `RolePermissions.cs`, `src/TSQR.Common/Messaging/`. Pull requests #47, #61, #64, #67, #70, #74, #77.
- tsqr-autheo: `src/TSQR.Autheo.WebApi/Controllers/AuthController.cs`, `CommunityMembershipStore.cs`. Pull requests #49, #69, #78, #86, #87.
- tsqr-support: `src/*/Domain/Ticket.cs`, `Incident.cs`, `Enums.cs`. Pull requests #37, #49.
- tsqr-soup-kitchen: `Aggregates/EventAggregate/Event.cs`. Pull request #67.
- tsqr-learning: `Deck` and `Card` aggregates.
- tsqr-domain: `docs/adr/0001-iam-authority.md`, `domain-driven-design.md`.
- Not from a source: the one-line descriptions that group the facts.
- Checked against the code on `develop` on 2026-12-21.
