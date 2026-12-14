# OpenClaw 生态日报 2026-12-14

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-14 08:58 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-14

## 1. 今日速览

OpenClaw 今日保持高活跃度：过去 24 小时内 Issues 更新 500 条（新开/活跃 287，关闭 213），PR 更新 500 条（待合并 265，合并/关闭 235），并发布 2 个新版本（beta 与 extended-stable 各一）。社区讨论焦点集中在 Gateway 性能（主线程卡顿、冷存储检索慢）和 Windows 更新器可靠性两大方向。多个 P0/P1 问题仍在等待维护者响应，积压治理压力持续存在。总体而言项目处于快速迭代期，维护吞吐量与社区输入基本匹配，但高优先级缺陷修复节奏略显滞后。

## 2. 版本发布

### v2026.12.12-beta.3
- **Persistent reasoning 持续打磨**：GPT-6.3 Astra 会话在开启/关闭 Persistent reasoning 时保持响应；压缩会话重开后恢复 deadline；压缩后完成的工具结果回送到原始响应（#218793 等）。
- 这是近期 beta 通道的连续跟进版本，无显著破坏性变更。

### v2026.11.33（extended-stable / 准 LTS）
- Gateway-only 稳定版：基于 2026 年 11 月底版本 + 关键安全更新、可靠性/性能修复及新模型支持。
- 迁移注意：此通道仅覆盖 Gateway，桌面/移动客户端不在此次发布范围内，升级时需确认各组件版本兼容。

## 3. 项目进展

今日合入/关闭的重要工作（反映在 235 条已合并/关闭 PR 中）：

- **性能优化**：#222297 `sessions.list` 的 `includePeople` 路径复用保留分区缓存，修复增量缓存被禁用的问题（@obviyus，今日新开并快速推进）。
- **消息准确性系列修复**：#222300（Discord）、#221993（iMessage）、#221866（Slack）三管齐下，统一解决“排队问题提交时使用被用户修正前的旧消息”问题——这是横跨多渠道的一类 UX 一致性缺陷。
- **MCP 安全性**：#163340（关闭）将 GitHub publication 归类为 session mutation，修正鉴权路径，属于 security-boundary 栈式改进的第 14/19 步。
- **acpx 上下文膨胀修复**（#219172，关闭）：剥离大型 tool 输出/thinking 块并限制重放上下文，修复 replayed session 超出 provider prompt 上限的问题。
- **CI 基建**：#200668（关闭）针对 8-GiB Boat runner 序列化 extension 批次。

整体看，项目在“渠道消息正确性 + 安全边界 + 性能”三条线上都有实质推进，PR 队列消化能力健康。

## 4. 社区热点

