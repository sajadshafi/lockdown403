# Engineering Standards

## Quality bar
- Use supported LTS toolchains; pin SDK/tool versions and document upgrades.
- Nullable reference types and analyzers enabled where supported.
- Treat warnings as errors in CI, with documented exceptions.
- Prefer clear, intention-revealing names and small cohesive types.
- Keep methods focused; avoid hidden side effects and service-locator patterns.
- No magic values: centralize policy constants and validate configuration.
- Do not swallow exceptions. Log structured context without secrets.
- Use async APIs for I/O; pass CancellationToken through long-running operations.
- Dispose resources deterministically.
- No credentials, personal data or machine-specific paths in source control.
- Dependencies must be justified, pinned and reviewed for licensing/security.

## Architecture
- Read platform architecture docs before coding.
- Keep domain code free of framework/OS/database dependencies.
- Use dependency injection at composition roots.
- Keep UI thin; use cases own application behaviour.
- Avoid CQRS/MediatR unless a future approved ADR explicitly justifies it.

## Tests
- Add or update tests in the same change as production code.
- Cover happy paths, boundaries, invalid input, failures, retries, restart and security bypass cases.
- No timing-dependent sleeps in unit tests; use fake clocks and deterministic schedulers.
- Integration tests must isolate machine state and clean up reliably.
- Never run destructive OS enforcement tests on a primary workstation.

## Documentation and delivery
- Update requirements, architecture, decisions and runbooks when behaviour changes.
- Every change references requirement IDs where applicable.
- CI must build, test, lint/analyze and validate documentation links.
- PRs include rationale, risks, test evidence, migration/rollback notes and screenshots for UI changes.
