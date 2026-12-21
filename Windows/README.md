# Lockdown 403 — Windows

Windows 11 is the first implementation target.

The core requirement is to allow game clients/launchers to remain open outside the gaming window while preventing managed game executables from launching. At cutoff, already-running managed games are terminated. Unrelated applications remain usable.

The daily schedule is configurable, but today's schedule cannot be edited. Every schedule change becomes active tomorrow, never today. This prevents changing settings to extend or reopen the current day's gaming session.

Read [Windows documentation](docs/README.md) before implementation. The enforcement mechanism is a proof-of-concept gate: process polling alone is not sufficient to guarantee launch prevention.

Technology direction: C#/.NET, WPF + MVVM, Windows Service, SQLite, ACL-protected Named Pipes and Windows-native application-control APIs. Exact SDK and enforcement mechanism must be validated before implementation.
