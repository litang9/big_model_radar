# OpenClaw 生态日报 2026-12-04

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-03 20:31 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-04

## 1. 今日速览

OpenClaw 今日保持高活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 418，关闭 82），PR 更新 500 条（待合并 288，已合并/关闭 212），无新版本发布。项目开发节奏稳定，大量 roboclaw-bot 驱动的修复类 PR（多为 XS/S 尺寸、附 screenshot 证明）持续进入 "ready for maintainer look" 状态，说明 bug 修复流水线运转顺畅。但社区侧 P0/P1 高严重度 issue（如 Gateway 卡死、SQLite 损坏、子代理结果丢失）积压明显，多个长期 issue 仍标 `clawsweeper:needs-maintainer-review` / `needs-product-decision`，维护者带宽成为明显瓶颈。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日合并/关闭的重要 PR（推动功能与修复）：

- **#211655** [CLOSED] `refactor(models): preserve catalog default sources for profiles`（XL）— 模型目录默认值来源保留重构，配合模型 profile 化路线，是底层模型配置架构的重要一步。链接：https://github.com/openclaw/openclaw/pull/211655
- **#209432** [CLOSED] `fix: send the memory flush on the session's cached prefix` — 修复内存 flush 复用会话缓存前缀，避免 prompt-cache 失效，直接关联缓存浪费类问题（#143017）。链接：https://github.com/openclaw/openclaw/pull/209432
- **#211703** [CLOSED] `fix(agents): refuse owner-only tool calls at the turn gate`（M）— 将 owner 权限校验前移到 turn gate，涉及安全敏感路径。链接：https://github.com/openclaw/openclaw/pull/211703
- **#211673** [CLOSED] `fix: show automation runs while they are still running`（S）— Control UI 自动化运行中状态实时展示。链接：https://github.com/openclaw/openclaw/pull/211673
- **#211368** [CLOSED] QA 测试修复（goal continuation turn 语义）。链接：https://github.com/openclaw/openclaw/pull/211368

值得关注的大型待合并 PR：
- **#211689** [OPEN] `perf: page working and finished subagents separately`（XL）— 解决 4,115 子代理会话中面板首屏 9.7 秒的性能问题。https://github.com/openclaw/openclaw/pull/211689
- **#204237** [OPEN] Control UI 侧边栏信息架构重排（XL）。https://github.com/openclaw/openclaw/pull/204237
- **#211712** [OPEN] 统一各会话表面的工具列表，避免 tool list 逐 turn 变化重写 prompt cache——与 #143017（2130 万 cache-write token 浪费）直接相关。https://github.com/openclaw/openclaw/pull/211712
- **#211672** [OPEN] Anthropic 账户恢复后无需重启即可检查——关联 #113159 的供应商冷却时间问题族。https://github.com/openclaw/openclaw/pull/211672

总体评估：开发重心集中在 (a) 子代理/会话状态可靠性，(b) prompt-cache 效率，(c) Control UI 体验与性能，(d) 供应商账户管理。今日推进速度健康，约 212 个 PR 合并/关闭。

## 4. 社区热点

- **#204775**（110 评论）prepared-release 更新路径设计与状态跟踪——110 条评论显示社区对“一键更新”路径（Control UI Update / `openclaw update`）的高度关注，而 macOS 捆绑 Gateway 停留在旧版本（#203065、#201468）恰是近期用户痛点。https://github.com/openclaw/openclaw/issues/204775
- **#160959**（88 评论，P0 crash-loop）2026.9.6 回归：大依赖树外部插件捕获时 Gateway 事件循环阻塞数分钟。https://github.com/openclaw/openclaw/issues/160959
- **#164294**（45 评论）Gateway 状态库 WAL checkpoint 永久 blocked——数据库健康焦虑持续发酵。https://github.com/openclaw/openclaw/issues/164294
- **#150635**（33 评论）短期记忆召回在 512 条上限下夜间全量逐出，“dreaming deep phase”永不晋升——记忆系统核心诉求。https://github.com/openclaw/openclaw/issues/150635
- **#44925**（32 评论）子代理完成结果静默丢失，无重试/通知/自动重启——编排可靠性的长期诉求。https://github.com/openclaw/openclaw/issues/44925

## 5. Bug 与稳定性（按严重程度）

