<!-- oe-app-note:auto:2.9.6/24.03-lts-sp4 -->
## 自动沉淀：2.9.6 / 24.03-lts-sp4

Alluxio 采用上游预编译 bin.tar.gz 的纯 Java 分发（版本号仅在 Dockerfile ARG VERSION 与下载 URL 中体现），新增版本目录时必须同步更新 ARG VERSION、meta.yml 与 doc/image-info.yml，否则会复用旧版本目录内容导致版本错配。
<!-- /oe-app-note:auto -->
