# JUDGES

# CardSense — Judge testing guide

Everything below runs against the live deployment. No local setup needed —
just a browser (and, optionally, Chrome for the extension).

- **App:** https://card-sense-ata.vercel.app
- **API:** https://cardsense-api-906422361113.us-central1.run.app
- **Repo:** this one — see README.md for architecture and local/cloud deploy instructions.

CardSense reads a connected bank feed, extracts each card’s reward terms with
Gemini, and tells you which card to use — and what you left on the table by
not using it. Everything on screen is computed from real Plaid Sandbox
transactions and real extracted card terms; nothing is hand-typed or faked
for the demo.

## 1. Reset the account to a clean, disconnected state

The app is one shared sandbox account. If a previous tester (or our own
rehearsal) left it connected, the dashboard will show data immediately
instead of the empty “connect your accounts” state. Reset first so you see
the real first-run experience.

```bash
curl -X POST https://cardsense-api-906422361113.us-central1.run.app/api/v1/demo/reset \
  -H "X-Internal-Secret: 65415c4308a1d56e0bc3726fa723baf673ff11f8def826182bff03acce265fde"
```

This clears transactions and disconnects any Plaid Item. It does **not**
delete the wallet’s cards or their already-extracted reward terms — re-running
Gemini extraction on every reset would slow down testing for no reason. It
only works against Plaid Sandbox (guarded server-side), so there is no real
account or real money anywhere in this path.

Refresh https://card-sense-ata.vercel.app after resetting. The dashboard
should read **“Connect spending data to see what your cards actually
earned”** with every section below the hero hidden — that gating is a real
feature (`hasConnectedData` in page.tsx), not a
loading state.

## 2. Connect the browser extension (optional, ~2 minutes)

The extension recommends a card at checkout on any shopping site, using the
same rules and the same optimiser as the dashboard.

1. Go to `chrome://extensions`, enable **Developer mode** (top right).
2. Click **Load unpacked** and select `frontend/extension/` from this repo.
3. Click the CardSense icon → the puzzle-piece icon in Chrome’s toolbar → pin it, so it’s visible.
4. Right-click the icon → **Options** (or open it from `chrome://extensions`).
5. Enter the backend origin: `https://cardsense-api-906422361113.us-central1.run.app` → **Save backend**. Chrome will ask for permission to read that origin — accept it.

There is no API key to enter — the extension only ever sends a hostname and a
site name to `/api/v1/advise/merchant`, never a page, a form, or a card
number. That endpoint is intentionally unauthenticated (it is read-only
advice, and the extension has to work with no login).

Until step 3 below (connecting Plaid) is done, the wallet has cards but no
spend history, so the extension will still answer correctly.

## 3. Connect a bank account with Plaid

1. On the dashboard, click **Connect accounts** (bottom-right floating button).
2. Step 1 of 3: click **Connect with Plaid**. A real Plaid Link modal opens — this is Plaid’s own UI, not ours.
3. Search for any institution (e.g. **“Chase”** or **“Platypus Bank”**) and select it.
4. Sandbox login — use Plaid’s standard test credentials:
    - Username: `user_good`
    - Password: `pass_good`
    - If asked for a code: `1234`
5. Select the checking/credit accounts offered and continue. Plaid Link closes on its own once it succeeds.
6. Step 2 of 3 shows the wallet’s cards and whether their reward terms are already parsed — this is real state, not staged. Click **Next**.
7. Step 3 of 3 asks which reward currency to optimise for (points / cash back / miles) — pick one or **Skip** to let the strategy agent choose automatically.
8. Click **Finish setup**. You’ll see all five agents run live, in order (ingestion → card intelligence → strategy → forecast → advisory), each flipping from queued → working → done.
9. Click **See what you missed** to land on the filled-in dashboard.

This is the same Gemini + Google ADK pipeline described in
README.md — nothing here is precomputed for the demo. If you’d
rather watch a specific proof point, see §5.

## 4. Walk through the product

Once connected, the dashboard (`/`) shows, top to bottom:

- **Hero figure** — total unclaimed rewards this period, plus the plain-English headline explaining why.
- **Excluded activity strip** — what was deliberately left out of the comparison (card payments, transfers) and why.
- **Track record** — recommendations taken vs. dismissed vs. still open, with what they actually returned once the transaction window closed.
- **Strategy plan** — the ranked, dollar-ordered list of actions worth taking.
- **Welcome bonuses** — any card mid-way to a signup bonus, and whether it’s worth paying a routing fee to close the gap before the deadline.
- **What to do next** — the recommendation list. Shows 3 at a time with “Show N more” to expand — click it to confirm it isn’t just a static 3-item list.
- **Where it’s leaking** — spend by category, bar length = total reward available, hatched portion = what went to the wrong card.
- **Bill routing** — where paying a routing service’s fee to hit a welcome-bonus minimum is actually worth it (rare, and stated as such when it isn’t).
- **Cards & caps** — every wallet card’s current spend against its reward caps.
- **Reward track** — the same quarter’s activity priced independently in cash back, miles, and points, so you can see they’re genuinely different valuations, not the same number relabeled three times.

Other pages, from the top nav:

- **Forecast** (`/forecast`) — projected spend and rewards if nothing changes.
- **Goals** (`/goals`) — the reward-track preference set during onboarding, editable here.
- **Track record** (`/history`) — the full ledger of every recommendation ever made: still open, taken, dismissed, and superseded.
- **Cards** (`/cards`) — the wallet, each card’s source document, and its extraction confidence.
- **Activity** (`/activity`) — every agent run, in order, with **“How the agents share state”** — the actual data contract each stage reads and writes.

## 5. Proof this is real Gemini + Google ADK, live

- **Live agent run:** repeat step 3 above (or click **Connect accounts** → **Connect with Plaid** again after a reset) and watch the five-stage progress list — that is a real, polled run against `/api/v1/runs`, not an animation.
- **Model + token usage:**
    
    ```bash
    curl https://cardsense-api-906422361113.us-central1.run.app/api/v1/quality/agents
    ```
    
    Returns the real model (`gemini-3.5-flash`), token counts, and estimated cost per agent, sourced from persisted Vertex AI call records — nothing hardcoded.
    
- **Card term extraction:** open `/cards` and look at any card’s “source” — that’s a real issuer terms page or PDF Gemini read and extracted a structured reward schedule from, with a confidence score. A wrong or unreadable source is excluded rather than guessed, by design.
- **Backend on Google Cloud:** the API origin above is a Cloud Run service; the Cloud Run console (Cloud Run → `cardsense-api` → Logs/Revisions) shows live request traffic during this walkthrough.
- **Google ADK:** the deployed backend runs `PIPELINE_ENGINE=adk` — every stage above executes through Google’s Agent Development Kit, not a custom scheduler standing in for it.

## Troubleshooting

- **Dashboard still shows data after reset:** the 10-second Next.js cache window means a reset can take up to 10s to be visible — wait and reload.
- **Plaid Link doesn’t open:** likely an ad blocker or content blocker on `cdn.plaid.com` — disable it for this site and reload.
- **Extension shows “No call to make”:** the site isn’t in the merchant table, or the merchant genuinely has no wallet card with a matching reward rule — this is a deliberate decline, not a bug (see README.md for the honesty-over-guessing design principle).
- **Something looks broken:** email hanchengyi.1611@gmail.com — we’re happy to walk through it live.
