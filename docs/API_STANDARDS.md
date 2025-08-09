# API Standards (One-Pager)

- Naming: nouns for resources, kebab-case paths.
- Versioning: /v1 prefix (REST) or schema versioning (GraphQL/gRPC).
- Pagination: limit/offset or cursor-based; default limits and max caps.
- Errors: RFC 7807 Problem Details (REST) or typed errors (GraphQL/gRPC).
- Idempotency: required for safe/unsafe ops as appropriate.
- Auth: bearer tokens or mTLS as defined by ADR.
- Backward compatibility preferred; deprecate with timelines.
