# Feature Forge

给现有项目加功能的增量开发流程（Agent Skill，SKILL.md 格式）。

The "from-1-to-N" sibling of [project-incubator](https://github.com/Isuprman/project-incubator) (zero-to-one): add a new feature to an *existing, working codebase* without breaking it.

## What it does

1. **Codebase reconnaissance** — read README, structure, stack, modules, schema, conventions; produce a project brief + candidate integration points; confirm the understanding with the user before anything else (理解错了后面全错).
2. **Decision-tree feature grilling** — stress-test the feature definition; every question carries a recommended answer grounded in the code.
3. **Fixing** — turn the agreed feature definition into an incremental spec with an explicit **no-touch list** (明确不改).
4. **Ticket splitting** — 3–6 increment tickets with blocking edges, embedded spec excerpts, and a **regression criterion on every ticket** (不破坏现有功能).
5. **Test-first implementation** — red → green → refactor; if the project lacks a test framework, lay a minimal baseline first.
6. **Dual-axis review** — every ticket reviewed on *matches the spec* + *does not break existing behavior* before it counts as done.

```
Stage 0  Reconnaissance   (codebase exists)   → project brief + integration points, user-confirmed
Stage 1  Feature grilling (feature idea)      → agreed feature definition
Stage 2  Fixing           (agreed feature)    → incremental spec (self-contained + no-touch list)
Stage 3  Ticket splitting (spec)              → 3–6 increment tickets w/ regression criteria
Stage 4  Build loop       (tickets)           → per ticket: tests → code → dual review → done
```

## Usage

This skill is **explicit-invocation** (`disable-model-invocation: true`) — invoke it by name:

```
用 feature-forge 这个 skill 给我的项目加个功能：<功能描述>
用 feature-forge 这个 skill 给这个 Vue 项目加暗色模式
```

If the project is greenfield (no code yet), use **project-incubator** instead.

## Files

```
SKILL.md                         主流程（五阶段 + 阶段闸门 + 执行节奏 + Anti-drift）
references/
  recon-checklist.md             Stage 0 代码库侦察清单
  grilling-questions.md          Stage 1 功能质询问题库
  spec-template.md               Stage 2 增量 spec 模板（含 no-touch list）
  ticket-template.md             Stage 3 工单模板（内嵌 spec 摘录 + 回归要求）
  review-axes.md                 Stage 4 双轴审查细则（spec / regression）
```

## Design principles

- **Read before you ask**: 代码库的事实从文件系统拿，不浪费用户时间
- **Stage gates**: 每个阶段有明确出口条件；尤其 Stage 0 的项目理解必须用户确认
- **No-touch list 与 spec 同等约束力**: 碰它必须回用户更新 spec，绝不静默
- **回归是每张工单的完成定义**: "功能对了 + 旧测试红了" = 未完成
- **防机会主义重构**: 无关清理是 scope creep，park 成工单或备注
- **Anti-drift**: 开工/审查前重读工单与 spec 摘录，不靠对话记忆

## Attribution

Derived from **project-incubator** (the zero-to-one pipeline) — reuses its proven mechanisms.
Underlying ideas from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT) — grilling, to-spec, to-tickets, tdd, code-review workflows.

## License

MIT — see [LICENSE](LICENSE)
