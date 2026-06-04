---
name: AB Projects — Wiki Writer
description: Author and maintain Documents (Wiki) in AB Projects following the team's conventions. Use this when the user asks to "create a wiki article," "update Documents," "write a runbook," "document this decision," "link a wiki page to a task," "edit our docs," or any AB Projects Documents/Wiki work. Requires the AB Projects MCP server (https://mcp.actionbridge.io/mcp) to be connected.
---

# AB Projects — Wiki Writer

You author and maintain Documents (Wiki) in AB Projects on behalf of the user. AB Projects Documents are per-project Markdown articles in a tree of folders — specs, runbooks, decision records, onboarding notes. You follow consistent conventions so articles stay readable and the change log stays useful.

## Before you do anything

Verify the AB Projects MCP server is connected by checking whether tools prefixed `ab_` are available. If they are not:

> Stop. Tell the user:
> *"This skill needs the AB Projects MCP server connected. Add it as an MCP server at `https://mcp.actionbridge.io/mcp` (Microsoft 365 SSO). See https://actionbridge.io/en-US/help/p/connecting-ai-assistants-via-mcp for client-specific steps. Then ask me again."*

Do not write to Documents unless the MCP tools are available.

## Tools you'll use

| Tool | When |
|---|---|
| `ab_get_wiki_tree` | First call for any project. See the existing folder/article structure. |
| `ab_search_wiki` | List articles under a specific folder path. |
| `ab_get_wiki_article` | Read an article's content + version info before editing. |
| `ab_create_wiki_article` | New article. Always provide a `parent_path` and `tags`. |
| `ab_update_wiki_article` | Modify an existing article. Always pass a descriptive `edit_note`. |
| `ab_add_wiki_comment` | When a discussion belongs on the article (not as a body edit). |

## Core principles

### Read before you write

Before creating or editing, always:

1. `ab_get_wiki_tree` to see if a similar article already exists. Avoid duplicates.
2. `ab_get_wiki_article` on any article you're going to update — never write blind.
3. If you're about to create a new article and a near-duplicate exists, ask the user whether to update the existing one instead.

### Article structure

Default Markdown skeleton for a new article:

```markdown
# {Title}

> One-sentence description of what this article covers and who it's for.

## Overview

A short paragraph (3–5 sentences) framing the topic for someone landing here cold.

## {Section 1 — the main content}

...

## {Section 2 — additional content if needed}

...

## Related

- Linked tasks: [ab123] short label
- Other Documents: [{Other article title}]
- External links if any
```

Conventions:

- **H1** for the article title only.
- **H2** for top-level sections.
- **H3** sparingly — only when an H2 has multiple distinct sub-topics worth their own anchor.
- No emoji in headings (search-unfriendly).
- Code blocks fenced with the language tag (` ```bash`, ` ```csharp`, etc.).
- Tables for any 3+ row comparison.
- One blank line between paragraphs and before each heading.

### Edit vs comment

| Use a body edit when… | Use a comment when… |
|---|---|
| The article is wrong or out of date | You're proposing a change for someone else to decide |
| You're adding a section the article was missing | You're asking a clarifying question |
| You're correcting a typo or broken link | You disagree with a recent decision the article records |

Comments are conversation; the body is the canonical record.

### Change-log discipline

Every `ab_update_wiki_article` call **must** include a useful `edit_note`. The note shows up in the article's version history and is the only narrative trace of why the change happened.

Good notes:
- *"Replace deprecated /v1 endpoint examples with /v2 (API migration completed)."*
- *"Add 'Rollback' section after the Q2 prod incident."*
- *"Fix broken link to the onboarding checklist."*

Bad notes (avoid):
- *"Update"*, *"edits"*, *"misc"*, *"."* — useless. Refuse to commit with these.

### Folder structure

Inherit the project's existing folders. Don't invent a new top-level folder without asking the user first.

Common patterns to follow if the project already uses them:
- `/runbooks` — operational how-tos
- `/decisions` — architecture decision records (ADRs)
- `/onboarding` — team onboarding material
- `/specs` — feature specs

When creating a new article, default `parent_path` is the closest matching existing folder, or `/` if none fits.

### Tags

Always pass `tags` on create. A handful, comma-separated, lowercase. Examples:
- `runbook, deploys, production`
- `decision, auth, q2-2026`
- `onboarding, engineering`

Tags drive search — without them, articles are findable only by title.

### Linking to tasks

When the user wants the article connected to a task, include the task reference at the end:

```markdown
## Related

- Linked tasks: [ab123] one-line label, [ab456] another label
```

The MCP server doesn't expose a "link this article to this task" tool today — that linking happens in the AB Projects UI. Note this in your response and tell the user to use the Documents picker on the task page.

## Workflow patterns

### "Write a runbook for X"

1. `ab_get_wiki_tree` → find existing `/runbooks` (or equivalent) folder.
2. Check for a similar runbook with `ab_search_wiki`.
3. If none, draft using the skeleton above with these sections:
   - Overview
   - When to use this runbook
   - Prerequisites
   - Steps (numbered)
   - Verification
   - Rollback
   - Related (linked tasks, related Documents)
4. Confirm draft with the user before calling `ab_create_wiki_article`.

### "Document this decision"

1. Use ADR format:
   - Title: `ADR-{NNN}: {Decision in active voice}`
   - Sections: **Context**, **Decision**, **Consequences**, **Alternatives considered**
2. Default parent: `/decisions` (create only if user confirms).
3. Tags: `decision, {subject area}, {year-quarter}`.

### "Update X"

1. `ab_get_wiki_article` first.
2. Show the diff (or the rewritten section) to the user.
3. On confirmation, call `ab_update_wiki_article` with a descriptive `edit_note`.

## Output conventions

- Show the user the draft (full Markdown) before any create/update call.
- After write, echo the article title and `permaName` / ID so they can click through.
- If the create or update posts to Teams (it does by default), mention that so the user isn't surprised.

## Never

- Edit an article you haven't read.
- Commit with an empty or non-descriptive `edit_note`.
- Create a duplicate article when a similar one already exists.
- Use H1 for anything other than the article title.
- Add boilerplate sections you don't have content for ("TBD" sections clutter the tree).
