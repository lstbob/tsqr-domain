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

- `autheo` and `identity` have an SMTP client, but the Compose stack has no SMTP settings. They send no email and only log an error.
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
4. The registration form has no password. The user gets a link by email and sets the password in `autheo`. The link also confirms the email. Then `autheo` publishes `AccountConfirmed`.
5. The registration starts in `autheo` and moves to `identity` at the end. See the section Registration.
6. After the confirmation of a new email, `identity` publishes `UserEmailChanged`. `autheo` updates its copy.
7. When the email changes, `identity` sends a message to the old address.
8. The name follows the same path with `UserNameChanged`. Then the `name` claim follows the profile.
9. The endpoint `change-email` and the identity credential of tsqr-autheo#25 go away. The gateway credential stays, because the token exchange needs an answer at once.

ADR 0001 does not change. `autheo` still asks `identity` for the role grants at token issue. A removed role or a suspension must take effect at the next token, so it must not wait for an event.

## Events

| Event | Producer | Consumer | Fields |
|---|---|---|---|
| `AccountConfirmed` | `autheo` | `identity` | UserId, Email, FullName |
| `UserRegistered` | `identity` | `autheo` | UserId, Email, FullName. Used when the registration is in `identity` |
| `UserEmailChanged` | `identity` | `autheo` | UserId, NewEmail, EmailVersion |
| `UserNameChanged` | `identity` | `autheo` | UserId, FullName, NameVersion |
| `UserEmailChangeRejected` | `autheo` | `identity` | UserId, RejectedEmail, EmailVersion |

- The producer writes the event to its outbox in the same transaction as the change.
- The consumer uses its inbox, so a repeated event has no second effect.
- `EmailVersion` grows by one with each change. `autheo` ignores an event with a version that is not newer than its copy. So a late event cannot bring back an old email.
- No event holds a password, a password hash or a link token.
- Events hold personal data. Logs show the `UserId` only. The retention of the outbox and of the dead-letter queue belongs in the inventory of #6.

## The new email change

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

**Two users take the same email at the same time.** Until stage 2, a person confirms a registration in `autheo`, and at the same moment another user confirms a change to it in `identity`. The events cross. `autheo` finds the address taken, keeps the old email and publishes `UserEmailChangeRejected`. `identity` restores the old email and tells the user. In the other direction, `identity` finds the address of a new user taken. It stores the profile without an email and reports the user for review. Nobody loses the account.

**The old email works for a while.** Usually this is seconds. If the broker or `autheo` is down, it lasts until they are back. The user interface says that sign-in follows in a moment. Monitoring must alert on old outbox rows and on messages in the dead-letter queue.

**A false event takes over an account.** Whoever can publish `UserEmailChanged` can change a login email and then reset the password. With one shared broker user, this would bring back finding S-9. So each service gets its own RabbitMQ user before this event goes live, and only `identity` may publish `UserEmailChanged`. This is a precondition, not a later improvement.

## Registration

The user sets the password from a link, not in the form. One email confirms the address and sets the password. Only `autheo` sees the password. It never goes through `identity` or the broker.

We build it in two stages. Stage 2 keeps the link, the page and the password step of stage 1.

**Stage 1: the registration is in `autheo`.** It does not need the broker, so it can ship first.

```mermaid
sequenceDiagram
  participant U as User
  participant AU as Autheo
  participant M as SMTP provider
  U->>AU: Register with the name and the email
  AU->>AU: Create an unconfirmed account without a usable password
  AU->>M: Link with a single-use token
  M-->>U: Email
  U->>AU: Open the link and set the password
  AU->>AU: Confirm the email and save the password hash
  U->>AU: Sign in
```

**Stage 2: the registration is in `identity`.** `identity` owns the person, so it takes the name and the email. The delay of the event is hidden behind the delivery of the email.

```mermaid
sequenceDiagram
  participant U as User
  participant ID as Identity
  participant MQ as RabbitMQ
  participant AU as Autheo
  participant M as SMTP provider
  U->>ID: Register with the name and the email
  ID->>ID: Check that the email is free and save an unconfirmed user
  ID->>MQ: UserRegistered
  MQ->>AU: UserRegistered
  AU->>AU: Create an account without a usable password
  AU->>M: Link with a single-use token
  M-->>U: Email
  U->>AU: Open the link and set the password
  AU->>MQ: AccountConfirmed
  MQ->>ID: AccountConfirmed
```

