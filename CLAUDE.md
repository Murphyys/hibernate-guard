# Claude Instructions — hibernate-guard

Rules specific to this project (shared rules are in `dev/CLAUDE.md` + `~/.claude/CLAUDE.md`)

## What you need to know before editing code

- **PowerShell 5.1 only** — do not use ternary, `??`, `?.`, pipeline chain `&&`/`||`
- The real runtime lives at `%LOCALAPPDATA%\HibernateGuard` — after editing code in the repo you must re-run `install.ps1` for it to take effect (except `config.json`, which the installer does not overwrite)
- `install.ps1`/`uninstall.ps1` touch `~/.claude/settings.json` — when changing this logic be careful not to overwrite other hooks (there is an Obsidian git-push hook in `Stop`)
- Test the watcher with `-SimulateIdleSeconds` + `-CountdownOverrideSeconds` (see README)
- The scheduled task is named `HibernateGuard` — `-MultipleInstances IgnoreNew` is important, do not remove it (prevents overlapping instances during the countdown)

## Install rule — never install through an AI agent's shell tool ⚠️

`install.ps1` **must be run only from Ice's real PowerShell window** — do not let Claude Code (or any other agent) run it through its own shell tool

Claude Code's shell tool runs in a sandbox with a **filesystem overlay**: files copied to `%LOCALAPPDATA%\HibernateGuard` are visible only from the tool session's point of view and **are not written to the real disk**, while `Register-ScheduledTask` goes to the real Task Scheduler service → you get a task pointing at files that don't actually exist, silently with no error

How to check whether it is really installed (always check from outside the sandbox):

```powershell
Get-ChildItem "$env:LOCALAPPDATA\HibernateGuard"   # must show watcher.ps1 / config.json / busy\
Get-ScheduledTaskInfo -TaskName HibernateGuard     # LastTaskResult must be 0
Get-Content "$env:LOCALAPPDATA\HibernateGuard\watcher.log" -Tail 5   # must have entries advancing in real time
```

`install.ps1` has a **post-install self-check** (step 6) that fires a temporary task to check whether Task Scheduler really sees `watcher.ps1` — if it shows FAIL it means the install is running from a sandbox, so run it from a real PowerShell

### If editing the scripts from inside Claude Code — deploy **both sides** ⚠️

The runtime has 2 views that don't match, and different components read different sides:

| Who runs | Reads from | How to deploy |
|---|---|---|
| `watcher.ps1` (Task Scheduler) | **real disk** | have the scheduled task copy repo → runtime |
| `hibernate-hook.ps1` (Claude Code hooks) | **sandbox overlay** | copy with the normal shell tool |

Found on 2026-07-30: the new hook was deployed to the real disk but the hook still wrote the old path, because the overlay was still shadowing the old script (1164 bytes dated 20 Jul) — **fixing one side is not enough, you must always overwrite both** or the two will silently be different versions

## Credentials & access

> What this project holds or uses, by name only (never values). Revoke from the last column. Every Murphyys repo can also be read (and have issues opened) by the dashboard's fine-grained PAT `hermes-dashboard` — see hermes-jobs. Adding or removing a secret → update this table in the same commit.

None — `config.json` holds only timings. Archived 2026-08-10.

## Pending / Known issues

_Nothing pending._

## Gotchas

> Permanent rules and caveats moved out of Pending on 2026-11-26: they never close, so they don't belong on the dashboard's pending list.

- **✅ 2026-07-29 true root cause (fixed):** the task **never once succeeded** since installation on 20 Jul because `install.ps1` was run through Claude Code's shell tool → the runtime files landed only in the sandbox overlay, **the real disk had only empty folders** (`watcher.log` never even existed for real). Every symptom is explained by this one item: `0x8007010B` = ERROR_DIRECTORY (WorkingDirectory points to a folder that doesn't exist), `0xFFFD0000` = powershell can't open the `-File` script, entries in `watcher.log` were only scattered 5-minute ones (= every manual run), never advancing every 1 minute. Fixed by having the scheduled task itself copy files from the repo → runtime (the task is the only actor that lives on the real machine) → the rule to prevent recurrence is in the `Install rule` section above
- **❌ 2026-07-20 misdiagnosis (superseded — do not believe it):** it was once concluded that "Task Scheduler stopped running processes since 10:08 / it's a session token problem / probably fixable with a reboot" — **entirely wrong**; proven that even after rebooting on 29 Jul 19:00 the same error persisted, and other tasks of the same user (OneDrive/Brave/Zoom) ran successfully with 0x0 throughout; the claim that "conhost ran successfully at 10:08" was a manual run, not the task

