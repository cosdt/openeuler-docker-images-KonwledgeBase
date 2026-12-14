<!-- oe-app-note:auto:4.2.0/24.03-lts-sp4 -->
## 自动沉淀：4.2.0 / 24.03-lts-sp4

- 4.2.0 起官方二进制发布地址改为 `https://apache-doris-downloads.oss-accelerate.aliyuncs.com/`，旧地址 `apache-doris-releases.oss-accelerate.aliyuncs.com` 对 4.2.0 及旧版均返回 403，升级时需同步更换 host。
- x86 产物名是 `-bin-x64.tar.gz`，`-bin-amd64.tar.gz` 为 404；保留 `TARGETARCH`→`x64`/`arm64` 的 shell 映射，勿按架构名直接拼 URL。
- x64 包约 4.54 GB（4544242854 字节），arm64 约 4.87 GB；下载+解压+导出镜像总耗时约 3–4 分钟，需预留磁盘（镜像约 12.3 GB）。
- 压缩包顶层目录为 `apache-doris-<ver>-bin-<arch>/`，`tar --strip-components=1` 解到 `/usr/local` 可直接得到 `fe/ be/ ms/`。
<!-- /oe-app-note:auto -->
