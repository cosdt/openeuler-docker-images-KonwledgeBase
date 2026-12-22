<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

## code_aster 832565d 修复补充

- `bibpyt/wscript` 读取的 `pkginfo.py` 格式为 `pkginfo = ((major, minor, patch), revid, branch, date, 'default', changes, [])`，日期需为 `dd/mm/yyyy`；写入真实 git 短提交号与提交日期即可绕过伪造的 `hg` shim，版本号可取 13.0.0。
- 上游 `bibc/renum/onmetl.c` 已用 `#ifdef _HAVE_METIS` 完整包裹 metis 依赖代码，`--disable-metis` 时无需将源码覆盖为空桩。
<!-- /oe-app-note:auto -->