**P0：**
1. **#160959** Gateway 事件循环阻塞数分钟（插件捕获，2026.9.6 回归，crash-loop）— 无 fix PR。
2. **#126821** 全新重建的 SQLite 15–24 小时内再次损坏（数据丢失 + "瘫痪但不退出"模式）— 无 fix PR。
3. **#194664** Codex protected continuation 阻塞所有后续消息（2026.11.1，release-blocker）— 有 open linked PR。
4. **#167406** Windows MSIX 上 Codex 插件导致主线程饥饿（release-blocker）— 无 fix PR。
5. **#137177** 内置 wecom 插件无法安装（P0）— 无 fix PR。
6. **#203065**（已关闭）macOS 捆绑 Gateway 服务的凭据恢复循环 — 已有修复处理迹象。

**P1：**
- **#196199** 2026.10.10 回归：原生 Codex helper 完成后无法恢复父代理，用户被锁在助手之外 — 无 fix PR。
- **#194403** Helper 完成后延续丧失执行权威，会话被阻塞 — 无 fix PR。
- **#154812** Gateway RSS 逃逸 V8 堆外内存，达 9.32 GiB 引发 OOM — 无 fix PR。
- **#167557** 延迟插件数据/设置迁移永不收敛（npm/Linux）— 无 fix PR。
- **#205402** 2026.11.8→11.10 Docker 升级 doctor 挂起，gateway 不监听 — 无 fix PR。
- **#194655** 更新卡在 `state-migrated-no-rollback`（workboard schema 38 vs 0）。
- **#131768** Android Talk 在工具调用期间掉线。

**P2 关注：** #192547（1 GiB ARM64 内存受限启动）、#154104（Matrix E2EE 空转 50% CPU）、#128140（memory_search 工具 15s 超时但 CLI 正常）。

## 6. 功能请求与路线图信号

可能进入下个版本的信号：
- **msteams 动态解析团队 SharePoint 站点**（#136271，P2，stale，需产品决策）— Teams 文件上传硬编码 siteId 的痛点。
- **多策略别名指向单一模型**（#140213，已有决策包，作者已澄清范围）— 方向明确，等待实现。
- **Skill Workshop 上下文预算/skip 策略**（#150238，linked PR open）。
- **Telegram sendDice 支持**（#137110，linked PR open）。
- **操作员自定义模型请求失败文案**（#167341，fix-shape-clear）。
- Gemini 语音转文字已在 PR 阶段（**#211517**），预计即将落地。

产品决策积压是主要瓶颈：多个功能卡在 `needs-product-decision`（Android 通知 QoL #143387、会话命名集中化 #103067 等）。

## 7. 用户反馈摘要

- **升级路径痛苦是高频主题**：npm/macOS/Docker 升级引发迁移挂起、旧服务不替换、凭据恢复循环（#167557、#203065、#194655、#205402）——用户希望“几分钟内完成更新”的目标（#204775）尚未达成。
- **静默丢失最伤信任**：子代理结果丢失、Telegram 消息单次尝试即 dead-letter、通知唤醒“虚构发送者”（#44925、#125764、#155119、#194662）——用户强调“宁可报错也不要沉默”。
- **资源受限部署需求真实**：ARM64 1 GiB、Docker 4 GiB 限制下 Gateway 难以稳定运行（#192547、#205402）。
- **成本敏感**：2130 万 cache-write token 浪费（#143017）在生产流量中被实测验证，用户对 prompt-cache 效率有强诉求。
- **多代理场景摩擦**：显式 ownership 下日志被 AgentSelectionRequiredError 淹没（#126360）。

## 8. 待处理积压（维护者关注）

- **#160959**（P0，88 评论，9 月底提出，`needs-maintainer-review` + `source-repro`，无 fix PR）— 最高优先级。
- **#44925**（3 月提出，32 评论，`needs-product-decision`）— 已积压近 9 个月。
- **#126821**（P0 SQLite 损坏复发）与 **#164294**（WAL checkpoint 永久 blocked）— 数据库可信度问题族。
- **#150635**（记忆保留/晋升失败，`impact:data-loss`）。
- **#143017**（prompt-cache 五种前缀重写路径）— 建议与 #211712 一并评审。
- **#126360 / #127195**（错误可观测性：无 reason code 的 16 处相同报错）。
- **stale 标签警告**：#128140、#154104、#155271、#136271 等被标 stale，其中部分仍有真实复现价值，建议在关闭前二次确认。

---

**健康度小结**：开发吞吐高（288 待合并 / 212 已处理），修复流水线自动化程度优秀；但高严重度稳定性问题（Gateway 阻塞、数据库完整性、子代理消息丢失、升级路径）的维护者响应滞后于社区报告速度，且多个 P0 无对应 fix PR，是当前最需投入的方向。

