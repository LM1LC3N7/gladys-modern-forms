# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Docs: trademark notice for Modern Forms (no logo: the manufacturer sites cannot be read)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-31

### Added

- Modern Forms and WAC smart ceiling fans (generations 1 to 3) through their
  local HTTP API (`POST /mf`), up to 8 fans: fan speed (0 = off, 1 to 6),
  direction, breeze mode (generation 3), light and brightness; Discover lists
  each fan read, named as in the app.
- Offs (fan speed 0, light off, brightness 0) go first, without any option,
  during a pause, before the configuration is read (address known) and before
  the first read; kept in `/data` and sent again until a read shows them.
- "Test the connection".
- French and English guides.

[Unreleased]: https://github.com/LM1LC3N7/gladys-modern-forms/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-modern-forms/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-modern-forms/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-modern-forms/releases/tag/v0.1.1
