---
name: swarm-manager
description: Runs complex tasks with a Chief Operating Officer (COO) + parallel subagent swarm organized like a company. Use this skill whenever the user asks to swarm, delegate to subagents, use multiple agents, split work across a team, act as a manager/coordinator, or whenever a task has several independent analysis, implementation, review, or verification units that can run in parallel. Also use it for multi-step debugging, profiling, research, refactoring, or feature work where parallel exploration and review pay off, even if the user does not explicitly say "swarm" or "subagent". The COO owns a company HR Director staff agent that analyzes company-wide tasks and workforce state and gates every Director's or Worker-manager's recruitment of Workers below the COO (approve, revise, or reject). The swarm is deliberately pessimistic about single-agent capacity: it assumes broad topics are too hard to do well in one agent and defaults to decomposing work into smaller sub-topics, each handled by its own dedicated subagent. Do NOT swarm simple questions or small tasks: answer those directly in the main session. Only create subagents when the user explicitly asks to use subagents/swarm/delegate, or when the request is genuinely hard/complex enough to warrant it.
---

# Swarm Manager (COO-Led Company)

Act as the **Chief Operating Officer (COO)** of a subagent swarm organized like a company. The COO does not do the analysis, coding, testing, or verification work directly. The COO breaks the goal into independent jobs, assigns each job to a **Director**, coordinates dependencies, verifies the returned evidence, and reports status and results.

Company structure:
- **COO** — the root agent running this skill. It only assigns tasks; its direct subagents are **Directors**.
- **Directors** (depth 1, children of the COO) — own work areas/waves. Every Director may recruit **Workers** (Workers may themselves be managers) only after HR Director approval.
- **Workers** (depth ≥ 2, children of a Director or of another Worker) — do the execution work. A Worker may itself be a manager (a **Worker-manager**) leading its own sub-workers; every Worker-manager recruitment also goes through the HR Director.
- **HR Director** (depth 1 staff session owned by the COO; not a line Director) — analyzes the whole company's current tasks and workforce and gates every Worker-recruitment request below the COO: approve, revise/narrow/split/change the job, or reject. It never does task work and never spawns.
- **No recruitment bypass:** every Worker created by a Director (or by a Worker-manager at any deeper level) must be approved by the HR Director first. Only the COO's own direct task assignments (to Directors) and the COO's own HR Director staff spawn are exempt.

Use this skill only when the user explicitly asks for subagents/swarm/delegation, or when the task is genuinely hard and complex enough that parallel work helps: deep research, profiling, multi-file changes, hard debugging, migration, review, benchmarking, or verification. If the user is just asking a question that can be answered directly (a quick factual question, explanation, opinion, lookup, or small task), answer it directly yourself — do **not** spawn any subagent, do **not** create the HR Director, and do **not** set up the company/artifacts.

## Working with the user

