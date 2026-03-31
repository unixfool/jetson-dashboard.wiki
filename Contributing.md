# Contributing

Jetson Dashboard is an open source project. Contributions are welcome.

---

## Ways to Contribute

- **Bug reports** — open an issue with logs and steps to reproduce
- **Feature requests** — open an issue describing the feature and use case
- **Pull requests** — bug fixes, new features, documentation improvements
- **Testing** — test on different JetPack versions and report results
- **Documentation** — improve or translate the wiki

---

## Development Setup

### Requirements

- NVIDIA Jetson device (for testing hardware features)
- Docker + Docker Compose v2
- Git
- Python 3.10+ (for backend linting)
- Node.js 18+ (for frontend linting, on your PC)

### Clone and run locally

```bash
git clone https://github.com/unixfool/jetson-dashboard.git
cd jetson-dashboard

# Copy environment
cp env.example .env
# Edit .env — set JETSON_IP to your Jetson's IP

# Build and start
docker compose up -d --build

# Watch backend logs
docker logs jetson-dashboard-backend -f
```

---

## Project Structure

```
jetson-dashboard/
├── backend/          FastAPI backend
│   ├── api/          Route handlers (one file per feature)
│   ├── collectors/   Hardware data collectors
│   └── services/     Background services
├── frontend/         React frontend
│   └── src/
│       ├── pages/    One page component per route
│       ├── components/
│       ├── store/    Zustand state
│       └── utils/
├── docker/           Dockerfiles + nginx config
├── scripts/          release.sh, deploy.sh
└── docs/             GitHub Pages landing page
```

---

## Coding Standards

### Backend (Python)

- FastAPI routers with async handlers where possible
- Logging with `[INFO/WARNING/ERROR]` prefix
- All host commands via `nsenter --target 1 --mount --`
- Graceful degradation when hardware is not available
- Verify syntax before committing: `python3 -m py_compile <file>`

```python
# Good
logger.info("[INFO] Feature initialized")
logger.warning("[WARNING] Hardware not found — continuing without it")
logger.error(f"[ERROR] Operation failed: {exc}")
```

### Frontend (React)

- Functional components only
- Zustand for global state
- Tailwind utility classes only — no custom CSS except in `index.css`
- Dark/Light theme via CSS variables — never hardcode colors
- `apiFetch()` from `utils/format.js` for all API calls

```jsx
// Good — uses theme variables
<div style={{color: 'var(--color-text)'}}>
// Bad — hardcodes color
<div style={{color: '#e2e8f8'}}>
```

### Commit Messages

Use conventional commit format for clean changelogs:

```
feat: add OLED configurator page
fix: camera PYTHONPATH detection on Ubuntu 24
chore: bump adafruit-motorkit to 1.6.20
docs: add Motor Control wiki page
refactor: simplify battery voltage calculation
```

---

## Adding a New Feature

### Backend

1. Create `backend/api/my_feature.py` with a FastAPI router
2. Register the router in `backend/main.py`
3. If hardware-dependent, handle the case where hardware is unavailable gracefully

```python
# backend/api/my_feature.py
from fastapi import APIRouter
router = APIRouter()

@router.get("/my_feature/status")
async def my_feature_status():
    return {"available": True, "data": ...}
```

```python
# backend/main.py
from api.my_feature import router as my_feature_router
app.include_router(my_feature_router, prefix="/api", dependencies=[Depends(require_auth)])
```

### Frontend

1. Create `frontend/src/pages/MyFeaturePage.jsx`
2. Add route in `frontend/src/App.jsx`
3. Add nav item in `frontend/src/components/layout/Layout.jsx`

```jsx
// App.jsx
import MyFeaturePage from './pages/MyFeaturePage'
// ...
<Route path="my-feature" element={<MyFeaturePage />} />
```

```javascript
// Layout.jsx — add to appropriate NAV_GROUPS section
{ path: '/my-feature', icon: SomeIcon, label: 'My Feature' }
```

---

## Pull Request Guidelines

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Make your changes
4. Test on a real Jetson if the feature involves hardware
5. Verify Python syntax: `python3 -m py_compile backend/api/*.py`
6. Commit with a descriptive message
7. Push and open a Pull Request

### PR Description Should Include

- What the feature/fix does
- Which hardware was tested on (Jetson model, JetPack version)
- Screenshots for UI changes
- Any breaking changes or migration steps

---

## Reporting Bugs

Open an issue at [github.com/unixfool/jetson-dashboard/issues](https://github.com/unixfool/jetson-dashboard/issues) with:

```
**Device:** Jetson Nano Developer Kit
**JetPack:** 4.6.4
**Dashboard version:** v1.3.1
**Description:** Brief description of the issue
**Steps to reproduce:**
1. ...
2. ...
**Expected behavior:** ...
**Actual behavior:** ...
**Logs:**
```
docker logs jetson-dashboard-backend --tail=50
```
```

---

## License

MIT License — contributions are accepted under the same license.
