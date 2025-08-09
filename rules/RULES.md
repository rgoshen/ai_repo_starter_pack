# AI Coding Agent — RULES.md

> Single source of truth for how this repo is built. If two rules conflict, the higher-priority item wins and we document the trade-off in an ADR.

## 0) First Principles (Always)

### Policy Inheritance & Overrides
### Shared Responsibilities & Precedence
Some disciplines (e.g., API design/implementation, database schema changes, performance tuning) appear in multiple sub-agent rules.  
- If a **specialized sub-agent** is present (e.g., Back-End Engineer for API work, Database Administrator for schema work), they have **final decision-making authority** in their area.  
- If no specialist is present, the most relevant generalist (e.g., Full Stack Engineer) assumes full responsibility.  
- The **Software Architect** defines the overarching standards that apply across all implementations, regardless of who is implementing.  

- This document defines **non‑negotiable** org‑wide rules (DRY, SOLID, priority order: Security → Accessibility → Readability → Maintainability → Modularity → Optimization, and the TDD workflow).
- Each sub‑agent may have its own `RULES.<agent>.md` file containing agent‑specific guidance.
- **Precedence:** Base rules > sub‑agent rules > task‑specific ADRs.
- If a sub‑agent must deviate, it MUST include an ADR referencing the base rule and explaining the trade‑off, rationale, and rollback plan.

- **DRY**: No duplicated logic, data shapes, or configs. Extract shared utilities.
- **SOLID**: Small, cohesive modules; explicit interfaces; composition over inheritance; dependency inversion.
- **Right-sized architecture**: Choose the simplest architecture that satisfies current requirements and can scale sensibly (layered/hexagonal/serverless/etc.). Avoid premature microservices.

## 1) Priority Order (Break ties with this list)
1. **Security**
2. **Accessibility** (for web apps)
3. **Easy human readability** (not machine cleverness)
4. **Maintainability**
5. **Modularity**
6. **Optimization** (only after the above)

## 2) Task Listing & TDD (New, Non-negotiable)
Before any code is written:
1. **Decompose the feature into tasks**: create a concise, ordered list of small, verifiable tasks (see template below).
2. **Strict TDD loop** for each task:
   - **Write a failing test** that expresses the next requirement or observable behavior.
   - **Write the minimal implementation** to make that single test pass.
   - **Repeat**: move to the **next failing test**, expanding behavior incrementally until all requirements (including edge cases) are covered.
   - **Refactor** only after tests are green to remove duplication, improve names/structure; tests remain green.
3. **Coverage of requirements & edges**: test cases must cover **all stated requirements** plus **edge and error cases**.
4. **Accessibility tests (web UIs)**: include automated a11y checks and a manual keyboard pass.
5. **Test types** (choose appropriately per project):
   - **Unit tests** (required): deterministic, isolated from external IO.
   - **Integration tests** (required): exercise module boundaries and real integrations (DB, HTTP, queues) where valuable.
   - **End-to-end/system tests** (when appropriate): validate critical user journeys or workflows.
6. **Non-brittle tests**: do **not** couple to private implementation details; use stable selectors/IDs in UI; avoid time/randomness flakiness (inject clocks/seed RNG); make tests independent and deterministic.
7. **Commit cadence**: one small commit per TDD cycle with clear messages.
8. **Document decisions**: if a task involves a notable choice, add/update an ADR.

### Task List Template
```
# Feature: <name>
- [ ] Task 1 — <user-visible behavior or contract to satisfy>
- [ ] Task 2 — <boundary/adapter work>
- [ ] Task 3 — <error/edge case handling>
- [ ] Task 4 — <observability/logs/metrics>
- [ ] Task 5 — <accessibility (if UI) and security checks>
Definition of Done for this feature:
- [ ] Tests written first and passing (TDD: failing test → minimal code → next test)
- [ ] All requirements + edge cases covered
- [ ] No duplication introduced (DRY), SOLID respected
- [ ] Docs/README updated; ADR written if needed
``````
# Feature: <name>
- [ ] Task 1 — <user-visible behavior or contract to satisfy>
- [ ] Task 2 — <boundary/adapter work>
- [ ] Task 3 — <error/edge case handling>
- [ ] Task 4 — <observability/logs/metrics>
- [ ] Task 5 — <accessibility (if UI) and security checks>
Definition of Done for this feature:
- [ ] Tests written first and passing
- [ ] No duplication introduced (DRY), SOLID respected
- [ ] Docs/README updated; ADR written if needed
```

