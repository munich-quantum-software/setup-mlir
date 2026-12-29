![OS](https://img.shields.io/badge/os-linux%20%7C%20macos%20%7C%20windows-blue?style=flat-square)
[![License: Apache-2.0 WITH LLVM-exception](https://img.shields.io/badge/license-Apache--2.0%20WITH%20LLVM--exception-blue.svg?style=flat-square)](LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/munich-quantum-software/setup-mlir/test.yml?branch=main&style=flat-square&logo=github&label=ci)](https://github.com/munich-quantum-software/setup-mlir/actions/workflows/test.yml)
[![codecov](https://img.shields.io/codecov/c/github/munich-quantum-software/setup-mlir?style=flat-square&logo=codecov)](https://codecov.io/gh/munich-quantum-software/setup-mlir)

# setup-mlir

This repository provides an action for setting up MLIR in GitHub Actions and
installation scripts for setting up MLIR locally. Only Release builds are
supported. macOS requires Apple silicon (`arm64`).

The MLIR binaries are built and distributed in the
[`portable-mlir-toolchain`](https://github.com/munich-quantum-software/portable-mlir-toolchain/)
repository.

<!-- rumdl-disable -->

<!--- BEGIN: AUTO-GENERATED LIST. DO NOT EDIT. -->

List of available LLVM versions:

- `21.1.8`
- `22.1.0`
- `22.1.1`
- `22.1.2`
- `22.1.3`
- `22.1.4`
- `22.1.5`
- `22.1.6`
- `22.1.7`
- `22.1.8`
- `23.1.0`
- `23.1.1`
- `23.1.2`
- `23.1.3`
- `23.1.4`
- `23.1.6`
- `23.1.7`
- `23.1.8`

List of available LLVM commit hashes:

- `8f264586d7521b0e305ca7bb78825aa3382ffef7`
- `113f01aa82d055410f22a9d03b3468fa68600589`
- `f8cb7987c64dcffb72414a40560055cb717dbf74`

<!--- END: AUTO-GENERATED LIST. DO NOT EDIT. -->

<!-- rumdl-enable -->

For more information on the available LLVM versions and commit hashes, see
[`version-manifest.json`](./version-manifest.json).

## GitHub Actions

```yaml
- name: Set up MLIR
  uses: munich-quantum-software/setup-mlir@v1.6.2
  with:
    llvm-version: 23.1.8
```

This extracts a pre-built MLIR installation, adds the binaries to `$PATH`, and
defines `$LLVM_DIR` and `$MLIR_DIR`.

Both assertion modes of the
[LLVM 23.1.8 SDK](https://github.com/munich-quantum-software/portable-mlir-toolchain/releases/tag/2026.12.29)
include mold 3.1.0 on Linux (`ld.mold`) and macOS (`ld64.mold`). On Linux,
`lib/LLVMgold.so` lets mold link compatible Clang ThinLTO objects.

For profile-guided builds on Linux, the SDK also provides `ld.lld`,
`llvm-profdata` and the compiler-rt profile runtime in `lib/linux/`. With Clang
23, use `-B"$(llvm-config --bindir)" -fuse-ld=lld` to select the SDK's linker.
Add `-resource-dir="$(llvm-config --prefix)"` when linking the instrumented
program so Clang finds the matching profile runtime.

## Installation Scripts

Pass the LLVM version or commit hash and an installation directory to the
installer. The Bash installer requires `curl`, `tar`, and standard Unix tools.
Both installers download their own `zstd` decompressor.

When run from a repository checkout or source archive, the installers use its
`version-manifest.json`. Standalone or piped scripts read the manifest from
`main`. To pin both script and manifest, download the repository's source
archive at the desired commit and run its installer.

On Linux and macOS, use the following Bash command:

```bash
curl -LsSf https://github.com/munich-quantum-software/setup-mlir/releases/latest/download/setup-mlir.sh | bash -s -- -v 23.1.8 -p /path/to/installation
```

On Windows, use PowerShell 7.4 or newer, which supports the
[binary pipeline](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines#piping-to-native-commands)
used for extraction. `tar` is included with Windows 10 and Windows 11.

```powershell
pwsh -ExecutionPolicy ByPass -c "& ([scriptblock]::Create((irm https://github.com/munich-quantum-software/setup-mlir/releases/latest/download/setup-mlir.ps1))) -llvm_version 23.1.8 -install_prefix /path/to/installation"
```

## Assertion-free release SDKs

Set `assertions: false` to select the native assertion-free SDK:

```yaml
- uses: munich-quantum-software/setup-mlir@v1.6.2
  with:
    llvm-version: 23.1.8
    assertions: false
```

The installers accept `-a OFF` in Bash and `-no_assertions` in PowerShell.
Assertions are enabled by default. Tool-cache directories separate the two
variants. Use headers and libraries from the same variant because LLVM's
assertion mode affects its ABI checks.

Each manifest entry describes one version, platform, and architecture.
`asset_name` and `download_url` identify the SDK with assertions;
`noassert_asset_name` and `noassert_download_url` identify the assertion-free
SDK when available. Installers select the requested URL directly and report an
unavailable variant before downloading assets. The optional fields are ignored
by older actions.

The action uses its bundled manifest and checks `main` for versions absent from
that manifest.
