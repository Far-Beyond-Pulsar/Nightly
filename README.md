# ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️
#    ⚠️  THIS IS A NIGHTLY BUILD REPOSITORY  ⚠️
#    ⚠️  DO NOT USE FOR PRODUCTION            ⚠️
# ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️

Automated **nightly builds** of [Pulsar-Native](https://github.com/Far-Beyond-Pulsar/Pulsar-Native).

| Field | Value |
|---|---|
| Source commit | [a69d2c8089208414817b06ff0e3c6c1875640d50](https://github.com/Far-Beyond-Pulsar/Pulsar-Native/commit/a69d2c8089208414817b06ff0e3c6c1875640d50) |
| Date | 2026-12-16 |
| Message | `a69d2c8 Merge pull request #2146 from Far-Beyond-Pulsar/render/r6-direct-light` |
| Workflow | [49845987206](https://github.com/Far-Beyond-Pulsar/Nightly/actions/runs/49845987206) |

## 📦 Downloads

Browse the [Releases page](https://github.com/Far-Beyond-Pulsar/Nightly/releases) for archives.

| Platform | Archive |
|---|---|
| Windows x64 | `Pulsar-Native_x64_a69d2c8.zip` |
| Windows ARM64 | `Pulsar-Native_arm64_a69d2c8.zip` |
| Linux x64 | `Pulsar-Native_linux-x64_a69d2c8.zip` |
| macOS ARM64 | `Pulsar-Native_macos-arm64_a69d2c8.app.zip` |

Keep the files of an archive together: the editor does not start without the libraries
beside it. `SHA256SUMS` on each release lists the archives' hashes.

> [!CAUTION]
> These are **automated nightly builds** — they are **not** tested, validated, or
> guaranteed to work in any capacity. Use at your own risk.
>
> Nightly builds may:
> - Corrupt data (save files, project assets, configuration)
> - Crash unexpectedly or fail to launch entirely
> - Fail to compile on certain configurations
> - Crash GPU drivers or cause display driver timeouts
> - Introduce regressions that were not present in the previous build
>
> If stability is important to you, use the
> [official releases](https://github.com/Far-Beyond-Pulsar/Pulsar-Native/releases)
> instead.

## ℹ️ About

[**Pulsar-Native**](https://github.com/Far-Beyond-Pulsar/Pulsar-Native) is a next-generation Rust
game engine where the editor is the runtime and the runtime is the editor.

This repository distributes **automated binaries** of the latest `main` branch
for evaluation and testing. No source changes are made here — everything in
[`code/`](./code) is a direct mirror of
[Pulsar-Native](https://github.com/Far-Beyond-Pulsar/Pulsar-Native).