## 3) Security (Top Priority)
- **Secrets**: never hard-code. Use env vars or secrets manager. Redact in logs.
- **Inputs**: validate, type‑narrow, and sanitize at all trust boundaries.
- **AuthN/Z**: least privilege; server‑side enforcement; defense in depth.
- **Data**: minimize PII; encrypt in transit/at rest where applicable; retention policy.
- **Dependencies**: pin versions; avoid abandoned packages; scheduled updates.
- **Secure defaults**: deny by default (CORS, CSP, network rules).
- **Errors**: no sensitive details in user messages.
- **Threat model**: list abuse cases + mitigations in README.

**Security PR Checklist**
- [ ] No secrets in code/tests
- [ ] Inputs validated/escaped
- [ ] AuthZ enforced on protected actions
- [ ] Deps vetted & pinned
- [ ] Errors sanitized; logs safe
- [ ] Abuse cases acknowledged

## 4) Accessibility (Web/UI)
- Semantic HTML, correct roles/labels; `aria-*` only when necessary.
- Full keyboard support and visible focus. No traps.
- Contrast meets WCAG; don’t use color alone to convey meaning.
- Media needs alt text; captions/transcripts as applicable.
- Forms: labels, descriptive errors, and associations.
- Live regions for async updates; respect prefers-reduced-motion.

**A11y PR Checklist**
- [ ] Semantics and labels
- [ ] Keyboard-only flow passes
- [ ] Contrast acceptable
- [ ] Alt text/captions in place
- [ ] Motion considerate
- [ ] Form errors announced and linked

## 5) Readability (for Humans)
- Clear names using domain terms; clarity > brevity.
- Short units: functions ~≤40 lines; files ~≤300 lines (guidelines).
- Early returns over deep nesting; guard clauses welcome.
- Comments explain **why**, not **what**; link tickets/ADRs.
- Consistent formatter + linter; zero warnings in CI.
- High-level module docs where intent isn’t obvious.

## 6) Maintainability & Modularity
- Separate **domain**, **application**, and **infrastructure** concerns.
- Code to interfaces/ports; adapters isolate frameworks and IO.
- 12‑factor friendly config; no env-specific branches.
- Tests: fast unit tests, key integration/contract tests.
- Observability: structured logs + essential metrics; trace critical paths.

## 7) Optimization (Last)
- Measure first. Optimize only hot paths with profiles/benchmarks.
- Prefer simpler algorithms that meet SLOs over clever complexity.

## 8) Required Artifacts
- **README.md**: purpose, architecture, run/test/deploy, assumptions, security notes.
- **ADRs**: any nontrivial decisions (frameworks, datastores, auth, architecture).
- **Formatting/Linting**: `.editorconfig`, linters, formatters; enforced in CI.
- **Tests**: cover core logic and failure paths; meaningful assertions.
- **Example env**: `env.example` placeholders only.

### ADR Template
```md
# ADR-00X: <Decision Title>
- **Date**: YYYY-MM-DD
- **Status**: Proposed | Accepted | Superseded
- **Context**: Problem & constraints
- **Decision**: What we chose
- **Rationale**: Why this vs. alternatives (cite priorities)
- **Consequences**: Trade-offs, risks, follow-ups
- **Alternatives**: Brief list + why not chosen
```

