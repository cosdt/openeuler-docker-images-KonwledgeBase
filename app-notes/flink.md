<!-- oe-app-note:auto:2.3.1/24.03-lts-sp4 -->
## 自动沉淀：2.3.1 / 24.03-lts-sp4

- 2.3.1 与 2.3.0 的镜像构建方式一致：仍为 `flink-<ver>-bin-scala_2.12.tgz`，官方 flink-docker 2.3 线复用同一 `docker-entrypoint.sh` 与 `config-parser-utils.sh -repKV/-rmKV` 绑定地址重写，无需新增编译/预热步骤。
- 二进制包约 601MB，`FLINK_TGZ_URL` 用 `${VERSION}` 拼接即可，dlcdn.apache.org 与 archive.apache.org 均有 2.3.1 产物。
- openEuler 上 jemalloc 位于 `/usr/lib64/libjemalloc.so.2`；gosu 资源名用 `arm64`/`amd64`（由 `TARGETARCH` 提供），不要用 `uname -m`。
- `config-parser-utils.sh` 依赖 `FLINK_HOME` 环境变量，重放/运行入口时须显式设置，否则会报 `/bin/config-parser-utils.sh` 找不到。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.4.0/24.03-lts-sp4 -->
## 自动沉淀：2.4.0 / 24.03-lts-sp4

- Flink 2.4.0 官方镜像模板已改为非 root `USER flink` 且 entrypoint 移除 gosu，但 openEuler 包沿用 root+gosu 模式时保留旧 entrypoint（`/usr/lib64/libjemalloc.so.2` 与 openEuler 匹配）仍可正常构建运行。
- 2.4.0 默认 `conf/config.yaml` 中 `rest.bind-address` 为注释状态，`-repKV rest.bind-address,...` 会成为无操作但退出码为 0；`rest.address`、`jobmanager.bind-host`、`taskmanager.bind-host` 仍会正确写入 0.0.0.0，可继续沿用上游参数。
- 验证时若容器默认 bridge 无外网 DNS，可用 `--network host` 启动验证容器，无需改仓库配置或下载源。
<!-- /oe-app-note:auto -->
