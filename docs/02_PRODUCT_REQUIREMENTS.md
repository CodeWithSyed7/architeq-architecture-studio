# Product Requirements Document (PRD)

## 1. Product summary
ARVIONEX is a responsive architecture, interior design and creative technology studio website intended to present services and portfolio work and convert suitable visitors into enquiries.

## 2. Problem and opportunity
Prospective clients need a clear, credible way to understand an architecture studio’s capabilities and review relevant work before making contact. The website should reduce uncertainty through clear service descriptions, real project imagery, and straightforward contact paths.

## 3. Goals
- Present the studio professionally.
- Explain the four core service areas.
- Showcase selected projects with useful context.
- Provide clear enquiry calls to action using the approved WhatsApp contact (+92 314 4589625).\n- Display the shared social handle @arvionex for Instagram, TikTok and Facebook.
- Be accessible, search-friendly, fast, and maintainable.

## 4. Primary user journeys
### Journey A: Discover services
Home → Services → Service detail or project example → Contact.

### Journey B: Review work
Home → Projects → Project detail → Contact.

### Journey C: Make an enquiry
Any page → Contact → Complete validated form or use published contact details → Receive clear confirmation.

The form journey is conditional on a server-side submission provider and spam controls being implemented.

## 5. Functional requirements
- Responsive global navigation with clear active/focus states.
- Hero section with concise positioning statement and primary CTA.
- Service summaries linking to detailed descriptions.
- Project listing and project detail presentation using approved content.
- About section with genuine studio information.
- Contact page with accurate contact details.
- If a form is implemented: server-side validation, safe error handling, spam mitigation, consent/privacy notice where required, and success/failure feedback.
- Useful not-found page and sensible empty states.
- Social sharing metadata for public pages.

## 6. Non-functional requirements
- Semantic HTML and keyboard accessibility.
- Responsive layout and readable typography.
- Optimized images, fonts, and scripts.
- No unnecessary third-party scripts.
- Secure handling of all untrusted input.
- Search engine crawlability and canonical URLs.
- Clear setup, deployment, and handover documentation.

## 7. Content requirements
Use accurate, owner-approved copy. Never invent completed projects, client numbers, awards, testimonials, professional qualifications, or locations. Provide descriptive alt text for meaningful images; decorative images should have empty alt text.

## 8. Acceptance criteria
- Main navigation works by mouse, touch, and keyboard.
- All CTAs lead to valid destinations.
- No horizontal overflow at common mobile widths.
- Text remains readable at zoom and on small screens.
- Images have appropriate dimensions, formats, and alt treatment.
- Metadata, canonical URLs, sitemap, and robots rules match the actual published routes.
- Forms, if present, reject invalid input on the server and do not expose secrets.
- Production build and available automated checks pass.
- Documentation reflects the shipped implementation.

## 9. Analytics and privacy
Do not add analytics, tracking pixels, cookie banners, or external embeds by default. If analytics are later approved, choose a privacy-appropriate provider, document data collected, and implement consent requirements applicable to the target audience.

## 10. Open decisions
- Final studio legal/business name and geographic service area (brand name ARVIONEX is owner-approved).
- Approved logo, fonts, project assets, and image licensing.
- Final copy and contact details (WhatsApp +92 314 4589625; social handle @arvionex).
- Whether a contact form is required and which delivery provider to use.
- Whether a CMS is needed.
- Final framework and hosting configuration (verify repository before selecting).

## 11. Release principle
A feature is not complete because it appears in a mockup. It is complete only after implementation, validation, testing, and documentation.
