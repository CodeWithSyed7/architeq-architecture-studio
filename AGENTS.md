# Contributor and AI Agent Instructions

## Product status
The implementation is a dependency-free static website in `index.html`. Inspect source before assuming a framework, package manager, backend, database or routing system.

## Start here
Read README.md, this file and docs/02_PRODUCT_REQUIREMENTS.md. Inspect index.html before editing.

## Owner-approved identity
- Brand: ARVIONEX.
- WhatsApp: +92 314 4589625; wa.me number: 923144589625.
- Social handle supplied by owner: @arvionex for Instagram, TikTok and Facebook. Verify accounts before asserting they are official.
- Palette: midnight navy, deep blue, charcoal, white and cool silver. No orange or yellow-gold UI accents.
- Premium architecture photography, oversized ARVIONEX hero wordmark, restrained glassmorphism and balanced light/dark themes.

## Existing interactions
- Theme switch persists data-theme in localStorage.
- Navigation uses responsive in-page anchors.
- Project filters use data-filter/data-category.
- Side gallery rotates its predefined image URLs every 18 minutes and supports manual controls.
- Contact form validates in-browser and opens a pre-filled WhatsApp message. It does not persist data or send email.
- AI Studio is a service showcase, not an operational AI generator.

## Engineering rules
- Keep the site lightweight; avoid dependencies without a clear need.
- Preserve semantic HTML, keyboard access, focus indicators, contrast and reduced-motion support.
- Use licensed/owner-approved images for commercial publication. Project cards are labelled visual references.
- Never invent business statistics, awards, testimonials, locations or credentials.
- Never expose API keys in client-side code.
- If server functionality is added, validate on the server, rate-limit public endpoints, protect against CSRF where applicable and use parameterized database queries.
- Never claim complete attack prevention or perfect security.
- Report tests truthfully; do not claim deployment success until Vercel confirms READY.

## Handover
Inspect source; verify interactions, responsive breakpoints, images, keyboard and reduced-motion behavior; update documentation/changelog; confirm deployment and list remaining limitations.
