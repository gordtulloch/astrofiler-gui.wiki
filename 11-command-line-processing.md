# Chapter 11: Command Line Processing

AstroFiler ships command-line utilities under `commands/` for automation (cron/Task Scheduler) and batch workflows.

Many processing operations (session generation, calibration, quality analysis, stacking, cloud sync) can take a long time on large repositories, especially the first time you run them. The CLI tools let you run the same core workflows as the GUI from a terminal, which makes it easier to schedule and automate.

## Running CLI Tools

All CLI tools live in the repository’s `commands/` folder.

Guidelines:

- Run commands from the AstroFiler repository root.
- Use your virtual environment’s Python:
  - Windows: `.venv\Scripts\python.exe`
  - macOS/Linux: `.venv/bin/python`
- Every command supports `--help` to show current flags and defaults.

Example:

```powershell
.\.venv\Scripts\python.exe commands\LoadRepo.py --help
```

## Core Ingest and Organization

### Download.py

Download FITS from supported smart telescope sources into your incoming/source folder (for example: SeeStar, StellarMate, DWARF 3, iTelescope). Supports discovery/host targeting, dry-run, and optional delete-on-host.

Examples:

```powershell
.\.venv\Scripts\python.exe commands\Download.py -t SeeStar -v
.\.venv\Scripts\python.exe commands\Download.py -t iTelescope -u USER -p PASS
```

### LoadRepo.py

Ingest new FITS/XISF from the incoming/source folder into the repository and register files in the database.

Notes:

- Can apply one-time header mappings via `-s CARD/CURRENT/REPLACE`.

Example:

```powershell
.\.venv\Scripts\python.exe commands\LoadRepo.py -v
```

### CreateSessions.py

Create light and calibration sessions from unassigned files. Can also regenerate sessions or update session-level quality metrics.

Examples:

```powershell
.\.venv\Scripts\python.exe commands\CreateSessions.py
.\.venv\Scripts\python.exe commands\CreateSessions.py -r
.\.venv\Scripts\python.exe commands\CreateSessions.py -q
```

### LinkSessions.py

Link calibration sessions (bias/dark/flat) to light sessions based on telescope/imager matching.

Example:

```powershell
.\.venv\Scripts\python.exe commands\LinkSessions.py -v
```

## Calibration and Quality

### AutoCalibration.py

Run the auto-calibration workflow from the CLI: analyze opportunities, create masters, calibrate lights, run quality assessment, or clear masters. Supports dry-run, quiet/verbose, custom log file, and other options.

Examples:

```powershell
# Run the default “all” workflow
.\.venv\Scripts\python.exe commands\AutoCalibration.py

.\.venv\Scripts\python.exe commands\AutoCalibration.py -o analyze -v
.\.venv\Scripts\python.exe commands\AutoCalibration.py -o calibrate-lights --force -v
```

## Stacking and Previews

### Stack.py

Batch stack light sessions (deep/sigma-clipped) or photometric mean stacking. Stack all, only unstacked, or a single session. Writes a small thumbnail for the Sessions view when a stack completes.

Examples:

```powershell
.\.venv\Scripts\python.exe commands\Stack.py --unstacked
.\.venv\Scripts\python.exe commands\Stack.py --session 12345 --photometric
```

## Cloud Backup and Sync

### CloudSync.py

Google Cloud Storage sync from the CLI using your configured profile (backup/complete) or analysis-only mode; supports auto-confirm.

Examples:

```powershell
.\.venv\Scripts\python.exe commands\CloudSync.py -p backup -v
.\.venv\Scripts\python.exe commands\CloudSync.py -a
```

## Maintenance and Recovery

### SyncRepo.py

Rebuild/synchronize the database from what’s actually on disk in the repository (optionally clears the DB first for a clean re-sync).

Example:

```powershell
.\.venv\Scripts\python.exe commands\SyncRepo.py -n -v
```

### RegisterExisting.py

Scan the repository for already-calibrated outputs and master frames and register/link them in the database (useful if you’re importing an existing calibrated library).

Example:

```powershell
.\.venv\Scripts\python.exe commands\RegisterExisting.py --verbose
```

### ResetCalibrationTestState.py

Testing/dev helper: removes generated calibrated outputs (heuristics like files named `cal_*`) and resets soft-delete/calibration flags in the database.

Example:

