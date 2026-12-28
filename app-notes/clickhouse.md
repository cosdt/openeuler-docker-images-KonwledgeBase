<!-- oe-app-note:auto:26.10.10.3-stable/24.03-lts-sp4 -->
## 自动沉淀：26.10.10.3-stable / 24.03-lts-sp4

## aarch64 CPU 兼容性（新发现，重要）
ClickHouse 官方 aarch64 release 二进制按 ARMv8.3-A 编译：gdb 复现首个 SIGILL 指令为 `ldaprb`（ARMv8.3 RCpc load-acquire），位于 `__xray_init`（启动期 ctor 即执行）。Kunpeng 920（HiSilicon implementer 0x48 / part 0xd01，ARMv8.2-A，/proc/cpuinfo 无 rcpc/lse/sve）上执行 `clickhouse-server`/`clickhouse-client --version` 即 `Illegal instruction`(exit 132)，RPM 的 `%post`（`clickhouse install`）同样崩溃导致 `clickhouse` 用户未创建（后续报 `id: 'clickhouse': no such user`）。该问题在 26.10.4.207 同样存在，属上游二进制与硬件的固有冲突，非本次升级引入。openEuler dnf（OS/EPOL/everything）无 clickhouse 包；上游源码构建强制 Clang 21（cmake/tools.cmake）且需数小时。aarch64 落地需改用针对 ARMv8.2 的源码构建或非官方 ARMv8.2 制品。

## test.sh 版本比较
镜像目录名为 `<ver>-stable`，但二进制 `--version`/`SELECT version()` 输出纯版本号 `<ver>`（不带 `-stable`）。test.sh 必须用 `${EXPECTED_VERSION%-stable}` 归一化后再比较，否则稳定版镜像的版本校验必失败。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:v26.10.2.103-stable/24.03-lts-sp4 -->
## 自动沉淀：v26.10.2.103-stable / 24.03-lts-sp4

ClickHouse 官方 release 的下载路径使用完整 tag（`v<ver>-stable`），而 RPM/制品文件名使用纯版本号 `<ver>`（不带 `v`/`-stable`）。Dockerfile 需同时设 `ARG VERSION=<ver>`（拼制品名）和 `ARG TAG=v<ver>-stable`（拼下载路径）；确定性校验要求目标 tag 字样以字面量出现，`ARG TAG=v<ver>-stable` 即可满足。x86_64 上 RPM `%post` 会正确创建 `clickhouse` 用户，`getent`/`useradd` 兜底为幂等 no-op；该兜底用于覆盖 aarch64 Kunpeng 下 RPM `%post`（`clickhouse install`）触发 Illegal instruction 崩溃导致用户未创建的问题。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.5.8/24.03-lts-sp4 -->
## 自动沉淀：26.11.5.8 / 24.03-lts-sp4

26.11.5.8-stable 仍提供完整的官方 RPM 集（clickhouse-server/common-static/client，x86_64 与 aarch64 均 200），命名模式 clickhouse-{pkg}-${VERSION}.{x86_64|aarch64}.rpm 继续有效；install_candidates 可能只给出单个 arm64 tgz，但二进制 RPM 安装仍是该版本最可靠路径。docker build 自检约 99s（yum install 三包 + 依赖 sudo/shadow/libsemanage 占主导），运行后 /ping 返回 Ok、SELECT version() 返回 26.11.5.8。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.9.22/24.03-lts-sp4 -->
## 自动沉淀：26.11.9.22 / 24.03-lts-sp4

ClickHouse 官方 release 的 .rpm 在 openEuler 24.03-lts-sp4 基础镜像里用 rpm 4.18.2 解析失败（`tag[0]: BAD, tag 100 type 6 offset 0 count 1 len 0`，文件 sha256 与 GitHub 资产一致，非下载损坏，26.10/26.11 各版本均如此）。改用官方 `clickhouse-common-static-<ver>-<amd64|arm64>.tgz` 单二进制：先 `dnf/yum install -y sudo shadow wget`（基础镜像缺 useradd/groupadd，install 需要；entrypoint initdb 需要 wget），再解压并执行 `clickhouse install --user clickhouse --group clickhouse`，它会生成 /usr/bin 下的 server/client 符号链接、/etc/clickhouse-server 配置树和 clickhouse 用户。安装后 /ping 返回 Ok、SELECT version() 为纯版本号。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.8.18/24.03-lts-sp4 -->
## 自动沉淀：26.11.8.18 / 24.03-lts-sp4

## ClickHouse rebuild gotchas (26.11.8.18)