---

## 横向生态对比

# AI 智能体开源生态横向对比分析报告 · 2026-12-04

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入“深度使用期”矛盾集中爆发的阶段：核心基础设施（Gateway、会话状态、记忆/压缩、MCP、消息通道）的可靠性问题取代功能覆盖成为主要战场。两个头部项目（OpenClaw、Hermes Agent）均维持极高的日活跃量（Issues/PR 更新各达 400–500 条量级），但社区讨论的重心已从“能做什么”转向“状态是否可信、升级是否安全、消息是否静默丢失”。会话压缩与持久化、prompt-cache 成本效率、多 profile/多路复用部署是两个项目不约而同押注的架构深水区。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 418，关闭 82） | 428（新开/活跃 338，关闭 90） |
| PR 更新（24h） | 500（待合并 288，合并/关闭 212） | 500（待合并 332，合并/关闭 168） |
| 新版本发布 | 无 | 无（最近 v0.23.1） |
| Issue 关闭率 | ~16% | ~21% |
| PR 关闭率 | ~42% | ~34% |
| 今日热度第一 | #204775 升级路径（110 评论） | #143379 Doc-Chain RFC（112 评论） |
| 健康度评估 | 吞吐高但 P0 积压严重，维护者带宽瓶颈 | 响应快、安全/测试基建投入大，P2 族问题待解 |

**关键差异**：OpenClaw 的 PR 处理率更高（roboclaw-bot 自动化修复流水线），但高严重度 issue 的修复滞后；Hermes 关闭率看似更低，但维护者（teknium1）亲自提交安全与方向性 PR，人肉深度介入更明显。

## 3. OpenClaw 在生态中的定位

- **规模优势**：Issue/PR 编号已突破 21 万（#211655），远超 Hermes 的 16 万区间，社区基数与历史累积问题量均为生态最大级别。
- **自动化修复流水线是独有护城河**：roboclaw-bot 驱动的 XS/S 尺寸修复 PR 带 screenshot 证明、持续进入 "ready for maintainer look"，这是 Hermes 尚未展示的工程能力。
- **技术路线差异**：OpenClaw 重心在 Control UI、多渠道消息（Telegram/Teams/Matrix/WhatsApp/Android）、供应商账户管理（Anthropic 冷却/恢复）、模型 profile 化——偏“平台化个人助手”。Hermes 重心在 MCP 重构、self-improving loop（evals/skills）、Proactivity 自主调度、安全边界（防止 agent 自主推 main）——偏“自主智能体内核”。
- **短板**：多个 P0（Gateway 事件循环阻塞 #160959、SQLite 损坏 #126821）数月无 fix PR，稳定性债务与其规模不匹配。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent |
|---|---|---|
| **会话压缩与状态持久化** | 记忆 flush 缓存前缀复用（#209432）、记忆召回/晋升（#150635） | Doc-Chain RFC #143379（112 评论）、压缩一致性 bug 族（#123985/#143402/#137287） |
| **消息可靠性 / 反静默丢失** | 子代理结果丢失（#44925，积压 9 个月）、Telegram dead-letter | 压缩结果静默丢弃、消息重复/乱序（#137287） |
| **Gateway 性能与资源占用** | 4,115 子代理面板 9.7s（#211689）、RSS 9.32 GiB OOM、ARM64 1 GiB | 全量重读历史致 1.5–2.5 核 CPU、30s 超时（#146643） |
| **升级/部署路径** | 迁移挂起、macOS 捆绑 Gateway 旧版本（#204775，110 评论） | systemd unit outdated、Windows 启动失败、冷启动 SIGKILL |
| **审批与安全边界** | owner-only tool calls 前移至 turn gate（#211703） | 防 agent 自主合 PR/推 main（#163680/#163681）、按钮式审批（#63651） |
| **状态数据库膨胀** | SQLite 损坏/WAL blocked（#126821/#164294） | state.db 无限增长 ~1 GB（#158976） |

**结论**：消息/状态的端到端完整性是生态级共识痛点；"宁可报错也不要沉默"是用户的共同底线诉求。

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多渠道消息、Control UI、模型目录/供应商管理、子代理编排 | MCP 深度集成、self-improving、Proactivity 主动调度、Desktop/远程 gateway |
| 目标用户 | 跨平台消费者级用户（macOS/Windows/Android/Docker/ARM64 广泛部署抱怨可证） | 更偏 advanced/自托管极客（多 profile、systemd、远程 gateway 场景密集） |
| 架构重心 | UI/性能/缓存效率、插件生态广度 | 内核可靠性、测试基建（Vitest 提速 7 倍、Python 测试 -85%）、安全边界 |
| 路线图瓶颈 | 产品决策积压（needs-product-decision） | RFC 决策积压（evals #96704 近 4 个月） |

