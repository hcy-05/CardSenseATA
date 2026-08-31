# CardSense

CardSense is a single-user prototype that analyses credit-card transactions and
reward terms, then recommends which held card to use. It includes a Next.js
dashboard, a FastAPI backend, and an unpacked Chrome extension.

> CardSense is not a production financial service. The API uses a fixed demo
> user and has no authentication, multi-user isolation, or rate limiting. Use
> synthetic data only.

## How it works

```text
Plaid Sandbox or CSV
  -> transaction ingestion
  -> card-term extraction
  -> reward strategy
  -> 30-day forecast
  -> grounded advice
  -> dashboard and Chrome extension
```

The default pipeline uses Google ADK. Ingestion, reward calculations, and
forecasting are deterministic; Gemini is used for card-term extraction and
advice wording when configured. Financial arithmetic does not depend on model
output, and unreadable or low-confidence terms are excluded.

Local demo mode stores data in `backend/.localstore.json`. Cloud mode uses
Firestore. Plaid and Gemini are optional and configured independently.

## Repository layout

| Path | Purpose |
|---|---|
| `backend/` | FastAPI API, agent pipeline, persistence, and evaluations |
| `frontend/web/` | Next.js 16 dashboard |
| `frontend/extension/` | Chrome Manifest V3 merchant-advice extension |
| `architecture.pdf` | System architecture diagram |

## Run locally

Requirements: Python 3.12+, Node.js 20+, and npm.

Start the backend:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8080
```

The example environment enables local storage and deterministic fallbacks.
Check the API with:

```bash
curl -fsS http://localhost:8080/health
```

In another terminal, start the dashboard:

```bash
cd frontend/web
cp .env.local.example .env.local
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The supplied frontend
configuration points to the local API. Set `CARDSENSE_USE_MOCK_DATA=true` only
when intentionally developing without the backend.

To load the extension, open `chrome://extensions`, enable Developer mode, and
load `frontend/extension` as an unpacked extension. Its backend defaults to
`http://localhost:8080` and can be changed from the extension settings.

## Optional integrations

Edit `backend/.env` to enable either integration:

```env
# Vertex AI / Gemini; requires Google Application Default Credentials
GOOGLE_CLOUD_PROJECT=your-project-id
GOOGLE_CLOUD_LOCATION=global
FINANCE_AGENT_MODEL=gemini-3.5-flash

# Plaid Sandbox
PLAID_CLIENT_ID=your-client-id
PLAID_SECRET=your-sandbox-secret
PLAID_ENV=sandbox
```

Useful backend settings:

- `DEMO_MODE=true` uses the local JSON store; `false` requires Firestore.
- `PIPELINE_ENGINE=adk` selects ADK; `orchestrator` selects the built-in
  fallback.
- `GEMINI_ENABLED=false` forces deterministic model fallbacks.
- `INTERNAL_RUN_SECRET` protects reset, seed, import, scheduler, and forced
  evaluation routes. Replace the example value outside local development.

Stop the backend before deleting `backend/.localstore.json` to reset local
state.

## Verify changes

```bash
cd backend
python -m pip install -r requirements-dev.txt
python -m pytest tests -q
python -m evals.run_agent_evals

cd ../frontend/extension
npm test

cd ../web
npm run lint
npx tsc --noEmit
npm run build
```

## Current limitations

- The API is single-user and unauthenticated.
- Reward simulation does not cover every issuer condition or promotion.
- Some point and mile valuations are explicitly unconfirmed placeholders.
- Catalogue comparisons do not yet simulate gains from acquiring a new card.
- Plaid webhook delivery is verified but is not registered during Link setup;
  use manual or scheduled sync.
- The extension is an unpacked demo, not a Chrome Web Store release.

## More documentation

- [Backend](backend/README.md)
- [ADK workflow](backend/adk_agents/README.md)
- [Frontend](frontend/README.md)
- [Chrome extension](frontend/extension/README.md)
- [Architecture diagram](architecture.pdf)
