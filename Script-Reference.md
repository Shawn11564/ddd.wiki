# Script reference

The agent drives everything through `skills/ddd/scripts/ddd.py` (Python 3.8+,
standard library). You rarely need it yourself, but it is handy for inspecting
state or debugging.

```sh
python3 <skill-dir>/scripts/ddd.py <command> [options]   # Windows: python or py -3
```

Run it from the project root, or pass `--root PATH`. Every command prints JSON.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | OK |
| `1` | Error: read the `error` field |
| `2` | Input needed: unresolved matches, uncommitted work, ... (the JSON says what) |
| `3` | The doc changed since the last sync: re-sync, then retry |

## Commands

| Command | Does |
|---|---|
| `init --doc PATH\|URL [--base B] [--test CMD] [--force]` | Create `.ddd/` for a Markdown path or a Google Docs URL |
| `info` | Config, state counts, flags, current branch, uncommitted files |
| `parse FILE` | Print the items parsed from a doc (no state needed) |
| `diff [FILE]` | Compare the doc with the last sync. FILE is required for Google Docs (fetched text). |
| `accept [--match K=ID] [--new K] [--split ID=K,K] [--merge ID,ID=K] [--accept-proposed]` | Apply the pending diff with your answers |
| `rank [--queued] [--limit N]` | Work candidates with signals; `--queued` for auto mode |
| `items [--state S]` | List tracked items |
| `show ID` | Full record for one item |
| `set ID [STATE] [--note T] [--question T] [--branch B] [--commit SHA] [--comment-id C --comment-kind status\|question] [--clear-flags]` | Change an item |
| `start ID [--from BRANCH]` | Create or resume `ddd/ID` and mark it in progress |
| `commit ID -m MSG [-m MSG]` | Commit staged changes with the `DDD-Item` trailer |
| `finish ID --tests-passed SUMMARY [--note T] [--stay]` | Mark awaiting review and return to the base branch |
| `checkout BRANCH` | Switch branches, keeping `.ddd/` and the plan doc as they are |
| `sync-git` | Mark merged items done |
| `status-block [--write PATH] [--expect-hash H]` | Render the status section, or write it into a Markdown doc |
| `commit-state [-m MSG]` | Commit `.ddd/` on the base branch |
| `config get [KEY]` / `config set KEY VALUE` | Read or change settings (dotted keys; VALUE parsed as JSON when possible) |
| `log [--item ID] [--limit N]` | Audit trail |

### Useful by hand

```sh
ddd.py items --state awaiting-review         # what's waiting for me?
ddd.py show login                             # everything about one item
ddd.py set login done                         # I merged it elsewhere / it's fine
ddd.py set dark-mode todo --clear-flags       # unblock after answering
ddd.py config set auto.max_items 3
ddd.py parse docs/plan.md                     # how does the parser read my doc?
```

## Config

`.ddd/config.json`:

| Key | Default | Meaning |
|---|---|---|
| `doc.type` | `markdown` | `markdown` or `gdoc` |
| `doc.path` / `doc.url` / `doc.id` | | Repo-relative path, or Google Docs URL and id |
| `status_section` | `DDD Status` | Heading of the agent-owned section |
| `base_branch` | current branch at setup | Where item branches start and state is committed |
| `branch_prefix` | `ddd/` | Prefix for item branches |
| `test_command` | none | Set on first build, after you confirm |
| `hot_half_life_days` | `7` | How fast the "hot" signal fades |
| `auto.on_blocker` | `stop` | `stop` or `skip` when auto mode hits a question |
| `auto.max_items` | none | Default item limit for auto mode |
| `capabilities.read` / `.targeted_edit` / `.comments` | none | What the Google Docs MCP can do (detected once) |
