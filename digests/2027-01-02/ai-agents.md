# OpenClaw 生态日报 2027-01-02

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2027-01-02 01:11 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2027-01-02

## 1. 今日速览

OpenClaw 今日保持高强度活跃：过去 24 小时内 Issues 更新 500 条（新开/活跃 215，关闭 285），PR 更新 500 条（待合并 171，已合并/关闭 329），关闭量显著超过新增，表明维护团队处理积压的速度快于新问题涌入，项目处于健康的收敛状态。今日发布 **3 个新版本**（v2026.12.26、v2026.12.27、v2027.1.1-beta.1），节奏接近每日一版。社区注意力集中在**性能与稳定性**（事件循环阻塞、SQLite/Postgres 慢查询、更新停机）与**前缀缓存失效**相关的成本问题上。

---

## 2. 版本发布

### v2027.1.1-beta.1（今日最新 Beta）
- **Paired device 默认行为变更**：配对的 Mac 与 Linux 机器现在**默认承担 chat 宿主角色**（host chats by default）。如希望某台机器仅作命令用途，需显式设置 `nodeHost.workerRuns.enabled = false`——**包括历史配对中未保存该选择的旧设备**（#236341，感谢 @obviyus）。
- ⚠️ **迁移注意**：升级到本 Beta 的多设备用户应检查每台 paired 设备的 worker 角色是否符合预期，避免意外的本地算力消耗。

