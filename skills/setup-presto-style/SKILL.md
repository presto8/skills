---
name: setup-presto-style
description: "Configure this repo's agent instructions to use the decision-codes and github-pr-workflow skills: add their pointer subsections to AGENTS.md. User-invoked."
disable-model-invocation: true
---

# Setup Presto Style

Add the repo's pointer declarations for two cross-repo skills:

- `decision-codes` — inline coded choices (`[AA]`, `[AB]`, …, `nd`)
- `github-pr-workflow` — branch/worktree, PR, merge, and post-merge rules

This skill assumes `presto8/skills` is already installed in the agent runtime and only writes the repo's declaration. It is pointer-only: it does not install skills or change GitHub repository settings. It is prompt-driven, not a deterministic script: explore, show what you found and the exact edit, confirm with the user, then write.

## Skill Stack Advice

Advise the user to start with the Matt Pocock engineering skills (`grill-with-docs`, `to-spec`, `to-tickets`, `implement`, `tdd`, `code-review`, `pr`) and switch to superpowers skills only if a task needs something those flows don't cover. The two pointers this skill adds (`decision-codes` and `github-pr-workflow`) apply either way.

## Process

### 1. Explore

Look at the current repo's starting state; don't assume:

- `CLAUDE.md` and `AGENTS.md` at the repo root: which exist? If `CLAUDE.md` exists, its contents will be moved to `AGENTS.md`.
- Existing `## Agent skills` section in the file you will edit
- Existing `### Decision codes` / `### GitHub PR workflow` subsections and their current wording
- `git remote -v` (context only)

### 2. Present findings and confirm

Summarize what is present and missing, and show the exact edit: the file you will change, any `CLAUDE.md`-to-`AGENTS.md` move or merge and `CLAUDE.md` removal, where the block goes, and the canonical block below. Then stop and wait for the user's reply before editing any file. A simple repo or an obvious edit is not consent; writing must wait for their confirmation in a later message.

### 3. Write

**Pick the file:**

- Always use `AGENTS.md`, creating it if it does not exist.
- If `CLAUDE.md` exists, move its contents to `AGENTS.md`:
  - If `AGENTS.md` does not exist, move `CLAUDE.md` to `AGENTS.md`.
  - If both exist, merge `CLAUDE.md`'s contents into `AGENTS.md` without losing or reordering any content, then remove `CLAUDE.md`.
- Never leave a `CLAUDE.md` behind after migrating it, or keep both files as parallel instruction sources.

**Add the block** under `## Agent skills`. Create that heading at the end of the file if it is absent, without overwriting or reordering any surrounding content. The canonical block:

```markdown
### Decision codes

Use the `decision-codes` skill when asking the user to choose between options or approve an action.

### GitHub PR workflow

Use the `github-pr-workflow` skill for all branch/worktree work, PR creation, rebasing, merging, and post-merge cleanup.
```

- If a subsection already exists with different wording, replace it in place with the canonical sentence; never add a duplicate heading.
- If it already has the canonical wording, leave it unchanged.
- Keep all other sections and subsections as they are.

**Pointer only — out of scope:**

- Do not run `gh api` or change GitHub merge settings / branch protection; that belongs to `github-pr-workflow`'s own one-time setup section.
- Do not install skills or touch other `setup-*` configuration.

### 4. Done

Tell the user setup is complete and they can edit the file directly later; re-running this skill is only needed to switch or restore the pointers.

## Common Mistakes

- Editing `CLAUDE.md` or keeping it as a parallel instruction file instead of preferring `AGENTS.md`.
- Leaving `CLAUDE.md` behind after moving its contents to `AGENTS.md`.
- Asking the user which file to create when only `AGENTS.md` is the target.
- Writing a `## Skills` bullet list or inlining the skills' rules instead of the canonical `###` subsections.
- Inventing paths like `.agents/skills/...` or `/skill:` commands in the block.
- Appending duplicate `###` headings on a re-run instead of updating in place.
- Attempting `gh api` repository configuration when the user mentions merge settings.
- Editing or moving files before the user has confirmed the exact edit (even when the repo is simple and the edit looks obvious).
