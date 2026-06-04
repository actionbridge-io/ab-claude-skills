# AB Projects — Claude Skills

Claude Skills that pair with the **AB Projects** MCP server.

The MCP server gives Claude the *tools* to read and change your AB Projects tasks, projects, and Documents (Wiki). These Skills give Claude the *patterns* — how to use those tools well for common rituals like cross-project triage, daily standups, and Wiki maintenance.

## What's in this repo

| Skill | When Claude loads it |
|---|---|
| [`ab-project-manager`](./ab-project-manager/) | Cross-project triage, risk-flagging, reassignment, sprint planning |
| [`ab-standup-reporter`](./ab-standup-reporter/) | Daily and weekly status reports from your task data |
| [`ab-wiki-writer`](./ab-wiki-writer/) | Authoring and maintaining Documents (Wiki) with the team's conventions |

Each skill is a single `SKILL.md` with YAML frontmatter and instructions Claude reads when the user's request matches the skill's description.

## Required: the AB Projects MCP server

These Skills assume the AB Projects MCP server is connected. Without it, the tools they reference don't exist and the skill will tell the user to connect before proceeding.

**Connect:**

| Client | URL |
|---|---|
| Claude.ai / Claude Desktop | `https://mcp.actionbridge.io/mcp` |
| ChatGPT, Cursor, Windsurf, others | Same URL, OAuth 2.0 (Microsoft 365 SSO) |

See the [AB Projects help center → Connecting AI Assistants via MCP](https://actionbridge.io/en-US/help/p/connecting-ai-assistants-via-mcp) for client-specific setup.

## Installing a skill

Skills are installed by Claude clients that support the Anthropic Skills directory. Once these are listed there, you'll find them by name. To use locally before that:

1. Clone or download this repo.
2. Point your Claude client's skills directory at the folder (`ab-project-manager`, etc.).
3. Confirm the AB Projects MCP server is also connected.

## What you'll be able to ask

After connecting both the MCP server and a skill, things like:

- *"Give me my standup."* → `ab-standup-reporter`
- *"What should I work on next across all my projects?"* → `ab-project-manager`
- *"Triage the Acme Launch project — who's overloaded?"* → `ab-project-manager`
- *"Write a runbook for the deploy process in the Platform project."* → `ab-wiki-writer`

Skills compose naturally with the MCP server's prompt menu (`/ab-standup`, `/ab-weekly-review`, `/ab-create-task`, `/ab-find-blocked`, `/ab-wiki-recap`).

## License

MIT — see [LICENSE](./LICENSE).

## About AB Projects

AB Projects is the team task-management platform built for the AI era — tasks live natively in Microsoft Teams, Outlook mail, and Outlook Calendar, and AI assistants work the same tasks through MCP that human teammates work through the UI.

- Website: <https://actionbridge.io>
- Help center: <https://actionbridge.io/en-US/help/>
- MCP server: <https://mcp.actionbridge.io/mcp>
- Bug reports: <https://actionbridge.io/en-US/contact>
