# OpenClaw 生态日报 2026-12-27

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-26 23:38 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报（2026-12-27）

## 1. 今日速览

过去 24 小时 OpenClaw 保持高度活跃：Issues 更新 500 条（新开/活跃 381，关闭 119），PR 更新 500 条（待合并 318，合并/关闭 182）。今日无新版本发布，主仓库仍处于高频 bug fix 与安全修复节奏。值得注意的是，社区贡献者 @eleqtrizit 一天内提交了 4 个 Codex 沙箱安全边界修复 PR（P1 级），安全议题成为今日焦点。整体看项目处于“修复密集期”，待合并 PR 积压量较大（318 个），维护者评审吞吐能力是当前主要瓶颈。

## 2. 版本发布

今日无新 Release。

## 3. 项目进展

今日无大型合并 PR 的集中落地（数据中 CLOSED PR 多为小修或机器人提交），但多个高价值 PR 处于“ready for maintainer look”状态，即将推进：

- **#228999**（已关闭）：修复 Web UI 手机端 worktree 删除确认无法区分同名分支的问题 — https://github.com/openclaw/openclaw/pull/228999
- **#233668**（已关闭）：修复 Web Chat 回调 `/help` 时丢失粘贴草稿 — https://github.com/openclaw/openclaw/pull/233668
- **#233135**：修复长聊天会话中辅助结果保存阻塞同 agent 其他聊天（对应 #233391 大会话写入放大 bug）— https://github.com/openclaw/openclaw/pull/233135
- **#233583**：修复 Codex 聊天中 helper 返回结果时丢失 prompt cache（继承自 #231215 的社区贡献）— https://github.com/openclaw/openclaw/pull/233583
- **#233578**：新增运维功能——强制杀死卡死会话，减少重启整个 Gateway 的需要 — https://github.com/openclaw/openclaw/pull/233578

总体判断：项目在会话状态稳定性（写入事务、会话生命周期）方向稳步推进，多个 P1 会话状态修复接近合并。

## 4. 社区热点

**最活跃讨论（按评论数）：**

- **#185111（46 评论）**：大会话读取在应用 context 限制前全量扫描 transcript，23 万事件的 Telegram 会话每次快照读取耗时 19-25 秒 — P1 性能问题，与多个长会话性能投诉形成呼应。https://github.com/openclaw/openclaw/issues/185111
- **#150238（23 评论，已关闭）**：Skill Workshop Experience Review 复用前台会话 context，超大会话无预算/跳过策略 — 关闭但 linked PR 仍开放，说明以 PR 形式继续。https://github.com/openclaw/openclaw/issues/150238
- **#183048（23 评论）**：Slack 出站投递 `unknown_after_send` 状态无 CLI 可查/结算，3 次重试后静默停止 — 运维可观测性诉求强烈。https://github.com/openclaw/openclaw/issues/183048
- **#143387（21 评论）**：Android 通知 QoL（会话感知、来源标签、跨设备抑制）— 作者已声明放弃实现，纯社区提议等待产品决策。https://github.com/openclaw/openclaw/issues/143387
- **#182369（20 评论）**：Gateway 堆外内存以 ~0.1 GiB/h 泄漏，内部 rss_threshold 监控未触发 — 长稳运行的核心痛点。https://github.com/openclaw/openclaw/issues/182369

**热点背后的共性诉求**：大会话/长运行场景下的性能与内存稳定性，以及运维侧可观测工具（CLI 查询、诊断）缺失。

## 5. Bug 与稳定性（按严重度排列）

**P0：**
- **#167078**：同 session key 并发 turn 导致 "timed out draining work before reply session rollover"，会话被标记 failed — release blocker，无 fix PR。https://github.com/openclaw/openclaw/issues/167078
- **#193979**：官方 MCP Relay 无法验证 ChatGPT 客户端元数据，ChatGPT 用户无法连接 — release blocker，待 maintainer 响应。https://github.com/openclaw/openclaw/issues/193979

