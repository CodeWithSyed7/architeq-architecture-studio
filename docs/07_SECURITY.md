# Security Guide

## Security objective
Reduce realistic risks through layered controls, secure defaults, dependency maintenance, and testing. No website can be guaranteed immune to every attack.

## Threat areas and controls
- **SQL/NoSQL injection:** If a database is introduced, use parameterized queries or safe query builders; validate data shapes; never concatenate untrusted input into query strings.
- **Cross-site scripting (XSS):** Escape output by default; avoid unsafe HTML injection; sanitize only when rich HTML is a genuine requirement; apply a suitable Content Security Policy.
- **Cross-site request forgery (CSRF):** Protect state-changing cookie-authenticated requests with framework protections and/or CSRF tokens and origin checks.
- **Server-side request forgery (SSRF):** Do not fetch arbitrary user-supplied URLs. If remote fetching is required, allowlist destinations and block private, loopback, link-local, and metadata IP ranges.
- **Broken access control:** Enforce authorization on the server for every protected operation. Hiding a UI control is not authorization.
- **Credential leakage:** Keep secrets server-side, use environment variables, rotate exposed credentials, and scan commits.
- **Brute force / abuse:** Rate-limit sensitive endpoints and use provider-side protections where appropriate.
- **Malicious uploads:** Avoid uploads unless required. If added, validate type and size, rename files, store outside executable paths, and scan where appropriate.
- **Clickjacking:** Configure frame restrictions using CSP `frame-ancestors` or suitable headers.
- **Transport and headers:** Enforce HTTPS at deployment; configure HSTS after HTTPS is confirmed; use `X-Content-Type-Options`, an appropriate `Referrer-Policy`, and a restrictive permissions policy.
- **Dependency and supply-chain risk:** Use a lockfile, update dependencies, review advisories, and avoid abandoned packages.
- **Information disclosure:** Return generic production errors; keep stack traces and internal details in protected server logs.

## Contact form safeguards
If implemented: server-side schema validation, input length limits, normalization, output encoding, rate limiting, spam controls, safe email templates, no secrets in client code, and no unnecessary retention of personal data.

## Operational checklist
- Protect GitHub and Vercel accounts with strong unique authentication and MFA.
- Limit repository and deployment permissions to people who need them.
- Use separate preview and production environment variables.
- Review Vercel deployment logs and security alerts.
- Keep dependencies and runtime patched.
- Back up any persistent data if a database is later added.
- Have an incident response plan: contain, rotate credentials, assess logs, patch, redeploy, and communicate.

## Verification
Run dependency and secret scans, static analysis, and relevant security tests. Test actual endpoints and authorization boundaries. Record tool names, versions, dates, findings, and remediation. A checklist alone is not proof that a control is implemented.