```powershell
.\.venv\Scripts\python.exe commands\ResetCalibrationTestState.py -v
```

## Typical Nightly Automation Flow (High Level)

This is a common “pipeline order” when you want to keep a repository current:

1. Download (optional): `Download.py`
2. Ingest: `LoadRepo.py`
3. Session build: `CreateSessions.py`
4. Link calibration sessions: `LinkSessions.py`
5. Auto-calibrate: `AutoCalibration.py`
6. Stack previews: `Stack.py`
7. Cloud backup/sync: `CloudSync.py`

Run any script with `--help` to see its current flags.

## Scheduling on Windows (Task Scheduler / schtasks)

On Windows, you can schedule AstroFiler CLI workflows using Task Scheduler. The `schtasks` command is a convenient way to create or update tasks from the command line.

Guidelines:

- Use the venv Python explicitly (for example: `D:\Path\To\AstroFiler\.venv\Scripts\python.exe`).
- Ensure the task runs from the repository root (the scripts expect relative paths like `commands\...`).
- Redirect output to a log file so you can review unattended runs.

### Example: Create a daily task (PowerShell)

This example runs `CloudSync.py` daily at 2:15 AM.

```powershell
$repo = 'D:\Dropbox\Projects\astrofiler-gui-dev'
$py = Join-Path $repo '.venv\Scripts\python.exe'
$cmd = "cmd /c cd /d \"$repo\" ^& \"$py\" commands\CloudSync.py -p backup -v ^> logs\cloudsync.log 2^>^&1"

schtasks /Create /F /TN "AstroFiler\CloudSync Backup" /SC DAILY /ST 02:15 /RL LIMITED /TR $cmd
```

Notes:

- The `cmd /c cd /d "..." & ...` wrapper ensures the working directory is the repo root.
- Create the `logs\` folder once if you want persistent logs.
- If your repo path contains spaces, keep the quoting as shown.

### Example: Create a nightly pipeline task

You can schedule a “pipeline” by running multiple commands in one task.

```powershell
$repo = 'D:\Dropbox\Projects\astrofiler-gui-dev'
$py = Join-Path $repo '.venv\Scripts\python.exe'

$cmd = @(
  "cd /d \"$repo\"",
  "\"$py\" commands\LoadRepo.py -v",
  "\"$py\" commands\CreateSessions.py -r",
  "\"$py\" commands\LinkSessions.py -v",
  "\"$py\" commands\AutoCalibration.py -o all -v",
  "\"$py\" commands\Stack.py --unstacked",
  "\"$py\" commands\CloudSync.py -p backup -v"
) -join ' ^& '

schtasks /Create /F /TN "AstroFiler\Nightly Pipeline" /SC DAILY /ST 01:00 /RL LIMITED /TR ("cmd /c " + $cmd + " ^> logs\nightly.log 2^>^&1")
```

If you prefer the Task Scheduler UI, create a task that starts a program such as `cmd.exe` with arguments similar to the examples above.

## Scheduling on macOS/Linux (cron)

On macOS and Linux you can schedule CLI runs using `cron`.

Guidelines:

- Use the venv Python explicitly: `.venv/bin/python`.
- `cron` runs with a minimal environment, so do not assume your shell profile is loaded.
- Use `cd` into the repository root before running commands.
- Redirect output to a log file.

### Example: Add a daily cron job

Edit your crontab:

```bash
crontab -e
```

Add a line like this (runs daily at 2:15 AM):

```cron
15 2 * * * cd /path/to/astrofiler-gui-dev && ./.venv/bin/python commands/CloudSync.py -p backup -v >> logs/cloudsync.log 2>&1
```

### Example: Nightly pipeline in cron

```cron
0 1 * * * cd /path/to/astrofiler-gui-dev && \
  ./.venv/bin/python commands/LoadRepo.py -v && \
  ./.venv/bin/python commands/CreateSessions.py -r && \
  ./.venv/bin/python commands/LinkSessions.py -v && \
  ./.venv/bin/python commands/AutoCalibration.py -o all -v && \
  ./.venv/bin/python commands/Stack.py --unstacked && \
  ./.venv/bin/python commands/CloudSync.py -p backup -v >> logs/nightly.log 2>&1
```

Tip: If you need different schedules (for example, “cloud backup weekly” but “ingest nightly”), create separate cron lines or separate Windows tasks.
