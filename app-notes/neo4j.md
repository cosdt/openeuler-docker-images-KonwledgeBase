<!-- oe-app-note:auto:2026.11.0/24.03-lts-sp4 -->
## 自动沉淀：2026.11.0 / 24.03-lts-sp4

- 该应用源码构建只需 java-21-openjdk/devel、git 与 Maven（契约沿用 3.9.14，满足上游 required.maven.version=3.9.11）。
- `cypher-macros-scala3/pom.xml` 的 scalafmt 路径 sed 在新版本已无匹配，属幂等 no-op，可继续保留。
- 在 16 核机器上 `mvn clean install -T4C -DskipTests` 约 3.3 分钟；standalone 产物名仍为 `neo4j-community-<VERSION>-unix.tar.gz`。
- 打包产物自带 linux-x86_64 与 linux-aarch_64 的 netty-tcnative，双架构同源构建无需架构分支。
<!-- /oe-app-note:auto -->
