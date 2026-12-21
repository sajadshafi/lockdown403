# Windows Requirements

## Scope
Windows 11 desktop application, local-first, daily gaming policy. Do not lock down the entire PC.

## Gaming schedule
Baseline in this document: 09:45 inclusive to 13:00 exclusive, local time. This is provisional and must be confirmed before release; earlier discussion also specified 10:00–13:00.
- Before 09:45: registered games denied.
- 09:45–12:59: registered games allowed.
- At 13:00: deny new game launches and terminate managed running games.
- No carryover; today's expired window cannot be reopened through normal UI.

## Games and clients
Game clients such as Steam, Riot Client, Battle.net, Epic Games Launcher and Xbox app may open outside the window. Their ability to launch a game must not bypass enforcement. Game executable identities must support multiple binaries, publisher, path and optional hash; process name alone is insufficient. Unknown/ambiguous processes are surfaced for review.

Initial game catalogue: VALORANT, Call of Duty, PUBG, Fortnite, Apex Legends. Catalogue is data-driven and must be maintained as games update.

## Preserve normal PC use
Browsers, IDEs, OBS, communication tools, Windows shell and unrelated apps remain unaffected. Do not terminate launcher processes by default.

## Recovery
Development mode defaults to observe-only. Production policy is backed up, verified, and reversible. Uninstall removes only Lockdown 403-owned policy.
