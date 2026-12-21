# Policy and Schedule

## Schedule configuration
The daily gaming window is configurable; the initial example is 09:45–13:00 local time. Start is inclusive and end is exclusive. It is not hard-coded into the enforcement engine.

## Immutable current-day policy and next-day activation
A schedule version is selected for each local calendar day. Once a day begins, that day's schedule version cannot be changed through normal UI or IPC. Every edit creates a pending version with an effective date of the next local calendar day.

Example: on 1 February, the active window ends at 13:00. A change saved at 14:00 on 1 February is pending and becomes active on 2 February. It does not reopen the game window on 1 February. The same rule applies to changes made before cutoff: they also wait until the next day, so a user cannot extend today's session by editing settings.

The UI must show:
- Active schedule and the date it applies to.
- Pending schedule, if any.
- Effective date of the pending schedule.
- Confirmation that today's policy cannot be changed.

Persist immutable, versioned schedule records with created-at time, effective local date, time-zone identifier, and audit metadata. Do not overwrite the active schedule in place. A pending edit may be replaced by another pending edit before activation; the newest saved pending version becomes effective next day. Activation must be atomic and idempotent.

## State model
- Locked: game execution denied.
- Allowed: game execution permitted.
- Transitioning: policy change in progress; not reported as verified.
- Degraded: one or more enforcement checks failed.
- Failed: enforcement could not be established or verified.

Desired state and observed OS state must be stored separately.

## Cutoff sequence
At the active schedule's end: persist transition intent, apply execution-deny policy, verify policy, enumerate and terminate managed game processes, reconcile repeated launch attempts, then record audit outcome. A failure must be visible; never show "locked" without verification.

## Time handling
Persist UTC timestamps and configured time-zone ID, plus local effective date for schedule versioning. Define and test daylight-saving transitions, system clock changes, time-zone changes, sleep/resume, missed timer events and reboot reconciliation. Use an injectable clock in tests. A day boundary is determined in the configured schedule time zone, not by UTC midnight.
