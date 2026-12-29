<!-- Entries in each category are sorted by merge time, with the latest PRs appearing first. -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on a mixture of [Keep a Changelog] and [Common Changelog].
This project adheres to [Semantic Versioning], with the exception that minor
releases may include breaking changes.

## [Unreleased]

## [1.6.2] - 2026-12-29

### Added

- ✨ Add LLVM 23.1.8 SDKs for all supported targets and both assertion modes
  ([#339], [#343]) ([**MQT App**], [**@burgholzer**])
- 📦 Include LLD and the compiler-rt profile runtime for profile-guided builds
  on Linux ([#343]) ([**@burgholzer**])
- 🍎 Bundle mold 3.1.0 on macOS as `ld64.mold` ([#343]) ([**@burgholzer**])

### Changed

- ⬆️ Update mold to 3.1.0 on Linux ([#343]) ([**@burgholzer**])

### Fixed

- 🐛 Preserve address-significance tables in Linux static libraries so LLD can
  safely fold identical code ([#343]) ([**@burgholzer**])

## [1.6.1] - 2026-12-07

### Added

- ✨ Add LLVM 23.1.7 SDKs for all supported targets and both assertion modes
  ([#329]) ([**@burgholzer**])

## [1.6.0] - 2026-11-25

### Added

- ✨ Add support for LLVM 23.1.3, 23.1.4, and 23.1.6 ([#296], [#315])
  ([**@denialhaag**], [**@burgholzer**])

### Changed

- ⚡ Reuse completed GitHub Actions SDK installs for the same release asset and
  assertion mode ([#310]) ([**@burgholzer**])
- ⚡ Stream SDK decompression inside the action with Node.js 24. The action can
  extract SDKs for a different target without running a target-specific
  decompressor ([#310]) ([**@burgholzer**])

### Fixed

- 🐛 Use Windows system tar when installing SDKs from PowerShell so drive-letter
  paths work with Git for Windows on `PATH` ([#315]) ([**@burgholzer**])
- 🐛 Use private temporary directories for downloads and decompressor binaries
  in the Bash and PowerShell installers. Existing files with those names in the
  installation directory are preserved ([#310]) ([**@burgholzer**])
- 🐛 Update the bundled manifest alongside the source manifest when registering
  SDK releases ([#310]) ([**@burgholzer**])

## [1.5.0] - 2026-10-07

### Added

- ⚡ Add assertion-free LLVM 23.1.2 SDKs via the `assertions: false` action
  input, Bash `-a OFF` option, and PowerShell `-no_assertions` switch.
  Assertions remain enabled by default, with separate action tool caches for the
  two variants ([#255]) ([**@burgholzer**])
- ✨ Add support for LLVM 23.1.0, 23.1.1, and 23.1.2 ([#255], [#260], [#250])

### Changed

- ♻️ Select SDK variants from the version manifest, with optional assertion-free
  asset fields compatible with older actions ([#255]) ([**@burgholzer**])
- 📦 Use the adjacent version manifest when running installation scripts from a
  checkout or source archive. Standalone and piped scripts read the manifest
  from `main` ([#255]) ([**@burgholzer**])
- 🔧 Require PowerShell 7.4 or newer for streaming archive extraction ([#255])
  ([**@burgholzer**])

### Fixed

- 🐛 Match LLVM release versions exactly while retaining support for commit hash
  prefixes ([#255]) ([**@burgholzer**])
- 🐛 Wait for both decompression and extraction to complete before caching the
  SDK and cleaning up temporary files ([#255]) ([**@burgholzer**])

### Removed

- 🍎 Drop support for x86 macOS ([#257]) ([**@denialhaag**])
- 🔥 Remove Windows Debug support, including the `debug` action input and
  PowerShell `-use_debug` switch ([#256], [#258]) ([**@denialhaag**])

## [1.4.2] - 2026-08-12

### Added

- ✨ Add support for LLVM 21.1.8 with binaries that disable runtime type
  information (RTTI) for the first time ([#229])

### Fixed

- 🐛 Read the remote version manifest from `main` instead of the ref the action
  is used at, so that pinned workflows can install LLVM versions released after
  that ref ([#230]) ([**@denialhaag**])

## [1.4.1] - 2026-06-12

### Changed

- ✨ Change binaries for LLVM 21.1.7 to ensure compatibility with Visual Studio
  2022 and 2026 ([#196])

## [1.4.0] - 2026-06-10

### Added

- ✨ Add fallback for loading version manifest from remote URL ([#191])
  ([**@denialhaag**])
- ✨ Add support for new LLVM versions ([#189], [#190])

## [1.3.1] - 2026-05-18

### Added

- ✨ Add support for new LLVM versions ([#134], [#146], [#155], [#171], [#174],
  [#177])

## [1.3.0] - 2026-03-11

### Added

- ♻️ Re-add support for Windows Debug builds by assembling multi-part artifacts
  ([#122]) ([**@denialhaag**])

### Changed

- ♻️ Support new asset names introduced in
  [munich-quantum-software/portable-mlir-toolchain#30] ([#122])
  ([**@denialhaag**])

## [1.2.1] - 2026-03-01

### Fixed

- 🐛 Fix loading of version manifest in action runs ([#111]) ([**@burgholzer**])

## [1.2.0] - 2026-02-28

### Added

- ✨ Add version manifest ([#79], [#97]) ([**@denialhaag**], [**@burgholzer**])

### Removed

- 🔥 Remove support for Windows Debug builds ([#106]) ([**@denialhaag**])

## [1.1.0] - 2026-01-07

### Added

- ✨ Add support for distributed `zstd` binaries so that the action and the
  installation scripts automatically download and use platform-specific `zstd`
  binaries for decompression ([#61]) ([**@burgholzer**])
- ✨ Add support for Debug builds on Windows with new `use_debug` option
  available in the action and both installation scripts ([#61])
  ([**@burgholzer**])
- ✅ Add comprehensive integration tests that exercise actual download and
  extraction paths ([#61]) ([**@burgholzer**])

### Changed

- 🚸 Remove dependency on system-installed `zstd` so that only `tar` is now
  required on the host system ([#61]) ([**@burgholzer**])
- 🔧 Improve asset matching regex patterns to be more precise and avoid
  incorrect matches ([#61]) ([**@burgholzer**])
- 🔧 Use `--long=30` flag for `zstd` decompression to ensure compatibility with
  LLVM distributions ([#61]) ([**@burgholzer**])
- ♻️ Clean up code and improve readability ([#61]) ([**@burgholzer**])

## [1.0.1] - 2025-12-24

### Added

- 👷 Add GitHub Actions CI ([#51]) ([**@burgholzer**])

### Changed

- 🚸 Remove dependency on `jq` in `setup-mlir.sh` ([#47]) ([**@burgholzer**])
- 🚸 Use `tar`-native `zstd` support in installation scripts when available
  ([#49]) ([**@burgholzer**])
- 🚸 Create the installation directory if it does not exist ([#46])
  ([**@denialhaag**])

### Fixed

- 🐛 Fix installation scripts to also accept commit SHAs ([#43])
  ([**@denialhaag**])

## [1.0.0] - 2025-12-23

_This is the initial release of the `setup-mlir` project._

### Added

- ✨ Add action and installation scripts ([#1], [#3], [#6], [#14], [#23], [#25],
  [#29], [#30], [#32], [#41]) ([**@burgholzer**], [**@denialhaag**],
  [**@flowerthrower**])

<!-- Version links -->

[unreleased]: https://github.com/munich-quantum-software/setup-mlir/compare/v1.6.2...HEAD
[1.6.2]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.6.2
[1.6.1]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.6.1
[1.6.0]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.6.0
[1.5.0]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.5.0
[1.4.2]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.4.2
[1.4.1]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.4.1
[1.4.0]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.4.0
[1.3.1]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.3.1
[1.3.0]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.3.0
[1.2.1]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.2.1
[1.2.0]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.2.0
[1.1.0]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.1.0
[1.0.1]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.0.1
[1.0.0]: https://github.com/munich-quantum-software/setup-mlir/releases/tag/v1.0.0

<!-- PR links (sorted by PR number in descending order) -->

[#343]: https://github.com/munich-quantum-software/setup-mlir/pull/343
[#339]: https://github.com/munich-quantum-software/setup-mlir/pull/339
[#329]: https://github.com/munich-quantum-software/setup-mlir/pull/329
[#315]: https://github.com/munich-quantum-software/setup-mlir/pull/315
[#310]: https://github.com/munich-quantum-software/setup-mlir/pull/310
[#296]: https://github.com/munich-quantum-software/setup-mlir/pull/296
[#260]: https://github.com/munich-quantum-software/setup-mlir/pull/260
[#258]: https://github.com/munich-quantum-software/setup-mlir/pull/258
[#257]: https://github.com/munich-quantum-software/setup-mlir/pull/257
[#256]: https://github.com/munich-quantum-software/setup-mlir/pull/256
[#255]: https://github.com/munich-quantum-software/setup-mlir/pull/255
[#250]: https://github.com/munich-quantum-software/setup-mlir/pull/250
[#230]: https://github.com/munich-quantum-software/setup-mlir/pull/230
[#229]: https://github.com/munich-quantum-software/setup-mlir/pull/229
[#196]: https://github.com/munich-quantum-software/setup-mlir/pull/196
[#191]: https://github.com/munich-quantum-software/setup-mlir/pull/191
[#190]: https://github.com/munich-quantum-software/setup-mlir/pull/190
[#189]: https://github.com/munich-quantum-software/setup-mlir/pull/189
[#177]: https://github.com/munich-quantum-software/setup-mlir/pull/177
[#174]: https://github.com/munich-quantum-software/setup-mlir/pull/174
[#171]: https://github.com/munich-quantum-software/setup-mlir/pull/171
[#155]: https://github.com/munich-quantum-software/setup-mlir/pull/155
[#146]: https://github.com/munich-quantum-software/setup-mlir/pull/146
[#134]: https://github.com/munich-quantum-software/setup-mlir/pull/134
[#122]: https://github.com/munich-quantum-software/setup-mlir/pull/122
[#111]: https://github.com/munich-quantum-software/setup-mlir/pull/111
[#106]: https://github.com/munich-quantum-software/setup-mlir/pull/106
[#97]: https://github.com/munich-quantum-software/setup-mlir/pull/97
[#79]: https://github.com/munich-quantum-software/setup-mlir/pull/79
[#61]: https://github.com/munich-quantum-software/setup-mlir/pull/61
[#51]: https://github.com/munich-quantum-software/setup-mlir/pull/51
[#49]: https://github.com/munich-quantum-software/setup-mlir/pull/49
[#47]: https://github.com/munich-quantum-software/setup-mlir/pull/47
[#46]: https://github.com/munich-quantum-software/setup-mlir/pull/46
[#43]: https://github.com/munich-quantum-software/setup-mlir/pull/43
[#41]: https://github.com/munich-quantum-software/setup-mlir/pull/41
[#32]: https://github.com/munich-quantum-software/setup-mlir/pull/32
[#30]: https://github.com/munich-quantum-software/setup-mlir/pull/30
[#29]: https://github.com/munich-quantum-software/setup-mlir/pull/29
[#25]: https://github.com/munich-quantum-software/setup-mlir/pull/25
[#23]: https://github.com/munich-quantum-software/setup-mlir/pull/23
[#14]: https://github.com/munich-quantum-software/setup-mlir/pull/14
[#6]: https://github.com/munich-quantum-software/setup-mlir/pull/6
[#3]: https://github.com/munich-quantum-software/setup-mlir/pull/3
[#1]: https://github.com/munich-quantum-software/setup-mlir/pull/1
[munich-quantum-software/portable-mlir-toolchain#30]: https://github.com/munich-quantum-software/portable-mlir-toolchain/pull/30

<!-- Contributor -->

[**@burgholzer**]: https://github.com/burgholzer
[**@denialhaag**]: https://github.com/denialhaag
[**@flowerthrower**]: https://github.com/flowerthrower
[**MQT App**]: https://github.com/apps/mqt-app

<!-- General links -->

[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Common Changelog]: https://common-changelog.org
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
