<!-- oe-app-note:auto:1.0/24.03-lts-sp4 -->
## 自动沉淀：1.0 / 24.03-lts-sp4

Caffe 1.0 的 python/requirements.txt 含 python-dateutil<2、python-gflags 等 Python 2 时代约束，在 Python 3.11 下不应直接遍历安装；openEuler 24.03 的 Boost Python 库名带 Python 次版本号（如 libboost_python311.so），需动态查找后创建 libboost_python.so 软链接。
<!-- /oe-app-note:auto -->
