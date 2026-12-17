# OpenClaw 生态日报 2026-12-18

> Issues: 499 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-17 23:36 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-18

## 1. 今日速览

OpenClaw 在过去 24 小时保持**高度活跃**：Issues 更新 499 条（新开/活跃 287，关闭 212），PR 更新 500 条（待合并 269，已合并/关闭 231），并发布了 2 个新版本（v2026.12.14 正式版与 v2026.12.15-beta.3）。当日核心主题是 **OpenClaw ID v2 恢复/重置体系**——@jalehman 提交了一整批相互堆叠的安全 PR（涉及设备验证、恢复套件、owner 重置、自动化暂停等），规模庞大且部分已收敛为整合型 review PR。同时，12.1 升级引入的回归问题（GitHub 发布失败、隔离记忆文件、插件加载卡顿）仍在消化中。

## 2. 版本发布

### v2026.12.14（正式版）
- 规模：**177 commits · 104 PR · 44 位贡献者**
- 发布说明与 changelog 双格式提供（[Release notes](https://docs.openclaw.ai/releases/20…)）
- 链接：见仓库 Releases

### v2026.12.15-beta.3
- **Gateway 可靠启动修复**：修复大会话存储下、以及后台预热打断模型准备时的启动失败（#223582、#218343，@steipete 主导）
- 与 #218309 相关，致谢 @SunnyShu0925、@vincentkoc、@alexph-dev
- 涉及 one-time watcher 编辑的未完整变更说明——beta 版，建议生产环境暂缓

## 3. 项目进展

今日 PR 主线清晰：

**OpenClaw ID v2 / 恢复与重置体系（@jalehman 系列）**——当日最大动作，由 15+ 个堆叠 PR 收敛为整合版：
- [#226428](https://github.com/openclaw/openclaw/pull/226428)：定义 OpenClaw ID 如何验证设备、恢复与重置（XL，安全相关）
- [#226437](https://github.com/openclaw/openclaw/pull/226437)：Gateway 端批准远程设备、完成中断的重置（替代 9 个旧 PR）
- [#226430](https://github.com/openclaw/openclaw/pull/226430)：重置时暂停受影响自动化、恢复已审查的调度
- [#226442](https://github.com/openclaw/openclaw/pull/226442)（macOS 远程接入）/ [#226439](https://github.com/openclaw/openclaw/pull/226439)（owner 重置引导文档）
- 安全边界明确：防止恢复套件转移 claw 所有权、防止双副本同时提交信任变更（[#224466](https://github.com/openclaw/openclaw/pull/224466)）

**核心修复批（@kitiyeung）**：
- [#226443](https://github.com/openclaw/openclaw/pull/226443)：dreaming 深度阶段在短期召回库 512 条上限时无法晋升记忆到 MEMORY.md 的修复
- [#226445](https://github.com/openclaw/openclaw/pull/226445)：Telegram 会话误存自身 key 导致 helper 回复失败
- [#226435](https://github.com/openclaw/openclaw/pull/226435)：Gateway 重启后保存的 cron 流永久停止（安全敏感）
- [#226440](https://github.com/openclaw/openclaw/pull/226440)：Anthropic fast-mode 能力状态在插件重载后丢失

**稳定性方向**：[#226060](https://github.com/openclaw/openclaw/pull/226060)（空闲 Gateway 挂起超时，已过安全审查，待 maintainer review）、[#226344](https://github.com/openclaw/openclaw/pull/226344)（Web 聊天重连后不等待历史即可发送排队消息）

## 4. 社区热点

| Issue | 讨论热度 | 核心诉求 |
|---|---|---|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) WAL 自动 checkpoint 永不完成（47 评论） | 🔥🔥🔥 | 进程内 reader 长期 pin 住 SQLite WAL，17091 帧从未落盘；运维者担忧数据安全与磁盘膨胀 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) ARM64 1GiB 内存限制下 Gateway OOM（33 评论） | 🔥🔥 | 边缘设备/低成本部署场景诉求强烈，与 beta.3 启动修复方向吻合 |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) prompt-cache 前缀重写，实测 21.3M cache-write token（27 评论） | 🔥🔥 | 成本敏感用户最痛的问题，有真实生产流量数据支撑 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) npm 更新期间 Gateway 停机 ~19 分钟且逐版恶化（24 评论） | 🔥🔥 | 可用性诉求：升级窗口不可接受地长 |
| [#183048](https://github.com/openclaw/openclaw/issues/183048) Slack 出站队列 unknown_after_send 无 CLI 可查/结算（19 评论） | 🔥 | 可观测性诉求：生产排障缺少工具 |

## 5. Bug 与稳定性（按严重程度）

**P0 / Release Blocker**
- [#213334](https://github.com/openclaw/openclaw/issues/213334) Windows npm 全局迁移到托管发布后，更新所有权检测误判（回归，标 fix-shape-clear，**尚无 fix PR**）
- [#180508](https://github.com/openclaw/openclaw/issues/180508) 入站 AVIF 图片未像 HEIC 一样规范化（有 linked PR 开放）
- [#158277](https://github.com/openclaw/openclaw/issues/158277) Apple Watch Talk 实时音频失败

**P1 · 12.x 升级回归簇**
- [#219387](https://github.com/openclaw/openclaw/issues/219387) lean profile 下 usage-refresh 失败连带替换共享 worker host，不相关回合全部失败——12.10 新回归，**无 fix PR，需重点关注**
- [#211218](https://github.com/openclaw/openclaw/issues/211218) 升 2026.12.1 后 GitHub 发布失败（缺 verified_email_json 列），有 source-repro
- [#211588](https://github.com/openclaw/openclaw/issues/211211588) 插件加载在主线程同步复制全部依赖（2.5–11.7s 卡顿）
- [#210881](https://github.com/openclaw/openclaw/issues/210881) 隔离的 MEMORY.md 编辑后未按文档恢复
- [#203979](https://github.com/openclaw/openclaw/issues/203979) Telegram DM 通道被取消的 pending input 阻塞长达 24 小时
- [#181120](https://github.com/openclaw/openclaw/issues/181120) macOS 主线程关 worker MessagePort 死锁

**已修复/关闭**：[#213571](https://github.com/openclaw/openclaw/issues/213571)（Telegram 热重启被禁用账号 SecretRef 拖垮整 Gateway）已关闭，值得肯定。

## 6. 功能请求与路线图信号

- **记忆系统深度强化**是最明确的路线图方向：#226443（dreaming 晋升修复）、#151178（Active Memory 升级决策委托插件）、#170997（CJK bigram 分词器，有 linked PR）、#194164（启动即索引）。CJK 支持 PR 落地概率高
- **多模型策略**：#140213（多个 policy 别名指向同一模型）已有 decision packet，接近裁决
- **安全/IAM 大版本**：OpenClaw ID v2 批次 + #116052（MCP OAuth 预注册客户端，3 👍）表明认证体系是下个大版本核心
- **可观测性**：#216958（"changed while starting work" 增加 reason code）状态 ready for maintainer look，有望随下版本落地

## 7. 用户反馈摘要

- **满意面**：12.14 正式版 44 位贡献者、issue 关闭速度健康（24h 关闭率 ~42%）；用户报告（如 #167609）主动修正自身判断并附 live repro，社区质量高
- **痛点**：① 升级路径脆弱——12.1 一升级引入多个 schema/配置回归，用户升级焦虑明显；② 诊断困难——共享错误字符串（#127195 的 16 处相同报错）让生产排障无从下手；③ 低资源设备（ARM64 1GiB）和本地小模型（Gemma 32k 循环 #213262）体验差；④ cron/调度子系统问题集中（#130247 无终止条件、#121558 叙述混入公告、#179698 磁盘不可回收）

## 8. 待处理积压

需 maintainer 关注的长期滞留项（多为 clawsweeper:needs-maintainer-review 且无 fix PR）：

- [#164294](https://github.com/openclaw/openclaw/issues/164294) WAL checkpoint（47 评论，10 月至今）
- [#143017](https://github.com/openclaw/openclaw/issues/143017) prompt-cache 前缀重写（9 月至今，直接烧用户 token 费）
- [#181662](https://github.com/openclaw/openclaw/issues/181662) 更新停机 19 分钟（逐版恶化）
- [#130257](https://github.com/openclaw/openclaw/issues/130257) ACP 子任务 token/cost 不入账（父子 $0.04 vs $14.14）
- [#192688](https://github.com/openclaw/openclaw/issues/192688) 群聊空回复发"couldn't finish"（needs-live-repro）
- stale 且 P1 的 [#179698](https://github.com/openclaw/openclaw/issues/179698)（cron 磁盘回收被 usageFamilySessionIds 钉死）

**健康度小结**：开发吞吐量极高（v2026.12.14 一版 104 PR），ID/安全架构推进有力；主要风险在于 12.x 升级回归簇尚无统一收敛，以及一批高讨论度、长期无 fix 的高影响 issue 在积压。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比报告
**数据日期：2026-12-18 | 覆盖项目：OpenClaw、Hermes Agent**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**高频迭代与质量问题并存**的深水区：头部项目日均 Issue+PR 更新量均接近千条，但“发布速度”与“回归消化”的矛盾成为共性挑战。两大项目都同时在做安全/IAM 体系建设（OpenClaw ID v2、Hermes 隐私/凭据加固）与记忆系统深化，表明基础设施成熟度正在从“能对话”向“可信的长期自主运行”演进。此外，移动端/语音链路与长会话性能是用户增长后暴露出的新一代核心痛点。总体看，生态仍处于**快速上升期但尚未进入质量收敛期**。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 499（新开/活跃 287，关闭 212） | 488（新开/活跃 465，关闭 23） |
| PR 更新（24h） | 500（待合并 269，合并/关闭 231） | 500（待合并 400，合并/关闭 100） |
| Issue 关闭率 | **~42%，健康** | **~4.7%，严重积压** |
| PR 收敛率 | ~46% | ~20% |
| Release | 2 个（1 正式版 + 1 beta）：v2026.12.14 正式版 177 commits/104 PR/44 贡献者 | 2 个 canary（间隔约 7 小时，高频灰度） |
| 健康度评估 | 开发吞吐高且收敛能力较强；风险在 12.x 升级回归簇与高影响积压 issue | 迭代极快但关闭率失衡，P2 性能/稳定性与移动语音缺陷积压持续上升 |

**核心结论：** 两项目活跃度同级，但 OpenClaw 的 issue/PR 收敛闭环明显优于 Hermes（关闭率 42% vs 4.7%），后者“进水快于出水”，属典型的快速扩张期特征。

---

## 3. OpenClaw 在生态中的定位

- **优势：** ① 收敛能力强——单日关闭 231 个 PR、212 个 issue，交付闭环完整；② 版本工程成熟——正式版 + beta 双通道，44 位贡献者的多人协作治理；③ 安全架构领先——OpenClaw ID v2（设备验证、恢复套件、owner 重置、双副本信任冲突防护）是当日全生态最大规模的安全专项，远超 Hermes 的分散式安全修复。
- **技术路线差异：** OpenClaw 重心在 **Gateway 服务端架构**（启动可靠性、cron/调度子系统、WAL 存储、多通道集成 Slack/Telegram）；Hermes 重心在 **桌面/移动客户端体验**（Desktop 重设计、iOS/Android 语音、CLI↔Telegram 连续性）。
- **社区规模对比：** OpenClaw 单版 44 位贡献者，issue 讨论深度高（47/33 评论级热帖，用户附 live repro 自纠）；Hermes 更依赖核心贡献者 @teknium1 单点驱动，但用户侧需求讨论量大（32/31 评论级），dogfooding 特色鲜明（agent 自动上报 issue）。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **记忆系统** | #226443（dreaming 晋升 512 上限修复）、#210881（隔离 MEMORY.md 恢复） | #172142（后台 merge 不覆盖用户更正） | 长期记忆的正确性、一致性、可恢复性 |
| **认证与信任体系** | OpenClaw ID v2 整批 PR（15+ 个）、MCP OAuth 预注册 | #172144（/usage 移入 DM 防泄露）、#103093（邮件信任边界）、#139795（凭据指纹） | 助手自主操作前的权限、凭据与隐私边界 |
| **长会话/上下文成本** | #143017（prompt-cache 21.3M token 浪费）、#164294（WAL 不落盘） | #169875（压缩滚雪球至 160K）、#167992（3.3M 字符会话延迟） | 上下文管理与性能是重度用户共同痛点 |
| **调度/主动行为基础设施** | #226435、#226430（cron 流恢复、重置时暂停自动化）、#130247 | #158538（Proactivity 讨论 31 评论）、#131433 相关 cron 修复 | 主动式助手是共同的中期愿景 |
| **升级/更新可靠性** | #181662（更新停机 19 分钟）、12.1 回归簇 | #172028（MSIX 更新后 gateway 存活）、#169730 | 用户升级焦虑，可用性保障 |
| **移动端/语音** | #158277（Apple Watch 实时音频） | #168875/#171167/#171166（GPT-Live/STT 链路缺陷簇）、#11911（25 评论移动需求） | 移动 + 语音是增长方向也是缺陷重灾区 |

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 产品形态 | 服务端 Gateway + 多通道接入（Slack/Telegram/macOS 远程） | 桌面/CLI/移动多客户端（Desktop DMG/MSIX、iOS/Android beta） |
| 核心用户 | 运维者/自托管生产用户（关注停机、OOM、token 成本、可观测性） | 个人终端用户（关注语音、跨设备连续性、proactivity） |
| 资源定位 | 覆盖边缘部署（ARM64 1GiB 场景讨论强烈） | 多 profile/多 worktree 开发者场景 |
| 发布策略 | 正式版 + beta，正式版规模大（104 PR/版） | canary 高频灰度（7 小时间隔），快速试错 |
| 治理风格 | 标签化流程（needs-maintainer-review、fix-shape-clear）、stacked PR 收敛 | 维护者主导 + RFC 讨论文化（#112639、#64231） |
| 关键短板 | 12.x 升级回归、共享错误字符串难排障 | Issue 关闭率 4.7%、GIL/长会话性能、测试隔离债（正在集中治理） |

---

## 6. 社区热度与成熟度分层

- **质量巩固阶段：OpenClaw。** 高吞吐但配套高关闭率，回归问题有明确追踪与收敧行为（12.1 回归簇已有部分 fix PR、关闭 #213571），正式版发布流程规范。仍需解决长期滞留的高影响积压（WAL、prompt-cache、19 分钟停机）。
- **快速迭代阶段：Hermes Agent。** canary 节奏极快、功能广度扩张（插件目录、worktree、gaming-mode），但 465 新增 vs 23 关闭的失衡、400 个待合并 PR、P2 积压 5 个月以上，说明处于扩张期且债务在累积。正面信号是测试隔离三件套的系统性投入。

---

## 7. 值得关注的趋势信号

1. **安全/IAM 成为下个大版本主题**：OpenClaw ID v2 整批 PR 与 Hermes 的凭据/隐私修复并行出现——自主智能体“可被授权执行”的前提是设备级信任与恢复体系，行业正从功能竞争转向信任架构竞争。
2. **上下文经济学显性化**：21.3M cache-write token（OpenClaw）与 160K 压缩滚雪球（Hermes）都有真实生产数据支撑。成本与性能将是长期会话产品的硬性筛选条件，上下文管理工具（可观测、可结算）是空白机会。
3. **“主动式助手”是共同愿景但基础设施先行**：两项目都在铺 cron/调度/审批管道，Proactivity（日程识别→任务卡→审批）讨论热度高。对开发者的启示：审批 UX 与自动化暂停/恢复是 proactivity 落地的关键配套，而非模型能力本身。
4. **移动+语音是增长引擎也是质量洼地**：缺陷集中于链路层（STT、handoff、音频传输），非模型层。选择做移动端的团队需预留大量工程投入。
5. **升级可靠性是留存关键**：升级回归簇与 19 分钟停机直接影响用户升级意愿，灰度发布 + 迁移测试（Hermes 的 canary 模式、OpenClaw 的 fix-shape 标记）值得借鉴。
6. **Issue 关闭率是比活跃度更关键的健康指标**：Hermes 4.7% vs OpenClaw 42% 的差异提醒——dogfooding 和高产出若不配套收敛机制，将转化为 P2 债务积压。

**对技术决策者的建议：** 生产部署选 OpenClaw（收敛可靠、安全体系成型但需避开 12.x 回归版本）；个人终端体验与移动场景可跟踪 Hermes canary，但等待其关闭率回升与移动语音链路修复后再上生产。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：** 2026-12-18 | **项目：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. 今日速览

Hermes Agent 今日保持高度活跃：过去 24 小时 Issues 更新 488 条（新开/活跃 465，关闭 23），PR 更新 500 条（待合并 400，合并/关闭 100），并发布了 2 个 canary 版本。核心贡献者 @teknium1 依旧高产，单日提交多个功能与测试稳定性 PR，社区讨论焦点集中在 Desktop 重设计后的回归问题、移动端（iOS/Android）语音链路缺陷以及 MCP lazy 连接等长期遗留问题。整体来看项目开发节奏快、社区反馈量大，但 Issue 关闭率（约 4.7%）明显低于新增速度，积压呈持续上升趋势。

---

## 2. 版本发布

今日窗口内发布 2 个 canary 版本（均为 v1.0.6 canary 通道）：

- **[canary.20261217T064500Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261217T064500Z-v1.0.6)**（2026-12-17）
- **[canary.20261216T232433Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261216T232433Z-v1.0.6)**（2026-12-16）

两版间隔仅约 7 小时，体现高频 canary 迭代节奏。发布物包含 Hermes Desktop 的 macOS Apple Silicon DMG 等多平台安装包。从 release notes 未见破坏性变更说明，属于常规 canary 增量。**迁移提示：** canary 通道非稳定版，生产部署建议留在 stable v1.0.x 系列。

---

## 3. 项目进展

今日合并/关闭 100 个 PR，代表性进展：

**测试基础设施强化**（@teknium1，一组系统性投入）：
- [#172058](https://github.com/NousResearch/hermes-agent/pull/172058)：测试用例间恢复 `os.environ`，消除配置迁移测试的顺序依赖
- [#172133](https://github.com/NousResearch/hermes-agent/pull/172133)：测试不再遗留 stale Hermes home 目录，避免 CI worker 间状态污染
- [#172143](https://github.com/NousResearch/hermes-agent/pull/172143)：MCP spend-limit 测试在整文件夹运行时通过
- 这三件套显示团队正在集中治理“测试隔离性”债务，对 CI 可靠性是实质性投入

**用户体验功能**：
- [#172147](https://github.com/NousResearch/hermes-agent/pull/172147)：重试结果透明化（修复/耗尽/被中止），写入 turn record
- [#172148](https://github.com/NousResearch/hermes-agent/pull/172148)：Desktop 支持 per-project/per-profile worktree 默认值
- [#172150](https://github.com/NousResearch/hermes-agent/pull/172150)：插件目录页展示 bundled skills/hooks/MCP/rules，安装前可预览
- [#172154](https://github.com/NousResearch/hermes-agent/pull/172154)：过期审批提示仍可保存"Always"规则而不执行命令
- [#172144](https://github.com/NousResearch/hermes-agent/pull/172144)：`/usage` 详情改在 owner DM 显示，避免群聊泄露账单信息（安全相关的隐私改进）

**平台与修复**：
- [#172153](https://github.com/NousResearch/hermes-agent/pull/172153) / [#172152](https://github.com/NousResearch/hermes-agent/pull/172152)：Telegram 断连时 flood-window 状态丢失、deleted-edit-target 误重试两项修复
- [#171956](https://github.com/NousResearch/hermes-agent/pull/171956)（P2）：启动时 profile config 重复解析性能优化，10-profile 环境下省约 5 秒
- [#172142](https://github.com/NousResearch/hermes-agent/pull/172142)：后台 memory merge 不再覆盖用户刚做出的更正——数据一致性修复
- [#172028](https://github.com/NousResearch/hermes-agent/pull/172028)：Windows Store MSIX 自动更新后 gateway `/restart` 存活修复（HADESK-1020）

**评估：** 单日关闭 100 PR 属高吞吐，功能迭代（审批、worktree、插件预览）与底层质量（测试隔离、性能、数据一致性）双线推进，节奏健康。

---

## 4. 社区热点

评论最多的 Issues：

1. **[#64231](https://github.com/NousResearch/hermes-agent/issues/64231)（32 评论）** — 插件 lifecycle-event 目录与 hook 分类学：维护者主动提出批量处置积压的 hook PR 簇，反映对插件生态规范化的诉求，这是治理层面的重要讨论。
2. **[#158538](https://github.com/NousResearch/hermes-agent/issues/158538)（31 评论）** — "Proactivity in Hermes"：助手自主识别日程（航班/预约/截止日期）并主动创建任务卡供用户审批。这是个人 AI 助手的核心愿景性讨论，31 条评论显示社区高度关注。
3. **[#11911](https://github.com/NousResearch/hermes-agent/issues/11911)（25 评论，18 👍）** — 原生移动 App + 语音通话请求，高点赞说明移动端是最强用户需求之一。
4. **[#4335](https://github.com/NousResearch/hermes-agent/issues/4335)（22 评论）** — CLI ↔ Telegram 跨平台会话上下文共享，多平台用户的切肤之痛。
5. **[#163051](https://github.com/NousResearch/hermes-agent/issues/163051)（19 评论）** — Desktop 重设计回归追踪器（自 #152168 于 12-02 成为默认后），集中暴露 UX 不满。
6. **[#112639](https://github.com/NousResearch/hermes-agent/issues/112639)（17 评论）** — RFC：脚本级速度的 computer use（语义状态 + runahead 执行），架构层面的野心提案。

**诉求分析：** 用户讨论集中在三大主题——跨设备/跨平台连续性、语音优先交互、主动式（proactive）助手行为，与"个人 AI 助手"产品定位高度一致。

---

## 5. Bug 与稳定性

按严重程度排列（P2 优先）：

| 问题 | 严重度 | 状态 |
|---|---|---|
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) 多路复用 gateway 在 macOS 15 profiles 下 GIL 饥饿（69–84% loop 时间在 take_gil），导致 exit 75 看门狗重启、`session.resume` 30s 超时 | P2 / perf | 未见 fix PR |
| [#127942](https://github.com/NousResearch/hermes-agent/issues/127942) MCP `lazy: true` 从不生效——SDK 默认 ttlMs=0 使 schema 缓存立即过期，每次启动仍急切 spawn stdio 服务 | P2 | 未见 fix PR |
| [#108215](https://github.com/NousResearch/hermes-agent/issues/108215) macOS daemon 重启后 `computer_use` 永久卡死（MCPError CONNECTION_CLOSED 未分类为可重连会话） | P2 | 未见 fix PR |
| [#168875](https://github.com/NousResearch/hermes-agent/issues/168875) GPT-Live 订阅模式 append 被拒（需 session/delegation.context.append wire） | P2 | 未见 fix PR |
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) iOS GPT-Live 音频正常但 agent handoff 失败 | P3 | 未见 fix PR |
| [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) Android 语音消息仅作文件附件送达，从未经过 STT | P2 | 未见 fix PR |
| [#169875](https://github.com/NousResearch/hermes-agent/issues/169875) 迭代压缩摘要滚雪球（前次摘要再注入至 160K 字符，首条用户消息被截断至 4K） | P2 / perf | 未见 fix PR |
| [#167992](https://github.com/NousResearch/hermes-agent/issues/167992) 长会话中真实 IME 输入延迟 90–360ms（合成输入仅 0–11ms） | P2 / perf | 未见 fix PR |
| [#170752](https://github.com/NousResearch/hermes-agent/issues/170752) 长会话 transcript 停止自动跟随底部，历次修复后仍复发 | P2 | 未见 fix PR |
| [#139795](https://github.com/NousResearch/hermes-agent/issues/139795) 凭据指纹含 auth.json mtime，导致 `/model` picker 丢失 live-only 模型 | P2 | 未见 fix PR |
| [#103093](https://github.com/NousResearch/hermes-agent/issues/103093) 邮件 Authentication-Results 信任边界残留加固 | P2 / security | 跟踪中 |

**已关闭：** [#163323](https://github.com/NousResearch/hermes-agent/issues/163323)（prompt cache 时钟对 process:// transport 的错误分类）已修复关闭。

**趋势警示：** 移动端 + 语音链路（#168875/#171167/#171166）集中出现新 bug，与移动 beta 推进阶段相符；GIL/性能类 P2 长期未解。

---

## 6. 功能请求与路线图信号

可能进入下一版本的需求（有 PR 支撑或高社区热度）：

- **插件生态治理**：[#64231](https://github.com/NousResearch/hermes-agent/issues/64231) 的 hook 分类学 + [#172150](https://github.com/NousResearch/hermes-agent/pull/172150)（目录预览）同日推进，插件目录规范化明显在路线图上；[#169730](https://github.com/NousResearch/hermes-agent/pull/169730)（gaming-mode v0.8.0）和 [#172146](https://github.com/NousResearch/hermes-agent/pull/172146)（hermes-stage 1.3.4）目录 pin 更新显示插件目录持续滚动。
- **主动式助手**：[#158538](https://github.com/NousResearch/hermes-agent/issues/158538) 讨论火热，cron 相关 PR（#131433 相关修复在途）是基础设施铺垫，中期方向明确。
- **隐私/安全改进**：[#172144](https://github.com/NousResearch/hermes-agent/pull/172144)（/usage 移入 DM）+ [#103093](https://github.com/NousResearch/hermes-agent/issues/103093) 安全跟踪，安全收敛是当前优先级。
- **移动端 i18n**：[#148341](https://github.com/NousResearch/hermes-agent/issues/148341) 要求移动 beta 补齐 17 语言，Desktop 已实现，属低成本高价值补齐。
- **跨平台会话共享**：[#4335](https://github.com/NousResearch/hermes-agent/issues/4335) 长期热帖但架构改动大（sweeper:risk-session-state 标签），短期内实现概率中等。

---

## 7. 用户反馈摘要

**痛点：**
- **长会话性能**：多处反馈（#167992 的 3.3M 字符会话输入延迟、#170752 的滚动跟随失效、#169875 的压缩滚雪球）表明重度用户的长会话体验是当前最大不满来源。
- **移动端不完整**：语音消息不进 STT、GPT-Live 无法 handoff 到 chat——移动 beta 用户期望"能听"之外还要"能干"。
- **多客户端状态同步**：#152798 的 pin 状态被 stale 本地列表覆盖回服务器，暴露 last-write-wins 同步模型的脆弱性。
- **跨平台割裂**：CLI 与 Telegram 会话互不知情（#4335），用户明确表达"一个助手应有连续记忆"的期待。

**满意点：**
- Hermes Agent 自身的 issue 自动提交能力（#125702 由 agent 自动上报）展示了 dogfooding 成效。
- 维护者 @teknium1 对反馈的响应速度和 PR 描述质量获得社区正向互动。
- 多平台安装包（macOS/Windows/Linux/多架构）在 release 中齐全，分发体验完善。

---

## 8. 待处理积压

建议维护者优先关注：

- **[#127942](https://github.com/NousResearch/hermes-agent/issues/127942)** MCP lazy 失效（9 月 29 日报告，P2，15 评论）——功能宣传与实际行为不符，且已标记 duplicate 但根因未解。
- **[#108215](https://github.com/NousResearch/hermes-agent/issues/108215)** computer_use 卡死（9 月 11 日，P2）——涉及会话状态机分类，与多个 MCP 相关 issue 同根。
- **[#153727](https://github.com/NousResearch/hermes-agent/issues/153727)** GIL 饥饿（11 月 11 日，P2）——多 profile 用户的核心可用性问题，可能需要架构级（子进程隔离）方案。
- **[#63395](https://github.com/NousResearch/hermes-agent/issues/63395)** Matrix E2EE cron 投递后适配器崩溃（7 月 12 日，已超 5 个月）——最老的活跃 issue 之一。
- **[#94018](https://github.com/NousResearch/hermes-agent/issues/94018)** @bot handoff 回归（8 月 24 日，4 👍）——回归类功能丧失，用户敏感度高。
- **PR 积压**：待合并 400 个，其中 [#170232](https://github.com/NousResearch/hermes-agent/pull/170232)（kanban create policy）作者自注"待 CI 绿后需在 head 上复查"，属自我把关良好但需 reviewer 推进。
- **#64231 提及的"一打待处置 hook PR"**：建议尽快落地分类学决定，避免 PR 腐烂。

---

**健康度小结：** 活跃度极高（近千条日更新），开发吞吐强，但 Issue 关闭速度显著落后于新增，P2 级性能/稳定性积压（尤其长会话与 GIL）和移动端语音链路缺陷是下阶段需重点投入的两个方向。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*