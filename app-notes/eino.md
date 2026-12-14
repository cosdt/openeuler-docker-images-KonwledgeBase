<!-- oe-app-note:auto:0.9.24/24.03-lts-sp4 -->
## 自动沉淀：0.9.24 / 24.03-lts-sp4

- eino 是纯 Go 模块/库，上游 tag 无 Dockerfile 与 Makefile，也无 release 二进制产物，只能按 `go build ./...` 源码构建。
- go.mod 长期声明 `go 1.18` 且无 `toolchain` 指令，固定 `GO_VERSION` 只需满足该下限；升级时优先核对 go.mod 的 go/toolchain 行而非盲目改 Go 版本。
- `CGO_ENABLED=0` 下纯 Go 构建，架构差异仅通过 `TARGETARCH` 选择 Go 下载包（amd64/arm64），无需 aarch64.patch。
<!-- /oe-app-note:auto -->
