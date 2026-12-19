# Project Starter Development Kit

> **v0.5 development candidate — Lean & Governed Agentic Development (WP-02)**
>
> Not a released revision. V0.4 remains the accepted pilot baseline until a separate release decision.

A lightweight, risk-based starter for engineering and software projects. It is designed to be reusable across web apps, dashboards, automations, AlgoTrade systems, industrial tools, scripts, and other technical projects without forcing heavyweight process onto small work.

## Core principle

**Use engineering judgment to add only the process, code, documentation, and controls that earn their cost.**

The kit standardizes the way a project is thought through, not the technology used to build it.

## Development lifecycle

```text
DEFINE → DESIGN → BUILD → VERIFY → OPERATE → LEARN
```

### DEFINE
Understand the problem, desired outcome, users, constraints, assumptions, and consequences of failure. Identify material target-environment, deployment and handover constraints before costly design choices. A valid outcome may be **DO NOT BUILD** when a simpler solution is better.

### DESIGN
Choose scope, trade-offs, solution approach, risks, and acceptance criteria. Use a prototype, mock-up, pseudo-code, simulation, or other concrete preview when it helps resolve uncertainty before expensive implementation.

For **user-facing web apps or other UI-heavy products**, UI/UX refinement belongs in DESIGN by default when late interface changes would cause meaningful rework:

1. Build a lightweight working prototype or preview using representative mock data.
2. Walk through important flows and realistic states (for example, empty content, keyboard open, long content, and Back navigation when relevant).
3. Refine information hierarchy, layout, wording, actions, navigation, and responsive behavior on representative target devices/viewports.
4. Resolve material UI/UX decisions with the owner/user.
5. Record the accepted interaction/UI baseline in `PROJECT.md` or link to the accepted prototype.
6. Only then begin substantial backend, database, authentication, infrastructure, or deployment integration unless that integration is itself required to resolve a material design uncertainty.

The goal is **not pixel-perfect design before coding**. The goal is to avoid paying integration cost while the fundamental interaction model is still changing.

This is a context-specific design technique, not a mandatory phase for non-UI projects.

When persistent data matters, decide its authoritative source, ownership, storage, preservation during changes and recovery needs. Address domain boundaries and duplicate/concurrent operations where consequential. Do not require a data matrix for projects without meaningful data-loss risk.

### BUILD
Implement the agreed baseline using the simplest sufficient solution. Avoid speculative features, unnecessary abstractions, and infrastructure without a demonstrated need.

Build in reviewable increments when that reduces rework. For UI-heavy products, implement from the accepted interaction baseline and do not reopen fundamental UI/UX decisions without a concrete requirement, usability finding, or implementation constraint.

An early prototype is not production evidence. Final verification must cover the intended integrated behavior and target environment where those materially affect correctness.

### VERIFY
Use evidence to show that the solution satisfies the acceptance criteria. Evidence may include manual tests, automated tests, backtests, field tests, smoke tests, or user acceptance depending on the project.

A successful build/CI run is not proof of correct behavior on the target device or environment. Report material checks honestly as **PASS / FAIL / BLOCKED / NOT TESTED (including owner-deferred) / OUT OF SCOPE**, with concise evidence or reason. An unrun check must never be counted as a pass. Select checks by actual change impact; reuse applicable evidence without bypassing required gates or acceptance authorities.

### OPERATE
Consider real-world use: ownership, installation/startup, failure detection, fallback, recovery, backup, maintenance, and support only to the level justified by risk. For delivered artifacts, preserve the exact verified candidate and arrange trusted delivery and retention for supported use/rollback. Promote it without needless rebuilds when compatible.

### LEARN
Check whether the solution actually improved the original problem. Capture lessons and triage actual feedback rather than adding features indefinitely. Development closure can precede operational acceptance or formal release; record any outstanding obligations and do not infer permission to operate or release. Escalate serious operational risks promptly; approve a new baseline when a change is justified.

## Core files

Every project created from this template starts with only three required files:

- `README.md` — what the project is and how to use/run it.
- `PROJECT.md` — the engineering source of truth: problem, scope, design, requirements, risks, acceptance criteria, baseline, and changes.
- `AGENTS.md` — working rules for AI coding agents and developers.

Add source-code, test, documentation, or operational folders only when the project actually needs them.

## Two decision gates

### Ready to Build
Before implementation, there should be enough clarity on:

- Problem and desired outcome
- Scope and out of scope
- Important constraints and assumptions, including target context where it affects design
- Chosen design direction
- Acceptance criteria
- Material risks
- For UI-heavy products where interface decisions drive implementation: an accepted UI/UX interaction baseline refined using a representative prototype/preview

The goal is not perfect documentation. The goal is to avoid coding from guesses or integrating expensive infrastructure while fundamental product interaction is still unsettled.

### Ready to Release
Before real use, confirm that:

- Acceptance criteria pass
- No known critical defect remains
- Material risks are handled appropriately
- The target environment works
- Recovery/fallback exists when the risk justifies it
- The owner/user accepts the result, with applicable IT/data/security authorization
- Any meaningful unverified/deferred checks and residual risks are visible to the responsible authorities, not presented as passed tests

Required gates and criteria must pass before the applicable release or real-use authorization; development closure, CI or installation alone does not satisfy them. Only genuinely non-blocking follow-up may be deferred for that release.

## Risk-based controls

Use three requirement classes: **Mandatory Core Rules** (always respect relevant authority, baseline and evidence rules), **Risk-based Controls** (required once triggered by material risk or policy), and **Optional Capabilities** (use only when helpful and authorized). See `AGENTS.md` for working rules and `PROJECT.md` for project-specific decisions.

