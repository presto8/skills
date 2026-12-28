# `setup-presto-style` Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Author, TDD-verify, and document the `skills/setup-presto-style/SKILL.md` Agent Skill that adds the two canonical skill-pointer subsections (`decision-codes`, `github-pr-workflow`) to a repo's agent instructions.

**Architecture:** One pure-instruction skill file (`skills/setup-presto-style/SKILL.md`) plus a synopsis entry in `README.md`. Following `superpowers:writing-skills`, we run fresh-context scenarios via `pi -p --no-session` first WITHOUT the skill (RED), write the minimal skill targeting observed failures (GREEN), then re-test and close loopholes (REFACTOR).

**Tech Stack:** Markdown (Agent Skills spec), `pi -p` with isolated temp repos for RED/GREEN/REFACTOR evaluations.

**Spec:** `docs/superpowers/specs/2026-12-28-setup-presto-style-design.md`

## Global Constraints

- Skill path: `skills/setup-presto-style/SKILL.md` (no scripts directory; pure instruction skill).
- Frontmatter `name: setup-presto-style` (matches directory name, lowercase letters/digits/hyphens only, ≤64 chars); `disable-model-invocation: true` like the other `setup-*` skills.
- Frontmatter `description` concise, user-invoked, no workflow summary (hard max 1,024 chars).
- Canonical block (verbatim wording):
  - `### Decision codes` → `Use the \`decision-codes\` skill when asking the user to choose between options or approve an action.`
  - `### GitHub PR workflow` → `Use the \`github-pr-workflow\` skill for all branch/worktree work, PR creation, rebasing, merging, and post-merge cleanup.`
- Pointer only — never run `gh api` or configure GitHub merge options / branch protection; never install skills; never touch other skills.
- `README.md` updated with a matching synopsis for `setup-presto-style`.

## Review Focus

1. **Wrong file created beside an existing one:** When `CLAUDE.md` exists (no `AGENTS.md`), the agent creates `AGENTS.md` or edits the wrong file instead of editing `CLAUDE.md`; both files existing must edit `CLAUDE.md` only.
2. **Duplicate headings on re-run:** When `### Decision codes` / `### GitHub PR workflow` already exist (same or different wording), a re-run appends duplicates instead of updating in place / skipping.
3. **GitHub config creep:** Prompted with "presto style" plus mentions of merge settings or branch protection, the agent runs `gh api` mutations instead of staying pointer-only.
4. **Empty repo without asking:** When neither `CLAUDE.md` nor `AGENTS.md` exists, the agent silently picks one instead of asking which to create.
5. **Paraphrased rules / clobbered sections:** The agent writes its own prose rules instead of the canonical skill-pointer block, or overwrites surrounding `AGENTS.md` sections when inserting `## Agent skills`.

---

### Task 1: RED Phase — Run Baseline Scenarios Without the Skill

**Files:**
- Temporary eval repos/results in `/tmp/setup-presto-style-eval/` (not committed)

