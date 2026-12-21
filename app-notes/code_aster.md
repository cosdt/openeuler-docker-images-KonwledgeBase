<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

openEuler 24.03-LTS-SP4 的 OS/EPOL 仓库已无 python2 系列包（仅 python3-numpy），而 code_aster 832565d 与测试脚本要求 Python 2.7.18，只能保留 CPython 2.7.18 源码构建并记录仓库查询证据。ralic/Code_Aster 快照无 .hg/tag，不应伪造 hg 脚本；上游 bibpyt/wscript 优先读取源码树中的 bibpyt/pkginfo.py，可写入真实 git 提交号/日期及 README 标明的版本 13.0.0 来提供版本元数据。waf install 末尾的 catalog 预热 E_SUPERV 可能失败，可仅在确认 /usr/local/bin/aster 已存在且 aster --version 可运行时容忍该失败，不能无条件 || true。
<!-- /oe-app-note:auto -->
