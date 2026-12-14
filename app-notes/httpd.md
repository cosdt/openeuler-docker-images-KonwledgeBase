<!-- oe-app-note:auto:2.4.71/24.03-lts-sp4 -->
## 自动沉淀：2.4.71 / 24.03-lts-sp4

- httpd 2.4.71 仍可用 openEuler 的 `pcre-devel`(PCRE 8.x)，无需 `pcre2-devel`，依赖集 `autoconf make gcc apr apr-devel apr-util-devel pcre-devel` 即可，plain `./configure --prefix=/usr/local/apache2` 构建通过。
- 依赖装好后 `make -j$(nproc)` 全量编译约 45s；`archive.apache.org` 上 2.4.71 tarball 可用，无需换源。
- 仅当 yum/dnf 被中途 kill 时可能遗留 `/var/cache/dnf/download_lock.pid` 导致后续 dnf 无限等待，清理 `*.pid` 后可恢复。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.4.72/24.03-lts-sp4 -->
## 自动沉淀：2.4.72 / 24.03-lts-sp4

httpd 2.4.72 无 ARM 源码级修改可提取：Dockerfile 内联 sed 仅修改安装后的 httpd.conf（运行时配置），不触及上游源码树，故 aarch64_patch 为 null。test_version 通过 `httpd -v` 输出中的 `Apache/2.4.72` 匹配，`/` 会被测试脚本拆分为独立 token，版本断言可稳定通过。
<!-- /oe-app-note:auto -->
