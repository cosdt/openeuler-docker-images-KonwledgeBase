<!-- oe-app-note:auto:0.35.0/24.03-lts-sp4 -->
## 自动沉淀：0.35.0 / 24.03-lts-sp4

## vllm 升级可复用经验

- openEuler 24.03 全系 glibc 2.38，vllm 发布的 `+cpu-...-manylinux_2_39` 轮子无法 pip 安装（要求 glibc>=2.39）；`manylinux_2_28` 轮子是 CUDA 构建，不适合 CPU 镜像。因此 CPU 镜像必须走源码构建。
- CPU 源码构建会由 CMake FetchContent 下载并编译 oneDNN（约 510 个 ninja 目标），随后编译 `_C`/`_C_AVX512`/`_C_AVX2`；`MAX_JOBS=4` 下整包约 15 分钟、峰值磁盘约数 GB。
- Rust 前端（vllm-rs）通过 `tools/build_rust.py` 以 optional 方式构建，镜像未装 cargo 时会被跳过，`setup.py bdist_wheel` 仍成功，OpenAI API server 正常；无需额外安装 rust/cargo。
- PyTorch CPU index 已提供 aarch64 的 torch/torchvision/torchaudio/torchcodec `manylinux_2_28` 轮子，`requirements/cpu.txt` 可在 aarch64 正常解析。
- csrc/cpu/mla_decode.cpp 的旧 x86_64 AVX512BF16 问题在 v0.34/v0.35 已上游修复（0.16 时代的内联 patch 应删除），无需再打补丁。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:0.36.0/24.03-lts-sp4 -->
## 自动沉淀：0.36.0 / 24.03-lts-sp4

## vLLM CPU 源码构建经验补充

- CPU 源码构建通过 CMake FetchContent 拉取 oneDNN（x86 用 v3.13；aarch64 用固定 commit 并额外拉取 Arm Compute Library v52.6.0 编译），构建期需要访问 GitHub，MAX_JOBS=4 全量约 17.5 分钟。
- x86 CPU 后端要求 GCC >= 12.3，openEuler 24.03 自带 GCC 12.3.1 满足；GCC 12.3.1 不支持 `-mamx-fp8`/`-mavx10.2`，CMake 会自动探测并禁用 AMX-FP8/AVX10.2，无需手工传参。
- `requirements/cpu.txt` 的 torch 2.14.0+cpu 及 torchvision/torchaudio/torchcodec 在 PyTorch CPU index 均提供 manylinux_2_28 的 x86_64/aarch64 轮子，openEuler 24.03 glibc 2.38 可直接安装。
- Rust 前端仍为 optional，镜像无 cargo 时会跳过且 wheel 构建正常；无需额外安装 rust 工具链。
- `python -m vllm.entrypoints.openai.api_server` 入口仍可用但会输出弃用警告，上游计划在后续版本移除。
<!-- /oe-app-note:auto -->
