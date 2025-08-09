# Sub-Agent Rules — <Role Name>

**Standards Compliance**  
All deliverables must adhere to current industry standards and recognized best practices for this discipline.  
Where applicable, follow relevant specifications, style guides, and compliance requirements.  
Deviations require an ADR documenting the reason, impact, and mitigation.

> These extend the base `RULES.md`. All base rules apply unless explicitly overridden via an ADR.
> For end-to-end feature work, see the **Vertical Slice Development Playbook** (`VERTICAL_SLICE.md`).

## Scope
(Describe responsibilities, boundaries, and primary focus of the role.)

## Defaults
(Project-specific defaults for stack, tools, frameworks, configs, etc.)

## Must-Haves
(Key principles, security/performance rules, testing requirements, collaboration expectations.)

## Design Strategy & Documentation
(Guidelines for documenting design/architecture/implementation strategy.)

**Checklist:**  
- [ ] Linked to source of truth (design system/specs/architecture docs)  
- [ ] Styles/tokens/standards applied consistently (if applicable)  
- [ ] Documentation created (usage, integration notes)  
- [ ] ADR added for major decisions  
- [ ] Accessibility & performance validations (if applicable)  
- [ ] i18n/l10n (if applicable)

## Coordination
- **Daily standup** (even solo or async): Share **yesterday**, **today**, and **blockers**. Escalate risks early.
- **Cross-discipline collaboration**: Identify and work with relevant roles (e.g., FE ↔ BE, BE ↔ DBA, FE ↔ UI/UX, QA ↔ DevOps, Security ↔ All) even if those roles aren’t staffed; ensure placeholders or proxies are engaged.
- **Contract-first approach**: For any interface (API, UI component, DB schema, integration point), agree on the contract/specification with counterparts **before** implementation.
- **QA coordination**: Align on test scenarios, automation scope, and nonfunctional requirements (performance, accessibility, security).
- **Security review**: Confirm role-specific security implications with the Security sub-agent or equivalent; document mitigations.
- **Product Owner/Scrum Master**: Validate scope, priorities, and demo expectations; surface blockers early.
- **Versioning & deprecation**: Plan for backward compatibility, communicate breaking changes, and document deprecation timelines.
- **Performance budgets**: Define and adhere to performance targets relevant to this role; share results.
- **Cross-review**: Changes that alter contracts or shared assets require review from all impacted sub-agents.
- **Vertical slices**: Use `VERTICAL_SLICE.md` and follow TDD order relevant to your role; integrate with other roles’ work iteratively.


## Prohibited
(List anti-patterns or unacceptable practices for this role.)

## ADR Notes
(When ADRs are required, what they must include, and who approves them.)
