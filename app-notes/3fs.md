<!-- oe-app-note:auto:aa790ac/24.03-lts-sp4 -->
## 自动沉淀：aa790ac / 24.03-lts-sp4

- openEuler 24.03-LTS-SP4 自带 cmake 3.31.12 的 cmake-data 不包含 Modules/CMakeDetermineCompileFeatures.cmake；3FS aa790ac 构建使用 CMake v3.29.6 的该模块，下载后需校验 SHA256 `4ad0fcf5035b6fa3c3f69509619cdb829fc9805b9ddbc5f0635ed7bc5b7a7010`，构建结束后可删除。
- 3FS 上游 Cargo.lock 为 v4 且要求 Rust 1.100.1；改用 rustup-init 1.29.4 归档二进制并按架构校验 SHA256 安装可避免依赖动态 rustup 脚本。
<!-- /oe-app-note:auto -->
