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

## Pending / Known issues

- **🗄️ ARCHIVED (2026-08-10) — no longer in use, uninstall.ps1 ran successfully (confirmed from Ice's terminal output):** the real root cause is that the machine slept on its own (`Sleep Reason: Application API` from the event log) before idle reached 30 minutes every time on the day checked (10 Aug) — so the watcher never got a real trigger even once since it was armed on 30 Jul, even though the scheduled task ran successfully every minute (`LastTaskResult=0`) and the hook/busy-flag mechanism worked correctly at every point checked (diff repo↔runtime identical, hooks complete in settings.json). Things not yet fixed before it was abandoned (in case it is revived): sync with the Windows sleep event instead of relying on the idle counter alone, and the fail-open when the busy-dir is missing (see the last item) is also still unfixed
- **✅ ARMED (2026-07-30) — `dryRun = false` on the real disk** after passing both gates before arming: (1) the watcher advanced on its real trigger every 1 minute (2) the session's busy flag showed up at `%TEMP%\HibernateGuard-busy` and **the scheduled task could see it** = the busy-check works for real, not just inside the overlay. Pause with the desktop shortcut "Hibernate Guard Toggle" or create `paused.flag` in the install dir
- **✅ 2026-07-30 busy flag moved to `%TEMP%\HibernateGuard-busy` (fixed):** testing found that Claude Code hooks write flags to the **sandbox overlay**, just like the old installer — the hook created `9561f7a5….flag` at the exact time the prompt was really fired, but the scheduled task on the real machine saw the busy dir **empty** = the busy-check was completely dead. Fixed by moving the busy dir out of `%LOCALAPPDATA%` (virtualized) to `%TEMP%` (not virtualized — confirmed that the task's `$env:TEMP` and the agent's match: `C:\Users\icebo\AppData\Local\Temp`). **`hibernate-hook.ps1` and `watcher.ps1` must always point to the same path** — fixing only one is not enough
- **⚠️ The #1 cause of "why isn't it hibernating" from now on — flags left by other sessions:** Ice opens several Claude Code sessions at once (5 fresh flags simultaneously when arming). As long as any flag exists = busy = no sleep, which is **correct by design** but looks exactly like it's broken. A session that dies without firing `Stop` can leave a flag lingering for up to 6 hours (`staleFlagHours`). Always check this before debugging anything else:
  ```powershell
  Get-ChildItem "$env:TEMP\HibernateGuard-busy" -Filter *.flag | Select-Object Name,LastWriteTime
  ```
- **⚠️ Unfixed fail-open — a missing busy dir is treated as not busy:** `watcher.ps1:70` (`Test-Busy`) returns `$false` if `$busyDir` does not exist = not busy → continue to hibernate. When the busy dir was inside the install dir the risk was low, but it has now moved to `%TEMP%`, which **Storage Sense / Disk Cleanup can delete**; if it gets deleted while a session is working = sleeping over the work. The window is narrow (the hook recreates the dir every time on `-Action busy`) but it should be fixed so that a "missing dir" counts as busy or logs a warning instead of silently passing through — waiting for Ice's decision
- **A symptom that looks like a bug but isn't — the popup counts 90 s, finishes without disappearing, then counts again:** that is dry-run working correctly (`watcher.ps1` finds `dryRun:true` → logs and `exit 0` without firing `shutdown /h`), then the task fires again the next minute, the conditions are still met → a new popup. If you see this symptom, check `dryRun` in the config before debugging anything else
- Hooks only take effect for Claude Code sessions opened after installation — sessions left open from before installation will not create busy flags
- Background tasks (`run_in_background`) are not counted as busy — by design (accepted)
- **2026-07-20 bug fix:** the old stale-flag cleanup was inside `Test-Busy`, which is only called after idle has passed 30 minutes — if the machine is active all day, flags from crashed/mid-way-closed sessions are never swept at all. Fixed by splitting `Remove-StaleFlags` out to run every pass without waiting for idle (see `watcher.ps1`)
- **Observed in practice:** Ice's machine can have very many `claude.exe` processes running at once (~14 at the time of checking) from various MCPs/scheduled tasks (e.g. the todo→Obsidian sync) — the busy-check blocks hibernate as long as any session has not fired `Stop`, which is correct by design but means hibernate happens less often than expected if background jobs run long overnight
- **✅ 2026-07-29 true root cause (fixed):** the task **never once succeeded** since installation on 20 Jul because `install.ps1` was run through Claude Code's shell tool → the runtime files landed only in the sandbox overlay, **the real disk had only empty folders** (`watcher.log` never even existed for real). Every symptom is explained by this one item: `0x8007010B` = ERROR_DIRECTORY (WorkingDirectory points to a folder that doesn't exist), `0xFFFD0000` = powershell can't open the `-File` script, entries in `watcher.log` were only scattered 5-minute ones (= every manual run), never advancing every 1 minute. Fixed by having the scheduled task itself copy files from the repo → runtime (the task is the only actor that lives on the real machine) → the rule to prevent recurrence is in the `Install rule` section above
- **❌ 2026-07-20 misdiagnosis (superseded — do not believe it):** it was once concluded that "Task Scheduler stopped running processes since 10:08 / it's a session token problem / probably fixable with a reboot" — **entirely wrong**; proven that even after rebooting on 29 Jul 19:00 the same error persisted, and other tasks of the same user (OneDrive/Brave/Zoom) ran successfully with 0x0 throughout; the claim that "conhost ran successfully at 10:08" was a manual run, not the task
- **Limitation of the self-check in `install.ps1`:** it writes the probe result to `%TEMP%` and reads it back from the installing shell — if a later sandbox version also virtualizes `%TEMP%`, it might read the value from the overlay and wrongly report PASS. It currently covers the case actually encountered (overlay only on `%LOCALAPPDATA%`), but to be truly certain the probe task would have to write its result to a path confirmed not to be virtualized
- **The `Microsoft-Windows-TaskScheduler/Operational` log is disabled** (`IsEnabled: False`) — the earlier `wevtutil sl /e:true` did not take (needs admin), so no events were ever collected to look at; to use it for debugging next time, enable it from an elevated admin PowerShell first
