# show-me-your-work 中文备注

## 收录信息

- 用户备注：收录下载。
- 推荐级别：4.5/5，推荐收录。
- 原项目：https://github.com/cursor/plugins/tree/main/pstack
- 原始目录：https://github.com/cursor/plugins/tree/main/pstack/skills/show-me-your-work
- 收录时源仓库 main 提交：3f7f415a493a0d5d42c8a178469f0146e8e7f6a1
- 主文件 SHA：bf64d5de06efce56152c4a6030a084213c69b228
- TSV 模板 SHA：db220376ecb8c582a6a4f6575a8f26469603a38d
- 写入脚本 SHA：052e53b7e1090579eaec1d3d59f7a1cd2f2e452a
- 许可证：MIT，副本见 licenses/pstack-LICENSE。

## 核心亮点

1. 用统一 TSV 记录关键决定，而非动作流水账；每行包含时间、阶段、决定、原因、证据指针和结果。
2. 追加不篡改：错误决定由后续行 supersede，不删除或改写历史。
3. 新 Agent 或新会话使用 start 行区分运行边界，接续前检查其他运行是否已写入。
4. 结束时与当前运行转录对账，检查真实动作、证据有效性和遗漏的转向。
5. 只读取当前工作区转录，避免搜索无关私人聊天。
6. log.sh 清理 Tab 和换行，并防止 =、+、-、@ 开头内容在表格软件中成为公式。
7. 交付前由另一厂商模型审查日志和转录，Attention 部分列出具体风险。

## 使用边界

- 跨厂商评审前必须确认转录和证据允许共享，避免泄露私人对话、内部资料或敏感路径。
- 原始流程依赖 Agent 转录目录、子代理、poteto-mode、unslop 和相关原则。
- log.sh 是 Bash 脚本，Windows 需要适配运行方式；在 Unix 使用前请检查执行权限。
- 决策日志不能代替真实验证，证据指针必须能打开并支持对应结论。
