<!-- oe-app-note:auto:5.12.4/24.03-lts-sp4 -->
## 自动沉淀：5.12.4 / 24.03-lts-sp4

- 3D Slicer v5.12.4 上游 SuperBuild 固定依赖为 CTKAppLauncher v0.1.34（commit b273435e5c244e213c3b53040aae468a2d51d39c）与 oneTBB v2022.3.0（commit f1862f38f83568d96e814e469ab61f88336cc595），Slicer v5.12.4 对应 commit 4e21c19d8360242d88d6ca2490bf52400441b8e1；在 Dockerfile 中预克隆到 `/opt/CTKAppLauncher`、`/opt/tbb`、`/opt/Slicer` 后 build-*.sh 会跳过默认分支克隆，可用于可复现构建。
- 无显示环境下可用 `QT_QPA_PLATFORM=offscreen ./Slicer --no-main-window --disable-modules --ignore-slicerrc --python-code "import slicer; exit(0 if slicer.app.applicationVersion.startswith('5.12.4') else 1)"` 做构建期功能冒烟验证，避免依赖 X11 显示设备。
<!-- /oe-app-note:auto -->
