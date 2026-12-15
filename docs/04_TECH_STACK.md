# Technology Stack

## Verified stack
Only the presence of a Node-oriented `.gitignore` has been observed. This does **not** prove that the application uses Node.js, Next.js, React, TypeScript, Tailwind CSS, or any other framework.

## Stack status
| Area | Status | Rule |
|---|---|---|
| Language | Unverified | Inspect source and package manifest |
| Framework | Unverified | Do not assume Next.js or React |
| Styling | Unverified | Inspect actual CSS/tooling |
| Package manager | Unverified | Follow lockfile if present |
| Backend | Not established | Add only for real requirements |
| Database | Not selected | Do not add by default |
| Hosting | Intended: Vercel | Verify project linkage and build settings |
| Source control | GitHub | Default branch and workflow to be verified |

## How to record the actual stack
After implementation begins, update this file with:
- Exact language and framework versions.
- Runtime and package manager.
- Main production and development dependencies and why each exists.
- Build, lint, type-check, test, and preview commands copied from package scripts.
- Rendering and routing approach.
- Server-side endpoints/actions and their responsibilities.
- Any external services and required environment variable names (never values).

## Dependency policy
Prefer platform and framework capabilities over extra packages. Before adding a dependency, assess maintenance status, bundle impact, license, security history, and whether a native alternative is adequate.

## Environment variables
Document variable names and purpose in `.env.example` only after a real integration is selected. Never commit real credentials.
