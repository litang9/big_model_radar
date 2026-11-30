# OpenClaw 生态日报 2026-11-30

> Issues: 401 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-11-30 01:55 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-11-30

## 1. 今日速览

OpenClaw 今日保持高活跃度：过去 24 小时 Issues 更新 401 条（新开/活跃 214，关闭 187），PR 更新 500 条（待合并 275，已合并/关闭 225），单日约 901 条动态，属于头部开源 AI 助理项目水平。当日发布 2 个新版本：稳定版 **v2026.11.12**（122 commits / 89 PRs / 38 位贡献者）与 **v2026.12.1-beta.2**。整体节奏稳定，Issue 关闭率（约 46.6%）与 PR 处理量均维持健康区间；但升级链路（update/doctor）相关的高优先级 Bug 持续累积，是当前最大的稳定性风险来源。

## 2. 版本发布

### v2026.11.12（稳定版）
- **规模**：122 commits、89 PRs、38 位贡献者，发布说明与 changelog 内容一致（[docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/202)）。
- 属于常规稳定版节奏，建议 npm 全局安装用户按标准 `openclaw update` 流程升级。

### v2026.12.1-beta.2（Beta）
**亮点**：
- 📧 **邮件触发安全加固**：Email 触发现在要求已认证的发件邮箱与白名单地址匹配（#206758，感谢 @daniel-lxs）——这是行为变更，使用 email trigger 的用户升级后需确认发件邮箱与白名单一致，否则触发将失效。
- 🛠️ **超大工具结果恢复**：被截断的工具调用结果现在会恢复末尾内容，而不是在聊天转录中丢失细节（#206880, #201795）。

**迁移注意**：Beta 通道用户应优先验证 email 白名单匹配逻辑；结合下文多个 update/doctor 相关 Bug，稳定版用户在升级 2026.11.10+ 前建议先备份 `~/.openclaw/state/` 目录。

## 3. 项目进展

今日 PR 活动以小型修复为主，多个高价值修复已进入 "ready for maintainer look" 状态：

