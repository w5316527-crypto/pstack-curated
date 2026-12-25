# maintain-formal-verification-skill 中文备注

## 收录信息

- 用户备注：新的收录，17、18 都下载。
- 推荐级别：4/5，作为 create-formal-verification-skill 的配套参考收录。
- 原项目：https://github.com/cursor/plugins/tree/main/pstack
- 原始文件：https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-formal-verification-skill/SKILL.md
- 收录时源仓库 main 提交：3f7f415a493a0d5d42c8a178469f0146e8e7f6a1
- 源文件 SHA：5d2f7f2228a3b771ca5b03124fc265ddfc53c5fc
- 许可证：MIT，副本见 licenses/pstack-LICENSE。

## 核心亮点

1. 旧检查通过只说明旧描述仍成立，不能证明当前代码正确。
2. 从同步提交开始阅读所有覆盖代码变化，包括移动、拆分和新增状态写入入口。
3. 根据代码而非运行结果更新模型，只有明确证据表明承诺有意变化时才修改属性。
4. 更新后再次故意破坏代码，确认检查仍能失败；反例必须逐步在真实代码上回放。
5. 区分 in sync、updated、bug、blocked；阻塞时不得推进同步提交。
6. 验证修改与产品修复分开，禁止为通过而削弱属性或模型。

## 使用边界

- 需要已有形式化验证技能、覆盖记录和可运行工具，不能独立使用。
- 需要阅读 Git 历史和理解模型，维护成本高于普通回归。
- 对当前 AI 助手可先借鉴同步提交和反例回放思路，不必立刻引入完整形式化维护流程。
