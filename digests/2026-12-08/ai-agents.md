# OpenClaw 生态日报 2026-12-08

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-08 06:44 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-08

## 1. 今日速览

OpenClaw 今日保持高活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 298，关闭 202），PR 更新 500 条（待合并 242，合并/关闭 258），并发布了新版本 v2026.12.6-beta.2。社区贡献热度显著——大量当日新开的 PR 已带完整问题复现与证明材料，其中不少已进入"ready for maintainer look"状态。核心焦点仍然集中在**消息投递可靠性、Gateway 内存/稳定性、会话状态管理**三大主题。整体看，项目吞吐健康，但多个 P0 级稳定性问题仍处于"needs-maintainer-review"积压状态，值得关注。

## 2. 版本发布

### v2026.12.6-beta.2
- **核心亮点**：**重启后保持聊天连续性**。OpenClaw 现在会保留已确认的 follow-up 与子代理（child-agent）结果，重启后恢复的工作仍保持在原请求者的访问范围内（#211352、#212145、#212137，相关 #211337）。
- **贡献者**：@daniel-lxs、@RomneyDa、@joshavant
- **破坏性变更**：本次发布说明未提及。
- **迁移提示**：此前受重启丢消息影响的用户（如 #215480 修复场景）建议升级验证；但注意 #200224 报告的配置迁移问题——2026.11.5 beta 曾拒绝已废弃的 `agents.defaults.heartbeat` 配置，升级前建议检查相关配置项。

## 3. 项目进展

今日合/关 258 个 PR，更新/合并流向主要覆盖：

