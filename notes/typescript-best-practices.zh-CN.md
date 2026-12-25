# typescript-best-practices 中文备注

## 收录信息

- 用户备注：收录。
- 推荐级别：4/5，推荐收录。
- 原项目：https://github.com/cursor/plugins/tree/main/pstack
- 原始目录：https://github.com/cursor/plugins/tree/main/pstack/skills/typescript-best-practices
- 收录时源仓库 main 提交：3f7f415a493a0d5d42c8a178469f0146e8e7f6a1
- 主文件 SHA：e1e5aa7c97ed39c425d60d933a96424a3f14539e
- 示例文件 SHA：f8dd99b63ecb469a090b8fa0a7e235d3239cb9ec
- 许可证：MIT，副本见 licenses/pstack-LICENSE。

## 核心亮点

1. 用判别联合、Branded Type、非空元组和穷尽检查，让非法状态尽量无法表示。
2. 外部数据从 unknown 开始，在边界通过 Schema 或真实类型守卫验证，内部才信任类型。
3. 优先从权威 Schema 派生类型，避免重复接口漂移。
4. 强调适度收紧：普通 T[] 的所有操作本来就安全时，不强行改为 NonEmpty；热路径可不使用对象参数；不为一个守卫新增 Schema 依赖。
5. references/patterns.md 提供完整好/坏代码示例。

## 依赖状态

- type-system-discipline：本次评审时尚未收录。
- boundary-discipline：本次评审时尚未收录。
- 原版 paths 声明覆盖 **/*.ts 和 **/*.tsx。

本仓库已保留主文件和 patterns.md，但两个原则文件仍待后续逐项评审。

## 审查提醒

patterns.md 的 TimeRange 示例使用 start: Date 和 durationMs: number，并声称负范围无法写出。普通 number 仍允许负数时长，因此该结构本身没有完全实现声称的约束，仍需非负验证或更严格类型。不要把示例当绝对标准。

## 使用边界

适合 TypeScript/TSX 设计与审查，不等于类型检查、测试和运行验证已自动完成。没有相关代码时主要作为参考材料。
