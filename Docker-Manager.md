# Docker Manager

View and control Docker containers running on the Jetson host.

---

## Overview

The Docker Manager connects to the host Docker socket (`/var/run/docker.sock`) and provides a web interface to manage all containers — including the dashboard containers themselves.

---

## Features

| Feature | Description |
|---|---|
| Container list | All containers (running and stopped) |
| Status | Running, stopped, paused, restarting |
| Start | Start a stopped container |
| Stop | Stop a running container (SIGTERM) |
| Restart | Restart a container |
| Logs | View last 100 lines of container logs |
| Stats | CPU and memory usage per container |

---

## Container List

Each container shows:
- Name and image
- Status and uptime
- Port mappings
- CPU and memory usage

The list auto-refreshes every 5 seconds.

---

## Viewing Logs

Click the **Logs** button on any container to view the last 100 lines of output. Logs update automatically every few seconds while the log panel is open.

For full log streaming, use the command line:
```bash
docker logs <container_name> -f
```

---

## Managing the Dashboard Itself

You can manage the dashboard containers from within the dashboard:

> **Warning:** Stopping `jetson-dashboard-backend` will disconnect the WebSocket and stop all monitoring. Stopping `jetson-dashboard-frontend` will make the UI inaccessible.

If you accidentally stop the frontend container, access the dashboard is lost. Restart from the Jetson terminal:

```bash
cd /opt/jetson-dashboard
docker compose up -d
```

---

## Docker Socket Access

The backend container mounts the Docker socket:

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
  - /usr/bin/docker:/usr/bin/docker:ro
```

This gives the dashboard full access to the Docker API on the host. Keep this in mind when setting up access control.

---

## Common Use Cases

- Restart a ROS2 container that has become unresponsive
- Check logs of other containers running on the Jetson
- Monitor which containers are using the most resources
- Start/stop development containers without SSH access
