# Product Overview

## Vision
Lockdown 403 helps users follow intentional digital-use boundaries through transparent, local-first enforcement.

## Applications
- Windows 11: scheduled gaming access. Game clients may remain open, but game executables must be blocked outside the allowed window.
- Android: application and website restrictions, with essential phone functions preserved.
- iOS: app and website usage limits using Apple's Screen Time capabilities.

## Windows schedule integrity
The daily gaming schedule is configurable, but the schedule for the current local calendar day is immutable. Any edit is saved as a pending schedule and becomes effective at the start of the next local calendar day. This is true even if the user edits before the gaming window starts or after it has ended. A schedule edit can never extend, reopen or otherwise alter today's gaming allowance. The app must show the active schedule separately from the pending schedule and its effective date.

Example: if the gaming window ends at 13:00 on 1 February, a change saved at 14:00 that day cannot reopen games on 1 February. The new schedule starts on 2 February.

## Shared principles
1. Enforcement is independent of the UI.
2. Each platform uses native APIs and has its own implementation.
3. Keep restrictions narrowly scoped.
4. Work offline for core enforcement.
5. Report enforcement failures honestly.
6. Document recovery and platform limitations.
7. Tests and documentation ship with every change.

## Non-goals
No stealth monitoring, credential capture, whole-device lockdown, or claims of absolute tamper-proofing.
