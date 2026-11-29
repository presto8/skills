---
name: Command Code Usage
description: Check Command Code (commandcode.ai) plan, monthly credits, and the rolling 5-hour/weekly usage windows via the account API. Default answer is a short status block only; "usage full" adds the burn-rate projection. Use when asked "check my commandcode usage", "how many credits do I have left", "am I near my limit", "when does my limit reset", or when a Command Code request is refused for a usage window.
---

# Checking Command Code usage

Run the bundled script:

```sh
~/.config/opencode/skills/commandcode-usage/scripts/ccusage
```

It prints the account, plan and renewal date, both usage windows with a
bar/percent and reset countdown, and monthly credits remaining. Add `--json`
for a machine-readable report (plan, windows, credits, errors). `--short`
prints one line per meter.

The script takes about 1–3 seconds, occasionally longer: the subscription
lookup has been seen to take 15–20 seconds, so allow up to 30s before
assuming it hung.

## What it reads

| Endpoint | Used for |
| --- | --- |
| `GET /alpha/whoami` | account name, email |
| `GET /alpha/billing/subscriptions` | plan id, period end, renewal |
| `GET /alpha/billing/credits` | monthly credits left, 5-hour and weekly windows |

These are the same endpoints the `@magpie-community/opencode-commandcode-auth`
provider plugin uses. They are undocumented and under `/alpha`, so a future
API change can break the script — if it returns an HTTP error, say so plainly
rather than guessing numbers.

Authentication is the key in `~/.commandcode/auth.json` (`apiKey`). Set
`COMMAND_CODE_API_KEY` to check a different key (e.g. a teammate's or a CI
key); the script never prints the key. `COMMANDCODE_API_BASE` overrides the
API host if ever needed.

## How to read the numbers

- **Plan** comes from `planId`; the monthly pool is the plan's credit grant
  (Go 10, GOAT 70, Pro 30, Pro v1 80, Max 150, Ultra 300, Team Pro 40).
- **Monthly credits**: `monthlyCredits` is what is *left*, not what is used.
  Used = plan pool − remaining, e.g. `8.27 of 10 credits left (1.73 used, 17%)`.
  It resets at the subscription's `currentPeriodEnd`.
- **5-hour / Weekly**: rolling windows over included credits, not requests.
  A window opens on first use and resets that many hours/days later. Caps on
  Go are 3 and 6 credits. `exceeded: true` means requests are being refused
  until `resetAt`.
- **Extra credits** (`purchasedCredits` + `freeCredits`) are pay-as-you-go:
  never capped, spent before the monthly pool when a window is full. Report
  them separately, never add them into the monthly pool.
- On Go, GOAT and Pro a "credit" is a usage-value unit, not a dollar — don't
  describe the balance as dollars unless the plan is pay-as-you-go/Provider.

## Reporting to the user

There are two modes. **Default to short.** Only include the projection when
the user asks for it — `usage full`, "full details", "projection", "will I
run out".

### Short report (default)

Just the block below and the footer line. No projection section, no tables,
no prose paragraphs — unless a window is actually `exceeded` or nearly full,
in which case say what is being refused and when it clears.

```text
Command Code · Go plan     renews Dec 23 (23d 8h) · dry Dec 18
----------------------------------------------------------------
  5-hour    [█░░░░░░░░░]    7.3%   0.22 /  3.00   reset   4h 31m
  Weekly    [████░░░░░░]   43.3%   2.60 /  6.00   reset   8h 12m
  Monthly   [███░░░░░░░]   26.0%   2.60 / 10.00   reset   Dec 23
----------------------------------------------------------------
```

✓ Clear of both caps • extra credits: none
Tip: `usage full` for projection and full details

Both modes show `· dry <date>` in the header — it is the one-line summary that
justifies the block. The short report just omits the burn-rate detail below it.

### Full report

