<!-- oe-app-note:auto:1.2.7/24.03-lts-sp4 -->
## 自动沉淀：1.2.7 / 24.03-lts-sp4

v1.2.7 在 sp4 上用 `make ... C_PLATFORM=-pthread` 覆盖 Makefile 内置的 `-static -pthread`（不 sed 修改文件），因此 checkout 保持干净，`git describe --tags` 返回 `v1.2.7`，`vina --version` 首行为 `AutoDock Vina v1.2.7`，不带 `-mod`；test.sh 中关于 `-mod` 的注释只对 sp3 的 sed 流程成立，sp4 下为无害的无操作。上游 `example/basic_docking/solution/1iep_receptor.box.txt` 内含 center/size，可直接作为 `--config`，且该 example 目录为仓库内容而非 submodule，git clone 后即可用。
<!-- /oe-app-note:auto -->
