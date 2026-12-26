# `decision-codes` Skill Design

## Intent & Why

Generalize the session-stable option-code reply protocol from `~/src/et/AGENTS.md` ("Asking the user") into an installable Agent Skill (`skills/decision-codes/SKILL.md`) in `presto8/skills`. Lets users answer agent decisions with short two-letter codes (`[AA]`, `[AB]`, …) in normal chat without copying the rules into every repo's `AGENTS.md`, while preserving safety against stale or drifted approvals.

## Goals, Non-Goals, Anti-Goals

**Goals:**
- Session-stable, non-reused alphabetical codes `[AA]`…`[ZZ]` (skipping reserved `[ND]`).
- Inline chat text only — never invoke modal/interactive question tools (`AskUserQuestion`, `request_user_input`, etc.).
- Pull-based decision flow via `nd` ("next decision") and idle-time surfacing of the next pending decision without falsely implying background work finished.
- Self-describing action options (code + target + short why) and omitting codes for passive/no-op defaults.
- Pre-action state revalidation for irreversible/stateful authorization codes, with PR merging as the worked example.
- Compaction/new-session reset semantics and stale-code refusal.

**Non-Goals:**
- General interviewing or "how to ask good clarifying questions" frameworks (those already exist and compose with this skill).
- Repo-specific git/Gitea/GitHub merge commands or tooling (projects keep those in their own `AGENTS.md`).
- Bundled scripts — pure instruction skill.

**Anti-Goals:**
- Calling interactive question tools that block the chat stream or hide code history.
- Reusing codes per message (`[AA]` every turn) or silently executing a code whose premise/state has drifted.
- Bloating context with verbose prose or multi-variant examples.

## Constraints

- Lives at `skills/decision-codes/SKILL.md`; `README.md` updated with a synopsis.
- Frontmatter `name: decision-codes` (matches directory name, lowercase/hyphens per Agent Skills spec); `description` starts with `Use when...` with triggering conditions only (no workflow summary).
- Compact enough for frequent/every-session use (target ~120–160 lines, well under 20KB).
- Verified with `writing-skills` TDD (RED baseline → GREEN skill → REFACTOR loopholes).

## Approaches Considered

1. **Concise rulebook + worked example (chosen):** Self-contained `SKILL.md` with the strict protocol contract, self-describing option rules, general state-revalidation rule + one generic PR-merge worked example, quick-reference table, and rationalization/red-flags guardrails. Best balance of token efficiency and cross-model compliance.
2. **Minimal verbatim port of `et`'s section:** ~50 lines without worked example or anti-drift guardrails. Lighter on tokens, but prone to agents resetting codes per turn or falling back to `AskUserQuestion` outside `et`.

## Decided Details

- **Skill name:** `decision-codes`.
- **Scope:** Core protocol only (no general clarifying-question pedagogy, no Gitea/`et`-specific tooling).
- **Interactive question tools:** Never use them when this skill applies; always ask inline in chat text.
- **State revalidation:** General rule for stateful/irreversible action codes (record concrete state snapshot when offering; re-verify before acting; if drifted, explain and issue a fresh unused code), illustrated with one generic PR-merge example (head SHA, base branch overlap, open/mergeable).

## Left to the Builder

- Exact wording, quick-reference table, and rationalization counters refined through RED→GREEN→REFACTOR pressure testing.
- `README.md` synopsis matching the style of existing skills.