### v2026.12.27（稳定版）
- 101 commits · 95 PRs · 71 contributors，属大型聚合发布。详细变更见 [Release notes](https://docs.openclaw.ai/releases/202)。

### v2026.12.26（稳定版）
- 106 commits · 98 PRs · 73 contributors，同样为大型发布。两天合计约 200 commits、190+ PR 合入稳定线。

---

## 3. 项目进展

今日合并/关闭的重点 PR（从数据推断，以下为已关闭且准备就绪的代表项）：

- **#238790**（iOS）[已关闭] 修复 "Allow once" 审批卡片在断连后显示红色错误的问题，审批期间保持 Resolving 状态
- **#233527**（Android）[已关闭] 发送消息后自动收起键盘，对齐 iOS 体验
- **#236614**（Android）[已关闭] 修复已回答的问题卡片滞留消息栏上方、被新回复推到下方的 UI 问题（关闭 #186494）
- **#226662**（Android）[已关闭] 支持保存/分享聊天中的附件（视频、文件），补齐与 Control UI 的差距
- **#227710**（Android）[已关闭] Side Chat（`/side`）允许不打断当前草稿提问一次性问题
- **#237826**（Android）[已关闭] 用量统计支持按 agent/日期拆解与周期切换
- **#237937**（sessions）[已关闭] pending-input 阶段读操作改由只读 worker 执行，缓解 SQLite 单写者队列阻塞
- **#205229** [已关闭] `sessions` 工具支持清除 thinking override（`default`/`clear` 等关键词此前被原样转发而失效）

**整体评估**：移动端（iOS/Android）是当前合入主战场，体验打磨密集；服务端性能修复（worker 隔离、事件循环）稳步推进。今日净关闭 Issue 70+（285 vs 215）、PR 净关闭 158（329 vs 171），收敛节奏良好。

---

## 4. 社区热点

**讨论最活跃的 Issues：**

1. [#185111](https://github.com/openclaw/openclaw/issues/185111)（48 评论，P1）— 大会话上下文读取需先扫描完整 transcript 再应用模型上下文限制，23 万事件的 Telegram 会话每次触发 19–25 秒快照读取。**P1 且标注"钻石龙虾"级别，长期等待维护者处理，是当前最热痛点。**
2. [#181662](https://github.com/openclaw/openclaw/issues/181662)（36 评论，P2）— `openclaw update` 在 activating 阶段使 Gateway 停机约 19 分钟且每次发布递增，npm 全局安装用户升级成本持续恶化。
3. [#211588](https://github.com/openclaw/openclaw/issues/211588)（29 评论，P1）— 插件加载在 agent 运行期间于 Gateway 主线程同步复制并哈希全部依赖闭包，造成 2.5–11.7 秒停顿。
4. [#130257](https://github.com/openclaw/openclaw/issues/130257)（24 评论）— Tasks ledger 不记录 ACP 委派运行的 token/成本，子运行 $14.14 无法归因（父回合仅 $0.04）。多代理用户对成本可观测性的强烈诉求。
5. [#232621](https://github.com/openclaw/openclaw/issues/232621)（15 评论，P1）— A2A 任务中 agent 使用 `sessions_yield` 等待后台命令时丢失最终答案。与今日多个 PR（#238739、#238713）正在解决的"命令结果排队/消息丢失"属同一问题族。

**热点 PR：**
- [#238198](https://github.com/openclaw/openclaw/pull/238198)（XL，P2）— voice-call 出站通话可咨询发起请求的聊天上下文，带安全边界/兼容性风险标记，需要充分 proof。
- [#238822](https://github.com/openclaw/openclaw/pull/238822) — 修复定时公告只发送最后一句导致早期文件与语音丢失的问题（替换过大的 #218181）。

---

## 5. Bug 与稳定性

按严重程度排列（P1 优先）：

| 级别 | Issue | 问题 | Fix PR |
|---|---|---|---|
| P1 | [#162211](https://github.com/openclaw/openclaw/issues/162211) | 启动阻塞事件循环 40–200s，健康监控误判断连引发重启循环 | 无直接 PR |
| P1 | [#232621](https://github.com/openclaw/openclaw/issues/232621) | A2A + `sessions_yield` 丢失最终答案 | 有 linked PR（关联 #238739 方向） |
| P1 | [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大会话上下文快照读取 19–25s | 无（需产品决策） |
| P1 | [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载主线程停顿 | 无 |
| P1 | #238713（PR 本身） | Stop 操作丢失等待中的消息 | 该 PR ready for review |
| P2 | [#181662](https://github.com/openclaw/openclaw/issues/181662) | 更新期间 Gateway 停机 ~19 min | 无 |
| P2 | [#203897](https://github.com/openclaw/openclaw/issues/203897) | 运行中 `npm i -g` 导致 Gateway 重启到半写入状态（ERR_MODULE_NOT_FOUND ×5） | 无 |
| P2 | [#211784](https://github.com/openclaw/openclaw/issues/211784) | cold transcript selection 每轮 5–130s 纯 SQL 耗时 | 无 |
| P2 | [#209249](https://github.com/openclaw/openclaw/issues/209249) | 中回合上下文维护重建历史，破坏 provider 前缀缓存（直接成本问题） | 无 |
| P2 | [#163107](https://github.com/openclaw/openclaw/issues/163107) | HEIC `view_image` 失败且每次泄漏 250–400 MB RSS | 无 |

**共性观察**：P1 问题集中在**主线程阻塞**与**消息/会话状态丢失**两大主题，多数尚无 fix PR，且多个处于"等待维护者"状态，是稳定性短板所在。

---

## 6. 功能请求与路线图信号

结合现有 PR，纳入下版本可能性较高的需求：

- **语音通话上下文咨询**（[#238198](https://github.com/openclaw/openclaw/pull/238198)，已进入 PR 阶段）— voice-call 出站通话引用发起聊天的信息，属近期重点投入方向。
- **命令结果批量交接**（#238739）— 修复忙碌聊天中命令结果排队积压，与 #232621/#238689 等多个 issue 联动，预计尽快落地。
- **模型发现统一对话框**（#223940，ready for maintainer）— Web UI 一次搜索覆盖 provider 账户与本地设置，呼应 [#203793](https://github.com/openclaw/openclaw/issues/203793)（隐藏不可用模型）诉求。
- **Android Listen 后台播放**（#235671）— 锁屏不中断朗读。
- 待决策需求（信号明确但未启动）：[#137110](https://github.com/openclaw/openclaw/issues/137110) Telegram `sendDice` 原生动骰（有 linked PR）、[#211988](https://github.com/openclaw/openclaw/issues/211988) LiteLLM 音频转写、[#202873](https://github.com/openclaw/openclaw/issues/202873) Matrix 原生投票、[#211568](https://github.com/openclaw/openclaw/issues/211568) Goal 持久化自主恢复。

---

## 7. 用户反馈摘要

- **成本敏感是核心痛点**：多个高热度 issue 指向前缀缓存失效（#209249、#210733、#204689、#211030）导致 token 重复计费——Codex 子代理每次重付 ~30k token 启动成本，本地 vLLM 每轮全量重预填充 90k+ token。用户明确把"缓存字节稳定性"视为费用问题而非纯技术问题。
- **运维可靠性不满**：npm 升级路径的停机时间（#181662）与半写入重启（#203897）被长期反复报告，且停机时长随版本增长，社区对"升级=中断"的模式日益沮丧。
- **移动端满意度上升**：今日大量 Android/iOS PR 关闭了体验类问题（键盘、附件、审批卡片、Listen），反馈以细粒度 UX 打磨为主，说明基础体验已被认可。
- **多代理/自动化用户**（@geekforlife、@kitiyeung 等高频报告者）关注可观测性（成本归因 #130257）与调度语义（cron 无终止条件 #130247、session.reset 不生效 #211007），代表重度用户群体的进阶需求。
- **正面信号**：71–73 位 contributor 参与单次发布、roboclaw-bot 自动化 PR 质量可观（文档/诊断/记忆修复），社区贡献生态健康。

---

## 8. 待处理积压

以下高优先级 Issue 长期无修复 PR 或处于"等待维护者"状态，建议团队优先分派：

- [#185111](https://github.com/openclaw/openclaw/issues/185111)（P1，10 月 26 日创建，48 评论）— 大会话快照读取，⏳ waiting on maintainer
- [#211588](https://github.com/openclaw/openclaw/issues/211588)（P1，12 月 3 日）— 插件加载主线程停顿，无 fix PR
- [#181662](https://github.com/openclaw/openclaw/issues/181662)（P2，10 月 23 日）— 更新停机 19 分钟且递增，⏳ waiting on maintainer
- [#162211](https://github.com/openclaw/openclaw/issues/162211)（P1，9 月 30 日）— 启动阻塞引发重启循环
- [#130257](https://github.com/openclaw/openclaw/issues/130257) / [#130247](https://github.com/openclaw/openclaw/issues/130247)（8 月 26 日）— ACP 成本归因与 cron 终止条件，8 月末至今未决
- [#216716](https://github.com/openclaw/openclaw/issues/216716)（P2，stale）— 主会话 transcript 无限增长、session id 永不轮转，对长期运行用户是根本性问题
- [#197354](https://github.com/openclaw/openclaw/issues/197354)（stale）— 模型切换后 replay 丢弃推理历史，导致新模型重做已定工作

**健康度总结**：日关闭 > 新开的收敛比、稳定的 70+ 贡献者发布节奏、明确的标签/分级体系均为正面指标；风险集中在 P1 性能与消息可靠性积压，以及 2027.1.1-beta.1 的 paired device 默认行为变更可能带来的用户困惑。

---

## 横向生态对比

# 开源 AI 智能体生态横向对比分析报告
**数据日期：2027-01-02**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已从“功能原型”阶段整体迈入**生产化与稳定性攻坚**阶段：头部项目日活跃量（Issues/PR 更新）均达数百量级，单次发布聚合 70+ 乃至上千 PR。两个代表性项目不约而同地将重心从新功能转向**移动端体验打磨、长会话上下文/压缩管理、成本可观测性与多设备/多租户架构**，说明真实生产用户（团队共享 bot、重度自动化用户）已成为需求的主导来源。同时，Windows/安装升级路径碎片化、前缀缓存失效带来的 token 成本焦虑，是当前生态最普遍的用户痛点。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 215，关闭 285） | 500（新开/活跃 447，关闭 53） |
| PR 更新（24h） | 500（待合并 171，关闭 329） | 500（待合并 436，关闭 64） |
| 净收敛状态 | **收敛**（关闭 > 新开，Issue 净 -70、PR 净 -158） | **扩张**（积压增长，Issue 净 +394、PR 净 +372） |
| Release（近期） | 3 个（2 稳定版 + v2027.1.1-beta.1） | 3 个（v1.1.3 稳定 patch + 2 canary） |
| 单版聚合规模 | ~100 commits / 95-98 PRs / 71-73 contributors | **1,691 PRs** 汇总入 v1.1.3 |
| 核心驱动 | 维护团队 + 71+ 贡献者，roboclaw-bot 自动化辅助 | @teknium1 主导密集提交 + 社区 PR 采纳 |
| 健康度 | 高（收敛节奏好，但 P1 性能积压） | 高（吞吐极强，但 PR 评审带宽是瓶颈，436 待合并） |

**关键判断**：OpenClaw 处于“清积压、稳质量”的收敛态；Hermes 处于“高吞吐、大汇总”的扩张态。两者模式截然不同，但均属健康。

---

## 3. OpenClaw 在生态中的定位

- **规模与节奏标杆**：接近每日一版的发布节奏、稳定 70+ 贡献者/版本、净收敛的 issue/PR 比，OpenClaw 展现了生态中最成熟的工程管理体系（P1/P2 分级、sweep 自动化、明确的 needs-decision 流转）。
- **优势**：多渠道（iOS/Android/Web/Telegram/WhatsApp/Matrix/ACP/A2A）覆盖最广；用量统计按 agent/日期拆解（#237826）领先 Hermes 的可观测性诉求（Hermes #17037 仍是功能请求）。
- **技术路线差异**：OpenClaw 强调**多设备配对架构**（paired device worker 宿主），Hermes 走**多 profile gateway + skills 生态**路线；OpenClaw 的风险面在 Gateway 主线程阻塞与更新停机，Hermes 的风险面在压缩竞态与安装路径碎片化。
- **社区规模对比**：两者社区贡献闭环均健康（维护者保留社区作者署名），但 OpenClaw 的积压处理速度明显更快，P1 待修问题虽多但均有明确归因与队列。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 说明 |
|---|---|---|---|
| **上下文压缩/长会话可靠性** | #216716 transcript 无限增长、#185111 大会话快照 19-25s、#209249 缓存破坏 | #175511 压缩误判、#179190 finalize 压缩竞态、#85902 recover-compression | 两者最深的共同痛点，长时自主运行的基石能力 |
| **Cron/自主任务终止与安全** | #130247 cron 无终止条件、#211568 Goal 持久化恢复 | #50268 `runtime_cap_seconds` 硬限制 | Hermes 已有 PR 在前，OpenClaw 待启动 |
| **成本可观测性与归因** | #130257 ACP 子运行成本无法归因、前缀缓存失效系列（#209249 等） | #49967 skills token 瓶颈、#17037 响应元数据钩子 | 用户把缓存/上下文稳定性视为**费用问题** |
| **多代理/消息结果交接可靠性** | #232621 A2A 丢答案、#238713/#238739 命令结果排队 | #87559/#47699（已修复）入队不排空、#176291 回复通知失败 | 同一问题族，Hermes 已部分收敛 |
| **安装/升级路径可靠性** | #181662 更新停机 19min、#203897 半写入重启 | Windows/Store/wheel 多渠道分裂（#49529、#127387、#75724） | 生态级通病：升级=中断 |

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多渠道 chat 宿主、语音通话上下文（#238198）、移动端深打磨 | Kanban 工作流、500+ skills 生态、桌面端、Microsoft Store |
| 目标用户 | 多设备重度用户、多代理自动化用户、Telegram/Matrix 渠道用户 | 共享团队 bot（投资团队）、skills 重度定制用户、Windows 桌面用户 |
| 架构关键差异 | Paired device worker 分配、SQLite 单写者 + 只读 worker 隔离、A2A/ACP 跨 agent 协议 | 多 profile gateway、压缩摘要体系、自建模型服务器 + 备份接管 |
| 治理风格 | 结构化分级 + bot 自动化，收敛导向 | 维护者亲征 + 大型汇总发版，吞吐导向 |

---

## 6. 社区热度与成熟度

- **快速迭代/扩张期**：**Hermes Agent** —— 1,691 PR 单版汇总、canary 高频构建、维护者日均多 PR，功能与渠道扩张迅猛；代价是 436 待合并 PR 的评审瓶颈和 Issue 净增 394 的积压。
- **质量巩固/收敛期**：**OpenClaw** —— 关闭量全面反超新增、两天 200 commits 入稳定线、移动端转入细粒度 UX 打磨；代价是多个 8-10 月高龄 P1（#185111、#162211、#181662）处于 waiting-on-maintainer。
- **成熟度信号**：两者均出现真实生产团队用户与重度自动化用户（Hermes 的投资团队共享 bot、OpenClaw 的 23 万事件 Telegram 会话），说明产品已越过“玩具”门槛；差异在 OpenClaw 的可观测性（用量统计）已落地，Hermes 仍在请求阶段。

---

## 7. 值得关注的趋势信号

1. **“缓存字节稳定性 = 成本”**：两项目用户均把前缀缓存失效、上下文重建视为直接 token 计费问题。对开发者：智能体框架的上下文管理 API 设计必须把 provider 前缀缓存兼容性作为一等公民。
2. **长会话压缩是自主性的瓶颈**：会话状态管理（压缩竞态、transcript 增长、恢复命令）取代“能调用工具”成为核心竞争力。可预期“session 状态机 + 显式恢复工具”将成为标配。
3. **多租户/共享 agent 安全是下一个战场**：Hermes #3897（每用户 RBAC，9 个月未决）与 OpenClaw 审批/安全深化（#177573 同类、#238198 安全边界标记）指向同一方向：从单人助手到团队基础设施。
4. **Skills/插件的规模化成本**：Hermes 500+ skills 用户的 token 瓶颈（Skill Graph 动态发现）预示“全量 system prompt”模式即将失效，动态技能路由是必然方向。
5. **升级路径是留存杀手**：停机 19 分钟且递增、半写入状态、诊断工具误报——“升级=中断”模式在两项目均引发用户沮丧。零停机/事务式升级应作为架构级需求，而非补丁。
6. **自动化 bot 贡献与维护者亲征并行**：roboclaw-bot 的文档/诊断 PR、@teknium1 保留社区署名的 patch 系列，显示 AI 辅助维护 + 高信任社区协作正在成为头部项目的标准运维模式。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 · 2027-01-02

## 1. 今日速览

Hermes Agent 处于高度活跃状态：过去 24 小时 Issues 活跃更新 500 条（新开/活跃 447，关闭 53），PR 更新 500 条（待合并 436，合并/关闭 64），日均百级的合并量表明主干开发节奏极快。昨日（1 月 1 日）连发 3 个版本，其中 **v1.1.3 正式补丁版**将自 v1.1.2 以来合并的 **1,691 个 PR** 汇总为全渠道稳定发布（桌面端、Microsoft Store、CLI、Docker、Hermes Cloud），另有两个 canary 版本。核心维护者 @teknium1 今日密集提交多个面向用户可感知体验的修复 PR（备份、gateway、桌面交互），社区侧则以 Windows/安装打包、MCP、skills 生态类问题为主。

## 2. 版本发布

### v1.1.3（2027-01-01）— 稳定补丁版
- 将自 v1.1.2 以来 **1,691 个已合并 PR** 滚动汇总为稳定版本
- 覆盖全渠道：macOS (.dmg/.zip)、Windows 安装器、Linux AppImage、Microsoft Store 应用、CLI、Docker、Hermes Cloud
- 定位为 Patch release，无明确破坏性变更声明，但建议从 v1.1.2 升级前查看 release notes 全量变更

### Canary 版本
- `canary.20270101T192859Z-v1.1.3`：基于 v1.1.3 的最新 canary 构建
- `canary.20270101T064715Z-v1.1.2`：基于 v1.1.2 的 canary 构建
- 链接：https://github.com/NousResearch/hermes-agent/releases

## 3. 项目进展

今日合并/关闭 64 个 PR，重点方向：

**关闭/落地：**
- [#50273](https://github.com/NousResearch/hermes-agent/pull/50273) 阿里巴巴 Coding Plan 模型列表新增 `qwen3.7-plus`（已 implemented-on-main）
- [#91085](https://github.com/NousResearch/hermes-agent/pull/91085) WhatsApp 管理员检查前规范化 JID，修复管理员校验静默失败
- [#135321](https://github.com/NousResearch/hermes-agent/pull/135321) 桌面端 Bot Mode MCP 设置路由至 bot 自身的连接与 profile，修复跨 profile 串扰

**今日新开并活跃推进（@teknium1 主导）：**
- [#181793](https://github.com/NousResearch/hermes-agent/pull/181793)：自建模型服务器宕机时本地备份接管从"最长等待 6 小时”缩短到秒级（修复 #181393）
- [#181785](https://github.com/NousResearch/hermes-agent/pull/181785)：全量备份恢复不再静默覆盖当前激活 agent，改为提前告知并给出恢复命令
- [#181846](https://github.com/NousResearch/hermes-agent/pull/181846)：gateway "Send now" 不再丢弃压缩暂停期间写了一半的摘要
- [#181827](https://github.com/NousResearch/hermes-agent/pull/181827)：多 profile gateway 空闲时 CPU 占用优化
- [#181830](https://github.com/NousResearch/hermes-agent/pull/181830)：桌面 @ 选择器正确处理带重音字符的 agent 名称
- [#181831](https://github.com/NousResearch/hermes-agent/pull/181831)：cron 报告被 provider 安全过滤截断时保留已生成内容并标记 incomplete

**长期大型 PR 持续活跃：**
- [#85902](https://github.com/NousResearch/hermes-agent/pull/85902)：`hermes sessions recover-compression` 命令——卡死压缩状态的安全恢复路径（大型特性，needs-decision）
- [#50268](https://github.com/NousResearch/hermes-agent/pull/50268)：cron 每任务 `runtime_cap_seconds` 墙钟硬限制

整体看，项目从"功能堆量"进入“稳定性+体验打磨"阶段，1,691 PR 汇总为一个 patch 版本，主干吞吐极强。

## 4. 社区热点

**最活跃讨论：**

1. [#152998](https://github.com/NousResearch/hermes-agent/issues/152998)（17 评论）— Kanban 看板卡片间依赖边绘制特性。作者持续更新工程进展，前置性能优化 PR #163687 已开（离屏卡片跳过样式重算）。诉求：看板可视化增强，社区以“边框、无嵌套、视觉细节”讨论深入。
2. [#47954](https://github.com/NousResearch/hermes-agent/issues/47954)（13 评论，已关闭）— honcho 内存 provider 启动竞态告警。标记 implemented-on-main，属已落地修复。
3. [#3897](https://github.com/NousResearch/hermes-agent/issues/3897)（12 评论，5 👍）— Telegram 共享机器人场景的**每用户工具 RBAC**。真实团队（4-10 人投资团队）将 Hermes 作为共享 bot 使用，`TELEGRAM_ALLOWED_USERS` 粒度不足。标记 needs-decision，是多租户安全的关键诉求，长期未决。
4. [#49529](https://github.com/NousResearch/hermes-agent/issues/49529)（10 评论）— PyPI 0.17.0 wheel 安装：`hermes doctor` 误报 venv 入口点缺失 + 可选 skills 未打包进 wheel。标记 wontfix，反映源码安装与 wheel 安装路径分裂的长期痛点。
5. [#176291](https://github.com/NousResearch/hermes-agent/issues/176291)（10 评论，P1）— Windows Store v1.1.1 中 message_agent 回复通知 exit 126 失败。

**PR 热点：** 今日 @teknium1 的系列 PR（#181785/#181793/#181827/#181846）均以"Plain words"风格撰写，注重用户可理解的 changelog，且普遍保留社区贡献者原始 commit（如基于 #181394、#181270、#181510），体现良好的社区协作礼仪。

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态/fix |
|---|---|---|
| **P1** | [#176291](https://github.com/NousResearch/hermes-agent/issues/176291) Windows Store v1.1.1: message_agent 请求送达但回复通知失败（exit 126） | OPEN，尚无明确 fix PR |
| **P2** | [#179190](https://github.com/NousResearch/hermes-agent/issues/179190) Kanban 长任务在 finalize 阶段因压缩/锁竞态硬失败，被记账为 crash 并烧尽重试预算 | OPEN，sweeper 标记 fix/partial |
| **P2** | [#127387](https://github.com/NousResearch/hermes-agent/issues/127387) 遗留 in-tree py3.11 venv 污染 py3.14 daemon 的 `rpds`，导致所有 outputSchema MCP 工具失败 | OPEN，investigate |
| **P2** | [#175511](https://github.com/NousResearch/hermes-agent/issues/175511) 压缩摘要识别将工具输出中"引用”的摘要误当合并摘要，用户消息被替换、工具结果被丢弃 | OPEN，area/compression |
| **P2** | [#148329](https://github.com/NousResearch/hermes-agent/issues/148329) Skill 锁阻塞所在 git 仓库**所有**写操作，与锁无关的 push 也被拒绝 | OPEN，severity high |
| **P2** | [#48523](https://github.com/NousResearch/hermes-agent/issues/48523) convert_messages 未剥离内部元数据字段，strict provider 下返回 400 | OPEN，fix/partial |
| **P2** | [#121024](https://github.com/NousResearch/hermes-agent/issues/121024) Docker sandbox 未就绪时 spilled tool result 以宿主路径广播，read_file/execute_code 找不到文件 | OPEN |
| **P2** | [#75724](https://github.com/NousResearch/hermes-agent/issues/75724) Windows `hermes update --backup` 遇到非 SQLite 的 .db 文件即中断 | OPEN，fix 已确认 |
| **P2** | [#96418](https://github.com/NousResearch/hermes-agent/issues/96418) loopback 绑定禁用 WS keepalive，反向代理场景下每个死客户端泄漏一个 PTY 子进程 | OPEN，源码级缺陷已核实 |
| 已修复 | [#143007](https://github.com/NousResearch/hermes-agent/issues/143007) 符号链接 state.db 的启动所有权检查回归 — **已关闭（implemented-on-main）**，应含于 v1.1.3 | ✅ |
| 已修复 | [#107232](https://github.com/NousResearch/hermes-agent/issues/107232) Windows 下 .cmd 批处理文件导致浏览器子进程挂起 | ✅ CLOSED |
| 已修复 | [#87559](https://github.com/NousResearch/hermes-agent/issues/87559) ACP 注入的 MCP server 工具未进入可调用目录 | ✅ CLOSED |
| 已修复 | [#47699](https://github.com/NousResearch/hermes-agent/issues/47699) Slack /goal 续跑入队后不自动排空 | ✅ CLOSED |

**模式观察**：Windows 平台（#176291/#75724/#25502/#107232）和安装/升级路径（#127387/#49529/#48689）是 bug 聚集区，sweeper 标签系统运转成熟，多数 issue 已 code-confirmed 并分配优先级。

## 6. 功能请求与路线图信号

**有望纳入下个版本：**
- [#181827](https://github.com/NousResearch/hermes-agent/pull/181827) gateway 空闲 CPU 优化（#180911 的一部分）— 维护者亲自推进，活跃中
- [#181830](https://github.com/NousResearch/hermes-agent/pull/181830) 桌面 @ 选择器重音字符 — 针对刚发布的 1.1.x
- [#156836](https://github.com/NousResearch/hermes-agent/pull/156836) Slack 消息链接自动解析线程（`slack.resolve_permalinks`）— ci-reviewed，接近落地

**大型方向（needs-decision，路线图信号）：**
- [#49967](https://github.com/NousResearch/hermes-agent/issues/49967)（8 评论）**Skill Graph**：500+ skills 用户的 token/上下文瓶颈，请求动态技能发现替代全量塞 system prompt — destination-plugin-catalog，诉求真实且紧迫
- [#3897](https://github.com/NousResearch/hermes-agent/issues/3897) gateway 每用户工具 RBAC — 多租户安全边界，长期热门（5 👍）
- [#48997](https://github.com/NousResearch/hermes-agent/issues/48997) 桌面端废弃运行时会话与 owned backend 的显式生命周期关闭 — destination-core
- [#177573](https://github.com/NousResearch/hermes-agent/issues/177573) skill 写审批记录目标锚点，防止“审批时目标已被改”——审批安全深化的信号
- [#50180](https://github.com/NousResearch/hermes-agent/issues/50180) 桌面完成提示音音量调节（默认输出不足 3%）
- [#17037](https://github.com/NousResearch/hermes-agent/issues/17037) gateway 响应元数据/页脚钩子（模型名、耗时、token 用量）— 4 👍，本地部署可观测性诉求

## 7. 用户反馈摘要

- **共享/团队场景成熟**：投资团队通过 Telegram 共享 bot（#3897）、多 agent 协作（#176291）表明 Hermes 已进入真实生产使用，对 RBAC、跨 agent 通知可靠性的要求随之提高。
- **重度 skills 用户出现**：300~500+ 自定义 skills 用户报告 token 成本压力（#49967），skills 生态是核心吸引力也是负担。
- **安装体验割裂感**：wheel、源码、Microsoft Store、Docker 多渠道并存，但彼此不一致（#49529、#127387、#75724），升级路径上的 "doctor 误报” 类问题反复出现，削弱用户对诊断工具的信任。
- **长任务可靠性焦虑**：Kanban worker 崩溃记账（#179190）、压缩竞态（#175511）显示长时自主运行场景下，上下文压缩与会话状态管理是最脆弱的环节。
- **正面信号**：v1.1.3 发布说明明确列出全渠道交付；多个社区 PR（#181394、#181270、#181510）被维护者采纳并保留署名，社区贡献闭环健康。

## 8. 待处理积压

- **[#3897](https://github.com/NousResearch/hermesResearch/hermes-agent/issues/3897)**（2026-03 开启，9 个月未决）gateway RBAC — 标记 needs-decision，5 👍，涉及安全边界，建议尽快给出设计决策。
- **[#48523](https://github.com/NousResearch/hermes-agent/issues/48523)**（2026-06 开启）strict provider 400 — fix/partial 状态持续，阻塞部分 provider 用户。
- **[#48689](https://github.com/NousResearch/hermes-agent/issues/48689)** `hermes doctor` 多项误报（npm 漏洞、Gemini key）— 诊断工具可信度问题，修复性价比高。
- **[#25502](https://github.com/NousResearch/hermes-agent/issues/25502)**（2026-05 开启）Windows Scheduled Task gateway 状态误报 — fix/partial 长期悬置。
- **[#17345](https://github.com/NousResearch/hermes-agent/issues/17345)** hermes 与 openclaw skills 目录互相污染 — 涉及潜在信息泄露面，2026-04 至今 OPEN，值得安全审查。
- **大型 PR 积压**：#85902（压缩恢复）、#50268（cron runtime cap）、#134111（超长 reasoning 提升修复）均 needs-decision + effort-large/medium，待合并 PR 总量 436，评审带宽是当前主要瓶颈。

---
*数据截至 2027-01-02；项目整体健康度：高（发版节奏稳定、issue 处理体系成熟、社区贡献闭环良好；主要风险在 Windows/安装路径碎片化与长任务会话状态稳定性）。*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*