- openEuler 24.03 base `rpm` (4.18.2) cannot parse ClickHouse release RPMs: `rpm -qp clickhouse-server-*.rpm` -> `tag[0]: BAD ... not an rpm package`, while the same base reads repo RPMs fine. Do not switch this app back to RPM install; use the release `.tgz` tarballs.
- `rpm -q --qf '%{VERSION}' clickhouse-server` writes `package clickhouse-server is not installed` to **stdout** (rc=1). A test capturing it as a version string fails misleadingly; validate with a numeric regex or check rc, then fall back to `clickhouse-server --version` (`X.Y.Z.W`).
- aarch64 still blocked by the upstream ARMv8.3-A binary (SIGILL `ldaprb` in `__xray_init` on Kunpeng ARMv8.2): the tarball `doinst.sh` dies at build time. Known-hardware issue covered by compatibility override.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.11.13/24.03-lts-sp4 -->
## 自动沉淀：26.11.11.13 / 24.03-lts-sp4

- 基础镜像 `openeuler:24.03-lts-sp4`（rpm-4.18.2-44）解析 ClickHouse release RPM 会报 `tag[0]: BAD ... not an rpm package`，连旧版本 RPM 也失败（host rpm-4.18.2-34 可正常解析），属 rpm 回归而非版本变化；`rpm2cpio`/`--nosignature` 均无效，不要走 RPM 安装。
- 可靠替代：使用官方 `clickhouse-{common-static,server,client}-<ver>-<arch>.tgz`（arch 为 `amd64`/`arm64`），依次 `tar -xzf` 后执行各自 `install/doinst.sh`；server 的 doinst 会调用 `clickhouse install` 建用户/配置/目录。
- tgz 安装依赖基础镜像缺失的 `findutils`（doinst.sh 用 `find`），缺它会静默不移动二进制并导致 `clickhouse: command not found`；还需 `shadow`（useradd）。
- 官方 tgz 同时提供 server/client/common-static 两架构产物，二进制安装约 50-70s。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.12.3/24.03-lts-sp4 -->
## 自动沉淀：26.11.12.3 / 24.03-lts-sp4

26.11.12.3 属补丁版本，官方 clickhouse-common-static-<ver>-{amd64,arm64}.tgz 与 client tgz 仍全部可用，26.11.9.22 的 tgz + RCPC 补丁安装路径无需改动。重放时注意 Dockerfile 末尾的 `rm -rf ... /tmp/patch_rcpc.py` 由 `;` 连接会在前面 && 链失败时仍执行，调试重跑需先重建 patch 脚本；RUN 内依赖 ARG VERSION，逐条重放须手动 export VERSION，否则会拼出 v-stable/...-amd64.tgz 的 404。本机 yum 装 sudo/shadow/wget 约 2 分钟，245MB 制品下载约 7s，完整 docker build 自检约 2m31s。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.13.2/24.03-lts-sp4 -->
## 自动沉淀：26.11.13.2 / 24.03-lts-sp4

Upstream `docker/server/` at a stable tag uses `Dockerfile.ubuntu` (not `Dockerfile`) and installs via single-binary/deb; it adds no build-time preheat step beyond the single-binary `clickhouse install` path already used here. `docker/server/entrypoint.sh` at the tag is byte-identical to this repo's entrypoint.sh, so no entrypoint change is needed on patch bumps. Helper scripts config.xml/entrypoint.sh carry no version/tag/URL constants. On openEuler 24.03-lts-sp4, `clickhouse install` from the common-static tgz creates the `clickhouse` user (uid/gid 999 on this base) and all dirs; the inline RCPC ldapr patch and the amd64/arm64 tgz URL pattern both remain valid across 26.11.x patch releases.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.15.10/24.03-lts-sp4 -->
## 自动沉淀：26.11.15.10 / 24.03-lts-sp4

Running `docker build --network host` in this environment makes the `yum install sudo shadow wget` step finish in ~13s; without host networking the same step spent ~30min slowly pulling OS/EPOL/debuginfo/source metadata. Upstream `docker/server/Dockerfile.ubuntu` at v26.11.15.10-stable still uses the single-binary `clickhouse install` path and `docker/server/entrypoint.sh` is byte-identical (sha256 1078918...) to this repo's entrypoint.sh, so no helper changes are needed on this patch bump.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.16.15/24.03-lts-sp4 -->
## 自动沉淀：26.11.16.15 / 24.03-lts-sp4

