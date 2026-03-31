# Camera Setup

Jetson Dashboard supports two camera types: **IMX219 CSI** and **USB cameras**. The camera type is auto-detected on first stream start.

---

## Supported Cameras

| Type | Format | Resolution | Pipeline |
|---|---|---|---|
| IMX219 CSI | RAW10 Bayer (RG10) | 3264×2464 native → 640×480 output | v4l2 → debayer → resize |
| USB MJPEG | MJPEG native | 1280×720 | Direct JPEG from camera |
| USB YUYV | YUYV 4:2:2 | 1280×720 | YUV → RGB → JPEG |

---

## IMX219 CSI Camera

### How it works

The CSI pipeline does **not** use `nvargus-daemon` or GStreamer. It uses `v4l2-ctl` directly:

1. Capture RAW10 Bayer frame at native 3264×2464 resolution
2. Debayer using OpenCV (`COLOR_BayerBG2BGR_EA`)
3. Apply white balance and CLAHE contrast enhancement
4. Resize to 640×480
5. Save as JPEG

This approach works on Ubuntu 24.04 with kernel 4.9-tegra where GStreamer pipelines are unavailable.

### Frame rate

~1 frame per 1.5 seconds — limited by the RAW capture pipeline on this hardware. This is by design for monitoring purposes.

### Helper scripts

The installer creates two scripts on the host automatically:

| Script | Location | Purpose |
|---|---|---|
| `jetson-cam-start.sh` | `/usr/local/bin/` | Launches capture with correct PYTHONPATH |
| `jetson-cam-stop.sh` | `/usr/local/bin/` | Kills all camera processes cleanly |

These are created by `install.sh` with the correct Python binary and PYTHONPATH for your system. If the camera stops working after a Python update, re-run:

```bash
bash /opt/jetson-dashboard/install.sh update
```

### Testing the camera manually

```bash
# Test from the Jetson host directly
/usr/local/bin/jetson-cam-start.sh /tmp/test.jpg 50000
ls -lh /tmp/test.jpg   # Should be a valid JPEG > 10KB

# Test from inside the container
docker exec jetson-dashboard-backend bash -c "
nsenter --target 1 --mount -- /usr/local/bin/jetson-cam-start.sh /tmp/test.jpg 50000
echo exit_code=\$?
"
```

### Exposure adjustment

The default exposure is `50000` (indoor lighting). Adjust in `camera.py`:

```python
CSI_EXPOSURE = "50000"   # Indoor — increase for darker environments
# CSI_EXPOSURE = "2495"  # Outdoor / bright light
```

---

## USB Camera

USB cameras are auto-detected. The dashboard tries MJPEG first, then falls back to YUYV.

### Device path

Default device: `/dev/video0`

If your USB camera is on a different device:

```bash
# List available video devices
ls /dev/video*

# Check camera formats
v4l2-ctl --device=/dev/video1 --list-formats
```

Update `CAMERA_DEVICE` in `backend/api/camera.py`:

```python
CAMERA_DEVICE = "/dev/video1"
```

Then rebuild:

```bash
cd /opt/jetson-dashboard
docker compose down && docker compose up -d --build
```

---

## Camera Not Working?

### Check 1 — Device mounted in container

```bash
docker inspect jetson-dashboard-backend | python3 -c "
import json,sys
d=json.load(sys.stdin)[0]
for dev in d['HostConfig']['Devices']:
    print(dev['PathOnHost'])
"
# Should show /dev/video0
```

### Check 2 — Backend logs

```bash
docker logs jetson-dashboard-backend 2>&1 | grep -i camera | tail -20
```

Common errors:

| Error | Cause | Fix |
|---|---|---|
| `CSI capture failed code=1` | Wrong PYTHONPATH | Re-run `install.sh update` |
| `No such file /dev/video0` | Camera not connected | Check hardware connection |
| `v4l2-ctl: command not found` | v4l2-utils missing on host | `sudo apt-get install v4l-utils` |
| `Permission denied /dev/video0` | Container missing device | Restart with `docker compose down && docker compose up -d` |

### Check 3 — Test script directly

```bash
cat /usr/local/bin/jetson-cam-start.sh
# Verify PYTHONPATH points to a directory that exists and contains cv2
```

---

## Auto-stop Behavior

The camera stream automatically stops **15 seconds** after the last browser client disconnects. This frees CPU resources when the Camera page is not in use.

The stream restarts automatically when you open the Camera page again.
