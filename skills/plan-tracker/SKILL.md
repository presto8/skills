---
name: plan-tracker
description: Use when tracking planned work in a git-backed `plan/` directory with `plan/0-backlog`, picking up untracked user drop-in notes, archiving completed notes to `plan/done/`, or reconciling backlog state after a merge.
---

# Plan Tracker

Track planned work as plain files in `plan/` indexed by `plan/0-backlog`, instead of external issue trackers. Keep the index in sync with the filesystem in every PR, pick up untracked user notes automatically, and archive completed notes to `plan/done/` so path references never dangle.

## Layout & Conventions

- **`plan/<priority>-<slug>`** — individual work notes (lower number = higher priority), usually starting with a `Gist:` line.
- **`plan/0-backlog`** — single index of all open notes: tiers, clusters, in-flight status, and numbered **Decisions needed from the user**.
- **`plan/done/`** — archive of completed notes. Never delete completed notes; `git mv` them here so code, test, and note comments that cite them keep resolving.

### Editing `plan/0-backlog`

Always update `plan/0-backlog` with targeted edits (e.g., the `edit` tool), never by rewriting the whole file from a script or heredoc. Targeted edits keep diffs reviewable and prevent accidental drops.

## Picking Up Untracked User Notes

The user may drop new untracked notes into `plan/` in the main checkout (or a worktree) at any time. An untracked `plan/<slug>` is theirs, not stray output — **never delete, edit, or `git add` it in the main checkout.**

### When to Check

Run `git status --short plan/` in the main checkout:
- At the start of every session.
- After every merge.
- Between tasks.

### What to Do With Each New Note

1. **Copy into a worktree** and verify byte-for-byte equality without printing note contents:
   ```sh
   diff -q -- <original> <copy>
   ```
   Only exit `0` proves equality; exit `1` or any error does not.
2. **Index it in `plan/0-backlog`** (tier, cluster, any decision it answers or blocks on) and open a PR.
   - If the repo's `AGENTS.md` grants a standing `plan/`-only self-merge exception and every changed file is under `plan/`, run the project's plan consistency check and merge it yourself.
   - If the note asks for code and requirements are settled, implement it in its own worktree and open a PR during the session; move the note to `plan/done/` in that same PR when the work completes it.
   - If the note is ambiguous or blocked on a user decision, index it and put the question to the user rather than guessing or building.
3. **Never park a note.** Any note set aside during a session must be indexed, folded into another note, or raised with the user in the same session.

## Verifying Decisions Against Code

Before recording a user's decision in `plan/0-backlog` or a note, verify any factual claim it leans on ("how X works today") with a code read or `--dry-run`. Do not record an assumption that contradicts the current implementation.

## Archiving & Reference Updates

When completing a note:
1. Move it with `git mv plan/<slug> plan/done/<slug>`.
2. Rewrite every `plan/<slug>` reference to `plan/done/<slug>` in the same change — including in other still-open notes, code comments, and tests.
   - Note: updating code or test comments makes the PR a code PR, not a `plan/`-only PR.
3. Update `plan/0-backlog` (Index row, In flight, Recently done) in the same PR — or, when parallel workers are running, have workers leave `plan/0-backlog` untouched and let the main thread do one consolidated backlog-bookkeeping PR after the wave completes.

## Post-Merge Backlog Reconciliation

After a merge lands on `main`:
1. If an untracked note in the main checkout blocks `git merge --ff-only origin/main`, verify it matches what landed:
   ```sh
   git show origin/main:plan/<path> | diff -q -- - plan/<slug>
   ```
   Confirm **both** `git show` and `diff` succeeded (exit `0`). Only then move the untracked copy to scratch (e.g. `$XDG_RUNTIME_DIR/<repo>-work/<slug>.orig`, never `rm`) and retry the fast-forward. If it differs, stop and tell the user.
2. Run the repo's plan consistency check (unindexed files, missing files, malformed table rows, dangling `plan/<slug>` references) if one exists.
3. Report unresolved numbered items from **Decisions needed from the user** and any explicit live-verification follow-ups marked in the Index table. Mark `after merge` verifications as conditional rather than current tasks; do not infer actions from historical prose.

## Interoperating With Other Skills

- When another skill says **"publish to the issue tracker"**, create/update a `plan/` note and `plan/0-backlog` rather than inventing `.scratch/` files or calling GitHub Issues.
- When another skill says **"fetch the relevant ticket"**, read the referenced `plan/<slug>` note and its `plan/0-backlog` entry.

## Quick Reference

| Situation | Action |
|---|---|
| Session start / after merge / between tasks | Run `git status --short plan/` in main checkout |
| Untracked `plan/<slug>` found | Copy to worktree, verify with `diff -q`, index in `plan/0-backlog`, never delete in main |
| Editing `plan/0-backlog` | Targeted edit only; never regenerate whole file |
| Completing a note | `git mv` to `plan/done/`, update all `plan/<slug>` refs, update `plan/0-backlog` |
| Recording a user decision | Verify factual claims against code/`--dry-run` first |
| Parallel workers | Workers skip `plan/0-backlog`; main thread reconciles in one PR after the wave |

## Red Flags — STOP

- Deleting, editing, or `git add`ing an untracked `plan/<slug>` directly in the main checkout.
- Deleting a completed note instead of `git mv`ing it to `plan/done/`.
- Moving a note to `plan/done/` without updating `plan/<slug>` references in code comments and other notes.
- Treating a PR that fixes code comments alongside a `plan/done/` move as a `plan/`-only PR.
- Rewriting `plan/0-backlog` from a script instead of targeted edits.
- Leaving a new note unindexed or parked at the end of a session.
