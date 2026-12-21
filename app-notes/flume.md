<!-- oe-app-note:auto:1.10.1/24.03-lts-sp4 -->
## 自动沉淀：1.10.1 / 24.03-lts-sp4

archive.apache.org 在提供 1.10.1 二进制包的同时提供 `.sha512` 校验文件，可用 `sha512sum -c` 校验包完整性；下载类镜像应在 Dockerfile 内显式安装 curl，并将下载与解压用 `&&` 串联以保证失败短路。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.0.0/24.03-lts-sp4 -->
## 自动沉淀：2.0.0 / 24.03-lts-sp4

2.x 起上游不再提供 Apache 二进制发行包，且移除了 flume-ng 启动脚本，需从 GitHub 固定 release tag 源码构建：openEuler 仓库的 maven 3.6.3 低于上游 enforcer 要求的 3.8.1，必须使用仓库自带的 ./mvnw；构建用 `package` 并跳过 tests/spotbugs/pmd/rat/spotless 检查；运行时 jar 通过 `dependency:copy-dependencies` 与各模块 target jar 组装到 lib，并自建 flume-ng 兼容脚本转发到 `org.apache.flume.node.Application`（version 子命令输出 VERSION）。
<!-- /oe-app-note:auto -->
