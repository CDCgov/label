# LABEL Changelog

All notable changes to this project will be documented in this file. The format is roughly based on [Keep a Changelog], and this project tries to adheres to [Semantic Versioning]. For IRMA vs IRMA-core compatibility, please see the [version matrix](VERSION_MATRIX.md).

## [0.7.4] - 2026-12-03

### Fixes

- Fixes error handling to be more robust to recursive failures that could hide
  incomplete results.

## [0.7.3] - 2026-09-02

### Changes

- LABEL will attempt to use randomized directories to avoid collisions.

### Security

- All releases are being updated to immutable and versions 0.7.2+ will have release attestations.
- Added signed SHA-256 checksum files to historical v0.6.4 and v0.7.0 GitHub release assets. Each checksum is accompanied by a Sigstore bundle so that the checksum can be authenticated with `cosign verify-blob` before being used to verify the downloaded archive. LABEL v0.7.1 has a checksum noted in its release notes instead of a file.
- Docker hardened images + trixie now used for new LABEL container builds. Images are now signed.

## [0.7.2] - 2025-08-15

### Added

- The static build of legacy `shogun` in the third-party distribution is now a fat/universal binary for macOS offering native arm64 support.

## [0.7.1] - 2025-05-21

### Fixes

- The *Additional Standard Notices* section still contained information related to LABEL's old licensing, this has been fixed and made compliant.

## [0.7.0] - 2025-05-14

### Changes

- Added this changelog and improved the README for open-source
- Relicensed under Apache 2 and separated third party software that is distributed with LABEL under other licenses
- Options for control trees and alignment **have been removed** along with associated third-party software
- Third-party binaries have been updated to support *linux/aarch64* as well as *macos/arm64* for SAM via fat binary packaging (Shogun still uses Rosetta)
- Added Github Actions
- Removes obsolete modules

## [0.6.5] - 2024-04-12

### Added

- Adds module 'H5v2023' with updated 2321 and 2344 subclades.

## [0.6.4] - 2022-09-23

- Updated docs and H1pdm09 module

<!-- Versions -->

[0.7.4]: https://github.com/CDCgov/label/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/CDCgov/label/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/CDCgov/label/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/CDCgov/label/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/CDCgov/label/compare/v0.6.5...v0.7.0
[0.6.5]: https://github.com/CDCgov/label/compare/v0.6.4...v0.6.5
[0.6.4]: https://github.com/CDCgov/label/compare/v0.6.3...v0.6.4

<!-- Links -->
[keep a changelog]: https://keepachangelog.com/en/1.0.0/
[semantic versioning]: https://semver.org/spec/v2.0.0.html
