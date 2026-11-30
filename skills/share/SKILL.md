---
name: Share
description: Upload text, a snippet, a log, or a file to a pastebin and return a shareable link. Use when asked to "share this", "paste this", "put this on the pastebin", "give me a link to this", "make a gist-like link", or to publish command output, code, or a generated HTML file. Works with paste.justfoo.com by default, or any MicroBin-compatible server.
---

# Share text or a file with a link

Run the bundled script:

```sh
~/.config/opencode/skills/share/scripts/share "some text"
~/.config/opencode/skills/share/scripts/share path/to/file.txt
cat log.txt | ~/.config/opencode/skills/share/scripts/share
```

It prints the resulting URL, e.g. `https://paste.justfoo.com/p/...`, and exits
non-zero with an error on the failure modes below.

## Text vs. attachment

- **Default (no `--file`)**: content is stored as text and rendered in the
  browser with the pastebin's text viewer. Use this for code, logs, config,
  Markdown, command output — anything the recipient should read at the link.
  Passing an existing file path uploads that file's *content* inline.
- **`--file`**: stores a real attachment with the original filename, served
  for download instead of display. Use it for binaries, archives, images, or
  a generated `.html` transcript that should be saved rather than shown as
  text. It requires an explicit path; it cannot read `--file` from stdin.

## Options

| Option | Purpose |
| --- | --- |
| `--server URL` | Base URL of the pastebin (default `$PASTEBIN_URL` or `https://paste.justfoo.com`) |
| `--file` | Attachment mode |
| `--privacy LEVEL` | `public`, `unlisted` (default), `readonly`, `private`, `secret` |
| `--password PASS` | Per-paste encryption password, for `private`/`secret` |
| `--expiration TIME` | `1min`, `10min`, `1hour`, `24hour`, `3days`, `1week`, `1month` … `16years`, `never` (default `1week`; the server may cap it) |
| `--burn-after N` | Delete after `N` reads (`1`, `10`, `100`, `1000`, `10000`) |

`public` is listed and discoverable; **`unlisted` is the default** — anyone
with the link can read it, but it is not listed. Choose `private` or `secret`
(plus `--password`) for sensitive content. Do not default to `public`.

## Authentication

The script reads the uploader password from `PASTEBIN_PASSWORD`, falling back
to `PASTE_JUSTFOO_PASSWORD`. It never hardcodes a password.

- If neither variable is set **and** the server is the default
  `paste.justfoo.com`, the script refuses to upload and says so. Tell the user
  to export the password in their shell profile or environment file; do not
  guess it or type it inline for them.
- Custom MicroBin servers without an uploader password work with both
  variables unset. The password field is simply omitted.

## Manual fallback

If the script cannot be used:

```sh
curl -F "content=@file.txt" \
     -F "uploader_password=$PASTEBIN_PASSWORD" \
     -F "privacy=unlisted" \
     -F "expiration=1week" \
     https://paste.justfoo.com/upload
```

Use `-F "file=@file.txt"` for attachment mode. Read `@from-a-file` (or stdin)
rather than putting large or shell-special content directly on the command
line. Omit the `uploader_password` field for servers that do not require one.

## Notes

- Verify the script printed a URL; the pastebin can return HTTP 200 with an
  unexpected body. Treat a missing/non-URL line as a failure.
- The uploader password and a per-paste encryption password are different:
  `PASTEBIN_PASSWORD` authenticates the upload, while `--password` /
  `plain_key` encrypts the paste itself. Do not conflate them.
- The server silently clamps an expiration longer than it allows; do not rely
  on the exact value for anything that matters.
- To share a conversation, generate it with the `transcript` skill first, then
  upload it here with `--file`.
