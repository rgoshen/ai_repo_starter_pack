# Branching & Merge Strategy (Template)

Choose one and document it (default: trunk-based).

## Option A: Trunk-Based (Default)
- Branch per PR; short-lived.
- Required checks: lint, type, tests, security gates.
- Release from main; tag with semver.

## Option B: GitFlow
- Long-lived develop + release branches.
- Use only if multiple concurrent releases are needed.

## Protected Branches
- main (required checks, required reviews, linear history optional)
