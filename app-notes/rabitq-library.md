<!-- oe-app-note:auto:0.9.0/24.03-lts-sp4 -->
## 自动沉淀：0.9.0 / 24.03-lts-sp4

RaBitQ-Library 是 C++ 头文件库（核心/FastScan 等为 header-only，位于 include/rabitqlib/），旧 Dockerfile 的交付物就是 `git clone + checkout v${VERSION} + cp -r include /usr/local/include/rabitq`，v0.7.x→v0.9.0 头文件目录结构未变，升级只需改版本号；`install_candidates` 里的 cp311 manylinux wheel 是 Python 绑定（rabitqlib），不提供 C++ 头文件，故 C++ 头文件交付需走源码 clone 而非 wheel。构建时 openEuler 的 `[update-source]` 仓库元数据 404 会导致 dnf 卡住，需 `skip_if_unavailable=True`（harness 已注入，勿在 Dockerfile 里改仓库配置）。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:0.10.0/24.03-lts-sp4 -->
## 自动沉淀：0.10.0 / 24.03-lts-sp4

For v0.10.0 the upstream tag `v0.10.0` points to commit 4631e87 (tag is only exposed via direct ref lookup, not obvious in a sorted tag listing). The C++ headers still live under `include/rabitqlib/` with the same top-level layout as 0.9.0, so the header-copy delivery is still valid. The manylinux wheel in install_candidates is the Python binding only and must not replace header delivery for this image.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:0.10.1/24.03-lts-sp4 -->
## 自动沉淀：0.10.1 / 24.03-lts-sp4

Upstream tag v0.10.1 (commit 68724b3) still ships header-only include/rabitqlib; dnf install git may take >2 minutes on first metadata fetch, allow generous timeout.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:0.11.0/24.03-lts-sp4 -->
## 自动沉淀：0.11.0 / 24.03-lts-sp4

v0.11.0 tag resolves to commit cf4dc61; include/rabitqlib layout is unchanged (new index/ivf_ssd_index.hpp and vendored third/ are still under include/). The Dockerfile remains a git clone + checkout + cp -r include delivery, no ARM-specific source patch needed.
<!-- /oe-app-note:auto -->