## 6. 社区热度与成熟度

- **均处高热快速迭代期**，但内部结构分化：
  - **OpenClaw**：功能面持续扩张（合并 212 PR/日），但 P0 稳定性积压表明已从“功能扩张”滑入“债务偿还”压力区——快速迭代与质量巩固的拉锯最激烈。
  - **Hermes Agent**：今日动作（MCP 重构、安全加固、测试提速）典型属于**质量巩固/架构收敛阶段**，且核心维护者亲自下场，治理健康度更高。
- 热度信号：两项目头部讨论均为 110+ 评论的架构级议题（升级路径 vs Doc-Chain），说明社区参与已从 bug 报告升级到治理层。

## 7. 值得关注的趋势信号

1. **“状态完整性”成为新的信任分水岭**：压缩后 provenance、消息不丢不重、数据库不损坏——用户对 agent 的信任正从能力转向可审计性。RFC #143379 获 112 评论是强信号。
2. **Prompt-cache 成本是生产级刚需**：OpenClaw #143017（2130 万 cache-write token 浪费）已被实测验证，工具列表稳定性、缓存前缀复用等优化将成标配。
3. **Agent 安全边界显性化**：Hermes 一日连发两个“防 agent 自主推 main/合 PR”安全 PR，随自主调度（Proactivity）能力增强，权限门控将从 patch 走向架构级（如 OpenClaw 的 turn gate 前移）。
4. **维护者带宽是开源 agent 项目的第一约束**：两项目共同卡点均非技术而是决策积压（needs-product-decision / needs-decision）。对开发者的启示：自动化修复流水线（OpenClaw 式）+ 核心维护者架构亲为（Hermes 式）是两种可借鉴的应对模式。
5. **资源受限部署是未被满足的市场**：ARM64 1 GiB、Docker 内存限制下的 Gateway 稳定运行，两项目均无成熟方案，是差异化机会窗口。

**一句话总结**：生态整体健康且高速运转，但胜负手已从功能广度转向“状态可信 + 升级安全 + 成本可控”三大工程可靠性指标；OpenClaw 规模与自动化占优但债务偏重，Hermes 架构收敛与治理质量更稳。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-12-04

## 1. 今日速览

过去 24 小时项目活动极为活跃：Issues 更新 428 条（新开/活跃 338，关闭 90），PR 更新 500 条（待合并 332，已合并/关闭 168），显示维护者对社区反馈的响应速度快、吞吐量高。今日无新版本发布，但 MCP 子系统完成了一轮大规模重构（5 个 PR 落地），测试基础设施也有多项性能优化 PR 提交。讨论热度最高的是关于 "Doc-Chain Substrate" 的架构 RFC（112 条评论），围绕会话压缩、消息持久化与 provenance 展开深度社区治理讨论。整体看，项目处于高健康度状态，Issue 关闭率约 21%，PR 关闭率约 34%。

## 2. 版本发布

今日无新版本发布。最近版本为 v0.23.1（Docker 镜像 `nousresearch/hermes-agent:v0.23.1-desktop`）。

## 3. 项目进展

今日落地的一系列 PR 主要集中在 **MCP 子系统重构**（同一作者 @alt-glitch 连发 5 个 PR，全部关闭/合并）：

