<!-- oe-app-note:auto:2.17.0/24.03-lts-sp4 -->
## 自动沉淀：2.17.0 / 24.03-lts-sp4

For kvrocks v2.17.0, the upstream CMake configuration requires GCC >= 11 (or Clang >= 12). openEuler 24.03's gcc 12.3.1 builds it successfully with the existing dependency set, and the version reported at runtime is verified via `redis-cli INFO server` (`kvrocks_version`).
<!-- /oe-app-note:auto -->
