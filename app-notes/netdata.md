<!-- oe-app-note:auto:2.13.0/24.03-lts-sp4 -->
## 自动沉淀：2.13.0 / 24.03-lts-sp4

- netdata 发布双架构静态自解压安装器 `netdata-{x86_64,aarch64}-v<ver>.gz.run`（约 314MB），无需源码编译，用 `yes | <run> -- --install-prefix=... --dont-start-it --dont-wait --non-interactive --no-updates --disable-telemetry` 安装即可。
- openEuler 24.03 基础镜像已含 shadow-utils/findutils 所需命令，`dnf install -y shadow-utils findutils` 可直接通过。
- v2.13.0 起 `netdata --help` 不再被识别（仅 `-h`），会打印用法但退出码为 1；若希望 CMD 冒烟测试返回 0 需改用 `-h`。
- 安装器体积大（~314MB），下载+安装约 60s。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.13.2/24.03-lts-sp4 -->
## 自动沉淀：2.13.2 / 24.03-lts-sp4

- netdata 的 GitHub tag 可能先于 release 发布：v2.13.2 tag 存在但 `/releases/expanded_assets/v2.13.2` 只有 Source code，没有 `netdata-{x86_64,aarch64}-v*.gz.run`，此时需改为源码构建。
- 源码构建不要用 GitHub archive tarball：它不含 submodule 内容（`src/aclk/aclk-schemas`、`src/collectors/debugfs.plugin/libsensors/vendored`），会导致 CMake 找不到 `vendored/lib/access.c`；改用 `git clone --depth 1 --branch v<ver> --recurse-submodules --shallow-submodules`。
- 源码构建需 `cmake make gcc gcc-c++ pkgconfig git patch flex bison` 以及 libcurl/zlib/libuuid/openssl/pcre2/libuv/json-c/libyaml/lz4/libzstd/libmnl/systemd/elfutils/snappy/brotli 的 devel 包。
- openEuler 24.03 的 `protobuf-devel-25.1` 打包损坏（引用不存在的 `/usr/lib64/libprotobuf-lite.so.25.1.0`），不要加 `--use-system-protobuf`，用默认 bundled protobuf/abseil。
- netdata 2.13.x 的 `src/go/go.mod` 要求 go 1.27，openEuler 仓库只有 1.24；installer 会自动下载 Go 1.27.3 到 `/usr/local/go`，构建完成后可删除。x86_64 16 核源码完整构建安装约 7 分钟。
- 源码 installer 用 `--install-prefix /opt` 装到 `/opt/netdata/usr/sbin/netdata`（不是静态包的 `bin/netdata`），可建 `ln -s ../usr/sbin/netdata /opt/netdata/bin/netdata` 保持旧 CMD 路径兼容。
- 建议禁用 `--disable-plugin-dem --disable-plugin-otel --disable-plugin-netflow --disable-plugin-ibm --disable-plugin-statsd --disable-ebpf` 以避开 DEM runtime/Rust/非必需 Go 组件；go.d.plugin 仍可正常构建。
<!-- /oe-app-note:auto -->
