# Release & Deploy

Jetson Dashboard uses a two-script workflow: one script runs on your development PC, the other runs on the Jetson.

---

## Overview

```
Developer PC                    Jetson (production)
──────────────                  ───────────────────
scripts/release.sh              scripts/deploy.sh
  - Bump version                  - git pull latest tag
  - Generate changelog            - docker compose build (ARM64)
  - Create git tag                - docker compose up -d
  - Push to GitHub                - Health check
                                  - Save rollback point
```

---

## Release Script (PC)

Run on your development machine — **not on the Jetson**.

```bash
cd ~/jetson-dashboard

bash scripts/release.sh --patch    # 1.3.1 → 1.3.2  (bug fixes)
bash scripts/release.sh --minor    # 1.3.1 → 1.4.0  (new features)
bash scripts/release.sh --major    # 1.3.1 → 2.0.0  (breaking changes)
```

### Options

```bash
bash scripts/release.sh --patch --dry-run      # Simulate without changes
bash scripts/release.sh --patch --skip-build   # Skip Docker build validation (ARM64 builds on Jetson)
```

### What it does

1. Pre-flight checks (git, Docker, remote connectivity)
2. Validates Python syntax on all backend files
3. Validates `requirements.txt` and `docker-compose.yml`
4. Scans for hardcoded secrets
5. Bumps version in `frontend/package.json` and `VERSION`
6. Generates changelog from commit messages
7. Creates annotated git tag
8. Pushes tag and commits to GitHub

### Version source

The script reads the current version from `frontend/package.json`. Both `package.json` and the `VERSION` file must be in sync. If they drift, fix with:

```bash
# Set package.json to match VERSION
ver=$(cat VERSION)
sed -i "s/\"version\": \".*\"/\"version\": \"$ver\"/" frontend/package.json
git add frontend/package.json VERSION
git commit -m "chore: sync version to v$ver"
```

---

## Deploy Script (Jetson)

Run on the Jetson — **not on your PC**.

```bash
cd /opt/jetson-dashboard
bash scripts/deploy.sh
```

### Options

```bash
bash scripts/deploy.sh              # Pull latest release + build + restart
bash scripts/deploy.sh --version    # Show currently deployed version
bash scripts/deploy.sh --rollback   # Rollback to previous version
```

### What it does

1. Fetches latest tags from GitHub
2. Checks out the latest release tag
3. Runs `docker compose down`
4. Runs `docker compose build --no-cache`
5. Runs `docker compose up -d`
6. Waits for health checks to pass
7. Saves current version as rollback point

### Rollback

```bash
bash scripts/deploy.sh --rollback
```

Rollback requires at least two versions to have been deployed. The previous version is saved automatically on each successful deploy.

---

## Commit Message Convention

The changelog generator reads commit messages. Use these prefixes for clean changelogs:

| Prefix | Changelog section |
|---|---|
| `feat:` | ✨ New Features |
| `fix:` | 🐛 Bug Fixes |
| `chore:` | 🔧 Maintenance |
| `docs:` | 📚 Documentation |
| `refactor:` | ♻️ Refactoring |

Example:
```bash
git commit -m "feat: add OLED configurator page"
git commit -m "fix: camera PYTHONPATH detection on Ubuntu 24"
git commit -m "chore: bump adafruit-motorkit to 1.6.20"
```

---

## Full Workflow Example

```bash
# 1. Make changes on your PC
git add .
git commit -m "feat: motor control — add precision sliders tab"

# 2. Create release (skip-build because ARM64 compiles on Jetson)
bash scripts/release.sh --minor --skip-build
# → Confirms version bump, shows changelog, asks [y/N]
# → Type y

# 3. On the Jetson — deploy
cd /opt/jetson-dashboard
bash scripts/deploy.sh
# → Pulls v1.4.0, builds ARM64 images, restarts, health check

# 4. Verify
bash scripts/deploy.sh --version
# → v1.4.0
```

---

## Troubleshooting

### `Tag vX.Y.Z already exists`

A previous release script run created the tag but the deploy was not completed. Options:

```bash
# Option A: Delete the tag and re-release
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z
bash scripts/release.sh --patch --skip-build

# Option B: Just bump to next patch
bash scripts/release.sh --patch --skip-build
```

### `Working tree is not clean`

You have uncommitted changes. Commit or stash them first:

```bash
git add .
git commit -m "chore: pending changes before release"
# then re-run release.sh
```

### Deploy fails with build error

```bash
# Check disk space on Jetson
df -h

# Clear Docker build cache
docker system prune -f

# Retry
bash scripts/deploy.sh
```
