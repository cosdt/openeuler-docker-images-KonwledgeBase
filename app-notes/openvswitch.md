<!-- oe-app-note:auto:4.0.1/24.03-lts-sp4 -->
## 自动沉淀：4.0.1 / 24.03-lts-sp4

基础镜像的 groff-base 缺少 /usr/share/groff/1.23.0/tmac/en.tmac，构建 OVS 文档前需补该文件；清华 groff 镜像在部分环境返回 403，可改用官方 https://ftp.gnu.org/gnu/groff/groff-1.23.0.tar.gz。
<!-- /oe-app-note:auto -->
