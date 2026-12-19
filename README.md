# ARVIONEX — Architecture Studio (Concept Demo)

![Cover](cover.svg)

A premium, mobile-first **concept demo** of an architecture studio website, built with plain HTML, CSS and JavaScript by Syed Eman (CodeWithSyed786). It shows the kind of site Emanflow Digital can build for a real studio.

## Honest status

- This is a demo/concept, not a live studio. Project cards are visual references, **not** completed commissions, and there are no invented clients, stats, awards or testimonials.
- Hero/gallery photos are hotlinked Unsplash reference images with a dark fallback background; replace with licensed/owned photos before any commercial launch.
- The contact form validates fields and opens a pre-filled WhatsApp message; nothing is stored or emailed by the site. Social handles shown are placeholders to verify before launch.

## What works

- Responsive hero with photo + scrim, glass navigation, light/dark theme (saved in browser)
- Services, filterable concept-reference gallery, AI Studio section
- Scroll reveal with `prefers-reduced-motion` support, visible keyboard focus, 44px touch targets

## Run locally

Open `index.html` in a browser, or:

```bash
python -m http.server 8000
# visit http://localhost:8000
```

No build step or packages needed. See [docs](docs/) and [LICENSE](LICENSE).