**P1：**
- **#162211**：启动时 Gateway 事件循环阻塞 40–200 秒，健康监控误判为断连并触发重启循环。https://github.com/openclaw/openclaw/issues/162211
- **#182369**：Gateway 堆外内存泄漏（见上）。https://github.com/openclaw/openclaw/issues/182369
- **#194114**：Gateway 控制的 GPT-Live 语音通话在首次委派完成后几秒即结束（客户端持有则正常）— 已标记 queueable-fix。https://github.com/openclaw/openclaw/issues/194114
- **#233391**（今日新报）：长聊天中保存一条短消息会在写事务内重读整个聊天窗口，阻塞同 agent 全部聊天 — **已有修复 PR #233135**。https://github.com/openclaw/openclaw/issues/233391

**安全相关（今日集中爆发，均由 @eleqtrizit 提交修复）：**
- **#233652**：Codex 沙箱 `fs/readDirectory` 未对未规范化路径执行读策略，symlink 可泄露受限目录条目 — **P1 security，有 fix PR**。https://github.com/openclaw/openclaw/pull/233652
- **#233655**：`fs/copy` 可通过 symlink 绕过读拒绝策略复制受限内容 — **有 fix PR**。https://github.com/openclaw/openclaw/pull/233655
- **#233682**：glob 字符类未排除 `/`，可跨目录边界授权 — **有 fix PR**。https://github.com/openclaw/openclaw/pull/233682
- **#233642**：OpenShell 文件桥绕过 `.git`/hooks 镜像排除，可能将凭据带入沙箱 — **P1 security，有 fix PR**。https://github.com/openclaw/openclaw/pull/233642

**新近稳定性问题：**
- **#225697**：容器 seccomp/Landlock 沙箱下 FTS5 shadow 表 CANTOPEN 导致 schema ensure 失败。https://github.com/openclaw/openclaw/issues/225697
- **#215528**：transcript worker 90 秒闲置回收后，下个 turn 模型调用前多出 ~3.6 秒（2026.11.8 回归）。https://github.com/openclaw/openclaw/issues/215528

## 6. 功能请求与路线图信号

以下功能请求已有关联 PR 开放，**最可能进入下一版本**：

- **反应触发 agent turn**（#17840，👍 3）→ PR #233726 已实现 Nextcloud Talk 中的 reaction 触发。https://github.com/openclaw/openclaw/issues/17840
- **强制杀死卡死会话**（对应 #230496 等多个会话卡死投诉）→ PR #233578 已提交。https://github.com/openclaw/openclaw/pull/233578
- **MCP 请求级 tracing**（#231507 后续）→ PR #233588，XL 规模，可观测性方向。https://github.com/openclaw/openclaw/pull/233588
- **message hooks 改写卡片/按钮**（#166158 后续）→ PR #228186。https://github.com/openclaw/openclaw/pull/228186

**待产品决策、暂无实现**的需求信号：
- 启动/重载预算配置化（#225107，与 #162211 重启循环问题直接相关，建议优先）— https://github.com/openclaw/openclaw/issues/225107
- 跨 provider cron fallback 账号显式授权（#192009）— https://github.com/openclaw/openclaw/issues/192009
- 语音通话多语言支持（#164965）— https://github.com/openclaw/openclaw/issues/164965
- Cron 终止条件 `--until/--max-runs`（#130247）— https://github.com/openclaw/openclaw/issues/130247

## 7. 用户反馈摘要

从高评论 Issue 中提炼的真实用户痛点：

