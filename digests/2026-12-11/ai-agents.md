# OpenClaw 生态日报 2026-12-11

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-11 10:12 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-11

## 1. 今日速览

OpenClaw 今日保持高活跃度：24小时内 Issues 更新 500 条（新开/活跃 331，关闭 169），PR 更新 500 条（待合并 286，合并/关闭 214），关闭率约 43%，消化速度较快。今日连发 3 个版本（v2026.12.8 正式版 + 两个 beta），发布节奏密集。社区贡献者高度活跃，roboclaw-bot / tideclaw-bot 自动化 PR 与 @daniel-lxs、@joshavant 等核心贡献者齐头并进。但值得警惕的是，Gateway 长会话性能、更新/升级流程稳定性、消息丢失类 P0/P1 问题仍是积压重灾区。

---

## 2. 版本发布

### v2026.12.8（正式版）
**150 commits · 115 PRs · 37 贡献者**，属大体量迭代版本。完整 release notes 见[官方文档](https://docs.openclaw.ai/releases/2026.12.8)。

### v2026.12.9-beta.1
- **Installed agents**：可直接在 OpenClaw 内登录 Antigravity，登录失败时展示中断原因（#210956, #212366，感谢 @obviyus、@daniel-lxs）
- **Session history**：可在历史会话中搜索命令、失败与文件活动（#212668）

### v2026.12.9-beta.3
- Application previews 与 Gateway 隔离（#217182，感谢 @joshavant）
- **安全收紧**：仅管理员可创建设备 setup code（#215520）——升级后普通用户创建设备配对码的权限将被收回，属行为变更
- 修复长流式回复、完成的 agent run 与 Codex turn 的内存驻留问题

---

## 3. 项目进展

今日 PR 消化量大（214 条合并/关闭），主要推进方向：

- **会话数据治理**：[#218304](https://github.com/openclaw/openclaw/pull/218304)（archived 冷会话可选脱离 live catalog）与 [#218292](https://github.com/openclaw/openclaw/pull/218292)（管理员级精确会话永久清除）落地后，将显著改善长寿命部署的数据库膨胀问题。
- **Control UI 稳定性系列**（针对 #212210 长期断连问题）：[#217651](https://github.com/openclaw/openclaw/pull/217651)（请求无响应时自动重连）、[#217672](https://github.com/openclaw/openclaw/pull/217672)（长会话首页分页）、[#217668](https://github.com/openclaw/openclaw/pull/217668)、[#218104](https://github.com/openclaw/openclaw/pull/218104)（WebSocket 打开期错误恢复）——Web 端体验有整体性提升。
- **安全边界强化**：[#218313](https://github.com/openclaw/openclaw/pull/218313) 限制 MCP 客户端只能使用已授权工具名（修复授权名被当作策略表达式解析的漏洞）；[#217426](https://github.com/openclaw/openclaw/pull/217426) 引入 opt-in 混合身份认证（XL 级 PR，涉及 gateway/cli/web 全栈）。
- **关闭项**：[#218275](https://github.com/openclaw/openclaw/pull/218275)（私有 harness 回复不再承诺自动投递）、[#218291](https://github.com/openclaw/openclaw/pull/218291)（配对节点识别新装 skill）等已关闭，修复合入节奏健康。

总体判断：核心架构（会话状态、投递恢复、认证）正在系统性重构，而非零散打补丁，项目演进质量较高。

---

## 4. 社区热点

| 议题 | 热度 | 诉求分析 |
|---|---|---|
| [#178359](https://github.com/openclaw/openclaw/issues/178359) doctor --fix 无输出挂起 15+ 分钟（49 评论） | 🔥 最高 | 自助修复工具自身不可用，用户失去自救手段，情绪最强烈 |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) prompt-cache 前缀重写导致 21.3M cache-write token 浪费（24 评论） | 高 | 成本敏感型用户的直接经济诉求，已有生产流量数据佐证 |
| [#152981](https://github.com/openclaw/openclaw/issues/152981) Gateway 启动挂起 17 分钟后失败（22 评论） | 高 | 升级回归 + 发布阻塞级 |
| [#209164](https://github.com/openclaw/openclaw/issues/209164) Memory provenance 静默移除 USER.md/MEMORY.md（22 评论） | 高 | 涉及安全设计与数据所有权的产品决策分歧 |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文读取扫描全量 transcript（21 评论） | 高 | 长会话性能痛点，与 #143017 同根 |

---

## 5. Bug 与稳定性（按严重程度）

**P0 / Release Blocker**
- [#214279](https://github.com/openclaw/openclaw/issues/214279) macOS App 启动后无窗口无菜单栏（每次启动重试自身 Gateway 更新）— 无 fix PR
- [#216472](https://github.com/openclaw/openclaw/issues/216472) doctor 拒绝 FTS 表，PRAGMA hidden 列误判为多余列（伴随 12 月 8 日宕机复盘报告）— 标注 fix-shape-clear，待修
- [#213334](https://github.com/openclaw/openclaw/issues/213334) Windows npm→managed 迁移后更新归属检测失败 — 无 fix PR
- [#169844](https://github.com/openclaw/openclaw/issues/169844) Windows Control UI 更新挂死在 "Activating" 且 Scheduled Task 被禁用

**P1 关键**
- [#148707](https://github.com/openclaw/openclaw/issues/148707) 同会话并发 run 挤掉 in-flight turn 导致回复丢失（回归）
- [#187900](https://github.com/openclaw/openclaw/issues/187900) doctor 全模式启动即挂起（Linux）
- [#182369](https://github.com/openclaw/openclaw/issues/182369) Gateway 堆外 RSS 每小时涨 ~0.1 GiB 且内部监控不触发
- [#196512](https://github.com/openclaw/openclaw/issues/196512) Matrix E2EE crypto store 进入不可恢复的 unsafe 状态
- [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载在主线程重复拷贝全部依赖（2.5–11.7s 卡顿）

**有 fix PR 关联的**：#218275（私有回复投递，已关闭）、#212774/#208118（已关闭的会话数据问题）显示 clawsweeper 队列在持续消化。

---

## 6. 功能请求与路线图信号

- **Masked Secrets**（[#10659](https://github.com/openclaw/openclaw/issues/10659)，🦞 高评级 + security 标签）：agent 可用密钥但不可见，配合今日合入方向的 [#218313](https://github.com/openclaw/openclaw/pull/218313)、[#216896](https://github.com/openclaw/openclaw/pull/216896)（SecretRef 解析），安全体系正在成形，**纳入概率高**。
- **会话冷归档/清除**：#218304、#218292 两个 PR 已 ready for review，直接回应 #185111、#211784 等性能诉求，**预计进入下一版本**。
- **acpx/Antigravity 原生 ACP 支持**：#213920 + PR #214198 持续推进，配合 beta.1 的 Antigravity 登录特性，属当前主线方向。
- **Skill Workshop 上下文预算策略**（[#150238](https://github.com/openclaw/openclaw/issues/150238)）：已有 linked PR，处于产品决策阶段。
- **CarPlay 支持**（#97993，已关闭）短期无信号。

---

## 7. 用户反馈摘要

**痛点集中区**：
- 升级即故障：多版本升级路径（npm 全局 / Windows Scheduled Task / macOS App）均有“升级后起不来或更新卡死”的报告（#181662、#213334、#214279）
- 长会话代价：Token 浪费（#143017）、20 秒级上下文读取（#185111）、内存增长（#182369）——重度自托管用户受害最深
- 错误不可诊断：16 处调用点输出同一错误串（#127195）、无日志静默死亡（#160060），用户反复强调“无法定位原因”
- 消息丢失类（#148707、#160762、#203979）是信任级问题，影响生产使用意愿

**正面信号**：新版会话历史搜索、Antigravity 集成受欢迎；自动诊断与 clawsweeper 分诊标签体系被认为方向正确——但工具本身（doctor）频繁挂起削弱了这一优势。

---

## 8. 待处理积压

- [#127195](https://github.com/openclaw/openclaw/issues/127195)（stale，8 月至今）：错误信息无判别码——诊断基础设施欠账，阻塞多个问题的复现定位
- [#10659](https://github.com/openclaw/openclaw/issues/10659)（2 月至今，15 评论）：Masked Secrets，安全需求持续有 👍
- [#31583](https://github.com/openclaw/openclaw/issues/31583)（3 月至今）：exec 工具不继承 skill env 回归，已有 linked PR 但未合入
- [#157605](https://github.com/openclaw/openclaw/issues/1571575)、[#160060](https://github.com/openclaw/openclaw/issues/160060)：stale 状态下的 CPU 飙升与静默死亡，缺 maintainer 回应
- 多个 issue 标记 `clawsweeper:no-new-fix-pr` 长期未配对修复（#181662、#211784、#209888），建议维护者优先清理 12 月新报的 P0（#214279、#216472、#213334），它们直接阻塞用户升级到本日发布的新版本。

**健康度结论**：吞吐高、修复合入快、版本迭代密集，项目处于活跃上升期；主要风险在升级路径可靠性与长会话/大规模部署场景的工程债。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比分析报告
**数据日期：2026-12-11**

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态正处于**高速迭代与工程债集中暴露并存的阶段**：头部项目日均 issue/PR 活动量均达到 500 条量级（GitHub API 上限截断值），版本发布节奏密集（两项目当日均发布 3 个版本）。共性特征明显：**v1.0 后的“成熟度冲刺”与“大重构消化期”同时发生**——升级路径可靠性、长会话性能、消息投递可靠性成为横跨所有项目的信任级问题。同时，安全体系（密钥管理、认证边界、工具授权）和会话数据治理（冷归档、压缩、溯源）正在从零散补丁走向系统性架构设计。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 331，关闭 169，关闭率 ~43%） | 500（新开/活跃 428，关闭 72，关闭率 ~17%） |
| PR 更新（24h） | 500（待合并 286，合并/关闭 214） | 500（待合并 387，合并/关闭 113） |
| 今日 Release | 3（v2026.12.8 正式版 + 2 个 beta） | 3（v1.0.1、v1.0.2、canary） |
| 单版本体量 | 150 commits / 115 PRs / 37 贡献者 | v1.0.1 打包 ~311 PRs |
| P0/P1 开放问题 | 4 个 P0 + 6 个 P1（升级/长会话集中） | 1 个 P1（守护进程泄漏）+ 大量 P2 桌面回归 |
| CI 状态 | 未报告红灯 | canary 7 个 job 失败（#163973） |
| 健康度评估 | **活跃上升期**：消化快、架构重构系统化，但升级路径是重灾区 | **v1.0 后收尾期**：交付迅速但新 UI 回归集群 + CI 红灯构成风险 |

**关键差异**：OpenClaw 的 issue 关闭率（43%）约为 Hermes（17%）的 2.5 倍，但 Hermes 的 P1 数量更少、问题分布更集中在单一回归源（桌面重设计）。OpenClaw 的风险是**升级即故障的多路径系统性问题**；Hermes 的风险是**新 UI 强制默认引发的社区信任摩擦**。

---

## 3. OpenClaw 在生态中的定位

**优势**：
- **消化速度领先**：43% issue 关闭率 + 214 条 PR 合并，修复合入节奏在同类中属第一梯队；核心架构（会话状态、投递恢复、认证）是系统性重构而非打补丁。
- **发布节奏密集且粒度细**：同日并行正式版与 beta 通道，安全收紧（如 #215520 配对码权限回收）敢于做行为变更。
- **自动化分诊体系**（clawsweeper）+ 自动化 PR bot，运维规模化能力较成熟。

**技术路线差异**：
- OpenClaw 重心在 **Gateway 架构、多协议桥接（Matrix E2EE、ACP/Antigravity）、会话数据治理**——面向“长寿命自托管部署”。
- Hermes 重心在 **桌面端分发、IM 多端桥接（WhatsApp/Teams）、文件工具架构与真实 I/O 测试体系**——面向“个人常驻助手 + 多客户端”。

**社区规模对比**：两者 24h 活动量均触顶 GitHub API 上限，绝对规模难分伯仲；但 OpenClaw 的问题集中度（49 评论的 P0 级 doctor 挂起）显示其**重度自托管/生产用户占比更高**，而 Hermes 的反馈（桌面 UI、Microsoft Store、WhatsApp）显示其**消费级/桌面用户占比更高**。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw 证据 | Hermes Agent 证据 | 信号强度 |
|---|---|---|---|
| **升级/更新路径可靠性** | #214279、#213334、#169844、#152981（升级回归阻塞发布） | #144754（launchd 判定 fails closed）、#143577（doctor 警告不可操作） | 🔥 极强 |
| **长会话/长时运行稳定性** | #185111（全量 transcript 扫描）、#182369（RSS 增长）、#143017（token 浪费） | #121095（守护进程泄漏）、#108215（MCP 会话卡死）、#107149（git lock 残留） | 🔥 极强 |
| **消息投递可靠性/静默失败** | #148707（并发挤掉 in-flight turn）、#160762、#203979 | #20143（WhatsApp 丢消息）、#113578（Teams 附件 400）、#147573 | 高 |
| **会话压缩与持久化治理** | #218304/#218292（冷归档/永久清除） | #143379（DOC-CHAIN RFC，142 评论）、#165563（状态压缩） | 高 |
| **密钥与凭证治理** | #10659 Masked Secrets + #218313/#216896 | #137924（Workspace 插件凭证规范） | 中高 |
| **诊断工具（doctor）可用性** | #178359、#216472、#187900（doctor 自身挂起） | #143577（doctor 警告无指引） | 中 |

**结论**：升级路径与长时运行稳定性是生态级共性痛点——这本质上是“个人 AI 助手从尝鲜工具走向常驻基础设施”过程中必须偿还的工程债。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| **形态重心** | Gateway/服务端架构 + Control UI，自托管服务器为核心 | 桌面端 + IM 桥接（WhatsApp/Teams）+ Microsoft Store/Docker 全渠道分发 |
| **目标用户** | 重度自托管、生产部署、大规模长寿命部署用户 | 个人消费者 + 常驻桌面用户 + IM 重度用户 |
| **技术架构焦点** | 会话状态/投递恢复/混合身份认证、MCP 工具授权边界、多 agent 互操作（ACP/Antigravity） | 文件工具模块化（14 模块迁移）、FileLedger 纯状态抽象、真实 I/O + Hypothesis 测试、构建性能 |
| **安全模型** | 主动收紧（配对码权限、MCP 工具名白名单、opt-in 混合认证） | 凭证规范化路线 + consent 记忆（#168039） |
| **当前最大债务** | 升级路径 + Gateway 长会话性能 | 桌面重设计回归集群 + canary CI 红灯 |

---

## 6. 社区热度与成熟度

**活跃度分层**（均触顶 500/日，以关闭率与问题结构区分）：

- **快速迭代 + 高消化层（OpenClaw）**：关闭率 43%，安全/架构类大 PR（#217426 XL 级全栈认证）持续合入，处于**活跃上升期**。但 P0 积压（4 个无 fix PR）表明速度与质量的张力正在积累。
- **交付冲刺 + 回归消化层（Hermes Agent）**：v1.0 稳定线交付迅速（311 PR 打包为 patch），但关闭率仅 17%，新开 issue（428）远超关闭——处于**“大重构消化期”**，桌面回归 tracker（#163051）与 RFC 议题（#143379，142 评论）显示社区讨论重心正从功能转向设计债。

**成熟度判断**：两者均已越过“能否用”阶段，进入“能否长期可靠运行”阶段；OpenClaw 偏生产可靠性巩固，Hermes 偏消费者体验对齐。

---

## 7. 值得关注的趋势信号

1. **“升级即故障”将成为生态级分水岭**：多项目同时报告 npm/桌面/Scheduled Task/launchd 多路径升级失败，AI 助手作为常驻服务的自更新能力是下一个竞争壁垒。诊断工具（doctor）自身不可用进一步放大此问题——**可诊断性基础设施（错误判别码、结构化日志）是当前最被低估的投资方向**。

2. **长会话经济性浮出水面**：OpenClaw 的 21.3M cache-write token 浪费案例表明，长寿命 agent 的 token/内存/上下文成本已成为可量化的用户诉求，会话压缩 + 冷归档 + 溯源（doc-chain）是明确演进方向，两项目均有对应 PR/RFC 推进。

3. **安全边界从“功能”转向“默认收紧”**：密钥掩码、工具名白名单、设备配对权限回收、插件凭证规范化——agent 获得执行权后的最小权限设计正在产品化。

4. **“新 UI 未对齐旧功能前不应设为默认”**（Hermes #163051 的核心诉求）是跨项目可复用的发布策略教训：重体力用户的功能回退容忍度极低。

5. **对开发者的启示**：若构建 agent 基础设施，优先投资——① 更新/回滚可靠性，② 诊断码与可观测性，③ 会话生命周期治理（压缩/归档/清除），④ 投递语义保证（并发 turn、静默失败）。这四项恰是两个头部项目当前最痛的位置。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-11

## 1. 今日速览

Hermes Agent 今日保持极高活跃度：过去 24 小时 Issues 更新达 500 条（新开/活跃 428，关闭 72），PR 更新 500 条（待合并 387，已合并/关闭 113），发布 3 个新版本（v1.0.1、v1.0.2 及最新 canary）。项目刚完成 v1.0 稳定线的一系列 patch 收尾，v1.0.1 将 v1.0.0 以来约 311 个 PR 打包为稳定发布，v1.0.2 补齐了桌面端分发产物（macOS / Windows / Linux AppImage / Microsoft Store / Docker / Cloud）。与此同时，12-02 合入的桌面端重设计（#152168）引发的回归问题持续发酵，成为当前 Bug 集中区；canary CI 有 7 个 job 失败（#163973）值得发布管线关注。整体来看，项目处于“v1.0 后高强度收尾 + 大重构消化期”，贡献流以修复和架构清理为主。

## 2. 版本发布

- **v1.0.2**（12-10）：补丁版本，补齐 v1.0.1 遗漏的桌面构建：macOS (.dmg/.zip)、Windows 安装包（x64/arm64/universal）、Linux AppImage（x64/arm64）、Microsoft Store 应用、Docker 及 Cloud。迁移提示：若此前从 v1.0.1 升级后发现缺少桌面安装包，应直接升级到 v1.0.2。
- **v1.0.1**（12-10）：将 v1.0.0 以来约 **311 个已合并 PR** 汇总为稳定发布，覆盖 CLI、安装器、Microsoft Store、Docker 与 Hermes Cloud。注意：完整精选发布说明将随 v1.1.0 提供。
- **canary.20261211T065518Z-v1.0.1**（12-11）：日常 canary 构建，当前 CI 为红色状态（见下文 Bug 部分 #163973）。

无破坏性变更声明；v1.0.1/v1.0.2 均定位为 patch。

## 3. 项目进展

今日合入/关闭的重要 PR 主要集中在桌面端回归修复、文件工具架构重构和构建性能：

- **#167492**（已合入）[refactor(files)](https://github.com/NousResearch/hermes-agent/pull/167492)：将 14 个扁平文件工具模块迁移至 `tools/builtin/files/`，纯结构迁移，无行为变更——文件工具家族架构现代化的第一步。
- **#167524 / #167525**（进行中）：将 `ShellFileOperations` 拆为 Shell/Linter/Searcher 三个协作器；把 51 个 mock 测试文件（14,284 行）替换为 8 个真实 I/O + Hypothesis 测试套件（2,609 行），lint.py 分支覆盖率从 52.3% 提升至 88.5%。
- **#167493**：文件陈旧度状态统一为纯 `FileLedger`，允许远程后端全量覆写而非依赖宿主 `os.stat`。
- **#167981 / #168008**（已关闭）→ **#168038**（统一后继）：Web/Webapp/Desktop 构建优化合并为共享基础设施，Docker 与 Nix 构建同步提速——小内存 VPS 上 `hermes update` 的 web 构建从约 1 分钟显著下降。
- **#165563**（已关闭）：会话状态压缩——7 天重试窗口后压缩已结算的 admission 结果行，直接服务内存/状态膨胀问题。
- **#167700**：修复压缩（overflow recovery）期间的会话保持与 Stop 竞争，关联 #144116 的回放死循环类问题。
- **#168039**：MCP elicitation 记住已授权的 consent 表单，避免每次调用都弹确认。

合计：113 个 PR 合入/关闭，文件工具子系统重构与桌面回归修复是本日主线，项目在 v1.0 后继续以约每 patch 300+ PR 的速度推进。

## 4. 社区热点

- **#143379**（142 条评论）[RFC: DOC-CHAIN SUBSTRATE'S NETWORK](https://github.com/NousResearch/hermes-agent/issues/143379)：关于持久化记录、来源溯源与压缩治理的架构 RFC，是长期讨论最热烈的社区设计议题，关注 agent 会话压缩后如何保留可再读、可治理的持久文档链。
- **#163973**（46 条评论）[Canary 构建失败](https://github.com/NousResearch/hermes-agent/issues/163973)：最新 canary 有 7 个 job 失败，install-e2e-red 问题由 CI bot 持续跟踪——发布管线健康度是社区高度关注点。
- **#121095**（24 条评论）[browser_exec 残留守护进程](https://github.com/NousResearch/hermes-agent/issues/121095)：P1 级别，browser-use 后端每次调用后遗留无超时的 `browser_harness.daemon` 进程，长期运行用户受影响最重。
- **#163051**（11 条评论）[桌面重设计回归 Tracker](https://github.com/NousResearch/hermes-agent/issues/163051)：官方汇总 #152168（12-02 合入，新桌面 UI 成为默认）以来的全部回归，反映社区对“新 UI 强制为默认”的强烈反馈。
- **#152798**（11 评论，3 👍）[跨客户端 pin 状态回滚](https://github.com/NousResearch/hermes-agent/pull/152798 之外的 issue 链接见原文)：多客户端用户取消固定会话后被本地 stale pin 列表回写覆盖，是典型的多端同步痛点。

## 5. Bug 与稳定性

按严重程度排列：

| 级别 | 问题 | 状态 |
|---|---|---|
| **P1** | [#121095](https://github.com/NousResearch/hermes-agent/issues/121095) `browser_exec` 完成后遗留永不退出的 browser_harness 守护进程 | 无明确 fix PR |
| **P2** | [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) 最新 canary 7 个 CI job 失败（install-e2e-red） | 发布管线追踪中 |
| **P2** | [#126622](https://github.com/NousResearch/hermes-agent/issues/126622) Windows 上 `write_file` 永久拒绝写入（`st_ctime_ns` 来源不一致） | 相关方向 PR #167493（FileLedger 重构）可能触及 |
| **P2** | [#144116](https://github.com/NousResearch/hermes-agent/issues/144116) "Clean EOF" 被误判为 token 截断，残留 stub 消息导致会话回放死循环 | 相关：PR #167700（压缩期会话保持） |
| **P2** | [#150690](https://github.com/NousResearch/hermes-agent/issues/150690) 网关 Group Chat 在非创建者 profile 视图中从侧边栏消失（v0.22.6 回归） | 桌面重设计 tracker 涵盖 |
| **P2** | [#162911](https://github.com/NousResearch/hermes-agent/issues/162911) 新桌面 shell 丢失分组/排序控件，每 agent 最多显示 3 个聊天 | 有 3 👍，重设计回归 |
| **P2** | [#108215](https://github.com/NousResearch/hermes-agent/issues/108215) macOS daemon 重启后 `computer_use` 永久卡死（MCPError 未分类为会话关闭） | 无 fix PR |
| **P2** | [#167593](https://github.com/NousResearch/hermes-agent/issues/167593) 桌面端答案被折叠进 "Worked for" 折叠条后不可见 | 今日新报告 |
| **P2** | [#107149](https://github.com/NousResearch/hermes-agent/issues/107149) 被杀死的 git 子进程遗留 `<index>.lock`，checkpoint 永久失败 | 无 fix PR |
| **P2** | [#20143](https://github.com/NousResearch/hermes-agent/issues/20143) WhatsApp 自聊模式静默丢弃用户自身群消息 | 无 fix PR |

另有 #167598/#168032（Webapp 把本地网关读作"this computer"的系列小问题）今日已有对应 fix PR 提交，响应较快。

## 6. 功能请求与路线图信号

- **#17215**（3 👍，10 评论）：[通过 agent 执行 shutdown/reboot 的可配置开关](https://github.com/NousResearch/hermes-agent/issues/17215)——目前列在无条件黑名单中，用户希望有 opt-in 路径，讨论持续近 8 个月。
- **#147984**：[headless 主机上 webapp 打印 SSH 隧道命令 + `hermes webapp --publish`](https://github.com/NousResearch/hermes-agent/issues/147984)——配合今日活跃的 webapp 修复 PR（#168032、#168023），headless/Webapp 路线明显是当前投入方向，此需求很可能被纳入。
- **#149251 + #164561**：Multi Chat Web Dashboard 插件 + 配套只读 `GET /api/pty/status` API，两个 PR 相互依赖且均已处理完 review 意见，处于“等待上游合入”状态，属于即将落地的新能力。
- **#137924**：Google Workspace token 的插件凭证规范化路线（catalog rule 11），是插件凭证体系长期路线图的一部分。

## 7. 用户反馈摘要

- **桌面重设计不满集中**：12-02 新 UI 成为默认后，重体力用户普遍反映侧边栏能力退化（#162911：分组/排序消失、3 聊天上限）、多端 pin 状态不同步（#152798）、群聊在不同 profile 下“消失”（#150690）。核心诉求是**不要在新 UI 未对齐旧功能前将其设为默认**。
- **长时运行稳定性是真实痛点**：browser 守护进程泄漏（#121095）、MCP 会话卡死（#108215）、git lock 残留（#107149）均来自把 Hermes 当作长期常驻服务的用户。
- **消息投递可靠性**：Teams 附件 400 错误（#113578）、WhatsApp 丢消息（#20143）、TTS 编码降级（#84102）、cron 通知渲染成用户消息（#147573）——IM 桥接用户对“静默失败”容忍度极低。
- **运维体验待改善**：#143577 中 `hermes doctor` 对 1GB uv 缓存的警告文案让用户无从下手；#144754 的 launchd 更新义务判定逻辑“fails closed”让升级流程卡死——安装/更新路径的可用性反馈偏负面。
- 正面信号：v1.0.x 快速补齐桌面分发产物、构建性能优化（#168038）针对低配 VPS 用户、测试从 mock 换成真实 I/O（#167525）都获得社区认可方向。

## 8. 待处理积压

- **#108387**（9 评论）：macOS Chrome bundle-identity 冲突在当前 main 复现，且指向 canonical needs-decision 线程 #33155——9 月至今未决，涉及 macOS 平台核心决策。
- **#151519**（needs-decision）：远程 primary 模式下 Desktop 每次启动仍强拉本地 gateway，无关闭方式，与既定设计 #91564 相悖。
- **#113578**（needs-decision，9 月起）：Teams 适配器无法发送文档，双路径失败，11 条评论未收敛。
- **#137924**（10 月起）：Google Workspace 凭证路线，20 条评论，涉及插件凭证治理规则，等待维护者拍板。
- **#143379**：142 条评论的核心架构 RFC（doc-chain substrate），若能进入 v1.1 议程将解决压缩/持久化设计债。
- **#121095**（P1）：browser 守护进程泄漏，9 月底报告至今无修复 PR，作为当前唯一 P1 开放 issue 应优先排期。

---

**健康度小结**：吞吐极高（日均 ~500 issue/PR 活动、~100+ 合入），v1.0 稳定线交付迅速；但桌面重设计引入的回归集群与 canary CI 红灯构成当前最大风险，建议维护者优先收口 #163051 tracker 与 #163973 发布管线问题。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*