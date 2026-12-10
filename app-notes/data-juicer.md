<!-- oe-app-note:auto:1.6.4/24.03-lts-sp4 -->
## 自动沉淀：1.6.4 / 24.03-lts-sp4

- data-juicer 的基础包（不含 `[all]` extras）可直接 `pip3 install py-data-juicer==<ver>` 安装，仅需 python3-pip/python3-devel/gcc-c++/make，无需 CUDA/torch 等重型系统依赖。
- 新版基础依赖会随版本上调（如 1.6.4 的 `datasets>=4.7.0`、`fsspec>=2026.1.0`），升级前先确认 PyPI 已有对应版本；清华镜像常滞后于官方，保留 pypi.org 回退很重要。
- 安装后可用 `python3 -c "import data_juicer; print(data_juicer.__version__)"` 和 `dj-process --help` 做快速功能校验。
<!-- /oe-app-note:auto -->
