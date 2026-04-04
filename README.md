# pywa Agent Skill

An AI agent skill for the [`pywa`](https://github.com/david-lev/pywa) / [`pywa_async`](https://pypi.org/project/pywa/) WhatsApp Cloud API Python packages.

The core guidance is plain Markdown plus structured references, so it can be used with GitHub Copilot, Claude-based workflows, and other coding agents that support skill folders or repository instruction files.

It gives an agent deep knowledge of:
- `WhatsApp` client initialization (sync/async)
- All `send_*` methods and media handling
- Handlers, decorators, and handler priority
- Filters and filter composition
- Listeners (`wait_for_reply`, `wait_for_click`, etc.)
- `CallbackData` (type-safe callback encoding)
- Templates (creation, components, sending)
- WhatsApp Flows (sending, lifecycle handling, management)
- Error handling

## Compatibility

- `SKILL.md` is the canonical skill definition for tools that support skill packs.
- `AGENTS.md` provides a generic entry point for agent frameworks that auto-read repo instructions.
- `CLAUDE.md` provides a Claude-friendly entry point and points back to the same shared docs.
- The `references/` directory contains the detailed pywa knowledge used by all of the above.

## Installation

Clone this repo into a skills folder under the name `pywa-usage`:

### VS Code / Copilot

Personal:

```bash
git clone https://github.com/BelloAngo/pywa-copilot-skill ~/.copilot/skills/pywa-usage
```

Project-level:

```bash
git clone https://github.com/BelloAngo/pywa-copilot-skill .github/skills/pywa-usage
```

### Claude-compatible setups

Personal:

```bash
git clone https://github.com/BelloAngo/pywa-copilot-skill ~/.claude/skills/pywa-usage
```

Project-level:

```bash
git clone https://github.com/BelloAngo/pywa-copilot-skill .claude/skills/pywa-usage
```

### Generic agent skill folders

Personal:

```bash
git clone https://github.com/BelloAngo/pywa-copilot-skill ~/.agents/skills/pywa-usage
```

Project-level:

```bash
git clone https://github.com/BelloAngo/pywa-copilot-skill .agents/skills/pywa-usage
```

If your tool does not natively support `SKILL.md`, you can still point it at this repository and have it read `AGENTS.md`, `CLAUDE.md`, or the files in `references/` directly.

## Usage

How you invoke the skill depends on the agent:

- In Copilot Chat, use `/pywa-usage` or ask for pywa help in natural language.
- In Claude-style workflows, invoke the installed skill if your setup supports named skills, or ask the agent to use the pywa skill/docs from this repo.
- In generic agent frameworks, load this repo's skill folder or point the agent at `AGENTS.md` plus the relevant reference docs.

**Example prompts:**
- `/pywa-usage build an echo bot with Flask`
- `/pywa-usage add a callback button with type-safe CallbackData`
- `/pywa-usage create and send an order confirmation template`
- `/pywa-usage handle incoming WhatsApp Flows with DATA_EXCHANGE`
- `/pywa-usage async bot with FastAPI that listens for replies`
