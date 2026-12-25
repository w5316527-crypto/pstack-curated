# pstack-curated

用于逐项筛选 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) 中值得保留的技能、工作流与工程原则。

## 整理方式

- 每次只评估一个条目。
- 只收录明确选中的内容，未选中的不复制。
- 每个收录条目保留原始文件与来源链接。
- 中文说明包含：核心亮点、适用场景、依赖与使用限制。
- 个人补充备注单独记录，不与原作者原文混淆。

## 来源与许可

原项目：cursor/plugins/pstack  
原项目许可证：MIT。复制或修改原始内容时保留其许可证和署名。

## 收录索引

| 条目 | 定位 | 中文备注 | 收录内容 |
| --- | --- | --- | --- |
| poteto-help | 插件导航、提示词指南与故障排查 | [中文备注](notes/poteto-help.zh-CN.md) | [完整目录](skills/poteto-help/)，含 SKILL、提示词指南和提示词模板 |
| in-your-own-words | 开始前复述目标与问题 | [中文备注](notes/in-your-own-words.zh-CN.md) | **不收录原文**，仅保留[源文件链接](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md) |
| sharpen | 深化提示词、原始材料与独立验证 | [中文备注](notes/sharpen.zh-CN.md) | [原始 Skill](skills/sharpen/SKILL.md)，已核验源文件 SHA |
| reframe | 用专业术语重新命名和描述问题 | [中文备注](notes/reframe.zh-CN.md) | [原始 Skill](skills/reframe/SKILL.md)，已核验源文件 SHA |
| why | 从历史记录解释设计动机与取舍 | [中文备注](notes/why.zh-CN.md) | [原始 Skill](skills/why/SKILL.md)，已核验源文件 SHA |
| teach | 分层次解释机制、原因与渐进图 | [中文备注](notes/teach.zh-CN.md) | [原始 Skill](skills/teach/SKILL.md)，已核验 SHA；**how、unslop 依赖未收录** |
| tdd | 修复前正确失败、修复后通过及替代证据 | [中文备注](notes/tdd.zh-CN.md) | [原始 Skill](skills/tdd/SKILL.md)，已核验源文件 SHA |
| benchmark-checklist | 性能数字的七项可信度检查 | [中文备注](notes/benchmark-checklist.zh-CN.md) | [原始 Skill](skills/benchmark-checklist/SKILL.md)，已核验源文件 SHA |
| typescript-best-practices | 类型系统与边界验证规则及代码示例 | [中文备注](notes/typescript-best-practices.zh-CN.md) | [完整目录](skills/typescript-best-practices/)，含示例；**两个原则依赖待评审** |
| figure-it-out | 无现成流程时设计可审计工作流 | [中文备注](notes/figure-it-out.zh-CN.md) | [原始 Skill](skills/figure-it-out/SKILL.md)，已核验 SHA；**框架依赖较多** |
| show-me-your-work | 追加式 TSV 决策日志与证据审计 | [中文备注](notes/show-me-your-work.zh-CN.md) | [完整目录](skills/show-me-your-work/)，含 TSV 模板和 log.sh；已核验源文件 SHA |
| create-verification-skill | 生成项目级真实行为验证技能 | [中文备注](notes/create-verification-skill.zh-CN.md) | [完整目录](skills/create-verification-skill/)，含 3 个功能地图示例；已核验源文件 SHA |
| maintain-verification-skill | 验证技能的源码与实跑维护闭环 | [中文备注](notes/maintain-verification-skill.zh-CN.md) | [原始 Skill](skills/maintain-verification-skill/SKILL.md)，已核验源文件 SHA |
| create-formal-verification-skill | 高风险属性的形式化验证生成器 | [中文备注](notes/create-formal-verification-skill.zh-CN.md) | [原始 Skill](skills/create-formal-verification-skill/SKILL.md)，已核验 SHA；含 AI 助手适用性与成本备注 |
| maintain-formal-verification-skill | 防止形式化验证与当前代码脱节 | [中文备注](notes/maintain-formal-verification-skill.zh-CN.md) | [原始 Skill](skills/maintain-formal-verification-skill/SKILL.md)，已核验源文件 SHA |
| statechart | TLA+ 状态图与 Lean 4 证明可视化 | [中文备注](notes/statechart.zh-CN.md) | [原始 Skill](skills/statechart/SKILL.md)＋[完整 ZIP](https://github.com/w5316527-crypto/pstack-curated/releases/download/statechart-v1/statechart.zip)；498 个源文件已校验，仓库不展开测试语料 |
