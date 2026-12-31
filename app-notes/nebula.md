# nebula 应用注意事项

## 构建资源与编译并发

- Nebula（NebulaGraph）是 vesoft 的分布式图数据库，C++ 代码和 third-party 依赖都很大；从源码构建会同时编译大量 C++/依赖组件，属于重型构建任务。
- `Replay Dockerfile` 阶段会在构建机容器内真实编译，不能在 Dockerfile 中直接使用 `make -j$(nproc)`、`cmake --build . --parallel` 或让第三方脚本默认按全核并行；内存有限的 Runner 会被打满并失联。
- Agent 生成或修改 Dockerfile 时，必须根据**构建时实际可用资源**动态选择编译并发度：
  - 读取 `nproc`、`/proc/meminfo` 的 `MemAvailable`，并优先读取 cgroup 内存限制（如 `/sys/fs/cgroup/memory.max` / `memory.current`）；
  - 按每个编译并发至少 2–4 GiB 内存预算估算，例如 `jobs = min(cpu, max(1, mem_gib / 4), 4)`；内存紧张时降到 1–2，必要时进一步降低；
  - 将并发度显式传给 `third-party` 构建和 Nebula 主体构建的所有入口（Makefile、CMake、ninja、`-j` 参数、并行参数等），避免任一路径回退到全核并行；
  - 不要硬编码 `-j16` 或复制宿主机的 `nproc`。
- 优先使用上游提供的预编译发布包/二进制（如适合当前版本和架构），或关闭不需要的模块和测试编译，减少构建体量。
- 若出现 `exit 137` / SIGKILL / Runner 掉线 / SSH 无响应，应优先检查编译并发和内存预算。
