# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Show the yellow `h1` underline in Safari (#9).

### Changed

- Remove the `date-released` field from `CITATION.cff` until `v1.0.0` ships.
- Remove the Brewfile lockfile requirement from `AGENTS.md`.
- Align the license identifier to `AGPL-3.0-or-later` in `package.json` and `AGENTS.md`.
- Prepare the repository for archival: README, `CITATION.cff`, and `AGENTS.md`.
- Remove personal email addresses from `CITATION.cff`.
- Add one contact email for the technical maintainer to `CITATION.cff`.
- Remove analytics references from README and test pages.

## [1.0.0] - Unreleased

First stable release. It archives the theme at the end of the Stadt.Geschichte.Basel project.

### Added

- Quarto HTML extension `sgb-theme` with branding, fonts, and styles (#1).
- Playwright and Node tests for the test site.

### Changed

- Remove the default Plausible injection. Add analytics in your own `_quarto.yml` (#15).
- Fix paths in the Quarto configuration and README.
- Document the output format sync between the workflow and `_quarto.yml` (#11).
