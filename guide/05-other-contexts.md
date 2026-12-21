# Other contexts: Soup Kitchen, Communities, Support, Identity and Learning

This page explains the five other bounded contexts of TownSquare (TSQR). Each section gives the purpose, a diagram, the key rules and who may change what.

## Soup Kitchen

The Soup Kitchen context plans meal events for volunteer kitchens. It registers guests, schedules volunteers and records donations.

```mermaid
classDiagram
    class Event {
        <<aggregate root>>
        +EventStatus Status
    }
    class Meal
    class Guest {
        +GuestStatus Status
    }
    class Volunteer {
        +VolunteerStatus Status
    }
    class Donation
    Event *-- Meal
    Event *-- Guest
    Event *-- Volunteer
    Event *-- Donation
```

```mermaid
stateDiagram-v2
    [*] --> Planned
    Planned --> Active
    Active --> Completed
    Planned --> Cancelled
    Active --> Cancelled
```

Key rules:

- `EventStatus` moves from `Planned` to `Active` and then to `Completed`. An event moves from `Planned` or `Active` to `Cancelled`. The aggregate guards each move.
- `GuestStatus` and `VolunteerStatus` have the values `Pending`, `Confirmed` and `Cancelled`.
- `VolunteerRole` has the values `Cook`, `Server`, `Cleaner`, `Organizer`, `Driver` and `Other`.
- A member volunteers at most once for each event.

Who may change what: writes need the `soupkitchen.manage` permission. The `LocationCoordinator` and `Admin` roles have it.

## Communities

The Communities context holds the community map. A community has a place in a geography: Country, City, Neighbourhood and Community.

```mermaid
flowchart TD
    Country["Country"] --> City["City"]
    City --> Neighbourhood["Neighbourhood"]
    Neighbourhood --> Community["Community"]
```

The context also has the `Location` aggregate and the `CountryCode` value object (VO). The diagram shows only the place hierarchy.

`CommunityStatus` has four values: `PendingConfirmation`, `Active`, `Suspended` and `Archived`. This page lists the values only.

Key rules:

- Public reads are anonymous. Anyone can read the community lists and the community details.
- Quick-register and changes need sign-in.
- Community updates are limited to the coordinators of that community.

Who may change what: `communities.manage` lets a caller change communities. The `LocationCoordinator` and `Admin` roles have it. `geography.manage` is for the `Admin` role only.

## Support

The Support context handles tickets, incidents and the service status. It also takes contact messages from the public Support Portal.

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> InProgress : Assign
    InProgress --> Resolved
    Resolved --> Closed
    Resolved --> InProgress : Reopen
```

```mermaid
stateDiagram-v2
    [*] --> Investigating
    Investigating --> Ongoing : Escalate
    Ongoing --> Resolved
```

The values of the other enums are:

- `TicketCategory`: `BugReport`, `FeatureRequest`, `AccessIssue` and `GeneralInquiry`.
- `TicketPriority`: `Low`, `Normal`, `High` and `Urgent`.
- `AppStatus`: `Active`, `ComingSoon` and `Retired`.
- `ServiceState`: `Up`, `Degraded` and `Down`.

Key rules:

- Ticket and incident data are scoped by tenant. The community-1 fallback is removed.
- Tickets need sign-in.
- The public contact form is anonymous. It sends a message to a selected community.
- The public support pages are anonymous. These pages are `/api/apps`, `/api/team`, `/api/content/...`, `/api/contact` and `/api/uptime/...`.

Who may change what: `support.manage` lets a caller manage tickets and incidents. The `LocationCoordinator` and `Admin` roles have it.

## Identity

The Identity context holds the user profiles, the roles and the suspensions. It also handles avatars.

```mermaid
classDiagram
    class UserProfile {
        +Suspension
        +Avatar
    }
    class Role {
        +Name
        +Permissions
    }
    class PendingEmailChange
```

The diagram shows the classes only.

Key rules:

- A suspension has a lockout end, a reason and the name of the person who locked the account.
- Avatars must pass a check on the id and the file content.
- The role permissions also live in the deploy script `infra/26-identity-role-permissions.sql`.
- Open work: `identity#21` adopts the shared-kernel `Entity`. `identity#22` adds value objects and `Result`.

Who may change what: `users.manage` and `roles.manage` are for the `Admin` role only.

## Learning

The Learning context lets a learner practise with decks and cards. It uses spaced review. The practices come from the book *Make It Stick* (Brown, Roediger, McDaniel, 2014). The book describes recall, spaced reviews and mixed topics.

```mermaid
flowchart TD
    Deck["Deck (aggregate)"] --> Card["Card (aggregate)"]
    Card --> Review["Review"]
    Review --> Confidence["Confidence"]
    Card --> LeitnerBox["LeitnerBox"]
```

The diagram shows the review flow.

Key rules:

- A learner sees only their own decks and cards. The filter uses `community_id` and `sub`.
- The context raises no integration events.

Who may change what: Learning filters every read and write by `community_id` and `sub`. A learner changes only their own decks and cards.

---

Previous: [04-tool-library.md](04-tool-library.md)

Next: [06-events-and-messaging.md](06-events-and-messaging.md)

## Sources

- Book: Brown, P. C., Roediger, H. L., McDaniel, M. A. (2014). *Make It Stick: The Science of Successful Learning*. Harvard University Press. Used for the Learning purpose. The page did not check the book text.
- `tsqr-soup-kitchen`: `Aggregates/EventAggregate/Event.cs`. Pull request `lstbob/tsqr-soup-kitchen` #67.
- `tsqr-communities`: pull request `lstbob/tsqr-communities` #53.
- `tsqr-support`: `src/*/Domain/Ticket.cs`, `src/*/Domain/Incident.cs`, `src/*/Domain/Enums.cs`. Pull requests `lstbob/tsqr-support` #37 and #49.
- `tsqr-deploy`: `infra/26-identity-role-permissions.sql`.
- `tsqr-domain`: `docs/adr/0001-iam-authority.md`.
- `tsqr-common`: `src/TSQR.Common/Authorization/Permissions.cs` and `RolePermissions.cs`, for the permission names.
- `tsqr-gateway`: `appsettings.json` (the Communities and Support routes).
- `tsqr-domain`: `domain-driven-design.md` sections 8 and 13 (the Identity fields and the Learning rules).
- Not from a source: the diagram layouts and the plain-language purposes.

Checked against the code on `develop` on 2026-12-21. Diagrams are drawn from the code; the layout is an editorial choice.
