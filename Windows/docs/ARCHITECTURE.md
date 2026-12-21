# Windows Architecture

## Proposed solution
- Lockdown403.Desktop: WPF + MVVM; dashboard and settings only.
- Lockdown403.Domain: pure schedule, game identity and policy models.
- Lockdown403.Application: use cases and orchestration.
- Lockdown403.Infrastructure: SQLite, Windows APIs, process discovery, enforcement adapters, clock and IPC.
- Lockdown403.Service: .NET Worker Service / Windows Service; authoritative enforcement host.
- Lockdown403.Contracts: versioned IPC DTOs.
- Tests: unit, integration and Windows system suites.

## Boundaries
Domain must not reference WPF, Windows APIs or persistence. Service owns enforcement; UI closure cannot disable policy. Use Named Pipes with explicit ACLs, caller verification, authorization, bounded messages and versioned contracts. Store policy and audit data in SQLite under protected ProgramData.

## Core abstractions
IGamingPolicyEngine, IScheduleVersionService, IGameCatalogue, IExecutableIdentityResolver, IGameProcessMonitor, IGameProcessTerminator, IGameExecutionPolicy, IPolicyRepository, IClock, ITimeZoneProvider, IEnforcementAudit, IRecoveryManager.

## Schedule persistence model
Persist immutable schedule versions rather than updating the current row in place. A version includes its window, time-zone identifier, creation timestamp, effective local date, and status (Pending/Active/Superseded). The application layer validates edits and assigns the next local calendar day as effective date. At day rollover/startup, the service atomically activates the pending version for that date, then evaluates enforcement. Repeated activation is idempotent. The service, not the UI, is authoritative.

Use abstractions at OS, persistence and external boundaries; avoid needless interfaces around simple in-memory domain logic.

## Startup reconciliation
Validate configuration, load persisted schedule versions, activate any version whose effective date has arrived, evaluate current local schedule, reconcile OS policy, enumerate managed processes, terminate prohibited running games, verify actual enforcement, then publish health. Shutdown must not silently remove active production policy.
