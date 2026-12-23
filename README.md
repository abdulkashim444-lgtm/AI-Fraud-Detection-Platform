# AI Fraud Detection Platform

> **Status: incomplete learning prototype — simulated data only.**
> This is not a production fraud system, it has not been trained or evaluated
> on real transaction data, and it should not be used to make real payment or
> security decisions. The frontend source is also missing from this repository
> (see "Current state" below), so the app does not run as committed.

A small full-stack exercise that simulates what a fraud-monitoring dashboard
backend might look like: randomly generated transactions are scored by a
hand-written rule set, flagged transactions become alerts and investigation
cases, and an optional Gemini-powered chat endpoint can explain a simulated
case in natural language.

## Current state (important)

- There is **no `src/` directory** in this repo, but `index.html` loads
  `/src/main.tsx` and `server.ts` imports `./src/types.js`. Until that frontend
  code is restored, `npm run dev` / `npm run build` will fail. What is actually
  committed is the Express backend (`server.ts`), `index.html`, config files,
  and a seeded state file (`db_state.json`).
- All transactions, alerts, cases, and audit logs are **synthetic**, generated
  with `Math.random()` in `server.ts` (60 seeded transactions on first run if
  `db_state.json` is absent) and persisted to the local JSON file
  `db_state.json`. There is no database.
- There is **no machine-learning model** in this codebase: no ML libraries, no
  training code, no dataset, and no evaluation. The "model performance" figures
  the API returns for XGBoost / Random Forest / LightGBM / Isolation Forest /
  autoencoder / LSTM are **hardcoded constants** in `server.ts`
  (`MODEL_PERFORMANCE_METRICS`), not measured results, and switching the
  "active model" only changes a stored name — scoring never changes.
- The per-transaction "SHAP values" are likewise **hand-written formulas with
  a random component**, not output from the SHAP library or any trained model.
  The "anomaly score" is just the rule-based risk score divided by 100.

## What the code actually implements

Backend (`server.ts`, Express + TypeScript):

- **Simulated transaction generator** — random amounts, merchants, countries,
  devices, IPs, and behavioural features (failed logins, geo distance, device
  risk, velocity, etc.). Roughly 12% of generated transactions are made to
  look fraudulent.
- **Rule-based risk scoring** — a fixed set of additive rules (suspicious IP
  +25, failed logins +20, large geo jump +25, risky device +15, ZIP mismatch
  +15, bot-like hover time +10, large amount +10), capped at 99, with a
  templated explanation string. Scores ≥ 75 are rejected, ≥ 50 flagged.
- **REST API** over the JSON state file:
  - `GET /api/health`
  - `GET /api/dashboard/metrics`
  - `GET /api/transactions`, `POST /api/transactions/stream-trigger`
    (generates one new simulated transaction; may create an alert/case)
  - `GET /api/alerts`, `PUT /api/alerts/:id`
  - `GET /api/cases`, `POST /api/cases`, `PUT /api/cases/:id`
  - `GET /api/graph` (entity graph built from the simulated transactions)
  - `GET /api/models/performance` (hardcoded constants, see above),
    `POST /api/models/select` (stores a model name only)
  - `GET /api/audit-logs` (seeded/simulated entries)
  - `POST /api/copilot/chat`, `POST /api/copilot/explain`
- **Optional Gemini copilot** — if `GEMINI_API_KEY` is set, the copilot
  endpoints call Gemini (`gemini-3.5-flash` via `@google/genai`) to discuss a
  simulated case/transaction. Without a key (or on API error) they return a
  canned, template-based "expert fallback" response. The LLM only explains
  the simulated data; it does not detect fraud.
- Alert "channels" (Slack/SMS/Email) are recorded as strings in the state
  file only — nothing is actually sent. There is no Kafka, despite a seeded
  case note mentioning one; that note is fictional sample content.

Frontend dependencies (React 19, Vite, Tailwind CSS 4, Recharts, lucide-react,
motion) are declared in `package.json`, but as noted above the frontend
source itself is not in this repository.

## Tech stack (as committed)

- Node.js + Express 4 + TypeScript (`tsx` for dev, `esbuild` for the server
  bundle), Vite 6
- React 19 / Tailwind CSS 4 / Recharts — dependencies only; source missing
- `@google/genai` for the optional Gemini copilot
- Persistence: local `db_state.json` file (no PostgreSQL or other database)
- No Docker, no CI, no authentication/authorization (no JWT, no RBAC), no
  encryption layer, and no tests in this repo

## Running it

These are the scripts defined in `package.json`. Note the missing-frontend
warning above: as committed, the dev/build commands will fail on the absent
`src/` files, so treat this as the intended workflow once that code is
restored.

```bash
npm install
cp .env.example .env   # optional; set GEMINI_API_KEY to enable the copilot
npm run dev            # tsx server.ts — intended to serve on port 3000
```

Other scripts: `npm run build` (Vite build + server bundle),
`npm start` (`node dist/server.cjs`), `npm run lint` (`tsc --noEmit`).

Environment variables (see `.env.example`): `GEMINI_API_KEY` (optional) and
`APP_URL` (hosting metadata from the original AI Studio template; not read by
`server.ts`).

## Limitations

- Simulated data and rule-based scoring only; no real fraud detection, no
  trained model, no measured accuracy/precision/recall of any kind.
- Hardcoded "model metrics" and formula-based "SHAP values" are illustrative
  placeholders and must not be quoted as results.
- Frontend source missing — the project is not runnable end-to-end as
  committed.
- Single JSON file for state: no concurrency safety, no migrations, not
  suitable beyond a local demo.
- No auth, no input validation beyond basic checks, no rate limiting, no
  tests, no deployment configuration in the repo.

## Why this README was rewritten

An earlier version of this README described enterprise/ML capabilities
(SHAP interpretability, PostgreSQL, Docker, JWT/RBAC, production-ready
real-time prevention) that the code does not contain. This version describes
only what is actually in the repository.
