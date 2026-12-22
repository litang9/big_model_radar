# OpenClaw 生态日报 2026-12-22

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-22 02:07 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-22

## 1. 今日速览

OpenClaw 今日保持极高的社区活跃度：过去 24 小时内 Issues 更新 500 条（新开/活跃 408，关闭 92），PR 更新 500 条（待合并 25，已合并/关闭 475），合并吞吐量巨大，社区贡献消化能力强。项目发布了 3 个新版本，包括主版本 v2026.12.17（241 commits · 199 PRs · 88 contributors）、beta 修补版 v2026.12.18-beta.3，以及 gateway-only 的 `extended-stable`（LTS 等价）版本 v2026.11.34，显示出多通道发布策略的成熟。讨论焦点集中在认证/配额路由（Claude CLI 回归、多 profile 切换）、语音通话多语言支持以及 deep_research 引擎的错误吞噬问题。整体健康度：高活跃 + 高闭环率，但 P1/P2 级积压问题仍多且长期依赖维护者决策。

## 2. 版本发布

### v2026.12.18-beta.3
- **亮点**：模型配额耗尽时，兼容的 fallback 模型可以从已记录的工具结果继续执行，不重复已完成工作、不丢失委派任务上下文（#227712 / #227348，感谢 @VACInc 和 @daniel-lxs）。Gateway 重启后，逾期的 one-shot 任务可恢复（release notes 被截断，建议查看完整说明）。
- **影响**：直接缓解 #205076（配额触发的定时任务连环失败）一类问题。

### v2026.12.17（主版本）
- 规模：241 commits · 199 pull requests · 88 contributors，覆盖范围大，详细变更见官方 release notes。

### v2026.11.34（extended-stable / LTS 等价）
- Gateway-only 渠道：2026 年 11 月末版本 + 关键安全更新、可靠性/性能修复、新模型支持。适合不想跟 beta 节奏的生产部署用户。

**迁移注意**：从 2026.11.x 升级的用户注意 #228360 报告的 Claude CLI 在 2026.12.15/16 上的回归（HTTP 400 third-party usage），beta.3 中可能已有针对性修复，升级前建议确认。

## 3. 项目进展

今日 475 个 PR 被合并/关闭，代表性进展：

