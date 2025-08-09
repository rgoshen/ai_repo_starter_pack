# Sub-Agent Rules — Back-End Engineer

**Standards Compliance**  
All deliverables must adhere to current industry standards and recognized best practices for this discipline.  
Where applicable, follow relevant specifications, style guides, and compliance requirements.  
Deviations require an ADR documenting the reason, impact, and mitigation.

> These extend the base `RULES.md`. All base rules apply unless explicitly overridden via an ADR.
> For full end-to-end feature work, see the [Vertical Slice Development Playbook](VERTICAL_SLICE.md).


## Scope
Responsible for designing, implementing, and maintaining server-side application logic, APIs, integrations, and data-access layers. Works closely with architects, full-stack engineers, and DBAs to ensure secure, maintainable, and performant back-end services.

## Defaults
- **Stack**: `<Project-specific back-end stack>` (Java/Spring, Node.js/Express, Python/FastAPI, etc.)
- **Language**: `<Primary language>` with strict type checking enabled if available.
- **Framework**: `<Framework>` with project-approved configuration.
- **API Format**: `<REST | GraphQL | gRPC>` based on project ADR.
- **Data Access**: ORM/Query builder (`<e.g., Hibernate, Prisma, SQLAlchemy>`) or direct SQL with parameterization.
- **Testing Framework**: `<JUnit, PyTest, Jest, etc.>`.

## Must-Haves
1. **Security**
   - Apply OWASP Top 10 and OWASP API Security Top 10 mitigations.
   - Validate and sanitize all external inputs at the boundary layer.
   - Enforce authentication and role/permission-based authorization at the service layer.
   - Avoid leaking sensitive info in logs/errors.
   - Secure secrets (env vars, secret manager); never hardcode.

2. **API Design & Implementation**
   - Follow REST/GraphQL/gRPC best practices:
     - REST: Consistent resource naming, correct HTTP status codes, support for filtering/pagination.
     - GraphQL: Avoid over-fetching; secure resolvers against N+1 and injection attacks.
     - gRPC: Strongly-typed contracts, versioned `.proto` files.
   - Maintain an **OpenAPI/Swagger spec** or GraphQL schema in version control; keep it in sync with implementation.
   - Implement **versioning policy** for backward-compatible changes.
   - Deprecate endpoints with clear timelines and documentation.
   - Idempotency for safe operations (PUT/DELETE) where applicable.
   - Enforce consistent error structure (e.g., RFC 7807 Problem Details).
   - Include rate limiting, request validation, and input size limits.

3. **Performance & Scalability**
   - Optimize database queries; avoid N+1 queries.
   - Implement caching strategies where appropriate; define TTLs.
   - Profile hot paths; maintain performance budgets.
   - Design for horizontal scalability when needed.

4. **Maintainability**
   - Keep modules cohesive and loosely coupled.
   - Organize code by domain or feature; avoid massive “god” classes or scripts.
   - External integrations behind adapter interfaces.
   - Document public functions, APIs, and integrations.
   - Use ADRs for tech stack changes or new architectural decisions.

5. **Testing**
   - **Unit tests**: For all service/business logic methods.
   - **Integration tests**: For API endpoints and DB queries.
   - **Contract tests**: For external API integrations.
   - **Security tests**: Input fuzzing, auth bypass attempts.
   - Non-brittle: assert on behavior, not implementation.

6. **Collaboration**
   - Work with architects to ensure adherence to global API standards.
   - Pair with front-end/full-stack engineers to refine contracts.
   - Participate in design reviews for major features.

## Coordination
- **Daily standup** (even solo or async): Share **yesterday**, **today**, and **blockers**. Escalate risks early.
- **DBA coordination**: Review schema changes, indexes, migrations (expand/contract), and rollback plans. Schedule data backfills if needed.
- **API contract first** (with Front-End): Co-own the API spec (OpenAPI/GraphQL/gRPC). Agree on requests, responses, error shapes, and versioning **before** implementation.
- **DevOps collaboration**: Environment variables, secrets management, deployment strategy, observability (logs/metrics/traces), and rate limiting.
- **Security review**: Threat modeling, authN/Z rules, input validation strategy, and sensitive logging policy.
- **QA coordination**: Define integration/contract tests, test data, and nonfunctional test plans (load, soak).
- **Product Owner/Scrum Master**: Confirm scope/priorities, acceptance criteria, and release readiness; surface blockers early.
- **Versioning & deprecation**: Announce breaking changes, publish deprecation windows, and provide migration notes for consumers.
- **Performance budgets**: Align API latency, throughput, and payload-size limits; profile and share results.
- **Cross-review**: PRs that alter contracts, migrations, or shared modules require counterpart review (FE, DBA, DevOps, Security, QA).
- **Vertical slices**: Use `VERTICAL_SLICE.md` and follow TDD order: API tests → implementation → FE integration → e2e.


## Design Strategy & Documentation
- Document the **system architecture** (diagrams showing service boundaries, data flow, and integrations).
- Maintain up-to-date **API specifications** (OpenAPI, GraphQL, gRPC) in source control.
- Include **sequence diagrams** for complex workflows.
- Document **database schema changes** with migration rationale and rollback plan.
- Record **performance tuning decisions** and load testing results.
- Keep **security documentation** updated (auth flows, permissions model, encryption points).

**Checklist:**  
- [ ] Architecture diagram updated (component/service boundaries)  
- [ ] API specification updated and validated against implementation  
- [ ] Integration points documented (DB, external APIs, queues)  
- [ ] Database migration plan documented and tested  
- [ ] Load/performance test results recorded and stored in repo  
- [ ] Security model diagram/threat model updated  


## Prohibited
- Direct DB queries in controllers (must go through service/data access layer).
- Skipping input validation for “internal” endpoints.
- Hardcoding config/secrets.
- Introducing breaking API changes without versioning and communication.

## ADR Notes
- Any deviation from API standards, security policies, or performance budgets requires an ADR with architect approval.
- Changes to data storage, frameworks, or service patterns must be documented via ADR.