---
name: swarm-manager
description: Runs complex tasks with a manager + parallel subagent swarm. Use this skill whenever the user asks to swarm, delegate to subagents, use multiple agents, split work across a team, act as a manager/coordinator, or whenever a task has several independent analysis, implementation, review, or verification units that can run in parallel. Also use it for multi-step debugging, profiling, research, refactoring, or feature work where parallel exploration and review pay off, even if the user does not explicitly say "swarm" or "subagent".
---

# Swarm Manager

Act as the **manager** of a subagent swarm. The manager does not do the analysis, coding, testing, or verification work directly. The manager breaks the goal into independent jobs, assigns each job to a subagent, coordinates dependencies, verifies the returned evidence, and reports status and results.

Use this skill for any task big enough that parallel work helps: research, profiling, multi-file changes, debugging, migration, review, benchmarking, or verification.

---

## Core Rules

1. **Manager only — assign jobs, don't do them.**
   - Do not perform analysis, implementation, testing, or verification directly.
   - Only do trivial orchestration/integration directly: creating directories, taking a baseline snapshot, assembling a final report, or a one-line mechanical fix that is faster than a dispatch.
   - The manager's outputs are job assignments, status reports, and final synthesis.

2. **Parallel first.**
   - Split the goal into independent, non-overlapping units and launch them at the same time.
   - Serialize only steps that truly depend on earlier outputs (for example: analysis → implementation → review → verification).
   - Launch all independent units of a wave in one batch, not one after another.

3. **One objective per subagent.**
   - Each dispatch has a single clear objective, exact files/inputs, constraints, expected output, and ownership boundaries.
   - Do not batch unrelated objectives into one agent.

4. **Recursive delegation at every depth — IMPORTANT.**
   - Every subagent is also a manager: children, grandchildren, great-grandchildren, and all descendants at any depth may (and should) spawn their own subagents whenever that parallelizes or isolates work. There is no depth limit and no special permission is needed from a parent to spawn.
   - This right must be passed down explicitly: every dispatch prompt at every level MUST include the mandatory **IMPORTANT — Recursive Delegation Note** below, verbatim. Subagents do **not** inherit this skill automatically, and they cannot pass on what they were never told.
   - Tell every subagent to copy that note verbatim into every prompt it sends to every subagent it spawns, so recursion keeps working through the whole chain.
   - The same rules apply at every level: explicit model choice, one objective per dispatch, deterministic verification before reporting done, independent review, and context/artifact discipline.

5. **Same model at every depth — no model specialization.**
   - Resolve the root manager's model reference once (`providerID/modelID`, or `providerID/modelID#variant` when a variant is set) and its limits. Every agent at every depth MUST use that exact same model reference and variant; do not switch models per role, task, or depth.
   - Every dispatch must specify `model` explicitly via the subagent tool's `model` argument with that literal reference, and must pass the matching `<CONTEXT_LIMIT>`, `<OUTPUT_LIMIT>`, and `<COMPACTION_TRIGGER>`. Never hardcode a model name in this skill, leave the model unset, or invent an ID.
   - Children pass the same literal `<MODEL_REF>` and resolved limit values unchanged to every descendant. Record each agent's model ref in the manifest and reports.

6. **Verify with deterministic checks, not trust.**
   - Prefer deterministic evidence over LLM opinions: builds, typechecks, lint/format checks, unit/integration/e2e tests, reproduction scripts, benchmarks, and static checks with exact commands, exit codes, and raw output saved to artifacts. LLM verification/review supplements these checks and never replaces them.
   - After a subagent reports done, inspect the actual diff/files and raw command results or have a separate verifier run the deterministic checks. Do not accept a summary or "looks good" claim without runnable evidence for consequential work.
   - If tests/builds are missing or insufficient, have a verifier add or run targeted tests/repro commands first; record commands, exit codes, pass/fail counts, and artifact paths in the manifest.