- v26.11.16.15-stable 仍提供 clickhouse-{common-static,server,client}-<ver>-{amd64,arm64}.tgz 全套产物（HTTP 200），旧单二进制安装路径无需改动。
- 上游 docker/server/entrypoint.sh 在该 tag 与本仓库 entrypoint.sh 仍逐字节相同（sha256 1078918...），补丁版本无需同步。
- 上游 Dockerfile.ubuntu 新增的是 wget 重试封装，不是必需的构建预热步骤；openEuler 侧沿用现有 tgz + clickhouse install 即可。
- 本环境 x86_64 从零 docker build 自检约 49s（yum 装 sudo/shadow/wget/patch 约 70s 单步），运行 2s 内 /ping 返回 Ok。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.17.11/24.03-lts-sp4 -->
## 自动沉淀：26.11.17.11 / 24.03-lts-sp4

26.11.17.11 is another patch bump; official clickhouse-common-static-<ver>-{amd64,arm64}.tgz and client tgz all still 200, single-binary tgz + inline RCPC ldapr patch path needs no change. Upstream docker/server/entrypoint.sh at v26.11.17.11-stable remains byte-identical (sha256 1078918...) to repo copy; Dockerfile.ubuntu still uses single-binary install and adds no new build preheat (only a wget retry wrapper). Full `docker build --network host` self-check ~1m25s on x86_64; runtime /ping -> Ok and SELECT version() -> 26.11.17.11.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.18.10/24.03-lts-sp4 -->
## 自动沉淀：26.11.18.10 / 24.03-lts-sp4

For 26.11.x patch bumps the tgz + single-binary `clickhouse install` path stays valid; base openeuler/openeuler:24.03-lts-sp4 already ships `/usr/bin/curl` and `/usr/bin/python3`, so only sudo/shadow/wget/patch need installing. Upstream docker/server/Dockerfile.ubuntu still only adds a wget retry wrapper (no new build preheat). In manual replay, never start `clickhouse-server` as root: it creates root-owned files under /var/log/clickhouse-server and /var/lib/clickhouse, then the real entrypoint (running as clickhouse) fails with access-denied; test via `/entrypoint.sh` directly.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.19.9/24.03-lts-sp4 -->
## 自动沉淀：26.11.19.9 / 24.03-lts-sp4

At v26.11.19.9-stable upstream docker/server/entrypoint.sh is no longer byte-identical to the repo copy: it adds a runtime `raise_resource_limits` (ulimit) helper, which is optional and not needed for build/start, so the existing entrypoint can stay un-synced. The install RUN's trailing cleanup must use `&&` instead of `;`: with `;` the final `rm -rf` returns 0 even when the tgz download/install chain failed, so a plain `docker build` without `--build-arg TARGETARCH` silently produced a broken image (404 on `...-.tgz`) while reporting success.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:27.1.1.1/24.03-lts-sp4 -->
## 自动沉淀：27.1.1.1 / 24.03-lts-sp4

## ClickHouse `-new` 预发布 tag 不可构建（重要）

- 上游把每月候选版先发布为 `v<ver>-new`（仅源码 zip/tar.gz），约在晋升 `-stable` 前 1-2 个月创建。此时 `git ls-remote --tags` 只有 `-new`；`releases/tag/v<ver>-stable` 返回 404；`releases/expanded_assets/v<ver>-new` 仅列 `.tar.gz`/`.zip`；GitHub 与 `packages.clickhouse.com` 上的 `clickhouse-common-static-<ver>-<arch>.tgz` 及 Docker Hub tag 全部 404，直到晋升后才出现。autopilot 的预发布过滤（`alpha;rc;candidate;beta;pre`）不匹配 `-new`，会误把未发布版本排进升级任务。生成前应确认 `v<ver>-stable` 存在（tag 页 200 且 tgz HEAD 200）再使用 `-stable` 下载路径。
- ClickHouse 27.x 源码要求 Clang >= 22（`cmake/tools.cmake` 中 `CLANG_MINIMUM_VERSION 22`，且硬性要求 Clang）；openEuler 24.03-lts-sp4 仓库最高只有 clang 17 / llvm-toolset-18，源码回退在本基础镜像上不可行。任务时点为真实最新稳定版为 `26.11.20.21-stable`。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.21.36/24.03-lts-sp4 -->
## 自动沉淀：26.11.21.36 / 24.03-lts-sp4

At v26.11.21.36-stable the official common-static amd64/arm64 tgz artifacts remain available; upstream Dockerfile.ubuntu still uses the single-binary clickhouse install path, and docker/server/entrypoint.sh differs from the repo copy only by the optional raise_resource_limits() ulimit helper. No build-time changes were needed; full docker build with --network host took about 55s.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.11.22.26/24.03-lts-sp4 -->
## 自动沉淀：26.11.22.26 / 24.03-lts-sp4

