<!-- oe-app-note:auto:2.17.0/24.03-lts-sp4 -->
## 自动沉淀：2.17.0 / 24.03-lts-sp4

kvrocks 2.17.0 CMake requires C++20 and GCC>=11; openEuler 24.03-lts-sp4 GCC 12.3 builds it unchanged with the existing `./x.py build --compiler=gcc -DENABLE_OPENSSL=ON -DPORTABLE=1 -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXE_LINKER_FLAGS=-latomic` flags. No new build/runtime dependencies are needed. Build completes quickly (~2 min on 16 cores).
<!-- /oe-app-note:auto -->
