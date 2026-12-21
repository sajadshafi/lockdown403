# Testing Strategy

## Test layers
1. Domain unit tests: schedule boundaries, game classification, policy invariants.
2. Application tests: use-case orchestration, retries, persistence failures and idempotency.
3. Infrastructure integration tests: SQLite migrations, IPC authorization and OS adapter behaviour.
4. Windows system tests: actual application-control policy, process launch/termination and service recovery in disposable VMs.
5. End-to-end tests: UI-to-service flows, onboarding, schedule changes and uninstall.

## Required Windows scenarios
- Before start, exactly at start, just before end, exactly at end.
- Launcher starts outside the window; game launch from launcher is denied.
- Game started during window is terminated at cutoff.
- Child/helper process and alternate executable identity.
- UI closes/crashes; service restarts; machine reboots while locked.
- Clock/time-zone/DST changes and invalid clock state.
- OBS, browsers, IDEs, chat and unrelated processes remain untouched.
- Policy application partially fails; recovery and rollback restore prior state.
- Unknown executable and catalogue update.

## Test safety
Use disposable Windows 11 VMs and snapshots for OS-policy tests. Tests must record pre-state, apply only owned rules, verify outcomes, and clean up even on failure. Unit tests must use fake clocks, not wall-clock sleeps.
