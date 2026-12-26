---
name: bin-helper-scripts
description: Use when designing, adding, or auditing repo-local `bin/` helper scripts that replace repetitive, permission-prompting agent shell commands with path-jailed, allowlisted executables.
---

# Bin Helper Scripts

Replace repetitive, confirmation-prompting agent commands (`curl` + `python3 -c` one-liners, ad-hoc `rm`/`mv` cleanup, multi-step probes) with small, single-purpose scripts in `bin/` that enforce hard safety invariants in code and can be safely allowlisted.

## When to Create a `bin/` Script

Create a `bin/` helper when an operation is:
- **Repeated across sessions** (checks, worktree lifecycle, API queries, post-merge sweeps).
- **Noisy or prompt-triggering** as raw shell (`curl` + inline JSON parsing, `rm -rf`, `python3 -c` probes).
- **Safety-sensitive** enough that enforcing path bounds, credential handling, or refusal conditions in code is more reliable than relying on prompt rules alone.

Do **not** create a `bin/` script for one-off commands or operations already covered cleanly by a single standard CLI call.

## Required Safety Invariants

Every script in `bin/` must enforce these invariants in code:

### 1. Strict Filesystem Jail

A script may touch **only** the repository checkout it lives in (`Path(__file__).resolve().parent.parent`) and the project's designated scratch root (e.g. `$XDG_RUNTIME_DIR/<repo>-work`).

- Resolve every target path with `Path.resolve()` (which follows both `..` and symlinks) and verify containment with `resolved.relative_to(allowed_root)` before any read/write/delete.
- Validate name/slug arguments before building paths (single plain path component, no `/`, not `.` or `..`, restricted character set).
- Anchor git commands to the repo with `git -C <repo_root>` rather than assuming `cwd`.
- Send test/tool temp directories to a fresh subdir under the scratch root, never `/tmp`.
- Document any unavoidable read-only exception (e.g. reading a CLI's existing config file under `~/.config/`).

```python
def require_under(path: Path, root: Path) -> Path:
    root = root.resolve()
    resolved = path.resolve()
    try:
        resolved.relative_to(root)
    except ValueError:
        raise ScriptError(f"refusing: {path} resolves to {resolved}, not under {root}") from None
    return resolved
```

### 2. Separate Routine Bookkeeping from Destructive / Irreversible Actions

- Keep routine read/write wrappers free of high-impact actions (e.g. a PR bookkeeping script has no `merge` subcommand and refuses any request path containing `/merge`).
- Put high-impact actions (like merging or force-pushing) in their own dedicated script that enforces mechanical eligibility checks (e.g. PR is open, mergeable, targeting `main`; `--force-with-lease=<branch>:<sha>` required, plain `--force` rejected).
- **Pre-approved execution is not authorization:** allowlisting a script in harness settings removes the shell confirmation prompt; it never waives workflow authorization rules (such as explicit user approval before merging).

### 3. Safe Credential Handling

- Read tokens only from existing local config files or environment variables — never hardcode them and never accept them as positional CLI arguments.
- Never print tokens to stdout/stderr, write them to temp files, or pass them in `argv` (pass via child process `env` if a subprocess needs them).
- Redact tokens from any error message or URL that might echo them back.

### 4. Agent-Friendly I/O

- Support `--body-file -` (stdin) for multi-line text so agents can pipe heredocs without creating temp files.
- Produce compact, deterministic, single-line-per-check summaries so output is easy to scan and parse.
- Use clear, non-zero exit codes only for actionable failures (distinguish informational notices from errors).
- Refuse silently doing the wrong thing: if a script defaults to operating on `repo_root()` instead of `cwd`, document that clearly and accept an explicit worktree argument.

## Wiring Into the Repository

When adding a new script to `bin/`, do all three in the **same PR**:

1. **Add the executable** under `bin/<name>` (`chmod +x`) with a module docstring stating its scope, path jail, and refusal rules.
2. **Document it in `AGENTS.md`** under a `Helper scripts` section: one bullet with usage, what raw command it replaces, and any authorization boundary.
3. **Allowlist it** in the project's harness permission config (e.g. `.claude/settings.local.json`) and ensure `bin/` is on `PATH` in the dev shell (e.g. `devenv.nix` / `.envrc`), if used.

## Quick Reference

| Concern | Requirement |
|---|---|
| Path safety | `Path.resolve()` + `relative_to(allowed_root)` on every target; validate slugs first |
| Repo anchoring | Derive repo root from `Path(__file__).resolve().parent.parent`; pass `git -C` |
| High-impact actions | Isolate in a separate script; hard-refuse them in routine wrappers |
| Credentials | Read from config/env, pass via child env only, never print or put in `argv` |
| Multi-line input | Accept `--body-file -` (stdin) to avoid temp files |
| Adding a script | Script + `AGENTS.md` entry + allowlist update in the same PR |

## Red Flags — STOP

- Checking path containment with string prefix matching (`str(p).startswith(...)`) instead of `Path.resolve().relative_to(...)`.
- Adding a `merge` or `delete-remote` subcommand to a routine bookkeeping wrapper.
- Passing an API token on a subprocess command line (`argv`) or printing raw exception URLs without redaction.
- Assuming `cwd` is the main checkout instead of anchoring to `Path(__file__).resolve().parent.parent`.
- Adding a `bin/` script without updating `AGENTS.md` and the allowlist in the same PR.
