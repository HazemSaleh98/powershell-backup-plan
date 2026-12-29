# PowerShell Backup Plan Generator

Describe a backup job in a web form and get a ready-to-run PowerShell script: robocopy copy, restore-point retention, logging, error handling and a Task Scheduler registration block.

**Live:** https://hazemsaleh98.github.io/powershell-backup-plan/

## What it generates

- A documented `.ps1` with a real `param()` block, a `-DryRun` switch, timestamped logging, robocopy exit-code handling (0–7 are copy states, 8 and above are failures) and a non-zero exit code on failure so Task Scheduler reports the run.
- **Three modes:** versioned snapshots (`robocopy /E` into `yyyy-MM-dd_HHmm` folders), mirror (`robocopy /MIR`), or one `.zip` per run (`Compress-Archive`).
- **Retention:** keeps the newest N restore points and deletes the rest; in zip mode a restore point is a whole run, so the archives of one run are kept or removed together.
- **Schedule:** daily or weekly, at a chosen time, registered as a SYSTEM task with highest privileges, `StartWhenAvailable` and a restart policy.
- **Plan summary tab:** what the job does step by step, the retention behaviour and the things to check before scheduling it.

## Verification

The generated script was checked with the PowerShell 7.4 parser in all three modes and run with `-DryRun` against test folders; the zip mode was also run for real against a folder of old archives to confirm that retention keeps the configured number of restore points.

## Notes

- PowerShell 5.1 or later. `robocopy` and Task Scheduler ship with Windows, so there is nothing to install.
- The generator itself is a single static page; no code leaves the browser.

## Run locally

Open `index.html` in a browser.
