<!-- oe-app-note:auto:1.6.47/24.03-lts-sp4 -->
## 自动沉淀：1.6.47 / 24.03-lts-sp4

- Upstream has no official Dockerfile even at 1.6.47; the memcached.org release tarball builds directly with `./configure && make && make install` and only needs gcc, make, libevent-devel.
- Compile+install takes ~16s on one arch; no aarch64 source/build patch is required (portable C, libevent).
- The base image lacks `nc`; verify runtime with bash `/dev/tcp` or the functional script instead.
- `useradd --system --uid 11211` emits a non-fatal "uid > SYS_UID_MAX" warning; ignore it.
<!-- /oe-app-note:auto -->
