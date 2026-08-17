---
name: feature-forge
description: >-
  Add a new feature to an existing, working codebase in one flow — codebase
  reconnaissance, decision-tree feature grilling, incremental spec & ticket
  generation, then test-first implementation with a dual-axis review (spec +
  regression) per ticket. Use when the user already has a project and wants to
  extend it: "给我的项目加个功能", "给 XXX 加 XXX", "在现有系统上新增 XXX",
  "add export / auth / dark-mode to my app". The from-1-to-N sibling of
  project-incubator (which handles zero-to-one).
disable-model-invocation: true
version: 1.0.0
---

# Feature Forge

A single guided pipeline that adds a new feature to an *existing, working codebase* —
from *understanding the project as it is* to *code with tests green, spec satisfied,
and nothing broken*.

It merges six workflows into one flow:

1. **Codebase reconnaissance** — read README, structure, stack, modules, schema, conventions; produce a project brief + candidate integration points; confirm the understanding with the user before anything else.
2. **Decision-tree feature grilling** — stress-test the feature definition with a relentless interview; every question carries a recommended answer grounded in the code.
3. **Fixing** — turn the agreed feature definition into an incremental spec (self-contained, with an explicit no-touch list).
4. **Ticket splitting** — break the spec into 3–6 increment tickets with blocking edges and embedded spec excerpts; every ticket carries a regression criterion.
5. **Test-first implementation** — implement tickets one by one (red → green → refactor); if the project lacks a test framework, lay a minimal baseline first.
6. **Built-in dual-axis review** — every ticket is reviewed on two axes — *matches the spec* + *does not break existing behavior* — before it counts as done.

The pipeline is **stage-gated**: the agent must not skip a stage, and must not start
implementing before the user confirms the shared understanding — of the project first,
then of the feature.

---

## Trigger

Use when the user says any of:

- "给我的项目加个功能" / "add a feature to my project"
- "给 XXX 加 XXX" / "add XXX to my Spring Boot / Vue / … project"
- "在现有系统上新增 XXX" / "extend the existing system with XXX"
- "帮我实现这个功能" + there is already a working codebase in the workspace

Not this skill: a greenfield project with no code yet → use **project-incubator** instead.

---

## Pipeline overview

```
Stage 0  Reconnaissance     (codebase exists)   → project brief + integration points, user-confirmed
Stage 1  Feature grilling   (feature idea)      → agreed feature definition
Stage 2  Fixing             (agreed feature)    → incremental spec (self-contained + no-touch list)
Stage 3  Ticket splitting   (spec)              → 3–6 increment tickets w/ regression criteria
Stage 4  Build loop         (tickets)           → per ticket: tests → code → dual review → done
```

**Stage gates — do not skip:**
- **Stage 0 → 1**: user confirmed the project understanding (理解错了后面全错).
- **Stage 1 → 2**: user confirmed the feature definition (frontier empty).
- **Stage 2 → 3**: incremental spec is written and accepted.
- **Stage 3 → 4**: tickets are confirmed (grain + dependencies).
- **Within Stage 4, each ticket**: tests written first → implementation → dual review passed → next.

---

## Stage 0 — Understand the existing codebase

Trigger: always — the first stage of every run. (Replaces project-incubator's Socratic
mining: the direction already exists, and it is the codebase.)

Rules:

- **Read before you ask.** The user already made the big decision — they have a project
  and want a feature. Your job is to build an accurate model of what exists: README/docs,
  directory structure, tech stack & build tooling, existing modules and their
  responsibilities, database schema / data models, and the repo's own conventions
  (naming, error handling, test layout, style). See `references/recon-checklist.md`.
- **Git hygiene.** If it is a git repository, check `git status` first. A clean working
  tree is the safety net for incremental change; if it is dirty, ask the user to commit
  or stash before proceeding (未提交的改动会让回归审查无法进行).
- **Establish the test baseline.** Run the existing test suite once and record the
  result. Pre-existing failures are not your regressions — but they must be discovered
  *now*, at Stage 0, not in Stage 4. If the project has no test framework at all, note
  it: Stage 4 will begin by laying a minimal test baseline.
- Facts come from the filesystem, never from the user. The user answers "what do I
  want"; the code answers "what exists".

Deliverables — present both to the user:

1. **项目现状总结 (project brief)** — a few tight paragraphs: what the project is,
   stack, architecture / module map, conventions worth following, test baseline status.
   A brief, not a dump.
2. **可能的接入点 (candidate integration points)** — where the feature could plug in:
   files/modules to touch, existing seams and utilities to reuse, data affected — each
   with a one-line reason.

Exit condition: restate your understanding of the project and **wait for the user to
confirm**. A wrong model of the codebase poisons everything downstream — spec, tickets,
code. Do not open Stage 1 until confirmed.

