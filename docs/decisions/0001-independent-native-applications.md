# ADR 0001: Independent Native Applications

- Status: Accepted
- Decision: Windows, Android and iOS are separate native applications in one repository.
- Rationale: platform enforcement APIs, security boundaries, lifecycle and distribution differ materially.
- Consequences: share product requirements and engineering principles, but keep platform code, tests, storage and release pipelines separate.
