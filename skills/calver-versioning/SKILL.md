---
name: calver-versioning
description: Use when versioning a project with CalVer (YYYY.M.D[.N]), scaffolding a repo-local bump script, wiring --version to a single source of truth, or creating release tags. Covers pyproject.toml, package.json, Cargo.toml, and plain VERSION files, same-day increments, and protected-main/PR workflows.
---

# CalVer Versioning

Use date-based versions (`YYYY.M.D[.N]`) that sort chronologically, stay
monotonic on the same day, and are trivial to bump locally. Keep one manifest
as the source of truth, let packaging/build files read from it, and never
duplicate the version string.

## Version Format

- `YYYY.M.D` with **unpadded** month and day: `2026.1.5`, not `2026.01.05`.
- Same-day release bumps append a counter starting at `.1`:
  `2026.12.26`, `2026.12.26.1`, `2026.12.26.2`, …, `.9`, `.10`.
- Moving to a new day drops the counter: `2026.12.26.4` → `2026.12.27`.
- Reject malformed versions (`1.2`, `2026-12-26`) and versions whose date is
  **ahead of today** (clock skew or a bad edit).
- Git tags use `v<version>` — annotated tags (`git tag -a v2026.12.27 -m
  v2026.12.27`), not lightweight tags.

## Single Source of Truth

Pick exactly one manifest and make everything else read it:

| Ecosystem | Canonical field | Other files read from it |
| --- | --- | --- |
| Python | `version = "..."` in `pyproject.toml` (`[project]`) | Nix: `(builtins.fromTOML (builtins.readFile ./pyproject.toml)).project.version` |
| Node | `"version"` in `package.json` | `npm pkg get version`, or read at build time |
| Rust | `version = "..."` in `Cargo.toml` (`[package]`) | `env!("CARGO_PKG_VERSION")` |
| Generic | `VERSION` file containing one line | Makefile, Nix: `(builtins.readFile ./VERSION)` |

Never hardcode the version in a second place (Nix derivation, Dockerfile,
docs badge, etc.); derive it. If a build file reads the manifest, counting the
manifest in that file's inputs is enough — no generated files.

## Runtime Version Output

In a git checkout, report the manifest version plus build provenance:
`<version> (<branch>@<short-sha>)`, adding `-dirty` when tracked files differ
from `HEAD`. Use `<short-sha>` alone if detached. When not in a checkout
(installed package/binary), fall back to the installed package's metadata, then
`unknown`.

Pattern (Python, mirrors `~/src/fig/src/fig.py`):

```python
def get_version() -> str:
    repo_root = os.path.dirname(os.path.dirname(__file__))
    pyproject = os.path.join(repo_root, "pyproject.toml")
    ver = None
    if os.path.exists(pyproject):
        try:
            ver = toml.load(pyproject)["project"]["version"]
        except Exception:
            pass
    if ver is None:
        from importlib.metadata import version as pkg_version, PackageNotFoundError
        try:
            ver = pkg_version("MyPackage")
        except PackageNotFoundError:
            ver = "unknown"
    git_info = _git_info(repo_root)
    return f"{ver} ({git_info})" if git_info else ver
```

Expose it as both `--version` / `-V` and a `version` subcommand. Keep the git
probe fast: `git rev-parse --short HEAD`, `git rev-parse --abbrev-ref HEAD`,
and `git diff --quiet HEAD`; swallow errors and impose a short timeout.

## Scaffolding a Repo-Local `bump` Script

Create an executable `bump` at the repo root (stdlib only, no third-party
dependencies), with unit tests. Requirements:

1. **Compute** the next version from the manifest's current value and
   `date.today()`:
   - `cur_date < today` → `YYYY.M.D`
   - `cur_date == today` → `YYYY.M.D.(seq + 1)` (a missing counter is 0)
   - `cur_date > today` or unparseable → error, exit non-zero.
2. **Rewrite in place, preserving formatting and comments.** Use a targeted
   regex for the single version line; never round-trip through a generic TOML
   or JSON writer that reorders or reformats the file. Match only the first
   occurrence, and for TOML scope to `[project]` / `[package]` if the file has
   multiple sections. For `VERSION`, write the string with a trailing newline.
3. **Guard git actions** (skip with `--no-git`):
   - Refuse if staged changes exist (`git diff --cached --quiet`).
   - Refuse if tag `v<target>` already exists (`git rev-parse -q --verify
     refs/tags/v<target>`).
4. **Commit and tag locally:** `git add <manifest>`, commit `version: <target>`,
   create annotated tag `v<target>`. **Never push** — leave that to the user or
   the repo's PR workflow.
5. **Flags:** `-n` / `--dry-run` prints `current -> target` and intended
   actions without touching files or git; `--no-git` updates the manifest only.
6. **Tests** (`pytest` or equivalent) cover: rollover to today, same-day
   increments (including `.9` → `.10`), future/invalid rejection, formatting
   preservation (comments and blank lines intact), and dry-run/no-git no-ops.

Reference implementation: `~/src/fig/bump` and `~/src/fig/tests/test_bump.py`.

## Protected `main` / PR Workflow

On repos using `github-pr-workflow` (protected `main`, rebase-merge), do not
run the default bump on `main` — it would commit/tag directly there, and a
rebase-merge rewrites the commit SHA so an early tag points at an orphan.

1. In the feature worktree, run `bump --no-git` (or `--dry-run` first) so only
   `pyproject.toml` / manifest changes.
2. Commit the manifest change with the rest of the PR (or as its own
   `version: <target>` commit) and open the PR.
3. After the PR is merged and `main` fast-forwarded, tag the merged commit:

   ```sh
   git tag -a v<target> -m v<target>
   git push origin v<target>
   ```

On repos that allow direct pushes to `main`, the script's single-step commit +
tag is fine; push the branch and tag together only when asked.

## Quick Reference

| Task | Command / rule |
| --- | --- |
| Next version | Same day → `+ .1`; new day → drop counter |
| Bump preview | `./bump -n` |
| Manifest only | `./bump --no-git` |
| Bump + local commit + tag | `./bump` |
| Tag format | Annotated `vYYYY.M.D[.N]` |
| Protected `main` | `--no-git` in PR, tag after merge |
| Never | Duplicate version strings, auto-push, tag pre-rebase commits |

## Red Flags — STOP

- Editing the version in two places instead of deriving one from the manifest.
- Round-tripping the manifest through a formatter that rewrites the whole file.
- Tagging before a rebase-merge lands, or pushing the bump commit/tag without
  being asked.
- Bumping with staged changes present or reusing an existing `v<version>` tag.
- Accepting a current version dated in the future or silently falling back to
  today's date.
