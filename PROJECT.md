# Project Definition

> **Project Starter Development Kit template revision: v0.7 (Development Candidate).** Apply AGENTS.md autonomous execution rules within the owner-approved envelope. Project-specific controls and acceptance still apply; see candidate notes for qualification limits.
> This file is the **engineering source of truth** for the project.  
> Keep it concise. Add detail only when it improves decisions, implementation, verification, or operation.

## 1. Problem

Describe the real problem in operational terms.

- What is happening today?
- Who is affected?
- Why does it matter?
- What happens if nothing is changed?

**Problem statement:**

> [Write the problem here.]

## 2. Desired Outcome / Success Criteria

Describe the improvement the project is expected to create. Prefer observable or measurable outcomes where practical.

- [ ] [Success criterion 1]
- [ ] [Success criterion 2]

## 3. Users / Stakeholders

Who uses, owns, depends on, approves, or maintains the solution?

- **Primary user(s):** [ ]
- **Owner:** [ ]
- **Other stakeholders:** [ ]

## 4. Constraints

Record constraints that materially affect the solution.

Examples: environment, network, device, security, platform, budget, time, regulations, available skills, external systems.

Before costly architecture/integration decisions, resolve material target context: platform/runtime, access and security policy, dependencies/install constraints, operator/maintenance workflow, data location, update and recovery needs. Record only relevant constraints; surface unresolved blockers before committing to the affected design.

- [Constraint 1]
- [Constraint 2]

**Material authority and trust constraints — when applicable:** specify approved data classes/destinations, AI provider and exact model/variant or explicitly authorized alternatives, tool/skill/plugin/MCP and agent permissions, required enforcement, and relevant versions/configuration. Record unknowns and restrictions before protected processing; no provider or permission substitution by inference. Reference the persistent defaults in AGENTS §2 and only project-specific overrides/actual bindings; record corporate IT scope confirmation once when provided, without redundant reconfirmation. Reference policy/approved records; do not copy credentials or sensitive material here.

**Execution boundary — when material:** reference the selected runner/profile, approved scope and data, runtime/dependency/configuration identity, required capability and denial evidence, preflight/requalification triggers, approved evidence transfer and known limitations/residual-risk decision. Use existing records; no runner manifest required for ordinary low-risk work.

## 5. Assumptions / Unknowns

State assumptions explicitly. Unknowns that could materially change the design should be resolved before or during DESIGN.

### Assumptions
- [Assumption]

### Important unknowns
- [Unknown]

## 6. Scope

### In Scope
- [ ] [Required capability]

### Out of Scope
- [ ] [Explicitly excluded capability]

Do not move an out-of-scope item into the current baseline without an explicit decision.

**Resource-aware work contract — use the prompt or existing records, no extra file.** Record or reference the following as applicable. The owner can authorize the whole development scope once. Work packages are planning/checkpoint units, not repeated owner gates unless explicitly designated:

- **Work:** goal, accepted base, work packages, scope/exclusions, constraints, acceptance criteria and required verification.
- **Authority:** allowed actions (including local commit, remote push, CI and integration where authorized), autonomous decisions, necessary role capabilities and writer ownership; reference §4 and AGENTS §2 for defaults, binding, overrides, fallback, data and workspace boundaries. Delegate substantive execution with working tools wherever appropriate.
- **Resources:** time, usage, concurrency and spend limits, available measurements and approved response to low allowance. Default: no extra spend.
- **Stops:** identify prohibited actions, mandatory gates and material decisions requiring owner involvement. Continue eligible work, including later WPs, independently of blocked work where safe; stop the affected action at its boundary. No repeat authorization for already authorized tasks; no accepted-branch merge/release/deploy by inference. See AGENTS §§1–3, 6.

## 7. Solution / Design

Describe the chosen approach at the level needed to build it correctly.

Include only what is useful, for example:

