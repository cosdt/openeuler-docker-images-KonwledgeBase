<!-- oe-app-note:auto:1.59.0/24.03-lts-sp4 -->
## 自动沉淀：1.59.0 / 24.03-lts-sp4

1.59.0 上游 docker/Dockerfile 与 docker/entrypoint.sh 与 1.58.0 完全一致，版本相关变化集中在 config/defaults.json（automation 2.3.0，agent-server 仍为 1.73.1）及 config/python-constraints.txt；Dockerfile 中的 AUTOMATION_VERSION 需随 defaults.json 同步。pip 带 constraints 安装 openhands-automation==2.3.0 可在 x86_64 顺利解析并启动，无需额外系统包。
<!-- /oe-app-note:auto -->
