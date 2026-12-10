# openEuler Docker Images 知识库

openEuler Docker 镜像自动升级流水线沉淀下来的经验库。

## 目录

| 路径 | 内容 |
|------|------|
| [`app-notes/`](app-notes/) | 每个应用一份升级注意点文档：构建耗时、已知坑、必要步骤、构建预算覆盖 |
| [`failure-patterns/ci-failure-patterns.md`](failure-patterns/ci-failure-patterns.md) | CI 失败模式知识库，按模式分类：典型报错、根因、修复方法、历史案例 |
| [`failure-patterns/failure-patterns.yml`](failure-patterns/failure-patterns.yml) | 机器可读的 verified 故障模式，供生成与修复阶段注入提示 |
| [`failure-patterns/README.md`](failure-patterns/README.md) | 结构化知识库的收录与维护策略 |

## app-notes 格式

每份文档可带 YAML front matter 覆盖该应用的构建预算：

```yaml
---
app: milvus
build_timeout_minutes: 300
generate_timeout_minutes: 180
---
```

正文包含人工沉淀的经验，以及按版本隔离的「自动沉淀」章节（带
`<!-- oe-app-note:auto:<version>/<os_version> -->` 标记），由流水线在升级、审计或修复后写回。
人工内容与 front matter 不会被自动章节改动。

## 来源

`app-notes/` 由 `cosdt/openeuler-docker-autopilot` 的 `config/app-notes/` 迁移而来，
保留了完整的提交历史。运行时的权威副本仍在 autopilot 仓（流水线要读它决定构建预算），
本仓作为阅读、检索与对外引用的入口。

`failure-patterns/` 来自 autopilot 仓的 `docs/`。
