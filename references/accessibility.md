# Accessible interactive UI

Build with semantic HTML first. Use ARIA only when native semantics cannot express the behavior; ARIA labels do not repair a non-functional interaction.

## Controls and navigation

- Use `<button>` for actions and `<a>` for navigation. Do not make generic elements interactive without implementing the complete keyboard, focus, name, role, and state behavior.
- Every icon-only control needs an accessible name. Disabled controls must be visually and programmatically clear.
- Keep keyboard focus visible. Do not remove outlines without providing an equally visible replacement.
- Ensure a keyboard user can reach, operate, and leave every interactive region in a logical order.

## Forms and dynamic content

- Associate each input with a persistent visible label. Use placeholders as examples, not labels.
- Describe input requirements before submission when practical. Tie error text to the relevant field and move focus to an error summary or the first invalid field when the current product convention does so.
- Announce meaningful asynchronous status changes without interrupting the user. Do not use live regions for routine noise.
- Use semantic tables for tabular data and label charts with the key value or provide a text alternative when visual interpretation is required.

## Dialogs, menus, and disclosure

- Prefer native controls and established project primitives for dialogs, menus, selects, tabs, popovers, and tooltips.
- A modal dialog needs an accessible name, focus moved into it, focus contained while open, Escape dismissal when appropriate, and focus returned to its trigger on close.
- Do not hide information or controls on hover alone; touch and keyboard users need an equivalent path.

## Visual access and motion

- Meet contrast needs for text, controls, focus indicators, and important status information. Do not rely on color as the only signal.
- Respect `prefers-reduced-motion` for non-essential motion. Avoid flashing or motion that impairs reading, orientation, or control.
