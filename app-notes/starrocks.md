<!-- oe-app-note:auto:4.2.0/24.03-lts-sp4 -->
## 自动沉淀：4.2.0 / 24.03-lts-sp4

## StarRocks 4.2.0 构建经验
- 4.2.0 起 `releases.starrocks.io` 不再提供 `StarRocks-<ver>-centos-*.tar.gz`（403），仅有 `-ubuntu-amd64.tar.gz` / `-ubuntu-arm64.tar.gz`；升级时需把制品后缀从 `centos` 改为 `ubuntu`。
- 4.2.x 上游在 Ubuntu 24.04 上构建，但预编译 tarball 仍可在 openEuler 24.03（glibc 2.38）上直接运行，FE/BE 均正常，无需源码重编或补丁。
- 4.2.0 ubuntu tarball 约 2.47 GB（比 4.1.x 的 1.76 GB 大），下载解压约 2 分钟，构建需预留磁盘/时间。
- FE 启动会打印 `JDK 17 is deprecated ... upgrade to JDK 21` 警告，但 java-17-openjdk 下功能正常；后续可评估切到 java-21-openjdk。
- `starrocks_be --version` 输出首行形如 `4.2.0-b7e1090`，可据此做版本校验。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:4.2.1/24.03-lts-sp4 -->
## 自动沉淀：4.2.1 / 24.03-lts-sp4

- StarRocks 4.2.1 官方 `releases.starrocks.io/starrocks/StarRocks-4.2.1-ubuntu-amd64.tar.gz` / `-ubuntu-arm64.tar.gz` 均可用（amd64 约 2.59GB、arm64 约 2.57GB），预编译 tarball 在 openEuler 24.03（glibc 2.38）上直接运行，无需源码重编或补丁。
- 二进制路径：BE 可执行文件在 `be/lib/starrocks_be`（不是 `be/bin/`），版本查询用 `be/bin/show_be_version.sh`（需先 `export JAVA_HOME`），4.2.1 输出形如 `4.2.1-fa60c05`。
- FE 仅启动时 `start_fe.sh --daemon` 可打印 `FE started successfully`，HTTP 8030 / MySQL 9030 正常监听；JDK17 deprecated 警告不影响功能。
- 从零构建（含 2.5G 下载解压 + dnf 安装 50 包）可顺利完成，构建后需留足磁盘。
<!-- /oe-app-note:auto -->
