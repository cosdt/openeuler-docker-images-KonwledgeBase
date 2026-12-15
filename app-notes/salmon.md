<!-- oe-app-note:auto:2.13.0/24.03-lts-sp4 -->
## 自动沉淀：2.13.0 / 24.03-lts-sp4

- salmon 2.x 使用 cargo-dist 发布单一可执行文件，release 资产名为 `salmon-cli-<arch>-unknown-linux-gnu.tar.xz`，同时提供 `.sha256`；Linux 双架构（x86_64/aarch64）均有预编译包，可直接下载安装，无需源码编译。
- `.sha256` 文件内容是 `hash *<filename>` 相对名，校验前必须先 `cd` 到 tar 包所在目录，否则 `sha256sum -c` 找不到文件。
- 二进制内 `#[command(name = "salmon", version)]`，故 `salmon --version` 精确输出 `salmon <workspace version>`（如 `salmon 2.13.0`），测试可直接断言该字符串；tar 包内目录为 `salmon-cli-<arch>-unknown-linux-gnu/`，含 `salmon` 二进制与 `LICENSE`。
<!-- /oe-app-note:auto -->
