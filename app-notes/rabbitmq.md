---
app: rabbitmq
---
# rabbitmq 升级注意点

## 构建方式
- 多阶段 builder：源码编译 Erlang/OTP（`otp_src_${ERLANG_VERSION}`）→
  Elixir（`v${ELIXIR_VERSION}`）→ `rabbitmq-server` 的 `v${VERSION}`，
  产出 generic-unix 包；运行阶段只复制 Erlang 与 rabbitmq 目录。

## 已知坑
- 三个版本要一起看：RabbitMQ 版本对 Erlang/Elixir 有最低/最高要求，
  升级 RabbitMQ 时先查官方 compatibility matrix，必要时同步抬 Erlang。
- 编译 OTP 需要 `python3`、`perl`、`autoconf`、`ncurses-devel`、`openssl-devel`；
  旧文件里 `ln -s /usr/bin/python3 /usr/bin/python` 是 OTP 构建必需。
- `mix local.hex` / `local.rebar` 需要网络；失败时不要跳过，否则 `make package` 会失败。
- 运行阶段要保留 `rabbitmq-plugins enable --offline rabbitmq_prometheus` 与配置目录。

## 验证
- `rabbitmq-server` 能启动、`rabbitmqctl status`；tests/test.sh 存在时以其为准。

<!-- oe-app-note:auto:4.4.2/24.03-lts-sp4 -->
## 自动沉淀：4.4.2 / 24.03-lts-sp4

## 升级补充经验
- 官方 `rabbitmq-server-generic-unix-<ver>.tar.xz` 与 `erlang-rpm` 的 `el9` 包对 4.4.x 各小版本格式不变，小版本升级通常只需改 `VERSION`；Erlang 27.3.4.19 可同时满足 4.4.1/4.4.2（OTP 27 家族），无需随小版本抬 Erlang。
- 下载 erlang-rpm 时若用外层 `timeout` 截断会导致 rpm 不完整，`dnf install` 报 `Payload SHA256 ALT digest: BAD`；这是下载被截断而非包损坏，重新完整下载即可，不要改包源。
- 完整 `docker build` 约数分钟（主要耗时在 el9 erlang rpm 依赖与 EPOL 元数据拉取）；构建后 `rabbitmqctl version` 应等于目标版本，`rabbitmq-diagnostics -q ping` 返回 `Ping succeeded` 即运行正常。
<!-- /oe-app-note:auto -->
