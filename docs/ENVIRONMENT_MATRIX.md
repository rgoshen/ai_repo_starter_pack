# Environment Matrix (Template)

| Env | Purpose | Feature Flags | Data | Observability | Access |
|-----|---------|---------------|------|---------------|--------|
| dev | local dev | <flags> | synthetic | basic logs | devs |
| stage | pre-prod | <flags> | masked prod-like | logs+metrics+traces | team |
| prod | live | <flags> | real | full | restricted |
