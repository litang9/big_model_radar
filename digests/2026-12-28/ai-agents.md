# OpenClaw 生态日报 2026-12-28

> Issues: 377 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-27 23:47 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-28

## 1. 今日速览

- OpenClaw 过去 24 小时保持高度活跃：**377 条 Issue 更新**（新开/活跃 209，关闭 168）与 **500 条 PR 更新**（待合并 339，已合并/关闭 161），Issue 关闭率约 45%，处理吞吐能力强劲。
- 本日**无新版本发布**，但大量 PR 处于 "ready for maintainer look" / "waiting on author" 状态，显示发布窗口前的新一轮功能与修复积累正在进行。
- 热点话题集中在：大 transcript 下的上下文读取性能、SQLite WAL sidecar 数据损坏、Codex 沙箱安全边界修复，以及移动端（iOS/Android）稳定性。
- 社区贡献节奏健康，本日涌现一批 12-27 当天创建并快速进入评审流程的高质量 PR（如 SSH 凭证登录、长会话 fork 性能优化）。

## 2. 版本发布

无。今日无 Release 发布。

## 3. 项目进展

今日 161 条 PR 被合并或关闭，重要进展包括：

- **Codex 沙箱安全加固（两连发）**：
  - [#233652](https://github.com/openclaw/openclaw/pull/233652)：修复沙箱目录列表可通过祖先别名绕过 read policy 的漏洞（P1，security）
  - [#233655](https://github.com/openclaw/openclaw/pull/233655)：`fs/copy` 源路径经 symlink 别名绕过读策略的授权修复。两个 PR 均标记 `merge-risk: security-boundary`，是本周最关键的安全修复。
- **Android 崩溃修复**：[#232483](https://github.com/openclaw/openclaw/pull/232483)（P1）修复后台进程回收后重开聊天崩溃并丢失会话的问题。
- **长会话性能系列**：[#233059](https://github.com/openclaw/openclaw/pull/233059)（XL）将长对话 fork/side chat 从 10-27 秒缩短至近实时；[#234315](https://github.com/openclaw/openclaw/pull/234315) 优化长聊天滚动加载与回复期间的输入卡顿。
- **数据丢失防护**：[#234306](https://github.com/openclaw/openclaw/pull/234306) 修复二次断线期间排队编辑丢失；[#234303](https://github.com/openclaw/openclaw/pull/234303) 保留 cloud worker 最终 workspace 检查失败时的结果。
- **设备重连写放大修复**：[#234276](https://github.com/openclaw/openclaw/pull/234276) 消除 50 秒内 2,189 次重复 DB 写入。
- **新功能方向**：[#233914](https://github.com/openclaw/openclaw/pull/233914)（XL，security-boundary）为 SSH 机器保存密码/私钥并防止凭证随地址变更静默迁移。

整体看，本日推进集中在**安全边界、移动端稳定性、大状态量性能**三条主线，是向下一个版本冲刺的典型节奏。

## 4. 社区热点

| Issue | 讨论热度 | 核心诉求 |
|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文快照读取耗时 19-25 秒 | 46 评论 | 大量用户依赖 Telegram 长会话；`source-repro` 标签下已有复现，等待模型上下文限制优化 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) npm update 导致 Gateway 停机 ~19 分钟且逐版本恶化 | 31 评论 | 自托管单用户部署的可用性焦虑，每次升级的停机时间不可接受 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162)（已关闭）WAL sidecar inode 被替换导致 B-tree 损坏 + SIGKILL | 29 评论 | 生产级数据丢失事故；关闭但 `no-new-fix-pr` 标签仍在，与 #214616 同根 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载在主线程重复拷贝依赖导致 2.5-11.7 秒卡顿 | 24 评论 | 插件生态用户多 agent 并发场景下的交互卡顿 |
| [#157325](https://github.com/openclaw/openclaw/issues/157325) 卡死的 agent-DB 资源导致全部 agent 回复失败直到重启 | 22 评论 | P0 消息丢失，多渠道（飞书+WhatsApp）用户的核心可用性问题 |

诉求共性：**长期运行的自托管 Gateway 在大状态量（长 transcript、多插件、多渠道）下的稳定性与可恢复性**是用户最痛的点。

## 5. Bug 与稳定性（按严重程度）

**P0（无 fix PR 或待评审）**

- [#214616](https://github.com/openclaw/openclaw/issues/214616) WAL sidecar 身份不匹配触发 Gateway 自杀式 SIGKILL + checkpoint 清零三页（data-loss/crash-loop，`needs-live-repro`）——**无 fix PR**
- [#157325](https://github.com/openclaw/openclaw/issues/157325) agent-DB 资源卡死导致全 agent 回复失败——**无 fix PR**
- [#167078](https://github.com/openclaw/openclaw/issues/167078) 并发 turns 同 session key 导致 15 秒固定超时失败——**无 fix PR**
- [#162194](https://github.com/openclaw/openclaw/issues/162194) Gateway 关闭挂起阻塞 Mac 应用更新——**无 fix PR**
- [#146791](https://github.com/openclaw/openclaw/issues/146791) iOS App Store 版 APNs relay 注册不发布——**无 fix PR**

**P1**

- [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文读取全量扫描（source-repro，无 fix PR）
- [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载主线程重复拷贝（无 fix PR）
- [#182369](https://github.com/openclaw/openclaw/issues/182369) / [#154812](https://github.com/openclaw/openclaw/issues/154812) RSS 堆外泄漏（0.1 GiB/h → OOM），两个独立报告均无 fix PR
- [#203979](https://github.com/openclaw/openclaw/issues/203979) Telegram DM 通道阻塞 24h（idempotency key 冲突）

**已有缓解/相关 PR 的**

- 移动端崩溃：#232483（Android，评审中）
- 消息丢失：#234246（私有 worker handoff 后的结果投递，评审中）
- 磁盘/CPU：#234276（设备重连写放大）

⚠️ 关键风险：**P0 数据丢失类（SQLite WAL 双头）三个 issue 均无对应 fix PR**，且 #207162 已被关闭但根因疑似未解（#214616 为其重现形态），建议维护者优先立项。

## 6. 功能请求与路线图信号

可能进入下一版本（已有 PR 或评审活跃）：

- **SSH 凭证管理**：#233914（XL，安全边界评审中）——功能完整度高，用户价值明确
- **长会话 fork/搜索性能**：#233059 + #234315 成对出现，直接回应 #185111 痛点
- **私有 worker handoff 后台结果投递**：#234246（`replyOnExit` 语义）
- **语音回复中断恢复**：#234312（Twilio 通话场景）
- **Knowledge 语义搜索**：[#206611](https://github.com/openclaw/openclaw/issues/206611)（9 评论，`needs-security-review` + 复用 memory embedding 基础设施，架构阻力小）

长期路线图信号（needs-product-decision，暂无 PR）：

- 多 policy 别名解析到同一模型（[#140213](https://github.com/openclaw/openclaw/issues/140213)）
- Active Memory 升级决策委托给插件（[#151178](https://github.com/openclaw/openclaw/issues/151178)）
- Cron 任务终止条件（--until/--max-runs，[#130247](https://github.com/openclaw/openclaw/issues/130247)）

## 7. 用户反馈摘要

- **满意点**：维护者对 issue 的分诊体系（P0-P3、impact 标签、issue-rating 评级）被用户在长 issue 讨论中反复引用；`clawsweeper` 机器人自动溯源复现广受认可。
- **痛点集中区**：
  - 升级成本高：#181662 用户实测停机随版本增长，“每次 `openclaw update` 都是 19 分钟停机窗口”
  - 只能靠重启自救：#157325、#157605、#154812 的运维共识是“cron 重启 Gateway”当作 workaround
  - 诊断信息误导：#205410 用户抱怨 `process` 工具的“no longer tracked / Gateway restarts”错误提示指向错误方向
  - 移动端连接粘性：#231110 Android 用户 Tailscale 网关重启后断连 6 小时，只能飞行模式切换恢复
- **真实使用场景画像**：单用户自托管（systemd + npm/Docker）、多渠道（Telegram/Discord/飞书/WhatsApp）、大量 cron 自动化任务、7+ agent 并发——这是压力最大、报告最多 bug 的核心用户群。

## 8. 待处理积压（提醒维护者关注）

| Issue/PR | 状态 | 关注理由 |
|---|---|---|
| [#141172](https://github.com/openclaw/openclaw/issues/141172) | stale，9 月至今 | run 启动失败永久泄漏 `agent.run.started`，会持续污染状态库 |
| [#155119](https://github.com/openclaw/openclaw/issues/155119) | stale，9 月至今 | Subagent 最终答案丢失 + deliveryStatus 卡 pending，与 #234246 相关，可顺势一起修 |
| [#126315](https://github.com/openclaw/openclaw/issues/126315) | maintainer 标记，8 月至今 | P0，iOS/macOS 路由 guard 失败，`maturity:stable` 且是 release blocker |
| [#216716](https://github.com/openclaw/openclaw/issues/216716) | open | 主会话 transcript 无限增长 + 记忆 recall 1s 硬编码饥饿——与性能 PR 系列同根，建议纳入下一版本 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | stale，8 月至今 | ACP 子 run 花费 $14.14 无法归因，`needs-product-decision` 积压三个月 |
| **大量 `clawsweeper:no-new-fix-pr` 标签的 P1/P2 issue** | ~15+ 条 | 本日报第 5 节列出的高严重度 issue 几乎全部无 fix PR，是当前积压的最大结构性风险 |

**健康度总评**：处理吞吐（每日 168 个关闭 issue / 161 个关闭 PR）显示维护力量充足，但**高严重度（P0 data-loss / crash-loop）issue 的修复缺口**与产品决策积压是两个需要主动管理的风险点。

---

## 横向生态对比

# 个人 AI 助手/智能体开源生态横向对比分析报告
**数据日期：2026-12-28 | 样本：OpenClaw、Hermes Agent**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正处于**从 CLI 工具向多端（桌面 + 移动）平台化演进的攻坚期**：两个头部项目均维持日均 400+ issue、500 PR 的高吞吐，但矛盾焦点已从功能新增转向**长期运行状态下的稳定性、数据完整性与升级体验**。移动端（iOS/Android beta）成为下一竞争高地，普遍落后于桌面端成熟度。安全边界治理（沙箱、凭证、权限）开始进入主动加固阶段，表明该品类正走向生产级部署。

---

## 2. 各项目活跃度对比

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 377（新/活跃 209，关闭 168） | 424（新/活跃 369，关闭 55） |
| PR 更新（24h） | 500（待合并 339，关闭 161） | 500（待合并 283，关闭 217） |
| Issue 关闭率 | ~45%（高） | ~13%（偏低，369 新增 vs 55 关闭） |
| PR 消化能力 | 161 合并/关闭 | 217 合并/关闭（更强） |
| Release | 无（发布窗口前积累） | canary.20261227T064431Z-v1.1.1（含桌面端分发） |
| 健康度 | ⚠️ 吞吐充足但 P0 data-loss 无 fix PR | ⚠️ 合并健康但 issue 关闭滞后、P1 移动端问题无修复 |

**简评**：Hermes 的 PR 消化和发布节奏更激进（日更 canary）；OpenClaw issue 分诊/关闭更高效，但高严重度修复缺口是结构性风险。

---

## 3. OpenClaw 在生态中的定位

- **优势**：
  - 分诊体系成熟（P0-P3、impact 标签、issue-rating、clawsweeper 自动溯源机器人），用户反复引用，是被社区认可的工程治理标杆
  - 长会话性能优化成体系（fork 10-27s → 近实时、滚动加载、写放大修复），在大 transcript 场景技术积累领先
  - 多渠道覆盖最广（Telegram/Discord/飞书/WhatsApp/飞书+WhatsApp 并发）
- **技术路线差异**：OpenClaw 以**自托管 Gateway 为核心**（systemd + npm/Docker），Hermes 走**桌面客户端 + 多端分发**（App Store/TestFlight/DMG/Windows Store）路线
- **社区规模**：OpenClaw 的核心压力用户画像清晰——单用户自托管、7+ agent 并发、大量 cron 任务；Hermes 用户更偏桌面/移动消费者 + 自托管混合群体
- **短板**：P0 数据丢失（SQLite WAL 双头）三个 issue 均无 fix PR，且 #207162 关闭但根因疑似未解——生产级数据可靠性上落后于其自身口碑

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| 移动端稳定性 | #232483（Android 崩溃）、#146791（iOS APNs） | #164734（iPad 冻结 0x8BADF00D）、#148341（i18n 缺失） | 移动 beta 普遍不稳定、功能落后桌面端 |
| 长会话/压缩性能 | #185111（上下文读取 19-25s）、#233059 | #131743（300s 首进展、压缩时机） | transcript 无限增长下的上下文管理 |
| 会话消息丢失/投递 | #234246、#234306、#155119 | #161059/#168326（UI 丢消息但 state.db 完好） | “数据在、显示丢”类信任危机 |
| 安全边界加固 | #233652/#233655（沙箱绕过）、#233914（SSH 凭证） | #177551（paste 权限过宽）、#173053（敏感操作确认） | 沙箱/文件/凭证权限收紧 |
| 升级/更新链路可靠性 | #181662（19 分钟停机） | #176640（25 分钟卡死）、#175900、#143124 | 升级不可中断/停机时间不可接受 |
| 后台调度（cron/worker） | #130247、#234276 | #61774、#77881（超时重试丢上下文） | cron 任务可靠性、workdir 隔离 |

**共性最强痛点**：自托管 Gateway 长期运行 + 多渠道并发下的可恢复性——两个项目用户都把“定时重启”当作默认 workaround，这是整个品类的工程天花板。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 形态 | 自托管服务器/Gateway + 移动客户端 | 桌面应用为主（macOS/Windows）+ Mobile beta |
| 架构重心 | 多渠道消息接入、多 agent 并发、SQLite WAL sidecar 状态库 | 桌面渲染性能（异步 I/O、增量流式 markdown）、归因机制统一 |
| 目标用户 | 高运维能力的单用户自托管极客（cron 重度、7+ agent） | 更广的终端消费者（App Store 渠道、i18n 17 语言用户群） |
| 生态机制 | 插件系统 + policy 别名 + clawsweeper 治理机器人 | 插件目录治理（CI 必检）+ 归因/元数据体系 |
| 差异化功能 | Knowledge 语义搜索（复用 memory embedding）、SSH 凭证管理 | 实时桌面 Copilot（语音+屏幕）、多后端 SSH 终端 |

---

## 6. 社区热度与成熟度分层

- **快速迭代阶段**：Hermes Agent —— canary 日更、217 PR/日消化、功能扩张（Copilot、i18n、归因架构），但 issue 关闭率仅 13%，处于“跑得快、欠债在涨”状态
- **质量巩固阶段**：OpenClaw —— 关闭率 45% 显示分诊能力，本日无 release，以安全修复 + 性能优化为主，是版本冲刺前的巩固期；但 P0 积压（15+ 条 no-new-fix-pr）与 needs-product-decision 三个月积压暴露维护瓶颈在“决策”而非“人力”
- **成熟度信号对比**：Hermes 的回归问题（#175771 压缩锁未释放）说明迭代速度开始反噬质量；OpenClaw 的 stale P0 issue（#126315 为 release blocker 拖了 4 个月）说明治理流程与执行之间存在断层

---

## 7. 值得关注的趋势信号

1. **“自托管 → 多端平台”是品类共同路径**：移动端成为必争之地，且普遍是当前最差体验（冻结、断连、推送、i18n）——先做好移动可靠性的项目将获得生态位
2. **状态可观测性 > 新功能**：两个项目最伤信任的都是“数据在、显示丢/投递丢”类问题，状态机的投递语义（deliveryStatus、replyOnExit、归因 metadata）是下一轮竞争的核心工程
3. **升级即故障**：停机窗口/卡死是用户最大焦虑，零停机升级与不可中断更新链路应提升为架构级目标
4. **安全边界正在收紧为默认**：沙箱绕过修复、凭证防迁移、敏感操作参数绑定、文件权限收紧——社区已从“能力优先”转向“权限最小化”，AI agent 开发者应尽早把 sandbox/paste/credential 审计纳入 CI
5. **长 transcript 上下文工程是硬通货**：全量扫描/压缩时机/滚动加载/记忆 recall 饥饿在两个项目同时出现，索引化与增量化的上下文读取将成基础能力
6. **治理自动化成为护城河**：clawsweeper 自动复现溯源、结构化 issue 模板、debug share 显著提升 issue 质量——智能体项目应投入工具化分诊，而非仅靠人力

**对开发者的核心建议**：把工程资源从功能扩张转向**长运行可恢复性（状态库、投递语义、升级链路、移动端）**，这既是当前用户付费意愿所在，也是生产级落地的最后一公里。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：** 2026-12-28
**数据周期：** 过去 24 小时

---

## 1. 今日速览

Hermes Agent 项目整体保持**高活跃度健康状态**：过去 24 小时 Issues 更新 424 条（新开/活跃 369，关闭 55），PR 更新 500 条（待合并 283，已合并/关闭 217）。昨日发布了 canary 版本 `canary.20261227T064431Z-v1.1.1`，桌面端（macOS Apple Silicon DMG 等）同步分发。社区热度集中在：移动端（iOS/Android beta）的 i18n 缺失与稳定性问题、Windows 升级流程卡顿、以及桌面端性能优化大 PR（#175122）的推进。PR 合并节奏稳定（217 条合并/关闭），显示维护团队消化速度良好。

---

## 2. 版本发布

- **canary.20261227T064431Z-v1.1.1**（2026-12-27 发布）
  - 发布链接见仓库 Releases 页
  - 提供 Hermes Desktop 各平台构建（macOS Apple Silicon DMG 等）
  - 为 canary 渠道版本，建议生产环境用户保持稳定版，canary 用户注意回滚路径

---

## 3. 项目进展

今日合并/关闭的重要 PR：

- **[#61719](https://github.com/NousResearch/hermes-agent/pull/61719)**（已关闭）：TUI 后台通知按 UI session 隔离，防止委托子进程的 background 通知污染无关会话——解决多会话消息串扰问题。
- **[#61774](https://github.com/NousResearch/hermes-agent/pull/61774)**（已关闭）：cron 脚本任务通过 workdir 并行化，替代全局 `os.chdir`，并记录 dispatch 延迟指标——Kanban/cron 调度可靠性提升。
- **[#175575](https://github.com/NowsResearch/hermes-agent/pull/175575)**（进行中）：归因机制端到端落地，整合三个历史 PR（#96081/#97523/#154679），统一 `display_metadata` 写入/读取/hook 转发，关闭 #79214——属于架构级补齐。

其他活跃推进方向：桌面性能综合优化 [#175122](https://github.com/NousResearch/hermes-agent/pull/175122)（异步主进程 I/O、增量流式 markdown、懒加载 i18n/插件）、插件目录治理（CI 必检 #177571、多个 catalog 更新）。

**整体判断：** 项目在会话状态完整性、调度可靠性、桌面性能三条主线上同步推进，积压 PR 消化速率健康。

---

## 4. 社区热点

按讨论热度排序的活跃 Issue：

| Issue | 主题 | 评论/👍 |
|---|---|---|
| [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) | Anthropic OAuth 用量仪表把 0–1% 使用率错误渲染为 100% 已用（×100 缩放错误） | 27 / 14 |
| [#148341](https://github.com/NousResearch/hermes-agent/issues/148341) | **P1**：移动 beta 无 i18n，要求与 Desktop/Web 同步 17 语言 | 25 / 5 |
| [#176640](https://github.com/NousResearch/hermes-agent/issues/176640) | Windows 升级卡 "Updating Hermes" 25+ 分钟 | 18 / 0 |
| [#127942](https://github.com/NousResearch/hermes-agent/issues/127942) | MCP `lazy: true` 因 SDK 默认 ttlMs=0 永不生效 | 17 / 0 |
| [#131743](https://github.com/NousResearch/hermes-agent/issues/131743) | Codex 长任务 300 秒首进展卡顿，与压缩时机相关 | 17 / 0 |

**诉求分析：** #58226 反映重度计费敏感用户对用量可视化准确性的焦虑；#148341 显示国际化用户群已成规模，移动端体验落后于桌面端成为明显短板。

---

## 5. Bug 与稳定性（按严重程度）

**P1 级：**
- [#164734](https://github.com/NousResearch/hermes-agent/issues/164734)：iPad Pro 上 Mobile beta（build 51）连接 30–80 秒后冻结，主线程卡在 SwiftUI，watchdog `0x8BADF00D` 强杀。**暂无 fix PR**，需优先关注。
- [#153927](https://github.com/NousResearch/hermes-agent/issues/153927)：CLI 附着 Telegram 平台会话时，所有 slash 命令被 `permission_denied` 拒绝。**暂无 fix PR**。
- [#172490](https://github.com/NousResearch/hermes-agent/issues/172490)（已关闭）：1.0.6 后 Kanban managed worker 启动即退出。已修复。
- [#148341](https://github.com/NousResearch/hermes-agent/issues/148341)：移动端 i18n（功能级 P1）。

**P2 级：**
- [#175771](https://github.com/NousResearch/hermes-agent/issues/175771)：**回归**——12-23 更新（#175249 压缩延迟优化）引入 `compression_deferred` 锁未释放问题，正常回合被打断。需回滚或补丁。
- [#168326](https://github.com/NousResearch/hermes-agent/issues/168326) / [#161059](https://github.com/NousResearch/hermes-agent/issues/161059)：桌面端渲染的回复在回合结束后消失（state.db 完整）——与 #177552 相关，**fix PR #177552 已在推进**。
- [#175900](https://github.com/NousResearch/hermes-agent/issues/175900)（已关闭）：Windows Store 更新因自身 helper 被判为包持有者而永不完成。已修复。
- [#171171](https://github.com/NousResearch/hermes-agent/issues/171171)：App Store 覆盖 TestFlight 后推送重复。

**安全相关：**
- [#177551](https://github.com/NousResearch/hermes-agent/pull/177551)（fix PR）：粘贴的文本/图片文件权限过宽，其他账户可读——正在收紧 paste 文件夹权限。

---

## 6. 功能请求与路线图信号

高热度功能请求及落地可能性：

- **实时桌面 Copilot（语音 + 屏幕实时观看）** [#170370](https://github.com/NousResearch/hermes-agent/issues/170370)（12 评论/5 👍）——项目已有 computer use 与 live view 基础，技术路径近，**很可能纳入路线图**。
- **敏感操作一次性参数绑定确认** [#173053](https://github.com/NowsResearch/hermes-agent/issues/173053)（type/security，13 评论）——与 #177551 安全收紧方向一致，倾向被采纳。
- **多后端终端（local + N 个命名 SSH 远程）** [#1855](https://github.com/NousResearch/hermes-agent/issues/1855)（已关闭，21 👍）——长期诉求，被关闭可能转为内部实现或另开跟踪。
- **移动端 i18n** [#148341](https://github.com/NousResearch/hermes-agent/issues/148341)——P1 + #175122 中含懒加载 i18n 工作，**信号强烈，下版本大概率推进**。
- Windows 桌面最小化/托盘行为解耦 [#119120](https://github.com/NousResearch/hermes-agent/issues/119120)——P3，优先级靠后。

---

## 7. 用户反馈摘要

**痛点：**
- **升级体验是 Windows 用户最大抱怨**：#176640（25 分钟卡死）、#143124（ACL 遍历 56 万文件不可中断）、#175900，虽部分已修，但安装/更新链路仍是反复出问题的薄弱环节。
- **“数据在、显示丢”类焦虑**：#161059/#168326 中用户反复强调 state.db 完好但 UI 丢消息，破坏对产品的信任感，社区关联 issue 串（#137287/#134290/#151645）已形成。
- **自托管 + 移动端组合问题多**：#173161（Android 推送配对失败）、#164734、#147573（cron 消息渲染成用户消息）——自托管移动用户是当前最不满意的群体。

**满意点：**
- App Store 覆盖安装 TestFlight 后**保留服务器配置与登录**（#171171 用户明确点赞这一迁移体验）。
- Debug share（paste.rs）与结构化 issue 模板让问题报告质量普遍较高。

---

## 8. 待处理积压

提醒维护者关注：

- **[#107998](https://github.com/NousResearch/hermes-agent/issues/107998)**（9-11 开启，至今未修）：1Password 桌面集成解锁失败，认证链路问题长期悬置。
- **[#83933](https://github.com/NousResearch/hermes-agent/issues/83933)**（8-11 开启）：`hermes doctor` 对已启用配置仍给出启用建议——低修复成本，适合新人认领。
- **[#77881](https://github.com/NousResearch/hermes-agent/issues/77881)**（8-03 开启）：Kanban worker 超时重试丢失上下文（不带 `--resume`），影响长任务工作流。
- **[#131743](https://github.com/NousResearch/hermes-agent/issues/131743)**：Codex 流式卡顿 17 评论仍处 needs-repro，建议团队主动收集 telemetry。
- **[#152998](https://github.com/NousResearch/hermes-agent/issues/152998)**：Kanban 依赖边功能，PR 分支已 rebase 多次（#163687→#164348→#164349 合并序列），待 CI 运行，**有搁置风险**。

---

*本报告基于 GitHub 公开数据自动汇总，链接均指向对应 Issue/PR。*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*