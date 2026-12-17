<!-- oe-app-note:auto:11.1.4/24.03-lts-sp4 -->
## 自动沉淀：11.1.4 / 24.03-lts-sp4

- 当 `download.qemu.org` 尚无目标 tag 的 release 归档（仅 git tag 已创建）时，改用 `https://github.com/qemu/qemu/archive/refs/tags/v${VERSION}.tar.gz`（解压目录为 `qemu-${VERSION}`）。
- GitHub tag 归档不内置 QEMU 的 wrap-git 子项目，构建期必须安装 `git`，否则 `./configure` 在 `keycodemapdb` 处报 "Git program not found"；装 git 后 meson 会自动从 gitlab.com 拉取 keycodemapdb / berkeley-softfloat-3 / berkeley-testfloat-3。
- 默认 `./configure` 为全目标构建（34 linux-user + 30 softmmu，约 6451 个 ninja 目标），16 核下 `make -j`（经 Makefile 转成 ninja 的 nproc+2 并行度）约 4~5 分钟。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:11.2.0/24.03-lts-sp4 -->
## 自动沉淀：11.2.0 / 24.03-lts-sp4

QEMU 11.2.0 起 configure 要求 Python >= 3.12；openEuler 24.03-lts-sp4 仓库（OS/update/EPOL）仅有 python3 3.11.6，需从源码构建 CPython 3.12.x。安装前缀必须用独立路径（如 /opt/python3.12）并 `./configure --python=/opt/python3.12/bin/python3`，不要装到 /usr/local，否则 /usr/local/bin/python3 会遮蔽系统 3.11，导致 /usr/bin/gdbus-codegen（`#!/usr/bin/env python3`，依赖 distutils）在 3.12 下报 `No module named 'distutils'`。CPython 构建需额外安装 openssl-devel libffi-devel bzip2-devel xz-devel sqlite-devel readline-devel expat-devel gdbm-devel。
<!-- /oe-app-note:auto -->
