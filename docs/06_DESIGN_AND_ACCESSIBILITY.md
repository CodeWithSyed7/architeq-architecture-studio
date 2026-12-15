# Design System and Accessibility

## Visual direction
- Warm neutral/off-white backgrounds.
- Near-black primary text.
- Restrained green accent for highlights and selected interactive states.
- Large architectural imagery with careful cropping.
- Clear typographic hierarchy and generous whitespace.
- Dark service band or cards only where contrast remains strong.

## Design tokens
Create centralized tokens for colors, spacing, typography, border radius, shadows, and breakpoints in the actual styling system. Avoid scattered one-off values.

## Responsive behavior
Design mobile-first. Navigation must remain usable on touch screens. Avoid fixed widths that cause overflow. Images should crop intentionally at each breakpoint. Test at narrow mobile, tablet, laptop, and wide desktop sizes.

## Accessibility checklist
- Semantic landmarks and a logical heading order.
- Keyboard-accessible navigation, links, buttons, and forms.
- Visible focus indicators.
- Sufficient text and control contrast.
- Form labels, instructions, and accessible error messages.
- Descriptive link text.
- Alt text for meaningful images; empty alt for decorative images.
- Respect `prefers-reduced-motion`.
- Do not convey meaning by color alone.
- Ensure zoom and text resizing do not break layout.

## Motion
Use restrained transitions only. Avoid scroll-jacking, large parallax effects, autoplay video, and animation that delays access to content. Reduced-motion users should receive a calm equivalent experience.
