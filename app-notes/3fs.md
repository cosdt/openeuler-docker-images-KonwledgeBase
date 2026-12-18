<!-- oe-app-note:auto:aa790ac/24.03-lts-sp4 -->
## 自动沉淀：aa790ac / 24.03-lts-sp4

3FS 全量编译耗时很长，RelWithDebInfo 会同时让 C 组件带 -g 且使 Cargo 采用 `profile.release-cmake`（`debug = true`），在 aarch64 上易触发构建超时。改用 `-G Ninja` + `-DCMAKE_BUILD_TYPE=Release`，并让 `HF3FS_DEPENDENCY_BUILD_JOBS`/`HF3FS_ARROW_BUILD_JOBS` 与主构建共享 `max(8, min(nproc, 16))` 并行度：x86_64 16 vCPU 从 clone 到安装约 32 分钟，产物仍保留 `--release_version` 提交哈希且功能测试通过。
<!-- /oe-app-note:auto -->
