# Power Management

Control fan speed, CPU/GPU power modes, and clock frequencies from the dashboard.

---

## Overview

Power management is available at **Settings → Power** and includes three independent controls:

| Control | Tool | Effect |
|---|---|---|
| Fan Speed | `/sys/devices` PWM | Controls cooling fan RPM |
| Power Mode | `nvpmodel` | Sets CPU/GPU frequency limits |
| Jetson Clocks | `jetson_clocks` | Locks all clocks to maximum |

---

## Fan Control

The fan speed slider sets the PWM value from 0 to 255.

| Value | Effect |
|---|---|
| 0 | Fan off (not recommended for sustained load) |
| 128 | Medium speed (~50%) |
| 255 | Full speed (maximum cooling) |

The fan speed setting **persists across reboots** — it is saved to `data/settings.json` and re-applied on dashboard startup.

### Fan Speed vs Temperature

The dashboard does not implement automatic fan control (thermal policy) — that is managed by the Jetson's kernel thermal driver. The dashboard fan control sets a manual override.

To return to automatic fan control:
```bash
sudo systemctl restart nvfan-control 2>/dev/null || \
sudo sh -c 'echo 0 > /sys/devices/pwm-fan/target_pwm'
```

---

## Power Modes (nvpmodel)

nvpmodel controls the power envelope of the Jetson SoC.

### Jetson Nano Modes

| Mode | ID | CPU Cores | CPU Freq | GPU Freq | TDP |
|---|---|---|---|---|---|
| MAXN | 0 | 4 | 1.43 GHz | 921 MHz | ~10W |
| 5W | 1 | 2 | 918 MHz | 640 MHz | ~5W |

### Jetson Xavier NX Modes

| Mode | ID | Description |
|---|---|---|
| MODE_10W_2CORE | 0 | 2 CPU cores, 10W |
| MODE_10W_4CORE | 1 | 4 CPU cores, 10W |
| MODE_10W_8CORE | 2 | 8 CPU cores, 10W |
| MODE_15W_2CORE | 3 | 2 CPU cores, 15W |
| MODE_15W_4CORE | 4 | 4 CPU cores, 15W |
| MODE_15W_8CORE | 5 | 8 CPU cores, 15W |
| MODE_20W_2CORE | 6 | 2 CPU cores, 20W |
| MODE_20W_8CORE | 7 | 8 CPU cores, 20W |
| MODE_MAXN | 8 | Maximum performance |

### Changing Power Mode

1. Go to **Settings → Power Mode**
2. Select the desired mode
3. Changes take effect immediately — no reboot required

The current mode is shown in the GPU card on the Dashboard.

---

## Jetson Clocks

`jetson_clocks` locks all CPU cores, GPU, and EMC (memory) to their maximum frequencies, bypassing the dynamic frequency governor.

| State | Effect |
|---|---|
| Enabled | All clocks at maximum — best performance, highest power/heat |
| Disabled | Dynamic clock management — balanced performance/efficiency |

### When to use Jetson Clocks

- Running ML inference benchmarks
- Maximum performance for robotics control loops
- When you need consistent, predictable performance

### When NOT to use Jetson Clocks

- Battery-powered operation (significantly reduces battery life)
- When the Jetson is running on passive cooling
- For general monitoring — MAXN power mode is usually sufficient

### Enabling from Dashboard

1. Go to **Settings → Jetson Clocks**
2. Toggle **Enable**
3. The change takes effect immediately

### Enabling from Terminal

```bash
# Enable
sudo jetson_clocks

# Disable (restore defaults)
sudo jetson_clocks --restore

# Check current frequencies
sudo jetson_clocks --show
```

---

## Recommended Configurations

### Maximum Performance (AI/ML workloads)
- Power Mode: MAXN
- Jetson Clocks: Enabled
- Fan: 200–255

### Balanced (general use)
- Power Mode: MAXN (Nano) or MODE_15W_4CORE (Xavier)
- Jetson Clocks: Disabled
- Fan: Auto (100–150)

### Power Saving (battery operation)
- Power Mode: 5W
- Jetson Clocks: Disabled
- Fan: 80–100
