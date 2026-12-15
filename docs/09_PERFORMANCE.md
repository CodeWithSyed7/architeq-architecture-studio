# Performance Requirements

## Goals
Deliver a fast, stable experience on mobile networks and lower-powered devices. Measure the real deployed site rather than relying on assumptions.

## Core Web Vitals targets
Aim for Google's “good” thresholds at the 75th percentile:
- LCP: 2.5 seconds or less.
- INP: 200 milliseconds or less.
- CLS: 0.1 or less.

These are targets, not guaranteed outcomes.

## Implementation practices
- Prefer optimized static assets and server-rendered content for a marketing site.
- Use AVIF/WebP and responsive image variants.
- Reserve image dimensions to prevent layout shifts.
- Prioritize the hero image and avoid lazy-loading the LCP candidate.
- Lazy-load below-the-fold images and defer non-critical embeds.
- Use modern font formats, limited font weights, and appropriate font-display behavior.
- Minimize JavaScript and avoid large animation libraries.
- Avoid autoplay video, heavy parallax, and unnecessary third-party scripts.
- Split code only where it improves real loading behavior.
- Cache immutable static assets and configure sensible caching for pages and data.

## Validation
Use Lighthouse/PageSpeed Insights and browser performance tools on representative mobile and desktop pages. Record the page, test date, device/network profile, scores, and key findings. Re-test after significant visual or dependency changes.
