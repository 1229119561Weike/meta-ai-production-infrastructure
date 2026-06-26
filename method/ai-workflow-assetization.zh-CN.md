# AI 工作流资产化方法论

AI 工作流资产化，是一套把一次性 AI 探索转化为可复用生产资产的方法。

## 核心原则

不要停在产出本身，要提炼产出背后的系统。

一次好的 AI 执行，至少应该留下一个可复用资产：

- workflow
- template
- skill
- memory
- checklist
- proof gate
- example
- owner boundary

## 七步循环

### 1. 探索

从真实任务开始，不做玩具 demo。任务应该有明确输出、用户或业务目标。

例如：

- 生产一集 AI 短剧
- 起草并验证一篇 Reddit 增长帖
- 把产品页转化为 UGC 视频 prompt
- 研究一个市场趋势
- 修复一个重复出现的代码问题

### 2. 提炼

执行结束后，识别哪些东西可以复用。

追问：

- 哪些 prompt 有效？
- 哪些步骤重复出现？
- 哪些判断并不显而易见？
- 哪些错误下次应该避免？
- 哪些文件或模板应该留下来？
- 哪些质量检查点真的重要？

### 3. 标准化

把混乱的一次执行，整理成稳定流程。

一个标准化 workflow 应该定义：

- 输入
- 输出
- 角色
- 步骤
- 质量门槛
- proof 要求
- 停止条件

### 4. 封装

把标准化流程保存为持久资产。

推荐结构：

```text
workflow.md
input-template.md
output-template.md
quality-checklist.md
example/
memory-notes.md
proof-requirements.md
```

### 5. 再次运行

把这个 package 用到第二个任务上。如果只能成功一次，它还不是可复用系统。

### 6. 验证

完成必须被证明，而不是被 AI 声称。

Proof 可以是：

- 生成文件
- 公开 URL
- 截图
- 测试结果
- 合并的 PR
- 已发布帖子
- 用户审批
- 支付或交付记录

### 7. 改进

把结果写回 package。

更新：

- 输入变化时更新 templates
- 失败出现时更新 checklists
- 判断稳定后写入 memory
- 出现更好案例时更新 examples
- 某个步骤可删除或自动化时更新 workflow

## 资产类型

### Workflow

可重复执行的工作顺序。

### Template

可复用的输入或输出结构。

### Skill

可被 agent 或操作者重复调用的执行方法。

### Memory

非显而易见的规则、判断、约束或经验。

### Checklist

防止低质量和高风险输出的门槛。

### Example

证明方法真实可行的完成案例。

### Department

长期重复工作的 owner 边界。

### Proof

证明输出已经落地的证据。

## 成熟度等级

| 等级 | 描述 |
|---|---|
| 0 | 一次性 prompt |
| 1 | 保存下来的 prompt |
| 2 | 可复用 template |
| 3 | 带 checklist 的 workflow |
| 4 | 带 examples 和 proof gates 的 workflow |
| 5 | 带 memory、skills、tasks、assets 和反馈循环的 owner 化生产系统 |

## 与 Matrix 的关系

Matrix 很适合承载这套方法，因为它本身就把 AI 工作建模为一个 Agent Company：departments、skills、memory、tasks、assets、integrations、payments、dashboards 和 proof。

了解 Matrix：https://matrix.build
