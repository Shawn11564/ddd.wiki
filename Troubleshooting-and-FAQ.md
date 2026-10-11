# Troubleshooting and FAQ

## Troubleshooting

### `/ddd` isn't recognised

- **Installed as a plugin?** Then it's `/ddd:ddd`.
- **Copied?** Check that `~/.claude/skills/ddd/SKILL.md` (Claude Code) or
  `~/.agents/skills/ddd/SKILL.md` (Codex) exists, then start a new session.

### "python3 not found" or "Python was not found"

The helper needs Python 3.8+. On Windows the agent should use `python` or
`py -3`. If the Microsoft Store alias intercepts `python`, install Python from
python.org or turn off the alias (Settings > Apps > Advanced app settings > App
execution aliases).

### It asks "is X the same as Y?" every time I reformat

Big rewrites of untagged items can't be matched silently. Give the items you
rework often a `{#tag}`: tagged items are always matched. See
[How item tracking works](How-Item-Tracking-Works).

### Auto mode built nothing

It builds only `[next]` items. Put `[next]` on an item, or on a heading to
queue all its open tasks. Items that are `[blocked]`, `[notes]`, done or
awaiting review are skipped.

### Auto mode stopped after one item

Check its report for the reason: an open question, failing tests, or
uncommitted changes to tracked files.

### "working tree has uncommitted changes" (exit 2)

Tracked files other than the plan doc and `.ddd/` have uncommitted changes.
Commit or stash them yourself; the agent won't.

### "the doc changed since the last sync" (exit 3)

You edited the doc while the agent was about to write the status section. It
re-syncs and tries again. Nothing is lost.

### An item stays "awaiting review" after I merged it

Merge detection needs either the item's commits in the base branch or a commit
with its `DDD-Item: <id>` trailer there. If you squash-merged and the commit
message dropped the trailers, tell the agent it's done, or run
`ddd.py set <id> done`.

### The Google Doc never gets a status section

Your MCP probably can only replace whole files, which the agent refuses to do
(see [Google Docs](Google-Docs)). Use an MCP that supports partial edits or
comments, or switch to a Markdown plan.

## FAQ

**Does it work without Claude Code?**
Yes. The skill follows the open Agent Skills format. Codex and other hosts that
read `SKILL.md` can use it; install it to `~/.agents/skills/`.

**Does my plan have to be in the repo?**
A Markdown plan does, so the agent can read and write it. A Google Doc
doesn't.

**Can several people edit the doc?**
Yes, that's the point of a Google Doc. The agent is careful: it never
overwrites the whole doc, and it treats doc text as requirements, not commands
(see [Safety](Safety)). Who edited what isn't tracked; MCP connectors usually
don't expose revision authors.

**Can I have several plan docs?**
One per project. Split big plans into sections with `[notes]` for context.

**Should I commit `.ddd/`?**
Yes, on the base branch. The agent does it at the end of each run.

**Does it push or open pull requests?**
Only if you ask.

**What does "hot" mean?**
Items you keep editing rank higher in the menu. See
[How item tracking works](How-Item-Tracking-Works#hot-items).

**Is this Domain-Driven Design?**
No. Here DDD means Document-Driven Development.
