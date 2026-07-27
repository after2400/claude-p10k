# Cost and rate-limit segments

## Purpose

Add three new opt-out (shown-by-default) statusline segments: session cost in USD,
and 5-hour / 7-day rate-limit usage percentages, sourced from fields Claude Code
already provides on stdin but that `statusline.py` doesn't yet read.

## Background

This ships as a separate concern from the `total_input_tokens` field-name bugfix
(see issue for that bug), per CONTRIBUTING.md's "one concern per PR" rule.

Relevant fields in the Claude Code statusline JSON payload (per
https://code.claude.com/docs/en/statusline.md):

- `cost.total_cost_usd` — session cost in USD, resets on `/clear`.
- `rate_limits.five_hour.used_percentage` — 0-100, Claude.ai Pro/Max only.
- `rate_limits.seven_day.used_percentage` — 0-100, Claude.ai Pro/Max only.

Both `rate_limits` windows may be independently absent (not a Pro/Max subscriber,
or first turn of a session before the first API response).

## Design

### Flags

Three new independent argparse flags, following the existing pattern
(`--model`, `--session-time`, etc.):

- `--session-cost`
- `--five-hour`
- `--seven-day`

They are not folded into the `--context-full` shorthand (which stays bar+pct+tokens
only). No changes are needed to the `show_all` / `want()` logic — it already
generalizes over `vars(args)`, so the new flags automatically appear in the
default "no flags" output and are automatically excluded once any other flag is
passed explicitly.

### Data extraction

```python
cost = data.get("cost") or {}
total_cost = cost.get("total_cost_usd")
rate_limits = data.get("rate_limits") or {}
five_hour_pct = (rate_limits.get("five_hour") or {}).get("used_percentage")
seven_day_pct = (rate_limits.get("seven_day") or {}).get("used_percentage")
```

No `or 0` fallback — a missing value stays `None` so the segment can be hidden
rather than showing a misleading `0%`.

### Display

All three join the existing `ctx_pieces` group (joined by `" │ "`), appended
right after the token count:

- `--session-cost` → `f"${total_cost:.2f}"`, plain text (no color, matching the
  token count's styling), only appended if `total_cost is not None`.
- `--five-hour` → `f"5h {round(five_hour_pct)}%"`, colored via `color_for_pct`,
  only appended if `five_hour_pct is not None`.
- `--seven-day` → `f"7d {round(seven_day_pct)}%"`, same rules as above.

Right-section order becomes: model | context bar/pct/tokens/cost/5h/7d | session-time | date | time.

### Refactor: shared color helper

The context bar currently computes its green/yellow/red color inline:

```python
if usage_pct < 70:
    ctx_color = "\033[38;5;82m"
elif usage_pct < 85:
    ctx_color = "\033[38;5;226m"
else:
    ctx_color = "\033[38;5;196m"
```

Extract this into a helper reused by the context bar and both rate-limit segments:

```python
def color_for_pct(pct: float) -> str:
    if pct < 70:
        return "\033[38;5;82m"
    elif pct < 85:
        return "\033[38;5;226m"
    else:
        return "\033[38;5;196m"
```

### README

Add three rows to the Segments table in README.md:

| Flag              | Description                              |
| ----------------- | ----------------------------------------- |
| `--session-cost`  | Session cost in USD (e.g. `$0.42`)        |
| `--five-hour`     | 5-hour rate-limit usage % (Pro/Max only)  |
| `--seven-day`     | 7-day rate-limit usage % (Pro/Max only)   |

## Out of scope

- No new CLI flag for "hide these by default" — they follow existing show-all/opt-in behavior automatically.
- No handling of currencies other than USD.
- Not bundled into `--context-full`.
