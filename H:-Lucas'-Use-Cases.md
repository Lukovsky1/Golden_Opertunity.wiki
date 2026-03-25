# **Admin Changing User Password**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Admin

**Stakeholders and Interests:**

- Admin: Wants to use the system to be able to efficiently change passwords of the given user.

- User: Wants to be able to have their password changed in a quick manner.

**Preconditions:**

- The system is operational.

- The Admin is authenticated.

- The User account exists.

- A password reset has been requested or authorized.

**Success Guarantee/Postconditions:**

- The User’s password credential is replaced with a new system-generated temporary credential.

- The previous password is invalidated.

- The User account is marked as requiring a password update upon next login.

- The system records the password reset event.

**Main Success Scenario:**

1. Admin initiates a password reset for a specific User account.

1. System validates that the User account exists.

1. System generates a temporary password.

1. System replaces the existing password with the temporary password.

1. System marks the account as requiring password update at next login.

1. System records the reset action.

**Extensions:**

1a. User account does not exist:

1. System rejects the password reset request.

1. System notifies Admin that the account does not exist.

**Special Requirements:**

The process shouldn’t take more than a few minutes to complete.





# **Guest Modify Reservation Use Case Before Check-In**
## Use Case
**Scope:** Website

**Level:** User-Goal

**Primary Actor:** Guest

**StakeHolders and Interests:**

- Guest: Wants to change dates/room details when allowed without losing the reservation.

- Hotel: Wants accurate availability, correct billing/charges, and minimal disputes.

**Preconditions:**

* Guest is authenticated.

* Guest has an existing Reservation in a modifiable status (before check-in / not locked).

* Reservation belongs to the Guest.

Success Guarantee/Postconditions:

* Reservation is updated with the approved new details (e.g., dates, room type).

* Availability / inventory is updated to reflect the change (old allocation released, new allocation reserved/held).

* Pricing is recalculated and stored (updated totals/fees/taxes as applicable).

* Any required billing adjustment is recorded (charge/refund balance due).

* A ModificationLog/Audit record is created capturing what changed and when.

**Main Success Scenario:**

1. Guest requests to modify a specific Reservation by providing the new desired details.

1. System verifies the Reservation is eligible for modification (status/time rules).

1. System checks availability for the requested new dates/room details.

1. System calculates the updated price and any resulting balance due/refund.

1. Guest confirms the modification using the updated quote.

1. System updates the Reservation to the new details.

1. System updates availability/allocation to match the new Reservation.

1. System records billing adjustments (if any).

1. System logs the modification.

**Extensions:**

1a. Guest not authenticated

* System rejects the request and requires authentication.

* After authentication, Guest may retry Step 1.

3a. Requested dates/room not available

* System rejects the modification and provides available alternatives (dates/room options).

* Guest either submits a new request (back to Step 1) or abandons the change.

5a. Guest does not confirm

* System does not apply any Reservation changes.

* (Optional) System expires the quote after a time limit.

8a. Billing adjustment fails (payment/refund)

* System does not finalize the modification or marks it as “Pending Payment Adjustment” 

* System notifies Guest to retry or update payment method.

**Special Requirements:**

* Modifications are blocked once check-in begins (Reservation becomes locked).

* All modifications must be logged (who/what/when).




# **User Logging In**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** User (Guest, Clerk, or Admin)

**Stakeholders and Interests:**

* User: Wants secure, fast access to features (reservations, admin tools, clerk tools).

* Hotel/Business: Wants secure authentication and correct role-based access.

* Security/Audit: Needs login attempts tracked to detect abuse. (thinking too deeply we don’t need to have this but it would be cool).

**Preconditions:**

* System is operational.

* User account exists.

* User account is active.

**Success Guarantee/Postconditions:**

* An authenticated Session is created and associated with the User.

* The User’s role is identified and stored in the session context.

* A LoginAudit record is created for the attempt (success).

* The User’s failed-attempt counter is reset (if our domain tracks it).

**Main Success Scenario:**

1. User requests authentication by providing credentials (email/username and password).

1. System verifies the credentials match an active User account.

1. System creates an authenticated session for the User.

1. System establishes the User’s authorization context (role/permissions).

1. System records a successful login event.

Extensions:

2a. Credentials invalid

1. System records a failed login attempt.

1. System increments the User’s failed-attempt counter (if applicable).

1. System rejects authentication.

2b. Account locked/disabled

1. System rejects authentication.

1. System records the failed attempt and reason (locked/disabled).

2c. Too many failed attempts

1. System locks the account for a defined period or until unlocked (per business rule).

1. System records the lock event.

1a. User selects “Forgot password”

1. This triggers a separate use case: Reset Password.

**Special Requirements:**

* Authorization must be role-based (Guest vs Clerk vs Admin).

* All authentication attempts must be logged (success/failure).

* Account lockout policy enforced after repeated failures (if we want to implement this).