# Support and admin users

This page shows who can do each task, why a member cannot borrow, what an error means and why a user cannot sign in.

## 1. Who can do what

Each task needs one permission. A role has a set of permissions. Admin has all permissions, so Admin appears in every row.

| Task | Permission | Roles with the permission |
|---|---|---|
| Register a member | `members.register` | LocationCoordinator, Admin |
| Approve or deny an access request | `members.manage` | Admin |
| Verify, suspend, ban or reinstate a member | `members.manage` | Admin |
| Link a user account to a member | `members.manage` | Admin |
| Register a tool | `tools.manage` | LocationCoordinator, Admin |
| Lend a tool | `tools.borrow` or `tools.operate` | Regular, Repairman, LocationCoordinator, Admin |
| Take a return | `tools.operate` or `loans.manage` | Repairman, LocationCoordinator, Admin |
| Mark a tool for repair, or complete the repair | `tools.operate` | Repairman, LocationCoordinator, Admin |
| Mark a tool lost | `tools.operate` or `tools.manage` | Repairman, LocationCoordinator, Admin |
| Renew a loan | `loans.manage` | Admin |
| Mark a loan not returned | `loans.manage` | Admin |
| Pay or waive a fine | `loans.manage` | Admin |
| Confirm a pickup | `reservations.self-service` (the route checks this permission; the catalogue permission `reservations.confirm-pickup` is not used by a route yet) | Regular, Repairman, LocationCoordinator, Admin |
| Complete a reservation | `reservations.complete` | LocationCoordinator, Admin |
| Create, activate or cancel a reservation | `reservations.self-service` | Regular, Repairman, LocationCoordinator, Admin |
| Manage a community | `communities.manage` | LocationCoordinator, Admin |
| Manage the soup kitchen | `soupkitchen.manage` | LocationCoordinator, Admin |
| Handle support tickets | `support.manage` | LocationCoordinator, Admin |


Some tool actions also need ownership. A caller acts only on their own loans and reservations, unless the caller has a staff permission.

## 2. A member cannot borrow: checklist

Check each item. A failed item stops the loan.

1. Is the member verified? A member must be verified. An Admin runs the verify action.
2. Is the member status Active? A suspended member needs the reinstate action (Admin). Reinstate works only from Suspended, so a banned member cannot be reinstated.
3. Is the outstanding fine balance 50.00 or less? If not, an Admin pays or waives the fine.
4. Does the member have an overdue active loan? Return the tool to end the loan.
5. Is the item reserved for another member, under maintenance or lost? A reserved item waits for the queue. An item under maintenance needs the repair completed. A lost item cannot be loaned.
6. Does the user have the `tools.borrow` permission? The Regular role has it.
7. Is the user account linked to a member? An Admin runs the link-account action.
8. Is the user signed in to a community? Without a `community_id` claim, every service returns 403.

## 3. Error messages and what they mean

| HTTP | Meaning | Usual cause | What to do |
|---|---|---|---|
| 401 | Not signed in, or the token expired | The session ended | Sign in again. The refresh token can renew the session. |
| 403 "A valid community_id claim is required" | The user has no community membership | No row in `community_memberships` | Add the membership in autheo `community_memberships`. |
| 403 (other message) | The user lacks a permission, or is not the owner of the loan or reservation | Role or ownership rule | Check the role in section 1. Use a staff permission for another person's record. |
| 404 | Not found, or the record is in another community | The tenant rule hides other communities | Check the community of the user and the record. |
| 409 | Concurrency conflict (`xmin` row version) | Another change happened first | Reload the data and try again. |
| 422 or 400 | Validation error or domain rule | The input breaks a rule | Read the message. For example: "Member has an outstanding fine balance above 50.00." |
| 429 | Rate limit at the gateway, or account lockout | Too many requests, or 5 failed sign-ins | Wait. After 5 failed sign-ins, wait 15 minutes. |

## 4. A user cannot sign in: checklist

Check each item in order.

1. Is the account locked? Five failed sign-ins within 15 minutes lock the account for 15 minutes. Wait 15 minutes. The failure count is in the `login_attempts` table.
2. Does the new password have at least 12 characters? The password policy needs 12 characters at least. A password reset must follow the same rule.
3. Did the user reset the password? A reset revokes the refresh tokens. The user must sign in again.
4. Does the user sign in but get 403 on every page? The user has no community membership. Use the decision tree in section 5.

## 5. 403 on every page: decision tree

```mermaid
flowchart TD
  A["403 on every page"] --> B{"Is community_id in the token?"}
  B -- "No" --> C["Add a community membership in autheo community_memberships"]
  B -- "Yes" --> D{"Does the user have the permission for the page?"}
  D -- "No" --> E["Check the role and its permissions in section 1"]
  D -- "Yes" --> F{"Is the user the owner of the loan or reservation?"}
  F -- "No" --> G["A staff permission is needed to act on that record"]
  F -- "Yes" --> H["Read the error message in section 3"]
```

Previous: [Data and operations](07-data-and-operations.md). Next: [Glossary](09-glossary.md).

## Sources

- tsqr-common: `src/TSQR.Common/Authorization/Permissions.cs`, `RolePermissions.cs`. Pull requests #47, #61, #64, #67, #70, #74, #77.
- tsqr-tool-lib: `src/TSQR.ToolLibrary.Domain/Aggregates/`, `src/TSQR.ToolLibrary.WebApi/` controllers. Pull requests #100, #103, #112, #116, #128, #131, #144, #150, #155, #158, #161, #162.
- tsqr-autheo: `src/TSQR.Autheo.WebApi/Controllers/AuthController.cs`, `CommunityMembershipStore.cs`, `AccountLockoutOptions.cs`. Pull requests #49, #69, #78, #86, #87.
- tsqr-gateway: `appsettings.json`. Pull requests #55, #58, #68.
- Not from a source: the order of the checklists and the wording of the "what to do" column.
- Checked against the code on `develop` on 2026-12-21.
