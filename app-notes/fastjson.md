<!-- oe-app-note:auto:2.0.67/24.03-lts-sp4 -->
## 自动沉淀：2.0.67 / 24.03-lts-sp4

fastjson2 2.0.67 在 Maven Central 可正常解析（含 fastjson2-parent 2.0.67）；pom.xml.template 使用 ${FAST_JSON_VERSION} 占位符，升级只需改 Dockerfile 的 VERSION，无需改辅助文件。运行时 exec-maven-plugin 会首次下载插件依赖，需网络可用。
<!-- /oe-app-note:auto -->
