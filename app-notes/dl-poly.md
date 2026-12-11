<!-- oe-app-note:auto:5.1.0/24.03-lts-sp4 -->
## 自动沉淀：5.1.0 / 24.03-lts-sp4

多阶段构建中 ARG 需在每个使用它的 stage 内重新声明；写在 FROM 之前的顶层 ARG 仅对 FROM 行生效。若顶层 ARG 未被 FROM 引用即为冗余，可直接删除以消除重复声明告警。
<!-- /oe-app-note:auto -->
