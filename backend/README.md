<p align="center">
  <img src="https://img.shields.io/badge/Metrox-Backend%20%26%20ML-black?style=for-the-badge" alt="Metrox Badge" />
</p>

<h1 align="center">Metrox — Backend &amp; ML</h1>

<p align="center">
  <strong>FastAPI blockchain intelligence API, runtime scoring, and offline ML training pipelines</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Chains-14%20EVM-blue" alt="Chains" />
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License" />
</p>

---

## What this repository is

This repo is the **Metrox backend service** and the **machine learning pipeline** that powers wallet risk scoring, graph analysis, token scanning, and contract auditing. A separate UI (for example a Next.js app) or other clients consume the HTTP API; this codebase is where the API, analysis logic, model training, and serialized models live.

Bundled alongside for convenience:

- **Smart contracts** (`contracts/`) — on-chain report registry (e.g. Base Sepolia)
- **Chrome extension** (`chrome-extension/`) — explorer hover-to-scan
- **Discord bot** (`bots/`) — slash commands that call the API

---

## Architecture (high level)

Diagrams below use plain text so they render everywhere (GitHub’s built-in Mermaid viewer sometimes fails to load its renderer chunk).

```
                    ┌─────────────────────────────────────┐
                    │           API clients               │
                    │  Web/mobile · Extension · Discord  │
                    └──────────────────┬──────────────────┘
                                       │
                                       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                     Backend — FastAPI                                   │
│   main.py  ──►  auth (SIWE + JWT)  ·  SQLite / DB                        │
└───────────────────────────────────────────────┬──────────────────────────┘
                                                │
                    ┌───────────────────────────┼───────────────────────────┐
                    ▼                           ▼                           ▼
           ┌───────────────┐           ┌───────────────┐           ┌─────────────┐
           │  fetcher.py   │           │  features.py  │           │ graph_      │
           │  Etherscan V2 │──────────►│  hybrid_      │           │ builder.py  │
           └───────┬───────┘           │  scorer.py    │           └─────────────┘
                   │                   └───────┬───────┘
                   │                           │
                   │                   ┌───────┴───────┐
                   ▼                   ▼               ▼
             Etherscan V2          gnn_scorer.py   (optional graph
             (14 EVM chains)                        signals)

  Offline training (repo root):   data/ ──► ml/ scripts ──► models/ (.pkl, .pt)
                                         ▲                      │
                                         │                      │ loaded at
                                         └──────────────────────┘ inference
```

---

## Runtime flow: wallet analysis

What happens when a client calls an analyze endpoint (simplified):

```
  GET /analyze/{address}
           │
           ▼
    Resolve chain_id
           │
           ▼
    Fetch txs (Etherscan V2)
           │
           ▼
    Feature extraction (32+ behavioral features)
           │
     ┌─────┴─────┐
     ▼           ▼
 Hybrid score   Optional GNN / graph signals
 (IF + heuristics)
     │           │
     └─────┬─────┘
           ▼
    JSON: score, flags, graph, timeline, …
```

---

## ML training pipeline (offline)

Root-level `run_pipeline.py` runs **Stage 1 (Isolation Forest)** → **Stage 2 (Random Forest)** on CSV data under `data/`, then runs a quick inference check. The top-level `ml/` package holds training scripts, dataset utilities, and GNN/graph helpers; `backend/ml/` is the **runtime** package imported by FastAPI.

```
  Inputs                          Entry: run_pipeline.py (repo root)
  ──────                          ───────────────────────────────────
  data/*.csv  ────────────────────────┐
  (unlabeled + labeled)               │
                                      ▼
  extract_wallet_transactions.py      │     Stage 1 (unsupervised)
  (optional JSON)                     ├────► train_iforest.py
                                      │           │
                                      │           ▼
                                      │     isolation_forest.pkl
                                      │     iforest_scaler.pkl
                                      │           │
                                      │           ▼
                                      │     Stage 2 (supervised)
                                      │     train_rf.py / train_rf_enriched.py
                                      │           │
                                      │           ▼
                                      │     random_forest.pkl + meta JSON
                                      │           │
  Graph / GNN (optional)              │           ▼
  graph_pipeline.py · gnn_pipeline.py ├────► gnn_model.pt, gnn_scaler.pkl
                                      │           │
                                      └───────────┴────► predict.py (smoke test)
```

`backend/ml/run_pipeline.py` is a **different** entry: coordinated anomaly detection / clustering CLI (`python -m ml.run_pipeline` from `backend/`) for graph-based batch analysis.

---

## Project structure

