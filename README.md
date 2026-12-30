# Skills

A collection of [Agent Skills](https://skills.sh) I use and maintain. Each
skill lives in its own directory under [`skills/`](skills/) with a `SKILL.md`
that tells an agent when and how to use it.

## Available skills

### [Agent Delegation](skills/agent-delegation/)

Coordinate background subagents and parallel worktree waves without model
drift or shared-file conflicts. Maps each parent model family (Gemini,
Anthropic, DeepSeek, GPT) to its single worker tier on the same provider,
isolates each worker in its own worktree/branch, keeps shared index files
(`AGENTS.md`, `plan/0-backlog`) off-limits to workers for central
reconciliation, and enforces honest background status reporting. Pure
instruction skill.

### [Plan Tracker](skills/plan-tracker/)

Track planned work in a git-backed `plan/` directory indexed by
`plan/0-backlog` instead of an external issue tracker. Covers automatic pickup
of untracked user drop-in notes, byte-for-byte copy verification, targeted
index edits, verifying user decisions against code before recording them, and
archiving completed notes to `plan/done/` without dangling references. Pure
instruction skill.

### [Bin Helper Scripts](skills/bin-helper-scripts/)

Design and audit repo-local `bin/` helper scripts that replace repetitive,
confirmation-prompting agent shell commands (`curl` + inline JSON, ad-hoc
cleanup, multi-step probes) with path-jailed, allowlisted executables. Enforces
`Path.resolve().relative_to(...)` filesystem jails, separation of routine
bookkeeping from high-impact actions, safe credential handling, and same-PR
`AGENTS.md` + allowlist wiring. Pure instruction skill.

### [GitHub PR Workflow](skills/github-pr-workflow/)

Standardize GitHub repository setup (rebase-only merges, protected `main`) and
agent PR discipline: keep the main checkout on `main` and do all branch work in
`$XDG_RUNTIME_DIR/<repo>-work/<slug>` worktrees, omit AI attribution from
commits and PRs, require explicit per-PR merge authorization, run a post-merge
sweep against remaining open PRs, and restrict autonomous rebases to same-day
PRs with explicit `--force-with-lease=<branch>:<old-sha>`. Pure instruction
skill; uses `git` and `gh`.

### [Decision Codes](skills/decision-codes/)

Label every choice an agent offers with a session-stable two-letter code
(`[AA]`, `[AB]`, … through `[ZZ]`, skipping reserved `[ND]`) directly in inline
chat text — never via modal interactive question tools. Users can reply with
just the code instead of prose, or type `nd` to pull the next pending decision.

Codes are never reused for a different or modified option, reset explicitly to
`[AA]` after context compaction, and require pre-action state revalidation
before executing stateful or irreversible actions such as merging a PR. Pure
instruction skill; no bundled script or external CLI required.

### [Setup Presto Style](skills/setup-presto-style/)

One-time, user-invoked repo setup that adds the canonical skill-pointer
subsections for `decision-codes` and `github-pr-workflow` under `## Agent
skills` in `AGENTS.md`, creating the file or heading if needed. If `CLAUDE.md`
exists, moves its contents to `AGENTS.md` (merging when both exist) and removes
it. Updates existing subsections in place without duplicating headings, and
confirms the exact edit before writing. Pointer-only: assumes `presto8/skills` is installed in the
runtime and does not change GitHub merge settings or branch protection. Pure
instruction skill; no bundled script required.

### [CalVer Versioning](skills/calver-versioning/)

Version a project with date-based versions (`YYYY.M.D[.N]`), backed by a
single manifest (`pyproject.toml`, `package.json`, `Cargo.toml`, or a plain
`VERSION` file) that packaging and runtime `--version` outputs read instead of
duplicating the string. Covers same-day increments, formatting-preserving bump
scripts with dry-run and guard rails, annotated `v<version>` tags, and tagging
after rebase-merge on protected `main` branches. Pure instruction skill; no
bundled script required.

### [Transcript](skills/transcript/)

Save the current OpenCode conversation as a polished, standalone HTML file.
It renders user and assistant messages, groups each turn's reasoning and tool
calls into a single collapsible activity line
(`⋮ Thought for 6s · 4 tool calls (shell ×3, read ×1) · 12.4s`), and needs no
network or CDN at read time.

Two variants make it useful for both sharing and auditing:

- `--variant share` keeps only the summary lines and applies a best-effort
  credential scrub (tokens, auth headers, password assignments, URL
  credentials, private keys, home paths).
- `--variant archive` keeps everything and lets the activity line expand to
  the full reasoning and tool inputs/outputs.

Requires the `opencode` CLI; Markdown rendering uses Python `markdown` or
`pandoc` when available.

### [Share](skills/share/)

Upload text, a snippet, a log, or a file to a pastebin and return a shareable
link. Defaults to the self-hosted MicroBin instance at `paste.justfoo.com`;
any MicroBin-compatible server can be used with `PASTEBIN_URL` / `--server`.

Supports inline text (readable at the link), `--file` attachments, privacy
levels from `unlisted` (default) through `private`/`secret`, expiration, and
burn-after-read. The uploader password comes from `PASTEBIN_PASSWORD` (or
`PASTE_JUSTFOO_PASSWORD`) and is never stored in the repository.

### [Command Code Usage](skills/commandcode-usage/)

Report the Command Code plan, monthly credits, and the rolling 5-hour and
weekly usage windows by calling the account API directly. Prints a compact
status block by default, with `--json` for machine-readable output and
`--short` for one line per meter.

Reads the API key from `~/.commandcode/auth.json` (or
`COMMAND_CODE_API_KEY`) and includes burn-rate projections on request.

## Installing

```sh
npx skills add presto8/skills
```

Or clone the repository and point your agent at the specific skill directory:

```sh
git clone git@github.com:presto8/skills.git
```

## Layout

```text
skills/
  <skill-name>/
    SKILL.md        # frontmatter + instructions
    scripts/        # optional executables
```

## License

Prose is licensed under [CC BY 4.0](LICENSE-CC-BY-4.0); scripts and other code
are [GPL-3.0-only](LICENSE-GPL-3.0). See [LICENSE](LICENSE) for the split.
