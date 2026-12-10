<!-- oe-app-note:auto:6bd16fc/24.03-lts-sp4 -->
## 自动沉淀：6bd16fc / 24.03-lts-sp4

milc_qcd 的目标 commit（含 PR head，如 #101 的 6bd16fc）通常都是 develop 分支的祖先提交，用全量 git clone + git checkout <sha> 即可到达，无需显式 fetch refs/pull/*；commit 级固定版本必须用全量 clone（--depth 1 会缺非分支 SHA 导致 checkout 失败）。构建只需 dnf 的 gcc gcc-c++ cmake openmpi-devel make git，编译约 1-2 分钟，无 QUDA/GPU 依赖；su3_rhmd_hisq 目标与 -DMPP=ON -DOMP=ON -DSUBDIR=ks_imp_rhmc -DPRECISION=2 参数跨版本稳定。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:786ba79/24.03-lts-sp4 -->
## 自动沉淀：786ba79 / 24.03-lts-sp4

上游合并 CMake 特性分支后，各应用目录已新增 CMakeLists.txt 并提供 README_CMAKE.md，但 su3_rhmd_hisq 的 CMake 目标名与 -DMPP=ON -DOMP=ON -DSUBDIR=ks_imp_rhmc -DPRECISION=2 参数仍不变，构建依赖也无新增；目标 SHA 位于 develop 主干时全量 clone + checkout 即可，无需 fetch PR refs。
<!-- /oe-app-note:auto -->