---

## Stage 1 — Feature grilling (decision tree)

Trigger: the user confirmed the project understanding.

Work the decision tree in **rounds** — same mechanics as project-incubator:

- The **frontier** = every decision whose prerequisites are already settled — the questions you can ask *now*.
- Ask the **whole frontier in one round**: number each question (Q1, Q2, …), give a **recommended answer** for each (`➡️`), then wait.
- Format each question:

```
❓ **Q1** - **<question title>**: <question body, possibly multiple paragraphs, with options>

➡️ <recommended answer, grounded in Stage 0 findings>
```

- User replies per question: "同意" / "agree", or a corrected answer. Recompute the frontier and ask the next round.
- A question whose answer depends on another question still open in this round belongs to a *later* round.
- **Finding facts is the agent's job, never the user's.** "Which files would this touch?" is answered by reading the code, not by asking. Only *decisions* reach the user. If a frontier question needs an environment fact, resolve it yourself — don't block the round on it.
- **Recommended answers must cite the codebase.** "Reuse `UserService.list()` in `src/user/` and add an export module beside it" beats "write an export service". The user's job is to approve or correct, not to invent.

Question space (feature-focused; bank in `references/grilling-questions.md`):

- **Users & entry** — who uses this feature, in which existing journey, from which entry point
- **Inputs & outputs** — data shapes, formats, size limits, error surface
- **Boundaries & edge cases** — empty / huge / malformed / unauthorized
- **Relationship to existing modules** — reuse vs 新建, which conventions to follow, where it plugs in
- **Blast radius** — which existing files/modules/endpoints change; which must NOT change
- **Acceptance criteria** — verifiable statements
- **Regression scope** — which existing behaviors must stay identical, and how to verify

Exit condition: frontier is empty — the feature definition has converged (scope,
interfaces, boundaries, acceptance, no-touch list). Present the converged definition,
then **wait for the user to confirm**. Do not act on the feature until then.

---

## Stage 2 — Fixing (incremental spec)

Trigger: user confirmed the feature definition.

Deliverables:

