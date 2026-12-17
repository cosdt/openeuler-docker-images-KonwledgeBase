<!-- oe-app-note:auto:1.37.3/24.03-lts-sp4 -->
## 自动沉淀：1.37.3 / 24.03-lts-sp4

tests/test.sh 通过 find_bin 及通配路径 /usr/local/kubernetes-*/_output/bin/kubeadm 定位二进制，WORKDIR 必须严格等于 kubernetes-${VERSION}；kubelet 版本探测带 `|| true` 兜底，kubeadm 才是版本断言的硬依赖。构建用 `make -j$(nproc)` 即可双架构限并发、避免 OOM，同时产出 kubeadm/kubelet。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:1.38.0/24.03-lts-sp4 -->
## 自动沉淀：1.38.0 / 24.03-lts-sp4

当新版 Kubernetes 所需 Go 版本高于 openEuler dnf 仓库版本（如仓库仅 1.24.2 而源码要求 1.27.x）时，无需手动安装 Go；保留 dnf golang，上游 hack/lib/golang.sh 会依据 .go-version 通过 GOTOOLCHAIN/gimme 自动下载对应工具链（镜像需有 wget 或 curl）。
<!-- /oe-app-note:auto -->
