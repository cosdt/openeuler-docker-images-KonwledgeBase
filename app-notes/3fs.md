<!-- oe-app-note:auto:aa790ac/24.03-lts-sp4 -->
## 自动沉淀：aa790ac / 24.03-lts-sp4

aa790ac 的 x86_64 分支当前仍用仓库未固定版本的 rust/cargo，与 aarch64 的 rustup 1.100.1 不一致；修复时统一为 rustup 1.100.1，并保留按 `uname -m` 适配 clang compiler-rt 符号链接的逻辑。
<!-- /oe-app-note:auto -->
