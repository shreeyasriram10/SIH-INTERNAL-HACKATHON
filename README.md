# LOHA DRISHTI

Maritime cargo chartering and decision support for steel raw-material imports: given a bulk parcel, pick the vessel class, discharge port, cost and risk.

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-284%20passing-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Live demo:** https://loha-drishti-blue.vercel.app/ (sign in with a demo account below; serverless, so data resets on cold start)

## Overview

LOHA DRISHTI was built for Smart India Hackathon problem statement **PS 26006** (Ministry of Steel / Steel Authority of India Limited): decision support for chartering vessels to bring coking coal, thermal coal and iron ore from overseas origins to India's east coast.

A procurement officer enters a parcel (cargo type, tonnage, origin, destination plant, timing). The platform returns a ranked set of vessel-class and discharge-port options with a full landed-cost breakdown, a risk index, feasibility checks against each ship's draft, length and beam, and a freight forecast from a trained regression model. It is aimed at chartering and procurement teams who today make these calls from spreadsheets and broker quotes.

### The problem

The cheapest freight quote is often not the cheapest delivered tonne. Berth draft, monsoon congestion, demurrage, lightering and rail distance to the plant can all overturn a choice made on freight rate alone. The platform puts those factors into one ranking and shows its working.

> All market, port and vessel figures are **synthetic planning values calibrated against public dry-bulk benchmarks**, not SAIL data. Every response that carries a prediction says so in a `data_source` field.

## Features

| Area | Dashboard section | API |
|---|---|---|
| Vessel x berth recommendation, cost stack, risk index | Command Centre | `POST /api/decision/optimize` |
| Freight forecast with P10-P90 bands and market timing | Freight Intelligence | `POST /api/ml/rate-horizon` |
| Charter planner: multi-voyage schedule, spot vs 3/6-month contract, final recommendation | Charter Planner | `POST /api/planning/charter-plan` |
| Draft / LOA / beam / handling checks at load port and each berth | Charter Planner | `POST /api/planning/constraints` |
| Disruption scenarios; idle-vessel wait-or-reposition | What-If Simulator | `POST /api/decision/simulate`, `POST /api/decision/idle-reposition` |
| Congestion forecast, demand/supply balance, seasonal calendar | Market & Congestion | `GET /api/market/*` |
| Explainability: Shapley attributions and permutation importance | ML Model & Training | `POST /api/ml/explain`, `GET /api/ml/importance` |
| Rule-based copilot that answers from live data (no external LLM call) | Copilot drawer | `POST /api/copilot/ask` |
| Alert centre, admin-editable emergency contacts, shared SOS alerts | Header | `/api/ops/*` |
| Strategic waterways map with sample vessel positions (static, synthetic) | Map | `GET /api/waterways` |
| Offline mode (service worker caches reference data and the last plan) | Everywhere | `/sw.js` |
| Requirement-by-requirement check against the problem statement | PS Alignment Check | `GET /api/system/alignment` |

The dashboard is a view over the API. Port and vessel figures come from `/api/ports` and `/api/vessels`, and every recommendation comes from `/api/decision/optimize`. A header badge reads **LIVE MODEL** when numbers came from the service and **OFFLINE ESTIMATE** when the API was unreachable and the page used its local approximation.

## Architecture

```mermaid
flowchart LR
    UI["Browser: login, dashboard, ML console, verification"] -->|cookie session| API[FastAPI app]
    API --> Auth["auth.py: bcrypt + JWT, role checks"]
    API --> Routers[routers/*]
    Routers --> Engine[decision_engine.py]
    Routers --> Planner[planning.py]
    Routers --> Market[market.py]
    Routers --> Copilot[copilot.py]
    Engine --> Registry[model_registry.py]
    Planner --> Engine
    Registry --> Model["model.pkl: GradientBoostingRegressor"]
    Engine --> Network["network.py: ports, stowage, rail"]
    Routers --> DB[("SQLite via SQLAlchemy")]
    Routers --> SOS["sos.py: DB or Upstash Redis"]
```

### Decision engine

`services/decision_engine.py` scores every feasible (vessel class x discharge port) pairing and ranks them on **risk-adjusted landed cost**: `cost_per_tonne x (1 + 0.35 x risk/100)`.

