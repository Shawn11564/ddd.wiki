# Google Docs

`ddd` never talks to Google itself and holds no credentials. Your agent reads
the doc through whatever Google Drive or Google Workspace **MCP server** is
connected, and hands the text to the skill. So the skill works anywhere such an
MCP works, and what it can do depends on that MCP.

## Setup

```text
/ddd setup
The planning doc is https://docs.google.com/document/d/<id>/edit
```

The agent then checks what the connected MCP can do and remembers it:

| Capability | Used for | Without it |
|---|---|---|
| **Read** a doc (Markdown export preferred) | every sync | The skill can't use the doc: connect an MCP, or switch to a Markdown file |
| **Partial edit** (replace a range, find-and-replace, insert at the end) | writing the status section | No status section in the doc |
| **Comments** (create; replies and listing are a bonus) | status and questions next to each item | Status goes in the status section only |

## Reading

Markdown export is best: headings and checkboxes survive. The parser
understands Google's Markdown export quirks (escaped `\[next\]` and `\{#tag\}`,
bold headings, `☐`/`☑` checklists). Plain text works for checkbox tasks, tags
and markers, but headings flatten into ordinary lines, so features (headings)
aren't recognised.

## Writing: the status section is written only if the MCP can edit part of the doc

Many Drive connectors can only "update file", which **replaces the whole
document**. The agent will **not** do that to your doc, because it:

- destroys formatting, suggestions and comment anchors;
- overwrites anything you typed since the agent read the doc.

With partial edits available, the agent re-reads the doc and confirms you
haven't edited it since the sync. Then it replaces only the `DDD Status`
section, or appends one at the end.

## Comments

If the MCP can create comments, the agent posts one per item state change,
quoting the item:

```text
[ddd] {#login} awaiting review: branch ddd/login, tests pass (npm test)
[ddd] question on "Export reports": CSV only, or CSV and XLSX?
```

It records comment ids, so later updates go into the same thread when the MCP
supports replies. If the MCP can list comments, your replies to its questions
count as answers on the next run.

## Neither partial edits nor comments

The doc is read-only to the agent. Status lives in `.ddd/` and in the agent's
chat report. It tells you this once.

## Prefer a Markdown file?

```text
/ddd setup
Switch the plan to docs/plan.md
```

The agent re-initialises `.ddd/` for the Markdown file
(`ddd.py init --doc docs/plan.md --force`). With a Markdown file, the status
section is always written. There are no comments.
