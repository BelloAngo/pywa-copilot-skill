# pywa Agent Instructions

Use this repository when writing code with `pywa` or `pywa_async`.

## Scope

- WhatsApp client setup for sync and async apps
- Message, media, template, and Flow sending
- Webhook handlers, filters, and listener patterns
- `CallbackData` usage for structured callback payloads
- Error handling and pywa-specific constraints

## Primary Sources

- Read `SKILL.md` for the canonical skill definition.
- Read `references/client-init.md` for constructor details.
- Read `references/handlers.md` for decorators, update types, and priorities.
- Read `references/filters.md` for filter composition and built-ins.
- Read `references/templates.md` for template creation and sending.
- Read `references/flows.md` for Flow sending and lifecycle handling.

## Critical Rules

1. Use `pywa` for sync code and `pywa_async` for async code. Do not mix imports.
2. Use `async def` handlers with `pywa_async`.
3. Use Flask for sync webhook serving and FastAPI for async webhook serving.
4. Keep button callback payloads within the pywa limits; prefer `CallbackData` for structured values.
5. When handling media URLs, fetch them fresh because they expire.
6. Keep webhook validation enabled unless you have a deliberate reason not to.

## Working Pattern

1. Identify whether the user needs sync or async code.
2. Match imports, server framework, and handler style to that mode.
3. Pull examples and constraints from the relevant file in `references/`.
4. Generate code that follows pywa naming and typing conventions.