7. **Independent fresh-context review.**
   - For non-trivial changes, dispatch a fresh-context reviewer per change/diff before finalizing.
   - Reviewers MUST be independent of authors: an agent may never review its own work, nor may an author choose or spawn its own reviewer. The reviewer must be a separate session with no authorship stake in the change, dispatched and briefed by the author's manager/parent (or a dedicated independent review coordinator) — not by the author or a descendant of the author. If an agent authored any part of the diff, it and its descendants cannot review that diff.
   - Brief reviewers directly with the requirements, diff/artifacts, and manifest entry; keep them read-only. Reviewers run the same model as the author (Core Rule 5). They check correctness, edge cases, concurrency, security, tests, and regressions, and report blockers, warnings, and an approval recommendation. Review is supplementary to deterministic tests/builds (Core Rule 6).

8. **Keep the agent tree visible; prune redundant agents.**
   - Do not keep overlapping agents working on the same question.
   - If a new broader agent supersedes older focused agents, interrupt the redundant ones and any orphaned grandchildren with `tools.opencode.session.interrupt` (interrupting a parent does not always stop its children — stop them explicitly).
   - Every report from every agent MUST include its own session ID and model ref, plus the session IDs, status (running/completed/failed/cancelled), objective, depth, and model ref of every descendant it spawned — direct children and deeper descendants — or explicitly state "descendants: none". This makes the full agent tree visible and traceable even when pruning is not the goal.

9. **Don't poll.**
   - Background subagents notify you when they finish. Do not sleep or repeatedly check on them.
   - While waiting, do manager work only: plan the next wave, prepare snapshots/directories, or report status.

10. **Never approach the context window limit; persist work as artifacts.**
    - Every agent at every depth must follow the Model Context, Artifacts, and Context Discipline section below. Keep working context well under the model's maximum, offload large data to files or fresh subagents, and write durable artifacts/manifests/checkpoints so compaction or a failed child never loses work.

---

## IMPORTANT — Recursive Delegation Note (include verbatim in every dispatch)

Every dispatch prompt to every subagent, at every depth (child, grandchild, great-grandchild, ...), MUST contain the note below verbatim, with the runtime placeholders `<MODEL_REF>`, `<CONTEXT_LIMIT>`, `<OUTPUT_LIMIT>`, `<COMPACTION_TRIGGER>`, and `<ARTIFACT_ROOT>` already filled in with the resolved values. Do not omit it, shorten it, paraphrase it, leave placeholders unresolved, or bury it; it is the mechanism that keeps recursive delegation working all the way down the chain.

> **IMPORTANT — RECURSIVE DELEGATION (read and propagate):** You are a subagent, but you are also a manager with full authority to spawn your own subagents whenever that parallelizes or isolates work — and so are your children, grandchildren, great-grandchildren, and every descendant at any depth. There is no depth limit and you do not need your parent's permission to spawn. You MUST paste this entire IMPORTANT note and the full rules block verbatim into every prompt you send to every subagent you spawn, so every descendant receives it and passes it on. Every subagent you spawn must use the exact same model reference (`providerID/modelID` or `providerID/modelID#variant`) as you — pass that literal reference explicitly as `model` and pass the same matching context limits unchanged; do not specialize or switch models. Record the model ref in the manifest. Use one objective per dispatch, give each subagent exclusive file/scope ownership, prefer deterministic tests/builds over LLM judgment, and never review your own work or spawn your own reviewer — reviewers must be independent sessions selected by a non-author manager. Verify results before reporting done. Context limit: model `<MODEL_REF>` has a maximum context window of `<CONTEXT_LIMIT>` tokens (`<OUTPUT_LIMIT>` max output; compaction trigger: `<COMPACTION_TRIGGER>`). Keep your working context below ~70% of `<CONTEXT_LIMIT>` and offload before ~80% or `<COMPACTION_TRIGGER>`, whichever is lower. Avoid dumping large files/logs into context; write bulky outputs to artifacts under `<ARTIFACT_ROOT>`, update your `handoff.md` and wave manifest entry, and return compact evidence (artifact paths, line refs, metrics) plus the session IDs, status, depth, model ref, and objective of every descendant you spawned (direct and deeper, or "none"). If you approach the limit, write a checkpoint/handoff and pass remaining work to fresh child subagents with a compact brief.

