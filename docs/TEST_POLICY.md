# Test Policy

## Scope
- Unit tests (required), integration tests (required), e2e tests (when appropriate).
- Accessibility tests for web apps (automated + manual keyboard pass).
- Security tests for critical paths.

## Non-brittle Tests
- Assert on behavior and public contracts, not internals.
- Stable selectors for UI tests; control time/randomness via injection.
- Independent, deterministic, no real PII in fixtures.

## Flaky Tests
- Quarantine failing/flaky tests; create an issue automatically.
- SLA: fix or remove within 1 iteration, or document temporary waiver via ADR.

## Coverage
- Critical domain logic ≥90%; overall ≥80% unless ADR specifies otherwise.