- **长会话用户是重灾区**：23 万事件 Telegram 会话读取 19-25 秒、transcript 无限增长且 `/new` 不轮换 session id（#216716）、memory recall 被硬编码 1 秒预算饿死——重度长期用户的核心不满。
- **多平台一致性**：WebUI 与 Telegram 同一账号的消息在会话中显示为两个人（#197730），影响日常使用体验。
- **运维者困境**：出站队列无法排查（#183048）、内存泄漏只能靠定时重启（#182369）、不确定写入后需重启整个 Gateway 才能恢复会话（#230496）——自托管单用户部署普遍反映“出问题只能重启”。
- **正面信号**：社区贡献质量高——@eleqtrizit 的安全审计系列、#233583 接力他人贡献、roboclaw-bot 自动修复 PR 均“proof sufficient, ready for maintainer look”，说明贡献流程（ClawSweeper 分级标签）运转有效。
- **不满点**：ClawSweeper 审核流程本身成为抱怨对象（#219073）——外部 PR 卡在“needs proof”但所需操作只有维护者能做。

## 8. 待处理积压（提醒维护者关注）

- **#167078（P0）**：并发 turn 会话失败，10 月报告至今无 fix PR，是数据中最长的 P0 悬案。https://github.com/openclaw/openclaw/issues/167078
- **#193979（P0）**：MCP Relay/ChatGPT 连接失败，11 月报告，needs-info 状态。https://github.com/openclaw/openclaw/issues/193979
- **#112638（7 月报告）**：session.maintenance enforce 模式下 thread/channel 条目豁免回收，磁盘/条目上限静默失效——5 个月未修。https://github.com/openclaw/openclaw/issues/112638
- **#119222（8 月，maintainer 标签）**：中止的 agent run 中 in-flight 工具继续执行，产生重复副作用。https://github.com/openclaw/openclaw/issues/119222
- **#182369 / #162211（P1）**：内存泄漏与启动重启循环两个 Gateway 长稳问题均标记 no-new-fix-pr。
- **PR 积压提醒**：318 个待合并 PR 中，#228999、#229089、#233609、#233668 等多个标为 "ready for maintainer look" 的小型修复等待评审，建议优先清理。

---

**健康度小结**：issue 关闭率（119/500）与合并节奏尚可，社区贡献生态活跃且自带分级标签，但 P0 悬案、长会话性能债务、以及 PR 评审积压是当前三大风险点。

---

## 横向生态对比

# 个人 AI 助手/智能体开源生态横向对比分析报告（2026-12-27）

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入“规模化运营期”——项目竞争焦点从功能新增转向长会话稳定性、网关/网关侧运维可观测性和升级路径可靠性。头部项目日均 Issue/PR 活动均达数百条量级，社区贡献生态成熟（自带分级标签、自动化审查机器人），但维护者评审吞吐能力普遍成为瓶颈。大会话/长运行场景下的性能与内存债务、沙箱与压缩安全边界成为共性技术命题，移动端语音（GPT-Live）集成质量是新的竞争高地。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 381，关闭 119） | 471（新开/活跃 416，关闭 55） |
| Issue 关闭率 | 23.8% | 11.7% |
| PR 更新（24h） | 500（待合并 318，合并/关闭 182） | 500（待合并 355，合并/关闭 145） |
| 待合并 PR 积压 | 318 | 355 |
| Release | 无（稳定修复期） | 2 个 v1.1.1 canary（同日双发） |
| P0 问题 | 2 个（含 5 个月悬案 #167078） | 0（P1 2 个，均有响应） |
| 健康度评估 | ⚠️ 中高：社区贡献活跃但 P0 悬案 + 评审积压 | ✅ 良好：修复响应快，但升级回归频发 |

**核心观察**：两项目 PR 积压量（318 vs 355）几乎相当，共同面临维护者评审吞吐瓶颈；Hermes 发布节奏更快（canary 快速验证），OpenClaw 侧重集中修复（安全审计系列一日 4 个 P1 PR）。

## 3. OpenClaw 在生态中的定位