- **配额容错**（v2026.12.18-beta.3 核心）：quota fallback 无缝续跑，是多 profile 用户的重大体验改善。
- **[Signal 渠道]** [#195665](https://github.com/openclaw/openclaw/pull/195665)（保留原生文本样式）、[#195682](https://github.com/openclaw/openclaw/pull/195682)（原生投票）、[#195677](https://github.com/openclaw/openclaw/pull/195677)（读回执作为下一轮上下文）——Signal 渠道能力大幅补齐。
- **[插件]** [#195761](https://github.com/openclaw/openclaw/pull/195761)：allowlist 别名/大小写匹配修复；[#195687](https://github.com/openclaw/openclaw/pull/195687)：重复 update 变为 no-op。
- **[Gmail]** [#195753](https://github.com/openclaw/openclaw/pull/195753)：watch 注册失败分钟级重试（原先可能 12 小时无推送）。
- **[平台]** 一批 Android/macOS/Apple SDK 修复落地（后台定位披露 #195729、网关切换残留状态 #195725/#195685、数值编码 #195719 等），多端一致性持续提升。
- **[模型]** #195681/#195658：native-owned 模型正确读取 catalog 上下文窗口。

**新开待合并（25 个中）**：[#229970](https://github.com/openclaw/openclaw/pull/229970) 回滚 #228715——阻止沙箱内 1100+ 生成文档文件污染 `git status`（安全敏感，XL 级）；[#229976](https://github.com/openclaw/openclaw/pull/229976) 修复 SQLite planner 维护的 CI 偶发失败。

整体判断：项目以日均数百 PR 的速度推进，渠道生态（Signal/Gmail/Google Meet）、多端客户端和更新可靠性是当前主攻方向。

## 4. 社区热点

评论数最多的 Issues：

1. [#183048](https://github.com/openclaw/openclaw/issues/183048)（21 评论）：Slack 出站消息 `unknown_after_send` 状态无 CLI 可查/结算，消息丢失不可观测——消息可靠性诉求强烈。
2. [#167609](https://github.com/openclaw/openclaw/issues/167609)（20 评论）：Code Mode 将 guest-script TypeError 报为内部 internal_error，作者 12-16 在 main 上完成了 live repro，错误分类需求明确。
3. [#164965](https://github.com/openclaw/openclaw/issues/164965)（13 评论）：语音通话仅支持 en-US，多语言用户核心痛点。
4. [#113159](https://github.com/openclaw/openclaw/issues/113159)（12 评论）：除 OpenAI/Codex 外所有 provider 的配额冷却都退化为 30s→5min 通用值，未用真实重置时间。
5. [#158144](https://github.com/openclaw/openclaw/issues/158144)（11 评论）：claude-cli 长会话被钉死在周限额 profile 上，不切换 auth.order 下一个 profile。
6. [#202001](https://github.com/openclaw/openclaw/issues/202001)（11 评论）：system prompt 段落抖动导致 prompt cache 失效——成本敏感用户关注。

**共性诉求**：多认证 profile 智能路由/配额处理、错误信息可观测性（真实的、可诊断的）、非英语场景支持。

## 5. Bug 与稳定性（按严重度）

| 严重度 | Issue | 状态/修复 |
|---|---|---|
| **P0** | [#153401](https://github.com/openclaw/openclaw/issues/153401) 更新恢复需人工干预服务/状态/诊断 | 长期 OPEN，无 fix PR |
| **P1** | [#228360](https://github.com/openclaw/openclaw/issues/228360) Claude CLI 2026.12.15/16 新会话 HTTP 400（**回归**，bug 标签） | 待确认 beta.3 是否覆盖 |
| **P1** | [#183802](https://github.com/openclaw/openclaw/issues/183802) Agent SQLite 事务 commit 阶段 35–61s 停滞 | 无 fix PR，需调查 |
| **P1** | [#213522](https://github.com/openclaw/openclaw/issues/213522) WhatsApp 每 10 分钟整点断连（600/1200/1800s 精确节奏） | 需 info |
| **P1** | [#197422](https://github.com/openclaw/openclaw/issues/197422) Talk 在 Gateway socket 掉线后继续委派，工具报权限错误 | 无 fix PR |
| P2 | [#205722](https://github.com/openclaw/openclaw/issues/205722) Telegram 直聊出站静默跳过（11.7 起回归） | 待 live repro |
| P2 | [#205501](https://github.com/openclaw/openclaw/issues/205501) / [#205619](https://github.com/openclaw/openclaw/issues/205619) deep_research 引擎吞噬真实错误 / 全模型 partial | 无 fix PR |
| P2 | [#203473](https://github.com/openclaw/openclaw/issues/203473) secrets egress 代理 chunked 响应 64KiB 后挂起 | 待处理 |

已闭环：[#210696](https://github.com/openclaw/openclaw/issues/210696)（npm 转换后 update 失败）、[#226377](https://github.com/openclaw/openclaw/issues/226377)（WebChat 9 分钟重试，已关闭）、[#206140](https://github.com/openclaw/openclaw/issues/206140)（cron 运行中 session 显示 idle）。

## 6. 功能请求与路线图信号

- **语音通话生态**（@saftall 系列提案）：通话语言设置 [#164965](https://github.com/openclaw/openclaw/issues/164965)、通话级工具 allowlist [#164954](https://github.com/openclaw/openclaw/issues/164954)、转接真人 [#174301](https://github.com/openclaw/openclaw/issues/174301)——三条均标 needs-product-decision，构成完整的电话运营能力包。
- **hook 安全能力**：[#166158](https://github.com/openclaw/openclaw/issues/166158) 向 `before_tool_call` 暴露解析后的消息目标，needs-security-review。
- **可运维性**：git 备份超时可配置 + 表级排除 [#204701](https://github.com/openclaw/openclaw/issues/204701)；模型选择器隐藏不可用模型 [#203793](https://github.com/openclaw/openclaw/issues/203793)。
- **Steer 交付协调**：[#204824](https://github.com/openclaw/openclaw/issues/204824) gateway 级 steer-first 交付。
- **纳入判断**：beta.3 的 quota fallback 表明配额路由（#113159/#158144）方向已获工程投入；多个 issue 带 `linked-pr-open` 标签（#204135/#205487/#217111/#205312），下版本合并概率较高。

## 7. 用户反馈摘要

- **痛点**：
  - 消息可靠性焦虑：Slack/Telegram 出站“静默丢失”且无 CLI 可诊断（#183048、#205722）。
  - 配额/认证切换不智能：单 profile 打满后整组定时任务连环报错（#205076、#158144）。
  - 错误不可诊断：deep_research、Code Mode 都用通用文案掩盖真实失败原因（#205501、#167609）。
  - 升级路径脆弱：多次 update 相关失败报告（#201400、#205312、#204769）。
- **正面信号**：用户能给出极高质量的 repro 和日志（#213522 的精确 600s 断连节奏、#202001 的 cache digest 分析），说明核心用户群专业度高、投入深；v2026.12.17 有 88 位贡献者参与，社区贡献管道（roboclaw-bot 自动 PR 流）运转良好。

## 8. 待处理积压（维护者关注）

- [#153401](https://github.com/openclaw/openclaw/issues/153401)（P0，2026-09 开）更新恢复人工干预，影响 ux-release-blocker。
- [#113159](https://github.com/openclaw/openclaw/issues/113159)（stale，12 评论）配额冷却通用化——已有 beta.3 相关工程，建议关联收口。
- [#170818](https://github.com/openclaw/openclaw/issues/170818) Claude 5 回复被扣至 message_stop，needs-security-review 长期未决。
- [#205619](https://github.com/openclaw/openclaw/issues/205619) / [#205501](https://github.com/openclaw/openclaw/issues/205501) deep_research 引擎对部分用户完全不可用。
- 大量 `needs-maintainer-review` / `needs-product-decision` 标签的 diamond-lobster 级 issue（#183048、#167609、#192088 等），建议按 impact 维度分批清理。
- **PR 积压**：当前仅 25 个待合并 PR，积压压力小，但 #229970（沙箱 git 污染回滚，security-sensitive）建议优先评审。

---

## 横向生态对比

# 个人 AI 智能体开源生态横向对比分析报告

**数据基准日：2026-12-22**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正处在大规模功能扩张与架构收敛并行的阶段：头部项目均已从“单 CLI 工具”演进为“网关 + 多端客户端 + 消息渠道 + 插件市场”的平台型架构。两个核心项目今日合计处理 900+ 条 Issue 更新和 1000 条 PR 更新，日均数百 PR 的合并吞吐表明社区贡献管道已高度自动化（如 OpenClaw 的 roboclaw-bot）。共同的成长烦恼在于：多渠道消息可靠性、认证/配额智能路由、非英语国际化，以及“大合并带来的回归长尾”——架构演进速度明显快于稳定性收敛速度。

---

## 2. 各项目活跃度对比

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 408，关闭 92） | 370（新开/活跃 328，关闭 42） |
| PR 更新（24h） | 500（合并/关闭 475，待合并 25） | 500（合并/关闭 142，待合并 358） |
| Release | 3 个（主版本 + beta + LTS 等价通道） | 1 个（canary） |
| 关闭/新增比 | 约 0.23 | 约 0.13 |
| PR 积压压力 | 低（25 个待合并） | **高（358 个待合并）** |
| 健康度评估 | 高活跃 + 高闭环，多通道发布成熟 | 高活跃 + 低闭环，回归收敛期 |
| 稳定性 | ★★★★（P0/P1 有积压但管线通畅） | ★★★（两大合并回归长尾未收口） |

**关键差异**：OpenClaw 的“贡献消化能力”显著更强——同样 500 条 PR 更新，OpenClaw 合并 475 vs Hermes 合并 142；Hermes 的关闭/新增比（0.13）远低于 OpenClaw（0.23），问题发现速度明显快于修复速度。

---

## 3. OpenClaw 在生态中的定位

**优势：**
- **发布工程成熟度领先**：主版本（241 commits / 199 PRs / 88 contributors）+ beta + gateway-only LTS 三通道并行，是同类中唯一提供明确 LTS 等价通道的项目，对生产部署用户友好。
- **渠道生态最深**：Signal（原生投票、文本样式、读回执）、Gmail（watch 重试）、Google Meet、WhatsApp、Telegram 覆盖面远超 Hermes 当前消息渠道布局。
- **PR 评审管道通畅**：25 个待合并 PR vs Hermes 的 358 个，维护带宽充裕。

**技术路线差异：**
- OpenClaw 主攻**多 profile 认证/配额智能路由**（beta.3 的 quota fallback 无缝续跑是标志性能力）和**多渠道消息可靠性**。
- Hermes 主攻**agent 编排**（delegation 子代理常驻指令与工具上限）和**自建 Desktop/移动端体验**（多平台安装包、语音链路）。

**社区规模**：OpenClaw 单版本 88 contributors、500 Issue 日活；Hermes 插件目录（plugin-catalog）是外部贡献最活跃入口，生态广度接近但治理效率暂落后。

---

## 4. 共同关注的技术方向

| 技术方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **认证/配额智能路由** | #113159、#158144、beta.3 quota fallback | — | 多 profile 切换、真实冷却时间、限额耗尽不丢上下文 |
| **非英语/i18n** | #164965（语音通话仅 en-US） | #148341（移动端缺 i18n，Desktop 已有 17 语言） | 国际化是两项目共同的第二战场 |
| **语音链路** | 语音通话生态三条提案（转接真人、通话级 allowlist） | #171167 iOS 语音 handoff 失败、#171166 Android 语音不经 STT | 语音是下一个交互主战场，但两端都未成熟 |
| **上下文压缩/缓存** | #202001 prompt cache 抖动失效 | #164041 压缩丢失不可信标记、#173351 压缩摘要失真 | 长会话成本与安全性交汇点 |
| **多端/多客户端一致性** | Android/macOS/Apple SDK 批量修复 | #143547 统一网关回归、跨客户端消息不可见 | “架构收敛 → 回归长尾”是共同模式 |
| **消息渠道可靠性** | Slack/Telegram 出站静默丢失 | Telegram 斜杠命令被拒、BlueBubbles 双会话 | 消息可观测性（CLI 可诊断）是共性缺口 |

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 消息渠道广度、配额路由、定时任务/cron 可靠性 | Agent 编排（Kanban、delegation）、自研 GUI/移动端 |
| 目标用户 | 多渠道部署的“助理型”用户、生产运维用户（LTS 通道） | 重 Desktop/移动端交互的个人用户、插件开发者 |
| 架构 | Gateway 中心化 + 渠道适配层，LTS 可选 | 统一网关（#106742 大合并）+ 单进程收敛，Desktop 重设计默认 |
| 生态策略 | 核心仓库内高强度贡献 + bot 自动化 PR | 开放 plugin-catalog 外部提交（aether、Warlock 等） |
| 风险画像 | P0/P1 积压依赖维护者决策，升级路径偶发回归 | 大合并回归长尾（92 评论追踪帖）+ 压缩安全类缺陷 |

---

## 6. 社区热度与成熟度

- **快速迭代 + 高吞吐阶段（OpenClaw）**：日均 475 PR 合并、三通道发布，但 P0（#153401 更新恢复人工干预，9 月开）长期未决，质量巩固依赖维护者带宽。
- **扩张后的回归收敛期**：两大架构合并（统一网关、Desktop 重设计）的回归是最大信任成本，358 PR 评审积压拖慢修复节奏，建议 v1.0.8 stable 前设回归收敛目标。
- **共同信号**：两个项目的核心用户群专业度极高（精确 600s 断连节奏分析、prompt cache digest 分析、高质量 repro），说明用户群已从尝鲜者转向深度依赖者——这是生态成熟的标志，也是稳定性压力的来源。

---

## 7. 值得关注的趋势信号

1. **网关化成为标配架构**：两个项目都在向“单一网关进程 + 多客户端接入”收敛，且都付出了显著回归代价。对开发者的启示：网关化收益大，但必须配套回归追踪机制和灰度发布通道（OpenClaw 的 LTS 通道是值得借鉴的解法）。

2. **配额/认证路由成为护城河能力**：多 provider、多 profile 场景下“限额耗尽不丢上下文无缝续跑”（OpenClaw beta.3）是成本敏感用户的硬需求，也是差异化竞争力。

3. **上下文压缩安全化**：压缩摘要丢失 `<untrusted_tool_result>` 标记（Hermes #164041）提示：压缩不再是纯性能问题，而是提示注入的残留风险面。

4. **语音 + 移动端是下一战场但均不成熟**：两个项目在语音（多语言、handoff、STT）和移动端（i18n、客户端一致性）上都有明显缺口，先补齐者获得先发优势。

5. **插件目录是最健康的社区贡献入口**：Hermes 的 plugin-catalog 模式（外部维护者自主提交版本）提供了低摩擦贡献路径，值得所有 agent 项目借鉴。

6. **可观测性是共性短板**：错误吞噬（deep_research、Code Mode 通用文案）和消息静默丢失的共同解法是结构化错误分类 + CLI 级诊断能力——这可能是下一个值得投入的开源方向。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：** 2026-12-22
**项目：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. 今日速览

Hermes Agent 今日保持**高活跃度**：过去 24 小时 Issues 更新 370 条（新开/活跃 328，关闭 42），PR 更新 500 条（待合并 358，合并/关闭 142），并发布了 1 个 canary 版本。项目处于 v1.0.x 稳定迭代期，当前工作重心集中在三方面：**统一网关（#106742）合并后的回归收敛**、**Desktop 重设计的稳定性修复**，以及 **移动端（iOS/Android beta）与语音链路的补齐**。社区贡献生态繁荣——大量 plugin-catalog 提交来自外部维护者，显示插件生态正在快速扩张。关闭/新增比（42/328）偏低，说明问题发现速度仍快于修复速度，积压压力持续存在。

---

## 2. 版本发布

### canary.20261221T065238Z-v1.0.8
**发布日期：** 2026-12-21

- 版本号：`canary.20261221T065238Z-v1.0.8`，属 canary 频道（v1.0.8 的前置候选）
- 提供 **Hermes Desktop** 多平台安装包（macOS Apple Silicon DMG 等，详见 [Release 页面](https://github.com/NousResearch/hermes-agent/releases)）
- 从关联 Issue 时间线看，本 canary 主要承接 Desktop 重设计（#152168 合并于 12-02）后的回归修复与网关稳定性改进
- **迁移注意：** canary 为预发布通道，生产部署建议继续跟踪 stable 频道；Desktop 重设计已成为默认界面，从旧版升级的用户请优先核对 [#163051 追踪清单](https://github.com/NousResearch/hermes-agent/issues/163051)

---

## 3. 项目进展

今日合并/关闭 142 条 PR，重点包括：

- **[PR #155681](https://github.com/NousResearch/hermes-agent/pull/155681)（已关闭）** — 修复 outbox 4MB 限制触发 `WorkerPersistenceError` 后 `self.failure` 被永久 pin 住的问题，恢复压缩归档链路的可用性
- **[PR #163290](https://github.com/NousResearch/hermes-agent/pull/163290)（已关闭，ci-reviewed）** — Delegation 路由支持为子代理配置**常驻指令与工具上限**，"scout" 类只读研究型子代理成为可能。这是 agent 编排能力的实质性增强
- **[Issue #152136](https://github.com/NousResearch/hermes-agent/issues/152136)（已关闭）** — Desktop composer 的"Send 快捷键"可配置化落地，回应用户长期诉求（10 评论 / 5 👍）

**整体评估：** 待合并 PR 高达 358 条，评审管道压力较大。合并工作集中在 P2 级网关/会话/压缩修复，功能层面以 delegation 路由增强最值得注意。

---

## 4. 社区热点

**最热讨论（按评论数）：**

| Issue | 评论 | 核心议题 |
|---|---|---|
| [#143547](https://github.com/NousResearch/hermes-agent/issues/143547) | 92 | **统一网关合并后回归总追踪**（承接 #134889）。自 #106742 将所有本地会话收敛到单一网关进程后，CLI/TUI/Desktop/API/消息机器人/cron/Kanban 全链路出现连锁问题 |
| [#125727](https://github.com/NousResearch/hermes-agent/issues/125727) | 35 | 自动化 Nous 合并因大规模文件冲突被阻塞，影响内部集成流程 |
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) | 25 评论 / 10 👍 | **iOS GPT-Live 语音任务无法移交 agent**（P1）。音频正常但会话 handoff 失败，10 👍 表明移动端语音用户受影响面广 |
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | 24 | Desktop 重设计后 bugs/UX 回归追踪清单，持续更新中 |
| [#148341](https://github.com/NousResearch/hermes-agent/issues/148341) | 22 | 移动端缺 i18n（Desktop/网页端已有 17 语言），国际化用户诉求强烈 |

**背后诉求分析：** 社区情绪集中在"架构收敛太快、稳定性跟不上"——统一网关与 Desktop 重设计两个大合并带来的回归是当前最大的信任成本来源；移动端是明显的第二战场（语音、i18n、多客户端一致性）。

---

## 5. Bug 与稳定性

**按严重程度排列：**

### P1
- **[#171167](https://github.com/NousResearch/hermes-agent/issues/171167)** — iOS GPT-Live 音频正常但 agent 无 handoff，`ses...ute` 值非法。**暂无对应 fix PR**，10 👍，需优先处理
- **[#75444](https://github.com/NousResearch/hermes-agent/issues/75444)** — Kanban 自动分解器无限反弹被升级的任务（`block_recurrences` 耗尽后重新分发），自动化工单系统可用性受损。**暂无 fix PR**

### P2（含安全风险）
- **[#164041](https://github.com/NousResearch/hermes-agent/issues/164041)**（security）— 上下文压缩将 `<untrusted_tool_result>` 包装内容作为纯文本摘要，**失败标记丢失、不可信内容泄漏进摘要**，存在提示注入残留风险
- **[#173351](https://github.com/NousResearch/hermes-agent/issues/173351)** — 被 `HERMES_WRITE_SAFE_ROOT` 拒绝的写入在压缩后仍被摘要为"已写入"（#131673 修复的缺口），12-19 新报，**暂无 fix PR**
- **[#168326](https://github.com/NousResearch/hermes-agent/issues/168326)** — Windows Desktop 渲染完成的回复在 turn 结束时消失（hydrate 同步竞态）
- **[#171166](https://github.com/NousResearch/hermes-agent/issues/171166)** — Android 语音消息以纯附件送达，**从不经过 STT**
- **[#145363](https://github.com/NousResearch/hermes-agent/issues/145363)** — 含空格的模型 ID 切换失败
- **[#156129](https://github.com/NousResearch/hermes-agent/issues/156129)** — 浏览器 localStorage 满时 Webapp 直接中止发送

**已有 fix PR 的：** 跨客户端消息不可见（[PR #174370](https://github.com/NousResearch/hermes-agent/pull/174370)）、Windows 大错误文本冻结窗口（[PR #174388](https://github.com/NousResearch/hermes-agent/pull/174388)）、Matrix 加密房间媒体上传（[PR #174326](https://github.com/NousResearch/hermes-agent/pull/174326)）。

---

## 6. 功能请求与路线图信号

- **移动端 i18n（[#148341](https://github.com/NousResearch/hermes-agent/issues/148341)，P1）** — 已有 area/i18n 标签和 17 语言资源可复用，大概率进入下一版本
- **会话分组与状态排序（[#167238](https://github.com/NousResearch/hermes-agent/issues/167238)）** — 重设计后的自然延伸，P3 但契合当前 Desktop 迭代主线
- **Kanban 细粒度权限（[#100944](https://github.com/NousResearch/hermes-agent/issues/100944)）** — 按配置 deny worker 创建/链接卡片，needs-decision 状态
- **子代理常驻指令（[PR #163290](https://github.com/NousResearch/hermes-agent/pull/163290)）** — 已关闭/合并，Muse Code 式的专家路由模式已落地
- **插件生态扩张信号：** 今日多个 plugin-catalog PR（[aether 0.3.0](https://github.com/NousResearch/hermes-agent/pull/171224)、[Warlock 0.2.1](https://github.com/NousResearch/hermes-agent/pull/174294)、[windows-toast](https://github.com/NousResearch/hermes-agent/pull/174391)、[Advanced plugins](https://github.com/NousResearch/hermes-agent/pull/173322)），插件目录是当前最活跃的社区贡献入口
- **性能方向：** 空闲期预热导入与技能头（[PR #174383](https://github.com/NousResearch/hermes-agent/pull/174383)）、截图单次解码（[PR #174329](https://github.com/NousResearch/hermes-agent/pull/174329)）——冷启动/首 turn 延迟是明确的优化主线

---

## 7. 用户反馈摘要

**痛点集中区：**
1. **多客户端一致性**：用户在 Desktop 打开会话时看不到自己从手机/CLI 发出的消息和截图（[PR #174370](https://github.com/NousResearch/hermes-agent/pull/174370)）；反应（👍）被保存但 agent 感知不到（[#145472](https://github.com/NousResearch/hermes-agent/issues/145472)）
2. **消息平台接入边缘**：Telegram 会话上 CLI 斜杠命令全被拒（[#153927](https://github.com/NousResearch/hermes-agent/issues/153927)）；BlueBubbles 消息重复处理且每条消息产生两个并行会话（[#30708](https://github.com/NousResearch/hermes-agent/issues/30708)）
3. **信任类问题**：图像 turn 中注入的 memory/pre_llm_call 上下文在所有 transcript 中显示为用户本人文字（[#119190](https://github.com/NousResearch/hermes-agent/issues/119190)）——这直接损害"我看到的就是模型看到的"的透明度预期
4. **TTS 体验**：Linux 流式朗读偶发电流声（[#161007](https://github.com/NousResearch/hermes-agent/issues/161007)）、发送消息后偶发重读上一条回复（[#135623](https://github.com/NousResearch/hermes-agent/issues/135623)）
5. **重设计回归**：clarify 卡片消失导致 turn 悬挂（[#139189](https://github.com/NousResearch/hermes-agent/issues/139189)）、已完成回复折叠进"Worked for"后消失（[#167593](https://github.com/NousResearch/hermes-agent/issues/167593)）——重设计追踪帖 24 条评论显示老用户对新界面的适应成本较高

**满意点：** 发送快捷键可配置（#152136）关闭时收到 5 👍；plugin-catalog 的开放提交模式吸引大量外部维护者持续回流，生态健康度是显著亮点。

---

## 8. 待处理积压

**长期未决的重要 Issue（提醒维护者优先关注）：**

| Issue | 存续时间 | 优先级 | 建议动作 |
|---|---|---|---|
| [#30708](https://github.com/NousResearch/hermes-agent/issues/30708) BlueBubbles 无入站去重，每消息双会话 | **近 7 个月**（2026-05-23） | P2, needs-decision | 双会话可能引发状态分裂，应尽快决策 |
| [#77253](https://github.com/NousResearch/hermes-agent/issues/77253) 无语言标签代码块不渲染 | 2026-08-03 | P3 | 影响日常渲染体验，今日仍有更新 |
| [#75444](https://github.com/NousResearch/hermes-agent/issues/75444) Kanban 无限反弹 | 2026-07-31 | P1 | 标注 risk-automation，自动化系统核心缺陷，**无 fix PR** |
| [#125727](https://github.com/NousResearch/hermes-agent/issues/125727) Nous 集成合并冲突 | 2026-09-27 | — | 冲突文件量大，可能需要人工协调 |
| [#100944](https://github.com/NousResearch/hermes-agent/issues/100944) Kanban per-profile 权限 | 2026-09-02 | P3, needs-decision | 长期 pending 决策 |

**PR 评审积压：** 358 条待合并 PR 中，[PR #173533](https://github.com/NousResearch/hermes-agent/pull/173533)（13 项 tui-gateway 审计修复）和 [PR #163962](https://github.com/NousResearch/hermes-agent/pull/163962)（压缩 wire-truth 谓词）等高价值修复已等待多日，建议加快评审节奏以缓解 Issue 积压。

---

**健康度总评：** 活跃度 ★★★★★ | 修复吞吐 ★★★☆☆ | 社区生态 ★★★★★ | 稳定性 ★★★☆☆。当前最大的结构性风险是统一网关与 Desktop 重设计两大合并的回归长尾（#143547 的 92 条评论即为佐证），建议在 v1.0.8 stable 发布前设置回归收敛目标。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*