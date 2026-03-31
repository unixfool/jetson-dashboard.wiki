# Getting Started

This page covers everything you need to install Jetson Dashboard from scratch.

---

## Requirements

| Requirement | Notes |
|---|---|
| NVIDIA Jetson device | Nano, NX, AGX, Orin — any model |
| JetPack 4.x / 5.x / 6.x | Or Ubuntu 22/24 with L4T kernel |
| Docker + Docker Compose v2 | `docker compose` (with space) required |
| Internet connection | Required for first install only |
| Camera (optional) | IMX219 CSI or any USB UVC camera |

---

## One-line Install (Recommended)

Run this on your Jetson:

```bash
curl -fsSL https://raw.githubusercontent.com/unixfool/jetson-dashboard/main/install.sh | bash
```

The installer will automatically:
- Check dependencies and disk space
- Clone the repository to `/opt/jetson-dashboard`
- Detect your Jetson model and L4T version
- **Detect all I2C buses** and configure `docker-compose.yml`
- **Detect Python environment** and configure camera scripts
- Generate secure credentials (username, password, JWT secret)
- Build Docker images (10–30 min on first build)
- Start the dashboard

At the end you will see your credentials — **save them**, they are not shown again.

---

## Manual Install

```bash
# 1. Clone the repository
git clone https://github.com/unixfool/jetson-dashboard.git /opt/jetson-dashboard
cd /opt/jetson-dashboard

# 2. Configure environment
cp env.example .env
nano .env   # Set JETSON_IP to your Jetson's IP address

# 3. Run setup scripts (camera + I2C detection)
bash install.sh

# OR build and start manually
docker compose up -d --build
```

---

## Accessing the Dashboard

After installation:

| URL | Description |
|---|---|
| `https://<JETSON_IP>:8443` | Main dashboard (HTTPS) |
| `http://<JETSON_IP>:8080` | Redirects to HTTPS |

On first access the browser will warn about the self-signed certificate.
Click **Advanced → Continue** (or **Accept the Risk**) to proceed.

To remove the warning permanently, install the certificate:

```bash
cd /opt/jetson-dashboard
bash scripts/export-cert.sh
```

---

## First Login

If `AUTH_ENABLED=true` in your `.env`:

1. Enter the username and password shown at the end of installation
2. If 2FA is enabled, open Google Authenticator and enter the 6-digit code
3. You are logged in — token is valid for 24 hours

Default credentials (if not changed):
- Username: `admin`
- Password: shown during install (auto-generated)

---

## Install Script Options

```bash
./install.sh                        # Default install
./install.sh --port 8081            # Custom HTTP port
./install.sh --dir ~/my-dashboard   # Custom install directory
./install.sh update                 # Update to latest version
./install.sh uninstall              # Remove completely
./install.sh status                 # Show container status
./install.sh logs backend           # Stream backend logs
./install.sh --help                 # Show all options
```

---

## Environment Variables (.env)

```env
# Security
AUTH_ENABLED=true           # Set to false to disable login
AUTH_USERNAME=admin
AUTH_PASSWORD=yourpassword
AUTH_SECRET=your-jwt-secret
AUTH_TOKEN_TTL=86400        # Token TTL in seconds (24h)

# Network
DASHBOARD_PORT=8080         # HTTP port (HTTPS always 8443)
JETSON_IP=192.168.1.100     # Your Jetson's IP address

# Hardware override (leave empty for auto-detection)
JETSON_MODEL=
JETPACK_VERSION=
CUDA_VERSION=

# Backend
METRICS_INTERVAL=1.5        # WebSocket push interval in seconds
```

---

## Updating

```bash
cd /opt/jetson-dashboard
bash scripts/deploy.sh
```

This pulls the latest release, rebuilds Docker images, and restarts services.
See [Release & Deploy](Release-and-Deploy) for the full workflow.

---

## Uninstalling

```bash
cd /opt/jetson-dashboard
./install.sh uninstall
```

This stops containers, removes Docker images, and optionally removes all data and the installation directory.
