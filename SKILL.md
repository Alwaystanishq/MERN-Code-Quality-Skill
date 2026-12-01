---
name: mern-code-quality
description: Review, build, or refactor MERN applications for secure, maintainable, and testable code. Use for React, Node.js/Express, MongoDB/Mongoose, API, authentication, validation, error handling, and performance work; do not use for non-MERN stacks unless the same boundaries apply.
---

# MERN Code Quality

Produce the smallest complete change that protects the boundaries between browser, API, database, and authorization. Follow the repository's existing structure and tooling before adding patterns or dependencies. The outcome is code that is safe at trust boundaries, understandable to maintainers, usable in the interface, and verified by relevant evidence.

## Workflow

1. Identify the user-facing behavior and the smallest affected surface: caller, route/component, shared utility, model/query, middleware, and tests.
2. Trace changes across their boundary. For APIs: request, validation, authentication, authorization, logic, response, persistence. For UI: state, loading/error/empty/success behavior, interaction, and responsive layout.
3. Reuse the existing validation, error, logging, auth, data-fetching, component, and test utilities.
4. Make a focused change. Preserve existing public contracts unless the request explicitly changes them.
5. Verify the behavior at the most failure-prone boundary, then run the narrowest available project checks. Report only checks actually run.

Never log or expose secrets, tokens, passwords, authorization headers, or sensitive records. Do not fabricate product data, social proof, analytics, testimonials, or customer claims in the UI. Do not introduce dependencies, architecture layers, or unrelated refactors without a task need.

## Read the relevant reference

- For Node.js, Express, API, Mongoose, auth, or database work, read [references/backend.md](references/backend.md) and [references/verification.md](references/verification.md).
- For React components, hooks, forms, state, or API consumption, read [references/frontend.md](references/frontend.md) and [references/verification.md](references/verification.md).
- For any visual UI, page, dashboard, component, or responsive-layout design, also read [references/ui-design.md](references/ui-design.md) and [references/accessibility.md](references/accessibility.md).
- For accessibility fixes or interactive controls, read [references/accessibility.md](references/accessibility.md).
- For tests, linting, builds, regression checks, or handoff without a product-code change, read [references/verification.md](references/verification.md).
