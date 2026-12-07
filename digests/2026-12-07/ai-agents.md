# OpenClaw 生态日报 2026-12-07

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-07 01:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-07

---

## 1. 今日速览

OpenClaw 今日保持高活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 187，关闭 313），PR 更新 500 条（待合并 225，已合并/关闭 275），关闭量持续高于新增，问题消化速度健康。今日发布 **v2026.12.4**，重点修复了共享会话中的重启恢复权限安全问题和模型权限作用域扩展。社区贡献节奏极快，当日即有多个新 PR（#214370–#214408 区间密集提交），且大量 PR 已进入 "ready for maintainer look" 状态。整体看，项目处于快速迭代 + 高吞吐修复阶段，但 P0 级稳定性问题（SQLite 状态层）仍未出修复 PR，值得持续关注。

---

## 2. 版本发布

**v2026.12.4** — [openclaw 2026.12.4](https://github.com/openclaw/openclaw/releases)

### Highlights
- **共享会话重启恢复更安全**：若原始请求者未保存且已有其他人加入会话，中断的工作不再以会话所有者的权限恢复（#212137，感谢 @joshavant）。这是一个权限边界安全修复，涉及会话状态与访问控制的交互。
- **模型权限扩展到聊天之外**：模型权限（model permissions）不再仅作用于聊天场景，覆盖更广的运行面。

### 注意事项
- 该版本是对 2026.12.3 的补丁跟进（2026.12.3 的补丁说明见 PR #214209），节奏为近期高频小版本迭代，建议 npm 安装用户关注 [#211931](https://github.com/openclaw/openclaw/issues/211931)（Control UI 更新通道在 npm 安装上失败的问题，仍为 OPEN）。

---

## 3. 项目进展

今日合并/关闭的代表性 PR（从 275 条已合并/关闭中选取）：

| PR | 内容 | 意义 |
|---|---|---|
| [#214385](https://github.com/openclaw/openclaw/pull/214385) | **perf(workers): 为已准备的 turns 跳过 model-profile 启动** | 云端 worker 性能优化，避免在 turn admission 前初始化模型配置规划器，减少启动开销 |
| [#214382](https://github.com/openclaw/openclaw/pull/214382) | **fix(ui): 保留 New Session 首个云提示词** | 修复云会话首条消息卡在 "No messages yet"（实测空置 900 秒）的消息丢失问题 |
| [#214383](https://github.com/openclaw/openclaw/pull/214383) | **fix(workers): prepared claims 期间保持首条 turns 排队** | 修复新云会话首条消息报 "no matching live dispatch owner" |
| [#214395](https://github.com/openclaw/openclaw/pull/214395) | **fix(gateway): 角色的 agent 列表应用于 workspace/memory 解析器** | P1 安全修复，`gateway.roles` 的 agents 隔离此前在 workspace/memory 请求上不生效 |
| [#214281](https://github.com/openclaw/openclaw/pull/214281) | **fix: 在不可信 Crabbox 构建中拒绝带漏洞的 pnpm** | 修复 CVE-2026-145650 供应链风险 |
| [#208209](https://github.com/openclaw/openclaw/pull/208209) | **fix(knowledge): 在新私聊中使用已保存的事实修正** | Knowledge 插件行为改进：聊天中修正的事实可被新会话引用 |

**进展评估**：今日多笔 P1 修复（安全 + 消息丢失 + 云 worker 启动）落地，配合 v2026.12.4 发布，核心运行时（Gateway 权限模型、云 worker 调度）的可靠性与安全边界有明显推进。@steipete 集中提交的云会话首条消息三连修复（#214382/#214383/#214385）显示云 worker 上线路径正在被系统性打磨。

---

## 4. 社区热点

评论最多的活跃 Issue：

1. **#207162 [P0]** — [SQLite WAL sidecar inode 被替换导致 B-tree 损坏与 SIGKILL](https://github.com/openclaw/openclaw/issues/207162)（24 评论）
   生产环境数据丢失 + crash-loop 级故障，2026.11.10 在 Linux ext4 上复现。诉求：状态层的存储生命周期管理需要根本性修复，目前仍无 fix PR。

2. **#150238 [P2]** — [Skill Workshop 体验评审的超大 session 上下文预算/跳过策略](https://github.com/openclaw/openclaw/issues/150238)（19 评论）
   体验评审复用前台 session 的上下文与 prompt cache，前台 session 过大时无保护。诉求：成本与上下文上限的配置化护栏。

3. **#40001 [P2]** — [write 工具缺少 append 模式，隔离 cron session 覆盖共享文件](https://github.com/openclaw/openclaw/issues/40001)（19 评论）
   长期数据丢失痛点，多个 session 写 `memory/YYYY-MM-DD.md` 时静默覆盖。

4. **#41201 [P2]** — [Control UI Avatar 显示为破图](https://github.com/openclaw/openclaw/issues/41201)（16 评论，回归）
   `agents set-identity --avatar` 对外链与本地路径均失效。

5. **#6615 [P2, 👍 8]** — [exec-approvals 支持 denylist](https://github.com/openclaw/openclaw/issues/6615)（15 评论）
   "允许一切除了 X" 的策略诉求，长期高 👍，社区对命令审批粒度的核心期待。

6. **#7722 [P2, 👍 4]** — [文件系统沙箱配置 tools.fileAccess](https://github.com/openclaw/openclaw/issues/7722)（14 评论）
   allowedPaths/denyPaths 的配置化沙箱，长期未落地。

**分析**：社区热点集中在三大主题——**状态层可靠性（SQLite）**、**数据安全（append、沙箱、denylist）**、**多通道 UX 一致性**。P2 功能类诉求普遍带着多轮产品讨论标签（needs-product-decision），说明用户需求与维护者路线图之间尚有较大的待裁决空间。

---

## 5. Bug 与稳定性（按严重程度）

### P0（发布阻塞级，均无 fix PR）
- [#207162](https://github.com/openclaw/openclaw/issues/207162)：SQLite WAL inode 替换 → B-tree 损坏 + SIGKILL，生产数据丢失。❌ 无 fix PR
- [#194664](https://github.com/openclaw/openclaw/issues/194664)：Codex protected continuation 阻塞所有后续对话，而 Stop 报告无活跃 run。❌ 无 fix PR
- [#211931](https://github.com/openclaw/openclaw/issues/211931)：Control UI 发起的更新在 npm 安装上真实失败（no-target）。❌ 无 fix PR
- [#210913](https://github.com/openclaw/openclaw/issues/210913)：Google AI Ultra OAuth 登录被 Google 以 access_denied 拒绝（app 未验证/Testing 模式）。❌ 无 fix PR
- [#214065](https://github.com/openclaw/openclaw/issues/214065)：Control UI 连接模型/服务时应匹配已保存 secrets。❌ 无 fix PR（12-06 新开）

### P1（当日活跃）
- [#212972](https://github.com/openclaw/openclaw/issues/212972)：agent SQLite 写准入队列静默卡死（12-05 新报，`/readyz` 仍 200）。❌ 无 fix PR
- [#212926](https://github.com/openclaw/openclaw/issues/212926)（已关闭）：2026.12.1 watchdog 在大库完整性检查超 300s 时永久阻塞 cleanup_pending。✅ 已关闭（可能随 12.x 补丁解决）
- [#90840](https://github.com/openclaw/openclaw/issues/90840)：subagent 原始 worker 输出直接发给聊天用户。❌ 无 fix PR
- [#133296](https://github.com/openclaw/openclaw/issues/133296)：secrets apply 将共享 auth-profile 错误路由到 agent 存储（安全）。❌ 无 fix PR
- [#135628](https://github.com/openclaw/openclaw/issues/135628)：context-engine turn outbox 被孤儿 'admitted' 行永久饿死。❌ 无 fix PR

### 当日新 PR 修复中的 Bug（fix 已在路上）
- Slack 富文本 DM 批量丢失消息 → [#214408](https://github.com/openclaw/openclaw/pull/214408)（P1, message-loss）
- ACP 重连后 Claude 缩进回复截断 → [#214393](https://github.com/openclaw/openclaw/pull/214393)（P1）
- 流式重启时的请求者权限 → [#214370](https://github.com/openclaw/openclaw/pull/214370)（P1, 安全，与 v2026.12.4 主题呼应）

**稳定性小结**：SQLite 状态层（#207162、#212972、#181084、#188593、#179698）构成一个明显的系统性风险簇，多与大量会话/大库场景相关，是当前最值得维护者投入的方向。

---

## 6. 功能请求与路线图信号

| 需求 | 状态信号 |
|---|---|
| **上下文增长归因 UI**（哪个 tool call 吃掉了上下文）| PR [#214375](https://github.com/openclaw/openclaw/pull/214375) 已提交，配套 issue #214378，落地概率高 |
| **Settings 中并排展示本地运行时与云供应商**（Ollama/LM Studio 等） | PR [#210387](https://github.com/openclaw/openclaw/pull/210387) 活跃，多轮评审中，接近合并 |
| **生成中渲染内联 widget 预览** | PR [#183395](https://github.com/openclaw/openclaw/pull/183395) 长期推进，涉及面广（UI+gateway+agents） |
| **Usage 大会话历史刷新** | PR [#214288](https://github.com/openclaw/openclaw/pull/214288) ready for review，修 SQLite 堆耗尽 |
| **exec-approvals denylist**（#6615）| 长期 needs-product-decision，无 PR，短期内可能不会纳入 |
| **文件系统沙箱**（#7722）| 长期 pending；但相关 PR [#214282](https://github.com/openclaw/openclaw/pull/214282)（CLI 后端 workspaceOnly 下读外部 skills）表明沙箱边界正在被逐点放宽/收紧，方向上有进展 |
| **语音通话语言设置**（#164965）| fix-shape-clear + needs-maintainer-review，处于可实现待排期状态 |
| **cron 结束条件**（--until/--max-runs，#130247）| 纯待产品决策，无 PR |

**判断**：下一版本（12.x 系列）大概率继续聚焦：上下文可视化、Usage 稳定性、通道消息完整性（Slack/Mattermost）、模型权限扩展（12.4 已开头的方向）。长期大议题（denylist、fileAccess 沙箱、cron 生命周期）仍未有决策迹象。

---

## 7. 用户反馈摘要

**痛点（按出现频率/强度）**
- **大 session 是普遍现实**：35k 事件 / 228 MB 的主会话（#181084）、7 GiB agent SQLite（#212926）——重度用户长期运行后遭遇性能塌陷与维护失败。
- **数据静默丢失最伤信任**：write 无 append 模式（#40001）、subagent 结果丢失（#123548、#173650）、Slack 消息批次丢失（#214408）——用户强调“没有任何错误提示”是比失败本身更大的问题。
- **升级路径不稳**：npm 更新期间 Gateway 停机 ~19 分钟且每次发布递增（#181662）、Control UI 更新在 npm 上直接失败（#211931）、Windows 计划任务拒绝访问（#207674）——部署形态越多，升级回归面越大。
- **隔离/权限语义不透明**：cron 隔离运行覆盖共享文件、共享 auth-profile 路由到 agent 存储（#133296）——用户期待“隔离”意味着真正的边界。
- **运维可观测性缺口**：cron 无结束条件（#130247）、队列卡死但 `/readyz` 仍绿（#212972）、abort 后不报告原因（#138528）。

**满意点**
- issue 模板与分类体系（clawsweeper 标签、影响面、issue-rating）被用户熟练使用，报告质量高；部分 issue 由 OpenClaw agent 代用户提交（#181084），体现 dogfooding 文化。
- 发布节奏快（12.2 → 12.4 数日三连发），P1 消息丢失类问题通常数日内有 fix PR 响应。

---

## 8. 待处理积压（维护者提醒）

**长期 OPEN 且无 fix PR 的高影响 Issue**：
- [#40001](https://github.com/openclaw/openclaw/issues/40001)（3 月开）— write append 模式，19 评论，数据丢失
- [#6615](https://github.com/openclaw/openclaw/issues/6615)（2 月开）— exec denylist，👍 8，安全刚需
- [#7722](https://github.com/openclaw/openclaw/issues/7722)（2 月开）— 文件沙箱配置
- [#41201](https://github.com/openclaw/openclaw/issues/41201)（3 月开）— Avatar 回归，16 评论
- [#90840](https://github.com/openclaw/openclaw/issues/90840)（6 月开，P1）— subagent 输出泄露到聊天
- [#158144](https://github.com/openclaw/openclaw/issues/158144) — claude-cli 会话被周限 profile 钉死，每 turn 触发 fallback
- [#138528](https://github.com/openclaw/openclaw/issues/138528)、[#135628](https://github.com/openclaw/openclaw/issues/135628)、[#123548](https://github.com/openclaw/openclaw/issues/123548) — subagent/orchestration 完成语义系列 bug 簇
- [#207162](https://github.com/openclaw/openclaw/issues/207162)、[#194664](https://github.com/openclaw/openclaw/issues/194664) — **两个 P0 无 fix PR，且近两日仍在被活跃评论**

**长期 OPEN 的 PR**：
- [#183395](https://github.com/openclaw/openclaw/pull/183395)（10 月开）— 内联 widget 渲染，XL 体量，需推进或拆分
- [#196404](https://github.com/openclaw/openclaw/pull/196404)（11 月开，stale）— continuation-skip 工作区指令误报
- [#210387](https://github.com/openclaw/openclaw/pull/210387) — 本地运行时 Settings 集成，已到 needs proof 阶段，建议完成验收

**建议优先级**：① SQLite/状态层 P0 簇（#207162/#212972）需要根因分析与架构级方案；② orchestration 完成语义簇（#135628/#138528/#123548）影响所有多 agent 用户；③ 三个 2 月开的安全类需求（denylist/fileAccess/credential firewall）已有充分社区共识，建议做出明确产品决策。

---

## 横向生态对比

# 个人 AI 助手开源生态横向对比分析报告

**报告日期：2026-12-07 | 数据来源：OpenClaw、Hermes Agent 当日社区动态**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正处于**基础设施深化期**：头部项目（OpenClaw、Hermes Agent）均已越过“功能可用”阶段，重心转向状态层可靠性、权限边界、长期记忆治理等架构级议题。两个项目均采用高频小步迭代模式（OpenClaw 数日三连发补丁、Hermes 的 ci-reviewed 小 PR 密集合并），同时社区呈现高报障质量、agent 自我 dogfooding（代用户提交 issue）的成熟协作文化。共同的技术天花板清晰可见：**SQLite 状态层在大规模长会话场景下的可靠性**和**数据静默丢失问题**是全生态最集中的痛点。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 187，关闭 313） | 500（新开/活跃 441，关闭 59） |
| Issue 消化比（关闭/新增） | **1.67 : 1（健康）** | 0.13 : 1（积压上升） |
| PR 更新（24h） | 500（待合并 225，已合并/关闭 275） | 500（待合并 334，已合并/关闭 166） |
| PR 合并率 | 55% | 33% |
| 新版本发布 | **v2026.12.4**（权限安全修复） | 无（canary 流水线红色，8 jobs 失败） |
| P0 问题数 | 6（均无 fix PR） | 0（P2 为主） |
| 发布通道 | 稳定（12.2→12.4 三连发） | canary 不稳定（#163973） |
| 健康度评估 | **快速迭代 + 问题快速消化**，但 P0 积压是隐患 | **高活跃但入不敷出**，需专项清理周期 |

**关键判断**：OpenClaw 处于“高吞吐修复阶段”——关闭量持续高于新增，问题消化速度快；Hermes 社区讨论热度更高（441 条活跃 issue、141 条评论的 RFC），但工程消化能力明显滞后，属于“讨论活跃、消化吃紧”型。

---

## 3. OpenClaw 在生态中的定位

**社区规模与工程吞吐**：OpenClaw 的 issue 编号已超 21 万（#214408），PR 合并绝对量（275/日）与发布节奏（数日三连发）显示其维护团队带宽显著优于 Hermes。核心维护者（如 @steipete）的系统性修复模式（云会话首条消息三连修复 #214382/#214383/#214385）体现成熟的工程方法论。

**技术路线差异**：
- OpenClaw 主打**多通道统一运行时**（Slack/Mattermost/ACP/Control UI）+ 云端 worker 调度 + Gateway 权限模型，是“平台型”架构；
- Hermes 主打**记忆/压缩治理（Doc-Chain RFC）+ Desktop Portal 重设计 + 本地模型支持（Ollama/AMD）**，是“个人伴侣 + 本地优先”型路线。

**优势**：发布纪律、权限安全边界推进（模型权限扩展、供应链 CVE 修复）、dogfooding 文化（agent 代用户提交 issue）。**短板**：P0 级 SQLite 数据丢失问题（#207162）无 fix PR 达数周，生产级可靠性存在未兑现的缺口。

---

## 4. 共同关注的技术方向

| 技术方向 | OpenClaw 证据 | Hermes 证据 | 具体诉求 |
|---|---|---|---|
| **长期状态层可靠性** | #207162（SQLite B-tree 损坏）、#212972（写队列卡死但 /readyz 仍 200）、#181084（35k 事件/228MB 会话） | #150838（state.db 膨胀）、#149057/#150614（session_reset 续链搁浅） | 大规模长会话下 SQLite 的存储生命周期与可观测性 |
| **数据静默丢失（无错误提示）** | #40001（write 无 append）、#214408（Slack 批量丢消息）、subagent 结果丢失（#123548/#173650） | #150614/#152603（消息“消失”但数据未丢） | “静默”比失败更伤信任——失败必须有显式告警 |
| **权限与隔离边界** | v2026.12.4 权限修复、#214395（角色 agent 隔离）、#214281（供应链 CVE）、#133296（secrets 错误路由） | #165250（共享机器上 gateway 凭据暴露） | 隔离意味着真正的边界，而非语义模糊 |
| **升级/部署路径稳定** | #211931（npm 更新失败）、#181662（更新停机 19 分钟且递增） | #161191（脏目录更新永不完成）、#163973（canary 红灯） | 部署形态多样化后升级回归面扩大 |
| **长期记忆/上下文治理** | #150238（上下文预算护栏）、PR #214375（上下文增长归因 UI） | #143379（Doc-Chain 压缩后 provenance 保留 RFC，141 评论）、#106919 | 重压缩后 agent 重读记忆而非让用户重复陈述 |

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多通道消息完整性、云 worker 调度、Gateway 权限、cron 自动化 | 记忆治理架构、Desktop UI 打磨、多语言输入（IME 修复）、消息桥接 |
| 目标用户 | 重度生产用户、多通道部署、自托管运维者 | 个人桌面用户、本地模型用户、多平台（WhatsApp/Matrix/Feishu）桥接用户 |
| 技术架构 | 平台型：Gateway + workers + Control UI + 云端会话 | 端侧型：Desktop Portal + 本地 gateway + 无状态 API 扩展 |
| 方向性新特性 | 上下文可视化、本地运行时 Settings 并排展示 | Proactive 主动调度（航班/日程识别）、EverOS 记忆插件生态 |
| 产品决策欠账 | exec denylist（👍8）、文件沙箱（#7722）、cron 生命周期——均 needs-product-decision | Windows 独立前端（6 个月 40👍 无响应）、Ollama 上下文截断（6 个月） |

---

## 6. 社区热度与成熟度

**快速迭代层（两个项目均在，但形态不同）**：
- **OpenClaw — 质量巩固 + 快速修复并行的成熟期**：1.67:1 的消化比、P1 数日内 fix PR 响应、高频小版本发布。但 P0 簇（尤其 SQLite）暴露“修复带宽优先 P1、架构级问题被延后”的资源配置倾向。
- **Hermes — 重设计驱动的转型期**：Desktop Portal 的 HADESK 系列小 PR 被快速消化说明 UI 重构顺畅；但 P2 稳定性 bug 积累（0.13:1 消化比）+ canary 发布红灯，显示工程带宽被重设计占满。

**分层结论**：
- 迭代最活跃：OpenClaw 的云 worker 路径、Hermes 的 Desktop Portal 精修
- 质量巩固：OpenClaw 的消息完整性链路（Slack/ACP）
- 架构滞后期：两家的 SQLite/会话状态层——**这是生态共同的成熟度短板**

---

## 7. 值得关注的趋势信号

1. **“静默失败”成为信任头号杀手**：两项目用户反馈中，“无任何错误提示”被反复强调为比失败本身更大的问题。对开发者的启示：**可观测性（/readyz 不该在队列卡死时报 200、abort 必须报告原因）是智能体产品的第一性需求**。

2. **状态层是下一代竞争壁垒**：SQLite 在 7 GiB 库、35k 事件会话下的崩溃模式（WAL inode 替换→B-tree 损坏）说明“聊天应用级存储”已不满足 agent 工作负载。**存储生命周期架构（如 Hermes Doc-Chain RFC 方向）将成为项目分化点**。

3. **权限模型从“聊天场景”走向“全运行面”**：OpenClaw v2026.12.4 将模型权限扩展到聊天之外、Hermes 修复 gateway 凭据私有化——权限粒度（denylist、workspaceOnly、沙箱）是社区长期高 👍 但产品决策滞后的需求，**先做出明确决策的项目将赢得安全敏感用户**。

4. **长会话重度用户是核心画像**：228 MB 会话、6 周不间断 RFC 讨论表明，agent 用户的使用强度远超传统应用，**大上下文治理（预算护栏、归因 UI、压缩 provenance）是确定性需求方向**。

5. **dogfooding 自我提交 issue 的文化扩散**：两项目均有 agent 代用户提交报障的案例（#181084、#125702），预示**“agent 报障 agent 的 bug”将成为开源项目新的协作范式与质量信号**。

6. **部署形态多样化放大升级回归面**：npm/自编译/Windows 计划任务/canary 多通道下，升级路径 bug 在两项目均高频出现。对开发者的启示：**升级路径需要与核心功能同等级的测试覆盖**。

---

**一句话总结**：OpenClaw 以平台型吞吐和发布纪律领先，Hermes 以记忆治理愿景和本地优先路线差异化；两者共同指向同一个行业拐点——**智能体的可靠性竞赛已从模型能力转移到状态层、权限边界与失败可观测性**。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-07

## 1. 今日速览

Hermes Agent 今日继续保持高强度活跃：过去 24 小时 Issues 更新 500 条（新开/活跃 441，关闭 59），PR 更新 500 条（待合并 334，已合并/关闭 166），无新版本发布。社区讨论焦点集中在内存/压缩链路治理的架构级 RFC（#143379，141 条评论）、多个 P2 级 gateway/session 稳定性 bug，以及一批围绕 Desktop Portal 重设计的 PR 收尾工作。整体健康度良好——待合并 PR 体量大但多为 ci-reviewed 小步快跑改动，Issue 关闭量偏低于活跃量，积压有上升趋势。

## 2. 版本发布

今日无新 Release。注意：canary `canary.20261206T064525Z-v0.23.6` 发布流水线为红色（8 个 job 失败），见 [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)，短期内 canary 通道不稳定。

## 3. 项目进展

今日合并/关闭的代表性 PR：

- **#165156** [fix(desktop): Portal composer 占位文案不再遮挡 IME preedit 输入（HADESK-431）](https://github.com/NousResearch/hermes-agent/pull/165156) — 修复中日韩输入法组合期间标题覆盖文字的问题。
- **#165157** [fix(desktop): 主 tab 已有会话时 New chat 打开新 tab（HADESK-437）](https://github.com/NousResearch/hermes-agent/pull/165157) — 对齐 classic 行为。
- **#165118** [feat(tests): vitest worker 全局共享槽位池](https://github.com/NousResearch/hermes-agent/pull/165118) — 解决工作站上多会话并发跑测试导致内存耗尽的问题。
- **#164700** [fix(hooks): pre-push 在所有 JS 变更均为 lint-ignored 文件时通过](https://github.com/NousResearch/hermes-agent/pull/164700) — 开发体验修复。
- **#165173 / #165174** [Desktop Overview Screen 标题（HADESK-276）/ 六档文字大小预设（HADESK-306）](https://github.com/NousResearch/hermes-agent/pull/165173) — Portal 重设计的 UI 打磨持续落地。

在途重要 PR（今日新开）：

- **#165250** [fix(webapp): 共享 Cloud 机器上的个人 gateway 连接私有化](https://github.com/NousResearch/hermes-agent/pull/165250) — 安全修复，多人共用一台机器时他人可操作/删除你的 gateway 凭据。
- **#165256** [feat(api): 客户端自执行 Responses function tools（无状态模式）](https://github.com/NousResearch/hermes-agent/pull/165256) — API 层能力扩展。
- **#165249 / #165248 / #165259** [pre-commit lint 误拦修复 / 后台程序半行输入后正确 EOF / 更新等待提示栏](https://github.com/NousResearch/hermes-agent/pull/165249)。

整体节奏：Desktop Portal 重设计进入精修阶段（HADESK 系列小 PR 密集合并），安全与终端工具的 P2 修复在途。

## 4. 社区热点

1. **[#143379](https://github.com/NousResearch/hermes-agent/issues/143379)**（141 评论，持续 6 周的讨论）— “Doc-Chain Substrate” RFC：讨论持久化记录如何在压缩后保留 provenance，使 agent 重读而非让用户重复陈述。这是关于**记忆/压缩架构的核心治理设计**，参与度极高，说明社区对长期记忆可靠性有强烈诉求。
2. **[#158538](https://github.com/NousResearch/hermes-agent/issues/158538)**（15 评论）— 由 teknium1 提出的 **Proactive 调度**：从用户对话中识别航班/日程/截止时间并主动建卡（需用户审批）。方向性功能，预计进入路线图。
3. **[#38519](https://github.com/NousResearch/hermes-agent/issues/38519)**（27 评论，👍40，开放近半年）— Windows 仅安装 Desktop 前端、连接远程 agent 的需求，呼声持续但未有落地 PR。
4. **[#106919](https://github.com/NousResearch/hermes-agent/issues/106919)**（10 评论，👍3）— 无人值守记忆整合的显式 opt-in 讨论，与 #143379 同属记忆治理主题。

## 5. Bug 与稳定性（按严重度）

| 问题 | 级别 | 状态 |
|---|---|---|
| [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) canary v0.23.6 发布流水线红（8 jobs） | P2 阻塞发布 | 无 fix PR |
| [#161191](https://github.com/NousResearch/hermes-agent/issues/161191) `hermes update` 在脏源码目录永不完成，反复 SIGTERM gateway | P2 | 无 fix PR |
| [#158941](https://github.com/NousResearch/hermes-agent/issues/158941) AMD APU 显存预算按全部系统 RAM 计算（1.87x 高估 → ErrorDeviceLost） | P2 本地模型 | 无 fix PR |
| [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) Ollama 上下文被静默限至 4096（finish_reason=length） | P2 | 相关：#165253 针对端点上下文回退加告警 |
| [#144495](https://github.com/NousResearch/hermes-agent/issues/144495) agent worker 绕过 systemd scope，MemoryHigh 节流冻结 gateway 事件循环 | P2 | 无 fix PR |
| [#149057](https://github.com/NousResearch/hermes-agent/issues/149057) / [#150614](https://github.com/NousResearch/hermes-agent/issues/150614) session_reset 续链：长期会话被搁浅 / 延续会话被父会话覆盖 | P2 会话链 | 无 fix PR |
| [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) WhatsApp 桥接配对 HTTP 405（上游 Baileys 版本陈旧） | P2 上游依赖 | 无 fix PR |
| [#137365](https://github.com/NousResearch/hermes-agent/issues/137365) aux client 缓存跨事件循环强关，vision 调用报 Connection error | P2 | 无 fix PR |

今日已关闭的 bug：[#141208](https://github.com/NousResearch/hermes-agent/issues/141208)（Matrix E2EE 双客户端）、[#147720](https://github.com/NousResearch/hermes-agent/issues/147720)（profile 路由子代理继承父工具集，安全相关）、[#147196](https://github.com/NousResearch/hermes-agent/issues/147196)（Slack session key 解析）。

## 6. 功能请求与路线图信号

- **Proactive 主动调度**（#158538）：官方成员提出、讨论活跃，是下一版本最可能的方向性特性。
- **记忆治理**（#143379 + #106919）：RFC 已进入压缩/治理细节阶段，配套设计可能分批落地。
- **API 无状态 function tools**（[#165256](https://github.com/NousResearch/hermes-agent/pull/165256)）：在途 PR，倾向纳入。
- **Vault 多 origin 卡片填充**（[#165258](https://github.com/NousResearch/hermes-agent/pull/165258)）：浏览器工具的实用扩展。
- **EverOS 记忆插件入目录**（[#160625](https://github.com/NousResearch/hermes-agent/pull/160625)）：插件生态扩展信号。
- **Windows 前端独立安装**（#38519）：长期高 👍 但无实现，短期内可能性低。

## 7. 用户反馈摘要

- **本地模型用户痛点集中**：Ollama 上下文静默截断（#43900）、AMD APU 显存预算错误（#158941）反映“本地模型体验不如云端可靠”的普遍不满，且报障质量高（含根因分析）。
- **长期会话/桌面用户**：state.db 膨胀（#150838）、会话切换后消息“消失”（#150614、#152603）让重度用户最焦虑——数据未丢但显示错乱。
- **自托管多平台用户**：WhatsApp/Feishu/Matrix 桥接的配对与投递失败（#73700、#81169）是稳定的抱怨来源。
- **满意度信号**：报障 Issue 普遍包含详细复现与日志（部分由 Hermes Agent 自动提交，如 #125702），社区技术深度高；Desktop Portal 重设计的 HADESK 系列小问题被快速消化，说明重设计迭代顺畅。

## 8. 待处理积压

- **#143379**：141 条评论的架构 RFC 开放近 7 周，需维护者给出收敛性决策。
- **#38519**：开放 6 个月、40 👍，无官方回应。
- **#43900**：开放近 6 个月，Ollama 用户持续踩坑。
- **#73700**：开放 4 个月，上游依赖问题需要明确的 workaround 或 pin 策略。
- **#144495 / #139922**：gateway 稳定性 P2，开放 6 周以上，直接影响 cron/后台任务可用性。
- **#146298**：pkill 自杀式误杀的 PR（ci-reviewed）开放 5 周未合并，建议优先审查。

**结论**：项目工程节奏健康（小步 PR + 自动化 lint 机器人），但 Issue 关闭速度（59/441）明显跟不上新开速度，P2 稳定性 bug 积累值得维护者分配专项清理周期，尤其是会话链路（session_reset/compression）与本地模型两个主题群。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*