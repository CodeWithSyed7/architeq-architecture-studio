# AI and Developer Handover Guide

## Purpose
This guide lets a new developer or AI coding agent continue the project without relying on undocumented chat history.

## Required reading order
1. `AGENTS.md`
2. `README.md`
3. `docs/01_PROJECT_OVERVIEW.md`
4. `docs/02_PRODUCT_REQUIREMENTS.md`
5. `docs/03_ARCHITECTURE.md`
6. `docs/04_TECH_STACK.md`
7. `docs/05_FILE_MAP.md`
8. The specialist guide relevant to the requested change.

## Known project facts
- Product: ARVIONEX architecture, interior design and creative technology website.
- Visual reference: premium, minimal architecture landing page with natural white and neutral backgrounds, navy/charcoal text, restrained cool-silver accents, architectural hero imagery, services, projects, and contact path.
- Initial scope: home, about, services, projects, optional insights/blog, contact.\n- Owner-approved public contact: WhatsApp +92 314 4589625; social handle @arvionex across Instagram, TikTok and Facebook.
- The current repository documentation does not establish the implemented framework or any production feature.
- Do not assume there is a database, CMS, authentication, API, form provider, analytics, or animation library.

## Common handover failure modes
- Treating a design reference as the final source of business facts.
- Assuming a framework from the repository name or `.gitignore`.
- Replacing existing files before inspecting them.
- Rebuilding working features because their purpose was not understood.
- Adding large dependencies for small visual effects.
- placing secrets in client-side code or commits.
- Claiming security, SEO, or performance work is complete without testing.
- Forgetting to update docs after changing routes, packages, environment variables, or deployment.

## Safe continuation protocol
1. Inspect the current branch and full file tree.
2. Read package manifest and lockfile before choosing commands.
3. Verify Vercel project settings before changing deployment configuration.
4. Map requested change to exact files and dependencies.
5. Ask the owner only for missing business facts, credentials, or irreversible decisions.
6. Implement in a focused change set.
7. Run real checks and report results accurately.
8. Update docs and changelog.

## Context transfer template
- Current branch and commit:
- Implemented pages/features:
- Incomplete or broken behavior:
- Framework/runtime and versions (verified):
- Package manager and scripts (verified):
- Environment variable names (never values):
- External services:
- Deployment URL and project status (verified):
- Tests run and results:
- Known security/performance issues:
- Next recommended task:
- Decisions requiring owner approval:

## Prompt for a new AI agent
“Take over this repository as a careful senior web developer. First read `AGENTS.md` and the handover guide, then inspect the actual source tree and recent commits. Do not infer the stack or claim planned features exist. Preserve existing behavior and visual direction. Before making changes, identify affected files and risks. Implement the requested work with minimal dependencies, run the checks that actually exist, update documentation and changelog, and provide a factual handover report. Ask before making irreversible changes, introducing paid services, or publishing unverified business claims.”
