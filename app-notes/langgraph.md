<!-- oe-app-note:auto:1.2.25/24.03-lts-sp4 -->
## 自动沉淀：1.2.25 / 24.03-lts-sp4

pip 安装类应用升级到刚发布的新版本时，国内镜像（tuna/aliyun）可能尚未同步新版本导致 No matching distribution found；应优先使用官方 https://pypi.org/simple 作为索引，不要依赖镜像回退。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:1.3.2/24.03-lts-sp4 -->
## 自动沉淀：1.3.2 / 24.03-lts-sp4

langgraph 1.3.2 drops the `langgraph.__version__` attribute; use `importlib.metadata.version('langgraph')` for version checks (tests/test.sh already does this). Python >=3.11 is required and openEuler 24.03-SP4's python3.11 satisfies it. The langgraph-sdk lower bound changes between patch releases, so rely on pip resolution rather than pinning it manually.
<!-- /oe-app-note:auto -->
