<!-- oe-app-note:auto:2.22.0/24.03-lts-sp4 -->
## 自动沉淀：2.22.0 / 24.03-lts-sp4

TF Serving 2.22.0 的 WORKSPACE 将 @rules_ml_toolchain 声明迁移到 TensorFlow 2.22.0 的 workspace3.bzl（commit 2eddbc5...），但 hermetic 工具链外部仓库名仍为 llvm18_linux_aarch64 与 sysroot_linux_aarch64_glibc_2_27，third_party/libevent/BUILD 与 2.21.0 完全一致，因此 libevent-hermetic-toolchain.patch 无需修改且仍可用 patch -Np1 应用；上游 Dockerfile.devel 在 2.22.0 未变化，Bazel 仍为 7.4.1，无新增系统依赖。
<!-- /oe-app-note:auto -->
