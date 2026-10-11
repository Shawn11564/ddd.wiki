# Git workflow

## The short version

- **One branch per item**, `ddd/<id>`, created from your base branch.
- Every commit carries a **`DDD-Item: <id>` trailer**, linking code to doc items.
- Passing tests make an item **awaiting review**. You review and merge.
- An item becomes **done** when you merge its branch, tick it in the doc, or say so.
- `.ddd/` is committed **only on the base branch**, as "chore(ddd): sync state".
- Your **plan doc is never committed** by the agent.
- The agent **never pushes, merges, rebases, opens PRs or deletes branches**
  unless you ask.

## Item states

```text
todo ──start──▶ in-progress ──tests pass──▶ awaiting-review ──you merge──▶ done
                     │                              │
                     └──question / tests fail──▶ blocked
any item deleted from the doc ──▶ removed   (kept for history; comes back if the item reappears)
```

| State | Meaning |
|---|---|
| `todo` | Not started |
| `in-progress` | Branch exists, being built |
| `awaiting-review` | Tests passed; waiting for you |
| `done` | Merged, ticked in the doc, or confirmed by you |
| `blocked` | Waiting on an answer or a fix (the reason is recorded) |
| `removed` | No longer in the doc |

## Merge detection

On every sync the agent checks each awaiting-review item. It counts as merged
when:

- one of its commits is in the base branch (normal merge or fast-forward), or
- a base-branch commit carries its exact `DDD-Item: <id>` trailer. That covers
  **squash merges** (GitHub keeps commit messages in the squash body by
  default) and **rebase merges**.

## Independent or stacked branches

Items branch from the base by default, so you can review and merge each on its
own. When two items edit the same code (say both add a function at the same
spot), sibling branches conflict when you merge the second one. Then the agent
**stacks** the later item on the earlier one's branch (`--from ddd/A`) and tells
you. Merging the stacked branch brings both items in. Merging only the first
leaves the second awaiting review, because each item tracks only its own
commits.

## Your uncommitted work

- The agent **refuses to start an item** while tracked files have uncommitted
  changes, and asks you what to do. It never stashes, resets or discards your
  work.
- Your **plan doc** and **untracked files** (build output, `__pycache__`, new
  files you haven't added) don't block it.
- The plan doc and `.ddd/` **keep their content across branch switches**. Your
  uncommitted plan edits and the latest status section stay in place while the
  agent hops between item branches.
- When it finishes an item, it lists untracked files on the item branch. If it
  forgot to commit a file the item needs, it goes back and commits it.

## Why `.ddd/` lives only on the base branch

If item branches committed `.ddd/`, every merge would conflict in
`items.json`. Instead the state floats in the working tree while the agent
switches branches, and gets committed on the base branch at the end of a run.
While a run is in progress, the agent switches branches with its own
`checkout` command instead of plain `git checkout`, so the state comes along.

## Projects without git

The agent offers to `git init`. If you decline, it builds in place without
branches and tracks states by hand: in progress, then awaiting review with test
notes, then done once you confirm.
