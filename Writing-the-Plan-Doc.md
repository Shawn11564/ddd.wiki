# Writing the plan doc

Write however you like: the agent reads prose. A handful of optional
conventions make it predictable.

## A complete example

```markdown
# Project plan

## Background [notes]

Who it's for, constraints, decisions. Context only, never work.

## Sign-in {#auth} [next]

Users sign in with email and password.

- [ ] Login form {#login}
  - Done when: invalid credentials show an inline error
- [ ] Remember-me option that keeps the session for 30 days
- [x] Logout button

## Export reports

Done when: a signed-in user can download the monthly report as CSV.

## Dark mode [blocked]

Waiting on design tokens.

## DDD Status

(the agent writes this section; leave it to it)
```

## Items

| You write | The agent sees |
|---|---|
| `## Heading` (any level) | A **feature**. Nested headings nest. |
| `- [ ] text` or `1. [ ] text` | A **task** under the nearest heading, or under a less-indented task |
| `- [x] text` | A task **you** marked done |
| `☐ text` / `☑ text` | The same, as Google Docs exports checklists |
| Any other line | The **description** of the item above it. Indented lines under a task belong to that task. |
| `Done when: ...` or `Acceptance: ...` | **Acceptance criteria**. The agent writes tests for them. |

- A heading **with tasks** is a group: the agent builds the tasks, not the heading.
- A heading **without tasks** but with a description is built as one item.
- A heading whose tasks are **all done** counts as complete.
- Code blocks are description text, never items.

## Markers

Put a marker anywhere on an item's line. It applies to everything nested under it.

| Marker | Effect |
|---|---|
| `[next]` | **Queued.** `ddd auto` builds queued items in doc order, and the menu ranks them first. |
| `[blocked]` | **Off limits** until you remove it. Listed as blocked in the menu. |
| `[notes]` | **Context only**, never work: background, ideas, decisions. |
| `{#tag}` | **Pins identity.** The agent tracks the item by this tag however much you reword or move it. Letters, digits, `-` and `_`. It also names the branch: `{#login}` is built on `ddd/login`. |

### When to use tags

Tags are optional. Without one, the agent recognises an item by its title,
description, parent and position (see
[How item tracking works](How-Item-Tracking-Works)). Small rewrites are matched
silently; big rewrites make it ask you. Tag items you expect to rewrite
heavily, and items you want a short branch name for. Adding a tag later is
safe: the item keeps its history and the old id becomes an alias.

## What you can do freely

| You... | The agent... |
|---|---|
| reword, reorder, change heading levels | follows silently |
| move an item to another section | follows, and reports it as moved |
| turn a heading into a checkbox, or back | follows |
| rewrite an item beyond recognition | asks "is X the old Y?" |
| split one item into two | proposes which half is the original and asks |
| merge two items | proposes the merge and asks |
| delete an item | stops tracking it. If it was mid-build, it asks first. |
| tick a box | marks the item done |
| untick a box | reopens the item |
| edit an item it already built | flags it and asks whether to rebuild |

## The status section

The agent maintains one section headed **`DDD Status`**, at the end of the doc
by default. It lists:

- **In progress**: item, branch
- **Awaiting review**: item, branch
- **Blocked / questions**: item and the open question
- **Recently done**: up to 10 items the agent built

Anything you type inside that section is overwritten on the next write. The
section never counts as a doc change and never produces items. The heading
text is configurable (`status_section` in [config](Script-Reference#config)).

## Answering the agent's questions

When the agent hits something ambiguous in auto mode, it marks the item
blocked and records the question in the status section (and as a doc comment
on Google Docs, if possible). Answer in any of these ways:

- reply in chat on the next run,
- reply to its comment (Google Docs, if the connector can read comments),
- or edit the item in the doc so it's no longer ambiguous.
