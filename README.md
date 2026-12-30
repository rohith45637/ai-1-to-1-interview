<p align="center">
  <img src="docs/assets/banner.svg" alt="ai-1-to-1-interview — Obsidian Copper Banner" width="100%" />
</p>

# ai-1-to-1-interview

An AI-powered 1-to-1 mock interview and candidate assessment platform built with **FastAPI**, **React 19**, **Vite 8**, **SQLAlchemy / SQLite**, **Google Gemini API**, and browser **Web Speech API** + webcam telemetry.

> **Canonical Repository Notice:** This repository (`rohith45637/ai-1-to-1-interview`, updated through `2026-09-08`, 18 commits) is the active canonical codebase for the AI 1-to-1 Interview project. Earlier/variant snapshots in `rohith45637/ai-interview` (`2026-08-21`) and `rohith45637/new-interview` (`2026-09-03`) are preserved separately as archival references.

---

## Overview & Problem Statement

Technical and behavioral interview preparation tools often rely on static question banks without resume context, spoken interaction, or structured rubric feedback. `ai-1-to-1-interview` addresses this by combining:
- **Resume-aware ATS scoring & tailoring** (`pypdf` / `python-docx` parsing + heuristic and Gemini-assisted extraction),
- **Interactive voice & webcam interview rooms** (Web Speech API STT/TTS with 0.90x pacing, `getUserMedia` webcam checks, thinking-breather timer, and question skip controls), and
- **Multi-dimension STAR evaluation** across 20+ curated roles and 4 calibrated difficulty tiers (`Beginner`, `Intermediate`, `Advanced`, `Expert`).

---

## Key Features

- **Dual Entry Modes:**
  - **Resume-Based Interview:** Upload PDF or DOCX resumes (subject to `MAX_UPLOAD_SIZE_MB=10`), compute 0–100 ATS compatibility scores, and generate tailored questions (`backend/app/services/resume_parser.py`, `ats_analyzer.py`).
  - **Direct Role-Based Interview:** Practice across 20+ curated roles (`Full Stack Developer`, `Cybersecurity Analyst`, `Backend`, `Cloud/DevOps`, `AI/ML`, etc.) via `backend/app/routes/roles.py`.
- **Interactive AI Interview Chamber (`frontend/src/pages/InterviewRoomPage.jsx`):**
  - Animated interviewer avatar states (`Speaking`, `Listening`, `Thinking`, `Greeting`).
  - Live candidate webcam feed (`getUserMedia`) with mic/camera toggles and audio visualization (`MediaTestPage.jsx`).
  - Voice commands & controls for *"Give Me More Time"* (30s pause) and *"Skip Question"*.
- **6-Dimension Evaluation & Analytics (`scoring_service.py`, `analytics.py`):**
  - Evaluates Technical Knowledge, Problem Solving, Communication, HR/Behavioral Performance, Resume Competency Match, and Role Alignment.
  - Tracks score trends, skill matrices (`WeakSkillsPracticePage.jsx`), and full interview scorecards (`InterviewReportPage.jsx`).
- **Vercel Serverless + Local Server Support:**
  - Runs locally via `uvicorn app.main:app` or deploys as a Vercel ASGI function via `api/index.py` and `vercel.json` (with `/tmp/interview.db` fallback when `VERCEL` is set).

---

## Tech Stack

<p align="center">
  <img src="docs/assets/tech-card.svg" alt="ai-1-to-1-interview — Verified Stack & Build Evidence" width="100%" />
</p>

| Layer | Technologies (Verified in Manifests) |
| :--- | :--- |
| **Backend API** | Python, FastAPI, Uvicorn, SQLAlchemy, Pydantic v2, `pydantic-settings`, `python-dotenv`, `python-multipart` |
| **Document & AI** | `google-genai`, `google-generativeai`, `pypdf`, `python-docx`, `httpx` |
| **Frontend UI** | React `19.2.8`, Vite `8.2.0`, Tailwind CSS `4.3.3`, Axios `1.19.0`, Recharts `3.10.1`, Lucide React, `canvas-confetti` |
| **Tooling & QA** | `pytest`, `pytest-asyncio`, `oxlint` (`1.75.0`), Playwright (`devDependency`) |

---

## Verified Architecture

<p align="center">
  <img src="docs/assets/architecture.svg" alt="ai-1-to-1-interview — Verified System Architecture" width="100%" />
</p>

