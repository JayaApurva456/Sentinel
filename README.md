# Sentinel — Agentic Supply Chain Risk & Recovery System

Built for **HackOn Agentic AI with IBM Bob & watsonx**.

A multi-agent system in watsonx Orchestrate that detects supplier disruption
risk before it hits production and drafts a recovery plan — alternate
supplier, revised timeline, stakeholder communications — for human approval.
Nothing is ever auto-sent.

## Architecture

```
Monitor Agent  ->  Risk Analyst Agent  ->  Sourcing Agent  ->  Comms Agent
   (detects)          (scores + explains)     (finds alts)      (drafts only)
                                                                        |
                                                                        v
                                                        Orchestrator + human approval gate
```

All four agents call a single FastAPI backend (`main.py`) as their tool
layer. The backend was scaffolded with IBM Bob (Plan mode -> Code mode,
`/init` for persistent context, literate coding for the risk-scoring
function). See `AGENTS.md` for the project context Bob was given, and
`agent_instructions.md` for the exact prompts used to configure each
Orchestrate agent.

## Data

All data is synthetic — a supplier database, parts catalog, and a
disruption event feed — satisfying the hackathon's no-client-data /
no-PII rule cleanly. `data/events.json` stands in for a live
logistics/news/weather feed; this is a deliberate choice so the demo is
deterministic and doesn't depend on third-party API uptime during judging.

## Run it

```bash
pip install -r requirements.txt --break-system-packages
uvicorn main:app --reload --port 8000
```

**Before importing into watsonx Orchestrate**, set `SENTINEL_PUBLIC_URL` to
whatever public URL is actually serving this API (your Codespaces forwarded
port, once set to Public visibility), then restart uvicorn:

```bash
export SENTINEL_PUBLIC_URL="https://<your-codespace-name>-8000.app.github.dev"
uvicorn main:app --host 0.0.0.0 --port 8000
```

This bakes a `servers` entry into `/openapi.json` so Orchestrate's importer
knows the correct base URL to call, rather than guessing from wherever it
fetched the spec. The served spec is also downgraded to OpenAPI 3.0.3 (from
FastAPI's default 3.1) since Orchestrate's tool importer expects 3.0.x —
without `SENTINEL_PUBLIC_URL` set, the API still runs fine locally, it just
omits the `servers` entry.

- API docs: http://localhost:8000/docs
- OpenAPI spec (for Orchestrate import): http://localhost:8000/openapi.json
- Live dashboard (for demo/judging, not called by any agent): http://localhost:8000/dashboard —
  shows drafted plans and impact metrics in real time as the Orchestrator agents run

## Import into watsonx Orchestrate

1. In Orchestrate, go to **Toolset > Add tool > Import from OpenAPI**.
2. Point it at your running server's `/openapi.json` (or upload the
   `openapi.json` file in this repo if the server isn't reachable from
   Orchestrate's network — in that case run the backend on a public
   TechZone/Cloud instance instead of localhost).
3. Create the 5 agents (4 workers + 1 orchestrator) per
   `agent_instructions.md`, attaching only the tools listed for each agent.
4. Add the 4 worker agents as **collaborator agents** on the Orchestrator.
5. Deploy the Orchestrator to the Home page channel for the live demo.

## Demo script (fits the 90-second window)

1. Open the Orchestrator chat: *"Check for supply chain disruptions."*
2. Watch it delegate to Monitor -> surfaces `EVT-2001` (Meridian Alloys,
   port congestion).
3. It delegates to Risk Analyst -> explains the 74/100 high-risk score in
   plain language, citing the contributing factors.
4. It delegates to Sourcing -> ranks Andesmetal S.A. and Baltic Precision
   Works as alternates for `PRT-1001`, with numbers.
5. It delegates to Comms -> drafts a procurement memo + stakeholder email,
   creates a `draft_pending_approval` recovery plan, and explicitly states
   nothing has been sent.
6. Orchestrator asks for approval. User says *"Approve it."*
7. Plan status flips to `approved` — show this is the only path anything
   leaves draft state.
8. **(Optional, if you have time in the 90s)** Ask the Sourcing Agent to
   re-rank alternates for the same part. Andesmetal's `match_score` is now
   visibly higher than before approval — narrate that Sentinel just learned
   from that one human decision, live, on screen. This is the single
   highest-impact 10 seconds you can add to the demo: it's the difference
   between "a well-built pipeline" and "a system that gets smarter every
   time you use it."