- [#163624](https://github.com/NousResearch/hermes-agent/pull/163624) — 将 `server_run/health/tool_rows` 统一进 `tools/mcp/connection.py`，净减 42 行，修复 4 个运行时 bug（生成围栏式动态工具刷新、作用域 OAuth 抑制、锁定 circuit-breaker 等）
- [#163611](https://github.com/NousResearch/hermes-agent/pull/163611) — 合并 OAuth coordinator/flows/device flow 到 `tools/mcp/auth/`，修复 4 个 OAuth 并发与缓存 bug
- [#163628](https://github.com/NousResearch/hermes-agent/pull/163628) / [#163637](https://github.com/NousResearch/hermes-agent/pull/163637) — MCP CLI 精简与 diff-reconcile 重载机制

**测试基础设施性能化**（@alt-glitch）：

- [#163667](https://github.com/NousResearch/hermes-agent/pull/163667) — Desktop UI Vitest `isolate: false` + 乱序，1,932 个文件 CPU 降约 7 倍，保持 100% 覆盖率
- [#163656](https://github.com/NousResearch/hermes-agent/pull/163656) — 7 个最慢 Python 测试文件墙钟时间 1,124s → 168s（-85%）
- [#163673](https://github.com/NousResearch/hermes-agent/pull/163673) — 14 个单体测试文件拆为 40 个主题文件
- [#163691](https://github.com/NousResearch/hermes-agent/pull/163691) — 引入 `fake_llm`/`hermes_home`/`fake_clock` DI fixtures，退役 269 个 patch mock

**安全加固**（@teknium1，两项均 ci-reviewed）：

- [#163680](https://github.com/NousResearch/hermes-agent/pull/163680) — 堵住无人值守 turn 通过 `git --git-dir=…/.git push origin main` 绕过推 main 保护的漏洞
- [#163681](https://github.com/NousResearch/hermes-agent/pull/163681) — 防止 Hermes 自主 turn 通过 `hermes chat -q` 合并 PR / 推 main

**其他已关闭/推进中**：[#163688](https://github.com/NousResearch/hermes-agent/pull/163688)（cron 空 prompt 误清空修复）、[#163686](https://github.com/NousResearch/hermes-agent/pull/163686)（Kanban summary 保留为 result）、[#163676](https://github.com/NousResearch/hermes-agent/pull/163676)（WhatsApp 解密失败上报 unhealthy）。今日净进度可观：MCP 栈架构收敛 + 安全边界强化 + 测试提速三线并进。

## 4. 社区热点

- **[#143379 — RFC: Doc-Chain Substrate's Network](https://github.com/NousResearch/hermes-agent/issues/143379)**（112 评论）：今日最热讨论。核心主张是“持久记录在压缩后保持 provenance 完整、agent 重读而非让用户重复”。触及多个长期痛点（#123985、#143402 等 bug 均与压缩一致性相关），是社区对会话状态管理架构的系统性反馈。
- **[#146643 — Gateway 全量重读 session 历史](https://github.com/NousResearch/hermes-agent/issues/146643)**（23 评论，P2）：数千 session 的 store 上 gateway 消耗 1.5–2.5 CPU 核，`session.resume`/`prompt.submit` 30 秒超时。性能诉求明确。
- **[#137287 — Desktop 消息重复/丢失/乱序](https://github.com/NousResearch/hermes-agent/issues/137287)**（21 评论，P2）：直接影响日常使用体验的核心 bug。
- **[#158538 — 主动式调度（Proactivity）](https://github.com/NousResearch/hermes-agent/issues/158538)**（15 评论，teknium1 提出的 feature）：用户提及航班/日程时 Hermes 自主建任务、卡片审批、静默低成本。方向性强，暗示下一阶段路线图。
- **[#58226 — Anthropic OAuth 用量显示 100% 已用](https://github.com/NousResearch/hermes-agent/issues/58226)**（18 评论，9 👍）：低用量窗口被错误 ×100 缩放，用户满意度直接受影响。

## 5. Bug 与稳定性

| 严重度 | Issue | 状态/修复进展 |
|---|---|---|
| P1 | [#157356](https://github.com/NousResearch/hermes-agent/issues/157356) Windows 上 whoami 解析到 Git 自带的 coreutils 导致 gateway 无法启动（已关闭） | 已关闭，相关修复 [#163684](https://github.com/NousResearch/hermes-agent/pull/163684)（gateway ticket helper 跨 profile 共享）待合并 |
| P2 | [#146643](https://github.com/NousResearch/hermes-agent/issues/146643) Gateway 全量重读历史，CPU/超时随 store 增长 | 无明确 fix PR |
| P2 | [#143402](https://github.com/NousResearch/hermes-agent/issues/143402) 压缩写回 `int(None)` 崩溃，结果静默丢弃 | 无 fix PR，与 #123985/#137287 同属压缩一致性族 |
| P2 | [#158976](https://github.com/NousResearch/hermes-agent/issues/158976) `state_meta` 已结算 admission 结果永不删除，state.db 膨胀至 ~1 GB | 无 fix PR |
| P2 | [#139959](https://github.com/NoussResearch/hermes-agent/issues/139959) 多 worker 写锁饿死 turn-lease 续约，硬中断健康长 turn | 无 fix PR |
| P2 | [#140222](https://github.com/NousResearch/hermes-agent/issues/140222) 带 monitor 的 cron job 每次 tick 创建空 session | 无 fix PR |
| P2 | [#145259](https://github.com/NousResearch/hermes-agent/issues/145259) 多路复用 gateway 只刷新主 home 的 channel 目录 | 无 fix PR |
| P2 | [#58226](https://github.com/NoussResearch/hermes-agent/issues/58226) 用量仪表显示错误 | 无 fix PR |
| P3 | [#151619](https://github.com/NousResearch/hermes-agent/issues/151619) Safari Web Lock >1024 字符导致长 prompt 挂起 | 标注 cause/upstream，依赖上游 WebKit |

**主题聚集**：多路复用 profile（#145259、#146428 已关闭）与压缩/会话状态（#123985、#143402、#137287）是两大 bug 簇。

## 6. 功能请求与路线图信号

- **[Proactivity #158538](https://github.com/NousResearch/hermes-agent/issues/158538)**（维护者 teknium1 本人提出）：agent 自主调度 + 卡片审批 + 低成本静默。与 Kanban/cron 近期修复（#163688、#163686）方向一致，很可能进入下一版本。
- **[evals/skills #96704](https://github.com/NousResearch/hermes-agent/issues/96704)**：为“self-improving agent”核心卖点建立配对臂评测基线，目前标 needs-decision，是路线图关键决策点。
- **[Gateway 按钮审批 #63651](https://github.com/NousResearch/hermes-agent/issues/63651)**：将 memory/skills 写审批从命令式改为 Telegram 内按钮交互，与 Proactivity 卡片审批生态契合。
- **[Run 元数据透传 #64890](https://github.com/NoussResearch/hermes-agent/issues/64890)**：MCP 请求携带 run/用户元数据，配合刚完成的 MCP 重构栈，时机成熟。
- **[插件目录扩展 #163682](https://github.com/NousResearch/hermes-agent/pull/163682)（openshell 沙箱）与 [#163689](https://github.com/NoussResearch/hermes-agent/pull/163689)（MariaDB 插件 26.12.0）**：生态在持续外扩。

## 7. 用户反馈摘要

- **会话完整性是最大痛点**：用户反复报告消息重复、丢失、压缩后首条消息渲染两次（#137287、#123985），且压缩结果静默丢弃（#143402）让用户对 agent 记忆可靠性失去信心——这正是 RFC #143379 获 112 评论的民意基础。
- **Desktop 冷启动/超时体验不佳**：gateway 30 秒超时（#146643）、Windows 启动失败（#157356）、Desktop 75 秒 SIGKILL 截断本可成功的启动（[#154752](https://github.com/NousResearch/hermes-agent/pull/154752) 修复中）。
- **多 profile/多路复用场景问题密集**：advanced 用户部署远程/多 profile gateway 时遇到 channel 目录冻结（#145259）、凭证写入重锁 HERMES_HOME 权限（#133577）、systemd unit 失同步（#46276）。
- **存量数据膨胀**：state.db 无限增长（#158976，~1 GB）对长期用户影响显著。
- **正面信号**：核心维护者响应迅速（teknium1 今日连发安全 PR），测试基建投入大，9👍 的用量显示 bug 和 14👍 的 Desktop fleet UI 请求表明真实用户基数在增长。

## 8. 待处理积压

- **[#93592](https://github.com/NoussResearch/hermes-agent/issues/93592)**（2026-08-24，needs-repro）：background_review 忽略 fallback_chain，静默失败。
- **[#46276](https://github.com/NousResearch/hermes-agent/issues/46276)**（2026-06-14，近半年）：systemd 用户级 gateway unit 持续报 outdated。
- **[#127261](https://github.com/NoussResearch/hermes-agent/issues/127261)**（2026-09-29）：git-bash TMPDIR 覆盖官方 scratch 导出，Windows 用户体验受损。
- **[#125702](https://github.com/NoussResearch/hermes-agent/issues/125702)**：`.muse-plugin` 未跳过，#101962 修复不完整。
- **[#96704](https://github.com/NoussResearch/hermes-agent/issues/96704)**：evals/skills RFC 标 needs-decision 近 4 个月，建议维护者给出决策，因直接关系项目核心叙事（self-improving loop）的可信度。
- **PR 积压 332 条待合并**：其中 [#154752](https://github.com/NoussResearch/hermes-agent/pull/154752)（冷启动 SIGKILL 修复）等 P2 修复建议优先合并。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*