<!-- oe-app-note:auto:6.0/24.03-lts-sp4 -->
## 自动沉淀：6.0 / 24.03-lts-sp4

## CMAQ 6.0 tag 与版本解耦
- 上游轻量 tag 形如 `CMAQv6.0_9Oct2026`，日期后缀属于 tag 本身；Dockerfile 用独立 `ARG TAG=CMAQv6.0_9Oct2026` 传入 `git clone -b`，避免覆盖 `ARG VERSION` 时拼出不存在的 tag。
<!-- /oe-app-note:auto -->
