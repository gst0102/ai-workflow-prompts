# Codex 使用指南

## 1. 什么时候用 ChatGPT，什么时候用 Codex

### ChatGPT 更适合

- 早期产品讨论
- 商业模式判断
- 需求发散
- 方案对比
- 用户场景分析
- 风险评估
- 文案和策略

### Codex 更适合

- 读取代码库
- 修改项目文件
- 生成页面/组件
- 修 bug
- 重构
- 写测试
- 运行命令
- 输出 diffs/PR

简单说：

```txt
想清楚：ChatGPT / Thinking
写清楚：阶段二文档模板
做出来：Codex
```

---

## 2. 在 Codex 中如何使用本库

### 第一步：把阶段文档放入项目

建议放在：

```bash
/docs/ai-workflow/
```

或：

```bash
/project-docs/
```

### 第二步：先让 Codex 阅读文档

启动 Prompt：

```text
请先阅读 /docs/ai-workflow/ 下的文档，不要立即写代码。

请输出：
1. 你理解的三阶段工作流
2. 当前项目处于哪个阶段
3. 需要哪些输入文件
4. 下一步建议
```

### 第三步：按阶段启动

阶段一：

```text
请使用 01-stage1-thinking-prompt-library.md 中的方式，帮我完成项目早期分析。
```

阶段二：

```text
请根据阶段一输出，使用 03-stage2-doc-task-generation.md 生成项目文档包。
```

阶段三：

```text
请根据阶段二文档，使用 04-stage3-code-implementation.md 开始实现 MVP。
```

---

## 3. Codex 中更精准的关键

Codex 不是因为“聊天更聪明”而更精准，而是因为它在代码落地阶段通常有这些优势：

- 能直接看到项目文件
- 能基于真实目录结构修改代码
- 能运行/检查代码
- 能生成具体 diff
- 能围绕一个仓库持续工作

所以，Codex 最适合阶段三。阶段一仍建议用 ChatGPT Thinking 先想清楚，再把交付文件给 Codex。

---

## 4. 给 Codex 的好任务格式

```text
本轮任务：
<一句话>

参考文档：
<文件名>

只做：
<明确范围>

不要做：
<排除范围>

完成标准：
<checkbox 或验收标准>

完成后输出：
1. 修改文件
2. 实现说明
3. 测试方式
4. 已知问题
```

---

## 5. 坏任务示例

```text
帮我把这个项目做好。
```

问题：范围太大、没有验收标准、没有技术约束、没有不做清单。

---

## 6. 好任务示例

```text
本轮只实现登录页 UI。

参考文档：
- 02-task-breakdown.md 中的登录页部分
- 03-tech-spec.md 中的 UI 规范

只做：
- 登录页布局
- 手机号输入框
- 验证码输入框
- 登录按钮
- mock 登录成功

不要做：
- 真实短信接口
- 真实用户系统
- 支付
- 首页业务逻辑

完成标准：
- 页面能打开
- 输入框可输入
- 点击登录后进入 mock 成功状态
- 不影响其他页面

完成后输出：
1. 修改文件列表
2. 如何运行
3. 如何测试
4. 待接入项
```

# 完整可执行流程

## 阶段一：ChatGPT Thinking 商讨

你在 ChatGPT 里这样启动：

```
请读取我的 GitHub 仓库 ai-workflow-prompts 中的通用 AI 项目工作流规范。

重点参考：
- docs/ai-workflow/01-stage1-thinking-prompt-library.md
- docs/ai-workflow/02-stage1-delivery-standard.md
- docs/ai-workflow/05-handoff-workflow.md

我现在要启动一个新项目，请按“阶段一 Thinking 商讨流程”来和我讨论。

请先不要直接写完整文档，而是按以下方向进行分析和追问：
1. 项目初步评估
2. 需求完整性检查
3. MVP 收敛
4. 用户路径分析
5. 商业化可行性
6. 风险识别
7. 待确认问题

项目想法是：
<粘贴你的项目想法>

你的输出要求：
- 先给出初步判断
- 再提出关键追问
- 不要急着生成阶段二文档
- 如果信息不足，请明确告诉我缺什么
```

讨论结束后，让 ChatGPT 输出阶段一交付物：

