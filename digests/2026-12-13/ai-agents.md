# OpenClaw 生态日报 2026-12-13

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-13 08:32 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-13

## 1. 今日速览

OpenClaw 今日保持高活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 301，关闭 199），PR 更新 500 条（待合并 231，已合并/关闭 269），关闭率与合并吞吐均处于健康区间。今日发布 1 个新版本 **v2026.12.12-beta.2**，重点集成了 GPT-6.3 Astra 模型支持。社区讨论焦点集中在 Gateway 事件循环阻塞、SQLite 存储层稳定性与多渠道消息投递可靠性等长期系统性问题上。整体来看，项目处于快速迭代期，维护者（@obviyus、@steipete 等）响应及时，但部分 P0/P1 级历史 Bug 积压仍需关注。

## 2. 版本发布

### v2026.12.12-beta.2 ([Release](https://github.com/openclaw/openclaw/releases))

**核心更新：**
- 支持在捆绑的 Codex 运行时中使用 **GPT-6.3 Astra** 模型，并可在支持的 OpenClaw 路由上启用 **Persistent reasoning（持久推理）**；OpenClaw 会自动维护 Astra 所支持的上下文与速度设置（#218671、#218618、#218616、#218626，关联 #218613、#218621）。感谢 @VACInc、@VictorSes。

**迁移注意事项：** 未标注破坏性变更。使用 Codex 运行时并希望切换到 Astra 的用户建议在非生产会话先行验证 Persistent reasoning 行为（注意关联的 #220134 PR 正在修复 Persistent 压缩后的 deadline 恢复问题）。

## 3. 项目进展

今日合并/关闭 PR 269 条，主要进展：

