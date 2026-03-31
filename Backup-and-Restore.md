# Backup & Restore

Protect your dashboard configuration with ZIP backups.

---

## What is Backed Up

| File | Contents |
|---|---|
| `settings.json` | Dashboard settings + 2FA TOTP secret |
| `alerts_config.json` | Alert rules and notification settings |
| `alerts_history.json` | Alert event history |
| `metrics.db` | SQLite metrics database |
| `scheduler.json` | Scheduled task configuration |
| `ssl/` | SSL certificate and key |

---

## Creating a Backup

Go to **Dashboard → Backup → Download Backup ZIP**.

The ZIP file is named `jetson-dashboard-backup-YYYY-MM-DD.zip` and is downloaded directly to your browser.

**Recommended:** Create a backup before:
- Updating to a new version
- Making significant configuration changes
- Changing hardware

---

## Restoring a Backup

1. Go to **Dashboard → Backup → Restore**
2. Select your backup ZIP file
3. Click **Restore**

Before restoring, a safety backup is automatically created at `data/pre_restore_<timestamp>.zip`.

After restoring settings or SSL certificates, restart the backend:

```bash
cd /opt/jetson-dashboard
docker compose restart backend
```

---

## Manual Backup (Command Line)

```bash
# Create backup manually
cd /opt/jetson-dashboard
zip -r ~/jetson-dashboard-backup-$(date +%Y%m%d).zip data/

# Restore manually
cd /opt/jetson-dashboard
cp -r data/ data.bak/          # Safety copy
unzip -o ~/jetson-dashboard-backup-YYYYMMDD.zip
docker compose restart backend
```

---

## Backup Location on Jetson

All data is stored in `/opt/jetson-dashboard/data/` — this directory is mounted as a Docker volume and persists across container rebuilds and updates.

The `data/` directory is excluded from git via `.gitignore`.

---

## Migrating to a New Jetson

1. Create a backup on the old Jetson
2. Install Jetson Dashboard on the new Jetson: `curl -fsSL .../install.sh | bash`
3. Restore the backup via the dashboard UI
4. Restart the backend: `docker compose restart backend`

Your alerts, scheduler tasks, metrics history, and 2FA configuration will all be preserved.
