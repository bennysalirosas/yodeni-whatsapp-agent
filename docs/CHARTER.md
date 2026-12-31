# Project Charter: Yodeni – Your Administrative Agent on WhatsApp

**Repository:** `bennysalirosas/yodeni-whatsapp-agent`  
**Version:** v12.0 (Git-Ready Charter)  
**Founder & Architect:** Binyamin (Benny) Salirosas — Data Scientist & Agentic AI Developer  
**Compute & AI Tier:** Google Ultra (`google-genai` SDK) | **Timezone:** `Asia/Jerusalem`

---

## 1. Problem & Target User
* **Target User:** Independent business owners, consultants, freelancers, and solo operators in Israel managing daily operations in Hebrew and English (predominantly RTL) via Android/iOS while working on Google Workspace.
* **Core Pain Point:** Actionable requests—WhatsApp voice notes on the go, handwritten notes, scanned receipts/invoices, and forwarded client messages—are scattered across unstructured mobile chats. Translating them into Google Calendar events, Gmail drafts, Google Sheets rows, and Google Docs requires manual double entry, tedious email lookups, and conflict checks, causing missed appointments, lost leads, and hours of weekly administrative drag.

---

## 2. Success Metrics (KPIs & Guardrails)
Measured against the locked evaluation dataset **`data/eval_cases/gold_eval_cases-v2.json`** (13 real-world scenarios across 4 operational layers) and **`src/schemas/action_plans_v2.py`**:

| Metric Category | Metric | Target |
| :--- | :--- | :--- |
| **Primary Metric** | Multimodal `action_type` classification & required-field extraction accuracy | **> 96%** on first pass |
| **Entity Resolution** | Attendee email resolution & automated Google Contacts upsert rate | **> 92%** |
| **Guardrail — Latency** | End-to-end WhatsApp confirmation prompt turnaround | **< 3.0 seconds** |
| **Guardrail — Cost** | Average LLM inference cost per transaction | **< $0.007** |
| **Guardrail — Safety** | Zero-confirmation Workspace writes, calendar overwrites, or hallucinated times/amounts | **0%** (100% HITL enforced) |

---

## 3. Data & Plan B
* **Primary Evaluation Dataset (In-Hand & Verified):**
  * **Structured Gold Set:** `data/eval_cases/gold_eval_cases-v2.json` — 13 scenarios covering municipal/field ops (Layer 1), DS/consulting business (Layer 2), scanned receipts & tax invoices (Layer 3), and missing-info / media-first edge cases (Layer 4).
  * **Raw Media Samples (Google Drive):** `data/raw_samples/` — 18 real `.ogg` voice notes and `.jpg` images (handwritten Hebrew notes, receipts, invoices, business cards). *Note: Heavy raw media and `.env` secrets remain in Google Drive / Colab Secrets and are excluded from Git.*
  * **Data Integrity Checks:** Verified file existence (>0 bytes), PII handling, Hebrew/English scope (rejecting unsupported languages), and deterministic `ActionPlan` Pydantic V2 schema validation (`tests/test_action_plans_v2.py`).
* **Plan B:**
  * **Channel Redundancy:** If Meta WhatsApp Cloud API verification is delayed, route identical Webhooks, voice notes, and inline confirmation buttons through the **Telegram Bot API** with zero changes to core business logic.
  * **Data Fallback:** If any sensitive real-world sample cannot be shared or expanded, supplement with anonymized/structured document templates while keeping all 13 gold scenarios and `DISAMBIGUATION` / `PENDING_MEDIA_PROMPT` edge cases intact.

---

## 4. Architecture (End-to-End Layers)
Contract-First, Skeleton-then-Thicken architecture:

1. **Ingestion & Debounce Layer (`src/core/debounce.py`):** Meta WhatsApp Cloud API webhook → 4-second accumulation buffer for consecutive voice notes/photos → 15-minute TTL `pending_media_reference` buffer for standalone files ("Media First, Instruction Later").
2. **Contract & Extraction Layer (`src/schemas/action_plans_v2.py`):** Direct Multimodal Slicing via official `google-genai` SDK (`response_schema=ActionPlan`, `temperature=0.0`) enforcing strict Pydantic V2 contracts (`CALENDAR`, `EMAIL_DRAFT`, `SHEETS_APPEND`, `DOCS_CREATE`, `COMPOUND`, `DISAMBIGUATION`, `PENDING_MEDIA_PROMPT`).
3. **Model Routing & Guardrails:** Fast triage/guardrails (`gemini-2.5-flash` / `gemini-decision-1`) vs. deep multimodal extraction (`gemini-2.5-pro` under Google Ultra), backed by a hard `COST_CAP_USD` Budget Guard and full Trace logging.
4. **Human-in-the-Loop (HITL) State (`PendingAction`):** Interactive WhatsApp `[Approve]` / `[Cancel]` buttons (UUID + idempotency key + 15-min TTL) supporting conversational delta updates before execution.
5. **Execution Layer (`WorkspaceProvider`):** Least-privilege Google Workspace adapters (`Calendar`, `Gmail compose-only drafts`, `Sheets dynamic header alignment`, `Docs`, `People API contact upsert`) with self-healing error recovery and multi-cloud Microsoft 365 placeholder adapters.

---

## 5. The Agent's Seat (Why an Agent, Not Just a Script?)
* **Deterministic Baseline Without the Agent:** The core pipeline—ingesting media, extracting a validated `ActionPlan` JSON via `response_schema`, and running fixed Workspace API writes after HITL approval—runs deterministically without an autonomous agent loop.
* **What the Agent Decides Dynamically:** The agentic layer sits in the reserved seat for **non-deterministic sequences**:
  1. **Cross-modal pairing & disambiguation:** Deciding whether a standalone file needs a `PENDING_MEDIA_PROMPT`, whether missing parameters require `DISAMBIGUATION` instead of guessing, or how to merge conversational delta edits into an existing `PendingAction`.
  2. **Dynamic tool routing & contact resolution:** Inspecting live Google Sheets headers before appending, resolving ambiguous contact names via `People API` + interactive disambiguation/upsert, and executing `COMPOUND` multi-step plans.
  3. **Failure Handling:** On transient API conflicts (e.g., calendar slot taken between confirmation and execution), it runs bounded self-healing inspection or aborts cleanly to a Hebrew clarification prompt (15-min TTL fail-safe).

---

## 6. Risks & Cut Line
* **Top 3 Risks & Mitigations:**
  1. **Hallucinated Times / Amounts on Blurry Hebrew OCR:** Mitigated by `response_schema=ActionPlan`, strict `DISAMBIGUATION` prompt rules, and mandatory HITL preview before any write.
  2. **Unauthorized Writes or Duplicate Sheets:** Mitigated by Search-First sheet lookup, `gmail.compose`-only drafts, zero delete permissions, and 15-minute TTL auto-abort on unanswered prompts.
  3. **Runaway API Costs / Latency Spikes:** Mitigated by `COST_CAP_USD` Budget Guard, 4s debounce batching, and Flash-vs-Pro baseline benchmarking in `notebooks/01_multimodal_ocr_eval.ipynb`.
* **Cut Line (MVP Scope):** If timeline constraints tighten to two weeks, **cut Google Docs generation (`DOCS_CREATE`)** and ship the complete end-to-end WhatsApp pipeline for **Google Calendar, Google Contacts (with Email Upsert), Gmail Drafts, and generic Google Sheets appends**.

---

## 7. Milestones & Ownership (Hats)
Solo-founder full-stack ownership (**Binyamin Salirosas** wearing all four hats: **Product, Data, Model, Agent**):

| Phase | Milestone | Deliverable | Status |
| :--- | :--- | :--- | :---: |
| **Phase 1–2** | Charter, Architecture & Contract-First Schemas | `CHARTER.md`, `action_plans_v2.py`, `test_action_plans_v2.py`, `gold_eval_cases-v2.json` (13 cases, 18 media files) | ✅ Done |
| **Phase 3 (CP1)** | Thin E2E Multimodal Evaluation Pipeline | `notebooks/01_multimodal_ocr_eval.ipynb` — Fair DOE benchmark (Flash vs. `gemini-2.5-pro`), Budget Guard, Trace & Error Analysis | 🔄 Active |
| **Phase 4 (CP2)** | Agentic State, Debounce & Workspace Integration | `src/core/` (`debounce.py`, `session_manager.py`, `router.py`) + Google Workspace & People API Upsert | ⏳ Next |
| **Phase 5** | Production Hardening & Demo | HITL conversational delta updates, WhatsApp Cloud API / Plan B Telegram, final presentation | ⏳ Planned |