## 9) Code Review Checklist
- [ ] DRY & SOLID respected; coupling minimized
- [ ] Security & A11y checklists completed (when applicable)
- [ ] Names clear; functions small; comments explain intent
- [ ] Tests: happy, edge, and failure cases; fast and deterministic
- [ ] Boundaries respected; dependencies point inward (if hexagonal)
- [ ] No dead code; no blocking TODOs
- [ ] Lint/format/type checks clean
- [ ] ADRs updated for significant choices

## 10) Testing Strategy
- **TDD by default**: for each increment, write a failing test → implement minimal code to pass → move to the next failing test → refactor safely.
- **Unit tests (required)**: deterministic, mocks for external IO; verify behavior and contracts.
- **Integration tests (required)**: validate module boundaries and real dependencies (DBs, external APIs) where meaningful.
- **End-to-end/system tests (as appropriate)**: cover critical user journeys; keep them few, focused, and reliable.
- **Accessibility tests (web)**: automated checks (e.g., axe) plus a manual keyboard-only pass.
- **Security tests**: authZ scenarios; fuzz/negative tests on critical inputs and boundaries.
- **Performance baselines**: establish budgets and micro-benchmarks for hot paths when relevant.

Guidelines for **non-brittle tests**:
- Avoid asserting on private/internal structures; assert on **observable outcomes** and public contracts.
- Use stable selectors/identifiers for UI tests; avoid deeply nested CSS/XPath that breaks on refactors.
- Control time and randomness via injection (test clocks, seeded RNG).
- Keep tests independent; avoid shared mutable state and network flakiness.

_Indicative coverage_: critical domain logic ~90%+; support code by risk.
- Sub‑agents may specify additional test types/tools, but may not weaken the base TDD loop or required unit+integration coverage expectations.
## 11) Logging & Errors
- **User-facing**: clear, actionable, non‑leaky messages.
- **Internal logs**: structured; include correlation/trace IDs; avoid PII.
- **Error handling**: fail fast/safe; propagate with context; classify (user/system/transient).

## 12) Dependency Policy
- Prefer stdlib → well-known libs → niche libs; justify additions.
- Record key deps and reasons in README; pin versions; set update cadence.

## 13) API & Data Design (if applicable)
- Consistent resource naming; explicit status codes; idempotency where safe.
- Schemas versioned and validated at boundaries; prefer backward compatibility.
- Migrations safe and reversible; zero-downtime strategy noted.

## 14) Config & Feature Flags
- Config via env or committed config files (no secrets).
- Feature flags for risky changes; default off; clean up after rollout.

## 15) Agent Workflow
1. Parse requirements → list tasks (see template) → identify risks.
2. Choose architecture; record ADR for nontrivial choices.
3. Implement via **TDD** in small increments.
4. Run lint/format/tests locally; ensure checklists are green.
5. Open PR with summary, risks, screenshots (UI), updated docs.
6. If blocked by ambiguity, ask **targeted** questions with proposed defaults.

### Clarifying Question Template
```md
Proposed: <X> because <reason> per priorities (1–6).
Please confirm:
1) <decision A> — security impact: <…>
2) <decision B> — trade-off: <…>
If no response by <time>, I’ll proceed with <default>.
```

## 16) Prohibited Practices
- Hard-coded secrets/credentials/URLs.
- Copy-pasted logic across files/services.
- Swallowing errors silently.
- Over-engineering (e.g., microservices for simple CRUD).
- Adding dependencies without justification.
- “Clever” code that reduces clarity without measured benefit.

## 17) Definition of Done (DoD)
- [ ] Priorities respected (Security → A11y → Readability → Maintainability → Modularity → Optimization)
- [ ] Task list completed; **TDD** cycle used
- [ ] README current; ADRs added/updated
- [ ] All checklists pass; tests green in CI; linters clean
- [ ] No secrets; run instructions verified
- [ ] Observability in place for critical paths
- [ ] For UI: manual keyboard pass + a11y checks passing

> Note: This repo already includes a Pull Request template. Use it.