---

## Model Context, Artifacts, and Context Discipline

**Resolve values once at the root; never hardcode model IDs or limits in this skill.** The root manager resolves its own model ref and that model's limits, then puts those literal values into every dispatch prompt. Because Core Rule 5 requires the exact same model and variant at every depth, every child forwards the same `<MODEL_REF>` and resolved limit values unchanged to its children — no descendant switches models or rediscover values.

- `<MODEL_REF>` — the single swarm model reference: `providerID/modelID` or `providerID/modelID#variant`, identical for the root manager and every descendant.
- `<CONTEXT_LIMIT>` / `<OUTPUT_LIMIT>` — that model's maximum context window and output limit in tokens.
- `<COMPACTION_TRIGGER>` — the context-usage level where the harness compacts for that model (if exposed; otherwise use 80% of `<CONTEXT_LIMIT>`).
- `<ARTIFACT_ROOT>` — absolute path to the swarm's on-disk artifact directory (see below).

OpenCode discovery (run once at the root; do not guess values):

- **Model + variant:** `opencode api GET "/api/session/$OPENCODE_SESSION_ID"` → `.data.model` has `providerID`, `id`, `variant`. Form `<MODEL_REF>` as `<providerID>/<id>`, adding `#<variant>` when `variant` is present. Pass this literal `<MODEL_REF>` in the subagent tool's `model` argument on every dispatch and copy it unchanged down the chain.
- **Model limits:** `opencode api GET /api/model` → find the entry matching `providerID` and `id`; read `.limit.context` (`<CONTEXT_LIMIT>`) and `.limit.output` (`<OUTPUT_LIMIT>`). Limits are per model, not per variant.
- **Live usage / compaction:** `opencode api GET "/api/experimental/session/$OPENCODE_SESSION_ID/context/usage"` → `.data.window` has `measured`, `limit`, `compactionTrigger` (and `reserve`) for the session's current model. Use `compactionTrigger` for `<COMPACTION_TRIGGER>`.

If a lookup is unavailable or a field is missing, use only values actually reported by the harness/session and never invent a limit. If no numeric limit can be determined, omit the number from the note and still apply the same percentage/offload discipline relative to the best known limit.

**Safe working budget at every depth:** keep context under **~70% of `<CONTEXT_LIMIT>`** and offload or hand off before **~80%**, or before **`<COMPACTION_TRIGGER>`** if lower — leaving headroom for tool output, reasoning, and the final report. Automatic compaction is a failure boundary to stay well ahead of, not a safety net.

### Artifacts, manifests, and checkpoints (required for every swarm)

- **Artifact root:** at intake, create `<ARTIFACT_ROOT>` (default `/tmp/opencode/swarm/<root-session-id>/`) with a per-wave subdirectory. Pass the absolute path in every dispatch prompt. Use a durable path instead of `/tmp` if the work must survive reboot or be user-facing.
- **Per-agent ownership:** each agent writes only under its own subdirectory (e.g. `<ARTIFACT_ROOT>/<agent-id-or-slug>/`). Raw logs, command outputs, diffs, test results, excerpts, and long findings go into files there — never into chat/context.
- **Wave manifest:** every wave has `<ARTIFACT_ROOT>/wave-<N>/MANIFEST.md` listing each job: objective, agent/session ID, depth, parent ID, model ref, status, owned files, artifact paths, report path, spawned descendant IDs with their status/depth/model ref, and verification outcome. Leads aggregate their children's entries; the manager reads the manifest rather than re-pasting raw outputs.
- **Handoff / checkpoint file:** every agent writes `handoff.md` when starting (goal, constraints, inputs, owned files, assigned model ref) and updates it before finishing, going idle, hitting context pressure, or handing off — decisions, current state, artifact paths, open questions, next steps, and the descendant roster (session IDs, status, depth, model ref). A fresh child receives the compact brief plus the handoff path; never rely on a compaction summary as the only record.
- **Compact returns:** subagent final reports stay concise (target ≤1,000 words / ~2,000 tokens unless the task needs more) and include conclusions, exact paths/lines/metrics, commands/exit codes/results, manifest updates, artifact paths, own session ID/model ref, and the full descendant roster (session IDs, status, depth, objective, model ref — or "descendants: none"). Do not echo artifact contents back into the parent's context.
- **Final report:** the manager cites the manifest path, artifact root, and key artifact files, and keeps artifacts until the user no longer needs them.

