<!-- oe-app-note:auto:3.15.3/24.03-lts-sp4 -->
## 自动沉淀：3.15.3 / 24.03-lts-sp4

Python 3.15.x is not in the openEuler 24.03-SP4 dnf repos (only python3.11), so the image must build the pinned CPython tarball from https://repo.huaweicloud.com/python/<ver>/Python-<ver>.tgz (mirrors python.org byte-for-byte). On a 16-core x86_64 runner the configure+make -j16+altinstall finishes in ~1 min; the existing devel package list (openssl/zlib/libffi/gdbm/ncurses/readline/sqlite/tk/xz/expat/systemtap-sdt) is sufficient, no extra deps or aarch64 source patches are needed. Note the openEuler `update` repo repodata 404 causes `yum install` to fail with `skip_if_unavailable=False`; the harness injects `skip_if_unavailable=True`, so keep it out of the Dockerfile. Built image reports `Python 3.15.3` and ships `pip 26.3`.
<!-- /oe-app-note:auto -->
