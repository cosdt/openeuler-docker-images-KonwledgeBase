<!-- oe-app-note:auto:1.2.7/24.03-lts-sp4 -->
## 自动沉淀：1.2.7 / 24.03-lts-sp4

补充可复用信息：上游 v1.2.7 release 直接提供 vina/vina_split 的 linux_aarch64 与 linux_x86_64 预编译产物，可作为源码构建失败时的回退。openEuler 24.03-LTS-SP4 everything 仓库提供 boost-devel 1.83.0、swig 4.1.1、python3-devel 3.11.6、python3-numpy 1.24.3；Python 绑定走 SWIG，Extension 仅显式链接 boost_thread/serialization/filesystem/program_options，未依赖 boost-python3。sp4 未 sed Makefile，git describe 返回干净的 v1.2.7，test.sh 中 -mod 处理分支为 sp3 遗留但无害。
<!-- /oe-app-note:auto -->
