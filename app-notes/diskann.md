<!-- oe-app-note:auto:9.0.1/24.03-lts-sp4 -->
## 自动沉淀：9.0.1 / 24.03-lts-sp4

- `cargo build --release --workspace` builds all deliverables; system deps `curl git gcc gcc-c++ make cmake openssl-devel` are sufficient. Cold x86_64 build ~1.5 min.
- The version tag has the form `diskann-garnet-v<version>`. The authoritative Rust toolchain is the upstream `rust-toolchain.toml` `channel` (1.97.1 for 9.0.1); keep Dockerfile `RUST_VERSION` aligned or rustup will download a second toolchain when cargo runs.
- Deliverables are the same 10 binaries under `target/release`; newer tags add extra non-shipped bins (e.g. `detect-cache`), so the COPY list need not change. `diskann-benchmark` has no `--version`; version trust comes from the tag.
<!-- /oe-app-note:auto -->
