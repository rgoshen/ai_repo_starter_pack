# Vertical Slice Development Playbook

> This guide applies when implementing a feature end-to-end across the front-end and back-end.  
> All base rules and relevant sub-agent rules apply (`RULES.frontend.md`, `RULES.backend.md`).

## 1. Planning & Task Listing
- Break the feature into **small, testable tasks** covering:
  - **Back-End**: API contract updates, business logic, persistence.
  - **Front-End**: UI components, state management, API integration, accessibility.
- Document **requirements + edge cases**.
- Identify **dependencies** (auth, API endpoints, database migrations, feature flags).
- Create/update **API specification** (OpenAPI, GraphQL schema, `.proto` files) **before coding**.
- If SEO or accessibility applies, add those tasks explicitly.

## 2. TDD Workflow
Follow **Red → Green → Refactor** for each task:
1. **Write a failing test** (unit/integration/e2e).
2. **Implement minimal code** to pass it.
3. **Refactor** while keeping tests green.
4. Repeat until all requirements and edge cases are covered.

## 3. Development Flow
1. **Back-End first**:  
   - Update API spec.
   - Write integration tests for endpoints.
   - Implement service logic, DB changes, security checks.
   - Verify contract tests pass.
2. **Front-End next**:  
   - Integrate API in UI.
   - Build components using semantic HTML and accessible patterns.
   - Implement styling and responsive design.
   - Run accessibility checks.
3. **End-to-End validation**:  
   - Test full user flow (UI → API → DB).
   - Verify performance targets (Core Web Vitals, API latency).

## 4. Security & Accessibility
- Enforce OWASP API Security Top 10 and WCAG 2.1 AA.
- Run automated security scans and a11y tools (axe-core, Lighthouse).
- Manual keyboard navigation and screen reader pass for UI.
- Input validation on both client and server.
- Remove sensitive info from logs.

## 5. SEO (for public-facing features)
- Ensure `<title>`, `<meta>` descriptions, canonical tags, and structured data.
- Maintain proper heading structure and descriptive link text.
- Optimize Core Web Vitals and image loading.

## 6. Pre-PR Checklist
- [ ] All tests passing (unit, integration, e2e).
- [ ] API spec updated and committed.
- [ ] Accessibility checks passed.
- [ ] SEO checks (if public).
- [ ] Code reviewed for DRY, SOLID, maintainability.
- [ ] ADR written if decisions deviate from base or sub-agent rules.
