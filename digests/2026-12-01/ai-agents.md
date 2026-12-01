# OpenClaw 生态日报 2026-12-01

> Issues: 495 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-01 09:22 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-01

---

## 1. 今日速览

OpenClaw 今日保持**高度活跃**状态：过去 24 小时共产生 **995 条 Issue/PR 更新**（Issues 495 条，其中新开/活跃 337、关闭 158；PR 500 条，其中待合并 285、已合并/关闭 215），并发布了 **2 个新版本**（v2026.12.1-beta.3 与 v2026.11.13）。当前项目处于 12 月 beta 迭代冲刺期，维护者（@obviyus、@daniel-lxs、@vincentkoc、@brandon-julio-t 等）及 roboclaw-bot 自动化流水线在持续产出中小型修复 PR。社区侧热度集中在**更新/升级可靠性（Update Path）、Gateway 稳定性与内存占用、Memory provenance 机制争议**三大主题。整体健康度良好，但 P0 级生产事故（SQLite WAL 损坏）和大量 `needs-maintainer-review` 积压值得关注。

---

## 2. 版本发布

### v2026.12.1-beta.3（[Release](https://github.com/openclaw/openclaw/releases)）
- **Gateway recovery**：crash-loop 安全模式暂停渠道期间，保持 webhook 投递可用（#208356，关联 #208355，感谢 @brandon-julio-t 和 @obviyus）。
- **Conversation isolation**：Claude fork 与其压缩（compaction）保持隔离。
- 主要是稳定性修复，无破坏性变更公告；beta 用户建议尽快升级以获得 crash-loop 恢复改进。

### v2026.11.13（稳定版，[Release](https://docs.openclaw.ai/releases/)）
- 大版本合并：**706 commits · 511 PRs · 54 位贡献者**。
- 集成前几周的大量修复，包括 Windows doctor 性能、通知作用域、skill inspection 预算等主线工作。

---

## 3. 项目进展

今日 PR 流以“小步快跑”为特征，合并/关闭 215 条，重点包括：

- **#209730（已关闭）** Linux Quick Chat 静默重试后清除草稿 — 修复“回复无法恢复”循环，含截图证明。
- **#209859 / #209903（已关闭）** CI 修复：sealed worker 构建清单扫描、Git 包慢下载容错。
- **#209842** fix(memory): 保留子代理结果的网络 provenance（关联 memory 安全模型，见 §6）— 标记 security-sensitive，等待作者。
- **#209039** 通知作用域重构（仅通知相关会话、不回灌原对话）— 依赖链 6 个 PR 已全部合并，仅剩本 PR 七个提交，XL 级改动即将落地。
- **#209826** 修复代理在委托会话应答后重复更新。
- **#209900** 长时间 shell 命令不再被误判为 stalled reply 而被终止（含 Code Mode 影响，兼容性风险标记）。
- **#209898** 插件编译文件重命名时保持插件 ID 稳定 — 防止配置失效。
- **#209879** clawrouter 支持 MiniMax H3 图像模型 offer。
- **#209641 / #209905** UI/UX 改进：Web UI 侧栏分组独立分页加载、iOS 聊天底部下拉打开 Sessions。

总体判断：修复吞吐量稳定，`src/update/` 瘦身预算 PR（#209739）反映维护者开始主动控制更新模块的技术债，这是长期健康度积极信号。

---

## 4. 社区热点

