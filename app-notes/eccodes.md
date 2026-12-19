---
app: eccodes
---
# eccodes 升级注意点

## 构建方式
- 多阶段：builder 用 CMake 编译，运行阶段复制安装产物并设置环境。

## 已知坑
- 2.x 不同小版本的 CMake 选项/依赖可能有增减（如 gfortran、netcdf、jpeg）；
  升级时以该 tag 下的 CMakeLists 为准，不要机械沿用旧选项。
- 安装前缀与运行阶段的环境变量（`ECCODES_DIR`、`LD_LIBRARY_PATH`）要一致。

## 验证
- `grib_ls` / `codes_info` 可用；tests/test.sh 存在时以其为准。

<!-- oe-app-note:auto:2.50.2/24.03-lts-sp4 -->
## 自动沉淀：2.50.2 / 24.03-lts-sp4

ecCodes 2.x patch releases may only touch VERSION/definitions; verify with a recursive diff before changing build options. The top-level CMakeLists uses FetchContent to pull ecbuild 3.16.0 from GitHub at configure time, so `git` and network access are required during the builder stage (already installed). A full two-stage build succeeds on x86_64; no extra steps were needed beyond the pinned version.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.51.0/24.03-lts-sp4 -->
## 自动沉淀：2.51.0 / 24.03-lts-sp4

2.51.0 将 CMake 最低版本要求提升到 3.18（openEuler 24.03-sp4 自带 cmake 3.31 满足），并新增 packages/ecpack_* 与 regsuite 子目录；原有 ENABLE_TESTS/EXAMPLES/FORTRAN/NETCDF/JPG/AEC 选项仍有效，未引入新依赖。
<!-- /oe-app-note:auto -->
