<!-- oe-app-note:auto:10.2.2/24.03-lts-sp4 -->
## 自动沉淀：10.2.2 / 24.03-lts-sp4

10.2.2 默认 CMake 构建（含 BUILD_REGRESSION_TESTING=ON/BUILD_TESTING=ON）在 openEuler 24.03-lts-sp4 GCC 12.3.1 下使用原有最小依赖即可成功编译安装，无需启用 ENABLE_URTEST，也无需额外官方 Dockerfile 中的可选依赖；配置模板 remap.config.default 未变，records.yaml 新增的 parent_proxy.consistent_hash_algorithm 为可选默认项。
<!-- /oe-app-note:auto -->
