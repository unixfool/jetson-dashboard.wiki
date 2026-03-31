# Jetson Dashboard — Wiki

Welcome to the official Jetson Dashboard wiki. This is the central reference for installation, configuration, hardware setup, and development.

---

## What is Jetson Dashboard?

Jetson Dashboard is a full-stack web monitoring and management system for NVIDIA Jetson devices. Built with FastAPI + React, deployed via Docker Compose, accessible from any browser over HTTPS.

It runs entirely on the Jetson — no cloud, no external services.

---

## Quick Navigation

| Section | Description |
|---|---|
| [Getting Started](Getting-Started) | Install and access the dashboard |
| [Hardware](Hardware-Overview) | Supported devices and I2C configuration |
| [Camera Setup](Camera-Setup) | CSI IMX219 and USB camera configuration |
| [Battery Monitor](Battery-Monitor) | INA219 sensor setup and readings |
| [Motor Control](Motor-Control) | WaveShare JetBot motor control guide |
| [Alerts](Alerts) | Email and Telegram notifications |
| [Task Scheduler](Task-Scheduler) | Automate commands on the Jetson host |
| [Backup & Restore](Backup-and-Restore) | Protect your configuration |
| [Release & Deploy](Release-and-Deploy) | Developer workflow |
| [Architecture](Architecture) | How the system works internally |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |
| [Compatibility](Compatibility) | JetPack versions and known limitations |

---

## Key Facts

- **Backend:** FastAPI + Uvicorn, Python 3.11, SQLite
- **Frontend:** React 18 + Vite + Tailwind CSS
- **Deploy:** Docker Compose, `privileged: true`, `network_mode: host`
- **Auth:** JWT Bearer tokens + TOTP 2FA
- **SSL:** Self-signed certificate, auto-generated on first boot
- **Port:** HTTPS on `8443`, HTTP on `8080` (redirects to HTTPS)

---

## Tested Hardware

| Device | JetPack | Status |
|---|---|---|
| Jetson Nano Developer Kit | 4.6.x | ✅ Tested |
| Jetson Nano (Ubuntu 24 custom) | kernel 4.9-tegra | ✅ Tested |
| Jetson Xavier NX / AGX Xavier | 5.x | ✅ Compatible |
| Jetson Orin NX / AGX Orin | 6.x | ✅ Compatible |
| WaveShare JetBot | Any | ✅ Full support |

---

## License

MIT — see [LICENSE](https://github.com/unixfool/jetson-dashboard/blob/main/LICENSE)

> Created by y2k — [GitHub](https://github.com/unixfool/jetson-dashboard)
