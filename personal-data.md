# Personal-data inventory, retention and erasure rules

**Status:** Proposed, for review.
**Date:** 2026-12-30.
**Related:** [S-10](thegoodandthebad-v3.5.md#s-10), [ADR 0002](docs/adr/0002-identity-owns-email.md), tsqr-domain#6, tsqr-domain#2.

This document describes the schema scripts in `tsqr-deploy/infra/` at the date above. The legal bases and retention periods are proposals. The community operator and a legal adviser must confirm them before the implementation issues start.

## 1. Definitions and rules

- **Personal data** is data about an identifiable person.
- **Legal basis** uses the GDPR Art. 6 names: contract, legitimate interest, consent, legal obligation.
- **Erasure** is the irreversible removal or anonymisation of the data. **Soft delete (`DeletedAt`, `DeletedBy`) does not count as erasure**, because it keeps the row and its data.
- **Anonymisation** replaces a value with a fixed placeholder and keeps the row. Counts, fines and reports stay correct.
- Every erasure and every retention run is tenant-scoped (signed `community_id` claim) and permission-gated.
- Today all fields below are plain text. No context has an erasure path.

## 2. Inventory by context

Columns: field, category, legal basis, retention period, erasure path. All values are proposed.

### 2.1 Tool Library

| Field | Category | Legal basis | Retention period | Erasure path |
|---|---|---|---|---|
| `Members.FirstName`, `MiddleName`, `LastName` | Identifier | Contract (membership) | While the Member (Tool Library) is active, and 12 months after the membership ends. Fine records stay while a balance is open. | Anonymise through `EraseMemberCommand` or the retention job. |
| `Members.Age` | Identifier | Contract | As the names | Anonymise (set to null) |
| `Members.Address` | Contact | Contract | As the names | Anonymise |
| `Members.Email` | Contact | Contract | As the names | Anonymise |
| `Members.PhoneNumber` | Contact | Contract | As the names | Anonymise |
| `Members.IdentificationType`, `IdentificationReference` | Identity document | Legitimate interest or legal obligation (open decision 1) | Until the access request is decided, then 30 days | Delete the reference. Column encryption is a requirement of the implementation (S-10). |
| `Members.VerifiedByAdminId` | Link to a person | Legitimate interest | Retention of the Member | Cut the link on erasure of the admin |
| `MemberAccounts.AuthSubject` | Technical link (`sub`) | Legitimate interest | Retention of the Member | Cut the link so the history stays and the person is not identifiable |
| `FineLedgerEntries.RecordedBy`, `MaintenanceRecords.CompletedById` | Link (staff) | Legitimate interest | Retention of the record | Replace with the placeholder when the staff member is erased |
| Loans, reservations (member reference) | Link | Legitimate interest | Retention of the parent record | Member reference points to the anonymised Member |
| `FineLedgerEntries.Reason` | Free text | Legitimate interest | While a balance is open, then as the Member | Redact on erasure |
| Maintenance records: `ReportedById`, `Description` | Link, free text | Legitimate interest | Retention of the Tool record | Cut link, redact text |
| `OutboxMessages.Payload` | Technical | Legitimate interest | See section 3 | Retention job |

### 2.2 Soup Kitchen

| Field | Category | Legal basis | Retention period | Erasure path |
|---|---|---|---|---|
| `Guests.Name` | Identifier | Consent | 90 days after the Event (Soup Kitchen) is Completed or Cancelled | Anonymise through `ErasePersonCommand` or the retention job |
| `Guests.ContactInfo` | Contact | Consent | As `Guests.Name` | Anonymise |
| `Guests.GuestCount` | Not personal alone | Consent | As `Guests.Name` | Kept |
| `Donations.DonorName` | Identifier | Legitimate interest (record of the gift) | 12 months after the donation | Anonymise through `ErasePersonCommand` or the retention job. A donor can ask for earlier erasure. |
| `Donations.Notes` | Free text | Legitimate interest | As `DonorName` | Redact |
| `Volunteers.MemberId`, `VolunteerSubject` | Link (`sub`) | Legitimate interest | Retention of the Event | Cut the link |
| `Volunteers.Notes` | Free text | Legitimate interest | Retention of the Event | Redact |
| `Guests.DeletedBy`, `Donations.DeletedBy`, `Volunteers.DeletedBy` | Link (staff) | Legitimate interest | Retention of the row | Replace with the placeholder |

`Events.Location` is free text about a place and is not personal data.

### 2.3 Autheo

| Field | Category | Legal basis | Retention period | Erasure path |
|---|---|---|---|---|
| `Users.Email` | Contact | Contract | While the account exists | `EraseAccountCommand` deletes or anonymises the user and removes the copy (ADR 0002) |
| `Users.FullName` | Identifier | Contract | While the account exists | As `Email` |
| `Users.PasswordHash` | Credential | Contract | While the account exists | Deleted with the user |
| `Users.LastLoginAt` | Technical | Legitimate interest (security) | While the account exists | Deleted with the user |
| `RefreshTokens.CreatedByIp`, `RevokedByIp` | Technical | Legitimate interest (security) | 30 days after expiry | Retention job; revoke and delete on erasure |
| `PasswordResetTokens` (hashed) | Credential | Contract | 7 days after expiry or use | Retention job |
| `login_attempts.email_key` | Technical | Legitimate interest (security) | Lock window (15 minutes) plus a margin | Retention job |
| `community_memberships` | Link (`sub`) | Contract | While the account exists | Deleted with the user |

### 2.4 Identity

| Field | Category | Legal basis | Retention period | Erasure path |
|---|---|---|---|---|
| `user_profiles.FirstName`, `LastName` | Identifier | Contract | While the account exists | `EraseUserProfileCommand` anonymises the profile |
| `user_profiles.AvatarUrl` | Identifier | Contract | While the account exists | Anonymise, and delete the avatar file on the volume |
| `user_profiles.Bio` | Free text | Consent | While the account exists | Anonymise |
| `user_profiles.LockReason` | Free text | Legitimate interest | 12 months after reinstatement | Redact |
| `LockedBy`, `CreatedBy`, `UpdatedBy`, `DeletedBy` | Link (`sub` or name) | Legitimate interest | Retention of the row | Replace with the placeholder |
| `pending_email_changes.NewEmail` | Contact | Contract | Until confirmed or expired (24 hours) | Retention job |
| `user_roles` | Link (`sub`) | Contract | While the account exists | Deleted with the user |
| `user_roles.AssignedBy` | Link (staff) | Legitimate interest | Retention of the row | Replace with the placeholder |

### 2.5 Support

| Field | Category | Legal basis | Retention period | Erasure path |
|---|---|---|---|---|
| `Tickets.SubmitterEmail` | Contact | Legitimate interest (answer the request) | 24 months after the ticket is Closed | Anonymise through `EraseSubmitterCommand` or the retention job |
| `Tickets.SubmitterMemberId` | Link | Legitimate interest | As `SubmitterEmail` | Cut the link |
| `Tickets.Subject`, `Description`, `Summary` | Free text, may hold personal data | Legitimate interest | As `SubmitterEmail` | An operator redacts on request. The purge removes them. |
| `ContactMessages.Name`, `Email` | Identifier, contact | Legitimate interest | 24 months after receipt | Anonymise |
| `ContactMessages.Message` | Free text, may hold personal data | Legitimate interest | As above | Redact, then purge |
| `Tickets.AssignedTo`, `Tickets.DeletedBy` | Link (staff) | Legitimate interest | Retention of the ticket | Replace with the placeholder |
| `TeamMembers.Name` | Identifier (staff) | Contract | While the person is on the team | Remove when the staff member leaves |

### 2.6 Communities

| Field | Category | Legal basis | Retention period | Erasure path |
|---|---|---|---|---|
| `Communities.ContactEmail` | Contact, may belong to a person | Legitimate interest | While the Community is Active, then 12 months after it is Archived | `EraseCommunityContactCommand` clears the value |
| `Communities.ContactPhone` | Contact, may belong to a person | Legitimate interest | As `ContactEmail` | As `ContactEmail` |

### 2.7 Learning

| Field | Category | Legal basis | Retention period | Erasure path |
|---|---|---|---|---|
| `Decks.OwnerSub`, `Cards.OwnerSub`, `Reviews.OwnerSub` | Link (`sub`) | Contract | While the account exists | `EraseLearnerDataCommand` deletes the decks, cards and reviews |
| `Decks.Name` | Free text | Contract | While the account exists | Delete the deck |
| `Decks.DeletedBy`, `Cards.DeletedBy` | Link (`sub`) | Contract | While the account exists | Deleted with the rows |
| `Cards.Cue`, `ExpectedAnswer` | Free text | Contract | While the account exists | Delete the cards |
| `Reviews.GivenAnswer`, `Confidence`, `ReviewedAt` | Free text, behaviour | Contract | While the account exists | Delete the reviews |

## 3. Technical stores

| Store | Holds | Retention period | Erasure path |
|---|---|---|---|
| `OutboxMessages` (every service) | Event payloads | Processed rows 7 days. Failed rows 30 days. | Retention job |
| RabbitMQ dead-letter queue | Failed event payloads | 30 days | Queue TTL |
| Inbox | Processed message ids only | 30 days | Retention job |
| Application logs | `UserId` only, no email | 30 days | Log rotation |
| Erasure log (each context, owned by that context) | `sub` or a keyed hash of the matching key, community, context, time. No erased data. | At least the backup window plus 30 days (65 days) | Retention job |
| Database backups (`backup` job) | Everything above | 35 days | An erased person returns only if a backup is restored. The restore runbook must re-run the erasure log of every context. |

## 4. Erasure commands

There is one erasure command per context. Each command follows the repository rules: it changes one root aggregate, and the rest follows through domain events in the same transaction. It returns `Result`, it uses `xmin` and returns 409 on conflict, and it is tenant-scoped. Authorisation has two levels:

- Tenant-local data (Tool Library, Soup Kitchen, Support, Learning, Communities) is erased by a caller whose `community_id` claim matches the data and who holds the new permission `privacy.erase` from the `tsqr-common` catalogue, or by the data subject acting on their own `sub`. The target `sub` must have a membership in the caller's community.
- The global account and profile (Autheo, Identity) is erased only by the data subject's own `sub`, or by a caller with the platform-level permission `privacy.erase.global`. Community admins do not hold it.

| Context | Command | Input | Permission | Effect |
|---|---|---|---|---|
| Tool Library | `EraseMemberCommand` | `MemberId` | `privacy.erase` or the member's own `sub` | Anonymises the Member (Tool Library) fields, deletes the identification reference, cuts `MemberAccounts.AuthSubject`. |
| Soup Kitchen | `ErasePersonCommand` | Event id and a Guest or Donation reference | `privacy.erase` | Anonymises the Guest or the Donation `DonorName` inside the Event aggregate. |
| Autheo | `EraseAccountCommand` | `sub` | `privacy.erase.global` or own `sub` | Deletes or anonymises the user, revokes and deletes tokens, removes the email copy. |
| Identity | `EraseUserProfileCommand` | `sub` | `privacy.erase.global` or own `sub` | Anonymises the profile, deletes the avatar file, replaces audit columns, and starts the orchestration. |
| Support | `EraseSubmitterCommand` | Ticket id or submitter email | `privacy.erase` | Anonymises the submitter fields and redacts the free text. |
| Communities | `EraseCommunityContactCommand` | Community id | `privacy.erase` | Clears `ContactEmail` and `ContactPhone`. |
| Learning | `EraseLearnerDataCommand` | `sub` | `privacy.erase` or own `sub` | Deletes the decks, cards and reviews of the user. |

Each command raises a `PersonalDataErased` integration event through the outbox. The event holds the `sub`, the community and, where the data has no `sub`, a keyed hash of the email. It never holds personal data. The bulk commands (`EraseSubmitterCommand` for all tickets of one email, `EraseLearnerDataCommand`) are batch exceptions, like the retention job: they run per aggregate in a loop of transactions and are idempotent.

## 5. Orchestration across contexts

Consumers run the erasure as a system principal. They accept `PersonalDataErased` only from the trusted outbox publisher, through authenticated broker credentials. They validate the `community` field and filter every erasure by it. Each erasure is idempotent and is written to the erasure log.

1. Identity is the authority for the person (ADR 0001 and ADR 0002). It runs `EraseUserProfileCommand` first.
2. Autheo consumes the event and runs `EraseAccountCommand`. This clears the email copy and the tokens.
3. The contexts that hold `sub` (Tool Library, Learning, and the Soup Kitchen volunteer links) consume the event and run their own command.
4. Support matches tickets and contact messages by the keyed email hash in the event, or by `SubmitterMemberId`.
5. Soup Kitchen Guests and Donations and Communities contact data have no `sub`. An operator with `privacy.erase` runs `ErasePersonCommand` or `EraseCommunityContactCommand` on request. They are not part of the automatic step.

The erasure is complete only when every context has confirmed. If a context is down, the event waits in the outbox. The audit trail records who erased, when, and in which context. It does not record the erased data.

## 6. Retention job

Each context runs one scheduled job that applies the periods in section 2. The job works in batches, filters by tenant and is idempotent.

## 7. Open decisions for review

1. Is the legal basis for identification references legitimate interest or legal obligation?
2. Does the Tool Library keep a pseudonymous Member row for fines?
3. Who may request an erasure for a Guest or donor who has no account, and how is the person matched (name and contact are free text)?
4. Do identification references move to a document store?

## 8. Follow-up implementation issues

File these after review. They are not filed yet.

- tsqr-tool-lib: erase a Member and apply retention.
- tsqr-soup-kitchen: erase a Guest or donor and apply retention.
- tsqr-autheo: erase an account and apply retention.
- tsqr-identity: erase a profile and start the orchestration.
- tsqr-support: erase a submitter and apply retention.
- tsqr-communities: erase community contact data.
- tsqr-learning: erase learner data.
- tsqr-common: add the `privacy.erase` permission and the `PersonalDataErased` event.
- tsqr-deploy: set retention for backups, outbox, dead-letter queue and logs.
