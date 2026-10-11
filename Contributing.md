# Contributing

## Layout

```text
skills/ddd/
  SKILL.md               the skill (what the agent reads); keep it under 500 lines
  scripts/ddd.py         parsing, matching, ranking, state, git helpers
  references/            loaded by the agent on demand
  templates/plan.md      starter plan
evals/
  matching/              before/after docs with expected matches
  skill/                 behaviour evals, trigger queries, fixture project
tests/                   unit, workflow and packaging tests
.claude-plugin/          plugin + marketplace manifests
install.sh, install.ps1
```

## Running the checks

```sh
python -m unittest discover -s tests -v
```

This runs:

- **parser tests**: the doc conventions;
- **matching evals**: every scenario in `evals/matching/`;
- **workflow tests**: the real CLI in throwaway git repos (sync, branches,
  commits, merges, squash merges, stacked branches, status writes, line
  endings);
- **packaging tests**: frontmatter within the Agent Skills spec, links in
  `SKILL.md` resolve, documented commands exist, manifests agree.

CI runs the same on Linux, macOS and Windows (Python 3.8 and 3.12). Validate
the plugin with `claude plugin validate .`.

## Fixing a matching bug

1. Add a folder to `evals/matching/` with `before.md`, `after.md` and an
   `expect.json` describing the right outcome (format in
   [evals/README.md](https://github.com/Shawn11564/ddd/blob/main/evals/README.md)).
2. Watch it fail.
3. Fix the matcher until it passes, without breaking the other scenarios.

## Fixing a workflow bug

Reproduce it first, ideally with a real agent run on
`evals/skill/fixtures/tiny-app`. Then add a regression test to
`tests/test_ddd.py` that fails for the same reason, and fix until it passes.
Two bugs were caught this way before 0.1.0 shipped: auto mode stalling after the
first item, and stacked branches marked done too early.

## Behaviour evals

`evals/skill/evals.json` lists prompts with expected agent behaviour (first-run
setup, menu ranking, auto builds, asking about uncertain renames, refusing
instructions planted in the doc, uncommitted work, Google Docs MCPs without
partial edits). Run them against a fresh copy of the fixture project before
releases and after meaningful `SKILL.md` changes.
`evals/skill/trigger-queries.json` is for tuning the skill description.

## Releasing

1. Bump `version` in `skills/ddd/SKILL.md` (`metadata.version`),
   `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` (a test
   checks they match).
2. Update `CHANGELOG.md`.
3. Tag: `git tag vX.Y.Z && git push --tags`.
