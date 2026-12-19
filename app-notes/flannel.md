<!-- oe-app-note:auto:0.29.0/24.03-lts-sp4 -->
## 自动沉淀：0.29.0 / 24.03-lts-sp4

flannel 上游 Makefile 通过 -ldflags '-X github.com/flannel-io/flannel/pkg/version.Version=$(TAG)' 注入版本，Dockerfile 若仅 go build 则 --version 输出 dev，无法做版本断言；Go flag 包的 --help 用法输出为单短横线参数（如 -kube-subnet-mgr），功能测试 grep 应匹配单短横线形式。
<!-- /oe-app-note:auto -->
