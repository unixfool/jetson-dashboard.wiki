# Task Scheduler

Schedule commands to run automatically on the Jetson host.

---

## Overview

The scheduler runs commands directly on the Jetson host (via `nsenter`) on a recurring schedule. All tasks are stored in `data/scheduler.json` and persist across restarts.

---

## Creating a Task

Go to **Dashboard → Scheduler → New Task**.

| Field | Description |
|---|---|
| Name | Short descriptive name |
| Command | Shell command to run on the host |
| Schedule | How often to run (see below) |
| Description | Optional notes |
| Timeout | Max seconds before the command is killed (default: 60) |

### Available Schedules

| Schedule | Interval |
|---|---|
| Every minute | 60 seconds |
| Every 5 minutes | 300 seconds |
| Every 15 minutes | 900 seconds |
| Every 30 minutes | 1800 seconds |
| Every hour | 3600 seconds |
| Every 6 hours | 21600 seconds |
| Every 12 hours | 43200 seconds |
| Daily | 86400 seconds |
| Weekly | 604800 seconds |

---

## Preset Tasks

Click **Presets** to add ready-made tasks:

| Preset | Schedule | Command |
|---|---|---|
| System cleanup | Weekly | `sudo systemctl reset-failed` |
| Docker cleanup | Weekly | `docker system prune -f` |
| Check disk space | Daily | `df -h / \| tail -1` |
| Sync system clock | Daily | `sudo chronyc makestep` |

---

## Task Actions

| Action | Description |
|---|---|
| Enable / Disable | Pause a task without deleting it |
| Run Now | Execute immediately, regardless of schedule |
| Edit | Modify any field |
| Delete | Remove permanently |

---

## Execution History

Each task stores the last 10 execution results:
- Exit code (0 = success, non-zero = error)
- Output (stdout + stderr, truncated to 2000 chars)
- Start time and duration

Overdue tasks (past their next scheduled run) are highlighted in yellow on the Scheduler page and in the Dashboard card.

---

## Command Examples

```bash
# Free memory caches
sync && echo 3 > /proc/sys/vm/drop_caches

# Rotate logs
journalctl --vacuum-time=7d

# Check temperature
cat /sys/class/thermal/thermal_zone*/temp | awk '{print $1/1000"°C"}'

# Backup database
cp /opt/jetson-dashboard/data/metrics.db /home/jetbot/metrics_backup_$(date +%Y%m%d).db

# Clean old camera frames
rm -f /tmp/jetson_*.jpg /tmp/jetson_*.bin

# Docker cleanup
docker image prune -f && docker container prune -f
```

---

## Dashboard Card

The Scheduler card on the main Dashboard shows:
- `X/Y active` — enabled tasks out of total
- List of tasks with status dots:
  - 🟢 Green — last run succeeded
  - 🔴 Red — last run failed
  - 🟡 Yellow — task is overdue
  - 🔵 Cyan — never run yet
  - ⚫ Grey — disabled
- Next run time for each task