- **[#185111](https://github.com/openclaw/openclaw/issues/185111)（23 评论，P1）**：231,865 事件的大型 Telegram 会话每次快照读取需 19–25 秒，上下文读取在应用模型限制前扫描全部 transcript。用户诉求明确：长会话/重度用户需要索引化或增量的上下文读取。
- **[#114414](https://github.com/openclaw/openclaw/issues/114414)（22 评论）**：每日 Dated TODO sweep 机器人报告，列出多处逾期技术债（如 `sdk-untrusted-context-identifier-aliases` 清理已逾期一个季度），反映维护者评审吞吐不足。
- **[#166641](https://github.com/openclaw/openclaw/issues/166641)（15 评论，P1）**：`web_fetch` 冷回退同步加载无关插件导致 Gateway 主线程 liveness 停滞，附 V8 CPU profile，质量很高的报告但**无新 fix PR**。
- **[#199617](https://github.com/openclaw/openclaw/issues/199617)（15 评论）**：Windows 升级到 2026.11.5-beta.3 两次在 Scheduled Task 验证阶段失败（`gateway-stop-unverified`）——Windows 用户（尤其 @DonnieFi，本周贡献了多条高质量 Windows 报告）的更新器信任链问题持续发酵。

## 5. Bug 与稳定性（按严重程度）

| 严重度 | Issue | 摘要 | Fix PR |
|---|---|---|---|
| P0 | [#213334](https://github.com/openclaw/openclaw/issues/213334) | Windows 上 npm 全局安装迁移到 managed release 后更新所有权判定错误（回归） | 无 |
| P0 | [#203134](https://github.com/openclaw/openclaw/issues/203134) | "SQLite session entry changed before lifecycle upsert" 卡死会话，需重启 Gateway（消息丢失） | 无 |
| P0 | [#206824](https://github.com/openclaw/openclaw/issues/206824) | iOS iPhone 迁移后无法恢复本地凭证 | 无 |
| P0 | [#183680](https://github.com/openclaw/openclaw/issues/183680) | Windows PowerShell 安装器完成后不自动进入 setup | 无 |
| P1 | [#211784](https://github.com/openclaw/openclaw/issues/211784) | 冷 transcript 选择每轮 5–130 秒，纯 SQL/反序列化耗时 | 相关 #222297 仅覆盖邻近路径 |
| P1 | [#217697](https://github.com/openclaw/openclaw/issues/217697) | 50 分钟捕获 1,048 秒主线程停顿（1,094 次），多 agent 24/7 部署 | 无 |
| P1 | [#185111](https://github.com/openclaw/openclaw/issues/185111) | 见上文社区热点 | 无 |
| P2（已修） | [#217338](https://github.com/openclaw/openclaw/issues/217338)（已关闭） | 2026.12.6/.7 更新因 PG schema 校验失败回滚（exit 78） | 已有 linked PR，今日关闭 |
| P2（已修） | [#221883](https://github.com/openclaw/openclaw/issues/221883)（已关闭） | GPT-6.3 Astra budget 压缩反复失败 | 与 beta.3 persistent reasoning 修复相关 |

**稳定趋势**：2 个 P0 已随今日关闭/发布解决，但仍有 4 个 P0 开放且无 fix PR；性能类 P1（主线程停顿、冷存储）呈系统性而非孤立缺陷。

## 6. 功能请求与路线图信号

- **[#217241](https://github.com/openclaw/openclaw/issues/217241)（已关闭）iOS 原生推送**：“Agent finished” 通知，已进入收尾讨论，很可能随近期 iOS 版本落地。
- **[#137110](https://github.com/openclaw/openclaw/issues/137110) Telegram `sendDice`**：有 linked PR open，属长尾功能但实现成本低，有望合入。
- **[#173184](https://github.com/openclaw/openclaw/issues/173184) `trajectory_runtime_events` 可配置保留策略**：安全/隐私驱动的数据治理需求，与 #161253（内存 flush 写入项目目录）同属“敏感数据落盘位置”主题，可能形成一组改进。
- **[#202178](https://github.com/openclaw/openclaw/issues/202178)** 浏览器通知已读后自动消除，P3 小型 UX 改进。
- **PR 侧路线图信号**：#193837（agent questions 跨 Gateway 重启可回答）、#222257（延迟 subagent 结果恢复）显示团队正系统性强化“中断恢复”能力——这是通往生产级可靠性的清晰主线。

## 7. 用户反馈摘要

- **长会话/重度用户是主要痛感来源**：23 万事件的 Telegram 会话（#185111）、30 个持久 agent 的 24/7 部署（#217697）暴露出 OpenClaw 在规模化场景下的 SQLite/主线程瓶颈。
- **Windows 体验显著落后**：更新验证失败、MAX_PATH 残留（#200610）、无头 onboarding 超时（#200672）、安装器断链（#183680）——单一活跃用户一周内提交十余条 Windows 报告。
- **用户报告质量高**：多个 issue 附 V8 profile、SQLite 只读校验、双端日志（#193744），甚至“由 operator 的 AI agent 报告并逐句核对日志”（#203134），社区工程素养出色。
- **正面信号**：extended-stable（LTS 类）通道的推出满足了求稳用户；Persistent reasoning 在 beta.3 中的连续修复显示对高级模型特性的跟进速度。

## 8. 待处理积压

以下高影响条目长期处于 `needs-maintainer-review` / 无 fix PR 状态，建议优先关注：

- **[#185111](https://github.com/openclaw/openclaw/issues/185111)**（P1，开放近 2 个月，23 评论）— 大会话上下文读取
- **[#166641](https://github.com/openclaw/openclaw/issues/166641)**（P1，开放 2 个月+）— web_fetch 冷回退主线程阻塞
- **[#154104](https://github.com/openclaw/openclaw/issues/154104)**（P2 回归，9 月至今）— Matrix E2EE 空闲 50% CPU
- **[#213334](https://github.com/openclaw/openclaw/issues/213334)**（P0，12-05 报告，已一周）— Windows 更新所有权判定回归
- **[#137110](https://github.com/openclaw/openclaw/issues/137110)**（PR open 已 3 个月+，needs-product-decision）
- **PR 积压**：#158392（FaceTime 视频桥，XL，9 月至今 needs proof）、#151218（Active Memory 决策模型升级，waiting on maintainer 3 个月）、#193837（跨重启问题恢复，11 月初至今）。

**健康度结论**：OpenClaw 维持了高输入/高输出的活跃循环，发布节奏稳定（beta + LTS 双通道），但 `needs-maintainer-review` 队列——尤其 P0/P1 性能与 Windows 更新类问题——正在积累，建议增配评审带宽或在下个 beta 周期中设立专项修复 sprint。

---

## 横向生态对比

# 开源 AI 智能体生态横向对比分析报告
**数据日期：2026-12-14 | 覆盖项目：OpenClaw、Hermes Agent**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态整体处于**高速迭代与规模化阵痛并存**的阶段。两个头部项目均维持日均 400–500 条 Issue/PR 更新的高吞吐节奏，但痛点高度趋同：从“功能可用”转向“生产级可靠”的过程中，长会话/多 agent 场景下的存储层（SQLite）与主线程性能瓶颈、更新器可靠性成为系统性短板。多模态原生输入（GPT-6.3 Astra、GPT-Live 语音）与“主动式智能体”（定时任务、自主行为）是两条清晰的技术演进主线。社区报告质量普遍很高（附 V8 profile、复现日志），用户群体正从尝鲜者转向 24/7 重度部署用户，倒逼项目进入质量巩固期。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开/活跃 287，关闭 213） | 418（新开/活跃 385，关闭 33） |
| PR 更新（24h） | 500（待合并 265，合并/关闭 235） | 500（待合并 360，合并/关闭 140） |
| Release | 2（beta.3 + extended-stable 准 LTS） | 1（canary） |
| Issue 关闭/新开比 | **74%**（213/287） | **9%**（33/385） |
| PR 合并/关闭比 | 47% | 28% |
| 开放 P0 | 4 个（均无 fix PR） | 0 个明确 P0（1 个 P1 更新失败类） |
| 发布通道 | beta + extended-stable 双通道 | canary 快速通道 |
| 健康度评估 | 输入输出基本匹配，维护吞吐健康，但 P0/P1 性能与 Windows 类积压在增长 | 开发侧冲刺状态（单人密集提交），净 Issue 流入显著，分诊/关闭能力不足 |

**关键差异**：OpenClaw 的 Issue 处理闭环明显更成熟（关闭率为 Hermes 的 8 倍），并已建立 LTS 类稳定通道；Hermes 则处于“高产出、低回收”的典型快速迭代期，依赖 sweeper 自动分诊体系维持秩序。

---

## 3. OpenClaw 在生态中的定位

**优势**：
- **发布工程成熟度领先**：唯一提供 extended-stable（准 LTS）通道的项目，满足生产/求稳用户；双通道发布节奏稳定。
- **架构纵深**：Gateway 分离架构 + MCP 安全边界栈式改进（已完成 14/19 步），显示系统化的安全治理路线，这在同类项目中罕见。
- **问题闭环能力**：今日 235 条 PR 合并/关闭，横跨消息正确性、安全、性能三线的实质性推进（如 #222300/#221993/#221866 三渠道消息修复）。
- **社区工程质量**：用户报告附 V8 profile、SQLite 只读校验，甚至出现“AI agent 报告并逐句核对日志”的高质量提交。

**技术路线差异**：OpenClaw 走“可靠性主线”——PR 信号显示正系统性强化中断恢复（#193837 跨重启问题恢复、#222257 延迟 subagent 恢复）；Hermes 则押注“能力扩张 + Nous 生态绑定”（GPT-Live 语音、Portal 集成、主动式任务）。

**短板**：Windows 体验显著落后（4 个开放 P0 中 2 个与 Windows 相关），性能类 P1 呈系统性而非孤立缺陷，`needs-maintainer-review` 队列持续积累。

**社区规模对比**：两者 Issue/PR 原始活跃度相当，但 OpenClaw 的贡献者结构更多元（多渠道修复分散于不同提交者），Hermes 呈现单核心维护者（@teknium1）集中冲刺特征，巴士因子风险更高。

---

## 4. 共同关注的技术方向

| 共同方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **大会话/规模化存储瓶颈** | #185111（23 万事件会话读取 19–25s）、#211784（冷 transcript 5–130s） | #23717（SQLite 热更新“死亡螺旋”RFC，SessionDB 可插拔） | 均需索引化/增量上下文读取或替换 SQLite |
| **主线程/CPU 饥饿** | #166641（web_fetch 冷回退阻塞）、#217697（1,094 次停顿） | #153727（GIL 饥饿 liveness 重启）、#169690/#169691 | 后台任务让出 CPU、增量渲染/扫描 |
| **更新器可靠性** | #199617、#213334、#183680（Windows 更新信任链） | #125437（半安装无恢复，P1）、#148036 | 更新失败的原子性与产品内自恢复 |
| **会话状态一致性** | #203134（SQLite lifecycle upsert 卡死） | #139532（fence unknown 阻塞队列）、#137287（转录错乱） | 跨重启/中断的会话恢复完整性 |
| **多模态原生输入** | GPT-6.3 Astra Persistent reasoning 持续跟进 | #169673（音视频直送 Astra）、GPT-Live 语音 | 从文本转写升级为原生多模态 |
| **主动式智能体** | PR 侧中断恢复主线 | #158538（主动定时任务 RFC，维护者发起） | 从被动应答到自主行为（带审批） |

**判断**：前四项（存储、主线程、更新器、会话状态）是当前生态从 Demo 级走向生产级的**共性卡点**，任何项目率先解决将获得显著差异化优势。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| **功能侧重** | 多渠道消息正确性（Discord/iMessage/Slack/Telegram）、MCP 安全边界、Gateway 稳定性 | 多模态（音视频/语音）、Desktop UX 重设计、主动式任务、Kanban/skills 体系 |
| **目标用户** | 多渠道重度用户、24/7 多 agent 部署运维者、安全敏感企业场景 | 桌面端个人用户、macOS 自托管用户、Nous Portal 订阅生态用户 |
| **技术架构** | Gateway 分离、双发布通道、MCP 鉴权栈式安全治理 | Desktop + Gateway + comp/cron + skills 组合，快速 canary 迭代 |
| **生态绑定** | 模型/平台中性（跟进 GPT-6.3 Astra 等新模型特性） | Nous 生态深度绑定（Portal 登录即 GPT-Live 默认） |
| **当前战略重心** | 可靠性还债 + LTS 巩固 | 能力扩张 + 渲染架构重构 |

---

## 6. 社区热度与成熟度

**分层结论**：

- **质量巩固阶段：OpenClaw**。Issue 关闭率 74%、双通道发布、安全边界栈式推进、LTS 通道落地——具备成熟开源项目的运营特征。但 4 个开放 P0 与 2 个月+的 P1 积压说明其正在“成熟期偿债”，需要专项修复 sprint 或评审带宽扩充。

- **快速迭代阶段：Hermes Agent**。Issue 净流入显著（33 关闭 vs 385 新开/活跃）、开放 Issue 总量超 1000、单维护者冲刺式产出——典型的上升期特征。社区热度（#127647 的 48 评论、#158538 主动式 RFC 获认可）显示需求旺盛，反馈闭环良好（PR 方向与痛点高度对齐），但工程治理（分诊、关闭、巴士因子）是明显短板。

**用户群体画像对比**：OpenClaw 的痛点来自“规模化运维”（23 万事件会话、30 agent 部署）；Hermes 的痛点来自“桌面日常体验”（空闲资源消耗、更新崩溃）。前者是基础设施级用户，后者是终端消费者——这决定了两者的可靠性投入优先级应不同。

---

## 7. 值得关注的趋势信号

1. **“中断恢复”成为生产级智能体的核心指标**。OpenClaw 的 PR 主线（跨重启可回答问题、延迟 subagent 恢复）与 Hermes 的会话状态 bug 群共同指向：会话/任务级 checkpoint 与恢复能力是下一代 agent 框架的必备设施。**参考建议：在设计阶段即引入会话快照 + 幂等恢复机制。**

2. **SQLite 是规模化天花板，可插拔存储是刚需**。两个项目同时撞上该墙（OpenClaw 的大会话读取、Hermes 的热更新死亡螺旋 RFC）。Hermes 的 SessionDB RFC（👍12、讨论 7 个月）预示行业将从“内置 SQLite”转向“存储层抽象”。**参考建议：早期为 SessionDB 预留接口，避免后期迁移成本。**

3. **更新器是信任链问题而非工程细节**。Windows 更新验证失败、半安装无恢复，两个项目的高频故障源惊人一致。更新失败的原子性与产品内自恢复应被视为 P0 级产品能力。

4. **主动式智能体 + 审批卡片成为共识形态**。Hermes 维护者发起的 #158538（从对话中自主创建定时任务、卡片审批）与 OpenClaw 的中断恢复主线，共同勾勒“agent 自主行为 + 人类在环审批”的交互范式。

5. **多模态从转写升级为原生输入**。音视频直接送入 GPT-6.3 Astra（#169673）意味着语音/视觉不再是附加能力而是一等公民管道。

6. **AI agent 参与自身缺陷报告**。OpenClaw 出现“由 operator 的 AI agent 报告并逐句核对日志”的 issue，以及 Dated TODO sweep 机器人自动盘点技术债——**智能体自运维（self-triage）可能是开源项目治理的新范式**，但也带来维护者评审吞吐的新压力。

---

*本报告基于单日快照数据，趋势判断建议结合至少 2–4 周连续观察验证。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-14**

---

## 1. 今日速览

Hermes Agent 今日保持高度活跃：Issues 更新 418 条（新开/活跃 385，关闭 33），PR 更新 500 条（待合并 360，已合并/关闭 140），并发布了 1 个 canary 版本。PR 活跃度显著高于 Issue 关闭速度，显示开发侧（尤其 @teknium1 一天内密集提交多个 Desktop/Gateway 性能与稳定性 PR）处于冲刺状态。社区反馈集中在 Desktop 重设计回归、会话状态管理和更新可靠性三大主题。整体健康度良好，但 Issue 关闭/新开比例（33/385）偏低，积压压力持续存在。

---

## 2. 版本发布

**[canary.20261214T070524Z-v1.0.3](https://github.com/NousResearch/hermes-agent/releases)**（2026-12-14）

- 继 v1.0.3 主线之后的 canary 构建，提供 Hermes Desktop macOS Apple Silicon (M-series) DMG 等多平台下载。
- 注意：上一日 canary（canary.20261213T065224Z-v1.0.3）曾出现 5 个 CI 红色任务（见 [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)），今日发布可视为对安装 E2E 失败的修复验证。属 canary 渠道，不建议生产环境直接升级。

---

## 3. 项目进展

今日无展示合并的 PR（360 条待合并），但主线推送了大量高质量修复与优化 PR，主要集中在三条线：

**Desktop 稳定性/性能**（疑似针对 #163051 重设计回归追踪）：
- [#169723](https://github.com/NousResearch/hermes-agent/pull/169723)：单条消息渲染失败不再导致整个聊天与输入框空白，改为局部错误卡片 + 独立重试。
- [#169717](https://github.com/NousResearch/hermes-agent/pull/169717)：侧边栏按行增量渲染，避免每轮对话触发全量重绘。
- [#169695](https://github.com/NousResearch/hermes-agent/pull/169695)：修复长驻窗口的每会话渲染状态泄漏（对应内存增长痛点）。
- [#169699](https://github.com/NousResearch/hermes-agent/pull/169699) / [#169702](https://github.com/NousResearch/hermes-agent/pull/169702)：聊天切换不再卸载并序列化整个转录；远程网关连接/重连加速。

**Gateway 性能**：
- [#169690](https://github.com/NousResearch/hermes-agent/pull/169690)：后台扫描让出 CPU 给消息处理。
- [#169691](https://github.com/NousResearch/hermes-agent/pull/169691)：>10,000 会话时变更监听停止全量重扫（对应 #153727 类 GIL/CPU 饥饿问题）。
- [#169693](https://github.com/NousResearch/hermes-agent/pull/169693)：流事件跨 WebSocket 观察者只编码一次。

**新能力**：
- [#169673](https://github.com/NousResearch/hermes-agent/pull/169673)：音频/视频原生送入 GPT-6.3 Astra，不再仅转写为文本。
- [#169675](https://github.com/NousResearch/hermes-agent/pull/169675)：Nous Portal 接入 GPT-Live 语音，登录 Nous 后即为默认。
- [#169725](https://github.com/NousResearch/hermes-agent/pull/169725)：`hermes usage --routes` 发送前展示各路由计费账户。

**小结**：今日推进幅度可观，Desktop 渲染架构与 Gateway 扩展性两条技术债主线同时还本，多模态（语音/音视频）能力明显扩张。

---

## 4. 社区热点

| Issue | 评论 | 热点内容 |
|---|---|---|
| [#127647](https://github.com/NousResearch/hermes-agent/issues/127647) | 48 | Desktop 空闲资源消耗追踪器（渲染 CPU/GPU、后端 CPU、内存），用户对桌面端"挂着也费电"的持续不满 |
| [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)（已关闭） | 47 | canary 发布 CI 红灯自动化追踪，今日关闭与新版 canary 发布相互印证 |
| [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) | 31 👍12 | RFC：可插拔 SessionDB（PostgreSQL/MySQL），SQLite 热更新"死亡螺旋"是自托管多用户场景核心诉求 |
| [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) | 28 | 主动式 Hermes：从航班/截止日期等对话中自主创建定时任务（需卡片审批），路线图级讨论 |
| [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) | 25 👍12 | Anthropic OAuth 用量显示错误（≤1% 显示为 100% 已用），直接影响付费用户的信任 |
| [#125437](https://github.com/NousResearch/hermes-agent/issues/125437) | 24 | P1 级：更新失败留下半安装状态且无产品内恢复路径，本周 15 个 Discord 线程 |

**诉求分析**：社区热度集中在"可靠性与资源效率"（Desktop 资源、更新失败、会话状态），而非新功能——与今日维护者 PR 方向（性能/稳定性）高度对齐，说明反馈闭环良好。

---

## 5. Bug 与稳定性（按严重度）

**P1**
- [#125437](https://github.com/NousResearch/hermes-agent/issues/125437)：Windows 更新失败导致半安装 + 原始错误无恢复路径。暂未见直接 fix PR。

**P2**
- [#137287](https://github.com/NousResearch/hermes-agent/issues/137287)：Desktop 转录随机复制/错序/丢消息（needs-repro）；部分关联 [#169699](https://github.com/NousResearch/hermes-agent/pull/169699) 的切换时卸载重载重写，可能缓解。
- [#139532](https://github.com/NousResearch/hermes-agent/issues/139532)：网关 mid-turn 重启后 turn 被 fence 为 unknown，整会话输入队列永久阻塞，仅能命令行恢复。
- [#141134](https://github.com/NousResearch/hermes-agent/issues/141134)：切换会话强制同步布局冻结渲染 ~2.5s，可能被 #169699 修复。
- [#148036](https://github.com/NousResearch/hermes-agent/issues/148036)：Linux 上 Desktop 运行时执行 `hermes update` 触发 SIGTRAP 崩溃。
- [#155582](https://github.com/NousResearch/hermes-agent/issues/155582)：网关对已退役会话每 5 秒无限重试（已积累 3,560 行日志）。
- [#153727](https://github.com/NousResearch/hermes-agent/issues/153727)：macOS 15 profiles 下 GIL 饥饿致 liveness 重启；相关缓解见 #169690/#169691。
- [#162911](https://github.com/NousResearch/hermes-agent/issues/162911)：重设计侧边栏丢失分组/排序，每 agent 仅显示 3 条会话。
- [#167593](https://github.com/NousResearch/hermes-agent/issues/167593)：答案被折叠进"Worked for"后消失；对应 fix PR [#169457](https://github.com/NousResearch/hermes-agent/pull/169457)（折叠偏好选项）。

**P3**
- [#151619](https://github.com/NousResearch/hermes-agent/issues/151619)：Safari 长提示因 Web Lock 名称 >1024 字符挂起（cause/upstream）。
- [#168875](https://github.com/NousResearch/hermes-agent/issues/168875)：GPT-Live 订阅渠道拒绝 append 事件。

---

## 6. 功能请求与路线图信号

- **主动式任务调度**（[#158538](https://github.com/NousResearch/hermes-agent/issues/158538)，维护者 @teknium1 发起）：与现有 comp/cron、Kanban 体系衔接，配合今日 [#169714](https://github.com/NousResearch/hermes-agent/pull/169714)（daily-interview skill）显示"主动性"是明确方向，大概率进入下一版本。
- **多模态原生输入**（[#169673](https://github.com/NousResearch/hermes-agent/pull/169673)）与 **Nous Portal GPT-Live**（[#169675](https://github.com/NousResearch/hermes-agent/pull/169675)）：Nous 生态深度绑定信号强烈。
- **可插拔 SessionDB**（[#23717](https://github.com/NousResearch/hermes-agent/issues/23717)）：👍12、讨论 5 条，长期 RFC，涉及 sweeper 风险标签，需架构决策，短期落地概率低但优先级上升中。
- **A2A 长任务返回 task id**（[#91687](https://github.com/NousResearch/hermes-agent/issues/91687)）：与 delegation 体系演进方向一致。
- **Enter/Ctrl+Enter 自定义**（[#49422](https://github.com/NousResearch/hermes-agent/issues/49422)，👍9）：低成本高频请求，重设计期（#163051）是顺势窗口。
- **网关生命周期独立告警频道**（[#76780](https://github.com/NousResearch/hermes-agent/issues/76780)）。

---

## 7. 用户反馈摘要

**痛点**：
- Desktop 空闲资源消耗（#127647，48 评论持续 2.5 个月）是最持久的不满。
- 更新机制是高频故障源：半安装、Desktop 崩溃、launchd 宿主无法解除重启义务（#125437、#148036、#144754），用户被迫手敲修复命令。
- 重设计界面（12-02 成为默认）引发回归潮，重度多 agent 用户抱怨会话查找退化（#162911、#163051）。
- 会话状态类 bug（转录错乱、queue 卡死、pinned 状态被覆盖）损害对数据完整性的信任。

**满意点**：
- 维护者响应速度快：大量当日创建、当日修复的 PR（如 #169723 等）。
- 功能方向获社区认可：主动性 RFC、多模态、usage 路由透明计费均获正面互动。

**典型场景**：macOS 多 profile 自托管重度用户、Windows WSL Desktop 用户、ChatGPT/Anthropic 订阅 OAuth 用户是 bug 报告三大来源群体。

---

## 8. 待处理积压

| 项目 | 状态 | 提醒 |
|---|---|---|
| [#125437](https://github.com/NousResearch/hermes-agent/issues/125437)（P1 更新失败无恢复） | 开启 2.5 月 | P1 级别但无 fix PR，本周 15 个 Discord 线程，应优先排期 |
| [#23717](https://github.com/NousResearch/hermes-agent/issues/23717)（SessionDB RFC） | 开启 7 月 | 12 👍，需 needs-decision 决策 |
| [#58226](https://github.com/NousResearch/hermes-agent/issues/58226)（用量显示错误） | 开启 5 月 | 12 👍，影响付费决策，修复成本低 |
| [#102811](https://github.com/NousResearch/hermes-agent/pull/../issues/102811)（Skills 过度加载 RFC） | 开启 3 月 | 影响上下文成本，与今日 #169714 skills 工作相关，可一并处理 |
| [#144570](https://github.com/NousResearch/hermes-agent/issues/144570)（sdlc-review 强制加载崩溃） | 开启 1.5 月 | Kanban 用户被系统性阻断 |
| [#143222](https://github.com/NousResearch/hermes-agent/issues/143222)（/dispatch 绕过并发上限） | 开启 1.5 月 | 有失控 agent 风险 |
| [#130797](https://github.com/NousResearch/hermes-agent/issues/130797)（v0.21.4 后启动变慢） | 开启 2.5 月 | 今日 #169690 可能部分缓解，建议关联验证 |

**结构性提醒**：开放 Issue 总量此前已超 1000（[#7335](https://github.com/NousResearch/hermes-agent/issues/7335)），今日关闭 33 vs 新开/活跃 385，净流入显著，建议加强自动分诊（现有 sweeper 标签体系已在发挥作用）与 triage 优先级驱动。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*