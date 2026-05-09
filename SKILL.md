---
name: diff-by-diff
description: Interactive, hunk-by-hunk or file-by-file branch diff review against origin/master or origin/main. Use when the user asks to show each diff one at a time, compare a branch to the default base branch, explain why an approach is needed, discuss alternative approaches and tradeoffs, recommend a path, pause until they say next, and commit only the current reviewed hunk/file when they say commit.
---

# Diff By Diff

## Core Behavior

Review diffs interactively against the merge base of `origin/master` or
`origin/main`, one unit at a time. A unit is normally one diff hunk; use one
whole file only when the user explicitly asks for file-by-file review or the
file is too small to benefit from hunk splitting.

Do not advance past the current unit until the user says `next`. If the user asks questions or debates the current diff, stay on that same unit until they say `next`.

Only commit when the user says `commit`. Commit only the current reviewed unit unless the user explicitly asks to commit more.

## Setup

1. Check the worktree status first.
2. Determine the base branch:
   - Use `origin/master` if it exists and `origin/main` does not.
   - Use `origin/main` if it exists and `origin/master` does not.
   - If both exist and the intended base is unclear, ask the user which base to use.
   - If neither exists, ask the user which base branch to compare against.
3. Fetch the selected base branch before building the comparison, unless the user explicitly says not to fetch.
4. For branch or PR review, compare committed branch changes with a three-dot
   merge-base diff: `git diff <base-branch>...HEAD`.
5. Determine whether each changed file or hunk is already committed,
   staged, unstaged, or mixed.
6. Include staged and unstaged working-tree changes separately when present.
7. Build an ordered list of changed files and hunks.
8. Keep an internal cursor for the current file/hunk.

Useful commands:

```bash
git status --short --branch
git branch -r --list "origin/master" "origin/main"
git fetch origin <master-or-main> --quiet
git diff --stat <base-branch>...HEAD
git diff <base-branch>...HEAD -- <path>
git diff --cached -- <path>
git diff -- <path>
```

Use the three-dot diff for PR or branch review because it compares the branch
against the merge base with the selected base branch. Do not use
`git diff <base-branch>` as the main review list: if the base branch moved
after the current branch split, a two-dot/tree diff can show unrelated base
branch additions as deletions on the current branch.

If uncommitted changes exist, include them in the review after the committed
branch hunks. Tell the user that the view is the merge-base branch diff plus
current staged/unstaged working-tree changes.

Classify change state this way:

- `Already committed`: present in `git diff <base-branch>...HEAD` but absent
  from `git diff --cached` and absent from `git diff`.
- `Staged`: present in `git diff --cached`.
- `Unstaged`: present in `git diff`.
- `Mixed`: the current file or hunk includes both committed and uncommitted
  changes.

## Per-Unit Response Format

For each hunk or file, show only that unit and include:

1. `Where`: file path and hunk context.
2. `Change state`: say whether this unit is already committed, staged,
   unstaged, or mixed.
3. `Diff`: the exact diff snippet for this unit.
4. `Why`: why this change is needed.
5. `Alternatives`: at least one alternative approach.
6. `Tradeoffs`: concise pros/cons of current and alternative approaches.
7. `Recommendation`: the path you recommend and why.
8. `Status`: tell the user to say `next` to continue or `commit` to commit this unit.

Keep the explanation bounded to the current unit. Do not summarize future hunks unless necessary to understand the current hunk.

## Navigation Rules

- `next`: advance to the next hunk/file and show it.
- `commit`: commit only the current reviewed hunk/file when it is not already
  committed. If the current unit is already committed, say that clearly and do
  not create another commit.
- Questions about the current unit: answer and stay on the current unit.
- Requests to revise the current unit: make the edit, rerun relevant checks if needed, then show the updated current unit again.
- Requests to skip: mark the unit skipped and move on only if the user clearly asks to skip or says `next`.

When there are no more units, say the review is complete and show a concise summary of reviewed, skipped, and committed units.

## Committing The Current Unit

Before committing:

1. Confirm the current unit is still present with
   `git diff <base-branch>...HEAD -- <path>` for committed branch hunks, or
   the staged/unstaged diff for local changes.
2. Confirm whether the current unit is already committed, staged, unstaged, or
   mixed.
3. If it is already committed, do not commit. Tell the user: `This diff is
   already committed.`
4. Stage only the current unit.
5. Commit with a concise message scoped to that unit.
6. Report the commit hash.

Prefer interactive patch staging for one hunk:

```bash
git add -p <path>
git commit -m "Concise message"
```

If interactive staging is unsafe or impractical, create a temporary patch for the current hunk, apply it to the index only, then commit. Never stage unrelated changes.

For whole-file units, stage only that path:

```bash
git add <path>
git commit -m "Concise message"
```

If the current file contains multiple unreviewed hunks and the user says `commit`, do not stage the whole file unless the current unit is the whole file.

## Safety Rules

- Do not use `git reset --hard`, `git checkout --`, or broad cleanup commands.
- Do not commit unrelated files or future hunks.
- If the worktree changes unexpectedly, pause and re-read the current diff before continuing.
- If the base branch is unclear or unavailable, explain the blocker and ask which base branch to compare against.
- Preserve user changes. Never revert changes you did not make unless the user explicitly asks.
