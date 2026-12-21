# Lockdown 403

**No extensions. No negotiations.**

Lockdown 403 is a local-first digital-discipline product with three independent native applications:

- **Windows 11:** game-executable enforcement while game clients can remain open.
- **Android:** app and website restrictions using Android-native device-management APIs.
- **iOS:** app and website limits using Apple's Screen Time frameworks.

Each platform owns its implementation, architecture, persistence, enforcement, tests, and release process. Share product principles and documentation, not a cross-platform runtime.

## Repository structure

```text
/
├── docs/                 # Global product, architecture, engineering and security docs
├── Windows/              # First implementation target
│   ├── docs/
│   ├── src/
│   ├── tests/
│   └── installer/
├── Android/
│   └── docs/
└── iOS/
    └── docs/
```

## Windows MVP baseline

- Daily gaming window: **09:45–13:00**, local time.
- Games are denied outside the window and permitted inside it.
- At 13:00, managed running games are terminated and new launches denied.
- Game clients/launchers may remain open outside the window by default.
- An already-open launcher must not be able to start a game outside the window.
- Unrelated applications and normal PC use remain available.
- Development mode must remain recoverable and uninstallable.

## Start here

1. [Global product requirements](docs/PRODUCT_REQUIREMENTS.md)
2. [Engineering standards](docs/ENGINEERING_STANDARDS.md)
3. [AI agent guidelines](docs/AI_AGENT_GUIDELINES.md)
4. [Windows specification](Windows/docs/README.md)
5. [Windows architecture](Windows/docs/ARCHITECTURE.md)
6. [Windows enforcement design](Windows/docs/ENFORCEMENT_DESIGN.md)
7. [Windows implementation plan](Windows/docs/IMPLEMENTATION_PLAN.md)

## Status

Specification-first repository. Production enforcement code has not started. The Windows application-control mechanism is a proof-of-concept gate: do not claim reliable launch prevention until it is demonstrated on supported Windows 11 editions, including scheduled transitions without reboot.
