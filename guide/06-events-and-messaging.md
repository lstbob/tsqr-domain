# Events and messaging

This file explains how a change in one service reaches other services through RabbitMQ, and which integration events TSQR publishes today.

## Domain events and integration events

A domain event tells that something happened inside one bounded context. Its handlers run in the same database transaction as the change.

An integration event tells another service that something happened. It leaves the service through RabbitMQ, the message broker.

- `DomainEventOrchestrator` runs the domain event handlers before the commit. If a handler fails, the whole transaction rolls back.
- An integration event handler runs in the same transaction. It writes a row to the outbox table `OutboxMessages` through `ICrossDomainEventBus`. The implementation is `OutboxCrossDomainEventBus`.
- `OutboxPublisherService` runs in the background. It reads batches of rows and sends them to RabbitMQ. This pattern is the transactional outbox.

## Message flow

```mermaid
sequenceDiagram
  participant H as Command handler
  participant AG as Aggregate
  participant ORC as DomainEventOrchestrator
  participant OB as Outbox handler
  participant DB as Database transaction
  participant PUB as OutboxPublisherService
  participant MQ as RabbitMQ
  participant IN as Consumer inbox
  participant CH as Consumer handler
  H->>AG: Run the domain method
  AG-->>H: Raise a domain event
  H->>ORC: Dispatch the domain events
  ORC->>OB: Run the integration event handler
  OB->>DB: Insert a row into OutboxMessages
  H->>DB: Commit the transaction
  PUB->>DB: Read a batch from OutboxMessages
  PUB->>MQ: Publish the integration event
  MQ->>IN: Deliver the message
  IN->>IN: Skip the message if the EventId is already handled
  IN->>CH: Run the consumer handler
  Note over MQ,IN: After the delivery limit, the message goes to a dead-letter queue.
```

A consumer uses an inbox. The inbox uses the `EventId` to make handling idempotent. Idempotent means that a repeated message has no second effect.

## Integration events today

| Name | Producer | Consumer | State | Payload fields |
|---|---|---|---|---|
| `tool-library.pickup-due-reminder` | Tool Library | None yet (future Notifications) | Produced | ReservationId, ItemId, MemberId, ExpiryDate, CommunityId |
| `tool-library.return-reminder` | Tool Library | None yet | Produced | LoanId, ItemId, BorrowerId, DueDate, CommunityId |
| `MemberJoinedCommunity` | None yet | Autheo (`tsqr-autheo.community-membership`) | Consumer only, no producer yet | Not documented yet |
| `MemberLeftCommunity` | None yet | Autheo (`tsqr-autheo.community-membership`) | Consumer only, no producer yet | Not documented yet |
| `AccountConfirmed` | Autheo (planned) | Identity (planned) | Decided in [ADR 0002](../docs/adr/0002-identity-owns-email.md) | UserId, Email, FullName |
| `UserRegistered` | Identity (planned) | Autheo (planned) | Decided in ADR 0002, for the registration in Identity | UserId, Email, FullName |
| `UserEmailChanged` | Identity (planned) | Autheo (planned) | Decided in ADR 0002 | UserId, NewEmail, EmailVersion |
| `UserNameChanged` | Identity (planned) | Autheo (planned) | Decided in ADR 0002 | UserId, FullName, NameVersion |
| `UserEmailChangeRejected` | Autheo (planned) | Identity (planned) | Decided in ADR 0002 | UserId, RejectedEmail, EmailVersion |

Each message has an envelope with these fields:

- `EventId`
- `OccurredOn`
- `EventVersion` (value 1)
- `CommunityId`
- `CorrelationId`

The stable event name comes from the `[IntegrationEventName]` attribute.

Other cross-service calls are synchronous HTTP calls. Internal endpoints use the `X-Internal-Api-Key` header.

## Tool Library event chain

The chart shows what each Tool Library domain event does. Each handler runs in the same transaction as the change that raised the event.

```mermaid
flowchart TB
  RC["ReservationCreatedDomainEvent"] -->|"InventoryItem.Reserve"| IR["Item reserved"]
  PC["PickupReminderEvent"] -->|"InventoryItem.Reserve"| IR
  RX["ReservationCancelledEvent or ReservationExpiredEvent"] -->|"InventoryItem.ReleaseHold"| IA["Item available"]
  IA --> NX["NextInLineNotificationEvent"]
  NX -->|"InventoryItem.Reserve for the next member"| IR
  LC["LoanCreatedDomainEvent"] -->|"InventoryItem.Loan"| IL["Item loaned"]
  IL --> IE["ItemLoanedDomainEvent"]
  IE -->|"CompleteOnLoan"| RD["Borrower reservation completed"]
  TR["ToolReturnedEvent"] -->|"Loan.EndLoan"| LR["Loan returned or overdue"]
  TR -->|"notify next in line"| NX
  LR -->|"late return"| LO["LoanOverdueDomainEvent"]
  LO -->|"FineAccount.Accrue"| FA["Fine accrued in fine ledger"]
  RP["ToolMarkedForRepairEvent"] -->|"cancels open reservations"| CX["Open reservations cancelled"]
  LS["ItemLostDomainEvent"] -->|"Loan.MarkItemLost"| LO
  LS -->|"cancels open reservations"| CX
  PR["PickupDueReminderEvent"] -->|"outbox"| PI["tool-library.pickup-due-reminder"]
  RR["ReturnReminderEvent"] -->|"outbox"| RI["tool-library.return-reminder"]
```

The scheduled process `ReservationExpiryProcessManager` runs every minute. It takes a PostgreSQL advisory lock, so only one instance does the work. For each community, it expires the due reservations and sends the reminders.

The reminder lead time is 1 day (`ReservationExpiry:ReminderLeadTime`). Each reminder is sent once. No consumer reads the two reminder events yet.

## Previous and next

Previous: [05-other-contexts.md](05-other-contexts.md)

Next: [07-data-and-operations.md](07-data-and-operations.md)

## Sources

- `tsqr-common/src/TSQR.Common/Messaging/`
- `tsqr-common` PR #47, #61, #64, #67, #70, #74, #77
- `tsqr-tool-lib/src/TSQR.ToolLibrary.Domain/Aggregates/`
- `tsqr-tool-lib/src/TSQR.ToolLibrary.Application/DependencyInjection.cs`
- `tsqr-tool-lib/src/TSQR.ToolLibrary.Application/Reservation/Expiry/ReservationExpiryProcessManager.cs`
- `tsqr-tool-lib` PR #100, #103, #112, #116, #128, #131, #144, #150, #155, #158, #161, #162
- `tsqr-autheo` PR #49, #69, #78, #86, #87 (consumer `tsqr-autheo.community-membership`)

Checked against the code on `develop` on 2026-12-21. Diagrams are drawn from the code; the layout is an editorial choice.
