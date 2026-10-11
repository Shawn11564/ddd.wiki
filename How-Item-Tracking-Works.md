# How item tracking works

The point of `ddd` is that you can reformat your plan freely. To support that,
the agent has to recognise "the same item" after you reword, move or
restructure it. This page explains how, and why it sometimes asks.

## Ids

Every item gets a stable **id**:

- a tagged item uses its tag: `{#login}` is `login`;
- an untagged item gets a slug of its title when first seen: "Password reset by
  email" is `password-reset-by-email`.

**The id never changes when you rename the item**, so its branch (`ddd/<id>`),
commits and history stay linked. Adding a tag later re-ids the item to the
tag; the old id is kept as an alias.

## Matching, step by step

On each sync, every item in the doc is matched against the tracked items, in
this order:

1. **Answers you gave**: a match you confirmed in this sync.
2. **Tag**: `{#tag}` equals a tracked id or alias.
3. **Identical text**: same kind, title and description. If two items are
   identical (two "Write tests" tasks), each goes to the one under the same
   parent.
4. **Similarity**: a score from 0 to 1 combining:
   - title similarity,
   - overlap of description words,
   - whether the parent matches,
   - relative position in the doc.

   Turning a heading into a task costs 15%. Matching an item you had deleted
   earlier costs 10%.

| Score | Outcome |
|---|---|
| 0.78 and up | Matched **silently** |
| 0.55 to 0.78 | **Proposed**: the agent asks you to confirm |
| below 0.55 | Treated as a **new** item. If a removed item scores at least 0.35 against it, the agent asks whether it was a rename. |

The agent also flags:

- **Possible split**: a new item mostly made of text from an existing one.
- **Possible merge**: a removed item whose text now lives in another item that
  changed.

## Examples

These are from the [matching evals](https://github.com/Shawn11564/ddd/tree/main/evals/matching),
which run on every commit:

| Edit | Result |
|---|---|
| "Pasword reset" to "Password reset" | matched silently, *renamed* |
| sections reordered | no changes at all |
| task moved under a new heading | matched silently, *moved* |
| `## Dark mode` heading turned into `- [ ] Dark mode` under "Later" | matched silently, *moved* |
| `## Dark mode` renamed to `## Night theme`, same description | **asks** |
| "Remember-me option that keeps the session for 30 days" rewritten as "Keep users signed in for 30 days (remember me)" | **asks** |
| `{#auth}` added to "Sign-in" | matched, id becomes `auth` |
| "Export reports" split into "...as CSV" and "...as PDF" | CSV half matched; PDF flagged as a possible split |
| two tasks merged into one | **asks** about both |
| Google Docs export (escaped `\[next\]`, bold headings, `☐` boxes) | no changes at all |
| status section added or changed | no changes, same doc hash |

## Why it asks instead of guessing

A wrong match is worse than a question: it attaches the wrong branch, history
and state to an item, and nothing else would notice. So uncertain matches,
splits and merges always go to you. In auto mode with nobody present, the
agent records the question and stops.

## Conflicts

Some doc changes clash with work the agent has done:

| Conflict | When | What the agent asks |
|---|---|---|
| `changed-after-build` | you edited an item that is in progress, awaiting review or done | rebuild it to match, or keep it as built? |
| `removed-while-active` | you deleted an item that is in progress or awaiting review | drop the work, or keep it? |
| `checked-while-active` | you ticked an item the agent is still building | is it done, or should it continue? |

## Hot items

Each rename, edit, restore or `[next]` adds a timestamp to the item. The hot
score adds up those timestamps, with older ones counting for less (the weight
halves every 7 days by default). Items you keep coming back to rank higher in
menu mode. The agent only sees edits when it syncs, so several edits between
two runs count once.
