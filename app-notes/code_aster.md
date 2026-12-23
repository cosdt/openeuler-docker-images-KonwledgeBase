<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

832565d 固定提交的 bibpyt/pkginfo.py 不存在，需通过 patch 新增；其 wscript 会在 configure 时读取该文件，内容需为 7 元组且日期格式为 dd/mm/yyyy（本提交提交日期 2017-05-01）。
<!-- /oe-app-note:auto -->
