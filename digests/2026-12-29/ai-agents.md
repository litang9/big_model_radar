# OpenClaw 生态日报 2026-12-29

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-29 02:55 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-29

## 1. 今日速览

OpenClaw 今日保持**高度活跃**状态：过去 24 小时 Issues 更新 500 条（新开/活跃 224，关闭 276，净关闭 +52，处理能力良好）、PR 更新 500 条（待合并 294，已合并/关闭 206）。项目在 v2026.12.22 正式版之后连续发布 3 个 beta 版本（beta.1–beta.3），处于密集的 beta 迭代期。社区贡献活跃，大量外部贡献者（@vyctorbrzezowski、@hannesrudolph、@daniel-lxs、@VACInc 等）提交修复 PR，web-ui/聊天体验与 Knowledge 插件是当前修复主线。整体项目健康度：**高**——关闭速度大于新增速度，PR 合并节奏稳定。

---

## 2. 版本发布（4 个）

### v2026.12.24-beta.3
- 修复共享 Gateway 上重连时清除前一账户已保存聊天、New Session 只显示自己最近会话的问题（修复 [#233714](https://github.com/openclaw/openclaw/issues/233714)，PR #233776 / #178700，感谢 @vyctorbrzezowski、@Marvinthebored、@jjjhenriksen）
- 修复消息恰在回复时发送的边界问题（摘录截断）

### v2026.12.24-beta.2
- 设备聊天在 Gateway 停止或更新中断命令时**保留未保存文件以便恢复**（#232076 / #232378，感谢 @daniel-lxs）
- 长对话在摘要失败后可恢复且不再每条消息后重复摘要，并建议 `/compact`（部分修复 #209573 相关痛点）

### v2026.12.22（正式版）
- 规模较大的一版：**292 commits · 259 PR · 82 位贡献者**
- 发布说明见 [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/20...)。**迁移注意**：正式版建议从 beta.3 或更早 beta 升级前阅读 changelog。

### v2026.11.35（gateway-only extended-stable / LTS 等价版）
- 11 月底版本 + 关键安全更新、可靠性/性能修复、新模型支持。适合追求稳定的生产部署用户。

---

## 3. 项目进展

今日 PR 活动集中在 **web-ui 聊天体验**、**Knowledge 插件**与 **PR review 工具链**三条线：

- **聊天引用与转向（Steer）修复系列**（@vyctorbrzezowski）：[#235176](https://github.com/openclaw/openclaw/pull/235176)（/btw、/side 带引用回复）、[#235186](https://github.com/openclaw/openclaw/pull/235186)（/new 保留引用消息）、[#235223](https://github.com/openclaw/openclaw/pull/235223)（流式文本防重复/防丢选区）、[#235224](https://github.com/openclaw/openclaw/pull/235224)（暂停/Steer 时单一 agent 图标）——web 聊天 UI 打磨集中落地。
- **Knowledge 插件推进**（@VACInc、@samueltardieu）：[#235209](https://github.com/openclaw/openclaw/pull/235209)（超大消息不再永久阻塞 checkpoint 推进）、[#235210](https://github.com/openclaw/openclaw/pull/235210)（跨午夜保留昨日未完成对话）、[#217570](https://github.com/openclaw/openclaw/pull/217570)（XL，保留遗留会话游标）——Knowledge 会话抄写器的稳定性在系统性补齐。
- **安全修复值得关注**：[#234982](https://github.com/openclaw/openclaw/pull/234982)（P1，`#nativeControlAuth` 片段可静默替换活动 Gateway URL，绕过确认对话框——现已仅作为 native-host 提示）。
- **CLI/更新链路**：[#234749](https://github.com/openclaw/openclaw/pull/234749)（update 失败恢复命令保留 --profile）、[#235216](https://github.com/openclaw/openclaw/pull/235216)（Doctor 升级后 Bash completion 守卫块仍可用）。
- **Review 工具链自改善**（@vincentkoc）：[#235150](https://github.com/openclaw/openclaw/pull/235150)、[#235158](https://github.com/openclaw/openclaw/pull/235158)——PR review setup 耗时可观测、复用已有 checkout。
- **多网关/长会话**：[#233407](https://github.com/openclaw/openclaw/pull/233407)（长聊天分支列表首次扫描超时后可重试加载）。

整体评估：今日以小中型修复 PR 为主，功能大项少，属于**beta 收尾打磨期**——与 12.24-beta.3 的发布节奏吻合。待合并 294 条 PR 显示贡献管道充裕，但也提示 review 带宽是瓶颈（维护者自己也提交了改进 review 耗时的 PR）。

---

## 4. 社区热点（评论最多的 Issues）

1. **[#185111](https://github.com/openclaw/openclaw/issues/185111)**（47 评论，P1）— 23 万事件的大型会话，每次上下文快照读取需 19–25 秒，**全量扫描 transcript 后才应用模型上下文限制**。诉求明确：长会话用户（Telegram 重度用户）的核心性能痛点。
2. **[#209231](https://github.com/openclaw/openclaw/issues/209231)**（34 评论，P2）— 系统提示称 docs.openclaw.ai 是“已安装文档的镜像”，但站点实际服务 main 分支，导致 release 用户读到安装版不支持的配置。诉求：**文档按版本发布**。
3. **[#130257](https://github.com/openclaw/openclaw/issues/130257)**（21 评论）— 委托 ACP 子运行的 token/成本无法归因（父轮 $0.04 vs 子运行 $14.14）。多账户/委托场景用户对**成本可观测性**的强烈诉求。
4. **[#130247](https://github.com/openclaw/openclaw/issues/130247)**（20 评论）— Cron 任务无终止条件（--until / --max-runs）。定时任务用户需要生命周期控制。
5. **[#198050](https://github.com/openclaw/openclaw/issues/198050)**（18 评论）— 恢复工具警告导致已成功送达的静默 cron 运行被标记失败并重复报告。
6. **[#231110](https://github.com/openclaw/openclaw/issues/231110)**（17 评论，Android）— Tailscale/Serve 网关短暂重启后，Android 保存的条目断连数小时，只有切换飞行模式才能恢复。
7. **[#76493](https://github.com/openclaw/openclaw/issues/76493)**（16 评论，7 👍，安全相关）— `mcp.servers[].env` schema 拒绝 SecretRef 对象，阻碍安全最佳实践落地。诉求：**secrets 间接引用支持**。

**热点共性**：长会话/大规模数据下的性能退化、多账户与委托场景的成本归因、移动端连接可靠性——都是重度用户的规模化使用问题，而非新手上手问题。

---

## 5. Bug 与稳定性（按严重程度）

| 级别 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **P0** | [#223264](https://github.com/openclaw/openclaw/issues/223264) iOS 双 Gateway 配对，iPhone 每次重启丢失 macOS Gateway token（stable 版 UX 阻断） | OPEN，需信息 | ❌ 无 |
| **P1** | [#198802](https://github.com/openclaw/openclaw/issues/198802) Gateway 堆内存 ~90MB/h 增长：插件缓存保留每代原生命名空间成员映射（含已禁用插件）→ 长期内存泄漏 | OPEN | ❌ 无 |
| **P1** | [#222470](https://github.com/openclaw/openclaw/issues/222470) state DB WAL 被活动写入者替换后 Gateway **重启循环 35 小时（8,190 次）**，无损坏 DB 恢复路径 | OPEN | ❌ 无 |
| **P1** | [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文读取 19–25s（见上文） | OPEN | ❌ 无 |
| **P1** | [#194114](https://github.com/openclaw/openclaw/issues/194114) Gateway 控制的 GPT-Live Talk 通话在首次委托完成后数秒即结束 | OPEN | ❌ 无（queueable-fix 标签已打） |
| **P1** | [#170928](https://github.com/openclaw/openclaw/issues/170928) Windows 2026.10.2 Gateway 启动需 7–9 分钟且就绪后间歇无响应（**回归**） | OPEN | ❌ 无 |
| **P2** | [#233489](https://github.com/openclaw/openclaw/issues/233489) Apple 应用不显示 assistant 发送的图片/语音文件 | OPEN（新，12-26） | ❌ 无 |
| **P2** | [#231900](https://github.com/openclaw/openclaw/issues/231900) 自动化运行历史掩盖了等待 exec 审批导致的超时 | **CLOSED** | ✅ 已处理 |

**已修复/关闭的稳定性问题**：#202954（systemd 稳定版自动更新每 2 小时失败循环，~330 次失败运行）、#201251（更新基线扫描 5409s）、#204150（doctor --fix 自陷进程计数）——更新链路的一批老问题在近期被清理，值得肯定。

---

## 6. 功能请求与路线图信号

- **Knowledge 语义搜索（向量检索）** [#206611](https://github.com/openclaw/openclaw/issues/206611)：复用 memory.search 的 embedding provider，关键词搜索兜底。结合本周 Knowledge 插件修复 PR 密集（#217570、#235209、#235210），Knowledge 是当前投入主线，此功能**纳入概率较高**。
- **SecretRef 支持 MCP env** [#76493](https://github.com/openclaw/openclaw/issues/76493)（7 👍）+ [#215485](https://github.com/openclaw/openclaw/issues/215485)（per-exec secret 注入）：两条安全类请求均挂 needs-security-review，是社区呼声最高的安全主题，有望成体系解决。
- **语音原生传递** [#234859](https://github.com/openclaw/openclaw/pull/234859)：让回复模型直接听到 Ogg 语音（而非仅 transcript）——PR 已开，关联 #209246、#223970，**已进入实现阶段**。
- **订阅配额耗尽后遍历同 provider 其余 profile 再降级** [#195187](https://github.com/openclaw/openclaw/issues/195187)：多账户用户痛点，结合 #233763（400 错误重试信号修复）说明 provider 容错是活跃方向。
- **docs 版本化** [#209231](https://github.com/openclaw/openclaw/issues/209231)：linked-pr-open，修复 PR 已存在。
- **Cron 终止条件** [#130247](https://github.com/openclaw/openclaw/issues/130247)：长期 stale，需产品决策，短期恐难纳入。

---

## 7. 用户反馈摘要

- **满意点**：beta.2 的“未保存文件恢复”与摘要失败恢复直接回应了长对话用户痛点；12.22 正式版 82 位贡献者的参与度获得社区正面反馈；更新失败自动报告（#204014 等）让故障可追踪。
- **痛点 1 — 规模化退化**：多个高评论 issue 指向同一主题——会话/数据库变大后（7GB 状态目录、6 万+消息）各处变慢：上下文读取（#185111）、doctor --lint 无进度提示看似挂起（#203471，树莓派 5）、Windows gateway status 16–22s（#200351）。
- **痛点 2 — 移动端连接脆弱**：Android Tailscale 断连 6 小时（#231110）、iOS 双网关 token 丢失（#223264）、iOS 图片/语音不显示（#233489）——移动端可靠性是当前用户最不满的区域。
- **痛点 3 — 信任与可观测**：委托运行成本无法归因（#130257）、自动化实际在等审批却被记为超时（#231900）、cron 成功却报失败并重复发消息（#198050）——用户在“把 OpenClaw 当无人值守基础设施使用”时，状态报告与事实不符损害信任。
- **典型使用场景**：树莓派/自托管 Linux 长期运行 + Telegram/Discord/Mattermost 渠道 + 定时任务的“个人自动化中枢”是核心用户画像。

---

## 8. 待处理积压（提醒维护者关注）

以下高影响 issue 长期 OPEN 且多数**无 fix PR**，多数卡在 needs-maintainer-review / needs-product-decision：

1. [#185111](https://github.com/openclaw/openclaw/issues/185111)（P1，47 评论，10-26 起）— 大会话上下文读取性能，stale 状态
2. [#130257](https://github.com/openclaw/openclaw/issues/130257) / [#130247](https://github.com/openclaw/openclaw/issues/130247)（8-26 起，bulk-filed 双子）— ACP 成本归因与 cron 终止条件
3. [#198802](https://github.com/openclaw/openclaw/issues/198802)（P1）— Gateway 内存泄漏，needs-live-repro，建议优先安排复现
4. [#76493](https://github.com/openclaw/openclaw/issues/76493)（5-03 起）— MCP SecretRef，7 👍，等待安全 review 已逾 7 个月
5. [#144606](https://github.com/openclaw/openclaw/issues/144606)（安全）— 有限自动化工具请求 scope 丢失，needs-security-review
6. [#223264](https://github.com/openclaw/openclaw/issues/223264)（P0，12-15 起）— iOS 双网关 token 丢失，**最新的最高优先级 issue，仅 5 评论，存在被淹没风险**
7. PR 侧积压：294 条待合并，XL 级如 [#217570](https://github.com/openclaw/openclaw/pull/217570)、[#233763](https://github.com/openclaw/openclaw/pull/233763)、[#230972](https://github.com/openclaw/openclaw/pull/230972) 长期 waiting-on-author/needs-proof，建议维护者批量 triage。

---

*数据来源：GitHub API，统计窗口为 2026-12-28 至 2026-12-29（24 小时）。*

---

## 横向生态对比

# 个人 AI 助手开源生态横向对比分析报告 — 2026-12-29

*对比对象：OpenClaw（openclaw/openclaw）与 Hermes Agent（NousResearch/hermes-agent）*

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**规模化深耕期**：两个头部项目均维持每日 500+ Issue/PR 更新的超高频社区活动，且双双进入“高吞吐、高收敛”的健康状态（OpenClaw 净关闭 +52）。生态重心正从“功能可用”转向**可靠性、安全加固与规模化稳定性**——长会话性能、凭据防护、移动端连接可靠性成为主要战场。同时，用户画像高度趋同：自托管（树莓派/Linux）、多渠道（Telegram/Discord/Mattermost/Teams）、定时任务的“个人自动化中枢”用户是生态核心，其诉求正推动项目从玩具级工具向无人值守基础设施演进。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开/活跃 224，关闭 276） | 500（新开/活跃 403，关闭 97） |
| PR 更新（24h） | 500（待合并 294，合并/关闭 206） | 500（待合并 401，合并/关闭 99） |
| 净收敛 | **+52（关闭 > 新增）** | -306（新增远超关闭） |
| Release | v2026.12.24-beta.1–3 + 12.22 正式版 + 11.35 LTS（4 个） | v1.1.2 canary ×2（4 小时间隔，日更节奏） |
| 版本策略 | 正式版 + beta 迭代 + extended-stable/LTS | canary 滚动 + 桌面 DMG 分发 |
| 当前主线 | web-ui 聊天打磨、Knowledge 插件、review 工具链 | 安全加固（6 项 secrets/注入防护 PR）、桌面 UX、Google Workspace skill |
| 健康度 | **高**（处理能力良好，beta 收尾期） | **高但积压风险**（关闭率 ~19%，安全 PR 悬置 5 个月） |

## 3. OpenClaw 在生态中的定位

- **优势**：Issue 净关闭为正（+52），问题消化速度快于新增，是两个项目中唯一进入“收敛态”的；v2026.12.22 正式版单版 82 位贡献者、259 PR 的社区规模在生态中显著领先；具备 LTS/extended-stable 通道，生产部署友好度更高。
- **技术路线差异**：OpenClaw 以 **Gateway 架构 + 多渠道/多设备同步**（iOS/Android/桌面客户端、Tailscale、共享 Gateway 多账户）为核心骨架，主打“全端个人中枢”；Hermes Agent 路线偏 **多智能体编排 + 本地/自托管**（A2A、multi-agent 单守护进程、computer-use、dashboard）。
- **共性短板**：OpenClaw 的 P0/P1 稳定性 issue（iOS token 丢失、Gateway 内存泄漏、35 小时重启循环）多数无 fix PR，深度打磨尚在途中。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **Provider 容错与配额降级** | #195187（配额耗尽遍历 profile）、#233763（400 重试信号） | #176659（fallback 链无失败记忆）、#68771（503 触发 fallback） | 多 provider/多账户下失败记忆与自动降级 |
| **凭据安全与 secrets 管理** | #76493（MCP env 拒绝 SecretRef，7👍）、#215485（per-exec 注入） | #8040（凭据池 TOCTOU）、#178683/#178670（token 脱敏）、#178684（系统变量前缀拦截） | 密钥间接引用与泄漏防护，双方均有安全 review 积压 |
| **自托管远程访问** | #231110（Android Tailscale 断连） | #10567（dashboard CORS/--host，14👍） | VPN/Tailscale 场景的远程可达性 |
| **长会话/规模化性能** | #185111（23 万事件上下文读取 19–25s）、#198802（内存泄漏） | #172217（流式恢复后 fallback）、#175771（压缩锁回归） | 数据规模增长后的性能退化 |
| **移动端功能对齐** | #233489、#231110（移动端可靠性） | #148341（移动端 i18n 缺失，P1）、#177335（群聊不同步） | 移动端与桌面端体验一致性 |
| **成本/状态可观测** | #130257（ACP 成本归因）、#198050（cron 误报失败） | #58226（用量 ×100 显示错误） | 状态报告与事实相符、额度可信 |
| **多智能体编排** | 委托 ACP 子运行（#130257） | #9514（单守护进程多 agent）、#103748（消息注入运行中会话）、#98488（A2A 审批阻塞） | agent 间协作与资源隔离 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | Knowledge 插件（会话抄写/语义搜索）、多渠道网关、cron 自动化 | 安全沙箱、computer-use、Google Workspace skill、multi-agent |
| 目标用户 | 树莓派/自托管 + Telegram 重度 + 定时任务的自动化中枢用户 | 自托管 + 本地模型 + 多 agent 编排 + 隐私敏感用户 |
| 架构关键点 | Gateway 中心辐射（多设备配对、共享 Gateway 多账户） | 单守护进程多 agent + 工作区/记忆隔离（规划中） |
| 发布策略 | 版本化 + beta + LTS，生产级通道 | canary 日更，激进快节奏 |
| 突出优势 | 社区规模、收敛速度、文档/稳定性基础设施 | 安全投入强度、本地/AMD iGPU 支持、桌面体验迭代速度 |

## 6. 社区热度与成熟度

- **OpenClaw — 质量巩固阶段**：净关闭为正、更新链路老 bug 批量清理、review 工具链自我改善（PR review 耗时可观测），是典型的 beta 收尾打磨期。风险是 294 条待合并 PR 反映 review 带宽瓶颈，以及 P0（#223264，仅 5 评论）存在被淹没风险。
- **Hermes Agent — 快速迭代阶段**：新开 403 vs 关闭 97，输入远大于消化，canary 4 小时一发；贡献集中在单一安全贡献者（@c2h5oh 一日 6 项 PR）与核心维护者，集中度高于 OpenClaw 的 82 人正式版。核心风险：**安全类 PR/issue（#8040、#73153、#82829）积压 5+ 个月**，与“安全加固”叙事形成反差。
- 分层结论：OpenClaw 处于“规模化成熟收敛”，Hermes 处于“高速扩张中带积压”，二者处于生命周期不同相位。

## 7. 值得关注的趋势信号

1. **“无人值守基础设施”成为信任门槛**：两个项目的高热度 issue 均指向状态误报（cron 误报、用量 ×100、成本无法归因）——用户把 agent 当基础设施用，**报告与事实的一致性**比新功能更影响信任。
2. **secrets/凭据间接引用是下一个标配**：SecretRef、per-exec 注入、TOCTOU 修复、prompt 注入拦截在两侧同步涌现，且均卡在安全 review——**安全评审带宽将成为生态共同瓶颈**。
3. **规模化性能是留存分水岭**：长会话（23 万事件、6 万+消息）与大状态库的退化问题集中爆发，索引/增量读取/上下文快照优化是刚需。
4. **多 agent 编排从需求走向实现**：A2A 审批、消息注入运行中会话、单守护进程多 agent 隔离——编排层 API（如 `GET /v1/deliveries/{id}`）值得开发者提前布局。
5. **移动端对齐是 P1 级缺口**：连接可靠性（token 丢失、断连数小时）与 i18n 双双高票，全端体验一致性将是下一轮竞争焦点。
6. **对开发者的启示**：面向重度用户做增量读取与失败记忆；把凭据安全做进 schema 层而非补丁层；优先修“报告准确性”类 bug——它们评论多、修复成本低、信任收益高。

---

*数据来源：两项目 2026-12-28 至 12-29 GitHub API 24 小时窗口。分析基于公开 Issue/PR/Release 动态。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-29

## 1. 今日速览

Hermes Agent 今日保持极高的社区活跃度：过去 24 小时内 Issues 更新达 **500 条**（新开/活跃 403，关闭 97），PR 更新 **500 条**（待合并 401，已合并/关闭 99），并发布了 **2 个 v1.1.2 canary 版本**（发布于 12 月 28 日）。项目呈“高吞吐、高收敛”的健康状态——关闭率约 19%，说明维护团队在积极消化反馈。今日主题集中在**安全加固**（多项 secrets/prompt 注入防护 PR）、**provider 容错**（fallback 链与流式恢复）以及**移动端/i18n**的诉求升温。桌面端 macOS 更新静默失败等稳定性问题仍待修复。

## 2. 版本发布

两个 canary 均为 **v1.1.2** 系列迭代版本：

- [canary.20261228T065539Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T065539Z-v1.1.2)（12-28 06:55 UTC）
- [canary.20261228T024322Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T024322Z-v1.1.2)（12-28 02:43 UTC）

两次发布间隔约 4 小时，属于高频 canary 节奏，均提供 macOS Apple Silicon 的 Hermes Desktop DMG 下载。Release Notes 未列破坏性变更，预计为累积性修复与内部改进；canary 用户建议滚动升级到最新一次（T065539Z）。

## 3. 项目进展

今日关闭/推进的重要 PR：

- **#97503（已关闭）** fix(cli,tui): Ghostty `modifyOtherKeys` 下 Shift+key 输入正确字符 — 终端兼容性修复落地。 [链接](https://github.com/NousResearch/hermes-agent/pull/97503)
- **#161829（已关闭）** `hermes --version` 在 blobless 安装 + 旧版 git 下从 ~40 秒卡顿降至亚秒级（P1，修复桌面端首屏误判）。 [链接](https://github.com/NousResearch/hermes-agent/pull/161829)
- **#133110（已关闭）** `tool_search` 兼容旧版单数 `query` 键，修复缓存工具定义调用者的兼容性。 [链接](https://github.com/NousResearch/hermes-agent/pull/133110)
- **安全类 PR 密集活跃（今日新开，均来自 @c2h5oh）**：
  - [#178631](https://github.com/NousResearch/hermes-agent/pull/178631) skill 名称/描述进入系统提示词前先扫描
  - [#178683](https://github.com/NousResearch/hermes-agent/pull/178683) vault CLI 错误信息中的登录 token 脱敏
  - [#178670](https://github.com/NousResearch/hermes-agent/pull/178670) Codex 原生命令输出与 terminal tool 同等脱敏
  - [#178684](https://github.com/NousResearch/hermes-agent/pull/178684) 阻止形似系统变量前缀的凭据（如 `USER_PASS`、`HOME_DB_URL`）进入 `execute_code`
  - [#178621](https://github.com/NousResearch/hermes-agent/pull/178621) Kanban 交付物中的凭据文件不上传聊天
  - [#178619](https://github.com/NousResearch/hermes-agent/pull/178619) 拦截项目文件覆盖既有安全规则的提示注入
- **桌面/配置体验**：[#178660](https://github.com/NousResearch/hermes-agent/pull/178660)（单会话模型切换按钮，@teknium1）、[#178504](https://github.com/NousResearch/hermes-agent/pull/178504)（全量设置总览页 + 环境变量布尔解析修复）。
- **Google Workspace skill 持续扩展**：[#165920](https://github.com/NousResearch/hermes-agent/pull/165920)（Sheets 单元格格式读写）、[#137514](https://github.com/NousResearch/hermes-agent/pull/137514)（工作表 tab 增删改、行列插入删除）。

**整体评估**：今日推进以安全边界加固与桌面 UX 为主，97503/161829/133110 等 P1/P2 修复的关闭使 CLI/TUI 与安装体验明显向前；P1 级的 macOS 更新失败、会话劫持等核心 bug 仍开放。

## 4. 社区热点

| Issue | 主题 | 热度 | 诉求 |
|---|---|---|---|
| [#148341](https://github.com/NousResearch/hermes-agent/issues/148341) | 移动端（iOS/Android beta）无 i18n | 29 评论 | 桌面/Web 已有 17 语言，移动端缺失，国际化用户强烈要求对齐 |
| [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) | Anthropic OAuth 用量低利用率被 ×100 错误放大 | 28 评论 / 14 👍 | 计量显示 bug，影响用户对额度的判断，14 个赞说明影响面广 |
| [#176659](https://github.com/NousResearch/hermes-agent/issues/176659) | Fallback 链无记忆，失败 provider 每轮都被优先重试 | 19 评论 | provider 容错核心诉求，与 #68771 同族 |
| [#10567](https://github.com/NousResearch/hermes-agent/issues/10567) | Dashboard `--host`/CORS 支持 Tailscale/VPN 远程访问 | 14 评论 / 14 👍 | 自托管用户远程访问需求，长期高票未实现 |
| [#98488](https://github.com/NousResearch/hermes-agent/issues/98488) | A2A 任务的审批落入不存在的交互式终端，阻塞 300s | 14 评论 | 多智能体互操作场景的可运行性问题 |
| [#170370](https://github.com/NousResearch/hermes-agent/issues/170370) | “实时桌面副驾驶”（语音 + 实时屏幕）需求 | 12 评论 / 5 👍 | Skydive 式体验，用户希望 Hermes 已有的 computer-use 能力整合成实时模式 |

**信号解读**：热点集中在三条线——移动端功能对齐（i18n、群聊同步）、provider 容错与计量准确性、远程/自托管访问能力。i18n（#148341）持续发酵且为 P1，是最明确的路线图信号。

## 5. Bug 与稳定性（按严重程度）

**P1**
- [#169598](https://github.com/NousResearch/hermes-agent/issues/169598) macOS 桌面更新静默失败（ShipIt swap 前应用未干净退出，回到旧版且无报错）。**未见 fix PR**。
- [#148341](https://github.com/NousResearch/hermes-agent/issues/148341) 移动端 i18n 缺失（P1 功能缺口）。未见 fix PR。

**P2**
- [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) Anthropic OAuth 用量 ×100 显示错误。未见针对性 fix PR。
- [#176659](https://github.com/NousResearch/hermes-agent/issues/176659) fallback 链无失败记忆。相关但未完全覆盖：[#172217](https://github.com/NousResearch/hermes-agent/pull/172217)（reasoning loop 从最后完成步恢复后再 fallback，开放中）、#68771（503 触发 fallback）。
- [#151582](https://github.com/NousResearch/hermes-agent/issues/151582) 会话删除/重命名永久 409 `revision_conflict`（内存与 DB 两个 revision 计数器双向失步）。未见 fix PR。
- [#158941](https://github.com/NousResearch/hermes-agent/issues/158941) Linux AMD APU iGPU 内存预算高估 1.87 倍导致 `ErrorDeviceLost`。未见 fix PR。
- [#8040](https://github.com/NousResearch/hermes-agent/issues/8040) 凭据池 TOCTOU（进程内锁不保护跨进程文件访问，安全相关）。相关推进：PR #73153、#82829。
- [#10047](https://github.com/NousResearch/hermes-agent/issues/10047) iCloud Drive 上下文文件首读阻塞系统提示构建 40+ 秒。未见 fix PR。

**已修复/关闭**
- [#175771](https://github.com/NousResearch/hermes-agent/issues/175771)（CLOSED）#175249 引入的压缩锁回归已关闭。
- [#155582](https://github.com/NousResearch/hermes-agent/issues/155582)（CLOSED）网关对已退役会话无限重试（日志 3,560 行）已关闭。
- [#97959](https://github.com/NousResearch/hermes-agent/issues/97959)（CLOSED，已上 main）Curator `absorbed_into` schema 缺失修复。
- [#146356](https://github.com/NousResearch/hermes-agent/issues/146356)（CLOSED）桌面多窗口空闲会话输入被劫持进其他运行中会话（安全取证已完成关闭）。

**回归提示**：#175771 显示近期 perf 优化（#175249）曾引入压缩锁回归，虽已关闭，但提示 12 月下旬合并密集期需关注 perf 类改动的二次回归。

## 6. 功能请求与路线图信号

可能进入下一版本的（已有对应 PR 或明确 sweeper 评估）：

- **移动端 i18n**（#148341，P1）— 社区压力最大，尚无 PR，但 P1 分级可能优先排期。
- **桌面单会话模型切换**（PR #178660，ci-reviewed）— 已在桌面端实现，接近合入。
- **统一设置页 + env 变量类型修复**（PR #178504，ci-reviewed）— 实用性高，接近合入。
- **Multi-agent 单守护进程 + 工作区/记忆隔离**（[#9514](https://github.com/NousResearch/hermes-agent/issues/9514)，sweeper: destination-core, priority-1）— 已代码确认，长期信号明确。
- **Microsoft Teams 网关**（[#9512](https://github.com/NousResearch/hermes-agent/issues/9512)，CLOSED, implemented-on-main）— 已在 main 落地，预计随下个正式版本发布。
- **消息投递状态查询 API**（PR #162114，`GET /v1/deliveries/{id}`）与**向运行中会话注入消息**（[#103748](https://github.com/NousResearch/hermes-agent/issues/103748)）— 均指向多 agent 编排场景，后者已获 maintainer 关注（needs-decision + 高风险标注）。

仍在评估的：多 Telegram bot（#10452、#8287，均 needs-decision/undecided）、Dreaming 记忆整理（#25309，destination-plugin-catalog）、实时桌面副驾驶（#170370）。

## 7. 用户反馈摘要

**痛点**：
- **计费/额度焦虑**：Anthropic OAuth 用户无法判断真实余量（#58226），叠加 Nous Portal 404 措辞不识别导致无谓重试（#173409）。
- **长任务“偷懒”**：任务执行中断需手动 "continue"（#10023），反映自主连续执行能力不足。
- **多智能体编排受限**：一条消息无法送入运行中的 Hermes 会话（#103748）、每 agent 一个 gateway 进程内存开销大（#9514）、A2A 审批死等 300 秒（#98488）。
- **本地/自托管环境**：Tailscale 用户被 CORS 硬编码挡在门外（#10567）、AMD APU 用户无法跑 local model（#158941）、iCloud 路径首读卡顿（#10047）。
- **多端体验不一致**：移动端缺 i18n（#148341）、桌面群聊不同步到移动端（#177335）、语音设置 provider 字段错乱（PR #177978 修复中）。

**满意点**：computer-use 全平台覆盖被视为实时副驾驶功能的好基础（#170370）；sweeper 标签体系（code-confirmed/partial/destination-*）让用户能追踪 issue 处理进度；canary 发布节奏快，桌面 DMG 分发便捷。

## 8. 待处理积压

| 项目 | 状态 | 提醒 |
|---|---|---|
| [#10567](https://github.com/NousResearch/hermes-agent/issues/10567) dashboard `--host`/CORS | 2026-04-15 开至今，14 👍 | 高票小改动，长期未响应，建议优先处理 |
| [#8287](https://github.com/NousResearch/hermes-agent/issues/8287) 同一 Telegram 账号多 bot | 15 👍，2026-04 开 | 高票，仍 undecided |
| [#8512](https://github.com/NousResearch/hermes-agent/issues/8512) BlueBubbles IPv6 localhost | 2026-04 开，medium effort | macOS iMessage 用户长期痛点 |
| [#8040](https://github.com/NousResearch/hermes-agent/issues/8040) 凭据池跨进程竞态 | 安全类，2026-04 开 | 相关 PR（#73153、#82829）已开放数月未合并，建议尽快评审 |
| [#10047](https://github.com/NousResearch/hermes-agent/issues/10047) iCloud 阻塞 | small effort 仍未修 | 影响首启动体验 |
| PR [#73153](https://github.com/NousResearch/hermes-agent/pull/73153)、[#82829](https://github.com/NousResearch/hermes-agent/pull/82829) | 2026-07/08 开 | 凭据泄漏修复，安全相关，积压 5+ 个月，优先评审 |
| PR [#140657](https://github.com/NousResearch/hermes-agent/pull/140657) 本地定制 snapshot | 2026-10 开 | 描述未填写，疑似个人快照误提交，建议维护者确认是否关闭 |

---

**健康度小结**：Issue/PR 关闭率约 19–20%，canary 日更节奏正常，安全加固方向投入显著。主要风险点是**安全类 PR 积压**（凭据隔离相关 PR 悬置 5 个月）与 **P1 桌面更新失败未修复**，建议维护者优先关注。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*