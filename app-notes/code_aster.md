<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

code_aster 832565d 源码编译的 Python 2.7.18 自带 ensurepip（内置 pip 19.2.3），可用 `python2 -m ensurepip` 引导后升级到固定 `pip==20.3.4` 再安装 `numpy==1.16.6`，避免依赖内容可变的 `https://bootstrap.pypa.io/pip/2.7/get-pip.py`；使用 dnf python2 时可用 `dnf install python2-pip` 兜底。判断 python2 是否可用应先 `dnf list --available` 检查仓库，仓库存在但安装失败应直接中止构建而非回退源码编译。
<!-- /oe-app-note:auto -->
