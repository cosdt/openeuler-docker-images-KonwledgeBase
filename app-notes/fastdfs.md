<!-- oe-app-note:auto:6.18.2/24.03-lts-sp4 -->
## 自动沉淀：6.18.2 / 24.03-lts-sp4

## 源码安装的系统目录布局

- libfastcommon V1.0.89 与 libserverframe V1.2.16 的 `make.sh install` 均以 `TARGET_PREFIX=/usr` 安装：头文件落到 `/usr/include/fastcommon` 与 `/usr/include/sf`，库落到 `/usr/lib64`，因此无需 dnf 的 `*-devel` 包，也不会与 EPOL 旧版混装。
- `make.sh` 内部调用 `make`，基础镜像不保证自带，需显式 `dnf install make`。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:6.18.3/24.03-lts-sp4 -->
## 自动沉淀：6.18.3 / 24.03-lts-sp4

fastdfs 的依赖版本随主版本联动，升级时应先看固定 tag 下的 INSTALL/HISTORY：6.18.3 明确要求 libfastcommon V1.0.90 与 libserverframe V1.2.18（6.18.2 为 V1.0.89/V1.2.16）。6.18.3 未新增构建或运行依赖，原有 gcc/make/cmake/perl/git 足够；该版本仍用 make.sh 源码构建，x86_64 上全量构建与功能测试均通过。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:6.18.4/24.03-lts-sp4 -->
## 自动沉淀：6.18.4 / 24.03-lts-sp4

FastDFS 6.18.4 为安全修复版本，仍配套 libfastcommon V1.0.90 与 libserverframe V1.2.18，构建依赖和 make.sh 流程与 6.18.3 完全一致；x86_64 容器内构建后两项版本检查与 tracker/storage 上传下载功能测试均通过。
<!-- /oe-app-note:auto -->
