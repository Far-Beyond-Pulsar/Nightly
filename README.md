# ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️
#    ⚠️  THIS IS A NIGHTLY BUILD REPOSITORY  ⚠️
#    ⚠️  DO NOT USE FOR PRODUCTION            ⚠️
# ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️

Automated **nightly builds** of [Pulsar-Native](https://github.com/Far-Beyond-Pulsar/Pulsar-Native).

## 📦 Downloads

Browse the [Releases page](https://github.com/Far-Beyond-Pulsar/Nightly/releases) for archives. Each release names the commit it was built from. A platform whose build failed is missing from that night's release. The Mac archive is built after the others and added to the release later. When GitHub has no free Mac, the build is tried again every three hours for two days.

| Platform | Archive |
|---|---|
| Windows x64 | `Pulsar-Native_x64_<commit>.zip` |
| Windows ARM64 | `Pulsar-Native_arm64_<commit>.zip` |
| Linux x64 | `Pulsar-Native_linux-x64_<commit>.zip` |
| Linux ARM64 | `Pulsar-Native_linux-arm64_<commit>.zip` |
| macOS ARM64 | `Pulsar-Native_macos-arm64_<commit>.app.zip` |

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
for evaluation and testing. The build itself is Pulsar-Native's
[`package-engine.yml`](https://github.com/Far-Beyond-Pulsar/Pulsar-Native/blob/main/.github/workflows/package-engine.yml).
