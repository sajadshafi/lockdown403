# Threat Model and Security Boundaries

## Windows assets
- Integrity of game-execution policy.
- Correct schedule and game catalogue.
- Availability of Windows and unrelated applications.
- Integrity of recovery and uninstall paths.

## In-scope threats
- Closing/crashing the UI.
- Launching games through an already-open launcher.
- Restarting games after cutoff.
- Normal reboot and service recovery.
- Corrupt configuration and partial policy application.
- Alternate launchers, helper processes and renamed executables.

## Partially mitigated
Clock manipulation, administrator-level service stopping, policy edits and executable relocation require OS-level controls and dedicated validation.

## Not absolutely preventable in MVP
A local administrator or person with physical access may remove/alter software, boot external media, modify the disk offline, reinstall the OS or change firmware/boot settings. Do not describe the product as tamper-proof.

## Security requirements
- Dedicated service with minimum necessary privileges.
- ACL-protected IPC; authenticate caller and authorize each command.
- Protected configuration and audit storage.
- Back up pre-existing OS policy; modify only Lockdown 403-owned rules.
- Verify applied policy independently.
- Expose degraded/failed states honestly.
- Recovery must not depend on the desktop UI.
- Fail-closed behaviour, if used, must be narrowly scoped to managed game executables.
