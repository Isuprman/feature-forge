# Stage 0 — Reconnaissance Checklist

Read in this rough order; skip what doesn't apply. The goal is an accurate *model* of
what exists — not an exhaustive dump. Go deep where the feature will land, broad elsewhere.

## 1. What the project claims to be

- README / docs / manifest description — one paragraph: what is this, for whom
- Entry points: main(), bootstrap, index route — where execution starts

## 2. Structure & stack

- Directory tree (top 2–3 levels)
- Languages, frameworks, build tooling, dependency manifest (package.json / pom.xml / requirements.txt / go.mod …)
- How it runs: build / dev / test commands (README, scripts, Makefile, CI config)

## 3. Existing modules — where the feature could land

- Module map: what each top-level module does, its public surface
- Existing seams: util modules, service layer, plugin/extension points, DI registrations, middleware chains
- Things the new feature should *reuse* instead of rebuilding (exporters, auth, validation, logging, style tokens)

## 4. Data

- Database schema / migrations / ORM entities (if any)
- Key domain objects and where they live

## 5. Conventions — the rules the repo already follows

- Naming, file layout, error-handling style, lint / formatter config
- Test layout: framework, location, how to run, current pass/fail state

## 6. Git & baseline

- `git status` — clean tree? If dirty → ask the user to commit or stash first（未提交的改动会让回归审查无法进行）
- Run the existing test suite once → record the baseline (how to run, pass/fail, known failures)
- No test framework at all? Note it — Stage 4 ticket 01 will lay a minimal baseline before any feature code

## Deliverables

1. **项目现状总结 (project brief)** — tight paragraphs: what / stack / architecture /
   conventions / test baseline. A brief, not a dump.
2. **可能的接入点 (candidate integration points)** — files/modules to touch, seams and
   utilities to reuse, data affected — each with a one-line reason.

## Exit

Restate the understanding to the user, show both deliverables, and **wait for
confirmation**. 理解错了后面全错。No Stage 1 until confirmed.
