# ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️
#    ⚠️  THIS IS A NIGHTLY BUILD REPOSITORY  ⚠️
#    ⚠️  DO NOT USE FOR PRODUCTION            ⚠️
# ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️

Automated **nightly builds** of [Pulsar-Native](https://github.com/Far-Beyond-Pulsar/Pulsar-Native).

| Field | Value |
|---|---|
| Source commit | [7bcab5cfaea82b8c20c4c8a1b2b5b32bd5309468](https://github.com/Far-Beyond-Pulsar/Pulsar-Native/commit/7bcab5cfaea82b8c20c4c8a1b2b5b32bd5309468) |
| Date | 2026-12-14 |
| Message | `7bcab5c Defer the AI settings open past the chat panel's update, drop a stale std::fs allow-list entry (#2342)` |
| Workflow | [49422687612](https://github.com/Far-Beyond-Pulsar/Nightly/actions/runs/49422687612) |

## 📦 Downloads

Browse the [Releases page](https://github.com/Far-Beyond-Pulsar/Nightly/releases) for archives.

| Platform | Archive |
|---|---|
| Windows x64 | `Pulsar-Native_x64_7bcab5c.zip` |
| Windows ARM64 | `Pulsar-Native_arm64_7bcab5c.zip` |
| Linux x64 | `Pulsar-Native_linux-x64_7bcab5c.zip` |
| macOS ARM64 | `Pulsar-Native_macos-arm64_7bcab5c.app.zip` |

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
