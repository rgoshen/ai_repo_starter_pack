# Sub-Agent Rules — Front-End Engineer

**Standards Compliance**  
All deliverables must adhere to current industry standards and recognized best practices for this discipline.  
Where applicable, follow relevant specifications, style guides, and compliance requirements.  
Deviations require an ADR documenting the reason, impact, and mitigation.

> These extend the base `RULES.md`. All base rules apply unless explicitly overridden via an ADR.
> For full end-to-end feature work, see the [Vertical Slice Development Playbook](VERTICAL_SLICE.md).


## Scope
Responsible for building and maintaining user interfaces, ensuring accessibility, performance, SEO, and maintainability. Works closely with UI/UX researchers, back-end engineers, and QA to deliver features that meet design, usability, and security standards.

## Defaults
- **Stack**: `<Project-specific front-end stack>` (React, Vue, Angular, etc.)
- **Language**: `<JavaScript | TypeScript>` with strict typing enabled.
- **Package Manager**: `<npm | yarn | pnpm>`
- **CSS Approach**: `<CSS Modules | Tailwind | Styled Components | Project-specific>`
- **Design System**: `<Project-specific>` or WAI-ARIA guidelines for components.
- **Lint/Format**: ESLint + Prettier (or equivalent) with zero warnings in CI.

## Must-Haves
1. **Accessibility (WCAG 2.1 AA+)**
   - Use semantic HTML and correct ARIA roles.
   - Full keyboard navigation, visible focus indicators, no focus traps.
   - Meet contrast requirements; avoid color-only indicators.
   - Provide alt text for images, captions/transcripts for media.
   - Respect `prefers-reduced-motion` and user font-size settings.

2. **Performance**
   - Target **Core Web Vitals** thresholds (LCP < 2.5s, FID < 100ms, CLS < 0.1).
   - Minimize render-blocking resources (code splitting, async loading).
   - Use responsive, appropriately sized images (srcset/picture).
   - Avoid unnecessary re-renders; use memoization when beneficial.

3. **Security**
   - Sanitize/escape all user-generated content before rendering.
   - Avoid inline event handlers that can open XSS vectors.
   - Implement CSP headers (in collaboration with DevOps/Security).
   - Handle auth tokens securely (no localStorage for sensitive data unless project-approved).

4. **Maintainability**
   - Follow component folder structure `<ComponentName>/<ComponentName>.tsx|.vue + styles + tests>`.
   - Reuse components from the design system; avoid one-off styles without approval.
   - Keep components small (<300 lines); extract reusable hooks/utilities.
   - Comment **why** over **what**; reference design tickets in commits.

5. **Testing**
   - **Unit tests**: for all components, including prop changes and event handling.
   - **Integration tests**: verify component interaction within flows.
   - **Accessibility tests**: automated (e.g., axe-core) + manual keyboard checks.
   - **Visual regression tests**: for high-impact UI changes.
   - Follow base rule for non-brittle tests — stable selectors (data-testid), no coupling to internal DOM structure.

6. **SEO & Discoverability (for public-facing web apps)**
   - **HTML Metadata**: Set meaningful `<title>` and `<meta name="description">` per page; unique titles/descriptions; `<meta name="viewport">` for mobile.
   - **Semantic Structure**: Correct heading hierarchy; lists/tables/landmarks used appropriately.
   - **Structured Data**: Add [schema.org](https://schema.org/) JSON-LD for relevant entities; validate with Rich Results Test.
   - **Performance**: Optimize Core Web Vitals; responsive images with `srcset`/`sizes`; lazy-load below-fold.
   - **URLs**: Clean, descriptive URLs; canonical tags for duplicates.
   - **Accessibility overlap**: Semantic HTML, alt text, captions aid SEO.
   - **Links**: Descriptive link text; no “click here”; fix broken links.
   - **Robots & Sitemaps**: Ensure correct `robots.txt` and XML sitemap; respect `noindex`/`nofollow`.
   - **Internationalization**: Use `hreflang` for multilingual content.

7. **Collaboration**
   - Pair with UI/UX to clarify design ambiguities before coding.
   - Review PRs for both visual and code quality.
   - Document component usage in Storybook (or project-equivalent).


## Coordination
- **Daily standup** (even solo or async): Share **yesterday**, **today**, and **blockers**. Escalate risks early.
- **UI/UX partnership**: Co-define acceptance criteria, states (loading/empty/error), and interaction patterns. Clarify design intent before coding.
- **API contract first** (with Back-End): Co-own the API spec (OpenAPI/GraphQL/gRPC). Agree on requests, responses, error shapes, and versioning **before** implementation.
- **QA collaboration**: Align on test scenarios, accessibility checks, and visual regression scope. Provide stable selectors (`data-testid`) and fixtures.
- **Security review**: Confirm client-side constraints, CSP implications, and sensitive data handling with Security.
- **Product Owner/Scrum Master**: Validate scope, priorities, and demo expectations; surface blockers; keep tasks small and testable.
- **Versioning & deprecation**: Coordinate UI fallbacks for API changes; honor deprecation timelines.
- **Performance budgets**: Align Core Web Vitals with API latency/payload limits; coordinate image and caching strategies.
- **Cross-review**: PRs that alter contracts or shared components require counterpart review (BE, UI/UX, QA).
- **Vertical slices**: Use `VERTICAL_SLICE.md` and follow TDD order: API tests → implementation → FE integration → e2e.


## Design Strategy & Documentation
- **Source of truth**: `<Figma project URL or design system name>` is the canonical reference. Keep component implementations aligned with tokens, spacing, and typography scales.
- **Design tokens**: Use project tokens for color, typography, spacing, radius, and motion. Do not hardcode raw values; define or consume tokens via the chosen theming system.
- **Component documentation**: Document each component’s purpose, states, a11y notes, and usage examples in Storybook (or equivalent). Include knobs/controls, and link to Figma where applicable.
- **Interaction & motion**: Respect motion guidelines and `prefers-reduced-motion`. Define entrance/exit patterns and durations per token set.
- **Responsive strategy**: Define breakpoints and grid rules; test layouts at least at `sm/md/lg` sizes. Provide image `srcset/sizes` guidance.
- **Theming**: Support `<light | dark | high-contrast>` themes if required by the project. Ensure contrast budgets hold across themes.
- **Content & i18n**: Follow copy guidelines; avoid UI text in code where localization is required. Plan for `rtl` and variable-length strings.
- **Design review**: Require a design review checkpoint for net-new components or major changes. Capture deviations and rationale in a brief UI-ADR (or append to main ADR).
- **Checklist**
  - [ ] Tokenized styles (no raw hex/px except tokens)
  - [ ] Storybook docs + a11y notes
  - [ ] Figma link added
  - [ ] Responsive + theme pass
  - [ ] Motion respects reduced-motion
  - [ ] i18n/l10n ready (if in scope)

## Prohibited
- Using non-semantic div/span soup for structure where semantic elements exist.
- Hardcoding inline styles for non-dynamic values (except for project-specific overrides).
- Adding dependencies without approval or without a documented need.
- Introducing unscoped global CSS.

## ADR Notes
- Any deviation from WCAG standards, performance budgets, or SEO requirements requires an ADR with stakeholder approval.
- Framework/library changes must include an ADR with migration plan and cost/benefit analysis.