```
metrox-v-1/
├── backend/                      # FastAPI application (deployable unit)
│   ├── main.py                   # App entry, routes, rate limits
│   ├── on_chain.py               # Base Sepolia report registry
│   ├── report_pdf.py             # PDF export
│   ├── ipfs.py                   # IPFS helpers (reports)
│   ├── requirements.txt
│   ├── Dockerfile · Procfile
│   ├── auth/                     # SIWE, JWT, nonce/verify
│   ├── db/                       # SQLAlchemy models
│   ├── scripts/                  # e.g. extract_scam_wallets.py
│   └── ml/                       # Runtime analysis (imported by main)
│       ├── config.py             # Chains, API keys
│       ├── fetcher.py            # Multi-chain transaction fetch + cache
│       ├── features.py           # Behavioral features
│       ├── hybrid_scorer.py      # ML + heuristics
│       ├── scorer.py · gnn_scorer.py
│       ├── graph_builder.py · pipeline.py · run_pipeline.py
│       ├── batch_analyzer.py · contract_auditor.py · token_scanner.py
│       ├── cross_chain.py · temporal_anomaly.py · mev_detector.py
│       ├── bridge_tracker.py · tracer.py · similarity.py
│       ├── sanctions.py · community_reports.py · explainability.py
│       ├── trained_model_bridge.py · data_loader.py · audit_nlp_analyzer.py
│       └── …
├── ml/                           # Offline training & dataset tooling (root)
│   ├── features.py · predict.py
│   ├── train_iforest.py · train_rf.py · train_rf_enriched.py
│   ├── gnn_pipeline.py · graph_pipeline.py
│   ├── combine_models.py · evaluate_models.py · merge_datasets.py
│   ├── contract_risk.py · extract_wallet_transactions.py
│   └── …
├── run_pipeline.py               # End-to-end IF → RF training (root)
├── one_off_training.py           # Ad-hoc training utilities
├── data/                         # Datasets & caches (large files often gitignored)
├── models/                       # Serialized artifacts (.pkl, .pt)
├── contracts/                    # Hardhat, Solidity, deploy scripts
├── bots/
│   └── discord_bot.py
├── chrome-extension/             # Manifest V3
├── blacklist/
├── package.json · next.config.ts # Optional Next.js app at repo root (if present)
└── README.md
```

---

## Capabilities (API surface)

The HTTP API exposes wallet analysis, batch screening, token scan, contract audit, sanctions checks, ENS, MEV/bridge/temporal/cross-chain helpers, community reports, and authenticated watchlists. Full endpoint tables are in the **API reference** section below.

**Core ideas:**

- **Wallet risk** — Hybrid scoring: Isolation Forest–style ML plus heuristic rules; optional GNN/graph signals
- **Multi-chain** — Etherscan V2–driven coverage across supported EVM chains
- **Auth** — SIWE + JWT for protected routes (e.g. watchlist)

---

## Tech stack

| Area | Technology |
|------|------------|
| API | FastAPI, Uvicorn, slowapi |
| Data / ML | pandas, NumPy, scikit-learn, NetworkX, node2vec |
| Blockchain | web3.py, Etherscan V2 |
| Auth | PyJWT, SIWE-style flows |
| DB | SQLAlchemy (SQLite by default; Postgres driver in requirements) |
| PDF / NLP | reportlab, google-genai (where enabled) |
| Contracts | Solidity, Hardhat (see `contracts/`) |

---

## Getting started — backend

From the repository root (adjust paths if your shell differs):

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# Unix:    source .venv/bin/activate

pip install -r requirements.txt
```

Set environment variables (at minimum `ETHERSCAN_API_KEY`; also `JWT_SECRET`, DB URL, etc. as needed). Copy or create `.env` at the repo root or under `backend/` per your setup.

Run the API (from `backend/` with `main` on `PYTHONPATH`, or from parent using module path):

```bash
cd backend
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Health: `GET http://127.0.0.1:8000/health`

---

## Getting started — ML pipeline (training)

Use the **root** `run_pipeline.py` for Isolation Forest → Random Forest training on CSVs in `data/`:

```bash
# from repository root
python run_pipeline.py
# or with synthetic data for a dry run:
python run_pipeline.py --synthetic
```

For the **coordinated graph pipeline** CLI (lives under `backend/ml/`):

```bash
cd backend
python -m ml.run_pipeline --help
```

Artifacts are written under `models/`; the backend loads them for inference where configured.

---

## API reference (summary)

### Core analysis

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Service status and chain count |
| `GET` | `/health` | Health check |
| `GET` | `/chains` | Supported chains |
| `GET` | `/analyze/{address}` | Full wallet analysis |
| `GET` | `/balance/{address}` | Native balance |
| `GET` | `/report/{address}` | JSON report |
| `GET` | `/report/{address}/pdf` | PDF report |