**优势**：
- **安全治理领先**：@eleqtrizit 的 Codex 沙箱安全审计系列（#233652/#233655/#233682/#233642，symlink 绕过、glob 边界、凭据泄露）单日 4 个 P1 修复 PR，沙箱边界治理深度在生态中突出，Hermes 当日无同级安全投入。
- **社区贡献流程制度化**：ClawSweeper 分级标签、roboclaw-bot 自动修复、"ready for maintainer look" 标准化流转，虽被抱怨（#219073）但运转有效。
- **多平台广度**：Telegram/Slack/Nextcloud Talk/Android/Web/ChatGPT MCP Relay 全线覆盖，跨平台诉求（#17840 reaction 触发）有 PR 落地。

**短板**：2 个 release blocker P0 悬案（并发 turn 失败 5 个月未修、MCP Relay/ChatGPT 断连待响应），以及 Gateway 内存泄漏/重启循环两个长稳问题标记 no-new-fix-pr，底层稳定性债务重于 Hermes。

**技术路线差异**：OpenClaw 走“多消息平台网关 + Codex 沙箱执行”路线，重心在会话状态事务与运维（强制杀死卡死会话、MCP tracing）；Hermes 走“Desktop 优先 + 多模型 provider + 本地部署”路线，重心在渲染性能、上下文压缩正确性与 Bot Mode 协作。

**社区规模**：Issue/PR 活动量同量级（均近 500/24h），OpenClaw Issue 关闭率（23.8%）约为 Hermes（11.7%）两倍，但 Hermes 有 teknium1 等核心维护者亲自维护回归追踪器（#163051），官方响应更集中。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **大会话/长会话性能** | #185111（23 万事件读取 19-25s）、#233391（写入放大） | #173440（压缩剪枝正确性）、#175771（compression lock 回归） | transcript 增长治理、上下文压缩安全性、写入事务粒度 |
| **网关/网关运维可观测性** | #183048（出站队列不可查）、PR #233588（MCP 请求级 tracing） | #176984（网关空闲 CPU 减半）、#176982（网关启动提速） | 长稳运行的诊断、排障、资源占用 |
| **移动端/语音闭环** | #194114（GPT-Live 通话过早结束）、#164965（多语言） | #171167（iOS GPT-Live 无 agent 交接，27 评论最高热）、#171603（语音无转录） | 语音→任务委派链路完整性是两项目共同的 P1 |
| **升级/会话生命周期可靠性** | #233578（强制杀卡死会话）、#167078（并发 turn） | #176640（升级卡 25 分钟）、#175915（黑面板） | "出问题只能重启"是共同的用户痛点 |
| **低资源/本地部署门槛** | —（间接：#162211 启动预算） | #53347（64K 上下文硬下限，18 评论）、#133261（16GB OOM） | 本地模型用户断层，needs-decision 悬置 |
| **多平台消息一致性** | #197730（WebUI/Telegram 身份分裂） | #118349（Slack 线程重放）、#170717（跨设备标签页） | 会话在多渠道/多设备间的一致状态 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 产品形态 | 消息平台网关型 agent（Telegram/Slack 等 + Web UI） | Desktop 桌面应用 + 移动 App + 网关 |
| 目标用户 | 自托管单用户运维者、多渠道重度用户 | 桌面端个人用户、本地模型/多 provider 用户 |
| 架构重心 | Codex 沙箱安全边界、会话状态事务、Gateway 长稳 | 渲染管线性能、上下文压缩、插件生态、Bot 协作 |
| 发布策略 | 稳定修复密集期，无版本发布 | canary 快速迭代（同日双发） |
| 安全投入 | 高（沙箱审计系列） | 中（当日无安全专项） |
| 平台痛点 | Linux/容器（seccomp FTS5） | Windows（升级卡顿、write_file、冷启动、旧 CPU SIGILL）集中 |

## 6. 社区热度与成熟度分层

