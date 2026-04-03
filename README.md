# pywa Copilot Skill

A [GitHub Copilot skill](https://code.visualstudio.com/docs/copilot/customization/agent-skills) for the [`pywa`](https://github.com/david-lev/pywa) / [`pywa_async`](https://pypi.org/project/pywa/) WhatsApp Cloud API Python packages.

Gives Copilot deep knowledge of:
- `WhatsApp` client initialization (sync/async)
- All `send_*` methods and media handling
- Handlers, decorators, and handler priority
- Filters and filter composition
- Listeners (`wait_for_reply`, `wait_for_click`, etc.)
- `CallbackData` (type-safe callback encoding)
- Templates (creation, components, sending)
- WhatsApp Flows (sending, lifecycle handling, management)
- Error handling

## Installation

Clone this repo into your Copilot skills folder under the name `pywa-usage`:

### Personal (works in all your projects)

```bash
git clone https://github.com/david-lev/pywa-copilot-skill ~/.copilot/skills/pywa-usage
```

> Also works at `~/.agents/skills/pywa-usage` or `~/.claude/skills/pywa-usage`

### Project-level (shared with your team via git)

```bash
git clone https://github.com/david-lev/pywa-copilot-skill .github/skills/pywa-usage
```

> Also works at `.agents/skills/pywa-usage` or `.claude/skills/pywa-usage`

## Usage

Type `/pywa-usage` in Copilot Chat, or just describe what you want — Copilot will load the skill automatically when working with pywa code.

**Example prompts:**
- `/pywa-usage build an echo bot with Flask`
- `/pywa-usage add a callback button with type-safe CallbackData`
- `/pywa-usage create and send an order confirmation template`
- `/pywa-usage handle incoming WhatsApp Flows with DATA_EXCHANGE`
- `/pywa-usage async bot with FastAPI that listens for replies`
