# OpenClaw 生态日报 2026-12-12

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-12 10:30 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-12

## 1. 今日速览

OpenClaw 今日保持高活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 400，关闭 100），PR 更新 500 条（待合并 315，已合并/关闭 185），并发布 3 个新版本（含今日 beta）。项目迭代节奏快，社区贡献活跃，多条高优先级 fix PR 已进入"ready for maintainer look"状态。但积压情况不容乐观：多个 P0/P1 级稳定性问题（Gateway 内存泄漏、启动阻塞、Windows 升级超时）已持续数月未修复，标注 `clawsweeper:no-new-fix-pr`，是当前项目健康度的主要隐忧。

---

## 2. 版本发布

今日关联 3 个 Release：

**v2026.12.12-beta.1**（[链接](https://github.com/openclaw/openclaw/releases)）
- **Knowledge 支持 Notion 页面学习**（Learn from Notion scribe，#214877，关联 #206845）——感谢 @gisk0、@jalehman、@chapati23
- **Google AI Ultra 订阅用户可直接使用 Gemini web 搜索**，无需单独申请 API key；已有搜索 API key 仍可继续使用
- 迁移注意：如依赖 Gemini web 搜索，可考虑从 API key 迁移到 Ultra 订阅凭据，降低密钥管理成本

**v2026.12.10**
- 内置 Codex 运行时识别 **GPT-6.3 Astra**，ChatGPT 订阅用户可直接对话，不再报"needs a newer Codex"错误（#218618，感谢 @VictorSesma、@daniel-lxs）
- 允许 GPT-6.3 Astra 在工具调用间保持连续推理（reasoning across tool calls）

**v2026.12.9**
- 大版本：2,752 commits、1,745 个 PR、201 位贡献者入册，规模可观
- 完整变更以 Release notes/Changelog 双格式发布

无明确破坏性变更声明，但 2026.12.x 系列已出现多处回归（见第 5 节），升级建议先在非生产环境验证。

---

## 3. 项目进展

今日 185 个 PR 合并/关闭，315 个待合并，方向集中在：

- **消息可靠性**：[#218682](https://github.com/openclaw/openclaw/pull/218682) 修复 Gateway 重启后子代理结果重复投递；[#219135](https://github.com/openclaw/openclaw/pull/219135) 保持 CLI 插件回复在原线程；[#218819](https://github.com/openclaw/openclaw/pull/218819) 修复 Slack DM 批量消息重复进入历史
- **子代理与会话状态**：[#218875](https://github.com/openclaw/openclaw/pull/218875) 修复 PostgreSQL 长会话中子代理结果保存导致 worker 崩溃；[#218999](https://github.com/openclaw/openclaw/pull/218999)（已关闭）修复新 Claude CLI 子进程截图/文本纠正顺序问题
- **多端 UI**：Android/WearOS 大视频不阻塞消息（[#194090](https://github.com/openclaw/openclaw/pull/194090)，已关闭）；iOS 历史搜索优化（[#219178](https://github.com/openclaw/openclaw/pull/219178)）；Web UI 草稿/@提及恢复（[#219177](https://github.com/openclaw/openclaw/pull/219177)）
- **Windows 稳定性**：[#218463](https://github.com/openclaw/openclaw/pull/218463) 修复升级后 Doctor 无法完成修复；[#219118](https://github.com/openclaw/openclaw/pull/219118) 修复 Windows CI 超时
- **进程治理**：[#218797](https://github.com/openclaw/openclaw/pull/218797) 修复启动器退出后遗留子进程不停止（关联长期 issue #104847）

整体看，今日推进以“消息丢失/重复 + 子代理生命周期 + Windows 可用性”三条主线为主，质量修复占比明显高于新功能，属于巩固型迭代。

---

## 4. 社区热点

讨论最多的 Issues：

1. **[#160959](https://github.com/openclaw/openclaw/issues/160959)（92 评论，P0）**：2026.9.6 起外部大插件捕获导致 Gateway 事件循环阻塞数分钟。热度极高，涉及 #144252 引入的回归，用户强烈要求修复。
2. **[#91588](https://github.com/openclaw/openclaw/issues/91588)（43 评论，P0）**：Gateway 内存泄漏，RSS 从 350MB 涨到 15.5GB，2-3 天 OOM。自 6 月开至今，是项目最长命的稳定性痛点。
3. **[#159662](https://github.com/openclaw/openclaw/issues/159662)（30 评论，P2）**：prepared-model-catalog.worker.js 无界泄漏 4-5GB/小时，provider 无关。与 #91588 相互印证，指向 worker 线程泄漏共性。
4. **[#187900](https://github.com/openclaw/openclaw/issues/187900)（29 评论，P1）**：Linux 上 `doctor` 所有模式启动即挂起。
5. **[#181662](https://github.com/openclaw/openclaw/issues/181662)（22 评论，P2）**：npm 升级期间 Gateway 停机约 19 分钟且逐版本恶化。

**诉求分析**：社区关注焦点不是缺功能，而是**长期内存泄漏、启动/升级停机、崩溃循环**这些运维级问题。多 issue 标注 `needs-maintainer-review` 且无 fix PR，用户在长时间跟踪和补充复现证据，情绪偏向耐心消耗中。

PR 侧热点：[#219042](https://github.com/openclaw/openclaw/pull/219042)（经典 ACP 权限请求接入审批代理）、[#218452](https://github.com/openclaw/openclaw/pull/218452)（允许 worker 使用请求者白名单之外的具名工具，安全敏感）、[#219172](https://github.com/openclaw/openclaw/pull/219172)（acpx 压缩重放上下文防 prompt 超限，P1）。

---

## 5. Bug 与稳定性

**P0**
- [#160959](https://github.com/openclaw/openclaw/issues/160959) 大插件捕获阻塞事件循环（2026.9.6 回归）——**无 fix PR**
- [#91588](https://github.com/openclaw/openclaw/issues/91588) Gateway 内存泄漏致 OOM——**无 fix PR**
- [#209705](https://github.com/openclaw/openclaw/issues/209705) Windows 升级 2026.11.12 超时（验证管线 65 分钟超 60 分钟上限，3/3 复现）——**无 fix PR**，但 #218463 部分覆盖升级后修复场景

**P1**
- [#187900](https://github.com/openclaw/openclaw/issues/187900) doctor 无限挂起——无 fix PR
- [#144809](https://github.com/openclaw/openclaw/issues/144809) 长回合 claude-cli 回复整体丢失——无 fix PR
- [#155563](https://github.com/openclaw/openclaw/issues/155563) 2026.9.5 service-child relay 残留回归——无 fix PR
- [#196512](https://github.com/openclaw/openclaw/issues/196512) Matrix E2EE crypto store 不可安全终态（**data-loss**）——无 fix PR
- [#182476](https://github.com/openclaw/openclaw/issues/182476) Windows 更新修复失败 OPENCLAW_STATE_LEASE_LOST——与 #218463 方向相关
- [#166894](https://github.com/openclaw/openclaw/issues/166894) Windows 多 agent Gateway 重启挂起 30 分钟至 2 小时——无 fix PR
- [#211784](https://github.com/openclaw/openclaw/issues/211784) cold transcript selection 单 pass 5-130 秒（2026.12.1）——无 fix PR
- [#162497](https://github.com/openclaw/openclaw/issues/162497) SQLite worker store 硬编码 64 上限，~64 agent 全部失败——无 fix PR

**安全类（P1，标注 impact:security）**
- [#132303](https://github.com/openclaw/openclaw/issues/132303) claude-cli 后端 `tools.deny` 静默失效，denied 工具仍可用
- [#133296](https://github.com/openclaw/openclaw/issues/133296) secrets apply 将共享 auth-profile 错误路由到 agent store
- [#46786](https://github.com/openclaw/openclaw/issues/46786) `tools.elevated.enabled: true` 使所有 exec 路由到宿主机而非沙箱
- [#65624](https://github.com/openclaw/openclaw/issues/65624) Mattermost slash command 明文回调 URL 泄露 token（CVSS 8.6/High）

**2026.12.x 新近回归**
- [#210881](https://github.com/openclaw/openclaw/issues/210881) 编辑隔离的 MEMORY.md/USER.md 未按文档恢复（2026.12.1）
- [#213571](https://github.com/openclaw/openclaw/issues/213571) 一处 Telegram 改动触发整 Gateway 级联重启（2026.12）

⚠️ 关键结论：**头部 P0/P1 稳定性与安全 issue 几乎全部没有对应 fix PR**，今日修复流量集中在消息/UX 级问题。

---

## 6. 功能请求与路线图信号

可能进入下一版本的需求（已有 PR 或讨论成熟）：
- **MCP 工具审批信封**（[#78308](https://github.com/openclaw/openclaw/issues/78308)，20 评论）：与已 open 的 #219042（ACP 权限走审批代理）方向一致，通道式审批管线是明确路线图
- **worker 具名工具授权扩展**（PR [#218452](https://github.com/openclaw/openclaw/pull/218452)，P1，维护者待审）：跨代理委托能力即将落地
- **媒体生成代理头透传**（PR [#219176](https://github.com/openclaw/openclaw/pull/219176) 覆盖 10+ provider）：企业代理场景刚需
- **Notion 知识导入**（已在 2026.12.12-beta.1 落地）

讨论中、尚无实现：
- 跨通道最终兜底投递语义（[#87561](https://github.com/openclaw/openclaw/issues/87561)，维护者参与）
- operator 按 MCP server 控制 turn 污染（[#209747](https://github.com/openclaw/openclaw/issues/209747)，已关闭/已链接 PR，可能已部分解决）
- 手机通知路由 agent 拆分 systemAgent 职责（[#212013](https://github.com/openclaw/openclaw/issues/212013)）
- 跨 PR 文档漂移检测（[#209231](https://github.com/openclaw/openclaw/issues/209231)）

**信号**：安全（审批/授权/密钥管理）和记忆可信度（MEMORY.md 污染/隔离）是当前产品决策密集区，多个 issue 标注 `needs-product-decision`。

---

## 7. 用户反馈摘要

**满意点**
- 新模型/runtime 支持响应快：GPT-6.3 Astra 支持、Gemini 免 key 搜索在用户提出后较短时间内落地
- 修复 PR 描述质量高（问题/影响/验证分节），社区对 roboclaw-bot 自动化工作流评价正面

**主要痛点（按提及频率）**
1. **升级即停机/失败**：Windows 用户反复遭遇升级超时、state lease 丢失、Doctor 挂起（#209705、#182476、#187900）——运维负担最重的一类
2. **消息静默丢失**：长回合回复消失（#144809）、WhatsApp/Slack 兜底投递缺失（#87561）——用户对“agent 做了工作但用户看不到”极其敏感
3. **内存泄漏**：需要定期重启 Gateway 已成多个用户的“例行操作”（#91588、#159662）
4. **配置被静默忽略**：tools.deny 不生效、gateway.env 不被读取（#216203）——安全预期落空
5. **记忆隔离太严且不透明**：MEMORY.md 被隔离后 owner 无通知（#210935，已关闭），自建 MCP server 无法豁免污染（#209747）

**典型场景**：systemd 用户服务长期运行的单机自部署用户、家庭共享网关（非 owner 使用者）、企业代理后多 provider 用户是报 bug 的三大群体。

---

## 8. 待处理积压

长期未解决、维护者需重点关注：

| Issue | 年龄 | 级别 | 状态信号 |
|---|---|---|---|
| [#91588](https://github.com/openclaw/openclaw/issues/91588) Gateway 内存泄漏 | ~6 个月 | P0 | needs-maintainer-review，无 fix PR |
| [#160959](https://github.com/openclaw/openclaw/issues/160959) 插件捕获阻塞 | ~2.5 个月 | P0 | source-repro 已确认，无 fix PR |
| [#65624](https://github.com/openclaw/openclaw/issues/65624) Mattermost token 泄露 | ~8 个月 | P1 安全 | linked PR open 但未合并 |
| [#46786](https://github.com/openclaw/openclaw/issues/46786) elevated exec 路由破坏 | ~9 个月 | P1 安全 | 无 fix PR |
| [#84662](https://github.com/openclaw/openclaw/issues/84662) Codex 历史膨胀 | ~7 个月 | P1 | fix-shape-clear 但无 PR |
| [#162636](https://github.com/openclaw/openclaw/issues/162636) 每次重启 325s 超时 SIGKILL | ~2.5 个月 | P1 | 已标 **stale** |
| [#162196](https://github.com/openclaw/openclaw/issues/162196) cron 全部 exec 失败 | ~2.5 个月 | P1 | 已标 **stale**，安全影响 |
| [#155359](https://github.com/openclaw/openclaw/issues/155359) SQLite 长事务持锁 | ~3 个月 | P1 | 证据包完备，无响应 |
| [#134446](https://github.com/openclaw/openclaw/issues/134446) macOS keychain SecretRef 不可用 | ~3.5 个月 | P1 | 无 fix PR |
| PR [#218040](https://github.com/openclaw/openclaw/pull/218040) Vitest 5 升级 | 1 天 | P2 | waiting on maintainer，XL 体量 |

**提醒**：两个 stale 标记的 P1（#162636、#162196）涉及安全与可用性，stale-自动关闭会造成问题流失。P0 内存泄漏类 issue 应优先排期——它们影响所有长期运行用户，且与多个“崩溃循环”标记互相纠缠。

---

**健康度小结**：迭代速度和社区输入质量优秀（每日 ~400 新 issue 活动、201 贡献者大版本），但高严重度 backlog 的清偿速度明显跟不上新增速度，建议维护者本周优先处理 #160959、#91588、#209705 三个 Windows/内存类 P0。

---

## 横向生态对比

# 个人 AI 助手开源生态横向对比分析报告 · 2026-12-12

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正处于**功能扩张与稳定性债偿并行**的关键阶段。头部项目均已进入“大版本高频滚更 + canary/beta 日常构建”的成熟迭代模式，Issue 日活跃量（~400-500 条）显示用户基数庞大且深度参与。然而两个项目的核心矛盾高度一致：**表层功能与 UI 迭代速度远快于底层 gateway/state 架构的稳定性修复**，长期运行用户的内存泄漏、空转 CPU 消耗、升级停机成为共性痛点。安全治理（工具授权、凭据路由、记忆污染防护）正从功能诉求演变为路线图核心议题。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（新开/活跃/关闭） | 500（400/100） | 494（389/105） |
| PR 更新（待合并/合并关闭） | 500（315/185） | 500（283/217） |
| Issue 关闭：新开比 | 1:4 | 1:3.7 |
| 今日 Release | 3（含 v2026.12.9 大版本、beta.1） | 1（canary，**CI 全红**） |
| 热点风险 | P0 内存泄漏积压 6 个月 | 性能类 P1/P2 无人认领 |
| 健康度 | ⚠️ 功能迭代快但高严重度 backlog 清偿严重滞后 | ⚠️ 吞吐极高、UI 收敛快，但底层架构债与发布管道可信度存疑 |

两者 Issue 关闭比均在 1:4 左右，短期积压均呈增长趋势。

## 3. OpenClaw 在生态中的定位

- **优势**：单日 3 个 Release、201 位贡献者的大版本规模（2,752 commits/1,745 PR），社区输入质量高（修复 PR 描述规范、自动化机器人工作流成熟）；多端覆盖最全（Android/WearOS/iOS/Web/Desktop/Matrix/Slack/Telegram/WhatsApp）；对上游模型变化的响应速度最快（GPT-6.3 Astra、Gemini 免 key 均短期内落地）。
- **技术路线差异**：OpenClaw 走“消息通道 + 子代理 + MCP 审批信封”的企业级多通道路线，安全治理（ACP 权限审批、记忆隔离）是产品决策密集区；Hermes 更聚焦 Desktop 体验与语音交互的消费者路线。
- **社区规模**：两者日活跃量级相当，但 OpenClaw 的 issue 生命周期更长（存在 6-9 个月的 P0/P1），暗示其单点用户基数与长期部署渗透更深。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent |
|---|---|---|
| **Gateway 资源治理** | 内存泄漏 OOM（#91588）、worker 无界泄漏（#159662） | 空转 CPU 0.5-1.2 核（#127647）、全量重读会话历史（#146643） |
| **会话状态/数据完整性** | 子代理结果重复投递、service-child relay 残留回归 | Compaction transcript 行重复（#155151）、时间戳不一致（#156992） |
| **上下文工程** | acpx 压缩重放防超限（PR #219172）、Codex 历史膨胀 | Skills 提示词 token 成本 RFC（#102811）、压缩/LCM-X 线 |
| **凭据/安全治理** | 4 个 P1 安全 issue（tools.deny 失效等）、MCP 审批信封 | 插件凭据强制走 secret_scope（rule 11） |
| **Windows 平台质量** | 升级超时、Doctor 挂起、state lease 丢失 | write_file 拒绝、更新期间 gateway 不可见、TicketBridge 杀进程 |
| **升级可靠性** | npm 升级 19 分钟停机且逐版本恶化 | canary CI 6 job 失败 |

## 5. 差异化定位分析

- **功能侧重**：OpenClaw——多消息通道集成、跨 provider 模型接入、企业代理场景（媒体代理头透传）；Hermes——Desktop redesign、语音交互（GPT-Live、移动端语音笔记）、IME 国际化细节。
- **目标用户**：OpenClaw 三大报障群体为 systemd 长期自部署用户、家庭共享网关非 owner 用户、企业代理多 provider 用户；Hermes 痛点集中于重度多 session Desktop 用户和 Windows 用户，偏个人消费者。
- **架构差异**：OpenClaw 是 gateway + worker + 多 CLI 后端（claude-cli/Codex）+ 多通道 hub 架构，复杂度高导致泄漏路径多；Hermes 的核心债务在 gateway 对 state store 的线性扫描式访问模式，属于可扩展性瓶颈。

## 6. 社区热度与成熟度

- **OpenClaw：质量巩固期**——185 个合并 PR 中质量修复占比明显高，但 P0/P1 几乎全部无 fix PR，且 `clawsweeper:no-new-fix-pr` 标签暗示维护者主动暂停承接修复。两个 P1 被 stale 自动化标记（#162636、#162196），有安全影响的问题流失风险。
- **Hermes Agent：快速打磨期**——单日 217 PR 合并、核心贡献者 @teknium1 批量 UI 精修，代码库快速收敛 UI 债务，但底层修复速度明显滞后，canary CI 持续全红侵蚀发布可信度。
- 分层结论：两者活跃度同级，但 Hermes 在“表层收敛速度”上占优，OpenClaw 在“生态广度与贡献者结构”上占优。

## 7. 值得关注的趋势信号

1. **稳定性成为留存瓶颈**：两个项目的社区情绪均从“要功能”转向“要可长期运行”——内存泄漏、空转 CPU、消息静默丢失是最高频抱怨。对开发者启示：智能体网关类项目必须尽早建立性能回归 CI（Hermes PR #168247 的发布性能对比 lane 值得借鉴）。
2. **安全与授权治理产品化**：MCP 工具审批信封、跨代理具名工具委托、凭据强制路由 secret_scope——工具调用安全正从配置项演变为架构级审批管线。
3. **记忆可信度成为新战场**：MEMORY.md 污染隔离、自建 MCP server 豁免机制表明“agent 记忆被污染”已被视为 P0 级风险类别。
4. **上游模型/依赖快速拖拽**：GPT-6.3 Astra、Gemini Ultra 订阅免 key、Python 3.14 依赖冲突——对上游变化的响应速度正在成为项目竞争力指标。
5. **Windows 是普遍短板**：两个项目 Windows 用户怨声集中，跨平台质量投入不足是生态共性缺口。

**综合判断**：OpenClaw 当前最大风险不是竞争，而是高严重度 backlog 的清偿速度——建议本周优先 #160959、#91588、#209705；同时可参考 Hermes 在发布性能门槛与 IME 等细节体验上的工程实践。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-12

## 1. 今日速览

Hermes Agent 今日维持高活跃度：Issues 更新 494 条（新开/活跃 389，关闭 105），PR 更新 500 条（待合并 283，已合并/关闭 217），并发布 1 个 canary 版本。社区讨论焦点集中在 **Desktop 性能与资源占用**（多个 P1/P2 gateway 空转 CPU 问题）以及 **12 月 2 日默认启用的新版 Desktop 界面带来的回归问题**。整体呈现“快速迭代 + canary 每日发布 + 大量小步 UX 修复”的开发节奏，Issue 关闭量与新开量之比约 1:3.7，短期积压略有增长，值得持续关注。

## 2. 版本发布

**canary.20261212T065149Z-v1.0.2**（2026-12-12）
- canary 渠道日常构建，提供 macOS Apple Silicon (M-series) DMG 等多平台桌面安装包。
- ⚠️ 注意：该 canary 的 CI 状态为 **red（6 个 job 失败）**，由机器人自动追踪于 [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)（已积累 46 条评论）。如需稳定体验，建议继续停留在 stable 渠道。
- 无破坏性变更说明发布，属常规滚更。

## 3. 项目进展

今日待合并 PR 中，以 @teknium1 为主的 Desktop 精修系列（批量 UX/回归修复）最为密集，显示新版界面默认化后的高强度收尾阶段：

- **性能优化**：[#168587](https://github.com/NousResearch/hermes-agent/pull/168587) — 首次打开聊天加载时间从 ~0.75-0.9s 降至 ~0.2-0.45s，消除双重重绘。
- **语音交互系列修复**：[#168609](https://github.com/NousResearch/hermes-agent/pull/168609)（语音打断显示用户原话而非内部指令）、[#168508](https://github.com/NousResearch/hermes-agent/pull/168508)（语音纠正后不再播报旧答案）、[#168619](https://github.com/NousResearch/hermes-agent/pull/168619)（移动端语音笔记在 Desktop 可播放）。
- **桌面 UX 批量修复**：[#168611](https://github.com/NousResearch/hermes-agent/pull/168611)（agent 头像重载后不再回退）、[#168624](https://github.com/NousResearch/hermes-agent/pull/168624)（Review 面向聚焦的 split chat）、[#168623](https://github.com/NousResearch/hermes-agent/pull/168623)、[#168620](https://github.com/NousResearch/hermes-agent/pull/168620)、[#168622](https://github.com/NousResearch/hermes-agent/pull/168622) 等十余条。
- **CI 质量保障**：[#168247](https://github.com/NousResearch/hermes-agent/pull/168247) — 在发布 E2E 中新增 Desktop 性能对比 lane（同机对比前一版本），将性能回归检测纳入发布门槛。
- **插件生态**：[#168384](https://github.com/NousResearch/hermes-agent/pull/168384)（connectors 出站文件安全加固、目录暂存）、[#167832](https://github.com/NousResearch/hermes-agent/pull/167832)（新增 cocomem 插件目录条目）、[#168628](https://github.com/NousResearch/hermes-agent/pull/168628)。

整体判断：项目正处于 Desktop redesign 的“打磨期”，单日 217 条 PR 合并/关闭意味着代码库以很快速度收敛 UI 债务，但底层（gateway/state）架构问题修复速度明显慢于表层。

## 4. 社区热点

| 主题 | Issue | 热度 | 核心诉求 |
|---|---|---|---|
| Canary CI 全红 | [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) | 46 评论 | 自动化追踪 6 个失败 job，发布管道可靠性受质疑 |
| 桌面空闲资源消耗追踪器 | [#127647](https://github.com/NousResearch/hermes-agent/issues/127647) | 46 评论 | 渲染进程 CPU/GPU、backend、内存四个机制的完整归因与分诊计划，用户对“闲置时烧 CPU”极度不满 |
| Gateway 全量重读会话历史 | [#146643](https://github.com/NousResearch/hermes-agent/issues/146643) | 25 评论，P1 | 数千 session 规模下 1.5-2.5 核消耗、30s 超时——重度用户的可扩展性痛点 |
| 插件凭据路由（Google Workspace） | [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) | 22 评论 | 架构治理议题：插件凭据必须走 `agent.secret_scope.get_secret`，禁止直读 `.env` |

值得注意：**性能类问题占据热度榜首**（4 条 P1/P2 性能 issue 活跃），是当前社区最大不满来源。

## 5. Bug 与稳定性（按严重程度）

**P1**
- [#146643](https://github.com/NousResearch/hermes-agent/issues/146643)：Gateway 随 store 规模线性重读全部会话历史，Desktop 超时。*暂无对应 fix PR 被引用，开放中。*
- [#156992](https://github.com/NousResearch/hermes-agent/issues/156992)：Compaction 摘要行时间戳与 display_order 不一致。开放中。
- [#155151](https://github.com/NousResearch/hermes-agent/issues/155151)：Compaction 造成 transcript 行重复（同 message_uid 写两次），属数据完整性问题。开放中。
- [#143653](https://github.com/NousResearch/hermes-agent/issues/143653)：从 kanban/cron worker 环境运行 `chat -q` 失败（Literal 契约拒绝继承的 `HERMES_SESSION_SOURCE` 标签）。开放中。

**P2**
- [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)：本次 canary 发布 CI 6 job 失败，直接影响发布质量。
- [#126622](https://github.com/NousResearch/hermes-agent/issues/126622)：Windows 上 `write_file` 永久拒绝（`st_ctime_ns` 源不匹配），影响多平台。
- [#163051](https://github.com/NousResearch/hermes-agent/issues/163051)：新版 Desktop 默认化后的回归问题汇总追踪器（关联 #152168），大量小修复 PR（今日 teknium1 系列）正在逐项消解。
- [#147756](https://github.com/NousResearch/hermes-agent/issues/147756)：Desktop Bot relay 遗失已完成的回复，重启无法恢复。
- [#151351](https://github.com/NousResearch/hermes-agent/issues/151351)：Windows 上 TicketBridge 10s/30s 定时杀掉 python helper，一次慢票据导致整体重新引导。
- [#143313](https://github.com/NousResearch/hermes-agent/issues/143313)：Python 3.14 上 `pip install -e .` 无法解析（Pillow 版本 pin 冲突）。上游因素。
- [#155582](https://github.com/NousResearch/hermes-agent/issues/155582)：Gateway 对已退休 session 无限重试（3560+ 行日志）。
- [#152798](https://github.com/NousResearch/hermes-agent/issues/152798)：多客户端下 session pin 状态互相覆盖。

## 6. 功能请求与路线图信号

- **会话可见性通知**（[#50718](https://github.com/NousResearch/hermes-agent/issues/50718)，👍3）：未读标记、needs-input 提示、OS 徽标——桌面多会话用户刚需，与 Desktop redesign 方向契合，很可能在近期版本落地。
- **Windows 最小化/托盘解耦**（[#119120](https://github.com/NousResearch/hermes-agent/issues/119120)）：经典 Windows 行为诉求，属于桌面打磨期典型收尾项。
- **Cron 声明式配置与执行状态分离**（[#75607](https://github.com/NousResearch/hermes-agent/issues/75607)，needs-decision）：架构级重构请求，配合 [#155028](https://github.com/NousResearch/hermes-agent/issues/155028)（cron 触发留下空 session + 35KB 策略回执）的性能压力，被采纳概率上升。
- **Skills 提示词 RFC**（[#102811](https://github.com/NousResearch/hermes-agent/issues/102811)，needs-decision）：模型过载 skill 的 token 成本问题，与压缩/上下文工程线（#156164、LCM-X）同方向。
- **插件凭据标准化**（[#137924](https://github.com/NousResearch/hermes-agent/issues/137924)）：已作为 catalog 硬性规则（rule 11），Google Workspace token 路由将是下一个落地目标。

## 7. 用户反馈摘要

**主要痛点**
- **闲置资源消耗是最大不满**：多位用户报告 gateway 空转烧 0.5-1.2 核（[#156339](https://github.com/NousResearch/hermes-agent/issues/156339)）、心跳轮询每 5s 全量扫描 state_meta（[#155028](https://github.com/NousResearch/hermes-agent/issues/155028)）。多 profile、重 session 用户受影响最重。
- **Windows 体验明显落后**：write_file 拒绝（#126622）、更新期间 gateway 不可见（#123490）、TicketBridge 定时杀进程（#151351）——Windows 用户怨声集中。
- **大规模使用下的退化**：数千 session 用户遭遇 30s 超时（#146643）；A2A 长任务 2 分钟必失败（[#78007](https://github.com/NousResearch/hermes-agent/issues/78007)）。
- **Webapp 边缘情况**：localStorage 满直接中断发送（[#156129](https://github.com/NousResearch/hermes-agent/issues/156129)）。

**满意点**
- 语音交互功能（Voice Chat、GPT-Live、移动端语音笔记）在被高频修复，用户可见改进快。
- IME/国际化处理（#168615 覆盖中日韩输入法）显示对细节的重视。
- 插件目录（plugin-catalog）更新流程自动化程度高，社区贡献门槛低。

## 8. 待处理积压

- **#127647（桌面资源消耗追踪器，46 评论，9 月底创建）**：P2 但影响面极大，多个 P1 子问题仍未根治，建议优先排期。
- **#78007（A2A 长任务超时，8 月初创建，8 评论）**：核心互操作场景长期不可用，已同步 Discord 多次反馈。
- **#75607（cron 配置分离，7 月底创建）**：needs-decision 状态搁置 4 个月以上。
- **#136242（OneBot v11 插件侧边栏，10 月初 PR）**：社区贡献的 PR 长期未合并，打击生态贡献者积极性。
- **#143313（Python 3.14 安装不可用）**：阻塞新版本 Python 采用，含上游依赖冲突，需主动协调。

**健康度小结**：贡献吞吐极高、UI 修复速度快、发布节奏稳定；风险集中在底层 gateway/state 架构性能债务累积、Windows 平台质量，以及 canary CI 持续全红对发布管道可信度的影响。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*