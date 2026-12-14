# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Require Ruby 3.4 or newer (previously 3.0).
- Require `activesupport` 8.1.4.1 or newer (previously 5.2.6), the first release with no known security advisories.

## [1.1.1] - 2025-04-23

### Changed

- Require Ruby 3.0 or newer (previously 2.6). ([#4](https://github.com/limited-effort/snfoil-searcher/pull/4))

## [1.1.0] - 2022-10-05

### Changed

- The gemspec no longer lists development dependencies; they moved to the Gemfile. No library code changes. ([#3](https://github.com/limited-effort/snfoil-searcher/pull/3))

## [1.0.1] - 2022-08-08

### Changed

- Require Ruby 2.6 or newer (previously 2.7).

## [1.0.0] - 2022-05-11

### Changed

- Require Ruby 2.7 or newer (previously 2.5). ([#2](https://github.com/limited-effort/snfoil-searcher/pull/2))
- The packaged gem no longer includes `bin/`, `Rakefile` or dotfiles.

## [0.0.4] - 2021-10-28

### Added

- Subclasses of a searcher inherit the parent's `model`, `setup`, `filter` and `booleans` configuration. Previously a subclass started with none of it.
- `SnFoil::Searcher::Boolean`, which casts values for fields listed in `booleans`. `false`, `0`, `'0'`, `'f'`, `'F'`, `'false'`, `'FALSE'`, `'off'`, `'OFF'` (and their Symbol forms), `''` and `nil` cast to `false`; anything else casts to `true`. Casting results are unchanged from 0.0.2. ([#1](https://github.com/limited-effort/snfoil-searcher/pull/1))

### Changed

- **Breaking:** The class-level readers `i_model`, `i_setup`, `i_filters` and `i_booleans` are renamed to `snfoil_model`, `snfoil_setup`, `snfoil_filters` and `snfoil_booleans`. The unused `i_search_step` reader is removed.

## [0.0.2] - 2021-10-14

### Changed

- Shorter gem description. No library code changes.

## [0.0.1] - 2021-10-12

Initial release.

### Added

- `SnFoil::Searcher`, a concern with `model`, `setup`, `filter` and `booleans` class methods. `filter` takes a method name or a block, plus optional `if:` and `unless:` procs that receive the params.
- `SnFoil::Searcher.new(scope:)`, which falls back to `model.all` when no scope is given, and `#search(params)`, which casts `booleans` fields, then applies `setup` and each `filter` in order.
- Require Ruby 2.5 or newer and `activesupport` 5.2.6 or newer.
