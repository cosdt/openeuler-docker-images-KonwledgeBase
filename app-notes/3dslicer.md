<!-- oe-app-note:auto:5.12.4/24.03-lts-sp4 -->
## 自动沉淀：5.12.4 / 24.03-lts-sp4

3dslicer v5.12.4（commit 4e21c19d8360242d88d6ca2490bf52400441b8e1）构建时，Slicer SuperBuild 中 dcmqi==0.4.0 使用 --require-hashes，且上游只列出 macOS arm64/x86_64、manylinux x86_64、win_amd64 wheel，没有 aarch64 Linux wheel；aarch64 会回退到 dcmqi-0.4.0.tar.gz，因此必须在 SuperBuild/External_python-dicom-requirements.cmake 中补充其 sdist 哈希 sha256:d93c819e79801ca8c2b481b95f3a0023e45c3a82d568321bd3eac9abd17fb4d9。同一 patch 中 External_curl.cmake 的 HAVE_LIBIDN2->USE_LIBIDN2 是通用 cURL CMake 选项修正，与 ARM 无因果关系。
<!-- /oe-app-note:auto -->