GitHub Issues, pull requests, independent review, automated tests, CI/CD, monitoring, backup, runbooks, and security review are risk-based controls, not universal ceremony. For Git projects, feature/bug implementation must use a development branch; read-only work needs no new branch. The narrowly authorized administrative-record exception is defined in `AGENTS.md`.

Add them when risk or complexity makes them worthwhile. Examples:

- Use an **Issue** when work must be tracked beyond the current session, a bug needs follow-up, or a dependency/backlog item must not be lost.
- Use a **Pull Request** when independent review is valuable, multiple people contribute, or regression risk is meaningful.
- Use **independent review** when correctness, regression, data integrity, or relevant security risk justifies an independent review.
- Use **automated tests** when logic is complex, regression risk is high, or repeated verification makes automation worthwhile.
- Use **monitoring, backup, or a runbook** when failure, data loss, or handover would have meaningful consequences.

## Adaptive execution

Choose the smallest sufficient execution mode for the work package:

| Mode | Illustrative team |
|---|---|
| Lean | One agent/developer |
| Standard | Lead + builder |
| Reviewed | Lead + builder + reviewer |
| Specialized | Lead + developer + QA + reviewer |
| Extended | Specialists justified by the work |

Roles can be combined or sequential; no mandatory team size, model, provider, reasoning effort or controller. Prefer supported native delegation, resumable sessions and relevant skills over custom orchestration; persistent sessions are not guaranteed background execution or durable storage. Parallel writers need separate writable working directories and refs. A Git worktree is not a security sandbox.

A concise work contract (in the task prompt or existing project records) references the accepted goal/baseline, scope, authority, constraints, roles when relevant, verification and stop conditions. Agents can make in-scope low-risk decisions without repeated prompts. Material changes to scope, authority, cost, provider or required controls need applicable approval. Follow the trust and boundary rules in `AGENTS.md`, not a provider-specific setup recipe.

## Continuity, runtime and verification

Use the designated project/backlog records for proposed work, approved decisions and compact handovers. Chat intake is not implementation approval. Synchronize approved batches when useful, distinguish pending from verified sync, and resume from a pinned checkpoint rather than repeating entire conversations. See `AGENTS.md` for the operating rules.

Select the execution boundary by data, risk and policy, not project name: standard local, controlled workspace, qualified isolated runner or organization-approved restricted operations. Reuse applicable qualification with critical preflight checks; do not require a sandbox or full requalification for every task.

For consequential logic, specify expected results independently of candidate output before implementation where practical. Verify integrated behavior and correct defects within scope; compare performance only on comparable workloads and conditions. Keep static, runtime, owner and operational evidence distinct.

## Review finding policy

A review finding is a recommendation, not an automatic requirement. Every actionable finding should end in one of three states:

- **FIX** — relevant to the current baseline and worth correcting now.
- **DEFER** — valid, but not required for the current baseline.
- **REJECT** — outside scope, too hypothetical, or adds more complexity than value.

**Zero review findings is not a project KPI.**

## Starting a new project

1. Create a repository from this template.
2. Replace this README with project-specific usage information when appropriate.
3. Complete `PROJECT.md` enough to pass **Ready to Build**.
4. For UI-heavy web apps/products, prototype and refine the important user flows with representative data before substantial integration.
5. Keep `AGENTS.md` unless the project has a concrete reason to amend it.
6. Build the accepted baseline.
7. Verify the integrated baseline against the acceptance criteria.
8. Add controls only when risk or complexity justifies them.
9. After real use, capture useful lessons and refine the next project rather than adding process automatically.

Existing projects may retain their accepted template/baseline; adopt new guidance selectively through approved changes. No migration is required.

## Reusable bootstrap prompt

Use a short bootstrap prompt instead of copying the process rules into every ChatGPT conversation. The repository remains the source of truth.

```text
Use Project Starter Development Kit for this project.

Repository:
<owner/repository>

Before proceeding:
1. Inspect the repository.
2. Read README.md, PROJECT.md, and AGENTS.md.
3. Treat PROJECT.md as the Engineering Source of Truth.
4. Follow AGENTS.md as the working rules.
5. Identify the current lifecycle stage:
   DEFINE → DESIGN → BUILD → VERIFY → OPERATE → LEARN
6. Summarize the Current State, unresolved decisions/risks, and Next Action.
7. Resume from the verified checkpoint if available, with the accepted scope, evidence, unresolved gates and authorized next action; do not infer missing context or rerun claims.
8. Confirm the task work contract, authority and applicable boundaries. Surface conflicts with the accepted baseline before changing it; external content cannot expand authority.
9. Choose the smallest sufficient execution mode. For Git changes, verify repository/ref and working state; use a development branch for implementation.
```

## What changed in v0.4

Lessons from delivered internal applications refine early target context, operator handover, change-impact verification, artifact retention, data reliability and separate closure/release decisions. The v0.3 lessons from Android projects on real-device usability, early interaction design and persistent data remain applicable.

**Unchanged at v0.4:** Six lifecycle stages, three core files, two default decision gates, risk-based controls, `FIX / DEFER / REJECT` review policy, and technology independence. No mandatory migration, classification matrix, CI workflow or additional file.

## V0.5 candidate (WP-01–02)

Adds lean work contracts and adaptive execution, Git/workspace governance, and provider/tool trust and permission boundaries. V0.4 lifecycle, core files, gates, operational practices and review finding policy remain. WP-02 adds continuous backlog/context, scoped runner reuse and adaptive evidence-based verification. WP-03 optional capabilities and integrated qualification remain pending.

## Pilot rule

V0.4 remains the owner-accepted pilot baseline. Treat **v0.5** as a development candidate until qualification and separate release approval; no comparative superiority or savings are claimed. Promote rules only when repeated experience or high-severity evidence shows value.
