# OpenClaw 生态日报 2026-12-30

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-30 01:19 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-30

## 1. 今日速览

- 过去 24 小时共 1,000 条 Issue/PR 更新（Issues 500 条，其中新开/活跃 275 条、关闭 225 条；PR 500 条，待合并 306 个、已合并/关闭 194 个），社区讨论与代码合并均维持非常高的活跃度。
- 发布了一个新版本 **v2026.12.23**（209 commits / 183 PRs / 69 contributors），表明主分支吞吐量巨大，人均贡献者基数广。
- 讨论热度集中在**长会话性能退化**、**更新/升级流程失败**和 **Codex 路由与鉴权**三大主题，多条 P0/P1 级 Issue 仍在等待维护者响应。
- 大量近期 PR 已处于 "waiting on author / needs proof" 状态，修复管线充裕但验证环节是当前瓶颈。
- 整体健康度：高活跃、高吞吐，但存在明显的**积压与维护者响应压力**。

## 2. 版本发布

**OpenClaw v2026.12.23**（[Release](https://github.com/openclaw/openclaw/releases)）
- 规模：209 commits · 183 pull requests · 69 contributors
- 版本说明与 changelog 内容一致，详见 [官方 release 文档](https://docs.openclaw.ai/releases/20)
- 从 Issue 生态看，本版本周期内重点覆盖的方向包括：Codex 集成修复、voice-call 资源限制、Gateway 更新流程修复、多端（Android/iOS/macOS/Linux/Web UI）应用改进。
- **迁移注意事项**：Issue [#200224](https://github.com/openclaw/openclaw/issues/200224) 显示 2026.11.5 beta 曾拒绝已弃用的 `agents.defaults.heartbeat` 配置且删除后在 stable 上有副作用，跨版本升级前请检查配置项兼容性；[#152252](https://github.com/openclaw/openclaw/issues/152252) 报告旧 Gateway 遇到新 config 键会 exit 78，混合版本部署需谨慎。

## 3. 项目进展

近 24 小时合并/关闭 PR 194 个，代表性进展包括：

- **macOS/Linux 命令审批安全强化**：[#235806](https://github.com/openclaw/openclaw/pull/235806)（P1，security）— 旧的保存式工作目录命令审批不再被无人值守任务直接复用，会要求重新确认。
- **Voice Call 资源上限**：[#234961](https://github.com/openclaw/openclaw/pull/234961)（P1，security，XL）— 呼入呼叫与呼出共享 `maxConcurrentCalls` 限额，防止满线时仍启动 realtime 会话。
- **Codex 沙箱读取策略**：[#233652](https://github.com/openclaw/openclaw/pull/233652)（P1，security）— 禁止通过祖先路径别名列目录绕过 sandbox 读策略。
- **Codex 消息重复发送修复**：[#235945](https://github.com/openclaw/openclaw/pull/235945) — 中断的 turn 不再把 Codex 已保存的消息再发一遍。
- **已关闭**：[#196869](https://github.com/openclaw/openclaw/pull/196869)（`agent --local` 大写 session key 静默退出）、[#235198](https://github.com/openclaw/openclaw/pull/235198)（附件签名重复读取重构，已 ready for maintainer）、[#235921](https://github.com/openclaw/openclaw/pull/235921)（IRC 测试竞态修复）。
- 配套修复：Web UI Claude Code 聊天重复下载历史（[#235906](https://github.com/openclaw/openclaw/pull/235906)）、Mattermost onchar 批处理丢回复（[#235944](https://github.com/openclaw/openclaw/pull/235944)）、配对 Mac 上 read/write/edit 失败（[#235922](https://github.com/openclaw/openclaw/pull/235922)）等。

整体上，版本节奏稳定（约每 1-2 周一版），安全与消息可靠性方向推进显著。

## 4. 社区热点

按评论数排序的热点 Issue：

| Issue | 主题 | 评论 | 状态 |
|---|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大会话 context 快照读取 19-25 秒，全量扫描后才应用模型上下文限制 | 47 | OPEN，P1 |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | beta 升级与 heartbeat 配置互斥问题 | 22 | OPEN，P0 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | 任务台账不记录委派 ACP 子运行的 token/成本（$0.04 vs $14.11） | 22 | OPEN，stale |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Cron 任务无终止条件 | 21 | OPEN，stale |
| [#156571](https://github.com/openclaw/openclaw/issues/156571) | model-catalog worker 以 1-3 GB/min 泄漏 tmp 文件撑爆磁盘 | 16 | OPEN，P1 |

**诉求分析**：评论最多的几条集中在**长会话/大数据量下的性能与成本可观测性**——重度用户（Telegram 长期会话、3 GB agent 数据库、23 万事件会话）正在触碰架构层面的瓶颈，社区需要的不只是单点补丁，而是会话轮转、成本归因、资源上限等系统性设计。

## 5. Bug 与稳定性（按严重度）

**P0 级：**
- [#200224](https://github.com/openclaw/openclaw/issues/200224)：beta 拒绝 retired `heartbeat` 配置、删除后在 stable 上反向启用 — 释放阻塞，**无 fix PR**。
- [#173204](https://github.com/openclaw/openclaw/issues/173204)：Control UI "Add agent" 永久转圈、无 RPC 到达 gateway — 释放阻塞，**无 fix PR**。
- [#228040](https://github.com/openclaw/openclaw/issues/228040)：macOS Reload 不清除 stale WKWebView 缓存 — 释放阻塞，**无 fix PR**。
- [#164800](https://github.com/openclaw/openclaw/issues/164800)：托管更新在 Doctor 后停滞、Gateway 停止 — 已跟踪 2 月+，**无 fix PR**。
- [#152252](https://github.com/openclaw/openclaw/issues/152252)：config 迁移键导致旧 Gateway exit 78 crash-loop — **无 fix PR**。

**P1 级：**
- [#185111](https://github.com/openclaw/openclaw/issues/185111)：大会话快照读取 19-25s — 无 fix PR。
- [#156571](https://github.com/openclaw/openclaw/issues/156571)：磁盘泄漏 1-3 GB/min — 无 fix PR。
- [#164979](https://github.com/openclaw/openclaw/issues/164979)：GPT-Live 外呼时 callee 的 "hello" 早于开场白 — 无 fix PR。

**其他显著稳定性问题**：
- Crash-loop：[#155041](https://github.com/openclaw/openclaw/issues/155041)（provider HTTP 400 引发 uncaught_exception）、[#164941](https://github.com/openclaw/openclaw/issues/164941)（数据库维护 lease 丢失阻塞 Doctor，**已有相关 PR [#235940](https://github.com/openclaw/openclaw/pull/235940)**）。
- 性能：[#208896](https://github.com/openclaw/openclaw/issues/208896)（3 GB 数据库 6-12s 写持有）、[#208720](https://github.com/openclaw/openclaw/pull/208720 → Issue [#208720](https://github.com/openclaw/openclaw/issues/208720)）（Windows 普通聊天分钟级准备）。

## 6. 功能请求与路线图信号

- **Scribes（知识库自动维护）**：[#235193](https://github.com/openclaw/openclaw/pull/235193)（XL，waiting on author）提供从已连接 App 保存和纠正事实的机制，是最接近落地的 feature PR，有望进入下一版本。
- **voice-call 多语言**：[#164965](https://github.com/openclaw/openclaw/issues/164965) 经典呼叫强制 en-US，等待产品决策。
- **不可绕过的出站策略强制**：[#56349](https://github.com/openclaw/openclaw/issues/56349)（安全预发送保证）为老牌安全需求，涉及多通道架构重构，暂无 PR。
- **iOS/macOS 个人身份与 Shared owner 共存**：[#162164](https://github.com/openclaw/openclaw/issues/162164) 有贡献地图跟踪、部分 slice 已合并，是活跃路线图项。
- **统一超时配置**：[#233846](https://github.com/openclaw/openclaw/pull/233846)（Split 2 of 4，依赖 #233844 已入 main）说明超时偏好正在系统性落地。

## 7. 用户反馈摘要

- **痛点一：长会话必然劣化**。多个用户（[#209573](https://github.com/openclaw/openclaw/issues/209573)：17 天 79,127 事件、[#216716](https://github.com/openclaw/openclaw/issues/216716)：`/new` 不轮转 session id、[#233391](https://github.com/openclaw/openclaw/issues/233391)：一次保存重读整个聊天窗口）独立证实长会话导致每 turn 延迟增长、缓存击穿、内存饥饿。这是最高频的真实痛点。
- **痛点二：升级路径不可靠**。Windows npm→托管迁移（[#213334](https://github.com/openclaw/openclaw/issues/213334)）、macOS APFS 设备号变化（[#197910](https://github.com/openclaw/openclaw/issues/197910)）、循环拒绝的 update（[#235905](https://github.com/openclaw/openclaw/pull/235905) 意在修复）说明自托管用户的升级体验仍脆弱。
- **痛点三：多模型路由与鉴权复杂**。Codex 相关问题密集（[#204135](https://github.com/openclaw/openclaw/issues/204135)、[#218342](https://github.com/openclaw/openclaw/issues/218342)、[#193115](https://github.com/openclaw/openclaw/issues/193115)），订阅路由与 relay 要求的交互让用户困惑。
- **正面信号**：用户愿意提供极其详尽的复现与源码级分析（issue 质量高、标签体系完善），并主动提交大量带截图与 proof 的 PR（如 [#235814](https://github.com/openclaw/openclaw/pull/235814)、[#235872](https://github.com/openclaw/openclaw/pull/235872)），社区贡献健康度优秀。

## 8. 待处理积压

以下高影响 Issue 长期无维护者响应或无 fix PR，建议优先关注：

- [#200224](https://github.com/openclaw/openclaw/issues/200224)（P0，beta 升级阻塞）— 需要产品决策
- [#173204](https://github.com/openclaw/openclaw/issues/173204)（P0，Control UI 无法添加 agent）— 需要复现信息，但 2 月+ 未推进
- [#164800](https://github.com/openclaw/openclaw/issues/164800)（P0，更新停滞）— 用户提供过 sanitized artifacts，仍在等待
- [#156571](https://github.com/openclaw/openclaw/issues/156571)（P1，磁盘泄漏）— 更新至今日但无修复
- [#130257](https://github.com/openclaw/openclaw/issues/130257) / [#130247](https://github.com/openclaw/openclaw/issues/130247)（P2/P3，stale，成本归因与 cron 终止条件）— 标记 stale 但核心诉求未被回应
- [#56349](https://github.com/openclaw/openclaw/issues/56349)（安全，outbound policy 保证）— 9 个月+，建议纳入安全路线图明确表态

**建议**：积压中 P0 释放阻塞类问题应优先于新功能合入；长会话性能主题（#185111、#209573、#216716）应作为一个统一架构工作项立项，而非分散修补。

---
*数据来源：GitHub Issues/PRs API，统计窗口 2026-12-29 至 2026-12-30。*

---

## 横向生态对比

# 个人 AI 助手开源生态横向对比分析报告
**数据窗口：2026-12-29 至 2026-12-30**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**高吞吐、深水区**阶段：两个头部项目日更新量均达千条级（Issues + PRs 合计各 500/500），社区贡献从“功能堆叠”转向**可靠性、安全边界与成本可观测性**的工程化攻坚。共性信号清晰：重度用户正把 agent 当作长期运行的基础设施（23 万事件会话、3 GB 数据库、7×24 voice call），倒逼项目解决会话架构、升级路径与凭据隔离等系统级问题。同时，Windows/多端一致性与非英语（尤其中文）社区诉求成为被长期忽视的洼地。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开/活跃 275 / 关闭 225，关闭率 45%） | 500（新开/活跃 413 / 关闭 87，关闭率 ~17%） |
| PR 更新（24h） | 500（待合并 306 / 合并·关闭 194） | 500（待合并 302 / 合并·关闭 198） |
| Release | v2026.12.23（209 commits / 183 PRs / **69 contributors**，约 1-2 周一版） | v1.1.2 canary（canary 通道增量发布，含 Desktop 安装包） |
| Issue 关闭率 | **45%**，消化能力强 | 17%，新开 issue 增速远超关闭 |
| P0/P1 待响应 | **5 个 P0 无 fix PR**（升级/迁移阻塞为主） | 2 个 P1 无 fix PR（Android Live Mode、godmode 安全） |
| 健康度评估 | 高吞吐 + 积压压力，**维护者响应是瓶颈** | 高增长 + 快速扩张，**评审容量与 Windows 质量是瓶颈** |

两项目日活跃量几乎持平（约 1,000 条/日），但结构不同：OpenClaw 关闭率是 Hermes 的 2.6 倍，消化更成熟；Hermes 新开 issue 占比 83%，处于用户涌入期。

---

## 3. OpenClaw 在生态中的定位

**优势：**
- **多通道架构广度**：Telegram/IRC/Mattermost/飞书（Hermes 侧）/voice-call/多端 App（Android/iOS/macOS/Linux/Web UI）全覆盖，是“部署在用户生活中”的助手，而非“开发者 CLI”。
- **发布节奏与贡献基数**：单版本 69 contributors、183 PRs，1-2 周稳定一版，社区工程化程度更高。
- **安全纵深**：命令审批重确认（#235806）、沙箱路径绕过封堵（#233652）、并发呼叫限额（#234961）——安全以 PR 形式实际落地，而非停留在 issue。

**技术路线差异：** OpenClaw 重心在**网关/多端/托管更新基础设施**（Gateway exit 78、Control UI、托管更新 Doctor 均为核心议题）；Hermes 重心在**本地 agent 运行时与技能自改进**（skills、slash 命令、TUI、~/.hermes 学习状态）。OpenClaw 的 P0 积压几乎全是“升级与部署可靠性”；Hermes 的热点几乎全是“本地运行时质量”。

**规模对比：** 活跃度同量级；Hermes 背靠 Nous Research 且 star 基数大（104k+），OpenClaw 贡献者基数（单版 69 人）更广、更去中心化。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw 证据 | Hermes 证据 | 共性诉求 |
|---|---|---|---|
| **Windows 平台系统性缺陷** | #208720（聊天分钟级准备） | #126622、#136223、#174927、#91099（文件/插件/SSH/进程四个层面） | Windows 缺乏 CI 覆盖，是被共同忽视的一等公民化需求 |
| **凭据与安全边界收紧** | 沙箱读策略、审批强化等 5+ 安全 PR | 凭据隔离 PR 浪潮（#179542、#178541 等 5 个在途）+ godmode P0 告警 | 子进程/插件/工具链中的凭据泄漏面治理是行业共识方向 |
| **Token/上下文成本工程** | #185111（19-25s 快照读取）、#130257（成本归因 $0.04 vs $14.11） | #13332（全量 schema 14,000 tokens → 语义预选） | 上下文注入与会话数据成本是重度用户共同痛点 |
| **升级/更新流程可靠性** | #200224、#164800、#213334 | #74885（git reset --hard 毁用户提交） | 自托管 agent 的“可升级性”尚无成熟范式 |
| **语音/实时模式可靠性** | #164979（GPT-Live 时序）、voice-call 限额 | #172541（Android 协议更名致 Live Mode 不可用） | realtime 协议演进快，客户端跟进滞后是共性风险 |
| **中文/非英语社区** | — | #12961（中文本地化，10 评论，大量中文用户 issue） | 中文用户基数大但官方支持缺位，是明确的市场空白 |

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 产品形态 | 多通道、多端、Gateway 中心的“常驻助手基础设施” | 本地运行时 + TUI/Desktop 的“开发者向自主 agent” |
| 核心卖点 | 多端一致性、托管部署、Scribes 知识库自动维护 | 技能自改进、slash 命令热生效、Discord 频道级记忆 |
| 目标用户 | 自托管重度用户、全平台设备持有者 | 技术型用户（issue 质量极高、自带根因分析） |
| 差异化风险 | 长会话性能是**架构级**负债（最高频真实痛点） | 自改进“规则污染”（#136931）是核心卖点的双刃剑 |
| 独有方向 | 不可绕过的出站策略（#56349）、ACP 子运行成本归因 | 混合式工具预选、~/.hermes 自动备份（29👍 最高票） |

---

## 6. 社区热度与成熟度

- **质量巩固阶段：OpenClaw**。关闭率 45%、版本节奏稳定、issue 标签体系完善——但 5 个 P0 无 fix PR、stale issue 诉求未回应，显示**成熟项目进入“积压 > 产出”临界区**，需要架构级立项（长会话工作项）而非补丁。
- **快速迭代/扩张阶段：Hermes**。新开 issue 413 条/日、canary 通道高频发布、维护者亲自提交竞品基准 issue（#165640）——典型的抢增长阶段，代价是关闭率仅 17% 和 302 个待评审 PR 的容量压力。
- 两项目 issue 报告质量均属一流（附复现、根因分析、proof），反映用户群体技术素养高、社区贡献文化健康。

---

## 7. 值得关注的趋势信号

1. **“长会话问题”是行业性架构课题**：多用户独立证实会话随时间必然劣化（79k 事件、/new 不轮转、全量重读）。agent 开发者应在早期设计会话轮转、快照增量化与 context 上限的**预截断**策略，而非事后修补。
2. **凭据隔离正成为 agent 安标配基**：两个生态同日出现 10+ 个凭据泄漏面修复。子进程环境裁剪（AWS keys 剔除）、媒体目录白名单、审批门不可绕过——建议 agent 框架作者将“凭据最小暴露”内建为默认行为。
3. **成本可观测性从 nice-to-have 变为刚需**：$0.04 vs $14.11 的归因偏差、14k tokens 的 schema 注入，说明用户开始用“每 turn 成本”评估 agent——token 计量/归因 API 将是基础设施级需求。
4. **自改进 agent 需要“质量门控”**：一次性 workaround 被固化为规则（Hermes #136931）预示所有自主学习型 agent 都需要区分持久经验与临时修复的元数据层。
5. **Windows 与中文是尚未瓜分的增量市场**：两个生态中相关诉求均长期积压且用户基数可见，谁先系统性补齐（CI 矩阵 + i18n）即可获得增长红利。
6. **升级路径是被低估的核心竞争力**：自托管用户流失的直接原因是“更新即翻车”。可回滚、配置兼容性检查（OpenClaw exit 78 教训）、不破坏用户本地修改的更新机制，值得作为 agent 项目的第一优先级工程项。

---

*数据来源：GitHub Issues/PRs API（经各项目日报汇总），统计窗口 2026-12-29 至 2026-12-30。对比结论基于单日快照，趋势判断建议结合多期数据验证。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 · 2026-12-30

---

## 1. 今日速览

- 过去 24 小时项目保持**极高活跃度**：Issues 更新 500 条（新开/活跃 413，关闭 87），PR 更新 500 条（待合并 302，已合并/关闭 198），是典型的高吞吐社区节奏。
- 昨日发布 1 个新版本 **v1.1.2 canary（canary.20261229T064713Z）**，包含 Hermes Desktop 各平台安装包。
- 社区讨论焦点集中在 **Windows 平台兼容性**（文件写入、插件更新）、**安全边界收紧**（AWS 凭据隔离、godmode skill 移除）以及**技能自改进质量**等核心方向。
- PR 侧出现明显的**安全加固浪潮**：多位贡献者（尤其 @c2h5oh）集中清理子进程环境中的凭据泄漏面。
- 整体项目健康度良好：issue 关闭率约 17%，PR 消化率高，维护者响应及时。

---

## 2. 版本发布

**Hermes Agent v1.1.2+canary（2026-12-29）**
- Release: https://github.com/NousResearch/hermes-agent/releases
- 提供 Hermes Desktop 下载（macOS Apple Silicon DMG 等）。
- 属于 canary 通道增量发布，未见标注破坏性变更；生产环境用户建议停留在稳定通道，canary 用户可按常规流程升级。
- 详细 changelog 以 release 页面为准（数据中仅见下载表头）。

---

## 3. 项目进展

今日合并/关闭的 PR（共 198 条合并/关闭，以下为重点）：

- **[#51245 (CLOSED)](https://github.com/NousResearch/hermes-agent/pull/51245) fix(feishu): markdown 表格渲染** — 升级到 Interactive Card schema 2.0，修复飞书平台表格降级为纯文本的问题（标记为 duplicate / 已在 main 实现）。
- **[#91099 (CLOSED)](https://github.com/NousResearch/hermes-agent/pull/91099) fix(gateway): Windows 看门狗退出监管** — 修复 Task Scheduler 无法观察 VBS 启动的 gateway 真实进程导致 `RestartOnFailure` 失效的问题。
- **[#173533](https://github.com/NousResearch/hermes-agent/pull/173533) tui-gateway 13 项修复** — 来自只读代码审计，覆盖并发 prompt 准入、隔离轮次对账、广播卸载，是今日体量最大的稳定性 PR。
- **[#153014](https://github.com/NousResearch/hermes-agent/pull/153014) Discord 频道级记忆** — 记忆插件学习线程父频道，跨线程共享记忆（移植自 oh-my-hermes#2465）。
- **[#153004](https://github.com/NousResearch/hermes-agent/pull/153004) /reasoning、/yolo 热生效** — 修复 slash.exec 路径只改显示不改实际会话状态。

**评估**：今日进展以**稳定性与安全加固**为主，辅以 TUI/网关体验修复，无大型架构变更，属于稳健迭代日。

---

## 4. 社区热点（按评论数排序）

| Issue | 评论 | 热点诉求 |
|---|---|---|
| [#126622](https://github.com/NousResearch/hermes-agent/issues/126622) Windows write_file 永久拒绝 | 18 | `_file_version` 的 st_ctime_ns 来源不一致导致 Windows 全卷写入永久失败，P2，9月至今未修，用户持续追讨 |
| [#136931](https://github.com/NousResearch/hermes-agent/issues/136931) 技能自改进回归 | 15 | 自主技能学习把一次性 workaround 固化为规则，要求区分持久经验与临时修复 |
| [#165640](https://github.com/NousResearch/hermes-agent/issues/165640) 基准测试不启用时钟预算（P2，维护者 @teknium1 提交） | 10 | 定时基准中 Hermes 探索到超时仍不产出交付物，带预算提醒的 harness 以约 60% 成本反超 |
| [#148318](https://github.com/NousResearch/hermes-agent/issues/148318) Desktop 会话点击替换 main 标签页 | 10 | 标签页路由语义混乱，聚焦体验痛点 |
| [#12961](https://github.com/NousResearch/hermes-agent/issues/12961) 中文本地化请求 | 10 | 104k+ stars 项目缺乏官方中文支持（文档/CLI/报错） |

---

## 5. Bug 与稳定性（按严重程度）

**P1**
- **[#172541](https://github.com/NousResearch/hermes-agent/issues/172541) Android 移动端 GPT-Live 实时模式拒绝连接** — 客户端发送 `session.input_audio.mute` 未按新协议更名，直接导致 Live Mode 不可用。暂未见对应 fix PR，**建议优先处理**。
- **[#118780](https://github.com/NousResearch/hermes-agent/issues/118780) godmode skill 触发企业端点安全 P0 告警** — 安全扫描判定为恶意行为真阳性，社区要求从仓库移除。尚无 fix PR。

**P2**
- **[#126622](https://github.com/NousResearch/hermes-agent/issues/126622) Windows write_file 永久拒绝** — 18 条评论，长期未修。
- **[#165640](https://github.com/NousResearch/hermes-agent/issues/165640) 基准超时不写交付物** — 维护者本人提交，竞品对比直接相关。
- **[#74885](https://github.com/NousResearch/hermes-agent/issues/74885) Desktop 更新死循环** — `git reset --hard` 销毁用户本地提交，导致 `behind > 0` 无限循环更新。
- **[#174927](https://github.com/NousResearch/hermes-agent/issues/174927) Windows Desktop SSH 连接 Linux 失败** — 探测成功但主连接失败，12-23 新报。
- **[#136223](https://github.com/NousResearch/hermes-agent/issues/136223) Windows 插件更新 WinError 32** — MCP server 运行时目录重命名被锁。
- **[#60440](https://github.com/NousResearch/hermes-agent/issues/60440) write_file/patch 绕过 skills.write_approval 审批门** — 权限安全相关。

**安全修复 PR 已在途**（未合并）：
- [#179130](https://github.com/NousResearch/hermes-agent/pull/179130) 媒体目录白名单可暴露凭据存储与聊天历史
- [#179542](https://github.com/NousResearch/hermes-agent/pull/179542) / [#127631](https://github.com/NousResearch/hermes-agent/pull/127631) 浏览器子进程剔除 AWS 凭据
- [#178361](https://github.com/NousResearch/hermes-agent/pull/178361) skill/bundle slash 命令遵守 admin/user 权限策略
- [#178541](https://github.com/NousResearch/hermes-agent/pull/178541) Photon sidecar 与 npm install 不携带 Hermes 凭据

**已修复**：[#14024](https://github.com/NousResearch/hermes-agent/issues/14024) FTS5 连字符查询 "no such column"（已关闭）。

---

## 6. 功能请求与路线图信号

- **[#13332](https://github.com/NousResearch/hermes-agent/issues/13332)（9评论，4👍）混合式工具预选（语义+关键词）** — 默认 30+ 工具全量 schema 注入约 14,000 tokens，RAG 式 schema 注入可显著降本。sweeper 标记 destination: plugin-catalog，code-confirmed，**纳入概率较高**。
- **[#12238](https://github.com/NousResearch/hermes-agent/issues/12238)（29👍，全列表最高）内置 ~/.hermes/ 自动备份与版本控制** — 用户呼声最强的功能请求，防止 agent 学习状态丢失。
- **[#14327](https://github.com/NousResearch/hermes-agent/issues/14327) 按平台独立模型配置** — code-confirmed + destination:core，多平台异构模型需求明确。
- **[#69659](https://github.com/NousResearch/hermes-agent/issues/69659) WhatsApp 桥接暴露历史/联系人 API** — value: high。
- **[#12961](https://github.com/NousResearch/hermes-agent/issues/12961) 中文本地化** — 长期高频请求，大量中文社区用户（#13924、#13849 等均为中文用户提交）。
- **[#13083](https://github.com/NousResearch/hermes-agent/issues/13083) TELEGRAM_ALLOW_BOTS** — Telegram 官方已支持 bot-to-bot，对齐现有 DISCORD_ALLOW_BOTS。

---

## 7. 用户反馈摘要

**真实痛点**：
- **Windows 用户是被忽视的群体**：今日高热度 bug 中多个为 Windows 专属（#126622、#136223、#174927、#91099），涵盖文件系统、插件更新、SSH、进程监管四个互不相干的层面，说明 Windows 路径缺乏系统性 CI 覆盖。
- **技能自改进是双刃剑**（#136931、#137276）：自主学习的核心卖点正在产生“规则污染”——用户认可能力但要求质量门控。
- **桌面端更新机制破坏用户定制**（#74885）：`git reset --hard` 与用户 hot-patch 工作流直接冲突。
- **TUI 细节体验持续打磨**（#153057、#145773、#142304）：链接可点击、Markdown 渲染、历史召回等，社区贡献热情高。

**正面信号**：issue 报告质量普遍很高（附环境、复现、根因分析），413 条新开/活跃 issue 反映用户群体在快速扩张且技术素养高。

---

## 8. 待处理积压（提醒维护者关注）

| 条目 | 年龄 | 状态 |
|---|---|---|
| [#126622](https://github.com/NousResearch/hermes-agent/issues/126622) Windows write_file P2 | 3 个月，18 评论，今日仍活跃 | **无 fix PR，最高优先** |
| [#12238](https://github.com/NousResearch/hermes-agent/issues/12238) 数据备份功能，29👍 | 8 个月 | 无对应 PR |
| [#74885](https://github.com/NousResearch/hermes-agent/issues/74885) 更新死循环 P2 | 5 个月，今日仍活跃 | 未解决 |
| [#13332](https://github.com/NousResearch/hermes-agent/issues/13332) 工具预选，4👍 | 8 个月 | sweeper code-confirmed 但 partial |
| [#14181](https://github.com/NousResearch/hermes-agent/issues/14181) 共享 runtime 0600 权限 P2 | 8 个月 | 仍 open |
| [#21532](https://github.com/NousResearch/hermes-agent/issues/21532) CDP 标签页泄漏 P2 | 7 个月 | fix 标记 priority-7，待落地 |
| [#172541](https://github.com/NousResearch/hermes-agent/issues/172541) Android GPT-Live P1 | 12 天，5👍 | 新 P1，需尽快认领 |

**总评**：项目吞吐与健康度处于一流开源水准；主要风险点是 Windows 平台系统性缺陷长期积压、两个 P1（移动端 Live Mode、godmode 安全审计）缺乏响应，以及 canary 发布节奏下 302 个待合并 PR 的评审容量压力。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*