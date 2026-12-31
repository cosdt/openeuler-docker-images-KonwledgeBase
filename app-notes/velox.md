# velox 应用注意事项

## 构建资源与编译并发

- Velox 是 Meta 的 C++ 向量化查询执行引擎，源码量大、模板重、链接依赖多，完整构建非常消耗 CPU 和内存。`Replay Dockerfile` 阶段会在构建机容器内真实执行 Dockerfile 编译，不是静态检查。
- 不要在 Dockerfile 或构建脚本中直接使用 `nproc` / `-j$(nproc)` 全量并行。内存有限的 Runner（尤其是 16–32 GiB、无 swap）容易被编译进程打满内存，表现为 SSH 无响应、GitHub Runner 心跳超时 offline、Job 被判定失败。
- Agent 生成或修改 Dockerfile 时，必须根据**构建时实际可用资源**动态选择编译并发度：
  - 读取 `nproc`、`/proc/meminfo` 的 `MemAvailable`，并优先读取 cgroup 内存限制（如 `/sys/fs/cgroup/memory.max` / `memory.current`）；
  - 按每个编译并发至少 2–4 GiB 内存预算估算，例如 `jobs = min(cpu, max(1, mem_gib / 4), 4)`；内存紧张时降到 1–2；
  - 将计算出的并发度同时传给所有构建入口：`CMAKE_BUILD_PARALLEL_LEVEL`、`MAKEFLAGS`、`ninja -j`、上游 `build.sh` 的 parallel 变量等，避免某条路径回退到 `nproc`；
  - 不要只设置环境变量而忽略上游脚本显式写死的 `-j "$NUM_THREADS"`，必要时修改脚本中的并行变量。
- 优先使用最小化构建选项，关闭当前镜像不需要的特性，减少不必要的 C++ 编译目标。
- 若出现 `exit 137` / SIGKILL / Runner 掉线 / SSH 无响应，应优先检查编译并发和内存预算，而不是继续重试同一份高并发 Dockerfile。
