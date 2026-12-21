# OPT Edge — Retinal Image Quality Assessment & Clinical Triage

**OPT Edge Clinical Workspace** is an automated fundus image quality gating and clinical triage application powered by a **FastAPI** backend and an integrated **React 18** single-page UI.

## Features

1. **Triage Scanner** — Upload retinal fundus scans or launch sample audit scans to evaluate quality gates (`Q_LOW_LIGHT`, `Q_BLUR`, `Q_OVEREXPOSED`, `Q_LOW_CONTRAST`), inspect 3-class diagnostic probabilities (`Class 0 / 1 / 2`), review quadrant defect indicators, and compare original scans against anomaly heatmaps via Split View or an Interactive Blend slider.
2. **Image Gallery** — Browse filterable fundus audit scans and benchmark diagnostic charts with contrast-enhanced lightbox inspection and one-click loading into the scanner.
3. **Site Monitoring** — Compare multi-site performance (`SITE_A`, `SITE_B`, `SITE_C`), drift deltas, reject-rate alerts, grader time savings, and filterable prediction logs.
4. **Clinician Review** — Triage priority and standard queues with clinician override decisions and audit notes persisted to SQLite (`src/app/assessment_history.db`) and `reports/human_review_log.csv`.
5. **Configuration** — Inspect active accept/review routing floors, routing logic rules, calibrated model benchmark results (`MobileNetV2`, `EfficientNet-B0`, `ResNet50`), calibration metrics, and unusable-image recall reports.

> **Inference Fallback:** When PyTorch `.pt` model checkpoints are absent under `checkpoints/`, the backend automatically runs deterministic image-quality heuristic inference so the web application deploys lightly without GPU/PyTorch weights.

## Quick Start (Local)

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt

uvicorn src.api.main:app --host 127.0.0.1 --port 8000
```

Open **http://127.0.0.1:8000** (or **http://127.0.0.1:8000/docs** for OpenAPI).

Windows / Unix launcher scripts are also available at `scripts/start_ui.bat` and `scripts/start_ui.sh`.

## Deployment

### Render / Railway / Heroku
This repository includes `requirements.txt`, `Procfile`, `render.yaml`, `runtime.txt`, and a `Dockerfile`.

- **Build command:** `pip install -r requirements.txt`
- **Start command:** `uvicorn src.api.main:app --host 0.0.0.0 --port $PORT`
- **Health check:** `/health`

### Docker

```bash
docker build -t opt-edge .
docker run -p 8000:8000 opt-edge
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | React Clinical Workspace UI |
| `GET` | `/health` | Service health and DB status |
| `GET` | `/config` | Active thresholds, models, and routing summary |
| `POST` | `/analyze` | Analyze uploaded retinal image and generate heatmap |
| `GET` | `/history` | Retrieve persisted triage history |
| `POST` | `/review/{visit_id}` | Submit clinician override decision and notes |
| `GET` | `/monitoring` | Multi-site comparison, drift, and prediction log |
| `GET` | `/reports/summary` | Model benchmarks, calibration, and batch recall metrics |
| `GET` | `/gallery` | Fundus audit scan and diagnostic chart catalog |

### Azure VM (Docker)
In addition to the active Render deployment, this project has been deployed in a Docker container on an Azure Linux VM (`opt-edge-vm`).

- **Live URL:** `http://74.235.98.231:8000`
- **API Docs:** `http://74.235.98.231:8000/docs`
- **Health Check:** `http://74.235.98.231:8000/health`
- **Container Commands:**
  ```bash
  docker build -t opt-edge .
  docker run -d --name opt-edge --restart unless-stopped -p 8000:8000 opt-edge
Security: Azure NSG locks down SSH (port 22) to the admin IP and allows TCP traffic on port 8000.

### Production Deployment (Azure VM + HTTPS + CI/CD)
In addition to the active Render deployment, OPT Edge is deployed on an Azure Linux VM (`opt-edge-vm`) behind Nginx with Let's Encrypt HTTPS and automated GitHub Actions redeployment.

- **HTTPS URL:** `https://opt-edge-app-2026.eastus.cloudapp.azure.com`
- **API Docs:** `https://opt-edge-app-2026.eastus.cloudapp.azure.com/docs`
- **Health Check:** `https://opt-edge-app-2026.eastus.cloudapp.azure.com/health`
- **VM & Container:** Ubuntu Linux VM running Docker (`opt-edge` container on internal port `8000`)
- **Reverse Proxy & SSL:** Nginx routes ports `80`/`443` to `127.0.0.1:8000` with Let's Encrypt TLS certificates managed by Certbot
- **CI/CD:** GitHub Actions workflow (`.github/workflows/deploy.yml`) automatically pulls `main`, rebuilds the Docker image, and restarts the container on every push
- **Security:** Azure NSG (`opt-edge-vm-nsg`) manages inbound access on ports `22`, `80`, and `443`
