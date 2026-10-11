# The .ddd folder

The agent's memory lives in `.ddd/` at your project root. It is committed on
the base branch, so it survives fresh clones and is shared with collaborators.

| File | Committed | Holds |
|---|---|---|
| `config.json` | yes | Settings: doc location, base branch, test command, ... ([reference](Script-Reference#config)) |
| `items.json` | yes | Every tracked item: id, title, state, branch, commits, edit history, flags, comment ids |
| `snapshot.md` | yes | The doc as of the last sync. Git history keeps the older versions. |
| `log.jsonl` | yes | Append-only audit trail |
| `README.md` | yes | A note for humans |
| `tmp/` | no | Fetched doc text and the pending diff (gitignored) |

**Don't edit `items.json` by hand.** The agent changes state only through the
helper script, which keeps ids, aliases and history consistent.

## The audit trail

Each line of `log.jsonl` is one event:

| Event | Recorded when |
|---|---|
| `init` | setup |
| `sync` | each accepted sync, with doc hash and counts |
| `doc-change` | an item is new, renamed, edited, moved, queued, ticked, removed, ... |
| `conflict` | a doc change clashes with built work |
| `split` / `merge` | you confirmed a split or merge |
| `state` | an item changes state (with branch, commits, test summary, question) |
| `commit` | the agent commits for an item |
| `status-write`, `config` | the status section was written / a setting changed |

Together with the commit trailers, this answers "which doc change led to which
code". To see one item's history, ask the agent, or run:

```sh
python <skill-dir>/scripts/ddd.py log --item login
git log --grep "DDD-Item: login"
```

## Starting over

To reset tracking (the doc is untouched), delete `.ddd/` and run `/ddd setup`.
Items get fresh ids, and old branches are no longer linked to them.
