# maintain-verification-skill 中文备注

## 收录信息

- 用户备注：收，下载。
- 推荐级别：4.5/5，建议与 create-verification-skill 配套收录。
- 原项目：https://github.com/cursor/plugins/tree/main/pstack
- 原始文件：https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-verification-skill/SKILL.md
- 收录时源仓库 main 提交：3f7f415a493a0d5d42c8a178469f0146e8e7f6a1
- 源文件 SHA：a2680b91fead45a0b4963d8c367a854956bea59d
- 许可证：MIT，副本见 licenses/pstack-LICENSE。

## 核心亮点

1. 每个功能都同时经过源码检查和实际运行，源码看似正常也不能跳过实跑。
2. 只读子 Agent 并行分析源码，协调者统一串行操作应用，减少共享状态冲突。
3. 只能修改验证技能自己的目录，产品故障单独报告，不用文档修正掩盖。
4. Doctor 在首次、每个新会话和失败后复查；界面异常时重置或重启。
5. 清理后检查证据仍存在，失败迭代残留也要清理，验证工具修正必须重新实跑。
6. 结果明确分为 clean、changed、blocked，只有 changed 才提交一个 PR。

## 使用边界

- 必须已有项目级验证技能和功能地图，不能独立生成目标。
- 功能多时需要较多子 Agent 和实际运行时间。
- 实跑可能修改测试数据，依赖原验证技能的隔离和清理设计。
- create-verification-skill 是相关配套条目，不是本目录内的参考文件；本 ZIP 不重复打包其原文。
