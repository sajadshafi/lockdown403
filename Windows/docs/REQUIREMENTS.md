# Windows Requirements

## Scope
Windows 11 desktop application, local-first, daily gaming policy. Do not lock down the entire PC.

## Gaming schedule
The schedule is configurable by the user. The initial example is 09:45 inclusive to 13:00 exclusive, local time; this is not a permanent hard-coded time.

**Strict schedule-change rule:** the schedule governing the current local calendar day is immutable. Any schedule edit is saved as a pending schedule version and becomes active at the start of the next local calendar day. This applies whether the edit is made before or after today's cutoff. In particular, if today's cutoff was 13:00 and the user edits the schedule at 14:00 on 1 February, the edit takes effect on 2 February only. It cannot reopen or extend 1 February.

- Before today's active start: registered games denied.
- During today's active window: registered games allowed.
- At today's active end: deny new game launches and terminate managed running games.
- After today's active end: games remain denied until the next day's active window; editing settings cannot change this.
- No carryover; unused time expires at the end of the active window.
- UI shows active schedule, pending schedule and the exact date the pending schedule becomes effective.

## Games and clients
Game clients such as Steam, Riot Client, Battle.net, Epic Games Launcher and Xbox app may open outside the window. Their ability to launch a game must not bypass enforcement. Game executable identities must support multiple binaries, publisher, path and optional hash; process name alone is insufficient. Unknown/ambiguous processes are surfaced for review.

Initial game catalogue: VALORANT, Call of Duty, PUBG, Fortnite, Apex Legends. Catalogue is data-driven and must be maintained as games update.

## Preserve normal PC use
Browsers, IDEs, OBS, communication tools, Windows shell and unrelated apps remain unaffected. Do not terminate launcher processes by default.

## Recovery
Development mode defaults to observe-only. Production policy is backed up, verified, and reversible. Uninstall removes only Lockdown 403-owned policy.
