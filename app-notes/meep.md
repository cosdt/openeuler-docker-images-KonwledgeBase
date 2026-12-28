<!-- oe-app-note:auto:v1.36.0/24.03-lts-sp4 -->
## 自动沉淀：v1.36.0 / 24.03-lts-sp4

meep 的 pymeep 轮子不安装 `meep` CLI 二进制，版本探测必须依赖 `python3 -c "import meep; print(meep.__version__)"`；且 `import meep` 会触发 MPICH 初始化并向 stdout 打印 `Using MPI version ...` 横幅，`meep.__version__` 输出不含 `v` 前缀。因此版本断言需同时规范化 EXPECTED_VERSION 与上报 token（都去除 v/V 前缀）。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:1.37.0/24.03-lts-sp4 -->
## 自动沉淀：1.37.0 / 24.03-lts-sp4

pymeep wheels bundle mpich and load libmpi at import time; `import meep` fails with "cannot load MPI library" unless LD_LIBRARY_PATH includes the pip-installed mpich lib path (/usr/local/lib), which the Dockerfile sets. Running the functional version check therefore requires the image's ENV LD_LIBRARY_PATH. PyPI pymeep 1.37.0 ships cp311 manylinux x86_64 and aarch64 wheels matching openEuler 24.03 SP4 Python 3.11.
<!-- /oe-app-note:auto -->
