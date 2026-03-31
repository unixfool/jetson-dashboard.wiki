# Troubleshooting

Common issues and how to fix them.

---

## Dashboard shows black screen

**Cause:** JavaScript crash — usually a missing import or API response format mismatch.

**Fix:**
1. Open browser DevTools (F12) → Console tab
2. Look for red error messages
3. Check the specific component mentioned in the error

Common causes:
- Icon imported from `lucide-react` that doesn't exist in v0.383.0
- API returning `{ data: [...] }` instead of a plain array
- Component crash due to `null` data before loading

---

## Cannot login / token expired

**Symptoms:** Page loads but redirects to login, or API returns 401.

**Fix:**
1. Clear browser localStorage: F12 → Storage → Local Storage → Delete all
2. Login again with your credentials from `.env`

If you lost your credentials:
```bash
grep AUTH_PASSWORD /opt/jetson-dashboard/.env
grep AUTH_USERNAME /opt/jetson-dashboard/.env
```

---

## WebSocket not connecting (OFFLINE badge)

```bash
# Check backend is running
docker compose ps

# Check backend logs
docker logs jetson-dashboard-backend --tail=30

# Check nginx is proxying WebSocket correctly
docker logs jetson-dashboard-frontend --tail=20
```

Common causes:
- Backend container crashed (check logs for Python errors)
- SSL certificate mismatch (regenerate with `bash scripts/export-cert.sh`)
- Browser blocking WebSocket over self-signed HTTPS (accept certificate first)

---

## Camera not working

See [Camera Setup → Troubleshooting](Camera-Setup#troubleshooting) for detailed steps.

**Quick check:**
```bash
docker logs jetson-dashboard-backend 2>&1 | grep -i camera | tail -10
```

Most common fix:
```bash
sudo sed -i 's|export PYTHONPATH=.*|export PYTHONPATH="/home/jetbot/.local/lib/python3.12/site-packages"|' /usr/local/bin/jetson-cam-start.sh
docker compose restart backend
```

---

## Battery shows "INA219 not available"

See [Battery Monitor → Troubleshooting](Battery-Monitor#troubleshooting).

**Quick check:**
```bash
# Verify INA219 is on the bus
python3 -c "import smbus2; bus=smbus2.SMBus(1); bus.read_byte(0x41); print('OK'); bus.close()"

# Verify /dev/i2c-1 is mounted in container
docker inspect jetson-dashboard-backend | python3 -c "
import json,sys; d=json.load(sys.stdin)[0]
for dev in d['HostConfig']['Devices']: print(dev['PathOnHost'])"
```

**Fix if i2c-1 not mounted:**
```bash
bash /opt/jetson-dashboard/install.sh update
docker compose down && docker compose up -d
```

---

## Motor Control shows UNAVAILABLE

See [Motor Control → Troubleshooting](Motor-Control#troubleshooting).

Same fix as Battery — re-run installer to detect and mount I2C buses.

---

## Services not starting

```bash
# Check all containers
docker compose ps

# Check backend logs
docker logs jetson-dashboard-backend --tail=50

# Check frontend logs
docker logs jetson-dashboard-frontend --tail=20

# Rebuild completely
docker compose down
docker system prune -f
docker compose up -d --build
```

---

## Disk space issues

```bash
# Check available space
df -h /

# Clean Docker
docker system prune -f
docker volume prune -f

# Clean old logs
docker compose logs --no-color > /dev/null  # Force log rotation
```

The metrics database grows over time. It auto-cleans entries older than 30 days. If it grows too large:

```bash
# Check size
ls -lh /opt/jetson-dashboard/data/metrics.db

# The dashboard auto-manages retention — if it's very large, restart backend
docker compose restart backend
```

---

## Hardware metrics showing wrong values

```bash
# Check tegrastats is accessible
docker exec jetson-dashboard-backend /usr/bin/tegrastats --interval 1000 &
sleep 2 && kill %1

# Check /proc is mounted
docker exec jetson-dashboard-backend cat /proc/loadavg
```

---

## Process kill not working

Killing processes from the Processes page uses `nsenter` to reach the host PID namespace. If it fails:

```bash
# Verify nsenter works from container
docker exec jetson-dashboard-backend nsenter --target 1 --mount -- ps aux | head -5
```

If this fails, verify `pid: host` is set in `docker-compose.yml`:
```yaml
backend:
  pid: host
```

---

## 2FA locked out

If you lose access to your TOTP authenticator app:

```bash
# Disable 2FA directly in settings file
python3 -c "
import json
with open('/opt/jetson-dashboard/data/settings.json') as f:
    s = json.load(f)
s['totp_enabled'] = False
s['totp_secret'] = None
with open('/opt/jetson-dashboard/data/settings.json', 'w') as f:
    json.dump(s, f, indent=2)
print('2FA disabled')
"
docker compose restart backend
```

---

## Useful diagnostic commands

```bash
# Backend health
curl -sk https://localhost:8443/health | python3 -m json.tool

# Backend version
curl -sk https://localhost:8443/ | python3 -m json.tool

# All running containers
docker compose ps

# Live backend logs
docker logs jetson-dashboard-backend -f

# Container resource usage
docker stats

# I2C scan from host
python3 -c "
import smbus2
for b in range(5):
    try:
        bus=smbus2.SMBus(b); found=[]
        for a in range(3,120):
            try: bus.read_byte(a); found.append(hex(a))
            except: pass
        bus.close()
        if found: print(f'Bus {b}: {found}')
    except: pass
"
```
