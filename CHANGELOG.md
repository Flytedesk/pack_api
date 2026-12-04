# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2026-12-04

### Fixed

- Error hashes keep nested attribute errors without an index (`parent.child`), as reported for `has_one`
  nested attributes and for `has_many` without `index_errors`. They were dropped before.

## [1.0.1] - 2025-11-11

### Fixed

- Improved README to clarify motivations, features, and usage examples
- Using Zeitwerk to autoload Gem modules

## [1.0.0] - 2025-11-11

### Added

- Initial release of PackAPI gem