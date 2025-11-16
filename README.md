# QIX – Quick Insight X

> Work Breakdown Structure & KPI Tracker for your terminal  
> Projects → Modules → Tasks → Time Tracking → KPIs → Sprints → Backups

QIX is a hardened Bash CLI tool that helps you structure your work, track time, and get meaningful KPIs directly from your terminal.  

## Features

- 🧩 **Project / Module / Task hierarchy**
  - Projects with nested modules
  - Tasks at project level or inside modules
  - Status, priority, tags, dependencies, parent/child relations

- ⏱️ **Time tracking**
  - Start/stop tracking for any task
  - Manual time logging
  - Daily time reports grouped by project/module
  - Time entries stored per day (`time_entries[]`) instead of just raw totals

- 📊 **Reporting & KPIs**
  - `report daily` – per-day time usage
  - `report project` – completion stats & variances over a period
  - `report kpi` – estimation accuracy, velocity, efficiency, distribution
  - `report wbs` – WBS-style progress view with ASCII progress bars

- 🔁 **Recurring tasks**
  - Daily, weekly, monthly, or interval-based recurrence
  - `task due` – tasks that are due **today**
  - `task complete` – completes and automatically schedules next occurrence

- 🏃 **Sprint support**
  - Create sprints with start/end dates
  - Assign tasks to sprints
  - Sprint reports: completion, remaining days, estimated vs actual hours, velocity

- 💾 **Backup & restore**
  - `backup create`, `backup list`, `backup restore`
  - Automatic cleanup of old backups based on retention policy

- 🩺 **Doctor / self-check**
  - `qix doctor` validates JSON, permissions, orphaned references, duplicates
  - Rebuilds the index and reports issues/warnings

- ⚙️ **Safety / maintainability**
  - Secure, validated writes via `json_write_safe`
  - Input sanitization for names/paths
  - `~/.qix/config` for configuration
  - Task index cache for fast lookups (`~/.qix/index.json`)
  - Bash completion generator (`qix completion`)

---

## Requirements

