### Technology Statement — how Sentinel uses IBM Bob and watsonx Orchestrate

**IBM Bob** built the entire tool layer Sentinel's agents run on. We used
Bob's Plan mode first — describing the 5-agent pipeline (Monitor -> Risk
Analyst -> Sourcing -> Comms -> Orchestrator) and the exact endpoint each
agent would need — so the API surface was fixed *before* any code was
written, rather than growing ad hoc. We then used `/init` to give Bob
persistent project context (ground rules: FastAPI + Pydantic v2, no
database, synthetic data only, and one non-negotiable constraint — no code
path may move a recovery plan out of `draft_pending_approval` except an
explicit, human-triggered approve/reject call). That context lives in
`AGENTS.md` and Bob referenced it throughout the build, which kept every
later addition consistent with the original safety constraint instead of
quietly eroding it. For the risk-scoring function specifically — the piece
of business logic a judge is most likely to scrutinize — we used Bob's
literate-coding mode: the weighted formula (disruption severity, part
criticality, event-type weight, supplier reliability) was written out in
plain language first, then translated line-by-line into code, so the
explanation in `agent_instructions.md` and the actual implementation can
never drift apart. Bob was also used for a hardening pass after the first
working version: adding existence validation so a plan can't reference a
fabricated event/part/supplier ID, a 409 guard against re-deciding an
already-approved or already-rejected plan, and blank/length checks on the
Comms Agent's drafted text — the kind of edge cases a fast POC build
naturally skips on the first pass, and that a judge probing the live API
would find in under a minute if we hadn't.

**watsonx Orchestrate** is the multi-agent runtime the whole system runs
in. Sentinel is not one agent with a long prompt — it's five: four narrow
worker agents (Monitor, Risk Analyst, Sourcing, Comms), each with only the
tools it needs attached, plus an Orchestrator that adds the four workers as
collaborator agents and holds the two tools that actually change state
(`approve`, `reject`). That separation is deliberate, not decorative: it
means each agent's job is legible on its own (a judge can open the Risk
Analyst agent and see it can *only* score and explain, never fabricate a
plan or contact anyone), and it means the one dangerous action in the whole
system — finalizing a recovery plan — is isolated to a single agent
instruction that requires an explicit human word ("approve") in the
conversation before it fires. Orchestrate's collaborator-agent model is
what makes that isolation possible: routing logic, tool access, and the
approval gate all live in one place (the Orchestrator's instructions) while
the reasoning work is distributed across four specialists, each auditable
independently via `GET /recovery-plans/{id}/audit-trail`. That separation
also made a human-feedback loop possible with almost no added complexity:
because approve/reject already live on the Orchestrator alone, a bounded
trust adjustment applied at that single decision point automatically flows
into every future Sourcing Agent ranking — no agent had to be told to
"remember" anything, because the collaborator architecture meant there was
exactly one place that needed to change.

**Beyond manufacturing.** Sentinel's pattern — a Monitor Agent watching
structured signals, a Risk/Analyst Agent scoring and explaining, a Sourcing
or Options Agent ranking alternatives, a Comms Agent drafting, one
Orchestrator holding the only state-changing tools behind a human gate —
is not manufacturing-specific; it's a generic "detect risk, explain it,
find the alternative, draft the response, keep a human at the wheel"
shape. The same five-agent architecture, with new tool endpoints swapped in
under identical Orchestrator instructions, maps directly onto other tracks
in this hackathon: a BFSI counterparty-risk monitor (Monitor watches
credit-signal feeds, Sourcing becomes a reallocation-of-exposure agent); a
Telecom network-equipment-disruption monitor (identical shape, different
parts catalog); or a Defence sole-source component risk system, where the
human-approval gate matters even more than it does here. Nothing about the
orchestration pattern is domain-specific — only the tool layer changes,
which is exactly the separation of concerns watsonx Orchestrate's
collaborator-agent model is built for.
