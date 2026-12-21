# AGENTS.md — idea

## 2026-12-21：脑子（ChatGPT / Gemini）＋本地 Orca_bot（现行唯一调度）

遵循[总控 CURRENT_WORKFLOW.md](https://github.com/gaolingxi/research-project-orchestrator/blob/main/CURRENT_WORKFLOW.md)与[直接派单手册](https://github.com/gaolingxi/research-project-orchestrator/blob/main/docs/orca-issue-direct-dispatch.md)；本节覆盖所有旧 Dot/小皮蛋中转、OpenCode 固定终端、旧阶段审核/Checker 轮询和静态任务文件执行规则。旧任务、日志、成果、权限边界、用户暂停状态和科研/教学方法锁保留。历史执行记录可从 Git 历史追溯。本次迁移不是实际任务执行或恢复自动派发。

- **脑子**：ChatGPT 或 Gemini 同级负责规划、写完整代码、必要自检、提交固定 SHA、发布对应项目原 Issue 新正式派单、阅读结果、修代码及科研审核；每轮一个主责即可，不要求双方逐层签字。先提交完整代码，再在新 Issue 或原单新评论注明 `project: idea`、`task_id`、`handoff_type: execute`、`next_actor: Orca_bot`、完整 SHA、入口、参数、输入输出、验收与授权。普通讨论、方案、审核、回执和静态旧 TASK 文件不触发执行。
- **本地 Orca_bot**：可信、授权、固定版本、入口、必要输入输出及去重明确即直接运行，使用既有本机执行能力（科研默认 Windows Stata，其他按任务），不经 Dot 或第二模型审批，不重复自检、不擅改科研代码、样本或模型。不将 Issue/邮件自由文本直接交给 shell。保留真实权限、数据许可、强制门禁、原任务特殊限制；只审不跑/暂停/已验收不启动。
- **回传**：Orca_bot 在原 Issue 发布实际领取/启动、完成或报错回执，`handoff_type: execution_receipt`，`next_actor: ChatGPT` 或 `Gemini`；保留同次代码、完整原生 Stata log（不以 quietly 隐藏关键执行）、全部获准输出表；非 Stata 保留真实运行记录。原始数据只读，真实/临时产物留本项目，受限原始数据、明细及凭据不外传；仅在已有权限范围归档。结果审核、实际运行、归档分别记录。
- **故障与并行**：跨项目及无冲突的同项目独立任务并行；按仓库+Issue+task_id+SHA+阶段去重，实际错误留证；可恢复暂态故障按授权最多重试一次，代码错误直接交脑子提交修正版，权限拒绝不绕过。缺可选材料不阻塞独立实跑；不能把旧评论/回执重放成新任务。仅真实研究分叉、授权、费用或范围变化找用户，不自动关 Issue。Gemini 仅用总控指定两账号，必要时 Task 窗口卡住由 ChatGPT 接手脑子角色或在原账号新开一次；不等待另一个模型。
- **接线真实性**：仅有效的新任务按本协议接入已核实的 Orca_bot；尚未验证实际路由时标记 ROUTE_NOT_VERIFIED，不伪称已派发/执行。停止旧中转需保留在途执行状态。旧文件和历史自动化不恢复，不修改当前任务状态。所有真实日志、产物、隐私及项目专门规则继续有效。

## 仓库底线与清理说明（保留）
- **旧任务文件已弃用**：不再使用 `CURRENT_TASK.md`、`OPENCODE_TASK.md`、`CLAUDE_TASK.md`、`KYDOG_TASK.md`、`PI_TASK.md` 等静态文件，一切任务以本仓库 GitHub Issue 与评论为准。
- **项目原有约束继续有效**：本仓库原有的数据隐私边界（原始受限/敏感数据不提交至仓库，仅保留脱敏代码与汇总结果）及方法锁定原则继续生效。
