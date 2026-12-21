# Windows Documentation Index

Windows 11 is the first implementation target. Read in order:
1. REQUIREMENTS.md
2. ARCHITECTURE.md
3. ENFORCEMENT_DESIGN.md
4. POLICY_AND_SCHEDULE.md
5. DEVELOPMENT_AND_RECOVERY.md
6. TEST_MATRIX.md
7. IMPLEMENTATION_PLAN.md

The application must keep game clients usable outside the gaming window while preventing game executables from starting. The schedule for today is immutable: all schedule changes are queued for the next local calendar day. See POLICY_AND_SCHEDULE.md and ADR 0003 for the exact rule.

Enforcement mechanism is not approved until proven on supported Windows 11 editions in a disposable VM.
