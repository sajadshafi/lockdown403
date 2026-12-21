# Product Requirements

## Global
| ID | Requirement |
|---|---|
| G-001 | Windows, Android and iOS are independent native applications in one monorepo. |
| G-002 | Each platform owns its architecture, storage, enforcement, tests and releases. |
| G-003 | Core enforcement works offline. |
| G-004 | Enforcement continues when the UI is closed. |
| G-005 | Restrictions do not affect unrelated apps or the whole device. |
| G-006 | Development builds remain recoverable and uninstallable. |
| G-007 | Security-sensitive behaviour has tests and documented limitations. |

## Windows MVP
| ID | Requirement |
|---|---|
| WIN-001 | Target Windows 11. |
| WIN-002 | Daily gaming window is configurable; initial example is 09:45 inclusive to 13:00 exclusive, local time. |
| WIN-003 | Outside the active window, registered game executables cannot start. |
| WIN-004 | At the active day's cutoff, running managed games are terminated and new launches denied. |
| WIN-005 | Game clients/launchers remain usable outside the window by default. |
| WIN-006 | An already-open launcher cannot bypass game-executable restrictions. |
| WIN-007 | Unused play time does not carry forward. |
| WIN-008 | The active day's schedule is immutable; no same-day extension, reopening or retroactive adjustment through normal UI. |
| WIN-009 | A saved schedule change creates a pending version that becomes active at the next local calendar day's start. It never changes today's enforcement. |
| WIN-010 | The UI clearly displays the active schedule and any pending schedule with its effective date. |
| WIN-011 | Browsers, IDEs, OBS, communication tools and unrelated apps remain unaffected. |
| WIN-012 | Game identity supports multiple executables and publisher/path/hash metadata; process name alone is insufficient. |
| WIN-013 | Unknown/ambiguous executables are surfaced for review, not silently treated as safe. |
| WIN-014 | Development mode is observe-only unless enforcement is explicitly enabled. |
| WIN-015 | Policy changes are backed up, verified and reversible. |

### Schedule change example
If the active schedule on 1 February ends at 13:00 and the user changes it at 14:00, the new schedule is saved as pending and becomes active on 2 February. The 1 February cutoff remains in force; no game launch is permitted again that day. The same next-day activation rule applies to changes made before the cutoff, preventing any same-day extension or adjustment.

Initial game catalogue: VALORANT, Call of Duty, PUBG, Fortnite and Apex Legends. Catalogue entries must be data-driven and version-aware.

## Android baseline
- Kotlin and Jetpack Compose; Device Owner / DPC direction.
- Ordinary new apps allowed; browser restricted by explicit domain policy.
- All detected games subject to gaming policy.
- Camera, phone and WhatsApp remain available.
- Device Owner and recovery limitations documented.

## iOS baseline
- Swift and SwiftUI; FamilyControls, DeviceActivity and ManagedSettings.
- Individual daily limits: Instagram 60m, YouTube 60m, Facebook 30m.
- Combined budget: 120m/day across those apps (provisional; confirm before implementation).
- First exhausted individual or combined limit applies relevant shields.
- Document Apple's authorization and revocation limits.

## Acceptance
A displayed status is not proof of enforcement. Verify OS-level outcome, restart recovery, failure paths, schedule boundaries and unrelated-app preservation.