```
请结束阶段一讨论，并生成阶段一交付物。

请输出以下 5 个 Markdown 文件内容：

1. 01-discussion-summary.md
2. 02-decision-log.md
3. 03-mvp-scope.md
4. 04-risk-list.md
5. 05-stage2-input-brief.md

要求：
- 05-stage2-input-brief.md 必须能直接作为阶段二输入
- 不要依赖聊天上下文
- 内容要能让另一个人或 Codex 直接理解
```

然后把这些文件放到具体项目仓库：

```
tingyu-miniapp/
└── docs/
    └── ai-workflow/
        └── stage1-thinking/
```

------

## 阶段二：ChatGPT 生成文档包

在 ChatGPT 里继续说：

```
请读取我的 GitHub 仓库 ai-workflow-prompts 中的通用 AI 项目工作流规范。

重点参考：
- docs/ai-workflow/03-stage2-doc-task-generation.md
- docs/ai-workflow/05-handoff-workflow.md
- docs/ai-workflow/06-quality-checklists.md

现在进入阶段二：文档/任务生成。

请根据下面的阶段一交付物，生成可交给 Codex 执行的阶段二文档包。

阶段一交付物：
<粘贴 05-stage2-input-brief.md，必要时也粘贴 01-04 文件>

请输出以下文件内容：
1. 01-product-plan.md
2. 02-task-breakdown.md
3. 03-tech-spec.md
4. 04-acceptance.md
5. 05-resource-list.md
6. 06-data-structure.md
7. codex-prompt.md
8. README.md

要求：
- 能直接给 Codex 执行
- 明确 MVP 范围
- 明确不做范围
- 明确 mock 和真实接入边界
- 明确资源标准
- 明确数据结构
- 明确验收标准
```

然后把阶段二文档放入具体项目仓库：

```
tingyu-miniapp/
└── docs/
    └── ai-workflow/
        └── stage2-docs/
            ├── 01-product-plan.md
            ├── 02-task-breakdown.md
            ├── 03-tech-spec.md
            ├── 04-acceptance.md
            ├── 05-resource-list.md
            ├── 06-data-structure.md
            ├── codex-prompt.md
            └── README.md
```

------

## 阶段三：Codex 代码落地

在 Codex 里打开具体项目仓库，比如：

```
tingyu-miniapp
```

然后输入：

```
请阅读本项目中的阶段二文档包：

/docs/ai-workflow/stage2-docs/

重点阅读：
- 01-product-plan.md
- 02-task-breakdown.md
- 03-tech-spec.md
- 04-acceptance.md
- 05-resource-list.md
- 06-data-structure.md
- codex-prompt.md

现在进入阶段三：代码落地执行。

请先不要直接写代码。先输出：
1. 你理解的项目目标
2. 技术栈确认
3. 当前仓库结构判断
4. 推荐项目目录结构
5. 第一轮实现计划
6. 需要 mock 的部分
7. 可能缺失的信息
8. 预计修改/创建的文件列表

等我确认后，再开始第一轮实现。
```

确认后，再让 Codex 分模块做：

```
确认进入第一轮实现。

本轮只实现：
<填写模块，例如：项目初始化 + mock 数据 + 首页静态 UI>

参考文档：
- /docs/ai-workflow/stage2-docs/02-task-breakdown.md
- /docs/ai-workflow/stage2-docs/03-tech-spec.md
- /docs/ai-workflow/stage2-docs/06-data-structure.md

只做：
<列出本轮范围>

不要做：
<列出不做范围，例如：真实支付、真实广告、复杂后端>

完成标准：
<粘贴 04-acceptance.md 中对应验收项>

完成后输出：
1. 修改/新增文件列表
2. 实现说明
3. 如何运行
4. 如何测试
5. 已知问题
6. 下一轮建议
```

# 你的问题：阶段一、阶段二生成文件后放哪个仓库？

答案是：

## 通用提示词仓库放方法论

```
ai-workflow-prompts
```

放三阶段规范、Prompt 库、质量检查清单。

## 具体项目仓库放项目交付物

比如：

```
tingyu-miniapp
```

放：

```
docs/ai-workflow/stage1-thinking/
docs/ai-workflow/stage2-docs/
```

Codex 最终在具体项目仓库里执行，而不是在通用提示词仓库里执行。

------

# 最后记住这句话

```
ai-workflow-prompts 是“标准操作手册”
tingyu-miniapp 是“施工现场”

ChatGPT 先按操作手册帮你出施工图纸；
Codex 再拿着施工图纸去施工现场写代码。
```