That's the whole loop: detection -> explanation -> alternatives -> drafted
action -> human gate -> (optionally) visible learning. Narrate over it that
this is IBM Bob-scaffolded tools + watsonx Orchestrate multi-agent
orchestration, and that the approval gate is a deliberate design choice,
not a missing feature.

## What's a POC simplification (say this out loud in the tech statement)

- Risk scoring, sourcing match-score, and the supplier trust adjustment are
  transparent weighted formulas/point nudges, not ML models — appropriate
  for a 24-hour POC and easier to explain/audit than a black-box model
  would be. The trust loop is real and functioning, but it's a simple
  bounded adjustment, not a learned model — say this plainly if asked "is
  this actually ML?" The honest answer is no, and that's the point: it's
  explainable in one sentence.
- The event feed is synthetic/static rather than a live API integration —
  production would connect to real logistics/news/weather sources.
- Recovery plans are stored in-memory, not a persistent database.

Naming these upfront is a feasibility/completeness strength, not a
weakness — it shows the team understands the gap between POC and
production rather than overselling the demo.

## Scale readiness

`GET /events` and `GET /recovery-plans` are paginated (`limit`/`offset`)
rather than dumping the full in-memory list — a deliberate choice so the
same tool contract holds whether the feed has 3 synthetic events or
30,000 real ones; no Orchestrate agent instruction needs to change.

The five-agent pattern itself (Monitor -> Risk/Analyst -> Sourcing/Options
-> Comms -> Orchestrator-with-human-gate) is not manufacturing-specific.
Swapping the tool layer's data source and scoring inputs — while keeping
the agent instructions and the approval-gate rule identical — maps this
onto other hackathon tracks: BFSI counterparty risk, Telecom network
equipment disruption, Defence sole-source component risk. Only the tools
change; the orchestration shape and the human-in-the-loop guarantee don't.

## New in this revision: audit trail + impact metrics

Two additions that back up the claims in the problem/solution statement with
real, checkable data rather than assertions:

- `GET /recovery-plans/{plan_id}/audit-trail` — the full 5-step reasoning
  chain (Monitor -> Risk Analyst -> Sourcing -> Comms -> Orchestrator/human)
  for a given plan. Use this if a judge asks "how do I know the reasoning is
  real." The Orchestrator agent is instructed to call this on request.
- `GET /impact-metrics` — events monitored, how many were flagged
  high/critical, plans created/approved/rejected, and average human decision
  latency measured from real runs in the current session. This is the
  concrete evidence behind the "days to minutes" claim — it's honest about
  what it does and doesn't measure (see the `note` field in the response).

The `POST /recovery-plans` schema now requires `risk_score`,
`risk_severity_label`, and `chosen_supplier_match_score` (carried through
from the Risk Analyst and Sourcing agents) plus a `reasoning_summary` from
the Comms Agent — see the updated Comms Agent instructions in
`agent_instructions.md`.

## Latest revision: hardening pass + live dashboard

A judge (or a misconfigured agent) posting a fabricated `event_id` or
`supplier_id` to `POST /recovery-plans` used to succeed silently, which
would have undermined the audit-trail's whole point. Fixed:

- `POST /recovery-plans` now 404s if `event_id`, `part_id`, or
  `chosen_supplier_id` don't exist, 400s if the "alternate" supplier is the
  same as the disrupted one, and rejects blank/placeholder/negative-value
  fields (`revised_timeline_days` must be positive; memo/email/reasoning
  text must be real content, not empty).
- `PATCH /approve` and `/reject` now 409 if the plan was already decided —
  previously a plan could be approved and then rejected (or vice versa),
  which quietly broke the "one path out of draft" claim.
- Added `GET /dashboard`: a live HTML view (dark, minimal, auto-refreshing)
  of drafted recovery plans and impact metrics, for screenshots and judge
  demos beyond the raw Swagger UI. Purely a viewer — no agent calls it.
- Added `AGENTS.md`, the actual project context given to IBM Bob (this file
  was referenced by this README before but missing from the repo).
- Added `tech_statement.md`, the written technology-use deliverable.