| Issue | 热度 | 核心诉求 |
|---|---|---|
| [#204775](https://github.com/openclaw/openclaw/issues/204775) prepared-release 更新路径设计（103 评论） | 🔥🔥🔥 | 用户希望 `openclaw update` 几分钟内完成或明确回滚，这是当前最大 UX 痛点，维护者 @obviyus 持续跟进设计状态。 |
| [#153257](https://github.com/openclaw/openclaw/issues/153257) 2026.9.5 升级导致 8 小时恢复会话（42 评论） | 🔥🔥 | 长尾受害者，被标 stale + needs-maintainer-review，反映升级可靠性信任损伤。 |
| [#191944](https://github.com/openclaw/openclaw/issues/191944) macOS `gateway stop` 失败（39 评论） | 🔥🔥 | 进程 ancestry 检查阻塞停止操作，需手动 update handoff。 |
| [#178359](https://github.com/openclaw/openclaw/issues/178359) doctor --fix 空转 15+ 分钟（36 评论，P1） | 🔥🔥 | 与 PR #209320（Windows Doctor 提速）直接相关，今日有推进。 |
| [#205007](https://github.com/openclaw/openclaw/issues/205007)（16 评论） | ⚠️ | 疑似受感染设备报告，标签混乱但已进 security-review 流程，需甄别真实性。 |

---

## 5. Bug 与稳定性（按严重程度）

**P0**
- **#207162** [Linux ext4] SQLite WAL sidecar inode 被运行中 Gateway 持有期间替换 → B-tree 损坏 + SIGKILL，标记 `impact:data-loss`，生产事故报告。**无 fix PR**，需维护者优先。([链接](https://github.com/openclaw/openclaw/issues/207162))
- **#203065** macOS app 捆绑 Gateway 卡在 2026.11.4，旧服务未被替换，进入凭据恢复死循环（release blocker 标签）。**无 fix PR**。([链接](https://github.com/openclaw/openclaw/issues/203065))
- **#158277** Apple Watch Talk "Voice changed its remote network address"（release blocker，P0）。**无 fix PR**。([链接](https://github.com/openclaw/openclaw/issues/158277))
- **#137177** 内置 wecom 插件无法安装（P0）。**无 fix PR**。([链接](https://github.com/openclaw/openclaw/issues/137177))
- **#209690**（✅ 今日已关闭）WhatsApp 版本切线导致 405 永久离线 — 从 Baileys master 解析版本而非 web.whatsapp.com，今日报告今日修复，反应速度快。([链接](https://github.com/openclaw/openclaw/issues/209690))

**P1**
- **#178359** doctor --fix 空转 — 有对应 PR **#209320**（ready for maintainer look）。
- **#181662** npm 升级期间 Gateway 停机 ~19 分钟且逐版本恶化 — 无 fix PR。
- **#190307** Gateway 重启后代理永久 degraded（admission timeout）— 无 fix PR。
- **#200224** 2026.11.5 beta 升级拒绝已废弃的 heartbeat 配置但删除后 stable 重启心跳 — 无 fix PR。
- **#206032** 无效 background result placement marker 阻塞会话回复 — 无 fix PR。

**P2 及以下（今日新报告亮点）**
- **#209350**（✅ 已关闭）Gateway 泄漏 chrome-devtools-mcp 进程树（564 tasks / 10.3 GiB 峰值内存，2026.11.12）。
- **#209873** GC 无法回收空 gitlink worktree — 有 fix PR **#209897**。

---

## 6. 功能请求与路线图信号

**Memory provenance 争议（本日最强路线图信号）**
- [#209164](https://github.com/openclaw/openclaw/issues/209164)："Memory provenance 尚不适合生产" — 一次标记即整个文件退出上下文、标记永不清除、无通知、无重信任路径。
- [#205456](https://github.com/openclaw/openclaw/issues/205456)：如何重新信任 MEMORY.md/USER.md。
- 结合 PR **#209842**（保留子代理结果的网络 provenance，security-sensitive）与 #209826，可见维护者正在密集修补 provenance 数据流，**预计 12 月 beta 后续版本会包含一轮 provenance UX/语义修正**。

**可能进入下一版本的需求**
- CJK bigram tokenizer（[#170997](https://github.com/openclaw/openclaw/issues/170997)，已有 linked PR open）— 中文搜索用户刚需。
- Skill Workshop 上下文预算策略（#150238，有 linked PR）。
- Telegram sendDice（#137110，有 linked PR）。
- iMessage edit selector（#173599，有 linked PR）。
- msteams 动态解析 SharePoint 站点（#136271）— 仍处 product-decision 阶段。

**明确搁置**：Android Auto 提案（#168624）作者宣布退出实现。

---

## 7. 用户反馈摘要

**不满意（高频痛点）**
- **升级即风险**："真诚后悔升级到 2026.9.5"（#153257）是典型声音；更新停机时间逐版本恶化（#181662）加剧不信任。
- **修复链路断裂**：doctor 本应自救却本身空转（#178359）、`gateway stop` 失败（#191944）、设备 token 自轮换死锁（#189206）——恢复工具自身不可靠是最大的信任杀手。
- **静默失败**：cron tick 无声丢失（#139215）、死信队列永久残留（#112313）、子代理结果 30 分钟后过期未投递（#158154）。
- **移动端语音体验**：Android/iOS Talk 在代理使用工具时掉线（#138272、#131768），用户以 Discord voice 作为替代。
- **资源占用**：1 GiB ARM64 限制下 OOM（#192547）、HEIC 处理失败每次泄漏 250–400 MB（#163107）、Windows 启动从 55s 回归到 320s（#171831）。

**满意/认可**
- WhatsApp 405 事故（#209690）当日修复，获 👍×2，体现响应速度。
- 自动化贡献工具（roboclaw-bot）持续产出高质量带证明的小修复，社区对 PR 模板纪律（problem/user impact/proof）评价良好。
- cla-cli 用户认可 Claude fork 隔离修复方向（#209909）。

---

## 8. 待处理积压（维护者提醒）

以下高影响力 Issue 长期处于 `needs-maintainer-review` / `needs-info` / stale 状态且无 fix PR：

1. **#207162**（P0, data-loss, 3 天）— SQLite WAL inode 替换导致数据库损坏，生产事故级，建议最高优先。
2. **#137177**（P0, 3 个月）— 内置 wecom 插件安装失败，中文企业用户受阻。
3. **#158277**（P0, 2 个月）— Apple Watch Talk 无法建立实时音频。
4. **#140010**（P1, 近 3 个月）— Windows 睡眠唤醒后 WebSocket 重连失败 30–60s。
5. **#131768 / #138272**（P1）— 移动端 Talk 工具调用期间掉线，跨三个版本未解。
6. **#178359**（P1）— doctor 空转，PR #209320 已 ready，请尽快 review。
7. **#112313**（2 个月，stale）— 死信队列永久残留，标记 fix-shape-clear 但无 fix PR。
8. **#153257 / #191944 / #134993** — 均为 stale + needs-maintainer-review 的长期稳定性投诉，若继续沉默恐流失重度用户。

**建议行动**：优先 triage #207162 与 PR #209320 / #209039（后者依赖已齐、只差本体合并）；对 stale P1/P0 批量做一轮“确认或关闭”以压缩积压。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比分析报告
**数据日期：2026-12-01 | 覆盖项目：OpenClaw、Hermes Agent**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**功能扩张与可靠性偿债并行**的阶段：两个头部项目均维持日均近千条 Issue/PR 更新的超高频活跃度，表明赛道需求旺盛、社区参与成熟。共性矛盾清晰可见——用户对“智能体越来越强”的期待正被**升级可靠性、网关稳定性、凭证生命周期管理**三类基础设施债所拖累，恢复工具（doctor、update、gateway stop）自身不可靠已成为最大信任杀手。同时，**记忆持久化与 provenance 治理**（OpenClaw 的 memory provenance 争议、Hermes 的 DOC-CHAIN RFC）同时在两个项目爆发，是明确的下一阶段架构主战场。中文/CJK 用户在两个社区均为显著活跃群体，本地化需求（bigram tokenizer、快捷键习惯）开始进入路线图。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 495（新开/活跃 337，关闭 158） | 500（新开/活跃 254，关闭 246） |
| PR 更新（24h） | 500（待合并 285，已合并/关闭 215） | 500（待合并 341，合并/关闭 159） |
| Release | 2（v2026.12.1-beta.3 + v2026.11.13 稳定版，大版本含 706 commits / 511 PRs / 54 贡献者） | 2（均为 v0.23.5 canary，每日构建节奏） |
| Issue 消化率 | 关闭/新开 ≈ 0.47（积压倾向） | 关闭/新开 ≈ 0.97（基本持平） |
| P0 未修复 | 4 项（含 data-loss 级 #207162） | 无 P0，P1 3 项（1 项当日已有 fix PR） |
| 核心风险 | 生产级数据丢失事故无 fix、needs-maintainer-review 大量积压 | 安全边界问题积压近 4 个月（#82936 密钥泄漏） |
| 健康度评估 | 中等：吞吐高但积压在涨，beta 冲刺期质量风险上升 | 良好：消化能力强、发布自动化成熟，处于重构期 |

## 3. OpenClaw 在生态中的定位

**优势**：
- **规模与稳定性通道分离**：v2026.11.13 稳定版汇聚 54 位贡献者、511 个 PR，说明其贡献者基数和代码合并吞吐量明显大于 Hermes（后者以维护团队+自动化为主）；stable/beta 双通道为生产用户提供缓冲。
- **渠道广度**：WhatsApp、iMessage、Telegram、msteams、Apple Watch Talk 等多渠道接入，是渠道矩阵最全的项目——这也是它渠道侧 P0 事故多的根源（#209690、#158277）。
- **自动化贡献质量**：roboclaw-bot 产出的 PR 模板纪律（problem/impact/proof）获得社区好评，形成可复制的贡献流水线模式。

**技术路线差异**：OpenClaw 走“宽渠道 + 插件生态 + 更新自动化（prepared-release #204775）”，Hermes 走“模块化单体重构（approval/、bots/ 独立包）+ canary 每日构建”。前者在拼**外延广度**，后者在拼**内核工程质量**。

**社区规模对比**：OpenClaw 单 Issue 热度上限更高（103 评论的 update path 讨论），重度用户依赖度更深（也因此升级事故的信任损伤更大，如“真诚后悔升级到 2026.9.5"）；Hermes 社区报告质量高但规模较小，中文桌面端用户是显著子群体。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent |
|---|---|---|
| **升级/更新可靠性** | #204775（103 评论）、#153257、#181662 —— 全生态最大 UX 痛点 | #107402、#147873（永久"未重启网关"警告） |
| **记忆持久化与 provenance** | #209164、#205456、PR #209842（security-sensitive） | #143379 DOC-CHAIN RFC（**101 评论**，两项目当日最高热度） |
| **网关/Gateway 稳定性与资源占用** | crash-loop 安全模式、内存泄漏（#209350，10.3 GiB） | #162300（事件循环冻结 fix PR）、#160281（空闲烧 50-70% CPU） |
| **凭证与安全边界** | #205007（疑似受感染设备，security-review） | #82936（多 profile 密钥泄漏，积压 4 个月） |
| **doctor/自诊断工具可靠性** | #178359（空转 15+ 分钟，P1） | 一批 doctor 探测修复 PR（#162345 等） |
| **中文/CJK 用户需求** | #170997 bigram tokenizer（有 linked PR） | #49422 Enter/Ctrl+Enter 自定义快捷键 |
| **cron/定时任务静默失败** | #139215 | #162343（网关静默退出导致 cron 不运行） |

**结论**：升级可靠性 + 网关进程管理 + 记忆治理是两个项目**同时**在做架构级投入的三大交叉方向，可视为赛道下一阶段的通用基础设施需求。

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多渠道消息智能体（WhatsApp/iMessage/Watch/Teams）、插件生态、skill 系统 | 桌面端体验（Desktop DMG）、模块化内核（approval/bots/browser 拆分）、多 profile/多租户 |
| 目标用户 | 渠道重度用户、插件开发者、生产部署者（有 P0 生产事故报告） | 桌面个人用户、多 profile 高级用户、中文桌面社区 |
| 架构特征 | monorepo + roboclaw-bot 自动化流水线 + src/update/ 模块化瘦身 | 模块迁移重构 + canary 每日发布 + tools/ → 独立包兼容层 |
| 发布策略 | stable/beta 双通道，12 月 beta 冲刺 | canary 快照，不适合生产直跟 |
| 成熟阶段 | 功能广、债务重、进入稳定化偿债期 | 工程纪律好、处于结构重构期 |

## 6. 社区热度与成熟度

- **快速迭代层**：**Hermes Agent** —— 每日 canary、Issue 关闭/新开≈1:1、结构性重构密集，属于“边跑边修”的高速工程化阶段。
- **质量巩固层**：**OpenClaw** —— 大版本合并能力强（511 PRs/54 贡献者），但积压结构性恶化（4 个 P0 无 fix、8 项长期 needs-maintainer-review、大量 stale 投诉），正在从扩张期转入**可靠性偿债期**。当日修复 #209690（WhatsApp 405）展示了响应能力，但 #207162（SQLite WAL data-loss）3 天无 fix 是生产用户的一票否决项。

## 7. 值得关注的趋势信号（对开发者的参考价值）

1. **“更新即风险”是智能体产品的隐形护城河**：两项目用户的最大怨气都集中在 update 路径。任何做长期驻留智能体的团队，都应把“原子化更新 + 明确回滚 + 停机时间预算”当作核心能力而非运维细节来设计。
2. **记忆治理从功能问题升级为治理问题**：OpenClaw 的 provenance 争议（一次标记永久退出上下文、无重信任路径）与 Hermes 的 101 评论 DOC-CHAIN RFC 说明：压缩/持久化记忆的**信任、审计与重置语义**是下一阶段的产品分水岭，而非存储格式。
3. **进程与生命周期管理是智能体独有的工程难题**：网关 crash-loop、事件循环冻结、空闲烧 CPU、子进程泄漏——智能体长期驻留 + 多渠道 + 多 profile 的组合产生了传统应用没有的进程拓扑问题，值得专门的 supervisor/watchdog 架构投入。
4. **自动化贡献流水线可行且有效**：roboclaw-bot 的“问题/影响/证明”PR 模板证明了 AI 辅助贡献可以量产高质量小修复——这对中小开源项目是可复制的运营策略。
5. **中文社区成为刚需信号源**：CJK tokenizer、企业渠道（wecom）、桌面快捷键习惯在两项目同期出现，中文市场的智能体产品需求已从“能用”进入“好用”阶段。

**给选型者的建议**：生产部署当前两者均需谨慎——OpenClaw 有未修复的 data-loss 级 P0，Hermes 主线走 canary 通道；若渠道广度是硬需求选 OpenClaw（盯紧 #207162 修复），若要桌面端与多 profile 内核工程质量选 Hermes（避开 v0.22→v0.23 升级回归面）。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 · 2026-12-01

## 1. 今日速览

Hermes Agent 今日保持**极高活跃度**：24 小时内 Issues 更新 500 条（新开/活跃 254，关闭 246），PR 更新 500 条（待合并 341，合并/关闭 159），Issue 关闭速度与新开基本持平，社区消化能力强，项目健康度良好。今日发布 2 个 canary 版本（v0.23.5，20261130 与 20261201 两个构建），节奏接近每日一构建，发布自动化成熟。开发焦点集中在**网关稳定性**（事件循环冻结、重启义务清理）、**凭证/auth 边界修复**以及大规模**代码结构重构**（approval/、bots/ 独立包）。安全边界问题（多 profile 密钥泄漏）持续受关注。

## 2. 版本发布

今日发布 2 个 canary 构建，均为 **v0.23.5**：

- [canary.20261201T024413Z-v0.23.5](releases)（2026-12-01）
- [canary.20261130T232922Z-v0.23.5](releases)（2026-11-30）

两者发布说明均为 Hermes Desktop 下载表（macOS Apple Silicon DMG 等），属例行 canary 快照，无显式破坏性变更或迁移说明。v0.23.5 主线内容大概率对应今日集中提交的一批修复 PR（网关事件循环、Windows 工具退出、doctor 检查等）。由于是 canary 通道，**不建议生产环境直接跟进**，注意 v0.22.x→v0.23.x 升级中已知的 Kanban/调度回归（见第 5 节）。

## 3. 项目进展

今日合并/关闭的代表性工作：

- **#161750 [CLOSED]** fix(version_info): Windows 上挂死的 git 不再无限阻塞调用方 — 修复 Windows 二级 profile Kanban 卡片永远 `running` 的根因之一（[PR](https://github.com/NousResearch/hermes-agent/pull/161750)）
- 多个高价值修复 PR 已获 ci-reviewed，待合并落地：
  - [#162300](https://github.com/NousResearch/hermes-agent/pull/162300) fix(gateway): 消息突发不再冻结网关事件循环（P1，健康 watchdog 误杀问题）
  - [#162301](https://github.com/NousResearch/hermes-agent/pull/162301) fix(tools): Windows 后台命令子进程残留不再挂死退出（P1）
  - [#162343](https://github.com/NousResearch/hermes-agent/pull/162343) fix(profiles): served-profile 扫描移出事件循环，修复网关静默退出导致 cron 不运行（P2）
  - [#162345](https://github.com/NousResearch/hermes-agent/pull/162345) / [#162348](https://github.com/NousResearch/hermes-agent/pull/162348)：.env 解析一致性与 doctor Anthropic 探测修复
- **结构性重构推进**：approval/（#161989，36 文件）与 bots/（#162003，19 文件）从 tools/ 迁出，旧模块路径保持兼容，为后续模块化铺路

Issue 关闭 246 条（含 #122555 pm 环境激活、#143839 Desktop 会话管理权限等一批 9-10 月 P1/P2 历史积压），整体向前推进明显。

## 4. 社区热点

- [#143379](https://github.com/NousResearch/hermes-agent/issues/143379)（**101 条评论**）RFC：DOC-CHAIN SUBSTRATE 网络设计 — 涉及 agent 记忆持久化、压缩后 provenance 保持与治理模型，是社区最关注的架构级讨论，建议维护者重点关注
- [#107402](https://github.com/NousResearch/hermes-agent/issues/107402)（28 评论，OPEN）`hermes update` 留下永久"未重启网关"警告 — 升级体验的核心痛点，与 #147873 同源
- [#82936](https://github.com/NousResearch/hermes-agent/issues/82936)（16 评论，OPEN，needs-decision）多 profile 模式下默认 profile 密钥泄漏到次要 profile 的 terminal 工具 — **安全边界问题**，长期未决，标记 needs-decision
- [#49422](https://github.com/NousResearch/hermes-agent/issues/49422)（12 评论，6 👍）中文用户请求自定义 Enter/Ctrl+Enter 发送快捷键 — 桌面端高频 UX 诉求，未获实现

## 5. Bug 与稳定性（按严重程度）

**P1**
- [#156978](https://github.com/NousResearch/hermes-agent/issues/156978) 网关路由全量重写在写锁下持锁 20–35s，已结束会话的本地路由永不清理 — 性能/稳定性双重问题，暂无 fix PR
- [#160281](https://github.com/NousResearch/hermes-agent/issues/160281) 空闲网关烧 50–70% CPU + 110 MB/s 磁盘读（多 profile/大 state.db 场景）— 暂无 fix PR
- [#162300](https://github.com/NousResearch/hermes-agent/pull/162300) 网关事件循环冻结 — **已有 fix PR（今日提交）**

**P2**
- [#147873](https://github.com/NousResearch/hermes-agent/issues/147873) owed-restart 义务无法清除（PID 双重记录）— 无 fix PR，与 #107402 相关
- [#156504](https://github.com/NousResearch/hermes-agent/issues/156504) Telegram getFile/send_voice 在陈旧池化连接上全部超时 — 无 fix PR
- [#99988](https://github.com/NousResearch/hermes-agent/issues/99988) Cron 失败摘要用子串匹配误判 auth 错误 — 无 fix PR

**已关闭的回归**
- #146955（Windows Kanban worker prompt 丢失，17 评论）、#139825（v0.22.3 起 satellite cron 投递回归）、#140998（ANTHROPIC_API_KEY 覆盖 OAuth 凭证导致 400 循环）均已关闭

## 6. 功能请求与路线图信号

- **#143379 RFC（doc-chain/记忆治理）**：101 条评论的热度显示持久记忆 + 压缩保持是下一阶段核心方向
- **重构信号**：#161989（approval/）、#162003（bots/）、#162327（browser/ 模块迁移）表明项目正在系统化模块拆分，插件作者需关注旧路径兼容期
- **#49422** Enter/Ctrl+Enter 自定义：诉求明确（6 👍）、实现成本低，有较大概率纳入后续 Desktop 版本
- **#42928**（已关闭）Intel Mac Desktop 支持 — 已有结论
- **#94727** MCP 工具超时随进度通知重置 + **#119039** MCP per-turn 恢复预算：两个 needs-decision PR 覆盖了 #88661 报告的 MCP 停摆问题，方向已收敛

## 7. 用户反馈摘要

- **升级体验差**是最大痛点：多个 Issue（#107402、#147873、#139825、#142017）显示 `hermes update` 的延迟重启、版本回归、路由重写问题反复困扰用户
- **多 profile/多租户场景**暴露系统性问题：CPU/磁盘占用（#160281）、密钥泄漏（#82936）、Kanban 投递失败
- **凭证池与 OAuth 生命周期**问题密集（#118379、#82052、#126768、#140998）：长时会话中 token 过期/轮换/回退逻辑脆弱
- **中文社区**活跃，桌面端 UX 诉求（快捷键、发送习惯）持续提出
- 正面信号：问题报告质量高（复现步骤、环境详细），维护响应迅速（246 条关闭）

## 8. 待处理积压

- **#82936**（2026-08-10 提出，needs-decision）：多 profile 密钥泄漏 — 安全问题积压近 4 个月，**建议优先处理**
- **#73700**（2026-07-29）：WhatsApp Bailey 桥接配对失败（上游原因）— 积压 4 个月
- **#82052**（2026-08-08）：xAI OAuth token 过期不刷新 — 积压近 4 个月
- **#106426**（2026-09-09，P1，from-benchmark-scout）：Claude 5.1+ thinking prefix 400 修复 — 高优先级 PR 积压近 3 个月待合并
- **#118379** 已关闭，但 **#117869**（403 server_error 误判为凭证拒绝）仍 OPEN，同属错误分类问题族

**健康度总结**：吞吐量优秀、修复节奏快、发布自动化成熟；风险集中在安全边界积压、性能债（state.db 路径）与 v0.22→v0.23 升级回归面。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*