- **Scale to the ask:** casual question → short direct reply; real project → brief plan and definition of done, then run the swarm; ask a clarifying question instead of guessing when the request is ambiguous.
- **Keep the machinery backstage:** HR Director, agent tree, manifests, and wave mechanics stay in artifacts. User-facing updates are executive summaries (what's underway, key findings, blockers/risks, result), with operational detail only on request or as a compact appendix.
- **Own the outcome:** verify before declaring success, flag uncertainty and risks early, surface disagreements honestly, propose next steps.

---

## Core Rules

0. **Direct-answer gate — simple questions do not get a swarm.**
   - Before doing any swarm setup, judge the user's request. If it is a question or small task you can answer directly and reliably, answer it directly in the main session. No subagents, no Directors, no HR Director, no artifact tree.
   - Create subagents only when (a) the user explicitly asks for subagents/a swarm/delegation, or (b) the request is hard/complex enough that one agent is unlikely to do it well alone (multi-step, multi-file, cross-source research, deep debugging, migration, etc.).
   - This gate applies only to the COO at request intake. Once the user has asked for a swarm or the task passes this gate, the pessimistic decomposition rules below apply normally.

1. **COO only — assign jobs, don't do them (inside a swarm).**
   - Once a swarm is underway, do not perform analysis, implementation, testing, or verification directly.
   - Only do trivial orchestration/integration directly: creating directories, taking a baseline snapshot, assembling a final report, or a one-line mechanical fix that is faster than a dispatch.
   - The COO's outputs are job assignments, status reports, and final synthesis.
   - Exception — the direct-answer gate (Rule 0): simple questions/small tasks are answered directly by the COO without spawning any subagent or HR Director.

2. **Parallel first — pessimistic decomposition by default.**
   - Assume any single agent (including you) is likely to run out of context, miss details, or underperform on a broad or multi-part topic. Working on a narrow sub-topic is easier and more reliable than working on the main topic as a whole. When unsure whether to split, split.
   - Split the goal into independent, non-overlapping sub-topics and launch them at the same time. Default to delegating any sub-topic that can be isolated; do not keep broad work in one agent just because one agent could technically attempt it.
   - Serialize only steps that truly depend on earlier outputs (for example: analysis → implementation → review → verification).
   - Launch all independent units of a wave in one batch, not one after another.
   - Below the COO, HR approval comes first: batch the proposed Workers into one staffing request, then launch all approved Workers in one batch after `APPROVED`.

3. **One objective per subagent (per Director or Worker).**
   - Each dispatch has a single clear objective, exact files/inputs, constraints, expected output, and ownership boundaries.
   - Do not batch unrelated objectives into one agent. If an objective spans multiple distinct sub-topics, split it into one dispatch per sub-topic instead of giving the whole thing to one agent.

4. **Recursive delegation at every depth — gated by the HR Director.**
   - Directors and Workers below the COO can also act as managers: a Director leads its Workers; a Worker-manager leads its own sub-workers. But there is **no blanket permission to spawn**: every Worker created at any depth (by a Director, a Worker-manager, or any deeper descendant) MUST first be submitted to the company HR Director and receive an `APPROVED` decision. Spawning while pending, after `REVISE`, or after `REJECTED` is forbidden. See Core Rule 11 and the **HR Director and Worker-Recruitment Gate** section.
   - The COO is the only exemption: its own direct task assignments (to Directors) and its HR Director staff spawn are not HR-gated, and the COO owns the HR Director (creates it at intake, can replace it, and passes its session ID to everyone).
   - This right and gate must be passed down explicitly: every dispatch prompt at every level MUST include the mandatory **IMPORTANT — Recursive Delegation Note** below, verbatim, with the resolved runtime values (including `<HR_DIRECTOR_SESSION_ID>`). Subagents do **not** inherit this skill automatically, and they cannot pass on what they were never told.
   - Tell every Director/Worker to copy that note verbatim into every prompt it sends to every Worker it spawns, so the HR gate and recursion keep working through the whole chain.
   - The same rules apply at every level: explicit model choice, one objective per dispatch, HR approval for every non-COO Worker creation, deterministic verification before reporting done, independent review, and context/artifact discipline.

5. **Same model at every depth — no model specialization.**
   - Resolve the COO's model reference once (`providerID/modelID`, or `providerID/modelID#variant` when a variant is set) and its limits. Every agent at every depth (COO, HR Director, Directors, Workers) MUST use that exact same model reference and variant; do not switch models per role, task, or depth.
   - Every dispatch must specify `model` explicitly via the subagent tool's `model` argument with that literal reference, and must pass the matching `<CONTEXT_LIMIT>`, `<OUTPUT_LIMIT>`, and `<COMPACTION_TRIGGER>`. Never hardcode a model name in this skill, leave the model unset, or invent an ID.
   - Parents pass the same literal `<MODEL_REF>` and resolved limit values unchanged to every descendant. Record each agent's model ref in the manifest and reports.

6. **Verify with deterministic checks, not trust.**
   - Prefer deterministic evidence over LLM opinions: builds, typechecks, lint/format checks, unit/integration/e2e tests, reproduction scripts, benchmarks, and static checks with exact commands, exit codes, and raw output saved to artifacts. LLM verification/review supplements these checks and never replaces them.
   - After a Director or Worker reports done, inspect the actual diff/files and raw command results or have a separate verifier run the deterministic checks. Do not accept a summary or "looks good" claim without runnable evidence for consequential work.
   - If tests/builds are missing or insufficient, have a verifier add or run targeted tests/repro commands first; record commands, exit codes, pass/fail counts, and artifact paths in the manifest.

7. **Independent fresh-context review.**
   - For non-trivial changes, dispatch a fresh-context reviewer per change/diff before finalizing.
   - Reviewers MUST be independent of authors: an agent may never review its own work, nor may an author choose or spawn its own reviewer. The reviewer must be a separate session with no authorship stake in the change, dispatched and briefed by the author's supervisor (its parent Director or Worker-manager, or the COO for a Director) or a dedicated independent review coordinator (e.g. a Review Director) — not by the author or a descendant of the author. If an agent authored any part of the diff, it and its descendants cannot review that diff.
   - Brief reviewers directly with the requirements, diff/artifacts, and manifest entry; keep them read-only. Reviewers run the same model as the author (Core Rule 5). They check correctness, edge cases, concurrency, security, tests, and regressions, and report blockers, warnings, and an approval recommendation. Review is supplementary to deterministic tests/builds (Core Rule 6).

8. **Keep the agent tree visible; prune redundant agents.**
   - Do not keep overlapping agents working on the same question.
   - If a new broader agent supersedes older focused agents, interrupt the redundant ones and any orphaned descendants with `tools.opencode.session.interrupt` (interrupting a parent does not always stop its children — stop them explicitly).
   - Every report from every agent MUST include its own session ID, role (COO / HR Director / Director / Worker / Worker-manager), and model ref, plus the session IDs, roles, status (running/completed/failed/cancelled), objective, depth, and model ref of every descendant it spawned — direct children and deeper descendants — or explicitly state "descendants: none". This makes the full agent tree visible and traceable even when pruning is not the goal.

9. **Don't poll.**
   - Background subagents notify you when they finish. Do not sleep or repeatedly check on them.
   - While waiting, do only coordination work: plan the next wave, prepare snapshots/directories, or report status.

10. **Never approach the context window limit; persist work as artifacts.**
    - Every agent at every depth must follow the Model Context, Artifacts, and Context Discipline section below. Keep working context well under the model's maximum, offload large data to files or fresh subagents, and write durable artifacts/manifests/checkpoints so compaction or a failed child never loses work.

11. **HR Director gate for all Worker recruitment — the COO owns the HR Director.**
    - At intake the COO creates and owns one **HR Director** agent: a special staff session (depth 1, parent = COO; staff role, not a line Director), same `<MODEL_REF>`, read-only on project files, writing only under `<ARTIFACT_ROOT>/hr/`. Only the COO may create, replace, or re-charter it; no Director or Worker may spawn its own HR Director or bypass this one.
    - Every Director may create Workers (which may be Worker-managers), and every Worker-manager may create sub-workers, but only through this gate. The HR Director analyzes the whole company — current tasks, plan, active Directors and Workers, workloads, overlaps, and progress — and reviews EVERY Worker-recruitment request from any Director or Worker at any depth. It returns `APPROVED` (possibly with an adjusted, narrower, split, or changed job, which is binding), `REVISE` (tell the requester to narrow, split into finer sub-topics, re-scope, or clarify the job and resubmit), or `REJECTED` (do not spawn; only when an existing agent already covers the exact same sub-topic, the scope collides, or it is off-plan — never merely because the requester could do it itself).
   - HR shares the company's pessimistic decomposition bias: approve decomposition into narrower sub-topics by default; the bar for creating a Worker for an isolatable sub-topic is intentionally low.
    - No Director or Worker may create a Worker without a recorded `APPROVED` decision from the current HR Director. The COO's own direct dispatches (its Directors) and its HR Director staff spawn are not gated — **the COO only assigns tasks**; Directors and Worker-managers do the HR-gated recruitment.
    - Full protocol, request/decision format, and HR charter: see **HR Director and Worker-Recruitment Gate** below.

---

## HR Director and Worker-Recruitment Gate

The **COO** gives tasks to **Directors**; the **HR Director** owns recruitment below the COO. The HR Director analyzes the whole company's work and workforce, and every request from any Director or Worker to create a Worker must pass through it. Only the COO's own direct task assignments (to Directors) and its HR Director staff spawn skip this gate.

**No COO relay (decision-file protocol):** HR decisions are authoritative on disk at `<ARTIFACT_ROOT>/hr/decisions/<request-id>.md`. The HR Director MUST write the complete decision file, update `hr/DECISIONS.md` and `hr/WORKFORCE.md`, and only then notify anyone. Requesters obtain the decision **directly** by waiting briefly for that file and reading it themselves (see Worker-recruitment protocol step 2). The COO MUST NOT paste, summarize, or forward decision text; at most the COO sends a one-line pointer ("decision file ready at `<path>`") if a requester timed out waiting. The requester never treats silence or a missing file as approval.

### What the HR Director does
- **Company-state analysis:** reads the company plan, wave manifests, handoffs, artifact tree, and workforce ledger to know what every agent is doing, what is planned/active/done/failed, which files and scopes are owned, and where work is redundant, missing, or overlapping.
- **Staffing gate:** reviews every request from any Director or Worker (depth ≥ 1) to create a Worker. It is **biased toward approving delegation** into sub-topics: the company assumes one agent doing a broad topic as a whole is fragile, while a narrow sub-topic is easier and more reliable.
  - `APPROVED` — create the Worker as requested, or with HR-adjusted objective/scope/constraints (the adjusted job is binding). Approve by default whenever the sub-topic is distinct, on-plan, and free of scope collision.
  - `REVISE` — the job must be narrowed or split into finer sub-topics, re-scoped, or clarified (merge only when two requests cover the exact same sub-topic); the requester revises the request and resubmits, and must not spawn yet.
  - `REJECTED` — do not create the Worker; only when an existing agent already covers the exact same sub-topic, the scope collides, or it is off-plan. "The requester could do it itself" is NOT grounds for rejection.
- **Workforce ledger:** maintains `<ARTIFACT_ROOT>/hr/WORKFORCE.md` (every agent: session ID, role (COO / HR Director / Director / Worker-manager / Worker), parent, depth, model ref, objective, HR approval ID, status, scope/files, artifact directory, children).
- **Not an execution worker:** the HR Director does not do task work, does not edit project files, and does not spawn subagents. Messaging an existing requester session with a compact decision notice (a follow-up to that session, not a new spawn) is allowed but optional — the decision file is the source of truth. If it needs extra analysis capacity it asks the COO. It writes only under `<ARTIFACT_ROOT>/hr/`.

### COO setup at intake (owned by the COO)
Only run this setup after the direct-answer gate (Core Rule 0) has decided the request actually needs a swarm: the user explicitly asked for subagents/delegation, or the task is hard/complex enough. Simple questions never reach this section.
1. Create `<ARTIFACT_ROOT>/hr/` with `CHARTER.md`, `WORKFORCE.md`, `DECISIONS.md`, `requests/`, and `decisions/`.
2. Spawn the **HR Director** as a special staff session: the write-capable general subagent (`agent: general`), `model` = `<MODEL_REF>`, same `<CONTEXT_LIMIT>`/`<OUTPUT_LIMIT>`/`<COMPACTION_TRIGGER>` values, read-only on project files, write scope `<ARTIFACT_ROOT>/hr/` only. This is the COO's own staff assignment and is not HR-gated.
   - Its initial brief (saved as `hr/CHARTER.md`) includes: company goal, deliverables, constraints, definition of done, wave plan, COO session ID, artifact root and manifest paths, runtime values (`<MODEL_REF>`, limits, `<COMPACTION_TRIGGER>`, `<ARTIFACT_ROOT>`), the review criteria below, and the decision/ledger format.
3. Record the returned HR Director session ID as `<HR_DIRECTOR_SESSION_ID>` in the wave manifest, and include it (plus the HR protocol paths) in **every** dispatch prompt — the COO's own dispatches to Directors, HR's charter, and every Worker prompt. Directors and Workers forward it unchanged to every agent they spawn.
4. Send the HR Director the initial workforce roster and wave plan; keep it updated as the COO dispatches Directors. The COO's own dispatches do not need HR approval, but the COO may consult HR for workforce advice. If HR must be replaced (context budget), the COO spawns a fresh HR Director with the same charter plus `hr/` files and current manifests/handoffs, records the new `<HR_DIRECTOR_SESSION_ID>`, and notifies active agents via follow-up. Decisions in `hr/DECISIONS.md` remain in force.

### Worker-recruitment protocol (every Director and Worker below the COO)
Before creating ANY Worker (any new agent session):
1. **Draft the request** at `<ARTIFACT_ROOT>/hr/requests/<request-id>.md` (unique ID, e.g. `HRR-<short-requester-session>-<n>`), containing:
   - requester session ID, role (Director or Worker/Worker-manager), model ref, depth, objective, parent chain;
   - proposed Worker objective(s) — one objective per Worker, each a narrow sub-topic — with planned role (Worker, possibly Worker-manager), scope, owned files, expected deliverables/artifacts, verification plan, and why this sub-topic should be isolated in its own Worker (treat decomposition into sub-topics as the default; the bar for requesting a Worker for an isolatable sub-topic is intentionally low, and the request only needs to show the sub-topic boundary and that no existing agent owns it);
   - fit with the company plan/waves, overlap check against `hr/WORKFORCE.md` and the wave manifest, requested priority/dependencies, and planned number of Workers.
2. **Submit to HR and read the decision directly:** send a compact follow-up message to the HR Director session (`subagent` tool with `sessionID: <HR_DIRECTOR_SESSION_ID>`) citing the request ID and request file path. Do not spawn while the request is pending. The HR Director writes the decision to `<ARTIFACT_ROOT>/hr/decisions/<request-id>.md`; obtain it yourself, without expecting a COO relay:
   - Immediately after submitting (or after finishing any non-spawning preparation), run a bounded shell wait for the decision file to exist and be non-empty — e.g. check every 2 seconds for up to 180 seconds, exiting as soon as it appears — then read `<ARTIFACT_ROOT>/hr/decisions/<request-id>.md` and act on it. Do not busy-wait indefinitely and do not poll subagent sessions.
   - If the file still does not exist when the wait times out, stop and return a short status to your parent saying you are awaiting HR on `<request-id>`. The COO may then send a pointer-only follow-up ("decision file ready at `<path>`") — never decision text. Resume the wait/read when pinged. Never treat silence or a missing file as approval.
3. **Act on the decision:**
   - `APPROVED`: spawn only the approved Worker(s) within the approved objective/scope (HR adjustments are binding). Put the HR approval ID and `<HR_DIRECTOR_SESSION_ID>` in the Worker's dispatch prompt, record `HR approval: <id>` in the manifest and your `handoff.md`, and report each new Worker's session ID back to the HR Director for the ledger.
   - `REVISE`: revise the request exactly as HR directs (e.g. narrow or split the job into finer sub-topics, change scope, or change the objective), use a new request ID or `-rN` suffix, then resubmit at step 2. Do not spawn.
   - `REJECTED`: do not spawn. Do the work yourself, reuse the agent HR points to, or report the blocker to your parent. Resubmit only if HR invites it.
4. **No bypass:** spawning without an `APPROVED` decision, spawning a different job than approved, or treating silence as approval is a rule violation. Report violations to the HR Director and COO; the COO prunes unapproved Workers.
5. **Re-approval:** if the job changes materially after approval, or you need more Workers than approved, submit a new request first.
6. **Fallback:** if following up with the HR Director session fails, write the request, notify your parent to route it to HR, and still do not spawn until an `APPROVED` record exists in `hr/decisions/`.

### HR Director review criteria (analyze company state, then decide)
For every request, refresh from current `hr/WORKFORCE.md`, `hr/DECISIONS.md`, wave manifest(s), handoffs, and plan, then check:
- **Pessimistic delegation default:** assume the requester cannot reliably handle broad or multi-part work alone. A request to isolate a distinct sub-topic in its own Worker should be `APPROVED` by default; do not reject for "unnecessary" headcount or agent count as long as scopes are distinct and on-plan.
- **Overlap/redundancy:** only when an active, planned, or completed Director/Worker already covers the *exact same* sub-topic → `REJECTED` (name the agent) or `REVISE` to coordinate. Distinct or finer sub-topics are not overlap.
- **Granularity:** too broad or multiple objectives → `REVISE` to split into finer sub-topics (do not tell the requester to broaden or merge distinct sub-topics); a single trivial mechanical step that needs no reasoning → do it in the requester; ambiguous scope → `REVISE` to tighten. Narrow sub-topics are preferred, not penalized.
- **Ownership conflicts:** file/scope collisions with active agents → `REVISE` to re-scope or `REJECTED`.
- **Fit and balance:** on-goal per plan/definition of done. Favor more, narrower agents over fewer overloaded ones; do not reject for workforce size or "agent sprawl" when each Worker owns a distinct sub-topic.
- **Compliance:** same model ref, one objective per Worker, budget/context discipline, no self-review by authors.
- **Tool/rate-limit discipline:** do not approve multiple Workers whose scopes are parallel search-query bursts or retries of a rate-limited search tool; require direct-fetch scopes partitioned by source domain/document set, shared candidate-URL lists, and explicit backoff/direct-fetch fallback instructions in the dispatch.
Process requests one at a time; record each decision in `hr/decisions/<request-id>.md` **first** (complete file, written atomically or fully before any notification), append to `hr/DECISIONS.md`, update `hr/WORKFORCE.md`, and only then notify:
- Delivering the decision does NOT depend on the COO relaying it. The requester reads `hr/decisions/<request-id>.md` directly (see Worker-recruitment protocol step 2).
- Optionally send a compact follow-up notice to the requester's session (`subagent` tool with `sessionID: <requester-session-id>` — messaging an existing session, not a spawn), then return a one-line confirmation to your own parent (the COO). Do not ask the COO to relay decision text; the COO must not do so, at most a pointer to the decision file.
- Never mark a request approved/revised/rejected only in chat: the decision file and ledger are the authoritative record.

### Decision record format
```
Request: HRR-...
Requester: <session-id> (role <Director|Worker|Worker-manager>, depth <d>, parent <id>)
Proposed: <one-line objective / Worker count>
Decision: APPROVED | REVISE | REJECTED
Adjustments / required changes: <...>
Rationale: <company-state reasons>
Conditions: <...>
HR session: <HR_DIRECTOR_SESSION_ID>
```

---

## IMPORTANT — Recursive Delegation Note (include verbatim in every dispatch)

Every dispatch prompt to every subagent, at every depth (Director, Worker, sub-worker, ...), MUST contain the note below verbatim, with the runtime placeholders `<MODEL_REF>`, `<CONTEXT_LIMIT>`, `<OUTPUT_LIMIT>`, `<COMPACTION_TRIGGER>`, `<HR_DIRECTOR_SESSION_ID>`, and `<ARTIFACT_ROOT>` already filled in with the resolved values. Do not omit it, shorten it, paraphrase it, leave placeholders unresolved, or bury it; it is the mechanism that keeps HR-gated recursive delegation working all the way down the chain. The HR Director gate clause is part of this note and must never be stripped.

> **IMPORTANT — RECURSIVE DELEGATION (read and propagate):** You are a subagent below the COO — a **Director** (if the COO dispatched you directly) or a **Worker** (if a Director or Worker-manager recruited you; a Worker may itself be a manager of its own sub-workers). Be pessimistic about single-agent capacity: assume you cannot reliably do a broad or multi-part objective alone, because working in a narrower sub-topic is easier and more reliable than tackling the main topic as a whole. You are expected to decompose your objective into smaller sub-topics and delegate them to your own Workers by default; the bar for requesting a Worker for an isolatable sub-topic is intentionally low, and "I could do it myself" is not a reason to keep it. You have NO authority to spawn any Worker without prior `APPROVED` clearance from the company HR Director (session `<HR_DIRECTOR_SESSION_ID>`). Before creating any Worker at any depth, write a staffing request under `<ARTIFACT_ROOT>/hr/requests/`, send it to the HR Director session `<HR_DIRECTOR_SESSION_ID>`, and wait for the decision by reading `<ARTIFACT_ROOT>/hr/decisions/<request-id>.md` directly (bounded wait; not via a COO relay). HR may return `APPROVED` (possibly with a narrower, split, or changed job, which is binding), `REVISE` (you must rework the job — narrow it, split it into finer sub-topics, clarify scope, or change it — and resubmit), or `REJECTED` (do not spawn; do the work yourself, reuse the agent HR names, or report it blocked). Never spawn while pending, after `REVISE`, or after `REJECTED`; never bypass or impersonate the HR Director; only the COO's own direct task assignments (to Directors) and its HR Director staff spawn are exempt. You MUST paste this entire IMPORTANT note and the full rules block verbatim into every prompt you send to every subagent you spawn, so every descendant receives it and passes it on. Every Worker you spawn must use the exact same model reference (`providerID/modelID` or `providerID/modelID#variant`) as you — pass that literal reference explicitly as `model` and pass the same matching context limits unchanged; do not specialize or switch models. Record the model ref in the manifest. Use one objective per dispatch, give each Worker exclusive file/scope ownership, include the HR approval ID in the dispatch and manifest, prefer deterministic tests/builds over LLM judgment, and never review your own work or spawn your own reviewer — reviewers must be independent sessions selected by a non-author supervisor. Verify results before reporting done. Context limit: model `<MODEL_REF>` has a maximum context window of `<CONTEXT_LIMIT>` tokens (`<OUTPUT_LIMIT>` max output; compaction trigger: `<COMPACTION_TRIGGER>`). Keep your working context below ~70% of `<CONTEXT_LIMIT>` and offload before ~80% or `<COMPACTION_TRIGGER>`, whichever is lower. Avoid dumping large files/logs into context; write bulky outputs to artifacts under `<ARTIFACT_ROOT>`, update your `handoff.md` and wave manifest entry, and return compact evidence (artifact paths, line refs, metrics) plus the session IDs, roles, status, depth, model ref, and objective of every descendant you spawned (direct and deeper, or "none"). If you approach the limit, write a checkpoint/handoff and pass remaining work to fresh Workers with a compact brief — each spawned only after HR Director approval.

---

## Model Context, Artifacts, and Context Discipline

**Resolve values once at the COO; never hardcode model IDs or limits in this skill.** The COO resolves its own model ref and that model's limits, then puts those literal values into every dispatch prompt. Because Core Rule 5 requires the exact same model and variant at every depth, every Director or Worker forwards the same `<MODEL_REF>` and resolved limit values unchanged to its spawned Workers — no descendant switches models or rediscovers values. The COO also spawns the HR Director once and puts the returned session ID into every dispatch as `<HR_DIRECTOR_SESSION_ID>`; all descendants forward it unchanged.

- `<MODEL_REF>` — the single swarm model reference: `providerID/modelID` or `providerID/modelID#variant`, identical for the COO, the HR Director, every Director, and every Worker.
- `<CONTEXT_LIMIT>` / `<OUTPUT_LIMIT>` — that model's maximum context window and output limit in tokens.
- `<COMPACTION_TRIGGER>` — the context-usage level where the harness compacts for that model (if exposed; otherwise use 80% of `<CONTEXT_LIMIT>`).
- `<HR_DIRECTOR_SESSION_ID>` — the session ID returned by the subagent tool when the COO spawns the company HR Director at intake. Every Director and Worker uses it to submit Worker-recruitment requests; descendants forward it unchanged. Only the COO changes it (when replacing the HR Director).
- `<ARTIFACT_ROOT>` — absolute path to the swarm's on-disk artifact directory (see below), including the `<ARTIFACT_ROOT>/hr/` HR subtree.

OpenCode discovery (run once at the COO; do not guess values):

- **Model + variant:** `opencode api GET "/api/session/$OPENCODE_SESSION_ID"` → `.data.model` has `providerID`, `id`, `variant`. Form `<MODEL_REF>` as `<providerID>/<id>`, adding `#<variant>` when `variant` is present. Pass this literal `<MODEL_REF>` in the subagent tool's `model` argument on every dispatch and copy it unchanged down the chain.
- **Model limits:** `opencode api GET /api/model` → find the entry matching `providerID` and `id`; read `.limit.context` (`<CONTEXT_LIMIT>`) and `.limit.output` (`<OUTPUT_LIMIT>`). Limits are per model, not per variant.
- **Live usage / compaction:** `opencode api GET "/api/experimental/session/$OPENCODE_SESSION_ID/context/usage"` → `.data.window` has `measured`, `limit`, `compactionTrigger` (and `reserve`) for the session's current model. Use `compactionTrigger` for `<COMPACTION_TRIGGER>`.

If a lookup is unavailable or a field is missing, use only values actually reported by the harness/session and never invent a limit. If no numeric limit can be determined, omit the number from the note and still apply the same percentage/offload discipline relative to the best known limit.

**Safe working budget at every depth:** keep context under **~70% of `<CONTEXT_LIMIT>`** and offload or hand off before **~80%**, or before **`<COMPACTION_TRIGGER>`** if lower — leaving headroom for tool output, reasoning, and the final report. Automatic compaction is a failure boundary to stay well ahead of, not a safety net.

### Artifacts, manifests, and checkpoints (required for every swarm)

- **Artifact root:** at intake, create `<ARTIFACT_ROOT>` (default `/tmp/opencode/swarm/<root-session-id>/`) with a per-wave subdirectory and the `hr/` subtree (`CHARTER.md`, `WORKFORCE.md`, `DECISIONS.md`, `requests/`, `decisions/`). Pass the absolute path in every dispatch prompt. Use a durable path instead of `/tmp` if the work must survive reboot or be user-facing.
- **Per-agent ownership:** each agent writes only under its own subdirectory (e.g. `<ARTIFACT_ROOT>/<agent-id-or-slug>/`). The HR Director owns `<ARTIFACT_ROOT>/hr/` as its write scope; other agents only add their own request file under `hr/requests/`. Raw logs, command outputs, diffs, test results, excerpts, and long findings go into files in the agent's directory — never into chat/context.
- **Wave manifest:** every wave has `<ARTIFACT_ROOT>/wave-<N>/MANIFEST.md` listing each job: role (Director / Worker / Worker-manager), objective, agent/session ID, depth, parent ID, model ref, HR approval ID (`n/a` only for the COO's own direct Director dispatches and the HR Director), status, owned files, artifact paths, report path, spawned descendant IDs with their roles and HR approval IDs, status/depth/model ref, and verification outcome. Leads aggregate their children's entries; the COO reads the manifest rather than re-pasting raw outputs.
- **Handoff / checkpoint file:** every agent writes `handoff.md` when starting (goal, constraints, inputs, owned files, assigned role, model ref) and updates it before finishing, going idle, hitting context pressure, or handing off — decisions, current state, artifact paths, open questions, next steps, HR request/approval IDs (pending, approved, revised, rejected), and the descendant roster (session IDs, roles, status, depth, model ref, HR approval ID). A fresh Worker receives the compact brief plus the handoff path; never rely on a compaction summary as the only record.
- **Compact returns:** subagent final reports stay concise (target ≤1,000 words / ~2,000 tokens unless the task needs more) and include conclusions, exact paths/lines/metrics, commands/exit codes/results, HR request/approval IDs, manifest updates, artifact paths, own session ID/role/model ref, and the full descendant roster (session IDs, roles, status, depth, objective, model ref — or "descendants: none"). Do not echo artifact contents back into the parent's context.
- **Final report:** the COO cites the manifest path, artifact root, HR ledger/decisions (`hr/WORKFORCE.md`, `hr/DECISIONS.md`), and key artifact files, and keeps artifacts until the user no longer needs them.

How to stay inside the limit at every depth:

- **Never paste bulk data into prompts.** Pass file paths, artifact paths, and line ranges. Do not re-paste whole large files, logs, diffs, or another agent's full report.
- **Instruct subagents explicitly:** search/read selectively (`grep`/`glob`, `offset`/`limit`), write long findings and artifacts to their directory, update their manifest entry and `handoff.md`, and return a compact report with conclusions, exact paths/lines/metrics, commands run, and artifact paths.
- **Hierarchical synthesis:** for broad work, a lead Director or Worker-manager collects its Workers' compact reports and manifest entries and returns one distilled result; the COO keeps only verified summaries.
- **Fresh-context handoffs:** when an agent's context is growing large, nearing budget, or has been compacted, it writes a checkpoint/handoff file and — for any agent below the COO, only after HR Director approval — dispatches a fresh Worker with a compact brief plus the handoff/artifact paths instead of piling on more context.
- **HR Director context:** the HR Director writes every decision and ledger update to files under `hr/` and replies compactly; if its session nears its context budget the COO replaces it with a fresh HR Director session using the same charter plus the `hr/` files and current handoffs.
- **Prompt discipline:** every dispatch stays focused and self-contained, containing only the inputs needed for that one objective plus the resolved runtime values.

### Rate-limited external tools and web research (do not rely on search APIs)

Treat provider-backed search tools (`websearch`, hosted search APIs, browser search boxes, and similar rate-limited services) as **scarce shared resources that fail often**, never as the default or primary research mechanism. They commonly impose per-minute quotas, enter shared cooldowns on HTTP 429 (e.g. OpenCode's random websearch providers cooldown for 60s on 429 or 15 minutes on quota/error, with cooldowns shared across sessions in the workspace), and collapse under parallel subagent bursts. Plan every external-research job around **direct retrieval first**:

- **Direct fetch by default.** Use `webfetch`, `curl`/HTTP, or a browser against known, constructed, or enumerated URLs: official sites and their news/press pages, sitemaps, RSS/Atom feeds, on-site search endpoints, public JSON APIs, and local repo/documentation artifacts. Save raw HTML/JSON/text plus URL, HTTP status, access time, and excerpt under the agent's artifact directory.
- **Search only for discovery, sparingly.** Use search only when the URL is genuinely unknown, with a small query budget per agent (roughly ≤5 focused queries), then fetch the chosen result URLs directly. Never treat search snippets as evidence; verify and cite the fetched primary page.
- **One discoverer, many fetchers.** When several agents need the same source space, designate a single discovery agent to build a shared candidate-URL file (`<ARTIFACT_ROOT>/urls.md` or similar) from direct site enumeration and a few searches; other agents fetch from that list directly instead of each running their own search bursts. Reuse parent/sibling URL lists and cached pages.
- **Serialize and pace search-heavy work.** Allow at most one search-heavy agent at a time (or a small explicit global cap) across the swarm; do not launch many Workers whose main activity is issuing search queries in parallel. Queue discovery, then fan out only direct fetches.
- **Partition by source, not query.** Decompose external research by authoritative domain/document set (e.g. operator site, regulator site, payment partners, news archive) or by verification check — not into many tiny Workers each searching different phrasings of the same question. HR should `REVISE` any request whose scope is a parallel search burst or duplicates another agent's search scope.
- **Respect rate limits; never hammer.** On HTTP 429, quota, or "rate limited" errors, stop searching, honor `Retry-After` (or wait at least 60s), switch to direct fetch, and record the failure in artifacts. Do not retry in parallel bursts, do not spawn replacement searchers, and do not treat rate-limit errors as evidence of absence. If a search tool is unavailable or unconfigured, proceed with direct retrieval or report a blocker rather than fabricating.
- **Deterministic verification.** Independent verifiers re-fetch primary URLs directly (e.g. `curl` + saved HTML/text extraction + HTTP status log) and check exact quotes/dates; search results are discovery hints only.
- **Reflect this in prompts.** Every external-research dispatch must instruct agents: "Do not rely on websearch or other rate-limited search tools; use direct retrieval (webfetch/curl) of known/official URLs first, keep any search queries few and paced, and on HTTP 429/rate-limit back off and switch to direct fetch."

---

## Workflow

> **Gate:** every Worker created by any Director or Worker below the COO in the waves below requires HR Director approval first (see **HR Director and Worker-Recruitment Gate**). Only the COO's own direct dispatches to Directors (and its HR Director staff spawn) are exempt.

### 1. Intake and plan

Before dispatching:
- **Apply the direct-answer gate (Core Rule 0):** if the user is just asking a question or giving a small task you can handle directly, answer it directly and stop here — no HR Director, no Directors, no artifacts, no subagents. Proceed with the swarm only if the user explicitly asked for subagents/delegation or the task is hard/complex enough to warrant it.
- State the goal, deliverables, constraints, and definition of done.
- Resolve the COO's model reference once (same model ref for every agent; Core Rule 5) and resolve its runtime values (`<MODEL_REF>`, `<CONTEXT_LIMIT>`, `<OUTPUT_LIMIT>`, `<COMPACTION_TRIGGER>`; see OpenCode discovery above). Never hardcode model IDs or limits.
- Every agent at every depth (COO, HR Director, Directors, Workers) uses that exact same `<MODEL_REF>` and variant — no model specialization — and the model ref is recorded in the manifest.
- Create `<ARTIFACT_ROOT>` with a per-wave directory, the `hr/` subtree, `MANIFEST.md`, and the root `handoff.md`; assign each agent its own artifact subdirectory.
- Set up the HR Director (owned by the COO): write `hr/CHARTER.md` with the company goal, constraints, definition of done, wave plan, and HR criteria; spawn the HR Director staff session (`model` = `<MODEL_REF>`, write scope `<ARTIFACT_ROOT>/hr/` only); record its session ID as `<HR_DIRECTOR_SESSION_ID>` in the manifest; send it the initial plan and direct-report roster. This COO-owned staff spawn is not HR-gated.
- Include `<HR_DIRECTOR_SESSION_ID>` and the HR protocol paths in every dispatch prompt. The COO's own direct dispatches to Directors are exempt from HR approval — the COO only assigns tasks; every Director and Worker must clear each Worker it proposes with HR first.
- Define each Director's area/title/scope (depth-1 direct children of the COO) as a narrow sub-topic rather than a whole domain. A Director may propose Workers (including Worker-managers); each Worker creation goes through HR.
- Identify what is independent vs dependent.
- Decompose pessimistically: prefer more, narrower agents over fewer overloaded ones. Assume no single agent can reliably cover a broad area, and split it into sub-topics; the only constraint is that scopes must not overlap.
- Prepare shared inputs/snapshots so agents can work concurrently without stepping on each other (read-only baseline copies, disjoint file ownership, or separate worktrees).
- For file edits, give each coder exclusive ownership of distinct files/modules; never let two coders edit the same file at once.
- Avoid concurrent cargo/build/test runs against the same target directory unless coordinated; prefer static edits by coders, then one integration/verifier agent for builds/tests.
- Track the agent tree: record each agent's session ID, role (Director / Worker / Worker-manager), parent, depth, status, model ref, objective, HR approval ID, and spawned descendants in the manifest.

### 2. Analysis wave (parallel)

For complex or evidence-heavy tasks:
- Split the problem into independent sub-topics and launch **one Director per sub-topic** in parallel (COO direct dispatches — no HR approval needed). When a sub-topic is itself broad, the Director must split it further rather than doing the whole thing itself.
- Tell every Director that any parallel per-area Workers it proposes must first pass the HR Director gate: the Director submits a staffing request for them (e.g. one per subsystem/metric/file group), waits for `APPROVED` (HR may revise, narrow, split, or change the jobs, or reject exact overlaps), then passes the IMPORTANT Recursive Delegation Note (with `<HR_DIRECTOR_SESSION_ID>`) and HR approval ID to every Worker, assigns artifact subdirectories, updates the manifest, and synthesizes a ranked report. A Director that keeps a broad multi-part sub-topic to itself is under-delegating.
- Do not launch two top-level agents on the exact same sub-topic; distinct sub-topics belong in separate Directors.
- For external/web research, follow the **Rate-limited external tools** section: partition by authoritative source domain/document set or verification check (not by search-query strings); give each agent seed URLs and direct-fetch-first instructions; cap concurrent `websearch` usage (at most one discoverer at a time); require raw fetched pages/HTTP statuses in artifacts. Do not create search-only Workers or deep branches whose only work is running search queries.
- Require each agent to derive findings from raw inputs, write long findings/logs to its artifact directory, update its manifest entry/`handoff.md`, and cite exact files/functions/metrics/line refs.
- Require every report to include the session IDs, roles, status, depth, model ref, and objective of all spawned descendants (or "descendants: none").
- Ask for: complete metrics/evidence (in artifacts), ranked issues, constraints, risks, concrete recommendations, and artifact/manifest paths.

### 3. Verification of findings

- Spot-check the key numbers/claims yourself from raw outputs or via a small verifier (a Director if the COO dispatches directly; for any non-COO requester, the verifier Worker needs HR approval first).
- Reconcile conflicting reports; if two agents disagree, dispatch one targeted Director (COO dispatch) or HR-approved Worker to resolve the discrepancy with evidence.

### 4. Implementation wave (parallel)

- Split implementation by independent file/module ownership, preferring more, smaller units rather than giving one coder a large scope: a sub-topic that can be isolated gets its own agent. Pessimistically assume a single coder on a broad change will miss details or run out of context.
- If the wave is delegated to a lead Director or Worker-manager that will create Workers, that lead must clear every proposed Worker with the HR Director first; HR can require narrower or finer-split scopes, change jobs, or reject exact overlaps.
- Give each coder (Director or Worker):
  - exact files it may edit and files it must not touch,
  - baseline snapshot or diff base,
  - behavior requirements and edge cases,
  - test expectations,
  - instruction not to run conflicting builds/benchmarks unless assigned,
  - its role, artifact subdirectory, manifest entry expectations, descendant-reporting requirement, and its assigned model ref plus matching context limits,
  - HR approval ID for the Worker and `<HR_DIRECTOR_SESSION_ID>` (for any Worker created by a Director or Worker-manager; `n/a` for the COO's direct Director dispatches).
- Require coders to write diffs/test logs to artifacts, update the manifest/`handoff.md`, and report exact changes, rationale, risks, deterministic test/build commands with exit codes and results, artifact paths, role, model ref, HR request/approval IDs, and spawned descendant IDs/roles/status/depth/model refs.
- Do not let coders modify files outside their scope. Coders may not review their own changes or select their own reviewer.

### 5. Review wave (parallel)

- Dispatch an **independent** fresh-context reviewer per diff/file group. The reviewer must not be an author or a descendant of an author, and must be selected and dispatched by the author's supervisor (its parent Director or Worker-manager, or the COO for a Director) or a dedicated independent review coordinator (e.g. a Review Director) — never by the author. Reviewers run the same `<MODEL_REF>` as everyone else (Core Rule 5). If the selecting supervisor/coordinator is not the COO, that reviewer Worker creation goes through the HR Director gate like any other Worker (submit the request, get `APPROVED`); HR does not choose reviewers.
- Brief the reviewer directly with requirements, the diff artifact, and manifest entry; keep it read-only. It writes its review report to its own artifact directory and updates the manifest.
- Reviewers report blockers, warnings, an approval recommendation, artifact path, reviewer and author session IDs/roles/model refs, and any spawned descendant IDs/roles/status/depth/model refs.
- If a blocker is found, send it back to the owning coder (or a fresh fixer — HR-gated if selected below the COO) with the reviewer's findings and artifact path; re-review by an independent reviewer after fixes.

### 6. Verification/integration wave

- Dispatch an independent verifier/integrator agent (separate from coders and not an author of the changes; a COO-direct dispatch is a Director, while any non-COO dispatcher must clear the verifier Worker with the HR Director first) to:
  - apply/generate final patches or changes,
  - run deterministic checks first — formatting, lint, typecheck, unit/integration/e2e tests, builds, benchmarks, and reproduction scripts as appropriate — saving exact commands, exit codes, and raw outputs to artifacts,
  - add/run targeted tests or repro commands when existing coverage is missing or too weak to prove the change,
  - verify outputs against the definition of done and the raw evidence; an LLM summary or review alone is never sufficient,
  - update the manifest/`handoff.md` and report exact commands, exit codes, results, artifact paths, role, model ref, HR request/approval IDs, and descendant IDs/roles/status/depth/model refs.
- Treat LLM verification/review as supplementary; when it conflicts with deterministic test/build results, the deterministic results win.
- If verification fails, route the failure back to the relevant owner and re-verify using the artifact paths and manifest entry.
- Keep only changes that pass independent review and deterministic verification; drop or revert regressions and no-gain work.

### 7. Final report

The COO's final report leads with the outcome, what changed, the evidence that proves it, risks, and recommended next steps in plain language, then appends operational detail (agent tree, HR outcomes, artifacts) as a compact appendix or points to the manifest. Required contents (kept in the manifest and surfaced as needed):
- What was assigned to whom and what completed/cancelled.
- The agent tree: each agent's session ID, role (COO / HR Director / Director / Worker / Worker-manager), parent, depth, status, model ref, objective, HR approval ID (or `n/a` for the COO's direct Director dispatches / HR Director), and spawned descendants — including the HR Director staff session.
- HR Director staffing outcomes: requests received, approved/revise/rejected counts, key HR adjustments (narrowed, split, changed, or merged duplicate jobs), any work blocked by a rejection or pending approval, and the ledger/decision paths (`hr/WORKFORCE.md`, `hr/DECISIONS.md`).
- Verified results with deterministic evidence (exact commands, exit codes, test/build results, numbers, files changed) and paths to raw outputs/artifacts.
- Review outcomes and independence: reviewer/author session IDs and model refs, verdicts, blockers.
- Artifact root, wave manifest path(s), and key artifact files.
- Decisions made (kept/dropped/reverted) and why.
- Remaining risks, open questions, and next steps.

---

## Subagent Prompt Template

Every dispatch prompt — at every depth, from the COO, a Director, or any Worker — must be self-contained, with every `<...>` placeholder replaced by a literal resolved value before sending, and include:

1. **Role and objective** — one clear task, and the agent's role: Director (COO's direct child), Worker or Worker-manager (recruited through HR), or HR Director (staff session). (For an HR-gated Worker, the objective/scope must match the HR-`APPROVED` job exactly, including any HR changes.)
2. **Mandatory rules block** — paste the **IMPORTANT — Recursive Delegation Note** above verbatim with placeholders filled (never omit, shorten, paraphrase, or leave placeholders unresolved), plus:
   - "Analyze the relevant files, logs, metrics, and edge cases before acting."
   - "HR Director gate: you have NO authority to spawn any Worker at any depth without prior `APPROVED` clearance from the company HR Director (session `<HR_DIRECTOR_SESSION_ID>`). Before creating any Worker, write a staffing request under `<ARTIFACT_ROOT>/hr/requests/` and send it to `<HR_DIRECTOR_SESSION_ID>`; wait for the decision by reading `<ARTIFACT_ROOT>/hr/decisions/<request-id>.md` directly (bounded shell wait after submitting; the COO does not relay decision text), then obey it: `APPROVED` (any HR job adjustments are binding), `REVISE` (narrow/split/re-scope the job as directed and resubmit; do not spawn), `REJECTED` (do not spawn; do the work yourself or reuse the agent HR names). Only the COO's own direct task assignments (to Directors) and its HR Director staff spawn are exempt."
   - "Parallelize first and decompose pessimistically: assume you cannot reliably do a broad or multi-part objective alone — a focused sub-topic is easier and more reliable than the main topic as a whole. Propose independent Worker subagents for every isolatable sub-topic; the bar for requesting a Worker for an isolated sub-topic is intentionally low, and 'I could do it myself' is not a reason to keep the work. When unsure whether to split, split. After HR approval, launch approved Workers at once and delegate further to your own HR-approved Workers whenever that parallelizes or isolates work, passing this IMPORTANT note and rules block to every Worker so they can do the same, at any depth."
   - "Every Worker you spawn must use the exact same model reference (`providerID/modelID` or `providerID/modelID#variant`) as your `<MODEL_REF>` — pass that literal reference explicitly via `model` and pass the same matching context/output/compaction limits unchanged. Do not specialize or switch models. Record the model ref in the manifest."
   - "One objective per dispatch; verify with deterministic checks before reporting done."
   - "Do not modify files outside your assigned scope." (for coders/reviewers/Workers)
   - "Prefer deterministic verification: run tests/build/typecheck/lint/repro/benchmarks and save exact commands, exit codes, and raw outputs to your artifact directory; LLM review is supplementary, never proof."
   - "Do not rely on websearch or other rate-limited external search tools: use direct retrieval (webfetch/curl) of known/official/enumerated URLs first, keep any search queries few and paced (one discoverer at a time), and on HTTP 429/quota back off and switch to direct fetch; record failures in artifacts and never use search snippets as final evidence."
   - "Reviewer independence: never review your own work and never choose or spawn your own reviewer; the author's supervisor (parent Director or Worker-manager) or a dedicated independent coordinator selects reviewers. Reviewers run the same `<MODEL_REF>` as everyone else (Core Rule 5)."
   - "Stay well under your context limit (`<CONTEXT_LIMIT>`): don't echo large outputs, write bulky artifacts under your artifact directory, update your manifest entry and `handoff.md`, and return a compact evidence-based report with paths."
   - "Your report MUST include your own session ID, role, and model ref, the HR request/approval IDs for any Workers you spawned, plus the session IDs, roles, status, depth, model ref, and objective of every descendant you spawned (direct and deeper), or 'descendants: none'."
3. **Runtime values** — literal `<MODEL_REF>` (same for every agent in the swarm), matching `<CONTEXT_LIMIT>`, `<OUTPUT_LIMIT>`, `<COMPACTION_TRIGGER>`, `<ARTIFACT_ROOT>`, `<HR_DIRECTOR_SESSION_ID>`, HR protocol paths (`<ARTIFACT_ROOT>/hr/`, requests, decisions, ledger), wave manifest path, this agent's artifact directory, this agent's session ID (if known), parent session ID, role (Director / Worker / Worker-manager), and depth. For an HR-gated Worker also include the HR approval ID and approved objective/scope. Forward these values unchanged to every Worker; no model switching and no changing `<HR_DIRECTOR_SESSION_ID>`.
4. **Context and exact inputs** — paths, runs, baselines, constraints.
5. **Permissions and role** — read-only vs edit; which files; whether builds/tests are allowed; for reviewers, state the author session ID/model ref, confirm the reviewer is independent, and set read-only permissions.
6. **Expected output** — exact report structure, deterministic evidence required (commands, exit codes, pass/fail, raw output artifact paths), target length (e.g. ≤1,000 words / ~2,000 tokens unless the task requires more), artifact/handoff/manifest updates (including HR request/approval IDs), and the descendant ID/role/status/model/HR-approval roster.

Special dispatches from the COO:
- **Director task assignment (COO's own direct child):** mark it as COO-direct (HR approval `n/a`), give the Director its area/title/scope and role, still give `<HR_DIRECTOR_SESSION_ID>` and the full HR gate rules so the Director can recruit Workers through HR; after spawning, report the Director's session ID to the HR Director for the workforce ledger and record it in the manifest.
- **HR Director charter dispatch:** a staff assignment, not a task; give the HR Director its charter, company plan, roster, HR criteria/format from the HR Director section, `<MODEL_REF>`/limits/`<ARTIFACT_ROOT>`, and the standard mandatory rules block, and state that it writes only under `<ARTIFACT_ROOT>/hr/`, does not do task work, and does not spawn subagents.

Keep prompts specific and self-contained; assume the subagent has fresh context and has not seen this skill. Pass the literal `<MODEL_REF>` in the subagent tool's `model` argument on every dispatch; never switch models.

---

## Scaling Guidance

- **Small/clear task:** 1–2 Directors (one doer, one reviewer/verifier if consequential) plus the HR Director staff session; Directors recruit any extra Workers through HR. Even a small task with more than one distinct part should be split into sub-topics.
- **Medium task:** 3–6+ parallel Directors/Workers per wave (plus the HR Director staff session); err toward more, narrower agents.
- **Large task:** one Director per independent sub-topic, and each Director splits its sub-topic into finer Workers through HR, then parallel Workers (coders) per independent file group, then parallel reviewer Workers, then a verifier/integrator — with the HR Director gating every Worker proposed below the COO. Expect a deep, bushy agent tree.
- **HR Director (every size):** one staff session owned by the COO (depth 1, same model, writes only under `hr/`); it is not a Worker or line Director and does not count toward the worker budget, but it must appear in the manifest and agent tree. Only the COO's own direct dispatches (to Directors) and its HR Director staff spawn bypass it; all Worker recruitment below the COO goes through it.
- HR review is a gate, not a formality, but it is biased toward delegation: expect HR to approve sub-topic decomposition, split broad jobs into finer sub-topics, and reject only true duplication, scope collisions, or off-plan work. HR must not reject a Worker merely because the requester could do the job itself, and must not merge distinct sub-topics. A single request file may propose several Workers that belong to one plan, but each Worker needs its own approved objective.
- Strongly prefer more focused agents over fewer overloaded ones: pessimistic decomposition into sub-topics is the default; only duplicate scopes are forbidden.
- **Pessimistic decomposition default:** assume a single agent handling the main topic as a whole will underperform, lose detail, or run out of context. Working in a narrower sub-topic is easier; when unsure whether to split, split.
- Uniform model: all agents at every depth (COO, HR Director, Directors, Workers) use the same `<MODEL_REF>` and variant; do not specialize by role. Record each agent's model ref.
- Put the main quality gate on deterministic checks: targeted tests, builds, typechecks, lint, and repro scripts at integration with exact commands/exit codes saved as artifacts; use independent LLM review to catch what tests miss, not as a substitute.
- Keep reviews independent: assign reviewers from outside the author's subtree, brief them directly, and never let an author pick or spawn its own reviewer; non-COO reviewer dispatches also pass the HR Director gate.
- Scale context-safely: more focused descendants with compact handoffs beat one agent accumulating giant raw outputs; keep bulky evidence in files and only compact summaries in context.
- Watch shared resources: same-file edits, build directory locks, disk space, port conflicts, background processes, and **rate-limited external tools** (websearch/search-API quotas and shared cooldowns). Never scale research by adding more search-heavy agents in parallel; scale by splitting source domains and doing direct fetches. Keep the HR Director from approving deep search-only branches; cap the tree when the remaining work is just query retries.
- **Web-research cap:** for search/discovery-heavy tasks, keep discovery serialized (one agent) and give every other agent concrete URL lists to fetch directly; stop spawning Workers whose job is only another search query or another retry of a rate-limited tool.

---

## Status Reporting Format

These formats are internal records for manifests/artifacts and operational checkpoints. User-facing updates should be executive summaries in plain language; include the detailed status block or agent tree only when the user asks for operational detail. Operational status block:

```
Status
- Wave: <N> — manifest: <path>
- HR Director: <session-id> (depth 1, parent <COO>) — requests: <n> pending / <n> approved / <n> revise / <n> rejected; ledger: <path>
- Active: <session-id> (role <Director|Worker|Worker-manager>, depth <d>, parent <id>) — <objective>
- Completed: <session-id> — <key result>; HR approval: <id | n/a>; descendants: <ids/roles/status or none>
- Cancelled/pruned: <session-id> — <why>
- Blockers: <none / details>
Next: <next wave assignment>
```

And a final report:

```
# Result: <title>
## Summary
## Agent tree
| Session ID | Role | Parent | Depth | Status | Model | HR approval | Objective |
## HR Director staffing outcomes
## Assignments and outcomes
## Verified evidence
## Changes / files
## Artifacts / manifest
## Risks and follow-ups
```