**模型与运行时**
- [#220229](https://github.com/openclaw/openclaw/pull/220229)（已合并）：修复空闲 Claude CLI 子进程持有已结束 turn 执行上下文的问题，释放 warm 进程中的会话状态引用——缓解 session-state 类泄漏。
- [#220134](https://github.com/openclaw/openclaw/pull/220134)：Persistent turn 压缩后的 deadline 恢复限定到活跃 run，等待作者更新。
- [#219880](https://github.com/openclaw/openclaw/pull/219880)（已合并）：turn 提前停止时释放等待中的回复，避免子任务完成被挂起。

**多渠道与 Agent**
- [#212397](https://github.com/openclaw/openclaw/pull/212397)：修复 Gemini Live 紧接回答后重复相同 consult 调用导致的双重执行（XL 规模，ready for maintainer look）。
- [#210441](https://github.com/openclaw/openclaw/pull/210441)：修复后台命令完成后答案被发送两次的问题（关联 #196732）。

**性能与工程质量**
- [#220215](https://github.com/openclaw/openclaw/pull/220215)：Control UI Context 面板不再对每个用户 turn 重访历史工具步骤，工具密集型会话打开速度显著提升。
- [#220195](https://github.com/openclaw/openclaw/pull/220195)：收缩翻译文件与 CI checkout 体积——当前 clone 中 22,168 个内存对象占了 14.53 GB / 17.67 GB 可达对象，属重大仓库瘦身。
- [@vincentkoc](https://github.com/openclaw/openclaw/pulls?q=author:vincentkoc) 提交了十余个 cron 子系统注释清理 PR（#220262–#220279 系列），多数已合并，属持续代码卫生工作。
- [#220213](https://github.com/openclaw/openclaw/pull/220213)：`sessions_list` 默认调用不再为未返回的 facet 继续扫描，多 Agent 大型 inventory 搜索更流畅。

整体评估：今日在消息可靠性（双发/挂起回复）、内存泄漏、性能三条线上均有实质推进，合并吞吐 269 条显示 CI 与审核管线运转良好。

## 4. 社区热点

1. **[#160959](https://github.com/openclaw/openclaw/issues/160959)**（92 评论，P0，OPEN）— Gateway 捕获大型外部插件时事件循环阻塞数分钟（2026.9.6 回归）。这是社区关注度最高的问题，自 9 月底持续至今，影响所有使用大型插件依赖树的用户，发生在启动及模型运行时 republish 时。**尚无修复 PR**，标签含 `needs-maintainer-review` + `source-repro`，属最高优先积压。

2. **[#192547](https://github.com/openclaw/openclaw/issues/192547)**（32 评论，P2，OPEN）— 受限 ARM64 主机上 Gateway 启动内存不足：1 GiB 限制下 ready 后、首次模型响应前 OOM。反映低端设备（树莓派类）自托管用户群的诉求，与 [#187579](https://github.com/openclaw/openclaw/issues/187579)（Pi500 重启写 1.5 GB）共同构成“低配硬件支持”主题。

3. **[#119720](https://github.com/openclaw/openclaw/issues/119720)**（30 评论，P1，CLOSED）— 同步 Agent 持久化与 transcript 维护在规模下阻塞事件循环。历史问题经 #140231、#138984 部分修复后今日关闭，是存储层长期治理的里程碑。

4. **[#123792](https://github.com/openclaw/openclaw/issues/123792)**（23 评论，P2，OPEN）— CLI 后端下 Assistant turn 渲染两次（实时分块视图 + 聚合记录）。被标为 `good first issue`，是社区新贡献者的入口机会。

5. **[#194664](https://github.com/openclaw/openclaw/issues/194664)**（14 评论，P0，CLOSED）— Codex protected continuation 阻塞所有后续消息。发布阻塞级问题今日关闭，利好 Codex 路线稳定性。

## 5. Bug 与稳定性（按严重程度）

### P0
- **[#160959](https://github.com/openclaw/openclaw/issues/160959)** Gateway 插件捕获阻塞事件循环数分钟（crash-loop，regression）— ❌ 无 fix PR，**最紧急**。
- **[#213334](https://github.com/openclaw/openclaw/issues/213334)** Windows 上 npm 全局安装迁移到 managed release 后更新所有权检测失败（regression，release-blocker，12-05 新报）— ❌ 无 fix PR。
- **[#194664](https://github.com/openclaw/openclaw/issues/194664)** Codex continuation 阻塞 — ✅ 已关闭（修复落地）。

### P1
- **[#101793](https://github.com/openclaw/openclaw/issues/101793)** Signal 渠道静默丢弃 tool call 前的 assistant 文本（message-loss）— ❌ 无 fix PR，开放近 5 个月。
- **[#193150](https://github.com/openclaw/openclaw/issues/193150)** memory-core Dreaming Promotion cron 无进度上报，多 Agent 部署下每夜误报 abort — ❌ 无 fix PR。
- **[#213571](https://github.com/openclaw/openclaw/issues/213571)** 一个 Telegram 配置变更因禁用账户的 SecretRef 触发整个 Gateway 热重启失败（regression）— ❌ 无 fix PR。
- **[#200148](https://github.com/openclaw/openclaw/issues/200148)** macOS SIGUSR2 in-process restart 挂死，launchd 不 respawn — ❌ 无 fix PR。
- **[#206030](https://github.com/openclaw/openclaw/issues/206030)** 迁移后 transcript backlog 无法排空，会话 DB 降级、消息被拒 — ❌ 无 fix PR。
- **[#218558](https://github.com/openclaw/openclaw/issues/218558)** incognito 会话 spawn 的子 Agent 首次推理前死亡（12-11 新报，regression）— ❌ 无 fix PR。
- **[#142922](https://github.com/openclaw/openclaw/issues/142922)** system-agent 委派丢失 active run authority — ✅ 已关闭。

### P2 及以下（选摘）
- **[#187309](https://github.com/openclaw/openclaw/issues/187309)** SQLite WAL/SHM 身份不匹配导致 crash-loop — ❌ 开放中。
- **[#204283](https://github.com/openclaw/openclaw/issues/204283)** Discord provider 升级 2026.11.7 后静默重启循环 — ✅ 已关闭。
- **[#212210](https://github.com/openclaw/openclaw/issues/212210)** 高延迟链路被心跳判死，Control UI/iOS 高成本重连 — ❌ 开放，`needs-product-decision`。

**模式观察**：大量开放 Bug 集中在三个子系统——**Gateway 生命周期/事件循环**（插件捕获、重启、drain）、**SQLite transcript 存储**（WAL/SHM、迁移 backlog、压缩）、**渠道消息投递**（Signal/Discord/Telegram 静默丢消息）。三者均有 `clawsweeper:no-new-fix-pr` 标签，是修复管线的主要缺口。

## 6. 功能请求与路线图信号

可能进入下一版本的信号：
- **[#220265](https://github.com/openclaw/openclaw/pull/220265)**（iOS Swarm worker 可视化）与 **[#220272](https://github.com/openclaw/openclaw/pull/220272)/**[#220270](https://github.com/openclaw/openclaw/pull/220270)（iOS 聊天细节）— 一批 iOS 体验 PR 今日集中提交，iOS 端为当前投入方向。
- **[#217184](https://github.com/openclaw/openclaw/pull/217184)**（XL，P1，security）：已登录用户自主注册个人设备，减少管理员审批瓶颈 — 等待作者更新，落地后显著改善共享 Gateway 多人场景。
- **[#218360](https://github.com/openclaw/openclaw/issues/218360)** `/private` 不落盘 DM 会话 — 12-11 新功能请求，切中隐私需求，尚无 PR。
- **[#212209](https://github.com/openclaw/openclaw/issues/212209)**（CLOSED）独立关闭 Agent 桌面控制而不禁用视觉 — 已被处理，可能随下版发布。
- **[#138279](https://github.com/openclaw/openclaw/issues/138279)** Linux aarch64 官方 companion 构建（deb + AppImage）— 长期请求，结合 #192547 的 ARM 内存问题，ARM 生态支持呼声渐强。
- **GPT-6.3 Astra + Persistent reasoning** 已随 beta.2 落地，#220134 的修复表明该路线仍在打磨，预计下个正式版继续深化。

## 7. 用户反馈摘要

**痛点：**
- **消息丢失是最伤信任的问题**：Signal 文本被吞（#101793）、Telegram 附件发不出（#202741）、Discord 审批卡从未送达（#218632）——用户反复强调“GUI 显示成功但外部渠道没收到”这类静默失败比崩溃更难排查。
- **低配硬件/边缘设备用户被边缘化**：1 GiB ARM64 OOM（#192547）、Pi500 1.5 GB 重写（#187579）、高延迟网络下的重连风暴（#212210）——自托管轻量用户群明确要求资源画像优化。
- **升级路径脆弱**：Windows npm 迁移所有权检测失败（#213334）、macOS/Windows node-only 安装更新后 Gateway trial 不激活（#213569）——用户对 `openclaw update` 的可靠性信心不足。
- **自动化/多 Agent 场景踩坑多**：`agents.ownership: "explicit"` 下 recap 处理器每日 60–400 次报错（#212259）、夜间 cron 误 abort（#193150）。

**满意点：**
- 报告质量高、复现详尽（如 #181084 由 OpenClaw Agent 代为提交并标注实测数据），显示用户社区与工具本身深度绑定，形成“用 OpenClaw 报 OpenClaw Bug”的正循环。
- 维护者对 P0 发布阻塞问题（#194664）处理及时；`clawsweeper` 标签体系与 issue 评级（🦞 diamond lobster 等）让优先级透明可循。
- 每日大量“小而美”的 UX PR（hex 色值预览、favicon、Swarm 卡片）显示团队重视细节打磨。

## 8. 待处理积压

| Issue/PR | 状态 | 呼吁 |
|---|---|---|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) P0 插件捕获阻塞 | 开放近 3 个月，92 评论，无 fix PR | **最高优先**，需维护者介入 |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) P1 Signal 文本丢失 | 开放 5 个月+ | 标记 source-repro，修复路径已明确 |
| [#193150](https://github.com/openclaw/openclaw/issues/193150) P1 Dreaming cron 误 abort | 开放 1 个月+ | 多 Agent 用户每夜受扰 |
| [#206030](https://github.com/openclaw/openclaw/issues/206030) P1 迁移 backlog 无法排空 | 12-11 活跃 | 数据完整性风险 |
| [#200148](https://github.com/openclaw/openclaw/issues/200148) P1 macOS restart 挂死 | 开放近 1 个月 | launchd 用户无法自动恢复 |
| [#212397](https://github.com/openclaw/openclaw/pull/212397) Gemini Live 双执行 PR | ready for review，XL | 待维护者审查合入 |
| [#210441](https://github.com/openclaw/openclaw/pull/210441) 双发答案 PR | ready for review 近 2 周 | 关联 12 月前的 #196732 |
| [#187579](https://github.com/openclaw/openclaw/issues/187579) Pi500 写放大 | 开放 1.5 个月 | SD 卡寿命隐患 |
| [#142610](https://github.com/openclaw/openclaw/issues/142610) P1 Meet 语音 consult 误报 draining | 开放 3 个月+，已有 linked PR | 推进 PR 合并即可闭环 |

**总结**：项目吞吐与社区参与度优秀，但“`clawsweeper:no-new-fix-pr`”标签下的 P0/P1 缺口（尤其 #160959）是当前健康度的最大风险点，建议维护者优先排期 Gateway 事件循环与消息投递两大主题的集中修复。

---

## 横向生态对比

# 个人 AI 智能体开源生态横向对比分析报告 · 2026-12-13

*（本次样本：OpenClaw、Hermes Agent 两项目；分析以其为生态核心参照）*

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入“**基础设施化 + 快速迭代并行**”阶段：头部项目日均 Issue/PR 活动量均达数百条，说明用户基数从尝鲜转向生产部署。竞争焦点正从“能对话”转向**多渠道消息可靠性、多 Agent 编排、跨端体验（桌面/iOS/CLI）与资源占用**等工程化深水区。同时，模型层更新（GPT-6.3 Astra、DeepSeek reasoning 路由、Aesoteric 等多供应商接入）以周级速度被集成，生态呈现“上层框架驱动、底层模型快速轮换”的格局。

## 2. 各项目活跃度对比

| 维度 | **OpenClaw** | **Hermes Agent** |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 301，关闭 199） | 435（新开/活跃 346，关闭 89） |
| Issue 关闭率 | 199/500 ≈ **40%** | 89/435 ≈ **20%** |
| PR 更新（24h） | 500（待合并 231，合并/关闭 269） | 500（待合并 344，合并/关闭 156） |
| PR 合并吞吐 | 269（**54%**） | 156（**31%**） |
| Release | 1（v2026.12.12-beta.2） | 3（v1.0.3 稳定版 + 2 canary） |
| 版本节奏 | beta 快速迭代期 | v1.0.x 稳定维护 + canary 并行 |
| 健康度评估 | 吞吐健康，但 P0/P1 历史积压（#160959 等）为最大风险 | 发布节奏快，但 canary CI 红灯（5 jobs）+ 桌面 perf 长尾问题拖累口碑 |
| 热点用户痛点 | 消息静默丢失、低配硬件边缘化 | 桌面空闲资源消耗、多客户端状态同步 |

**关键差异**：OpenClaw 的 issue/PR 清理效率约为 Hermes 的 2 倍；Hermes 的社区讨论量（新开 346）更大但转化修复更慢，PR 队列积压（344 待合并）更重。

## 3. OpenClaw 在生态中的定位

**优势：**
- **闭环效率高**：40% issue 关闭率 + 54% PR 合并率，维护管线（CI、`clawsweeper` 标签分级、P0/P1 评级体系）运转成熟，是同类中最透明的优先级治理。
- **用户-工具正循环**：用户用 OpenClaw Agent 自动提交带实测数据的 Bug 报告（#181084），社区与产品深度绑定。
- **仓库工程自觉**：主动清理 14.53 GB 翻译对象（#220195）显示长期运营意识。

**技术路线差异**：OpenClaw 走“**多渠道 Gateway + 多运行时路由**”路线（Codex/Claude CLI/Gemini Live 多模型后端，Signal/Discord/Telegram/Meet 多渠道投递），模型无关性强；Hermes 更偏“**桌面优先 + Nous 生态捆绑**”（Nous Portal/Cloud/托管 STT、Microsoft Store 分发），厂商绑定更深。

**社区规模**：两者日活跃量同级（Issue/PR 均达 500 上限饱和），但 OpenClaw 的参与结构更“贡献者密集”（@vincentkoc 十余个卫生 PR、XL 级社区修复 PR），Hermes 更“官方主导”（Teknium 本人连发 voice/STT 主线 PR）。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **消息/回复重复投递** | #212397 Gemini 双执行、#210441 答案双发、#123792 turn 渲染两次 | #155151/#162028 transcript 行复制、steer 竞态 #165965 | 双发/重复渲染是双方共同的最密集 Bug 类 |
| **消息静默丢失** | #101793 Signal 吞文本、#218632 Discord 审批卡 | steer 竞态导致的转向消息丢失 | “GUI 显示成功但外部没收到”是共同信任痛点 |
| **多 Agent / Gateway 多人化** | incognito 子 Agent 死亡 #218558、Swarm worker 可视化 #220265 | RBAC 四级权限 #527（16 👍）、Proactivity #158538 | 从单用户向多用户/多 Agent 部署演进 |
| **桌面/客户端状态同步** | Control UI Context 面板性能 #220215 | #127647 空闲资源消耗、#152798 置顶覆盖、#68876 模型切换失同步 | 客户端体验是双方当前投入重心 |
| **资源占用/边缘设备** | #192547 ARM64 1 GiB OOM、#187579 Pi 写放大 | #127647 renderer CPU/GPU | 自托管轻量用户群诉求明确 |
| **凭证与安全审批** | #217184 用户自主注册设备 | #159303 browser_exec 绕过审批、#137924 凭证规范化 | 插件/工具执行的安全门控趋严 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多渠道消息投递、多模型路由、iOS 端、persistent reasoning | 语音/STT 交互、桌面端深度打磨、插件市场/供应商生态 |
| 目标用户 | 自托管（含树莓派级）+ 多渠道重度用户、多 Agent 运维者 | 桌面个人用户（含中文社区）、Nous 生态用户、多平台聊天用户 |
| 架构重心 | Gateway 事件循环 + SQLite transcript 存储（也是 Bug 集中地） | Electron 桌面 + Gateway + Hermes Cloud 全渠道分发 |
| 主要风险面 | Gateway 生命周期/存储层/渠道投递三大子系统 `no-new-fix-pr` 缺口 | 桌面 perf 长尾、canary 质量门、平台兼容性（Win/macOS） |
| 商业/组织形态 | 开源社区驱动，维护者响应型 | NousResearch 官方路线图驱动（Teknium 主导方向性特性） |

## 6. 社区热度与成熟度

- **快速迭代期**：**Hermes Agent** —— v1.0.3 汇总 372 PR + 双 canary 节奏、语音主线日更、桌面重构（#163051）问题集中爆发，典型“功能高速推进、质量债累积”阶段。
- **快速迭代 + 质量治理并行**：**OpenClaw** —— beta 版节奏但清理率高，P0 发布阻塞问题（#194664）当日闭环；不过 #160959（P0，92 评论，3 个月无 fix PR）显示系统性 Bug 的长尾治理仍吃力。
- **成熟度分层信号**：OpenClaw 的标签体系/评级/每日日报机制是更成熟的社区治理；Hermes 的 16 👍/needs-decision 积压 9 个月（#527）反映决策管线较慢。

## 7. 值得关注的趋势信号

1. **“静默失败”取代崩溃成为信任头号杀手** —— 两个项目社区均反复强调消息丢失/双发比崩溃更难排查。对开发者的启示：智能体系统的可观测性（投递回执、端到端 trace）是下一个必建能力。
2. **消息渠道投递是 Agent 框架的第二战场** —— Signal/Telegram/Discord/WhatsApp 的可靠投递 + RBAC 权限分层，是 2026 年 Agent 从“聊天 demo”到“生活基础设施”的关键跳板，两个项目均在此重投入。
3. **Agent 主动性（Proactivity）与多 Agent 编排成为产品方向级讨论** —— Hermes 的自动定时任务审批制（#158538）、OpenClaw 的 Swarm/incognito 子 Agent，预示“Agent 之间 + Agent 对人”的自治协议是下个竞争高地。
4. **语音交互进入免费默认时代** —— Hermes 将 STT 默认免费化（Nous 托管或本地 Whisper + CPU 回退），“语音零成本门槛”将成为个人助手的标配预期。
5. **边缘/低配设备是未被满足的增量市场** —— ARM64 OOM、Pi 写放大、aarch64 官方构建诉求（OpenClaw 三项 issue）表明自托管轻量用户被系统性边缘化，谁先做出 <1 GiB 资源画像谁拿增量。
6. **安全门控收紧** —— browser_exec 绕过审批（Hermes）与设备自主注册（OpenClaw #217184）共同指向：工具执行权限、凭证作用域、用户设备信任链将很快成为 Agent 框架的合规标配。

---

**一句话结论**：OpenClaw 以更高治理效率和模型无关架构在“多渠道基础设施”层领先，Hermes 以语音/桌面体验和厂商生态在“个人终端”层深耕；两者共同指向的未来是——**可靠投递、多 Agent 自治、语音优先、边缘友好、安全门控**五件事，谁先在这五个方向收敛长尾 Bug，谁就拿下个人 AI 助手的下一个用户规模台阶。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 · 2026-12-13

## 1. 今日速览

Hermes Agent 今日保持**高活跃度**：过去 24 小时 Issues 更新 435 条（新开/活跃 346，关闭 89），PR 更新 500 条（待合并 344，已合并/关闭 156），并发布了 **3 个新版本**（v1.0.3 稳定版及两个 canary）。项目于 12 月 12 日落地 v1.0.3 稳定补丁版，一次性汇总了自 v1.0.2 以来合并的约 **372 个 PR**，覆盖桌面端、CLI、Docker、Microsoft Store 及 Hermes Cloud 全渠道。当日活跃开发重点集中在**语音/STT 体验重构**（Teknium 连发多个 voice/STT PR）、agent 转向（steer）竞态修复和插件目录批量更新。整体看，项目处于 v1.0.x 稳定维护 + 高速迭代并行阶段，社区反馈量与修复速度均处于健康区间，但 canary CI 红灯和桌面端多项遗留 perf 问题值得持续关注。

---

## 2. 版本发布

今日窗口内共发布 3 个版本：

| 版本 | 发布日期 | 性质 |
|---|---|---|
| [v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | 2026-12-12 | **稳定补丁版** |
| [canary.20261213T065224Z-v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | 2026-12-13 | Canary |
| [canary.20261212T203744Z-v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | 2026-12-12 | Canary |

**v1.0.3 更新内容：**
- **补丁版本**（Patch release），非破坏性变更，无迁移负担。
- 汇总自 v1.0.2 以来合并的 **~372 个 PR**。
- 分发渠道全量覆盖：桌面应用（macOS .dmg/.zip、Windows 安装器、Linux AppImage）、Microsoft Store 应用、CLI、Docker 及 Hermes Cloud。

**⚠️ 注意事项：**
- 最新 canary（20261213T065224Z）发布后 CI 出现 **5 个红色作业**，由 bot 自动追踪于 [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)（评论已 46 条，为当日讨论热度最高的 issue 之一）。使用 canary 渠道的用户建议暂留 v1.0.3 稳定版或等待 canary 修复。

---

## 3. 项目进展

当日 PR 活动总量 500 条，其中约 156 条已合并/关闭，推进主线显著：

**语音/STT 大重构（今日主线，均为 Teknium 主导）：**
- [#169110](https://github.com/NousResearch/hermes-agent/pull/169110)（已关闭）**fix(stt)**：语音转文本默认免费化——登录 Nous Portal 则用 Nous 托管 STT，否则本地 Whisper，API key 存在不再隐式选中付费 STT，并支持无 CUDA 环境的 CPU 回退。这是明确的用户体验/成本策略调整。
- [#169107](https://github.com/NousResearch/hermes-agent/pull/169107) **fix(voice)**：修复桌面语音通话“只显示文字不说话”的问题，改为始终通过可用语音通道回话。
- [#169124](https://github.com/NousResearch/hermes-agent/pull/169124) **feat(desktop)**：听写（Dictate）从录制条交互改为简单开关 + 实时转写，Talk 自动交接麦克风。
- [#169114](https://github.com/NousResearch/hermes-agent/pull/169114) **fix(gateway)**：语音 steer 失败时保留 STT 结果进持久队列，避免重复转写。

**Agent 核心稳定性：**
- [#165965](https://github.com/NousResearch/hermes-agent/pull/165965)（已关闭）+ [#169116](https://github.com/NousResearch/hermes-agent/pull/169116)：封堵 **turn 结束后 steer 竞态**——晚到的转向输入可能被“成功接收”却永不消费，甚至被无关回合误拾取，导致消息丢失。
- [#162410](https://github.com/NousResearch/hermes-agent/pull/162410)：checkpoint 垃圾回收重试修复，防止不可达对象遗留磁盘。
- [#163988](https://github.com/NousResearch/hermes-agent/pull/163988)：中间件重建消息后保护 DeepSeek 路由所需的 reasoning carrier。

**安全加固：**
- [#159303](https://github.com/NousResearch/hermes-agent/pull/159303)（P1）：`browser_exec` 此前未经审批门直接 `exec()` 执行宿主 Python 代码，是 `execute_code` 的一个**绕过通道**；本 PR 将其纳入审批流程。属重要安全修复，建议升级。

**插件生态（当日大量目录更新）：**
- @afzalbuilds 批量提交 5 个插件目录 SHA bump（[169118](https://github.com/NousResearch/hermes-agent/pull/169118)、[169119](https://github.com/NousResearch/hermes-agent/pull/169119)、[169120](https://github.com/NousResearch/hermes-agent/pull/169120)、[169121](https://github.com/NousResearch/hermes-agent/pull/169121)、[169122](https://github.com/NousResearch/hermes-agent/pull/169122)）。
- 新增插件/供应商：fish-audio 1.18.0（[#169123](https://github.com/NousResearch/hermes-agent/pull/169123)）、Fleet Model Matrix（[#167795](https://github.com/NousResearch/hermes-agent/pull/167795)）、Aesoteric 无审查模型供应商（[#169115](https://github.com/NousResearch/NousResearch/hermes-agent/pull/169115)）。

**整体评估：** 以语音体验重构、steer 竞态收口、browser_exec 安全审批三条线为主，单日推进幅度可观，且多数已进入 v1.0.3 后的 canary 通道。

---

## 4. 社区热点

按评论数排序的今日最活跃讨论：

| Issue/PR | 评论 | 热点焦点 |
|---|---|---|
| [#127647](https://github.com/NousResearch/hermes-agent/issues/127647) Desktop 空闲资源消耗 Tracker（P2/perf） | 47 | 桌面端**闲置时 CPU/GPU/内存消耗过高**，跨多个机制（renderer、backend serve），社区持续深挖每个回归引入的 PR，是最受关注的质量问题 |
| [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) Canary CI 红灯（5 jobs） | 46 | bot 自动追踪，每次 canary 失败原地重写，评论区成为发布质量仪表盘 |
| [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) Proactivity（主动性）特性讨论 | 27 | Teknium 提出：用户提到航班/预约/截止日期时，Hermes **自动创建定时任务**（卡片审批制）。这是产品方向级讨论，社区参与度高 |
| [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) 插件凭证规范化（Google Workspace tokens） | 24 | 围绕 catalog rule 11：插件凭证必须经 Hermes secret scope 获取，禁止直读 .env |
| [#527](https://github.com/NousResearch/hermes-agent/issues/527) Gateway 权限分层（RBAC，16 👍） | 22 | Telegram/Discord/Slack/WhatsApp 等消息平台的 Owner/Admin/User/Guest 四级权限模型，👍 最多，**需求信号强烈** |
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) Enter/Shift+Enter 发送键自定义（9 👍） | 13 | 中文社区高频需求：Enter 易误触发送，希望可自定义换行/发送快捷键 |

**诉求分析：** 社区讨论集中在三个方向——① 桌面端资源与稳定性（perf 长尾问题）；② 多用户/多平台权限与安全性（RBAC、凭证管理）；③ 交互习惯个性化（键位、发送行为）。#527 的 16 个 👍 和 #158538 的产品级讨论表明**社区对 Gateway 多人化与 Agent 主动性**有明确期待。

---

## 5. Bug 与稳定性（按严重程度）

### P1（严重）
- **[#167160](https://github.com/NousResearch/hermes-agent/issues/167160)** `computer_use` 在 macOS 桌面版完全失败：捆绑的 cua-driver（Nous 签名 763K57MW7Z）被签名白名单拒绝。12-10 新报，12-13 仍活跃更新，暂无明确 fix PR。
- **[#155151](https://github.com/NousResearch/hermes-agent/issues/155151)** Compaction 复制 transcript 行：同一 message_uid + 时间戳写两次并双渲染，长期导致转录损坏与存储膨胀。已有相关修复活动迹象（compaction 系列 PR 活跃）。
- **[#159303](https://github.com/NousResearch/hermes-agent/pull/159303)（PR，P1/security）** `browser_exec` 未审批执行宿主代码的安全洞——**已有 fix PR，待合并**。

### P2（重要）
- **[#126622](https://github.com/NousResearch/hermes-agent/issues/126622)** Windows 上 `write_file` 永久拒绝写入（st_ctime_ns 源不一致），平台级复现，长期未修。
- **[#127942](https://github.com/NousResearch/hermes-agent/issues/127942)** MCP `lazy: true` 从未生效（SDK 默认 ttlMs=0 导致 schema 缓存立即过期），12-13 仍有更新。
- **[#152798](https://github.com/NousResearch/hermes-agent/issues/152798)** 桌面端取消置顶的会话被其他客户端重新置顶——本地陈旧 pin 列表被推到服务端。
- **[#156504](https://github.com/NousResearch/hermes-agent/issues/156504)（已关闭）** Telegram getFile/send_voice 在陈旧连接池上全部超时（独立客户端 50ms 即可达）——**今日关闭，应已修复**。
- **[#163973](https://github.com/NousResearch/hermes-agent/issues/163973)** Canary CI 5 个红作业，发布质量信号。
- **[#162028](https://github.com/NousResearch/hermes-agent/issues/162028)** 桌面端流式输出期间 transcript 行重复/乱序，回合结束后恢复。
- **[#78007](https://github.com/NousResearch/NousResearch/hermes-agent/issues/78007)** A2A 长任务必然失败：客户端 120s 超时早于服务端 300s 回复窗口。

### P3 及其他
- **[#62418](https://github.com/NousResearch/hermes-agent/issues/62418)** Kanban dispatcher 的 active_pr 重生守卫阻塞合法返工。
- **[#139568](https://github.com/NousResearch/hermes-agent/issues/139568)** MoA 参考模型伪造 tool-call/tool-result 语法块。

**稳定性评估：** Bug 存量较大且多数为 P2 长尾，P1 中 macOS computer_use 是当前最紧迫的未修复项；canary CI 红灯频率（46 条评论的自动追踪帖）提示发布流水线质量门仍需加强。

---

## 6. 功能请求与路线图信号

结合 issue 需求信号与现有 PR 动态：

| 需求 | 状态 | 下版本可能性 |
|---|---|---|
| **主动任务调度** [#158538](https://github.com/NousResearch/hermes-agent/issues/158538)（Teknium 本人发起） | 讨论中，维护者主导设计 | **高**——官方路线图信号明确 |
| **Gateway RBAC 权限分层** [#527](https://github.com/NousResearch/hermes-agent/issues/527)（16 👍，needs-decision） | 未有对应 PR | 中——需求强但标注 needs-decision |
| **桌面键位自定义** [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) | 桌面重构 tracker [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) 进行中 | 中——桌面 UX 集中整改期是纳入良机 |
| **WhatsApp Cloud API 消息模板** [#45935](https://github.com/NousResearch/hermes-agent/issues/45935)（9 👍） | 官方回复“等待明确需求信号”，此 issue 即是 | 中低——生产用例已提交 |
| **Office 文档预览** [#81159](https://github.com/NousResearch/hermes-agent/issues/81159) | 无 PR | 低 |
| **跨平台统一会话** [#62780](https://github.com/NousResearch/hermes-agent/issues/62780)（needs-decision） | 架构级提案 | 低——但方向明确，属于中长期路线 |

今日语音/STT 系列改动（免费默认 STT、Dictate 简化、语音回话）显示**语音交互是当前官方投入重心**，预计将在 v1.0.4 或下一 canary 批次集中落地。

---

## 7. 用户反馈摘要

- **桌面资源消耗是最大痛点**：[#127647](https://github.com/NousResearch/hermes-agent/issues/127647)（47 条评论）中用户系统性地排查 renderer CPU/GPU、backend serve CPU 与内存占用，社区自发做了机制级溯源，说明对“后台静默烧资源”容忍度极低。
- **会话/转录一致性反复出问题**：重复行（[#155151](https://github.com/NousResearch/hermes-agent/issues/155151)、[#162028](https://github.com/NousResearch/hermes-agent/issues/162028)）、置顶状态被覆盖（[#152798](https://github.com/NousResearch/hermes-agent/issues/152798)）、群聊侧边栏消失（[#150690](https://github.com/NousResearch/hermes-agent/issues/150690)）、模型切换 UI 失同步（[#68876](https://github.com/NousResearch/hermes-agent/issues/68876)）——多客户端同步与状态管理是用户不满的集中区。
- **Windows / macOS 平台兼容性差**：Windows 上 write_file 永久失败（[#126622](https://github.com/NousResearch/hermes-agent/issues/126622)）、更新备份被非 SQLite .db 文件中断（[#75724](https://github.com/NousResearch/hermes-agent/issues/75724)）、macOS computer_use 不可用（[#167160](https://github.com/NousResearch/hermes-agent/issues/167167)）。
- **中文用户群活跃**：键位自定义（[#49422](https://github.com/NousResearch/hermes-agent/issues/49422)）、Office 预览（[#81159](https://github.com/NousResearch/hermes-agent/issues/81159)）均由中文用户提出，反映桌面端在国内有稳定使用群体。
- **正面信号**：Telegram 语音/文件超时问题（[#156504](https://github.com/NousResearch/hermes-agent/issues/156504)）今日关闭；v1.0.3 汇总 372 PR 的节奏获得社区认可（发布说明中明确列出渠道矩阵）。

---

## 8. 待处理积压（维护者关注清单）

长期未关闭、近期仍在活跃的高优先级积压：

1. **[#127647](https://github.com/NousResearch/hermes-agent/issues/127647)**（P2，9-29 提出，47 评论）— Desktop 空闲资源消耗 Tracker，横跨多个 issue/PR，**影响口碑的头号问题**，需专项收敛。
2. **[#126622](https://github.com/NousResearch/hermes-agent/issues/126622)**（P2，9-28 提出，15 评论）— Windows write_file 平台级失败，已确认 main 上仍存在，无 fix PR。
3. **[#527](https://github.com/NousResearch/hermes-agent/issues/527)**（P2，3-06 提出，16 👍，needs-decision）— Gateway RBAC，积压 9 个月且需求强烈，建议尽快给出决策。
4. **[#78007](https://github.com/NousResearch/hermes-agent/issues/78007)**（P2，8-03 提出）— A2A 长任务超时架构问题，多机生产用户受影响。
5. **[#122813](https://github.com/NousResearch/hermes-agent/issues/122813)**（P2，9-25 提出）— gateway_state.json active_agents 不持久化，影响监控/运维可靠性。
6. **[#163051](https://github.com/NousResearch/hermes-agent/issues/163051)**（12-02 起）— 桌面重构回归 Tracker：新 UI 12-02 成为默认后问题集中爆发，需按表逐项销号。
7. **[#167160](https://github.com/NousResearch/hermes-agent/issues/167160)**（P1，12-10 新报）— macOS computer_use 签名白名单问题，**建议当日介入**，直接影响 v1.0.x 桌面核心功能可用性。

**健康度小结：** Issue 关闭率（89/435 ≈ 20%）与 PR 吞吐（156/500）在项目当前规模

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*