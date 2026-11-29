# Changelog

All notable changes are documented here. The format is based on [Keep a Changelog][keep_a_changelog] and this project adheres to [Semantic Versioning][semantic_versioning].

## [1.0.1](https://github.com/phalcon/annotations/releases/tag/v1.0.1) (2026-11-28)

### Changed

- The development Docker image installs the extensions with PIE instead of `install-php-extensions`
- The development Docker image and the CI differential job use ext-phalcon 5.24.1
- The development dependencies use `phalcon/talon` v1.0.5

### Added

- A PHP 8.6 development Docker image (`annotations-dev-8.6`)
- The CI runs the code style checks and the tests on PHP 8.6

[keep_a_changelog]: https://keepachangelog.com/en/1.1.0/
[semantic_versioning]: https://semver.org/spec/v2.0.0.html