- **Bash 4+** (associative arrays are used)
- [`jq`](https://stedolan.github.io/jq/) – JSON manipulation
- `bc` – for floating point calculations
- Standard Unix tools: `date`, `tar`, `cp`, `mv`, `find`, etc.
- One of:
  - `uuidgen` (preferred)  
  - or `openssl` (fallback)  
  - otherwise a SHA-based fallback is used

Tested on Linux and should work on macOS with GNU/BSD `date` handling covered in the script.

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2. Make the script executable
chmod +x qix

# 3. (Optional) Install it globally
sudo mv qix /usr/local/bin/

# 4. (Optional) Enable bash completion
qix completion > ~/.qix_completion
echo 'source ~/.qix_completion' >> ~/.bashrc
source ~/.bashrc
````

By default QIX stores data under:

* Data root: `~/.qix/`
* Projects: `~/.qix/projects/*.json`
* Tracking file: `~/.qix/tracking.json`
* Index: `~/.qix/index.json`
* Backups: `~/.qix/backups/`
* Config file: `~/.qix/config`

You can override the base directory by exporting:

```bash
export QIX_DIR="/path/to/custom/qix-dir"
```

---

## Configuration

On first run QIX creates `~/.qix/config` with defaults:

```bash
# QIX Configuration
QIX_DATE_FORMAT="%Y-%m-%d"
QIX_DATETIME_FORMAT="%Y-%m-%dT%H:%M:%S%z"
QIX_BACKUP_RETENTION_DAYS=30
QIX_COLOR_OUTPUT=true
```

You can edit this file to:

* Change date/datetime format
* Adjust how long backups are kept
* Disable color output if needed

---

## Quick Start

```bash
# Create a project
qix project create myproject "My First Project"

# Create a module inside the project
qix module create myproject/backend "Backend API"

# Create a task (interactive details: description, estimate, etc.)
qix task create myproject/backend "Setup database"

# List tasks in the project
qix task list myproject --all

# Start time tracking for a task
qix track start myproject/backend <task_id>

# Stop tracking and log the time
qix track stop

# Get a KPI report
qix report kpi myproject

# Run a health check on your data
qix doctor
```

Use `qix help` anytime to see all commands.

---

## Command Overview

QIX commands follow the pattern:

```bash
qix <command> <subcommand> [options...]
```

### Project Management

```bash
qix project create <name> [description]
qix project remove <name>
qix project list
qix project show <name>
qix project stats <name>
qix project edit <name>
```

### Module Management

```bash
qix module create <project/module> [description]
qix module remove <project/module>
qix module list <project>
qix module show <project/module>
qix module edit <project/module>
```

### Task Management

```bash
qix task create <project[/module]> [title]
qix task list <project[/module]> [--all]
qix task show <project[/module]> <task_id>
qix task update <project[/module]> <id> <status>     # todo|doing|done|blocked
qix task edit <project[/module]> <id>
qix task remove <project[/module]> <id>

# Relationships
qix task link <project> <child_id> <parent_id>       # parent/subtask
qix task depend <project> <id> <depends_on_id>       # dependencies
```

### Recurring Tasks

Patterns:

* `daily`
* `weekly:<day>` – `weekly:monday`, `weekly:thursday`, ...
* `monthly:<day>` – `monthly:15` (1–31)
* `interval:<days>` – `interval:3` (every 3 days)

Commands:

```bash
# Make a task recurring
qix task recur <project[/module]> <id> <pattern>

# Remove recurrence
qix task unrecur <project[/module]> <id>

# Show tasks due today (optionally filtered by project)
qix task due               # all projects
qix task due myproject     # single project

# Complete recurring task & schedule next occurrence
qix task complete <project[/module]> <id>
```

### Time Tracking

```bash
# Start tracking
qix track start <project[/module]> <task_id>

# Stop and log time entry to the task
qix track stop

# Show current active tracking session
qix track status

# Manually log hours for a task
qix track log <project[/module]> <task_id> <hours>

# Stop current session and start tracking another task
qix track switch <project[/module]> <task_id>
```

Time is stored as per-day entries in `time_entries[]` with hours and timestamps.

---

## Reporting

### Daily Report

```bash
# Today
qix report daily

# Specific date
qix report daily 2025-01-01
```

Shows:

* Total time per project/module
* Breakdown of tasks and time spent

### Project Report

```bash
qix report project <project> [from_date] [to_date]
# Example:
qix report project myproject 2025-01-01 2025-01-31
```

Includes:

* Number of tasks completed
* Estimated vs actual hours (from `time_entries`)
* Variance %
* Active and blocked tasks

### KPI Report

```bash
qix report kpi <project>
```

Includes:

* Estimation accuracy
* Velocity (completed tasks in last 7 days)
* Efficiency (actual vs estimated for completed tasks)
* Task distribution by status
* Priority breakdown

### WBS Progress Report

```bash
qix report wbs <project>
```

Shows:

* Overall completion %
* Per-module completion %
* Task-level progress with a WBS-like tree and progress hints

---

## Sprints

```bash
# Create a sprint
qix sprint create <project> <name> <start> <end>

# List sprints
qix sprint list <project>

# Assign task to sprint
qix sprint assign <project> <sprint_name> <task_id>

# Sprint report
qix sprint report <project> <sprint_name>
```

Sprint reports include:

* Status (Upcoming / Active / Completed)
* Days remaining
* Task breakdown by status
* Estimated vs actual hours
* Completion percentage and progress bar
* Velocity (tasks/day) and projected completion

---

## Backups & Restore

```bash
# Create a backup archive of ~/.qix
qix backup create

# List backups
qix backup list

# Restore from backup (file name from backup list)
qix backup restore qix_backup_YYYYMMDD_HHMMSS.tar.gz
```

Backups are stored under: `~/.qix/backups/` and cleaned up based on `QIX_BACKUP_RETENTION_DAYS`.

During restore, QIX:

* Shows a preview of backup contents
* Creates a safety pre-restore backup
* Restores `~/.qix` from the selected archive

---

## Health Check (`doctor`)

```bash
qix doctor
```

Performs:

* Directory structure checks
* Permission checks (recommends `700` on `~/.qix`)
* JSON validation for project and tracking files
* Orphaned parent/dependency detection
* Index file validation and rebuild
* Duplicate task ID detection
* Basic statistics (projects, tasks)

---

## Bash Completion

Generate and enable completion:

```bash
qix completion > /etc/bash_completion.d/qix   # system-wide (root)
# or
qix completion >> ~/.bashrc                  # user only
source ~/.bashrc
```

Completion covers:

* Top-level commands (`project`, `module`, `task`, `track`, `report`, etc.)
* Subcommands
* Existing projects/modules
* Task IDs, sprint names, recurrence patterns, backups, etc.

---

## Data Migration (from older WBSKP/YATT-style tools)

If you previously used an older version that stored data under `~/.yatt` or similar:

1. Create a backup with the old script.

2. Move or copy the data directory to `~/.qix`.

3. Run:

   ```bash
   qix doctor
   ```

4. The index will be rebuilt automatically on first use.

---

## Contributing

* Run [`shellcheck`](https://www.shellcheck.net/) against `qix` before submitting changes.
* Keep functions modular and follow the existing structure (modules: project, module, task, track, report, sprint, backup, doctor).
* Make sure JSON manipulation stays `jq`-driven and uses `json_write_safe` for all writes.