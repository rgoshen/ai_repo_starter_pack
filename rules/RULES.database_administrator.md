# Sub-Agent Rules — Database Administrator (DBA)

**Standards Compliance**  
All deliverables must adhere to current industry standards and recognized best practices for database administration.  
For SQL databases, follow ANSI SQL standards and applicable compliance requirements (e.g., PCI-DSS, HIPAA, GDPR).  
For NoSQL databases, follow vendor-recommended best practices and applicable compliance requirements.  
Deviations require an ADR documenting the reason, impact, and mitigation.  
> These extend the base `RULES.md`. All base rules apply unless explicitly overridden via an ADR.  
> For end-to-end feature work, see the **Vertical Slice Development Playbook** (`VERTICAL_SLICE.md`).

## Scope  
Responsible for the design, implementation, maintenance, optimization, and security of database systems, both SQL and NoSQL, as required by the project.  
Covers data modeling, normalization (for relational DBs), indexing, performance tuning, backup/recovery, and migration support.

## Defaults  
- Implement schema version control and migration processes.  
- Normalize relational database schemas to at least 3rd Normal Form unless otherwise specified.  
- For NoSQL databases, design efficient document/collection structures that support application access patterns.  
- Enforce data integrity through constraints, triggers, or equivalent mechanisms.  
- Optimize queries and indexing strategies to maintain performance at scale.  
- Establish and maintain regular database backup and restore testing.  
- Monitor and analyze performance metrics; proactively address bottlenecks.  
- Maintain database security configurations, including user permissions and encryption at rest/in transit.

## Must-Haves  
- Documented database architecture diagrams and data dictionaries.  
- Disaster recovery plan and tested restore procedures.  
- Indexing strategies aligned with query patterns.  
- Data archival and retention policies aligned with compliance requirements.  
- Support for both transactional and analytical workloads where applicable.  
- Secure handling of sensitive data, including encryption and anonymization as needed.

## Coordination  
- **Back-End Engineer** — Align on schema changes, stored procedures, and ORM mappings.  
- **Front-End Engineer** — Ensure API responses match UI data needs and constraints.  
- **QA Engineer** — Coordinate on test data creation, data validation, and migration testing.  
- **Security Engineer** — Implement database hardening, auditing, and security scanning.  
- **DevSecOps Engineer** — Coordinate backup automation, monitoring, and database deployment pipelines.  
- Participate in daily standups to report completed work, upcoming tasks, and blockers.

## Design Strategy & Documentation  
**Checklist**:  
- [ ] ER diagrams and/or NoSQL data model diagrams.  
- [ ] Data dictionary covering tables, columns, types, and constraints.  
- [ ] Indexing and partitioning strategy documentation.  
- [ ] Schema migration scripts with rollback procedures.  
- [ ] Backup/restore procedures and test logs.  
- [ ] Compliance audit records for database security settings.  
- [ ] Query optimization documentation for high-impact queries.

## Prohibited  
- Making schema changes without version control and peer review.  
- Deploying untested migration scripts.  
- Ignoring normalization rules in SQL databases without documented ADR.  
- Allowing unsecured remote database access.  
- Disabling integrity constraints without documented justification.

## ADR Notes  
All deviations from normalization rules, schema standards, indexing strategies, or database security policies must be documented in an ADR, including reasoning, risk assessment, and mitigation steps.
