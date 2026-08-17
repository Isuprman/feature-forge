# Incremental spec.md Template

Copy this template into `.scratch/<feature>/spec.md` at Stage 2 (or the repo's docs
location if it has one). Fill every section.
Self-contained: an agent reading only this file must be able to implement the feature
without asking the user or re-reading the conversation.

```markdown
# Spec — <Feature Name>

> 目标项目：<project name + one-line description>
> 技术栈：<from Stage 0>
> 测试基线：<framework + how to run + baseline state（含既有失败清单，如有）>

## 1. Feature Goal & Users

- 目标：<what this feature delivers, in one sentence>
- 用户：<who uses it, in which existing journey, how often>

## 2. Behavior

- 输入：<shape, format, limits, source>
- 处理：<rules, order, side effects>
- 输出：<shape, format, pagination / limits>
- 边界与错误：<empty / huge / malformed / unauthorized → exact behavior>
- 错误处理遵循：<the repo's existing convention, named>

## 3. Affected Existing Files / Modules (blast radius)

- 修改：<file/module — what changes and why>（逐个点名）
- 复用：<existing utility/service being reused — no modification>
- 新增：<new files/modules to create>

## 4. Interfaces (new / modified)

- <signature / endpoint / component / migration — before → after>

## 5. Acceptance Criteria

- <verifiable criterion>（例如：在现有用户列表页点击"导出"，得到包含当前筛选结果所有行的 .xlsx）
- <verifiable criterion>

## 6. 明确不改 (No-touch list)

- <existing module/behavior that must not change — named>
- <explicit non-goal：本功能不做的事>

## 7. Regression Criteria & Baseline

- 基线：<pre-existing suite state recorded at Stage 0, how to run>
- 回归标准：<existing behaviors that must stay identical; which old tests cover them; smoke checks for uncovered paths>
- 回归通过的定义：所有既有测试保持通过（Stage 0 已知的既有失败除外：<list or 无>）
```
