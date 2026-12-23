# OpenClaw 生态日报 2026-12-23

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-23 00:27 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-23

---

## 1. 今日速览

- 项目保持**高活跃度**：过去 24 小时 Issues 更新 500 条（新开/活跃 352，关闭 148），PR 更新 500 条（待合并 274，已合并/关闭 226），Issue 关闭率约 30%，消化速度较快，社区贡献管道畅通。
- **连续发布节奏稳定**：今日可见 2 个新版本（`2026.12.21-beta.1` 与 `2026.12.18`），核心功能聚焦 OpenClaw ID v2 迁移、知识库记忆导入与访客工具授权。
- 当前焦点矛盾集中在**升级/更新可靠性**（Gateway 停机 19 分钟、Windows 假更新成功）与**会话状态一致性**（admission 超时、context engine outbox 挂起）两条线上。
- PR 流以中小型修复为主，多个 PR 已标记 "ready for maintainer look"，维护者审查队列压力可见。

---

## 2. 版本发布

### v2026.12.21-beta.1（[链接](https://github.com/openclaw/openclaw/releases)）
- **OpenClaw ID v2**：可在 Control UI 直接选择升级 v2，远程访问升级时保留 claw 地址，并支持将可读恢复套件存入 1Password（#227612 / #228979 / #228982 / #229753，感谢 @jalehman）。
- **Side Chat**：支持在主对话之外并行探讨问题。
- **迁移注意**：ID v2 为可选升级（opt-in），远程访问场景建议先备份恢复套件。

### v2026.12.18
- **Knowledge 记忆批量导入**：切换到 Knowledge 时可一次性导入所有 agent 的已保存记忆，或为单个 agent 导入 LanceDB 记忆（#223912 / #215320，感谢 @daniel-lxs）。
- **访客工具授权**：会话创建者可一次性批准访客的工具调用，并在会话剩余时间内放行该工具。
- 无明确破坏性变更，但注意 #211218 反映从 2026.9.7 升级后 GitHub 发布工具受 SQLite schema 缺列影响（已关闭），跨大版本升级建议检查发布链路。

---

## 3. 项目进展

今日合并/关闭的重要 PR（含待合并但已就绪的）：

