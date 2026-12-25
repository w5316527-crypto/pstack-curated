# statechart 中文备注

## 收录信息

- 用户备注：收，下载。
- GitHub 收录形式：主文件＋完整 ZIP 附件（用户明确选择）；498 个文件不全部展开到仓库。
- 推荐级别：4/5，作为形式化验证的配套可视化工具收录，现阶段不必立即安装运行。
- 原项目：https://github.com/cursor/plugins/tree/main/pstack
- 原始目录：https://github.com/cursor/plugins/tree/main/pstack/skills/statechart
- 收录时源仓库 main 提交：3f7f415a493a0d5d42c8a178469f0146e8e7f6a1
- 源目录树 SHA：19803d3f11ca9655b4b8ae0bc1a98df4fa0c52d4
- 主文件 SHA：700c456cc9d63e5dc29dcf25a9f1dfc4f9bccbd3
- 渲染说明 SHA：e7174ac7f68659caa1a0934010e4185d2f8af257
- 入口脚本 SHA：7ca45e769b782fb0022feca4935d59d0a9768826
- 完整目录：498 个文件，合计 3328129 字节，全部通过 Git blob SHA 校验。
- 完整 ZIP：https://github.com/w5316527-crypto/pstack-curated/releases/download/statechart-v1/statechart.zip
- 发布页：https://github.com/w5316527-crypto/pstack-curated/releases/tag/statechart-v1
- ZIP 大小：600872 字节；GitHub 页面显示 SHA-256：5e9c36831ac53599e4da73d2b911b6b456c88ee9f6aa783e316e38e7307b51b7。
- ZIP 内含逐文件 manifest.json、verification.json、中文备注和 MIT 许可证。
- 许可证：MIT，副本见 licenses/pstack-LICENSE。

## 核心亮点

1. 检查 TLA+ 状态模型，并用 Mermaid 展示状态、流转和通往规则破坏的最短路径。
2. 状态和箭头使用读者语言，支持平铺、父子状态和并行区域，便于非形式化专业人员审查。
3. 区分 breaks、mayBreak 和未检查规则；达到状态上限时明确报告，未检查不等于通过。
4. 简化图时保留问题状态和可达性，隐藏的步骤必须说明。
5. 入口同时支持 Lean 4 定理依赖图和证明树，并审计 sorry、错误、开放目标和非标准公理。
6. 输出目录必须新建或为空，临时生成后原子交付，中断或错误时不留下伪成功结果。

## AI 助手应用参考

- 可把发布、同步、回归、防覆盖、失败和重试建成状态模型，直观查看“回归失败却登记发布”等禁止路径。
- 图只是模型的表达，不等于真实代码被证明；问题路径仍须在真实代码或实跑中逐步回放。

## 使用边界与依赖

- 首次运行需要联网，通过 mise 安装 TLC 和 Java；Node 有版本要求。
- 图片渲染使用 pele@1.9.0；完整目录包含 TLA+、Lean、渲染和大量测试语料。
- 无限状态模型需要缩小常量或增加约束，有界结果不能外推到整个系统。
- Windows ZIP 不保留 Unix 可执行位，原模式记录在 manifest.json。