- **Client (`frontend/src/`):** 11 pages/modals (`LandingPage`, `ResumeUploadPage`, `AtsAnalyzerPage`, `MediaTestPage`, `InterviewRoomPage`, `InterviewReportPage`, `InterviewHistoryPage`, `DashboardPage`, `WeakSkillsPracticePage`, `SettingsPage`, `InterviewConfigModal`) communicating over `/api/*`.
- **API Layer (`backend/app/main.py` & `api/index.py`):** Exposes `/api/health` plus routers `auth`, `roles`, `resumes`, `interviews`, `skills`, and `analytics`.
- **Domain Services (`backend/app/services/`):** `adaptive_engine.py`, `ats_analyzer.py`, `gemini_service.py`, `prompts.py`, `resume_parser.py`, `scoring_service.py`.

---

## Verification & Build Evidence

Executed directly against this branch (`redesign/obsidian-copper`) in an isolated environment:

| Check | Command | Observed Result |
| :--- | :--- | :--- |
| **Backend Tests** | `pytest -p no:cacheprovider tests/test_interview_system.py -v` (in `backend/` with `requirements.txt` installed) | **6 passed** in `6.94s` (`test_health_check`, `test_get_roles`, `test_adaptive_distribution_calculation`, `test_resume_heuristics`, `test_interview_lifecycle`, `test_analytics_and_skills`) |
| **Frontend Lint** | `npm run lint` (`oxlint` in `frontend/`) | **0 errors**, `105` warnings across `32` files (`32ms`) |
| **Frontend Build** | `npm run build` (`vite build` in `frontend/`) | **Passed** (`2446 modules transformed`, `dist/` built in `2.02s`) |
| **Python Syntax** | Byte-level `ast.parse` across all `67` `.py` files | **0 syntax errors** (note: `14` model/parser files contain a leading UTF-8 BOM `\ufeff`, handled natively by Python's compiler / `utf-8-sig`) |

---

## Development Timeline (`git log`)

| Date | Milestone | Commit(s) |
| :--- | :--- | :--- |
| `2026-08-19` | Initial 1-to-1 Interview platform with AI avatar, webcam, Indian English voice, and ATS analyzer | `6c3f56d` |
| `2026-08-20` | Privacy-preserving webcam presentation & body language warnings | `e3f2069` |
| `2026-08-21` | Vercel serverless configuration, `api/` package bundle, portable `/tmp` SQLite fallback, ASGI routing | `9d5f91e` – `cdc5dd4` |
| `2026-08-28` | Modernized Pydantic v2 schemas, Vite build fixes, voice & webcam analysis optimization | `8df8a43` |
| `2026-09-01` | Target role selection, multipart resume upload fix, `@vercel/static-build` frontend build | `1bbdbb4` – `671c991` |
| `2026-09-07` – `2026-09-08` | Webcam camera access fix, frontend-backend integration & final ATS fixes | `55b89d9` – `f316d4d` |

---

## Installation & Usage

### Prerequisites
- Python `3.10+`
- Node.js `20+` and `npm`

### 1. Backend Setup
```bash
cd backend
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit backend/.env and set GEMINI_API_KEY
python -m uvicorn app.main:app --reload --port 8000
```
- API root / Swagger UI: `http://localhost:8000/docs`
- Health endpoint: `http://localhost:8000/api/health`

### 2. Frontend Setup
```bash
cd frontend
npm ci
npm run dev
```
- Frontend dev server: `http://localhost:5173`

### 3. Automated Testing
```bash
cd backend
pytest -p no:cacheprovider tests/test_interview_system.py -v
```
```bash
cd frontend
npm run lint
npm run build
```

---

## Troubleshooting

- **`ModuleNotFoundError: No module named 'pypdf'` during `pytest`:** Activate the backend virtual environment and run `pip install -r backend/requirements.txt` before running `pytest`.
- **UTF-8 BOM errors in custom Python text parsers:** `14` Python files under `api/app/` and `backend/app/` begin with a UTF-8 BOM (`\ufeff`). Python's runtime and `python -m compileall` handle this automatically; custom tooling reading `.py` files should open them with `encoding="utf-8-sig"` or raw bytes.
- **Voice or Webcam Permissions:** Browser `SpeechRecognition` and `getUserMedia` require `http://localhost` or `https://` and explicit user permission.

---

## Security Considerations

- See [SECURITY.md](SECURITY.md) for vulnerability reporting (`rohiithsaravanakumar@gmail.com`).
- `backend/.env` is excluded by `.gitignore`; only `backend/.env.example` with placeholder values is committed.
- In production, set `CORS_ORIGINS` explicitly to your deployed frontend origin(s) rather than wildcard `*`.
- Automated checks are configured via [`.github/workflows/ci.yml`](.github/workflows/ci.yml) and [`.github/dependabot.yml`](.github/dependabot.yml).

---

## Attribution

- Built by **Rohith S.** (`rohith45637`) as part of a collaborative group engineering project (see related teammate snapshot in `rohith45637/new-interview` by `santhosh kumar`).
