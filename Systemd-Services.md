# Systemd Services

Browse and manage systemd services running on the Jetson host.

---

## Overview

The Systemd page connects to the host systemd via `nsenter` and provides a web interface to manage all services — equivalent to `systemctl` commands but accessible from the browser.

---

## Features

| Feature | Description |
|---|---|
| Service list | All systemd units with status |
| Filter | Search by service name |
| Start | `systemctl start <service>` |
| Stop | `systemctl stop <service>` |
| Restart | `systemctl restart <service>` |
| Enable | `systemctl enable <service>` (survives reboot) |
| Disable | `systemctl disable <service>` |
| Status | View service status and recent log output |

---

## Service States

| State | Description |
|---|---|
| `active (running)` | Service is running |
| `active (exited)` | One-shot service completed successfully |
| `inactive (dead)` | Service is stopped |
| `failed` | Service exited with error |
| `activating` | Service is starting |
| `deactivating` | Service is stopping |

---

## Enabled vs Active

These are two independent states:

- **Enabled** — starts automatically on boot
- **Active** — currently running right now

A service can be enabled but not active (stopped manually), or active but not enabled (started manually, won't survive reboot).

---

## Common Use Cases

- Restart `NetworkManager` after network configuration changes
- Enable `ssh` service to persist across reboots
- Check why a service failed (view status + logs)
- Manage ROS2 systemd services
- Stop resource-heavy services to free memory

---

## How It Works

All systemd commands use `nsenter` to reach the host PID 1 namespace:

```bash
nsenter --target 1 --mount -- systemctl status <service>
nsenter --target 1 --mount -- systemctl start <service>
```

This ensures commands affect the host systemd, not any systemd inside the container.

---

## Cleaning Up Failed Units

If the service list shows many `failed` units from previous runs:

```bash
# From the Jetson terminal
sudo systemctl reset-failed

# Or use the built-in Scheduler preset:
# Scheduler → Presets → System cleanup
```

A cleanup script is also available:
```bash
bash /opt/jetson-dashboard/scripts/cleanup-systemd-runs.sh
```

---

## Caution

Stopping critical system services from the web UI can make the Jetson unreachable:

| Service | Risk if stopped |
|---|---|
| `NetworkManager` | Loses network connectivity |
| `ssh` | Loses SSH access |
| `docker` | Stops all containers including the dashboard |
| `nvargus-daemon` | Breaks GStreamer camera pipelines |

Always have physical or alternative access to the Jetson before stopping critical services.
