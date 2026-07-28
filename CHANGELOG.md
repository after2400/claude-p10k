# CHANGELOG


## v1.1.0 (2026-07-28)

### ✨ Features

- **statusline**: Add session cost and rate-limit segments
  ([#5](https://github.com/after2400/claude-p10k/pull/5),
  [`1c87e39`](https://github.com/after2400/claude-p10k/commit/1c87e39f3f22000c37863601da861ec2a88d929d))

## Summary
- Add `--session-cost` segment showing `cost.total_cost_usd` as `$X.XX`.
- Add `--five-hour` / `--seven-day` segments showing `rate_limits.five_hour.used_percentage` / `rate_limits.seven_day.used_percentage`, colored with the same green/yellow/red thresholds as the context bar (extracted into a new `color_for_pct` helper).
- All three segments are hidden (not shown as `0%`/`$0.00`) when their source field is absent, since `rate_limits` is only populated for Claude.ai Pro/Max subscribers and only after the first API response.
- Design spec: `docs/superpowers/specs/2026-07-27-cost-and-rate-limit-segments-design.md`

## Test plan
- [x] `--session-cost` with `cost.total_cost_usd` present renders `$0.42`
- [x] `--session-cost` with `cost` absent renders nothing (no `$0.00`)
- [x] Default (no flags) output includes `$X.XX` alongside bar/pct/tokens when cost is present
- [x] `--five-hour --seven-day` with both present renders colored `5h NN%` / `7d NN%`
- [x] `--five-hour --seven-day` with one window absent renders only the present one, no stray separator
- [x] `--five-hour --seven-day` with `rate_limits` key fully absent renders nothing, no crash
- [x] Context bar color output unchanged after `color_for_pct` refactor (diffed against baseline)
- [x] `ruff check`, `ruff format --check`, `npx prettier --check` all pass

### 🐞 Bug Fixes

- **statusline**: Read total_input_tokens instead of input_tokens
  ([#4](https://github.com/after2400/claude-p10k/pull/4),
  [`9cdced7`](https://github.com/after2400/claude-p10k/commit/9cdced76beb0f5dcf833ab5036202b5a1ab725dc))

## Summary
- `context_window` in the Claude Code statusline payload has no `input_tokens` field, so `total_tokens` always fell back to 0 and the token count never incremented.
- Read `context_window.total_input_tokens` instead, which is the actual documented field.

Fixes #3

## Test plan
- [ ] Manually pipe a sample statusline JSON payload with `context_window.total_input_tokens` set to a nonzero value through `statusline.py --tokens` and confirm it displays correctly.

### 🔁 Continuous Integration

- Fix release workflow auth and style the changelog
  ([#6](https://github.com/after2400/claude-p10k/pull/6),
  [`8c66365`](https://github.com/after2400/claude-p10k/commit/8c66365ad39cbebd5dc321e996a37b3de89fdc11))

## Summary

The release workflow (`.github/workflows/release.yml`) was failing with a `GH006: Protected branch update failed` / push-rejected error because it authenticated with the default `secrets.GITHUB_TOKEN`, whose pushes and tag creation don't trigger downstream automation and get blocked by branch protection on `main`. This PR fixes that and improves the generated changelog's presentation:

- **Auth fix**: `actions/checkout` and both `semantic-release` steps now use
  `secrets.RELEASE_PAT` (a personal access token) instead of
  `secrets.GITHUB_TOKEN`, resolving the GH006 push rejection.
- **Version pin**: `python-semantic-release` is now pinned to `==10.6.1` instead of floating on latest, so the release step can't silently break on
  an upstream release.
- **Commit/skip-ci change**: the release commit message template is now `release: {version} [skip ci]`. Combined with the PAT-based auth (a PAT's
  pushes *do* trigger workflows, unlike `GITHUB_TOKEN`'s), `[skip ci]`
  prevents the release commit from kicking off a second, self-triggered
  workflow run.
- **Styled changelog templates**: vendored a small set of Jinja templates
  into `.semrel/` (`CHANGELOG.md.j2`, `.release_notes.md.j2`, and shared
  components) that render the changelog with emoji section headers in a fixed order (e.g. Features, Bug Fixes, Performance, Refactoring, Chores) instead of python-semantic-release's plain default sections. `pyproject.toml` now points `tool.semantic_release.changelog.template_dir` at `.semrel`, sets `mode = "init"`, and `exclude_commit_patterns = ["^style", "^release"]` so that `chore:` commits are now included in the rendered changelog (only `style:` and the tool's own `release:` commits are filtered out), and there's
  no more built-in "Security" section since we don't use it.

## Test plan

Local verification performed before opening this PR:

- [x] `ruff check statusline.py` — passes
- [x] `ruff format --check statusline.py` — passes
- [x] `yq '.' .github/workflows/release.yml` — parses as valid YAML
- [x] `yq '.' pyproject.toml` — parses as valid TOML
- [x] Local changelog render (`semantic-release changelog` dry run) shows
      emoji section headers in the intended order, with `chore:` commits
      visible and no `Security` section present
- [x] `git status --short` clean; nothing outside the intended diff

Post-merge, end-to-end checks to confirm on `main` (require a maintainer merge + push to trigger the workflow):

- [ ] Workflow run authenticates successfully (no GH006 / permission error)
- [ ] Version bumps to `1.1.0`
- [ ] `CHANGELOG.md` is created/updated with the styled, emoji-headed sections
- [ ] Tag `v1.1.0` is created
- [ ] A GitHub Release is created for `v1.1.0`
- [ ] The release commit's `[skip ci]` prevents a second, self-triggered
      workflow run

---------

Co-authored-by: Claude Sonnet 5 <noreply@anthropic.com>

### 🏗 Chores

- Add manual workflow_dispatch trigger to release workflow
  ([#7](https://github.com/after2400/claude-p10k/pull/7),
  [`45d2979`](https://github.com/after2400/claude-p10k/commit/45d29798062bed275956ba79c16b7b2df81e268e))

## Summary

- Adds `workflow_dispatch: {}` to `.github/workflows/release.yml`'s triggers, alongside the existing `push: branches: [main]` trigger.
- No behavior change to the existing push-triggered flow — this only adds a manual "Run workflow" option (Actions tab / `gh workflow run release.yml`), useful for kicking the release job on demand without needing a throwaway commit.
- Commit is typed `chore:` intentionally, so it won't bump the version on its own (`minor_tags`/`patch_tags` are `feat`/`fix`+`perf`+`refactor`; `chore:` is neither, so `semantic-release` treats it as a no-release change) — it will still show up in the next changelog under Chores, which is expected now that `chore:` commits are changelog-visible.

## Context

Only people with write access to this repo can trigger `workflow_dispatch` runs, so this doesn't open manual releases up to anyone else. Manually running it with nothing new to release, or against a non-`main` ref, is a safe no-op — `semantic-release` checks commit history since the last tag and refuses to run against branches that don't match its configured branch pattern.

## Test plan

- [x] `yq '.' .github/workflows/release.yml` — parses as valid YAML
- [x] `git diff` — confirms exactly one line added (`workflow_dispatch: {}`), nothing else touched
- [x] `npx prettier --check .github/workflows/release.yml` — passes
- [ ] After merge: confirm the "Run workflow" button appears on the Release workflow in the Actions tab, and a manual run behaves as expected

- Add semantic-release and pyproject.toml ([#2](https://github.com/after2400/claude-p10k/pull/2),
  [`9cc02a0`](https://github.com/after2400/claude-p10k/commit/9cc02a04f1d37c7c31e7a3625060b9c8e4f6fd7c))

## Summary

- Add `pyproject.toml` with `python-semantic-release` config and pinned ruff rules (`py37`, line-length 100, E/F/W/I)
- Add `__version__ = "1.0.0"` to `statusline.py` as the version baseline
- Add `release.yml` workflow — triggers on merge to main, publishes GitHub releases automatically
- `refactor:` and `perf:` bump patch; `feat:` bumps minor; breaking changes bump major; `chore:`/`style:` excluded from changelog
- Bump minimum Python requirement to 3.7+ (ruff dropped py36 support)

## Pre-merge steps

- [x] Tag `v1.0.0` on current main before merging (`git tag v1.0.0 && git push origin v1.0.0`)

## Post-merge

PSR will fire on merge, see `v1.0.0` as the baseline, find only a `chore:` commit since the tag, and do nothing. All future releases will be automatic.

## Test plan

- [x] Confirm CI passes (ruff, prettier, commitlint)
- [x] Confirm release workflow fires but creates no new release on merge (chore: commit + v1.0.0 baseline)
- [x] On next `feat:` or `fix:` merged to main, confirm GitHub release is created automatically

Co-authored-by: Claude Sonnet 4.6 <noreply@anthropic.com>

- Gitignore local planning docs under docs/superpowers
  ([`450f5e6`](https://github.com/after2400/claude-p10k/commit/450f5e66e298f1eac182c3694a9dd37c32423c8c))


## v1.0.0 (2026-06-08)

- Initial Release
