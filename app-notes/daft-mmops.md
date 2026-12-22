<!-- oe-app-note:auto:f228e85/24.03-lts-sp4 -->
## 自动沉淀：f228e85 / 24.03-lts-sp4

新版本引入 PyO3 Rust 扩展，源码 wheel 构建需要 Rust 工具链（edition 2024），builder 阶段用 dnf 安装 `rust cargo` 即可，openEuler 24.03-lts-sp4 提供 1.96.0；setuptools-rust 由 pip 构建隔离从 PyPI 获取。运行阶段验证需检查 `mmops._pyo3.hello`，避免扩展未编译时仅导入 mmops 仍成功而漏检。
<!-- /oe-app-note:auto -->
