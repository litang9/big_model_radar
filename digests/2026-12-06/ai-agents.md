# OpenClaw 生态日报 2026-12-06

> Issues: 450 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-06 01:39 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-06

---

## 1. 今日速览

OpenClaw 今日保持高活跃度：24小时内 Issues 更新 450 条（新开/活跃 257、关闭 193），PR 更新 500 条（待合并 201、已合并/关闭 299），并发布了 3 个新版本（含一个 beta 和一个 extended-stable）。合并/关闭量约为待处理量的 1.5 倍，显示维护者吞吐良好，但 P0/P1 级问题（更新路径故障、OAuth 登录阻断）仍集中出现。社区焦点集中在 **更新/迁移可靠性、内存与性能回归、会话状态机缺陷** 三大主题，同时 beta 版本引入了“会话共享”这一重磅功能。

---

## 2. 版本发布

### v2026.12.3（当前 stable）
- **插件安装安全**：被中断安装的插件在能力（capabilities）获得批准前无法加载（#211376，感谢 @obviyus）——直接回应近期插件安装安全审查的担忧。
- **消息访问规则**：WhatsApp 和 Matrix 在 allowlist 无可用条目时拒绝消息，并处理 linked sender 场景——属安全收紧性质，**管理员应检查 allowlist 配置，避免规则收紧后误拒合法消息**。

### v2026.12.6-beta.1
- **会话级共享**：可邀请他人以 read / suggest / send 角色参与单个会话，并在 Control UI 或 iPhone 上管理访问权限（#204899、#204920、#210195、#210552、#210571）。
- iPhone UI 重设计（发布说明被截断，待完整 changelog）。
- ⚠️ beta 版本，不建议生产使用。

### v2026.10.35（extended-stable / 类 LTS）
- Gateway-only 版本 = 2026 年 10 月底代码 + 关键安全更新 + 可靠性/性能修复 + 新模型支持。适合追求稳定的部署。

**迁移注意**：若从 2026.11.x 升级到 2026.12.x，请留意“prepared-release 更新路径”相关 bug（见第 5 节），建议先在测试环境验证 `openclaw update` 全流程。

---

## 3. 项目进展

今日 PR 活动以修复为主，多个关键方向推进：

