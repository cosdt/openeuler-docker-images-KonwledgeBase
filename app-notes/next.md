<!-- oe-app-note:auto:16.5.0/24.03-lts-sp4 -->
## 自动沉淀：16.5.0 / 24.03-lts-sp4

openeuler/npmjs 基础镜像自带 Node v20.18.2 / npm 10.8.2，满足 next 16.5.0 的 engines>=20.9.0；其 entrypoint 为 /entrypoint.sh 且会把参数当作 npm 包名安装后退出，容器内重放验证需用 --entrypoint 覆盖（不影响 Dockerfile 构建）。npm 全局安装 next@16.5.0 约 10-20s，安装后 `next --version` 输出 `Next.js v16.5.0`。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:16.5.2/24.03-lts-sp4 -->
## 自动沉淀：16.5.2 / 24.03-lts-sp4

npm 发布刚触发时元数据/子包（SWC、@next/env）会先于主包 `next` 出现：`next@<新版本>` 在官方 registry 上会短暂返回 ETARGET/E404，需等待主包 tarball 可下载后再安装。openeuler/npmjs 默认 registry 为 repo.huaweicloud.com 区域镜像，对刚发布的版本常滞后返回 404，建议在 npm install 时显式加 `--registry=https://registry.npmjs.org` 以稳定解析固定版本。重放验证时基础镜像默认 entrypoint /entrypoint.sh 会把参数当包名安装后退出，需用 `--entrypoint /bin/sh` 覆盖（不影响 Dockerfile 构建）。
<!-- /oe-app-note:auto -->
