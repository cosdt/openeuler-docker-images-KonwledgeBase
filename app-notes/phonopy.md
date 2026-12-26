<!-- oe-app-note:auto:4.15.0/24.03-lts-sp4 -->
## 自动沉淀：4.15.0 / 24.03-lts-sp4

phonopy is pure-Python; compute backend phonors ships cp310-abi3 manylinux wheels for x86_64 and aarch64, available from the huaweicloud PyPI mirror. Python <3.11 is unsupported from v4.x, openEuler 24.03-lts-sp4 provides python3 3.11.6. `phonopy --version` is invalid; validate with `phonopy -v` or `phonopy.__version__`.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:4.15.1/24.03-lts-sp4 -->
## 自动沉淀：4.15.1 / 24.03-lts-sp4

phonopy 4.15.1 在 pyproject.toml 中新增 `phonors>=0.9.1,<0.10` 上限；通过 huaweicloud PyPI 镜像源码安装时会自动解析到 phonors 0.9.1，无需额外固定版本。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:4.16.0/24.03-lts-sp4 -->
## 自动沉淀：4.16.0 / 24.03-lts-sp4

phonopy 4.16.0 pyproject.toml requires phonors>=0.10.0,<0.11; huaweicloud PyPI mirror provides phonors 0.10.0 cp310-abi3 manylinux wheels for both x86_64 and aarch64, so no extra pinning is needed.
<!-- /oe-app-note:auto -->
