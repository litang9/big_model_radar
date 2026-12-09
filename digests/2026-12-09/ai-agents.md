# OpenClaw 生态日报 2026-12-09

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-09 04:44 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-09

## 1. 今日速览

OpenClaw 今日保持高活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 351，关闭 149），PR 更新 500 条（待合并 292，已合并/关闭 208），并发布 3 个新版本（2026.12.5、2026.12.6-beta.2、2026.12.6-beta.3）。项目迭代节奏密集，beta 通道与稳定通道并行推进，重点集中在**会话可靠性、Gateway 证书续期、升级迁移稳定性**三大方向。社区贡献生态（clawsweeper 机器人自动分级、roboclaw/tideclaw bot 提交 PR）运转成熟，但**升级路径（Doctor/SQLite 迁移）相关的 P0 问题积压明显**，是当前最突出的健康度风险。

---

## 2. 版本发布（3 个）

### v2026.12.6-beta.3
- **更可靠的会话**：云端新建会话保留首个排队回合；子代理等待在请求方完成后正确关闭；大会话列表分页完整（#214186, #213880, #212095）
- 迁移注意：仍在 beta 通道，生产环境建议继续留在 2026.12.5

### v2026.12.5（稳定版）
- **Gateway 证书续期保持客户端连接**：在替换证书链尚未生效、已过期或不适用于服务器认证时，继续使用最后可用证书（#212733, #212837, #212941, #213287, #213851, #213953）
- 对自建/中继部署用户是重要可靠性修复

### v2026.12.6-beta.2
- **重启后聊天不中断**：保留已确认的后续跟进与子代理结果；恢复的工作保持在原请求方的权限范围内（#211352, #212145, #212137）
- 与 beta.3 的会话修复形成递进，建议关注 beta.3（包含全部累积修复）

---

## 3. 项目进展

今日 PR 侧 208 条合并/关闭，重点进展：

- **移除 Dreaming 后台合成功能**（#215381，XL）：从原生发行版剥离 Dreaming 的调度、命令与界面，普通 memory 功能保留——一次大规模产品形态精简
- **Claude 订阅接入不替换 API 访问**（#216242，P1，security-sensitive）：连接对话框新增 "Use my Claude subscription" 订阅登录路径，避免用户误配按量计费 API
- **Codex 框架子代理可查看父会话图片**（#216345）：修复 WebChat 中 sessions_spawn 子代理收到图片缺失提示的问题
- **Slack 最终答案回传频道**（#216560，已关闭）：修复 replyToMode: "first" 导致最终答案只进线程的问题
- **Git 重装保留未推送提交**（#216574）：修复 Bash 安装器 reset 分支导致提交只能从 reflog 恢复的数据丢失风险
- **错误文案系统性重写**（@Patrick-Erichsen 系列 PR：#216275/216276/216277/216279/216286/216291–216295 等）：覆盖 Settings、Models、OpenClaw ID、composer、toast、GitHub/MCP 连接等 UI 错误提示，区分“已观察结果”与“未确认状态”
- **网关读权限 UX**（#216561）：无 operator.read 权限的连接不再全量轮询被拒（此前团队部署 2 小时产生 3,330 次拒绝调用）
- **Codex app-server 升级至 0.175.0**（#216570）

整体判断：错误提示全面打磨 + 订阅接入等高价值功能落地，项目在发布节奏和细节质量上均稳步前进。

---

## 4. 社区热点（按评论数排序）

