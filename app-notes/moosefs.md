<!-- oe-app-note:auto:4.59.3/24.03-lts-sp4 -->
## 自动沉淀：4.59.3 / 24.03-lts-sp4

MooseFS 4.59.3 的 Makefile.in/aclocal.m4 由 automake 1.20 生成；openEuler 24.03-LTS-SP4 自带 automake/aclocal 1.16.5，需同时为 /usr/bin/automake-1.20 与 /usr/bin/aclocal-1.20 建软链，否则 make 尝试自动重生成构建文件时会因找不到 1.20 失败（autoreconf 回退路径还缺 libtoolize）。linux_build.sh 仍为只编译不安装，产物位于 /moosefs/<module>/。
<!-- /oe-app-note:auto -->
