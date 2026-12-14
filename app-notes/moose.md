<!-- oe-app-note:auto:2026.09.25/24.03-lts-sp4 -->
## 自动沉淀：2026.09.25 / 24.03-lts-sp4

## MOOSE 版本升级的依赖 pin 来源
- MOOSE release tag 的子模块实际 commit 可从 GitHub git tree（mode 160000）读取，不能沿用旧 tag 的 pin；`petsc`、`libmesh`、`framework/contrib/wasp` 等都会随 release 更新。
- libMesh 的 `contrib/metaphysicl`、`contrib/timpi`、`m4/autoconf-submodule` 需按新 libMesh commit 的 tree 重新取 pin；wasp 的 `TriBITS`/`testframework` 同理。
- PETSc 期望的 SLEPc 版本写在 PETSc 源码 `config/BuildSystem/config/packages/SLEPc.py`（如 PETSc 3.25.4 对应 SLEPc 3.25.1），比凭经验挑 patch 版本可靠。
- 当修复产物只允许返回 Dockerfile 而无 build.sh 时，可在 RUN 中按变量名 sed 覆盖 build.sh 的 `MOOSE_TAG`、依赖 pin 与 VERSION 字面量，避免在 Dockerfile 中引入旧版本字符串。
<!-- /oe-app-note:auto -->
