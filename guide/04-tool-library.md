# Tool Library: the core context

This page explains the Tool Library context for a new developer and for support users. It shows the aggregates, the state machines, the business rules and the permissions.

## What it does

A member reserves a tool. The member picks up the tool, borrows it, renews the loan and returns it.

- A reservation holds one copy of a tool for a member. Members wait in a queue, and the queue order is enforced.
- A loan records that a member borrows one copy of a tool. The loan route needs `tools.borrow` or `tools.operate`.
- A late return creates a fine. The fine goes to the fine ledger of the member.
- A tool that is broken goes to repair. A repaired copy becomes available again.
- Reminders tell a member when pickup or return is due. Each reminder is sent once.

Each community is a tenant. A user sees only the data of the community in the signed `community_id` claim.

## Aggregates

The Tool Library has seven aggregates. Every aggregate carries the `CommunityId`. The children belong to one aggregate root.

```mermaid
classDiagram
    class Tool {
        <<aggregate root>>
        +CommunityId
    }
    class InventoryItem {
        <<aggregate root>>
        +CommunityId
        +ItemStatus Status
    }
    class MaintenanceRecord {
        +MaintenanceStatus Status
    }
    class Loan {
        <<aggregate root>>
        +CommunityId
        +LoanStatus Status
        +DueDate
        +ReturnReminderSentAt
    }
    class Reservation {
        <<aggregate root>>
        +CommunityId
        +ReservationStatus Status
        +ExpiryDate
        +PickupReminderSentAt
    }
    class Member {
        <<aggregate root>>
        +CommunityId
        +Id
        +MemberStatus Status
    }
    class MembershipRecord {
    }
    class Identification {
        <<value object>>
    }
    class Policy {
        <<aggregate root>>
        +CommunityId
        +MaxLoanDurationDays
        +MaxRenewalCount
    }
    class FineAccount {
        <<aggregate root>>
        +CommunityId
    }
    class FineLedgerEntry {
        +FineLedgerEntryKind Kind
    }
    class Money {
        <<value object>>
    }
    note for Tool "Catalogue record of a tool"
    note for Member "Id is a local integer"
    note for Policy "Lending rules"
    InventoryItem --> Tool : copy of
    InventoryItem *-- MaintenanceRecord
    Loan --> InventoryItem : ItemId
    Loan --> Member : BorrowerId
    Reservation --> InventoryItem : ItemId
    Reservation --> Member : MemberId
    Member *-- MembershipRecord
    Member *-- Identification
    FineAccount --> Member : MemberId
    FineAccount *-- FineLedgerEntry
    FineLedgerEntry --> Money : value
```

The domain services are `FineService`, `MemberVerificationService` and `ReservationQueueService`. They hold rules that span more than one aggregate.

## State machines

Each diagram shows only the transitions in the code. The label is the method name.

### Reservation

```mermaid
stateDiagram-v2
    [*] --> Pending : Create
    Pending --> Confirmed : ConfirmPickup
    Confirmed --> Active : Activate
    Active --> Completed : Complete
    Pending --> Completed : CompleteOnLoan
    Confirmed --> Completed : CompleteOnLoan
    Active --> Completed : CompleteOnLoan
    Pending --> Cancelled : Cancel
    Confirmed --> Cancelled : Cancel
    Active --> Cancelled : Cancel
    Pending --> Cancelled : Expire
    Confirmed --> Cancelled : Expire
```

`RemindPickup` does not change the state. It runs once for each reservation and sends the pickup reminder.

### Loan

```mermaid
stateDiagram-v2
    [*] --> Active : Create
    Active --> Returned : EndLoan
    Active --> Overdue : EndLoan
    Active --> NotReturned : MarkNotReturned
    Active --> Lost : MarkItemLost
```

`EndLoan` sets `Returned` when the return is on time. It sets `Overdue` when the return is after `DueDate`.

`Renew` does not change the state. It works only on an `Active` loan. `RemindReturn` also does not change the state. The status `Canceled` exists, but no aggregate method sets it.

### InventoryItem (ItemStatus)

```mermaid
stateDiagram-v2
    Available --> Reserved : Reserve
    Reserved --> Available : ReleaseHold
    Available --> Loaned : Loan
    Reserved --> Loaned : Loan
    Loaned --> Available : Return
    Available --> UnderMaintenance : MarkForRepair
    Reserved --> UnderMaintenance : MarkForRepair
    UnderMaintenance --> Available : CompleteRepair
    Available --> Lost : MarkAsLost
    Reserved --> Lost : MarkAsLost
    Loaned --> Lost : MarkAsLost
    UnderMaintenance --> Lost : MarkAsLost
```

