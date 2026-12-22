<!-- oe-app-note:auto:44e6746/24.03-lts-sp4 -->
## 自动沉淀：44e6746 / 24.03-lts-sp4

New install-bolt-deps.sh clones https://github.com/bytedance/conan-center-index.git (main unless a release tag matches) and requires conan>=2.33.0 from requirements.txt. In this environment the Tsinghua PyPI index returned HTTP 403, so use the default PyPI. `make release` built dependencies from source with GCC 12.3.1 and took over 1 hour on x86_64 with NUM_THREADS=7; adding libquadmath-devel and zlib-devel was required on sp4.
<!-- /oe-app-note:auto -->
