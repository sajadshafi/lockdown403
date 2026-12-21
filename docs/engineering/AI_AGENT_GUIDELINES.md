# AI Agent Guidelines

## Mandatory workflow
1. Read the root README and all relevant global/platform documentation.
2. Confirm target platform and requirement IDs; do not edit another platform without request.
3. Inspect existing code and git status before changing anything.
4. Propose a concise implementation plan and identify security-sensitive assumptions.
5. Implement the smallest coherent vertical slice.
6. Add tests with the code, including negative and boundary cases.
7. Run formatting, analyzers, builds and relevant test suites.
8. Update documentation and decision records.
9. Review the diff for unrelated changes, secrets, unsafe defaults and missing tests.
10. Report files changed, decisions, commands/results, limitations and follow-up risks.

## Hard rules
- Do not invent OS capabilities or claim enforcement without a working proof and test.
- Do not replace OS-level launch prevention with process polling while claiming equivalent protection.
- Do not change schedule/security defaults without an approved requirement/ADR update.
- The active schedule for the current local calendar day is immutable. Every schedule edit must be queued for the next local calendar day, even if made before today's start or after today's cutoff.
- Never allow a schedule edit, UI command, IPC request, restart, clock change or time-zone change to reopen or extend the current day's gaming window.
- Keep schedule versions immutable and auditable. A new edit supersedes any earlier pending edit, but never mutates today's active version.
- The enforcement service is authoritative; never rely on UI-only restrictions to enforce next-day activation.
- Do not silently weaken enforcement to make tests pass.
- Do not run global policy experiments on the developer's daily machine.
- Never leave a system-wide policy installed after a failed test; verify cleanup.
- Do not add dependencies or abstractions without explaining why.
- If docs conflict or a requirement is ambiguous, stop and ask rather than guessing.

## Completion report
Include summary, requirement IDs, architecture impact, test commands/results, docs updated, known limitations and rollback instructions.
