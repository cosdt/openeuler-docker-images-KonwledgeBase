<!-- oe-app-note:auto:1.2.25/24.03-lts-sp4 -->
## 自动沉淀：1.2.25 / 24.03-lts-sp4

pip 安装类应用升级到刚发布的新版本时，国内镜像（tuna/aliyun）可能尚未同步新版本导致 No matching distribution found；应优先使用官方 https://pypi.org/simple 作为索引，不要依赖镜像回退。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:1.3.2/24.03-lts-sp4 -->
## 自动沉淀：1.3.2 / 24.03-lts-sp4

langgraph 1.3.2 drops the `langgraph.__version__` attribute; use `importlib.metadata.version('langgraph')` for version checks (tests/test.sh already does this). Python >=3.11 is required and openEuler 24.03-SP4's python3.11 satisfies it. The langgraph-sdk lower bound changes between patch releases, so rely on pip resolution rather than pinning it manually.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:1.3.3/24.03-lts-sp4 -->
## 自动沉淀：1.3.3 / 24.03-lts-sp4

langgraph 1.3.3 仍发布纯 Python wheel（py3-none-any），aarch64 无需任何源码补丁；openEuler 24.03-SP4 的 python3-pip 对应 Python 3.11.6，满足上游 requires-python>=3.11。1.3.3 依赖下限升到 langchain-core>=1.4.7、langgraph-checkpoint>=4.3.0、langgraph-sdk>=0.4.16、langgraph-prebuilt>=1.1.3，交给 pip 解析即可正常完成。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:1.3.4/24.03-lts-sp4 -->
## 自动沉淀：1.3.4 / 24.03-lts-sp4

langgraph 1.3.4 仍为纯 Python 包，pip 从 PyPI 解析依赖即可完成安装（解析到 langchain-core 1.9.5、langgraph-checkpoint 4.4.1、langgraph-sdk 0.4.17、langgraph-prebuilt 1.1.3），无需源码补丁或额外系统依赖。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:1.3.5/24.03-lts-sp4 -->
## 自动沉淀：1.3.5 / 24.03-lts-sp4

langgraph 1.3.5 still ships pure Python wheel; dependency lower bound langgraph-prebuilt raised to >=1.2.0 (resolves 1.2.0), rest unchanged; pip resolution from pypi.org works directly on x86_64.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:1.3.6/24.03-lts-sp4 -->
## 自动沉淀：1.3.6 / 24.03-lts-sp4

langgraph 1.3.6 仍发布纯 Python wheel（py3-none-any），在 x86_64 上通过 pypi.org 解析到 langchain-core 1.9.6、langgraph-checkpoint 4.4.2、langgraph-prebuilt 1.2.0、langgraph-sdk 0.4.17，无需架构相关补丁或额外系统依赖。
<!-- /oe-app-note:auto -->
