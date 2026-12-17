# OpenClaw 生态日报 2026-12-17

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-17 01:24 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-17

---

## 1. 今日速览

OpenClaw 今日保持高强度活跃：过去 24 小时共 500 条 Issue 更新（新开/活跃 247，关闭 253）与 500 条 PR 更新（待合并 260，合并/关闭 240），Issue 净关闭为正，说明维护者清积压速度略快于新增速度。**连发 2 个新版本**（v2026.12.13 正式版 + v2026.12.15-beta.2），版本节奏密集。PR 队列仍偏重（260 个待合并），其中多个 P1/P2 修复已标记 "ready for maintainer look"。整体项目健康度：**活跃且收敛中**，但 Gateway 稳定性（内存、启动、更新流程）是持续性主题。

---

## 2. 版本发布

### v2026.12.13（正式版，大版本）
- 规模：**162 commits · 121 PRs · 49 位贡献者**
- 详见 [Release Notes](https://docs.openclaw.ai/releases/20)
- 迁移提示：因合并 121 个 PR，涉及 Gateway、session-state 等兼容性变更，自托管用户升级前建议备份 SQLite 状态库（结合下文 #211218 升级后 schema 缺列问题）。

### v2026.12.15-beta.2（Beta）
- Highlights：
  - 投递检查仍在重试时，OpenClaw 会等待结果而不是发送第二份回复副本（#201525，感谢 @etzelm）
  - 在命名会话中运行的定时任务，现在会把结果和失败告警发送回创建任务的聊天
- 面向 Beta 用户，重点修复投递去重与 cron 结果回送。

---

## 3. 项目进展

今日 PR 活动集中在稳定性、会话状态与 UI 体验：

**合并/关闭的关键修复：**
- [#224501](https://github.com/openclaw/openclaw/pull/224501) `fix(reset)` — **P1 数据丢失修复**：config-only reset 在配置路径错误时会误删 workspace 文件和数据库，现在会阻止（关联 #224443）
- [#225392](https://github.com/openclaw/openclaw/pull/225392) `fix(chat)` — WebChat 消息排队乱序修复，除非选择 Steer，否则保持指令顺序
- [#224933](https://github.com/openclaw/openclaw/pull/224933) `fix(ui)` — 长对话滚动时位置跳动修复
- [#225125](https://github.com/openclaw/openclaw/pull/225125) `fix(ui)` — Browser 新标签页在 Chat 侧栏不可见的问题
- [#224393](https://github.com/openclaw/openclaw/pull/224393) — 停止发布 status-only 更新兼容文件（安装条目超限 181 条的根因）

**待合并的重要方向：**
- [#223597](https://github.com/openclaw/openclaw/pull/223597) — 轨迹捕获不再阻塞其他会话保存（SQLite 写竞争大幅缓解）
- [#225374](https://github.com/openclaw/openclaw/pull/225374) — lean Gateway 延迟加载未使用的模型目录（降低启动开销）
- [#225448](https://github.com/openclaw/openclaw/pull/225448) — 沙箱 partial cleanup 增加超时边界，防止失败 turn 无限阻塞
- [#225444](https://github.com/openclaw/openclaw/pull/225444) — 模型工具支持变化时自动退役过期的 tool pin

项目整体推进评估：今日新增 PR 覆盖 agents、gateway、web-ui、CLI、extensions（voyage/lmstudio/codex/claude-cli）等全栈面，正朝“降低启动/内存开销 + 修复会话状态边缘 case”方向系统性收敛。

---

## 4. 社区热点（评论最多的 Issues）

1. [#164294](https://github.com/openclaw/openclaw/issues/164294)（47 评论）— Gateway 状态库 WAL 自动 checkpoint 从未完成，被进程内 reader 永久阻塞（17091 帧 vs 866 checkpointed）。**长期未修复，影响 SQLite 磁盘增长**。
2. [#191944](https://github.com/openclaw/openclaw/issues/191944)（41 评论）— macOS 上 `gateway stop` / `--force` 均失败："Process ancestry could not be fully inspected"。
3. [#150635](https://github.com/openclaw/openclaw/issues/150635)（36 评论，🦞 diamond lobster）— 短期记忆夜间驱逐被 recall 的条目，导致 dreaming deep 阶段永远无法晋升。已有 linked PR。
4. [#192547](https://github.com/openclaw/openclaw/issues/192547)（33 评论，今日仍在更新）— ARM64 1 GiB 内存限制下 Gateway 就绪后首次模型响应前 OOM。
5. [#181662](https://github.com/openclaw/openclaw/issues/181662)（23 评论）— npm update 期间 Gateway 停机 ~19 分钟且每次发布递增。

**诉求共性**：自托管 Gateway 的**生命周期稳定性**（启动、更新、停止、checkpoint、内存）是社区最痛的区域，远多于功能类讨论。

---

## 5. Bug 与稳定性（按严重程度）

| 级别 | Issue | 摘要 | Fix PR |
|---|---|---|---|
| P0 | [#169844](https://github.com/openclaw/openclaw/issues/169844) | Windows Control UI Gateway 更新卡在 "Activating"，Scheduled Task 被禁用，Gateway 停机且包未更新 | 无（no-new-fix-pr） |
| P1 | [#219387](https://github.com/openclaw/openclaw/issues/219387)（今日更新） | 2026.12.10 lean profile：后台 usage-refresh 失败替换共享 worker host，导致无关 turn 失败 "database connection was lost" | 待确认 |
| P1 | [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载在主线程重复拷贝全部依赖（2.5–11.7 s 停顿）；与 PR #181784（content-addressed store）方向吻合 | 相关 PR 开放中 |
| P1 | [#179698](https://github.com/openclaw/openclaw/issues/179698) | 2026.10.1 起 cron 历史被 usageFamilySessionIds pin 住，maxDiskBytes 无法回收 | 无 |
| P1 | [#211218](https://github.com/openclaw/openclaw/issues/211218) | 升级 2026.12.1 后 GitHub 发布失败：缺 `verified_email_json` 列（升级 schema 迁移缺失） | 无 |
| P2 | [#182369](https://github.com/openclaw/openclaw/issues/182369) | Gateway RSS 以 ~0.1 GiB/h 堆外增长，内部监控不触发 | 无 |
| P2 | [#197374](https://github.com/openclaw/openclaw/issues/197374) | 长会话 compaction 被 120s idle timeout 静默截断 | 无 |

---

## 6. 功能请求与路线图信号

可能近期落地的（已有 linked PR / ready for maintainer look）：
- **Memory 检索增强**：[#170997](https://github.com/openclaw/openclaw/issues/170997) CJK bigram tokenizer、[#182143](https://github.com/openclaw/openclaw/issues/182143) sqlite-vec KNN 距离重算性能 — 均有 PR 开放
- **本地模型支持**：[#197572](https://github.com/openclaw/openclaw/pull/197572) Rapid-MLX 本地 chat + memory embedding（XL，依赖变更）
- **Personal agent 自动化自治**：[#225290](https://github.com/openclaw/openclaw/pull/225290) agent 可启动/查询自己的 automation

处于产品决策阶段（信号较强但未排期）：
- [#138990](https://github.com/openclaw/openclaw/issues/138990) 前台 WebChat 运行的强制 checkpoint 与有界 yield
- [#59149](https://github.com/openclaw/openclaw/issues/59149) per-agent agentToAgent / 会话可见性作用域（安全相关，2👍）
- [#167341](https://github.com/openclaw/openclaw/issues/167341) 运营者可自定义模型请求失败的用户文案（本地化诉求明显）

---

## 7. 用户反馈摘要

- **真实痛点**：自托管（systemd/Windows Scheduled Task/Podman）用户反复报告**升级路径不可靠**——停机时长递增、Windows 更新卡死、macOS 误报 EACCES（[#191855](https://github.com/openclaw/openclaw/issues/191855)）、升级后 schema 缺列。这是口碑风险最高的区域。
- **重度单用户部署**场景（50+ cron、多 agent、浏览器自动化）暴露内存泄漏与子进程清理问题（[#165663](https://github.com/openclaw/openclaw/issues/165663)），说明核心用户已将 OpenClaw 当作长期驻留的个人助理运行。
- **满意点**：投递失败分类文案（优于泄漏原始 provider 错误）、Active Memory 两车道架构、CLI 安装方式多样；国际化/中文用户对 CJK 检索、非英语语音通话（[#164965](https://github.com/openclaw/openclaw/issues/164965)）有明确需求。
- **治理信号**：多个 issue 被 stale 标记后仍有实质讨论，clawsweeper 机器人 triage 标签体系运转正常，但 `needs-maintainer-review` / `needs-product-decision` 积压量大。

---

## 8. 待处理积压（提醒维护者关注）

- **[#164294](https://github.com/openclaw/openclaw/issues/164294)**（47 评论，10 月至今）— WAL checkpoint 从未完成，影响所有长期运行实例的磁盘与健康度，建议优先修复。
- **[#169844](https://github.com/openclaw/openclaw/issues/169844)**（P0，10 月至今）— Windows 更新流程会留下停机 + 任务禁用状态，属发布阻断级体验。
- **[#181662](https://github.com/openclaw/openclaw/issues/181662) / [#182369](https://github.com/openclaw/openclaw/issues/182369)** — 更新停机时间递增与堆外内存泄漏，均已 source-repro 但无 fix PR。
- **PR 积压**：260 个待合并 PR 中多个标记 👀 ready for maintainer look（如 #225374、#224873、#223974、#224501），维护者 review 吞吐是当前最大瓶颈。
- **决策类积压**：`needs-product-decision` 标签的 issue 数量显著，建议定期批量 triage 防止社区流失。

---

*数据来源：GitHub（openclaw/openclaw），统计窗口截至 2026-12-17。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析 · 2026-12-17

## 1. 生态全景

个人 AI 助手类开源项目已进入「重度日常使用」阶段——社区反馈不再是尝鲜性功能提问，而是 7×24 长期驻留运行暴露的生命周期问题（升级、内存、状态一致性）。多端同步（CLI/Desktop/移动/IM 接入）成为标配需求，安全议题（RBAC、prompt injection、多用户隔离）从边缘走向主线。记忆系统（compaction、检索、驱逐策略）是所有项目的核心技术资产与最大 bug 来源。总体生态处于**高活跃、快速迭代、质量收敛并行**的阶段。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开 247 / 关闭 253，净收敛） | 433（新开 398 / 关闭 35，积压增长） |
| PR 更新（24h） | 500（合并/关闭 240，待合并 260） | 500（合并 117，待合并 383） |
| Issue 净趋势 | ✅ 负增长，清积压速度 > 新增 | ⚠️ 正增长，新报 > 修复 |
| Release | 2 个（v2026.12.13 正式：162 commits / 121 PRs / 49 贡献者 + beta.2） | 4 个（v1.0.5 聚合 358 PRs、v1.0.6、2 canary） |
| 版本策略 | 密集正式版 + beta 双轨 | v1.0.x 补丁 + canary 高频流水线 |
| 健康度 | **活跃且收敛中**，维护吞吐是瓶颈 | **高活跃但扩张型**，回归速度快于修复 |
| 核心风险 | Gateway 生命周期稳定性（P0 Windows 更新卡死） | Desktop 重设计回归 + 移动语音链路断裂 |

**注**：两项目 issue/PR 更新量均已触顶（500 条）说明统计窗口饱和，实际活跃度可能更高；差异主要体现在**净关闭方向**——OpenClaw 在收敛，Hermes 在扩张。

## 3. OpenClaw 在生态中的定位

**优势：**
- **维护响应质量**：Issue 净关闭为正、P1 数据丢失修复（#224501 config reset 误删 workspace）当日即落地，清积压速度优于 Hermes（35/433 关闭率 vs OpenClaw >100%）。
- **稳定性工程系统化**：多个方向性 PR 同时收敛同类问题（SQLite 写竞争 #223597、启动开销 #225374、沙箱清理超时 #225448），显示对根因的体系化治理，而非逐 case 打补丁。
- **记忆架构先进性**：Active Memory 两车道架构 + dreaming deep 晋升机制被用户列为满意点；CJK bigram、sqlite-vec KNN 等 PR 显示本地检索栈深度投入。

**技术路线差异：**
- OpenClaw 以**自托管 Gateway 为核心**，痛点集中在单实例长期运行的可靠性（WAL checkpoint、OOM、升级停机）；Hermes 以**多端客户端 + Cloud relay**为核心，痛点集中在跨端同步与 UI 回归。
- OpenClaw 的 bug 分布偏底层（SQLite、进程管理、schema 迁移）；Hermes 偏应用层（转录渲染、推送、凭据路由）。

**社区规模对比：** 双方 issue 编号均已进入 20 万级，贡献者规模相当（OpenClaw 单版本 49 位）；OpenClaw 社区讨论更偏运维深度（自托管 systemd/Windows/Podman 全覆盖），Hermes 更偏终端用户体验反馈。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **记忆 compaction / 持久化** | #197374 长会话 compaction 被静默截断；#150635 记忆驱逐阻塞晋升 | #155151 compaction 导致转录重复写入、状态库膨胀 | 记忆压缩是一致性 bug 的共同重灾区 |
| **升级 / 生命周期可靠性** | #169844（P0）、#181662 停机 19min 递增、#211218 schema 缺列 | #144754 launchd 重启义务死锁、#161484 worker 准入失败 | 自托管用户信任成本最高的共同短板 |
| **权限 / 安全边界** | #59149 per-agent A2A 作用域 | #527 RBAC 分级、#21574 prompt injection 劫持案例 + 今日 CodeQL 安全簇 | 从功能诉求升级为安全刚需 |
| **自动化 agent 自治** | #225290 agent 启动自己的 automation；命名会话 cron 结果回送 | #158538 主动性设计（自动创建任务+审批卡片） | 「个人助理主动做事」是共同产品北极星 |
| **跨会话/跨端状态一致** | session-state 兼容性变更（v2026.12.13 迁移提示） | #62780 canonical session、多客户端 pin 互相覆盖 | 多端并行使用已成主流模式 |
| **本地/低资源部署** | #192547 ARM64 1GiB OOM、Rapid-MLX 本地模型 PR | #53347 32K context 放宽（16GB Ollama 用户） | 本地模型用户群体在两生态均明确存在 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 产品重心 | 自托管个人助理 Gateway（单体长期驻留） | 多端客户端矩阵（CLI/Desktop/移动/Store/Cloud） |
| 目标用户 | 重度自托管运维用户（50+ cron、多 agent、浏览器自动化） | 消费级 + Cloud 用户，移动/语音场景占比高 |
| 分发方式 | CLI 多样安装 + 自托管 | pip / DMG / Microsoft Store / Docker / Hermes Cloud 全渠道 |
| 架构关键差异 | SQLite 状态库 + 沙箱 + 插件 extensions 体系 | relay 推送网关 + 插件目录（凭据 secret scope 治理） |
| 当前战略重心 | 降低启动/内存开销、修复边缘 case（**质量巩固期**） | Desktop 重设计打磨 + 安全加固（**扩张后的回归偿还期**） |
| 独有投入 | 记忆两车道 + dreaming 晋升、轨迹捕获、模型目录懒加载 | GPT-Live 语音通话、跨平台会话续接、proactive 愿景 |

## 6. 社区热度与成熟度

- **OpenClaw —— 质量巩固阶段**：Issue 净关闭为正、正式版节奏密集但以修复为主，`needs-maintainer-review` PR 积压（260 个待合并，多个 ready for look）是主要瓶颈。P0（Windows 更新卡死）与长期未修的 #164294（WAL checkpoint，47 评论）提示**稳定性债务仍重**。
- **Hermes Agent —— 快速迭代 + 回归偿还并行**：v1.0.5 聚合 358 PR 显示吞吐极大，但 Issue 关闭率仅 8%（35/433），Desktop 重设计（#163051 tracker）和移动链路（Android 语音不走 STT、iOS handoff 失败）产生真实用户流失风险；CodeQL 安全簇需尽快合并。v1.1.0 筹备中，功能扩张仍将快于修复。
- **分层判断**：两者均属第一梯队（活跃度饱和统计上限）；OpenClaw 偏「工程治理成熟」，Hermes 偏「产品面覆盖广但质量追赶中」。

## 7. 值得关注的趋势信号

1. **“长期驻留可靠性”是下一个竞争壁垒**：用户已把个人 agent 当 7×24 服务跑，升级停机、内存泄漏、WAL 膨胀直接决定口碑。对开发者的启示：生命周期测试（升级路径、空闲资源、状态库健康）应进入 CI。
2. **安全从合规走向实战驱动**：prompt injection 真实劫持案例（Hermes #21574）+ CodeQL 修复簇 + RBAC 长期积压，预示 **per-user 隔离与凭据作用域治理**将成为 agent 平台的必答题。
3. **多端并行使用是既成事实**：4 浏览器 + 3 Desktop 并用的报告说明 canonical session / 冲突解决（如 pin 状态被旧客户端覆盖）是刚需架构，不是锦上添花。
4. **Proactive（主动性）是共同产品北极星**：OpenClaw 的 agent 自管 automation 与 Hermes 核心维护者的审批卡片设计指向同一形态——**自动规划 + 人类审批门**。审批 UI/权限粒度将是落地关键。
5. **本地与低资源部署需求真实存在**：ARM64 1GiB、16GB Ollama、CJK 检索、非英语语音——本地化/低配用户是被主流叙事低估的稳定增量群体，国际化能力（含中文）直接影响生态扩张。
6. **治理透明度成为社区留存变量**：Hermes 逐条核对 main 分支、保留贡献者署名的做法获得好评；OpenClaw 的 `needs-product-decision` 积压是反面提醒——**决策积压比 bug 积压更伤社区**。

---

*数据窗口：2026-12-17，来源为各项目 GitHub 日报。活跃度统计达上限（500 条/日）的项目，横向绝对值比较需谨慎，趋势方向性结论更可靠。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 · 2026-12-17

## 1. 今日速览

Hermes Agent 今日保持高活跃度：过去 24 小时 Issues 更新 433 条（新开/活跃 398，关闭 35），PR 更新 500 条（待合并 383，已合并/关闭 117），并在 12 月 16 日密集发布了 4 个版本（v1.0.5、v1.0.6 及两个 canary 构建）。项目当前处于 v1.0.x 收尾阶段，v1.0.5 一次性聚合了 358 个 PR，显示合并吞吐量极大、迭代节奏极快。整体健康度良好，但 Desktop 重设计后的回归问题（会话/转录相关）和移动端语音链路问题构成当前主要压力点。Issue 关闭率（35/433）偏低，反映新报告速度仍快于修复速度，积压呈增长趋势。

## 2. 版本发布

- **[v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.6)**：修复 Hermes Cloud 上的移动推送通知问题——配对成功后 Team Gateway 可能未连接推送通知，且重启网关无法恢复。v1.0.6 让 relay 模式下持续保持出站推送可用，并在重启后记住结果。针对移动端用户的可用性关键修复，建议 Cloud 用户尽快升级。
- **[v1.0.5](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.5)**（2026-12-16）：聚合 v1.0.4 以来 358 个 PR 的补丁版本，覆盖 CLI、桌面应用、Microsoft Store、Docker 与 Hermes Cloud。官方说明完整 curated notes 将在 v1.1.0 发布——预示 v1.1.0 已在筹备中。
- **[canary.20261216T232433Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261216T232433Z-v1.0.6)** 与 **[canary.20261216T064443Z-v1.0.4](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261216T064443Z-v1.0.4)**：同日两个 canary 构建（macOS Apple Silicon DMG 等），说明发布流水线在高频运转。

无破坏性变更声明；v1.0.6 建议所有 Hermes Cloud + 移动端用户升级。

## 3. 项目进展

今日 PR 更新 500 条、117 条合并/关闭，其中已关闭的代表性 PR：

- **[#168117](https://github.com/NousResearch/hermes-agent/pull/168117)**（已关闭）：修复 TUI 两客户端并发 `/queue move` 时保存顺序被破坏的问题——会话状态一致性修复。
- **[#169717](https://github.com/NousResearch/hermes-agent/pull/169717)**（已关闭）：Desktop 侧边栏改为只重渲染变化的行，显著降低流式回复期间的 UI 压力，配合 [#171432](https://github.com/NousResearch/hermes-agent/pull/171432)/[#171422](https://github.com/NousResearch/hermes-agent/pull/171422) 的滚动跟随修复，正在系统性解决转录滚动冻结问题。

待合并的重点 PR 展示了近期推进方向：

- **功能**：[#171354](https://github.com/NousResearch/hermes-agent/pull/171354)（从其他助手导入偏好到指定 agent）、[#171421](https://github.com/NousResearch/hermes-agent/pull/171421)（子代理批量任务排队，无需提升并发上限）、[#171301](https://github.com/NousResearch/hermes-agent/pull/171301)（显示聊天实际加载的 memory 并可一键开新聊天）、[#144843](https://github.com/NousResearch/hermes-agent/pull/144843)（Webhook 投递跨重启持久化 + 可查询历史）。
- **安全**：今日出现一簇 CodeQL 驱动的安全修复——[#171417](https://github.com/NousResearch/hermes-agent/pull/171417)（dashboard 迁移响应不再泄露 launcher 异常）、[#171412](https://github.com/NousResearch/hermes-agent/pull/171412)（OAuth 回调页不暴露异常详情）、[#171425](https://github.com/NousResearch/hermes-agent/pull/171425)（拒绝写入 files root 之外的悬空 symlink）、[#171434](https://github.com/NousResearch/hermes-agent/pull/171434)（iframe 预览消息绑定到挂载帧）。
- **工具/插件**：[#171279](https://github.com/NousResearch/hermes-agent/pull/171279)（vision 辅助模型原样接收用户问题）、[#157925](https://github.com/NousResearch/hermes-agent/pull/157925)（kanban goal-mode 合成阻塞归类为 needs_input）、插件目录更新（[#171163](https://github.com/NousResearch/hermes-agent/pull/171163) destructive-gate、[#170738](https://github.com/NousResearch/hermes-agent/pull/170738) adaptlypost 1.41.0、[#171423](https://github.com/NousResearch/hermes-agent/pull/171423) accounts-limits 5.2.0）。

整体评估：项目在安全加固、Desktop UX 打磨、记忆/委派能力三条线上同时推进，配合 4 个版本发布，单日进展显著；预计多数 P3 功能 PR 将进入 v1.1.0。

## 4. 社区热点

评论数最高的 Issues：

1. **[#137924](https://github.com/NousResearch/hermes-agent/issues/137924)**（32 评论）：Google Workspace token 的插件凭据路由问题。核心诉求：catalog rule 11 要求插件凭据必须走 Hermes 的 `agent.secret_scope.get_secret`，禁止直接读 `.env`，但 Google Workspace OAuth 流程尚无文档化的合规路径。涉及平台架构治理与开发者体验。
2. **[#158538](https://github.com/NousResearch/hermes-agent/issues/158538)**（30 评论）：由 @teknium1 提出的 **Proactive 主动性设计**——当用户提到航班/会议/截止日期时 Hermes 自动创建任务，并以审批卡片确认。这是产品愿景级讨论，与 #62780 跨平台会话共同构成“个人 AI 助理”路线图信号。
3. **[#11911](https://github.com/NousResearch/hermes-agent/issues/11911)**（25 评论，18 👍）：官方移动 App（iOS/Android）+ 语音通话需求，长期高热度。结合今日 #171166/#171167 两个移动端 bug，移动语音链路正被大量真实使用检验。
4. **[#527](https://github.com/NousResearch/hermes-agent/issues/527)**（23 评论，17 👍）：网关权限分级（Owner/Admin/User/Guest）RBAC——多用户 messenger 场景下的安全边界诉求。
5. **[#163051](https://github.com/NousResearch/hermes-agent/issues/163051)**（19 评论）：Desktop 重设计（#152168 合并后成为默认）的 bug/回归跟踪器，是当前最集中的反馈焦点。
6. **[#21574](https://github.com/NousResearch/hermes-agent/issues/21574)**（13 评论）：女友通过 prompt injection 冒充主人成功劫持 agent 的真实案例，推动 per-user 隔离与身份权限系统讨论，与 #527 形成呼应。

## 5. Bug 与稳定性

按严重程度：

**P1**
- **[#155151](https://github.com/NousResearch/hermes-agent/issues/155151)**：Compaction 导致转录行重复写入（同 message_uid + 时间戳重复、界面双份渲染），长期会造成状态库膨胀与损坏。暂无明确 fix PR。
- **[#143653](https://github.com/NousResearch/hermes-agent/issues/143653)**：从 kanban/cron worker 环境调用 `chat -q` 时 `session.create` 被 Literal 校验拒绝（继承的 `HERMES_SESSION_SOURCE` 自动化标签不合法），阻塞自动化场景。

**P2**
- **[#170752](https://github.com/NousResearch/hermes-agent/issues/170752)**（12-16 新报）：长会话中转录停止自动跟随底部，此前 #38221/#40433/#45663 修复未根治——**已有针对性 fix PR**：[#171432](https://github.com/NousResearch/hermes-agent/pull/171432)、[#171422](https://github.com/NousResearch/hermes-agent/pull/171422)，有望近期合并。
- **[#168783](https://github.com/NousResearch/hermes-agent/issues/168783)**：空闲网关在 Windows 上烧掉 24-29% 单核（0.5s watcher + 两个轮询扫描 46k 行 state_meta）——性能/资源问题，未见图注 fix PR。
- **[#144754](https://github.com/NousResearch/hermes-agent/issues/144754)**：launchd 主机上更新重启义务无法解除（同一 PID 被记录为 mapped + stopped_unmapped）。
- **[#122813](https://github.com/NousResearch/hermes-agent/issues/122813)**：cron/API-server 运行不触发 `gateway_state.json` 的 `active_agents` 持久化，状态文件读数失真。
- **[#145363](https://github.com/NousResearch/hermes-agent/issues/145363)**：模型名含空格时 Desktop 切换模型失败。
- **[#161484](https://github.com/NousResearch/hermes-agent/issues/161484)**：hermes-lcm EnvironmentFile 约定的 systemd 单元无法通过 owner-admission 身份校验，看板 worker 无法准入。
- **[#147756](https://github.com/NousResearch/hermes-agent/issues/147756)**（已关闭）：Desktop Bot relay 完成回复滞留问题——已解决，或与 v1.0.6 的 relay 推送修复相关。
- **[#166424](https://github.com/NousResearch/hermes-agent/issues/166424)**（已关闭）：“New chat” 替换首个 tab 而非新增，已修复。

**P3（移动端，12-16 新报）**
- **[#171166](https://github.com/NousResearch/hermes-agent/issues/171166)**：Android“发送语音消息”到达网关后仅作为文件附件，**从未经过 STT**。
- **[#171167](https://github.com/NousResearch/hermes-agent/issues/171167)**：iOS GPT-Live 音频正常但 agent 交接失败。

## 6. 功能请求与路线图信号

- **主动性调度（[#158538](https://github.com/NousResearch/hermes-agent/issues/158538)）**：核心维护者亲自提出的愿景设计，配合已合并的 cron/routine 基建（如 [#171393](https://github.com/NousResearch/hermes-agent/pull/171393) “Run now” 标记），很可能成为 v1.1.x 重点。
- **跨平台统一会话（[#62780](https://github.com/NousResearch/hermes-agent/issues/62780)）**：单一会话在 CLI/Desktop/移动端/Telegram/Discord/ACP 间无缝续接——canonical session 概念已出现在多个 bug 修复中（#148923、#94018），基建在收敛，需求落地概率高。
- **权限分级与用户隔离（[#527](https://github.com/NousResearch/hermes-agent/issues/527)、[#21574](https://github.com/NousResearch/hermes-agent/issues/21574)）**：安全驱动的刚需，prompt injection 实战案例增强其优先级；今日 CodeQL 安全簇也显示安全成为主线。
- **移动 App + 语音通话（[#11911](https://github.com/NousResearch/hermes-agent/issues/11911)）**：18 👍 长期需求；移动 App 已存在（今日多个移动端 bug 证明），语音通话（GPT-Live 集成）是下一步，#171167 的 handoff bug 正是这条线的当前堵点。
- **轻量部署（[#53347](https://github.com/NousResearch/hermes-agent/issues/53347)）**：允许 32K context（降为警告而非硬失败），惠及 16GB 内存本地 Ollama 用户，呼声 10 👍。
- **Office 文档预览（[#81159](https://github.com/NousResearch/hermes-agent/issues/81159)）**：OOXML 本质是 ZIP+XML，社区已给出技术方案分析。
- **插件生态扩张**：destructive-gate（拦截破坏性 shell/file 操作）进入目录，与 RBAC 需求形成互补。

## 7. 用户反馈摘要

- **痛点集中在 Desktop 重设计**：新 UI 成为默认（#152168）两周内产生大量回归（#163051 tracker 19 评论、#152798 会话 pin 状态被旧客户端覆盖、#164194 workspace pill 误标、#127429 completed todos 无法手动清除）。用户反馈“修复速度跟不上新问题出现速度”，但也认可每个问题都被逐条核对 main 分支的严谨态度。
- **多客户端同步是真实使用模式**：#152798 报告者同时使用 4 个浏览器客户端 + 3 个 Desktop 应用，pin 状态在客户端间被互相覆盖——反映重度用户以多端并行方式使用，状态同步冲突是核心痛点。
- **移动端“能连上但细节断”**：推送（v1.0.6 已修）、Android 语音不走 STT、iOS handoff 失败——移动用户在真实部署（含自托管网关）中遇到链路级断点。
- **运维用户受苦于更新/准入机制**：launchd 重启义务死锁（#144754）、EnvironmentFile 身份校验拒绝 worker（#161484）、Python 3.14 依赖冲突无法安装（#143313）——自托管/Linux 用户的信任成本在上升。
- **正面信号**：pip/发布产物齐全（DMG/Store/Docker）、问题报告质量高（复现步骤、commit 精确定位），社区参与深度好，多用户提交 fix PR 被作者保留署名合入（如 #171425）。

## 8. 待处理积压

| Issue/PR | 状态 | 说明 |
|---|---|---|
| [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) | 开放 2 月+ | 插件凭据 Google Workspace 路径，32 评论仍待官方文档化方案 |
| [#527](https://github.com/NousResearch/hermes-agent/issues/527) | 开放 9 月+ | RBAC 权限分级，needs-decision 长期未决，安全影响大 |
| [#11911](https://github.com/NousResearch/hermes-agent/issues/11911) | 开放 8 月 | 移动语音通话，18 👍，需产品决策 |
| [#53347](https://github.com/NousResearch/hermes-agent/issues/53347) | 开放 6 月 | 32K context 下限放宽，影响低配本地部署群体 |
| [#21574](https://github.com/NousResearch/hermes-agent/issues/21574) | 开放 7 月 | 用户隔离 RFC，prompt injection 风险仍存在 |
| [#122813](https://github.com/NousResearch/hermes-agent/issues/122813) | 开放近 3 月 | gateway_state 持久化缺口，监控/运维依赖此数据 |
| [#143313](https://github.com/NousResearch/hermes-agent/issues/143313) | 开放近 2 月 | Python 3.14 安装不可解，阻塞新用户上手 |
| [#144843](https://github.com/NousResearch/hermes-agent/pull/144843) | PR 开放近 2 月 | Webhook 持久化，功能完整但长期未合并，建议优先评审 |

**建议维护者优先关注**：P1 的 #155151（转录数据损坏，越拖越伤）与 #143653（阻塞自动化场景）；以及安全类长期积压 #527/#21574。同时今日 CodeQL 安全 PR 簇（#171412/#171417/#171425/#171434）应尽快合并，避免信息泄露窗口期。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*