| Issue | 评论 | 核心诉求 |
|---|---|---|
| [#197083](https://github.com/openclaw/openclaw/issues/197083) P0 | 42 | npm 升级 11.1→11.3 后 Doctor WAL 校验失败，`state-migrated-no-rollback` 拒绝回滚，升级卡在半完成态 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) P0 | 26 | Linux ext4 上 WAL sidecar inode 被替换导致 B-tree 损坏 + SIGKILL，生产事故级 |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) P0 | 21 | beta 拒绝已废弃的 heartbeat 配置，但 stable 删除该配置又重新开启心跳——配置迁移死局 |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) P2 | 15 | Android 通知 QoL（会话感知、来源标签、跨设备抑制），作者已声明放弃实现，仅留提案 |
| [#187264](https://github.com/openclaw/openclaw/issues/187264) | 13 | 非 owner 的 Slack 共享构建者无法在同一会话持久化 CI 检查点，涉及安全边界设计 |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) P1 | 13 | Signal 渠道工具调用前的助手文本被静默丢弃（message-loss，自 2026-07 起未解决） |

**趋势分析**：评论热度最高的问题集中在**升级/SQLite 状态管理链路**，用户对“升级后不可回滚且验证失败”的模式反应强烈，是社区信任的主要消耗点。

---

## 5. Bug 与稳定性（按严重度）

### P0（含 release-blocker / data-loss）
- [#197083](https://github.com/openclaw/openclaw/issues/197083) 升级后 WAL 校验失败、半完成态 — **无 fix PR**
- [#207162](https://github.com/openclaw/openclaw/issues/207162) WAL inode 替换 → 数据损坏 + 崩溃循环 — **无 fix PR，需维护者审查**
- [#216472](https://github.com/openclaw/openclaw/issues/216472)（今日新增）Doctor 将 FTS5 隐藏列误判为多余列，抛 SqliteSchemaMismatchError，导致网关停机 — 待补充信息
- [#215330](https://github.com/openclaw/openclaw/issues/215330) 大 SQLite 检查副本超 180s 固定 deadline，稳定版更新反复失败 — 无 fix PR
- [#213334](https://github.com/openclaw/openclaw/issues/213334) Windows npm 迁移到 managed release 后所有权误判 — 无 fix PR
- [#214403](https://github.com/openclaw/openclaw/issues/214403) database-schema-preflight 更新失败 — 无 fix PR
- [#191010](https://github.com/openclaw/openclaw/issues/191010) 畸形共享状态库阻塞恢复，含 data-loss — 无 fix PR
- [#184773](https://github.com/openclaw/openclaw/issues/184773) 首装残留 onboarding gateway 持有插件租约约 4.5 分钟

### P1
- [#196219](https://github.com/openclaw/openclaw/issues/196219) transcript_events UNIQUE 约束冲突导致 "couldn't finish this reply"（并发写入）
- [#213920](https://github.com/openclaw/openclaw/issues/213920) acpx 原生 harness 命中 360s watchdog，无 transcript recorder
- [#90840](https://github.com/openclaw/openclaw/issues/90840) 子代理原始输出直接投递给聊天用户（回归，2026-06 起）
- [#194024](https://github.com/openclaw/openclaw/issues/194024) 完成的 spawn 子代理停留 pending
- [#215546](https://github.com/openclaw/openclaw/issues/215546)（已关闭）Android/Termux 状态库锁死阻塞 channels add
- [#216366](https://github.com/openclaw/openclaw/issues/216366) ACP 聊天 rewind 后无法继续 — **有可队列修复，fix-shape-clear**

### 其他值得注意
- [#211218](https://github.com/openclaw/openclaw/issues/211218) 2026.12.1 升级后 GitHub 发布因缺 `verified_email_json` 列失败（schema 迁移遗漏）
- [#216203](https://github.com/openclaw/openclaw/issues/216203) CLI 忽略 `gateway.env` 除非 `~/.openclaw/.env` 存在 — 有 linked PR
- [#215528](https://github.com/openclaw/openclaw/issues/215528) 转录 worker 90s 退役导致下一回合多 3.6s 延迟 — **对应 PR #216566 已提交（保温 worker 池）**

**结论**：升级/Doctor 链路的 P0 无一有 fix PR，是当前最严重的稳定性缺口。

---

## 6. 功能请求与路线图信号

可能进入下一版本的信号（有 PR 或 bot 直接实现）：
- **保存的 Secret 匹配推荐**（[#214065](https://github.com/openclaw/openclaw/issues/214065)，P0）→ 已有 linked PR，连接 provider 时可按名选用已存 token
- **Android 模型刷新重试**（[#213419](https://github.com/openclaw/openclaw/issues/213419)）→ PR #216569 已 ready for maintainer
- **插件卡片显示 "Sign in" 状态**（PR #216571）
- **Codex 原生回放的图片预算**（[#187972](https://github.com/openclaw/openclaw/issues/187972)，stale）与 **MCP 延迟发现**（[#202199](https://github.com/openclaw/openclaw/issues/202199)）——需 product decision

仅提案、无实现迹象：
- Android 通知 QoL（#143387，作者已撤回）
- 非 owner 同会话调度（#187264，需安全审查）
- 本地模型超时归因（[#215404](https://github.com/openclaw/openclaw/issues/215404)）
- iOS 硬件键盘发送快捷键（[#138614](https://github.com/openclaw/openclaw/issues/138614)，自 2026-09 未响应）

---

## 7. 用户反馈摘要

**痛点集中区**：
1. **升级即冒险**：多个用户描述“更新 → Doctor 失败 → 拒绝回滚 → 系统处于半新半旧态”的循环（#197083, #205202, #215330, #214403），1.3 GiB 级 SQLite 用户尤为受影响
2. **消息丢失不可见**：Signal 文本丢弃（#101793）、QQ 原始 worker 输出直投（#90840）、Twilio 三秒挂断（#191214）——跨渠道投递质量参差
3. **本地/小众模型体验差**：context 窗口过小通过 setup 检查（#211005）、观察者摘要对本地模型是裸 JSON 无任务框架（#211199）、超时无法定位（#215404）
4. **权限边界不透明**：Mattermost 按钮点击降权（#211992，已关闭）、Teams 委托被拒（#197338）、后续回合缺 operator.admin scope（#216151）

**满意点**：版本节奏快（beta.2/beta.3 针对会话恢复的迭代明显响应用户反馈）；clawsweeper 自动分级与 bot PR 流水线让问题进入 triage 很快；错误文案重写系列反映团队重视“不确定性表达”。

---

## 8. 待处理积压（维护者关注）

- **#101793**（P1，2026-07 起，message-loss）Signal 文本丢弃 — 长期 no-new-fix-pr
- **#90840**（P1，2026-06 起）子代理输出泄漏到聊天 — 需 product decision
- **#167862**（P2，2026-10 起）`before_agent_finalize` revise 被忽略 — fix-shape-clear 但无 PR
- **#179698**（P2）cron 历史 `usageFamilySessionIds` 导致 maxDiskBytes 永不回收 — 磁盘持续增长
- **#204970**（P2）cold storage 转录完全退出 sessions_search，三处独立排除逻辑
- **#191010**（P0，data-loss）畸形状态库阻塞恢复
- **#184773**（P0）首装租约争用 4.5 分钟
- **#211005**（P0）本地模型 context 过小通过安装检查 — 通用修复仍未做（仅 LM Studio 有阈值）
- PR 侧：#148676（stale，waiting on author）多回合 usage 回归测试

**建议优先级**：升级/Doctor 链路（尤其大 SQLite 场景的 deadline 与 WAL 校验）应作为下一稳定版的核心议题；当前 5 个 P0 升级阻塞均无 fix PR，与密集的发布节奏形成反差。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比报告（2026-12-09）

## 1. 生态全景

本报告覆盖的两个头部项目今日均处于高活跃高峰：OpenClaw（500 Issues + 500 PR 更新、3 个版本发布）与 Hermes Agent（442 Issues + 500 PR 更新、v1.0.0 里程碑）合计处理近千条社区动态，表明个人 AI 助手/自主智能体赛道已进入**规模化生产使用阶段**。生态整体呈现“功能快速扩张与底层可靠性债并行”的典型特征——双方都在消息渠道集成（Telegram/Slack/Signal/Teams）、会话生命周期管理、多 provider 接入上密集投入，但同时都被 **SQLite 单文件状态库在重负载下的锁冲突、迁移损坏、数据完整性问题**所困扰。社区反馈的共同重心正从“能不能用”转向“升级是否安全、长期运行是否稳定、数据是否可信”，这是生态走向成熟的标志，也是下一阶段竞争的核心战场。

## 2. 各项目活跃度对比

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 351，关闭 149） | 442（新开/活跃 340，关闭 102） |
| PR 更新（24h） | 500（待合并 292，合并/关闭 208） | 500（待合并 286，合并/关闭 214） |
| 今日 Release | 3 个（2026.12.5 稳定版 + beta.2/beta.3） | 1 个（**v1.0.0 "Olympus Release"**） |
| 发布模式 | 稳定/beta 双通道，密集迭代 | 里程碑式，带测试豁免发布 |
| 自动化机器人 | clawsweeper 分级 + roboclaw/tideclaw bot PR | bot 提交 Windows 工具链修复（#166612/613） |
| CI 健康度 | 未披露红灯 | ⚠️ canary 7 jobs 失败（#163973，46 评论） |
| 最突出风险 | **5 个 P0 升级阻塞均无 fix PR**（Doctor/WAL/SQLite 链路） | Kanban/SQLite bug 集群 + 286 条待 review PR |
| 健康度评估 | **高吞吐、高发布频率，但 P0 积压与发布节奏形成反差** | **量到质节点，但发布工程与数据完整性是短板** |

## 3. OpenClaw 在生态中的定位

**优势**：
- **发布节奏最快**：单日 3 版本、稳定/beta 双通道并行，对用户反馈的响应速度（如 beta.2/beta.3 针对会话恢复的递进修复）明显优于里程碑式发布。
- **运营基础设施成熟**：clawsweeper 自动分级 + bot PR 流水线使 351 条新 Issue 能快速进入 triage，社区工程化程度领先。
- **细节质量投入**：错误文案系统性重写（@Patrick-Erichsen 十余个 PR）、“已观察结果 vs 未确认状态”的区分，体现对 UX 严谨性的重视。
- **商业化通道清晰**：Claude 订阅接入（#216242）显示其与上游模型商业生态的整合能力。

**风险与差距**：
- 升级路径是最大软肋：#197083、#207162 等 5 个 P0 均无 fix PR，“升级即冒险”是社区信任的主要消耗点，1.3 GiB SQLite 用户受影响最深。
- 相比 Hermes 由创始人亲自定义产品方向（#158538 主动式任务调度），OpenClaw 的路线更多由 issue 驱动，部分长期问题（#101793 自 2026-07、#90840 自 2026-06）缺乏 product decision 推进。

**技术路线差异**：OpenClaw 重 Gateway 证书/中继自建部署与企业团队场景（operator 权限、Slack 共享构建）；Hermes 重桌面端体验与 Kanban/cron 自动化任务编排。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **SQLite 状态库可扩展性** | #207162（WAL inode/B-tree 损坏）、#197083（WAL 校验）、#215330（大库 180s deadline）、#216472（schema 误判） | #23717（RFC 可插拔 SessionDB PG/MySQL，12 👍）、#155151（WAL 重复写入）、#133834（大 WAL 阻塞事件循环） | **两项目最强共振点**：单文件 SQLite 已成规模瓶颈，热更新/多进程锁冲突与数据损坏频发 |
| 升级/迁移安全性 | Doctor 链路 5 个 P0 | v1.0.0 带豁免发布、#129370 更新 teardown 竞态 | 用户要求“可回滚、可验证、不半完成”的升级路径 |
| 跨渠道消息投递可靠性 | Signal 文本丢弃（#101793）、QQ 输出泄漏（#90840）、Slack 答案回传（#216560） | Telegram 洪水控制（#131937）、控制标记泄漏（#134461） | 消息不丢、不泄、不错投 |
| 后台任务/cron 韧性 | — | #157341（单次 WS 失败即暂停）、#127468（pause 不彻底） | fire-and-forget 不保险，要求任务级容错 |
| 多 Provider 接入治理 | Claude 订阅路径（#216242）、本地模型超时归因（#215404） | Gemini 迁移至 google 插件（v1.0.0） | 订阅 vs API 计费路径清晰化、本地/小众模型体验对齐 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 渠道集成广度（Signal/QQ/Slack/Teams/Mattermost）、Gateway/中继部署、Codex 框架子代理 | Kanban 任务编排、cron 自动化、桌面端体验、主动式任务调度愿景 |
| 目标用户 | 自建/团队部署用户、企业 operator 场景 | 重度个人用户、多 profile 主机、桌面端用户 |
| 产品形态 | 功能做减法（移除 Dreaming 后台合成，#215381） | 功能做加法（插件目录生态、spec-driven 插件 0.9.6 等） |
| 架构重心 | Gateway 证书续期可靠性、升级迁移链路 | SessionDB 可插拔化（RFC 进行中）、浏览器/终端安全边界 |
| 阶段定位 | 密集迭代期（beta 通道快速试错） | 稳定化期（v1.0.0 后进入质量巩固） |

## 6. 社区热度与成熟度

**活跃度分层**（以 Issue/PR 吞吐为标尺）：
- 两个项目均处于第一梯队（442–500 条/日更新量级），社区规模相当。

**成熟度判断**：
- **OpenClaw：快速迭代期**。149 Issue 关闭、3 版本/日的节奏显示交付能力强，但“关闭 149 vs 新开 351”意味着净积压在增长，且 P0 无 fix PR 的模式提示质量巩固尚未跟上速度。
- **Hermes Agent：质量巩固期**。v1.0.0 里程碑 + 创始人主导的下一阶段愿景（#158538）标志进入稳定阶段，但带豁免发布、canary 红灯（46 评论热度第一）和 286 条待 review PR 表明发布工程与 review 积压是巩固期的核心债务。

**共同观察**：两项目的评论区热度均被“可靠性类”问题占据（OpenClaw 升级死局 42 评论、Hermes canary 红灯 46 评论），而非新功能——用户群体的重心已系统性转向生产可用性。

## 7. 值得关注的趋势信号

1. **SQLite 是当前智能体运行时的“阿喀琉斯之踵”**：两项目不约而同在 WAL、锁冲突、schema 迁移、大库 deadline 上踩坑，Hermes 的可插拔 SessionDB RFC（PG/MySQL，12 👍）预示生态将从嵌入式单文件库向可插拔存储层迁移。**对开发者的启示：状态存储层应尽早抽象接口，不要把 SQLite 假设硬编码进核心逻辑。**

2. **“升级安全”正在成为产品竞争力**：OpenClaw 的社区信任消耗（升级死局、不可回滚）与 Hermes 的豁免发布形成对照——用户对“半完成态、无回滚”的容忍度趋近于零。可回滚迁移、预检（preflight）验证、大库场景专项测试将成为标配需求。

3. **主动式/后台任务编排是下一阶段产品方向**：Hermes 创始人发起的主动式任务调度（#158538）、OpenClaw 的 cron 历史磁盘回收问题（#179698）、双方 cron worker 韧性问题，均指向“从被动应答到自主调度”的演进，而任务级容错（fire-and-forget 不可接受）是其前置条件。

4. **计费/接入路径透明化**：OpenClaw 的“Use my Claude subscription”反映用户对误配按量 API 的真实焦虑；订阅 vs API 的接入选择正成为 onboarding 的关键 UX 决策点。

5. **安全机制的“误伤治理”需求上升**：Hermes 的终端守卫误杀 CLI、blocklist 误杀 shell 函数定义，OpenClaw 的权限边界不透明投诉——社区诉求是“更聪明的判定而非更严的拦截”，提示安全设计需要引入上下文感知而非规则黑名单。

6. **社区工程自动化是被低估的护城河**：clawsweeper 分级 + bot PR 流水线让 OpenClaw 在同等人力下维持更高 triage 效率；Hermes 的 canary 红灯持续追踪 issue（46 评论）也显示发布工程透明化本身即是社区信任建设手段。

**给技术决策者的一句话总结**：选型上，OpenClaw 适合需要渠道广度与快速迭代的团队部署场景（但升级窗口需谨慎规划、避开大 SQLite 库），Hermes 适合重度个人自动化与桌面场景（但需关注 v1.0.0 豁免项与 Kanban 数据完整性）；两者共同的 SQLite 瓶颈意味着重度数据用户应关注各自的 SessionDB 演进路线。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-09**

---

## 1. 今日速览

Hermes Agent 今日迎来里程碑：正式发布 **v1.0.0 "The Olympus Release"**，项目进入稳定版本阶段。社区活跃度极高：过去 24 小时 Issues 更新 442 条（新开/活跃 340，关闭 102），PR 更新 500 条（待合并 286，合并/关闭 214），吞吐量表明维护团队与社区均处于高负荷运转状态。CI/发布侧仍有隐忧——canary 流水线红灯（7 个失败 job），且 v1.0.0 是以“豁免部分测试”方式发布的。社区讨论热点集中在桌面端资源占用、Kanban 数据完整性与会话/Profile 生命周期等长期系统性议题。

---

## 2. 版本发布

### v1.0.0 — "The Olympus Release"（今日发布）

**发布状态：带豁免发布**。发布说明明确标注以下测试被豁免（waived）：

- `Full CI pipeline / Python tests / e2e` 出现 test-harness 红灯，但产品路径已人工验证：
  - **核心 Gemini e2e 失败**：该 provider 已迁移至 google plugin（在 #166103 中被移除），测试未同步更新；
  - **一次性 flake**：meta-ai catalog-refresh 出网偶发失败（#166114）；
  - Windows x64 应用内更新路径（说明被截断，需关注发布页完整说明）。

**迁移注意事项：**
- 如果使用 Gemini 相关 provider，请注意其已迁移至 google 插件体系，自定义集成或依赖旧路径的配置需核查；
- e2e 测试豁免意味着升级到 v1.0.0 的重度 CI 用户应先在预发环境验证关键路径。

---

## 3. 项目进展

今日合并/关闭 214 条 PR，代表性进展（多为近期关闭、今日完成收尾）：

- **Gateway 消息投递稳定性**（@0xble 系列修复集中落地）：
  - [#133834](https://github.com/NousResearch/hermes-agent/pull/133834)：异步委派账本写入移出事件循环，避免大 WAL 数据库上阻塞 gateway——直指 #130797 启动/运行慢的根因之一；
  - [#131937](https://github.com/NousResearch/hermes-agent/pull/131937)：Telegram 洪水控制下工具进度保持单一气泡；
  - [#134461](https://github.com/NousResearch/hermes-agent/pull/134461)：隐藏用户可见的 `LOOP_COMPLETE` 控制标记。
- **会话与目标质量**：[#126989 类] [#126981](https://github.com/NousResearch/hermes-agent/pull/126981) goal 完成判定基于已记录的工具结果取证，减少误判。
- **安全边界**：[#126889](https://github.com/NousResearch/hermes-agent/pull/126889) 浏览器支付卡授权仅在页面实际可接受卡输入时弹出。
- **插件目录运营**：catalog 类 PR（#166620 spec-driven-data-analysis 0.9.6、#166616 whale re-pin v1.1.0、#166614 DVC banner）持续推进生态扩展。
- **Windows 开发体验**：机器人提交的 #166612/#166613 修复 Windows git hooks 与工具链发现，开发者体验改善。

整体看，项目在 gateway 消息投延、会话状态与安全边界三条主线上稳步推进，加上 v1.0.0 的落地，可视为一次“量到质”的节点。

---

## 4. 社区热点

| Issue | 热度 | 主题 |
|---|---|---|
| [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) | 46 评论 | canary 红灯（7 jobs 失败），今日持续更新 |
| [#127647](https://github.com/NousResearch/hermes-agent/issues/127647) | 42 评论 | 桌面端空闲资源消耗追踪（macOS） |
| [#105758](https://github.com/NousResearch/hermes-agent/issues/105758) | 35 评论 | 终端生命周期守卫误杀 Node.js CLI |
| [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) | 30 评论 / 12 👍 | RFC：可插拔 SessionDB（PG/MySQL） |
| [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) | 25 评论 | 主动式任务调度（创始人 @teknium1 发起） |

**诉求分析：**
- **canary 红灯**（#163973）46 条评论反映发布工程是当前最紧张战场，与 v1.0.0 豁免发布相互印证；
- **#23717**（12 👍）描述的“热更新死亡螺旋”——`git pull` 时共享 `state.db` SQLite 锁冲突——是重度用户核心痛点，PostgreSQL/MySQL 支持呼声强烈；
- **#158538** 由项目创始人亲自发起，定义“Hermes 自主识别日程并创建需用户批准的任务卡”的主动式愿景，是下一阶段产品方向的强信号；
- **#127647** 追踪 macOS 空闲 CPU/GPU/内存消耗，与其子问题 #122413（空闲 ~0.8 核）持续占据桌面用户注意力。

---

## 5. Bug 与稳定性

按严重程度排列：

**P1（高）**
- [#155151](https://github.com/NousResearch/hermes-agent/issues/155151) 压缩（compaction）重复写入 transcript 行，导致桌面端重复渲染、搜索/记忆膨胀——数据完整性受损，Windows SQLite WAL 场景。暂未见对应 fix PR。

**P2（中）**
- [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) canary 7 jobs 红（追踪中，工作流自动更新）
- [#157341](https://github.com/NousResearch/hermes-agent/issues/157341) 一次瞬时 gateway WS 失败即导致 cron worker 退出、任务暂停
- [#156335](https://github.com/NousResearch/hermes-agent/issues/156335) Linux：board 移除不隔离在途 writer，写入可落入已归档/删除的 board
- [#143908](https://github.com/NousResearch/hermes-agent/issues/143908) Windows：gateway 持有 SQLite 句柄时 board 删除/归档报 500（与 #156335 同族）
- [#99270](https://github.com/NousResearch/hermes-agent/issues/99270) MCP 客户端将数组元素包装为 `{item: …}`，破坏所有数组类型参数
- [#130797](https://github.com/NousResearch/hermes-agent/issues/130797) 多 profile 主机上 CLI/gateway 启动缓慢——**部分由已关闭 PR #133834 缓解**
- [#152798](https://github.com/NousResearch/hermes-agent/issues/152798) 桌面端会话取消置顶被其他客户端的陈旧 pin 列表覆盖回
- [#143653](https://github.com/NousResearch/hermes-agent/issues/143653) kanban/cron 环境下 `chat -q` 因 session source 标签校验失败
- [#107998](https://github.com/NousResearch/hermes-agent/issues/107998) 1Password 集成解锁报"no session token"
- [#132444](https://github.com/NousResearch/hermes-agent/issues/132444) 硬性 blocklist 误杀 shell 函数定义与反引号文本

**值得注意的形态**：Kanban/SQLite 数据完整性类 bug（#156335、#143908、#75444 无限弹跳）呈集群出现，或提示该子系统需要架构级 review。

---

## 6. 功能请求与路线图信号

| 需求 | 位置 | 落地可能 |
|---|---|---|
| 可插拔 SessionDB（PG/MySQL） | [#23717](https://github.com/NousResearch/hermes-agent/issues/23717)，12 👍，needs-decision | 社区呼声高，v1.x 候选大项 |
| 主动式任务调度 | [#158538](https://github.com/NousResearch/hermes-agent/issues/158538)，创始人发起 | **路线图强信号**，v1.0 后方向 |
| Kanban 外部 CLI worker 派发（Claude Code/Codex） | [#70547](https://github.com/NousResearch/hermes-agent/issues/70547) | 已有 spawn_fn seam，工程基础就绪 |
| 内存压力阈值可配置 | [#90713](https://github.com/NousResearch/hermes-agent/issues/90713) | 小改动、ZFS 用户明确痛点 |
| 韩语 UI 支持 | [#33512](https://github.com/NousResearch/hermes-agent/issues/33512) | i18n 框架已在，属贡献友好型 |
| Profile 生命周期系统化 | [#155595](https://github.com/NousResearch/hermes-agent/issues/155595) | 跨 issue 大追踪，进行中 |

相关已见 PR：#153328（Kanban GitHub 验收前预取 profile secrets）与 #70547 的凭证/派发链路直接相关；#110776（tool_search 非英文分词修复）显示 i18n 正在从 UI 层深入到工具层。

---

## 7. 用户反馈摘要

- **痛点集中在“重负载场景”**：多 profile 主机启动慢（#130797）、多客户端 pin 冲突（#152798）、大量会话用户在新 portal 侧栏只能看到每 agent 3 个聊天、丢失分组/排序控件（#162911）——重度用户与 UI 重设计之间存在摩擦。
- **可靠性焦虑**：cron worker 单次瞬时故障即暂停（#157341）、`hermes pause` 不能真正停止派发（#127468）、Slack /goal 不自动续跑（#47699）——自动化任务的用户对“fire-and-forget 不保险”普遍不满。
- **安全机制误伤**：终端生命周期守卫与 blocklist 的误报（#105758、#132444）让高级用户的工作流受阻，诉求是“更聪明的判定”而非“更严的拦截”。
- **正面信号**：v1.0.0 里程碑发布、团队对 desktop 资源消耗已建立系统化追踪（#127647 的 triage index 与机制归因），社区对响应质量的耐心可见于大量长 issue 的持续建设性讨论。

---

## 8. 待处理积压

- [#47699](https://github.com/NousResearch/hermes-agent/issues/47699)（6/17 创建）：Slack /goal 续跑问题已 6 个月未关闭；
- [#68001](https://github.com/NousResearch/hermes-agent/issues/68001)（7/20）：x_search 显式禁用被 xAI 凭证自动启用覆盖，仍未解决；
- [#44140](https://github.com/NousResearch/hermes-agent/issues/44140)（6/11，5 👍）：桌面基础 UX（自动滚动、侧栏遮挡）长期未响应，5 个 👍 表明影响面不小；
- [#90713](https://github.com/NousResearch/hermes-agent/issues/90713)（8/20）：内存阈值可配置，低实现成本但 4 个月未决；
- PR 侧：#95401（8/26，desktop 更新搁浅于 parked branch）、#129370（9/30，desktop 更新 teardown 竞态）、#110776（9/14，非英文 tool_search）均超过 2 个月待 review，建议维护者优先 triage。

---

**健康度小结**：v1.0.0 里程碑 + 442/500 的 issue/PR 更新量显示项目处于活跃高峰；风险点为发布工程红灯、Kanban/SQLite 子系统的 bug 集群，以及待 review PR 积压（286 条待合并）对交付节奏的潜在拖累。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*