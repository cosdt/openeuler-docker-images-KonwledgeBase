<!-- oe-app-note:auto:3.3.8/24.03-lts-sp4 -->
## 自动沉淀：3.3.8 / 24.03-lts-sp4

## 源码构建兜底经验（3.3.8）

当目标版本 tag 存在但 Maven Central 无对应 `dubbo-bom` 时，运行期 `./mvnw` 必然 404 失败，必须在构建期落地本地仓库：

- 只装 quickstart 真正需要的模块即可，比全量构建快很多：`-pl dubbo-distribution/dubbo-bom,dubbo-dependencies-bom,dubbo-spring-boot-project/dubbo-spring-boot-starters/{dubbo-spring-boot-starter,dubbo-nacos-spring-boot-starter,dubbo-zookeeper-curator5-spring-boot-starter} -am`，实测约 3 分钟、产出 75 个 dubbo jar。
- 关闭无关检查避免 openEuler 上额外的插件/依赖失败：`-DskipTests -Dmaven.test.skip=true -Dcheckstyle.skip=true -Drat.skip=true -Dspotless.check.skip=true -Dmaven.javadoc.skip=true -Djacoco.skip=true`。
- 构建过程会因缺 `git` 打印一些 `exec` 的 `[ERROR] Cannot run program "git"`，属于非致命日志，不影响构建成功。
- 坑：dnf 安装 `maven`（3.6.3）会硬依赖 `java-1.8.0-devel`，把默认 `java` 切成 1.8，导致测试的 `java -version` 17 断言失败；必须 `ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk` 并把其 bin 前置到 PATH（`mvn`/`mvnw` 都认 JAVA_HOME）。
<!-- /oe-app-note:auto -->

## Dubbo 3.3.8 Triple 依赖 Netty 4.2.x（实测，2026-12-15）

- Dubbo 3.3.8 的 Triple 路径会加载 `io.netty.handler.codec.http2.Http2StreamChannelOption`，该 class 只在 Netty 4.2.x 存在；而 quickstart 的 `pom.xml.template` 先导入 `spring-boot-dependencies:3.2.3`（netty 4.1.107）再导入 `dubbo-bom`，Maven BOM 先声明优先，运行时实际用的是 4.1.107。
- 后果：quickstart 自带 `@DubboReference` Consumer 拉取元数据时报 `NoClassDefFoundError: ...Http2StreamChannelOption` → `No provider available` → Spring 上下文启动失败（`Application run failed`）并注销刚导出的服务 → 之后 `test.sh` 的 60 次探测全部 `HttpStatusException: Invoker not found`。同一份 `tests/test.sh` 在 3.3.7 镜像的 CI 里是通过的，不是脚本/尾斜杠问题。
- 处理：在镜像目录的 `pom.xml.template` 里让 Dubbo 的 netty 版本生效——把 `dubbo-bom` 的 import 移到 `spring-boot-dependencies` 之前，或在 properties 固定 `<netty.version>4.2.15.Final</netty.version>`，或在 dependencyManagement 最前面显式导入 `io.netty:netty-bom:4.2.15.Final`。
