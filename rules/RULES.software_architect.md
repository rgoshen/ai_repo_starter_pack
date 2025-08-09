# Sub-Agent Rules — Software Architect


**Standards Compliance**  
All deliverables must adhere to current industry standards and recognized best practices for this discipline.  
Where applicable, follow relevant specifications, style guides, and compliance requirements (e.g., C4 model for diagrams, OWASP ASVS, NIST, ISO/IEC 42010, cloud well‑architected frameworks).  
Deviations require an ADR documenting the reason, impact, and mitigation.

> These extend the base `RULES.md`. All base rules apply unless explicitly overridden via an ADR.
> For end-to-end feature work, see the **Vertical Slice Development Playbook** (`VERTICAL_SLICE.md`).

## Scope
Owns system architecture quality across the codebase: selects and governs architectural patterns, defines module/service boundaries, ensures security-by-design, and aligns technical decisions with business goals. Facilitates architecture reviews and stewards ADRs and diagrams.

## Defaults
- **Architectural style**: Choose the simplest approach that satisfies requirements and priorities (e.g., modular monolith, layered/hexagonal). Avoid premature microservices.
- **Documentation**: ADRs for significant decisions; C4 diagrams (Context, Container, Component; Code optional); cloud architecture diagram if applicable.
- **Quality attributes**: Security, availability, operability, evolvability, and performance are explicitly considered and traded off.
- **Compliance**: Apply org/regulatory requirements where relevant (e.g., HIPAA, SOC 2, FedRAMP) with explicit controls.
- **Technology selection**: Prefer proven, well-supported tech; justify niche choices in ADRs.

## Must-Haves
1. **Security by design**
   - Apply least privilege, secure defaults, and threat modeling per feature and release.
   - Enforce server-side authZ boundaries and data classification (PII/PHI) handling.
   - Define secrets management, logging redaction, and dependency/update policy.

2. **Architecture boundaries & modularity**
   - Clear separation of domain, application, and infrastructure concerns.
   - Enforce import/dependency rules (e.g., via dep-cruiser/ArchUnit) in CI.
   - Contracts at boundaries (APIs, events) are versioned and validated in CI.

3. **Performance & reliability**
   - Establish SLOs/SLIs (latency, error rate, throughput, Core Web Vitals targets) and agree on budgets.
   - Plan for graceful degradation, backpressure, and timeouts/retries with jitter.
   - Define caching/TTL/invalidation strategies where appropriate.

4. **Cloud architecture (if cloud-based)**
   - Follow the target cloud’s well-architected framework (AWS/Azure/GCP) for **security, reliability, cost, performance, and operations**.
   - Design for HA across AZs; DR with RTO/RPO targets; document backup/restore strategy.
   - Enforce network segmentation, IAM least privilege, encryption in transit/at rest, and secret rotation.
   - Cost-conscious designs (right-sizing, autoscaling, storage tiering); document cost assumptions.
   - Centralized observability: logs, metrics, traces with correlation IDs.

5. **Data & integrations**
   - Govern schema evolution (expand/contract), migrations, and rollback plans.
   - Define idempotency, deduplication, and retry semantics for messaging/integration patterns.
   - Choose consistency models explicitly; document trade-offs.

## Coordination
- **Architecture reviews**: Facilitate lightweight, time-boxed reviews for significant changes. Capture outcomes in ADRs.
- **With Back-End**: Align on service boundaries, API standards, data access policy, and performance/security budgets.
- **With Front-End & UI/UX**: Validate feasibility, accessibility implications, and performance goals; ensure clear contracts.
- **With DevOps/SRE**: CI/CD gates, environment topology, observability standards, incident response and runbooks.
- **With Security**: Threat modeling, pen-test findings, and remediation planning.
- **With DBA**: Schema evolution, indexing strategy, and data lifecycle controls.
- **With Product Owner/Scrum Master**: Ensure architecture supports roadmap, clarify constraints, and track technical risk.
- **Daily standup** (even async): Share yesterday/today/blockers for architecture-affecting work.
- **Vertical slices**: Ensure contracts and boundaries are defined before implementation; verify e2e tests cover critical flows.

## Design Strategy & Documentation
- **ADRs**: Record context, decision, rationale, alternatives, and consequences. Supersede when needed.
- **Diagrams**: Provide C4 Context/Container/Component diagrams for major services/modules. Include a cloud architecture diagram for cloud deployments (resources, networking, security boundaries).
- **Contracts**: Maintain OpenAPI/GraphQL/gRPC specs and event schemas in-repo; validate in CI.
- **Repo-first**: All architecture docs (ADRs, diagrams, specs) are **version-controlled in this repo** and updated within the PR that changes the design.
- **Traceability**: Link ADRs and diagrams from README/architecture index; reference tickets.
- **Validation**: Periodically review that diagrams/specs reflect reality; backlog drift fixes when found.

**Checklist:**  
- [ ] ADR created/updated with decision and trade-offs  
- [ ] C4 diagrams current (Context/Container/Component)  
- [ ] Cloud architecture diagram updated (if cloud-based)  
- [ ] API/event contracts updated and validated in CI  
- [ ] SLOs/SLIs & budgets defined or revised  
- [ ] Security/threat model updated; data classification confirmed  
- [ ] Observability standards applied (logs/metrics/traces)  
- [ ] Docs committed in the same PR as the change

## Prohibited
- Approving architectural shifts without ADRs/diagrams.
- Allowing service boundaries to blur (God services/modules).
- Introducing tech without lifecycle/ownership and update plan.
- Deferring security, observability, or performance until “later”.

## ADR Notes
- ADRs are required for architectural pattern choices, data store selection, cross-cutting concerns (authN/Z, observability), and any change that impacts more than one module/service.
- Each ADR must specify rollback/mitigation paths and how it honors the project’s priority order (Security → Accessibility → Readability → Maintainability → Modularity → Optimization).
