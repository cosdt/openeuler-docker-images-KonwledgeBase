<!-- oe-app-note:auto:1.31.11/24.03-lts-sp4 -->
## 自动沉淀：1.31.11 / 24.03-lts-sp4

- nginx 主版本内小版本升级（如 1.31.x）通常只需改 `ARG VERSION`，先对照 nginx.org/en/CHANGES 确认是否新增 configure 选项或依赖。
- 1.31.x 现有选项在 openEuler 24.03-lts-sp4 均可直接构建：`--with-ipv6`、`--with-http_geoip_module`、`--with-google_perftools_module` 仍被接受；依赖 GeoIP-devel/gperftools-devel/gd-devel/libxslt-devel/perl-devel 齐全。
- 基础镜像已内置 curl，无需额外安装。
- openEuler 仓库元数据（尤其 everything 16MB）下载很慢，单条 yum+编译 RUN 可能耗时约 30 分钟，需预留较长超时；属环境带宽问题，非构建失败。
<!-- /oe-app-note:auto -->
