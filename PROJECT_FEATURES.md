# Account requirements

**Status · Specified**
This document consolidates Team Alpha’s original requirements for the proposed Smart Farm Solar Platform. Each scenario below illustrates an acceptance check for a future build.

## Roles

| Role | Self-registration | Sign-in, reset, profile and alerts |
| --- | --- | --- |
| Farm owner | Yes | Yes |
| Government authority | Yes | Yes |
| Energy grid operator | Yes | Yes |
| Investor | Yes | Yes |
| Administrator | Outside the specified scope | Yes |
| Maintenance team | Yes | Yes |

Administrator provisioning is an open design decision. The five self-registration roles come from the original account creation request.

## T-01 Sign in

The system must verify the submitted credentials against stored account records. A valid sign-in opens the dashboard. Invalid credentials result in an error. The response time target is under two seconds.

**Acceptance example** — A registered grid operator signs in with valid credentials and reaches the dashboard. With invalid credentials, the operator stays signed out and receives an error.

## T-02 Create an account

The system must check all required fields and require a unique email address. Passwords must contain at least eight characters and match the confirmation field. Registration should finish within 30 seconds and open the dashboard.

**Acceptance example** — A farm owner enters two different passwords. Registration stays incomplete until the entries match and all other fields pass validation.

## T-03 Reset a password

The system must validate the email address and check whether it belongs to an account. For a registered address, send a secure, time-limited reset link within 30 seconds. A valid link allows a new password of at least eight characters. After a successful change, redirect the user to the sign-in page.

**Acceptance example** — A maintenance team member opens an expired link. The password remains unchanged. A valid link lets the member complete the reset.

## T-04 Edit a profile

The system must allow users to update editable profile fields, validate changes before saving, display the saved values immediately and confirm the update.

**Acceptance example** — An investor saves a valid change. The profile displays the new value and a confirmation. A later invalid edit leaves the saved value intact.

## T-05 Receive notifications

The system should display each notification within two seconds of the triggering event. Each alert has a category of information, warning or critical.

**Acceptance example** — A warning appears with the correct category. A future test should measure elapsed time from the event to the rendered notification.

## Decisions before implementation

- Define which profile fields each role can edit and who provisions administrators.
- Specify the reset-link lifetime, single-use policy and consistent responses that protect account privacy.
- Review password policy, abuse controls and access rules before building authentication.
- Define the test environment, load and measurement points before reporting performance.

See the [original draft](https://github.com/faysal-mohammad/smart-farm-solar-platform-team-alpha/blob/3eba08f9684465317bbb767aeb6a008dac11a45d/PROJECT_FEATURES.md) and [individual reviews](README.md#team-contributions) for provenance.
