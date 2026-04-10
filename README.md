# spec-kit-verify-issues

A [spec-kit](https://github.com/github/spec-kit) community extension that
cross-references your tracked issues against what was actually implemented on the
branch.

## What it does

After you run `/speckit.implement`, call `speckit.verify-issues.run` to:

1. Fetch open issues from **GitHub Issues** (via `gh` CLI) or **bd/beads** (`.beads/issues.jsonl`)
2. Diff the current branch against a base branch (`main` by default)
3. Score each issue on four evidence checks:
   - File paths from the issue body found in the diff
   - `Closes #N` / `Fixes #N` in commit messages
   - Keyword/identifier matches in the diff
   - Acceptance criteria coverage
4. Assign a status: ✅ Verified, ⚠️ Partial, or ❌ Not found
5. Write `.specify/verify-issues.md` with a per-issue results table

## Quick start

```bash
# Install the extension
specify extension add https://github.com/zukomgwili/spec-kit-verify-issues/archive/refs/tags/v1.0.0.zip

# Run (from inside a spec-kit project, after implement)
/speckit.verify-issues.run
```

## Configuration

Copy `config-template.yml` to `.specify/extensions/verify-issues/verify-issues-config.yml`:

```yaml
verify_issues:
  issue_source: github   # github | bd
  base_branch: main
  issue_filter:
    label: speckit       # optional: filter by label, milestone, or numbers
```

## Requirements

| Dependency | Required | Notes |
|---|---|---|
| spec-kit | `>=0.1.0` | |
| `git` | yes | For diff commands |
| `gh` CLI | only for `github` source | Run `gh auth login` first |
| bd/beads | only for `bd` source | `.beads/issues.jsonl` must exist |

## Report format

```
# Issue Verification Report

Branch: feature/my-feature → main
Date: 2026-04-10
Issues checked: 12

| # | Title | Status | Evidence |
|---|---|---|---|
| #1 | Rails setup | ✅ Verified | Gemfile, commit abc1234 closes #1 |
| #5 | Seed data | ⚠️ Partial | db/seeds.rb changed; tests not found |
| #9 | PDF export | ❌ Not found | No pdf-related files in diff |
```

## Scoring

| Points | Status |
|---|---|
| 4+ | ✅ Verified |
| 2–3 | ⚠️ Partial |
| 0–1 | ❌ Not found |

Points are awarded for: file reference matches (up to 2), issue number in commits (2), keyword matches (1), acceptance criteria coverage (2).

## Why this extension?

Existing spec-kit verify extensions check spec *artifacts* → code. This extension
checks *issue tracker* → code — the gap that appears when you use
`/speckit.taskstoissues` to create GitHub Issues (or bd issues) from tasks and then
want to confirm the actual implementation matched them.

## License

MIT © zukomgwili
