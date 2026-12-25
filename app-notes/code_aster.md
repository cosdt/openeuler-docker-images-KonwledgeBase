<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

code_aster 832565d 的 aarch64.patch 包含三类改动：bibfor/wscript 将 aarch64 加入 DEST_CPU 的 -fdefault-*-8 分支（上游构建系统 ARM 适配，判定 unsupported 的依据）、bibc/renum/onmetl.c 增加 _HAVE_METIS 保护（配合 --disable-metis）、新增 bibpyt/pkginfo.py 写入版本 832565d。test.sh 注释仍描述旧版 fake hg shim 与容忍构建失败的行为，维护时需与实际 Dockerfile 同步。
<!-- /oe-app-note:auto -->
