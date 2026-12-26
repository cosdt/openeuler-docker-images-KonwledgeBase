<!-- oe-app-note:auto:44e6746/24.03-lts-sp4 -->
## 自动沉淀：44e6746 / 24.03-lts-sp4

44e6746 upstream CI uses Clang 22, but GCC 12.3.1 with C++23 setting still compiles bolt and all 57 Conan dependencies from source. The new install-bolt-deps.sh clones bytedance/conan-center-index at main and uses a local-recipes-index remote; `make release` builds llvm-core/19.1.7-bolt, arrow/15.0.1-oss, folly, thrift and paimon-cpp and auto-limits NUM_THREADS to min(cores, RAM/4)=7 on 16 cores/29GB (~45 min). No source patch was needed.
<!-- /oe-app-note:auto -->
