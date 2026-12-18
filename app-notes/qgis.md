<!-- oe-app-note:auto:4.4/24.03-lts-sp4 -->
## 自动沉淀：4.4 / 24.03-lts-sp4

QGIS 4.x 的 `qgis --version` 输出为 `X.Y.Z-<codename>`（如 `4.4.0-Auckland`），而镜像版本目录命名可能只有两位（如 `4.4`）；功能测试的版本匹配需支持轮询 token 与 `EXPECTED_VERSION` 的点分前缀相等（`X.Y.Z` 匹配 `X.Y`）。QGIS 4.4 上游 tag 为 `final-4_4_0`，Qt 6.5.2 / GEOS 3.9.0 / GDAL 3.10.1 环境下 `qgis-qt65.patch` 可干净 apply 并编译通过。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:4.4.1/24.03-lts-sp4 -->
## 自动沉淀：4.4.1 / 24.03-lts-sp4

QGIS 4.4.x builds on openEuler 24.03-LTS-SP4 (Qt 6.5.2 / GEOS 3.9.0 / GDAL 3.10.1) need compatibility guards beyond the older patch: QtFuture::makeReadyValueFuture -> makeReadyFuture (Qt 6.5 lacks it), QWebEnginePage::permissionRequested/QWebEnginePermission and QImage::Format_CMYK8888 guarded for Qt < 6.8, missing #include <QSizeF> in qgshtmltopdf.cpp, and unguarded GEOS_CIRCULARSTRING references in qgsgeos.cpp guarded with GEOS_VERSION_NUM >= 3.15. QGIS 4.4.1 enables WITH_WAYLAND by default but openEuler has no wayland-protocols package, so pass -DWITH_WAYLAND=OFF; also pass -DENABLE_TESTS=OFF to match upstream Dockerfile and avoid building the test suite. Full x86_64 clean build + install takes about 26 minutes with 16 cores.
<!-- /oe-app-note:auto -->
