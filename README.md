# Diff By Diff

An interactive Codex skill for reviewing branch diffs one hunk or file at a
time.

Use it when you want the agent to compare the current branch against
`origin/master` or `origin/main`, explain each unit, pause until you say
`next`, and commit only the current reviewed unit when you say `commit`.

## Install

```bash
npx skills add cuchoi/diff-by-diff -a codex
```

## Usage

```text
Use $diff-by-diff to walk me through this branch diff one hunk at a time.
```