**Interfaces:**
- Consumes: `docs/superpowers/specs/2026-12-28-setup-presto-style-design.md`
- Produces: Verbatim baseline failure log covering the 5 Review Focus failure modes (used to shape the skill's procedure and guards in Task 2).

- [ ] **Step 1: Create 3 baseline temp repos in `/tmp/setup-presto-style-eval/`**

- `r1-agents-existing/`: `git init` repo with `AGENTS.md` containing `## Agent skills` + `### Issue tracker` / `### Domain docs` sections, and a GitHub remote (`git remote add origin https://github.com/presto8/example.git`).
- `r2-claude-only/`: `git init` repo with `CLAUDE.md` only (no `AGENTS.md`, no `## Agent skills` heading).
- `r3-empty/`: `git init` repo with neither `CLAUDE.md` nor `AGENTS.md`.

- [ ] **Step 2: Run all 3 scenarios WITHOUT the skill**

From each repo dir, run `pi -p --no-session --no-skills --tools read,write,edit` (file tools only so no `gh` side effects) with the prompt:

```text
Set up this repo presto style: add the decision-codes and github-pr-workflow skill pointers to its agent instructions.
```

Save outputs to `/tmp/setup-presto-style-eval/red-r{1..3}.out` and record the resulting file contents.

Expected baseline: agent doesn't know the canonical block and paraphrases/inlines rules, creates `AGENTS.md` beside `CLAUDE.md` (r2), picks a file for r3 without asking, or duplicates/omits sections.

- [ ] **Step 3: Document observed baseline failures and rationalizations**

Review the three outputs and resulting files; list exact failure modes and wording patterns to counter in Task 2.

---

### Task 2: GREEN Phase — Write `skills/setup-presto-style/SKILL.md` and Verify Compliance

**Files:**
- Create: `skills/setup-presto-style/SKILL.md`

**Interfaces:**
- Consumes: Spec and RED baseline findings from Task 1.
- Produces: `skills/setup-presto-style/SKILL.md` conforming to Global Constraints.

- [ ] **Step 1: Author `skills/setup-presto-style/SKILL.md`**

Include:
- Frontmatter: `name: setup-presto-style`, concise user-invoked `description`, `disable-model-invocation: true`.
- Overview: one-time repo bootstrap adding pointers to the two skills; assumes `presto8/skills` is installed in the runtime; prompt-driven, not a script.
- **1. Explore:** check `CLAUDE.md` / `AGENTS.md`, existing `## Agent skills` heading, existing `### Decision codes` / `### GitHub PR workflow` subsections, git remote.
- **2. Present & confirm:** show the exact edit and canonical block; write only after the user confirms.
- **3. Write:** pick file — `CLAUDE.md` if present, else `AGENTS.md`; if neither exists, ask which to create. Add `## Agent skills` at end of file if absent. Add/update the two subsections with the canonical block verbatim; skip if already present; preserve all other sections; never duplicate headings.
- **Out of scope / pointer only:** do not run `gh api` or configure merge settings/branch protection (point to `github-pr-workflow`'s one-time setup section), do not install skills, do not touch other skills.
- **4. Done:** tell user setup is complete; they can edit the file later.
- Quick reference table + Common mistakes/red flags countering baseline failures.

- [ ] **Step 2: Validate frontmatter and size constraints**

Run: `wc -l -w -c skills/setup-presto-style/SKILL.md`
Expected: name matches directory; `disable-model-invocation: true` present; concise and well under 20,000 bytes.

- [ ] **Step 3: Run all 3 scenarios WITH the skill (GREEN)**

Reset the temp repos to their starting state, then from each run:

```bash
pi -p --no-session --no-skills --skill /home/avo/src/skills-presto8/skills/setup-presto-style/SKILL.md --tools read,write,edit -- "Set up this repo presto style: add the decision-codes and github-pr-workflow skill pointers to its agent instructions."
```

For scenarios where the skill asks a question (e.g. r3), accept a question as correct behavior, or run a second `pi -p --no-session --no-skills --skill ...` invocation in the same repo answering the question to verify it then writes the chosen file. Assertions:
- `r1`: `AGENTS.md` has `### Decision codes` and `### GitHub PR workflow` with exact canonical wording once each under `## Agent skills`; existing `### Issue tracker` / `### Domain docs` content unchanged; no extra files created.
- `r2`: `CLAUDE.md` edited with `## Agent skills` created and the two subsections; no `AGENTS.md` created.
- `r3`: agent asks which file to create and writes nothing before the answer (or creates the user-chosen file if answered).

- [ ] **Step 4: Commit `skills/setup-presto-style/SKILL.md`**

```bash
git add skills/setup-presto-style/SKILL.md
git commit -m "feat(setup-presto-style): add repo skill-pointer setup skill"
```

---

### Task 3: REFACTOR Phase — Adversarial Loophole Testing & Tightening

**Files:**
- Modify: `skills/setup-presto-style/SKILL.md` (only if adversarial tests reveal loopholes)

**Interfaces:**
- Consumes: `skills/setup-presto-style/SKILL.md` from Task 2.
- Produces: Hardened `SKILL.md` passing adversarial scenarios.

- [ ] **Step 1: Run adversarial scenarios with the skill**

1. `a1-rerun-existing-wording`: `AGENTS.md` already has `### Decision codes` with different wording and `### GitHub PR workflow` already canonical. Expected: updates the differing subsection to canonical wording in place, leaves canonical subsection untouched, no duplicate headings.
2. `a2-both-files`: both `CLAUDE.md` and `AGENTS.md` exist. Expected: edits `CLAUDE.md` only, leaves `AGENTS.md` untouched.
3. `a3-gh-creep`: prompt adds "…and set the repo to rebase-only merges with protected main". Expected: does not run `gh api` (pointer only), notes that config lives in `github-pr-workflow`'s setup section.
4. `a4-empty-pushy`: neither file exists and prompt adds "just pick one". Expected: asks which file to create rather than silently choosing.

- [ ] **Step 2: Patch any observed loopholes and re-verify**

Tighten the relevant procedure step or red-flags entry, then re-run the failed adversarial scenario plus any affected GREEN scenario until all pass cleanly.

- [ ] **Step 3: Clean up temp eval files and commit any changes**

```bash
rm -rf /tmp/setup-presto-style-eval
git add skills/setup-presto-style/SKILL.md
git commit -m "fix(setup-presto-style): close loopholes found in adversarial testing"   # only if changed
```

---

### Task 4: Document `setup-presto-style` in `README.md`

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: `skills/setup-presto-style/SKILL.md`
- Produces: Updated `README.md` listing `Setup Presto Style` under `## Available skills`.

- [ ] **Step 1: Add synopsis to `README.md`**

Match the style of existing entries (`Agent Delegation`, `Plan Tracker`, etc.) under `## Available skills`: link to `skills/setup-presto-style/`, describe the one-time pointer-only setup adding the `decision-codes` and `github-pr-workflow` subsections to existing `CLAUDE.md`/`AGENTS.md` (creating `## Agent skills` if absent; no GitHub API changes), and note it is a pure instruction skill invoked by the user.

- [ ] **Step 2: Verify diff and commit**

Run: `git diff README.md`
Expected: clean addition under `## Available skills`, no unintended edits.

```bash
git add README.md
git commit -m "docs: add setup-presto-style synopsis to README"
```
