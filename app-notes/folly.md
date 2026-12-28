<!-- oe-app-note:auto:2026.11.23.00/24.03-lts-sp4 -->
## 自动沉淀：2026.11.23.00 / 24.03-lts-sp4

folly 升级经验（新增）：

- **PACKAGE_VERSION 不从 git tag 派生**：folly `CMakeLists.txt` 硬编码默认 `0.58.0-dev`（`if (NOT DEFINED PACKAGE_VERSION)`），导致 `libfolly.pc` 的 `Version:` 与 tag 不符。构建时务必加 `-DPACKAGE_VERSION=${VERSION}`，否则版本校验失败。
- **pkg-config 静态链接缺库**：folly 生成的 `libfolly.pc` 的 `Libs.private` 只包含路径型依赖（ssl/event/z/...），其 CMake-target 依赖（fmt、glog、gflags、Threads）只进 cflags 不进 `-l`。静态链接必须手动补 `-lfmt -lglog -lgflags -lpthread`（与 README 的 `-lfolly -lglog -lgflags -lfmt -lpthread` 一致）。
- **2026.11.23.00 API 变更**：`folly::json::serialize(const dynamic&)` / `folly::json::parse()` 已移除，改为需传 `serialization_opts` 的两参版本；命名空间 `folly` 下新增便捷函数 `folly::toJson(const dynamic&)` 与 `folly::parseJson(StringPiece)`，探测程序应改用后者。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2026.11.30.00/24.03-lts-sp4 -->
## 自动沉淀：2026.11.30.00 / 24.03-lts-sp4

- 2026.11.30.00 仅含测试/头文件整理（io/async/test -> io/async/testing）与 cmake/folly-deps.cmake 的 OpenSSL 下载和 libatomic 探测调整，不影响本 Dockerfile 的依赖与构建参数；整镜像源码构建约 2 分钟（x86_64）。
- 上游无官方 Dockerfile，官方仍是从源码构建；升级时核对 tag 是否存在即可（v2026.11.30.00 = 6f6e650cd29674661d8bad040e29b12fc6df6676）。
- 继续保持不安装 liburing-devel：SP4 的 liburing 2.4 不满足 folly 的 io_uring ZCRX API，folly 会自动将 io_uring 集成编译排除，构建可正常通过。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2026.12.07.00/24.03-lts-sp4 -->
## 自动沉淀：2026.12.07.00 / 24.03-lts-sp4

2026.12.07.00 相对上一版无构建面变化：folly-deps.cmake 未改，CMakeLists 变更均为测试（io/async/test -> io/async/testing、新增 rseq/mallctl 测试，BUILD_TESTS=OFF 不影响），folly/memcpy.S 仅 x86 AVX2 调优（__AVX2__ 守卫）不影响 aarch64。升级时可先比对 folly-deps.cmake 与 CMakeLists 是否触及依赖。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2026.12.14.00/24.03-lts-sp4 -->
## 自动沉淀：2026.12.14.00 / 24.03-lts-sp4

## 2026.12.14.00 构建要点

- `cmake/folly-deps.cmake` 改为 `find_package(fmt 8 CONFIG)`，移除了 `Fmt MODULE` 回退；openEuler 24.03-LTS-SP4 的 `fmt-devel-8.1.1` 提供 `/usr/lib64/cmake/fmt/fmt-config.cmake`，可直接满足，无需额外安装或源码编译 fmt。
- 该版本继续不安装 `liburing-devel`（SP4 liburing 2.4 不满足 ZCRX API），folly 自动关闭 io_uring 集成。
- CMakeLists 的变动集中在测试目录重组（`logging/testing`、`synchronization/testing`、`folly_lang_pointer`/`folly_range` 新目标），`-DBUILD_TESTS=OFF` 下不影响构建。后续升级可优先比对 `cmake/folly-deps.cmake` 的 `find_package` 版本约束。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2026.12.28.00/24.03-lts-sp4 -->
## 自动沉淀：2026.12.28.00 / 24.03-lts-sp4

- 2026.12.28.00 起 `CMakeLists.txt` 引入 `include(GNUInstallDirs)`，默认安装库目录由 `/usr/local/lib` 变为 `/usr/local/lib64`，`libfolly.pc` 也位于 `/usr/local/lib64/pkgconfig`；功能测试已兼容 `lib`/`lib64`。
- 该版本仅调整 `folly-deps.cmake` 的 libatomic 检测作用域（`cmake_push_check_state`/`cmake_pop_check_state`）及安装目标目录，无新增依赖；继续不安装 `liburing-devel`。
<!-- /oe-app-note:auto -->
