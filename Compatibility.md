# Compatibility

Jetson Dashboard is designed to work across all Jetson devices and JetPack versions.

---

## Supported Devices

| Device | OS | JetPack | L4T | Status |
|---|---|---|---|---|
| Jetson Nano Developer Kit | Ubuntu 18.04 (official) | 4.6.x | R32.7.x | ✅ Must work |
| Jetson Nano (custom Ubuntu 24) | Ubuntu 24.04 | — | kernel 4.9-tegra | ✅ Tested (dev env) |
| Jetson Xavier NX | Ubuntu 20.04 | 5.x | R35.x | ✅ Compatible |
| Jetson AGX Xavier | Ubuntu 20.04 | 5.x | R35.x | ✅ Compatible |
| Jetson Orin NX | Ubuntu 20.04/22.04 | 6.x | R36.x | ✅ Compatible |
| Jetson AGX Orin | Ubuntu 20.04/22.04 | 6.x | R36.x | ✅ Compatible |
| WaveShare JetBot | Any of the above | Any | Any | ✅ Full support |

---

## Feature Availability by Hardware

| Feature | Jetson Nano | Xavier | Orin | Without JetBot HAT |
|---|---|---|---|---|
| CPU / GPU / Memory metrics | ✅ | ✅ | ✅ | ✅ |
| Network / Storage / Thermals | ✅ | ✅ | ✅ | ✅ |
| Process manager | ✅ | ✅ | ✅ | ✅ |
| Docker manager | ✅ | ✅ | ✅ | ✅ |
| Systemd services | ✅ | ✅ | ✅ | ✅ |
| Alerts / History / Scheduler | ✅ | ✅ | ✅ | ✅ |
| Fan control | ✅ | ✅ | ✅ | ✅ |
| nvpmodel / jetson_clocks | ✅ | ✅ | ✅ | ✅ |
| Camera (CSI IMX219) | ✅ | ✅ | ✅ | ✅ (if connected) |
| Camera (USB) | ✅ | ✅ | ✅ | ✅ (if connected) |
| Battery Monitor (INA219) | ✅ JetBot only | ⚠️ if present | ⚠️ if present | ❌ graceful |
| Motor Control (PCA9685) | ✅ JetBot only | ⚠️ if present | ⚠️ if present | ❌ graceful |
| ROS2 Monitor | ✅ | ✅ | ✅ | ✅ |

> ⚠️ = Works if the hardware is physically connected and detected on I2C  
> ❌ graceful = Feature shows "not available" without crashing

---

## JetPack Version Notes

### JetPack 4.x (Jetson Nano, Ubuntu 18.04)

- Python 3.6 on host — not used by dashboard (backend runs Python 3.11 in Docker)
- tegrastats at `/usr/bin/tegrastats` ✅
- nvpmodel at `/usr/sbin/nvpmodel` ✅
- I2C buses: `/dev/i2c-0`, `/dev/i2c-1`
- **Known issue:** `v4l2-ctl --stream-to=-` (stdout pipe) blocks — never use it
- **Known issue:** Only 3264×2464 gives correct Bayer pattern for IMX219

### JetPack 5.x (Xavier NX, AGX Xavier, Ubuntu 20.04)

- cgroups v2 by default — may need `systemd.unified_cgroup_hierarchy=0` in bootloader config for Docker
- I2C buses: `/dev/i2c-1`, `/dev/i2c-7`, `/dev/i2c-8` (varies)
- The installer auto-detects and mounts all available I2C buses ✅

### JetPack 6.x (Orin, Ubuntu 22.04)

- Modern kernel — most features work without workarounds
- I2C buses vary by carrier board
- The installer auto-detects and mounts all available I2C buses ✅

---

## Docker Requirements

| Requirement | Notes |
|---|---|
| Docker Engine | ≥ 20.10.0 |
| Docker Compose | v2 (`docker compose` with space) |
| cgroups | v1 required for JetPack 4.x |

For JetPack 4.x, if Docker containers fail to start, add to `/boot/extlinux/extlinux.conf`:
```
APPEND ... systemd.unified_cgroup_hierarchy=0
```

---

## Python Version Support

The backend Docker container uses Python 3.11 (fixed in `Dockerfile.backend`) — independent of the host Python version.

The camera helper scripts on the host support:
- Python 3.10
- Python 3.11
- Python 3.12

The `install.sh` auto-detects the correct Python binary and site-packages path.

---

## Known Limitations

| Limitation | Affected | Workaround |
|---|---|---|
| CSI camera ~1.5s/frame | Jetson Nano (kernel 4.9) | Hardware limitation — no fix |
| `nsenter --pid` fails | kernel 4.9-tegra | Use `nsenter --target 1 --mount` only |
| `pkill` from container doesn't work | All | Use `nsenter` for host process management |
| PCA9685 address `0x60` hardcoded | Non-JetBot Motor HAT | Change `_MOTORKIT_ADDR` in `motor_controller.py` |
| INA219 address `0x41` hardcoded | Non-JetBot Battery | Change `INA219_ADDRESS` in `battery.py` |
| I2C bus 1 assumed for sensors | Xavier/Orin may differ | Re-run `install.sh update` to auto-detect |
