# ML Workspace

Run Python ML scripts inside the `jetson-ai` Docker container directly from the dashboard — no SSH, no terminal needed.

---

## Requirements

- `jetson-ai:latest` Docker image must be built on the Jetson
- `~/jetson-workspace/` directory must exist
- For object detection examples: MobileNetSSD model files in `~/jetson-workspace/models/`

---

## Available Libraries

| Library | Version | Use |
|---|---|---|
| Python | 3.12.3 | Runtime |
| OpenCV | 4.13.0 | Computer vision, DNN inference |
| NumPy | 2.4.2 | Numerical computing |
| scikit-learn | 1.8.0 | ML algorithms |
| pandas | 3.0.1 | Data analysis |
| matplotlib | 3.10.8 | Charts and plots |

---

## Tabs

### Run Tab

Write and execute Python scripts. The script runs inside `jetson-ai` with access to:
- `/workspace/models/` → `~/jetson-workspace/models/`
- `/workspace/datasets/` → `~/jetson-workspace/datasets/`
- `/workspace/projects/` → `~/jetson-workspace/projects/`
- GPU devices: `/dev/nvhost-ctrl`, `/dev/nvhost-ctrl-gpu`, `/dev/nvhost-gpu`
- Camera: `/dev/video0`

**Built-in examples** — click to load in the editor:

| Example | What it does | Output |
|---|---|---|
| System Check | Verifies Python, libraries and GPU devices | Log output |
| Train Classifier | Random Forest on digits dataset | `models/digits_classifier.pkl` |
| Object Detection | MobileNetSSD inference on synthetic image | Log with detections |
| Data Analysis | pandas statistics + matplotlib charts | `projects/sensor_analysis.png` |
| Live Camera Detection | IMX219 capture + MobileNetSSD | `projects/camera_detection.jpg` |

### Jobs Tab

View all submitted jobs with real-time log streaming. Click any job to see full output. Cancel running jobs. Delete history entries.

**Status indicators:**
- 🟡 Yellow — pending / queued
- 🔵 Blue pulsing — running
- 🟢 Green — completed successfully
- 🔴 Red — failed or error

### Models Tab

Lists all files in `~/jetson-workspace/models/`. Supported formats:

| Extension | Framework |
|---|---|
| `.pkl` | scikit-learn |
| `.onnx` | ONNX |
| `.pt` `.pth` | PyTorch |
| `.h5` | Keras / TensorFlow |
| `.trt` | TensorRT |
| `.caffemodel` | Caffe |

### Datasets Tab

Lists all items in `~/jetson-workspace/datasets/`. Shows file/directory size. Add datasets via SCP:

```bash
scp my_dataset.zip jetbot@192.168.1.138:~/jetson-workspace/datasets/
scp -r images/ jetbot@192.168.1.138:~/jetson-workspace/datasets/
```

---

## Object Detection Setup

MobileNetSSD models must be downloaded once to the Jetson:

```bash
wget -O ~/jetson-workspace/models/MobileNetSSD_deploy.prototxt \
  "https://raw.githubusercontent.com/PINTO0309/MobileNet-SSD-RealSense/master/caffemodel/MobileNetSSD/MobileNetSSD_deploy.prototxt"

wget -O ~/jetson-workspace/models/MobileNetSSD_deploy.caffemodel \
  "https://github.com/PINTO0309/MobileNet-SSD-RealSense/raw/master/caffemodel/MobileNetSSD/MobileNetSSD_deploy.caffemodel"
```

After downloading they appear in the **Models tab** and all detection examples will work.

**Inference performance on Jetson Nano (CPU):** ~202ms per frame (~5 FPS theoretical).

---

## Live Camera Detection

The **Live Camera Detection** example:

1. Captures a RAW10 frame from the IMX219 CSI camera via `v4l2-ctl`
2. Debayers the raw data (same pipeline as the Camera page)
3. Runs MobileNetSSD inference
4. Draws bounding boxes with labels and confidence
5. Saves the annotated image to `~/jetson-workspace/projects/camera_detection.jpg`

If CSI capture fails it automatically falls back to USB camera.

**Detected classes:** background, aeroplane, bicycle, bird, boat, bottle, bus, car, cat, chair, cow, diningtable, dog, horse, motorbike, person, pottedplant, sheep, sofa, train, tvmonitor.

---

## Writing Your Own Scripts

Scripts have access to all workspace paths and GPU devices:

```python
import cv2, numpy as np, sklearn, pandas as pd, matplotlib
import os, subprocess

# Workspace paths
models_dir   = "/workspace/models/"
datasets_dir = "/workspace/datasets/"
projects_dir = "/workspace/projects/"

# Save a model
import pickle
with open("/workspace/models/my_model.pkl", "wb") as f:
    pickle.dump(model, f)

# Save a plot
import matplotlib.pyplot as plt
plt.savefig("/workspace/projects/my_chart.png")
```

---

## ML Templates

Example scripts are stored in `ml_templates/` (versioned in the repository):

```
ml_templates/
└── camera_detection.py    # Live camera + MobileNetSSD detection
```

These are loaded by the backend when you select a built-in example. You can add your own templates here and they will appear after a backend restart.

---

## Architecture

```
Dashboard Backend (FastAPI)
    │
    ├── ml_runner.py — submits job in background thread
    │       │
    │       ├── Writes script to ~/jetson-workspace/scripts/
    │       ├── Launches jetson-ai container via Docker SDK
    │       │       volumes: ~/jetson-workspace → /workspace
    │       │       devices: GPU + /dev/video0
    │       ├── Streams logs in real time
    │       └── Saves result to data/ml_jobs.db
    │
    └── ml.py — REST API
            GET  /api/ml/status
            GET  /api/ml/jobs
            POST /api/ml/jobs      (submit)
            GET  /api/ml/jobs/{id}/log
            POST /api/ml/jobs/{id}/cancel
            GET  /api/ml/models
            GET  /api/ml/datasets
            GET  /api/ml/examples
```

---

## Troubleshooting

### ML Workspace shows UNAVAILABLE

```bash
# Check if jetson-ai image exists
docker images | grep jetson-ai

# If missing, rebuild
cd ~/jetson-docker
docker build -t jetson-ai:latest .
```

### Job fails with "No such file"

The workspace directory must exist:
```bash
mkdir -p ~/jetson-workspace/{models,datasets,projects,scripts}
```

### Camera detection fails

Check `/dev/video0` is accessible:
```bash
docker run --rm --device=/dev/video0 jetson-ai:latest python3 -c "
import cv2; cap=cv2.VideoCapture('/dev/video0')
print('Camera:', cap.isOpened()); cap.release()
"
```

### Job runs but produces no output

Check backend logs:
```bash
docker logs jetson-dashboard-backend 2>&1 | grep -i "ml\|job" | tail -20
```
