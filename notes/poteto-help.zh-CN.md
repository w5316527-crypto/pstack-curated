# poteto-help 中文备注

## 收录信息

- 用户备注：收录，下载。
- 原项目：https://github.com/cursor/plugins/tree/main/pstack
- 原始目录：https://github.com/cursor/plugins/tree/main/pstack/skills/poteto-help
- 收录时源仓库 main 提交：3f7f415a493a0d5d42c8a178469f0146e8e7f6a1
- 许可证：MIT，副本见 licenses/pstack-LICENSE。

## 定位

poteto-help 是 pstack 的导航员、使用顾问和提示词助手，不是任务执行器。它回答如何使用插件，给出可直接发送的提示词，并链接答案依据的源文件。

## 核心亮点

1. 区分用法咨询和任务执行：只问怎么用时不启动完整工作流，明确要做事时才交给 poteto-mode。
2. 根据实际状态回答：检查模型配置、验证技能和形式化验证状态，而不是机械复述 README。
3. 限制追问次数：需求不清时最多一次选择题，模型配置问题每次聊天最多一次。
4. 提供近义技能对照：how/why/teach、arena/swarm、interrogate/blast-radius、recall/ketchup 等边界清楚。
5. 自带故障排查：覆盖模式失效、模型配置未生效、并行覆盖、长任务没有完成、绿色构建被误当验证等。
6. 自带成本控制：说明子代理和评审面板是主要额外 Token 来源，可通过预算、模型和面板数量调整。

## 提示词方法

references/prompting.md 建议任务提示词包含：目标、可判定的完成条件、要求的证据、已知信息和真实约束。不要过度指定实现步骤，也不要在 Agent 重新陈述问题前过早锁定原因。

references/recipes.md 提供调查、构建、设计、评审交付和离开前自动运行的提示词模板。

## 收录限制与改造建议

原始导航表面向完整 pstack。本仓库采用选择性收录，因此直接使用时可能链接到尚未收录的技能。建议保留其导航逻辑、近义技能对照、提示词指南、成本与故障排查，并按实际收录目录裁剪技能映射。

它是使用效率和知识组织工具，不会独立提高代码执行或验证能力。

## 文件

- skills/poteto-help/SKILL.md
- skills/poteto-help/references/prompting.md
- skills/poteto-help/references/recipes.md
