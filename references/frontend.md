# Frontend quality

## State and data

- Keep server state, form state, URL state, and local UI state distinct. Use the project's existing fetch/query/form utilities.
- Render loading, empty, error, and success states for asynchronous views. Disable or deduplicate pending mutations, and provide a recovery path after an error.
- Preserve state immutably; use functional updates when deriving the next value from the previous value.
- Keep filters, pagination, and shareable view state in the URL when that matches the existing application pattern.
- Use record identity for list keys, not array indexes in mutable lists.

## Effects and components

- Use `useEffect` only to synchronize with an external system. Include complete dependencies and cancel or ignore stale asynchronous work.
- Derive values during render when possible; do not create effects solely to mirror props into state.
- Keep components responsible for one coherent UI concern. Extract a component only when it is reused or the parent can no longer be understood at a glance.
- Reuse established components and tokens instead of introducing a competing local pattern.

## Forms and interaction

- Keep visible labels, errors, focus, disabled, pending, and success states consistent. Surface validation near the field or action that needs correction.
- Make controls keyboard-accessible and give icon-only controls an accessible name. Follow [accessibility.md](accessibility.md) for interactive UI details.
- Client validation and visibility controls improve UX but never replace server-side validation or authorization.
