<!-- oe-app-note:auto:7.4/24.03-lts-sp4 -->
## 自动沉淀：7.4 / 24.03-lts-sp4

Linux 7.4 的 defconfig 未启用 BTF、Rust 与模块压缩，沿用原依赖集即可完成 `make defconfig && make vmlinux && make modules`，无需额外安装 pahole/zstd/rust。上游 v7.4 为 annotated tag，浅克隆 HEAD 对应提交 87b69755cfd30f028f8f8822a7f1ea88036f7d88，可用于固定校验。外部模块测试依赖完整源码树与 Module.symvers，因此运行时镜像必须保留整个构建目录而非仅 vmlinux。
<!-- /oe-app-note:auto -->
