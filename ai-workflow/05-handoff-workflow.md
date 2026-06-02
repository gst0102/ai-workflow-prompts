# 三阶段流转方式

## 总览

```txt
阶段一：Thinking 商讨
  ↓ 输出阶段一交付物
阶段二：文档/任务生成
  ↓ 输出开发文档包
阶段三：代码落地执行
  ↓ 输出可运行项目
```

每一次流转都必须有“输入文件”和“输出文件”，不要只靠聊天上下文。

---

## 1. 阶段一 → 阶段二

阶段一输出：

```bash
stage1-thinking/
├── 01-discussion-summary.md
├── 02-decision-log.md
├── 03-mvp-scope.md
├── 04-risk-list.md
└── 05-stage2-input-brief.md
```

最重要输入文件：`05-stage2-input-brief.md`

阶段二启动话术：

```text
请阅读我提供的阶段一输入摘要，并进入阶段二：文档/任务生成。

目标：
把阶段一讨论结果整理为可交给开发或 Codex 执行的文档包。

请输出：
1. 产品规划
2. 任务拆解
3. 技术规格
4. 验收标准
5. 资源清单
6. 数据结构
7. 给 Codex 的启动任务说明

输入：
<粘贴 05-stage2-input-brief.md>
```

检查清单：

- [ ] 项目名称明确
- [ ] 一句话定位明确
- [ ] MVP 目标明确
- [ ] 核心功能明确
- [ ] 页面/模块明确
- [ ] 技术约束明确
- [ ] 资源需求明确
- [ ] 风险和待确认问题明确

---

## 2. 阶段二 → 阶段三

阶段二输出：

```bash
stage2-docs/
├── 01-product-plan.md
├── 02-task-breakdown.md
├── 03-tech-spec.md
├── 04-acceptance.md
├── 05-resource-list.md
├── 06-data-structure.md
├── codex-prompt.md
└── README.md
```

必须给阶段三的输入：

```bash
01-product-plan.md
02-task-breakdown.md
03-tech-spec.md
04-acceptance.md
codex-prompt.md
```

阶段三启动话术：

```text
请阅读我提供的阶段二文档包，并进入阶段三：代码落地执行。

目标：
按照文档实现一个可运行的 MVP 原型。

请先输出：
1. 你理解的项目目标
2. 项目目录结构
3. 第一轮实现计划
4. 需要 mock 的部分
5. 可能缺失的信息

然后开始按里程碑实现。

输入文件：
- 01-product-plan.md
- 02-task-breakdown.md
- 03-tech-spec.md
- 04-acceptance.md
- 05-resource-list.md
- 06-data-structure.md
- codex-prompt.md
```

检查清单：

- [ ] 页面范围明确
- [ ] 组件拆分明确
- [ ] 数据结构明确
- [ ] mock 边界明确
- [ ] 技术栈明确
- [ ] 验收标准明确
- [ ] 资源文件命名明确
- [ ] P0/P1/P2 优先级明确

---

## 3. 阶段三内部流转

不要一次让 Codex 做完整项目，建议按里程碑走。

推荐流转：

```txt
初始化项目 → 生成 mock 数据 → 实现核心页面 → 实现核心交互 → 实现服务层 mock → 接入资源 → 自测验收 → 修复问题
```

每轮任务通用格式：

```text
本轮只实现：
<模块名>

本轮目标：
<目标>

参考文档：
<相关文档>

不要做：
<明确不做范围>

完成后输出：
1. 修改文件列表
2. 实现说明
3. 如何测试
4. 已知问题
5. 下一步建议
```

---

## 4. 每次交付命名建议

```bash
project-name/
├── stage1-thinking/
├── stage2-docs/
├── stage3-implementation/
└── archive/
```

每次迭代：

```bash
v0.1-mvp/
v0.2-resource-upgrade/
v0.3-payment-integration/
```

---

## 5. 重要原则

1. 每个阶段都有文件，不靠记忆。
2. 先收敛，再生成，再执行。
3. Codex 更适合阶段三。
4. 每次只让 Codex 做一小块。
