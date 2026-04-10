---
description: >
  Cross-reference tracked issues (GitHub Issues or bd/beads) against the current
  branch implementation and produce a Markdown verification report at
  .specify/verify-issues.md.
config:
  sh: ../../config-template.yml
  yml: ../../config-template.yml
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Goal

Verify that every tracked issue is addressed by the current branch's implementation.
This command MUST run only after `/speckit.implement` (or equivalent work) has
completed. It is **strictly read-only** — it writes only `.specify/verify-issues.md`.

---

## Step 1 — Resolve configuration

Read `.specify/extensions/verify-issues/verify-issues-config.yml` if it exists.
Fall back to `.specify/config.yml` under the `verify_issues:` key.
Use defaults if neither is present:

- **`issue_source`** — `github` (default) or `bd`
- **`base_branch`** — branch to diff against, default `main`
- **`issue_filter`** — optional: `label`, `milestone`, or `numbers`

If the user passed arguments (Step 0), let them override config values
(e.g., `issue_source=bd base_branch=develop`).

---

## Step 2 — Collect issues

### GitHub Issues path (`issue_source: github`)

Determine `<owner>/<repo>` from:

```bash
git remote get-url origin
```

Then fetch issues:

```bash
gh issue list --repo <owner>/<repo> --state open \
  --json number,title,body,labels --limit 200
```

Apply `issue_filter` if set:
- `label` → add `--label <label>`
- `milestone` → add `--milestone "<milestone>"`
- `numbers` → fetch each individually with `gh issue view <N> --json number,title,body,labels`

If `gh` is not installed or not authenticated, abort with:
> ❌ `gh` CLI is not authenticated. Run `gh auth login` and retry.

For each issue, extract:

1. **Number** — `#N`
2. **Title**
3. **Body** — parse these when present:
   - Intent sections: `## Summary`, `## Problem`, `## Goal`, `## Description`
   - File paths (regex: `(?:[\w.-]+/)+[\w.-]+\.\w+`)
   - Acceptance criteria: `## Acceptance Criteria`, `## Checklist`, markdown checkboxes (`- [ ]`)
   - Identifiers in backticks — class names, method names, symbols
   - CamelCase identifiers, route helpers, model names
4. **Labels**

### bd/beads path (`issue_source: bd`)

Read `.beads/issues.jsonl` (one JSON object per line). If the file is missing, abort:
> ❌ `.beads/issues.jsonl` not found. Run `bd sync` or check your bd installation.

Each record has: `id`, `title`, `description`, `status`, `type`, `priority`, `labels`, `deps`.
Extract the same signal fields from `description` as above.
Only include issues with `status` ≠ `closed` (unless all are closed, in which case
include them all and note this in the report).

---

## Step 3 — Collect the git diff

```bash
git diff --name-only <base_branch>...HEAD
git log --oneline <base_branch>...HEAD
git diff <base_branch>...HEAD
```

If the diff exceeds 10,000 lines, truncate and note:
> ⚠️ Diff truncated at 10,000 lines. Large diffs may reduce verification accuracy.

Build an internal index:
- **changed_files** — set of file paths modified on this branch
- **diff_text** — full diff text (or truncated) for content searching
- **commit_messages** — each commit's subject line and body

---

## Step 4 — Verify each issue

For each issue, run all four checks and sum the points.

### 4a. File reference match (1 point each, up to 2 points)

Extract file paths from the issue body. Check each against `changed_files`.
Award 1 point per matched file, capped at 2 points total.

### 4b. Issue reference in commits (2 points)

Search `commit_messages` for `#<N>`, `closes #<N>`, `fixes #<N>`, `resolves #<N>`,
`refs #<N>` (case-insensitive). Award 2 points if any match is found.

### 4c. Keyword match in diff (1 point)

Extract identifiers from the issue body: words in backticks, CamelCase words,
domain terms from the title. Search `diff_text` for at least 3 of them.
Award 1 point if found.

### 4d. Acceptance criteria coverage (2 points)

If the issue body has explicit acceptance criteria (checklist or `## Acceptance Criteria`),
check whether the majority (>50%) of the described conditions have plausible evidence
in `diff_text` — test descriptions in spec files, controller actions, model validations, etc.
Award 2 points if majority are evidenced.

### Scoring → Status

| Total points | Status |
|---|---|
| 4+ | ✅ **Verified** — strong evidence of implementation |
| 2–3 | ⚠️ **Partial** — some evidence; review manually |
| 0–1 | ❌ **Not found** — no clear evidence in diff |

Store the key evidence text per issue (matched file paths, matched terms,
commit refs). Truncate evidence to 200 characters per issue.

---

## Step 5 — Write the verification report

Create or overwrite `.specify/verify-issues.md`:

```markdown
# Issue Verification Report

**Branch:** `<current-branch>` vs `<base_branch>`
**Date:** <ISO 8601 date>
**Issue source:** GitHub Issues | bd
**Issues checked:** <N>

---

## Summary

| Status | Count |
|---|---|
| ✅ Verified | X |
| ⚠️ Partial | X |
| ❌ Not found | X |

---

## Per-Issue Results

| # | Title | Status | Evidence |
|---|---|---|---|
| #1 | Title of issue | ✅ Verified | `app/models/foo.rb`, commit `abc1234` closes #1 |
| #2 | Title of issue | ⚠️ Partial | `app/controllers/bar_controller.rb` changed; acceptance criteria tests not found |
| #3 | Title of issue | ❌ Not found | No files from issue body appear in diff |

---

## Unaddressed Issues

- **#3 — Title** — Expected `db/seeds.rb`; no seed file in diff.

---

## Notes

- Verification is heuristic. False negatives occur when work happened outside
  expected files or in squash commits without issue references.
- To improve scores: add `Closes #N` to commit messages or PR description.
- Rerun `speckit.verify-issues.run` after pushing additional commits.
```

---

## Step 6 — Print a terminal summary

```
speckit.verify-issues complete
──────────────────────────────
Branch: feature/my-feature → main
Issues checked: 12
✅ Verified:    8
⚠️  Partial:    3
❌ Not found:   1

Report: .specify/verify-issues.md
```

List any ❌ Not found issues by number and title for immediate visibility.

---

## Operating Constraints

- **NEVER modify source files** — only `.specify/verify-issues.md` may be written.
- **NEVER close or update issues** in any tracker.
- **NEVER hallucinate evidence** — if no evidence is found, report 0 points and ❌.
- **Report zero issues gracefully** — emit a clean success report with summary statistics.
- **Rerunning should be idempotent** — output may differ only if the diff or issues change.
