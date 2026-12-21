# Testing Strategy

## Test layers
1. Domain unit tests: schedule boundaries, game classification, policy invariants.
2. Application tests: use-case orchestration, retries, persistence failures and idempotency.
3. Infrastructure integration tests: SQLite migrations, IPC authorization and OS adapter behaviour.
4. Windows system tests: actual application-control policy, process launch/termination and service recovery in disposable VMs.
5. End-to-end tests: UI-to-service flows, onboarding, schedule changes and uninstall.

## Required Windows scenarios
- Before start, exactly at start, just before end, exactly at end.
- Edit schedule before today's start, during today's allowed window, exactly at cutoff and after cutoff: every edit is pending for tomorrow; today's effective schedule and enforcement do not change.
- Multiple edits on one day: latest pending version wins; earlier pending version is superseded and today's active version remains unchanged.
- Attempt to backdate, set an effective date of today, activate pending settings through IPC, or tamper with persisted schedule state: reject or safely reconcile; never unlock today.
- Restart UI/service and reboot before pending activation: preserve the active and pending versions.
- Restart/reboot on the pending effective date: activate exactly once and reconcile OS enforcement before reporting status.
- Time-zone, DST, sleep/resume and system-clock changes: no same-day unlock or extension.
- Launcher starts outside the window; game launch from launcher is denied.
- Game started during window is terminated at cutoff.
- Child/helper process and alternate executable identity.
- UI closes/crashes; service restarts; machine reboots while locked.
- OBS, browsers, IDEs, chat and unrelated processes remain untouched.
- Policy application partially fails; recovery and rollback restore prior state.
- Unknown executable and catalogue update.

## Test safety
Use disposable Windows 11 VMs and snapshots for OS-policy tests. Tests must record pre-state, apply only owned rules, verify outcomes, and clean up even on failure. Unit tests must use fake clocks, not wall-clock sleeps.
