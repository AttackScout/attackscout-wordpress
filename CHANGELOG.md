# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Every release has its own section: the CI refuses a version tag without one
(`scripts/check-changelog.sh`).

## [Unreleased]

## [1.0.0] - 2026-12-07

### Added

- First stable release of the AttackScout WordPress plugin: dashboard widget with the security grade of the site (A to F), the number of points to fix and the three main ones, the upcoming deadlines (domain name, certificate, end of support of a software) and the PHP and WordPress versions.
- Settings page (Settings > AttackScout) to store the free API key, a "Run the audit" button, and a "Create a free key" link. The audit only runs when an administrator clicks; nothing is sent at installation, activation or page display, and the plugin has no scheduled task.
- Translations in French, Spanish, German, Italian and Portuguese.
- Tests, PHPStan and PHPCS configuration.

[Unreleased]: https://github.com/AttackScout/attackscout-wordpress/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/AttackScout/attackscout-wordpress/releases/tag/v1.0.0