- **OpenClaw — 质量巩固期**：高活跃 + 高关闭率，但“修复密集期”特征明显——安全修复、P1 会话状态修复集中，PR 以小型修复为主，处于从功能扩张向稳定性收敛的过渡。风险：评审积压（318）+ P0 悬案侵蚀信任。
- **Hermes Agent — 快速迭代期**：canary 同日双发、Desktop 性能 PR 密集合并，节奏激进；代价是升级路径回归频发（12 月连发 3 个升级相关回归）和 Desktop 重设计回归追踪器未清零。
- **成熟度信号对比**：Hermes 的官方维护者直接维护回归追踪、5 天关闭高频破坏性 issue（#174894）体现响应敏捷；OpenClaw 的社区自治贡献（分级标签、bot 审查）体现生态规模化，但 5 个月 P0 悬案反映维护资源分配问题。

## 7. 值得关注的趋势信号

1. **“运维化”成为智能体项目的新护城河**：两个项目的高热 issue 都不是能力问题而是运营问题（可观测、内存泄漏、卡死会话、升级可靠性）。对开发者的启示：agent 产品的核心竞争力正从“能做事”转向“长期可靠地做事”，诊断/tracing/生命周期管理（如 OpenClaw PR #233578 杀会话、#233588 tracing）值得优先投入。

2. **沙箱与上下文安全边界进入社区审计时代**：OpenClaw 一日 4 个安全 PR、Hermes 的压缩剪枝保留 denied writes 修复（#173440），表明外部贡献者正系统性审计 agent 执行边界——symlink/glob/凭据泄露这类传统容器逃逸模式正在 agent 沙箱中重演。

3. **语音→任务闭环是下一个集成战场**：GPT-Live 在两个项目都是最高热度 P1（#171167 27 评论、#194114），“听得到但做不了”的 delegate/session 链路断点是移动 agent 的普遍缺口。

4. **大会话性能债务是重度用户的分水岭**：23 万事件会话 19-25 秒读取、无限 transcript 增长、memory recall 被硬编码预算饿死——长期使用场景的性能设计（快照、预算化、会话轮换）应作为架构级前置决策而非后期优化。

5. **本地/低资源用户是被悬置的需求**：Hermes 的 64K 硬下限 6 个月 needs-decision，反映云侧优化优先挤压了本地用户；随着本地模型生态扩张，这可能是被低估的差异化机会。

6. **评审吞吐是共同的规模化天花板**：两项目 PR 积压（318/355）与维护者响应缺口（OpenClaw #219073 对 bot 审查流程的抱怨、P0 无人认领）提示：贡献生态繁荣后，维护者带宽将取代贡献量成为健康度首要指标。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目日报

**日期：** 2026-12-27
**数据来源：** github.com/NousResearch/hermes-agent（过去 24 小时）

---

## 1. 今日速览

- 项目处于**高活跃度**状态：24 小时内 Issues 更新 471 条（新开/活跃 416、关闭 55），PR 更新 500 条（待合并 355、已合并/关闭 145），Issue 关闭率约 11.7%，修复吞吐量可观但社区报障量持续高企。
- 昨日连续发布 **2 个 v1.1.1 canary 版本**（06:44 与 20:59 UTC 两个构建），发布节奏密集，Desktop 端 macOS Apple Silicon 已提供 DMG 下载。
- 今日主线工作集中在 **网关性能优化**（#176984、#176982）、**上下文压缩正确性**（#176979、#173440）与 **Windows 稳定性**（#176966）。
- 社区焦点在 **Desktop 重设计后的回归问题**（#163051 追踪器）与 **iOS GPT-Live 会话交接失败**（#171167，评论 27 条，P1）。
- 整体健康度良好：P1 问题数量少且均有响应，大量 P2/P3 由社区贡献者持续推动。

---

## 2. 版本发布

### canary.20261226T205946Z-v1.1.1（2026-12-26 20:59 UTC）
### canary.20261226T064437Z-v1.1.1（2026-12-26 06:44 UTC）

两个 v1.1.1 canary 构建均为同日迭代，提供：

