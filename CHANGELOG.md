# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.1] - 2026-12-15

### Changed

- Bump `composer/installers` constraint from `^1.8` to `^2.4.0` (path traversal fix, GHSA-cq4x-wmwc-7frq)

## [1.1.0]

### Changed

- The scheduled posts query is now limited to a date window around the current time, defaulting to one day
  into the past and one hour into the future.

### Added

- Filter `achttienvijftien_missed_schedule_fixer_query_args` to change the query used to find scheduled
  posts.

[unreleased]: https://github.com/achttienvijftien/missed-schedule-fixer/compare/1.1.1...main

[1.1.1]: https://github.com/achttienvijftien/missed-schedule-fixer/compare/1.1.0...1.1.1

[1.1.0]: https://github.com/achttienvijftien/missed-schedule-fixer/compare/1.0.0...1.1.0
