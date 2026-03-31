# Battery Monitor

Real-time battery monitoring via INA219 power sensor on WaveShare JetBot and compatible boards.

---

## Hardware

| Item | Details |
|---|---|
| Sensor | INA219 current/power monitor |
| I2C Address | `0x41` (WaveShare JetBot) |
| I2C Bus | Bus 1 (`/dev/i2c-1`) on Jetson Nano |
| Battery | 3× 18650 cells, ~12.6V fully charged |

> **Note:** The INA219 address `0x41` is specific to WaveShare JetBot. Other boards may use a different address or not have an INA219 at all. The dashboard handles this gracefully — it shows "INA219 not available" without crashing.

---

## Readings

| Measurement | Description | Notes |
|---|---|---|
| Voltage | Battery pack voltage (V) | Always accurate |
| Current | Charge current (mA) | Only shown when charger connected |
| Power | Power consumption (W) | Only shown when charger connected |
| State | Full / Good / Low / Critical | Based on voltage thresholds |
| Percent | Estimated charge % | Linear approximation from voltage |

---

## Voltage Reference

| Voltage | State | Indicator |
|---|---|---|
| ≥ 12.4V | Full | Green |
| 11.5V – 12.4V | Good | Green |
| 10.5V – 11.5V | Low | Yellow |
| 9.5V – 10.5V | Critical | Red |
| < 9.5V | Depleted | Red |

---

## Charging Detection

The INA219 shunt resistor on the WaveShare JetBot is only in the **charge path**, not in the discharge path. This means:

- **On battery only:** Voltage is accurate, current and power show `—`
- **Charger connected:** All readings are accurate, `⚡ charging` badge shown

Charging is detected when: `shunt voltage > 0.01mV` AND `current > 50mA`

---

## Dashboard Card

The Battery card appears on the main Dashboard page showing:
- Voltage in large display
- Percentage with progress bar (color changes by state)
- Current and Power in sub-cards (shows `—` on battery only)
- State label (FULL / GOOD / LOW / CRITICAL) with charging indicator

The Battery page (`/battery`) shows full history graphs and detailed readings.

---

## Alerts

Configure battery alerts at **Alerts → Rules**:

| Suggested rule | Metric | Threshold |
|---|---|---|
| Low battery | Battery voltage | < 11.5V |
| Critical battery | Battery voltage | < 10.5V |

Notifications via Gmail or Telegram — see [Alerts](Alerts).

---

## Troubleshooting

### Battery shows "INA219 not available"

```bash
# Check if INA219 responds on I2C bus 1
python3 -c "
import smbus2
bus = smbus2.SMBus(1)
try:
    bus.read_byte(0x41)
    print('INA219 found at 0x41')
except:
    print('INA219 not found at 0x41')
bus.close()
"
```

If not found:
1. Check physical I2C connection between the expansion board and Jetson
2. Verify `/dev/i2c-1` is mounted in the container (see [Hardware Overview](Hardware-Overview))
3. Re-run `bash install.sh update` to re-detect I2C buses

### Voltage reads 99V or obviously wrong

The INA219 configuration register may be set incorrectly. Restart the backend:

```bash
docker compose restart backend
```

### Current always shows `—` even with charger connected

This is normal behavior for the WaveShare JetBot — the shunt resistor is only in the charge path. Current is only measurable when the 12.6V charger is connected and actively charging.

### First time using the battery — no output

Connect the 12.6V charger for a few seconds to activate the battery protection circuit. This is required only once when batteries are first installed or after the battery has been fully disconnected.
