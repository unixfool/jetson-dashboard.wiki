# Architecture

How Jetson Dashboard works internally.

---

## Overview

Two Docker containers share the host network. The backend accesses Jetson hardware via `nsenter` without leaving the container.

```
Browser
  │
  │ HTTPS :8443
  ▼
┌─────────────────────────────────┐
│  Frontend Container (nginx)     │
│  React 18 + Vite + Tailwind     │
│  Port 8443 (HTTPS)              │
│  Port 8080 (HTTP → redirect)    │
└────────────┬────────────────────┘
             │ REST API + WebSocket
             │ http://localhost:8000
             ▼
┌─────────────────────────────────┐
│  Backend Container (FastAPI)    │
│  Python 3.11 + Uvicorn          │
│  Port 8000 (internal)           │
│                                 │
│  /proc, /sys, /etc  (read-only) │
│  /dev/video0, /dev/i2c-*        │
│  /var/run/docker.sock           │
└────────────┬────────────────────┘
             │ nsenter --target 1 --mount
             ▼
        Jetson Host OS
```

---

## Backend Structure

```
backend/
├── main.py                     App entry point, router registration
├── api/
│   ├── routes.py               System, hardware, fan, power endpoints
│   ├── auth.py                 JWT + TOTP 2FA
│   ├── websocket.py            Real-time metrics WebSocket (1.5s interval)
│   ├── alerts.py               Alert rules CRUD + Gmail/Telegram notifications
│   ├── history.py              SQLite metrics query endpoints
│   ├── systemd.py              Systemd service management
│   ├── battery.py              INA219 battery monitor
│   ├── camera.py               CSI/USB camera stream
│   ├── ros2.py                 ROS2 node/topic monitor
│   ├── backup.py               ZIP backup/restore
│   ├── scheduler.py            Cron-like task scheduler
│   └── motor.py                PCA9685 motor control endpoints
├── collectors/
│   ├── hardware_detector.py    Jetson model, JetPack, CUDA detection
│   ├── system_metrics.py       CPU, memory, storage, network
│   └── gpu_metrics.py          GPU load, memory, temperature
└── services/
    ├── metrics_broadcaster.py  WebSocket broadcast loop
    ├── alert_manager.py        Alert evaluation and notifications
    ├── metrics_db.py           SQLite 1s/1m/1h aggregation
    ├── docker_manager.py       Docker SDK wrapper
    ├── process_manager.py      psutil + nsenter host kill
    ├── hardware_control.py     Fan, nvpmodel, jetson_clocks
    └── motor_controller.py     PCA9685 motor control via adafruit-motorkit
```

---

## Frontend Structure

```
frontend/src/
├── App.jsx                     Router + auth guard
├── pages/                      One file per page/route
│   ├── Dashboard.jsx           Main overview
│   ├── CPUPage.jsx
│   ├── GPUPage.jsx
│   ├── MotorPage.jsx           Motor control (4 tabs)
│   └── ...
├── components/
│   ├── layout/Layout.jsx       Sidebar with collapsible groups
│   ├── charts/Charts.jsx       Recharts wrappers
│   └── alerts/AlertToast.jsx
├── store/
│   ├── metricsStore.js         WebSocket + live metrics
│   ├── authStore.js            JWT token management
│   └── themeStore.js           Dark/Light theme
└── utils/format.js             apiFetch helper + formatters
```

---

## Data Flow

### Real-time metrics (WebSocket)

```
tegrastats + psutil
      │
      ▼
MetricsBroadcaster (1.5s loop)
      │  broadcasts to all connected clients
      ▼
WebSocket /ws/metrics
      │
      ▼
metricsStore.js (Zustand)
      │  triggers React re-renders
      ▼
Dashboard, CPU, GPU, Memory pages...
```

### REST API calls

```
React page
      │  apiFetch('/api/endpoint')
      ▼
nginx proxy → FastAPI router
      │
      ▼
Service / Collector
      │  nsenter if host access needed
      ▼
Jetson host OS
```

---

## Host Access via nsenter

The backend container runs with `privileged: true` and `pid: host`. All host commands use:

```python
subprocess.run(["/bin/bash", "-c",
    "nsenter --target 1 --mount -- <command>"],
    capture_output=True, timeout=10)
```

This is the only supported method for running commands on the Jetson host from inside the container.

**Never use:**
- `pkill` from container (different PID namespace)
- `kill PID` from container (different PID namespace)
- `v4l2-ctl --stream-to=-` (blocks on kernel 4.9-tegra)

---

## Database

SQLite at `data/metrics.db`. Three aggregation levels:

| Table | Interval | Retention |
|---|---|---|
| `metrics_1s` | 1 second | 1 hour |
| `metrics_1m` | 1 minute | 7 days |
| `metrics_1h` | 1 hour | 30 days |

Automatic cleanup runs every 5 minutes in the background.

---

## Authentication

JWT Bearer tokens with optional TOTP 2FA.

```
POST /api/auth/login         → returns requires_2fa or access_token
POST /api/auth/2fa/login     → validates TOTP code, returns access_token
GET  /api/auth/status        → returns auth_enabled, authenticated
```

Token TTL: 24 hours (configurable via `AUTH_TOKEN_TTL` in `.env`).

TOTP secret stored in `data/settings.json`, included in Backup/Restore.

---

## SSL

Self-signed certificate generated on first boot by `docker/entrypoint.sh`.

Certificate includes the IP address as Subject Alternative Name (SAN) — configured via `JETSON_IP` in `.env`.

To install the certificate in your browser:

```bash
bash scripts/export-cert.sh
```
