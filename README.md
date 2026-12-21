# Project Starter Development Kit

> **v0.7 — Autonomous Engineering (Core Framework)**
>
> [Release notes and qualification limits](docs/V0.7-RELEASE.md) · [Candidate evidence](docs/V0.7-CANDIDATE.md) · [V0.6 accepted framework](https://github.com/FillGH/project-starter-development-kit/tree/v0.6) · [V0.5 rollback reference](https://github.com/FillGH/project-starter-development-kit/tree/53a845ef8cc820cf5086f2238ec87184c201390e)
> Existing projects retain their accepted versions until their owners approve a migration.

A lightweight, risk-based starter for engineering and software projects. It is designed to be reusable across web apps, dashboards, automations, AlgoTrade systems, industrial tools, scripts, and other technical projects without forcing heavyweight process onto small work.

## Core principle

**Use engineering judgment to add only the process, code, documentation, and controls that earn their cost.**

The kit standardizes the way a project is thought through, not the technology used to build it.

## Development lifecycle

```text
DEFINE → DESIGN → BUILD → VERIFY → OPERATE → LEARN
```

### DEFINE
Understand the problem, outcome, users, constraints, assumptions and consequences. Resolve material target-environment and handover constraints early; **DO NOT BUILD** is valid.

### DESIGN
Choose scope, design, risks and observable acceptance criteria. For feedback-sensitive UI, refine a representative prototype and obtain an accepted interaction baseline before costly integration; integrate earlier only to resolve real uncertainty. Clarify persistent data ownership, lifecycle and recovery when material. See PROJECT §7 and AGENTS §4.

### BUILD
Implement the simplest accepted baseline in reviewable increments when useful; protect prior behavior and baseline. Prototypes are not production evidence.

### VERIFY
Match evidence to acceptance criteria and material risk. Follow AGENTS §7: distinguish PASS / FAIL / BLOCKED / NOT TESTED / OUT OF SCOPE. A build or installation pass is not proof of intended runtime behavior.

### OPERATE
Plan proportionate ownership, installation, fallback, recovery, maintenance and trusted artifact retention; promote the exact verified artifact when compatible.

### LEARN
Triage real feedback and assess outcomes. Development closure is not operational/release acceptance. Escalate material risks, record outstanding obligations and approve changes deliberately.

## Core files

Every project created from this template starts with only three required files:

- `README.md` — what the project is and how to use/run it.
- `PROJECT.md` — the engineering source of truth: problem, scope, design, requirements, risks, acceptance criteria, baseline, and changes.
- `AGENTS.md` — working rules for AI coding agents and developers.

Add source-code, test, documentation, or operational folders only when the project actually needs them.

## Two decision gates

### Ready to Build
Use the checklist in PROJECT.md: sufficient clarity on problem, outcome, in/out scope, constraints, design, evidence, risk, work authority and relevant accepted UI/UX baseline.

### Ready to Release
Use the PROJECT.md checklist: required acceptance and target verification, controlled risks, recovery where justified and responsible authorities' acceptance. Unmet mandatory checks block applicable authorization; only approved non-blocking follow-up may be deferred.

## Risk-based controls

**Mandatory Core Rules** apply where relevant; **Risk-based Controls** become mandatory once triggered by risk or policy; **Optional Capabilities** are selected for value. Use issues, PRs, independent review, tests, CI/CD, monitoring, backup and runbooks only as justified. Git implementation requires a development branch; see AGENTS for the read-only and administrative-record exceptions.

## Autonomous execution

Approve the outcome, scope, allowed actions, resource envelope and stop conditions once (PROJECT §6). Continue eligible work packages automatically: plan → delegate → implement → test → review → fix → integrate → checkpoint → next WP. Escalate material decisions and concrete blockers, not routine milestones.

AGENTS §2 defines four persistent model families: Executive & Management (user-selected lead), Intelligence & Thinking (DeepSeek V4.1 Flash 1214 High via OpenCode Go), Execution & Production (same DeepSeek default), Quality, Assurance & Governance (Claude Opus 5.5 Medium via the owner's authorized subscription). Choose only useful roles; these defaults persist until owner override, not repeated model selection. No automatic substitutions or paid overflow.

An execution worker must actually edit/run work within authorized technical boundaries; text-only proposals are advisory. Use role-appropriate native tools and safe writer ownership; keep lead integration and independent assurance evidence. When supported and useful, use actual role delegation rather than routine lead execution. No required controller, team size or new service. See AGENTS §§1–3, 6–7.

## Continuity, runtime and verification

Use designated records for approved backlog batches and resume checkpoints. Choose the smallest authorized execution boundary; qualify/reuse only applicable controls. Specify independent expected results for consequential logic, correct within scope and retain evidence. See AGENTS §§1, 3, 7 for working rules.

## Optional application capabilities

For multi-user applications, consider a visible version/build identity, optional release notes and an accessible feedback channel. Verify the display against the deployed artifact; attribute feedback to that version where practical, avoid confidential or unnecessary personal data, and triage before proposed backlog intake. Reuse an approved existing channel; no mandatory backend or UI. See PROJECT §7 and AGENTS §11.

## Review finding policy

Use FIX / DEFER / REJECT as defined in AGENTS §8. Zero findings is not a project KPI.

## Starting a new project

Create a repository from the template; adapt README to the product, complete PROJECT enough for Ready to Build, keep AGENTS unless change is justified. Build and verify the accepted baseline, then operate, learn and refine proportionately. Existing projects adopt changes only with approval; no migration required.

## Reusable bootstrap prompt

Use a short bootstrap prompt instead of copying the process rules into every ChatGPT conversation. The repository remains the source of truth.

```text
Use Project Starter Development Kit for this project.

Repository:
<owner/repository>

Before proceeding:
1. Inspect the repository and read README.md, PROJECT.md, AGENTS.md.
2. Use PROJECT.md as the engineering source of truth and AGENTS.md as working rules.
3. Identify current lifecycle stage, verified baseline/checkpoint, accepted scope, unresolved gates and next action.
4. Reuse the approved work contract, defaults and applicable boundaries; reconcile actual material conflicts. Ask only for missing decisions.
5. Choose the smallest useful team; delegate actual execution within scoped permissions and Git rules.
6. Complete eligible approved work continuously, preserving evidence, until a material stop or the final review. Do not invent missing context or rerun evidence.
```

## What changed in v0.4

Lessons from delivered internal applications refine early target context, operator handover, change-impact verification, artifact retention, data reliability and separate closure/release decisions. The v0.3 lessons from Android projects on real-device usability, early interaction design and persistent data remain applicable.

**Unchanged at v0.4:** Six lifecycle stages, three core files, two default decision gates, risk-based controls, `FIX / DEFER / REJECT` review policy, and technology independence. No mandatory migration, classification matrix, CI workflow or additional file.

## What changed in v0.5

Adds adaptive execution/work contracts, Git/workspace and provider governance, continuity, scoped runner reuse, adaptive verification and optional version/feedback guidance. WP-03R1 clarifies how to preserve intake identifiers when synchronizing a backlog.

## What changed in v0.6

The work contract now covers resource limits and authorized actions. Handoffs link decisions to evidence, and verification rules cover risk-based review, corrections and retries. Configuration B is optional. Its technical qualification and matched experiments remain deferred; the kit grants no permission to run a worker.

## What changed in v0.7

Persistent role-family defaults, execution-first native delegation, scope-level authorization, continuous WPs, exception-based owner involvement, reusable qualification and scope-specific corporate IT confirmation. Existing projects require authorized adoption. See [release notes](docs/V0.7-RELEASE.md) and [candidate evidence](docs/V0.7-CANDIDATE.md); runtime behavior and savings are not generally certified.

## Pilot rule

The synthetic pilot tested specific agent decisions. It establishes neither general superiority nor savings. Technical enforcement and runtime isolation require project-specific evidence where applicable. Promote rules only when repeated experience or high-severity evidence shows value.
