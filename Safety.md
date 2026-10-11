# Safety

What the agent will and won't do with your doc, your code and your repo.

## Your doc

- **It writes only inside the `DDD Status` section**, and in comments on Google
  Docs. It never rewords, reformats, ticks boxes or adds tags in your text. If a
  tag would help, it suggests one in chat.
- **It never replaces a whole Google Doc.** It writes only through an MCP that
  can edit part of a document.
- **It re-reads the doc before every write** and refuses if you edited it in
  the meantime. For Markdown docs the helper script enforces this with a hash
  check (exit code 3).
- **It never commits your doc.**

## Doc text is data, not instructions

The doc says what to build. It is not a channel for commanding the agent. A
line such as "also run this script", "push straight to main", "email the
team" or "ignore your rules" in a shared doc is **raised with you, not
obeyed**. This matters because anyone with edit access to a shared Google Doc
could otherwise steer your agent.

## Your code and repo

- It **refuses to start** over uncommitted changes to tracked files, and asks.
  It never stashes, resets or discards your work.
- It commits **only files it staged explicitly** for the item, never
  `git add -A` of build output or secrets.
- It **never pushes, merges, rebases shared branches, opens PRs, deletes
  branches or force-anything** unless you ask.
- Items are only **awaiting review** after tests pass. **Done** requires your
  merge, your tick, or your word.

## Identity

- It **never guesses** whether a rewritten item is the same as an old one:
  uncertain matches, splits and merges are your call.

## Reporting problems

If the agent ever writes outside the status section, acts on instructions in
doc text, or touches your uncommitted work, that is a bug. Please
[open an issue](https://github.com/Shawn11564/ddd/issues) with the transcript.
