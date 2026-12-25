# figure-it-out 中文备注

## 收录信息

- 用户备注：收录。
- 推荐级别：4/5，作为框架参考收录。
- 原项目：https://github.com/cursor/plugins/tree/main/pstack
- 原始文件：https://github.com/cursor/plugins/blob/main/pstack/skills/figure-it-out/SKILL.md
- 收录时源仓库 main 提交：3f7f415a493a0d5d42c8a178469f0146e8e7f6a1
- 原始文件 SHA：625a53c4d8be54dcca071952859aeaa1e0ccff9c
- 许可证：MIT，副本见 licenses/pstack-LICENSE。

## 定位

当任务没有更具体的 Playbook 可用时，先设计一套可审计的任务专用工作流，再执行。适合大型迁移、多阶段改造和需要事后审查的长任务。

## 五阶段框架

1. Frame：定义可证伪的完成条件、量化范围和工作量、识别阻塞项，并按风险决定严格程度。
2. Design：拆成可独立交付的原子单元，最大未知项优先，验证环境和旧版本基线先于功能修改。
3. Run：每步先写假设，做最小修改，在真实产物上测量，有效保留、无效撤回。
4. Audit：每完成一步立即记录决定和证据，不在结尾补写过程。
5. Hand back：回到最初完成条件检查真实产品，把反复纠正沉淀为脚本、lint 或检查门。

## 核心亮点

- 严格程度由不可逆性和影响范围决定，不是所有任务都跑同一套重流程。
- 委托工作配独立判断者；执行者钻检查门空子时加固契约，检查门错误时单独修门。
- VERIFIED、NOT VERIFIED、INCONCLUSIVE 分开，INCONCLUSIVE 不算通过。
- 结果好得异常时先怀疑观察方法，而不是直接宣布成功。

## 依赖与边界

依赖 poteto-mode、architect、arena、show-me-your-work，以及 prove-it-works、never-block-on-the-human、foundational-thinking、laziness-protocol、separate-before-serializing-shared-state、sequence-verifiable-units、encode-lessons-in-structure 等原则。当前不能视为依赖齐全的独立工具。

原文对可撤销工作倾向自主推进，多小时运行设置一次检查点。实际使用时应按团队要求重新划定人工确认边界。

worktree、分支和 PR 等交付方式偏代码工程，迁移到其他任务时需要替换。
