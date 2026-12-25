# OpenClaw 生态日报 2026-12-25

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-25 00:11 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目日报 · 2026-12-25

## 1. 今日速览

今日（圣诞节）OpenClaw 仍保持极高活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 412，关闭 88），PR 更新 500 条（待合并 314，已合并/关闭 186），并发布了 2 个新版本（v2026.12.20 正式版与 2026.12.21-beta.3）。v2026.12.20 是一个重量级版本，包含 171 个 commit、156 个 PR、67 位贡献者的工作。社区反馈热点集中在 Gateway 性能（插件加载阻塞主线程）、内存管理（记忆检索/会话状态）和更新期间的可用性问题上。整体来看，项目节奏在节假日期间并未放缓，维护者与贡献者机器人（roboclaw-bot、tideclaw-bot 等）持续运转，项目健康度良好。

## 2. 版本发布

### v2026.12.20（正式版）— 重磅版本
- **规模**：171 commits · 156 PRs · 67 contributors
- 发布说明与 changelog 内容一致，提供两种格式：[Release notes](https://docs.openclaw.ai/releases/20)
- **迁移注意**：从配套 PR [#232356](https://github.com/openclaw/openclaw/pull/232356) 可见，2026.12.20 涉及 **workspace 导出 cutover（切换）**——12.20 发货清单仍暴露与 12.19 相同的 5 个 workspace 导出，但 main 分支已不再提供。SDK 用户需注意此兼容性变更，正式弃用前会有精确警告。

### v2026.12.21-beta.3（测试版）
- **Shell 审批机制增强**：Shell approvals 现在持续绑定到运行的程序和脚本，并扩展覆盖独立赋值和算术循环（#230695 / #230699 / #230900，感谢 @joshavant 和 @eleqtrizit）——这是**安全边界变更**，涉及沙箱审批粒度。
- **只读请求保证**：Read-only requests 在 Gateway 重启后仍保持只读语义（修复状态漂移问题）。

## 3. 项目进展

今日 PR 活动量大（314 待合并，186 已合并/关闭），主要推进方向：

- **消息可靠性**：[#232337](https://github.com/openclaw/openclaw/pull/232337) 让回复在网络中断后自动等待并恢复重发，无需用户手动 "Try again"；[#230939](https://github.com/openclaw/openclaw/pull/230939) 修复工具调用期间发消息导致旧进度笔记重复发送。
- **后台任务架构**：[#222786](https://github.com/openclaw/openclaw/pull/222786)（XL，功能展示级）支持请求后台运行时继续对话，是用户体验的重大改进。
- **数据安全**：[#232378](https://github.com/openclaw/openclaw/pull/232378)（P1）修复 `openclaw update` 中断设备命令导致文件丢失的问题；[#232379](https://github.com/openclaw/openclaw/pull/232379) 大幅减少租约续期和会议转录的数据库写入。
- **新能力**：[#232295](https://github.com/openclaw/openclaw/pull/232295) 支持通过 Tailscale/Cloudflare Access 升级 OpenClaw ID v2；[#232214](https://github.com/openclaw/openclaw/pull/232214) 在 setup 时主动测试并启用 Gateway 桌面控制；[#217812](https://github.com/openclaw/openclaw/pull/217812)/[#217814](https://github.com/openclaw/openclaw/pull/217814) 扩展 Exa 搜索（人物/公司类别、objective 引导）。
- **修复**：[#232274](https://github.com/openclaw/openclaw/pull/232274) 防止单个非法工具名（>200 字符）阻塞整个对话压缩；[#232382](https://github.com/openclaw/openclaw/pull/232382) 修复编号技能名（`dashboard-2` vs `dashboard`）误匹配。

## 4. 社区热点

| Issue | 评论 | 焦点 |
|---|---|---|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | 94 | **P0**：外部大插件导致 Gateway 阻塞数分钟（2026.9.6 引入的回归），crash-loop 级影响，无 fix PR |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | 37 | 短期记忆夜间淘汰导致 dreaming deep 阶段无法晋升条目，涉数据丢失 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | 29 | npm 更新期间 Gateway 停机约 19 分钟且每次发布递增 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 20 | **P1**：agent 运行中插件加载在主线程重复复制/哈希全部依赖，造成 2.5–11.7 秒卡顿（2026.12.1） |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | 20 | Android 通知 QoL 提案，作者已明确放弃实现（2026-11-16 更新） |

**诉求分析**：热点高度集中在**插件系统的主线程性能**（#160959 与 #211588 本质同源——插件加载缺乏增量/复用机制）和**更新流程的可用性**（#181662、#232378）。记忆/会话状态子系统（#150635、#210960、#184798）是第二大痛点群。

## 5. Bug 与稳定性（按严重程度）

**P0**
- [#160959](https://github.com/openclaw/openclaw/issues/160959) Gateway 阻塞数分钟（大插件捕获）。**无 fix PR**，标记 needs-maintainer-review。

**P1**
- [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载主线程卡顿 2.5–11.7s。**无 fix PR**。
- [#159799](https://github.com/openclaw/openclaw/issues/159799) 字节上限历史水合每轮滑动窗口，破坏本地前缀缓存并静默丢失上下文。**无 fix PR**。
- [#167280](https://github.com/openclaw/openclaw/issues/167280) Codex turn 被 Stop 后下一 turn 卡 6 分钟（`codex app-server startup aborted`）。
- PR [#232378](https://github.com/openclaw/openclaw/pull/232378)（P1，数据丢失）正在修复更新中断导致设备文件丢失——**已有 fix PR**。

**P2（资源/稳定性群）**
- [#159596](https://github.com/openclaw/openclaw/issues/159596) Gateway 内存锯齿波，每日约 200 次 critical 压力事件。
- [#156674](https://github.com/openclaw/openclaw/issues/156674) / [#165663](https://github.com/openclaw/openclaw/issues/165663) Codex worker 子进程不清理，累积 CPU/RSS/SQLite 锁竞争。
- [#231110](https://github.com/openclaw/openclaw/issues/231110)（新，12-23）Android Tailscale 网关重启后断连数小时。
- [#185452](https://github.com/openclaw/openclaw/issues/185452) session-sqlite worker open 阻塞 5+ 秒。

## 6. 功能请求与路线图信号

可能进入下一版本的信号（已有 PR 或强讨论）：
- **后台运行 + 断网自动恢复**：[#222786](https://github.com/openclaw/openclaw/pull/222786) + [#232337](https://github.com/openclaw/openclaw/pull/232337) 配套，是当前最完整的用户体验增强包，进展积极。
- **Exa 定向搜索**：[#217812](https://github.com/openclaw/openclaw/pull/217812)、[#217814](https://github.com/openclaw/openclaw/pull/217814) 已等待 maintainer 审查，进入下一版本概率高。
- **桌面控制 onboarding**：[#232214](https://github.com/openclaw/openclaw/pull/232214)（XL）。
- **MCP 会话标头**：[#228393](https://github.com/openclaw/openclaw/pull/228393) 满足审计场景需求，方向明确但 needs proof。
- 处于决策阶段的：[#138990](https://github.com/openclaw/openclaw/issues/138990)（前台 run 检查点/让步）、[#140213](https://github.com/openclaw/openclaw/issues/140213)（策略别名→单模型）、[#167341](https://github.com/openclaw/openclaw/issues/167341)（自定义失败文案）——均标 needs-product-decision，尚未承诺。

## 7. 用户反馈摘要

- **自托管/长时运行用户**是最大抱怨群体：网关内存锯齿（#159596）、worker 泄漏（#165663）、更新停机 19 分钟（#181662）均来自稳定运行数天的实例，诉求是"set-and-forget"式运维。
- **本地模型用户**（vLLM + Qwen）指出前缀缓存被逐轮破坏（#159799）、重复防护太晚触发（#182834）——反映成本与延迟敏感。
- **消息渠道用户**（WhatsApp/Telegram/Mattermost）：消息丢失/重复投递类（#154474、#160494、#173650）最伤信任。
- **积极面**：贡献者对失败的分类与固定文案（vs 泄漏原始 provider 错误）评价正面（#167341 前提描述）；新 PR 描述质量普遍高（问题/影响/用户收益三段式），社区流程成熟。
- **移动端**：Android 断连恢复（#231110）和通知抑制（#143387）持续有需求，但 #143387 作者已放弃，需要官方接手。

## 8. 待处理积压（提醒维护者关注）

1. **[#160959](https://github.com/openclaw/openclaw/issues/160959)**（P0，94 评论，9 月底至今 3 个月无 fix PR）——插件捕获阻塞主线程，与 #211588 同源，建议统一排期重构插件加载为异步/增量。
2. **[#110561](https://github.com/openclaw/openclaw/pull/110561)**（P0，7 月开至今）——SQLite STRICT 迁移 BLOB 归一化，stale 且 waiting on author 超 5 个月，需要决定去留。
3. **[#112638](https://github.com/openclaw/openclaw/issues/112638)**（7 月，needs-product-decision）——session.maintenance enforce 模式不设上限，磁盘可能无限增长。
4. **[#101929](https://github.com/openclaw/openclaw/issues/101929)** ——主分支已修（PR #168338），但 issue 未关闭，状态需同步。
5. **[#150635](https://github.com/openclaw/openclaw/issues/150635)**——linked-pr-open 但核心 dreaming 晋升逻辑仍无修复。
6. 大量 `clawsweeper:needs-maintainer-review` / `needs-product-decision` 标签的 P2 issue 长期堆积（本日报展示的 50 条中占 70%+），建议维护者批量 triage 或明确 backlog 优先级。

---
*数据来源：GitHub API（Issues/PR 过去 24 小时快照）。生成时间：2026-12-25。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析报告
**数据日期：2026-12-25 · 样本：OpenClaw、Hermes Agent**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态在 2026 年末已进入**高吞吐、重运维**的成熟竞争阶段：头部项目即使在圣诞节仍维持日均 500 条 Issue + 500 条 PR 的活跃度，且保持密集的版本发布节奏（单日 3+ 个 Release）。生态重心正从“功能可用”转向**可靠性纵深**——内存管理、更新可用性、会话状态一致性、安全审批边界成为社区反馈的主导议题。移动端（Android/iPad）与多渠道消息投递是用户信任的薄弱环节，而**自动化审批与沙箱边界**（smart 模式自批、shell approval 粒度）开始引发安全模型层面的公共讨论。整体看，生态处于“快速迭代与质量巩固并行”阶段，评审吞吐量普遍成为瓶颈。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（24h） | 500（新开/活跃 412，关闭 88） | 500（新开/活跃 492，关闭仅 8） |
| Issue 关闭/活跃比 | ~21% | ~1.6% ⚠️ |
| PR 更新（24h） | 500（待合并 314，合并/关闭 186） | 500（待合并 410，合并/关闭 90） |
| PR 合并/关闭率 | ~37% | ~18% ⚠️ |
| Releases（近期） | 2（v2026.12.20 正式版 + beta.3） | 3（v1.1.1 补丁版 + 2 canary，12-24） |
| 版本规模 | 重大版：171 commits / 156 PR / 67 contributors | 补丁版：汇总 45 PR |
| 机器人自动化 | ✅ 多 bot 持续运转（roboclaw、tideclaw 等） | ✅ ci-reviewed / sweeper 标签流程 |
| 积压关键项 | P0 #160959（3 个月无 fix）、stale PR #110561 | 410 条待合并 PR、关闭速度严重落后 |
| 健康度评估 | **良好偏优**：高吞吐且能闭环相当比例，但 P0 长期滞留 | **活跃但失衡**：热度高、消耗速度远低于产出，分诊力量不足 |

**结论**：两者表面活跃度相同（均为数据上限 500），但 **OpenClaw 的问题消化能力显著更强**（关闭率 21% vs 1.6%），Hermes 的社区热度未转化为等量的维护吞吐。

---

## 3. OpenClaw 在生态中的定位

**优势：**
- **发布工程成熟度领先**：单版本可整合 67 位贡献者、156 个 PR 并保证 changelog 一致性，配套弃用警告机制（workspace 导出 cutover），显示规范的兼容性治理。
- **问题闭环能力**：P1 数据丢失（#232378）已有 fix PR，与 Hermes 多数 P1 长期开放形成对比。
- **架构纵深**：Gateway + 插件宿主 + 记忆/dreaming 子系统 + Tailscale/Cloudflare 零信任身份（OpenClaw ID v2），技术栈更偏“长时运行的个人基础设施”。

**技术路线差异**：OpenClaw 走 **self-hosted gateway + 多消息渠道 + 本地模型友好**（vLLM + Qwen 前缀缓存优化诉求明显）；Hermes 走 **多端桌面/移动应用 + Store 渠道分发的产品化路线**（Mac/Win/Linux/MS Store/Mobile），更接近消费级应用形态。

**社区规模对比**：两者 Issue/PR 原始量级相当；OpenClaw 的贡献者集中度和维护者响应更快，Hermes 的社区讨论更发散（492 活跃 vs 8 关闭）。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw 证据 | Hermes Agent 证据 |
|---|---|---|
| **更新流程可靠性** | #181662 更新停机 19 分钟、#232378 更新中断丢文件 | #174894 `hermes update` 后插件宿主回归、#156161 “更新成功但实际失败”、#147500 假更新徽标 |
| **会话/记忆状态一致性** | #150635 记忆淘汰丢数据、#159799 上下文静默丢失、#232382 技能误匹配 | #141569 压缩后卡死、#175877 会话 revision 失效、#176036 消息被 guard 吞掉 |
| **安全审批边界** | beta.3 Shell approvals 持续绑定（安全边界变更） | #164769 smart 模式自批、#98488 A2A 审批投递失败、#162236 审批拒绝未记录 |
| **插件系统健壮性** | #160959/#211588 插件加载阻塞主线程 | #174894 插件宿主 PYTHONPATH 回归、holographic 修复 key 泄漏到任意 embedding_url |
| **移动端质量** | #231110 Android Tailscale 断连、#143387 通知 | #164734 iPad watchdog 崩溃、#174565 Android login_id |
| **消息可靠性投递** | #232337 断网自动恢复重发 | sweeper 标签 risk-message-delivery 系列 |
| **后台任务/自动化编排** | #222786 后台运行时继续对话 | #176075 Routine 依赖触发 |

**核心共识**：两大项目几乎在**同一组系统性问题上**消耗社区精力——更新可靠性、会话生命周期、审批安全，说明这是智能体产品的行业性深水区，而非单项目实现缺陷。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 产品形态 | 自托管 Gateway + 多消息渠道（WhatsApp/Telegram/Mattermost） | 桌面应用 + 移动端 + Microsoft Store |
| 目标用户 | 自托管/长时运行用户、本地模型用户（成本/延迟敏感） | 消费级与桌面生产力用户、自托管+移动组合用户 |
| 核心差异化能力 | 记忆子系统（dreaming/晋升机制）、OpenClaw ID v2 零信任、桌面控制 onboarding、Exa 定向搜索 | Kanban 工作流、Routine 编排、命令面板、computer-use 技能、A2A 协议 |
| 架构重心 | 插件宿主 + Codex worker + SQLite 状态层 | 插件目录 + 多 profile gateway + 沙箱（Docker 卷） |
| 弱项 | 插件加载同步阻塞（P0 3 个月未修）、更新停机 | 移动端 watchdog/启动慢、评审吞吐不足 |

---

## 6. 社区热度与成熟度分层

- **OpenClaw —— “迭代与巩固均衡期”**：高吞吐且有实质闭环（186 PR 处置/24h），但存在明显的**P0 滞留带**（#160959 三个月无 fix、stale PR #110561 五个月），需要维护者集中 triage。
- **Hermes Agent —— “高速膨胀期”**：热度极高但关闭率仅 1.6%，410 条待合并 PR 积压，长期 P1/P2（#98488 自 8 月）持续滚动。社区贡献质量高（PR 描述规范、ci-reviewed 流程），但**维护带宽是硬约束**，处于从快速迭代向质量巩固过渡的前夜。

---

## 7. 值得关注的趋势信号

1. **“可靠性即差异化”**：两项目最热议题均已从新能力转向更新停机、内存锯齿、worker 泄漏、状态丢失——set-and-forget 运维是自托管用户的决定性选型因素，将成为竞争分水岭。
2. **审批安全模型面临重新设计**：OpenClaw 收紧 shell approval 粒度，Hermes 社区质疑“模型自批自己的危险命令”——**默认安全值将从便利导向转向保守导向**，审批投递路径需独立于生成路径。
3. **会话生命周期是系统性技术债**：压缩、fork、resume、revision 机制在两个项目中均反复出 bug，提示该层抽象需要行业级标准方案。
4. **后台运行 + 断网恢复 + 编排依赖**（OpenClaw #222786/#232337，Hermes #176075）是下一轮 UX 竞赛焦点：智能体从“对话工具”走向“持续运行的代理”。
5. **移动端是信任短板也是机会**：iPad watchdog、Android 断连/登录问题在两侧均长期存在，谁先解决移动端长连接稳定性即可获取口碑红利。
6. **对开发者的实践建议**：选型时优先考察插件加载是否异步/增量、更新是否支持零停机、审批链路是否可审计；贡献参与则应瞄准两项目共有的“更新可靠性”与“会话状态”痛点领域，需求最刚性、维护者响应意愿最高。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-25

## 1. 今日速览

- 项目保持极高的活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 492，关闭仅 8），PR 更新 500 条（待合并 410，合并/关闭 90），社区讨论热度远超问题消化速度，Issue 关闭率明显偏低。
- 昨日（12-24）连发 3 个版本：正式补丁版 **v1.1.1** 及两个 canary 构建，桌面端三平台、移动端、Microsoft Store 渠道均有覆盖，发布节奏密集。
- 活跃讨论集中在**移动端稳定性、Desktop 会话管理、Kanban/插件系统与安全审批机制**四大方向，P1 级 Bug（插件宿主、Anthropic json_mode、压缩会话卡死）仍处于开放状态。
- PR 侧社区贡献持续活跃，包含多项功能增强（Ctrl+K 命令面板、Routine 依赖触发）与针对性修复，但待合并积压达 410 条，评审吞吐是当前瓶颈。

## 2. 版本发布

- **[v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)**（12-24）：补丁版本，修复 Hermes Mobile 应用对 **v1.1.0 gateway 的登录问题**（对应 Issue #174565 一类的 `login_id` 报错），并汇总自 v1.1.0 以来合并的 **45 个 PR**，覆盖桌面端（macOS dmg/zip、Windows 安装器、Linux AppImage）与 Microsoft Store 全渠道。
- **[canary.20261224T205128Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261224T205128Z-v1.1.1)** 与 **[canary.20261224T064601Z-v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261224T064601Z-v1.1.0)**：canary 通道构建。

**迁移注意**：移动端用户若遇到登录 `login_id` 错误，应升级到 v1.1.1 并确保 gateway 同步更新；自 v1.0.8 升级用户注意 #175447 报告的首启 state.db 索引构建可能阻塞数分钟。

## 3. 项目进展

今日展示的 PR 中多数仍处 OPEN 待合并状态（410 条待合并 vs 90 条合并/关闭），代表性进展：

- **[PR #130216](https://github.com/NousResearch/hermes-agent/pull/130216)**（维护者硬化、rebase 完成）：Review 面板对非 ASCII/含空格/重命名文件显示正确的真实文件名与 +/- 计数（Desktop + Web 后端）。
- **[PR #176045](https://github.com/NousResearch/hermes-agent/pull/176045)**（已关闭）：修复 Desktop「Fork this session」失败（`Session revision unavailable`），将 segment parent id 重写为 resumed owner——与 #175877 同族问题，说明会话 revision 机制正在系统性收敛。
- **[PR #176059](https://github.com/NousResearch/hermes-agent/pull/176059)**：重启后修改聊天夹不再报错，先重新 attach 再执行变更，直接对应 Issue #175877。
- **[PR #134829](https://github.com/NousResearch/hermes-agent/pull/134829)**：`kanban_attach` 支持本地路径（对应长期 Issue #77216，避免大文件 base64 静默截断）。
- **[PR #175107](https://github.com/NousResearch/hermes-agent/pull/175107) / [PR #175181](https://github.com/NousResearch/hermes-agent/pull/175181)**：插件目录更新，hermes-dreaming 3.17.6、holographic 0.59.10，后者修复了 **OpenAI key 被发送到任意 `embedding_url` 地址**的安全问题。
- **[PR #176075](https://github.com/NousResearch/hermes-agent/pull/176075)**：Routine 可在其他 Routine 完成/失败后启动（依赖编排能力），是工作流方向的重要功能补充。

整体看，v1.1.x 期间项目在**桌面端会话/文件管理体验与 Kanban 工作流健壮性**上推进明显，但大量高质量修复 PR 尚未合入，下一版本潜力充足。

## 4. 社区热点

- **[#174894](https://github.com/NousResearch/hermes-agent/issues/174894)**（10 评论，P1）：`hermes update` 后次级 profile 的插件宿主丢失 PM runtime site-packages，导致 `ModuleNotFoundError` → 502。回归类问题，涉及多 profile 部署的核心场景。
- **[#164734](https://github.com/NousResearch/hermes-agent/issues/164734)**（9 评论，P1）：iPad Pro 上 Hermes Mobile 连接后 30–80 秒被 0x8BADF00D watchdog 杀死，主线程卡在 SwiftUI 更新。移动端大屏体验是持续痛点。
- **[#114029](https://github.com/NousResearch/hermes-agent/issues/114029)**（9 评论）：reasoning-effort 选择器应按模型实际支持级别过滤，横跨 Desktop/CLI/TUI 多表面的一致性诉求。
- **[#146973](https://github.com/NousResearch/hermes-agent/issues/146973)**（8 评论）：Kanban 已完成的卡被写入虚假 `timed_out` 事件，影响任务状态可信度。
- **[#98488](https://github.com/NousResearch/hermes-agent/issues/98488)**（7 评论，P2, needs-decision）：A2A 危险命令审批落到不存在的终端，阻塞 300 秒超时——审批投递路径设计缺陷。
- **[#164769](https://github.com/NousResearch/hermes-agent/issues/164769)**（5 评论，安全）：默认 `approvals.mode: smart` 让提出危险命令的同一模型自批——安全模型讨论热烈，可能引导默认行为调整。

## 5. Bug 与稳定性（按严重度）

**P1**
- [#174894](https://github.com/NousResearch/hermes-agent/issues/174894) 插件宿主 PYTHONPATH 回归（暂无明确 fix PR，最高优先级）
- [#148380](https://github.com/NousResearch/hermes-agent/issues/148380) Anthropic `json_mode` 必 400（schema 缺 `additionalProperties`）
- [#141569](https://github.com/NousResearch/hermes-agent/issues/141569) 压缩后首条非系统消息非 user turn，会话卡死
- [#174565](https://github.com/NousResearch/hermes-agent/issues/174565) Android 拒绝 `login_id`——**v1.1.1 已声明修复**

**P2（代表性）**
- [#175877](https://github.com/NoussResearch/hermes-agent/issues/175877) Desktop 更改工作目录失败 → **fix：PR #176059**
- [#176036](https://github.com/NousResearch/hermes-agent/issues/176036) `/stop`、`/new` 执行期间消息被 guard 吞掉
- [#175447](https://github.com/NoussResearch/hermes-agent/issues/175447) v1.0.8 首启 2.79GB state.db 建索引阻塞全部写入
- [#161409](https://github.com/NousResearch/hermes-agent/issues/161409)（含安全标签）多 profile gateway 沙箱使用错误/空的 Docker 卷配置
- [#156161](https://github.com/NoussResearch/hermes-agent/issues/156161) Webapp 构建被 OOM 杀死但更新仍报成功（存在但未列出 fix PR）
- [#175821](https://github.com/NoussResearch/hermes-agent/issues/175821) Linux 后台 `&` 进程在 pipe 关闭后停止应答
- [#125273](https://github.com/NoussResearch/hermes-agent/issues/125273) DeepSeek reasoning token 双倍写入 state.db（存储膨胀）

**P3 / 长尾**
- [#160199](https://github.com/NoussResearch/hermes-agent/issues/160199) checkout 在 `~/.hermes` 内时测试失败

## 6. 功能请求与路线图信号

- **Ctrl+K 命令面板可搜索执行所有快捷键动作**：[Issue #174635](https://github.com/NoussResearch/hermes-agent/issues/174635) ↔ **[PR #176087](https://github.com/NoussResearch/hermes-agent/pull/176087)** 已实现（标注 Fixes #174635），大概率随下个版本落地。
- **Routine 依赖编排**（完成后/失败后触发）：[PR #176075](https://github.com/NoussResearch/hermes-agent/pull/176075)，自动化能力扩展信号明确。
- **reasoning-effort 按模型过滤**（#114029）：讨论充分但未见对应 PR，处于规划信号阶段。
- **`kanban_attach` 本地路径**：[PR #134829](https://github.com/NoussResearch/hermes-agent/pull/134829) 已就绪待合并。
- **Microsoft Agent 365 官方可选 skill**（[#20133](https://github.com/NoussResearch/hermes-agent/issues/20133)）：生态扩展提案，尚在征集意见。
- **锁定远程 Mac 的指定窗口截屏**（[PR #176035](https://github.com/NoussResearch/hermes-agent/pull/176035)）：computer-use 技能增强。

## 7. 用户反馈摘要

- **自托管 + 移动端组合是高频场景**：Android/iPad 用户集中反馈启动慢（#151438 全量重拉 30–60 秒）、假更新徽标（#147500）、watchdog 崩溃（#164734），移动端质量是满意度主要拖累项。
- **多 profile 自托管用户**遭遇升级回归（#174894、#161409），对 `hermes update` 的可靠性信任受损；#156161 的“更新成功但实际失败"进一步加剧这一担忧。
- **Desktop 体验整体获得正面迭代反馈**，但会话状态类 bug（焦点 hover、todo 消失、revision 失效）反复出现，说明会话生命周期是薄弱环节。
- **安全敏感用户**明确质疑 smart 审批模式与 A2A 审批投递路径（#164769、#98488），要求更清晰的默认值与文档。
- 社区贡献者（含插件作者、skill 提案者）参与度高，多个 PR 带 `ci-reviewed` 标签走维护者加固流程，协作模式健康。

## 8. 待处理积压

- **关闭速度严重落后**：24 小时 492 新活跃 vs 8 关闭，大量长期 P1/P2 Issue（如 #98488 自 2026-08-30、#114029 自 2026-09-17 仍在更新）持续滚动未收敛，建议增派评审/分诊力量。
- **410 条待合并 PR 积压**，其中含针对开放 Issue 的关键修复：#134829（对应 #77216，已等待 2 个多月）、#151472 / #154233（kanban_schedule 未列 core tools，存在重复 PR 待合并）、#162236（审批拒绝未记录，安全相关）、#127473（webhook 事件路由，risk-message-delivery）。
- **`needs-decision` 标签 Issue #98488** 需维护者架构决策，阻塞 A2A 审批路径修复方向。
- 建议 sweeper 标签体系（risk-session-state / risk-message-delivery / risk-compatibility）下的 Issue 优先纳入分批修复计划。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*