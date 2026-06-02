# AI 项目三阶段工作流 Prompt 库

这是一套通用的项目协作模板，可用于未来任何软件、产品、小程序、App、网站、AI 工具类项目。

它把项目从想法到落地拆成三个阶段：

1. 阶段一：Thinking 商讨阶段
2. 阶段二：文档/任务生成阶段
3. 阶段三：代码落地执行阶段

核心原则：

- 阶段一解决“该不该做、怎么做更合理”
- 阶段二解决“怎么写成可交付文档”
- 阶段三解决“怎么变成可运行代码”

建议用法：

1. 在 ChatGPT 或 Codex 中使用 `01-stage1-thinking-prompt-library.md` 做方案讨论。
2. 阶段一结束后，按 `02-stage1-delivery-standard.md` 输出讨论交付物。
3. 把阶段一交付物交给阶段二模板，生成产品文档、任务拆解、技术规格、验收标准。
4. 把阶段二交付物交给阶段三模板，让 Codex 按模块开发。
5. 每次阶段流转都使用 `05-handoff-workflow.md` 中的交接清单，避免信息丢失。

文件说明：

- `01-stage1-thinking-prompt-library.md`：阶段一通用思考 Prompt 库
- `02-stage1-delivery-standard.md`：阶段一交付标准
- `03-stage2-doc-task-generation.md`：阶段二文档/任务生成模板
- `04-stage3-code-implementation.md`：阶段三代码落地执行模板
- `05-handoff-workflow.md`：三个阶段之间的流转方式
- `06-universal-quality-checklists.md`：通用质量检查清单
- `07-codex-usage-guide.md`：如何把这些材料交给 Codex 使用
