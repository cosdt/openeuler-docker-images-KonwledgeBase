<!-- oe-app-note:auto:8.0.9/24.03-lts-sp4 -->
## 自动沉淀：8.0.9 / 24.03-lts-sp4

- Suricata 8.0.9 发布源码包已内置 rust/vendor，可离线完成 Rust 编译；configure 需 cbindgen >= 0.20.0（openEuler 仓库 cargo 可安装 0.29.x），MSRV 1.75.0（openEuler rust 1.96.0 满足）。
- 8.0.9 configure 新增 --disable-rustdoc 选项；openEuler rust 包已自带 rustdoc，无需关闭。
- 完整 make 含 Rust release 编译约 9 分钟；x86_64 仅安装 hyperscan 运行包（无 hyperscan-devel），configure 显示 Hyperscan support: no，与历史一致。
- 切换版本只需更新 ARG VERSION；libprelude 使用 extras 仓库 5.2.0-11 RPM，amd64/arm64 均可用。
<!-- /oe-app-note:auto -->
