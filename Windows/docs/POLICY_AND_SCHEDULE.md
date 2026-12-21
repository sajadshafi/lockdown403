# Policy and Schedule

## Daily window
Provisional baseline: 09:45–13:00 local time. Earlier user discussion specified 10:00–13:00; confirm the final value before release. Start is inclusive, end is exclusive.

## State model
- Locked: game execution denied.
- Allowed: game execution permitted.
- Transitioning: policy change in progress; not reported as verified.
- Degraded: one or more enforcement checks failed.
- Failed: enforcement could not be established or verified.

Desired state and observed OS state must be stored separately.

## Cutoff sequence
At 13:00: persist transition intent, apply execution-deny policy, verify policy, enumerate and terminate managed game processes, reconcile repeated launch attempts, then record audit outcome. A failure must be visible; never show "locked" without verification.

## Time handling
Persist UTC timestamps and configured time-zone ID. Define and test daylight-saving transitions, system clock changes, time-zone changes, sleep/resume, missed timer events and reboot reconciliation. Use an injectable clock in tests.