At v26.11.22.26-stable the official clickhouse-common-static amd64/arm64 tgz artifacts remain available; single-binary tgz + inline RCPC ldapr patch via aarch64.patch and `clickhouse install` path needs no change. Full docker build --network host with --build-arg TARGETARCH=amd64 passed; runtime /ping -> Ok, SELECT version() -> 26.11.22.26.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.12.1.2964/24.03-lts-sp4 -->
## 自动沉淀：26.12.1.2964 / 24.03-lts-sp4

v26.12.1.2964-stable 仍提供 clickhouse-common-static 的 amd64/arm64 tgz（HTTP 200），单二进制 tgz + aarch64.patch 中 patch_rcpc.py + clickhouse install 路径无需改动；上游 Dockerfile.ubuntu 仍为单二进制安装且无新增构建预热，entrypoint.sh 仍可保持仓库现有版本（上游新增仅为可选的 ulimit/用户网络安全加固）。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.12.3.7/24.03-lts-sp4 -->
## 自动沉淀：26.12.3.7 / 24.03-lts-sp4

26.12.3.7-stable 官方 clickhouse-common-static 的 amd64/arm64 tgz 均可用（HTTP 200）；上游 Dockerfile.ubuntu 仍为单二进制安装且无新增构建预热，entrypoint.sh 仅新增可选的 ulimit 辅助函数，现有辅助文件无需改动。整份 docker build --network host 自检通过，clickhouse install 步骤约 8.5s。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.12.4.14/24.03-lts-sp4 -->
## 自动沉淀：26.12.4.14 / 24.03-lts-sp4

若失败运行仅有 aarch64 evidence 且 x86_64 无报告，可先查 runner 日志确认是否败在 Set up tooling / Enforce native runner preflight（exit 2 为 runner 资源或能力检查失败，非 Dockerfile 问题）。ClickHouse 安装 RUN 建议用 `${TARGETARCH:-$(uname -m)}` 推导 BUILDARCH（兼容不注入 TARGETARCH 的构建器），并给 curl 加 `--retry 3 --retry-delay 2` 抵御 GitHub release 瞬时下载失败。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.12.5.12/24.03-lts-sp4 -->
## 自动沉淀：26.12.5.12 / 24.03-lts-sp4

At v26.12.5.12-stable both amd64/arm64 clickhouse-common-static tgz remain available; single-binary tgz + aarch64.patch RCPC ldapr patch + clickhouse install path still valid, no new upstream build steps. Manual replay on x86_64: yum install ~35s, 221MB tgz download ~6s, install ~few s; /ping Ok and SELECT version() -> 26.12.5.12.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.12.6.9/24.03-lts-sp4 -->
## 自动沉淀：26.12.6.9 / 24.03-lts-sp4

v26.12.6.9-stable 官方 clickhouse-common-static 的 amd64/arm64 tgz 均可用（HTTP 200），单二进制 tgz + aarch64.patch RCPC 修复 + clickhouse install 路径无需改动；上游 Dockerfile.ubuntu 仍为单二进制安装且无新增预热。x86_64 容器逐条重放一次通过，/ping -> Ok，SELECT version() -> 26.12.6.9。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.12.7.8/24.03-lts-sp4 -->
## 自动沉淀：26.12.7.8 / 24.03-lts-sp4

At v26.12.7.8-stable both amd64/arm64 clickhouse-common-static tgz remain available. Upstream docker/server/entrypoint.sh now adds optional runtime password/network listen hardening; the existing entrypoint remains compatible and no build step is needed. In this runner the base image's dnf metadata download from repo.openeuler.org stalled on large EPOL/debuginfo/source metadata during replay; disabling unused repos for the package-install verification step worked, while the Dockerfile itself needs no change.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.12.9.19/24.03-lts-sp4 -->
## 自动沉淀：26.12.9.19 / 24.03-lts-sp4

At v26.12.9.19-stable the official clickhouse-common-static amd64/arm64 tgz remain available and upstream Dockerfile.ubuntu still uses the single-binary clickhouse install path with no new build preheat. Upstream docker/server/entrypoint.sh now adds further optional runtime user/network hardening; the existing repo entrypoint remains compatible and carries no version/tag/URL constants. x86_64 replay and full docker build --network host --build-arg TARGETARCH=amd64 passed; /ping -> Ok, SELECT version() -> 26.12.9.19.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:26.12.10.4/24.03-lts-sp4 -->
## 自动沉淀：26.12.10.4 / 24.03-lts-sp4

At v26.12.10.4-stable official common-static amd64/arm64 tgz remain available (HTTP 200), upstream Dockerfile.ubuntu still uses single-binary install with no new build preheat, and existing aarch64.patch/config.xml/entrypoint.sh need no changes.
<!-- /oe-app-note:auto -->
