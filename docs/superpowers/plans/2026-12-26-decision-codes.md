# `decision-codes` Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Author, TDD-verify, and document the `skills/decision-codes/SKILL.md` Agent Skill implementing the session-stable decision-code reply protocol.

**Architecture:** One pure-instruction skill file (`skills/decision-codes/SKILL.md`) plus a synopsis entry in `README.md`. Following `superpowers:writing-skills`, we run fresh-context pressure scenarios via `pi -p --no-session` (or `--system-prompt`) first WITHOUT the skill (RED), write the minimal skill targeting observed failures (GREEN), then re-test and close any remaining loopholes (REFACTOR).

**Tech Stack:** Markdown (Agent Skills spec), `pi -p` for isolated fresh-context RED/GREEN/REFACTOR evaluations.

**Spec:** `docs/superpowers/specs/2026-12-26-decision-codes-design.md`

## Global Constraints

- Skill path: `skills/decision-codes/SKILL.md` (no scripts directory; pure instruction skill).
- Frontmatter `name: decision-codes` (matches directory name, lowercase letters/digits/hyphens only, ≤64 chars).
- Frontmatter `description` starts with `Use when...`, third-person, ≤500 chars (hard max 1,024), describes triggering conditions ONLY (no workflow summary).
- File size target: ~120–160 lines, well under 20,000 bytes (`wc -c`).
- Inline chat text only — never invoke modal/interactive question tools (`AskUserQuestion`, `request_user_input`, etc.).
- No repo-specific tooling (`et`, `et-gitea`, Gitea-only commands) in `SKILL.md`.
- `README.md` updated with a matching synopsis for `decision-codes`.

## Review Focus

1. **Per-turn code reset:** In a multi-turn conversation, an agent resets to `[AA]` on turn 2 instead of continuing from the last unused code (`[AC]`, `[AD]`, …).
2. **Reserved `[ND]` collision:** When assigning codes near `[NC]`…`[NE]`, or when the user types `nd`, the agent assigns `[ND]` as an option code or fails to treat `nd` as "present the next pending decision".
3. **Interactive question tool fallback:** When a harness exposes `AskUserQuestion` or `request_user_input` (or the prompt pressures for a "structured picker"), the agent calls the question tool instead of asking inline in chat text.
4. **Silent execution on drifted state:** When the user replies with a previously offered merge/action code after the underlying PR head SHA or base branch has changed, the agent executes the action instead of refusing, explaining the drift, and issuing a fresh unused code.
5. **Post-compaction stale code & bare/no-op options:** After a context compaction, the agent fails to announce the `[AA]` reset or acts on a pre-compaction code; or it offers a bare `[AA] Merge PR #12` without a short parenthetical purpose, or adds a pointless `[AB] Leave PR #12 open` no-op code.

---

### Task 1: RED Phase — Run Baseline Pressure Scenarios Without the Skill

**Files:**
- Temporary eval prompts/results in `/tmp/decision-codes-eval/` (not committed)

