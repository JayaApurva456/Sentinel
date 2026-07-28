# Project context — given to IBM Bob

This is the persistent context Bob was configured with via `/init` before
scaffolding began, plus the workflow used across the build.

## What this project is
Sentinel: a FastAPI backend that acts as the tool layer for four watsonx
Orchestrate agents (Monitor, Risk Analyst, Sourcing, Comms) plus one
Orchestrator agent, implementing a supply-chain disruption -> recovery-plan
pipeline that always stops at a human approval gate before anything is
considered final.

## Ground rules given to Bob
- FastAPI + Pydantic v2 only. No database — in-memory store is intentional
  for a 24-hour POC; do not suggest adding persistence.
- Every endpoint must be independently callable as an Orchestrate tool, so:
  typed request/response models, explicit HTTPException on all not-found
  paths, no endpoint that depends on hidden server-side session state.
- The approval gate is the non-negotiable design constraint: no endpoint may
  ever transition a plan out of `draft_pending_approval` except the explicit
  `/approve` and `/reject` endpoints, and those must require a human-issued
  call (never invoked automatically by another endpoint).
- Synthetic data only — no client data, no PII, per the hackathon rules.
  All of `data/*.json` was written by hand for this repo.

## Workflow
1. **Plan mode**: described the 5-agent architecture and the exact endpoint
   list each agent would need before any code was written, so the tool
   surface was fixed before implementation started.
2. **Code mode**: scaffolded `main.py` section by section, in the same order
   as the agent pipeline (Monitor tools -> Risk Analyst tools -> Sourcing
   tools -> Comms/approval tools -> reference data), matching the file's
   section comments.
3. **Literate coding** for the risk-scoring function specifically: the
   weighted formula (severity, part criticality, event-type weight, supplier
   reliability) was written out in plain language first, then translated
   line-by-line into `risk_assessment()`, so the code and the explanation in
   `agent_instructions.md` never drift apart.
4. Iterative hardening pass after the first working version: added existence
   validation on `POST /recovery-plans` (an event/part/supplier ID that
   doesn't exist should never silently produce a plan), a `409` guard so an
   already-decided plan can't be re-approved or re-rejected, and length/blank
   checks on the Comms Agent's drafted text fields.
