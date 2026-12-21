# Windows Enforcement Design

## Required two-layer behaviour
1. **Execution prevention:** an OS-level application-control mechanism must deny a managed game before it runs outside the window. Runtime polling alone is not sufficient.
2. **Runtime reconciliation:** detect already-running managed games at cutoff, terminate them, and reconcile after service start/reboot.

## Candidate investigation
Evaluate Windows-supported application-control mechanisms (including AppLocker and Windows Defender Application Control / App Control for Business) against exact Windows 11 editions and policies. Do not assume feature availability or dynamic update behaviour; verify against current Microsoft documentation and a disposable VM.

## Proof-of-concept acceptance gates
- Steam/Riot/Battle.net/Epic/Xbox clients can remain open.
- Game launch from an already-open client is denied outside the window.
- Game launch is permitted inside the window.
- Existing game process is terminated at cutoff.
- Transition applies without reboot if required by product behaviour.
- Browser, IDE, OBS, chat, shell and unrelated applications are unaffected.
- Reboot/service restart re-establishes correct policy.
- Rollback restores prior policy and does not erase unrelated rules.

## Safety
Never overwrite global policy blindly. Record existing state, apply only owned rules, verify outcome and test rollback. If no supported mechanism meets the gates, stop and revise requirements; do not claim process-kill polling provides equivalent protection.
