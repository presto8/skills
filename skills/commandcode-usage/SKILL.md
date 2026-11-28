---
name: Command Code Usage
description: Check Command Code (commandcode.ai) plan, monthly credits, and the rolling 5-hour/weekly usage windows via the account API. Use when asked "check my commandcode usage", "how many credits do I have left", "am I near my limit", "when does my limit reset", or when a Command Code request is refused for a usage window.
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

Lead with whether they are limited and how long until it clears, then the
numbers. Example:

> Go plan — 8.27 of 10 credits left this cycle (renews Dec 23). 5-hour window
> 4% used, resets in 9h 42m; weekly 29% used, resets in 2d 8h. Well clear of
> both caps.

### Preferred layout (current best)

Render the report as a monospace block — plan/renewal header, dashed rules,
one line per meter — then a separate footer line:

```text
Command Code · Go plan                  renews Dec 23 (24d 9h)
--------------------------------------------------------------
  5-hour    [█░░░░░░░░░]    1.5%   0.05 /  3.00   reset 4h 51m
  Weekly    [███░░░░░░░]   34.8%   2.09 /  6.00   reset  1d 9h
  Monthly   [██░░░░░░░░]   20.9%   2.09 / 10.00   reset Dec 23
--------------------------------------------------------------
  Runway    [█████████░]   86.9%   21.2 / 24.4 d   dry Dec 19
--------------------------------------------------------------
```

✅ Clear of both caps · extra credits: none

Rules that make it hold together:

- 10-cell bar, `█` filled / `░` empty, rounded to the nearest cell. Any
  non-zero value gets at least one `█`, so 1.5% never renders as an empty bar
  — but that also means anything under 5% looks like 5-10%; say so when
  precision matters.
- `LIMIT` shows `used / cap` with both numbers right-aligned so the slashes
  stack; reset values are right-aligned in the last column so `4h 51m`,
  `1d 9h` and `Dec 23` line up on the right edge.
- Rows ordered fastest-resetting window first, monthly pool last.
- The **Runway** row sits in its own sub-frame below the meters (extra rule
  above and below), because it is a forecast rather than a measurement — it
  must not look like a fourth meter with a 24.4-day cap. Its cells measure
  *days*, not credits: the 10 cells span the whole cycle to renewal, filled
  cells are the days the remaining pool covers. `21.2 / 24.4 d` mirrors the
  `used / cap` shape of the rows above.
- When the runway covers the whole cycle, the row reads
  `[██████████] 100.0%   covers cycle` and omits the date — never show a "dry"
  date that falls after renewal.
- Rule lines are `-`, exactly as wide as the longest line. Verify line
  lengths before sending — a wide emoji inside the code block (✅, ⚠️) shifts
  every later column, so use `✓` there.
- Footer line sits outside the block, `•`-separated.

Rejected variants, do not reintroduce: fractional eighth-block cells
(`▏▎▍`), folding the footer into the header line, and markdown tables.

## Projecting run-out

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
