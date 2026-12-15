<!-- oe-app-note:auto:3.3.8/24.03-lts-sp4 -->
## 自动沉淀：3.3.8 / 24.03-lts-sp4

该镜像的 Dubbo 版本不是写死在下载地址里，而是由 `ARG VERSION` -> `ENV DUBBO_VERSION` -> `pom.xml.template` 的 `${DUBBO_VERSION}` 在运行期 envsubst 注入，因此升级通常只需改 `ARG VERSION`。注意 quickstart 自带的 `pom.xml` 不会被 Dockerfile 里的 `rm -f pom.xml` 删除（该命令在 /home 执行），实际是 entrypoint 用模板覆盖，属既有行为。重要坑：当目标版本只在 git 打了 tag 但未发布到 Maven Central 时（例如 3.3.8，`dubbo-bom:3.3.8` 在 Central/Aliyun/Apache 仓库均为 404），运行期 `./mvnw` 会因无法解析 BOM 而失败；遇到此类版本需先确认制品已发布，否则只能改为源码构建并 install 到本地 Maven 仓库。
<!-- /oe-app-note:auto -->
