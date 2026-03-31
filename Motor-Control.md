# Motor Control

Full motor control for WaveShare JetBot via PCA9685 Motor Driver HAT and TB6612FNG dual H-bridge.

---

## Hardware Requirements

| Component | Details |
|---|---|
| Motor Driver HAT | WaveShare Motor Driver HAT (PCA9685 + TB6612FNG) |
| I2C Address | `0x60` (PCA9685) |
| I2C Bus | Bus 1 (`/dev/i2c-1`) on Jetson Nano |
| Motors | 2× DC motors — Left wheel (motor1) and Right wheel (motor2) |
| Power | 6–12V battery via VIN terminal on the HAT |

---

## How It Works

The backend uses `adafruit-circuitpython-motorkit` with Blinka (Adafruit's hardware abstraction layer). Blinka auto-detects the Jetson Nano board and provides the correct I2C interface.

**Why not smbus2 directly?** The TB6612FNG on the WaveShare HAT requires a specific PWM scheme that adafruit-motorkit handles correctly. Direct smbus2 control of the PCA9685 channels does not produce the right signals for the H-bridge.

```
Browser → REST API → motor_controller.py → MotorKit → PCA9685 → TB6612FNG → DC Motors
```

---

## Motor Mapping

Confirmed physical mapping on WaveShare JetBot:

| MotorKit | Physical |
|---|---|
| `motor1` | Left wheel |
| `motor2` | Right wheel |

Throttle range: `-1.0` (full reverse) to `1.0` (full forward). `None` = coast (stop).

---

## Control Modes

### Control Tab
- **Virtual Joystick** — drag to steer, touch-friendly, works on mobile
- **WASD / Arrow keys** — keyboard control
- **Speed slider** — set maximum speed (10%–100%)
- **Emergency Stop** — SPACE key or red button, stops both motors instantly

### Patterns Tab

Pre-programmed movement sequences:

| Pattern | Description |
|---|---|
| Square | Forward → turn right × 4 |
| Zigzag | Alternating left/right curves |
| Spin 360° | Full rotation in place |
| Figure 8 | Left loop then right loop |
| Circle L / R | Continuous left or right circle |
| Triangle | 3 sides with 120° turns |
| Bounce | Forward and back × 3 |

Click a pattern to start. Click again or press Stop to interrupt.

### Sequence Tab

Build custom multi-step sequences:

1. Click **+ Add Step**
2. Choose action: Forward, Backward, Spin Left/Right, Curve Left/Right, Stop/Pause
3. Set speed (0.1–1.0) and duration in seconds
4. Reorder steps with ↑↓ arrows
5. Click **▶ RUN SEQUENCE**

Each step shows a progress bar while executing.

### Precision Tab

Independent control of each wheel:

- Two vertical sliders: Left wheel and Right wheel
- Range: -1.0 (full reverse) to +1.0 (full forward)
- Fine adjustment buttons: `−−` `−` `+` `++`
- **Link motors** toggle — moves both sliders together
- Useful for calibrating if one wheel is faster than the other

---

## REST API

The motor endpoints are available at `/api/motor/`:

```bash
# Get status
GET /api/motor/status

# Set both motors
POST /api/motor/set
{"left": 0.5, "right": 0.5}

# Directional commands
POST /api/motor/forward   {"speed": 0.6}
POST /api/motor/backward  {"speed": 0.6}
POST /api/motor/left      {"speed": 0.5}
POST /api/motor/right     {"speed": 0.5}
POST /api/motor/stop
```

---

## Troubleshooting

### Motor Control shows UNAVAILABLE

```bash
# Check if PCA9685 is detected
docker exec jetson-dashboard-backend python3 -c "
from services.motor_controller import get_motor_controller
mc = get_motor_controller()
print(mc.get_status())
"
```

**If `available: False`:**

1. Verify I2C device is mounted in container:
```bash
docker inspect jetson-dashboard-backend | python3 -c "
import json,sys; d=json.load(sys.stdin)[0]
for dev in d['HostConfig']['Devices']: print(dev['PathOnHost'])
"
# Should show /dev/i2c-1
```

2. If `/dev/i2c-1` is missing, re-run the installer:
```bash
bash /opt/jetson-dashboard/install.sh update
docker compose down && docker compose up -d
```

3. Verify PCA9685 responds on the I2C bus:
```bash
python3 -c "
import smbus2
bus = smbus2.SMBus(1)
val = bus.read_byte_data(0x60, 0x00)
print(f'PCA9685 MODE1: 0x{val:02X}')
bus.close()
"
```

### Motors not moving (Motor Control shows READY but no movement)

- Check that the battery switch on the Motor HAT is **ON**
- Check that the battery has sufficient voltage (>10.5V)
- Verify motor wires are connected to the correct terminals (MA/MB)
- If first time using the battery: connect the charger briefly to activate the battery protection circuit

### Motor spins in wrong direction

Swap the two motor wires on the terminal block for that motor. No software change needed.

---

## Safety Notes

- Always set speed to 0 (Stop) before leaving the Motor Control page — the page sends a stop command automatically on close, but physical stops are always safer
- The Emergency Stop (SPACE key) stops both motors immediately regardless of any running pattern or sequence
- Maximum recommended speed for indoor use: 60–70%
