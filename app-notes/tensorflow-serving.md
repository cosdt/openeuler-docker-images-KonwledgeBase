<!-- oe-app-note:auto:2.22.0/24.03-lts-sp4 -->
## 自动沉淀：2.22.0 / 24.03-lts-sp4

TF Serving 在未挂载任何模型时不会打开 8500/8501 端口，默认启动容器的 HEALTHCHECK 不能探测 REST 端口，否则运行期健康探针必然超时；应使用进程存活检查（entrypoint exec 后服务为 PID 1，可用 kill -0 1）。aarch64 源码构建首次加载需要拉取大量外部仓库（含 boost 递归 git submodule），偶发加载阶段网络失败时可在 Dockerfile 中对 bazel build 做有界重试并仅针对 loading/fetch/网络错误重试。
<!-- /oe-app-note:auto -->
