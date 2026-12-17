<!-- oe-app-note:auto:4.0.1/24.03-lts-sp4 -->
## 自动沉淀：4.0.1 / 24.03-lts-sp4

kalign 4.0.x 的 CMake 已移除旧参数 USE_OPENMP/USE_THREADPOOL，使用默认的 cmake -DCMAKE_BUILD_TYPE=Release 即可；4.0.1 起 tests/fuzz 回归语料会随默认构建编译（仅增加少量编译时间，无需额外依赖）；依赖仍为 gcc/gcc-c++/make/cmake/git，make install 会安装 /usr/local/bin/kalign 与 libkalign.so.4.0.x。
<!-- /oe-app-note:auto -->