`Return` works only on a `Loaned` item. `Loan` refuses an item that is `Loaned`, `Lost` or under repair.

### Member (MemberStatus)

```mermaid
stateDiagram-v2
    [*] --> Active : Verify
    Active --> Suspended : Suspend
    Suspended --> Active : Reinstate
    Active --> Banned : Ban
    Suspended --> Banned : Ban
```

`Verify` sets `IsVerified` and the status `Active`. A member who is already verified cannot be verified again.

### Member access request (AccessRequestStatus)

```mermaid
stateDiagram-v2
    [*] --> Pending : RequestAccess
    Denied --> Pending : RequestAccess
    Pending --> Approved : ApproveAccess
    Pending --> Denied : DenyAccess
```

`RequestAccess` does not work when the request is already `Pending` or `Approved`.

### Maintenance (MaintenanceStatus)

`MaintenanceRecord` is a child of `InventoryItem`. An item has at most one open repair.

```mermaid
stateDiagram-v2
    [*] --> Reported : Create
    Reported --> InProgress : StartWork
    InProgress --> Completed : Complete
    Reported --> Cancelled : Cancel
    InProgress --> Cancelled : Cancel
```

`InventoryItem.CompleteRepair` starts the work first if the record is still `Reported`. `MarkAsLost` cancels an open repair.

## Sequences

### A. Reserve, confirm pickup, borrow and complete

```mermaid
sequenceDiagram
    participant Member
    participant Staff
    participant Gateway
    participant Lib
    participant Res
    participant Item
    participant Loan
    Member->>Gateway: POST create on /api/reservations
    Gateway->>Lib: Forward the signed-in request
    Lib->>Res: Reservation.Create gives Pending
    Res->>Item: ReservationCreatedDomainEvent calls Reserve
    Member->>Gateway: POST confirm-pickup on /api/reservations
    Gateway->>Lib: Forward the signed-in request
    Lib->>Res: ConfirmPickup gives Confirmed
    Res->>Item: PickupReminderEvent calls Reserve
    Staff->>Gateway: POST loan on /api/tools
    Gateway->>Lib: Forward the signed-in request
    Lib->>Loan: Loan.Create gives Active
    Loan->>Item: LoanCreatedDomainEvent calls InventoryItem.Loan
    Item->>Res: ItemLoanedDomainEvent calls CompleteOnLoan
    Res->>Res: Reservation gives Completed
```

### B. Late return, overdue loan and fine

```mermaid
sequenceDiagram
    participant Staff
    participant Gateway
    participant Lib
    participant Item
    participant Loan
    participant Fine
    Staff->>Gateway: POST return on /api/tools
    Gateway->>Lib: Forward the signed-in request
    Lib->>Item: InventoryItem.Return gives Available
    Item->>Loan: ToolReturnedEvent calls Loan.EndLoan
    Loan->>Loan: Active gives Overdue when the return is after DueDate
    Loan->>Fine: LoanOverdueDomainEvent calls FineAccount.Accrue
    Fine->>Fine: Ledger entry Accrued is added
```

The fine is `ceil(days late)` multiplied by the late fee per day. The default late fee is 1.00. The policy can set another fee. `FineAccount.Accrue` refuses a second accrual for the same loan.

### C. Scheduled process (every minute)

```mermaid
sequenceDiagram
    participant Timer
    participant Db
    participant Res
    participant Item
    participant Loan
    participant Outbox
    participant Bus
    Timer->>Db: Take the PostgreSQL advisory lock
    Note over Timer,Db: Only one instance runs the process
    loop For each community
        Timer->>Res: Expire due reservations
        Res->>Res: Pending or Confirmed gives Cancelled
        Res->>Item: ReservationExpiredEvent calls ReleaseHold
        Timer->>Res: Send pickup-due reminders
        Timer->>Loan: Send return reminders
        Timer->>Outbox: Write the reminder events
    end
    Outbox->>Bus: OutboxPublisherService sends batches to RabbitMQ
```

The process runs every minute (`ReservationExpiry:Interval` is `00:01:00`). The reminder lead time is 1 day (`ReservationExpiry:ReminderLeadTime`). The outbox publisher runs as a background service.

## Business rules

