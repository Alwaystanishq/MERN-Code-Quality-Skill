# MERN Code Quality Skill

A repository-local skill for coding agents working on MERN applications. It guides secure, maintainable, testable backend and frontend work, including deliberate UI design that avoids generic AI-generated patterns.

## Use in this repository

Agents that honor [AGENTS.md](AGENTS.md) should read [SKILL.md](SKILL.md) before starting a coding, review, refactor, debugging, API, database, or test task.

Use the relevant reference for the task:

- [Backend quality](references/backend.md): Express, APIs, MongoDB, Mongoose, authentication, and errors.
- [Frontend quality](references/frontend.md): React state, effects, components, forms, and client API usage.
- [Deliberate UI design](references/ui-design.md): visual hierarchy, responsive layouts, motion, data display, and avoiding repetitive AI-slop patterns.
- [Accessibility](references/accessibility.md): keyboard behavior, focus, forms, dialogs, contrast, and motion preferences.
- [Verification](references/verification.md): focused tests, checks, and handoff evidence.

## Structure

```text
.
├── AGENTS.md                 # Repository instructions for compatible agents
├── SKILL.md                  # Skill entry point and reference routing
├── agents/openai.yaml        # Optional Codex/OpenAI skill metadata
└── references/               # Task-specific guidance
```

## Principles

- Make the smallest complete change.
- Validate and authorize all untrusted API input.
- Keep UI states, accessibility, and responsive behavior complete.
- Use visual treatment only when it improves comprehension, hierarchy, feedback, or brand expression.
- Never invent product data, social proof, metrics, testimonials, or customer claims.
- Report only tests and checks actually run.

## Validation

Run the installed skill validator from the repository root:

```sh
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py .
```
