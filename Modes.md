# Modes

| Invocation | Mode | Builds? |
|---|---|---|
| `/ddd`, `/ddd menu`, "what should I work on next?" | [Menu](#menu-mode) | What you pick |
| `/ddd auto`, `/ddd auto 3`, "build the next items from the doc" | [Auto](#auto-mode) | `[next]` items, by itself |
| `/ddd status`, "where are we?" | [Status](#status-mode) | Nothing |
| `/ddd setup`, or the first run | [Setup](Getting-Started#first-run) | Nothing |

With the plugin install, prefix the command: `/ddd:ddd auto`. In Codex, just ask:
"ddd auto".

## Every run starts with a sync

Before anything else the agent:

1. reads the doc (for a Google Doc, through your MCP connector);
2. compares it with its last snapshot: new, edited, moved, removed, queued
   or ticked items;
3. **asks you about anything it is unsure of**, all in one message, with a
   recommendation for each question:

   > 1. "Night theme" looks like the old "Dark mode" (same description). Same item? *(I think yes.)*
   > 2. You edited "Login form" after I built it (branch `ddd/login`). Rebuild, or keep it as built?

4. records the result in `.ddd/`;
5. checks git for merged branches and marks those items done;
6. tells you in a few lines what changed.

## Menu mode

The agent shows the top candidates, one line each, with a reason:

```text
1. Login form                  queued [next]
2. Remember-me option          queued [next]
3. Export reports              edited 3 times this week ("hot")
4. Password reset              new since last run
Blocked: Dark mode (waiting on design tokens)
```

The ranking comes from these signals, highest first:

1. work already **in progress** (resume it);
2. **queued** with `[next]`;
3. **hot**: items you keep editing (recent edits count more; the half-life
   defaults to 7 days);
4. **new** since the last run;
5. position in the doc (earlier first).

The agent adds its own judgment on top of that ranking (dependencies, size,
risk, what the code already has) and says when its order differs. Then it waits
for you to pick, builds what you chose, and reports.

## Auto mode

- Builds **only `[next]` items**, in doc order. In-progress items come first.
- Re-reads the doc **before every item**, so edits you make mid-run are picked
  up.
- Writes the status section **after every item**, so the doc stays current
  while it works.
- **Stops** when:
  - the queue is empty;
  - it has built `N` items (`/ddd auto 3`, or `auto.max_items` in config);
  - it needs your input: an ambiguous item, an uncertain doc change, failing
    tests or uncommitted work in your tree.

  When it stops for input, it records the question in the status section and
  in comments, then stops. To make it skip the item and carry on instead, set
  `auto.on_blocker` to `skip`.
- If nothing is queued, it says so and builds nothing.

Each item goes through the same build loop:

1. create or resume branch `ddd/<id>` from the base branch;
2. read the item, its description, acceptance criteria and surrounding doc;
3. implement it in small commits, each tagged `DDD-Item: <id>`;
4. add tests for the `Done when:` lines and run the test command;
5. tests pass: the item becomes **awaiting review**, and the agent switches
   back to the base branch. Tests fail: the item becomes **blocked**, with
   the reason.

Items become **done** only when you merge them, tick them, or say so. Details:
[Git workflow](Git-Workflow).

## Status mode

A sync plus a report (what changed, what is in progress, what awaits review,
open questions) with no building. Handy after editing the doc, to check how the
agent read your changes.
