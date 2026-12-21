# Development and Recovery

## Development default
Debug/development builds are observe-only. OS enforcement is disabled unless explicitly enabled by a deliberate developer action. The app remains uninstallable and test schedules can be simulated.

## Production activation
Before applying any system policy:
1. Capture current relevant OS policy state.
2. Validate the intended Lockdown 403 rules.
3. Persist a recovery snapshot.
4. Apply only owned rules.
5. Verify actual OS state.
6. Record an audit event and expose health.

## Recovery
Recovery must work without the desktop UI. Provide documented service stop, owned-policy removal, restoration of prior state and database backup/reset procedures. Never delete or reset unrelated OS application-control policies.

## Failure handling
If policy application partially fails, attempt rollback and report degraded/failed status. Do not silently fall back to process polling while claiming launch prevention. Test recovery in disposable VMs.
