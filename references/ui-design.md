# Deliberate frontend design

Create interfaces with a clear purpose and visual identity. A card, gradient, shadow, icon, animation, or familiar layout is not inherently bad; use it only when it improves hierarchy, comprehension, feedback, or brand expression. Do not add decoration merely to make a page feel “modern.”

## Before building

- Identify the primary user task, the primary action, and the information that must be noticed first.
- Choose a visual direction that fits the product and existing brand: typography, color hierarchy, density, and imagery. Do not default to the same dark navy SaaS page, purple-blue gradient, or glassmorphism treatment.
- Use existing design tokens, components, and patterns when available. When they are absent, define a small, consistent set of type sizes, spacing steps, colors, radii, borders, shadows, and interaction states rather than choosing values ad hoc.

## Layout and hierarchy

- Give primary, secondary, and supporting content visibly different weight. Let the content determine the layout instead of forcing every section into a centered hero or three-column card grid.
- Use containers and cards only when they group related content, establish a useful boundary, or support an interaction. Avoid cards within cards, identical card treatments for unrelated content, and a background box around every element.
- Establish rhythm with a deliberate spacing scale and aligned edges. Vary section composition when the content needs it; do not vary it randomly.
- Make mobile a designed layout, not a compressed desktop. Check narrow widths for overflow, readable type, touch targets, wrapping, navigation, and any desktop-only interaction.

## Type, color, and imagery

- Use typography to communicate hierarchy and personality. Keep a coherent type scale, limited weights, readable line length, and adequate contrast; do not use oversized bold headings or gradient text as a substitute for hierarchy.
- Use color with roles: surfaces, text, muted text, borders, feedback, and one or few purposeful accents. Meet contrast needs and avoid arbitrary rainbow palettes, low-contrast muted text, and decorative gradients everywhere.
- Use icons only when they improve recognition or scanning. Keep style, stroke, and size consistent, and do not replace clear labels with ambiguous symbols.
- Use illustrations, screenshots, testimonials, metrics, charts, logos, and activity data only when they are real, relevant, and product-specific. Never invent social proof, analytics, reviews, users, notifications, or customer logos.

## Actions, forms, and data

- Make one action primary in each context. Secondary actions should be quieter; do not repeat competing CTAs or make every link look like a button.
- Keep controls consistent in size, label, radius, focus, disabled, hover, and error behavior. Labels remain visible; placeholders do not replace them.
- In dashboards, choose metrics and charts that answer a real question. Label data, use a restrained semantic palette, and avoid fabricated trends, decorative sparklines, and KPI cards that do not inform a decision.

## Motion and polish

- Animate only to show causality, feedback, progress, spatial change, or focus. Keep duration short and motion interruptible.
- Respect `prefers-reduced-motion`. Do not use scroll hijacking, perpetual motion, cursor effects, parallax, entry animations on every element, or hover effects that obstruct use.
- Use shadows, blur, borders, and depth sparingly and consistently. Depth should clarify layering or interactivity, not decorate every component.

## Final visual review

- Remove any element that does not explain, group, navigate, or enable an action.
- Check whether repeated motifs (pills, badges, cards, icons, gradients, shadows, reveals) have a specific reason each time.
- Verify keyboard focus, hover, disabled, loading, empty, error, and success states.
- Test at narrow and wide viewports. Confirm no horizontal overflow, clipped text, awkward wraps, tiny touch targets, or inaccessible contrast.
