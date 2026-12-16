# Kernel-Builder

Thin CI runner that checks out `YumeYucca/YumeBox` and builds/publishes verified Android `arm64-v8a` proxy kernels for YumeBox.

All channel definitions (`kernel/channels.json`), patches (`kernel/patches/`), adapters (`kernel/adapters/`), manifest schema (`kernel/manifest.schema.json`), packaging scripts (`kernel/builder/`), and tests (`kernel/tests/`) live in the main `YumeBox` repository under `kernel/`.

This repository only holds:

- `.env` / `.env.example`: Release and toolchain pin overrides (`TEMPLATE_REPOSITORY`, `TEMPLATE_REF`, NDK/Go/Rust versions, release tag).
- `.github/workflows/build-kernels.yml`: Checks out YumeBox and executes `yumebox/kernel/builder/kernel_builder.py` and `yumebox/scripts/native-build.py` to build, verify, compress, and publish all seven official kernels (`alpha`, `meta`, `smart`, `ebpf`, `concord`, `clash-rs`, `meow-rs`) or one custom kernel release.

Official releases roll into the single `kernel` tag: every run replaces the kernel assets in place, updates `RELEASE_NOTES.md`, and carries forward cumulative download counts in `kernel-download-stats.json` so statistics survive asset replacement.
