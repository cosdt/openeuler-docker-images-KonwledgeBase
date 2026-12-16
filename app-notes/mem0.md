<!-- oe-app-note:auto:3.3.1/24.03-lts-sp4 -->
## 自动沉淀：3.3.1 / 24.03-lts-sp4

mem0 上游采用 monorepo：release tag 形如 ts-vX.Y.Z 时仅保证 TypeScript SDK 版本为 X.Y.Z，Python mem0ai 包版本可能不同（如 ts-v3.3.1 对应 Python 2.2.1）。升级时需先核对 tag 下 pyproject.toml 的 version，并可用固定 tag 的 GitHub tarball 通过 PEP 508 直接 URL 安装源码，避免误装不存在的 PyPI 版本。
<!-- /oe-app-note:auto -->
