# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The inherited `caniusepython3` changelog is preserved in
`CHANGELOG_legacy_caniusepython3.md`. The published 1.0.11 release has no
matching Git tag in this checkout.

## [8.0.0] - 2026-12-25
### Changed
- Prepare releases through GitHub drafts, an automated version-bump PR, and a validated PyPI publish job.
- `--requirements` now accepts only flat `name==version` exports and rejects ranges, URLs, hashes and nested files instead of skipping them.
- Exit with 3 for missing wheels and 2 for unknown results or unsupported input.

### Fixed
- Check every exact version in a resolved environment or flat requirements lock, including transitive dependencies, for a compatible wheel on the running Python.
- Report missing wheels separately from unknown results instead of treating incomplete metadata as success.
- Stop crashing at startup on Python 3.12 and later with `No module named imp`.
- Stop reporting success for source-only packages such as `docopt`.

### Removed
- Checking by project name or root metadata (`--projects`, `--metadata`, and the setup.py command) and `--exclude`. These could not establish a full dependency set; use `--venv` or `--requirements` with an exact-pinned export.

### Added
- `--venv` audits every distribution installed in the running virtual environment.

## [1.0.11] - 2021-12-06
### Changed
- Last published release before the resolved-set checker repair; detailed release notes are unavailable.

[8.0.0]: https://github.com/matthewdeanmartin/caniuseonlywheels/compare/9c7250fb7f05a8bbff8d6ac1e2987eb92f0b3840...v8.0.0
[1.0.11]: https://pypi.org/project/caniuseonlywheels/1.0.11/
