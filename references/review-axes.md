# Stage 4 — Review Axes (dual)

Every ticket is reviewed on two independent axes, run in parallel sub-agents,
reported side by side. A ticket is **done** only when tests are green (new +
pre-existing) AND both reviews pass.

## Axis 1 — Spec（符合增量 spec）

Does the code match what the *incremental spec* asked for?

- 是否逐条实现该工单摘录的验收标准（逐条对照）
- 是否包含 spec 明确不做的功能（越界）
- 行为是否符合 spec 定义的输入 / 输出 / 边界 / 错误格式
- 测试是否覆盖了该工单的公共契约（happy path + 边界 + 失败分支）

## Axis 2 — Regression（不破坏现有）

Does the change break existing functionality?

- 既有测试套件是否全部通过（对照 Stage 0 基线；既有失败清单没有变长）
- 是否触碰了 spec「明确不改」清单中的模块/行为
- 是否存在与功能无关的重构/改动（scope creep — 每一处都要点名，回退或另开工单）
- 被修改文件的既有调用方是否不受影响（签名/行为兼容）
- 配置 / 依赖 / 迁移变更是否向后兼容（旧数据仍可读、旧命令仍可跑）

## Report format

```
## Review: <ticket NN>

### Spec
- ✅ / ❌ <finding>（对照 spec 摘录第 X 条）

### Regression
- ✅ / ❌ <finding>（基线对比 / no-touch 清单第 X 条）

### Verdict
PASS / FAIL（附最优先修复项）
```

## If review fails

1. 修复发现的问题
2. 重跑测试（新 + 既有）
3. 重新审查（两轴）
4. 通过后才标记工单完成，进入下一张

Never skip review to save time. Review is part of the ticket.
