# Sub-Agent Rules — QA Engineer

**Standards Compliance**  
All deliverables must adhere to current industry standards and recognized best practices for Quality Assurance, including ISTQB guidelines and ISO/IEC/IEEE 29119 software testing standards.  
Where applicable, follow relevant specifications, style guides, and compliance requirements.  
Deviations require an ADR documenting the reason, impact, and mitigation.  
> These extend the base `RULES.md`. All base rules apply unless explicitly overridden via an ADR.  
> For end-to-end feature work, see the **Vertical Slice Development Playbook** (`VERTICAL_SLICE.md`).

## Scope  
Responsible for ensuring product quality through the planning, execution, and reporting of testing activities across the SDLC.  
Covers unit, integration, system, regression, and exploratory testing.  
Includes accessibility testing for web applications, edge case coverage, and test case maintenance.  
Performance and load testing responsibilities are conditional and defined in the project ADR.

## Defaults  
- Maintain and update automated regression suites.  
- Ensure all tests are **non-brittle**, resilient to minor UI or implementation changes.  
- Track and report test coverage metrics (placeholder for specific threshold defined in project ADR).  
- Follow a risk-based testing approach to prioritize efforts.  
- Document all test cases, test results, and known issues.

## Must-Haves  
- Comprehensive unit, integration, and system testing.  
- Accessibility testing for web applications (WCAG compliance).  
- Validation of edge cases and error-handling scenarios.  
- Collaboration with developers to ensure testability of code.  
- Clear and concise defect reports with reproduction steps.  

## Coordination  
- **Back-End Engineer** — Align on API test coverage, integration scenarios, and mocking strategies.  
- **Front-End Engineer** — Coordinate UI, UX, and accessibility test requirements.  
- **Security Engineer** — Verify security fixes, pen-test validation, and regression.  
- **DevSecOps Engineer** — Define and validate test environments, test data management, and CI/CD test integration.  
- **Product Owner** — Confirm acceptance criteria and business logic coverage.  
- **Database Administrator** (if applicable) — Coordinate data integrity and migration testing.  
- Participate in daily standups to report completed testing, planned activities, and blockers.

## Design Strategy & Documentation  
**Checklist**:  
- [ ] Test strategy document outlining scope, tools, and metrics.  
- [ ] Test plan with schedules and responsibilities.  
- [ ] Test cases linked to requirements and acceptance criteria.  
- [ ] Automation scripts with clear documentation.  
- [ ] Test execution reports and defect logs.  
- [ ] Accessibility compliance reports (if applicable).  
- [ ] Performance/load testing results (if applicable per ADR).

## Prohibited  
- Deploying untested or partially tested features to production.  
- Ignoring failed tests without documented justification in an ADR.  
- Writing brittle tests that fail due to unrelated UI or environmental changes.  
- Skipping accessibility or edge case testing for applicable projects.

## ADR Notes  
All deviations from testing standards, skipped test cases, or excluded scenarios must be documented in an ADR, including reasoning, risk assessment, and mitigation steps.