- User/process flow
- System components
- Data flow, domain concepts/units and system boundaries when material
- Trading logic
- Interfaces/integrations
- Key technical choices
- Prototype or mock-up references

**Chosen approach:**

> [Describe the solution here.]

### UI/UX interaction baseline — when applicable

Use this subsection for **user-facing web apps or other UI-heavy products** where late interface changes would create meaningful rework. Delete it when not applicable.

Before substantial backend/database/authentication/infrastructure integration:

- [ ] A lightweight working prototype/preview exists using representative mock data.
- [ ] Important user flows and realistic states have been exercised (e.g., empty, keyboard open, long content, Back navigation when relevant).
- [ ] Information hierarchy, layout, wording, actions, navigation, and responsive behavior have been refined on representative target devices/viewports.
- [ ] Material UI/UX decisions have been accepted by the owner/user.
- [ ] The accepted prototype/baseline is referenced below.

**Accepted UI/UX baseline / prototype reference:**

> [Link, branch, preview, screenshot set, or short description]

This is not a requirement for pixel-perfect styling before coding. It is a checkpoint to avoid expensive integration while the fundamental interaction model is still changing.

If integration is genuinely required to resolve a material UI/UX uncertainty, document that exception instead of forcing an artificial prototype-only decision.

### Data lifecycle — only when persistent data matters

Briefly capture authoritative data source, ownership/access, storage, delete/uninstall/reset behavior, preservation during update/migration, backup/restore and software/data rollback compatibility as applicable. Address duplicate operations and concurrent changes where consequential. Delete this subsection if data-loss risk is immaterial. No formal matrix is required.

**Relevant data and lifecycle decisions:** [ ]

### Optional version and user feedback — when selected

For multi-user apps, choose version/build display source, optional release notes and accessible feedback channel. Reference deployed artifact identity, version attribution where practical, approved data destination, privacy/retention and triage owner. Verify on target, exclude secrets/unnecessary personal data, keep feedback proposed until approved; reuse existing channels if adequate. Delete if not selected.

### Alternatives / Trade-offs considered

| Option | Benefit | Cost / Risk | Decision |
|---|---|---|---|
| [Option] | [ ] | [ ] | [Choose / Reject] |

Use this table only when alternatives are material. Delete it if unnecessary.

## 8. Requirements

Write requirements that are necessary for the current baseline.

### Functional
- **R1:** [Requirement]

### Non-functional
Add only requirements that matter for this project, such as performance, reliability, security, usability, compatibility, maintainability, or operational constraints.

- **N1:** [Requirement]

## 9. Acceptance Criteria

Acceptance criteria define what evidence is required to consider the baseline correct.

- **AC1:** [Given/when/then or clear pass/fail criterion]
- **AC2:** [Criterion]

For each required AC, reference the authority, tested candidate and result or reason per AGENTS §7 (PASS / FAIL / BLOCKED / NOT TESTED / OUT OF SCOPE). Link original failures, correction decisions, subsequent attempts and regression evidence. Reference independent expected results/inputs for consequential logic and comparable workload conditions if material. Unmet required checks block applicable real-use authority.

## 10. Important Risks

Focus on consequences, not paperwork. Ask: **What happens if this is wrong?**

| Risk | Consequence | Control / Mitigation | Verification |
|---|---|---|---|
| [Risk] | [Impact] | [Control] | [Evidence] |

Delete the table if the project has no material risks worth tracking.

## 11. Definition of Done

Use the Ready to Release checklist below and any project-specific criteria/authority. Record separate development closure if release or operational gates remain open; it does not authorize real use. Add specific checks only when justified, subject to applicable requirements and approval.

## 12. Current Baseline

**Baseline:** v0.1  
**Status:** Draft / Ready to Build / Building / Verifying / Ready to Release / Operating / Closed

When statuses materially differ, distinguish engineering acceptance, deployment (reported/verified), development closure, operational acceptance and formal release. Record authority, evidence, outstanding required gates, authorized use scope and follow-up; do not infer a pass or permission from closure.

