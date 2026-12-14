<!-- oe-app-note:auto:44e6746/24.03-lts-sp4 -->
## 自动沉淀：44e6746 / 24.03-lts-sp4

Bolt 构建产物 BuildInfo::shortHash 为 8 位、hash 为 40 位，而看板/契约里的版本可能是 7 位缩写；测试比较提交号时不能做严格相等，应按前缀匹配（full 以 expected 开头、或 short 以 expected 开头）。另外 openEuler base 默认没有 findutils，真实镜像因 git/依赖会带上 find，单独在裸 base 里跑测试前需 dnf install findutils。aarch64 构建耗时很长（conan 会源码编译 OpenSSL 等依赖），易触发构建超时，属时间预算问题而非代码问题。
<!-- /oe-app-note:auto -->