Triggered by `usage full` (or an explicit ask for the projection): the same
block, then the projection (see [Projecting run-out](#projecting-run-out)) and
the escape hatches.

```text
Command Code · Go plan     renews Dec 23 (24d 9h) · dry Dec 18
--------------------------------------------------------------
  5-hour    [█░░░░░░░░░]    1.5%   0.05 /  3.00   reset 4h 51m
  Weekly    [███░░░░░░░]   34.8%   2.09 /  6.00   reset  1d 9h
  Monthly   [██░░░░░░░░]   20.9%   2.09 / 10.00   reset Dec 23
--------------------------------------------------------------
```

✓ Clear of both caps · extra credits: none

### The block

Render as a monospace block — plan/renewal header, dashed rules, one line per
meter — then a separate footer line.

Rules that make it hold together:

- 10-cell bar, `█` filled / `░` empty, rounded to the nearest cell. Any
  non-zero value gets at least one `█`, so 1.5% never renders as an empty bar
  — but that also means anything under 5% looks like 5-10%; say so when
  precision matters.
- `LIMIT` shows `used / cap` with both numbers right-aligned so the slashes
  stack; reset values are right-aligned in the last column so `4h 51m`,
  `1d 9h` and `Dec 23` line up on the right edge.
- Rows ordered fastest-resetting window first, monthly pool last.
- The **run-out date belongs in the header**, right of the renewal:
  `renews Dec 23 (24d 9h) · dry Dec 18`. Both modes use it. Keep the header on
  one line and widen the gap after the plan name rather than adding a fourth
  row.
- Omit `· dry <date>` when the pool covers the whole cycle — never print a
  dry date that falls after renewal. Give the header a little more room
  (the gap after the plan name shrinks) so the line still matches the rules.
- Rule lines are `-`, exactly as wide as the longest line. Verify line
  lengths before sending — a wide emoji inside the code block (✅, ⚠️) shifts
  every later column, so use `✓` there.
- Footer line sits outside the block, `•`-separated. In the short report it
  is followed by one more line: ``Tip: `usage full` for projection and full
  details``.

Rejected variants, do not reintroduce: fractional eighth-block cells
(`▏▎▍`), folding the footer into the header line, markdown tables, a separate
Runway row, and the airplane/runway graphic (`✈━━━━🛩`, `🛬`) — the dry date in
the header says the same thing in one word.

## Projecting run-out

**Full report only** for the detail. In the short report, compute just enough
to put `· dry <date>` in the header and stop there — no burn rate, no runway,
no full-cycle projection; the tip line points the user here for those.

The API reports only the period *end*, so the cycle start is inferred:
renewal minus one month (e.g. renewal 2026-12-23 00:38Z → cycle opened
2026-11-23). Say that it is inferred — every figure below depends on it.

```
burn       = used / days_elapsed_since_cycle_start
days_left  = remaining / burn
dry_date   = now + days_left
shortfall  = days_to_renewal - days_left     # > 0 means running dry early
```

Then compare `burn * 7` against the weekly cap: on a plan like Go (6/week) a
monthly pool of 10 usually binds first, and saying so is more useful than
quoting the weekly percentage. If burn is under the weekly cap, raising the
windows will not help — only extra credits or a bigger grant will.

Report the projection with a sensitivity range, because a young cycle is a
noisy sample (one heavy day can be 20% of the elapsed period) and because the
dry date is only a straight-line extrapolation:

- quote the 1x rate, then 1.5x and 2x rates as "if the pace picks up"
- a 2x rate roughly halves `days_left`

Sample output for a cycle that runs dry just before renewal:

```text
Command Code · Go plan · run-out                 as of Nov 28
-------------------------------------------------------------
  Burn        0.373 credits/day    2.61 per week
  Pool        7.91 of 10.00 left   21.2 days at this rate
  Runs dry    ~Dec 19 (est.)       3.4 days before renewal
  Full cycle  11.2 credits proj.   vs 10.00 grant (+1.2 over)
-------------------------------------------------------------
```

Lead with the verdict ("on pace to run out ~3 days early"), then the numbers,
then the escape hatches. `Full cycle` = `burn * (elapsed + days_to_renewal)`,
which is the number to quote when suggesting `/extra` or `/upgrade`.

When a window is exceeded or nearly full, mention the escape hatches:
`/extra` buys on-demand credits (never capped), `/upgrade` raises the caps, or
wait for the reset.

If the script fails, don't invent figures. Fall back to the CLI's own view
(`/usage` inside a `commandcode` session) or the Studio page
<https://commandcode.ai/usage>, and report the error text.
