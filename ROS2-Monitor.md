# ROS2 Monitor

Monitor ROS2 nodes and topics directly from the dashboard.

---

## Overview

The ROS2 monitor auto-detects ROS2 running on the Jetson — either inside a Docker container or natively on the host — and displays active nodes and topics with their message rates (Hz).

---

## Auto-Detection

The ROS2 monitor checks two locations automatically:

| Method | How |
|---|---|
| Docker container | Scans running containers for `/opt/ros/*` |
| Host native | Checks `/opt/ros/<distro>/setup.bash` via nsenter |

Supported ROS2 distributions:
- `humble` (ROS2 Humble Hawksbill)
- `iron` (ROS2 Iron Irwini)
- `jazzy` (ROS2 Jazzy Jalisco)
- `foxy` (ROS2 Foxy Fitzroy)
- `galactic` (ROS2 Galactic Geochelone)

---

## Using the ROS2 Monitor

1. Start your ROS2 environment on the Jetson (see below)
2. Go to **Dashboard → ROS2**
3. The monitor auto-detects the active distribution
4. Click **Refresh** to update the node and topic list
5. Topic Hz values update every few seconds

---

## Starting ROS2 on WaveShare JetBot

```bash
# Interactive ROS2 shell
jros

# IMX219 camera node
jcam_node

# Standard ROS2 commands inside jros shell
ros2 node list
ros2 topic list
ros2 topic hz /topic_name
```

---

## What is Shown

### Nodes tab
- Node name and namespace
- Number of publishers and subscribers

### Topics tab
- Topic name
- Message type
- Publisher count
- Estimated Hz (message rate)

---

## ROS2 Not Detected?

```bash
# Check if ROS2 is running on host
ls /opt/ros/

# Check if ROS2 is in a Docker container
docker ps | grep ros

# Check backend logs
docker logs jetson-dashboard-backend 2>&1 | grep -i ros | tail -10
```

If ROS2 is running but not detected, verify that the backend container can access the host:

```bash
docker exec jetson-dashboard-backend \
  nsenter --target 1 --mount -- ls /opt/ros/ 2>&1
```

---

## Limitations

- Topic Hz is estimated — accuracy depends on message rate and polling interval
- ROS2 DDS discovery may take a few seconds after starting nodes
- Only one ROS2 domain (default domain ID 0) is monitored
- ROS2 Foxy and older use different DDS defaults — detection may be slower
