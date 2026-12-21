# ADR 0003: Immutable Daily Schedule with Next-Day Activation

- Status: Accepted
- Scope: Windows MVP schedule policy
- Related requirements: WIN-008, WIN-009, WIN-010

## Context

A user must be able to configure the daily gaming window, but must not be able to manipulate the current day's remaining allowance by editing the schedule. For example, if the gaming window ends at 13:00 on 1 February, changing the end time to 15:00 at 14:00 must not reopen games that day.

Allowing edits only after cutoff would still permit changes before cutoff that extend the current session. Therefore, the rule applies to every edit, regardless of when it is made.

## Decision

The schedule governing a local calendar day is immutable for that entire day.

- Any schedule edit is stored as a pending schedule version.
- Its effective date is the next local calendar day, never today.
- This applies to edits made before the gaming window starts, while it is open, exactly at cutoff, or after cutoff.
- A pending schedule may be replaced by a newer pending version on the same day. The newest pending version wins for tomorrow; today's active schedule remains unchanged.
- The service is authoritative and validates the effective date. UI restrictions alone are insufficient.
- Schedule versions are immutable and auditable; do not update today's active version in place.
- At the next local day boundary/startup, the service activates the pending version atomically and idempotently before evaluating the new day's enforcement.
- The UI displays the active schedule, pending schedule, and pending effective date.

## Example

Active schedule on 1 February: 09:45–13:00.

At 14:00 on 1 February, the user changes the schedule to 10:00–15:00.

- 1 February remains locked after 13:00.
- The change is pending and cannot reopen games on 1 February.
- 10:00–15:00 becomes the active window on 2 February.

The same next-day rule applies if the user makes the change at 11:00 while the gaming window is open.

## Implementation consequences

- Persist schedule versions with window, time-zone identifier, created-at timestamp, effective local date, status and audit metadata.
- Pending edits supersede older pending edits but never mutate the active schedule for today.
- Reject attempts to backdate a schedule, assign today's effective date, or activate a pending version early.
- Reconcile active and pending versions after service restart and machine reboot.
- Treat clock and time-zone manipulation as security-relevant. A system time change must not cause same-day activation or unlock. The configured schedule time zone and day-boundary policy must be explicit and tested.
- Unit tests use an injectable clock. Integration/system tests cover service restart, reboot, DST, time-zone changes and persistence tampering.

## Rationale

This rule is simple to explain and removes the temptation to extend today's gaming window through settings. It also makes the policy deterministic: a schedule change is always a plan for tomorrow, never a way to renegotiate today.
