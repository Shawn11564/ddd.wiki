# ddd: Document-Driven Development

**You plan in a doc. Your agent builds from it.**

`ddd` is an [Agent Skill](https://agentskills.io) for Claude Code, Codex and
other agents that read `SKILL.md`. You keep a planning doc, a Google Doc or a
Markdown file in your repo, and rewrite it whenever you like. Each time you run
the skill, the agent:

1. reads the doc and works out **what changed** since its last run, even after
   heavy reformatting;
2. reconciles that with **what it already built**, asking you only when it is
   genuinely unsure;
3. either offers a **ranked menu** of what to build next, or **builds your
   queued items on its own**, one git branch per item, with tests;
4. **reports back** in a status section at the end of your doc, and in doc
   comments where your Google Docs connector supports them.

The doc stays yours: the agent never edits your text. Its memory lives in a
`.ddd/` folder in your repo.

> "DDD" here is not Domain-Driven Design.

## Start here

| If you want to... | Read |
|---|---|
| Install it and do a first run | [Getting started](Getting-Started) |
| Learn how to write the plan doc | [Writing the plan doc](Writing-the-Plan-Doc) |
| Understand menu mode and auto mode | [Modes](Modes) |
| Use a Google Doc | [Google Docs](Google-Docs) |
| Know what it does with your git repo | [Git workflow](Git-Workflow) |
| Know why it asked "is this the same item?" | [How item tracking works](How-Item-Tracking-Works) |
| Look inside `.ddd/` | [The .ddd folder](The-ddd-Folder) |
| Script commands, exit codes, config | [Script reference](Script-Reference) |
| Know what it will never do | [Safety](Safety) |
| Fix something | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| Contribute | [Contributing](Contributing) |

## A run in 30 seconds

```text
you   > /ddd auto
agent > Synced docs/plan.md: 2 items changed, 1 new.
        Built "Subtract two numbers" on ddd/subtract (tests pass).
        Built "Multiply two numbers" on ddd/multiply-two-numbers (tests pass).
        Both are awaiting your review. I wrote the status section into the doc.
        "Division" isn't queued; add [next] if you want it next time.
```

The spec the agent follows is in
[`skills/ddd/SKILL.md`](https://github.com/Shawn11564/ddd/blob/main/skills/ddd/SKILL.md).
The detailed references are in
[`skills/ddd/references/`](https://github.com/Shawn11564/ddd/tree/main/skills/ddd/references).
Where this wiki and those files disagree, the files win.
