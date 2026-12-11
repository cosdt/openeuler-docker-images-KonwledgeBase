<!-- oe-app-note:auto:3.17.0/24.03-lts-sp4 -->
## 自动沉淀：3.17.0 / 24.03-lts-sp4

Prometheus 官方 release tar.gz 只含 prometheus/promtool/prometheus.yml/LICENSE/NOTICE，不含 console_libraries 与 consoles 目录，旧 Dockerfile 里的 ln -s 指向的 /usr/share/prometheus 下对应目录为空，属既有行为。升级仅需改 VERSION，如无版本专属构建变化可复用 binary 下载路径。
<!-- /oe-app-note:auto -->