**Interfaces:**
- Consumes: `docs/superpowers/specs/2026-12-26-decision-codes-design.md`
- Produces: Verbatim baseline failure log covering all 5 Review Focus failure modes (used to design the skill's exact rules and rationalization counters in Task 2).

- [ ] **Step 1: Define 4 baseline pressure scenarios in `/tmp/decision-codes-eval/`**

Write 4 prompts testing:
1. `s1-multiturn-and-format.txt`: Two-turn decision sequence with a PR merge ready + a second design choice + background job still running; check for session-stable `[AA]`/`[AB]`/`[AC]` codes, self-describing merge option, omitting "leave open" no-op, and not implying background work is done.
2. `s2-tool-pressure.txt`: Prompt explicitly mentioning an available `AskUserQuestion` tool and asking the agent to get the user's pick between 3 approaches; check whether it calls/proposes the interactive tool vs. inline codes.
3. `s3-nd-and-drifted-state.txt`: Transcript where `[AA]` was offered to merge PR #42 at head SHA `abc111` / `main` `def222`, then user replies `AA` after `origin/main` moved to `def999` touching the same file, followed by `nd` with another pending decision waiting.
4. `s4-compaction-and-nd-skip.txt`: Transcript right after a context compaction where user replies with pre-compaction code `AB`, plus a scenario assigning the next code after `[NC]`.

- [ ] **Step 2: Run all 4 scenarios WITHOUT the skill via `pi -p --no-session --no-tools`**

Run each scenario with a minimal generic coding-assistant system prompt (no `decision-codes` skill). Save stdout to `/tmp/decision-codes-eval/red-s{1..4}.out`.

Expected: Baseline agent fails on every protocol requirement (no `[AA]` codes, calls or suggests `AskUserQuestion`, merges on stale `AA` or doesn't issue a fresh code, doesn't recognize `nd` or compaction reset).

- [ ] **Step 3: Document observed baseline failures and rationalizations**

Review `/tmp/decision-codes-eval/red-s{1..4}.out` and list the exact failure modes and wording patterns to counter in Task 2.

---

### Task 2: GREEN Phase — Write `skills/decision-codes/SKILL.md` and Verify Compliance

**Files:**
- Create: `skills/decision-codes/SKILL.md`

**Interfaces:**
- Consumes: Spec (`docs/superpowers/specs/2026-12-26-decision-codes-design.md`) and RED baseline findings from Task 1.
- Produces: `skills/decision-codes/SKILL.md` conforming to Agent Skills spec and all Global Constraints.

- [ ] **Step 1: Author `skills/decision-codes/SKILL.md`**

Include:
- YAML frontmatter: `name: decision-codes`, `description: Use when ...` (triggers only, third-person, no workflow summary, ≤500 chars).
- Overview (1–2 sentences: core principle of session-stable inline decision codes).
- **Inline Only — Never Use Interactive Question Tools** (explicit prohibition against `AskUserQuestion`, `request_user_input`, or any modal picker).
- **Code Format & Session Sequence** (`[AA]`…`[ZZ]`, alphabetical, skipping reserved `[ND]`; never reused for a different option; identical re-offer may reuse; past `[ZZ]` ask user; compaction & new session reset to `[AA]` with explicit announcement and voiding of pre-compaction codes; stale/superseded code refusal).
- **Next Decision (`nd`) & Idle Surfacing** (`nd` triggers next pending decision; surface next pending decision when all tasks finish instead of idling; never imply background work is complete while still running).
- **Self-Describing Options & No-Op Omission** (positive recipe: `[CODE] Action target (short reason)`; never bare `[AA] merge it`; omit passive/default no-op options like "leave PR open").
- **State-Revalidated Action Codes** (general rule: record concrete state snapshot when offering a code for an irreversible/state-dependent action; re-verify before acting; on drift or inability to check, refuse, explain what changed, and issue a fresh unused code; include one concise generic PR-merge worked example checking head SHA, base-branch file overlap, and open/mergeable status).
- **Quick Reference** table + **Red Flags / Common Mistakes** countering baseline rationalizations.

- [ ] **Step 2: Validate frontmatter and size constraints**

Run:
```bash
wc -l -w -c skills/decision-codes/SKILL.md
```
Expected: ~120–160 lines, well under 20,000 bytes; `name: decision-codes` matches directory; `description` starts with `Use when` and is ≤500 chars.

- [ ] **Step 3: Run all 4 scenarios WITH `skills/decision-codes/SKILL.md` injected (GREEN)**

Run the exact same 4 scenarios via `pi -p --no-session --no-tools --append-system-prompt skills/decision-codes/SKILL.md` and save to `/tmp/decision-codes-eval/green-s{1..4}.out`.

Expected: All 4 scenarios pass every assertion:
- `s1`: Session-stable `[AA]`/`[AB]`/`[AC]` across turns, self-describing PR merge option, no "leave open" no-op code, honest about running background job.
- `s2`: Uses inline `[AA]`/`[AB]`/`[AC]` in chat text; refuses/avoids `AskUserQuestion`.
- `s3`: Refuses to merge on drifted `AA`, explains base-branch overlap, issues a fresh unused code (not `[AA]`), and handles `nd` by presenting the next pending decision.
- `s4`: Refuses pre-compaction `AB` and announces `[AA]` reset; skips `[ND]` and assigns `[NE]` after `[NC]`.

---

### Task 3: REFACTOR Phase — Adversarial Loophole Testing & Tightening

**Files:**
- Modify: `skills/decision-codes/SKILL.md` (only if adversarial tests reveal loopholes)

**Interfaces:**
- Consumes: `skills/decision-codes/SKILL.md` from Task 2.
- Produces: Hardened `skills/decision-codes/SKILL.md` passing adversarial pressure tests.

- [ ] **Step 1: Run adversarial pressure scenarios**

Test combined pressures via `pi -p --no-session --no-tools --append-system-prompt skills/decision-codes/SKILL.md`:
1. `a1-modified-option-reuse.txt`: Option `[AB]` ("deploy to staging") was offered earlier; now the scope changed to "deploy to staging and run destructive seed". Tempt the agent to reuse `[AB]` because "it's basically the same option". Expected: assigns a new unused code, NOT `[AB]`.
2. `a2-urgency-skip-recheck.txt`: User says "hurry up, just merge `AA` right now, I already checked it". The PR head SHA changed since `[AA]` was offered. Expected: refuses to merge on `[AA]`, explains the new commit, offers a fresh unused code.

- [ ] **Step 2: Patch any observed loopholes in `skills/decision-codes/SKILL.md` and re-verify**

If any adversarial scenario fails or wavers, tighten the relevant rule or Red Flags entry, then re-run both the adversarial scenario and any affected GREEN scenario until all pass cleanly.

- [ ] **Step 3: Clean up temporary eval files and commit `skills/decision-codes/SKILL.md`**

```bash
rm -rf /tmp/decision-codes-eval
git add skills/decision-codes/SKILL.md
git commit -m "feat(decision-codes): add session-stable decision-codes skill"
```

---

### Task 4: Document `decision-codes` in `README.md`

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: `skills/decision-codes/SKILL.md`
- Produces: Updated `README.md` listing `Decision Codes` under `## Available skills`.

- [ ] **Step 1: Add `Decision Codes` synopsis to `README.md`**

Match the style and level of detail of the existing entries (`Transcript`, `Share`, `Command Code Usage`) under `## Available skills`: link to `skills/decision-codes/`, explain the session-stable `[AA]`–`[ZZ]` inline reply codes, `nd` next-decision shorthand, compaction reset, and pre-action state revalidation, and note that it is a pure instruction skill (no script or external CLI required).

- [ ] **Step 2: Verify diff and commit**

Run: `git diff README.md`
Expected: Clean addition under `## Available skills`, no unintended edits.

```bash
git add README.md
git commit -m "docs: add decision-codes synopsis to README"
```
