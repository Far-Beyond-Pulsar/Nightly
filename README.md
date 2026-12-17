# ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️
#    ⚠️  THIS IS A NIGHTLY BUILD REPOSITORY  ⚠️
#    ⚠️  DO NOT USE FOR PRODUCTION            ⚠️
# ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️

Automated **nightly builds** of [Pulsar-Native](https://github.com/Far-Beyond-Pulsar/Pulsar-Native).

| Field | Value |
|---|---|
| Source commit | [04243cfdea8e77e67bead7b6cce4e2cc8d6fc18a](https://github.com/Far-Beyond-Pulsar/Pulsar-Native/commit/04243cfdea8e77e67bead7b6cce4e2cc8d6fc18a) |
| Date | 2026-12-16 |
| Message | `04243cf Multi-user level editing: shared session, presence (cameras, carets, outlines), streamed drags; per-participant selection outline; re-pin submodules` |
| Workflow | [50047884270](https://github.com/Far-Beyond-Pulsar/Nightly/actions/runs/50047884270) |

## 📦 Downloads

Browse the [Releases page](https://github.com/Far-Beyond-Pulsar/Nightly/releases) for archives.

| Platform | Archive |
|---|---|
| Windows x64 | `Pulsar-Native_x64_04243cf.zip` |
| Windows ARM64 | `Pulsar-Native_arm64_04243cf.zip` |
| Linux x64 | `Pulsar-Native_linux-x64_04243cf.zip` |
| macOS ARM64 | `Pulsar-Native_macos-arm64_04243cf.app.zip` |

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
