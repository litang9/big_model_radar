# OpenClaw 生态日报 2026-12-19

> Issues: 455 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-18 23:40 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目日报 — 2026-12-19

## 1. 今日速览

OpenClaw 过去 24 小时保持高活跃度：Issue 更新 455 条（新开/活跃 254，关闭 201），PR 更新 500 条（待合并 236，已合并/关闭 264），且发布 2 个新版本（2026.12.15 正式版 + 2026.12.18-beta.1）。关闭数与新增数基本持平，说明维护者清积压的速度足以跟上社区报告节奏，项目健康度良好。今日 PR 流以中小型修复与性能优化为主（大量来自 @vincentkoc 与 @roboclaw-bot），聚焦缓存/前缀稳定性、Gateway 性能和升级安全；同时社区持续围绕大 Session 的上下文开销与 prompt-cache 失效问题展开高热度讨论。

## 2. 版本发布

**v2026.12.18-beta.1**（[Release](https://github.com/openclaw/openclaw/releases)）
- 切换至 Knowledge，可一次性为所有 Agent 导入已保存记忆，或仅对选中 Agent 导入 LanceDB 记忆（#223912 / #215320，感谢 @daniel-lxs）
- 会话创建者可对访客的工具调用进行一次性批准，或允许其在后续会话中继续使用该工具
- 迁移注意：涉及记忆系统切换（memory-core → Knowledge），配套 PR #226674 会在升级时退役剩余 Dreaming 任务与日记控件——若配置目录不可写，升级后可能出现遗留调度任务，建议检查配置目录写权限

**v2026.12.15**（正式版）
- iPhone 端新增 Side Chat，可在不打断 Agent 工作的情况下询问已保存的对话（#220405）
- ACP Agent 工作中发送的修正可在回合中途生效（若其支持 steering，#218270）

## 3. 项目进展

今日已合并/关闭 264 个 PR，代表性进展：

- **缓存与性能**：#227528（已关闭）保持未变更会话分支的缓存，修复跨会话缓存失效；#227526（已关闭）复用文件摘要，避免同连接重复读取 transcript；#227537（已关闭）usage 全量刷新复用 checkpoint 索引，减少 8.6 万条记录的重复读取
- **升级与 Doctor 可靠性**：#227557 Doctor 维护权限在 owner 作用域内复查；#227546 Doctor 明确报告"无安全临时目录"而非误导性"interrupted"；#226674 升级时退役 Dreaming 残留任务
- **渠道修复**：#227261 Slack 刷新后避免多余连接；#227513（待合并）停止重放已答复的 Slack 线程批次
- **CI/架构防线**：#227549 恢复包体积/启动开销检查并报告架构回归；#227519 修复 composer recovery E2E 注册

整体看，今日以“修稳定性 + 补 CI 防线 + 性能扫尾”为主，与 beta 版本发布节奏吻合。

## 4. 社区热点

- **[#185111](https://github.com/openclaw/openclaw/issues/185111)**（32 评论，P1）：23 万事件的 Telegram 会话每次上下文快照读取耗时 19–25 秒——大 Session 读取路径是最痛的社区议题
- **[#143017](https://github.com/openclaw/openclaw/issues/143017)**（28 评论）：用户用生产流量实测 2130 万 cache-write tokens，归纳持久会话重写前缀的五种方式；与 #209249、#198634、#210733 共同构成“prompt-cache 前缀稳定性”问题群
- **[#181662](https://github.com/openclaw/openclaw/issues/181662)**（25 评论）：npm 更新期间 Gateway 停机约 19 分钟且逐版恶化——自托管用户对升级停机时间高度敏感
- **[#150238](https://github.com/openclaw/openclaw/issues/150238)**（22 评论，关联 PR 已开）：Skill Workshop 复用前台会话上下文，超大 Session 场景缺少预算/跳过策略，社区在等产品决策
- **[#209231](https://github.com/openclaw/openclaw/issues/209231)**（20 评论）：docs.openclaw.ai 不显示适用版本，多数用户跑的是 release 而非 main，文档可信度受质疑

## 5. Bug 与稳定性

| 严重度 | Issue | 状态 |
|---|---|---|
| P1 | [#169797](https://github.com/openclaw/openclaw/issues/169797) 单 CPU 主机 Gateway 内存 2.5×、启动/首答 3–5× 回归（crash-loop） | 待维护者审查，需 info |
| P1 | [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载在主线程重拷全部依赖，2.5–11.7 秒卡顿 | 待维护者审查 |
| P1 | [#211218](https://github.com/openclaw/openclaw/issues/211218) 升级 2026.12.1 后 GitHub 发布失败（缺 verified_email_json 列，schema 迁移缺失） | source-repro，未见 fix PR |
| P1 | [#201592](https://github.com/openclaw/openclaw/issues/201592) 回合运行中普通入站消息仍触发 SqliteTranscriptMutationConflictError 杀死回合 | 待审查 |
| P1 | [#213522](https://github.com/openclaw/openclaw/issues/213522) WhatsApp 渠道每 10 分钟精确断连（status=500） | needs-info |
| P2 | [#155119](https://github.com/openclaw/openclaw/issues/155119) 子代理最终答案丢失 + deliveryStatus 卡 pending | 待审查 |
| P2 | [#207443](https://github.com/openclaw/openclaw/issues/207443) memory-core deep dreaming 永远无法晋升（配置矛盾） | 相关 PR #226674 退役 Dreaming，可能以移除方式解决 |

已关闭的重要 Bug：#203442（升级激活 Doctor 失败，P0）、#226640（内部导出触发依赖检查失败）、#195362/#195281（更新失败报告）。

## 6. 功能请求与路线图信号

- **[#212013](https://github.com/openclaw/openclaw/issues/212013)**：拆分 systemAgent 的“Gateway 维护”与“默认流量归属”职责——配置语义重构，可能进入下一版本
- **[#225429](https://github.com/openclaw/openclaw/pull/225429)**（XL，待合并）：SSH 设备作为 Command center 与聊天命令目标——已 ready for maintainer look，落地概率高
- **[#210387](https://github.com/openclaw/openclaw/pull/210387)**：Settings 中展示本地模型运行时（Ollama/LM Studio/Llama）与远程 provider 并列，needs proof
- **[#195553](https://github.com/openclaw/openclaw/issues/195553)** Signal 原生投票、**[#217241](https://github.com/openclaw/openclaw/issues/217241)**（已关闭）iOS“Agent 完成”推送通知——渠道/客户端补齐类需求稳定推进
- **[#213426](https://github.com/openclaw/openclaw/issues/213426)** 向工具插件暴露主机验证的 Discord guild/channel 类型，涉及安全审查，需评审
- 结合 beta.1 的 Knowledge 迁移方向，记忆系统统一化是当前明确的路线图主线（#226674、#222218 系列）

## 7. 用户反馈摘要

- **满意点**：版本节奏快、修复响应快（264 个 PR 处理量）、机器人辅助 PR（roboclaw-bot）持续产出带复现证据的修复
- **核心痛点**：
  - **成本焦虑**：多个高热度 Issue 均指向 prompt-cache 失效带来的真实账单增加（21.3M cache-write tokens 的实测数据），用户要求“确定性缓存行为”而非概率性
  - **自托管升级体验**：升级停机 19 分钟、schema 迁移漏列、Doctor 误报——升级路径是信任痛点
  - **消息丢失类回归**：子代理完成丢失、回合被入站消息杀死等 session-state 问题反复出现，影响生产可用性判断
  - **文档与版本脱节**：跑 release 的用户无法判断文档描述是否适用，期待版本标注

## 8. 待处理积压

- **[#51860](https://github.com/openclaw/openclaw/issues/51860)**（3 月至今，stale，2 👍）：macOS LaunchAgents 硬编码导致免登录启动不可用——家庭服务器场景的关键诉求，长期无响应
- **[#143017](https://github.com/openclaw/openclaw/issues/143017)**（9 月，28 评论，已提供生产级复现数据）：仍标 not-repro-on-main，建议重新评估
- **[#164979](https://github.com/openclaw/openclaw/issues/164979)** GPT-Live 外呼问候顺序错误（#85846 仅修了 OpenAI Realtime）——voice 用户长期等待
- **[#195436](https://github.com/openclaw/openclaw/issues/195436)** 成功完成后连发 11 条未送达系统通知，损害产品观感
- **[#209231](https://github.com/openclaw/openclaw/issues/209231)** 文档版本标注——低工程成本、高用户收益，建议优先排期

---

*数据来源：OpenClaw GitHub（2026-12-18 24 小时窗口）。总体判断：项目吞吐量高、修复闭环快，主要风险集中在 prompt-cache 经济性、升级可靠性两条线上，均有活跃社区证据支撑，建议维护者优先处理已带 source-repro 标签的 P1 项。*

---

## 横向生态对比

# 个人 AI 助手开源生态横向对比分析报告（2026-12-19）

*数据窗口：2026-12-18 24 小时，来源：OpenClaw、Hermes Agent GitHub 动态*

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**高频迭代与工程化收敛并行**的阶段：头部项目日均 Issue/PR 更新均达到 400–500 条量级，发布节奏以“周级正式版 + canary/beta 通道”为常态。竞争焦点从功能堆叠转向**运行时可靠性**——上下文/缓存经济性、升级路径安全、多渠道交付稳定性成为社区最高热度议题。同时，两个项目都在向“平台化”演进：插件 SDK、Agent 市场/发布机制、记忆系统统一（Knowledge/memory-core）等生态基建密集落地，标志着从单机工具向可分发 Agent 生态的转型。自托管重度用户（多 profile、单 CPU、家庭服务器）是当前反馈最尖锐、也最能暴露架构短板的群体。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新总量 | 455 | 500 |
| Issue 新开/活跃 | 254 | 416 |
| Issue 关闭 | 201 | 84 |
| Issue 关闭率 | ~44%（消化能力强） | ~17%（backlog 累积） |
| PR 更新总量 | 500 | 500 |
| PR 待合并 | 236 | **353（积压偏高）** |
| PR 合并/关闭 | 264 | 147 |
| Release | 2（正式版 + beta） | 2（稳定版 + canary） |
| 健康度评估 | 高吞吐、闭环快、清积压跟上报告节奏 | 活跃度极高，但 review 容量与合并需求存在缺口，性能类 P1 积压需警惕 |

**关键差异**：OpenClaw 关闭/新增比接近 1:1，问题消化能力优于 Hermes（约 1:5）；Hermes 待合并 PR 多出 50%，合并吞吐是其瓶颈。

## 3. OpenClaw 在生态中的定位

**优势：**
- **修复闭环速度**：单日处理 264 个 PR，P0 级升级失败（#203442）当日关闭；机器人辅助（roboclaw-bot）产出带复现证据的修复，工程效率领先
- **社区证据治理**：source-repro 标签机制、生产级 token 实测数据（2130 万 cache-write tokens）进入 Issue 流，社区质量高
- **发布节奏**：正式版与 beta 双通道并行，且 beta 含迁移指引（配置目录写权限检查）

**技术路线差异：**
- OpenClaw 当前主线是**记忆系统统一化**（memory-core → Knowledge，#226674/#222218 系列），并推进多渠道治理（Slack/WhatsApp/Signal/Telegram）与 ACP steering 交互
- Hermes 主线是**插件生态 SDK 化**（类型化 hermes_sdk）、Agent 市场/发布 CLI，以及 Windows/Linux 安装健壮性

**社区规模对比**：双方活跃度同一量级，但 OpenClaw 社区讨论更集中于**成本与性能经济学**（prompt-cache、大 Session），Hermes 更集中于**客户端 UX 与多 profile 运维**——反映 OpenClaw 生产流量占比更高。

## 4. 共同关注的技术方向

| 方向 | 具体诉求 | 涉及项目 |
|---|---|---|
| **大 Session / 上下文读取性能** | 23 万事件会话快照读取 19–25s（OpenClaw #185111）；Gateway 全量重读会话历史致 CPU 线性增长（Hermes #146643，已修） | 两者 |
| **升级路径可靠性** | 升级停机 19 分钟、schema 迁移漏列（OpenClaw #181662/#211218）；Windows ACL 遍历 56 万文件不可中断（Hermes #143124） | 两者 |
| **空闲资源开销** | 单 CPU Gateway 内存 2.5× 回归（OpenClaw #169797）；Gateway 空闲烧 0.5–1.2 核（Hermes #156339） | 两者 |
| **多渠道消息可靠性** | WhatsApp 精确断连、子代理消息丢失（OpenClaw）；cron 投递渲染为用户消息、移动端语音不走 STT（Hermes） | 两者 |
| **本地模型兼容** | 本地运行时与远程 provider 并列展示（OpenClaw #210387）；Ollama 上下文钳到 4096（Hermes #43900） | 两者 |
| **Agent 生态分发** | SSH 设备命令中心（OpenClaw #225429）；agent 市场 publish/update/withdraw CLI（Hermes #172869） | 两者 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多渠道网关（Telegram/WhatsApp/Slack/Signal）、记忆系统（Knowledge）、访客权限治理 | 桌面/移动客户端体验、Kanban 任务生命周期、插件 SDK、发布管线 |
| 目标用户 | 生产部署、多渠道运营的自托管重度用户；对 token 成本敏感 | 桌面优先的个人用户（含中文社区）、多 profile 家庭部署 |
| 技术架构 | Gateway + ACP Agent + 记忆/缓存分层，强调 prompt-cache 前缀稳定性 | Gateway + Desktop + 移动端 + Microsoft Store/Docker 全渠道分发，Python 插件体系 |
| 痛点特征 | 成本经济学、升级停机、schema 迁移 | GIL/多路复用并发、Windows 安装器、UI 回归 |

## 6. 社区热度与成熟度

- **快速迭代阶段**：Hermes Agent——416 条新 Issue/日、v1.0.7 一次性落地 148 PR，功能扩张快，但关闭率 17%、353 PR 待合并、Desktop 重设计回归 tracker（#163051）显示**速度优先于收敛**
- **质量巩固阶段**：OpenClaw——关闭/新增持平、CI 架构防线重建（#227549 包体积/启动开销检查）、Doctor 误报修正，显示**工程治理成熟度更高**；但长期积压（#51860 三月 stale、#143017 生产数据被标 not-repro-on-main）暴露 triage 误判风险
- 共同短板：文档版本标注（OpenClaw #209231）、Voice/移动端质量均处于生态最弱一环

## 7. 值得关注的趋势信号

1. **成本确定性成为第一性需求**：用户从“能不能用”转向“缓存行为是否确定可预算”——2130 万 cache-write tokens 实测数据进入 Issue，意味着 Agent 项目的经济性指标正在被用户当 KPI 审计。Agent 开发者应把 prompt-cache 前缀稳定性作为架构级约束，而非优化项。
2. **升级即信任**：两个项目最尖锐的 P1 都在升级路径（停机时长、schema 迁移、ACL）。自托管生态中，“可平滑升级”正在成为选型的决定性因素——蓝绿升级与迁移预检（Doctor 类工具）是标配方向。
3. **Agent 生态平台化**：Agent 市场/发布 CLI（Hermes）、跨设备命令中心（OpenClaw SSH）、访客工具授权（OpenClaw）共同指向“Agent 作为可分发资产”的下一阶段，权限与安全审查（如 Discord 类型暴露 #213426）将随之成为瓶颈。
4. **插件 SDK 类型化**：Hermes 的 hermes_sdk 拒绝 218 个遗留内部 import，提示插件生态正从“能调内部接口”走向正式 API 契约——第三方插件作者应尽早绑定 SDK 而非内部路径。
5. **重度自托管用户是压力测试源**：多 profile、单 CPU、家庭服务器场景暴露的问题（GIL 饥饿、LaunchAgents 硬编码）是规模化前的预警信号，建议开发者在设计早期纳入资源受限场景的 CI 基准。

---

**总结**：OpenClaw 以修复闭环和工程治理见长，适合生产环境选型参考；Hermes 以客户端体验和分发管线见长，处于功能快速扩张期。两者共同面临的三条主线——缓存经济学、升级可靠性、Agent 平台化——即是 2026 年末个人 AI 助手生态的技术议程。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-19

## 1. 今日速览

Hermes Agent 保持极高活跃度：过去 24 小时内 Issues 更新 500 条（新开/活跃 416、关闭 84），PR 更新 500 条（待合并 353、合并/关闭 147），叠加两个新版本发布（v1.0.7 稳定版 + canary 构建），项目处于高强度迭代周期。Issue 关闭率约 16.8%，合并/关闭占 PR 活动的约 29%，显示维护团队在推进修复的同时 backlog 仍在累积（353 个待合并 PR 值得关注）。热点话题集中在 gateway 性能、Desktop 交互体验与 Windows 安装/更新路径。整体健康度：**活跃偏高，但性能类 P1 积压需要警惕**。

## 2. 版本发布

**[v1.0.7](https://github.com/NousResearch/hermes-agent/releases)** — 2026-12-17 发布的补丁版本：
- 汇总自 v1.0.6 以来合并的 **148 个 PR** 至稳定通道
- 覆盖所有分发渠道：macOS .dmg/.zip、Windows 安装器、Linux AppImage、Microsoft Store、CLI、Docker 与 Hermes Cloud
- 定位为 patch release，无破坏性变更公告；升级可按常规通道平滑进行

**[canary.20261218T064609Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases)** — 12-18 的 canary 构建，附完整多平台下载表，供早期测试用户验证 v1.0.7 之后合入 main 的改动。

⚠️ 迁移注意：Linux 用户升级时应先关闭 Desktop（见 issue #148036），Windows 管理员权限更新有 ACL 修复长耗时问题（#143124，正在修复中，见下文 PR 部分）。

## 3. 项目进展

今日 147 个 PR 合并/关闭，重要方向：

- **Cron 空会话修复**：[#172834](https://github.com/NousResearch/hermes-agent/pull/172834)（P1）修复 monitor/wake-gated tick 在检查前就开满会话的问题——直接对应长期 issue [#140222](https://github.com/NousResearch/hermes-agent/issues/140222)
- **Windows 安装健壮性**：[#172730](https://github.com/NousResearch/hermes-agent/pull/172730) Startup 网关 exit 75 后可自恢复；[#172748](https://github.com/NousResearch/hermes-agent/pull/172748) 将 ACL 修复限时 10 分钟且不再阻塞启动（rescue #145990/#145894）
- **Desktop 发送键自定义**：[#172742](https://github.com/NousResearch/hermes-agent/pull/172742)（P1）支持 Enter / Cmd+Enter / 仅按钮发送——回应呼声最高的中文社区需求 [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) 与 [#52952](https://github.com/NousResearch/hermes-agent/issues/52952)
- **共享回复发布流**：[#172866](https://github.com/NousResearch/hermes-agent/pull/172866) `--publish folder:DIR` 带 scope 预览与 y/N 确认
- **Agent 市场/发布 CLI**：[#172869](https://github.com/NousResearch/hermes-agent/pull/172869) 支持 profile publish/update/withdraw 并预览变更
- **Python 插件 SDK**：[#172688](https://github.com/NousResearch/hermes-agent/pull/172688) 引入类型化 `hermes_sdk`，拒绝 218 个遗留内部 import，是插件生态的重要基建
- **安全加固**：[#172765](https://github.com/NousResearch/hermes-agent/pull/172765) 要求 sqlite3 3.55+ 以防损坏 schema 内容泄入恢复流
- **Kanban 稳定性**：[#172871](https://github.com/NousResearch/hermes-agent/pull/172871) 保留托管 worker 退出原因；[#166258](https://github.com/NousResearch/hermes-agent/pull/166258) 阻止已完成卡片重复投递失败通知

整体推进：cron/kanban 生命周期、Windows 安装、Desktop UX 三条线均有实质收敛，v1.0.7 落地 148 个 PR 说明主干合并节奏稳定。

## 4. 社区热点

| Issue | 评论 | 诉求分析 |
|---|---|---|
| [#146643](https://github.com/NousResearch/hermes-agent/issues/146643) Gateway 全量重读会话历史 | 26（已关闭） | 多会话规模下 CPU 与超时随存储线性增长，是 gateway 性能的代表性痛点，今日关闭说明修复已落地 |
| [#121095](https://github.com/NousResearch/hermes-agent/issues/121095) browser_exec 残留 daemon 进程 | 24 | 长期 P1，浏览器后端进程无空闲回收，影响后台资源占用，持续活跃但尚无明确 fix PR |
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) Desktop 重设计回归 tracker | 20（👍4） | 12-02 新 UI 设为默认后的系统性回归追踪，社区对改动节奏有摩擦 |
| [#138836](https://github.com/NousResearch/hermes-agent/issues/138836) Kanban 投递策略缺口 | 20 | 通知/唤醒/压缩连续性整合 issue，反映通知语义尚未收敛 |
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) Enter 发送可配置 | 14（👍9） | 中文社区最高 👍 需求，对应已提交的 #172742，即将满足 |

## 5. Bug 与稳定性（按严重度）

**P1**
- [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) macOS 15 profiles 多路复用下 GIL 饥饿，69–84% 时间在 take_gil，exit 75 循环重启 — 无 fix PR，**高危**
- [#156339](https://github.com/NousResearch/hermes-agent/issues/156339) Gateway 空闲烧 0.5–1.2 核（12 profile homes）— 无 fix PR
- [#140222](https://github.com/NousResearch/hermes-agent/issues/140222) cron monitor 每次静默 tick 产生空会话 — ✅ fix PR #172834 已提交
- [#143124](https://github.com/NousResearch/hermes-agent/issues/143124) Windows elevated update ACL 遍历 562k 文件不可中断 — ✅ fix PR #172748/#145990 进行中
- [#143502](https://github.com/NousResearch/hermes-agent/issues/143502) ACP 会话中配置的 MCP server 立即报"not connected" — 无 fix PR
- [#167160](https://github.com/NousResearch/hermes-agent/issues/167160) macOS computer_use 签名 allowlist 拒绝捆绑 driver — 无 fix PR

**P2**
- [#46082](https://github.com/NousResearch/hermes-agent/issues/46082) Dashboard 内存泄漏至 5.2GB 被 OOM kill — 长期未修
- [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) iOS GPT-Live 有声无任务交接
- [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) Android 语音消息作为文件附件、未经 STT
- [#151619](https://github.com/NousResearch/hermes-agent/issues/151619) Safari 长提示 Web Lock >1024 字符导致挂起（upstream 原因）
- [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) Ollama 上下文静默钳到 4096 token

**新近关闭（修复验证中）**：#146643（gateway 全量重读）、#143653（chat -q 会话源 Literal）、#156992（压缩摘要时间戳）、#148036（更新时 Linux Desktop SIGTRAP 崩溃）。

## 6. 功能请求与路线图信号

大概率进入下一版本：
- **Enter/Ctrl+Enter 发送键自定义**：#172742 已标 P1 + ci-reviewed，直接回应 #49422/#52952
- **Cron 空会话修复**：#172834（P1, ci-reviewed）

可能纳入：
- **共享回复发布** #172866、**agent 发布 CLI** #172869（构建共享 agent 生态的信号）
- **插件类型化 SDK** #172688 —— 插件生态从内部 allowlist 转向正式 SDK 是明确的架构方向
- **跨会话 intercom 本地消息** [#81885](https://github.com/NousResearch/hermes-agent/issues/81885)（👍4）符合多 agent 协作趋势，但尚无对应 PR
- **移动端 i18n 17 语言** [#148341](https://github.com/NousResearch/hermes-agent/issues/148341)（👍2）：桌面/网页已有翻译基础，迁移成本可控
- **web_extract 批量部分失败救援** #147328，已被维护者跟进

## 7. 用户反馈摘要

- **多 profile 高级用户是最大痛点来源**：GIL 饥饿、空闲 CPU 占用、多路复用 scope 错误（#146428）均来自重度自托管用户
- **Desktop 消息输入是高频摩擦点**：中文社区反复要求换行/发送键可配置（“极易误触发”），英文用户同样抱怨无法多行输入
- **移动端 beta 质量待提升**：语音消息不走 STT、cron 投递渲染为用户消息、GPT-Live 交接失败，均为 12 月新报
- **本地模型用户受阻**：Ollama 上下文钳制导致截断与乱码重试，上游兼容性问题长期悬置
- **正面信号**：#146643、#148036 等高互动 issue 的关闭显示维护者对社区反馈响应较快；v1.0.7 全渠道同步发布被用户视为发布流程成熟的体现

## 8. 待处理积压（提醒维护者关注）

| 条目 | 状态 | 风险 |
|---|---|---|
| [#121095](https://github.com/NousResearch/hermes-agent/issues/121095) browser daemon 残留（P1） | 9 月起未修 | 进程泄漏持续累积 |
| [#46082](https://github.com/NousResearch/hermes-agent/issues/46082) Dashboard OOM（P2） | 6 月起未修 | 长跑用户稳定性 |
| [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) Ollama 4096 ctx（P2, cause/upstream） | 6 月起 | 本地模型社区流失风险 |
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) GIL 饥饿（P1） | 11 月起 | 与 #156339 同根，建议统一立项 |
| [#96715](https://github.com/NousResearch/hermes-agent/issues/96715) config set 误报 242 个 key | 8 月起 | 用户对配置系统信任度 |
| [#81885](https://github.com/NousResearch/hermes-agent/issues/81885) intercom feature | needs-decision | 路线图待定 |
| PR 积压 | 353 待合并 | 合并吞吐与 review 容量需匹配 |

**结语**：项目节奏健康、发布管线成熟，v1.0.7 落地了大量社区关切（发送键、Windows 安装、cron 生命周期）。核心风险集中在 gateway 多 profile 性能与移动端 beta 质量，建议下一迭代优先 GIL/空闲 CPU 一揽子修复。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*