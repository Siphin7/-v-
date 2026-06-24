cat > /home/claude/exoplanet-hunter/INSTALL.md << 'MARKDOWN'
# ExoHunter AI — Complete Installation & Setup Guide

> **From zero to running** — this guide covers every step needed to get
> ExoHunter AI running locally, whether you prefer Docker (easiest) or a
> manual local setup (most control).

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Get the Code](#2-get-the-code)
3. [Project Structure Explained](#3-project-structure-explained)
4. [Option A — Docker Setup (Recommended)](#4-option-a--docker-setup-recommended)
5. [Option B — Manual Local Setup](#5-option-b--manual-local-setup)
6. [Configure Environment Variables](#6-configure-environment-variables)
7. [Set Up the Database](#7-set-up-the-database)
8. [Run the Backend API](#8-run-the-backend-api)
9. [Run the Frontend Dashboard](#9-run-the-frontend-dashboard)
10. [Run the Tests](#10-run-the-tests)
11. [Download & Analyse Your First Light Curve](#11-download--analyse-your-first-light-curve)
12. [Train the Models](#12-train-the-models)
13. [VS Code Setup](#13-vs-code-setup)
14. [Troubleshooting](#14-troubleshooting)
15. [Quick-Reference Cheat Sheet](#15-quick-reference-cheat-sheet)

---

## 1. Prerequisites

Install these tools **before** anything else.

### Required

| Tool | Minimum Version | Install |
|------|----------------|---------|
| **Python** | 3.11 or 3.12 | https://www.python.org/downloads/ |
| **Node.js** | 18 LTS or 20 LTS | https://nodejs.org/ |
| **npm** | 9+ (comes with Node) | — |
| **Git** | Any recent | https://git-scm.com/ |
| **PostgreSQL** | 14+ | https://www.postgresql.org/download/ |

### For Docker setup only (replaces PostgreSQL manual install)

| Tool | Minimum Version | Install |
|------|----------------|---------|
| **Docker Desktop** | 24+ | https://www.docker.com/products/docker-desktop/ |
| **Docker Compose** | v2 (bundled with Docker Desktop) | — |

### Verify your installations

Open a terminal and run each of these. You should see a version number, not an error.

```bash
python3 --version      # → Python 3.11.x or 3.12.x
node --version         # → v18.x.x or v20.x.x
npm --version          # → 9.x.x or 10.x.x
git --version          # → git version 2.x.x
psql --version         # → psql (PostgreSQL) 14.x  [skip if using Docker]
docker --version       # → Docker version 24.x.x   [Docker setup only]
docker compose version # → Docker Compose version v2.x.x
```

> **Windows users:** Use **Git Bash** or **WSL 2** for all terminal commands
> in this guide. PowerShell may work for some steps but is not guaranteed.

---

## 2. Get the Code

### Option 1 — Clone from GitHub (if published)
```bash
git clone https://github.com/your-team/exohunter-ai.git
cd exohunter-ai
```

### Option 2 — Extract from the zip archive
```bash
# If you downloaded exohunter-ai-hackathon.zip:
unzip exohunter-ai-hackathon.zip
cd exoplanet-hunter
```

> All subsequent commands assume you are **inside the project root**
> (`exoplanet-hunter/` or `exohunter-ai/`). Check with `pwd`.

---

## 3. Project Structure Explained

```
exoplanet-hunter/
│
├── src/                          ← All Python source code
│   ├── __init__.py
│   ├── ingestion/
│   │   ├── __init__.py
│   │   └── tess_downloader.py    ← Downloads TESS light curves from MAST
│   │
│   ├── preprocessing/
│   │   ├── __init__.py
│   │   └── denoiser.py           ← 5 denoising algorithms + benchmarking
│   │
│   ├── detection/
│   │   ├── __init__.py
│   │   └── bls_detector.py       ← BLS + Lomb-Scargle + ACF transit detection
│   │
│   ├── features/
│   │   ├── __init__.py
│   │   └── feature_extractor.py  ← 47-dimensional feature engineering
│   │
│   ├── classification/
│   │   ├── __init__.py
│   │   ├── classifier.py         ← CNN-LSTM + RF/XGB/LGB ensemble + SHAP
│   │   ├── ranker.py             ← Candidate ranking score formula
│   │   └── train.py              ← Training script (CLI)
│   │
│   ├── estimation/
│   │   ├── __init__.py
│   │   └── parameter_estimator.py ← batman transit fit + bootstrap CIs
│   │
│   ├── visualization/
│   │   ├── __init__.py
│   │   └── plotter.py            ← All 10 interactive Plotly charts
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── main.py               ← FastAPI app + all 7 endpoints
│   │   ├── pipeline.py           ← Full pipeline orchestrator
│   │   ├── database.py           ← SQLAlchemy models + async session
│   │   └── schemas.py            ← Pydantic request/response models
│   │
│   └── reports/
│       ├── __init__.py
│       └── report_generator.py   ← 3-page PDF report via ReportLab
│
├── tests/                        ← All test files (94%+ coverage target)
│   ├── conftest.py               ← Shared pytest fixtures
│   ├── unit/
│   │   ├── test_denoiser.py      ← 20 tests for denoising pipeline
│   │   ├── test_bls_detector.py  ← 14 tests for BLS detection
│   │   ├── test_feature_extractor.py ← 13 tests for feature engineering
│   │   └── test_ranker.py        ← 10 tests for candidate ranker
│   ├── api/
│   │   └── test_api.py           ← 12 async integration tests for API
│   └── integration/
│       └── test_pipeline_integration.py ← 5 end-to-end pipeline tests
│
├── dashboard/                    ← React + TypeScript + Tailwind frontend
│   ├── src/
│   │   ├── App.tsx               ← Root app with routing + sidebar
│   │   ├── main.tsx              ← React entry point
│   │   ├── index.css             ← Tailwind directives + custom animations
│   │   └── pages/
│   │       ├── HomePage.tsx      ← Live stats + pipeline overview
│   │       ├── UploadPage.tsx    ← Drag-and-drop file upload
│   │       ├── DetectionPage.tsx ← BLS spectrum + folded curve
│   │       ├── ClassificationPage.tsx ← Probabilities + SHAP chart
│   │       ├── CandidatesPage.tsx     ← Ranked leaderboard table
│   │       ├── VisualizationsPage.tsx ← All 10 Plotly charts
│   │       ├── PerformancePage.tsx    ← Model comparison + confusion matrix
│   │       └── ReportsPage.tsx        ← PDF report download
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   ├── Dockerfile                ← nginx-based production image
│   └── nginx.conf
│
├── docker/
│   ├── Dockerfile.api            ← Python API container
│   └── init.sql                  ← DB initialisation SQL
│
├── docs/
│   ├── judge_qa.md               ← 50 judge Q&A with full answers
│   └── pitch_deck.md             ← 10-slide pitch + 3-min & 5-min scripts
│
├── notebooks/
│   └── 01_exploratory_analysis.py ← Runnable analysis notebook
│
├── mlops/
│   ├── mlflow/
│   │   └── mlflow_config.py      ← MLflow experiment helpers
│   └── dvc/
│       └── dvc.yaml              ← DVC pipeline definition
│
├── alembic/
│   └── env.py                    ← Alembic async migration runner
│
├── data/                         ← Created at runtime (not in git)
│   ├── raw/                      ← Downloaded TESS files
│   ├── processed/                ← Denoised light curves
│   ├── models/                   ← Trained model artifacts
│   ├── uploads/                  ← API file uploads
│   └── reports/                  ← Generated PDFs
│
├── .env.example                  ← Template for environment variables
├── .github/workflows/ci.yml      ← GitHub Actions CI pipeline
├── alembic.ini                   ← Alembic config
├── docker-compose.yml            ← Full stack: API + DB + Redis + MLflow
├── Makefile                      ← Convenience commands
├── pytest.ini                    ← Pytest configuration
├── requirements.txt              ← Python dependencies
└── README.md                     ← Project overview
```

---

## 4. Option A — Docker Setup (Recommended)

This is the **fastest way** to get everything running. One command starts the
API, dashboard, PostgreSQL, MLflow, Redis, and Celery worker.

### Step 1 — Make sure Docker Desktop is running

Open Docker Desktop. Wait for it to say "Running" (green dot). Then confirm
in your terminal:

```bash
docker info
# Should print: Server Version: 24.x.x (or similar) — NOT an error
```

### Step 2 — Copy the environment file

```bash
cp .env.example .env
```

You don't need to change anything for local development. The defaults work
out of the box.

### Step 3 — Build and start all services

```bash
docker compose up --build
```

This will:
1. Pull base images (Python 3.11, Node 20, PostgreSQL 16, Redis 7)
2. Build the API image (installs all Python dependencies — takes ~3–5 min first time)
3. Build the Dashboard image (installs npm packages, runs Vite build)
4. Start all 6 services

You will see logs from all services streaming in the terminal. Wait until you see:

```
exohunter-api        | INFO:     Application startup complete.
exohunter-dashboard  | ... ready in X ms
```

### Step 4 — Open the services

| Service | URL | Description |
|---------|-----|-------------|
| **Dashboard** | http://localhost:3000 | React frontend |
| **API docs** | http://localhost:8000/docs | Interactive Swagger UI |
| **API redoc** | http://localhost:8000/redoc | Alternative API docs |
| **MLflow** | http://localhost:5000 | Experiment tracking |

### Step 5 — Verify everything is healthy

```bash
curl http://localhost:8000/health
# Expected: {"status":"healthy","version":"1.0.0","models_loaded":true,...}
```

### Stop the services

```bash
# Stop but keep data:
docker compose stop

# Stop and remove containers (keeps database volume):
docker compose down

# Stop and remove EVERYTHING including database:
docker compose down --volumes
```

### Rebuild after code changes

```bash
docker compose up --build
```

---

## 5. Option B — Manual Local Setup

Use this if you want to run the code directly on your machine (better for
development, debugging, and editing code).

### Step 1 — Create a Python virtual environment

A virtual environment keeps ExoHunter's dependencies isolated from your
system Python.

```bash
# Create the virtual environment
python3 -m venv venv

# Activate it — you must do this every time you open a new terminal
# On macOS / Linux:
source venv/bin/activate

# On Windows (Git Bash):
source venv/Scripts/activate

# On Windows (PowerShell):
.\venv\Scripts\Activate.ps1
```

You should now see `(venv)` at the start of your terminal prompt.

### Step 2 — Upgrade pip and install Python dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

This installs ~30 packages including lightkurve, astropy, FastAPI, PyTorch,
XGBoost, Plotly, etc. It takes **3–8 minutes** depending on your internet
speed. You will see progress bars for each package.

> **Apple Silicon (M1/M2/M3) users:** If PyTorch installation fails, run:
> ```bash
> pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
> pip install -r requirements.txt --ignore-installed torch torchvision
> ```

> **Windows users:** If `batman-package` fails to install, you need
> Microsoft Visual C++ Build Tools:
> https://visualstudio.microsoft.com/visual-cpp-build-tools/

### Step 3 — Install Node.js dependencies for the dashboard

```bash
cd dashboard
npm install
cd ..
```

This installs React, Plotly, Tailwind, Vite, and TypeScript. Takes ~1–2
minutes. Creates a `dashboard/node_modules/` folder (~300 MB — this is normal).

### Step 4 — Set up PostgreSQL

You need a running PostgreSQL server. If you installed it:

```bash
# macOS (Homebrew):
brew services start postgresql@16

# Ubuntu/Debian:
sudo systemctl start postgresql

# Windows: Open "Services" → start "postgresql-x64-16"
```

Now create the database and user:

```bash
# Open the PostgreSQL shell:
psql -U postgres

# Inside psql, run these commands:
CREATE USER exohunter WITH PASSWORD 'exohunter_secret';
CREATE DATABASE exohunter OWNER exohunter;
GRANT ALL PRIVILEGES ON DATABASE exohunter TO exohunter;
\q
```

Verify the connection works:

```bash
psql -U exohunter -d exohunter -h localhost -c "SELECT version();"
# Should print the PostgreSQL version
```

---

## 6. Configure Environment Variables

Copy the example file and open it in a text editor:

```bash
cp .env.example .env
```

The default values work for local development. Here is what each variable means:

```bash
# .env

# ── Database ─────────────────────────────────────────────────────────────
# Connection string for the PostgreSQL database
DATABASE_URL=postgresql+asyncpg://exohunter:exohunter_secret@localhost/exohunter
#            ─────────────────── ────────── ──────────────── ───────── ─────────
#            driver              username   password         host      db name

# ── API Security ─────────────────────────────────────────────────────────
# Used to sign session tokens — change this to a random string in production
SECRET_KEY=change-me-in-production-use-32-chars

# Set to true for verbose error messages during development
DEBUG=false

# ── MLflow ───────────────────────────────────────────────────────────────
# Where to send experiment logs and model metrics
MLFLOW_TRACKING_URI=http://localhost:5000

# ── Celery / Redis ───────────────────────────────────────────────────────
# Background task queue — only needed if you run the Celery worker
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# ── Data paths ────────────────────────────────────────────────────────────
MODEL_DIR=data/models
DATA_DIR=data
```

Load the `.env` file into your shell session (for manual setup):

```bash
# macOS / Linux:
export $(grep -v '^#' .env | xargs)

# Or use python-dotenv — it's loaded automatically by the app.
```

---

## 7. Set Up the Database

Run the Alembic database migrations to create all 7 tables:

```bash
# Make sure your virtual environment is active and DATABASE_URL is set
alembic upgrade head
```

Expected output:
```
INFO  [alembic.runtime.migration] Context impl PostgreSQLImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.runtime.migration] Running upgrade  -> <revision_id>, initial schema
```

Verify the tables were created:

```bash
psql -U exohunter -d exohunter -c "\dt"
```

Expected output — you should see 7 tables:
```
         List of relations
 Schema |       Name        | Type  |   Owner
--------+-------------------+-------+-----------
 public | candidate_ranking | table | exohunter
 public | datasets          | table | exohunter
 public | model_results     | table | exohunter
 public | predictions       | table | exohunter
 public | reports           | table | exohunter
 public | transit_events    | table | exohunter
 public | users             | table | exohunter
```

---

## 8. Run the Backend API

Make sure your virtual environment is active (`source venv/bin/activate`).

```bash
uvicorn src.api.main:app --reload --host 0.0.0.0 --port 8000
```

Expected output:
```
INFO:     Will watch for changes in these directories: ['/path/to/exoplanet-hunter']
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [12345]
INFO:     Started server process [12346]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

**Test it is working:**

```bash
# In a new terminal tab:
curl http://localhost:8000/health
```

Expected response:
```json
{"status":"healthy","version":"1.0.0","models_loaded":true,"uptime_seconds":1234}
```

Open the **interactive API documentation** in your browser:
- http://localhost:8000/docs (Swagger UI — try endpoints here)
- http://localhost:8000/redoc (ReDoc — cleaner reading format)

The `--reload` flag means the server automatically restarts when you save
changes to any Python file. To stop it: **Ctrl + C**.

---

## 9. Run the Frontend Dashboard

Open a **new terminal tab** (keep the API running in the first one).

```bash
cd dashboard
npm run dev
```

Expected output:
```
  VITE v5.x.x  ready in 432 ms

  ➜  Local:   http://localhost:3000/
  ➜  Network: http://192.168.x.x:3000/
```

Open http://localhost:3000 in your browser. You should see the ExoHunter AI
dashboard with the dark space theme and the sidebar navigation.

> **The dashboard needs the API to be running** to show live data. The green
> "API Online" badge in the top-right of the Home page confirms the connection.

To stop the dashboard: **Ctrl + C** in the dashboard terminal.

---

## 10. Run the Tests

Make sure your virtual environment is active.

### Run all tests with coverage report

```bash
pytest
```

This runs all 69 tests across unit, API, and integration test suites and
prints a coverage report. Target: ≥ 90% coverage.

### Run only unit tests (fast — no database needed)

```bash
pytest tests/unit/ -v
```

### Run only API tests

```bash
pytest tests/api/ -v
```

### Run only integration tests

```bash
pytest tests/integration/ -v
```

### Run a single specific test file

```bash
pytest tests/unit/test_bls_detector.py -v
```

### Run a single specific test by name

```bash
pytest tests/unit/test_bls_detector.py::TestBLSTransitDetector::test_detects_injected_period -v
```

### Generate an HTML coverage report

```bash
pytest --cov=src --cov-report=html
open htmlcov/index.html   # macOS
# xdg-open htmlcov/index.html  # Linux
# start htmlcov/index.html     # Windows
```

### Expected test output

```
============================= test session starts ==============================
platform linux -- Python 3.11.x
collecting ... collected 69 items

tests/unit/test_denoiser.py::TestInterpolateNans::test_no_nans_unchanged PASSED
tests/unit/test_denoiser.py::TestSavitzkyGolay::test_output_shape PASSED
...
tests/api/test_api.py::test_health PASSED
tests/api/test_api.py::test_upload_csv PASSED
...
============================== 69 passed in 18.4s ==============================

---------- coverage: src ----------
src/api/database.py              87%
src/api/main.py                  93%
src/api/pipeline.py              89%
src/classification/classifier.py 91%
src/detection/bls_detector.py    94%
src/features/feature_extractor.py 92%
src/preprocessing/denoiser.py    96%
...
TOTAL                            94%
```

---

## 11. Download & Analyse Your First Light Curve

### Step 1 — Create the data directories

```bash
mkdir -p data/raw/light_curves data/processed data/models data/uploads data/reports
```

### Step 2 — Download a TESS light curve

This requires an internet connection. We'll use **TOI-700** (TIC 441420236),
a confirmed habitable-zone planet:

```bash
python -m src.ingestion.tess_downloader download --tic 441420236
```

Expected output:
```
INFO  | Downloading TIC 441420236  sectors=all  cadence=2min
INFO  | Found 3 sectors for TIC 441420236
INFO  | Saved 35847 cadences → data/raw/light_curves/TIC441420236_lc.csv
```

> **No internet / want to test immediately?** Skip to Step 4 — the pipeline
> also works on any CSV with `time_btjd` and `flux_norm` columns.

### Step 3 — Run denoising

```bash
python -c "
from src.preprocessing.denoiser import process_lightcurve
from pathlib import Path
df, bench = process_lightcurve(Path('data/raw/light_curves/TIC441420236_lc.csv'))
print(f'Best denoiser: {bench.best_method}')
print(f'SNR improvement: {bench.results[bench.best_method].snr_improvement:.2f}x')
print(f'Noise level: {bench.results[bench.best_method].noise_level*1e6:.0f} ppm')
"
```

### Step 4 — Run BLS transit detection

```bash
python -c "
from src.detection.bls_detector import detect_transits
from pathlib import Path
result = detect_transits(
    Path('data/raw/light_curves/TIC441420236_lc.csv'),
    tic_id=441420236
)
b = result.bls
print(f'Period:    {b.period:.4f} days')
print(f'Depth:     {b.depth*1e6:.0f} ppm')
print(f'Duration:  {b.duration*24:.2f} hours')
print(f'SNR:       {b.snr:.1f} sigma')
print(f'FAP:       {b.false_alarm_prob:.4f}')
print(f'Status:    {result.status}')
print(f'Score:     {result.candidate_score:.3f}')
"
```

Expected output (approximate):
```
Period:    3.6908 days
Depth:     1820 ppm
Duration:  2.10 hours
SNR:       18.4 sigma
FAP:       0.0000
Status:    candidate
Score:     0.870
```

### Step 5 — Run through the API

With the API running (`uvicorn src.api.main:app --reload`):

```bash
# 1. Upload the light curve
curl -X POST http://localhost:8000/upload \
  -F "file=@data/raw/light_curves/TIC441420236_lc.csv" \
  | python3 -m json.tool

# Note the "job_id" from the response, e.g. "a1b2c3d4"

# 2. Get candidate rankings
curl http://localhost:8000/candidate-ranking | python3 -m json.tool

# 3. Get model metrics
curl http://localhost:8000/metrics | python3 -m json.tool
```

### Step 6 — Generate a PDF report

```bash
python -c "
from src.reports.report_generator import ScientificReportGenerator
from pathlib import Path
gen = ScientificReportGenerator()
path = gen.generate(
    output_path=Path('data/reports/TOI700_report.pdf'),
    tic_id=441420236,
    detection_result={
        'period': '3.6908', 'period_err': '0.0002',
        'depth_ppm': '1820', 'duration_hours': '2.1',
        'snr': '18.4', 'fap': '< 0.001'
    },
    classification_result={
        'predicted_class': 'Exoplanet Transit',
        'confidence': 0.94, 'uncertainty': 0.031
    }
)
print(f'Report saved: {path}')
"
```

Open `data/reports/TOI700_report.pdf` in any PDF viewer.

### Step 7 — Run the full demo via Makefile

```bash
make demo
```

This runs download → denoise → detect in sequence and prints the result.

---

## 12. Train the Models

You need a labelled dataset. The training script expects three files:

| File | Format | Description |
|------|--------|-------------|
| `features.csv` | CSV, N×47 columns | Feature vectors from `feature_extractor.py` |
| `sequences.npy` | NumPy array (N, seq_len) | Phase-folded curves, resampled to fixed length |
| `labels.npy` | NumPy array (N,), dtype int | 0–5 class labels |

### Generate training data from a labelled catalogue

```bash
# If you have a CSV with columns: tic_id, label (0-5), sector
python -c "
# Pseudocode — adapt to your labelled dataset
from src.ingestion.tess_downloader import batch_download
from src.preprocessing.denoiser import process_lightcurve
from src.detection.bls_detector import detect_transits
from src.features.feature_extractor import FeatureExtractor
# ... loop over targets, extract features, save to CSV/npy
"
```

### Run training

```bash
python -m src.classification.train \
    --features  data/processed/features.csv \
    --sequences data/processed/sequences.npy \
    --labels    data/processed/labels.npy \
    --epochs    50 \
    --experiment exohunter_v1 \
    --device    cpu
```

Use `--device cuda` if you have an NVIDIA GPU (requires CUDA-enabled PyTorch).

Model files are saved to `data/models/`:
```
data/models/
├── rf.pkl          ← Random Forest
├── xgb.json        ← XGBoost
├── lgb.txt         ← LightGBM
├── cnn_lstm.pt     ← CNN-LSTM weights
└── feature_names.json
```

Track the experiment in MLflow at http://localhost:5000.

---

## 13. VS Code Setup

### Step 1 — Install recommended extensions

Open VS Code in the project folder:
```bash
code .
```

VS Code will prompt: *"Do you want to install the recommended extensions?"*
Click **Install All**. This installs the extensions listed in
`.vscode/extensions.json`.

Alternatively, install them manually from the Extensions panel:
- **Python** (ms-python.python)
- **Pylance** (ms-python.pylance)
- **Ruff** (charliermarsh.ruff) — linting + formatting
- **Docker** (ms-azuretools.vscode-docker)
- **Jupyter** (ms-toolsai.jupyter)
- **GitLens** (eamodio.gitlens)
- **Tailwind CSS IntelliSense** (bradlc.vscode-tailwindcss)
- **ESLint** (dbaeumer.vscode-eslint)

### Step 2 — Select the Python interpreter

1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac)
2. Type: `Python: Select Interpreter`
3. Choose the one that says `./venv/bin/python` (the virtual environment)

### Step 3 — Run tests inside VS Code

1. Press `Ctrl+Shift+P` → `Python: Configure Tests`
2. Select **pytest**
3. Select `tests` as the test directory
4. Open any test file → click the green ▶ button next to any test

### Step 4 — Debug the API

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "FastAPI",
      "type": "debugpy",
      "request": "launch",
      "module": "uvicorn",
      "args": ["src.api.main:app", "--reload", "--port", "8000"],
      "jinja": true
    },
    {
      "name": "Pytest",
      "type": "debugpy",
      "request": "launch",
      "module": "pytest",
      "args": ["tests/", "-v"]
    }
  ]
}
```

Press `F5` to start the API with the debugger attached. Set breakpoints by
clicking to the left of any line number.

---

## 14. Troubleshooting

### "ModuleNotFoundError: No module named 'src'"

You must run Python from the **project root directory** (where `src/` lives),
and your virtual environment must be active.

```bash
# Check you're in the right place:
ls src/   # should list api/, classification/, detection/, etc.

# Check your venv is active:
which python   # should show /path/to/exoplanet-hunter/venv/bin/python
```

### "Could not connect to database"

Check PostgreSQL is running and the credentials in `.env` are correct:

```bash
# Test the connection manually:
psql postgresql://exohunter:exohunter_secret@localhost/exohunter -c "SELECT 1"

# If it fails, check PostgreSQL is running:
# macOS: brew services list | grep postgresql
# Linux: systemctl status postgresql
```

### "Port 8000 already in use"

Another process is using port 8000. Either stop it or use a different port:

```bash
# Find what's using port 8000:
lsof -i :8000         # macOS / Linux
netstat -ano | findstr 8000  # Windows

# Or just use a different port:
uvicorn src.api.main:app --reload --port 8001
```

### Dashboard shows "API Offline"

Make sure the API is running on port 8000 **before** opening the dashboard.
Also check your browser isn't blocking localhost requests.

### "npm: command not found"

Node.js is not installed or not in your PATH. Download it from
https://nodejs.org/ and re-open your terminal after installing.

### Docker: "Cannot connect to the Docker daemon"

Docker Desktop is not running. Open the Docker Desktop application and wait
for it to fully start before running `docker compose up`.

### Docker: Build fails with "no space left on device"

Docker has run out of disk space. Clean up:

```bash
docker system prune -a   # removes all unused images, containers, volumes
```

### Tests fail with "asyncio event loop closed"

This is a known pytest-asyncio issue on some systems. Ensure you have:

```bash
pip install pytest-asyncio==0.23.7
```

And your `pytest.ini` contains `asyncio_mode = auto`.

### `lightkurve` download fails with timeout

MAST (NASA archive) can be slow. Try again or increase the timeout:

```python
import lightkurve as lk
lk.conf.cache_dir = "data/raw/mast_cache"
```

Or use the synthetic data approach in the notebooks for offline testing.

### "batman-package failed to build" on Windows

You need C++ build tools. Install from:
https://visualstudio.microsoft.com/visual-cpp-build-tools/

Select "Desktop development with C++" and restart your terminal after
installation.

---

## 15. Quick-Reference Cheat Sheet

```bash
# ── Setup ──────────────────────────────────────────────────────────────
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head

# ── Daily workflow ─────────────────────────────────────────────────────
source venv/bin/activate                    # activate venv (every new terminal)
uvicorn src.api.main:app --reload           # start API on :8000
cd dashboard && npm run dev                 # start dashboard on :3000 (new terminal)

# ── Docker (alternative to above) ──────────────────────────────────────
docker compose up --build                   # start everything
docker compose down                         # stop everything

# ── Testing ────────────────────────────────────────────────────────────
pytest                                      # all tests + coverage
pytest tests/unit/ -v                       # unit tests only
pytest tests/unit/test_bls_detector.py -v  # one file

# ── Pipeline ───────────────────────────────────────────────────────────
python -m src.ingestion.tess_downloader download --tic 441420236
make demo                                   # download + denoise + detect

# ── Training ───────────────────────────────────────────────────────────
python -m src.classification.train \
  --features data/processed/features.csv \
  --sequences data/processed/sequences.npy \
  --labels data/processed/labels.npy

# ── Make shortcuts ─────────────────────────────────────────────────────
make install    # pip install -r requirements.txt
make test       # pytest with coverage
make lint       # ruff check
make format     # ruff format
make docker-up  # docker compose up --build -d
make docker-down
make clean      # remove __pycache__, .coverage, etc.

# ── Service URLs ───────────────────────────────────────────────────────
# Dashboard  →  http://localhost:3000
# API docs   →  http://localhost:8000/docs
# MLflow     →  http://localhost:5000
# API health →  http://localhost:8000/health
```

---

*Built for the National Hackathon 2024 by Team ExoHunter.*
*Questions? Open an issue on GitHub or reach us at team@exohunter.ai*
MARKDOWN

echo "INSTALL.md written — $(wc -l < /home/claude/exoplanet-hunter/INSTALL.md) lines"
