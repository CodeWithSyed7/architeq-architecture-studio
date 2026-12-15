# Architecture and Design Decisions

## Current verified state
At the time this document was written, the repository had a README and a Node-oriented `.gitignore`. No application source tree or package manifest had been verified. Therefore the framework, runtime, routes, rendering strategy, backend, database, and integrations remain **TBD / unverified**.

## Target architecture principles
- Prefer a simple static or server-rendered marketing site when dynamic features are not required.
- Keep presentation components separate from content and data.
- Use server-side handling for secrets and any form submission.
- Avoid a database unless a confirmed feature requires persistent structured data.
- Keep third-party integrations isolated behind small modules.
- Use semantic page landmarks and reusable design tokens.

## Suggested conceptual layers
1. **Routes/pages:** page composition and metadata.
2. **Components:** navigation, footer, buttons, cards, service summaries, project cards, form UI.
3. **Content:** approved service descriptions and project data.
4. **Styles/design tokens:** colors, typography, spacing, radii, responsive breakpoints.
5. **Server functions (only if needed):** contact submission, validation, rate limiting, provider integration.
6. **Public assets:** optimized images, icons, fonts with documented licenses.

## Data flow for a future contact form
Browser form → server endpoint/action → schema validation and normalization → rate limit / spam check → email or form provider → minimal safe response to browser.

Never put provider credentials in browser code. Do not store enquiry data unless the owner explicitly requires it and retention/access controls are defined.

## Decision record
- No database selected: the initial brochure website does not inherently require one.
- No animation framework selected: prefer CSS transitions and reduced-motion support.
- No CMS selected: begin with maintainable local content unless frequent non-developer editing is a confirmed need.
- No analytics selected: avoid unnecessary tracking by default.

## Change control
Before changing framework, routing, data storage, deployment, or form architecture, document the reason, migration steps, operational cost, security impact, and rollback plan.
