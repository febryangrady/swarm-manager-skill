# swarm-manager-skill

**A literal whole-ass company.**

An [OpenCode](https://opencode.ai) skill that runs complex tasks with a **company-style subagent swarm**: a Chief Operating Officer (COO) assigns work to Directors, and a standalone **HR Director** reviews and gates every Worker that Directors (or Worker-managers) want to recruit.

The skill turns a single agent into a structured organization:

- parallel execution for independent work,
- HR-approved staffing instead of unbounded recursive spawning,
- artifact-backed manifests, handoffs, and context discipline,
- deterministic verification and independent fresh-context review.

## Company structure

| Role | Depth | Responsibility | Recruitment |
| --- | --- | --- | --- |
| **COO** (Chief Operating Officer) | 0 (root) | Runs the skill; only assigns tasks, coordinates, verifies evidence, reports | Directly dispatches **Directors** (no HR approval) and spawns the HR Director staff session |
| **HR Director** | 1 (staff) | Analyzes company-wide task/workforce state; reviews every Worker-recruitment request | Spawned and owned by the COO; never executes task work and never spawns |
| **Director** | 1 | Owns a work area or wave | May recruit **Workers** only after HR Director approval |
| **Worker / Worker-manager** | ≥ 2 | Does execution work; a Worker may manage its own sub-workers | Recruits sub-workers only after HR Director approval |

Roles are conceptual prompt roles for subagent sessions — the skill works with OpenCode's `subagent` tool and does not require custom agent binaries.

## The HR Director gate

Every Worker created below the COO must be approved first:

1. The requester (Director or Worker) writes a staffing request under `<ARTIFACT_ROOT>/hr/requests/`.
2. It follows up with the HR Director session (`<HR_DIRECTOR_SESSION_ID>`) and waits instead of spawning — reading the authoritative decision directly from `<ARTIFACT_ROOT>/hr/decisions/<request-id>.md` (bounded wait; the COO does not relay decision text, at most a pointer to the file).
3. The HR Director analyzes current company state — plan, wave manifests, handoffs, `hr/WORKFORCE.md`, `hr/DECISIONS.md` — writes the complete decision file first, updates the ledger and decision log, and then notifies:
   - `APPROVED` — spawn the Worker as proposed, or with HR-adjusted objective/scope (binding);
   - `REVISE` — broaden, narrow, change, merge, or split the job, then resubmit; do not spawn yet;
   - `REJECTED` — do not spawn; do the work yourself, reuse the named existing agent, or report blocked.
4. After an approved spawn, the HR approval ID is included in the Worker's dispatch prompt and manifest, and the new session ID is reported back to the HR Director for the ledger.

**Exemptions:** the COO's own direct task assignments (its Directors) and its HR Director staff spawn. The COO owns the HR Director and only assigns tasks.

## What each run produces

Under the artifact root (default `/tmp/opencode/swarm/<root-session-id>/`):

- `hr/CHARTER.md`, `hr/WORKFORCE.md`, `hr/DECISIONS.md`, `hr/requests/`, `hr/decisions/` — HR charter, workforce ledger, decision log, and individual request/decision records
- `wave-<N>/MANIFEST.md` — wave jobs with roles, session IDs, model refs, HR approval IDs, status, scopes, artifacts, and descendant rosters
- per-agent artifact directories and `handoff.md` files — logs, diffs, test output, checkpoints

## Installation

Copy the `swarm-manager/` directory into one of OpenCode's skill locations:

```bash
git clone https://github.com/febryangrady/swarm-manager-skill.git
cp -r swarm-manager-skill/swarm-manager ~/.config/opencode/skills/
# or project-local:
mkdir -p .opencode/skills && cp -r swarm-manager-skill/swarm-manager .opencode/skills/
```

OpenCode will discover `swarm-manager/SKILL.md` automatically.

## Usage

Invoke the skill explicitly:

- `@swarm-manager` or "use the swarm-manager skill"
- Or ask for something that benefits from a parallel team: "refactor X across the codebase with a swarm", "profile and fix performance with subagents", "research and review with a team of agents"

The skill triggers on delegation, swarm, parallel research, implementation, review, debugging, profiling, and refactoring tasks.

## Requirements and rules

- Uses OpenCode's `subagent` tool; subagents continue existing sessions via `sessionID` for the HR follow-up and inherit the same model as the COO.
- All agents at every depth use the same model reference and limits; no model specialization.
- Every dispatch is self-contained and includes the mandatory recursive delegation note and resolved runtime values.
- Context discipline: stay well under ~70% of the context window; offload bulk output to artifacts.
- Deterministic verification (tests, builds, lint, repro scripts) is required; LLM review is supplementary.
- Independent reviewers are selected outside the author's subtree; authors never pick or spawn their own reviewer.

## Repository layout

- `swarm-manager/SKILL.md` — the complete skill instructions
- `README.md` — this file
