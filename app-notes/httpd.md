<!-- oe-app-note:auto:2.4.71/24.03-lts-sp4 -->
## 自动沉淀：2.4.71 / 24.03-lts-sp4

- httpd 2.4.71 仍可用 openEuler 的 `pcre-devel`(PCRE 8.x)，无需 `pcre2-devel`，依赖集 `autoconf make gcc apr apr-devel apr-util-devel pcre-devel` 即可，plain `./configure --prefix=/usr/local/apache2` 构建通过。
- 依赖装好后 `make -j$(nproc)` 全量编译约 45s；`archive.apache.org` 上 2.4.71 tarball 可用，无需换源。
- 仅当 yum/dnf 被中途 kill 时可能遗留 `/var/cache/dnf/download_lock.pid` 导致后续 dnf 无限等待，清理 `*.pid` 后可恢复。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.4.72/24.03-lts-sp4 -->
## 自动沉淀：2.4.72 / 24.03-lts-sp4

2.4.72/24.03-lts-sp4 的 Dockerfile 与 2.4.71 完全一致，仅 ARG VERSION 变化，沿用 autoconf make gcc apr apr-devel apr-util-devel pcre-devel 依赖即可；https://archive.apache.org/dist/httpd/httpd-2.4.72.tar.gz 返回 200。`sed '/^DocumentRoot/a\ ... \n \' 追加 Directory 块时 GNU sed 会把 \n 展开为换行，生成配置有效（多出空白行无害）。该 tarball 未做 sha256/签名校验，属可加固项而非缺陷。
<!-- /oe-app-note:auto -->
