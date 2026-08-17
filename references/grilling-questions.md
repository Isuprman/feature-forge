# Stage 1 — Feature Question Bank

The frontier mechanics (rounds, numbered questions, `➡️` recommended answers, facts vs
decisions) live in the SKILL.md. This bank covers the *question space*: work through
these themes in roughly this order and adapt to the answers. Every recommended answer
should cite Stage 0 findings (file paths, existing utilities), never invent from thin air.

## Theme 1 — Users & entry（给谁用、从哪进）

- 这个功能给谁用？哪类用户/角色，在哪个现有流程里会遇到它？
- 入口放哪？在现有页面/命令/端点上扩展，还是新开一个？（点名具体文件）
- 使用频率：高频常用，还是低频但关键？

## Theme 2 — Inputs & outputs（输入输出）

- 输入是什么？数据形状、格式、大小上限、来源（用户输入 / 现有数据 / 外部 API）
- 输出是什么？格式、结构、分页/限量
- 错误怎么呈现？沿用项目现有错误处理约定（点名），还是新定义？

## Theme 3 — Boundaries & edge cases（边界）

- 空 / 超大 / 畸形输入各自的行为？
- 权限：谁能用，谁不能？未授权时的表现？
- 并发 / 幂等（若相关）：重复触发会怎样？

## Theme 4 — Relationship to existing modules（与现有模块的关系）

- 复用还是新建？现有哪些工具/服务/组件应该被复用（点名文件）
- 遵循哪些现有约定（命名、目录、错误处理、样式系统）？
- 数据模型变不变？新增表/字段/迁移，还是纯只读？

## Theme 5 — Blast radius（影响面）

- 会修改哪些现有文件/模块/端点？逐个点名（这直接成为 spec 的 blast radius 一节）
- 哪些现有行为**必须保持完全不变**？（no-touch 清单的雏形）
- 有没有"顺手重构"的诱惑？现在就排除，或另开工单，不混进本功能。

## Theme 6 — Acceptance & regression（验收与回归）

- 验收标准：怎样算完成？写成可验证的条目
- 回归范围：哪些旧路径必须在功能上线后依然如常？现有测试覆盖了哪些、缺哪些、怎么补验证？

## Exit — converged definition

Frontier empty 时，功能定义应已收敛。Present this table and get the user's
confirmation before Stage 2:

| 维度 | 收敛结果 |
|---|---|
| 用户与入口 | … |
| 输入 / 输出 / 边界 | … |
| 复用与新建 | …（点名文件） |
| 影响面 (blast radius) | …（点名文件） |
| 不改清单 (no-touch) | … |
| 验收标准 | … |
| 回归验证方式 | … |
