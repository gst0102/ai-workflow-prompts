# AI 三阶段可执行流程与提示词

## 总体仓库建议

建议你建立两个仓库：

1. `ai-workflow-prompts`
   - 用来存放通用三阶段规范和提示词。
   - ChatGPT 阶段一、阶段二会读取这个仓库。
   - Codex 阶段三也可以读取这个仓库，但重点是读取项目仓库里的阶段二文档。

2. 具体项目仓库，例如 `tingyu-miniapp`
   - 用来存放真实项目代码。
   - 阶段一、阶段二生成的项目文档也放进这里。
   - Codex 在这个仓库里执行阶段三代码落地。

推荐目录：

```bash
ai-workflow-prompts/
└── docs/
    └── ai-workflow/
        ├── README.md
        ├── 01-stage1-thinking-prompt-library.md
        ├── 02-stage1-delivery-standard.md
        ├── 03-stage2-doc-task-generation.md
        ├── 04-stage3-code-implementation.md
        ├── 05-handoff-workflow.md
        └── 06-quality-checklists.md
```

具体项目仓库：

```bash
your-project/
├── docs/
│   └── ai-workflow/
│       ├── stage1-thinking/
│       └── stage2-docs/
└── src/ 或 pages/ 等项目代码
```

---

# 阶段一：ChatGPT Thinking 商讨

## 使用场景

项目刚开始，只有想法，还没有文档。  
目标是把项目讨论清楚，形成阶段一交付物。

## 阶段一启动提示词

```text
请读取我的 GitHub 仓库中的通用 AI 项目工作流规范：

仓库：
<填写 ai-workflow-prompts 仓库地址或仓库名>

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

## 阶段一继续讨论提示词

```text
请继续按阶段一 Thinking 商讨流程推进。

请基于我们刚才的讨论，重点处理：
1. 哪些功能应该进入 MVP
2. 哪些功能应该暂不做
3. 核心用户路径是否成立
4. 商业化路径是否过早
5. 技术实现是否有明显坑
6. 当前方案最大风险是什么

请输出：
- 你的判断
- 需要我确认的问题
- 推荐调整后的 MVP 范围
```

## 阶段一收尾提示词

```text
请结束阶段一讨论，并生成阶段一交付物。

请输出以下 5 个 Markdown 文件内容：

1. 01-discussion-summary.md
   - 项目背景
   - 一句话定位
   - 目标用户
   - 核心痛点
   - 核心价值
   - 当前方案判断
   - 是否值得继续

2. 02-decision-log.md
   - 已确认决策
   - 选择理由
   - 是否可后续调整

3. 03-mvp-scope.md
   - MVP 唯一目标
   - P0/P1/P2 功能
   - 暂不做清单
   - 页面/模块范围
   - 核心用户路径
   - MVP 验证指标

4. 04-risk-list.md
   - 产品风险
   - 技术风险
   - 运营风险
   - 商业风险
   - 合规风险
   - 缓解措施

5. 05-stage2-input-brief.md
   - 项目名称
   - 一句话定位
   - MVP 目标
   - 目标用户
   - 核心功能
   - 页面/模块
   - 资源需求
   - 技术约束
   - 商业化
   - 验证指标
   - 待确认问题

要求：
- 05-stage2-input-brief.md 必须能直接作为阶段二输入
- 不要依赖聊天上下文
- 内容要能让另一个人或 Codex 直接理解
```

---

# 阶段二：ChatGPT 生成文档包

## 使用场景

阶段一已经讨论清楚，需要生成项目文档包，方便交给 Codex 实现。

## 阶段二启动提示词

```text
请读取我的 GitHub 仓库中的通用 AI 项目工作流规范：

仓库：
<填写 ai-workflow-prompts 仓库地址或仓库名>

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
- 如果信息不足，先列出缺失信息，再基于合理假设生成 v0.1
```

## 阶段二资源细化提示词

```text
请基于刚生成的阶段二文档，进一步细化资源落地清单。

请输出 05-resource-list.md 的完整版本，包含：
1. 资源类型
2. 资源名称
3. 文件名建议
4. 所属页面/模块
5. 规格要求
6. 是否 MVP 必须
7. 可替代 mock 方案
8. 验收标准
9. 版权/合规注意事项

资源类型包括：
- 图片
- 音频
- 视频
- 图标
- 文案
- 动效
- 配置文件
```

## 阶段二数据结构细化提示词

```text
请基于刚生成的阶段二文档，进一步细化 06-data-structure.md。

请输出：
1. 核心实体列表
2. JSON 数据结构
3. TypeScript 类型定义或 JS 对象结构
4. mock 数据样例
5. 字段说明
6. 后续扩展字段建议
7. 前端如何读取这些数据
8. 哪些字段后续需要接后端
```

## 阶段二打包提示词

```text
请把阶段二所有内容整理成可交付文件夹结构。

文件夹名：
stage2-docs/

包含：
- 01-product-plan.md
- 02-task-breakdown.md
- 03-tech-spec.md
- 04-acceptance.md
- 05-resource-list.md
- 06-data-structure.md
- codex-prompt.md
- README.md

请确保：
- 文件之间命名一致
- 功能名称一致
- 数据结构和任务拆解一致
- 验收标准覆盖 P0 功能
- codex-prompt.md 能直接复制给 Codex 使用
```

---

# 阶段三：Codex 代码落地

## 使用场景

阶段二文档包已经完成，放入具体项目仓库。  
Codex 开始根据文档实现代码。

## 项目仓库放置位置

把阶段二文档放入具体项目仓库：

```bash
your-project/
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

## Codex 阶段三启动提示词

```text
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

## Codex 第一轮实现提示词

```text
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

## Codex 验收提示词

```text
请根据以下验收文档，对当前实现进行验收：

/docs/ai-workflow/stage2-docs/04-acceptance.md

请输出：
1. 已通过项
2. 未通过项
3. 存在风险项
4. 需要人工确认项
5. 修复优先级 P0/P1/P2
6. 下一轮修复任务清单

不要修改代码，先只做验收分析。
```

---

# 最推荐的实际工作流

## 1. 维护一个通用提示词仓库

仓库名建议：

```bash
ai-workflow-prompts
```

里面只放通用规范，不放具体项目业务内容。

## 2. 每个具体项目单独一个仓库

例如：

```bash
tingyu-miniapp
fitness-app
mini-crm
ai-writing-tool
```

具体项目仓库里保存项目自己的阶段交付物：

```bash
docs/ai-workflow/stage1-thinking/
docs/ai-workflow/stage2-docs/
```

## 3. ChatGPT 阶段一和阶段二读取通用提示词仓库

你在 ChatGPT 里说：

```text
请读取我的 GitHub 仓库 ai-workflow-prompts 中的三阶段规范。
现在启动新项目阶段一……
```

## 4. ChatGPT 生成项目阶段交付物

生成后你下载/复制到具体项目仓库：

```bash
your-project/docs/ai-workflow/stage1-thinking/
your-project/docs/ai-workflow/stage2-docs/
```

## 5. Codex 在具体项目仓库里实现阶段三

Codex 读取：

```bash
your-project/docs/ai-workflow/stage2-docs/
```

然后分模块实现。

---

# 一句话记忆

```txt
通用提示词仓库 = 方法论
具体项目仓库 = 项目事实
ChatGPT = 阶段一和阶段二
Codex = 阶段三
```
