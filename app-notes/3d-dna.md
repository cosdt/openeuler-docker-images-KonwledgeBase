<!-- oe-app-note:auto:201008/24.03-lts-sp4 -->
## 自动沉淀：201008 / 24.03-lts-sp4

openEuler 24.03-LTS-SP4 的 dnf 仓库未提供 lastz 包，需源码构建；LastZ 1.04.22 的 GitHub tag tarball sha256 为 4c829603ba4aed7ddf64255b528cd88850e4557382fca29580d3576c25c5054a，可用 make -f Makefile.warnings lastz 避免 -Werror 导致的新编译器构建失败。
<!-- /oe-app-note:auto -->
