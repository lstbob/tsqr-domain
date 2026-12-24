# ADR 0002: Identity owns the email, and Autheo keeps a copy from events

- **Status:** Accepted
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

Email does not work end to end either:

- The Compose stack has no SMTP settings, so `autheo` and `identity` send no email. They only log an error.
- The links in the emails open pages that `tsqr-ui` does not have.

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
4. Registration stays in `autheo` for now. A new user confirms the email before the first sign-in. After the confirmation, `autheo` publishes `UserRegistered`, and `identity` stores the email and the name.
5. After the confirmation, `identity` publishes `UserEmailChanged`. `autheo` updates its copy.
6. When the email changes, `identity` sends a message to the old address.
7. The name follows the same path with `UserNameChanged`. Then the `name` claim follows the profile.
8. The endpoint `change-email` and the identity credential of tsqr-autheo#25 go away. The gateway credential stays, because the token exchange needs an answer at once.

ADR 0001 does not change. `autheo` still asks `identity` for the role grants at token issue. A removed role or a suspension must take effect at the next token, so it must not wait for an event.

## Events

| Event | Producer | Consumer | Fields |
|---|---|---|---|
| `UserRegistered` | `autheo` | `identity` | UserId, Email, FullName |
| `UserEmailChanged` | `identity` | `autheo` | UserId, NewEmail, EmailVersion |
| `UserNameChanged` | `identity` | `autheo` | UserId, FullName, NameVersion |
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
  ID-->>U: Message to the old address
  ID->>MQ: UserEmailChanged
  MQ->>AU: UserEmailChanged
  AU->>AU: Check the inbox and the version, then update the copy
```

## Risks and answers

**Two users take the same email at the same time.** A person confirms a registration in `autheo`, and at the same moment another user confirms a change to it in `identity`. The events cross. `autheo` finds the address taken, keeps the old email and publishes `UserEmailChangeRejected`. `identity` restores the old email and tells the user. In the other direction, `identity` finds the address of a new user taken. It stores the profile without an email and reports the user for review. Nobody loses the account.

**The old email works for a while.** Usually this is seconds. If the broker or `autheo` is down, it lasts until they are back. The user interface says that sign-in follows in a moment. Monitoring must alert on old outbox rows and on messages in the dead-letter queue.

**A false event takes over an account.** Whoever can publish `UserEmailChanged` can change a login email and then reset the password. With one shared broker user, this would bring back finding S-9. So each service gets its own RabbitMQ user before this event goes live, and only `identity` may publish `UserEmailChanged`. This is a precondition, not a later improvement.

## Order of work

The system works after each step. The issues name what blocks them.

| Step | Work | Issues |
|---|---|---|
| 1 | Make email work: SMTP, a mail catcher for the e2e tests, and the missing pages | tsqr-deploy#223, tsqr-ui#32 |
| 2 | Confirm the email at registration | tsqr-gateway#88, tsqr-ui#33, tsqr-autheo#95 |
| 3 | One RabbitMQ user for each service | tsqr-deploy#224 |
| 4 | Connect `autheo` and `identity` to the broker, and store the email in `identity` | tsqr-autheo#96, tsqr-identity#78 |
| 5 | Publish `UserRegistered`, also for the existing users. Compare the emails in both services | tsqr-autheo#97 |
| 6 | `autheo` handles the events of `identity`, then `identity` publishes `UserEmailChanged` and stops the direct call | tsqr-autheo#98, tsqr-identity#79 |
| 7 | Remove the endpoint and the identity credential | tsqr-autheo#99, tsqr-deploy#225 |
| 8 | Publish `UserNameChanged` | tsqr-identity#80 |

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

## Later: registration in Identity

`identity` is the better place for the registration, because it owns the person. We do not move it now. The move must not send a password through `identity` or through the broker. A direct call that stores the password in `autheo` would also need both services at the same moment, and a failure between the two writes leaves half a user.

The confirmation email solves this, because the user waits for it anyway:

1. The user gives the name and the email to `identity`. It stores them and publishes `UserRegistered`.
2. `autheo` creates an account without a password and sends a link with a single-use token. The password reset works in the same way today.
3. The user opens the link and sets the password in `autheo`. The link also proves that the user owns the address.

One email confirms the address and sets the password. No service except `autheo` sees the password. The delay of the event is hidden behind the delivery of the email. The unique check is then in one service, so the conflict of two stores cannot happen for a registration.

The cost: the user chooses the password after the email, not in the form. If the broker is down, the email comes later.

Status of the decision: decided, not yet implemented. `domain-driven-design.md` and the guide describe the code of today and link to this ADR. tsqr-autheo#99 updates `JWT-CONTRACT.md`.

## Sources

- `domain-driven-design.md`, sections 3, 7, 8 and 12, and `guide/06-events-and-messaging.md`.
- [`thegoodandthebad-v3.5.md`](../../thegoodandthebad-v3.5.md): S-9 and S-10.
- Code on `develop`, read on 2026-12-24: `RegisterHandler`, `LoggingEmailSender`, `ChangeEmailHandler` and `Program.cs` in `tsqr-autheo`; `ChangeEmailCommandHandler` and the SQL of `user_profiles` in `tsqr-identity`; `docker-compose.yml` in `tsqr-deploy`; the `app` folder of `tsqr-ui`.

The ownership split, the events and the order of work are design decisions of this ADR.
