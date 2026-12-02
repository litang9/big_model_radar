# OpenClaw 生态日报 2026-12-03

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-02 16:04 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-03

## 1. 今日速览

OpenClaw 在过去 24 小时继续保持极高活跃度：Issues 更新 500 条（新开/活跃 398，关闭 102），PR 更新 500 条（待合并 294，合并/关闭 206），并发布 2 个新版本（v2026.12.1 正式版与 beta.4）。整体节奏呈现「大版本落地 + 社区贡献涌入」的形态：v2026.12.1 汇集 3,466 commits、3,184 PR、180 位贡献者，是一个体量巨大的迭代。Issue 侧的质量信号也值得注意——大量 issue 被标记为 🦞 diamond lobster / 🐚 platinum hermit 高评级，且多附带 source-repro，说明社区报告深度较高，但积压的 P1/P2 修复仍明显（`clawsweeper:no-new-fix-pr` 标签大量出现）。健康度评估：**活跃度优秀，修复吞吐压力较大**。

## 2. 版本发布

### v2026.12.1（正式版）
- **规模**：3,466 commits · 3,184 PR · 180 contributors — 本迭代周期合并量巨大。
- **内容**：Release notes 与 changelog 同源，详见 [官方文档](https://docs.openclaw.ai/release)。数据中未列出破坏性变更条目，但鉴于本周期内多个 issue 涉及升级路径（见第 5 节），**建议升级前备份 SQLite 状态目录**（多个 issue 提及 1.3 GiB 级别状态库在升级 Doctor 阶段失败）。

### v2026.12.1-beta.4
- **Highlights — Gateway 稳定性改进**：
  - 已接受的消息在优雅重启期间保持排队（queued）。
  - 重试通知会警告此前的工作可能已经执行过（防重复执行提示）。
  - 账户计划性重连后，channel turn 可继续进行，不再中断会话。
  - 涉及 #204848, #208406, #208736，感谢 @obviy。

**迁移注意**：从 2026.11.x 升级用户需关注 issue #203442、#205202 反映的 Doctor / 迁移失败问题（详见第 5 节），建议先在测试环境验证 `openclaw update --yes --json` 全流程。

## 3. 项目进展

今日 PR 更新 500 条，其中 294 条待合并、206 条合并/关闭，主要推进方向：

- **安全与恢复语义**：#210598（XL，P1，security-sensitive）「fix: preserve expected access during recovery」— 恢复的任务保留原始请求者、权限和物理会话信息，统一了 access change / 中断恢复 / 凭证变更的行为，横跨 Codex 扩展、file-transfer、visitor-access 插件，是本日最重要的安全修复。
- **会话恢复修复**：#206376（P1）修复 session reset（idle/daily/stale cron）后 background result 被放置导致会话永久停止回复的问题，关闭 #206032。
- **记忆可信度体系**：#209328（XL）将召回的 untrusted notes 在写入 MEMORY.md/USER.md 时保持 untrusted 标签，覆盖 CLI/Codex/Copilot 三条 transcript 路径，直接回应社区对 memory provenance 的强烈批评（#209164、#205456）。
- **Gateway 运维体验**：#209648 修复 Gateway 自身启动持有 maintenance lock 时 `gateway start` 的错误指引；#210751 性能优化，跳过 agent store 注册时的全 fleet 元数据扫描，缩短大实例重启时间。
- **模型配置体系奠基**：#210863 + #210861 引入 model profile resolution 基础（RFC 已接受，固定绑定层级 + 单一 parent chain），为解决 #192524（aws-sdk provider 无法绑定 scheduled agentTurn）这类配置痛点铺路。

**整体评估**：本日推进集中在**会话状态健壮性、记忆可信度、升级/恢复路径**三大主题，与社区反馈最痛的区域高度对齐，项目方向感明确。

## 4. 社区热点

| Issue | 评论 | 核心诉求 |
|---|---|---|
| [#191944](https://github.com/openclaw/openclaw/issues/191944) macOS 上 `gateway stop` / `stop --force` 均失败 | 40 | 日常运维操作不可用，用户对「stop 都停不掉」的挫败感强烈，40 条评论反映大量复现与环境变体讨论 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) 短期记忆 nightly 淘汰导致 dreaming deep 永不晋升 | 33 | 记忆分层（short-term → dreaming deep promotion）核心机制失效，涉及 data-loss 标签，是记忆体系最深的架构级讨论 |
| [#120385](https://github.com/openclaw/openclaw/issues/120385)（已关闭）Code Mode 工具目录构建不完整 | 28 | cron / memory-flush turn 中 MCP 工具丢失，仅有 "Exec failed" 提示；讨论中作者多次修正结论，最终关闭 |
| [#203442](https://github.com/openclaw/openclaw/issues/203442) 更新激活时 Doctor 失败 | 24 | npm 升级路径 P1，涉及 plugin source prepare 顺序问题 |
| [#126360](https://github.com/openclaw/openclaw/issues/126360) AgentSelectionRequiredError 刷屏日志 | 23 | explicit 多 agent 模式下 logbook/Control UI/系统 agent turn 全部缺 agentId |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) prompt-cache 前缀重写 5 种路径（实测 21.3M cache-write tokens） | 21 | 成本影响直接，用户提供了 wire-capture 级别的生产数据复现，报告质量极高 |
| [#205007](https://github.com/openclaw/openclaw/issues/205007) 用户声称设备被接管 | 17 | 内容混乱（将 Go 标准库 BSD license 误读为攻击），已标记 needs-security-review；需维护者甄别，但**不应作为真实安全漏洞传播** |

**背后诉求**：热点集中在 (a) Gateway 运维可靠性（stop/restart/doctor），(b) 记忆体系语义（retention、provenance、cost），(c) 升级路径。用户群明显偏「长期运行、多 agent、大状态库」的重度自托管运维者。

## 5. Bug 与稳定性（按严重程度）

**P0**
- [#141443](https://github.com/openclaw/openclaw/issues/141443) Linux AppImage 在 CachyOS Wayland 黑屏/白窗（regression，crash-loop）— 未见 fix PR。

**P1**
- [#196820](https://github.com/openclaw/openclaw/issues/196820) Control UI 在 `Element.getAnimations()` 循环中 CPU 100% 锁死（2026.10.10→2026.11.2 regression）— 无 fix PR。
- [#190307](https://github.com/openclaw/openclaw/issues/190307) Gateway 重启后大量 agent 永久 "degraded"（admission timeout），修复提示指向全量 `doctor --fix` — 无 fix PR。
- [#206032](https://github.com/openclaw/openclaw/issues/206032) 无效 background result placement marker 阻断既有会话回复 — **已有 fix PR #206376，待合并**。
- [#196512](https://github.com/openclaw/openclaw/issues/196512) Matrix E2EE crypto store 在 reload/stop 时机不当时进入 unsafe final state，持续启动失败（data-loss）— 无 fix PR。
- [#204283](https://github.com/openclaw/openclaw/issues/204283) 2026.11.7 升级后 `commands.nativeSkills` 启用时 Discord provider 无法完成 client init（静默重启循环）— 无 fix PR。
- [#192524](https://github.com/openclaw/openclaw/issues/192524) 2026.10.10 起拒绝所有经 `auth: "aws-sdk"` 的 scheduled agentTurn — 无 fix PR，model profile 体系（#210863）可能间接解决。
- [#205202](https://github.com/openclaw/openclaw/issues/205202) 2026.11.9→11.10 升级被 candidate Doctor 的 legacy session store 读取错误阻断 — 标记 `clawsweeper:queueable-fix`。

**P2（代表性）**
- [#194662](https://github.com/openclaw/openclaw/issues/194662) 通知唤醒凭空捏造 sender 与电话号码，且捏造线程持续存活（data-loss + 安全审查）。
- [#160494](https://github.com/openclaw/openclaw/issues/160494) cron 绑定 persistent session 在 session rotation 时被 admission 拒绝且反复重入。
- [#196505](https://github.com/openclaw/openclaw/issues/196505) ~864 MiB 记忆语料索引因 worker 容量限制直接中止、不重试。

**观察**：绝大多数高严重度 issue 标签为 `clawsweeper:no-new-fix-pr`，今日仅 #206032、#209230（memory untrusted）等少数已配对修复 PR，修复覆盖速度是当前最大的健康度短板。

## 6. 功能请求与路线图信号

- **Memory provenance 重设计**：[#209164](https://github.com/openclaw/openclaw/issues/209164)（11-30 新开，9 条评论，已触发安全审查）系统性质疑 provenance 机制「一次标记、全文件失效、永不自动恢复」。结合已合并中的 PR #209328，**方向已被维护者接受，下一版本大概率继续演进**。
- **MCP Events 消费**：[#166586](https://github.com/openclaw/openclaw/issues/166586) 请求订阅 MCP server 事件并按事件启动 agent run（对齐 MCP Events draft）— 尚无 PR。
- **WhatsApp progress drafts**：[#189815](https://github.com/openclaw/openclaw/issues/189815) 补齐 WhatsApp 的消息编辑/进度显示，与其他 6 个 channel 对齐 — 无 PR。
- **Model profile 体系**：PR #210863 / #210861 表明 RFC 已接受，是明确的路线图信号，将系统性解决 provider 绑定（#192524）和 usage 展示（#169428）类问题。
- **Voice call 多语言**：[#164965](https://github.com/openclaw/openclaw/issues/164965) classic call 仅支持 en-US — 无 PR。
- **MSTeams SharePoint 动态解析**：[#136271](https://github.com/openclaw/openclaw/issues/136271) 移除硬编码 `sharePointSiteId` — 无 PR，标记 not-repro-on-main。

## 7. 用户反馈摘要

**真实痛点**：
- **升级即惊魂**：多个高评论 issue（#203442、#205202、#183479）表明 npm 升级路径中 Doctor / 迁移 / 包恢复环节是用户最反复踩坑的地方；有用户状态库达 1.3 GiB、5 个 agent 库 schema 38，升级失败的善后成本极高。
- **运维工具不可信**：`gateway stop` 失败（#191944）、`restart` 误报失败却 exit 0 且 60s 预算硬编码（#161158）、`doctor --fix` 修不了自己发现的问题（#190307、#189206）——「工具链自己就是故障源」是反复出现的情绪。
- **成本焦虑**：#143017 用户实测 21.3M cache-write tokens 被前缀重写浪费；#130257 子任务 $14 开销无法归因。重度用户对 token 可观测性要求在提高。
- **静默失败最伤信任**：cron 不触发且无日志（#139215）、Discord 不连接只有重启循环（#204283）、「⚠️ Exec failed」不给原因（#120385）——用户明确表示静默失败比崩溃更难接受。

**满意点**：issue 报告普遍附详细环境与复现数据，多个 issue 由维护流程（ClawSweeper）闭环关闭（#186981、#164533 等），`clawsweeper:queueable-fix` / `fix-shape-clear` 标签体系运转正常，说明响应流程在起作用，只是吞吐不足。

## 8. 待处理积压（建议维护者关注）

- **#150635**（33 评论，data-loss）记忆晋升机制失效，9 月开至今仍 needs-product-decision，与多个记忆类 issue 同根。
- **#112638**（15 评论）`session.maintenance` enforce 模式实际无上限，thread/channel 条目豁免回收 — 7 月开至今，存储无限增长的根因之一。
- **#143017 / #143973**（前者 OPEN 21 评论）prompt-cache 浪费与 base64 转录膨胀（1.3% 事件占 80% 存储）——成本与存储双重影响，均已长期挂起。
- **#190307**（16 评论，P1，platinum）agent degraded 无可操作修复路径，11 月开至今。
- **#161158**（13 评论）`gateway restart` 硬编码 60s 预算 + exit code 错误 — 修复成本可能低但拖了近 3 个月。
- **PR 侧**：#198092（11-13 开）、#195292（11-08 开）、#203513（11-22 开）等多个 `waiting on maintainer` 的社区贡献长期待审，建议优先评审以维持贡献者留存。

---

**结论**：OpenClaw 处于「高产出、高需求」阶段，v2026.12.1 的大体量发布证明工程能力充足；核心风险在于高严重度 issue 的修复 PR 配对率偏低（尤其升级/恢复路径与 Gateway 运维），建议下一迭代优先收敛 P1 积压并加速 #210598、#206376、#209328 等已在途修复的落地。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告

**日期：2026-12-03 | 对比对象：OpenClaw vs Hermes Agent**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**重度自托管运维阶段**：核心用户群从尝鲜者转变为长期运行、多 agent、大状态库（>1 GiB）的运维者，对升级路径、状态一致性、成本可观测性的要求急剧提升。两大头部项目（OpenClaw、Hermes Agent）均维持日均 500 条 issue / 500 条 PR 更新的超高频节奏，但共同面临「高产出 vs 高积压」的吞吐压力。**记忆体系的可信度与持久性**（provenance、retention、compaction）正成为架构级竞争焦点，且均出现触达百条评论级别的深度 RFC 讨论。插件/技能目录生态（MCP、model provider、channel bridge）快速扩张，第三方贡献涌入但审核吞吐成为新瓶颈。

---

## 2. 各项目活跃度对比

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开/活跃 398，关闭 102） | 500（新开/活跃 383，关闭 117） |
| PR 更新（24h） | 500（待合并 294，合并/关闭 206） | 500（待合并 398，合并/关闭 102） |
| Release | v2026.12.1 正式版（3,466 commits / 3,184 PR / 180 contributors）+ beta.4 | v0.23.6 Patch 稳定版（汇拢约 586 PR，12-01 发布） |
| PR 待合并/关闭比 | 1.43 : 1（较好） | 3.9 : 1（积压偏重，多因 plugin-catalog 类涌入） |
| Issue 关闭率 | 20.4% | 23.4% |
| 本期核心主题 | 会话恢复语义、memory provenance、升级路径 | Windows 更新可靠性、state.db 性能、插件生态 |
| 健康度评估 | **活跃度优秀，P1 修复配对率偏低**（`no-new-fix-pr` 大量） | **整体良好，多 profile 状态一致性是集中风险区** |

**关键差异**：OpenClaw 发布体量极大（单版本 3,184 PR）但修复落地滞后于发现速度；Hermes 处于快速收敛的 patch 循环（v0.23.5→v0.23.6 约两周），节奏更轻快，但 PR 审核积压（3.9:1）需要警惕。

---

## 3. OpenClaw 在生态中的定位

- **体量与工程能力**：单迭代 180 位贡献者、3,466 commits，工程吞吐显著高于 Hermes 的单版本规模，是当前生态中迭代体量最大的项目。
- **社区深度**：issue 报告普遍附 source-repro / wire-capture 级数据（如 #143017 实测 21.3M cache-write tokens），并形成了结构化的维护流程（ClawSweeper 标签体系、diamond/platinum 评级），社区工程化成熟度领先。
- **技术路线差异**：OpenClaw 深度投入**记忆分层架构**（short-term → dreaming deep 晋升）与 **Gateway 多 agent 长期运行语义**（access recovery、maintenance lock、admission），目标场景更偏 7×24 多 agent 重度运维。Hermes 则侧重 **Desktop 体验重设计、跨平台安装可靠性（MSIX）与插件目录生态**，产品化分发（Microsoft Store / Cloud / Docker 全渠道）更完善。
- **短板**：运维工具链自身可靠性（gateway stop 失败 #191944、doctor 修不了自己发现的问题 #190307）正在侵蚀重度用户信任——这对以运维者为核心用户群的项目是结构性风险。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **升级/更新路径可靠性** | #203442、#205202（Doctor 失败，1.3 GiB 状态库） | #125437（Windows 半安装态，PR #162731 缓解 257s→17-20s 停机） | 升级不破坏状态库、产品内恢复路径 |
| **记忆 / 会话状态完整性** | #209164 provenance 重设计 + PR #209328 untrusted 标签落地 | #143379 Doc-Chain RFC（109 评论）、#123985 压缩后消息重复 | compaction/压缩后溯源与完整性 |
| **静默失败问题** | #139215 cron 无日志、#204283 Discord 重启循环 | #146428 cron 静默卡死、#148389 worker 挂起 | 失败必须可观测、可归因 |
| **Gateway/状态层性能** | #210751 跳过全 fleet 元数据扫描 | #162980 覆盖索引修复 50-70% 空载 CPU 燃烧 | 资源受限环境下的轻量运行 |
| **多 profile / 多 agent 路由** | #126360 AgentSelectionRequiredError、#192524 provider 绑定 | #143333 rename 搁浅会话、#146428 多 profile cron | 多路复用下的状态一致性 |
| **成本可观测性** | #143017（21.3M token 前缀重写）、#130257 | 覆盖索引等间接优化 | token 开销归因与控制 |
| **MCP 生态接入** | #166586 请求 MCP Events 订阅 | #64890 run 元数据传播 + 插件目录扩张 | MCP 工具可靠性、审计与溯源 |

**结论**：两大项目痛点高度同构——这不是巧合，而是该品类进入「长期运行生产化阶段」的共性需求信号。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 记忆分层/可信度、多 agent access 语义、安全恢复 | Desktop UX 重设计、Workbench 模式、channel 桥（Telegram/WhatsApp/XMPP） |
| 目标用户 | 重度自托管运维者（大状态库、多 agent、7×24） | 更宽谱系：含桌面端用户与资源受限小型服务器用户 |
| 架构重点 | Gateway 长期运行内核 + model profile 体系（RFC 已接受） | state.db 性能层 + 插件目录 + 统一 slash-command 契约 |
| 分发渠道 | CLI/npm 为主（AppImage 存在 Wayland P0） | CLI + MSIX/Microsoft Store + Docker + Cloud 全渠道 |
| 生态策略 | 内核收敛、维护流程自动化（ClawSweeper） | 插件目录开放扩张（模型/技能/平台第三方 PR 规则化提交） |

---

## 6. 社区热度与成熟度分层

- **快速迭代期**：Hermes Agent——v0.23.x patch 循环约两周一次，PR 待合并 398 条且 plugin-catalog 类占比高，处于功能面扩张 + 分发渠道铺开的成长期；活跃 issue 中 RFC（#143379，109 评论）带动深度社区参与。
- **大体量产出 + 质量巩固临界点**：OpenClaw——3,184 PR 单版本落地证明工程能力，但 P1 修复配对率低（多数高严重度 issue 标 `no-new-fix-pr`），3 个月以上的老 issue（#161158、#112638）和 `waiting on maintainer` 的社区 PR（#198092 等）显示**已从纯增长期转入需要质量收敛的阶段**。
- 共同信号：issue 关闭率均在 20% 出头，单纯堆人力无法解决，两个项目都在向自动化维护流程（ClawSweeper / 插件审核规则）演化。

---

## 7. 值得关注的趋势信号

1. **「静默失败」成为信任头号杀手**：两个项目用户都明确表达“宁要崩溃不要无声卡死”。对智能体开发者：**可观测性与失败归因（cron 触发日志、Exec failed 的原因链）应作为一等公民设计，而非事后补丁。**
2. **记忆 provenance 成为架构分水岭**：OpenClaw 已将 untrusted 标签落地为 PR，Hermes 有 109 评论的 Doc-Chain RFC。未来 1-2 个版本内，**记忆的来源可信度与 compaction 后完整性将从功能项变为竞争力基线**。
3. **状态库即资产，升级即高危操作**：1.3 GiB 状态库 + 多 agent schema 迁移失败是两项目共同的 P1 来源。**「升级不丢状态」应被视为该品类的合规级要求**（备份、staged 迁移、产品内恢复）。
4. **多 profile / 多 agent 复用是稳定性雷区也是必争之地**：单 agent 场景已基本可用，多路复用下的路由、密钥、会话隔离问题集中爆发——这是下一个差异化战场（OpenClaw 的 model profile RFC、Hermes 的命令注册表均为此铺路）。
5. **成本与资源可观测性要求升级**：从 token 级（21.3M cache-write 浪费）到系统级（空载 50-70% CPU），重度用户开始用生产级 SRE 标准审视个人智能体——**轻量模式与开销归因工具是明确的未满足需求**。
6. **插件目录生态的审核吞吐将决定开放策略成败**：Hermes 的 catalog PR 占待合并积压相当比例，说明开放生态繁荣与审核瓶颈是一体两面；OpenClaw 的自动化标签维护流程提供了另一条路径的参考。

---

**总结**：生态整体处于「生产化爬坡期」，工程吞吐均非瓶颈，**修复吞吐、升级安全性与记忆可信度**是决定未来 6 个月格局的三个关键变量。对开发者的最优先建议：把「失败可观测、状态可迁移、记忆可溯源」纳入架构第一性设计。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-03 | 数据来源：github.com/NousResearch/hermes-agent**

---

## 1. 今日速览

Hermes Agent 今日保持极高活跃度：过去 24 小时 Issues 更新达 500 条（新开/活跃 383，关闭 117），PR 更新 500 条（待合并 398，已合并/关闭 102），属于典型的冲刺期节奏。昨日发布的 **v0.23.6** 稳定补丁版本将 v0.23.5 以来约 586 个 PR 的成果打包落地。社区焦点集中在三方面：**Windows 更新/安装可靠性**、**gateway 状态层性能（state.db 锁与读放大）**、以及**插件目录生态的快速扩张**（大量第三方 plugin-catalog PR 涌入）。总体项目健康度良好，但多 profile / 多路复用场景下的状态一致性缺陷仍是最集中的风险区。

---

## 2. 版本发布

### v0.23.6（2026-12-01）
- **性质**：Patch 稳定版，汇总自 v0.23.5 以来合并的 **约 586 个 PR**。
- **覆盖范围**：GitHub Release（CLI 与安装器）、Microsoft Store 应用、Docker、Hermes Cloud 全渠道同步。
- **注意事项**：完整精选 changelog 将随 v0.24.0 发布，本次为快速稳定收敛。
- **迁移提示**：结合近期 Issues 观察，`hermes update` 在 Windows/非默认 profile 下存在 staged venv 重建问题（见第 5 节 #134469、#56717），建议升级后验证插件依赖完整性。
- 链接：https://github.com/NousResearch/hermes-agent/releases

---

## 3. 项目进展

今日 102 个 PR 合并/关闭，重点方向：

**Desktop 重设计快速迭代**
- [#162983](https://github.com/NousResearch/hermes-agent/pull/162983)（OPEN）：Desktop 重设计的 fast-follow——Workbench 模式整合（Simple/Dev mode）、256 个 agent orbs、侧边栏与 gateway 修复。
- [#162976](https://github.com/NouResearch/hermes-agent/pull/162976)：新版侧边栏显示运行中会话指示器（spinner + arc 边框）。

**Windows 更新体验（P3 特性）**
- [#162731](https://github.com/NousResearch/hermes-agent/pull/162731)：MSIX 更新改为**先暂存再停止 Hermes**，停机时间从 **257 秒降至 17-20 秒**——直接回应 #125437 报告的 Windows 更新痛点，是本周最有价值的工程投入之一。

**状态层性能优化**
- [#162980](https://github.com/NouResearch/hermes-agent/pull/162980)（P2）：用覆盖索引服务 `gateway.local_policy.v1` 的 target 查找与启动扫描，避免解析几十 KB 的 JSON blob——正面解决 #160281/#151485 报告的空载 CPU 燃烧问题。

**配置正确性**
- [#162598](https://github.com/NouResearch/hermes-agent/pull/162598)：`--ignore-user-config` 现在贯穿所有 config loader（修复共享 loader 仍读取 `~/.hermes/config.yaml` 的泄漏）。
- [#162957](https://github.com/NouResearch/hermes-agent/pull/162957)：修复 `hermes plugins validate` 对 memory-provider 插件的误报。

**插件生态**：目录持续扩容，今日活跃的 catalog PR 包括 Stav 模型提供商（#162557）、QuantSet 金融技能（#160578）、XMPP 平台（#160565）、Model Forge v2（#160305）、Treg 工具聚合（#159345）等。

> 注：#162976/#162980 链接中仓库路径存在拼写误差，正确仓库为 NousResearch/hermes-agent。

---

## 4. 社区热点

| 议题 | 热度 | 诉求分析 |
|---|---|---|
| [#143379](https://github.com/NouResearch/hermes-agent/issues/143379) RFC: Doc-Chain Substrate's Network | **109 评论** | 长线架构 RFC：要求压缩（compaction）后持久记录保留溯源、agent 重读而非让用户重复。与多个 session-state bug 同根，反映社区对**会话记忆完整性**的强烈关切。 |
| [#125437](https://github.com/NouResearch/hermes-agent/issues/125437) Windows 更新失败痛簇 | 23 评论，本周 15 个 Discord 线程 | P1 级：更新失败留下半安装状态、裸错误、无产品内恢复路径，修复全靠手打命令。**与 #162731 的 MSIX 暂存方案直接对应，关注度高。** |
| [#123985](https://github.com/NouResearch/hermes-agent/issues/123985) 压缩后消息重复渲染 | 19 评论 | Desktop 在 in-place compaction 后将最早消息渲染两次，**非客户端缓存问题，数据库中即存在重复行**——状态层 bug。 |
| [#21587](https://github.com/NouResearch/hermes-agent/issues/21587) Telegram 新 bot 能力特性请求 | 13 评论，5 👍 | 跟进 Telegram 2026-05 AI bot 大更新（Guest Bots、Bot-to-Bot、贴纸），多 agent 协作场景需求。 |
| [#146428](https://github.com/NouResearch/hermes-agent/issues/146428) cron 静默永久卡死 | 13 评论 | 多路复用 profile 下 `UnscopedSecretError` 导致 cron run **无声卡死**，比同类问题（#137080 等）更严重。 |

---

## 5. Bug 与稳定性（按严重度）

**P1**
- [#149057](https://github.com/NouResearch/hermes-agent/issues/149057) [OPEN]：`context_compression_timeout` 自动重置后链式校验只走 `compression` 边界、不认 `session_reset`，长生命周期 bot 聊天被搁浅。**暂无明确 fix PR。**
- [#156978](https://github.com/NouResearch/hermes-agent/issues/156978) [CLOSED]：gateway 路由全量重写持锁 20-35 秒 + GIL 争用——**已关闭，推测已修复**。
- [#134469](https://github.com/NouResearch/hermes-agent/issues/134469) [CLOSED]：`hermes update` 重建 staged venv 丢失插件依赖、静默失败——**已关闭**，是本次 v0.23.6 应重点验证的修复。
- [#157356](https://github.com/NouResearch/hermes-agent/issues/157356) [CLOSED]：Windows 下 bundled Git 的 whoami 导致 `service_identity_unverified` 启动失败——已关闭。
- [#160281](https://github.com/NouResearch/hermes-agent/issues/160281) [CLOSED]：空载 gateway 燃烧 50-70% CPU / 110MB/s 读——已关闭，配合 PR #162980 持续优化。

**P2（代表性）**
- [#89412](https://github.com/NouResearch/hermes-agent/issues/89412)：MCP OAuth 只在被 401 挑战时触发，Google Gmail MCP 这类不主动挑战的服务永远无法登录（14 评论，长期未解）。
- [#73700](https://github.com/NouResearch/hermes-agent/issues/73700)：WhatsApp Baileys bridge 因 stale WA Web 版本配对失败 HTTP 405（上游依赖问题）。
- [#156504](https://github.com/NouResearch/hermes-agent/issues/156504)：Telegram 语音收发在 stale 池化连接上全部超时（3 次重试均超时）。
- [#143333](https://github.com/NouResearch/hermes-agent/issues/143333)：`hermes profile rename` 搁浅所有本地会话，`migrate-identity` 也无法修复。
- [#150690](https://github.com/NouResearch/hermes-agent/issues/150690)：v0.22.6 起回归，Group Chat 在非创建 profile 视图中从侧边栏消失（回归已定位到 `6ed94e3f6d`）。
- [#148389](https://github.com/NouResearch/hermes-agent/issues/148389)：Windows kanban worker 启动即挂起，零模型请求。

---

## 6. 功能请求与路线图信号

结合已有 PR 判断纳入下一版本可能性：

- **统一 slash-command 注册表**（[#96692](https://github.com/NouResearch/hermes-agent/issues/96692)，needs-decision）：跨所有 Hermes 表面一个版本化命令目录 + 统一调用契约。Desktop/TUI 重设计进行中，正是落地窗口。
- **项目级 memory 过滤**（[#33638](https://github.com/NouResearch/hermes-agent/issues/33638)）：MEMORY.md 按 cwd/项目注入，配合 memory-tidy、hermes-dreaming 等目录插件，记忆方向生态活跃，大概率纳入。
- **MCP run 元数据传播**（[#64890](https://github.com/NouResearch/hermes-agent/issues/64890)）：让 tools/call 可关联具体 run/终端用户，MCP 插件目录扩张（Treg 4200+ 工具、QuantSet）会推高优先级。
- **浏览器 profile/cookies 导入**（[#91057](https://github.com/NouResearch/hermes-agent/issues/91057)）：桌面浏览器认证工作流需求，暂无对应 PR。
- **Telegram 新能力**（#21587）：多 agent 场景强需求，5 👍。
- **密钥架构**（[#107700](https://github.com/NouResearch/hermes-agent/issues/107700)）：已收敛到 broker 中立的 authority 契约决策，属于中期路线图。

---

## 7. 用户反馈摘要

- **更新/安装是最大痛点（尤其 Windows）**：半安装状态 + 裸错误 + 手打恢复配方（#125437），PR #162731 的 257s→17-20s 停机改进是用户期待已久的方向。
- **多 profile / 多路复用是稳定性雷区**：rename 搁浅会话（#143333）、cron 卡死（#146428）、cron ticker 挤占 Discord 心跳（#138105）均与多 profile 相关。
- **资源受限用户抱怨 gateway 性能**：11 profile 下 dashboard 烧 1+ 核（#151485）、空载 50-70% CPU + 110MB/s 读（#160281）、dashboard 内存回归 300-400MB 导致同机 ASR 任务失败（#58694）——用户在共享小型服务器上跑 Hermes，轻量模式诉求强烈。
- **社区对架构 RFC 参与度高**：#143379 的 109 条评论显示核心用户深度参与设计讨论，项目社区质量优秀。
- **平台桥接**：WhatsApp/Telegram 桥的消息可靠性问题是海外用户高频反馈。
- **插件生态繁荣**：大量 plugin-catalog owner PR 按规则（rule 4/5）规范提交，说明插件审核流程运转顺畅。

---

## 8. 待处理积压

- [#89412](https://github.com/NouResearch/hermes-agent/issues/89412)（2026-08-18 开，P2）：MCP OAuth 流不触发，14 评论，长期无 fix——高价值，阻碍 Gmail 等 Google MCP 集成。
- [#125437](https://github.com/NouResearch/hermes-agent/issues/125437)（P1，2026-09-27）：Windows 更新失败无恢复路径。**部分缓解中（PR #162731），但“产品内恢复”路径仍缺**。
- [#73700](https://github.com/NouResearch/hermes-agent/issues/73700)（cause/upstream）：WhatsApp bridge 405，需上游 Baileys 处理，建议跟踪并考虑 workaround。
- [#96692](https://github.com/NouResearch/hermes-agent/issues/96692)：needs-decision 状态 3 个月+，命令契约决策待推进。
- [#93592](https://github.com/NouResearch/hermes-agent/issues/93592)（needs-repro）：auxiliary fallback_chain 不生效——静默失败类 bug，建议补充复现指引。
- [#148389](https://github.com/NouResearch/hermes-agent/issues/148389)：Windows kanban worker 挂起，1 个月无响应。
- PR 积压提示：398 个待合并 PR 中 plugin-catalog 类占相当比例，建议社区维护者关注审核吞吐，避免目录 PR 堆积。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*