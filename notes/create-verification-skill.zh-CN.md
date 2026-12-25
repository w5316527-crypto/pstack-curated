# create-verification-skill 中文备注

## 收录信息

- 用户备注：收，下载。
- 推荐级别：4.5/5，推荐收录。
- 原项目：https://github.com/cursor/plugins/tree/main/pstack
- 原始目录：https://github.com/cursor/plugins/tree/main/pstack/skills/create-verification-skill
- 收录时源仓库 main 提交：3f7f415a493a0d5d42c8a178469f0146e8e7f6a1
- 主文件 SHA：140d033a001e8d27acd14b06004506c43053b199
- 功能地图索引 SHA：fb64570cfab3bbe672fe80925651933ebd57aa33
- 新建笔记示例 SHA：21357566b69223a503d6780a04fb90ce540eae22
- 搜索示例 SHA：1f8e57d3aaf19cf27a9464d55fa72e46bcbc8b0f
- 许可证：MIT，副本见 licenses/pstack-LICENSE。

## 核心亮点

1. 生成项目专属的 verify-<app> 技能，而非一次性测试脚本。
2. 先调查真实项目的启动、操作、观察和隔离方式，只询问代码库无法回答的信息。
3. 验证真实用户路径，捕获动作与结果，并检查文件、记录和消息等副作用。
4. Doctor、实例隔离和只清理自己启动的内容，降低并行运行和清理风险。
5. 功能地图覆盖多个用户入口；无法到达的路径必须报告前置条件，不能换个入口就宣称通过。
6. 生成后必须亲自跑通一个功能并确认清理后证据仍存在，未执行只能算草稿。

## 使用边界

- 需要真实代码库、可启动应用和可执行验证环境。
- 默认输出路径和技能机制偏 Cursor，跨平台需要适配。
- 生成时只实际验证一个功能，其余功能不能被表述为已经覆盖。
- 项目无法启动时可能先修启动问题，实际执行需单独控制修改范围和权限。
- maintain-verification-skill 是后续独立条目，本包不包含其原文。
