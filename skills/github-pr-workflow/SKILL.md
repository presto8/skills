---
name: github-pr-workflow
description: Use when configuring a GitHub repository for PRs, working on branches or worktrees, opening or rebasing GitHub pull requests, merging PRs, or running post-merge cleanup.
---

# GitHub PR Workflow

Keep `main` clean and protected, do all branch work in isolated worktrees, never merge without explicit per-PR authorization, and sweep up after every merge.

**Violating the letter of the rules is violating the spirit of the rules.**

## Repo Configuration (One-Time Setup)

Configure GitHub repositories for rebase-only merges and a protected `main` branch using `gh api`:

```sh
# Enforce rebase-only merges (disable merge commits and squash merges)
gh api -X PATCH repos/{owner}/{repo} \
  -F allow_rebase_merge=true \
  -F allow_merge_commit=false \
  -F allow_squash_merge=false \
  -F delete_branch_on_merge=true

# Protect main (no direct pushes, no force pushes, no deletions)
gh api -X PUT repos/{owner}/{repo}/branches/main/protection \
  --input - <<'EOF'
{
  "required_status_checks": null,
  "enforce_admins": true,
  "required_pull_request_reviews": null,
  "restrictions": null,
  "allow_force_pushes": false,
  "allow_deletions": false
}
EOF
```

Add `required_status_checks` or `required_pull_request_reviews` if the repository uses CI checks or required reviewers.

## Main Checkout & Worktrees

**The main checkout stays on `main`, always.** Never `git checkout`/`git switch` a feature branch, rebase, resolve conflicts, or edit files in the main checkout. The only git write an agent performs on the main checkout is fast-forwarding `main` after a confirmed merge (`git merge --ff-only origin/main`).

- Create every branch in its own worktree under `$XDG_RUNTIME_DIR/<repo>-work/<slug>` (falling back to a temp directory outside the main checkout only if `$XDG_RUNTIME_DIR` is unset):
  ```sh
  WT="${XDG_RUNTIME_DIR:-/tmp}/$(basename "$PWD")-work/<slug>"
  git worktree add --no-track -b <branch> "$WT" origin/main
  ```
- **Never let a feature branch track `origin/main`.** With `push.default=tracking`, a plain `git push` then targets `main` and bypasses the PR flow. `--no-track` prevents this; push new branches with an explicit refspec:
  ```sh
  git push -u origin <branch>:refs/heads/<branch>
  ```
- Put throwaway files (conflict dumps, JSON payloads, one-off scripts) under `$XDG_RUNTIME_DIR/<repo>-work` as well, not in `/tmp` or the main checkout.

## Commits, PRs, and Status Messages

- **One PR per concern:** Always use separate PRs for unrelated changes. Never bundle a refactor, a feature, a bug fix, or a docs/plan update that are independent of each other into one PR. If you notice unrelated work while on a branch, open it against a separate branch/worktree/PR rather than folding it in. If changes already bundled together are discovered to be unrelated, split them into separate PRs before merging.
- **No AI attribution:** Never add `Co-Authored-By:` lines for any agent or model to commit messages, and never add "Generated with …" or any other agent/model attribution footer to PR descriptions, regardless of tool defaults.
- **PR summaries in messages:** Always pair every PR number in user-facing messages with a brief parenthetical summary of what it changes — e.g., `PR #42 (retry transient 502s in HTTP client)`. Never state a bare PR number or status without that summary.
- **PR links:** Whenever giving a link to a PR, use the `/files` URL (e.g., `https://github.com/<owner>/<repo>/pull/<n>/files`) so the user goes directly to the files changed view.
- **UI/UX changes in PRs:** If a PR contains a change in UI/UX, show before/after examples (e.g., screenshots, terminal output, or markup/layout snippets) in the GitHub PR overview.

## Merging

**The user controls all merging.** Never merge a PR on your own initiative — not because review passed, not because tests or live verification succeeded, and not as a finishing touch. An open, mergeable, verified PR is the expected resting state.

### Authorization Rules

A PR may be merged **only** when the user's current message explicitly authorizes that specific PR:

- **Explicit number:** `merge 42` or `merge #42` (or a valid, state-revalidated decision code for that PR).
- **Bare `merge` / `merge it`:** Valid **only** when the immediately preceding assistant message mentioned **exactly one** PR and identified it as mergeable. If that message mentioned zero or multiple PRs, or did not identify a single PR as mergeable, do **not** merge — ask for the PR number.
- **Not authorization:** `go`, `looks good`, `ship it` without a clear single-PR target, or prior-session preferences. Each PR requires its own explicit directive in the current message; each directive applies to that one PR only.
- **Opt-in path-scoped exception:** Self-merging is permitted **only** if the repository's own `AGENTS.md` (or equivalent project instructions) explicitly grants a standing exception for a specific path prefix (e.g., `plan/`-only PRs). Before using it, verify the complete file list with `gh pr view <number> --json files` — if even one changed file (checking both old and new paths of any rename) falls outside the granted prefix, the exception does not apply. Always state in your reply when you self-merge under a standing exception.

### How to Merge

1. Verify the PR is open, `MERGEABLE`, and targets `main`:
   ```sh
   gh pr view <number> --json state,mergeable,baseRefName,headRefOid
   ```
   Refuse without attempting a merge if it is not open, not `MERGEABLE`, or not targeting `main`.
