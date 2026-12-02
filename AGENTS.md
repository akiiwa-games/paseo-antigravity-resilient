# antigravity-resilient-provider

Paseo 插件：基于 Paseo 官方 ACP 版 Antigravity provider（`agy acp`）构建的增强版，以独立 provider `antigravity-resilient`（插件 ID `antigravity-resilient-provider`）运行，提供自动上下文压缩、有限次故障恢复、旧会话兼容和可选的额度卡片。

## 技术栈与目录

- TypeScript，只有服务端入口 `index.server.ts`，代码在 `server/`；运行时只依赖宿主提供的 `@getpaseo/plugin`，没有 npm 运行时依赖。
- 测试在 `test/`，用 Node 内置测试运行器；`scripts/` 下是类型检查、安装校验、部署与 live 验证脚本。
- 常用命令：`npm run typecheck`、`npm test`（或 `npm run check`）。

## 权威文档

- [README.md](README.md)：功能说明。
- [docs/INSTALL.md](docs/INSTALL.md)：安装、验证与回滚。
- [docs/UPSTREAM.md](docs/UPSTREAM.md)：上游基线、模块对照和待合入的上游改动。
- [docs/decisions.md](docs/decisions.md)：已确认的关键决议。
- [OVERVIEW.md](OVERVIEW.md)：插件市场简介（另有 `OVERVIEW.zh-CN.md`）。

## 关键决策、写审分离与收尾纪律

1. **提问前先查全本地事实**：调用 `kd_ask_decision` 前，先核查本仓代码和配置、近期提交记录、[docs/decisions.md](docs/decisions.md) 与 [docs/UPSTREAM.md](docs/UPSTREAM.md)。能自行核实的客观事实直接查清推进，不做成卡片打扰用户；同一轮有多个关联的待定分歧时，一次查全合并出卡，不逐题连发。
2. **卡片分级（真实取舍 vs 单动作授权）**：
   - **真实方案取舍（2～3 项）**：只在至少有 2 个真实互斥、都值得权衡的做法时使用；不塞"无故全量还原有效改动"的破坏性陪跑项，也不塞"暂不动 / 以后再看"的空动作凑数项；`context` 只写 1～3 句客观冲突与已查实事实；没有独立代价时 `impact` 留空。
   - **单动作授权确认（1 项）**：只有唯一合理做法，但跨越了未授权的不可逆边界时使用，例如发版、push、跨主机同步、批量删除、对外发送、付费或权限变更。只传 1 个具体动作，写清不可逆影响或授权依据。本仓常规本地提交按本仓流程直接收口，不需每次发卡。
3. **写审分离（改动核心实现时必走）**：改动 `server/` 下的核心运行逻辑（会话生命周期、恢复、压缩、启动与进程管理、额度来源）或多文件实现时，实现完成后须经清洁上下文的只读审查，核对改动边界与回归风险；审查收敛后再汇报完工或发起跨边界授权卡。

## 收尾核对清单（A 类：插件工程）

- 改动关联的 `npm run typecheck` 与相关单元/回归测试已实跑通过，不凭猜测报绿。`test/round2-regressions.test.ts`、`test/round3-regressions.test.ts` 中有几条要求 650 毫秒内结束进程树的计时用例，在高负载的 Windows 机器上会超时；报告时如实写明是哪几条以及原因。
- 门禁或校验逻辑（如登录提示识别、版本门槛、恢复分类）变更后，已做手动变异证伪：临时去掉修复确认测试变红，再恢复变绿。
- 插件源码改动后，在本机用 `paseo plugin reload antigravity-resilient-provider` 热重载，并用 `paseo plugin ls` 确认状态为 `running`；reload 会打断正在运行的本 provider 会话，先确认没有运行中的 `antigravity-resilient` 会话。
- 后台等待脚本、测试或 live 验证产生的子进程已收尾清理，无孤儿进程残留；live 验证创建的测试项目和工作区已删除。
- 发版、push、打 tag 或同步到其他主机（如 LITTLESPRING）属于跨边界动作，先核实 `git status --short` 无临时产物混入，再发 1 选项单动作授权确认卡；常规本地提交按本仓惯例直接收口。
