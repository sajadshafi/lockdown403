# Windows Implementation Plan

## Phase 0 — platform and enforcement research
Confirm Windows 11 edition matrix and current Microsoft-supported application-control capabilities. Build a disposable-VM PoC for dynamic allow/deny transitions and rollback. No production architecture lock until launch prevention is demonstrated.

## Phase 1 — solution foundation
Create solution/projects, pin SDK, enable nullable/analyzers, CI build/test, structured logging, configuration and dependency injection.

## Phase 2 — domain and policy engine
Implement schedule evaluation, immutable policy snapshots, game identity models, classification states and deterministic tests. Implement schedule-version rules: today's active schedule cannot be edited; all edits become pending for the next local calendar day; only the latest pending version is activated; no command or restart may bypass the effective date.

## Phase 3 — persistence and service
Add SQLite migrations and immutable schedule-version persistence, including active/pending/superseded states, effective local date, time-zone ID and audit metadata. Add Windows Service lifecycle, health reporting, audit events, atomic/idempotent next-day activation and startup reconciliation.

## Phase 4 — enforcement adapter
Implement the validated OS policy adapter and process monitor/terminator. Test only in disposable VMs; verify unrelated apps remain usable.

## Phase 5 — IPC and desktop UI
Add secured versioned Named Pipe contracts, WPF dashboard, game catalogue and settings. UI must not become the enforcement authority. Show the current active schedule, pending schedule, effective date and an explanation that changes cannot affect today.

## Phase 6 — hardening and release
Run full test matrix, recovery/uninstall tests, installer signing/release checks, threat-model review and documentation audit.

Each phase requires tests and documentation before proceeding.
