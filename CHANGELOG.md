# Changelog

## [1.0.0] — 2026-04-10

### Added

- Initial release
- `speckit.verify-issues.run` command: cross-reference GitHub Issues or bd/beads
  issues against branch git diff
- Four-check scoring system: file reference match, issue number in commits,
  keyword match, acceptance criteria coverage
- Markdown report written to `.specify/verify-issues.md`
- `config-template.yml` with `issue_source`, `base_branch`, `issue_filter` options
- `after_implement` hook registration (optional)
