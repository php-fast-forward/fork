# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-28

### Added

- Configure Renovate to propose stable GitHub skill source updates from `skills.json` using caret constraints without a `v` prefix, preserving local sources and Dependabot ownership of other dependencies. ([#26](https://github.com/php-fast-forward/fork/pull/26))

## [1.1.4] - 2026-12-28

### Changed

- Use the Changelog contributor skill from 0.7.1 or a later 0.7.x release and document PHP 8.3 as the CLI minimum. ([#24](https://github.com/php-fast-forward/fork/pull/24))

## [1.1.3] - 2026-12-24

### Changed

- Group Dependabot dependency updates by ecosystem and dependency type. ([#15](https://github.com/php-fast-forward/fork/pull/15))
- Pin the reusable DevTools Wiki workflow to the stable v1.26.0 release so unrelated upstream commits no longer trigger SHA-only dependency updates. ([#17](https://github.com/php-fast-forward/fork/pull/17))

### Fixed

- Normalize thrown exception codes to a nonzero worker exit status in the range 1–255. ([#22](https://github.com/php-fast-forward/fork/pull/22), [#20](https://github.com/php-fast-forward/fork/issues/20))
- Collect only this manager's worker PIDs without consuming unrelated child statuses. ([#21](https://github.com/php-fast-forward/fork/pull/21), [#19](https://github.com/php-fast-forward/fork/issues/19))

## [1.1.2] - 2026-11-11

### Changed

- GitHub Actions(deps): Bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from 2d98b607bf832a82035ddcae3d689aef72842111 to 84e154046e07cafa6ac09a9e12434b1ff5dcb5e0

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#13](https://github.com/php-fast-forward/fork/pull/13), @dependabot[bot])

## [1.1.1] - 2026-10-25

### Changed

- Synchronize the bundled local skill automatically and trust Fast Forward Composer
  skill donors through `fast-forward/*`.
  Resolve Changelog contributor skills from stable `0.4.x` releases without a
  redundant skill allowlist.
  Load the project autoloader for PHPDoc checks when DevTools is installed as a
  dependency.

  ([#11](https://github.com/php-fast-forward/fork/pull/11))

- GitHub Actions(deps): Bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from c637e7f9d8ae6059b8655996e56f6d17f874792c to 2d98b607bf832a82035ddcae3d689aef72842111

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#10](https://github.com/php-fast-forward/fork/pull/10), @dependabot[bot])

## [1.1.0] - 2026-10-21

### Added

- Bundle the fast-forward-fork consumer skill with executable examples, optional installation guidance and Composer discovery metadata. ([#8](https://github.com/php-fast-forward/fork/pull/8))

### Changed

- Automate changelog checks, PR feedback and reviewed releases with Fast Forward Changelog, including the project agent skill. ([#7](https://github.com/php-fast-forward/fork/pull/7))
- Restore the Changelog contributor skill through the development-only Composer skill manager and its reviewed GitHub source instead of versioning generated skill copies. ([#7](https://github.com/php-fast-forward/fork/pull/7))

## [1.0.1] - 2026-04-05

**Full Changelog**: https://github.com/php-fast-forward/fork/compare/v1.0.0...v1.0.1

## [1.0.0] - 2026-04-04

**Full Changelog**: https://github.com/php-fast-forward/fork/commits/v1.0.0

[1.2.0]: https://github.com/php-fast-forward/fork/compare/v1.1.4...v1.2.0
[1.1.4]: https://github.com/php-fast-forward/fork/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/php-fast-forward/fork/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/php-fast-forward/fork/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/php-fast-forward/fork/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/php-fast-forward/fork/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/php-fast-forward/fork/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/php-fast-forward/fork/releases/tag/v1.0.0
