# OpenClaw 生态日报 2026-12-26

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-25 23:57 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目日报 · 2026-12-26

## 1. 今日速览

OpenClaw 昨日（12月25日）保持极高活跃度：24小时内共 500 条 Issue 更新（395 新开/活跃，105 关闭）和 500 条 PR 更新（337 待合并，163 已合并/关闭），并发布了 2 个新版本（2026.12.24-beta.1 和 2026.12.21 稳定版）。社区贡献呈“修复驱动”特征——节假日期间仍有大量志愿者提交小型 UX/稳定性修复 PR，其中不乏来自 @daniel-lxs、@roboclaw-bot 等高产贡献者的一天内提交、当天进入待审状态的高质量 PR。整体看，Issue 积压中的 P0/P1 稳定性问题（Gateway 阻塞、crash-loop）依然是最大技术债，但修复管道（clawsweeper 队列）运转顺畅。

## 2. 版本发布

**[v2026.12.21](https://github.com/openclaw/openclaw/releases)** — 稳定版，规模可观：**3,361 commits、1,894 PR、157 位贡献者**，详见官方 [Release notes](https://docs.openclaw.ai/releas)。

**[v2026.12.24-beta.1](https://github.com/openclaw/openclaw/releases)** — Beta 版，Highlights：
- **升级失败回滚现在保留聊天记录并恢复 `HEARTBEAT.md`**（#230670 / #214099 / 相关 #230341），感谢 @RomneyDa、@daniel-lxs、@BObereder、@obviyus。
- Chat 在 partial send 后能送达完整回答，并包含文件。

⚠️ 迁移注意：鉴于 #203897 等报告显示运行中 `npm i -g` 升级可能导致 Gateway 落在半写入的包树上，建议升级前先停止 Gateway，或依赖 beta.1 的新回滚机制。

## 3. 项目进展

今日 163 条 PR 被合并/关闭，重点方向：

- **Talk/语音体验三连修**（[@joelagnel](https://github.com/openclaw/openclaw/pull/232238)）：#231475（每条语音 caption 固定保存）、#232238（Chat 中实时显示口语内容）、#232239（工具调用/打断时消息不再跳动）形成完整系列，语音对话 UI 显著成熟。
- **备份与 CI 稳定性**：#233074、#233083 修复备份与清理并发导致的 `root dir not found`（曾打红 main CI）。
- **Postgres 运维修复**：[#233044](https://github.com/openclaw/openclaw/pull/233044) 修复读操作被误计为回滚（某部署 92k rollbacks / 254k commits）。
- **消息可靠性**：#232274 防止单个坏工具名永久阻塞长会话压缩（Anthropic HTTP 400 场景）；#233035 让自动压缩在限流时改用 fallback 模型。
- **正在推进的大件**：#214437（聊天中把运行中的 skill 移到后台）、#228393（向 opt-in MCP server 传递 session key，安全审查中）、#212399（Linux ARM64 CUDA 本地模型）。

## 4. 社区热点

- **[#160959](https://github.com/openclaw/openclaw/issues/160959)（96 评论，P0）**：外部大插件捕获导致 Gateway 阻塞数分钟（2026.9.6 回归）。与 #211588（插件重载在主线程重复复制依赖，2.5–11.7s 卡顿）同源，是讨论量最大的“插件加载架构”问题群，用户诉求是彻底异步化/缓存插件包。
- **[#185111](https://github.com/openclaw/openclaw/issues/185111)（42 评论，P1）**：23 万事件的 Telegram 会话每次快照读取 19–25 秒，先扫全量再裁剪上下文，长会话用户体验持续劣化。
- **[#181662](https://github.com/openclaw/openclaw/issues/181662)（30 评论）**：npm 更新期间 Gateway 停机约 19 分钟且逐版本恶化。
- **[#232621](https://github.com/openclaw/openclaw/issues/232621)（15 评论，12/25 新开）**：A2A 任务在 `sessions_yield` 等待后台命令时丢失最终回答——A2A 是活跃新方向，节前快速涌入多个相关 bug（另见 #232579：热重载后 A2A 仍用旧 bindings 路由）。

## 5. Bug 与稳定性（按严重度）

| 严重度 | 问题 | 状态/修复 |
|---|---|---|
| P0 | [#207162](https://github.com/openclaw/openclaw/issues/207162) SQLite WAL inode 被替换 → B-tree 损坏 + SIGKILL（**数据丢失**） | 已关闭，#207162 修复入版 |
| P0 | [#160959](https://github.com/openclaw/openclaw/issues/160959) Gateway 阻塞数分钟（插件捕获） | 仍开放，需维护者评审 |
| P0 | [#162211](https://github.com/openclaw/openclaw/issues/162211) 启动阻塞 40–200s → 健康监控误判 → 重启循环 | 仍开放 |
| P1 | [#182369](https://github.com/openclaw/openclaw/issues/182369) Gateway off-heap RSS 每小时 +0.1 GiB，内部 rss_threshold 监控不触发 | 仍开放 |
| P1 | [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载主线程重复复制依赖 | 仍开放 |
| P1 | [#232621](https://github.com/openclaw/openclaw/issues/232621) A2A 丢失最终回答 | 新开，已入 fix 队列 |
| P2 | [#203897](https://github.com/openclaw/openclaw/issues/203897) 运行中 npm 升级 → ERR_MODULE_NOT_FOUND ×5 | 无 fix PR |
| P2 | [#210733](https://github.com/openclaw/openclaw/issues/210733) 系统提示词非字节稳定，击穿本地前缀 KV cache（本地推理成本剧增） | 无 fix PR |
| P2 | [#232646](https://github.com/openclaw/openclaw/issues/232646) 旧 Linux systemd unit 缺 `MALLOC_ARENA_MAX=2` | ✅ [#232774](https://github.com/openclaw/openclaw/pull/232774) doctor 检测修复 |

## 6. 功能请求与路线图信号

- **后台运行工作流**（#214437 PR 已 ready for maintainer look，⭐ showcase 特性）：聊天内“Run in background”很可能进入下一版本。
- **记忆检索质量回退**：[#233070](https://github.com/openclaw/openclaw/pull/233070) 提供数据——固定评测集上 H@1 从 13/20 跌至 8/20（2026.9.9→2026.11.10），并提交 opt-in 词法优先排序 profile，是下一版本记忆方向的重要信号。
- **claude-cli 云化执行**（[#212070](https://github.com/openclaw/openclaw/issues/212070)）：让 claude-cli 回合像 OpenClaw/Codex runtime 一样跑到云端 worker，解决小主机（树莓派）负载，已有先例架构，采纳概率较高。
- **Telegram/WebUI 同一身份显示**（#197730）、**浏览器通知阅后消除**（#202178）等 UX 请求持续积累，多数处于 needs-product-decision。
- **doctor --lint 进度反馈**（#203471 + #213752）：双 issue 配套，诉求明确，低成本可落地。

## 7. 用户反馈摘要

- **痛点集中在“长会话/大状态”**：大插件树、长 transcript、大量 cron 任务的自托管重度用户持续受阻塞/内存问题困扰（#160959、#182369、#185111），反映核心架构对规模化负载的异步化不足。
- **升级路径脆弱是高频抱怨**：npm 升级停机 19 分钟（#181662）、半写入树重启（#203897）、Windows 卡在 validating（#200184）——beta.1 的回滚改进是对此的直接回应，用户反馈正面。
- **多渠道消息一致性**：Signal 丢工具调用前文本（#101793）、Telegram TTS 截断（#197531）、Telegram 文件警告乱入群聊（#230391 PR 修复中），即时通讯渠道用户对“消息完整性”极其敏感。
- **小主机（树莓派）用户群体活跃**：多个 issue（#203471、#200672、#212070）来自树莓派部署，希望低配硬件友好（CLI 进度提示、更长 onboarding 超时、云端执行）。
- **满意点**：社区修复响应速度快、PR 模板规范（问题/用户影响/证明结构）、clawsweeper 机器人分类体系获得信任。

## 8. 待处理积压（维护者关注）

- **P0 无 fix PR 且长期挂起**：#160959（96 评论）、#162211，均标 `clawsweeper:needs-maintainer-review` 超 2 个月。
- **高讨论 stale issue**：#143387（Android 通知 QoL，21 评论，提案方已放弃实现）、#197531（macOS TTS 截断）、#199713（移动端 Chrome 卡死）——stale 标签下可能流失报告者。
- **需产品决策的堆积**：#200471、#207443（memory dreaming 永不晋升：memoryFileMaxChars=10000 与 50000 字节预算矛盾，**无任何配置可解**，用户明确指出功能被永久阻塞）、#202146（默认 Proactive 每 30 分钟空跑一轮完整模型回合，隐性成本）。
- **PR 待审**：#228659、#233074 已标 `👀 ready for maintainer look`；#233035（P1、安全敏感）需尽快评审。

**健康度评估**：贡献流量与修复吞吐优秀（PR 合并率高、当日提交当日可审），但 P0 稳定性 Issue 的平均修复周期偏长，且大量 issues 处于 needs-product-decision 状态，产品决策带宽是当前最明显的瓶颈。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比报告
**数据日期：2026-12-26 | 分析对象：OpenClaw、Hermes Agent**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正处于**高活跃度、高速迭代但稳定性承压**的阶段。两大头部项目在节假日期间均保持约 500 条 Issue + 500 条 PR 的日更新量，显示社区贡献热度远超一般基础设施项目。核心矛盾高度一致：**功能扩张速度（语音、A2A、多渠道、主动式助理）与底层架构对规模化负载的承载能力不匹配**——长会话、多 profile、插件加载、升级链路成为共同的 bug 重灾区。同时，"升级即回归"正在侵蚀用户信任，回滚机制与渐进式发布（canary/beta 通道）成为双方的共同应对。

---

## 2. 各项目活跃度对比

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开/活跃 395，关闭 105） | 500（新开/活跃 471，关闭 29） |
| PR 更新（24h） | 500（待合并 337，合并/关闭 163） | 500（待合并 295，合并/关闭 205） |
| Issue 关闭率 | ~21% | ~5.8% |
| Release | 2 个（稳定版 2026.12.21 + beta.1，单版本 3,361 commits / 157 贡献者） | 1 个 canary（v1.1.1） |
| 热点方向 | 语音体验、备份/CI 稳定性、A2A 新方向 | 压缩架构重构（9/12 PR）、Awareness、/goal 韧性 |
| 最热 Issue | #160959 插件阻塞 Gateway（96 评论，P0） | #146538 Windows 元数据风暴（16 评论） |
| 关键瓶颈 | P0 修复周期长、产品决策带宽不足 | Issue 积压严重、Windows/多 profile 质量债 |
| 健康度 | 修复吞吐优秀，决策侧积压 | 开发节奏激进，回归管理偏弱 |

**结论**：OpenClaw 吞吐质量更优（关闭率、PR 合并质量、当日提交当日可审）；Hermes 开发线更集中（架构重构成体系推进），但质量收敛明显滞后。

---

## 3. OpenClaw 在生态中的定位

- **体量级差异**：OpenClaw 单一稳定版即 3,361 commits、1,894 PR、157 贡献者，社区规模显著大于 Hermes 的核心团队迭代模式（205 条/日的合并更像维护团队高强度内循环，外部贡献占比存疑）。
- **优势**：修复管道自动化程度高（clawsweeper 分类机器人、规范 PR 模板获社区信任）；发布纪律成熟（稳定 + beta 双通道）；对升级脆弱性有正面回应（beta.1 回滚保留聊天记录）。
- **技术路线差异**：OpenClaw 主打**自托管多渠道网关**（Telegram/Signal/WebUI/树莓派场景），Hermes 主打**桌面/移动多端个人助理**（Hermes Desktop/Mobile、computer use、live view）。
- **短板**：P0 数据丢失级问题（#207162 已修，#160959 仍挂）与 2 个月维护者评审积压，显示规模化后维护带宽跟上了流量但没跟上深度。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **长会话/上下文压缩** | #232274（坏工具名阻塞压缩）、#233035（限流 fallback 模型） | 压缩架构重构 12 PR 系列、#176287（可恢复投影替代 LLM 摘要） | 长 transcript 是双方案头；Hermes 走系统重构，OpenClaw 走逐点修复 |
| **长期记忆/指令衰减** | #233070（记忆检索 H@1 从 13/20 跌至 8/20） | #161623（"快但无知，或慢但懂我"两难） | 个人助理的核心技术命题，双方均在早期 |
| **升级安全与回滚** | #203897、#181662、beta.1 回滚机制 | #174894 插件 502、#175915 黑屏 | "升级即回归"是共同信任损耗点 |
| **主动式助理（Awareness/Proactive）** | #202146（Proactive 每 30 分钟空跑，隐性成本） | #176468/#176485（Gmail/Calendar/Slack 轮询监视） | 主动化方向一致，OpenClaw 已暴露成本问题，Hermes 默认关闭更谨慎 |
| **消息可靠性与工具幂等** | #232274、#232621（A2A 丢最终回答）、#101793 | #176434（写操作重复执行防护）、#176036 | 消息完整性对自动化用户是信任底线 |
| **多渠道/多端一致性** | Telegram/Signal 消息完整性系列 | WhatsApp 桥接挂起（#146426）、Mobile 冻结 | 即时通讯渠道 + 移动端均未达生产级 |
| **Windows 体验** | #200184 升级卡 validating | 34k-99k/秒元数据风暴（#146538）等系列 | Windows 均为二线公民，债务集中 |

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 形态 | 自托管 Gateway + 多渠道（IM/WebUI/CLI） | 桌面/移动原生应用 + CLI/TUI |
| 目标用户 | 自托管重度用户、树莓派/低配硬件玩家、IM 深度用户 | 个人桌面助理用户、computer use 场景 |
| 前沿押注 | **A2A 协议**（新方向，bug 快速涌入是活跃度信号）、云端 worker 执行、ARM64 CUDA 本地模型 | **Computer use/live view**、实时 Copilot（#170370）、Awareness 账号监视 |
| 架构重心 | 插件加载异步化、Gateway 稳定性、备份可靠性 | Compaction 系统性重构、goal 长任务运行时 |
| 治理风格 | 机器人辅助分类 + 产品决策瓶颈 | 核心 PR 堆叠系列推进 + needs-decision 积压 |

**关键差异**：OpenClaw 押注**互操作性**（A2A、MCP session key、云化执行），Hermes 押注**端侧能力**（computer use、实时屏幕观看）。二者分别代表了“网关型”与“陪伴型”两条路线。

---

## 6. 社区热度与成熟度

- **OpenClaw：快速扩张 + 局部质量巩固**。修复管道成熟（当日 PR 当日可审、doctor/lint 体系化），但 96 评论的 P0 挂 2 个月、大量 needs-product-decision——处于**规模扩张后的治理瓶颈期**。
- **Hermes Agent：激进的快速迭代期**。canary 通道 + 12 个堆叠 PR 显示架构大手术进行中；但 5.8% 的 Issue 关闭率和升级回归频发，表明**尚在质量巩固之前**。其积压多为 2-7 个月老问题（#32766 达 7 个月），被动响应模式需转向专题式清偿。

---

## 7. 值得关注的趋势信号

1. **上下文压缩成为一级工程命题**：Hermes 用“可恢复投影优先于 LLM 摘要”重构压缩子系统，是对“压缩即成本”的架构级回应——智能体开发者应将压缩视为核心子系统而非附功能。
2. **主动式助理从特性变成本问题**：双方 Proactive/Awareness 均落地，但 OpenClaw 的 #202146（每 30 分钟空跑一轮模型）预警了隐性成本——主动化必须配事件驱动而非轮询驱动。
3. **消息/工具幂等是自动化信任底线**：Hermes #176434（防重复写操作）和 OpenClaw A2A 丢回答系列表明，agent 触发真实世界副作用时，幂等设计不可省。
4. **升级安全将成为产品差异化**：回滚保留状态（OpenClaw beta.1）获正面反馈，"hermes update"信任下降是反面案例。发布工程值得投入。
5. **本地推理成本敏感度上升**：OpenClaw #210733（系统提示词非字节稳定击穿 KV cache）是少见的信号——智能体框架的提示词稳定性直接关联本地部署成本，值得所有 agent 框架作者关注。
6. **A2A 是值得跟踪的新协议层**：OpenClaw 的 A2A bug 涌入速度与其 roadmap 信号一致，多智能体互操作可能是下一年的竞争焦点。

**对开发者的总体建议**：选择自托管网关路线关注 OpenClaw 的插件异步化与回滚实践；选择端侧助理路线跟踪 Hermes 的压缩重构与 computer use 复用模式；无论哪条路线，长会话架构、幂等性和升级安全都是当下必须预设计的能力。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：2026-12-26** | 数据周期：过去 24 小时 | 来源：github.com/NousResearch/hermes-agent

---

## 1. 今日速览

Hermes Agent 过去 24 小时保持极高活跃度：Issues 更新 500 条（新开/活跃 471，关闭 29），PR 更新 500 条（待合并 295，已合并/关闭 205），并于昨日发布 canary 版本 **v1.1.1+canary.20261225T064627Z**。社区讨论焦点集中在 Windows 多 profile 场景的性能与稳定性问题，以及 v1.1.0 引入的次 profile 插件 502 回归（已有 P1 fix PR 提交）。PR 合并吞吐量（205 条/日）显示核心维护团队处于高强度迭代周期，agent/compaction 架构整合（12 个堆叠 PR 系列）正在稳步推进。

---

## 2. 版本发布

### canary.20261225T064627Z-v1.1.1（发布于 2026-12-25）

- **类型**：canary 预发布通道
- **主要内容**：v1.1.1 小版本迭代，提供 Hermes Desktop 多平台构建（macOS Apple Silicon DMG 等，详见 [Release 页面](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1)）
- **关联修复**：疑似包含针对 v1.1.0 引入的多 profile 插件 502 回归的修复（见 PR #176038），建议多 profile 用户尽快升级验证
- **注意**：canary 通道，生产环境升级前请备份 profile 状态；Windows 用户请关注升级链路已知问题（见第 5 节）

---

## 3. 项目进展

### 已合并/关闭的重要 PR

| PR | 内容 | 意义 |
|---|---|---|
| [#176434](https://github.com/NousResearch/hermes-agent/pull/176434) | fix(mcp): 写操作回复丢失时提示“可能已执行”，避免重复发送 | 消除 MCP 工具写操作重复执行风险（如重复发邮件），提升安全性 |
| [#155398](https://github.com/NousResearch/hermes-agent/pull/155398) | /goal 失败时暂停并说明原因，而非静默挂起为 active | 修复 CLI/gateway/TUI 三端目标任务静默失败问题，改善长任务可观测性 |

### 待合并的关键进展

- **架构整合推进**：`agent/compaction/` 合并系列持续落地——[#176565](https://github.com/NousResearch/hermes-agent/pull/176565)（Trigger/Guard 类型化）、[#176566](https://github.com/NousResearch/hermes-agent/pull/176566)（cut-plan 纯函数提取，9/12），叠加 [#176287](https://github.com/NousResearch/NousResearch/hermes-agent/pull/176287)（可恢复投影优先于 LLM 摘要，节省压缩成本）与 [#176526](https://github.com/NousResearch/hermes-agent/pull/176526)（修复连续压缩重复发送请求），压缩子系统正在完成一次系统性重构。
- **Awareness 新特性**：[#176468](https://github.com/NousResearch/hermes-agent/pull/176468) + [#176485](https://github.com/NousResearch/hermes-agent/pull/176485) 引入 Gmail/Calendar/Slack 账号监视（每 5 分钟轮询 + 日报摘要，默认关闭），CLI 与 Desktop 双端联动，是向主动式个人助理演进的重要信号。
- **/goal 韧性**：[#176562](https://github.com/NousResearch/hermes-agent/pull/176562)（provider 宕机自动等待恢复）、[#134751](https://github.com/NousResearch/hermes-agent/pull/134751)/[#142959](https://github.com/NousResearch/hermes-agent/pull/142959)（空闲时自动恢复 parked goal）——目标运行时的可靠性补强接近完整。

**整体评估**：压缩重构（9/12）、awareness 特性双 PR、goal 韧性三线并行，版本 v1.1.1 → v1.2 的路线图雏形已清晰。

---

## 4. 社区热点

### 评论数最多的 Issues

1. **[#146538](https://github.com/NousResearch/hermes-agent/issues/146538)（16 评论）** — Windows 多 profile 网关每秒 34k-99k 文件系统元数据操作，空闲即占满一个 CPU 核心且内核池持续增长。**诉求**：重度多 profile Windows 用户对底层性能退化的强烈不满，属于架构级 I/O 设计问题。
2. **[#174894](https://github.com/NousResearch/hermes-agent/issues/174894)（15 评论，P1）** — v1.0.8+1417 升级后次 profile 插件全部 502（PYTHONPATH 丢失 ruamel 依赖）。**已有对应 fix PR [#176038](https://github.com/NousResearch/hermes-agent/pull/176038)（P1，修复多 profile 插件 502）**，社区在跟进验证。
3. **[#38602](https://github.com/NousResearch/hermes-agent/issues/38602)（已关闭，65 👍）** — Desktop 纯客户端安装（thin client）需求，65 赞为今日最高。反映远程部署场景需求强烈，关闭状态表明已有官方结论。
4. **[#102811](https://github.com/NousResearch/hermes-agent/issues/102811)（14 评论）** — RFC：Skills prompt 过度鼓励加载技能导致上下文膨胀。诉求是长会话成本与性能优化。
5. **[#175915](https://github.com/NousResearch/hermes-agent/issues/175915)（13 评论）** — 升级后聊天面板黑屏（Web 渲染层回归）。

### 热点 PR

- [#176038](https://github.com/NousResearch/hermes-agent/pull/176038)（P1 fix，对应 #174894）与 [#176468](https://github.com/NousResearch/hermes-agent/pull/176468)（awareness 特性）是今日最受关注的两个待合并 PR。

---

## 5. Bug 与稳定性

按严重程度排列：

| 级别 | Issue | 描述 | fix 状态 |
|---|---|---|---|
| **P1** | [#164734](https://github.com/NousResearch/hermes-agent/issues/164734) | Hermes Mobile beta 在 iPad Pro 12.9" 连接后 30-80 秒冻结，主线程卡死被系统 watchdog 杀死（0x8BADF00D） | 未见 fix PR |
| **P1** | [#174894](https://github.com/NousResearch/hermes-agent/issues/174894) | 升级后次 profile 插件 502 | ✅ [PR #176038](https://github.com/NousResearch/hermes-agent/pull/176038) 已提交 |
| **P2** | [#160525](https://github.com/NousResearch/hermes-agent/issues/160525) | ⚠️ **跨 profile transcript 泄漏**（type/security）—— 共享 session ID 时 follow-up 可能加载另一 profile 的历史 | 未见 fix PR，**建议优先处理** |
| **P2** | [#175915](https://github.com/NousResearch/hermes-agent/issues/175915) | 升级后 Dashboard 聊天面板黑屏 | 未见明确 fix |
| **P2** | [#174125](https://github.com/NousResearch/hermes-agent/issues/174125) | 无 AVX 老旧 x86-64 CPU 上 `hermes update` 桌面构建 SIGILL（上游 Electron extract-zip 依赖） | 上游归因，暂无 fix |
| **P2** | [#175900](https://github.com/NousResearch/hermes-agent/issues/175900)（已关闭） | Windows Store 更新永远卡在 prepare 阶段（自身 python helper 被计入包持有者） | 已关闭，或已修复 |
| **P2** | [#143908](https://github.com/NoussResearch/hermes-agent/issues/143908) | Windows 上 SQLite 句柄未释放导致看板删除/归档 500 | 未见 fix PR |
| **P2** | [#146426](https://github.com/NousResearch/hermes-agent/issues/146426) | WhatsApp 桥接死 socket 上消息发送挂起 60 秒，错误信息为空 | 未见 fix PR |
| **P2** | [#176036](https://github.com/NousResearch/hermes-agent/issues/176036) | /stop 或 /new 执行期间发送的消息被守卫吞掉丢失 | 新报告，未见 fix |
| **P2** | [#148531](https://github.com/NoussResearch/hermes-agent/issues/148531) | 分离拓扑下 Desktop 每次启动 owner-backfill 409 | 未见 fix PR |

**观察**：Windows 平台与多 profile 组合是 bug 重灾区；消息丢失类问题（#176036、#146426）对用户体验伤害大，建议提升优先级。

---

## 6. 功能请求与路线图信号

结合已有 PR 判断纳入下一版本的可能性：

1. **Awareness 账号监视**（[#176468](https://github.com/NousResearch/hermes-agent/pull/176468) + [#176485](https://github.com/NousResearch/hermes-agent/pull/176485)）— **高概率进入下一版本**，双 PR 已过 ci-reviewed，CLI + Desktop 同步交付。
2. **/goal 可靠性套件**（[#176562](https://github.com/NousResearch/hermes-agent/pull/176562)、[#134751](https://github.com/NousResearch/hermes-agent/pull/134751)、[#142959](https://github.com/NousResearch/hermes-agent/pull/142959)）— 多个 PR 汇聚同一主题，明确是活跃开发线。
3. **实时桌面 Copilot**（[#170370](https://github.com/NousResearch/hermes-agent/issues/170370)，9 评论 5 👍）— 语音 + 实时屏幕观看的 Skydive 式体验。issue 本身已论证 Hermes 现有 computer use/live view 基础设施可复用，**处于需求验证阶段**，短期内可能以整合形式出现而非完整产品。
4. **Skills 按需加载优化**（RFC [#102811](https://github.com/NousResearch/hermes-agent/issues/102811)）— needs-decision 标签，与压缩系列重构方向吻合，可能借 compaction 重构顺带解决。
5. **插件 OAuth device-code 登录**（[#152050](https://github.com/NousResearch/hermes-agent/issues/152050)）— 依赖 #139077/#141510 的 oauth 客户端体系，属中期路线图。
6. **Desktop 纯客户端模式**（[#38602](https://github.com/NousResearch/hermes-agent/issues/38602)，65 👍，已关闭）— 需求强烈但官方立场是 Desktop 始终引导运行时，短期内不会提供 thin client。

---

## 7. 用户反馈摘要

**真实痛点：**

- **“快但无知，或慢但懂我”的两难**（[#161623](https://github.com/NousResearch/hermes-agent/issues/161623)，10 评论）：长期使用后模型忽略指令、提前宣告完成、需要反复提醒；教学过的 profile 变“迟钝”。这是个人助理类产品最核心的长期记忆/指令衰减问题。
- **长会话输入卡顿**（[#167992](https://github.com/NousResearch/hermes-agent/issues/167992)：CJK IME 每键 90-360ms；[#152114](https://github.com/NoussResearch/hermes-agent/issues/152114)：群聊每键重渲染全部历史）——重度用户（330 万字符会话）的日常体验持续受损。
- **升级即回归**的信任损耗：#174894（插件 502）、#175915（黑屏）、#174125（老 CPU 构建失败）均为升级触发，用户对 `hermes update` 的信心在下降（另见 Termux 上的 #123860 更新不可恢复问题）。
- **消息可靠性**：回复丢失时工具重复执行（已修复）、消息静默丢失（#176036）让自动化工作流用户不安。

**满意之处：**

- 计算机操作三平台支持、live view 等基础设施获得认可（#170370 中用户主动列举）。
- 社区贡献活跃（今日多个外部贡献者 PR 被认真评审），issue 报告质量极高（复现步骤、根因分析详尽），显示用户群体技术深度强、参与意愿高。

---

## 8. 待处理积压

以下高价值 Issue 长期开放且今日仍在活跃，提醒维护者关注：

| Issue | 开启时间 | 状态 | 关注理由 |
|---|---|---|---|
| [#146538](https://github.com/NousResearch/hermes-agent/issues/146538)（16 评论） | 2026-10-29 | OPEN | Windows 多 profile 网关元数据风暴，近 2 个月未解，今日仍是最热 issue |
| [#102811](https://github.com/NousResearch/hermes-agent/issues/102811) | 2026-09-04 | needs-decision | Skills 过度加载 RFC，近 4 个月悬而未决，与压缩重构强相关，宜尽早决策 |
| [#32766](https://github.com/NoussResearch/hermes-agent/issues/32766) | 2026-05-26 | OPEN | computer_use cua-driver 脆弱性，7 个月未解决，影响视觉路由 |
| [#88945](https://github.com/NoussResearch/hermes-agent/issues/88945) | 2026-08-18 | OPEN | Windows 无控制台进程弹出闪烁 cmd 窗口，体验级问题但修复成本低（CREATE_NO_WINDOW） |
| [#160525](https://github.com/NoussResearch/hermes-agent/issues/160525) | 2026-11-26 | OPEN | **安全类**：跨 profile transcript 泄漏，一个月无 fix，建议提优先级 |
| [#141351](https://github.com/NoussResearch/hermes-agent/issues/141351) | 2026-10-19 | OPEN | Desktop 转录顺序渲染错误，影响长工具轮次的可读性 |
| PR [#134751](https://github.com/NoussResearch/hermes-agent/pull/134751) | 2026-10-07 | OPEN 近 3 个月 | /goal 空闲恢复修复，与 #142959 主题重叠，建议统一评审合并 |

**积压健康度提示**：500 条 Issue 更新中仅 29 条关闭，关闭率约 5.8%，且多 profile/Windows/长会话三大主题反复出现，建议考虑专题式集中清偿（如“Windows profile 周”），而非逐个被动响应。

---

*本日报基于过去 24 小时 GitHub 数据自动汇总，所有链接指向对应 Issue/PR。*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*