### Advanced

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/resolve/{name}` | ENS |
| `GET` | `/trace/{address}` | Fund flow |
| `GET` | `/cross-chain/{address}` | Cross-chain |
| `GET` | `/sanctions/{address}` | Sanctions |
| `GET` | `/tokens/{address}` | Token portfolio |
| `GET` | `/similar/{address}` | Similar wallets |
| `GET` | `/gnn/{address}` | GNN score |
| `GET` | `/temporal/{address}` | Temporal anomalies |
| `GET` | `/mev/{address}` | MEV |
| `GET` | `/bridges/{address}` | Bridges |

### Token, contract, batch, community, auth

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/token-scan/{address}` | ERC-20 risk scan |
| `GET` | `/contract-audit/{address}` | Contract audit |
| `POST` | `/batch` | Batch addresses |
| `POST` | `/batch/csv` | CSV upload |
| `POST` | `/community/report` | Community report |
| `GET` | `/community/reports/{address}` | Reports for address |
| `POST` | `/community/vote` | Vote |
| `GET` | `/community/recent` · `/community/flagged` | Feeds |
| `POST` | `/auth/nonce` · `/auth/verify` | SIWE |
| `GET` | `/auth/me` | Current user |
| — | `/watchlist/*` | Watchlist (JWT) |

Default query: `?chain_id=1` (Ethereum mainnet).

**Example:**

```bash
curl "http://127.0.0.1:8000/analyze/0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045?chain_id=1"
```

---

## Risk score bands

| Range | Label |
|-------|--------|
| 0–30 | Low |
| 31–60 | Medium |
| 61–80 | High |
| 81–100 | Critical |

Hybrid scoring combines ML (Isolation Forest on behavioral features) with heuristic rules; GNN can augment graph-heavy wallets.

---

## Deployed contract (on-chain reports)

| | |
|--|--|
| **Contract** | `RiskRegistryV2` (UUPS proxy) |
| **Network** | Base Sepolia (84532) |
| **Address** | [`0x27000F59e3c3918Ae000D90f002a971EC2dCC6C8`](https://sepolia.basescan.org/address/0x27000F59e3c3918Ae000D90f002a971EC2dCC6C8) |

---

## Security & auth

Wallet login uses SIWE-style flows: nonce → signed message → JWT for protected routes. Do not commit real `.env` secrets; use strong `JWT_SECRET` in production.

---

## Optional: Discord bot & extension

```bash
pip install discord.py aiohttp
set METROX_DISCORD_TOKEN=your_token
set METROX_API_URL=http://127.0.0.1:8000
python bots/discord_bot.py
```

Load `chrome-extension/` via Chrome **Load unpacked** (Manifest V3).

---

## Contributing

1. Fork the repository  
2. Create a branch (`git checkout -b feature/your-feature`)  
3. Commit and push  
4. Open a pull request  

---

## License

MIT — see [LICENSE](LICENSE).

---

<p align="center">
  Metrox backend &amp; ML
</p>
ed` | Feeds |
| `POST` | `/auth/nonce` · `/auth/verify` | SIWE |
| `GET` | `/auth/me` | Current user |
| — | `/watchlist/*` | Watchlist (JWT) |

Default query: `?chain_id=1` (Ethereum mainnet).

**Example:**

```bash
curl "http://127.0.0.1:8000/analyze/0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045?chain_id=1"
```

---

## Risk score bands

| Range | Label |
|-------|--------|
| 0–30 | Low |
| 31–60 | Medium |
| 61–80 | High |
| 81–100 | Critical |

Hybrid scoring combines ML (Isolation Forest on behavioral features) with heuristic rules; GNN can augment graph-heavy wallets.

---

## Deployed contract (on-chain reports)

| | |
|--|--|
| **Contract** | `RiskRegistryV2` (UUPS proxy) |
| **Network** | Base Sepolia (84532) |
| **Address** | [`0xFc3528536bfA705Ae0E40946Fe26A1F86fBAAF74`](https://sepolia.basescan.org/address/0xFc3528536bfA705Ae0E40946Fe26A1F86fBAAF74) |

---

## Security & auth

Wallet login uses SIWE-style flows: nonce → signed message → JWT for protected routes. Do not commit real `.env` secrets; use strong `JWT_SECRET` in production.

---

## Optional: Discord bot & extension

```bash
pip install discord.py aiohttp
set KRYPTOS_DISCORD_TOKEN=your_token
set KRYPTOS_API_URL=http://127.0.0.1:8000
python bots/discord_bot.py
```

Load `chrome-extension/` via Chrome **Load unpacked** (Manifest V3).

---

## Contributing

1. Fork the repository  
2. Create a branch (`git checkout -b feature/your-feature`)  
3. Commit and push  
4. Open a pull request  

---

## License

MIT — see [LICENSE](LICENSE).

---

<p align="center">
  Kryptos backend &amp; ML
</p>