- **重启恢复与投递可靠性**（与 beta.2 版本主线呼应）：
  - [PR #215480](https://github.com/openclaw/openclaw/pull/215480) 修复 one-shot 自动化在重启后的重试结果公告丢失（已 ready for review）
  - [PR #215532](https://github.com/openclaw/openclaw/pull/215532) 修复含超大旧消息的聊天无法通过 ACP 重新打开
- **渠道修复**：
  - [PR #215524](https://github.com/openclaw/openclaw/pull/215524) Slack 新 DM 会话保留转发引用内容
  - [PR #215486](https://github.com/openclaw/openclaw/pull/215486) WhatsApp 群组编辑消息补充 @提及时能正确回复
  - [PR #215474](https://github.com/openclaw/openclaw/pull/215474) Slack 频道 `users` 名单在交互（如 shortcut）中也被强制执行（安全相关）
- **平台/安装体验**：
  - [PR #215151](https://github.com/openclaw/openclaw/pull/215151) Windows 卸载失败时保留 Startup 条目（同类 #215535 已关闭）
  - [PR #215475](https://github.com/openclaw/openclaw/pull/215475) macOS 升级时跳过无关 Gateway 服务，避免误重启失败
- **功能性进展**：
  - [PR #214877](https://github.com/openclaw/openclaw/pull/214877)（XL）Knowledge 插件支持从 Notion 页面学习
  - [PR #215232](https://github.com/openclaw/openclaw/pull/215232)（L）Knowledge 支持从用户要求记住的聊天中回溯细节
  - [PR #215210](https://github.com/openclaw/openclaw/pull/215210)（L）修复首轮对话即生效的 thinking level
- **安全审查中**：[PR #215464](https://github.com/openclaw/openclaw/pull/215464)（message-loss，security-review-required）修复 Claude CLI agent 等待期间用户消息无法送达

**整体评估**：单日 258 个 PR 收口，覆盖渠道、安装器、Knowledge、运行时多个子系统，节奏快速且与版本发布主线（重启连续性）高度一致，推进力度可观。

## 4. 社区热点（按评论数排序）

1. **[#192547](https://github.com/openclaw/openclaw/issues/192547)（32 评论）** P2：ARM64 低内存（1 GiB）主机上 Gateway 启动后、首次模型响应前即 OOM。诉求：在资源受限设备（树莓派/小 VPS）上稳定运行。
2. **[#207162](https://github.com/openclaw/openclaw/issues/207162)（25 评论）** P0：Linux ext4 上 `openclaw.sqlite-wal` 的 inode 被运行中 Gateway 替换 → B-tree 损坏 + SIGKILL，属数据丢失级事故，今日仍在活跃讨论，**尚无 fix PR**。
3. **[#200224](https://github.com/openclaw/openclaw/issues/200224)（20 评论）** P0：beta 拒绝已废弃的 heartbeat 配置，但删掉后 stable 又重新启用 heartbeats——升级路径进退两难。
4. **[#181432](https://github.com/openclaw/openclaw/issues/181432)（18 评论）** P1：2026.10.5 基线 RSS 从 ~300 MB 飙升至 1.89 GB，伴随 SQLite 事务超时与崩溃循环。
5. **[#155119](https://github.com/openclaw/openclaw/issues/155119)（17 评论）** P2：子代理最终结果丢失（truncated-by-retention）、settle 事件重复、deliveryStatus 卡在 pending——与本次 beta.2 的"保持子代理结果"主题直接相关。

**诉求画像**：用户集中抱怨的是**长时间运行、多渠道部署下的状态一致性与内存开销**，尤其是自托管低配设备的用户群。

## 5. Bug 与稳定性（按严重程度）

| 优先级 | 问题 | 状态 / Fix PR |
|---|---|---|
| **P0** | [#207162](https://github.com/openclaw/openclaw/issues/207162) SQLite WAL inode 替换导致数据损坏 | ⚠️ 无 fix PR，needs-maintainer-review |
| **P0** | [#200224](https://github.com/openclaw/openclaw/issues/200224) heartbeat 配置迁移陷阱 | ⚠️ 无 fix PR |
| **P0** | [#178441](https://github.com/openclaw/openclaw/issues/178441) Owner Telegram 会话被 providerReview 卡死无恢复 | ⚠️ 无 fix PR |
| **P0** | [#214279](https://github.com/openclaw/openclaw/issues/214279) macOS App 启动无窗口/菜单栏，每次启动重新触发失败的更新试验 | ⚠️ needs-live-repro，无 fix PR |
| **P1** | [#196820](https://github.com/openclaw/openclaw/issues/196820) Control UI 在 `getAnimations()` 死循环中 100% CPU（2026.11.2 回归） | ⚠️ 无 fix PR |
| **P1** | [#196512](https://github.com/openclaw/openclaw/issues/196512) Matrix E2EE crypto store 进入"不安全最终状态" | ⚠️ 无 fix PR |
| **P1** | [#212774](https://github.com/openclaw/openclaw/issues/212774) 超过 64 MiB/10k 事件的会话压缩前 memory flush 永久失败 | 已标记 queueable-fix |
| **P2** | [#210999](https://github.com/openclaw/openclaw/issues/210999) Telegram 进度草稿删除失败一次即永久残留 | ✅ 有 linked open PR |

另有多例 message-loss 类 P1/P2（#206032、#101793、#203979）持续待维护者处理。

## 6. 功能请求与路线图信号

- **Knowledge 持续加码**：#214877（Notion 集成，XL PR 已开）、#215232（聊天记忆回溯）表明 Knowledge 是当前明确的投入方向，很可能进入下一版本。
- **[#214065](https://github.com/openclaw/openclaw/issues/214065)（P0, release-blocker）**：Control UI 连接模型/服务时匹配已保存 Secrets——已被标为 ux-release-blocker，纳入下版本概率高。
- **[#138990](https://github.com/openclaw/openclaw/issues/138990)**：前台 WebChat 长任务的强制 checkpoint 与让步策略，16 条讨论、needs-product-decision，反映长时任务可观测性诉求强烈。
- **[#187264](https://github.com/openclaw/openclaw/issues/187264)**：非 owner 的 Slack 用户可在同会话中持久化后续 CI/review 任务（含安全审查标记）——多租户协作场景信号。
- **[#141295](https://github.com/openclaw/openclaw/issues/141295)**：被中断的 pending inputs 需要 TTL 或手动清除，避免污染模型上下文。

## 7. 用户反馈摘要

**痛点**：
- **低资源自托管不可用**：ARM64/1 GiB 用户反复遭遇 OOM（#192547、#181432），反映对轻量部署形态的真实需求。
- **"失败看起来像成功"**：多个 issue（#164972、#138528）提到错误被通用文案掩盖（"Check automation history"），排障成本高，用户希望错误消息携带真实根因。
- **升级路径脆弱**：#200224、#211931、#212026 显示跨版本配置迁移与更新通道（npm/macOS app/CLI 行为不一致）是高频挫败点。
- **长会话退化**：超大历史会话导致 19–25 秒的上下文读取（#185111）和 flush 永久失败（#212774），重度用户受影响最重。

**满意点**：
- 用户普遍提供高质量、可复现的报告（含精确版本、日志、A/B 证据），社区工程素养高。
- 重启连续性修复（beta.2）正面回应了长期抱怨的重启丢消息问题（#155119、#215480 的跟进修复）。

## 8. 待处理积压（维护者提醒）

- **[#207162](https://github.com/openclaw/openclaw/issues/207162)**（P0，数据丢失，生产事故，无 fix PR）——建议最高优先级。
- **[#200224](https://github.com/openclaw/openclaw/issues/200224) / [#178441](https://github.com/openclaw/openclaw/issues/178441) / [#214279](https://github.com/openclaw/openclaw/issues/214279)**：三个 P0 均为 needs-maintainer-review，无进展。
- **长期积压**（均标 stale 或长期 no-new-fix-pr）：#141295、#187264、#91676（安全相关，2026-06 提出）、#158144（claude-cli profile 钉死）、#157182（Control UI 全员落入 /chat/main）。
- **PR 积压**：#198674（stale，11 月中至今 waiting on maintainer）；多个 "ready for maintainer look" 的 PR（#215524、#215532、#215480、#215474 等）等待评审，合并吞吐是保持当前节奏的关键。

---
*数据来源：GitHub API，统计窗口 2026-12-07 ~ 2026-12-08。本日报基于展示的 Top 50 Issues / Top 30 PRs 样本，全量数据约 1000 条更新。*

---

## 横向生态对比

# 个人 AI 助手开源生态横向对比日报 · 2026-12-08

*样本项目：OpenClaw、Hermes Agent（NousResearch）。数据窗口 2026-12-07 ~ 2026-12-08。*

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正处于**高速扩张与架构收敛并行的阶段**：两个头部项目均保持单日 500+ Issue 更新、500+ PR 更新的极高水平，社区工程素养普遍较高（可复现报告、精确版本日志成为常态）。同时，双方都刚经历或正在经历**“统一网关/集中式运行时”架构迁移**，由此产生的长尾回归（消息丢失、会话状态、更新器可靠性）成为生态共性痛点。另一个显著信号是**插件/目录生态的自动化贡献流程**（Hermes plugin-catalog 单日数十条目录提交）正在成为项目护城河。整体判断：生态重心正从“功能可用”转向“长时运行稳定性 + 多渠道一致性 + 可观测性”。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开/活跃 298，关闭 202） | 500（新开/活跃 383，关闭 117） |
| PR 更新（24h） | 500（待合并 242，合并/关闭 258） | 500（待合并 350，合并/关闭 150） |
| 新版本 | ✅ v2026.12.6-beta.2（重启聊天连续性） | ❌ 无（canary CI 红色，10 job 失败阻塞发版） |
| P0 级未修问题 | 4 个（含数据丢失级 #207162） | 0 明确 P0（P2 为主，网关回归帖 #143547 为最大痛点） |
| 社区情绪核心 | 低资源自托管不可用、升级路径脆弱 | 统一网关回归、成本可观测性失真 |
| **健康度评估** | **B+**：吞吐高、发版节奏健康，但 P0 积压是硬伤 | **B**：活跃度更高但 PR 积压（350 vs 242）+ CI 阻塞发版，修复吞吐偏慢 |

## 3. OpenClaw 在生态中的定位

- **优势**：发版节奏领先（今日有 beta.2，Hermes 被 CI 阻塞）；PR 收口效率更高（合并/关闭 258 vs 150，待合并积压少约 30%）；版本主线明确（重启连续性），修复与发版高度对齐。Issue 关闭率也更健康（40% vs 23%）。
- **劣势**：P0 级问题密度高于 Hermes——尤其 #207162（SQLite WAL inode 替换致数据损坏）属生产事故级且无 fix PR；低资源设备（ARM64/1 GiB）完全不可用的 #192547 暴露了部署形态覆盖不足。
- **技术路线差异**：OpenClaw 走“多渠道消息总线 + 自托管轻量部署”路线（Slack/WhatsApp/Telegram/Matrix 渠道修复占今日 PR 相当比重），目标场景偏个人/小团队的常驻助手；Hermes 走“统一网关集中架构 + 插件目录生态”路线（#106742 收拢本地会话、catalog 高速扩张），更偏平台化与开发者生态。
- **社区规模对比**：Issue 编号量级相近（OpenClaw ~21.5 万、Hermes ~16.6 万），均为成熟大社区；OpenClaw 用户画像更偏自托管运维型，Hermes 更偏插件开发者与重度桌面用户。

## 4. 共同关注的技术方向

| 方向 | 具体诉求 | 涉及项目 |
|---|---|---|
| **消息/结果投递可靠性** | 重启后不丢消息与子代理结果（OpenClaw beta.2、#155119、#215480）；网关宕机后 worker 状态恢复（Hermes #166036、#145022） | 两者，均为最高优先级主线 |
| **升级路径可靠性** | OpenClaw #200224 配置迁移陷阱、跨渠道更新行为不一致；Hermes “更新器声称已重启，实际网关挂了”（#132645、#147873） | 两者 |
| **状态存储膨胀与损坏** | OpenClaw SQLite WAL 损坏（#207162）、内存飙升至 1.89 GB（#181432）；Hermes state.db 无界增长至 ~1 GB（#158976） | 两者 |
| **长会话/长任务的退化与可观测性** | OpenClaw #212774（>64 MiB flush 永久失败）、#185111（19-25s 上下文读取）、#138990（强制 checkpoint）；Hermes cost_status 覆盖（#67764）、用量显示 ×100（#58226） | 两者 |
| **Knowledge/记忆能力** | OpenClaw Notion 集成（#214877）、聊天记忆回溯（#215232）；Hermes MEMORY.md 生命周期管理（#78307） | 两者 |
| **本地/多 provider 开箱即用** | OpenClaw 多渠道 provider 接入；Hermes Ollama 上下文截断（#43900）、本地模型 effort 白名单 | 两者 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多渠道消息集成（Slack/WhatsApp/Telegram/Matrix）、Knowledge 插件、自托管 Gateway | 统一网关架构、Kanban 任务系统、插件目录生态、主动化（cron + 审批卡片） |
| 目标用户 | 自托管个人/小团队用户（含树莓派/小 VPS 群体）、多渠道重度用户 | 桌面端（Windows/macOS）重度用户、插件开发者、本地模型用户 |
| 技术架构 | Gateway + SQLite 本地状态 + 渠道适配层 | 单一网关进程收拢所有会话（CLI/TUI/Desktop/API/cron），插件加载运行时 |
| 生态策略 | 核心仓库内贡献为主 | 目录化插件贡献（owner 提交 + SHA re-pin + `ci-reviewed` 自动化），生态外扩速度极快 |
| 质量重心 | 低内存稳定性、消息连续性 | 网关迁移回归收敛、CI 流水线恢复 |

## 6. 社区热度与成熟度

- **快速迭代阶段**：**Hermes Agent**——Issue 新开/活跃 383（两者中最高）、待合并 PR 350、插件目录日增数十条，扩张特征明显；但关闭率偏低（23%）+ canary 红色，处于“跑得快但欠质量债”的典型扩张期。
- **质量巩固阶段**：**OpenClaw**——有节奏的 beta 发版 + 258 PR 收口 + 40% issue 关闭率，进入巩固期；但 4 个 P0 无 fix 的积压（尤其数据丢失级 #207162）是巩固路上的最大风险。
- **分层结论**：热度两者同级；成熟度信号上 OpenClaw 的“发版-修复闭环”更完整，Hermes 的“生态贡献闭环”更完整。

## 7. 值得关注的趋势信号

1. **可靠性成为第一卖点**：两个项目最高热度问题都不是功能，而是“消息不丢、状态不坏、升级不翻车”。对智能体开发者的启示：**投递语义（deliveryStatus、settle、重试窗口、幂等恢复）值得作为一等公民设计**，而非事后补丁。
2. **“失败看起来像成功”是普遍信任危机**：OpenClaw 用户要求错误消息携带真实根因，Hermes 的更新器假成功与用量假数据同理。**可观测性与真实错误传播**是下一个竞争维度。
3. **集中式网关是行业收敛方向，但代价明确**：Hermes #106742 和 OpenClaw Gateway 都在向单进程收拢，回归均来自状态所有权迁移。设计集中架构时需预留**降级路径与分片恢复**能力。
4. **插件目录自动化是生态护城河**：Hermes 的单 YAML + owner 提交 + 自动 CI 审查流程值得借鉴——把贡献成本压到最低，生态扩张速度可提升一个量级。
5. **低资源与本地模型是未满足的存量需求**：OpenClaw 的 1 GiB ARM64 用户与 Hermes 的 Ollama 用户都在抱怨“静默降级”。**显式降级 + 资源自适应**将决定下一个用户增量的归属。
6. **主动化 + 审批卡片是产品方向级信号**：Hermes teknium1 的 #158538（自动创建 cron 任务带审批）获得持续讨论，预示“助手从被动应答走向带人审核的自主行动”是下一阶段共识路线。

---
*结论速记：OpenClaw = 巩固期的自托管多渠道助手，短期风险在 P0 积压；Hermes = 扩张期的平台化智能体，短期风险在 CI 阻塞与网关回归。两者的共同下一战场是可靠性工程与可观测性。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 · 2026-12-08

## 1. 今日速览

Hermes Agent 今日维持极高活跃度：过去 24 小时内 Issue 更新 500 条（新开/活跃 383，关闭 117），PR 更新 500 条（待合并 350，已合并/关闭 150），无新版本发布。项目当前的主线工作是修复统一网关（#106742）合并后的回归问题，同时大量社区插件目录（plugin-catalog）提交持续涌入，生态扩张势头明显。质量侧压力仍集中在 canary 发布流水线（今日 10 个红色任务）和 Desktop 端的会话/更新稳定性上。整体健康度：活跃度高、修复吞吐良好，但核心网关架构迁移带来的长尾回归仍是主要风险源。

## 2. 版本发布

无新版本发布。注意：canary `canary.20261208T031250Z-v0.23.6` 今日构建失败（10 个 job 红色），说明下一次稳定版本发布可能被 CI 阻塞。

## 3. 项目进展

今日 PR 流以插件目录（plugin-catalog）提交为绝对主力，核心修复类 PR 数量少但方向明确：

- **Kanban 稳定性修复**：[#166036](https://github.com/NousResearch/hermes-agent/pull/166036) — fix(gateway): 在 Kanban 恢复轮次前调用 worker session store 的 `retry_pending()`，修复网关宕机超过重发窗口后 worker 卡在 `owner_unavailable` 的问题。直接关联已关闭的 #145022（Kanban worker 崩溃），是网关可靠性方向的关键补丁。
- **macOS 浏览器优雅退出**：[#157173](https://github.com/NousResearch/hermes-agent/pull/157173) — 通过 CDP 先请求浏览器自行退出再发信号，解决 Chrome code_sign_clone 临时副本残留问题。
- **CI/工程化**：[#166033](https://github.com/NousResearch/hermes-agent/pull/166033) — 带 `preview-image` 标签的 PR 将自动发布测试版 Docker 镜像（NOUS-1239），改善 PR 代码的可验证性。
- **插件生态**（均为 owner 提交或 SHA bump，代表性条目）：
  - [#166038](https://github.com/NousResearch/hermes-agent/pull/166038) proxy → 1.1.0（新增深度视频广告分析）
  - [#165928](https://github.com/NousResearch/hermes-agent/pull/165928) kiro-provider → 1.2.2
  - [#165847](https://github.com/NousResearch/hermes-agent/pull/165847) shipframe → 1.6.1
  - 新目录条目：[#165755](https://github.com/NousResearch/hermes-agent/pull/165755) Notifdex（macOS/iOS 通知归档，只读）、[#165703](https://github.com/NousResearch/hermes-agent/pull/165703) Sitepeel（OAuth 2.1 MCP）、[#165680](https://github.com/NousResearch/hermes-agent/pull/165680) tally-workout、[#165798](https://github.com/NousResearch/hermes-agent/pull/165798) gfm-tables（Telegram 表格渲染）、[#165642](https://github.com/NousResearch/hermes-agent/pull/165642) Butter（社交媒体 MCP）等。

**评估**：核心推进集中在网关/Kanban 可靠性修复（小步快跑），生态层面目录扩充速度极快（今日超过半数热点 PR 是 catalog 条目），显示插件贡献流程已高度自动化（`ci-reviewed` 标签普遍出现）。

## 4. 社区热点

1. **[#143547](https://github.com/NousResearch/hermes-agent/issues/143547)（91 评论，OPEN）** — 统一网关合并后主分支回归问题汇总帖（延续 #134889）。10 月 #106742 将所有本地会话收归单一网关进程，引发 CLI/TUI/Desktop/API/cron 等多组件的连锁回归。这是当前社区最大痛点聚合点，持续 45+ 天仍在活跃更新。
2. **[#163973](https://github.com/NousResearch/hermes-agent/issues/163973)（46 评论，OPEN）** — canary `canary.20261208T031250Z-v0.23.6` 构建失败，10 个红色 job。由 workflow 自动重写维护，反映发版流水线不稳定直接阻塞迭代。
3. **[#18715](https://github.com/NousResearch/hermes-agent/issues/18715)（34 评论，55 👍，已关闭）** — “远程 Hermes Agent + 本地工具执行”需求。高赞长青 issue 今日关闭，暗示相关能力可能已实现或已有替代方案落地，值得关注。
4. **[#155595](https://github.com/NousResearch/hermes-agent/issues/155595)（23 评论）** — profile 创建/生命周期战役的交接追踪帖，涵盖网关所有权恢复、共享凭据、克隆安全、Honcho 清理，是多团队协作的主轴文档。
5. **[#58226](https://github.com/NousResearch/hermes-agent/issues/58226)（22 评论，11 👍）** — Anthropic OAuth 用量显示 100%（≤1% 利用率被错误 ×100 缩放），账单展示类 bug，影响付费用户感知。

## 5. Bug 与稳定性

| 严重度 | 问题 | 状态 / Fix |
|---|---|---|
| P1 | [#158976](https://github.com/NousResearch/hermes-agent/issues/158976) state.db 无限膨胀（settled admission 结果含完整 turn 数据永不删除，~1 GB 增长） | 已关闭，状态不明 |
| P2 | [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) canary 发布 CI 红色（10 job） | OPEN，自动追踪 |
| P2 | [#143547](https://github.com/NousResearch/hermes-agent/issues/143547) 统一网关合并后主分支连锁回归 | OPEN，91 评论 |
| P2 | [#147873](https://github.com/NousResearch/hermes-agent/issues/147873) macOS 上欠账的 gateway 重启义务无法清除，CLI 每次启动都打警告 | OPEN，未见 fix PR |
| P2 | [#123926](https://github.com/NousResearch/hermes-agent/issues/123926) 启动时插件随机静默加载失败（`_evict_modules` 迭代 sys.modules 时字典变更） | OPEN |
| P2 | [#151351](https://github.com/NousResearch/hermes-agent/issues/151351) Windows Desktop TicketBridge 定时器杀死 python helper，慢票据触发完整重启 | OPEN |
| P2 | [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) Ollama 本地模型被静默限 4096 token 上下文，导致截断和乱码重试 | OPEN，上游归因 |
| P2 | [#134415](https://github.com/NousResearch/hermes-agent/issues/134415) Desktop 助手消息重复渲染两次 | OPEN |
| P2 | [#146383](https://github.com/NousResearch/hermes-agent/issues/146383) Windows Desktop 切换 tab/会话卡 4-8 秒（reduced-motion CSS 规则贡献约 1 秒） | OPEN |
| P2 | [#67764](https://github.com/NousResearch/hermes-agent/issues/67764) cost_status 每次调用被覆盖，SQL/内存/insights 聚合全部“最后调用者赢" | OPEN |
| P2 | [#79728](https://github.com/NousResearch/hermesResearch/hermes-agent/issues/79728) Kanban block-loop 恢复 triage 被错误分解为重复工作 | OPEN |

**修复正面信号**：今日关闭的 #145022（Kanban worker 崩溃）、#138915（Dashboard 409）、#149979（远程网关媒体下载）、#132645（Windows 更新后网关宕机）配合新 PR #166036，表明网关状态管理相关的修复正在批量落地。

## 6. 功能请求与路线图信号

- **主动化（Proactivity）[#158538](https://github.com/NousResearch/hermes-agent/issues/158538)**（21 评论，OPEN）— teknium1 提出：当用户提及航班/日程/截止时间时，Hermes 自动创建带审批卡片的 cron 任务。这是产品方向级的 roadmap 信号，已持续获得大量讨论。
- **远程 Agent + 本地工具执行 [#18715](https://github.com/NousResearch/hermes-agent/issues/18715)**（55 👍）今日关闭，结合统一网关架构的落地，可能已具备实现基础。
- **记忆生命周期管理 [#78307](https://github.com/NousResearch/hermes-agent/issues/78307)**（8 评论）— MEMORY.md/USER.md 的检查、去重、合并、可恢复清理 UX，需求明确但尚未见对应 PR。
- **llm_execution 中间件可阻断执行 [#64662](https://github.com/NousResearch/hermes-agent/issues/64662)**（7 评论）— 插件开发者提出的架构级请求，今日再次活跃。
- **本地模型体验**：#164122（llama.cpp reasoning_effort 默认值被拒）+ #121796（grok-4.7 未入 effort 白名单）显示“本地/自定义 provider 开箱即用”是下一版本的明确改进方向。

## 7. 用户反馈摘要

- **最集中的痛点**：统一网关迁移的回归（#143547 的 91 条评论）——用户报告会话、profile、cron、桌面端多条链路受影响；核心诉求是“集中式架构可以，但不能牺牲稳定性”。
- **升级体验差**：Windows/macOS 用户反复反馈 `hermes update` 后网关状态混乱（#132645、#147873），最典型的用户话术是“更新器声称已重启，实际网关是挂的”。
- **资源与账单信任**：state.db 无界增长（#158976）和用量显示错误（#58226）让重度用户对成本可观测性失去信心。
- **生态满意度高**：插件目录 owner 提交踊跃、描述规范、多为单一 YAML 变更，说明 catalog 提交流程（rule 5 owner submission、SHA re-pin 规则）已被社区良好接受——这是项目生态最健康的部分。
- **本地模型用户**对 Ollama 上下文静默截断（#43900）不满，认为“静默降级比报错更糟”。

## 8. 待处理积压

- **[#143547](https://github.com/NousResearch/hermes-agent/issues/143547)** — 网关回归主帖，10 月 23 日开、91 条评论、至今 OPEN，是维护者优先级最高、用户盯得最紧的 issue。
- **[#43900](https://github.com/NousResearch/hermes-agent/issues/43900)** — 6 月 11 日报告的 Ollama 上下文 bug，6 个月未修复，上游归因但 Hermes 侧可兜底。
- **[#58226](https://github.com/NousResearch/hermes-agent/issues/58226)** — 7 月报告的用量显示 bug，11 👍，账单感知错误持续近半年。
- **[#67764](https://github.com/NousResearch/hermes-agent/issues/67764)** — 7 月报告的 cost_status 覆盖问题，SQL/内存/insights 三处聚合均受影响，SHOULD-FIX 级别但长期未动。
- **[#79728](https://github.com/NousResearch/hermes-agent/issues/79728)** — Kanban 重复分解问题，8 月开、被标记 duplicate 但根因未消，Kanban 重度用户持续受影响。
- **[#121796](https://github.com/NousResearch/hermes-agent/issues/121796)** — grok-4.7 reasoning effort 白名单，简单修复（加一行前缀）但近 3 个月未动。

**维护者建议**：优先恢复 canary 流水线绿色（#163973），它是所有后续修复触达用户的前提；同时 #121796、#58226 这类低成本的信任型 bug 值得快速清理。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*