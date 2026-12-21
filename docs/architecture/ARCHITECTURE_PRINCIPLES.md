# Architecture Principles

1. **Native per platform:** no shared runtime across Windows, Android and iOS.
2. **Enforcement separate from presentation:** UI closure or crash must not disable active policy.
3. **Domain isolation:** policy rules and invariants must not depend on UI, OS APIs or persistence.
4. **Explicit boundaries:** isolate OS enforcement, process discovery, clock, storage and IPC behind interfaces.
5. **Small abstractions:** introduce interfaces where a boundary, test seam or replaceable implementation exists; avoid ceremony.
6. **Observable state:** distinguish desired, applied, verified, degraded and failed enforcement states.
7. **Recoverability:** policy changes are transactional where possible, backed up and reversible.
8. **Local-first:** no network dependency in the critical enforcement path.
9. **Security by default:** least privilege, authenticated IPC, input validation and protected storage.
10. **Testability:** deterministic clocks and fake OS adapters for domain/application tests.