Cost stack per candidate (USD):

| Component | How it is computed |
|---|---|
| Ocean freight | predicted USD/MT x parcel tonnage |
| Deadfreight | booked-but-unfilled space beyond a 10% tolerance |
| Vessel hire | (sea days + port days) x daily hire |
| Port dues | flat rate per tonne discharged |
| Demurrage | waiting beyond free laytime, at the berth's rate |
| Lightering | only where the berth cannot take the laden draft |
| Inland evacuation | rail km to plant x tariff x tonnage |

Feasibility is a real filter:

- **Load port.** Each origin loads at a named terminal (Hay Point, Newcastle, Port Hedland, Taboneo, Richards Bay, Saldanha, Hampton Roads, Baltimore) with its own draft, LOA, beam, loading rate and queue. A shallow terminal part-loads a deep ship; one that cannot berth the class rules it out.
- **Discharge berth.** A candidate is dropped when laden draft exceeds the berth's usable draft by more than 4 m (below that it is lightered), or when LOA or beam exceed the berth limit. Part-loaded ships float higher, so laden draft scales with utilisation.
- **Congestion by month.** Berth queues use a monthly factor (monsoon x1.35, post-monsoon backlog x1.15, Jan-Mar import rush x1.10).

Excluded pairings come back in `context.excluded` with a reason; every candidate carries its `constraint_checks`.

The risk index (0-100) blends berth congestion (30%), seasonal exposure (25%), freight volatility (25%) and under-keel margin (20%).

**Cargo affects capacity.** `services/network.py` computes what each class can actually lift from the cargo's stowage factor, so an 80,000 MT coal parcel needs two Supramaxes where the same tonnage of ore fits one Panamax:

| Cargo | Stowage (m³/t) | Binds on | Panamax lift |
|---|---|---|---|
| Coking coal | 1.30 | volume | ~76,900 MT |
| Thermal coal | 1.35 | volume | ~74,100 MT |
| Iron ore fines | 0.45 | weight | 80,000 MT |
| Iron ore lumps | 0.50 | weight | 80,000 MT |

Rail distance is looked up per berth-and-plant pair, so the destination plant can change the recommended port.

### Charter planning

`services/planning.py` turns one parcel into a programme. Each month of the horizon is a full engine run, then a dynamic programme schedules voyages so arrivals always cover plant consumption to date, with cargo held ahead of need costing 1% of FOB per month. Spot, 3-month and 6-month structures are compared on expected cost plus half their cost-at-risk (P90 minus expected); contract rates are the mean forward rate plus a 2.5% / 4% term premium. Every assumption is returned in the response.

### Disruption scenarios

`POST /api/decision/simulate` scores the cargo under baseline and disrupted conditions in one call and reports both the raw and risk-adjusted cost deltas.

| Scenario | Definition |
|---|---|
| Cyclone | cyclone-season month, +4 days berth wait, market pressure +35% |
| Monsoon | south-west monsoon month, +1.8 days berth wait |
| Port blocked | the berth the cargo was going to use is removed |
| Freight spike | market pressure +50% |
| Bunker spike | bunker price +40%, fed through the freight model |
| Vessel unavailable | the class the cargo was going to use is withdrawn |

### Freight model

A `GradientBoostingRegressor` predicts `freight_rate_usd` from distance, month, bunker price, a market pressure index and one-hot origin (Australia, Indonesia, South Africa, USA). It was chosen over Random Forest, Extra Trees and Ridge by 5-fold cross-validation on 1,200 training rows of a 1,500-row synthetic dataset (`backend/ml/freight_data.csv`). Held-out results on the remaining 300 rows, from `backend/ml/model_metadata.json`:

```
R² 0.9906   MAE $0.65/MT   RMSE $0.84/MT   MAPE 2.90%
```

These numbers describe fit to synthetic data, not accuracy against real market rates.

`POST /api/ml/rate-horizon` returns a daily series around today, recomputed from the server clock on each call. Because the model's only time feature is `month`, `services/rate_horizon.py` blends predictions from the two bracketing months to get a smooth daily curve, and anchors day 1 of the forecast to the last historical point. The historical leg is the model's own back-cast, not observed market data (`FreightHistory` is not populated yet).

