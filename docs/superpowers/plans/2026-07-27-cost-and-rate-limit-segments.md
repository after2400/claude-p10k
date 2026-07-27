# Cost and Rate-Limit Segments Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add three new statusline segments — `--session-cost`, `--five-hour`, `--seven-day` — reading `cost.total_cost_usd` and `rate_limits.{five_hour,seven_day}.used_percentage` from the Claude Code statusline JSON payload.

**Architecture:** All logic lives in the single existing `main()` function in `statusline.py`, following the file's existing flat-function style (no test framework or module split exists in this repo — it's a single-file CLI script). A new `color_for_pct` module-level helper replaces the context bar's inline color thresholds and is reused by the two rate-limit segments.

**Tech Stack:** Python 3.7+, stdlib only (argparse, json). No pytest in this repo — verification is done by piping constructed JSON fixtures through the script on the command line and reading the printed output.

## Global Constraints

- Segments must be omitted (not shown as `0%`/`$0.00`) when their source field is `None` — copied verbatim from spec.
- `--session-cost` renders as `f"${total_cost:.2f}"`, plain text, no color — copied verbatim from spec.
- `--five-hour` / `--seven-day` render as `f"5h {round(pct)}%"` / `f"7d {round(pct)}%"`, colored via `color_for_pct` — copied verbatim from spec.
- New segments join the existing `ctx_pieces` group (`" │ "`-joined), positioned after tokens, in order: bar, pct, tokens, cost, 5h, 7d — copied verbatim from spec.
- New flags are NOT folded into `--context-full` — copied verbatim from spec.
- `ruff check statusline.py` and `ruff format --check statusline.py` must pass (CI-enforced, see CONTRIBUTING.md).
- Commit messages follow Conventional Commits with scope `statusline` (CONTRIBUTING.md).
- README Segments table must be updated for any new/changed flag (CONTRIBUTING.md).

---

### Task 1: Extract `color_for_pct` helper and refactor the context bar to use it

**Files:**

- Modify: `statusline.py:97-107` (context bar color block), add new module-level function above `main()`.

**Interfaces:**

- Produces: `color_for_pct(pct: float) -> str` — a module-level function (defined before `def main():`), returning one of the three ANSI color escape strings based on the same thresholds currently inlined for the context bar (`< 70` green, `< 85` yellow, else red). `main()` calls it as `ctx_color = color_for_pct(usage_pct)`. Later tasks (2 unused, 3) call `color_for_pct(five_hour_pct)` / `color_for_pct(seven_day_pct)`.

This is a pure refactor — no behavior change. Verify by diffing output before/after with a fixed input.

- [ ] **Step 1: Capture current output as a baseline**

Run:

```bash
echo '{"model":{"display_name":"Sonnet 4.6"},"context_window":{"used_percentage":42,"total_input_tokens":84000},"workspace":{"current_dir":"/tmp"}}' | python3 statusline.py --context-full > /tmp/baseline.txt
cat -A /tmp/baseline.txt
```

Expected: a line containing a green (`\033[38;5;82m`) bar, `42%`, `84.0K tokens`. Keep `/tmp/baseline.txt` for comparison in Step 4.

- [ ] **Step 2: Add the `color_for_pct` helper**

Add above `def main():` (statusline.py, before line 13):

```python
def color_for_pct(pct: float) -> str:
    if pct < 70:
        return "\033[38;5;82m"
    elif pct < 85:
        return "\033[38;5;226m"
    else:
        return "\033[38;5;196m"
```

- [ ] **Step 3: Replace the inline block with a call to the helper**

Replace (statusline.py:102-107):

```python
    if usage_pct < 70:
        ctx_color = "\033[38;5;82m"
    elif usage_pct < 85:
        ctx_color = "\033[38;5;226m"
    else:
        ctx_color = "\033[38;5;196m"
```

with:

```python
    ctx_color = color_for_pct(usage_pct)
```

- [ ] **Step 4: Re-run the same command and diff against baseline**

Run:

```bash
echo '{"model":{"display_name":"Sonnet 4.6"},"context_window":{"used_percentage":42,"total_input_tokens":84000},"workspace":{"current_dir":"/tmp"}}' | python3 statusline.py --context-full > /tmp/after.txt
diff /tmp/baseline.txt /tmp/after.txt
```

