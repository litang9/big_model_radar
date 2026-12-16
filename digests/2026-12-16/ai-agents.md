# OpenClaw 生态日报 2026-12-16

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-16 09:11 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-16

## 1. 今日速览

OpenClaw 项目今日保持极高活跃度：过去 24 小时内 Issues 与 PR 更新各达 500 条（Issues 新开/活跃 256、关闭 244；PR 待合并 251、已合并/关闭 249），流水线近乎满负荷运转，开启-关闭比接近 1:1，显示维护者消化速度与社区产出速度基本匹配。今日连发 3 个版本（含 2 个 beta 和 12 月 12 日大版本），大量 PR 由 @vincentkoc、@obviyus、@roboclaw-bot 等高频贡献者当日创建当日评审，迭代节奏非常快。整体项目健康度良好，但长尾积压中仍存在多个 P0/P1 级会话状态与消息丢失类 Bug 等待修复。

## 2. 版本发布

**v2026.12.15-beta.2**（最新 beta）
- 投递检查重试中时，OpenClaw 会等待结果而非发送第二份回复副本（#201525，感谢 @etzelm）
- 命名会话中的定时任务现在会把结果与失败告警回传到创建该任务的聊天

**v2026.12.15-beta.1**
- iPhone 端新增 Side Chat：可在保存的会话中侧边提问而不打断 agent 工作（#220405）
- 支持 ACP agent 工作中接收用户更正并中途响应
- 详细说明见 [Releases](https://github.com/openclaw/openclaw/releases)

**v2026.12.12**（大版本）
- 规模可观：2,017 commits、1,278 pull requests、200 位贡献者
- 完整发布说明：[docs.openclaw.ai/releas](https://docs.openclaw.ai/releases)

无明确破坏性变更标注；beta 通道用户建议先观察 #219387（2026.12.10 lean profile 回归）相关讨论再升级。

## 3. 项目进展

今日 PR 流转约 500 条，重点方向：

- **安全修复**：[#224520](https://github.com/openclaw/openclaw/pull/224520)（P1）修复不可信内容中 prompt 边界标记与 file-tag 转义绕过，标记 security-review-required，是今日最重要的安全 PR；[#224514](https://github.com/openclaw/openclaw/pull/224514) 使 Discord presence 唤醒回合受 guild/channel 工具策略约束。
- **稳定性/会话状态**：[#224480](https://github.com/openclaw/openclaw/pull/224480) 修复所有迁移路径上的孤儿 session window，解决 Gateway 启动被拒问题；[#224494](https://github.com/openclaw/openclaw/pull/224494)（@steipete）释放被取消的回复准入等待，缓解挂起回合累积；[#224453](https://github.com/openclaw/openclaw/pull/224453) 释放卡在启动准备中的断连聊天。
- **WhatsApp 渠道**：[#224459](https://github.com/openclaw/openclaw/pull/224459)（P1，已关闭）修复媒体下载中断导致未处理流错误、Gateway 崩溃并重启循环的问题。
- **性能**：[#224492](https://github.com/openclaw/openclaw/pull/224492) 优化冷窗口候选过滤顺序，减少 `transcript_events` 探测开销；[#224498](https://github.com/openclaw/openclaw/pull/224498) 跳过包/容器安装下无意义的 Git receipt 读取；[#224513](https://github.com/openclaw/openclaw/pull/224513) 避免保存聊天偏好时无关凭证查找（单项保存中位延迟从 389ms 降低）。
- **大功能**：[#218594](https://github.com/openclaw/openclaw/pull/218594)（XL，P1）浏览器扩展支持“用户登录时 agent 在其他 tab 继续工作”，CI 已通过、作者已解除 hold，接近合并。
- **自动化可自愈**：[#224454](https://github.com/openclaw/openclaw/pull/224454)（L）让损坏的监控检查主动向创建它的会话请求修复。

## 4. 社区热点

- **[#153257](https://github.com/openclaw/openclaw/issues/153257)**（43 评论，已关闭）：用户报告 2026.9.5 把稳定环境变成“8 小时故障恢复会话”，带 crash-loop 标签，是情绪最强烈的批评帖，反映升级路径可靠性痛点。
- **[#150635](https://github.com/openclaw/openclaw/issues/150635)**（36 评论，仍开放）：短期记忆召回条目每夜被逐出，导致 dreaming deep 阶段永远无法晋升——Active Memory 记忆巩固机制的核心缺陷，涉及 data-loss。
- **[#44925](https://github.com/openclaw/openclaw/issues/44925)**（33 评论）：Telegram forum 模式下 subagent 完成结果静默丢失（无重试/通知/自动重启），message-loss 类长期痛点。
- **[#192547](https://github.com/openclaw/openclaw/issues/192547)**（32 评论）：ARM64 1GiB 内存限制下 Gateway 启动后 OOM，自托管小主机用户的核心诉求。
- **[#185111](https://github.com/openclaw/openclaw/issues/185111)**（29 评论，P1）：23 万事件的长会话每次上下文读取需 19–25 秒——大 transcript 性能问题，与今日 #224492 性能 PR 呼应。

## 5. Bug 与稳定性（按严重程度）

| 级别 | Issue | 摘要 | Fix PR |
|---|---|---|---|
| P0 | [#157325](https://github.com/openclaw/openclaw/issues/157325) | agent-DB 资源卡死导致所有 agent 回复失败直至重启（ux-release-blocker） | 无 |
| P0 | [#203134](https://github.com/openclaw/openclaw/issues/203134) | 2026.11.6 会话卡在 "SQLite session entry changed before lifecycle upsert"，仅重启可解（ux-release-blocker） | 无 |
| P1 | [#185111](https://github.com/openclaw/openclaw/issues/185111) | 长会话上下文读取全量扫描 transcript（19–25s/次） | 与 #224492 方向相关 |
| P1 | [#171831](https://github.com/openclaw/openclaw/issues/171831) | Windows 2026.10.2 性能回归：启动 320s、事件循环阻塞 112s/回合 | 无 |
| P1 回归 | [#219387](https://github.com/openclaw/openclaw/issues/219387) | 2026.12.10 lean profile 下 usage-refresh 失败连累无关回合（"database connection was lost"） | 无 |
| P1 回归 | [#154104](https://github.com/openclaw/openclaw/issues/154104) | 4 个 Matrix E2EE 账号空闲时 ~50% CPU + 52 MB/min 磁盘写入 | 无 |
| P2 | [#211218](https://github.com/openclaw/openclaw/issues/211218) | 2026.12.1 升级后 GitHub 发布失败（缺 verified_email_json 列）——新近升级回归 | 无 |
| P2 | [#21916（#224520 姊妹）](https://github.com/openclaw/openclaw/pull/224520) | 不可信内容边界转义绕过 | **#224520 已提交** |

## 6. 功能请求与路线图信号

- **Agent 自主上下文压缩**（[#6757](https://github.com/openclaw/openclaw/issues/6757)，已关闭）：由 agent 自身发起 self-compact，状态 CLOSED 暗示已决议或已实现，可能在近期版本落地。
- **Active Memory 升级委托插件化**（[#151178](https://github.com/openclaw/openclaw/issues/151178)）：让插件决定是否触发 deep recall，与今日 knowledge/Advisor 相关 PR（#221786、#224470）方向一致，记忆子系统是活跃开发线。
- **前台 WebChat 强制检查点**（[#138990](https://github.com/openclaw/openclaw/issues/138990)）：长任务周期性状态发布与让出控制权。
- **Linux ARM64 官方构建**（[#138279](https://github.com/openclaw/openclaw/issues/138279)，已关闭）：配合 #192547 内存诉求，ARM64 是明显社区需求方向。
- 安全类已关闭需求（exec-approvals denylist #6615、fileAccess 沙箱 #7722、OAuth 重试 #8673）多为 resolution 滞后于实际讨论，建议核实是否真正实现。

## 7. 用户反馈摘要

- **不满意**：升级破坏稳定性是最集中的抱怨（#153257、#171831、#211218、#219387）；消息/数据静默丢失（#44925、#150635、#40001）让用户对 subagent 与 cron 场景信任受损；小内存 ARM64 与 Windows 自托管用户感到资源开销被忽视。
- **满意/认可**：社区报告质量极高——大量 issue 附带生产流量实测数据（#143017 的 949 次抓包、21.3M cache-write token 测量），并有 AI agent 代运维者代为提交规范报告（#203134）；beta 通道修复响应快（投递去重、Side Chat 等新特性被正面提及）。
- **典型使用场景**：Telegram/WhatsApp/Feishu/Matrix 多渠道接入、多 agent + subagent 编排、cron 定时任务、语音通话、树莓派级 ARM64 自托管——多渠道+多 agent 重度用户是反馈主力。

## 8. 待处理积压

以下高影响力 Issue 长期未出 fix PR，且多带 `clawsweeper:needs-maintainer-review` / `needs-product-decision` 标签，建议维护者优先分诊：

- **#44925**（3 月起，33 评论，message-loss）：subagent 完成静默丢失，三大失败模式已详列
- **#40001**（3 月起，data-loss）：write 工具无 append 模式，cron 隔离会话覆盖共享文件
- **#126360**（8 月起）：explicit 多 agent 所有权下 AgentSelectionRequiredError 刷日志
- **#112638**（7 月起）：session.maintenance enforce 模式不设上限（thread/channel 条目豁免回收）
- **#127195**（8 月起）：16 处调用点抛出字节级相同错误串，生产不可诊断——低成本高收益的改进
- **#143017**（9 月起，25 评论）：持久会话 5 种方式重写 prompt-cache 前缀，已给完整生产复现数据
- **#161158**（9 月起）：`gateway restart` 硬编码 60s 就绪预算，实际成功却报失败且 exit 0
- **PR #218594**（浏览器 XL 功能）已 CI 通过、解除 hold，等待 maintainer 决策

---
*数据来源：GitHub API（Issues/PR Releases），统计窗口 2026-12-15 至 2026-12-16。*

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比报告 · 2026-12-16

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**工程化深耕期**：各头部项目的核心竞争点从“能对话”转向会话持久化、多渠道接入、主动调度、记忆巩固等基础设施可靠性。社区反馈主力是多渠道+多 agent 重度生产用户，issue 普遍附带真实流量数据，标志着项目已越过尝鲜阶段进入生产部署周期。升级回归、消息/数据静默丢失、小内存自托管（ARM64）是跨项目的共同痛点，反映生态在快速迭代与稳定性之间存在普遍张力。插件化与凭证管理成为生态扩张的下一战场。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 256，关闭 244） | 360（新开/活跃 327，关闭 33） |
| PR 更新（24h） | 500（待合并 251，已合并/关闭 249） | 500（待合并 385，已合并/关闭 115） |
| Release | 3 个（含 2 beta + 12.12 大版本：2,017 commits / 1,278 PR / 200 贡献者） | 1 个（canary v1.0.4 通道滚动发布） |
| Issue 开启-关闭比 | ~1:0.95，近乎即时消化 | ~1:0.10，关闭率偏低（集中于回归修复） |
| PR 积压压力 | 低（251 待合并，当日创建当日评审） | **高（385 待合并，23% 关闭率）** |
| 健康度评估 | 高活跃 + 高吞吐，但长尾 P0/P1 积压（2 个 ux-release-blocker 无 fix PR） | 稳定化收敛期，cron/persistence 子系统明显改善，Desktop 重设计回归群是最大质量风险 |

## 3. OpenClaw 在生态中的定位

- **优势**：贡献规模与迭代速度碾压级——单大版本 200 位贡献者，当日 PR 当日评审的流水线能力是 Hermes 不具备的。社区报告质量极高（生产流量实测、AI 代运维提交规范报告），说明已渗透进重度生产场景。安全响应敏捷（#224520 边界转义绕过当日提交 security-review-required PR）。
- **技术路线差异**：OpenClaw 走“大而全的多渠道 agent 平台”路线（Telegram/WhatsApp/Feishu/Matrix/Discord + 浏览器扩展 XL 功能），方向朝自动化可自愈（#224454 损坏监控主动请求修复）、Active Memory 记忆巩固等前沿能力演进；Hermes 更聚焦**个人助理形态**（Desktop 客户端、Proactivity 主动提醒、SSH 设备域、kanban 工作流），v1.0.x 处于质量收敛阶段。
- **社区规模**：OpenClaw 的 issue 编号已达 22 万级，Hermes 约 17 万级；OpenClaw 的 issue 关闭吞吐（244/日 vs 33/日）显示维护力量差距明显，但 OpenClaw 的 P0 长尾积压说明“消化快”主要发生在新流入而非陈年债务。

## 4. 共同关注的技术方向

| 方向 | OpenClaw 证据 | Hermes Agent 证据 |
|---|---|---|
| **主动调度/Proactivity** | #224454 自愈监控、命名会话定时任务结果回传 | #158538（@teknium1 设计讨论）+ #170868 草稿式主动建议，均在 review |
| **上下文压缩/长会话性能** | #185111（23 万事件 19-25s 读取）、#6757 self-compact、#224492 性能 PR | #62605 压缩 3 次重试仍超限、#170794 prompt-cache 归档索引、#170437 SQLite 移出事件循环 |
| **子代理/委托编排** | #44925 subagent 结果静默丢失（3 月未修） | #170833/#170799 delegation 陈旧 retry/报告保留修复——**同为痛点，Hermes 修复更及时** |
| **Cron 任务可靠性** | #40001 cron 隔离会话覆盖共享文件 | #170927/#170912 离线重试与送达语义区分 |
| **凭证/安全沙箱** | #224520 转义绕过、#6615/#7722 已关闭待核实 | #137924 凭证管理路线之争、#167286 Docker PATH 收紧 |
| **小主机/ARM64 自托管** | #192547、#138279 | #54523 Tailscale 远程阻塞、#144754 launchd 更新死锁 |
| **跨平台细节（Windows）** | #171831 Windows 启动 320s 回归 | #170634 行尾保留修复 |

**核心结论**：调度可靠性、压缩链路、子代理结果可观测性是全生态共同的地基问题，谁先收敛谁获得生产信任。

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多渠道路由、多 agent 编排、记忆巩固、语音通话 | Desktop 单机体验、kanban 工作流、项目合并、插件目录生态 |
| 目标用户 | 多渠道+多 agent 重度生产运维者、树莓派级自托管玩家 | 个人桌面用户、macOS（Apple Silicon）优先、SSH 多设备场景 |
| 架构重心 | Gateway 集中式、ACP agent 协议、浏览器扩展跨 tab 协作 | SQLite 持久化本地优先、launchd/Docker 部署、Desktop v1.0 重设计 |
| 发布节奏 | beta 双轨 + 大版本瀑布 | canary 滚动通道，稳定收敛 |
| 短板 | 升级路径可靠性（#153257 “8 小时故障恢复会话”）、2 个 P0 无 fix | PR 审查积压、Desktop 回归群、issue 关闭率低 |

## 6. 社区热度与成熟度分层

- **快速迭代期**：OpenClaw——500/500 的满负荷流水线、3 版本/日、XL 功能持续涌入；风险是迭代速度本身制造回归（#219387、#211218 均为升级引入）。
- **质量巩固期**：Hermes Agent——重心从新功能转向回归修复，cron/delegation/persistence 三大子系统收敛中；但 385 待合并 PR 的审查积压与 Desktop 回归群（#163051）表明 v1.0 正式版前仍有硬仗。
- **成熟度信号**：两项目均出现“外部贡献者供给插件/报告”的生态自循环（Hermes 的 ics-calendar/ShortUs，OpenClaw 的 AI 代运维 issue），是社区从用户群向生态演化的标志。

## 7. 值得关注的趋势信号

1. **“agent 完成了但用户不知道”是下一代核心问题**——OpenClaw #44925 与 Hermes #139377/#143653 共同指向后台任务可观测性：送达语义、失败通知、结果回传将成为 agent 产品的标配基础设施。
2. **Proactivity 从讨论走向实现**——两项目同日均有主动行为相关 PR/issue 活跃，个人 AI 助手正从“被动响应”转向“草稿式主动建议”（#170868 一次展示 3 个想法的设计是值得借鉴的交互范式）。
3. **自愈与 agent 运维 agent**——OpenClaw #224454（损坏监控向创建会话请求修复）预示“agent 修复 agent 基础设施”的方向，AI 代运维者提交规范 issue（#203134）已是现实。
4. **长会话即新数据库**——上下文压缩、prompt-cache 前缀稳定性、transcript 索引成为高频工程战场（#143017 的 21.3M cache-write token 实测数据值得所有 agent 开发者研读）。
5. **不可信内容安全边界**——OpenClaw #224520 提醒：多渠道接入放大了 prompt 注入面，转义/沙箱/审批机制（#6615、#7722）应尽早进入架构而非事后补丁。
6. **小内存自托管是被低估的细分市场**——ARM64/1GiB/Windows 用户的持续抱怨说明轻量 profile 的回归测试缺失是普遍工程盲区。

**给开发者的行动建议**：优先建设后台任务可观测性与调度重试语义；为升级路径建立回归门禁（两项目最集中的负面反馈均来自升级破坏）；PR 积压超过 300 条时应优先投入审查带宽而非新功能。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-16

## 1. 今日速览

项目今日保持**高活跃度**：过去 24 小时内 Issues 更新 360 条（新开/活跃 327，关闭 33），PR 更新 500 条（待合并 385，已合并/关闭 115），并发布了 1 个 canary 版本。活跃度集中于 Desktop 重构后的回归修复、cron/delegation 调度可靠性以及 persistence 压缩链路的打磨。PR 关闭/合并比例（23%）显示维护团队消化速度较快，但 385 个待合并 PR 表明审查积压仍然可观。总体来看，项目处于 v1.0.x 稳定化阶段，重心从新功能转向质量收敛。

## 2. 版本发布

**canary.20261216T064443Z-v1.0.4**（[Release](https://github.com/NousResearch/hermes-agent/releases)）

- 发布日期：2026-12-16，属 canary 通道增量版本（v1.0.4+canary）
- 提供 Hermes Desktop 下载：macOS Apple Silicon (M-series) DMG 等（详见 Release 页面资产表）
- 属日常 canary 滚动发布，无破坏性变更说明；建议 canary 用户按惯例升级前备份 profile 配置（Lane C 的 config/secrets 迁移仍在进行中，见 #152308）

## 3. 项目进展

今日关闭/合并 115 个 PR，代表性进展如下：

- **cron 可靠性**：[#170927](https://github.com/NousResearch/hermes-agent/pull/170927) 修复 one-shot 任务在模型不可达时被永久消耗的问题（离线提醒现在按 5/15/30 分钟重试）；[#170912](https://github.com/NousResearch/hermes-agent/pull/170912) 区分“未确认送达”与“被拒绝”，避免 follow-up 误判
- **delegation/子代理**：[#170833](https://github.com/NousResearch/hermes-agent/pull/170833) 防止陈旧的 retry 失败覆盖新 run；[#170799](https://github.com/NousResearch/hermes-agent/pull/170799) 手动 dispatch 被拒时保留承诺的报告
- **流式输出**：[#170926](https://github.com/NousResearch/hermes-agent/pull/170926) 修复长表头在分片消息中重复出现截断尾巴的问题
- **文件编辑**：[#170634](https://github.com/NousResearch/hermes-agent/pull/170634) patch 编辑保留未触碰行的行尾（LF/CRLF/BOM），对跨平台协作用户是重要修复
- **persistence 性能**：[#170794](https://github.com/NousResearch/hermes-agent/pull/170794) 为 prompt-cache 归档行计数添加索引；[#170437](https://github.com/NousResearch/hermes-agent/pull/170437) 将 kanban.run 的 SQLite 读写移出网关事件循环
- **Docker 安全**：[#167286](https://github.com/NousResearch/hermes-agent/pull/167286)（已关闭）root 启动脚本仅从系统目录解析命令，收紧 PATH
- **功能扩展**：[#169734](https://github.com/NousResearch/hermes-agent/pull/169734) 命名 SSH 机器作为 agent 设备 + `hermes machines` CLI；[#169854](https://github.com/NousResearch/hermes-agent/pull/169854) 项目合并的预览/应用/撤销；新增插件目录条目 ics-calendar（[#170830](https://github.com/NousResearch/hermes-agent/pull/170830)）、ShortUs（[#170967](https://github.com/NousResearch/hermes-agent/pull/170967)）

整体判断：调度（cron/delegation）与会话持久化两大基础子系统明显收敛，插件生态继续扩张。

## 4. 社区热点

| Issue | 评论 | 热点内容 |
|---|---|---|
| [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) | 30 | Plugin credentials 路线之争：catalog rule 11 要求所有凭证走 `agent.secret_scope.get_secret`，用户希望 Google Workspace token 有文档化路径。诉求：**凭证管理的开发者体验** |
| [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) | 29 | Proactivity 设计讨论（@teknium1）：从"被动响应"到“主动设置提醒/监视任务”。诉求：**真正的个人 AI 助理形态**，与今日 #170868 draft/schedule PR 直接呼应 |
| [#10421](https://github.com/NousResearch/hermes-agent/issues/10421) | 29（👍10） | Turn-level 实时时间上下文，长期高关注度 feature，涉及 agent "now/today" 感知 |
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | 18 | **Desktop 重设计回归追踪器**（12-02 起），是当前 bug 舆论中心，多条今日更新 issue 均被它覆盖 |

## 5. Bug 与稳定性（按严重度）

**P1**
- [#143653](https://github.com/NousResearch/hermes-agent/issues/143653)：kanban/cron worker 环境下 `chat -q` 因 `HERMES_SESSION_SOURCE` Literal 校验失败 — 会话契约过严，暂无对应 fix PR

**P2 — Desktop 重设计回归群**（均被 #163051 追踪，12-02 后集中爆发）
- [#152798](https://github.com/NousResearch/hermes-agent/issues/152798)：unpin 会话被本地陈旧 pin 列表回写重新固定
- [#162911](https://github.com/NousResearch/hermes-agent/issues/162911)：portal 侧栏丢失分组/排序控件，每 agent 只显示 3 个 chat
- [#166424](https://github.com/NousResearch/hermes-agent/issues/166424) / [#168326](https://github.com/NousResearch/hermes-agent/issues/168326)：新聊天覆盖主标签页；回复在 turn 结束时从转录中消失（数据完好，UI 同步竞态）

**P2 — 核心链路**
- [#62605](https://github.com/NousResearch/hermes-agent/issues/62605)：自动压缩 3 次重试后仍超 context_length（估算器缺陷）
- [#109215](https://github.com/NousResearch/hermes-agent/issues/109215)：memory 工具 stage 非法提案导致 `/memory approve` 永久失败
- [#144754](https://github.com/NousResearch/hermes-agent/issues/144754)：launchd 主机上 update-restart 义务无法解除，fail-closed 死锁
- [#143502](https://github.com/NousResearch/hermes-agent/issues/143502)：ACP editor 自带 MCP server 时，config 声明的 MCP 全部报 not connected

**已有 fix PR**：#147756（Desktop Bot relay，已 CLOSED）、#143222（kanban dispatch 绕过并发上限，已 CLOSED）、#170969（prepared-compaction key 注册，今日提交）

## 6. 功能请求与路线图信号

可能进入下个版本的功能（已有活跃 PR 支撑）：
- **主动调度 / Proactivity**（#158538）：#170868（建议以草稿形式打开、一次展示 3 个想法）已在 review hold，方向吻合
- **SSH 命名机器作为 agent 设备**（#169734）：直接扩展 agent 可操作设备域
- **项目合并/管理**（#169854）：ci-reviewed 状态，接近合并
- **Office 文档预览**（[#81159](https://github.com/NousResearch/hermes-agent/issues/81159)，👍5）：桌面端高频诉求，尚无 PR
- **Steering 附带截图**（[#96759](https://github.com/NousResearch/hermes-agent/issues/96759)）：视觉纠偏场景强烈，待实现
- **Kanban 依赖边可视化**（[#152998](https://github.com/NousResearch/hermes-agent/issues/152998)）：已有 rebase 的分支头，等 CI

## 7. 用户反馈摘要

- **多客户端重度用户**（#152798、#162911）对 Desktop 重设计后多会话管理能力退化不满：“会话查找变成多点击狩猎”，期望恢复分组/排序与完整聊天列表
- **自动化/工作流用户**（#143653、#139377）核心痛点是**后台任务的可观测性**：通知被 permission_denied 拒收、watch 结果丢失，导致“agent 干完了但我不知道”
- **Windows/跨平台用户**肯定近期修复方向（#170634 行尾、#145055 git 探测），但历史 issue 显示 Windows 安装/更新路径问题反复出现（#144754）
- **长会话用户**（#62605、#139210）持续受压缩链路困扰：压缩后消息重复写入 state.db、压缩失败直接断对话
- 正面信号：插件目录生态活跃（ics-calendar、ShortUs 均为外部贡献者提交），社区在为新插件供给做贡献

## 8. 待处理积压

- [#10421](https://github.com/NousResearch/hermes-agent/issues/10421)（2026-04 开启，29 评论）：turn-level 时间上下文，8 个月未落地，影响所有时间推理场景
- [#54523](https://github.com/NousResearch/hermes-agent/issues/54523)（2026-06，Tailscale 远程桌面 asyncio 阻塞 10-25s）：有具体服务端修复方案，长期无人认领
- [#62605](https://github.com/NousResearch/hermes-agent/issues/62605)（2026-07，压缩失败）：root cause 已诊断，无 fix PR
- [#81159](https://github.com/NousResearch/hermes-agent/issues/81159)（2026-08，Office 预览）：桌面端高频诉求
- [#119261](https://github.com/NousResearch/hermes-agent/issues/119261)（Deepseek DSML 泄漏，needs-repro）：需要维护者介入复现
- **PR 积压警示**：385 个待合并 PR，其中 #170868、#170775 处于 review hold，#152998 依赖的三个 PR（#163687→#164348→#164349）等待 CI，建议优先清理合并顺序链

---

**健康度结论**：Hermes Agent 处于活跃稳定期，Issue 修复吞吐健康（关闭 33 + 大量 fix PR 涌入），但 Desktop v1.0 重设计引发的回归群（#163051 追踪器）是当前最大质量风险，应在下个正式版本前集中收敛。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*