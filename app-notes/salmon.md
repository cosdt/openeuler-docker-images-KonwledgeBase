<!-- oe-app-note:auto:2.13.0/24.03-lts-sp4 -->
## 自动沉淀：2.13.0 / 24.03-lts-sp4

- 该镜像构建完全依赖网络：`dnf install xz`(源很慢时可达 100s+) 与 GitHub release 资产下载。失败运行中出现过 x86_64 evidence 完全缺失（job 未产出报告）但 aarch64 通过的情况，通常不是 Dockerfile 缺陷；发布前可用 `--setopt=retries=5 --setopt=timeout=120` 和 `curl --retry-all-errors` 降低偶发网络失败概率。
- 最终运行阶段不安装任何包，其 `autopilot: refresh dnf metadata` RUN 只是 harness 注入的空操作层（约 8MB），不影响功能。
<!-- /oe-app-note:auto -->
