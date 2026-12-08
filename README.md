# 🛡️ Ad Campaign Budget Guard (`ad-campaign-budget-guard`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/Computer%20Vision-OpenCV%20Headless-red.svg)](https://opencv.org/)
[![Streamlit](https://img.shields.io/badge/Cockpit-Streamlit-FF4B4B.svg)](https://streamlit.io/)
[![Code Style: Ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://github.com/astral-sh/ruff)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and UI/CLI previews of the commercial `ad-campaign-budget-guard` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

A deterministic **performance marketing ROAS/CPA guardrail and daily budget pacing engine** written in Python. It combines a 4-tier rule evaluator (`BudgetGuardEngine`) backed by SQLite persistence, causality-grounded creative fatigue detection (high frequency + low CTR), an OpenCV video hook keyframe extractor (`video_hook_extractor.py`) for multimodal Vision LLM workflows, a Human-in-the-Loop approval state machine (`hitl.py`), a batch CLI exporter, and an interactive **Streamlit ROAS pacing cockpit**.

---

## 🎯 Who It Is For

Designed for **performance marketing agencies, media buyers, D2C e-commerce growth teams, and paid acquisition operators** managing ad sets across Meta Ads, TikTok Ads, and Google Ads:
- Enforce deterministic **stop-loss protection** on ad sets burning budget with zero conversions or excessive CPA.
- Diagnose **creative fatigue** by pairing rising audience frequency (`>= 3.8`) with degraded CTR (`< 0.9%`) and trimming daily spend before ROAS collapses.
- Scale **high-ROAS winning ad sets** (`ROAS >= 3.0x`, `conversions >= 4`) by a controlled percentage up to a hard daily budget cap.
- Gate high-risk budget and pause actions behind **Human-in-the-Loop (HITL)** `DraftAction` approvals and Slack Block Kit review payloads.

---

## ✨ Key Features

- **4-Tier Deterministic Guardrail Engine (`engine.py` — `BudgetGuardEngine`)**:
  - Evaluates `AdSetSnapshot` metrics (`daily_budget_usd`, `spend_usd`, `impressions`, `clicks`, `conversions`, `revenue_usd`, `frequency`, plus computed `ctr_pct`, `cpc_usd`, `cpa_usd`, and `roas`) in priority order:
    1. `PAUSE_BLEEDING`: Sets recommended budget to `$0.00` when `spend_usd >= MIN_SPEND_FOR_STOP_LOSS` (`$45.00`) and either `conversions == 0` or `cpa_usd > MAX_ALLOWED_CPA_USD` (`$35.00`).
    2. `CREATIVE_FATIGUE_TRIM`: Trims daily budget by `FATIGUE_TRIM_PCT` (`25%`) when `frequency >= FATIGUE_FREQUENCY_THRESHOLD` (`3.8`) and `ctr_pct < MIN_HEALTHY_CTR_PCT` (`0.9%`).
    3. `SCALE_WINNER`: Increases daily budget by `SCALE_UP_PCT` (`+20%`, capped at `MAX_DAILY_BUDGET_CAP` = `$500.00`) when `roas >= TARGET_ROAS_FOR_SCALE` (`3.0x`), `conversions >= MIN_CONVERSIONS_FOR_SCALE` (`4`), and `frequency < 3.8`.
    4. `HOLD_STEADY`: Keeps daily budget unchanged when metrics remain within normal pacing corridors.
- **SQLite Snapshot & Decision Store (`data/budget_guard.db`)**:
  - Persists normalized ad set metrics (`adsets` table) and evaluated recommendations (`decisions` table) via `upsert_adset()`, and exports portfolio reports to CSV (`export_decisions_csv`) and JSON (`export_summary_json`).
- **Human-in-the-Loop (HITL) Safety State Machine (`hitl.py` — `HITLApprovalManager`)**:
  - Classifies proposed operations into `ActionRiskLevel.HIGH_RISK` (`pause_ad_set`, `adjust_budget`, `delete_creative`) and `ActionRiskLevel.LOW_RISK`.
  - Enforces a strict safety invariant: high-risk actions always enter `ActionStatus.PENDING` even when `ExecutionMode.AUTO_EXECUTE` is requested, requiring explicit `approve_action()` or `reject_action()` transitions.
  - Includes `format_slack_approval_card(draft)` to render Slack Block Kit JSON messages with `Approve` and `Reject` action buttons.
- **OpenCV Video Hook Keyframe Extractor (`video_hook_extractor.py` — `extract_video_hook_keyframes`)**:
  - Uses headless OpenCV (`cv2`) to sample **1 frame per second** across the **first 5 seconds** (configurable `fps` and `max_seconds`) of video creatives.
  - Encodes frames as quality-85 JPEGs inside `VideoKeyframe` objects exposing `.base64_jpeg` and `.data_uri` (`data:image/jpeg;base64,...`) properties for downstream Vision LLM hook auditing.
- **Interactive Streamlit Cockpit (`dashboard.py`)**:
  - Displays portfolio KPIs (`Current Daily Budget`, `Recommended Daily Budget`, `Stop-Loss Paused Ad Sets`, `Scaled Winners / Fatigue Trims`), the full `Guardrail Evaluation Table`, a one-click demo seeder (`ADS-META-101`, `ADS-META-102`, `ADS-TIKTOK-201`, `ADS-GOOGLE-301`), and a sidebar `Simulate / Evaluate Ad Set` form.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Inputs["Input Snapshots & Creative Assets"]
        SNAP["AdSetSnapshot Metrics\n(CLI Demo / Streamlit Form / Python API)"]
        VID["Video Creative Files (.mp4)"]
    end

    subgraph Core["Core Package (src/ad_campaign_budget_guard)"]
        CFG["GuardrailSettings\n(config.py / .env)"]
        ENG["BudgetGuardEngine\n(engine.py)"]
        HITL["HITLApprovalManager\n(hitl.py — DraftAction)"]
        VHE["extract_video_hook_keyframes()\n(video_hook_extractor.py)"]
    end

    subgraph Outputs["Persistence & Operator Outputs"]
        DB[("SQLite DB\n(adsets & decisions tables)")]
        EXP["CLI CSV & JSON Exports\n(cli.py)"]
        ST["Streamlit Pacing Cockpit\n(dashboard.py)"]
        SLK["Slack Block Kit Payload\n(format_slack_approval_card)"]
        URI["VideoKeyframe Data URIs\n(Base64 JPEG for Vision LLMs)"]
    end

    CFG --> ENG
    SNAP --> ENG
    ENG --> DB
    ENG --> HITL
    DB --> EXP
    DB --> ST
    HITL --> SLK
    VID --> VHE
    VHE --> URI
```

---

## 🔄 Guardrail Evaluation & HITL Approval Flow

```mermaid
sequenceDiagram
    participant R as Runner (CLI / Dashboard / Python API)
    participant E as BudgetGuardEngine (engine.py)
    participant DB as SQLite (adsets & decisions)
    participant H as HITLApprovalManager (hitl.py)
    participant O as Media Buyer / Operator

    R->>E: upsert_adset(AdSetSnapshot)
    E->>DB: INSERT / UPDATE adsets
    E->>E: evaluate_snapshot(snapshot, ExecutionMode)
    alt PAUSE_BLEEDING / CREATIVE_FATIGUE_TRIM / SCALE_WINNER
        E->>H: propose_action(adset_id, action_type, parameters, reason)
        H-->>E: DraftAction (risk_level=HIGH_RISK, status=PENDING)
    else HOLD_STEADY
        E->>E: GuardrailDecision (draft_action=None)
    end
    E->>DB: INSERT / UPDATE decisions
    E-->>R: GuardrailDecision
    opt Downstream HITL Review Workflow
        R->>H: format_slack_approval_card(draft)
        O->>H: approve_action(action_id) / reject_action(action_id)
        H-->>O: DraftAction (status=APPROVED or REJECTED)
    end
```

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # installs `src/ad_campaign_budget_guard` in editable mode
cp .env.example .env
```

### 2. Run Guardrail Evaluation & Export Reports via CLI

```bash
# Seed 4 synthetic multi-channel ad sets, evaluate guardrails, and export CSV + JSON:
python -m ad_campaign_budget_guard.cli --demo --out-csv data/guardrail_decisions.csv --out-json data/budget_summary.json
```

CLI options supported by `ad_campaign_budget_guard.cli`:
- `--db DB` — path to SQLite guardrail database (default: `data/budget_guard.db`).
- `--demo` — seed 4 synthetic multi-channel ad sets (`Meta Ads`, `TikTok Ads`, `Google Ads`) covering all 4 guardrail actions before running evaluation.
- `--out-csv OUT_CSV` — output CSV path for ad set guardrail decisions (default: `data/guardrail_decisions.csv`).
- `--out-json OUT_JSON` — output JSON path for portfolio budget summary (default: `data/budget_summary.json`).

### 3. Launch the Interactive Streamlit Cockpit

```bash
streamlit run src/ad_campaign_budget_guard/dashboard.py
```

### 4. Run with Docker

```bash
docker compose up --build
```

---

## ⚙️ Configuration (`.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `BUDGET_GUARD_DB_PATH` | `data/budget_guard.db` | SQLite database file path for `adsets` snapshots and `decisions` records. |
| `MIN_SPEND_FOR_STOP_LOSS` | `45.0` | Minimum spend in USD required before evaluating `PAUSE_BLEEDING` stop-loss rules. |
| `MAX_ALLOWED_CPA_USD` | `35.0` | Maximum allowed Cost Per Acquisition (USD) above which stop-loss triggers. |
| `TARGET_ROAS_FOR_SCALE` | `3.0` | Minimum ROAS ratio (`revenue_usd / spend_usd`) required to trigger `SCALE_WINNER`. |
| `MIN_CONVERSIONS_FOR_SCALE` | `4` | Minimum conversions required before an ad set is eligible for budget scaling. |
| `SCALE_UP_PCT` | `20.0` | Percentage daily budget increase applied to `SCALE_WINNER` ad sets. |
| `MAX_DAILY_BUDGET_CAP` | `500.0` | Hard upper cap (USD) on recommended daily budget when scaling winning ad sets. |
| `FATIGUE_FREQUENCY_THRESHOLD` | `3.8` | Audience frequency threshold at or above which creative fatigue is evaluated (and scaling is blocked). |
| `MIN_HEALTHY_CTR_PCT` | `0.9` | Minimum healthy CTR (%) below which high-frequency ad sets trigger `CREATIVE_FATIGUE_TRIM`. |
| `FATIGUE_TRIM_PCT` | `25.0` | Percentage daily budget reduction applied when `CREATIVE_FATIGUE_TRIM` triggers. |

---

## 🖥 Sample CLI Output

```text
$ python -m ad_campaign_budget_guard.cli --demo
[OK] Exported guardrail decisions CSV -> data/guardrail_decisions.csv
[OK] Exported budget optimization JSON -> data/budget_summary.json
 - ADS-GOOGLE-301 [Google Ads] -> HOLD_STEADY: $80.00 => $80.00 (ROAS=2.50x, CPA=$21.33, Freq=1.3)
 - ADS-META-101 [Meta Ads] -> SCALE_WINNER: $150.00 => $180.00 (ROAS=4.00x, CPA=$15.00, Freq=1.9)
 - ADS-META-102 [Meta Ads] -> PAUSE_BLEEDING: $95.00 => $0.00 (ROAS=0.00x, CPA=$78.00, Freq=1.6)
 - ADS-TIKTOK-201 [TikTok Ads] -> CREATIVE_FATIGUE_TRIM: $120.00 => $90.00 (ROAS=1.91x, CPA=$27.50, Freq=4.4)
```

---

## 🧪 Running Tests & Linter

The automated test suite (`6` tests across `tests/test_guardrail_engine.py` and `tests/test_dashboard_smoke.py`) validates stop-loss/scaling corridors, creative fatigue causality rules, OpenCV keyframe extraction, HITL approval state transitions, CLI CSV/JSON exports, and headless Streamlit cockpit rendering:

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations & Custom Integrations

- **Ad-Network API Connectors**: The core package evaluates `AdSetSnapshot` records locally without bundled Meta Marketing API, TikTok Business API, or Google Ads OAuth connectors. Live metric ingestion and remote budget/status PATCH actuation are wired to client ad accounts during custom deployment.
- **In-Memory HITL Queue & Slack Transport**: `HITLApprovalManager` manages `DraftAction` state transitions in memory per engine instance and builds Slack Block Kit payloads (`format_slack_approval_card()`), while SQLite persists `adsets` and `decisions`. Persistent multi-worker approval queues and interactive Slack webhook listeners can be added for team workflows.
- **Downstream Vision LLM Client**: `extract_video_hook_keyframes()` extracts 1 fps hook keyframes as Base64 JPEG data URIs via headless OpenCV, allowing teams to plug in their preferred multimodal model provider (OpenAI, Gemini, Anthropic) without vendor lock-in.

---

## 🖼️ User Interface & System Preview

*Captured directly from the Streamlit ROAS pacing cockpit, custom ad set guardrail simulator, and automated pytest suite.*

![Streamlit cockpit overview: portfolio daily budget KPIs and 5-row guardrail evaluation table](screenshots/02_dash1_overview.png)

![Streamlit cockpit simulation view: custom ad set ADS-CUSTOM-901 evaluated as SCALE_WINNER via sidebar form](screenshots/02_dash1_action.png)

![Automated test suite output: 6 pytest checks passing](screenshots/01_tests.png)

All screenshots (5): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your existing infrastructure, ad accounts, custom guardrail thresholds, and SLA monitoring within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.
