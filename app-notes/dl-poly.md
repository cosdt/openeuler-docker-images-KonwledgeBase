<!-- oe-app-note:auto:5.1.0/24.03-lts-sp4 -->
## 自动沉淀：5.1.0 / 24.03-lts-sp4

DL_POLY 5.1.0 采用源码构建时应以上游 tag tarball 的 SHA256 作为构建源锚点，本版本实测 sha256=6a916dfb854a859b1efa415d2f216a723748fdf0c5af4ecb0c14121fbd34cb16；产物固定为 build/bin/DLPOLY.Z。当前 fallback 测试脚本只校验 os-release 与 rpm 包数量，无法反映 DLPOLY 真实功能，后续宜在镜像内增加 DLPOLY.Z 存在且可执行以及最小 CONTROL/CONFIG/FIELD 算例断言（本阶段不修改测试脚本）。
<!-- /oe-app-note:auto -->
