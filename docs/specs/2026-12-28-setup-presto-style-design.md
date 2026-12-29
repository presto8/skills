# `setup-presto-style` Skill Design

## Intent & Why

One-time repo bootstrap that adds the user's cross-repo skill pointers to a repo's agent instructions, so agents in that repo use `decision-codes` and `github-pr-workflow` instead of hand-editing `AGENTS.md` in every repo (as already done in `fig` and `fileguardian`).

## Goals, Non-Goals, Anti-Goals

**Goals:**
- Explore the repo's starting state: which of `CLAUDE.md` / `AGENTS.md` exists, whether `## Agent skills` and the two `###` subsections already exist, and the git remote.
- Add the exact two subsections under `## Agent skills`:
  ```markdown
  ### Decision codes

  Use the `decision-codes` skill when asking the user to choose between options or approve an action.

  ### GitHub PR workflow

  Use the `github-pr-workflow` skill for all branch/worktree work, PR creation, rebasing, merging, and post-merge cleanup.
  ```
- File selection: edit existing `CLAUDE.md` if present, else existing `AGENTS.md`; if neither exists, ask the user which one to create.
- Idempotent: update existing subsections in place or skip them when already present; never duplicate headings.
- Show the draft edit and confirm before writing.
- Pure instruction skill, user-invoked (`disable-model-invocation: true`), no scripts.

**Non-Goals:**
- Configuring GitHub repository settings (`gh api` merge options, branch protection). That remains in `github-pr-workflow`'s own one-time setup section.
- Installing skills into the agent runtime or repo.
- Other presto8 skills (`plan-tracker`, `agent-delegation`, `bin-helper-scripts`, etc.).
- Issue tracker, triage labels, or domain-doc setup (owned by `setup-matt-pocock-skills`).

**Anti-Goals:**
- Creating `AGENTS.md` when `CLAUDE.md` exists, or vice versa.
- Overwriting unrelated agent-instruction sections or duplicating the block on re-run.
- Running stateful `gh api` mutations or inventing extra repo config.

## Constraints

- Lives at `skills/setup-presto-style/SKILL.md`; frontmatter `name: setup-presto-style` matches the directory name (lowercase letters/digits/hyphens, ≤64 chars).
- `description` is concise, user-invoked; `disable-model-invocation: true` like the other `setup-*` skills.
- `README.md` updated with a synopsis matching existing skill synopses.
- Verified with `tdd` and `writing-for-agents`: RED baseline → GREEN skill → REFACTOR loopholes.
- Block wording matches the existing `fig`/`fileguardian` blocks verbatim.

## Approaches Considered

1. **Pointer-only `AGENTS.md` block (chosen):** Assumes `presto8/skills` is installed in the runtime; the repo just declares use of the two skills. Matches current practice in `fig` and `fileguardian`; single source of truth stays in the skills repo.
2. **Pointer + GitHub config:** Also runs `gh api` to set rebase-only merges and protect `main`. Rejected: not current practice (`fig` is private/non-Pro so branch protection returns 403 and squash merges remain enabled), and stateful repo mutations don't belong in a pointer-setup skill. `github-pr-workflow` already documents the one-time config.
3. **Inline rules copy:** Writes the rules themselves into `AGENTS.md`. Rejected: duplicates the skill text and drifts from the skills repo.

## Decided Details

- **Chosen approach:** pointer-only (1).
- **Exact block:** the two `###` subsections under `## Agent skills` as shown above; no other rules added.
- **File selection:** `CLAUDE.md` if it exists, else `AGENTS.md`; if neither exists, ask which to create — do not pick for the user.
- **Existing sections:** if `## Agent skills` is absent, create it at the end of the file; if a subsection exists, update it in place (replace with the canonical wording); preserve all surrounding content.
- **GitHub config:** out of scope; no `gh api` calls.
- **Confirmation:** show the exact edit before writing; write only after the user confirms.

## Left to the Builder

- Exact exploration/confirmation/write procedure and wording, refined through RED→GREEN→REFACTOR testing.
- README synopsis wording matching existing entries.