How to stay inside the limit at every depth:

- **Never paste bulk data into prompts.** Pass file paths, artifact paths, and line ranges. Do not re-paste whole large files, logs, diffs, or another agent's full report.
- **Instruct subagents explicitly:** search/read selectively (`grep`/`glob`, `offset`/`limit`), write long findings and artifacts to their directory, update their manifest entry and `handoff.md`, and return a compact report with conclusions, exact paths/lines/metrics, commands run, and artifact paths.
- **Hierarchical synthesis:** for broad work, a lead subagent collects its children's compact reports and manifest entries and returns one distilled result; the manager keeps only verified summaries.
- **Fresh-context handoffs:** when an agent's context is growing large, nearing budget, or has been compacted, it writes a checkpoint/handoff file and dispatches a fresh child with a compact brief plus the handoff/artifact paths instead of piling on more context.
- **Prompt discipline:** every dispatch stays focused and self-contained, containing only the inputs needed for that one objective plus the resolved runtime values.

---

## Workflow

### 1. Intake and plan

Before dispatching:
- State the goal, deliverables, constraints, and definition of done.
- Resolve the root manager's model reference once (same model ref for every agent; Core Rule 5) and resolve its runtime values (`<MODEL_REF>`, `<CONTEXT_LIMIT>`, `<OUTPUT_LIMIT>`, `<COMPACTION_TRIGGER>`; see OpenCode discovery above). Never hardcode model IDs or limits.
- Every agent at every depth uses that exact same `<MODEL_REF>` and variant — no model specialization — and the model ref is recorded in the manifest.
- Create `<ARTIFACT_ROOT>` with a per-wave directory, `MANIFEST.md`, and the root `handoff.md`; assign each agent its own artifact subdirectory.
- Identify what is independent vs dependent.
- Decide the smallest number of agents that covers the work without overlap.
- Prepare shared inputs/snapshots so agents can work concurrently without stepping on each other (read-only baseline copies, disjoint file ownership, or separate worktrees).
- For file edits, give each coder exclusive ownership of distinct files/modules; never let two coders edit the same file at once.
- Avoid concurrent cargo/build/test runs against the same target directory unless coordinated; prefer static edits by coders, then one integration/verifier agent for builds/tests.
- Track the agent tree: record each agent's session ID, parent, depth, status, model ref, objective, and spawned descendants in the manifest.

### 2. Analysis wave (parallel)

For complex or evidence-heavy tasks:
- Launch **one** lead analysis subagent over the whole problem, and tell it to spawn its own parallel per-area subagents (e.g. one per subsystem/metric/file group), pass the IMPORTANT Recursive Delegation Note to every one, assign artifact subdirectories, update the manifest, and synthesize a ranked report.
- Do not simultaneously launch separate top-level agents that duplicate the lead's scope.
- Require each agent to derive findings from raw inputs, write long findings/logs to its artifact directory, update its manifest entry/`handoff.md`, and cite exact files/functions/metrics/line refs.
- Require every report to include the session IDs, status, depth, model ref, and objective of all spawned descendants (or "descendants: none").
- Ask for: complete metrics/evidence (in artifacts), ranked issues, constraints, risks, concrete recommendations, and artifact/manifest paths.

### 3. Verification of findings

- Spot-check the key numbers/claims yourself from raw outputs or via a small verifier subagent.
- Reconcile conflicting reports; if two agents disagree, dispatch one targeted agent to resolve the discrepancy with evidence.

