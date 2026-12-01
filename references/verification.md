# Verification and handoff

## Minimum evidence

- Run the narrowest relevant project check first: affected test, then lint, typecheck, build, or integration tests when available.
- For behavior changes, add or update a focused test at the boundary likely to regress: API response, authorization, validation, data constraint, or component state.
- Inspect changed responses for sensitive fields and ensure protected queries are scoped correctly.
- For UI work, check the keyboard path, visible focus, loading/error/empty/success states, and narrow viewport behavior.
- Do not claim a check passed unless it was run. State unavailable checks and remaining risk plainly.

## Useful coverage targets

| Change | Prove |
| --- | --- |
| Protected endpoint | Unauthenticated, unauthorized, and authorized paths |
| Create/update endpoint | Valid request, invalid input, and forbidden fields |
| Data query | Tenant/owner scoping and absent-record behavior |
| Async component | Loading, error, empty, success, and duplicate submission behavior |
| Interactive UI | Keyboard access, focus, semantic name, and narrow viewport behavior |
| Visual design | Content hierarchy, contrast, no fabricated product evidence, and intentional decoration |

## Stop condition

Stop once the requested behavior works, relevant callers and tests are updated, and the applicable checks have passed. Do not expand a focused change into a broad cleanup.
