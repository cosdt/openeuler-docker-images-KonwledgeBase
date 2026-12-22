<!-- oe-app-note:auto:1.15.0/24.03-lts-sp4 -->
## 自动沉淀：1.15.0 / 24.03-lts-sp4

reedsolomon 1.15.0 的 go.mod 要求 Go >=1.25（原 1.24.4 不满足），需同步升级 Go 工具链；examples 下四个示例仍可用 CGO_ENABLED=0 静态构建，构建时会拉取 github.com/klauspost/cpuid/v2 与 golang.org/x/sys 模块，需保证构建期可访问模块代理。
<!-- /oe-app-note:auto -->