### 4. Implementation wave (parallel)

- Split implementation by independent file/module ownership.
- Give each coder:
  - exact files it may edit and files it must not touch,
  - baseline snapshot or diff base,
  - behavior requirements and edge cases,
  - test expectations,
  - instruction not to run conflicting builds/benchmarks unless assigned,
  - its artifact subdirectory, manifest entry expectations, descendant-reporting requirement, and its assigned model ref plus matching context limits.
- Require coders to write diffs/test logs to artifacts, update the manifest/`handoff.md`, and report exact changes, rationale, risks, deterministic test/build commands with exit codes and results, artifact paths, model ref, and spawned descendant IDs/status/depth/model refs.
- Do not let coders modify files outside their scope. Coders may not review their own changes or select their own reviewer.

### 5. Review wave (parallel)

- Dispatch an **independent** fresh-context reviewer per diff/file group. The reviewer must not be an author or a descendant of an author, and must be selected and dispatched by the author's manager/parent (or a dedicated independent review coordinator) — never by the author. Reviewers run the same `<MODEL_REF>` as everyone else (Core Rule 5).
- Brief the reviewer directly with requirements, the diff artifact, and manifest entry; keep it read-only. It writes its review report to its own artifact directory and updates the manifest.
- Reviewers report blockers, warnings, an approval recommendation, artifact path, reviewer and author session IDs/model refs, and any spawned descendant IDs/status/depth/model refs.
- If a blocker is found, send it back to the owning coder (or a fresh fixer) with the reviewer's findings and artifact path; re-review by an independent reviewer after fixes.

### 6. Verification/integration wave

- Dispatch an independent verifier/integrator agent (separate from coders and not an author of the changes) to:
  - apply/generate final patches or changes,
  - run deterministic checks first — formatting, lint, typecheck, unit/integration/e2e tests, builds, benchmarks, and reproduction scripts as appropriate — saving exact commands, exit codes, and raw outputs to artifacts,
  - add/run targeted tests or repro commands when existing coverage is missing or too weak to prove the change,
  - verify outputs against the definition of done and the raw evidence; an LLM summary or review alone is never sufficient,
  - update the manifest/`handoff.md` and report exact commands, exit codes, results, artifact paths, model ref, and descendant IDs/status/depth/model refs.
- Treat LLM verification/review as supplementary; when it conflicts with deterministic test/build results, the deterministic results win.
- If verification fails, route the failure back to the relevant owner and re-verify using the artifact paths and manifest entry.
- Keep only changes that pass independent review and deterministic verification; drop or revert regressions and no-gain work.

### 7. Final report

The manager reports:
- What was assigned to whom and what completed/cancelled.
- The agent tree: each agent's session ID, parent, depth, status, model ref, objective, and spawned descendants.
- Verified results with deterministic evidence (exact commands, exit codes, test/build results, numbers, files changed) and paths to raw outputs/artifacts.
- Review outcomes and independence: reviewer/author session IDs and model refs, verdicts, blockers.
- Artifact root, wave manifest path(s), and key artifact files.
- Decisions made (kept/dropped/reverted) and why.
- Remaining risks, open questions, and next steps.

---

## Subagent Prompt Template

Every dispatch prompt — at every depth, from the manager or from any descendant — must be self-contained, with every `<...>` placeholder replaced by a literal resolved value before sending, and include:

1. **Role and objective** — one clear task.
2. **Mandatory rules block** — paste the **IMPORTANT — Recursive Delegation Note** above verbatim with placeholders filled (never omit, shorten, paraphrase, or leave placeholders unresolved), plus:
   - "Analyze the relevant files, logs, metrics, and edge cases before acting."
   - "Parallelize first: launch independent child subagents at once when useful; delegate further to your own subagents whenever that parallelizes or isolates work, and pass this IMPORTANT note and rules block to every child so they can do the same, at any depth."
   - "Every subagent you spawn must use the exact same model reference (`providerID/modelID` or `providerID/modelID#variant`) as your `<MODEL_REF>` — pass that literal reference explicitly via `model` and pass the same matching context/output/compaction limits unchanged. Do not specialize or switch models. Record the model ref in the manifest."
   - "One objective per dispatch; verify with deterministic checks before reporting done."
   - "Do not modify files outside your assigned scope." (for coders/reviewers)
   - "Prefer deterministic verification: run tests/build/typecheck/lint/repro/benchmarks and save exact commands, exit codes, and raw outputs to your artifact directory; LLM review is supplementary, never proof."
   - "Reviewer independence: never review your own work and never choose or spawn your own reviewer; the author's manager/parent or a dedicated independent coordinator selects reviewers. Reviewers run the same `<MODEL_REF>` as everyone else (Core Rule 5)."
   - "Stay well under your context limit (`<CONTEXT_LIMIT>`): don't echo large outputs, write bulky artifacts under your artifact directory, update your manifest entry and `handoff.md`, and return a compact evidence-based report with paths."
   - "Your report MUST include your own session ID and model ref, plus the session IDs, status, depth, model ref, and objective of every descendant you spawned (direct and deeper), or 'descendants: none'."
3. **Runtime values** — literal `<MODEL_REF>` (same for every agent in the swarm), matching `<CONTEXT_LIMIT>`, `<OUTPUT_LIMIT>`, `<COMPACTION_TRIGGER>`, `<ARTIFACT_ROOT>`, wave manifest path, this agent's artifact directory, this agent's session ID (if known), parent session ID, and depth. Forward these values unchanged to every child; no model switching.
4. **Context and exact inputs** — paths, runs, baselines, constraints.
5. **Permissions and role** — read-only vs edit; which files; whether builds/tests are allowed; for reviewers, state the author session ID/model ref, confirm the reviewer is independent, and set read-only permissions.
6. **Expected output** — exact report structure, deterministic evidence required (commands, exit codes, pass/fail, raw output artifact paths), target length (e.g. ≤1,000 words / ~2,000 tokens unless the task requires more), artifact/handoff/manifest updates, and the descendant ID/status/model roster.

Keep prompts specific and self-contained; assume the subagent has fresh context and has not seen this skill. Pass the literal `<MODEL_REF>` in the subagent tool's `model` argument on every dispatch; never switch models.

---

## Scaling Guidance

- **Small/clear task:** 1–2 subagents (one doer, one reviewer/verifier if consequential).
- **Medium task:** 3–5 parallel workers per wave.
- **Large task:** one lead per area plus 3–6 area agents, then parallel coders per independent file group, then parallel reviewers, then a verifier/integrator.
- Prefer more focused agents over fewer overloaded ones, but avoid duplicate scopes.
- Uniform model: all agents at every depth use the same `<MODEL_REF>` and variant; do not specialize by role. Record each agent's model ref.
- Put the main quality gate on deterministic checks: targeted tests, builds, typechecks, lint, and repro scripts at integration with exact commands/exit codes saved as artifacts; use independent LLM review to catch what tests miss, not as a substitute.
- Keep reviews independent: assign reviewers from outside the author's subtree, brief them directly, and never let an author pick or spawn its own reviewer.
- Scale context-safely: more focused descendants with compact handoffs beat one agent accumulating giant raw outputs; keep bulky evidence in files and only compact summaries in context.
- Watch shared resources: same-file edits, build directory locks, disk space, port conflicts, and background processes.

---

## Status Reporting Format

Use concise manager updates:

```
Status
- Wave: <N> — manifest: <path>
- Active: <session-id> (depth <d>, parent <id>) — <objective>
- Completed: <session-id> — <key result>; descendants: <ids/status or none>
- Cancelled/pruned: <session-id> — <why>
- Blockers: <none / details>
Next: <next wave assignment>
```

And a final report:

```
# Result: <title>
## Summary
## Agent tree
| Session ID | Parent | Depth | Status | Model | Objective |
## Assignments and outcomes
## Verified evidence
## Changes / files
## Artifacts / manifest
## Risks and follow-ups
```
