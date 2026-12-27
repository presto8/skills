---
name: decision-codes
description: Use when asking the user to choose between options, approve an action, or answer a pending decision, or when the user replies with a short two-letter code or "nd" for the next decision.
---

# Decision Codes

Label every choice you offer the user with a session-stable two-letter code (`[AA]`, `[AB]`, …) directly in chat text so the user can reply with two letters instead of prose, and verify state before acting on codes that authorize stateful or irreversible actions.

**Violating the letter of the rules is violating the spirit of the rules.**

## Inline Only — Never Use Interactive Question Tools

Always present coded choices as plain inline chat text. **Never** call modal or interactive question tools (`AskUserQuestion`, `request_user_input`, or any harness picker dialog), even if the harness exposes or prefers them.

- Inline codes stay visible in chat scrollback, let the user answer out of order or defer, and let them reply with a bare code (`AB`) or `nd`.
- Do not switch to a question tool for "just a quick multiple-choice prompt".

## Code Format & Session Sequence

When asking the user anything — especially when laying out two or more options — label every choice with a bracketed two-letter code: `[AA]`, `[AB]`, `[AC]`, …

The user may reply with just the code (with or without brackets, any case, e.g. `ab` or `[AB]`) in place of a sentence. Treat that reply as selecting that exact option.

Codes are unique and stable for the entire session, never per message:

- **Alphabetical sequence:** Take the next unused code in plain alphabetical order: `[AA]`, `[AB]`, `[AC]` … `[AZ]`, then `[BA]`, `[BB]` … `[BZ]`, and so on through `[ZZ]`. Never invent mnemonic codes (like `[WK]`/`[WD]`).
- **Skip reserved `[ND]`:** Never assign `[ND]` as an option code. After `[NC]`, the next code is `[NE]`.
- **Past `[ZZ]`:** Stop and ask the user how to proceed.
- **Never reuse for a different option:** Once a code is assigned, it can never be reassigned to any different or modified option, even after the original option is answered, declined, or dropped.
- **Identical re-offer only:** If the exact same option comes up again (same action, same target, same scope, same consequences — and still applicable, not already done), it may reuse its earlier code. If anything about it changed, assign a new unused code.
- **Stale or superseded codes:** If the user replies with a code whose option no longer applies (already done, superseded, or its premise changed), say what changed and ask. Do not act on it.
- **Compaction and new sessions:** After a context compaction, codes reset to `[AA]`. Explicitly announce the reset in the first message that uses codes again. Any code from before the compaction is void — if the user replies with one, say it predates the compaction and ask what they meant. A new session also starts at `[AA]`.

## Next Decision (`nd`) & Idle Surfacing

- When the user types `nd` (any case, with or without brackets, e.g. `nd`, `ND`, `[ND]`), treat it as **"next decision"** and present the next pending decision needing their input. If no decision is pending, say so plainly — do not invent one or imply pending work. Reserve `[ND]` exclusively for this shorthand.
- When all current tasks are finished and you would otherwise wait, proactively present the next pending decision needing the user's input, if one exists.
- Never imply background work is complete while it is still running.

## Self-Describing Options & No-Op Omission

Format every action option with its code first, then the action and target, then a short parenthetical stating what it is for:

```text
[AC] Merge PR #412 (fix null pointer in token refresh)
```

- Never write a bare `[AC] Merge PR #412` or `[AC] Merge it`, even if the target was described in the paragraph right above.
- **Omit passive default / no-op options.** Do not offer `[AD] Leave PR #412 open` alongside a merge code. Leaving an unmerged PR open (or doing nothing) is the default when the user does not pick the action code and needs no code.

## Example

```text
The login test fails on an expired token. Two ways to fix it:

[AA] Reject expired tokens in parse_session (small change; the existing retry path stays as is)
[AB] Refresh the token before parsing (fixes the login flow end to end; touches the auth client)
```

The user replies `ab`. Treat that as choosing `[AB]` and carry out the token
refresh — no need to ask them to restate it.

## State-Revalidated Action Codes

When a code authorizes a stateful or irreversible action (merging a PR, deploying, deleting data, publishing a release), the code remains valid **only** while the underlying state has not drifted since you offered it.

1. **Record a concrete snapshot when offering the code** — real identifiers (commit SHAs, versions, target refs), not memory.
2. **Re-verify every check before executing** when the user replies with the code, even if the user urges speed ("just run it").
3. **If any check fails or cannot be made:** do **not** execute. Explain specifically what changed since the code was offered. If the action is still possible, offer a **fresh unused code** — never reuse the old code.

### Worked Example: PR Merge Authorization

When offering a merge code, record the PR's head SHA, the base branch SHA (e.g. `origin/main`), and the files the PR touches. Before merging on that code, verify:

- The PR's head commit is still the exact same SHA (no new pushes, no rebase).
- Nothing merged to the base branch since the code was offered touches any file the PR changes (check both paths of any rename).
- The PR is still open, mergeable, and targeting the same base branch.

If `origin/main` moved and touched a file the PR modifies — even if the PR still reports mergeable — refuse the old code, state that `origin/main` updated that file, and offer a fresh unused code:

```text
Not merging on [AA]: origin/main moved from def222 to def999 and modified client.py since [AA] was offered. PR #42 is still open and mergeable at abc111.

[AD] Merge PR #42 (retry transient 502s in HTTP client, re-checked against origin/main def999)
```

## Quick Reference

| Situation | Required behavior |
|---|---|
| Asking a question / offering choices | Inline chat text with next unused `[AA]`…`[ZZ]` code; never call modal question tools |
| Last code was `[NC]` | Next code is `[NE]` (skip reserved `[ND]`) |
| User types `nd` | Present the next pending decision |
| Option changed slightly | Assign a fresh unused code; never reuse the old code |
| Default / do-nothing choice | Omit it; only code active choices |
| Context compacted | Reset to `[AA]`, announce reset on first coded message, void pre-compaction codes |
| User replies with action code after state drift | Refuse to execute, explain what changed, offer a fresh unused code if still valid |

## Red Flags — STOP

- Reaching for `AskUserQuestion` or `request_user_input` because the harness prefers it.
- Resetting to `[AA]` in a new turn of the same uncompacted session, or inventing mnemonic letters (`[WK]`).
- Assigning `[ND]` to an option, or treating `nd` as "no, don't" / ambiguous.
- Writing `[AA] Merge PR #42` without its parenthetical purpose, or adding `[AB] Leave PR #42 open`.
- Reusing an earlier code for a modified option ("it's basically the same thing").
- Acting on a code without re-checking recorded state because the user said "hurry" or "it still looks mergeable".
