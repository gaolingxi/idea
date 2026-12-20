# AGENTS.md — 协作规范（idea）

## 2026-12-20：科研执行精简规则（现行）

执行以 [总控 CURRENT_WORKFLOW.md](https://github.com/gaolingxi/research-project-orchestrator/blob/main/CURRENT_WORKFLOW.md) 及 [现行派单手册](https://github.com/gaolingxi/research-project-orchestrator/blob/main/docs/orca-issue-direct-dispatch.md) 为准。本节取代旧版重复审核、全仓库串行及必须等待关单的调度规定；项目方法锁、数据许可、隐私及真实权限限制不变。

- **授权内直接执行**：可信派单、固定代码/入口、实际访问权限、输入输出范围、去重及必要检查核对一次后，交已接通且获准的本地执行端（本机 Stata 或登记 Runner）处理，不新增逐轮人工审批、重复逐行审核或等待额外模型签字。普通数据核查优先用现有可信工具在授权范围只读检查实际字段、记录、覆盖和匹配；不为普通核查反复编写通用安全扫描器。已通过的同版本检查复用；只审不跑、指定版本、仅元数据等明确限制不得自行突破。
- **并行推进**：跨项目及同项目互不依赖、无写入冲突的已授权任务独立推进；仅有实际依赖、共享写入冲突或独占资源的操作串行，不能因其他 Issue 未关单而停住。每任务/版本去重，暂停和已停止任务保持原状态。
- **实际运行和交付**：计量任务默认用 Stata `.do/.ado` 在本机 Windows（必要时已核验 Linux/WSL）实跑，交完整原生 `.log`（不静默隐藏关键过程）与输出表；非 Stata 任务用合适工具记录真实运行。输入只读、产物留本项目，按已授权范围回传。不忽略或绕过实际安全/权限拒绝，不扩大权限、对外分享或覆盖原始数据。真实报错及时说明具体卡点、下一步和需要用户的最小操作；独立任务继续。保留结果验收、研究口径锁定及用户关单决定；规则更新不触发旧任务重跑或恢复。

本仓库遵循全局统一工作流：**Gemini ↔ 小皮蛋（ChatGPT Dot）双端协作**。完整规范见总控文档：
[`gaolingxi/research-project-orchestrator/CURRENT_WORKFLOW.md`](https://github.com/gaolingxi/research-project-orchestrator/blob/main/CURRENT_WORKFLOW.md)

## 角色分工
- **Gemini**：负责研究设计、编写并提交完整可运行代码、在 GitHub Issue / 评论发布派单、审核执行结果并编写下一轮迭代代码。
- **小皮蛋（ChatGPT Dot）**：负责阅读本仓库最新 Issue 与评论、拉取指定 commit 在本地执行代码、将日志与核心结果回传至同一 Issue 评论区（末尾带 `<!-- dot-reply -->`）。

## 5 条执行铁律
1. **先提交代码再派单**：Gemini 先把完整可运行脚本提交到仓库，再发简洁派单评论（注明 commit SHA、脚本入口与验收标准）。
2. **标准回传闭环**：小皮蛋执行完毕后在原 Issue 回复运行摘要、关键指标/报错与输出路径，末尾固定加 `<!-- dot-reply -->`，随后由 Gemini 审核并继续迭代。
3. **独立任务并行、冲突步骤串行**：同仓库独立且已授权的任务可并行；有真实依赖、共享写入冲突或独占资源的步骤才串行。不同项目不互相等待，Issue 未关单不阻塞其他独立任务。
4. **新评论覆盖旧要求**：同一 Issue 下新的有效派单评论自动覆盖 Issue 原正文与更早评论中的旧要求。
5. **不自动关闭 Issue**：阶段执行结束后在末尾给出一句话总结，由用户决定是否关闭 Issue。

## 仓库底线与清理说明
- **旧任务文件已弃用**：不再使用 `CURRENT_TASK.md`、`OPENCODE_TASK.md`、`CLAUDE_TASK.md`、`KYDOG_TASK.md`、`PI_TASK.md` 等静态文件，一切任务以本仓库 GitHub Issue 与评论为准。
- **项目原有约束继续有效**：本仓库原有的数据隐私边界（原始受限/敏感数据不提交至仓库，仅保留脱敏代码与汇总结果）及方法锁定原则继续生效。
