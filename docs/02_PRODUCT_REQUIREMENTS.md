# Product Requirements Document — ARVIONEX

## 1. Product summary
ARVIONEX is a responsive architecture, interior design and creative technology studio website. It introduces services and gives visitors a direct route to discuss a project.

## 2. Brand and visual direction
- Brand: ARVIONEX.
- Palette: navy, deep blue, charcoal, white and cool silver; no orange or yellow-gold accents.
- Cinematic architectural photography, oversized wordmark, restrained frosted-glass surfaces, editorial typography.
- Light and dark themes must both remain legible and coherent.

## 3. Page sections
Home; About; Services; Projects; AI Studio; Contact; Footer. These are section-based anchors in a static single-page site, not separate server-rendered routes.

## 4. Functional requirements
- Responsive mobile navigation.
- Light/dark switch with local preference persistence.
- Project filters for residential, commercial, interior and mixed-use.
- Side gallery with manual controls and 18-minute rotation while the page remains open.
- Scroll reveal using IntersectionObserver and reduced-motion support.
- Contact form validates name, project type and message, then opens a pre-filled WhatsApp message to +92 314 4589625 (wa.me format 923144589625).
- Social handle supplied by owner: @arvionex for Instagram, TikTok and Facebook; verify actual accounts before calling them official.

## 5. Content and trust
Project imagery is illustrative, not confirmed ARVIONEX work. Never fabricate statistics, awards, testimonials, client logos, addresses or credentials. Use owner-approved and properly licensed images.

## 6. Non-functional requirements
Mobile-first responsive layout; semantic HTML; keyboard access and visible focus; optimized images; no unnecessary frameworks or trackers; accessible alt text and reduced-motion support.

## 7. Known limitations
- Contact is a WhatsApp handoff, not backend form storage or email delivery.
- AI Studio is a service showcase, not an in-browser generator; provider APIs are not configured.
- Gallery rotates among predefined image URLs; it does not query a live stock-photo API.
- Social account URLs are based on the supplied handle and need verification.
- Dedicated routes, sitemap/robots/canonical setup, CMS and server-side form processing remain future work.
- Never claim the website is attack-proof; apply layered security if server-side features are added.

## 8. Acceptance checks
Test theme persistence, navigation, project filters, gallery controls, contact validation/WhatsApp handoff, mobile overflow, image failures, keyboard focus, reduced motion and Vercel deployment readiness.
