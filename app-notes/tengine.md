<!-- oe-app-note:auto:3.2.0/24.03-lts-sp4 -->
## 自动沉淀：3.2.0 / 24.03-lts-sp4

Tengine 3.2.0 将默认安装的二进制名从 nginx 改为 tengine（auto/options 默认 sbin/tengine），而仓库功能测试通过 nginx -v 取版本，需在 configure 时显式加 --sbin-path=/usr/local/nginx/sbin/nginx 保持旧布局。旧下载源 https://tengine.taobao.org/download/tengine-<ver>.tar.gz 对 3.2.0 返回错误页，应改用 https://github.com/alibaba/tengine/archive/refs/tags/<ver>.tar.gz。基础依赖仍为 gcc make zlib-devel pcre-devel openssl-devel jemalloc-devel chkconfig，最小源码构建仅约 7 秒（依赖安装约 1.5 分钟）。上游默认 Dockerfile 会额外拉取 Tongsuo/xquic/LuaJIT 构建完整特性集（耗时很长），本镜像沿用旧特性的最小构建，未引入这些可选依赖。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:3.2.1/24.03-lts-sp4 -->
## 自动沉淀：3.2.1 / 24.03-lts-sp4

Tengine 3.2.1 是相对 3.2.0 的安全/缺陷修复版本，上游 Dockerfile、auto/options 与 configure 均未变化，因此无需新增依赖或构建步骤；3.2.0 的最小特性构建方式可直接复用。源码内核升级到 nginx 1.31.11。
<!-- /oe-app-note:auto -->
