# ADR 0002: Windows Game Enforcement Scope

- Status: Accepted for MVP scope; enforcement mechanism remains a validation gate.
- Decision: game clients/launchers may stay open outside the allowed gaming window, but registered game executables must not launch. Running games are terminated at cutoff.
- Rationale: blocking a launcher is not equivalent to preventing gameplay and would unnecessarily block updates/account access.
- Consequences: process termination alone is insufficient. Prove an OS-level execution-control mechanism that blocks launch before execution and preserves unrelated apps. If no supported mechanism meets requirements, revise the design rather than claim equivalent protection.
