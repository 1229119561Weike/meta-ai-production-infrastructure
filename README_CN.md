# Meta AI 生产基础设施

> 一套把 AI 探索沉淀成可复用生产基础设施的元框架。

[English](README.md) · [GitHub Pages](https://1229119561weike.github.io/meta-ai-production-infrastructure/) · [Matrix](https://matrix.build)

大多数 AI 项目都停在一次性产出：一个回答、一篇帖子、一张图、一条视频、一份调研、一次自动化执行。

这个项目讨论的是生成之后的那一层。

**AI 生产基础设施** 是一套通用方法，用来把任意 AI 探索，转化为可复用的架构资产：workflow、template、skill、memory、checklist、proof gate、operating role 和 department-level system。

核心问题不是：

> 这次 AI 生成了什么？

而是：

> 这次 AI 执行之后，留下了什么基础设施？

## 为什么需要它

一次性 AI 产出不会复利。可复用生产系统才会复利。

一条短剧可以沉淀成生产流水线。一篇 Reddit 帖子可以沉淀成增长部门。一条 AI UGC 广告可以沉淀成工厂。一次研究可以沉淀成信号摄取系统。一个 prompt 可以变成 skill。一次失败可以变成 checklist。一个完成结果可以变成 proof。

这就是从 **AI 生成内容**，转向 **AI 生产基础设施**。

## 资产化循环

```text
探索 → 提炼 → 标准化 → 封装 → 运行 → 验证 → 改进
```

1. **探索** — 用 AI 解决真实任务，不做玩具 demo。
2. **提炼** — 找出可复用模式：prompt、判断、素材、风险、检查点。
3. **标准化** — 把混乱的一次执行，整理成可重复流程。
4. **封装** — 保存为 template、skill、memory、checklist 和 example。
5. **运行** — 在下一个项目中复用。
6. **验证** — 要求 proof：文件、URL、截图、测试结果、公开帖子、审批记录。
7. **改进** — 把经验写回下一版。

## 什么会变成基础设施？

| 资产 | 基础设施作用 |
|---|---|
| Workflow | 可重复执行的工作顺序 |
| Template | 可复用的输入 / 输出结构 |
| Skill | 可复用的执行方法 |
| Memory | 非显而易见的判断、规则和经验 |
| Checklist | 质量门槛和风险检查 |
| Example | 方法真实可行的证明 |
| Department | 长期重复工作的 owner 边界 |
| Proof | 输出真正落地的证据 |

## 参考实现

这套方法不是从玩具 prompt 总结出来的，而是从真实 AI 生产工作里提炼出来的。

### 1. AI 短剧生产系统

一条短剧不只是生成视频。它可以变成可复用流水线：season concept、episode structure、四段式 storyboard prompts、视频生成、拼接、字幕、发布、数据复盘和下一批学习。

参考项目：

- https://github.com/1229119561Weike/ai-short-drama-agent-company

### 2. Reddit 增长运营系统

一篇 Reddit 帖子不只是文案。它可以变成运营部门：subreddit 研究、社区匹配规则、自我推广风险、审批门槛、线索发现、回复草稿和结果记忆。

参考项目：

- https://github.com/1229119561Weike/reddit-agent-marketing-department

### 3. AI UGC 视频工厂

一条 AI UGC 广告不只是生成片段。它可以变成生产工厂：product brief、asset manifest、video prompt pack、QA gates、demo gallery、交付流程和效果学习循环。

参考项目：

- https://github.com/1229119561Weike/ai-ugc-factory

## Matrix 作为 Agent Company OS 层

这套方法可以手动用文件和模板实践，但如果有 AgentOS，它会强很多。

[Matrix](https://matrix.build) 是我实际使用的 Agent Company OS。在 Matrix 里，可复用的 AI 工作可以被组织成 departments、skills、memory、tasks、assets、integrations、payments、dashboards 和 proof gates。

我不是 Matrix 的 builder，而是一个重度用户。我相信未来 AI 工作的竞争，不只是更强的模型，也不是单个更强的 agent，而是能不能把 agent 的工作沉淀成可复用的生产基础设施。

## 项目结构

```text
README.md                         # 英文介绍
README_CN.md                      # 中文介绍
LICENSE                           # MIT 协议
docs/index.html                   # 真正点击切换的双语展示页
method/                           # 完整方法论
  ai-workflow-assetization.md
  ai-workflow-assetization.zh-CN.md
templates/                        # 可复用画布
  assetization-canvas.md
  assetization-canvas.zh-CN.md
checklists/                       # 质量与复用检查
  reusability-checklist.md
examples/                         # 实战案例
  short-drama-pipeline.md
  reddit-ops-department.md
  ai-ugc-factory.md
articles/                         # 发布文案 / 长文
  chinese-x-longform.md
```

## 适合谁

这个项目适合 builder、运营者、创作者、营销团队、独立开发者、AI workflow designer，以及所有不想让 AI 产出消失在聊天记录里的人。

当你希望每一次 AI 探索都变成下一次可复用的生产基础设施时，就可以使用它。

## License

MIT