- **Hermes Desktop** macOS Apple Silicon（M 系列）DMG 安装包
- 双 canary 间隔约 14 小时，表明团队在同一天内多轮修复后快速出包

**注意事项：**
- 标注为 canary 渠道，属不稳定预发布版本，生产环境建议留在 stable 渠道
- 结合 #174125 报告的 **旧 CPU（无 AVX）上 `hermes update` 桌面构建 SIGILL 崩溃**问题仍在 OPEN 状态，x86-64 旧硬件用户升级 canary 前需谨慎
- 无明确破坏性变更声明，但 Desktop 重设计（#152168 于 12-02 成为默认）后仍有回归追踪未清零（#163051）

---

## 3. 项目进展

今日 145 个 PR 合并/关闭，重点包括：

**性能优化（多轮关闭合并，Desktop 渲染管线明显提速）：**
- [#174017](https://github.com/NousResearch/hermes-agent/pull/174017) `perf(desktop): skip unnecessary Markdown passes while streaming replies` — 流式回复时跳过无必要的 math 归一化与 Markdown 修复，150 KiB 级回复渲染明显加快，直接缓解 #152114 的群聊输入卡顿
- [#99161](https://github.com/NousResearch/hermes-agent/pull/99161) / [#99164](https://github.com/NousResearch/hermes-agent/pull/99164) / [#99167](https://github.com/NousResearch/hermes-agent/pull/99167)（已关闭）— 流式 Markdown 增量预处理、转写图像延迟加载（近视口才解析）、Markdown 缓存按文本体量限制；三个 PR 均配有大量测试（32–39 项专项测试 + 全量 UI 套件）
- [#172753](https://github.com/NousResearch/hermes-agent/pull/172753)（已关闭）— MEDIA 标签/工件/reasoning 块的零分配 O(1) 快速路径守护

**功能修复：**
- [#173440](https://github.com/NousResearch/hermes-agent/pull/173440) `fix(compression): preserve denied writes and patches in pruned tool results` — 工具结果剪枝后保留被拒绝的写入/删除/移动的 `BLOCKED, not run` 摘要，修复 #173351，覆盖压缩安全性边界
- [#173439](https://github.com/NousResearch/hermes-agent/pull/173439) — Anthropic 模型冷却期时给出明确解释而非误报“凭证缺失”，修复 #173324

**开放中的重要 PR：**
- [#176984](https://github.com/NousResearch/hermes-agent/pull/176984) `perf(gateway)` — 多 Agent 网关空闲 CPU **减半以上**（40 Agent 场景验证），消除周期性数据库轮询
- [#176982](https://github.com/NousResearch/hermes-agent/pull/176982) — 消息平台网关启动提速约 0.7 秒
- [#175125](https://github.com/NousResearch/hermes-agent/pull/175125) — Bot 模式下普通桌面聊天可用 `message_agent` `@teammate`，扩展 Bot Mode 能力边界

**评估：** 本日在渲染性能与压缩正确性两条线上均有实质推进，合并的 Desktop 性能 PR 组合有望显著降低 #152114、#122413 类 CPU 占用投诉的量级。

---

## 4. 社区热点

| Issue | 评论/👍 | 核心诉求 |
|---|---|---|
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) iOS GPT-Live 无 agent 交接 | 27 / 14 | **最高热度**。iOS 官方 App 中 GPT-Live 能听到请求并声称开始工作，但 Hermes 会话收不到任务；会话交接（delegate/session）链路存在断点，用户强烈需要移动端语音→任务闭环 |
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) Desktop 重设计回归追踪器 | 27 / 4 | 维护者 teknium1 维护的总追踪表，自 12-02 重设计成为默认后系统性收集回归；是当前用户不满的集中出口 |
| [#77253](https://github.com/NousResearch/hermes-agent/issues/77253) 无语言标签/YAML 代码块不渲染 | 19 / 5 | `isLikelyProseFence` 误判 prose，Markdown 渲染核心缺陷，长期 OPEN（8 月至今） |
| [#53347](https://github.com/NousResearch/hermes-agent/issues/53347) 允许 <64K 上下文（Ollama 轻量部署） | 18 / 10 | 本地/低配硬件用户要求将硬性 64K 上下文下限改为警告；与 #133261（16GB 内存 OOM）共同反映**本地模型用户体验断层** |
| [#174894](https://github.com/NousResearch/hermes-agent/issues/174894)（已关闭）次级 profile 插件导入失败 502 | 18 / 1 | `hermes update` 后 `PluginHost._env()` 丢失 PM runtime site-packages 导致 `ModuleNotFoundError`；升级引发的高频破坏性案例，**已关闭**表明已修复 |
| [#161623](https://github.com/NousResearch/hermes-agent/issues/161623) 智能体“不听指令、提前停止” | 16 / 0 | 资深用户对记忆持久性与指令遵循的深度不满，愿意自己写 PR |

**分析：** 热点呈三大主题——**移动端 GPT-Live 集成质量**（#171167、#168875、#171603）、**Desktop 重设计回归**、**低资源本地部署门槛**。

---

## 5. Bug 与稳定性

**P1（严重）：**
- [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) iOS GPT-Live 音频正常但无 agent 交接，session id 无效 — **无明确 fix PR**，27 条评论显示影响面广
- [#148380](https://github.com/NousResearch/hermes-agent/issues/148380) Anthropic 上插件 `json_mode` 始终 400（output_config schema 缺 `additionalProperties`）— 尚未见针对性 PR

**P2（重要，按影响面）：**
- [#176640](https://github.com/NousResearch/hermes-agent/issues/176640)（**今日新增**）Windows 升级卡 25+ 分钟在 "Updating Hermes" — 与 [#176966](https://github.com/NousResearch/hermes-agent/pull/176966)（moveTree 重试 Windows 重命名锁）方向吻合，**fix PR 已开放**
- [#175915](https://github.com/NousResearch/hermes-agent/issues/175915)（12-24 新增）升级后 Dashboard 出现黑面板 — OPEN，标记 cause/upstream
- [#175771](https://github.com/NousResearch/hermes-agent/issues/175771)（12-24 新增）#175249 压缩延迟引入回归：长工具回合以 "compression lock held by another path" 软失败结束 — **新回归，值得关注**
- [#174125](https://github.com/NousResearch/hermes-agent/issues/174125) 旧无 AVX CPU 上更新后桌面构建 SIGILL — 上游 Electron extract-zip 依赖问题
- [#126622](https://github.com/NousResearch/hermes-agent/issues/126622) Windows `write_file` 永久拒绝（st_ctime_ns 不匹配）— 长期 OPEN，平台一致性核心问题
- [#168326](https://github.com/NousResearch/hermes-agent/issues/168326) 渲染完的回复在回合结束时从转写中消失（hydrate 竞态）
- [#161692](https://github.com/NousResearch/hermes-agent/issues/161692) Windows 冷启动 ~75s 超时（I/O-bound reconcile 被 CPU 启发式误判）
- [#148531](https://github.com/NousResearch/hermes-agent/issues/148531) 分离拓扑下 owner-backfill 409

**今日已修复：** #174894（次级 profile 插件 502）已关闭。

**趋势提示：** 12-23 更新（#175249）与升级路径（#176640）各引入一个新回归，canary 双发可能正是针对此类问题的快速验证。

---

## 6. 功能请求与路线图信号

- **低资源本地部署**：[#53347](https://github.com/NousResearch/hermesResearch/hermes-agent/issues/53347)（64K 上下文下限放宽，18 评论/10 👍）+ [#133261](https://github.com/NousResearch/hermes-agent/issues/133261)（llama.cpp 启动参数可编辑）— 两项均标记 `needs-decision`，社区呼声高，结合 [#176984](https://github.com/NouResearch/hermes-agent/pull/176984) 等网关减负方向，本地/轻量部署明显是下一版本候选主题
- **确定性工作流引擎**：[#5354](https://github.com/NousResearch/hermes-agent/issues/5354)（Lobster 风格，10 👍）— 针对 cron/定时任务重规划带来的 token 成本，长线特性需求
- **跨设备会话体验**：[#170717](https://github.com/NousResearch/hermes-agent/pull/170717)（打开其他机器聊天时保留标签页）已开放中，多设备同步是 Desktop 活跃方向
- **GPT-Live 移动端深化**：#171167 / #168875 / #171603 组合信号强烈，session append wire 协议与 STT fallback 是明显待补能力
- **UX 细节快速落地**：[#176976](https://github.com/NousResearch/hermes-agent/pull/176976)（附件对话框记住上次目录）显示社区小特性贡献管道畅通

---

## 7. 用户反馈摘要

- **满意的**：修复响应快（#174894 五天内关闭）；#174017 等渲染性能 PR 反复获得正面验证；插件生态目录化更新（#176895、#176972）顺畅
- **痛点集中**：
  - *移动端语音闭环断裂*：GPT-Live “听得到、做不了”，语音消息没有 ChatGPT 登录就**永不转录**（#171603）
  - *升级即破坏*：用户多次报告 update 后出现黑面板（#175915）、插件 502（#174894）、卡死（#176640）——升级路径可靠性是当前最大信任风险
  - *本地模型门槛*：16GB 机器 OOM、无法调小上下文，本地用户感到被 64K 硬性要求排除在外
  - *指令遵循与记忆*：#161623 反映“新 profile 快但无知、老 profile 有知但不听话”的两难，用户渴望两者兼得
- **Windows 用户** disproportionately 受影响（升级卡顿、冷启动失败、write_file、旧 CPU SIGILL），多个 P2 聚于 Windows 平台

---

## 8. 待处理积压

| 项目 | 开启时长 | 呼吁 |
|---|---|---|
| [#77253](https://github.com/NousResearch/hermes-agent/issues/77253) 代码块误判不渲染 | ~5 个月，19 评论 | Markdown 渲染基础正确性，用户日常可见 |
| [#53347](https://github.com/NousResearch/hermes-agent/issues/53347) 64K 上下文硬下限 | ~6 个月，needs-decision | 决策长期悬置，本地用户持续流失风险 |
| [#5354](https://github.com/NousResearch/hermes-agent/issues/5354) 确定性工作流引擎 | ~9 个月 | 10 👍，无维护者表态 |
| [#67764](https://github.com/NousResearch/hermes-agent/issues/67764) cost_status 每次调用被覆盖 | ~5 个月 | 计费数据静默失真（SQL/内存/insights 三处） |
| [#126622](https://github.com/NousResearch/hermes-agent/issues/126622) Windows write_file 拒绝 | ~3 个月 | Windows 文件工具基本功能受阻 |
| [#118349](https://github.com/NouResearch/hermes-agent/issues/118349) Slack 线程父消息重启后重放 | ~3 个月 | 网关重启后产生伪用户消息 |
| [#98488](https://github.com/NousResearch/hermes-agent/issues/98488) A2A 审批阻塞 300s | ~4 个月，needs-decision | 无终端环境下审批静默卡死 |
| [#161623](https://github.com/NousResearch/hermes-agent/issues/161623) 指令遵循/记忆持久化 | ~1 个月，用户主动请缨写 PR | 建议尽快回应其“是/否”请求，避免挫伤深度贡献者 |

---

**结语：** Hermes Agent 处于高强度迭代期，性能与压缩优化推进扎实，但升级路径可靠性与移动端 GPT-Live 集成是当前两大风险面；Windows 平台问题集中度高，建议在下一 stable 发布前重点收敛 #176640 / #175771 / #175915 三个新近回归。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*