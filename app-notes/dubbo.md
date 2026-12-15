<!-- oe-app-note:auto:3.3.8/24.03-lts-sp4 -->
## 自动沉淀：3.3.8 / 24.03-lts-sp4

从零 `docker build` 已完整跑通（约 11 分钟），dnf 的 Maven 3.6.3 足以构建所选 dubbo 模块（约 2.5 分钟、75 个 jar）。注意 `pom.xml.template` 必须把 `io.netty:netty-bom:4.2.15.Final` 放在 `dependencyManagement` 最前面；只调整 dubbo-bom 与 spring-boot-dependencies 的先后顺序并不能覆盖 Netty 版本。
<!-- /oe-app-note:auto -->

## Dubbo 3.3.8 Triple 依赖 Netty 4.2.x（实测，2026-12-15）

- Dubbo 3.3.8 的 Triple 路径会加载 `io.netty.handler.codec.http2.Http2StreamChannelOption`，该 class 只在 Netty 4.2.x 存在；而 quickstart 的 `pom.xml.template` 先导入 `spring-boot-dependencies:3.2.3`（netty 4.1.107）再导入 `dubbo-bom`，Maven BOM 先声明优先，运行时实际用的是 4.1.107。
- 后果：quickstart 自带 `@DubboReference` Consumer 拉取元数据时报 `NoClassDefFoundError: ...Http2StreamChannelOption` → `No provider available` → Spring 上下文启动失败（`Application run failed`）并注销刚导出的服务 → 之后 `test.sh` 的 60 次探测全部 `HttpStatusException: Invoker not found`。同一份 `tests/test.sh` 在 3.3.7 镜像的 CI 里是通过的，不是脚本/尾斜杠问题。
- 处理：在镜像目录的 `pom.xml.template` 里让 Dubbo 的 netty 版本生效——把 `dubbo-bom` 的 import 移到 `spring-boot-dependencies` 之前，或在 properties 固定 `<netty.version>4.2.15.Final</netty.version>`，或在 dependencyManagement 最前面显式导入 `io.netty:netty-bom:4.2.15.Final`。
