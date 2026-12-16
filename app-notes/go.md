---
app: go
---
# go 升级注意点

## 构建方式
- 从 `https://dl.google.com/go/go${VERSION}.linux-${TARGETARCH}.tar.gz`
  下载官方二进制包，解压到 `/usr/local/go`。
- 旧文件在安装后删除编译工具链（gcc/make 等），并用 `touch -r` 修正文件时间戳。

## 已知坑
- 版本号必须是 `1.27.4` 这种三段格式；`dl.google.com` 的 arch 名是
  `amd64` / `arm64`，直接取 `TARGETARCH` 即可。
- 下载 URL 必须使用目标版本；不要改成 `latest` 或只改 `GOLANG_VERSION` 变量而漏掉 URL。
- 旧文件有 `yum update -y`，生成时不要新增；安装完再删除编译依赖，避免运行镜像变大。

## 验证
- `go version`；tests/test.sh 存在时以其为准。

<!-- oe-app-note:auto:1.1.12/24.03-lts-sp4 -->
## 自动沉淀：1.1.12 / 24.03-lts-sp4

- `dl.google.com/go/go1.1.12.*.tar.gz` 不存在（HTTP 404）；`source_url` 指向的 `github.com/json-iterator/go` v1.1.12 是可从源码构建的 Go 库，不是 Go 工具链版本。
- openEuler 24.03-LTS-SP4 的 dnf 仓库自带 `golang` 1.24.2，可用 `dnf -y install --setopt=install_weak_deps=False golang` 安装，避免拉入 gcc/make 等弱依赖。
- 用 dnf 安装 golang 后不要再执行旧的 `yum remove gcc glibc-devel ...`，否则会连带移除 Go 工具链导致 `go` 命令消失。
<!-- /oe-app-note:auto -->
