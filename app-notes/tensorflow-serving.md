<!-- oe-app-note:auto:2.22.0/24.03-lts-sp4 -->
## 自动沉淀：2.22.0 / 24.03-lts-sp4

tensorflow-serving aarch64 source build with upstream .bazelrc `-c opt` (-O2) takes ~104 min and can exceed the CI native-build timeout near the end (19,780/21,019 actions). Passing `--copt=-O1 --host_copt=-O1` after the target overrides the toolchain -O2 (verified flag order `-O2 -DNDEBUG -O1`) and substantially reduces compile time while keeping the same target, toolchain, patches, and functionality. The libevent hermetic-toolchain patch applies unchanged to 2.22.0 and is required because the genrule otherwise compiles against openEuler glibc 2.38 headers instead of the hermetic glibc 2.27 sysroot.
<!-- /oe-app-note:auto -->
