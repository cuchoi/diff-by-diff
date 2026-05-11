---
name: diff-by-diff
description: Interactive branch diff review against origin/master or origin/main, one hunk or file at a time. Use when the user asks to walk through a diff, pause between units, or commit only the current reviewed unit.
---

# Diff By Diff

## Goal

Review a branch diff interactively. Show one unit at a time, wait for the
user, and only commit the current unit when the user says `commit`.

A unit is usually one hunk. Use a whole file only when the user asks for
file-by-file review or the file is too small to split usefully.

## Workflow

1. Check status:

   ```bash
   git status --short --branch
   ```

2. Pick the base branch. Prefer the only remote default-looking branch:

   ```bash
   git branch -r --list "origin/master" "origin/main"
   ```

   If both exist and the intended base is unclear, ask. If neither exists, ask.

3. Fetch the selected base unless the user said not to fetch:

   ```bash
   git fetch origin <main-or-master> --quiet
   ```

4. Build the review queue from:

   ```bash
   git diff <base-branch>...HEAD
   git diff --cached
   git diff
   ```

   Use the three-dot diff for committed branch changes. It compares against
   the merge base and avoids showing unrelated base-branch movement.

5. Review committed branch changes first, then staged changes, then unstaged
   changes. Track each unit as `Already committed`, `Staged`, `Unstaged`, or
   `Mixed`.

## Response Format

For each unit, show:

- `Where`: file and hunk context.
- `State`: `Already committed`, `Staged`, `Unstaged`, or `Mixed`.
- `Diff`: only the current unit, but do not over-compress it. Include enough
  surrounding unchanged lines for the reader to understand the enclosing
  function, branch, and data flow. Prefer a larger hunk over a context-free
  fragment.
- `Read`: concise explanation, risk, and recommendation.
- `Next`: say `next` to continue or `commit` to commit this unit.

Stay on the current unit for questions, discussion, or requested edits. Move
only when the user says `next` or clearly asks to skip.

When done, summarize reviewed, skipped, and committed units.

## Commit Rule

Commit only when the user says `commit`.

Before committing, re-read the current diff. If it is already committed, say
`This diff is already committed.` and stop.

Stage only the current unit:

```bash
git add -p <path>
git add <path>
git commit -m "Concise message"
```

Use `git add <path>` only for whole-file units. Never stage unrelated files or
future hunks. Report the commit hash.

## Safety

- Do not use `git reset --hard`, `git checkout --`, or broad cleanup commands.
- Preserve user changes.
- If the worktree changes unexpectedly, re-read the current unit before moving on.
- If the base branch is unclear or unavailable, ask for the base.
