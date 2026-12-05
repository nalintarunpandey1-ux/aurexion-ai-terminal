# AUREXION AI — Autonomous 30-Year Quant Scanner, Reporter & Self-Improving Trading System

Local-first, dual-closed-loop quantitative trading, 30-year macro backtesting, automated reporting, and multi-agent AI research platform in **Python (FastAPI + APScheduler + SQLAlchemy + PyArrow)** and **React (Vite + Tailwind CSS + TradingView `lightweight-charts` + Recharts)**.

---

## Architecture: Dual Closed-Loop Design

### Loop A — 24/7 Continuous Scanner, Execution & Reporting Engine
- **Always-On APScheduler Scanner**: Continuously evaluates M15 (entry) and H1 (trend) setups across configurable symbols (`XAUUSD`, `EURUSD`, `GBPUSD`) using all **9 AUREXION Quant Strategies** (`S1`–`S9`), weighted Quant Scoring (`0–100`, threshold `75.0`), ATR SL/TP (`1.5x ATR`, `1:5` RR), `1R`-step trailing stop, `0.5%` strict SL risk cap, and `3.0%` daily drawdown circuit breaker.
- **Trade Memory (`backend/db/`)**: Logs every scanned setup (`ScannedSetup`), executed trade (`TradeRecord`), equity snapshot, and fault tag (`High Volatility Loss`, `Counter-HTF Trend`, `Late Session`, `Premature Stop-Out`, etc.) to SQLite (default) or PostgreSQL.
- **Automated Reporter (`backend/engine/reporter.py`)**: Compiles Daily Performance & Fault Reports, Weekly Strategy Audits, and 30-Year Stress-Test Reports with 1-click **PDF, Markdown, and CSV** exports.

### Loop B — 30-Year Historical Deep-Scan & 4-Agent AI Self-Improvement
- **25–30 Year Historical Data Pipeline (`1996–2026`, `backend/research/historical_data.py`)**:
  - Caches multi-decade datasets in local **Parquet** files under `/data/historical/`.
  - Supports **Yahoo Finance (`yfinance`)**, **Tiingo Free EOD API**, **Dukascopy Public Datafeed**, **Local CSV/Parquet Importer**, and the **Built-in 30-Year Macro Dataset**.
  - Segments performance across decades and historical Macro Market Regimes (`1996–1999`, `Dot-Com 2000`, `2008 Financial Crisis`, `Low-Vol QE`, `COVID 2020`, `Inflation Shock 2022–2024`, `Current 2025–2026`).
- **Unified Free LLM Router (`backend/research/llm_router.py`)**:
  - Uses the official `openai` Python SDK (`AsyncOpenAI`) pointed at your own **Unified Router Base URL** and **Unified API Key** (defaulting models to `"auto"` or per-agent overrides), with local heuristic fallback when unconfigured.
- **4-Agent Pipeline + 3-Stage Anti-Overfitting Gate (`agents.py`, `validator.py`, `research_loop.py`)**:
  - **Research Agent → Hypothesis Agent → Coding Agent → Review Agent** (AST static lookahead/loop/risk-boundary audit + runtime smoke check).
  - Validates across **In-Sample (First 18y / 60%)**, **Out-of-Sample (Next 6y / 20%)**, and **Walk-Forward (Final 6y / 20% rolling folds + 3×3 parameter stability grid)** before promoting to Loop A.

---

## Quick Start

### 1. Backend (`FastAPI + APScheduler + WebSockets`)
```powershell
cd d:\thecreaton
.\backend\.venv\Scripts\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

### 2. Frontend (`White / Light Blue / Purple SaaS Terminal`)
```powershell
cd d:\thecreaton\frontend
npm.cmd run dev
```
Open **http://localhost:5173** in your browser.

---

## Running Tests & Build
```powershell
cd d:\thecreaton
.\backend\.venv\Scripts\python.exe -m pytest backend/tests -v
cd d:\thecreaton\frontend
npm.cmd run build
```
