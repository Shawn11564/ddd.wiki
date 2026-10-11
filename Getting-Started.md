# Getting started

## Requirements

- An agent that supports Agent Skills: Claude Code (CLI, desktop, IDE), Codex,
  or another host that reads `SKILL.md`.
- **Python 3.8+** on `PATH` (`python3`, `python` or `py`). The skill's helper
  script uses only the standard library; nothing to `pip install`.
- **git**. Without git the skill still tracks the doc, but it can't use
  branches (see [Git workflow](Git-Workflow#projects-without-git)).
- For Google Docs only: a Google Drive or Google Workspace **MCP server**
  connected to your agent. The skill holds no Google credentials itself. See
  [Google Docs](Google-Docs).

## Install

### Claude Code: plugin marketplace

```text
/plugin marketplace add Shawn11564/ddd
/plugin install ddd@ddd
```

Plugin skills are namespaced, so you invoke it as **`/ddd:ddd`**
(`/ddd:ddd auto`, `/ddd:ddd status`). Updates arrive through the marketplace.

### Claude Code or Codex: copy the skill

Then you invoke it as **`/ddd`** in Claude Code, or by asking for "ddd" in Codex.

macOS, Linux, Git Bash:

```sh
curl -fsSL https://raw.githubusercontent.com/Shawn11564/ddd/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/Shawn11564/ddd/main/install.ps1 | iex
```

The installer copies `skills/ddd/` into `~/.claude/skills/` if you have Claude
Code, into `~/.agents/skills/` if you have Codex, or both. Options:

| Option | Installs to |
|---|---|
| `--target claude` / `-Target claude` | `~/.claude/skills/ddd` |
| `--target codex` / `-Target codex` | `~/.agents/skills/ddd` |
| `--target project` / `-Target project` | `./.claude/skills/ddd` and `./.agents/skills/ddd` (the current repo only) |
| `--dir PATH` / `-Dir PATH` | `PATH/ddd` |

Running the installer again updates the skill in place. You can also clone the
repo and copy `skills/ddd/` yourself.

Start a **new** agent session after installing, so the skill is picked up.

## First run

In your project's root folder:

```text
/ddd
```

On the first run the agent sets things up:

1. **It asks for your planning doc**: a path in the repo (`docs/plan.md`) or a
   Google Docs URL. If you don't have one, it offers to copy the
   [template](https://github.com/Shawn11564/ddd/blob/main/skills/ddd/templates/plan.md).
2. **It checks git** and confirms the base branch (normally your current
   branch, such as `main`).
3. **It creates `.ddd/`** and does a first sync. Everything is new on the
   first run, so it asks no questions.
4. **It commits `.ddd/`** on the base branch, with a commit titled
   "chore(ddd): sync state".

Then it carries on in the mode you asked for. A bare `/ddd` shows the menu.
Before its first build, it finds your test command (`npm test`, `pytest`,
`gradle test`, ...) and confirms it with you.

You can give everything up front to skip the questions:

```text
/ddd auto
The planning doc is docs/plan.md, the base branch is main and the test command is `npm test`.
```

## Next

- Write your plan: [Writing the plan doc](Writing-the-Plan-Doc)
- Pick a mode: [Modes](Modes)