Expected: no output (files identical).

- [ ] **Step 5: Lint and format check**

Run: `ruff check statusline.py && ruff format --check statusline.py`
Expected: no errors. If `ruff format --check` fails, run `ruff format statusline.py` and re-check.

- [ ] **Step 6: Commit**

```bash
git add statusline.py
git commit -m "refactor(statusline): extract color_for_pct helper from context bar"
```

---

### Task 2: Add `--session-cost` segment

**Files:**

- Modify: `statusline.py` (argparse args, data extraction, `ctx_pieces` block)
- Modify: `README.md` (Segments table)

**Interfaces:**

- Consumes: nothing new from Task 1 besides the existing `want()` closure and `ctx_pieces` list.
- Produces: `args.session_cost` (bool), `total_cost` (float or `None`) — not consumed by later tasks, but Task 3 follows the identical pattern for its own fields.

- [ ] **Step 1: Add the argparse flag**

In statusline.py, after the `--tokens` line (currently line 23):

```python
    parser.add_argument("--tokens", action="store_true")
    parser.add_argument("--session-cost", action="store_true")
```

- [ ] **Step 2: Extract `total_cost` from the payload**

After the `total_tokens` line (currently line 46):

```python
    total_tokens = ctx.get("total_input_tokens") or data.get("totalTokens") or 0
    cost = data.get("cost") or {}
    total_cost = cost.get("total_cost_usd")
```

- [ ] **Step 3: Append the segment to `ctx_pieces`**

After the `--tokens` block (currently statusline.py:127-128):

```python
    if want(args.tokens):
        ctx_pieces.append(f"{token_display} tokens")
    if want(args.session_cost) and total_cost is not None:
        ctx_pieces.append(f"${total_cost:.2f}")
```

- [ ] **Step 4: Manually verify — cost present**

Run:

```bash
echo '{"model":{"display_name":"Sonnet 4.6"},"context_window":{"used_percentage":10,"total_input_tokens":500},"cost":{"total_cost_usd":0.4231},"workspace":{"current_dir":"/tmp"}}' | python3 statusline.py --session-cost
```

Expected output contains `$0.42` (rounded to 2 decimals) and nothing else from the context group (since only `--session-cost` was passed, `want()` returns `False` for bar/pct/tokens).

- [ ] **Step 5: Manually verify — cost absent (segment hidden)**

Run:

```bash
echo '{"model":{"display_name":"Sonnet 4.6"},"context_window":{"used_percentage":10,"total_input_tokens":500},"workspace":{"current_dir":"/tmp"}}' | python3 statusline.py --session-cost
```

Expected: no `$` anywhere in the output — with no other flags set and `--session-cost` explicitly passed, `show_all` is `False`, so output is empty (just the left `path`-less, `model`-less parts — actually with only `--session-cost` set and no left flags, expect the line to be empty or just blank print). Confirm no `$0.00` or `$None` appears.

- [ ] **Step 6: Manually verify — default (no flags) shows it when present**

Run:

```bash
echo '{"model":{"display_name":"Sonnet 4.6"},"context_window":{"used_percentage":10,"total_input_tokens":500},"cost":{"total_cost_usd":1.5},"workspace":{"current_dir":"/tmp"}}' | python3 statusline.py
```

Expected: full default output now includes `$1.50` in the context group alongside the bar/pct/tokens.

- [ ] **Step 7: Update README**

In README.md's Segments table, after the `--tokens` row, add:

```markdown
| `--session-cost` | Session cost in USD (e.g. `$0.42`) |
```

- [ ] **Step 8: Lint and format check**

Run: `ruff check statusline.py && ruff format --check statusline.py && npx prettier --check README.md`
Expected: no errors.

- [ ] **Step 9: Commit**

```bash
git add statusline.py README.md
git commit -m "feat(statusline): add --session-cost segment"
```

---

### Task 3: Add `--five-hour` and `--seven-day` rate-limit segments

**Files:**

- Modify: `statusline.py` (argparse args, data extraction, `ctx_pieces` block)
- Modify: `README.md` (Segments table)

**Interfaces:**

- Consumes: `color_for_pct(pct: float) -> str` from Task 1.
- Produces: `args.five_hour`, `args.seven_day` (bool), `five_hour_pct`, `seven_day_pct` (float or `None`) — not consumed elsewhere.