- **[#208084](https://github.com/openclaw/openclaw/pull/208084) Memory Import 保留选中 agent**：修复从 Ada 设置页打开导入时误导入到 Main 的错位问题（ux-friction，含截图证明）。
- **[#208706](https://github.com/openclaw/openclaw/pull/208706) 保留未发送的聊天草稿**：修复 ArrowUp 召回历史提示词时覆盖草稿、刷新后不可恢复的数据丢失级 UX 问题。
- **[#208704](https://github.com/openclaw/openclaw/pull/208704) Bedrock 长会话 thinking block 修复**：长 Claude 会话在 Amazon Bedrock 上报 "thinking block bound to a different conversation"，根因是 Bedrock Converse 路径缺少 `thinking-binding` beta 头。
- **[#208699](https://github.com/openclaw/openclaw/pull/208699) Claude 账户限额自动轮转**（P1, XL, 安全审查中）：一个 Claude 账户达到周限额时自动切换到另一账户并保留当轮已完成的工作，直接回应了 Issue #201855。
- **[#208693](https://github.com/openclaw/openclaw/pull/208693) ACP 提示词断线后补投**（P1, message-loss）：修复桥接重连后编辑器侧等待无响应的投递丢失。
- **[#208281](https://github.com/openclaw/openclaw/pull/208281) Gmail 非 UTF-8 邮件正确解码**：ISO-8859-1 编码正文此前静默变成 U+FFFD 乱码（data-loss 级）。
- **[#204987](https://github.com/openclaw/openclaw/pull/204987) Settings 深度链接高亮**（XL, 已含证明）：`/settings/infrastructure#gateway.publicOrigin` 类链接直接定位并展开目标设置行。

整体看，当日推进以 **消息丢失/会话状态修复 + Web UI 细节打磨** 为主线，配合 v2026.11.12 的合并量（89 PRs），项目整体向前迈进明显，但多项大号修复（#208699、#206265、#208400）仍在验证阶段。

## 4. 社区热点

- **[#204775](https://github.com/openclaw/openclaw/issues/204775)（100 评论）** 预发布更新设计：@obviyus 追踪 `main` 分支上 OpenClaw 更新路径的设计与状态——用户在 Control UI 点 Update 后几分钟内应完成新版本分发。该 issue 成为升级链路问题的讨论中心，与下文多个 update/doctor Bug 呼应，**升级体验是当前社区最集中的诉求**。
- **[#178359](https://github.com/openclaw/openclaw/issues/178359)（35 评论，P1）** `doctor --fix --non-interactive` 空转 15+ 分钟无输出，始终到不了 agent DB 修复步骤（macOS）。自 10 月报出仍未修复。
- **[#191476](https://github.com/openclaw/openclaw/issues/191476)（18 评论，已关闭）** Matrix 房间 image_generate 完成后卡死 "Plugin matrix consumer is closed"。
- **[#203442](https://github.com/openclaw/openclaw/issues/203442)（17 评论）** 升级激活阶段 doctor 报 "Plugin deepseek Doctor source must be prepared"。
- **[#205007](https://github.com/openclaw/openclaw/issues/205007)（12 评论）** 一条被标记为安全审查的用户投诉，声称设备被"完全接管"，实际内容指向 Go 标准库 BSD 许可——**疑似非项目相关的误报/求助帖**，建议维护者尽快甄别处理以免占用安全审查带宽。

## 5. Bug 与稳定性（按严重度排列）

| 优先级 | Issue | 问题 | Fix PR |
|---|---|---|---|
| **P0** | [#207162](https://github.com/openclaw/openclaw/issues/207162) | 2026.11.10 生产事故：SQLite WAL sidecar inode 被 live Gateway 下替换 → B-tree 损坏 + SIGKILL（Linux ext4） | ❌ 无 |
| **P0** | [#202518](https://github.com/openclaw/openclaw/issues/202518) | claude-cli 长会话 sessions_spawn/yield 后 run 不关闭，后续轮次复用死会话 | ❌ 无 |
| **P0** | [#203065](https://github.com/openclaw/openclaw/issues/203065) | macOS app 内置 Gateway 卡在 2026.11.4 不被替换 → 凭据恢复死循环 | 🔄 有修复思路（fix-shape-clear + queueable-fix） |
| **P0** | [#201472](https://github.com/openclaw/openclaw/issues/201472) | 无 processNamespace 的死 Gateway 锁阻塞维护并回滚 2026.11.5 更新 | 🔄 关联 PR open |
| **P0** | [#201468](https://github.com/openclaw/openclaw/issues/201468) | macOS 启动告警给出泛化凭据恢复步骤（bundled CLI 拒绝旧版 schema 迁移） | 🔄 关联 PR open |
| **P1** | [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm 更新期间 Gateway 停机约 19 分钟，且每次发布停机时间增长 | ❌ 无 |
| **P1** | [#169797](https://github.com/openclaw/openclaw/issues/169797) | 回归：单 CPU 主机 Gateway 内存 2.5×、启动与首答慢 3–5× | ❌ 无 |
| **P1** | [#190307](https://github.com/openclaw/openclaw/issues/190307) | Gateway 重启后大量 agent 永久 "degraded"（admission 超时） | ❌ 无 |
| **P1** | [#185111](https://github.com/openclaw/openclaw/issues/185111) | 23 万事件会话上下文读取需 19–25 秒（先全量扫描再裁剪） | ❌ 无 |
| P2 | [#194334](https://github.com/openclaw/openclaw/issues/194334) | 回归：MCP stdio runtime 无法被驱逐，绕过 idleTtl 配置 | ❌ 无 |
| P2 | [#207086](https://github.com/openclaw/openclaw/issues/207086) | Discord 在 2000 字符切分原始 markdown 后再转表格，长表格部分裸露管道符 | ❌ 无（fix-shape-clear） |

**共性结论**：P0 集中在**升级/激活链路**（尤其 macOS app 与 Gateway 版本错位），且 #207162 报告了首个 2026.11.10 上的数据损坏级现场事故，建议作为下个补丁版的最高优先事项。

## 6. 功能请求与路线图信号

- **[#170997](https://github.com/openclaw/openclaw/issues/170997)** CJK bigram 分词器（关联 PR open）：中文双字查询在 trigram 下 0 命中，CJK 用户的刚需，**很可能进入下一版本**。
- **[#138990](https://github.com/openclaw/openclaw/issues/138990)** 前台 WebChat 长任务强制检查点与让出（needs-product-decision）：与 PR #206265（side-effect 预算，#204076）方向互补，说明 **agent 循环/失控行为治理**正在形成一条清晰的工作流。
- **[#183048](https://github.com/openclaw/openclaw/issues/183048)** 出站队列 `unknown_after_send` 条目的 CLI 检查/结算工具（diamond lobster，Slack 消息丢失）。
- **[#184803](https://github.com/openclaw/openclaw/issues/184803)** Talk 通话关闭/替换语音任务回执选项。
- **[#130247](https://github.com/openclaw/openclaw/issues/130247)** cron 任务终止条件（--until / --max-runs）。
- **[#208697](https://github.com/openclaw/openclaw/pull/208697)** 浏览器 tab 显式交接原型（今日新开 PR）：主动以"原型供评审"姿态提交，是维护者探索 browser 扩展边界的新信号。

## 7. 用户反馈摘要

- **升级焦虑普遍**：多个 issue 反映 `openclaw update` 后 Gateway 停机时间过长（#181662 的 19 分钟）、版本错位导致凭据循环（#203065、#201468），用户明确表达"不敢随意升级"。
- **长期生产用户的不满**：#161378 报告团队苦战两个月 Gateway/SQLite 冻结与锁故障后**回滚到 2026.7.35 LTS** 才恢复正常——说明 2026.8→2026.9 的稳定性回归已造成用户流失风险。
- **重度会话用户痛点**：23 万事件会话 19–25 秒上下文读取（#185111）、HEIC 图片查看失败且每次泄漏 250–400 MB RSS（#163107），显示长会话/多媒体场景的资源管理仍是短板。
- **正面信号**：社区贡献质量高，PR 普遍带可复现说明、修复证明与截图；bug 报告结构化程度极高（bug type / 环境 / 步骤），ClawSweeper 自动分流标签体系运转成熟。
- **凭证与配额管理**：多位用户在 claude-cli 限额轮转（#201855、#168231）与设备 token 自轮转死锁（#189206）上受挫，PR #208699 若合入将显著改善。

## 8. 待处理积压（维护者关注）

- **[#178359](https://github.com/openclaw/openclaw/issues/178359)**（P1，10-20 报出，35 评论）：doctor --fix 挂起 15+ 分钟，影响所有自助修复流程，已挂 `no-new-fix-pr` 一个月。
- **[#204775](https://github.com/openclaw/openclaw/issues/204775)**（100 评论）：更新路径设计追踪 issue，是多个 P0 升级 Bug 的母题，建议优先推进。
- **[#185111](https://github.com/openclaw/openclaw/issues/185111)**（P1）：大 transcripts 的上下文读取性能问题，无 fix PR。
- **[#190307](https://github.com/openclaw/openclaw/issues/190307)**（P1）：多 agent 大规模部署（35 agents）重启后永久 degraded，长期无 fix。
- **[#124306](https://github.com/openclaw/openclaw/issues/124306)**（P2，stale，data-loss 风险）：exec 审批卡不提示目标路径是挂载点——安全审批的信息完整性问题。
- **[#187350](https://github.com/openclaw/openclaw/issues/187350)**：每次启动重扫 6,495 个文件、耗 58 秒的插件元数据快照，Docker/NAS 用户启动需 157–245 秒。
- **PR 积压**：#137895（voice-call 告别音频，9 月至今 waiting on author）、#200486（crabbox 主机重启后的 staging 恢复，11-17 提交）等长龄 PR 待作者响应或维护者接手。

---
*数据来源：GitHub API（openclaw/openclaw），统计窗口 2026-11-29 ~ 2026-11-30。本报告基于展示的前 50 条 Issues / 30 条 PRs，全量动态请以仓库为准。*

---

## 横向生态对比

# 个人 AI 助手/智能体开源生态横向对比分析 · 2026-11-30

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**规模化竞争与工程化收敛并行**的阶段：头部项目日动态量级均达数百条（OpenClaw ~901 条，Hermes Agent ~1000 条），社区贡献结构化、专业化程度接近成熟基础设施项目。功能竞争焦点从“能力叠加”（工作流、多渠道、插件生态）转向**可靠性、升级安全与会话状态管理**——这是自主智能体走向生产环境必经的信任门槛。同时，CJK 本地化、Windows 兼容、企业级安全（mTLS、白名单）成为差异化竞争的新战场。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 401（新开/活跃 214，关闭 187） | 500（新开/活跃 298，关闭 202） |
| PR 更新（24h） | 500（待合并 275，合并/关闭 225） | 500（待合并 380，合并/关闭 120） |
| Release | v2026.11.12 稳定版（122 commits/89 PRs/38 人）+ v2026.12.1-beta.2 | 2 个 canary（v0.23.5，约日发两次） |
| Issue 关闭率 | ~46.6% | ~40% |
| **健康度评估** | **中上，风险偏高**：处理吞吐健康，但 P0 升级链路 Bug 密集，含首例数据损坏事故（#207162），LTS 回滚个案已现 | **良好**：双日发 canary 高频迭代，P0 state.db 误恢复已闭环；但 PR 积压严重（380 待合并 vs 120 关闭，PR 清算率 ~24%），Windows 质量债累积 |

## 3. OpenClaw 在生态中的定位

**优势**
- **社区成熟度最高**：ClawSweeper 自动分流标签体系运转成熟，PR 普遍带可复现说明与修复证明，38 人参与单个稳定版，贡献者基盘深厚。
- **企业/多渠道能力领先**：Claude 账户限额自动轮转（#208699）、Bedrock/AWS 支持、Gmail/Matrix/Discord/Talk 多通道接入、ACP 桥接，明显面向重度生产与团队用户。
- **发布治理规范**：稳定版 + Beta 双通道并行，changelog 与发布说明一致性高。

**技术路线差异**
- OpenClaw 以 **Gateway 为核心的常驻服务架构**（因此升级/停机/凭据恢复成为其系统性风险源）；Hermes Agent 更偏 **Desktop/桌面端 + worker/kanban 调度模型**，风险集中在 renderer 资源、worker 进程生命周期与 Windows 兼容。
- OpenClaw 用 SQLite/事件级 transcript 存储（23 万事件会话 19–25s 读取暴露全量扫描架构瓶颈）；Hermes 的痛点是 state.db 无界增长（~1 GB）。

**规模对比**：两者日动态量级相当（~900 vs ~1000），OpenClaw 单版本合并量大、贡献者多，社区组织化程度更高；Hermes 新 issue/PR 增速更快但 PR 消化能力不足。

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **会话/消息零丢失** | 两者 | OpenClaw：ACP 断线补投（#208693）、草稿保留、超大工具结果恢复；Hermes：20s receipt timeout 毒化整轮对话（#147839）、session 永久静默（#139532）。用户共识：“宁可慢也不能丢” |
| **SQLite/state 存储可靠性** | 两者 | OpenClaw：WAL sidecar 损坏（P0 #207162）、23 万事件性能；Hermes：state.db 活锁误恢复、`database is locked`、无界增长 |
| **CJK/中文本地化** | 两者 | OpenClaw：bigram 分词器（#170997）；Hermes：中文短词搜索排序修复（#161656 → #134779）——中文用户群已是不可忽视的基本盘 |
| **agent 失控治理与检查点** | 两者 | OpenClaw：长任务强制检查点（#138990）+ side-effect 预算；Hermes：生命周期 guard 精度（#105758）、技能自改进质量把控（#136931） |
| **数据备份/防丢失** | 两者 | OpenClaw：用户被建议手备份 `~/.openclaw/state/`；Hermes：#12238（29 👍，呼声第一）内置 agent 数据自动备份与版本控制 |
| **依赖与供应链安全** | 两者 | OpenClaw：email 触发白名单加固；Hermes：av 撤包修复、FFmpeg CVE 群 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多渠道通信、多模型/多账户（Claude 限额轮转）、Web UI/Control UI 治理、企业部署 | 可视化 Workflows 编辑器（三端）、插件生态（hermes-stage/scout/LinkBunny）、技能自改进、RFC 层架构治理（DOC-CHAIN） |
| 目标用户 | 生产级重度用户/团队、多平台部署（macOS app、npm、Docker/NAS）、AWS 企业客户 | 桌面个人用户优先（macOS M 系列 DMG），Windows 用户占比高但体验差，“二等公民” |
| 技术架构 | 常驻 Gateway + 事件级 transcript + Control UI 升级分发链 | Desktop renderer + kanban/cron worker 调度 + state.db + provider 插件体系 |
| 发布策略 | 日期版本稳定版 + Beta 双通道 | canary 每日双发，激进迭代 |
| 风险特征 | 升级/激活链路 P0 集中，数据损坏事故已发生 | session-state 可靠性 + Windows 兼容，PR 积压 |

## 6. 社区热度与成熟度分层

- **快速迭代期**：Hermes Agent——日发双 canary、issue 增速最快、功能扩张（工作流编辑器、mTLS），但 PR 清算率仅 ~24%，属典型的“跑得快、债在涨”阶段；Windows 质量债和决策悬置 issue（#105758 挂 3 个月）是成熟度短板。
- **质量巩固期**：OpenClaw——高吞吐同时保持 ~46.6% 关闭率和规范化发布治理，但正被升级链路 P0 债务反噬：#207162 数据损坏事故、LTS 回滚个案（#161378）表明 2026.8→2026.9 的回归已造成真实用户流失，**正处于从“扩张”转向“还债”的关键窗口**。
- 两者社区均有强结构化 bug 报告文化和高价值贡献者，均出现安全审查带宽被误报占用的情况（OpenClaw #205007），提示头部项目均需投入社区治理资源。

## 7. 值得关注的趋势信号

1. **可靠性 > 功能成为核心竞争力**：两个头部项目的 P0/P1 均集中于“消息丢失、会话状态、升级停机”，用户宁可放弃新功能——智能体赛道进入信任经济阶段。
2. **升级链路是自主智能体特有的新工程难题**：常驻 Gateway + 本地状态 + 自动更新的组合（OpenClaw 的 #204775、Hermes 的 ACL 破坏）说明“能自我更新的 agent”本身引入了新的故障域，值得所有 agent 开发者预先设计（原子升级、版本 schema 兼容、回滚保证）。
3. **本地 state.db/SQLite 是通用软肋**：锁、活锁、无界增长、性能退化在两个独立项目中同构出现，提示 agent 持久层需要专门的存储引擎设计而非直接复用 SQLite 默认行为。
4. **CJK 本地化从加分项变必选项**：分词、搜索、编码（ISO-88591 乱码）问题在两个项目同时出现，中文用户社区已成主动贡献源。
5. **数据自主权焦虑升温**：Hermes #12238（agent 状态备份，点赞第一）与 OpenClaw 用户手备份 state 目录，指向“agent 学到的状态”的用户所有权这一新兴产品需求。
6. **agent 行为治理形成独立技术栈**：side-effect 预算、强制检查点、guard 精度、技能自改进质量控制，正在从零散 issue 汇聚为一条清晰的“agent 可控性”工作流——这是下一轮差异化竞争的高地。
7. **Windows 兼容是尚未被认真服务的蓝海**：Hermes 的 Windows 用户挫败感集中而无人接管，对寻求差异化的新项目是明确的切入机会。

**一句话结论**：生态整体繁荣，但胜负手已从功能清单转向**会话可靠性、升级安全与 agent 可控性**；OpenClaw 工程治理更成熟但正被升级债务拖累，Hermes 迭代更快但需收敛质量债与 PR 积压——两者下一版本的表现将验证各自的还债能力。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 · 2026-11-30

## 1. 今日速览

Hermes Agent 今日保持高度活跃：过去 24 小时 Issues 更新 500 条（新开/活跃 298，关闭 202），PR 更新 500 条（待合并 380，已合并/关闭 120），**Issue 关闭率约 40%，显示维护团队消化速度很快**。发布 2 个 canary 版本（v0.23.5，06:45 与 16:15 两次构建），节奏为约每日两发。社区讨论焦点集中在会话状态可靠性（P0/P1 级 session persistence、kanban dispatcher 卡死）与 Windows 平台兼容性问题。整体健康度良好：高吞吐的 issue 处理 + 稳定发布节奏，但 session-state 相关 bug 密度偏高，值得关注。

## 2. 版本发布

今日（含 11-29 晚间）发布 2 个 canary 版本，均为 **v0.23.5** 的小迭代构建：

- [canary.20261129T161541Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases)
- [canary.20261129T064533Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases)

两个版本均提供 **Hermes Desktop macOS Apple Silicon (M-series) DMG** 下载。均为 canary 通道，无破坏性变更说明，属例行发布。**迁移提醒**：canary 通道不适合生产使用，Windows 用户尤其注意 —— v0.22.5 曾引入 kanban worker 无法接收 prompt 的问题（见 #146955），升级前建议查看相关 issue。

## 3. 项目进展

今日待合并 PR 380 条、合并/关闭 120 条，主要推进方向：

- **工作流可视化**：[#161313](https://github.com/NousResearch/hermes-agent/pull/161313) 为 Desktop/Webapp/Dashboard 新增 opt-in 可视化 Workflows 编辑器（webhook、定时任务或手动触发图执行），是今日最大的功能性 PR，覆盖面广（桌面、Web、Dashboard 三端）。
- **mTLS 支持**：[#158068](https://github.com/NousResearch/hermes-agent/pull/158068) 补齐客户端证书连接能力，企业内部模型端点与 MCP 服务器可通过 `agent.mtls` 配置直连。
- **Kanban/进程稳定性**：[#161661](https://github.com/NousResearch/hermes-agent/pull/161661) 修复 POSIX worker 回收与超时时只杀 PID 不杀进程组的问题。
- **会话持久化**：[#160643](https://github.com/NousResearch/hermes-agent/pull/160643) 修复 provider-id 规范化后 tool_call_id 冲突导致整轮对话保存失败的 bug。
- **CJK 搜索修复**：[#161656](https://github.com/NousResearch/hermes-agent/pull/161656) 修复中文短词 LIKE fallback 排序错误，直接对应用户痛点 #134779。
- **依赖安全**：[#161653](https://github.com/NousResearch/hermes-agent/pull/161653)（av 18.1.0 被 PyPI 撤回，修复 malloc 崩溃）、[#161652](https://github.com/NousResearch/hermes-agent/pull/161652)（FFmpeg 9.1 发现，含 CVE-2026-137908~137911 修复）。

整体看，项目在**会话可靠性、进程生命周期管理、依赖安全**三条线上稳步推进，插件生态（hermes-stage 0.68.1、hermes-scout 0.6.0、LinkBunny Exchange）同步繁荣。

## 4. 社区热点

- **#143379**（87 评论）[RFC: DOC-CHAIN SUBSTRATE'S NETWORK](https://github.com/NousResearch/hermes-agent/issues/143379)——长期高热 RFC，讨论压缩后持久记录的可读性、来源保全与治理，是 agent 记忆/压缩架构方向的核心社区提案。
- **#127647**（39 评论）[Desktop 空闲资源消耗追踪](https://github.com/NousResearch/hermes-agent/issues/127647)——renderer CPU/GPU、后台 serve CPU 与内存的综合性能 tracker，诉求是“开着不干活也不该烧电”。
- **#105758**（33 评论）[生命周期 guard 误杀 Node.js CLI](https://github.com/NousResearch/hermes-agent/issues/105758)——安全扫描误判良性命令，反映安全 guard 精度不足。
- **#119070**（31 评论）[kanban 卡片被永久卡在 blocker_auth](https://github.com/NousResearch/hermes-agent/issues/119070)——P1，rate-limit 重试成功后 dispatcher 永不派发 reviewer。
- **#147938**（14 评论，已关闭）[P0：state.db 活锁误判为损坏并恢复数月旧快照](https://github.com/NousResearch/hermes-agent/issues/147938)——数据丢失级 bug 已关闭，体现团队对 P0 的响应速度。
- **#12238**（29 👍）[内置 agent 数据自动备份与版本控制](https://github.com/NousResearch/hermes-agent/issues/12238)——点赞最高的功能请求，用户强烈担心"agent 学到的状态"丢失。

## 5. Bug 与稳定性（按严重程度）

| 严重度 | 问题 | 状态 |
|---|---|---|
| P1 | [#147839](https://github.com/NousResearch/hermes-agent/issues/147839) 单次 20s receipt timeout 毒化存储、毁掉整轮对话（用户看到 "No reply"） | 无明确 fix PR |
| P1 | [#146955](https://github.com/NousResearch/hermes-agent/issues/146955) Windows 多 profile 下 kanban worker 收不到 prompt，空转至超时 | v0.22.5 回归，待修复 |
| P1 | [#135487](https://github.com/NousResearch/hermes-agent/issues/135487) cron worker 因 `database is locked` 丢失执行记录，无重试 | 待修复 |
| P1 | [#156899](https://github.com/NousResearch/hermes-agent/issues/156899) 并发首次加载 provider 插件后 "Unknown provider" 直至重启 | 待修复 |
| P1 | [#152551](https://github.com/NousResearch/hermes-agent/issues/152551) Windows kanban worker 在首次模型调用前挂起（git 子进程继承 stdin 控制管道） | 待修复 |
| P2 | [#139532](https://github.com/NousResearch/hermes-agent/issues/139532) 网关重启 mid-turn 后整个 session 永久静默阻塞 | 待修复 |
| P2 | [#158976](https://github.com/NousResearch/hermes-agent/issues/158976) admission 结果不清理，state.db 无界增长至 ~1 GB | 待修复 |
| P2 | [#148759](https://github.com/NousResearch/hermes-agent/issues/148759) macOS 旧版 git 下 `hermes --version` 需 40s | 待修复 |

**已修复/有 PR**：#147938（P0 state.db 误恢复，已关闭）；#134779 CJK 搜索 → fix PR [#161656](https://github.com/NousResearch/hermes-agent/pull/161656)；kanban 进程组 → [#161661](https://github.com/NoumResearch/hermes-agent/pull/161661)；tool_call_id 冲突 → [#160643](https://github.com/NousResearch/hermes-agent/pull/160643)。

Windows 平台问题（DACL 权限 #122935、ACL 破坏 #138974）仍是持续风险面。

## 6. 功能请求与路线图信号

- **可视化 Workflows 编辑器**（#161313 已提 PR）——大概率进入下一版本，覆盖三端，属高价值方向。
- **mTLS 客户端证书**（#158068）——已就绪，纳入优先级高。
- **数据备份与版本控制**（#12238，29 👍）——尚无对应 PR，但社区呼声最强，建议纳入路线图。
- **技能自改进质量把控**（#136931）——区分持久经验与临时补丁，needs-decision，架构层面讨论中。
- **Tool Search 工具白名单**（#86620）——允许指定 MCP 工具免延迟加载，实现成本低。
- **compaction 后重注入 skill 内容**（#86421）——#84718 系列后续，已有方案讨论。
- **记忆上下文降级为背景参考**（#31584）——涉及安全语义，长期讨论中。

## 7. 用户反馈摘要

- **最大痛点：会话/消息可靠性**。多个 P1 问题最终表现为用户看到 "No reply" 或消息静默丢失（#147839、#139532、#145215 已关闭），用户明确反馈“宁可慢也不能丢”。
- **Windows 是二等公民的感受**：升级破坏 ACL/工具链权限（#122935、#138974）、kanban worker 各类挂起（#152551、#145156、#146955），Windows 用户挫败感集中。
- **资源占用不满**：桌面端空闲时 CPU/GPU/内存持续消耗（#127647），长寿命安装中 state.db 膨胀（#158976）。
- **正面反馈**：插件生态活跃（Feishu Markdown 渲染 #21000、hermes-scout、hermes-stage 持续迭代）；技能自改进被视为核心优势（#136931 用户原文："keep improving skills autonomously. That is one of its best features"）；CJK 用户贡献了细致的搜索质量反馈。
- **特有意思的提案**：将项目中文名改为“河马”（Hippo）的社区讨论（#18313，已关闭）。

## 8. 待处理积压

- **#127647**（Desktop 空闲资源 burn tracker，9 月开）：跨多机制的长期追踪 issue，需持续投入，近期仍在更新，建议保持优先。
- **#105758**（guard 误杀 Node CLI，9 月开，needs-decision）：33 评论，决策悬置近 3 个月。
- **#119070**（kanban blocker_auth 死锁，9 月开，needs-decision）：P1 级但长期未决，影响工作流用户信任。
- **#86421 / #86620**（8 月开，needs-decision）：压缩后 skill 重注入与工具白名单，均被多次引用但未排期。
- **#31584**（5 月开）：memory-context 权限模型，已挂 6 个月，涉及安全语义不应无限期搁置。
- **#21000**（5 月开 PR）：Feishu 全 Markdown 渲染，长期待 review，建议尽快合并或给出 blocker。

---

**总评**：Hermes Agent 处于活跃迭代期（日发 canary ×2、issue 关闭率 ~40%），核心能力（工作流、插件生态、多平台接入）持续扩张；主要风险集中在**session-state 可靠性与 Windows 平台质量**，这两个方向的高优 issue 密度是下一版本应重点收敛的领域。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*