| Rule | What it means |
|---|---|
| Borrowing eligibility | The member must be verified and `Active`. The outstanding fine balance must be at most 50.00 (`MaxOutstandingFineBalance`). The member must have no overdue active loan. The check is `Member.EnsureEligibleToBorrow`. |
| Fine formula | The fine is `ceil(days late)` multiplied by the late fee per day. The default is 1.00. |
| Renewal limit | Only an `Active` loan can renew. Each renewal adds `MaxLoanDurationDays` to `DueDate`. A loan renews at most `MaxRenewalCount` times. |
| One reminder each | A pickup reminder and a return reminder are sent once each (`PickupReminderSentAt`, `ReturnReminderSentAt`). |
| One fine accrual per loan | A loan gets one fine entry. A second accrual for the same loan is refused. |
| Waive needs a reason | `FineAccount.Waive` needs a reason. The reason can have at most 500 characters. |
| Queue order | The queue order is enforced. Borrowing a tool completes the borrower's open reservation. |
| Expiry | A `Pending` or `Confirmed` reservation becomes `Cancelled` when the current time reaches `ExpiryDate`. |

## API and permissions

All routes go through the gateway. All Tool Library routes need sign-in. The permission column lists the extra permission that the route checks.

| Route | Action | Permission |
|---|---|---|
| `/api/tools` | GET list, detail and stats | Signed in |
| `/api/tools` | POST register, update-details, scarcity, remove-scarcity | `tools.manage` |
| `/api/tools` | POST loan | `tools.borrow` or `tools.operate` |
| `/api/tools` | POST return | `tools.operate` or `loans.manage` |
| `/api/tools` | POST mark-for-repair, complete-repair | `tools.operate` |
| `/api/tools` | POST mark-lost | `tools.operate` or `tools.manage` |
| `/api/reservations` | GET | Signed in |
| `/api/reservations` | POST create, activate, cancel, confirm-pickup | `reservations.self-service` |
| `/api/reservations` | POST complete | `reservations.complete` |
| `/api/loans` | GET | Signed in |
| `/api/loans` | POST {id}/renew, mark-not-returned | `loans.manage` |
| `/api/members` | GET | Signed in |
| `/api/members` | POST register | `members.register` |
| `/api/members` | POST request-access | Signed in |
| `/api/members` | POST approve-access, deny-access, verify, suspend, ban, reinstate, link-account | `members.manage` |
| `/api/members/{memberId}/fines` | GET | `loans.manage` |
| `/api/members/{memberId}/fines` | POST pay, waive | `loans.manage` |
| `/api/inventory`, `/api/maintenance`, `/api/manufacturers`, `/api/dashboard/stats` | Reads | Signed in |

The Tool Library also checks ownership (`AccessGuard`). A member acts only on their own loans and reservations. A caller with a staff permission can act on any loan or reservation in the community.

## Users are not members

A user signs in. A member is a person that the community verified to borrow. The `sub` claim is the user id. `Member.Id` is a local integer. The table `MemberAccounts` maps `sub` to `MemberId`. The `link-account` route creates this mapping.

---

Previous: [03-sign-in-and-access.md](03-sign-in-and-access.md)

Next: [05-other-contexts.md](05-other-contexts.md)

## Sources

- `tsqr-tool-lib`: `src/TSQR.ToolLibrary.Domain/Aggregates/`, `src/TSQR.ToolLibrary.Application/DependencyInjection.cs`, `src/TSQR.ToolLibrary.Application/Reservation/Expiry/ReservationExpiryProcessManager.cs`, controllers in `src/TSQR.ToolLibrary.WebApi/`. Pull requests: `lstbob/tsqr-tool-lib` #100, #103, #112, #116, #128, #131, #144, #150, #155, #158, #161, #162.
- `tsqr-common`: `src/TSQR.Common/Authorization/Permissions.cs`, `src/TSQR.Common/Authorization/RolePermissions.cs`, `src/TSQR.Common/Messaging/`. Pull requests: `lstbob/tsqr-common` #47, #61, #64, #67, #70, #74, #77.
- `tsqr-tool-lib`: `src/TSQR.ToolLibrary.Domain/Aggregates/MemberAggregate/Member.cs` (`MaxOutstandingFineBalance`), `src/TSQR.ToolLibrary.Domain/Aggregates/MaintenanceAggregate/MaintenanceRecord.cs`, `src/TSQR.ToolLibrary.Infrastructure/Persistence/Relational/Dapper/Repositories/MemberAccountRepository.cs` (`MemberAccounts`), `src/TSQR.ToolLibrary.WebApi/appsettings.json` (`ReservationExpiry`).
- Not from a source: the plain-language summary, the diagram grouping and the support notes.

Checked against the code on `develop` on 2026-12-21. Diagrams are drawn from the code; the layout is an editorial choice.
