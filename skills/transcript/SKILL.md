---
name: Transcript
description: Save the current OpenCode conversation as a polished, self-contained HTML file. Use when asked to "save this conversation", "make a transcript", "export our chat", "save the session as HTML", or "turn this into a readable document". Also use when a transcript is wanted for sharing, archiving, or printing.
---

# Save a conversation as HTML

Run the bundled script:

```sh
~/.config/opencode/skills/transcript/scripts/transcript
```

With no arguments it exports the **current** session (from
`OPENCODE_SESSION_ID`) and writes `transcript-<timestamp>-<id>.html` in the
current directory. It prints the absolute path on success.

```sh
# explicit session, custom path
scripts/transcript ses_abc123 --out ~/Downloads/chat.html

# sharing: summary line only, credentials scrubbed
scripts/transcript --variant share --out chat.html

# archival: expandable reasoning and tool details
scripts/transcript --variant archive --out chat.html

# open in the default browser when done
scripts/transcript --open

# write to stdout (e.g. to pipe into a paste service)
scripts/transcript --out -
```

## Variants

`--variant archive` (default) keeps the complete record: each turn's activity
line expands to the full reasoning and tool call inputs/outputs. Use it for
local archives and debugging.

`--variant share` is for links and handoffs. It shows the same one-line
activity summary but **does not include the reasoning or tool details in the
HTML at all**, so there is nothing to expand and nothing hidden in the page.
It also automatically requests a sanitized export and applies a best-effort
credential scrub: common token formats (GitHub, Slack, AWS, Google, OpenAI),
bearer/authorization/cookie headers, passwords and secrets in `name=value`
pairs, URL-embedded credentials, private key blocks, JWTs, and home directory
paths are replaced with `[redacted]` or `~`.

The scrub is a safety net, not a guarantee. Review the file before uploading
anything you consider sensitive. `--no-sanitize` disables both the sanitized
export and the scrub while still keeping the share variant non-expandable.

## What the HTML contains

- A header with the session title, date, working directory, model, session ID,
  and message/tool/token totals.
- User messages as bubbles; assistant replies with rendered Markdown.
- One activity line per conversation turn, covering every model step between
  two user messages, e.g.
  `⋮ Thought for 6s · 4 tool calls (shell ×3, read ×1) · 12.4s`. In the
  default archive variant it is collapsible: opening it reveals all reasoning
  and tool call details for the turn. The share variant renders the line
  without any details. Failed tool calls turn the line orange.
- Light/dark styling that follows the reader's OS setting, plus print styles.

The document has **no external dependencies** — CSS is inline and Markdown is
rendered at generation time — so the file works offline and can be attached to
an email or opened anywhere.

## Options

| Option | Purpose |
| --- | --- |
| `--out PATH` | Output file, or `-` for stdout |
| `--title TEXT` | Override the document title |
| `--sanitize` | Ask `opencode session export` to redact sensitive transcript/file data (implied by `--variant share`) |
| `--no-sanitize` | Skip redaction and the credential scrub in the share variant (not recommended) |
| `--variant MODE` | `archive` (default) keeps expandable details; `share` shows only the activity line and scrubs credentials |
| `--activity MODE` | `line` (default) shows the one-line summary; `full` expands reasoning and tool calls as detail blocks (archive only); `none` hides them |
| `--no-tools` | Omit tool calls (and tool counts in the summary line) |
| `--no-reasoning` | Omit reasoning (and thinking time in the summary line) |
| `--max-output N` | Tool output characters to keep (default 20000) |
| `--open` | Open the result in the default browser |

Passing both `--no-tools` and `--no-reasoning` is the same as
`--activity none`. Use `--activity full` when the reader needs the exact
commands and outputs.

The positional argument is a session ID; omit it to use the current session,
falling back to the newest session in the project when run outside a session.

## Sharing the result

The script only writes a local file. To publish it, hand the file to the
`share` skill:

```sh
~/.config/opencode/skills/transcript/scripts/transcript \
    --variant share --out /tmp/chat.html
~/.config/opencode/skills/share/scripts/share --file /tmp/chat.html
```

Use `--file` so the HTML stays a downloadable file rather than being shown as
inline text. `--variant share` already scrubs credentials and omits the tool
details, but review the file before uploading anything sensitive. If the user
only needs to read it, `--open` is usually better than a paste.

## Requirements and caveats

- Needs the `opencode` CLI on `PATH` (it calls `opencode session export`).
- Prose is Markdown-rendered with Python's `markdown` module when installed,
  otherwise `pandoc`; with neither, messages fall back to plain `<pre>`
  blocks. The output is valid HTML in every case.
- Raw HTML in messages is escaped and displayed as text, and the generated
  HTML is passed through an allowlist sanitizer, so transcript content
  (including untrusted tool output) cannot inject scripts or event handlers.
- The transcript is a snapshot: it does not update as the conversation
  continues, and a tool call still running at export time shows its current
  state.
