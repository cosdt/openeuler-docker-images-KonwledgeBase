<!-- oe-app-note:auto:1.0/24.03-lts-sp4 -->
## 自动沉淀：1.0 / 24.03-lts-sp4

Caffe 1.0 构建与运行不需要 texlive；安装 texlive 会额外拉入数百个 texlive/perl 包，使 openEuler 镜像 dnf 阶段耗时 20 分钟以上并显著增大镜像，应避免安装。保留 doxygen/ghostscript 即可满足文档声明的依赖。ENV 建议使用 key=value 写法并对 PYTHONPATH 做 ${VAR:+:${VAR}} 展开，避免 BuildKit LegacyKeyValueFormat/UndefinedVar 警告。
<!-- /oe-app-note:auto -->
