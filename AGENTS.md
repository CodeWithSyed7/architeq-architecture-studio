# Contributor and AI Agent Instructions

## Project status
This repository currently contains project documentation and planning material. The production website implementation, framework, routes, dependencies, hosting configuration, forms, analytics, and data storage have **not yet been verified or implemented**. Do not describe planned work as completed.

## Start here
1. Read `README.md`.
2. Read `docs/01_PROJECT_OVERVIEW.md` and `docs/02_PRODUCT_REQUIREMENTS.md`.
3. Read `docs/03_ARCHITECTURE.md`, `docs/04_TECH_STACK.md`, and `docs/05_FILE_MAP.md`.
4. Read the relevant specialist guides before changing SEO, security, performance, or deployment.
5. Inspect the actual repository tree and package manifests before making technical assumptions.

## Non-negotiable working rules
- Preserve the existing visual direction: refined architecture-studio identity, natural white and soft neutral backgrounds, deep navy/charcoal typography, restrained cool-silver accents, strong architectural imagery, generous spacing, and clear hierarchy.
- Build responsive layouts mobile-first; verify keyboard use, focus visibility, contrast, reduced motion, and semantic HTML.
- Keep dependencies minimal. Explain why a new dependency is needed before adding it.
- Never commit API keys, passwords, tokens, private customer data, or production environment files. Use environment variables and keep only safe placeholders in `.env.example`.
- Validate and normalize all untrusted input at the server boundary. Use parameterized database queries if a database is introduced. Do not invent a database if the site does not need one.
- Do not claim a website is “100% secure” or “attack-proof”. Apply layered controls and test the actual implementation.
- Avoid unnecessary client-side JavaScript, autoplay media, large animation libraries, and oversized images.
- Do not add fake testimonials, awards, client counts, project statistics, addresses, or business claims. Use approved real content or clearly marked placeholders.
- Do not silently remove or change existing behavior. Explain breaking changes and update the relevant docs.
- Keep documentation aligned with the code. Update the file map, stack, security, SEO, performance, deployment, roadmap, and changelog when affected.

## Owner-approved brand and contact details
- Public brand name: ARVIONEX.
- WhatsApp contact: +92 314 4589625 (international wa.me format: 923144589625).
- Social handle supplied by owner: @arvionex for Instagram, TikTok, and Facebook. Verify each profile URL before treating it as an established account.
- Avoid orange and yellow-gold UI accents. Preserve the logo's navy identity; use white, charcoal, cool silver, and subtle glass effects.

## Required workflow for each task
1. Inspect relevant files, current branch, and existing behavior.
2. State the intended change and likely affected files.
3. Implement the smallest coherent change.
4. Run available lint, type-check, unit, integration, and production-build commands. If a command cannot run, state why; never report it as passing.
5. Review responsive behavior, accessibility, security, SEO, and performance implications.
6. Update documentation and `CHANGELOG.md`.
7. Summarize changed files, tests actually run, remaining risks, and any manual setup required.

## Definition of done
A task is complete only when the requested behavior is implemented, checks are reported truthfully, no secrets are introduced, documentation is updated, and unresolved limitations are listed.

## Handover prompt
“Read `AGENTS.md` and all relevant documents in `docs/` before changing code. Inspect the current repository and verify the actual framework, scripts, routes, dependencies, and deployment configuration. Treat documentation marked planned or unverified as requirements, not existing functionality. Implement only the requested scope, run the available checks, update documentation and changelog, and report exactly what changed and what remains.”
