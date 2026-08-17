# Ticket Template (Stage 3)

One ticket per independently deliverable, verifiable increment.
Publish to the configured tracker (default: `.scratch/<feature>/issues/NN-<slug>.md`).

```markdown
---
ticket: <NN>
status: ready-for-agent
---

# <Short Title>

## Deliverable

<what this ticket produces — one paragraph>

## Acceptance Criteria

- [ ] <verifiable criterion>
- [ ] **不破坏现有功能（回归）**：本工单完成后，既有测试套件保持通过
      （Stage 0 记录的既有失败除外：<list or 无>）

## Spec excerpt (self-contained)

<该工单需要的 spec 章节摘录：行为、接口、验收标准、以及适用的「明确不改」条目。>
<让实现者只读本工单就能开工，不依赖回忆或翻全文。>

## Affected files

- <path> — <modify / create / reuse-only>

## Blocked by

- <ticket NN>（无依赖则写：无，可立即开始）

## Notes

<implementation notes, links to spec sections>
```

## 自包含原则（Critical）

- 每张工单必须包含 Spec excerpt，把该工单需要的约束从 spec 中摘录进工单文件本身。
- 实现者开工时**只读本工单文件**即可，不需要回忆对话或翻全文。
- 摘录要完整到"不读原文也能实现"，而不是只写"见 spec 第 X 节"。
- 摘录必须包含适用的「明确不改」条目 — 回归约束跟着工单走，不留在全局文档里。

## Tracer-bullet / increment principle

- 3–6 张工单，每张是一次可独立交付、可独立验证的增量。
- Grain: one sitting 可完成、可验证；又足够有意义。
- Dependencies form a DAG. Ticket N+1 must not be startable before its blockers are done.

## Typical increment sequence

1. 测试基线（仅当 Stage 0 发现无测试框架）— 围绕受影响区域补最小基线（无依赖）
2. 最薄端到端切片 — 数据/接口骨架贯通（Blocked by: 01）
3. 核心行为 + 边界处理（Blocked by: 02）
4. 接入现有入口 — UI / 路由 / 命令挂接（Blocked by: 03）
5. 回归验证 — 全量旧测试 + 未覆盖旧路径冒烟（Blocked by: 01–04）
