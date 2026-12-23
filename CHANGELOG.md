# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

## [0.2.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.1.3] - 2026-12-12

### Changed

- base64 encode and decode run vector kernels: AVX2 or SSSE3 on x86_64, chosen at run time, and NEON on aarch64. The scalar loop finishes each tail and still refuses every invalid character exactly as before (#15, #17).
- The std range is `^10.11.0`, for its run-time AVX2 probe (#17).

### Fixed

- x86_64 decode could write up to 4 zero bytes past the decoded output when the destination had room beyond it (#15).

## [0.1.2] - 2026-12-11

### Changed

- The compiler range is `^8`, and dependencies are pinned in `mach.toml` (mach#5311).

## [0.1.1] - 2026-12-11

### Changed

- The compiler range admits mach 8: `mach = ">=7.17.0, <9"`.
- The std dependency moves to 10.8.3, the first std release that admits mach 8.

## [0.1.0] - 2026-11-23

### Added

- Initial release of `mach-encoding`, providing Base64 encoding and decoding (`encoding.base64`) extracted from `mach-std` for Mach 7 and `mach-std` `^10.0.0`.
