<!-- oe-app-note:auto:8.6.0/24.03-lts-sp4 -->
## 自动沉淀：8.6.0 / 24.03-lts-sp4

SU2 8.6.0 的 meson cpu-arch 为字符串选项，最终拼成 `-march=<值>`；GCC 不接受 `-march=generic`，发行镜像应使用 `-Dcpu-arch=`（空值）来关闭 `-march=native` 并回落到各架构编译器默认基线。另：meson 将 SU2_PY 安装到 prefix/bin（SU2_RUN），因此 `PYTHONPATH` 必须包含 `$SU2_RUN` 才能 `import SU2`，且 Python 运行接口硬依赖 `SU2_RUN`。
<!-- /oe-app-note:auto -->