`services/model_registry.py` loads `model.pkl` once per process, reloads it if the file changes, and retrains in memory if the artifact is missing or incompatible with the installed scikit-learn.

## Tech stack

| Layer | Tools |
|---|---|
| API | FastAPI, Uvicorn, Pydantic v2 |
| Data | SQLAlchemy 2 on SQLite (15 tables) |
| Auth | bcrypt, python-jose (JWT in an httpOnly cookie), role-based access |
| ML | scikit-learn, pandas, NumPy, joblib |
| Front end | Server-served HTML, vanilla JavaScript, Leaflet + markercluster, service worker |
| Tests | pytest, httpx (FastAPI TestClient) |
| Deploy | Vercel Python runtime (`vercel.json` -> `api/index.py`) |

## Getting started

**Prerequisites:** Python 3.11+ (tested with 3.13).

```bash
git clone https://github.com/shreeyasriram10/SIH-INTERNAL-HACKATHON.git
cd SIH-INTERNAL-HACKATHON
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

A trained `backend/ml/model.pkl` is committed. To rebuild it (optional):

```bash
python backend/ml/train.py
```

Run the server from the repo root:

```bash
python -m uvicorn main:app --reload --app-dir backend --port 8000
```

On Windows, `run.bat` activates a venv if present, installs dependencies if missing, trains the model if absent, and starts the server.

| Page | URL |
|---|---|
| Sign-in | http://localhost:8000/ |
| Executive dashboard | http://localhost:8000/app |
| ML model & training | http://localhost:8000/ml-training |
| System verification | http://localhost:8000/verification |
| Swagger / OpenAPI | http://localhost:8000/docs |

**Demo accounts** (seeded on first boot with bcrypt hashes; password set by `LOHA_DEMO_PASSWORD`, default `12345`):

| Email | Role |
|---|---|
| admin@sail.gov.in | Admin |
| analyst@sail.gov.in | Analyst |
| officer@sail.gov.in | Procurement Officer |

### Configuration

All settings are read from environment variables; see [`.env.example`](.env.example). The app does not load `.env` on its own, so export the variables or pass the file to Uvicorn:

```bash
python -m uvicorn main:app --app-dir backend --port 8000 --env-file .env
```

| Variable | Default | Purpose |
|---|---|---|
| `LOHA_SECRET_KEY` | random per process | JWT signing key. Set it in any deployment, or sessions die on restart. |
| `LOHA_TOKEN_TTL_MIN` | `720` | Access-token lifetime (minutes) |
| `LOHA_CORS_ORIGINS` | localhost dev origins | Comma-separated allow-list |
| `LOHA_DEMO_PASSWORD` | `12345` | Password for the seeded demo accounts |
| `LOHA_SEED_DEMO_ACCOUNTS` | `1` | Seed the demo accounts. Set `0` before real data. |
| `LOHA_REPAIR_DEMO_ACCOUNTS` | `0` | Rewrite demo passwords on every boot |
| `LOHA_SIGNUP_DOMAINS` | empty (closed) | Email domains allowed to self-register |
| `LOHA_COOKIE_SECURE` | from request scheme | Force the cookie's Secure flag |
| `LOHA_LOGIN_MAX_ATTEMPTS` / `LOHA_LOGIN_WINDOW_SEC` | `8` / `300` | Login throttle (per container) |
| `LOHA_LOG_LEVEL` | `INFO` | Log level |
| `LOHA_ESRI_KEY` | empty | Optional Esri basemap key injected into pages |
| `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` | unset | Optional shared SOS store across serverless containers (Vercel `KV_REST_API_*` also accepted) |

## API reference

All `/api` routes except `/api/auth/register`, `/api/auth/login` and `/api/waterways/*` require a session. Full schemas are at `/docs`.

| Method | Path | Access |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login`, `/api/auth/logout` | public |
| GET | `/api/auth/me`, `/api/auth/access` | session |
| GET | `/api/ports/`, `/api/vessels/` | session |
| POST | `/api/cargo/` | Admin, Analyst |
| GET | `/api/cargo/` | session (own cargo; Admin sees all) |
| POST | `/api/decision/optimize`, `/simulate`, `/idle-reposition` | session |
| GET | `/api/decision/history` | session |
| POST | `/api/planning/charter-plan`, `/api/planning/constraints` | session |
| GET | `/api/market/congestion`, `/demand-supply`, `/seasonal` | session |
| GET | `/api/ml/info`, `/api/ml/importance` | Admin, Analyst |
| POST | `/api/ml/predict`, `/forecast-curve`, `/explain`, `/rate-horizon` | Admin, Analyst |
| POST | `/api/ml/train` | Admin, Analyst |
| POST | `/api/copilot/ask`; GET `/api/copilot/suggestions` | session |
| GET | `/api/ops/alerts`; GET/POST/PUT/DELETE `/api/ops/emergency` | session (writes Admin) |
| GET/POST | `/api/ops/sos`, `/sos/{id}/ack`, `/sos/{id}/resolve` | session |
| GET | `/api/system/status`, `/api/system/run-tests` | Admin |
| GET | `/api/system/alignment`, `/api/system/reports`; POST `/api/system/reports/save` | session |
| GET | `/api/waterways`, `/{id}`, `/{id}/vessels`, `/vessels/all` | public (static synthetic data) |
| GET | `/healthz` | public |

## Project structure

```
api/index.py              Vercel entrypoint (imports backend/main.py)
backend/
  main.py                 FastAPI app, routers, page serving, startup seeding
  auth.py                 bcrypt, JWT cookie sessions, role checks, login throttle
  database.py             SQLAlchemy engine/session, additive column migration
  models.py               ORM tables
  schemas.py              Pydantic request/response models
  seed_data.py            Reference data and demo accounts
  routers/                auth, cargo, copilot, decision, market, ml, ops,
                          planning, ports, system, vessels, waterways
  services/               decision_engine, planning, network, market, explain,
                          model_registry, rate_horizon, idle, alerts, alignment,
                          copilot, sos
  ml/                     train.py, freight_data.csv, model.pkl, model_metadata.json
  static/                 login, app, ml_training, verification pages; ld-*.js/css; sw.js
  tests/test_api.py       pytest suite
requirements.txt
run.bat                   Windows launcher
vercel.json
```

## Testing

```bash
pip install -r requirements.txt   # includes pytest and httpx
python -m pytest backend/tests -q
```

284 tests, covering page routing, authentication and role policy (including that the demo password is not a bypass), reference data, the ML pipeline and caching, the decision engine's ranking, cost identity and feasibility rules, disruption scenarios, the rolling forecast, the charter planner, market views, Shapley additivity, alerts, emergency contacts, SOS, the copilot and the alignment check. `/api/system/run-tests` runs a subset in-process for the verification page.

## Security notes

- Sessions use an httpOnly, `SameSite=strict` cookie; bearer tokens also work for Swagger.
- Commercial figures (landed cost, tariffs, hire, predictions, history) require a session; system status and the in-app test battery are Admin-only.
- Self-registration is closed unless `LOHA_SIGNUP_DOMAINS` is set. Failed sign-ins are throttled and audit-logged.

**Not done yet, and needed before real data:** token revocation, MFA, encryption at rest, a shared (not per-container) login throttle, and hosting on government infrastructure with SSO rather than public cloud.

## Deployment notes

`vercel.json` routes every request to `api/index.py`.

- **SQLite does not persist on serverless.** On Vercel/Lambda `database.py` copies the database to `/tmp`, so each cold start resets writes. The database URL is currently hard-coded to SQLite in `database.py`; moving to managed Postgres needs a small code change.
- If the model artifact is missing in a fresh container, the registry trains in memory on first use.

## Roadmap

- Make the database URL configurable and move to Postgres
- Populate `FreightHistory` with observed market data and backtest the model against it
- Token revocation, MFA and a shared rate limiter
- Pin dependency versions (the committed model was trained with scikit-learn 1.9.0)

## Author

Built by [Shreeya S](https://github.com/shreeyasriram10) and team as a Smart India Hackathon project; see the commit history for contributors. An earlier single-file UI prototype and the original design blueprint live in [LOHA-DRISHTI](https://github.com/shreeyasriram10/LOHA-DRISHTI).

## License

License: not yet specified.