Summarize exactly what this baseline intends to deliver:

> [Baseline summary]

A baseline may change. Changes must be visible and deliberate rather than silently changing requirements during implementation.

**Git / collaboration — when applicable:** record or reference expected repository/target, approved base/ref, development branch, scoped writers and integration owner, pre/postflight evidence, authorized commit/push/integration/merge boundaries and unresolved checks. Parallel writers need separate writable directories and refs; keep a consistent review snapshot. See `AGENTS.md` for rules; no extra worktree or record for read-only work.

**Candidate/artifact and handover — when applicable:** Record exact source and delivered artifact identity, verification scope, trusted delivery, approved storage/retention (including expiry and recoverability), operator/maintenance ownership, and promotion/update/rollback conditions. Reuse the frozen artifact only where compatible; do not overwrite it. Record material operational follow-up and feedback decisions here or link to existing records.

**Continuity checkpoint — when useful:** use stable IDs to link the authoritative backlog, PENDING SYNC or VERIFIED SYNC status, accepted scope/base, candidate, AC and results (§9), allowed data (§4), decisions and unresolved authority. Note completed/pending work and checks, open gates and next authorized action. Verify before resuming and mark unknowns. No extra required file or fixed sync cadence.

**Owner summary:** in the existing record or handover, answer **Done?** (outcome, candidate and what the evidence covers), **Need Owner?** (next decision, if any) and **Risk?** (remaining risks, limitations and pending gates). Distinguish acceptance by each authority.

## 13. Important Decisions

Record only decisions that would be costly or confusing to rediscover later.

| ID | Decision | Reason | Date |
|---|---|---|---|
| D-001 | [Decision] | [Reason] | YYYY-MM-DD |

Delete this section if there are no important decisions yet.

## 14. Change History

| Version | Change | Reason | Date |
|---|---|---|---|
| v0.1 | Initial baseline | Project start | YYYY-MM-DD |

---

# Decision Gates

## Ready to Build

Implementation may start when there is enough clarity to avoid coding from guesses:

- [ ] Problem and desired outcome are understood.
- [ ] Scope and out of scope are clear enough.
- [ ] Material constraints and assumptions are known, including target context that affects design.
- [ ] Design direction is sufficient for implementation.
- [ ] Acceptance criteria exist.
- [ ] Material risks have been considered.
- [ ] Work authority and any required provider/tool/workspace boundaries are clear and established before the affected operation.
- [ ] For UI-heavy products where interface decisions drive implementation, the important user flows have an accepted UI/UX interaction baseline from a representative prototype/preview.

## Ready to Release

Release may proceed when:

- [ ] Acceptance criteria pass with appropriate evidence.
- [ ] No known critical defect remains.
- [ ] Material risks are controlled appropriately.
- [ ] The target environment has been verified independently of compile/CI where runtime behavior matters.
- [ ] Material deferred or unverified tests and residual risks are visible to the owner.
- [ ] Recovery/fallback exists where justified by risk.
- [ ] The owner/user and applicable IT/data/security authorities accept the result.

Unmet required criteria or mandatory gates block the applicable authorization. Only non-blocking follow-up may be deferred with the responsible authority's approval; never waive applicable safety/security/policy requirements or relabel an untested check as PASS. Development closure alone is not a release decision.

---

# Lifecycle Reminder

```text
DEFINE → DESIGN → BUILD → VERIFY → OPERATE → LEARN
```

**DEFINE:** Understand the problem and outcome.  
**DESIGN:** Choose scope, trade-offs, solution, and evidence. For UI-heavy products, refine the important interaction/UI baseline before costly integration.  
**BUILD:** Implement the simplest sufficient accepted baseline.  
**VERIFY:** Prove correctness with evidence appropriate to risk.  
**OPERATE:** Use, maintain, detect failure, and recover as needed.  
**LEARN:** Check whether the original problem improved and retain useful lessons.
