<!-- oe-app-note:auto:2.22.0/24.03-lts-sp4 -->
## 自动沉淀：2.22.0 / 24.03-lts-sp4

上游 tensorflow/serving 的 Dockerfile.devel 仍固定 Bazel 7.4.1，而 TensorFlow 的 .bazelversion 为 7.7.0；serving WORKSPACE 仅 versions.check("7.4.1")，保持 7.4.1 可构建。新版本 rules_ml_toolchain 改由 TensorFlow workspace3 固定（2eddbc...），但仍提供 llvm18_linux_aarch64、sysroot_linux_aarch64_glibc_2_27 和 @rules_ml_toolchain//cc:linux_aarch64_linux_aarch64，现有 libevent-hermetic-toolchain.patch 可直接沿用。x86_64 预编译 deb 地址与产物名未变，仍为 tensorflow-model-server_${VERSION}_all.deb。
<!-- /oe-app-note:auto -->
