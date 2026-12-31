# Yodeni – Your Administrative Agent on WhatsApp

**Version:** v12.0  
**Repository:** `bennysalirosas/yodeni-whatsapp-agent`  
**Founder & Architect:** Binyamin (Benny) Salirosas — Data Scientist & Agentic AI Developer  
**AI Stack:** Official `google-genai` SDK (Google Ultra) | **Timezone:** `Asia/Jerusalem`

---

## Overview

**Yodeni** is a production-oriented, multimodal administrative agent operating over **WhatsApp** (Meta WhatsApp Cloud API) and backed by **Google Workspace**. It turns unstructured mobile inputs—Hebrew and English voice notes, handwritten notes, scanned receipts/invoices, camera photos, and forwarded client messages—into validated, structured actions in **Google Calendar**, **Gmail** (drafts only), **Google Sheets**, **Google Docs**, and **Google Contacts**, with strict **Human-in-the-Loop (HITL)** confirmation before any write operation.

---

## Key Capabilities (v12.0)

* **Universal Mobile Access (Android & iOS):** Runs natively over Meta WhatsApp Cloud API with zero client-side app installation.
* **Direct Multimodal Slicing:** Streams audio (`.ogg`), images (`.jpg`), and scanned PDFs directly to Gemini via the official `google-genai` SDK—eliminating brittle intermediate OCR/transcription pipelines.
* **4-Second Debounce & Aggregation (`src/core/debounce.py`):** Merges consecutive voice notes, photos, and rapid texts from the same user into a single multimodal batch.
* **"Media First, Instruction Later" (`pending_media_reference`):** When a user sends a standalone file without instructions, Yodeni immediately acknowledges it, caches the reference (15-min TTL), and pairs it with the user's subsequent voice/text instruction.
* **Contract-First Extraction (`src/schemas/action_plans_v2.py`):** Enforces strict Pydantic V2 `ActionPlan` schemas (`CALENDAR`, `EMAIL_DRAFT`, `SHEETS_APPEND`, `DOCS_CREATE`, `COMPOUND`, `DISAMBIGUATION`, `PENDING_MEDIA_PROMPT`).
* **Multi-Tier Model Routing & Budget Guard:** Fast triage/guardrails (`gemini-2.5-flash` / `gemini-decision-1`) paired with deep multimodal reasoning (`gemini-2.5-pro` under Google Ultra) and hard cost caps (`COST_CAP_USD`).
* **Human-in-the-Loop (HITL) & Conversational Delta Updates:** Every Workspace write requires explicit `[Approve]` / `[Cancel]` button confirmation (15-min TTL fail-safe abort) and supports voice/text delta edits before execution.
* **Google People API Contact Resolution & Upsert:** Resolves attendee names to emails, disambiguates duplicates, prompts for missing emails, and automatically updates Google Contacts for future turns.
* **Bilingual RTL Excellence:** Native Hebrew and English support with `Asia/Jerusalem` timezone normalization and proper RTL formatting.

---

## Target KPIs & Safety Guardrails

| Metric | Target |
| :--- | :--- |
| **Multimodal Extraction & Schema Accuracy** | **> 96%** on first pass (`gold_eval_cases-v2.json`) |
| **Contact Email Resolution & Upsert** | **> 92%** |
| **End-to-End Confirmation Latency** | **< 3.0 seconds** |
| **Average Inference Cost** | **< $0.007** per transaction |
| **Unauthorized / Unconfirmed Writes** | **0%** (no direct email send, no calendar overwrites, no delete scopes) |

---

## Repository Structure

```text
yodeni-whatsapp-agent/
├── agents/                     # Agentic decision seats (disambiguation, delta edits, recovery, guardrails)
├── data/
│   ├── eval_cases/             # Structured gold evaluation set (gold_eval_cases-v2.json)
│   └── raw_samples/            # Local/Drive media samples (excluded from Git via .gitignore)
├── docs/
│   ├── CHARTER.md              # Project Charter (Problem, KPIs, Data, Architecture, Risks, Cut Line)
│   ├── ARCHITECTURE.md         # System & pipeline architecture
│   ├── API_CONTRACTS.md        # Pydantic schemas & user preference contracts
│   └── SECURITY.md             # AES-256 token encryption, Webhook signatures & Biometric Chat Lock
├── evaluation/                 # Evaluation scripts, KPI scorecards, and error analysis outputs
├── notebooks/
│   └── 01_multimodal_ocr_eval.ipynb  # Phase 3: Fair DOE benchmark (Flash vs. gemini-2.5-pro)
├── presentation/               # Capstone presentation slides and demo materials
├── reports/                    # Executive summaries and benchmark reports
├── src/
│   ├── api/                    # FastAPI routes (WhatsApp Webhook, Google OAuth 2.0)
│   ├── core/                   # Config, security, 4s debounce, session manager, model router
│   ├── db/                     # SQLite/PostgreSQL models & PendingActions state
│   ├── schemas/                # Pydantic V2 contracts (action_plans_v2.py, user_preferences.py)
│   ├── services/               # WorkspaceProvider + Google Workspace & Microsoft 365 adapters
│   └── utils/                  # Structured JSON logging & RTL formatting helpers
├── tests/                      # Unit, schema (test_action_plans_v2.py), and guardrail test suites
├── .gitignore                  # Excludes secrets, __pycache__, local DBs, heavy raw media
└── README.md                   # Project overview & setup guide
```

*(Note: `.env.example` and `requirements.txt` will be added to the root as part of the Phase 3–4 environment setup.)*

---

## Local Setup Overview

1. **Clone the repository** from GitHub (`bennysalirosas/yodeni-whatsapp-agent`) to your local workspace.
2. **Create a Python virtual environment** and install the dependencies (`google-genai`, `pydantic>=2.0`, `fastapi`, `pytest`).
3. **Configure environment variables:** Set up a local `.env` file (excluded via `.gitignore`) with your Google Ultra model credentials and Workspace OAuth settings. Never commit secrets to Git.
4. **Run schema contract tests:** Execute the Pytest suite under `tests/test_action_plans_v2.py` to verify all Pydantic V2 contracts.

---

## Project Roadmap & Current Status

* **Phase 1–2 (Completed ✅):** Repository structure (`agents/`, `data/`, `docs/`, `evaluation/`, `notebooks/`, `presentation/`, `reports/`, `src/`, `tests/`), Project Charter (`docs/CHARTER.md`), System Architecture (`docs/ARCHITECTURE.md`), Pydantic V2 Contracts (`src/schemas/action_plans_v2.py`), Contract Tests (`tests/test_action_plans_v2.py`), and 13 Gold Evaluation Scenarios (`data/eval_cases/gold_eval_cases-v2.json` + 18 media samples in Google Drive).
* **Phase 3 (Active 🔄):** Thin E2E multimodal evaluation notebook (`notebooks/01_multimodal_ocr_eval.ipynb`) comparing Flash vs. `gemini-2.5-pro` with Budget Guard, Trace logging, and automated Error Analysis in `evaluation/`.
* **Phase 4–5 (Planned ⏳):** FastAPI ingestion & 4s debounce (`src/core/`), agentic state & recovery (`agents/`), Google Workspace & People API Upsert integration (`src/services/`), and WhatsApp Cloud API / Telegram Plan B deployment.

---

## Documentation

* [Project Charter (English)](docs/CHARTER.md) | [אמנת הפרויקט (עברית)](docs/CHARTER-he.md)
* [System Architecture](docs/ARCHITECTURE.md)
