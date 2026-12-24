# ADR 0002: Identity owns the email, and Autheo keeps a copy from events

- **Status:** Proposed
- **Date:** 2026-12-24
- **Related:** [ADR 0001](0001-iam-authority.md), tsqr-autheo#25, tsqr-communities#30

## Context

Two services share the email of a user, and the split is not clean.

- `autheo` owns the email. It is in `Users.Email`, with a unique constraint. Sign-in and password reset use it.
- `identity` runs the email change. It sends the confirmation link and checks it. It does not store the current email of a user.
- After the confirmation, `identity` calls `POST /api/auth/change-email` on `autheo`. The call is synchronous. If `autheo` is down, the change fails.
- `autheo` does not check who owns the new address. It trusts the caller. So the endpoint needs its own service credential, and the gateway must block it (tsqr-autheo#25).

The two contexts have different jobs. `identity` knows who a person is. `autheo` checks that a person is who they claim to be.

The messaging parts are not ready for this:

- Only the Tool Library is connected to RabbitMQ.
- `autheo` has an inbox and two handlers for community membership. No service publishes these events, and `autheo` is not connected to the broker.
- `identity` has no outbox and no messaging.
- All services would share one RabbitMQ user.

## Decision drivers

- Each fact about a user has one owner.
- A user can always sign in with exactly one known email.
- No service can change the login email of a user without the confirmation.
- Fewer internal endpoints and fewer secrets.

## Options considered

| Criterion | A. Keep the call | B. `autheo` owns the whole change | C. `identity` owns the email and publishes an event |
|---|---|---|---|
| Owner of the email | `autheo` | `autheo` | `identity` |
| Internal endpoint and credential | Needed | Not needed | Not needed |
| `autheo` is down | The change fails | The change fails | The change works. `autheo` catches up later |
| Old email after the change | Stops at once | Stops at once | Works until `autheo` handles the event |
| Duplicate email | One check | One check | Two stores, so a rare conflict is possible |
| Effort | None | Low | High. Needs messaging in two services |
| Fit with the domain | Weak | Medium. Profile data stays split | Strong |

Option B is the cheapest way to remove the internal endpoint. We prefer C because the email describes the person, and because the same path can carry the name and other profile data later.

## Decision

1. `identity` owns the email. It stores the email of each user, with a unique constraint on the normalised value.
2. `autheo` owns the password, the tokens and the failed sign-in counter. It never shares them. A password hash never goes into an event.
3. `autheo` keeps a copy of the email, only to find the account at sign-in and to send a password reset. It changes the copy only from an event.
4. Registration stays in `autheo`. It publishes `UserRegistered`, and `identity` stores the email and the name.
5. After the confirmation, `identity` publishes `UserEmailChanged`. `autheo` updates its copy.
6. The endpoint `change-email` and the identity credential of tsqr-autheo#25 go away. The gateway credential stays, because the token exchange needs an answer at once.

ADR 0001 does not change. `autheo` still asks `identity` for the role grants at token issue. A removed role or a suspension must take effect at the next token, so it must not wait for an event.

## Events

| Event | Producer | Consumer | Fields |
|---|---|---|---|
| `UserRegistered` | `autheo` | `identity` | UserId, Email, FullName |
| `UserEmailChanged` | `identity` | `autheo` | UserId, NewEmail, EmailVersion |
| `UserEmailChangeRejected` | `autheo` | `identity` | UserId, RejectedEmail, EmailVersion |

- The producer writes the event to its outbox in the same transaction as the change.
- The consumer uses its inbox, so a repeated event has no second effect.
- `EmailVersion` grows by one with each change. `autheo` ignores an event with a version that is not newer than its copy. So a late event cannot bring back an old email.
- Events hold personal data. Logs show the `UserId` only. The retention of the outbox and of the dead-letter queue belongs in the inventory of #6.

## The new flow

```mermaid
sequenceDiagram
  participant U as User
  participant ID as Identity
  participant MQ as RabbitMQ
  participant AU as Autheo
  U->>ID: Ask for a new email
  ID->>ID: Check that no other user has it
  ID-->>U: Confirmation link to the new address
  U->>ID: Confirm
  ID->>ID: Save the email and the outbox row in one transaction
  ID-->>U: Changed. Sign-in follows in a moment
  ID->>MQ: UserEmailChanged
  MQ->>AU: UserEmailChanged
  AU->>AU: Check the inbox and the version, then update the copy
```

## Risks and answers

**Two users take the same email at the same time.** A person signs up with an address in `autheo`, and at the same moment another user confirms a change to it in `identity`. The events cross. `autheo` finds the address taken, keeps the old email and publishes `UserEmailChangeRejected`. `identity` restores the old email and tells the user. In the other direction, `identity` finds the address of a new sign-up taken. It stores the profile without an email and reports the user for review. Nobody loses the account.

**The old email works for a while.** Usually this is seconds. If the broker or `autheo` is down, it lasts until they are back. The user interface says that sign-in follows in a moment. Monitoring must alert on old outbox rows and on messages in the dead-letter queue.

**A false event takes over an account.** Whoever can publish `UserEmailChanged` can change a login email and then reset the password. With one shared broker user, this would bring back finding S-9. So each service gets its own RabbitMQ user before this event goes live, and only `identity` may publish `UserEmailChanged`. This is a precondition, not a later improvement.

## Order of work

Each step is a separate issue. The system works after each step.

1. `tsqr-deploy`: one RabbitMQ user for each service, with permissions for its own events only.
2. `autheo`: connect the consumer and add an outbox. tsqr-communities#30 needs the consumer too.
3. `identity`: connect to RabbitMQ, add an inbox and an outbox, and add the email column.
4. `autheo` publishes `UserRegistered`. A one-time job publishes it for each existing user. The job can run again without harm. Compare the emails in both services before step 5.
5. `identity` publishes `UserEmailChanged`, and `autheo` handles it. In the same release, `identity` stops the direct call.
6. Remove `change-email`, the identity credential and the gateway rule for the endpoint.

## Consequences

**Good**

- The email has one owner. `identity` can show and search it without a call to `autheo`.
- An email change does not need `autheo` to be up.
- One internal endpoint and one secret less.
- The membership events of tsqr-communities#30 can use the same consumer.

**Bad**

- The email is in two databases. An erasure of personal data must clear both.
- Sign-in follows the change with a delay.
- A rare conflict needs its own event and its own message to the user.
- The broker becomes part of the sign-in path for changed emails, so it needs monitoring.

## Open questions

1. Must a new user confirm the email at registration? Today registration does not check it, so a person can sign up with the address of someone else and block it.
2. Must the old address get a message when the email changes? It would warn the owner of a stolen account.
3. Does registration move to `identity` later? Then one service checks every email, and the conflict above cannot happen. It costs a larger change of the sign-up flow.
4. Does the name follow the same path? The `name` claim comes from `autheo` today, and a name change in `identity` never reaches it.

## Documents to update when this is accepted

- `domain-driven-design.md`: the context map in section 3 (it says that Autheo owns the email), and sections 7 and 8.
- `guide/03-sign-in-and-access.md` and `guide/06-events-and-messaging.md`.
- `tsqr-autheo/docs/JWT-CONTRACT.md`: the email-change flow.

## Sources

- `domain-driven-design.md`, sections 3, 7, 8 and 12, and `guide/06-events-and-messaging.md`.
- [`thegoodandthebad-v3.5.md`](../../thegoodandthebad-v3.5.md): S-9 and S-10.
- Code on `develop`, read on 2026-12-24: `RegisterHandler`, `ChangeEmailHandler` and `Program.cs` in `tsqr-autheo`; `ChangeEmailCommandHandler` and the SQL of `user_profiles` in `tsqr-identity`; `docker-compose.yml` in `tsqr-deploy`.

The ownership split, the events and the order of work are design decisions of this ADR.