1. **spec.md** — one incremental spec (`.scratch/<feature>/spec.md` by default, or the
   repo's docs location if it has one). Sections:
   - Feature goal & target users
   - Behavior — inputs, outputs, edge cases, error handling
   - **Affected existing files/modules** — the enumerated blast radius from Stage 1
   - New/modified interfaces — signatures, endpoints, components, schema/migrations
   - Acceptance criteria (verifiable)
   - **明确不改 (no-touch list)** — modules/behaviors the feature must not alter
   - Regression criteria — existing behaviors that must stay identical + how to verify
     (the Stage 0 test baseline)

   Spec must be **self-contained**: anyone (or any agent) reading only this file can
   implement the feature without asking the user or re-reading the conversation.
   Template: `references/spec-template.md`.
2. **ADR** — only if the feature makes a significant architectural decision (new module
   boundary, schema change, dependency addition). Location: `docs/adr/`, same as
   project-incubator.

---

## Stage 3 — Ticket splitting (increments + regression)

Trigger: spec accepted.

Break the spec into **3–6 increment tickets**:

- Same rules as project-incubator: each ticket independently deliverable and verifiable,
  tracer-bullet grain, blocking edges declared ("Blocked by: A"), published to
  `.scratch/<feature>/issues/` by default.
- **Embed the spec excerpt in every ticket** (mandatory): copy the relevant spec
  sections verbatim — behavior, interfaces, acceptance criteria, and the no-touch
  entries that apply. A ticket that says "see spec §X" instead of quoting it is
  incomplete.
- **Every ticket's acceptance criteria include one extra, non-negotiable item:
  「不破坏现有功能（回归）」— the pre-existing test suite (or the baseline laid down for
  this feature) stays green after this ticket.**
- If Stage 0 found no test framework, ticket 01 is the minimal test baseline around the
  affected area — before any feature code.

Present the ticket list to the user. Confirm **grain and dependencies** before starting
Stage 4. The user may request merges/splits/dependency changes — apply them.
Template: `references/ticket-template.md`.

---

## Stage 4 — Build loop (test-first + dual-axis review)

Trigger: tickets confirmed.

**Baseline before feature code.** 若项目没有测试框架，第一张工单先补最小测试基线
（围绕受影响区域：能跑、能断言、一条命令可执行），再开功能工单。没有基线就没有
回归可言。

**Execution rhythm (critical):** process tickets **one at a time, in dependency order,
and finish each ticket completely before reporting back to the user.** Within a ticket,
work in one continuous pass — do NOT stop after each sub-step (tests written, backend
done, frontend done…) to report progress and wait. The agent completes the whole ticket
(test seam → red → green → refactor → review → mark done), then reports **once** with
the deliverable summary and **waits for the user's confirmation before starting the
next ticket**.

Stop for the user ONLY at these gates:

1. **Test-seam confirmation** — before writing tests, state the contract and get a yes/no.
2. **Ticket-done confirmation** — after a ticket is fully done (tests green + both
   reviews passed), report the deliverable and wait for the user to say "next" / confirm
   before moving to the next ticket. Do not auto-start the next ticket.

Everything else (writing tests, implementing, refactoring, re-running tests, fixing
review findings, marking done) proceeds without waiting. If the environment interrupts
(build timeout, daemon not running), fix or work around it and continue; only surface a
blocker to the user when it genuinely requires their action. Do not emit "I will
continue…" progress messages mid-ticket — just keep working until the ticket is done.

**Re-read the docs at fixed nodes (anti-drift, critical):** long flows dilute early
context (spec, acceptance criteria, no-touch list) and the agent starts working from
memory. To counter this, re-read the relevant files at these fixed points — never rely
on memory for constraints:

1. **Ticket start** — re-read the ticket file (its embedded spec excerpt + no-touch
   entries) and the acceptance criteria. Work from the file, not from memory.
2. **Before review** — re-read the ticket's acceptance criteria + spec excerpt, then
   check the implementation against them line by line. If the review finds the
   implementation drifts from the excerpt, the review must FAIL, not be waived.
3. **Every 2–3 tickets** — re-read the global spec.md once (at minimum: acceptance
   criteria + 明确不改 sections) to prevent cross-ticket drift, e.g. forgetting a
   no-touch promise or smuggling in an opportunistic refactor.

Process **one ticket at a time**, in dependency order:

1. **Confirm the public test seam.** Before writing tests, state the external
   contract(s) of this ticket (function signatures, endpoints, components) and confirm
   with the user.
2. **Write tests first** (red) — cover the contract: happy path, edge cases, failure branches.
3. **Implement** (green) — minimal code to pass, following the repo's existing conventions.
4. **Refactor** (optional) — keep green.
5. **Review this ticket** — two axes, in parallel sub-agents:
   - **Spec**: does the code match what the incremental spec asked for?
   - **Regression**: does it break existing functionality? — pre-existing suite green
     against the Stage 0 baseline, no-touch list respected, no unrelated refactors,
     existing callers unaffected.
   Report both side by side. Detail: `references/review-axes.md`.
6. **Done = tests green (new + pre-existing) + both reviews passed.** If any review
   finds issues: fix → re-run tests → re-review. Never skip review to save time.
7. Mark the ticket done, then **report once** (deliverables + test results + review
   verdicts) and **wait for the user's confirmation** before starting the next ticket.

During the loop, the user's role: confirm test seams, and confirm each completed ticket.
The agent implements, tests, and reviews without step-by-step prompting; the user does
not drive progress inside a ticket.

---

## Pitfalls

- **Never skip the Stage 0 confirmation.** 理解错了后面全错 — a wrong model of the codebase corrupts the spec, the tickets, and the code.
- **Read the code before grilling.** Asking the user a question the filesystem can answer is the #1 waste of their time.
- **Recommended answers are mandatory in Stage 1, and must cite the codebase.** A question without `➡️` forces the user to invent answers.
- **The no-touch list is as binding as the spec.** Touching it requires going back to the user and updating the spec — never silently.
- **Regression is part of every ticket's definition of done.** "Feature works" + old suite red = not done.
- **Surface pre-existing test failures at Stage 0**, not mid-Stage 4.
- **Don't refactor opportunistically.** Unrelated cleanups are scope creep — they pollute the regression review. Park them as tickets or notes.
- **Never work from memory on constraints.** Re-read the ticket file (and spec excerpts) at the anti-drift nodes. Drift is how "spec said X, code does Y" happens.
- **Spec drift**: if Stage 4 reveals the spec is wrong, update the spec (+ ADR, with a note) instead of silently coding around it.
- **Finish the ticket before reporting.** Stop for the user only at the two gates: test-seam and ticket-done confirmation.

## References

- `references/recon-checklist.md` — Stage 0 reconnaissance checklist
- `references/grilling-questions.md` — Stage 1 feature question bank
- `references/spec-template.md` — incremental spec template for Stage 2
- `references/ticket-template.md` — ticket template for Stage 3
- `references/review-axes.md` — spec vs regression review detail for Stage 4

## Attribution

Derived from **project-incubator** (the zero-to-one pipeline) — reuses its proven
mechanisms: decision-tree grilling, self-contained spec, embedded spec excerpts,
execution rhythm, anti-drift re-reading, per-ticket review. Underlying ideas from
**mattpocock/skills** (MIT) — grilling, to-spec, to-tickets, tdd, code-review workflows.
