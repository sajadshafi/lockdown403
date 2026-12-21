# Windows Test Matrix

| Area | Scenario | Expected result |
|---|---|---|
| Schedule | Before start | Game denied |
| Schedule | Exactly at start | Game allowed |
| Schedule | Just before end | Game allowed |
| Schedule | Exactly at end | Game denied |
| Schedule edit | Edit before today's cutoff | Pending version effective next local day; today's policy unchanged |
| Schedule edit | Edit after today's cutoff (e.g. 14:00 after 13:00 end) | Pending version effective next local day; today's lock remains |
| Schedule edit | Repeated edits on same day | Latest pending version wins; none affects today |
| Schedule edit | UI attempts to backdate or activate pending version today | Rejected by application/service |
| Schedule edit | Service restart before pending effective date | Pending version preserved |
| Schedule edit | Service restart on/after effective date | Pending version activated once, atomically |
| Schedule edit | Time-zone/DST/day-boundary change | Effective local date resolved by documented policy; no same-day unlock |
| Launcher | Open launcher outside window | Launcher remains usable |
| Launcher | Launch game from open launcher outside window | Game launch denied |
| Cutoff | Game running at active end | Game terminated |
| Restart | Service restarts while locked | Deny policy reconciled |
| Reboot | Machine boots outside window | Game remains denied |
| Bypass | Helper/child executable starts game | Still denied |
| Identity | Renamed/alternate game binary | Correct classification or explicit unknown state |
| Scope | OBS/browser/IDE/chat running | Unaffected |
| Failure | Policy application fails | Degraded/failed state and recovery |
| Rollback | Remove app | Only owned policy removed; previous state restored |

Unit tests use fake clocks and deterministic schedulers. OS policy tests run in disposable Windows 11 VMs with snapshots and cleanup guarantees.