Rules:

- The link is valid for 24 hours and works once. It uses the same token type as the password reset. A request for a password reset sends a new link.
- An unconfirmed user cannot sign in. After 24 hours the address is free again, so nobody can block the address of someone else.
- The answer is the same for a known and an unknown address. A known address gets an email that says that the account exists.
- Existing users stay confirmed.

We do not use a direct call from `identity` to store the password. It would need both services at the same moment, a failure between the two writes leaves half a user, and `identity` would see the password.

## Sending email

Both services have the class `SmtpEmailSender`. It uses `System.Net.Mail.SmtpClient`. It needs these settings: host, port, user name, password and sender address.

- **Provider.** A person chooses an SMTP provider. Any provider with SMTP and STARTTLS on port 587 works. The SMTP password is a secret and stays in `.env` or in the secret store of the cloud provider.
- **Sender.** The default `no-reply@townssquare.local` is not a real domain. The sender needs a domain that we own, with the DNS records SPF and DKIM. Without them, the email goes to spam.
- **Tests.** The e2e stack gets a mail catcher. It accepts each email and shows it over HTTP, so a test can read the link. The normal stack does not get it.
- **Failure.** In stage 1, the user can ask for the link again. In stage 2, the broker delivers the event again until the email is sent, and then moves it to the dead-letter queue.
- **Logs.** `SmtpEmailSender` logs the address today. It must log the `UserId` only.
- **Library.** Microsoft recommends MailKit for new code. The current client is enough for this plan. We change it only if a provider needs a feature that it lacks.

A shared Notifications service is not part of this ADR. `domain-driven-design.md` section 12 plans it. The two services can hand over their emails to it later.

## Order of work

The system works after each step. The issues name what blocks them.

| Step | Work | Issues |
|---|---|---|
| 1 | Make email work: SMTP provider, a mail catcher for the e2e tests, and the missing pages | tsqr-deploy#223, tsqr-ui#32 |
| 2 | Registration without a password, stage 1 | tsqr-autheo#95, tsqr-ui#33 |
| 3 | One RabbitMQ user for each service | tsqr-deploy#224 |
| 4 | Connect `autheo` and `identity` to the broker, and store the email in `identity` | tsqr-autheo#96, tsqr-identity#78 |
| 5 | Publish `AccountConfirmed`, also for the existing users. Compare the emails in both services | tsqr-autheo#97 |
| 6 | `autheo` handles the events of `identity`, then `identity` publishes `UserEmailChanged` and stops the direct call | tsqr-autheo#98, tsqr-identity#79 |
| 7 | Remove the endpoint and the identity credential | tsqr-autheo#99, tsqr-deploy#225 |
| 8 | Publish `UserNameChanged` | tsqr-identity#80 |
| 9 | Registration in `identity`, stage 2 | tsqr-identity#81, tsqr-autheo#100, tsqr-gateway#89 |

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
- Registration needs a working SMTP provider. Without it, no new user can sign in.
- The user sets the password after the email, not in the form.

Status of the decision: decided, not yet implemented. `domain-driven-design.md` and the guide describe the code of today and link to this ADR. tsqr-autheo#99 updates `JWT-CONTRACT.md`.

## Sources

- `domain-driven-design.md`, sections 3, 7, 8 and 12, and `guide/06-events-and-messaging.md`.
- [`thegoodandthebad-v3.5.md`](../../thegoodandthebad-v3.5.md): S-9 and S-10.
- Code on `develop`, read on 2026-12-24: `RegisterHandler`, `LoggingEmailSender`, `ChangeEmailHandler` and `Program.cs` in `tsqr-autheo`; `ChangeEmailCommandHandler` and the SQL of `user_profiles` in `tsqr-identity`; `docker-compose.yml` in `tsqr-deploy`; the `app` folder of `tsqr-ui`.

The ownership split, the events and the order of work are design decisions of this ADR.
