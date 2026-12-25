<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

- code_aster 832565d 用 `./waf install -p --prefix=/usr/local` 安装时，`aster_pkginfo.py` 位于 `/usr/local/lib*/aster/`（取决于 lib/lib64），其 `version_info.parentid` 即固定提交号；可用 `python2` 或内嵌 `aster -c` 导入该模块并导入 `aster` 做构建期冒烟检查。
- 内嵌可执行文件 `/usr/local/bin/aster --version` 实际调用 `Py_Main`，只输出 Python 版本，不能作为 Code_Aster 安装成功的证据。
- openEuler 24.03-lts-sp4 的 dnf 若提供 python2，不应以精确版本号 2.7.18 作为使用门槛，仅在仓库完全缺失 python2 时源码编译。
<!-- /oe-app-note:auto -->
