# HibernateGuard

> **⚠️ ARCHIVED (2026-08-10)** — no longer in use; ran `uninstall.ps1` and removed it from the machine completely (scheduled task, hooks, runtime dir, busy-flag dir). Reason: the machine went to sleep on its own for another reason (`Sleep Reason: Application API` in the event log) before idle reached 30 minutes every time, so the watcher never actually had a chance to trigger since it was armed (30 Jul) — Ice felt it was unusable and decided to stop using it. It is not a bug in the project itself, it just never had a chance to run. The repo is kept as a local archive/reference.
>
> **If it is revived in the future** these must be fixed first: it must handle the case where the machine sleeps by itself (e.g. sync with the Windows power plan idle timeout so it is shorter than/consistent with `idleMinutes`, or hook into the sleep event instead of relying on the idle counter alone) — otherwise the same problem will recur

Automatically hibernates a Windows machine when **Claude Code has finished working** and **there has been no mouse/keyboard use for longer than the set time** — fixes the problem of leaving the computer on all night after dozing off while waiting for Claude to run a long task.

## Hibernate conditions (all must pass)

1. No Claude Code session is currently responding (checked via hook — main turn has ended)
2. Mouse/keyboard idle ≥ 30 minutes (adjustable in `config.json`)
3. Not paused (no `paused.flag`)
4. Passes a 90-second popup countdown (moving the mouse or pressing Cancel = cancel)

## How it works

```
Claude Code hooks                                Task Scheduler (every 1 minute)
  UserPromptSubmit → create <busy>/<sid>.flag      watcher.ps1:
  Stop/SessionEnd  → delete flag                     paused? → skip
                                                     fresh flag exists? → skip
                                                     idle < 30 minutes? → skip
                                                     → popup countdown 90 s
                                                     → re-check → shutdown /h
```

- A flag that lingers for more than 6 hours (session crashed without firing Stop) is considered stale — deleted automatically
- Scripts + log are installed at `%LOCALAPPDATA%\HibernateGuard` (`watcher.log`)
- **The busy flag lives at `%TEMP%\HibernateGuard-busy`**, not in the install folder — see the reason below

### Why busy flags live in `%TEMP%`

The shell tool of an AI agent (Claude Code) runs in a sandbox that **virtualizes writes to `%LOCALAPPDATA%\HibernateGuard`** — files written go into an overlay visible only inside the agent and are not written to the real disk

Claude Code's hooks run in the same sandbox. When tested on 2026-07-30, the hook did create the flag (`9561f7a5….flag` written at the exact time the prompt was fired), but the scheduled task running on the real machine saw the busy dir as **empty** → the busy-check was completely dead; if it had been armed in that state, the machine would have hibernated on top of Claude while it was running a long task

`%TEMP%` is not virtualized (proven: files the agent writes to `%TEMP%` can be read and run by the scheduled task), so the busy dir was moved here — both the hook and the watcher must always point to the same path (`hibernate-hook.ps1` and `watcher.ps1`)

## Install

```powershell
.\install.ps1
```

No admin rights needed. The installer will:
- copy the scripts to `%LOCALAPPDATA%\HibernateGuard`
- install the scheduled task `HibernateGuard` (runs every 1 minute, hidden window)
- add hooks to `~/.claude/settings.json` (backed up at `settings.json.hibernateguard.bak` — hooks only take effect for new sessions)
- create the desktop shortcut **"Hibernate Guard Toggle"** for pause/resume
- warn if hibernate is turned off on the machine (`powercfg /hibernate on` as admin to enable it)

> **The default is DRY-RUN** — the system logs "would hibernate" but does not actually do it. Test until satisfied, then change `dryRun: false` in `%LOCALAPPDATA%\HibernateGuard\config.json`

## Config (`config.json`)

| key | default | meaning |
|---|---|---|
| `idleMinutes` | 30 | how many idle minutes before hibernating is considered |
| `countdownSeconds` | 90 | countdown time in the popup before actually hibernating |
| `staleFlagHours` | 6 | a busy flag older than this is considered stale (session crash) |
| `dryRun` | true | `true` = log only, do not actually hibernate |

Edit the config at `%LOCALAPPDATA%\HibernateGuard\config.json` (takes effect on the next check immediately, nothing needs restarting)

## Testing (built-in test switches)

```powershell
# simulate 1 hour of idle + 5 s countdown (dry-run) — the popup really shows up, but only logs
powershell -File "$env:LOCALAPPDATA\HibernateGuard\watcher.ps1" -SimulateIdleSeconds 3600 -CountdownOverrideSeconds 5
```

## Uninstall

```powershell
.\uninstall.ps1
```

Removes the task + hooks + shortcut + the entire install folder

## Known limitations

- Claude Code background tasks (`run_in_background`) that keep running after the main turn ends are not counted as busy — by design, 30 minutes of idle is enough for them to finish
- The hook adds ~0.3–0.5 s latency when submitting a prompt (powershell startup)
- If Claude hangs waiting for a permission approval midway, the flag lingers until `staleFlagHours` elapses