- **后台并行对话（XL）** [#222786](https://github.com/openclaw/openclaw/pull/222786)：请求运行期间可选择 "Run in background"，同一聊天中并行排队执行，不再阻塞或改变当前任务。标记 `merge-risk: 🚨 compatibility`、security-sensitive，是本周期最重要的交互性改进。
- **Code Mode 按人隔离存储** [#225149](https://github.com/openclaw/openclaw/pull/225149)：store/load 从 per-session 改为 per-person，修复参与者可读取他人数据的安全问题（替代 #218453）。
- **自托管语音转写（XL）** [#219857](https://github.com/openclaw/openclaw/pull/219857)：在自建 llmman 服务器上本地转写语音，托管模型负责回复，隐私友好。
- **归档聊天标题搜索性能** [#229252](https://github.com/openclaw/openclaw/pull/229252)：10,800 个合成会话下前三条结果 338 ms（原 1+ s）。
- **一组已就绪（ready for maintainer look）的修复**：TUI 中途消息后答案重复 [#230826](https://github.com/openclaw/openclaw/pull/230826)、turn 结束错误被旧工具警告遮蔽 [#230814](https://github.com/openclaw/openclaw/pull/230814)、Bun 1.5 更新交接失败 [#230816](https://github.com/openclaw/openclaw/pull/230816)、SQLite 3.55 清理索引性能 [#230810](https://github.com/openclaw/openclaw/pull/230810)。
- **今日新增的针对性修复**：Telegram 拒收文件后其余文件不发送/重复执行 [#230835](https://github.com/openclaw/openclaw/pull/230835)、hooks/automation 用显示名选错 agent（#230830、#230824，均有数据丢失影响）。

整体看，更新可靠性、性能（UI 启动体积 #230819、SQLite 索引）、消息通道健壮性三条线均有实质推进。

---

## 4. 社区热点

按评论量排序的热点 Issue：

| Issue | 评论 | 核心诉求 |
|---|---|---|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) npm 更新期间 Gateway 停机 ~19 分钟且随版本递增 | 27 | 更新窗口的停机时间逐版本恶化（P2, crash-loop），运维用户高度关注升级可靠性 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载在主线程同步重拷全部依赖（2.5–11.7 s 卡顿） | 18 | 插件系统性能：agent 运行中每次加载都新建 generation，零复用（P1，需维护者审查） |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) 升级后 GitHub 发布失败：缺 verified_email_json 列 | 17 | 已关闭，但暴露跨版本 SQLite schema 迁移不完整的问题 |
| [#190307](https://github.com/openclaw/openclaw/issues/190307) Gateway 重启后大量 agent 永久 "degraded" | 17 | P1：35 个 agent 规模下 admission 超时且修复提示误导为全量 doctor --fix |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) 显式 NO_REPLY 被兜底文本替换 | 15 | 需要产品决策：自动回复兜底逻辑与调用方静默语义冲突 |

**背后共性**：热点多集中在“长时间运行、多 agent、跨版本升级”的重度自托管用户的运维体验——这类用户是 OpenClaw 的核心人群，其诉求集中在**升级不破坏现有状态**与**大规模下的性能**。

---

## 5. Bug 与稳定性（按严重程度）

**P0（已快速关闭，fix 可排队）**
- [#229992](https://github.com/openclaw/openclaw/issues/229992) Docker Desktop (macOS) bind mount 报 `fakeowner` 文件系统类型，导致跨 VM 回滚日志策略被跳过 → SIGBUS + openclaw.sqlite 损坏。标签 `queueable-fix`、`fix-shape-clear`，修复路径明确。
- [#230286](https://github.com/openclaw/openclaw/issues/230286) claude-cli "requires usage credits" 被归为 unknown，整个 auth profile 被冷却而非仅该模型。已关闭，`queueable-fix`。

**P1（仍开放，未见 fix PR）**
- [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载主线程卡顿 — ❌ 无 fix PR。
- [#190307](https://github.com/openclaw/openclaw/issues/190307) 重启后 agent 永久 degraded — ❌ 无 fix PR。
- [#222571](https://github.com/openclaw/openclaw/issues/222571) 所有非实时交互运行（新 agent、cron、跨会话）admission 失败 — ❌ 无 fix PR。
- [#208784](https://github.com/openclaw/openclaw/issues/208784) 单个 tools.deny 条目让每个 Codex turn 失败（1 MiB exec 描述）— ❌ 无 fix PR。
- [#212156](https://github.com/openclaw/openclaw/pull/212156 相关 issue) macOS 仪表盘 WebContent 内存涨至 19 GB — ❌ 无 fix PR。

**P2（有代表性的开放 Bug）**
- [#181662](https://github.com/openclaw/openclaw/issues/181662) 更新停机 19 分钟且随版本增长 — ❌。
- [#212874](https://github.com/openclaw/openclaw/issues/212874) Windows 假更新成功（exit 0 但版本未变）— ❌；关联的 EPERM 问题 [#229544](https://github.com/openclaw/openclaw/issues/229544) 已关闭且 `queueable-fix`。
- [#230432](https://github.com/openclaw/openclaw/issues/230432)（新报）steer 模式下中途消息存储但不在 macOS 聊天窗显示 — ❌。
- [#213678](https://github.com/openclaw/openclaw/issues/213678) context_engine_turn_outbox 行永久卡在 admitted，commitTurn 不触发 — ❌。
- #230824 / #230830 修复的“显示名选错 agent”问题——**已有 fix PR** ✅。

---

## 6. 功能请求与路线图信号

结合 `needs-product-decision` 标签与已有 PR，判断纳入优先级：

- **后台并行对话**（#222786）：PR 已就绪且属 showcase 级别，大概率进入下个正式版本 ✅。
- **Goals 持久化追索**（[#211568](https://github.com/openclaw/openclaw/issues/211568) durable Goal + [#192988](https://github.com/openclaw/openclaw/issues/192988) 接管丢失）：诉求强烈、两 Issue 相互印证，是自主 Agent 方向的明确路线图信号，但涉及架构决策，短期内可能只做局部修复。
- **A2A 跨节点托管会议**（[#213039](https://github.com/openclaw/openclaw/issues/213039)）：多 Agent 互操作方向，与项目定位契合，值得跟踪。
- **中断恢复来源追溯**（[#181791](https://github.com/openclaw/openclaw/issues/181791)）与 **外部监督者优雅停机握手**（[#152863](https://github.com/openclaw/openclaw/issues/152863)）：均标记 security-review，长尾但对企业部署有价值。
- **`agent_end` hook 暴露 context engine 归属**（[#200471](https://github.com/openclaw/openclaw/issues/200471)）：已有 linked PR，插件生态呼声，可能近期落地。
- **Linux 平台 `gateway stop --disable` 对齐**（#165674，已关闭 stale）+ macOS LaunchAgent 保留式更新（[#212026](https://github.com/openclaw/openclaw/issues/212026)）：平台对齐类需求持续出现。

---

## 7. 用户反馈摘要

**痛点（按出现频率）**
1. **升级焦虑**是最普遍的情绪：“每次升级都可能引入新停机窗口 / schema 断裂 / 假成功”，多位用户表示升级前需手动备份（#181662、#211218、#212874、#229544）。
2. **大规模场景性能**：35 个 agent、1 万+ 会话、大 MCP 目录的用户报告超时、卡顿与内存膨胀（#190307、#229252、#208784、#212156）。
3. **消息语义不直观**：NO_REPLY 被替换、chat.inject 注入内容 agent 看不到、usage footer 单独成消息——用户对“谁看到了什么”缺乏可预期性（#195397、#203582、#195256）。
4. **多渠道身份不一致**：Telegram 与 WebUI 同账号消息显示为不同人（#197730），影响日常使用观感。

**满意点**
- 新版 OpenClaw ID v2 + 1Password 恢复套件、访客工具一次性授权等设计被社区正面提及。
- Bug 报告流程（更新失败自动报告模板、AI agent 代写报告）降低了用户提交门槛，Issue 质量普遍较高。
- `clawsweeper` 机器人标签体系让问题分级（🦞 diamond lobster 等）透明，用户可见处理优先级。

---

## 8. 待处理积压（提醒维护者关注）

**stale + needs-maintainer-review / needs-product-decision 且影响较大：**
- [#190307](https://github.com/openclaw/openclaw/issues/190307)（P1，重启后 agent 永久 degraded，11/01 起）— 35 agent 规模用户核心阻断。
- [#211588](https://github.com/openclaw/openclaw/issues/211588)（P1，插件加载主线程卡顿，12/03 起）。
- [#195397](https://github.com/openclaw/openclaw/issues/195397)（NO_REPLY 语义，11/08 起，产品决策悬置）。
- [#211410](https://github.com/openclaw/openclaw/issues/211410)（operator 无法从 Gateway 解除 automation blocker，12/03 起）。
- [#213678](https://github.com/openclaw/openclaw/issues/213678)（context engine outbox 挂起，12/06 起）。
- [#212026](https://github.com/openclaw/openclaw/issues/212026)（LaunchAgent 更新路径，已有 preserve-mode guard 审查版，等待官方支持声明）。

**积压结构观察**：大量长期 Issue 集中于 “需要产品决策” 而非 “无人可修”，说明瓶颈在**维护者带宽与架构决策**，而非社区贡献不足。建议优先清理 P1 的三个更新/稳定性问题（#190307、#211588、#222571），它们直接影响新用户首次运行体验与老用户升级信心。

---

*数据来源：GitHub Issues/PRs/Releases（过去 24 小时窗口）。本报告基于公开数据自动生成，具体状态以仓库为准。*

---

## 横向生态对比

# 个人 AI 助手开源生态横向对比分析报告
**数据窗口：2026-12-23 | 覆盖项目：OpenClaw、Hermes Agent**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**功能深化与可靠性攻坚并行的阶段**：两个头部项目均保持日级更新节奏（各 500 条 PR 更新量级），核心功能竞争焦点从“能对话”转向**主动性（proactivity）、插件生态、多渠道身份、记忆持久化**等纵深能力。同时，用户投诉重心明显迁移——不再是功能缺失，而是**升级可靠性、会话状态一致性、大规模运维性能**，标志着生态用户正从早期尝鲜者转向重度自托管与生产化人群。移动端（iOS/Android 1.0）成为新一轮体验竞争的主战场。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（关闭 148，**关闭率 ~30%**） | 397（关闭 45，**关闭率 ~11%**） |
| PR 更新（24h） | 500（合并/关闭 226，合并率 ~45%） | 500（合并/关闭 258，**合并率 ~52%**） |
| Release | 2 个（beta.1 + 正式版） | 1 个（canary 通道） |
| 发布节奏 | 稳定双轨（beta + stable） | canary 快速通道 |
| **健康度评估** | 🟢 问题消化快、社区贡献管道畅通；瓶颈在维护者审查带宽与产品决策 | 🟡 开发吞吐强劲（合并率更高），但 Bug 积压重、Issue 关闭率显著偏低 |

**关键差异**：OpenClaw 的 Issue 关闭率约为 Hermes 的 3 倍，问题治理能力更强；Hermes 的 PR 合并率更高，说明其开发侧迭代更快、但质量收敛和问题响应滞后。

---

## 3. OpenClaw 在生态中的定位

**核心定位：面向自托管重度用户的多 Agent 运维级平台。**

- **优势**：
  - **规模验证**：35 agent、10,800 会话、1 万+ 会话归档等大规模场景被社区实际使用并暴露问题——这是 Hermes 当前讨论中较少出现的深度，说明 OpenClaw 用户更接近“运维者”画像。
  - **问题治理成熟**：`queueable-fix` / `fix-shape-clear` 标签体系、clawsweeper 机器人分级、AI agent 代写 Bug 报告——基础设施化的 issue 管理。
  - **安全意识领先**：Code Mode per-person 存储修复、恢复套件入 1Password、security-review 标签常态化。
- **技术路线差异**：OpenClaw 强调 **Gateway 架构 + 跨版本迁移 + 多 agent 状态管理**（admission、context engine outbox），Hermes 强调 **插件平台 + 多模型提供商 + 桌面/移动客户端体验**。前者偏服务端基础设施，后者偏客户端与生态开放。
- **社区规模对比**：两项目 24h PR 流量相当（均 500 条），OpenClaw 单 Issue 讨论深度更高（热点 27 评论级），Hermes 讨论广度更大（RFC 达 148 评论、功能请求 👍 45），显示其社区更偏产品共创型。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 共性诉求 |
|---|---|---|---|
| **主动任务/提醒（proactivity）** | Goals 持久化 #211568、#192988 | #158538 + 已落地实现 PR #174862 | Agent 主动创建任务 + 用户审批确认，是自主化方向最明确信号 |
| **升级/状态可靠性** | Gateway 停机 19 分钟、SQLite schema 断裂、假更新成功 | 网关无限重试 #155582、安装卡死 | 升级不破坏状态是自托管用户第一痛点 |
| **会话记录完整性** | NO_REPLY 语义、chat.inject 不可见、outbox 挂起 | transcript 丢失/重复集群 #137287 等 | “谁看到了什么 / 记录是否可信”的语义可预期性 |
| **插件生态与安全** | hooks/automation agent 选择错误 | 插件目录扩容、policy 守卫被跳过（安全 PR） | 两者均将插件平台作为战略方向，且都暴露了插件执行的安全边界问题 |
| **记忆/上下文持久化** | Knowledge 批量导入、LanceDB 记忆 | Doc-Chain RFC（压缩后 provenance 保留） | 记忆跨压缩、跨会话保留是共同架构课题 |
| **移动/多渠道体验** | Telegram 消息链路、多渠道身份不一致 | 移动 1.0 语音链路、i18n、TestFlight 迁移 | 多渠道一致性是双方向的新竞争面 |

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多 agent 运维、升级链路、自主性（Goals/A2A）、自托管语音转写 | 插件 SDK/OAuth/目录、多提供商（Mistral 呼声）、移动端 1.0、主动提醒卡片 |
| 目标用户 | 自托管重度运维用户、多 agent 规模部署者、企业化探索者 | 桌面/移动个人用户、插件开发者生态、i18n 全球社区 |
| 技术架构 | Gateway 服务端中枢 + SQLite 状态库 + admission/outbox 机制 | 客户端优先（Desktop DMG/App Store）+ 插件平台 + 多模型网关 |
| 风险面 | 长时运行状态一致性（degraded agent、outbox 卡死） | 客户端体验质量（transcript、语音、localStorage） |
| 生态开放策略 | 内核 + 工具授权/访客模型 | 插件目录 + pin+SHA 信任机制 + OAuth 设备码 |

---

## 6. 社区热度与成熟度

- **OpenClaw — 质量巩固期**：关闭率 30%、双轨发布、修复路径标签化，开发流程成熟；但 5 个 P1 无 fix PR、大量 Issue 停在 `needs-product-decision`，瓶颈明确在**维护者带宽与架构决策**，社区贡献充足。属于“成熟但需收敛”。
- **Hermes Agent — 快速迭代期**：canary 日更、PR 合并率 52%、插件生态爆发式扩张、移动 1.0 刚落地；Issue 关闭率仅 11%，transcript 完整性问题形成集群成为**用户信任最大风险点**。属于“高速扩张但质量债累积”。
- **分层结论**：若以“功能扩张速度”排序 Hermes 领先；以“生产可靠性就绪度”排序 OpenClaw 领先。两者分别代表生态的两个发展阶段。

---

## 7. 值得关注的趋势信号

1. **可靠性正在取代功能成为竞争主轴**。双项目最热的负面反馈均非功能缺失，而是升级破坏状态、记录不可信。对开发者的启示：投入 schema 迁移测试、升级原子性、状态可观测性的 ROI 正在超过新功能。
2. **Proactivity 是下一轮产品标配**。两项目同日推进“Agent 主动建议任务 + 审批卡片”模式（#222786 后台并行对话、#174862），设计共识是**主动行为必须可由用户选择性确认**。
3. **插件平台成为生态护城河，但安全边界是软肋**。Hermes 的插件目录扩张与 OpenClaw 的 hooks 误执行（数据丢失）并行出现，policy 守卫被跳过类安全 PR 值得所有 agent 框架开发者警惕。
4. **记忆持久化是尚未收敛的架构高地**。Hermes 的 Doc-Chain RFC（148 评论）与 OpenClaw 的 durable Goals 相互印证：**跨压缩、跨会话的记忆 provenance** 将是明年的核心分化点。
5. **多渠道身份一致性被低估**。Telegram/WebUI 身份分裂、iOS 语音交接失败均指向同一底层问题：同一用户在多通道下的会话与身份聚合尚无成熟范式。
6. **AI 辅助 Bug 报告降低参与门槛**，OpenClaw 的自动报告模板 + AI 代写使 Issue 质量提升，可作为社区运营的可复制实践。

---
*注：本报告仅基于两个项目单日窗口数据，生态结论为方向性判断，跨期验证需持续追踪。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-23

## 1. 今日速览

项目今日整体呈现**高活跃度、快速迭代**状态：过去 24 小时内 Issues 更新 397 条（新开/活跃 352，关闭 45），PR 更新 500 条（待合并 242，已合并/关闭 258），加上 1 个 canary 版本发布，节奏接近日更甚至小时级更新。社区讨论重心集中在**移动端（iOS/Android）1.0 正式版发布后的稳定性问题**、桌面会话状态/压缩相关的长期 bug 集群，以及插件生态（plugin catalog / SDK OAuth）的持续扩张。整体问题关闭比（45/397 ≈ 11%）与 PR 合并比（258/500 ≈ 52%）显示开发侧吞吐健康，但 Bug 积压尤其是 P1/P2 会话状态类问题值得持续关注。

## 2. 版本发布

- **canary.20261222T064612Z-v1.0.8**（发布于 2026-12-22）— Hermes Agent canary 版本。提供 Hermes Desktop 下载（macOS Apple Silicon DMG 等，[Release 页面](https://github.com/NousResearch/hermes-agent/releases)）。本次为 canary 通道发布，暂无破坏性变更说明；桌面用户可按惯例从 canary 通道更新。

## 3. 项目进展

今日待合并 PR 阵容强大，多个方向同步推进：

- **主动提醒（Proactivity）落地**：[#174862](https://github.com/NousResearch/hermes-agent/pull/174862) `feat(cron): choose which suggested jobs to save in chat` —— 对话中建议的提醒以卡片形式供用户选择性保存，属 #158538 的核心实现，替代此前关闭的 #158289。
- **桌面文件链接修复**：[#174919](https://github.com/NousResearch/hermes-agent/pull/174919) `file.py:42` 格式链接现可在侧边预览打开（teknium1 提交，P2）。
- **SDK 插件体系大幅增强**：三连发 — [#174884](https://github.com/NousResearch/hermes-agent/pull/174884)（插件配置、secrets、backend 服务扩展）、[#174888](https://github.com/NousResearch/hermes-agent/pull/174888)（平台插件 settings 与 delivery hooks）、[#174912](https://github.com/NousResearch/hermes-agent/pull/174912)（修复超长/超深事件导致 policy 守卫插件被跳过——**安全相关**）。
- **插件 OAuth 体验改善**：[#154120](https://github.com/NousResearch/hermes-agent/pull/154120) 无头设备可通过 device-code 登录插件 OAuth；[#157134](https://github.com/NousResearch/hermes-agent/pull/157134) 修复平台插件自有 OAuth 变量被拒。
- **社区插件目录持续扩容**：CAT 行动追踪器 [#173911](https://github.com/NousResearch/hermes-agent/pull/173911)、Agent'Ygg [#152084](https://github.com/NousResearch/hermes-agent/pull/152084)、Upsy [#172179](https://github.com/NousResearch/hermes-agent/pull/172179)、Librarian 2.0 [#173143](https://github.com/NousResearch/hermes-agent/pull/173143) 等。
- **已关闭**：[#171139](https://github.com/NousResearch/Nouss/hermes-agent/pull/171139) 安装脚本 uv 下载卡死修复（启用 mirror fallback）；Issue 侧 #156129（webapp localStorage 满导致发送中止）、#72884（文件变更校验器误报）均已关闭。

## 4. 社区热点

- [#143379 — RFC: Doc-Chain Substrate's Network](https://github.com/NousResearch/hermes-agent/issues/143379)（148 评论）：关于持久化记录在压缩后保留 provenance、agent 自行重读而非让用户复述的架构 RFC，是当前**讨论量最大**的议题，涉及治理与压缩核心设计。
- [#158538 — Proactivity in Hermes](https://github.com/NousResearch/hermes-agent/issues/158538)（31 评论，核心维护者 teknium1）：用户希望 Hermes 在提及航班/预约/截止日期时主动创建任务并经审批卡片确认。**已有 #174862 实现部分落地，最可能进入下个版本。**
- [#171167 — iOS GPT-Live 无法交接任务](https://github.com/NousResearch/hermes-agent/issues/171167)（26 评论，11 👍，**P1**）：ChatGPT 登录的 GPT-Live 语音能听到请求但 Hermes 会话收不到任务，反映移动 1.0 正式版上线后的紧急需求。
- [#148341 — 移动端 i18n 缺失](https://github.com/NousResearch/hermes-agent/issues/148341)（24 评论）：移动 beta 英语独占，用户要求补齐桌面/Web 已有的 17 语言 UI；配套的意大利语翻译 PR 生态（#134565、#174930）在持续贡献。
- [#20859 — Mistral 提供商支持](https://github.com/NousResearch/hermes-agent/issues/20859)（19 评论，**45 👍，需求呼声最高**）。

## 5. Bug 与稳定性（按严重度）

| 级别 | Issue | 状态 |
|---|---|---|
| P1 | [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) iOS GPT-Live 语音无 agent 交接 | OPEN，暂无明确 fix PR |
| P1 | [#154823](https://github.com/NousResearch/hermes-agent/issues/154823) drive_preview 在多路复用 profile 平铺布局下确定性失败 | OPEN |
| P1 | [#155582](https://github.com/NousResearch/hermes-agent/issues/155582) 网关对已退役会话无限重试（日志 3,560+ 行） | OPEN |
| P2 | [#137287](https://github.com/NousResearch/hermes-agent/issues/137287) 桌面 transcript 随机重复/乱序/丢失 | OPEN，长期未解，关联 #161059、#139210（压缩写重复行） |
| P2 | [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) Android 语音消息未走 STT | OPEN |
| P2 | [#171171](https://github.com/NoussResearch/hermes-agent/issues/171171) App Store 覆盖安装 TestFlight 后推送重复 | OPEN |
| P2 | [#139795](https://github.com/NousResearch/hermes-agent/issues/139795) auth.json 写入后 /model 选择器丢失 live-only 模型 | OPEN |
| P2 | [#160581](https://github.com/NousResearch/hermes-agent/issues/160581) 移动端已完成会话计时器不停 | OPEN |
| P2 | [#141134](https://github.com/NousResearch/hermes-agent/issues/141134) 切换会话阻塞渲染 ~2.5s | OPEN |
| P2 | [#155028](https://github.com/NoussResearch/hermes-agent/issues/155028) 心跳轮询全表扫描 + 空会话/35KB 策略回执 | OPEN |

已修复：#156129（localStorage 满）、#72884（变更校验器误报）、PR #171139（安装卡死）。

## 6. 功能请求与路线图信号

- **主动提醒（#158538）**：#174862 已提交实现 → **下版本高概率纳入**。
- **SDK 插件安全与配置增强**（#174884/#174888/#174912）：维护者 unsupportedpastels 密集提交，形成明显的插件平台战略方向。
- **Mistral 支持（#20859，45 👍）**：长期 needs-decision，社区呼声持续累积，建议优先排期。
- **跨会话通信 intercom（#81885）**、**会话通知与未读标记（#50718）**：均为多会话重度用户刚需，尚无实现 PR。
- **移动端 i18n（#148341）**：翻译 PR 已形成社区贡献流水线（意大利用户最活跃），等待官方框架接入。
- **桌面项目归档/恢复 UI（#89662）**：CLI 已具备，补 UI 即可，实现成本低。

## 7. 用户反馈摘要

- **满意点**：插件生态选择丰富且 pin+SHA 机制带来信任感；App Store 1.0 覆盖安装保留服务器配置的体验良好（#171171 中用户明确称赞）；`hermes doctor` 等自检工具被频繁使用说明用户粘性高。
- **痛点**：
  - 桌面 transcript 完整性是**最大信任危机**——消息随机消失/重复但 state.db 完好（#137287、#161059），用户对“记录是否可靠”产生怀疑。
  - 移动 1.0 语音链路问题集中（#171167、#171166），自托管用户尤其受影响。
  - `hermes doctor` 的警告信息晦涩、指向已启用的配置（#83933、#143577），1GB uv 缓存无人清理。
  - 多 profile / 多会话重度用户被门户侧边栏限制 3 个会话（#162911）与 Kanban 跨 profile 403（#146237）困扰。

## 8. 待处理积压

- [#143379 RFC Doc-Chain](https://github.com/NousResearch/hermes-agent/issues/143379)：148 评论的架构级 RFC，需核心团队给出决策以收敛讨论。
- [#20859 Mistral 支持](https://github.com/NousResearch/hermes-agent/issues/20859)：开放超 7 个月，45 👍。
- [#81885 跨会话消息](https://github.com/NoussResearch/hermes-agent/issues/81885)：8 月提出，多会话工作流核心诉求。
- [#50718 会话可见性/通知](https://github.com/NousResearch/hermes-agent/issues/50718)：6 月提出，涉及 3 个独立子问题。
- [#125702 插件发现误警](https://github.com/NoussResearch/hermes-agent/issues/125702)：#101962 的不完整修复，应补齐 `.muse-plugin` 跳过逻辑。
- **Issue 集群**：transcript 完整性（#137287/#161059/#139210/#134290/#151645）已形成相关链，建议维护者建立 epic 统一治理，这是当前用户信任度最大的风险点。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*