- **记忆/上下文压缩**：[#213437](https://github.com/openclaw/openclaw/pull/213437)（XL，P1）修复压缩后丢失 goals、decisions 和用户消息的问题——对长时间运行的助手是重大改进，直接回应 #205566 等 watchdog 压缩中断问题。
- **子代理恢复**：[#213476](https://github.com/openclaw/openclaw/pull/213476) 让运行中的 child 在 Gateway 优雅重启后可恢复，而非直接丢失——关联 #196199 长期回归。
- **更新路径修复**：[#213562](https://github.com/openclaw/openclaw/pull/213562)（安装目录移动后 bundled 插件 ERR_MODULE_NOT_FOUND）、[#213624](https://github.com/openclaw/openclaw/pull/213624)（跳过未变更 session 扫描，缩短更新停机）——都在攻 #181662 记录的 19 分钟停机问题。
- **记忆系统大动作**：[#213579](https://github.com/openclaw/openclaw/pull/213579)（XL）**将 Dreaming 作为 bundled 特性退役**，保留用户已有记忆与 automations；[#194637](https://github.com/openclaw/openclaw/pull/194637)（XL）升级本地嵌入模型到 EmbeddingGemma 2。记忆子系统正在架构性重塑。
- **安全修复**：[#213651](https://github.com/openclaw/openclaw/pull/213651)（MCP 连接警告只显示 server origin）、[#213643](https://github.com/openclaw/openclaw/pull/213643)（`memory forget` 后 dreaming 报告中残留可归属的 session 引语——隐私问题）。
- **平台体验**：[#209002](https://github.com/openclaw/openclaw/pull/209002) Feishu 消息确认 reaction；[#213633](https://github.com/openclaw/openclaw/pull/213633)（已关闭）修复配对 QR code 使用错误端口；WearOS [#213650](https://github.com/openclaw/openclaw/pull/213650)、Android [#213623](https://github.com/openclaw/openclaw/pull/213623) 多端修复。
- 值得注意：[#213645](https://github.com/openclaw/openclaw/pull/213645) 由 @obviyus **revert 了 #213381**（插件 npm 安装时序），说明安全边界改动仍在快速迭代，维护者主动纠错。

整体判断：项目在“更新可靠性”和“记忆架构”两条主线上有实质推进，移动端（Android/WearOS/iOS）投入明显加大。

---

## 4. 社区热点

1. **[#204775](https://github.com/openclaw/openclaw/issues/204775)**（111 评论）— prepared-release 更新路径的设计与现状跟踪。热度最高，反映社区对 `openclaw update` 可预测性的强烈诉求，与 v2026.12.3 的插件安装安全改动直接呼应。
2. **[#192547](https://github.com/openclaw/openclaw/issues/192547)**（31 评论）— ARM64 低内存主机上 Gateway 启动后 OOM。1 GiB 限制下的部署者持续反馈，和 #169797、#181432 构成“内存回归”集群。
3. **[#203442](https://github.com/openclaw/openclaw/issues/203442)**（26 评论）— 升级后 Doctor 失败"Plugin deepseek Doctor source must be prepared"，正好是 v2026.12.3 插件安装安全特性所针对的场景。
4. **[#196199](https://github.com/openclaw/openclaw/issues/196199)**（24 评论）— Codex helper 完成后无法唤醒父代理，用户被锁在助手外。已有 #213476 在推进修复。
5. **[#50093](https://github.com/openclaw/openclaw/issues/50093)**（22 评论）— WhatsApp 断线重连后静默丢失消息。长期 P1，v2026.12.3 的消息访问规则改动与其相关。
6. ⚠️ **[#205007](https://github.com/openclaw/openclaw/issues/205007)**（22 评论）— 一条措辞混乱的“设备被接管/Go 源码”报告，已转安全审查流程，大概率是用户误读，但维护者需正式回应以安抚社区。

---

## 5. Bug 与稳定性（按严重程度）

**P0**
- [#211931](https://github.com/openclaw/openclaw/issues/211931) Control UI 发起的更新在 npm 安装上失败 "No Git release is available for this channel"（CLI 路径正常）。release blocker，⚠️ 暂无 fix PR。
- [#210913](https://github.com/openclaw/openclaw/issues/210913) Google AI Ultra OAuth 登录被 Google 以 403 access_denied（app unverified/Testing mode）阻断。**这是上游验证问题，需要项目方完成 Google 应用审核**。⚠️ 暂无 fix PR。

**P1**
- [#205202](https://github.com/openclaw/openclaw/issues/205202) 2026.11.9→11.10 更新被 legacy session store 迁移异常阻断（1.3 GiB SQLite）；关联已关闭 PR #210906，⚠️ 修复未确认落地。
- [#208686](https://github.com/openclaw/openclaw/issues/208686) 调度器排空 work scope 后会话永久 `AsyncWorkScopeClosedError`。⚠️ 暂无 fix PR。
- [#205566](https://github.com/openclaw/openclaw/issues/205566) 360s watchdog 中断长会话的预压缩/记忆 flush；相关修复在 #213437 中推进。
- [#196512](https://github.com/openclaw/openclaw/issues/196512) Matrix E2EE 启动期间 reload/stop 导致 crypto store 进入不可用终态（数据丢失风险）。
- [#211931/#210696](https://github.com/openclaw/openclaw/issues/210696) 更新器无法识别 npm→prepared-release 转换后的包管理器归属。
- [#213148](https://github.com/openclaw/openclaw/issues/213148)（新，今日）stale checkpoint 后 tool surface pin 拒绝合法工具。⚠️ 新报，待 triage。

**P2 值得关注**
- [#213239](https://github.com/openclaw/openclaw/issues/213239) / [#213262](https://github.com/openclaw/openclaw/issues/213262)（均为今日新开）本地 Gemma 的 Automations 调用失败/循环到 32k token 上限——本地小模型用户体验问题。

---

## 6. 功能请求与路线图信号

- **会话共享**（beta.1 已落地）：细粒度角色（read/suggest/send）+ iPhone 管理，预计是 12 月主线功能。
- **WhatsApp 消息 backfill**（[#50093](https://github.com/openclaw/openclaw/issues/50093)）：22 条评论 + 与 12.3 消息规则改动同域，进入视野可能性高。
- **Active Memory 升级决策委托给插件**（[#151178](https://github.com/openclaw/openclaw/issues/151178)，linked PR open）：与 #213579 记忆架构重塑同轨，正在被推进。
- **不可绕过的出站策略强制**（[#56349](https://github.com/openclaw/openclaw/issues/56349)）：安全方向长期诉求，与 12.3 的访问规则收紧一致，信号积极。
- **Feishu 确认 reaction**（PR #209002 waiting on maintainer）：跨平台一致性改进，接近合并。
- **Cron 结束条件**（[#130247](https://github.com/openclaw/openclaw/issues/130247)）与 **ACP 子任务成本归因**（[#130257](https://github.com/openclaw/openclaw/issues/130257)）：长期积压，尚无明确信号。
- **反向信号**：Dreaming 被 bundled 退役（#213579），说明项目在收缩核心面、强化插件化——依赖 Dreaming 的用户需提前评估。

---

## 7. 用户反馈摘要

**痛点集中在四类：**
1. **升级即故障**：Doctor 失败、更新中途停机 19 分钟、npm/Git 通道识别错误——npm 全局安装 + systemd 的中重度用户受影响最大，反复出现在 #204775 讨论中。
2. **内存与资源**：ARM64/单 CPU 小主机用户（1 GiB 限内存）从 2026.9.4 升级后 RSS 从 ~300 MB 涨到 1.9 GB（#181432、#169797），部分导致 SQLite 超时和 crash loop。
3. **消息丢失**：WhatsApp 断线丢消息、子代理最终答案丢失、sessions.reset 后会话永久不可投递（#157173）——"message-loss"标签高频出现。
4. **本地模型摩擦**：Gemma/llama.cpp 用户在 Automations 场景遇到挂起和 token 上限循环。

**正面信号**：用户对 Doctor/更新流程的“可诊断性”改进总体认可（报错信息质量高、能精确定位 stage）；记忆系统（Active Memory 双车道架构）被认为设计合理；移动端快速跟进修复获得好评。

---

## 8. 待处理积压

| Issue | 状态 | 提醒 |
|---|---|---|
| [#50093](https://github.com/openclaw/openclaw/issues/50093) WhatsApp backfill | P1，开放超 8 个月 | 高影响，22 评论，建议纳入 12.x 路线图 |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文读取 19–25s | P1 source-repro | 性能债，影响重度用户 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) ACP 子任务成本不可归因 | P3→实际影响高 | $14 子任务 vs $0.04 父任务的归因黑洞 |
| [#185085](https://github.com/openclaw/openclaw/issues/185085) 修复未回port到 stable | P1 | main 已修但 2026.10.7 仍坏，backport 流程需关注 |
| [#186683](https://github.com/openclaw/openclaw/issues/186683) claude-cli prompt cache 全量重写 | P2 | 成本敏感用户直接多付费，966 MB DB 用户实测 |
| [#101188](https://github.com/openclaw/openclaw/issues/101188) Google Vertex 更名（已关闭） | closed | 检查是否有 PR 落地，避免“关而未修” |
| PR [#204379](https://github.com/openclaw/openclaw/pull/204379) sessions_spawn 附件 | XL，开放 12 天 | needs proof，需作者跟进 |

**健康度结论**：项目节奏健康（关闭率 > 开放率、版本发布规律、LTS 通道齐备），但“更新路径可靠性”已成为当前最大债务集群——近半数热门 issue 都指向 update/Doctor/activation 流程，建议维护者优先收口 #204775 跟踪的设计问题，并尽快解决 #210913 的 Google OAuth 验证（外部依赖，非代码可修）。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比分析 · 2026-12-06

## 1. 生态全景

个人 AI 助手开源生态正处于从“功能扩张”转向“可靠性收敛”的拐点期。两个头部项目（OpenClaw、Hermes Agent）均将主要工程资源投入更新路径可靠性、上下文压缩记忆完整性、多端体验打磨三大方向，而非新能力堆叠。本地模型（Ollama/llama.cpp/小参数 Gemma）用户已成为不可忽视的群体，但其在两个项目中均面临“开箱即坏”级摩擦。会话/记忆/插件的**架构性重塑**（OpenClaw 退役 Dreaming、Hermes 辩论 Doc-Chain Substrate）是当前最深层的行业议题。

## 2. 各项目活跃度对比

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 450（新开/活跃 257，关闭 193） | 500（新开/活跃 462，关闭 38） |
| Issue 关闭比 | ~75%（193/257） | ~8%（38/462） |
| PR 更新（24h） | 500（合并/关闭 299，待合并 201） | 500（待合并 267，终态 233） |
| Release | 3 个（stable + beta + extended-stable） | 0（canary v0.23.6 红灯阻塞） |
| 发布通道 | 三通道齐备（stable/beta/LTS） | 稳定版被 CI 阻塞 |
| P0/P1 存量 | 2 个 P0（其一为外部 OAuth 依赖）+ 6 个 P1 | 无 P0，但 P2 长期积压 10+ 项 |
| 健康度评估 | **质量巩固期**：吞吐良好、关闭率健康、版本节奏规律，最大债务是更新路径可靠性 | **快速迭代期**：产品（Desktop/Portal）迭代极快，但积压风险高、发布被 CI 卡住 |

## 3. OpenClaw 在生态中的定位

**优势：**
- **发布工程成熟**：三通道（stable/beta/extended-stable 类 LTS）+ 规律发布，对比 Hermes 的 canary 红灯阻塞，对生产部署者友好度明显更高。
- **issue 收口能力强**：75% 关闭比 vs Hermes 8%，维护者吞吐与 triage 纪律更好。
- **安全响应主动**：插件能力批准前置（#211376）、消息 allowlist 收紧、隐私残留修复（#213643）、以及主动 revert 纠错（#213645），安全迭代速度是标杆。

**技术路线差异：**
- OpenClaw 走**收缩核心面 + 插件化**路线（退役 Dreaming bundled、Active Memory 决策委托插件），架构在做减法。
- Hermes 走**产品化聚合**路线（Desktop/Portal/Cloud/gateway 鉴权统一），加法为主，并做长线基础设施投资（RE2 迁移、Pluggable SessionDB RFC）。

**社区规模对比**：两者原始活动量均触顶（500 条/日），但 OpenClaw 的社区信号更多沉淀在深度设计讨论（#204775 111 评论 vs Hermes #143379 134 评论，量级相当）；Hermes 的社区诉求更偏终端 UX 投诉，OpenClaw 更偏运维/可靠性——反映用户画像分层。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **上下文压缩/记忆完整性** | #213437 修复压缩丢失 goals/decisions；Dreaming 退役；#205566 watchdog 中断 | #143379 Doc-Chain RFC（134 评论，6 周辩论）；#45535 中断污染压缩态 | 长会话下记忆不丢失、provenance 可追溯、压缩成本可控——两个项目的**头号架构议题** |
| **更新路径可靠性** | #204775（111 评论）、#211931 P0、19 分钟停机集群 | #23717 SQLite state.db 锁死死亡螺旋（11 👍）、#86027 FTS 索引兼容 | “更新本身比功能更伤人”是共同债务 |
| **本地模型可用性** | #213239/#213262 本地 Gemma Automations 循环 | #87697 Ollama 流取消、#164122 llama.cpp 开箱即坏、#158941 AMD APU 显存误判 | 本地部署用户在两个项目中均为**被系统性忽视的群体** |
| **MCP 集成质量** | #213651 连接警告 origin 修复 | #81793 Session-Id 丢失（4 个月未修）、#88698 双协议收敛 | MCP 生态扩展快于客户端实现质量 |
| **多端一致性** | Android/WearOS/iOS/Feishu 多线修复 | Desktop UX 修复批次（Stop 语义、确认对话框） | 移动/桌面体验碎片化 |
| **子代理/成本归因** | #196199/#213476 子代理恢复 | ACP 类似问题（成本归因） | 子代理生命周期与计费透明度 |

## 5. 差异化定位分析

- **功能侧重**：OpenClaw 强调**会话级协作**（会话共享 read/suggest/send 角色）与**记忆系统**（Active Memory 双车道、EmbeddingGemma 2）；Hermes 强调**产品矩阵**（Desktop/Portal/Cloud/群聊/自定义 personality）。前者做“助手的大脑”，后者做“助手的躯壳与界面”。
- **目标用户**：OpenClaw 明显服务**自托管运维型用户**（npm+systemd、ARM64 小主机、WhatsApp/Matrix/Feishu 接入者）；Hermes 服务**消费级与本地模型玩家**（Ollama/llama.cpp/APU 用户抱怨集中度佐证）。
- **架构关键差异**：OpenClaw 单体 Gateway + 插件化收缩，数据层 SQLite（1.3 GiB 迁移即出问题）；Hermes 同样 SQLite 深度耦合，但社区已开始推动 PostgreSQL/MySQL 可插拔化（#23717）——Hermes 在数据层演进意愿更强，OpenClaw 在数据层主要靠修复。

## 6. 社区热度与成熟度

- **快速迭代阶段**：Hermes Agent。Desktop 一天内近 10 个 UX/鉴权 PR，反馈→修复转化速度快（值得肯定），但 issue 关闭比 8%、canary 红灯、P2 长期积压 4 个月+，是典型的“跑得快、欠得多”。
- **质量巩固阶段**：OpenClaw。关闭率健康、发布规律，但“更新路径”债务集群（近半热门 issue 指向 update/Doctor）+ 两个 P0（其中 Google OAuth 验证属**非代码可修的外部依赖**，风险最不可控）。
- 共同成熟度信号：两者都出现**安全工程化**（OpenClaw 插件能力批准、Hermes defusedxml/S314 + Jira 安全工单自动化），表明生态正从草莽期进入合规期。

## 7. 值得关注的趋势信号

1. **“可靠性”正在替代“能力”成为竞争主轴**——两个头部项目同时把 update/压缩/恢复放在路线图中心，对开发者意味着：智能体框架的差异化护城河正转向长期运行的稳定性工程。
2. **记忆/压缩架构是下一个大分水岭**——OpenClaw 的“压缩修复 + Dreaming 退役”与 Hermes 的“Doc-Chain RFC 134 评论”殊途同归：持久化 provenance、避免用户重复劳动。构建长会话产品的团队应密切关注，避免自研重蹈两者已记录的坑（watchdog 中断、双倍压缩成本）。
3. **本地模型是一块被低估的必争之地**——两个项目均积压数月未修的本地模型 P2 级 bug，说明供给端投入不足；率先系统性解决 llama.cpp/Ollama/低显存路径的项目将吃到这部分高粘性用户。
4. **插件化收缩 vs 平台化聚合两条路线并行**——OpenClaw 做减法（核心面收缩），Hermes 做加法（多端聚合）。观察 #213579 退役后 OpenClaw 插件生态能否承接，将验证“插件化瘦身”是否可行。
5. **外部依赖风险开始浮出水面**——OpenClaw 的 Google OAuth 403（需上游应用审核）提醒所有智能体开发者：接平台级 OAuth 的功能，验证状态是不可控的外部单点故障，架构上需准备降级路径。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报（2026-12-06）

## 1. 今日速览

今日项目处于**高度活跃状态**：过去 24 小时 Issues 更新达 500 条（新开/活跃 462 条，关闭 38 条），PR 更新同样触顶 500 条（待合并 267，已合并/关闭 233），显示开发节奏极快但 issue 关闭比明显偏低（约 8%）。无新版本发布，但 Canary 流水线 `canary.20261205T064525Z-v0.23.6` 红灯（111 个 job 失败），是当前发布通道的主要阻塞。今日热点集中在 **Hermes Desktop/Portal 大规模 UX 修复批次** 和 **Cloud 网关鉴权切换（gateway session authority）** 两条主线上，MCP 兼容性与本地模型（Ollama/llama.cpp/APU）问题持续发酵。

---

## 2. 版本发布

今日无新版本发布。注意：canary `v0.23.6` 发布失败（[#163973](https://github.com/NousResearch/hermes-agent/issues/163973)），111 个 job 红灯，稳定版发布暂被阻塞。

---

## 3. 项目进展

今日合并/关闭的代表性 PR（数据未按 PR 区分合并与关闭，以下为已进入终态的重要项）：

- **[#164384](https://github.com/NousResearch/hermes-agent/pull/164384)** [已关闭] `hermes gateway migrate --backends` 不再迁移 Hermes Cloud 托管 agent 的 dashboard（通过 `HERMES_HOSTING=nous_cloud` 标记识别）——继续推进 Cloud/gateway 权责切分。
- **[#164630](https://github.com/NousResearch/hermes-agent/pull/164630)** [已合并，其后继 #164633 为今日活跃] 引入 `defusedxml` + ruff S314 规则，安全审计自动化持续加码。

今日新开的重磅方向性 PR：

- **[#164802](https://github.com/NousResearch/hermes-agent/pull/164802)** / **[#164813](https://github.com/NousResearch/hermes-agent/pull/164813)**：让 Desktop/移动端的 Hermes Cloud 机器与 Nous Portal agent token 在 gateway Webapp 上正常工作（401 修复）——**解锁 Cloud 从 `hermes dashboard` 切换到 gateway Webapp**，是当前最大的架构迁移项。
- **[#164809](https://github.com/NousResearch/hermes-agent/pull/164809)**：统一 Stop 按钮语义——只结束当前回复，不动后台进程和消息队列，被拒时回滚并显示 Retry。
- **[#164808](https://github.com/NousResearch/hermes-agent/pull/164808)**：为 Desktop 的重启/Update all/token 删除/解绑等高危操作加确认，并让 Settings 的"Applies to"选择器真正生效。
- **[#164800](https://github.com/NousResearch/hermes-agent/pull/164800)**：群聊中支持事后添加/移除 Bot（抢救自 #157971）。
- **[#164796](https://github.com/NousResearch/hermes-agent/pull/164796)**：Settings 内创建/编辑/删除自定义 personality，无需手改 `config.yaml`。
- **[#158716](https://github.com/NousResearch/hermes-agent/pull/158716)**：RE2 迁移栈 S0 阶段（stdlib `re` → Google RE2），含 musl/Termux 构建支持——性能与 DoS 防护的长线投资。
- **[#162050](https://github.com/NousResearch/hermes-agent/pull/162050)** / **[#162081](https://github.com/NousResearch/hermes-agent/pull/162081)**：Dependabot/安全报告自动建 Jira 工单 + 稳定版发布后自动闭环。

**整体判断**：Desktop/Portal 产品线（HADESK 系列）进入密集打磨期，今日一天内近 10 个 UX/鉴权 PR，项目整体向 v0.23.x 稳定版稳步推进，但发布被 CI 红灯卡住。

---

## 4. 社区热点

1. **[#143379](https://github.com/NousResearch/hermes-agent/issues/143379)**（134 评论）— "Doc-Chain Substrate" RFC：持久记录在压缩中保留 provenance、agent 重读而非让用户重复。社区对**上下文压缩后记忆丢失**问题的讨论已持续 6 周以上，这是本项目最核心的长期设计辩论。
2. **[#23717](https://github.com/NousResearch/hermes-agent/issues/23717)**（29 评论，11 👍）— Pluggable SessionDB（PostgreSQL/MySQL）RFC：针对"更新时 SQLite `state.db` 被锁死"的死亡螺旋。11 个 👍 说明社区对**摆脱 SQLite 单文件依赖**诉求强烈。
3. **[#122609](https://github.com/NousResearch/hermes-agent/issues/122609)**（28 评论）— Skills Hub 索引过期 28.1h（阈值 26h），文档站点自动巡检持续报 degraded，属基础设施老化。
4. **[#87697](https://github.com/NousResearch/hermes-agent/issues/87697)**（15 评论）— Hermes 客户端 ~1.5s 取消本地 Ollama 流，触发 `<unused49>` token 循环。**本地模型用户的核心痛点**，8 月至今未解。
5. **[#86027](https://github.com/NousResearch/hermes-agent/issues/86027)**（10 评论）— SQLite 3.53.4 报 v0.18.2 遗留 FTS 索引 malformed，升级路径兼容性问题（标记 duplicate/cause/upstream）。

---

## 5. Bug 与稳定性

| 严重度 | Issue | 摘要 | 状态 |
|---|---|---|---|
| P2（发布阻塞） | [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) | Canary v0.23.6 红灯，111 job 失败 | CI 自动跟踪中，无 fix PR |
| P2 | [#164122](https://github.com/NousResearch/hermes-agent/issues/164122) | llama.cpp 本地模型默认 `reasoning_effort=medium` 被 Qwen4 模板拒绝，**开箱即坏**且无配置项可绕过（作者自标 P1） | 无 fix PR，需尽快 triage |
| P2 | [#158941](https://github.com/NousResearch/hermes-agent/issues/158941) | Linux AMD APU 显存预算按全部系统 RAM 估算（高估 1.87x），加载即 `ErrorDeviceLost` | 无 fix PR |
| P2 | [#144503](https://github.com/NousResearch/hermes-agent/issues/144503) | macOS 睡眠后 session turn lease 墙钟到期，唤醒即硬中断当前 turn | 无 fix PR |
| P2 | [#81793](https://github.com/NousResearch/hermes-agent/issues/81793) | MCP HTTP 客户端不保留 `Mcp-Session-Id`，所有后续调用 400 | 长期未修 |
| P2 | [#45535](https://github.com/NousResearch/hermes-agent/issues/45535) | 中断污染压缩状态，造成双倍压缩成本（计费相关） | 无 fix PR |
| P2 | [#86512](https://github.com/NousResearch/hermes-agent/issues/86512) | `session_search` 跨 profile 泄漏 SQLite 连接，连接计数永久膨胀 | 无 fix PR |
| P2 | [#149560](https://github.com/NousResearch/hermes-agent/issues/149560) / [#152798](https://github.com/NousResearch/hermes-agent/issues/152798) / [#148318](https://github.com/NousResearch/hermes-agent/issues/148318) | Desktop 显示层：回复重绘、pin 状态被覆盖、点击 session 替换 main tab | 部分由今日 Desktop PR 批次（#164806 等）间接收敛 |
| P3 | [#85117](https://github.com/NousResearch/hermes-agent/issues/85117) / [#126362](https://github.com/NousResearch/hermes-agent/issues/126362) | systemd 检测/修复警告误报（--user scope 无条件查询、drop-in 指令不被识别） | 无 fix PR |
| P3 | [#100282](https://github.com/NousResearch/hermes-agent/issues/100282) | 手动 `hermes cron run` 被未变化的 monitor 输出抑制，无法测试 | 无 fix PR |

**安全面**：今日已合并 defusedxml/S314（#164633 后继），Jira 安全工单自动化（#162050/#162081）落地，安全工程化投入明显。

---

## 6. 功能请求与路线图信号

结合 RFC 与今日 PR 判断纳入下一版本概率：

- **高概率（已在实现中）**：Cloud/gateway 鉴权统一（#145171 已 CLOSED + #164802/#164813）→ v0.23.x 核心；Desktop personality 编辑（#164796）、群聊成员管理（#164800）、Stop 语义统一（#164809）。
- **中概率**：`inject_message(origin=...)` 可开启 operator 列表中的聊天（[#148065](https://github.com/NousResearch/hermes-agent/issues/148065)，已有 PLG-6 编号跟踪）；插件凭据走 Hermes secret scope（[#137924](https://github.com/NousResearch/hermes-agent/issues/137924)，catalog rule 11 已被反复重申，属既定规则落地）。
- **长线/决策中**：Pluggable SessionDB（#23717，needs-decision，涉及 SQLite 深度耦合，短期内更可能先修 hot-update 锁死问题）；Doc-Chain substrate（#143379，P4 属长期架构探索）；MCP 双协议时代一致性收敛（[#88698](https://github.com/NousResearch/hermes-agent/issues/88698)，needs-decision）。
- **明确信号**：RE2 迁移（#158716）启动 S0，正则引擎更换是多版本工程，说明团队在为大规模输入场景的鲁棒性铺路。

---

## 7. 用户反馈摘要

- **本地模型用户持续不满**：Ollama 流被 1.5s 取消（#87697）、llama.cpp 默认参数开箱即坏（#164122）、AMD APU 显存误判（#158941）——本地部署路径的用户体验是当前最集中的抱怨点，且多为数月未解的旧 issue。
- **升级体验差**：SQLite 版本兼容（#86027）、`hermes update` 与运行中实例的 state.db 锁冲突（#23717）、误报警告（#126362、#85117、#91144）——多个 issue 指向“更新本身比功能更伤人”。
- **Desktop 用户抱怨交互细节**：回复重复绘制、pin/tab 行为不符直觉、误点高危按钮无确认（今日 PR #164806–#164809 直接响应了这批反馈，社区诉求转化速度值得肯定）。
- **正面信号**：#23717 的 11 👍、#152798 的 2 👍 表明功能请求获得真实共鸣；skills 生态（#164807 新插件包上架）显示第三方贡献在流入。

---

## 8. 待处理积压（提醒维护者关注）

- **[#87697](https://github.com/NousResearch/hermes-agent/issues/87697)**（8-16 至今，P2，needs-repro）：Ollama 流取消 bug，本地模型用户的头号痛点，4 个月无修复。
- **[#81793](https://github.com/NousResearch/hermes-agent/issues/81793)**（8-08 至今，P2）：MCP Session-Id 丢失，阻塞所有 HTTP MCP 服务器用户。
- **[#88698](https://github.com/NousResearch/hermes-agent/issues/88698)**（8-17 至今，needs-decision）：MCP 2.0/1.x 双协议兼容收敛，长期悬而未决。
- **[#72269](https://github.com/NousResearch/hermes-agent/issues/72269)**（7-26 至今）：自我改进 review 可把失败任务写成"已验证 skill"，**信任与安全问题**，值得提高优先级。
- **[#80841](https://github.com/NousResearch/hermes-agent/issues/80841)**（8-07 至今）：确认 widget 无法在 CLI/TUI/Matrix 完成，跨端交互断头路。
- **[#122609](https://github.com/NousResearch/hermes-agent/issues/122609)**：Skills Hub 索引巡检反复报 degraded，文档基建需要一次根因处理而非周期性报警。

**健康度小结**：吞吐极高、产品迭代快（尤其 Desktop 线），但 P2 级长期积压 issue 较多、canary CI 红灯阻塞发布，建议优先疏通 CI、处理本地模型三连 bug，并提高 issue 关闭速率（当前 38/462 ≈ 8%，存在积压风险）。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*