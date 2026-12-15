<!-- oe-app-note:auto:5.0.1/24.03-lts-sp4 -->
## 自动沉淀：5.0.1 / 24.03-lts-sp4

## gulp 镜像版本验证要点

- gulp 把 CLI 逻辑放在依赖 `gulp-cli` 中；`gulp --version` 输出的 `CLI version` 是 gulp-cli 自身版本，`Local version` 才是 gulp 包版本，只有从 cwd 或 `NODE_PATH` 能解析到 gulp 包时才显示，否则为 `Unknown`。
- 用 `npm install --global --prefix /opt/gulp gulp@X` 全局安装时，若要在容器内直接验证 gulp 包版本或运行 gulpfile，需要在测试/运行命令中设置 `NODE_PATH=<prefix>/lib/node_modules`，或按官方用法在项目内 `npm install gulp`。
- gulp 是纯 JS、架构无关，无需 ARM 源码适配；但 npm 安装无 lockfile 时传递依赖会按 caret 范围漂移，影响重建可复现性。
<!-- /oe-app-note:auto -->
