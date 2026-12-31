<!-- oe-app-note:auto:0.1.0/24.03-lts-sp4 -->
## 自动沉淀：0.1.0 / 24.03-lts-sp4

- Velox4J 是 Meta Velox（C++ 向量化查询执行引擎）的 Java/JNI 绑定，供 JVM 应用（如 Apache Gluten 的 Flink 加速子项目）调用 Velox 执行查询；目前为 experimental，官方产物主要面向 x86-64 Linux，openEuler/aarch64 场景需要从源码构建。
- 源码构建的主要资源开销在 CMake 编译 Velox 及其 C++ 依赖（abseil、gflags、glog、s2geometry、re2、snappy、Boost 等）并链接原生库，之后再打包 Java/shaded jar；Java/Maven 部分内存占用较小。
- 上游 `src/main/cpp/build.sh` 使用 `NUM_THREADS=$(nproc)` 并执行 `cmake --build ... -j "$NUM_THREADS"`。在 16 核、约 25.5 GiB 可用内存的 Runner 上以 `-j16` 编译 Velox 容易触发 OOM，进程被 SIGKILL（exit 137）。注意脚本显式传入 `-j "$NUM_THREADS"`，仅设置 `CMAKE_BUILD_PARALLEL_LEVEL` 不会生效，需要把脚本中的 `NUM_THREADS` 调低（建议 2–4），或通过其他方式限制构建并行度。
- 内存经验值：`-j2 ~ -j4` 通常 8–16 GiB 较稳；`-j8` 建议 16–24 GiB；`-j16` 建议 32 GiB 以上，最好 48–64 GiB 或配置 swap。
- Velox 依赖构建中 s2geometry 可能报 `Could not find absl vlog module`；在 CMake 参数中增加 `absl_SOURCE=BUNDLED` 可绕过该依赖查找失败。
- 若 `Replay Dockerfile` 阶段的 `phase1-replay` 进程被强杀（exit 137），后续诊断补丁步骤还可能因为 `phase1-replay` 已创建 staging commit 而误报 `existing workspace HEAD does not match the declared base SHA`；排查根因时应优先查看 `Replay Dockerfile` 步骤的实际退出码和日志。
<!-- /oe-app-note:auto -->

## 构建资源与并发（补充）

- Agent 生成或修改 Dockerfile 时必须根据构建机器的实际可用资源（`nproc`、`/proc/meminfo` 的 `MemAvailable`、cgroup 内存上限）动态计算编译并发度，不要硬编码 `-j16` 或沿用上游 `NUM_THREADS=$(nproc)`。
- 按每个编译并发至少 2–4 GiB 内存预算估算，例如 `jobs = min(cpu, max(1, mem_gib / 4), 4)`；16 GiB 以下机器建议降到 1–2，避免 Velox C++ 编译 OOM 导致 Runner 失联。
- 并发限制必须覆盖 `cmake --build`、`make`、`ninja` 以及上游 `build.sh` 的 `NUM_THREADS` 变量。
- 若 Replay 阶段出现 `exit 137`、Runner offline 或 SSH 无响应，优先降低编译并发后重试，而不是原样重跑。
