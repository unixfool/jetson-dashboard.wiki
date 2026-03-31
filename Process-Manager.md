# Process Manager

View and manage all processes running on the Jetson host.

---

## Overview

The Process Manager shows all processes running on the **Jetson host** (not just inside the Docker container). It uses `psutil` combined with `nsenter` to access host PIDs from inside the container.

---

## Features

| Feature | Description |
|---|---|
| Live list | All running processes with real-time stats |
| Sort | By CPU%, Memory%, PID, Name |
| Search | Filter by process name |
| Kill | Send SIGTERM or SIGKILL to any process |
| Details | CPU%, memory usage, PID, user, command |

---

## Sorting and Filtering

- Click any column header to sort by that column
- Use the search box to filter by process name
- Processes update every 1.5 seconds via WebSocket

---

## Killing a Process

1. Find the process in the list
2. Click the **Kill** button on that row
3. Confirm the action

The dashboard sends SIGTERM first (graceful shutdown). If the process does not exit within a few seconds, SIGKILL is sent.

> **Warning:** Killing system processes or Docker daemons can destabilize the Jetson. Only kill processes you know are safe to stop.

---

## How Host PIDs Work

The backend container runs with `pid: host` in `docker-compose.yml`. This means the container shares the host's PID namespace and can see all host processes.

Process kill uses `nsenter` to ensure the signal reaches the correct namespace:

```python
nsenter --target 1 --mount -- kill -TERM <PID>
```

---

## Common Use Cases

- Kill a stuck camera process that is blocking `/dev/video0`
- Kill a hung Python script consuming too much CPU
- Monitor which processes are using the most memory
- Verify that ROS2 nodes are running

---

## Troubleshooting

### Process kill not working

```bash
# Verify host PID access from container
docker exec jetson-dashboard-backend \
  nsenter --target 1 --mount -- ps aux | head -5
```

If this fails, verify `pid: host` is in `docker-compose.yml`:
```yaml
backend:
  pid: host
  privileged: true
```

Then restart:
```bash
docker compose down && docker compose up -d
```
