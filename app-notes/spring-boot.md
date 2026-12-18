<!-- oe-app-note:auto:4.2.1/24.03-lts-sp4 -->
## 自动沉淀：4.2.1 / 24.03-lts-sp4

Spring Boot 4.2.x 可用 openEuler 24.03-lts-sp4 自带 java-17-openjdk 构建与运行；pom 模板中 spring-boot-maven-plugin 应直接使用 ${SPRING_BOOT_VERSION}，避免 Dockerfile 里 sed 硬编码旧版本。该 runner 上 repo.openeuler.org 元数据下载极慢，验证容器内可临时切换 huaweicloud 镜像加速，但交付 Dockerfile 保持默认仓库配置。
<!-- /oe-app-note:auto -->