- [ ] **Step 1: Add the argparse flags**

In statusline.py, after the `--session-cost` line added in Task 2:

```python
    parser.add_argument("--session-cost", action="store_true")
    parser.add_argument("--five-hour", action="store_true")
    parser.add_argument("--seven-day", action="store_true")
```

- [ ] **Step 2: Extract rate-limit percentages from the payload**

After the `total_cost` line added in Task 2:

```python
    total_cost = cost.get("total_cost_usd")
    rate_limits = data.get("rate_limits") or {}
    five_hour_pct = (rate_limits.get("five_hour") or {}).get("used_percentage")
    seven_day_pct = (rate_limits.get("seven_day") or {}).get("used_percentage")
```

- [ ] **Step 3: Append the segments to `ctx_pieces`**

After the `--session-cost` block added in Task 2:

```python
    if want(args.session_cost) and total_cost is not None:
        ctx_pieces.append(f"${total_cost:.2f}")
    if want(args.five_hour) and five_hour_pct is not None:
        ctx_pieces.append(f"{color_for_pct(five_hour_pct)}5h {round(five_hour_pct)}%{RESET}")
    if want(args.seven_day) and seven_day_pct is not None:
        ctx_pieces.append(f"{color_for_pct(seven_day_pct)}7d {round(seven_day_pct)}%{RESET}")
```

- [ ] **Step 4: Manually verify — both rate limits present**

Run:

```bash
echo '{"model":{"display_name":"Sonnet 4.6"},"context_window":{"used_percentage":10,"total_input_tokens":500},"rate_limits":{"five_hour":{"used_percentage":42},"seven_day":{"used_percentage":91}},"workspace":{"current_dir":"/tmp"}}' | python3 statusline.py --five-hour --seven-day
```

Expected output contains `5h 42%` in green (`\033[38;5;82m`) and `7d 91%` in red (`\033[38;5;196m`), joined by `│`.

- [ ] **Step 5: Manually verify — one window absent (segment hidden independently)**

Run:

```bash
echo '{"model":{"display_name":"Sonnet 4.6"},"context_window":{"used_percentage":10,"total_input_tokens":500},"rate_limits":{"five_hour":{"used_percentage":42}},"workspace":{"current_dir":"/tmp"}}' | python3 statusline.py --five-hour --seven-day
```

Expected: output contains `5h 42%` but no `7d` text at all (no stray `│` separator either — confirm `ctx_pieces` join doesn't leave an empty entry).

- [ ] **Step 6: Manually verify — both absent (whole rate_limits key missing)**

Run:

```bash
echo '{"model":{"display_name":"Sonnet 4.6"},"context_window":{"used_percentage":10,"total_input_tokens":500},"workspace":{"current_dir":"/tmp"}}' | python3 statusline.py --five-hour --seven-day
```

Expected: no `5h` or `7d` text anywhere; no crash (confirms `rate_limits.get("five_hour") or {}` guards against the missing top-level key).

- [ ] **Step 7: Update README**

In README.md's Segments table, after the `--session-cost` row added in Task 2, add:

```markdown
| `--five-hour` | 5-hour rate-limit usage % (Claude.ai Pro/Max only) |
| `--seven-day` | 7-day rate-limit usage % (Claude.ai Pro/Max only) |
```

- [ ] **Step 8: Lint and format check**

Run: `ruff check statusline.py && ruff format --check statusline.py && npx prettier --check README.md`
Expected: no errors.

- [ ] **Step 9: Commit**

```bash
git add statusline.py README.md
git commit -m "feat(statusline): add --five-hour and --seven-day rate-limit segments"
```

---

### Task 4: Push branch and open PR

**Files:** none (git/GitHub operations only)

- [ ] **Step 1: Push the branch**

```bash
git push -u origin feat/cost-and-rate-limit-segments
```

- [ ] **Step 2: Open the PR**

Title: `feat(statusline): add session cost and rate-limit segments`

Body should summarize the three new flags and reference the design spec at `docs/superpowers/specs/2026-07-27-cost-and-rate-limit-segments-design.md`, plus a manual test-plan checklist mirroring the verification steps from Tasks 2 and 3 (cost present/absent, both rate limits present, one absent, both absent).
