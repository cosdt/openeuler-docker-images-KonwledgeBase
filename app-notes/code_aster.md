<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

openEuler 24.03-lts-sp4 的 OS/update/EPOL 仓库均未提供 python2/python2-devel 包，Code_Aster 的 Python 2.7.18 运行时必须走源码编译回退（dnf 查询日志可作为证据）。回退后应显式校验 `python2 -c 'import ssl'`：openEuler 24.03 默认 openssl-devel 为 3.5.x，Python 2.7.18 的 setup.py 无法解析多行 OPENSSL_VERSION_NUMBER 可能导致 _hashlib 被跳过，但 _ssl 仍需可用，否则后续 get-pip.py 与 pip HTTPS 安装 numpy 会失败。
<!-- /oe-app-note:auto -->
