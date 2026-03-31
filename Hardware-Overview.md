# Hardware Overview

Jetson Dashboard auto-detects hardware on startup. This page explains what is detected, how, and what to do when detection fails.

---

## Automatic Detection

On every startup the backend detects:

| Item | Method | Fallback |
|---|---|---|
| Jetson model | `/proc/device-tree/model` | "Unknown Jetson" |
| JetPack version | `/etc/nv_tegra_release` | empty |
| CUDA version | `/usr/local/cuda/version.txt` | empty |
| cuDNN version | system library scan | empty |
| TensorRT version | system library scan | empty |
| OpenCV version | `opencv_version` binary | empty |

All values can be overridden via `.env` if auto-detection fails.

---

## I2C Devices

Jetson Dashboard uses I2C for hardware sensors. The `install.sh` script automatically detects all available I2C buses and mounts them in the Docker container.

### Known I2C devices

| Address | Device | Feature |
|---|---|---|
| `0x3C` | SSD1306 OLED | Display (WaveShare JetBot) |
| `0x41` | INA219 | Battery Monitor |
| `0x60` | PCA9685 | Motor Control |
| `0x70` | PCA9685 all-call | Internal (auto) |

### I2C buses by JetPack

| Device | Typical I2C buses |
|---|---|
| Jetson Nano | `/dev/i2c-0`, `/dev/i2c-1` |
| Jetson Xavier NX | `/dev/i2c-1`, `/dev/i2c-7`, `/dev/i2c-8` |
| Jetson AGX Xavier | `/dev/i2c-1`, `/dev/i2c-8` |
| Jetson Orin | `/dev/i2c-1`, `/dev/i2c-2`, `/dev/i2c-7` |

The installer scans all buses and patches `docker-compose.yml` automatically — no manual configuration needed.

### Manual I2C check

If you suspect an I2C device is not detected:

```bash
# Scan bus 1 for devices (no i2c-tools needed)
python3 -c "
import smbus2
bus = smbus2.SMBus(1)
found = []
for addr in range(0x03, 0x78):
    try:
        bus.read_byte(addr)
        found.append(hex(addr))
    except:
        pass
bus.close()
print('Devices found:', found)
"
```

### Re-run I2C detection

If you added hardware after installation:

```bash
cd /opt/jetson-dashboard
bash install.sh update
```

This re-scans all I2C buses and updates `docker-compose.yml`.

---

## Fan Control

The dashboard controls the PWM fan via `jetson_clocks` and `/sys/devices` fan entries.

- Fan speed range: 0–255
- Setting persists across reboots (saved to `data/settings.json`)
- Accessible at: **Settings → Fan Control**

---

## Power Modes (nvpmodel)

Switch between power profiles without rebooting:

| Mode | Description |
|---|---|
| MAXN | Maximum performance — all cores, max clocks |
| 5W | Power saving — 2 cores, reduced clocks |
| 10W | Balanced (Nano only) |

Accessible at: **Settings → Power Mode**

---

## jetson_clocks

Lock all CPU/GPU clocks to maximum frequency.

- Enable: forces all clocks to maximum
- Disable: returns to dynamic clock management
- **Note:** Increases power consumption and temperature significantly

Accessible at: **Settings → Jetson Clocks**

---

## Hardware Not Detected?

If hardware info shows empty or "Unknown":

1. Check `.env` — you can override values manually:
```env
JETSON_MODEL=Jetson Nano Developer Kit
JETPACK_VERSION=4.6.4
CUDA_VERSION=10.2.300
```

2. Verify the backend has access to system files:
```bash
docker exec jetson-dashboard-backend cat /proc/device-tree/model
docker exec jetson-dashboard-backend cat /etc/nv_tegra_release
```

3. Check backend logs:
```bash
docker logs jetson-dashboard-backend | grep -i "hardware\|detect"
```