2. Rebase-merge via `gh`:
   ```sh
   gh pr merge <number> --rebase
   ```
3. Confirm the merge landed (`state` is `MERGED`), then fetch `origin/main`:
   ```sh
   gh pr view <number> --json state,mergedAt
   git fetch origin main
   ```

## Post-Merge Sweep

Run this sweep after **every** merge before moving on:

1. **Fast-forward main:** `git -C <main-checkout> merge --ff-only origin/main`. If untracked files block it, stop and tell the user rather than deleting or overwriting them.
2. **Clean up merged worktree and branch:**
   ```sh
   git -C <main-checkout> worktree remove "$WT"
   git -C <main-checkout> branch -D <branch>
   ```
   Only remove if the worktree is clean and the branch is merged.
3. **Re-check every other open PR against the new `main`:**
   ```sh
   gh pr list --state open --json number,title,headRefName,mergeable,createdAt
   git fetch origin
   git merge-tree --write-tree origin/main origin/<branch>
   ```
   - Report any PR that now conflicts. Do **not** rebase or push unless it qualifies under **Same-Day PR Rebase Permission** below or the user explicitly asks.
   - Report all clean, `MERGEABLE` PRs (with PR number and parenthetical summary). Offer to merge only the most recently opened clean PR (latest `createdAt`); ask the user if they want to merge it, and do not merge until the user explicitly authorizes a specific PR.

## Same-Day PR Rebase Permission

Without a fresh user request, an agent may rebase a conflicting open PR **only** if GitHub's `createdAt` timestamp establishes that the PR was opened **today** in the main checkout host's current local calendar date.

### Eligibility Check

1. Determine the host's current system-configured IANA timezone and local calendar date at check time (never hardcode a timezone).
2. Parse GitHub's ISO-8601 `createdAt` timestamp as an instant and convert it to that current local timezone (accounting for DST) before comparing calendar dates. Never compare UTC dates, infer a date from commit timestamps or last push, or treat a date-only string as midnight UTC.
3. If `createdAt` is missing, malformed, or in the future relative to the host clock, or the host timezone cannot be determined unambiguously, **stop and ask**.
4. Any PR opened before today requires the user's explicit rebase request.

### Rebase Procedure

1. Confirm the PR is open, targets `main`, and actually conflicts.
2. Compare `gh pr view <number> --json files` with `git diff --name-status --find-renames origin/main...origin/<branch>` (checking both paths of any rename). If the lists are unavailable, incomplete, or inconsistent, stop and ask.
3. Rebase **only** the PR's own branch in its worktree — never in the main checkout.
4. Fetch the remote branch and record its exact current SHA before rewriting:
   ```sh
   OLD_SHA=$(git rev-parse origin/<branch>)
   ```
5. Resolve conflicts only when the intended result is unambiguous, preserving newer `main` content and the PR's changes. If resolution is unclear, stop and ask.
6. Re-verify the changed-path list, inspect the resulting diff, and run the project's tests/checks.
7. Push with an explicit lease using the recorded SHA — **never** plain `--force` or a guessed lease:
   ```sh
   git push --force-with-lease=<branch>:"$OLD_SHA" origin <branch>
   ```
   If the lease fails because the remote moved, stop and re-check eligibility and the diff from scratch.

This permission authorizes **only** the rebase and its `--force-with-lease` push; it never authorizes merging.

## Quick Reference

| Action | Rule |
|---|---|
| Repo setup | Rebase-only (`allow_rebase_merge=true`, merge & squash disabled), `main` protected |
| Branch work | Always in `$XDG_RUNTIME_DIR/<repo>-work/<slug>`; main checkout stays on `main` |
| Commits & PRs | Separate PRs for unrelated changes; no `Co-Authored-By:` or "Generated with …" AI attribution |
| Mentioning a PR | Always `PR #<n> (<short summary>)`; link to `.../pull/<n>/files` |
| UI/UX PRs | Include before/after examples in the GitHub PR overview |
| Merging | User's explicit per-PR directive in current message; `gh pr merge <n> --rebase` |
| Post-merge | Fast-forward `main`, remove worktree & branch, `merge-tree` check all open PRs, offer to merge only the most recently opened clean PR |
| Auto-rebase | Only if `createdAt` is today in host's local IANA timezone; explicit `--force-with-lease=<branch>:<old-sha>` |

## Red Flags — STOP

- Checking out a feature branch or resolving conflicts in the main checkout.
- Creating a worktree branch that tracks `origin/main` (use `--no-track`), or pushing to `main` directly.
- Bundling unrelated changes (separate features, refactors, fixes, or docs/plan updates) into one PR.
- Adding `Co-Authored-By:` or a "Generated with …" footer to a commit or PR.
- Merging a PR because CI passed, review approved, or the user said `go` / `looks good`.
- Treating a bare `merge` as authorization when the prior message listed multiple PRs.
- Self-merging a docs/plan PR when the repo's `AGENTS.md` has no explicit standing exception, or without checking the full file list.
- Rebasing an older PR (opened before today in host local time) without asking, or comparing `createdAt` in UTC.
- Pushing a rebased branch with `git push --force` instead of `--force-with-lease=<branch>:<old-sha>`.
- Mentioning `PR #42` without its parenthetical summary.
- Linking to a PR without `/files` (always use `.../pull/<n>/files`).
- Opening a PR with UI/UX changes without before/after examples in the GitHub PR overview.
