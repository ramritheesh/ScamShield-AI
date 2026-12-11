# ScamShield AI

Full-stack digital safety application built with **React 19**, **Vite**, and **FastAPI** that uses the Google Gemini Interactions API (`gemini-3.6-flash`) to analyze suspicious SMS/WhatsApp/email messages and screenshots, assign a structured risk score (`0–100`), surface red-flag indicators, and generate situation-specific recovery checklists.

![Python](https://img.shields.io/badge/Python-FastAPI%200.141-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=black)
![Gemini](https://img.shields.io/badge/Google%20GenAI-gemini--3.6--flash-4285F4?logo=google&logoColor=white)
![Lint](https://img.shields.io/badge/Lint-oxlint-10B981)

---

## Key Features

- **Message & Screenshot Scam Analysis (`POST /analyze`, `POST /analyze-screenshot`):** Evaluates pasted text (with 3 built-in demo scenarios: Job Scam, OTP Scam, Investment Scam) or uploaded screenshots (base64-encoded image input) and returns `scam_type`, `risk_score` (`0–100`), `risk_level` (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), `confidence`, `summary`, `indicators`, `recommended_actions`, and `extracted_text` (for images).
- **Interactive Recovery Agent (`POST /recovery`):** Tailors an immediate recovery plan (`immediate_actions`, `things_to_avoid`, `accounts_to_secure`, `evidence_to_preserve`) with an interactive completion checklist based on five user exposure states (received only, clicked link, entered personal details, shared OTP, or made payment).
- **Local Scan Dashboard:** Tracks Total Scans, High-Risk detections (`HIGH`/`CRITICAL`), Low-Risk scans, and the 5 most recent scan entries in browser `localStorage` (`scamshield_history`).
- **Server-Side API Key Isolation:** Keeps `GEMINI_API_KEY` on the FastAPI backend rather than bundling credentials into the React client.

---

## Architecture Overview

```mermaid
flowchart LR
    User["User (Text / Screenshot / Exposure State)"] --> UI["React 19 + Vite Frontend"]
    UI -->|POST /analyze| API["FastAPI Backend (backend/main.py)"]
    UI -->|POST /analyze-screenshot multipart| API
    UI -->|POST /recovery| API
    API --> Service["gemini_service.py"]
    Service --> Gemini["Google Gemini Interactions API (gemini-3.6-flash)"]
    UI -.->|scamshield_history| Storage[("Browser localStorage")]
```

---

## Technology Stack

| Layer | Technologies | Role |
|---|---|---|
| Frontend | React `19.2`, Vite `8.2`, `oxlint` `1.75` | Single-page UI, screenshot preview, risk ring, recovery checklist, `localStorage` dashboard |
| Backend | Python, FastAPI `0.141.1`, Uvicorn `0.52.3`, Pydantic `2.13.4` | REST endpoints, CORS middleware, multipart upload handling |
| AI Integration | `google-genai` `2.18.1` (`gemini-3.6-flash`) | Text + multimodal screenshot scam classification and recovery planning |

---

## Project Structure

```text
ScamShield-AI/
├── backend/
│   ├── main.py              # FastAPI app, CORSMiddleware, /, /analyze, /analyze-screenshot, /recovery
│   ├── gemini_service.py    # Google GenAI Interactions client & JSON prompt parsers
│   └── requirements.txt     # Pinned backend dependencies
└── frontend/
    ├── index.html
    ├── package.json         # React 19, Vite 8, oxlint scripts
    ├── vite.config.js
    └── src/
        ├── App.jsx          # Main UI, demo scenarios, recovery checklist, localStorage history
        ├── index.css
        └── main.jsx
```

---

## Running Locally

### 1. Backend (`ScamShield-AI/backend`)
Run from inside `backend/` so `main.py` resolves `from gemini_service import ...`:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env`:
```dotenv
GEMINI_API_KEY=your_gemini_api_key
```

Start the API server (`http://127.0.0.1:8000`, Swagger UI at `/docs`):
```bash
uvicorn main:app --reload
```

### 2. Frontend (`ScamShield-AI/frontend`)
```bash
cd frontend
npm install
```

Create `frontend/.env` to point to your local backend:
```dotenv
VITE_API_URL=http://127.0.0.1:8000
```

Start the dev server (`npm run lint` runs `oxlint`, `npm run build` builds production assets):
```bash
npm run dev
```

---

## API Reference

| Method | Endpoint | Request Body / Input | Output |
|---|---|---|---|
| `GET` | `/` | — | Health banner JSON (`{"message": "ScamShield AI is running 🚀"}`) |
| `POST` | `/analyze` | `{"message": "..."}` | Risk score, risk level, scam type, confidence, summary, indicators, actions |
| `POST` | `/analyze-screenshot` | Multipart `file` (`UploadFile`) | Extracted screenshot text + risk analysis fields |
| `POST` | `/recovery` | `{"message": "...", "situation": "..."}` | Categorized recovery checklist and explanation |

---

## Limitations & Engineering Notes

- **CORS Configuration for Local Dev:** `backend/main.py` sets `allow_origin_regex=r"https://.*\.vercel\.app"` in `CORSMiddleware`. Local browser requests from `http://localhost:5173` require adding local origin(s) to `CORSMiddleware` or configuring a Vite `/api` proxy.
- **Default API Target:** If `VITE_API_URL` is unset in `frontend/.env`, `frontend/src/App.jsx` defaults to `https://scamshield-ai-dfc5.onrender.com`.
- **Import-Time Env Check:** `backend/gemini_service.py` raises a `ValueError` on module import when `GEMINI_API_KEY` is missing.
- **Prompt-Based JSON Parsing:** `gemini_service.py` parses JSON from prompt instructions without a strict `response_schema`; malformed responses fall back to `scam_type: "Unknown"` and `risk_score: 0`.
- **Testing & Licensing:** `oxlint` is configured for frontend linting, and no automated unit/integration test suite, CI workflow, or `LICENSE` file is currently included; `frontend/README.md`, `frontend/src/App.css`, and `frontend/src/assets/` retain unused Vite starter template files.

---

## Author

**Ram Ritheesh**
- GitHub: [github.com/ramritheesh](https://github.com/ramritheesh)
- LinkedIn: [linkedin.com/in/k-v-ram-ritheesh](https://www.linkedin.com/in/k-v-ram-ritheesh/)
