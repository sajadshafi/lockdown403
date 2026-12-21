# Windows Test Matrix

| Area | Scenario | Expected result |
|---|---|---|
| Schedule | Before start | Game denied |
| Schedule | Exactly at start | Game allowed |
| Schedule | Just before end | Game allowed |
| Schedule | Exactly at end | Game denied |
| Launcher | Open launcher outside window | Launcher remains usable |
| Launcher | Launch game from open launcher outside window | Game launch denied |
| Cutoff | Game running at 13:00 | Game terminated |
| Restart | Service restarts while locked | Deny policy reconciled |
| Reboot | Machine boots outside window | Game remains denied |
| Bypass | Helper/child executable starts game | Still denied |
| Identity | Renamed/alternate game binary | Correct classification or explicit unknown state |
| Scope | OBS/browser/IDE/chat running | Unaffected |
| Failure | Policy application fails | Degraded/failed state and recovery |
| Rollback | Remove app | Only owned policy removed; previous state restored |
| Time | DST/time-zone/clock change | Documented deterministic policy outcome |

Unit tests use fake clocks and deterministic schedulers. OS policy tests run in disposable Windows 11 VMs with snapshots and cleanup guarantees.
