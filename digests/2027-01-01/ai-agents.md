# OpenClaw 生态日报 2027-01-01

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2027-01-01 01:22 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2027-01-01

## 1. 今日速览

OpenClaw 在跨年之日保持高强度活跃：过去 24 小时 Issues 更新 500 条（新开/活跃 298，关闭 202），PR 更新 500 条（待合并 357，已合并/关闭 143），并发布 3 个新版本。Issue 关闭率约 40%，显示维护方处理能力强劲，但 357 个待合并 PR 的积压表明评审吞吐仍是瓶颈。今日社区讨论焦点集中在 Gateway 可用性（更新停机、进程清理）与消息交付可靠性（A2A 答案丢失、Claude 回答被隐藏为 "thinking"）。整体健康度：活跃度 ⭐⭐⭐⭐⭐，积压压力 ⚠️ 中高。

## 2. 版本发布

**v2026.12.25**（[链接](https://github.com/openclaw/openclaw/releases/tag/v2026.12.25)）
- 已完成的答案在交付期间遭遇 Gateway 重启、或 CLI 回复后摘要失败时，现在可以存活（#235422、#235367，关联 #235316）。感谢 @daniel-lxs、@stealthybear、@obviyus。
- Codex 等待已在进行的摘要，不再重发消息。

**v2026.12.24**
- 升级失败时，回滚保留聊天记录并恢复 `HEARTBEAT.md`（#230670、#214099，关联 #230341）。
- Knowledge 页面所有者可对比保存的版本并恢复更早的标题与正文。

**v2026.11.36（extended-stable / LTS 等价）**
- Gateway-only 稳定通道：2026 年 11 月底版本 + 关键安全更新、可靠性/性能修复及新模型支持。

迁移注意：v2026.12.24 的回滚行为变更对升级失败场景是重要保障；无公开破坏性变更，但建议自托管用户关注下文 #181662 提到的更新停机时间问题。

## 3. 项目进展

今日合并/关闭 143 个 PR，代表性方向：

- **消息交付可靠性**：#236387（已关闭）修复本地模型把 JSON 工具调用文本当作最终回复的问题——Control UI 现在会像 CLI 一样请求原生调用并警告。
- **CLI 一致性清理**：#232930（已关闭）使 `telemetry on/off` 遵循 `--json`，延续近期一系列 `--json` 支持补齐（#232403、#232847、#232333 均已合并）。
- **备份体验**：#234516（已关闭）修复归档缺失时 `backup restore` 给出误导性的 verify 提示。
- **状态报告修复**：#232851（已关闭）修复 worker 内存压力 `floorUsageExceeded` 标志被锁死、RSS 回落后仍报超限的问题。
- **等待评审的实质进展**：#236792（P1，安全）修复 Claude CLI 聊天中 `/btw` 使用未选中 API key 可能产生计费的问题，已标记 "ready for maintainer look"；#237161（XL）防止共享设备上登录确认前闪现已保存聊天。

整体看，项目在交付链路、CLI 体验、安全边界三条线上稳步推进，但多个 XL 级 PR（#234215、#237834、#215616、#235498）仍处于 "waiting on author"，大改动合并速度偏慢。

## 4. 社区热点

| Issue | 评论 | 核心诉求 |
|---|---|---|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) npm update 使 Gateway 停机 ~19 分钟且随版本增长 | 34 | 自托管用户对**更新可用性**的强烈不满，停机窗口持续扩大是核心痛点 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载在主线程同步复制全量依赖（2.5–11.7s 卡顿） | 27 | P1 性能回归，agent 运行期间被插件 registry 阻塞 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) 委托 ACP 运行无 token/成本归因（父 $0.04 vs 子 $14.14） | 23 | 成本可观测性缺失，多 agent 场景费用无法审计 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) Cron 任务无终止条件（--until / --max-runs 缺失） | 22 | 调度器缺少基本生命周期控制，等待产品决策 |
| [#160494](https://github.com/openclaw/openclaw/issues/160494) 绑定持久会话的 cron 运行在会话轮换时被反复拒绝 | 20 | 调度与会话管理的交互缺陷，消息丢失风险 |
| [#161158](https://github.com/openclaw/openclaw/issues/161158)（已关闭）`gateway restart` 成功却报失败且 exit 0 | 19 | 60s 硬编码就绪预算与真实冷启动不匹配，影响自动化脚本判断 |

热点议题画像清晰：**自托管运维（更新/重启/停机）** 与 **调度器健壮性** 是社区最持久的痛点，且多为 "needs-maintainer-review / needs-product-decision" 状态。

## 5. Bug 与稳定性

**P1 级（严重）**
- [#232621](https://github.com/openclaw/openclaw/issues/232621)：A2A 任务中 agent 通过 `sessions_yield` 等待后台命令时**丢失最终答案**（message-loss），已有 linked PR open。
- [#219387](https://github.com/openclaw/openclaw/issues/219387)：2026.12.10 lean profile 下，后台 usage-refresh 失败替换共享 worker host，导致无关回合报 "database connection was lost"——回归问题，等待 live repro。
- [#211588](https://github.com/openclaw/openclaw/issues/211588)：插件加载主线程卡顿（见上），无 fix PR。
- [#162636](https://github.com/openclaw/openclaw/issues/162636)：Gateway 每次停止/重启都撞上 ~325s 关闭死线，spawn-broker worker 不退出，最终 SIGKILL。

**P2 级（值得关注）**
- [#219387 相关] [#213066](https://github.com/openclaw/openclaw/issues/213066)（已关闭，P1）：嵌套 Gateway 启动失败时会**禁用父 Gateway 的 LaunchAgent**，linked PR open。
- [#232509](https://github.com/openclaw/openclaw/issues/232509)：Claude Code runtime 中 Claude 工作期间的回答被隐藏为 "thinking"，任何渠道都看不到。
- [#209573](https://github.com/openclaw/openclaw/issues/209573)：长会话累积 7.9 万 transcript 事件，每回合全量水合，`/new` 无法削减。
- [#223795](https://github.com/openclaw/openclaw/issues/223795)：技能发现对多 GB 文件做 SHA-256，阻塞 `skills.status` 与隔离 cron 启动 12 分钟以上。
- [#236365](https://github.com/openclaw/openclaw/issues/236365)：私有 GitHub worktree blob 水合失败，标记 needs-security-review。
- [#205353](https://github.com/openclaw/openclaw/issues/205353)：Ollama embedding 静默截断输入，向量可能缺失尾部内容，linked PR open。

**修复进展**：#238081、#238090（今日新开 PR）针对崩溃后重启拒绝代发消息/插件检查场景的恢复问题，响应速度良好。

## 6. 功能请求与路线图信号

- **[#183094](https://github.com/openclaw/openclaw/issues/183094)**：加速 `backup create --verify`（16GB 归档需 25 分钟且 PostgreSQL 安装全程停机）——等待维护者评审，影响自托管运维路线。
- **[#167341](https://github.com/openclaw/openclaw/issues/167341)**：允许运维者自定义模型请求失败的用户面文案（billing/rate_limit/auth 等分类），利于品牌化与本地化。
- **[#130247](https://github.com/openclaw/openclaw/issues/130247)**：Cron 终止条件（--until / --max-runs / 累计运行计数）——多次被提及，是最可能进入下一版本的功能之一。
- **[#197878](https://github.com/openclaw/openclaw/issues/197878)（已关闭）**：Control UI 前后会话快捷键（Cmd+[ / Cmd+]），已有实现动向。
- **[#238080](https://github.com/openclaw/openclaw/pull/238080)**（PR）：使用量页面支持按模型/provider 对比 token，暗示用量分析是下一迭代重点。
- **信号判断**：结合 v2026.12.24/25 的发布重点（交付可靠性、回滚保护、Knowledge 版本对比），下一版本大概率继续围绕**交付链路健壮性与升级可用性**收敛。

## 7. 用户反馈摘要

- **自托管运维者**（#181662、#162636、#183094）：对更新/重启停机时间极度敏感，"downtime grows each release" 是情绪最强的表述；PostgreSQL 用户抱怨备份验证期间 Gateway 完全不可用。
- **多 agent/成本敏感用户**（#130257）：子运行 $14 vs 父回合 $0.04 的归因缺口使得真实用户无法做预算控制，诉求是可审计的 token/成本账本。
- **消息渠道用户**（#232509、#232621、#188218）：跨 Telegram/Discord/Web 的消息丢失/重复/隐藏问题反复出现，交付确定性是满意度的主要拖累。
- **正面信号**：错误分类文案（#167341 中承认 "big improvement over leaking raw provider text"）、回滚保护聊天记录（v2026.12.24）、extended-stable 通道的推出，均获社区认可；多名贡献者（@daniel-lxs、@stealthybear、@obviyus、@wangmiao0668000666 等）高频产出修复，社区贡献生态健康。

## 8. 待处理积压

**长期未决、需要维护者关注：**
- [#181662](https://github.com/openclaw/openclaw/issues/181662)（10 月开，34 评论，P2，crash-loop）：更新停机问题——**评论区最热且无 fix PR**，建议优先。
- [#130257](https://github.com/openclaw/openclaw/issues/130257) / [#130247](https://github.com/openclaw/openclaw/issues/130247)（8 月开，bulk-filed，均在等待 maintainer/product-decision）：成本归因与 cron 终止条件，积压 4 个月以上。
- [#167341](https://github.com/openclaw/openclaw/issues/167341)、[#184798](https://github.com/openclaw/openclaw/issues/184798)、[#209573](https://github.com/openclaw/openclaw/issues/209573)：均标记 ⏳ waiting on maintainer，其中 #209573 的会话膨胀问题会随使用时长持续恶化。
- **PR 积压**：#215616（共享沙箱工作区隔离，P1 安全，12 月 8 日开，XL）、#234215（沙箱子进程可停止性，XL）、#237834（Gemini fork 工具结果保留，XL）长期 "waiting on author"，建议维护者推动作者补 proof 或拆分以加快合并。
- **文档债**：[#180255](https://github.com/openclaw/openclaw/issues/180255) v2026.10.5 发布证据 404，小问题但影响发布可信度。

---
*数据来源：GitHub API（Issues/PR/Releases），统计窗口 2026-12-31 ~ 2027-01-01。*

---

## 横向生态对比

# 个人 AI 助手/智能体开源生态横向对比分析报告
**数据窗口：2026-12-31 ~ 2027-01-01 | 样本：OpenClaw、Hermes Agent**

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态已进入**高吞吐、高频发布的成熟竞争阶段**——两个头部项目单日 Issue/PR 更新均触达 500 条量级（即 GitHub API 上限，实际活动可能更高），Canary/每日发布成为常态。生态焦点已从“功能可用性”转向**可靠性与运维性**：消息交付确定性、升级停机、回滚安全、成本可观测性构成社区最持久的痛点集群。多 agent 协作（A2A、Kanban、子任务成本归因）与桌面端体验（重构回归债）是两条最明显的行业演进主线。同时生态呈多平台长尾化——Telegram/Discord/飞书/微信/Signal/OBS 等接入层持续扩张，CJK 与 i18n 细节问题开始系统性地进入修复主线。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开/活跃 298，关闭 202） | 500（新开/活跃 328，关闭 172） |
| Issue 关闭率 | ~40% | ~34.4% |
| PR 更新（24h） | 500（待合并 357，合并/关闭 143） | 500（待合并 304，合并/关闭 196） |
| PR 积压/合并比 | 357/143 ≈ 2.5:1（积压压力中高） | 304/196 ≈ 1.55:1（吞吐较均衡） |
| Release | 3 个（v2026.12.24/25 + extended-stable 通道） | 1 个（canary 高频渠道） |
| 发布策略 | 日历版本 + LTS 等价通道 | canary 高频 + stable（v1.1.1）双轨 |
| 活跃度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 核心风险 | PR 评审瓶颈、更新停机、消息丢失 | Desktop 重构回归、Windows 稳定性 |
| 健康度结论 | 维护能力强但积压压力大 | 高吞吐且响应快，质量债集中在桌面端 |

**关键差异**：OpenClaw 关闭率更高（40% vs 34.4%）但 PR 合并吞吐明显偏低（143 vs 196），评审是瓶颈；Hermes 合并吞吐更健康，但新开 Issue 更多（328 vs 298），说明其回归问题仍在持续产生新的反馈流。

---

## 3. OpenClaw 在生态中的定位

**优势：**
- **运维成熟度领先**：是唯一提供 extended-stable/LTS 等价通道的项目（v2026.11.36），升级失败回滚保留聊天记录与 `HEARTBEAT.md`（v2026.12.24）体现对自托管生产用户的深度承诺——Hermes 尚处于 canary 主导阶段。
- **交付可靠性工程纵深**：Gateway 重启期间答案存活、摘要失败容错（#235422/#235367）属于消息交付链路的基础设施级加固，同类问题在 Hermes 中仍表现为“回复重复渲染”（#127621）。
- **社区贡献者生态更厚**：多名高频贡献者（@daniel-lxs、@stealthybear 等）形成稳定修复流。

**短板：**
- 更新停机随版本增长（#181662，34 评论、10 月至今无 fix PR），是同类中情绪最强烈的运维投诉。
- XL 级安全 PR（#215616 沙箱隔离、#234215）长期 waiting-on-author，安全边界收敛慢。
- 多 agent 成本归因（#130257，$0.04 vs $14.14）拖了 4 个月以上。

**技术路线差异**：OpenClaw 走“Gateway 为核心的自托管服务化”路线（CLI/Control UI/调度器/备份/多渠道网关），Hermes 走“Desktop/Web/CLI 多前端 + 插件目录 + 技能自进化”的产品化路线，更接近消费级个人助手。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **消息交付确定性** | #232621 A2A 丢失最终答案、#232509 Claude 回答隐藏为 "thinking"、#160494 cron 消息被拒 | #127621 桌面回复重复渲染、#145249 超窗转录 400 | 双方均存在“丢/重”两端问题，是智能体产品的第一痛点 |
| **跨组件会话一致性** | Gateway/CLI 渠道间答案存活 | #59224 /resume 跨启动器不可见、#127684 长会话切换阻塞 | 跨 CLI/Desktop/Web 的会话连续性是共性诉求 |
| **A2A/多 agent 超时与归因** | #130257 成本归因缺失、#232621 | #78007 客户端 120s < 服务端 300s 超时错配 | 多机/父子 agent 场景的完成性与可审计性 |
| **更新安全** | #181662 停机 19 分钟、#230670 升级失败回滚 | #157230 更新丢弃本地补丁、#33314 更新后漂移检查 | 升级路径的停机、数据保留、配置漂移 |
| **i18n/非 ASCII** | —（未见显著议题） | #181220 韩文 `\uXXXX` token 浪费、#33512 韩语 UI | CJK 用户群规模化，Hermes 更领先 |
| **循环/长期任务生命周期** | #130247 cron 缺终止条件 | #181222 `/loop` 工具集提案 | 常驻 agent 的运行边界控制 |

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 自托管 Gateway 运维（备份/调度/多渠道路由）、企业可控性 | 桌面产品体验、插件/技能生态（技能自进化、obs-rust、移动自动化）、多消息平台（飞书/微信/Signal） |
| 目标用户 | 自托管运维者、对停机与成本敏感的团队 | 消费级/Pro 用户、笔记本用户、CJK 用户群、插件开发者 |
| 架构核心 | 服务化 Gateway + worker（spawn-broker、沙箱、LaunchAgent） | 多前端（Desktop/Web/CLI）+ 网关 + Kanban 多 worker 编排 |
| 质量债分布 | 运维层（停机、325s 关闭死线、SIGKILL） | 前端层（Desktop 重构回归 #163051、Windows P1×2） |
| 生态扩张方式 | 核心功能收敛，社区贡献修复为主 | 插件目录快速接纳第三方（aimarketplace、Quran、BrowseAppsSource） |

---

## 6. 社区热度与成熟度

- **快速迭代期：Hermes Agent**——单日 196 PR 合并、canary 高频发布、插件生态快速膨胀，典型成长期特征；代价是 Desktop 重构回归追踪器（#163051，31 评论持续滚增）与 3 个月未解的测试套件失败（#129455）这类成长债。
- **质量巩固期：OpenClaw**——发布节奏放缓为日历版本 + stable 通道，重点转向可靠性（答案存活、回滚保护）、CLI 一致性（`--json` 系列补齐）、安全边界（needs-security-review 流程存在）；但 357 个待合并 PR 显示巩固期吞吐承压。
- **共同的中期风险**：双方均存在“被认可但停滞”积压（OpenClaw 的 #130247/#130257、Hermes 的 #34009 开放 7 个月+ needs-decision），维护者裁决带宽是共性瓶颈。

---

## 7. 值得关注的趋势信号

1. **“可靠性即新功能”**：两项目近期发布/合并重心均从能力扩张转向交付确定性、升级安全、回滚保护——智能体产品的竞争前沿正从“能做什么”转向“承诺必达”。对开发者的启示：消息交付链路的幂等与存活机制应作为一等公民设计。
2. **多 agent 成本审计将成标配**：OpenClaw #130257 的 $0.04 vs $14.14 归因缺口是预演；随着 A2A/Kanban 编排普及，token/成本账本将是企业采用的前提条件。
3. **常驻任务的边界控制**（cron 终止条件、`/loop`、sleep 后 turn lease 恢复）：长时间自主运行的“生命周期治理”是下一波产品决策热点。
4. **长会话内存工程**：OpenClaw #209573（7.9 万 transcript 事件全量水合）与 Hermes #127684 属同构问题——会话历史压缩/投影的工程化决定产品可用的时长上限。
5. **CJK/i18n 与非 ASCII token 效率**：Hermes 已系统处理，OpenClaw 尚无明显动作，是差异化机会窗口。
6. **对贡献者基础设施的投资回报**：Hermes #129455（默认安装测试失败拖 3 个月、阻塞外部贡献）是警示——在 500 条/日的反馈量级下，测试与贡献者体验就是社区吞吐的上限。

---
*结论：两个项目同为生态头部、活跃度同级，但处于不同生命周期相位——OpenClaw 以运维成熟度和交付可靠性见长（适合自托管/团队），Hermes 以产品体验和生态扩张见长（适合消费级/Pro 用户）。选型应按部署形态与平台匹配；竞争层面，OpenClaw 最紧迫的补课项是更新停机与 PR 评审吞吐，Hermes 则是 Desktop 回归债与 Windows 稳定性。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2027-01-01

## 1. 今日速览

Hermes Agent 迎来了 2027 年的第一天，社区活跃度维持在非常高的水平：过去 24 小时内 Issues 更新达 500 条（新开/活跃 328，关闭 172），PR 更新 500 条（待合并 304，已合并/关闭 196），Issue 关闭率约 34.4%，显示维护团队处理速度跟得上涌入的反馈。今日发布了 1 个新版本 canary `canary.20261231T064742Z-v1.1.2`，持续高频迭代。整体看，项目处于健康、高速演进阶段，但 Desktop 重构后的回归问题与 Windows 平台稳定性仍是主要短板。

## 2. 版本发布

**[canary.20261231T064742Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases)**（发布于 2026-12-31）

- 定位：v1.1.2 canary 预发布，提供 macOS Apple Silicon 的 Desktop DMG 下载等产物。
- 属于高频 canary 渠道发布，未见明确的破坏性变更说明；建议生产环境用户留在 stable（v1.1.1）渠道，Desktop 用户可关注此版本是否修复近期报告的重构回归（见 #163051）。

## 3. 项目进展

今日 PR 活动密集（196 个合并/关闭），代表性方向：

- **Web/桌面体验一致性**：[#181228](https://github.com/NousResearch/hermes-agent/pull/181228)（Webapp 保留远程 agent 名称、Bot Mode 标题与布局）、[#176043](https://github.com/NousResearch/hermes-agent/pull/176043)（Web 会话列表只展示对话，隐藏一次性/看板/工具运行，修复 #172287）。
- **浏览器工具链修复**：[#181090](https://github.com/NousResearch/hermes-agent/pull/181090) 修复 CDP supervisor 从配置端点附着（vault 填充、frame_id、对话框）；[#181215](https://github.com/NousResearch/hermes-agent/pull/181215) 修复预览 tab 关闭后 console 历史内存泄漏。
- **生态扩展**：插件目录新增 aimarketplace 模型 provider（[#181226](https://github.com/NousResearch/hermes-agent/pull/181226)）、obs-rust OBS 控制插件（[#180853](https://github.com/NousResearch/hermes-agent/pull/180853)）、Quran Desktop 插件（[#179379](https://github.com/NousResearch/hermes-agent/pull/179379)）、BrowseAppsSource 移动端自动化技能源（[#181224](https://github.com/NousResearch/hermes-agent/pull/181224)）。
- **已关闭的重要工作**：Hermes Mail 原生零-Portal UI（[#180809](https://github.com/NousResearch/hermes-agent/pull/180809)）被关闭，方向需关注后续是否重启；网关压缩状态本地投影修复（[#177903](https://github.com/NousResearch/hermes-agent/pull/177903)，closed）。
- **新工具提案**：`/loop` 工具集提案 [#181222](https://github.com/NousResearch/hermes-agent/pull/181222)（grace/delay/again/保存循环文件）。

整体评估：项目在 Web/Desktop 一致性、浏览器工具、插件生态三条线均有实质推进，单日节奏相当于一个中型团队一周的产出。

## 4. 社区热点

| 议题 | 热度 | 焦点 |
|---|---|---|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) Desktop 重构回归追踪器 | 31 评论 | 自 #152168 默认启用新界面后系统性 bug/UX 回归，用户要求逐项核对并修复，是当前最核心的社区情绪来源 |
| [#129455](https://github.com/NousResearch/hermes-agent/issues/129455) 测试套件在默认安装上大面积失败 | 31 评论 | import-time PM activation 触发 home_io_guard，影响所有默认路径安装的贡献者，属于工程基础设施层面的紧迫问题 |
| [#127621](https://github.com/NousResearch/hermes-agent/issues/127621) 桌面回复重复渲染 | 16 评论 / 10 👍 | 会话状态/流式传输层重复投递，用户验证非模型重复生成 |
| [#136931](https://github.com/NousResearch/hermes-agent/issues/136931)（已关闭）技能自改进质量 | 16 评论 | 社区认可自主技能进化特性，但要求区分"持久经验 vs 一次性补丁" |
| [#59224](https://github.com/NousResearch/hermes-agent/issues/59224) CLI /resume 隐藏其他来源会话 | 13 评论 | 跨启动器（Desktop/WebUI）会话不可见，影响老用户工作流 |
| [#78007](https://github.com/NousResearch/hermes-agent/issues/78007) A2A 长任务永远无法完成 | 11 评论 | 客户端 120s 超时 < 服务端 300s 回复窗口，多机部署用户强诉求 |

诉求画像：**桌面重构回归**与**跨组件会话/超时一致性**是当前两大痛点集群。

## 5. Bug 与稳定性（按严重程度）

**P1**
- [#176291](https://github.com/NousResearch/hermes-agent/issues/176291) Windows Store v1.1.1：`message_agent` 回复通知 exit 126 失败 — P1，已 code-confirmed，尚无明确 fix PR 引用。
- [#143422](https://github.com/NousResearch/hermes-agent/issues/143422) Windows Kanban managed worker 导入 numpy 死锁，所有卡片超时 — 功能完全不可用级。

**P2**
- [#127621](https://github.com/NousResearch/hermes-agent/issues/127621) 桌面回复重复渲染（sweeper 已确认、部分修复）。
- [#144503](https://github.com/NousResearch/hermes-agent/issues/144503) macOS 主机睡眠导致 turn lease 过期、硬中断 — 严重影响笔记本用户。
- [#157230](https://github.com/NousResearch/hermes-agent/issues/157230) `hermes update` 无提示丢弃本地已提交补丁 — 有数据损失风险，暂无 fix PR。
- [#145249](https://github.com/NousResearch/hermes-agent/issues/145249) 压缩进行中发送超窗口完整转录（HTTP 400），部分修复。
- [#122413](https://github.com/NousResearch/hermes-agent/issues/122413) 桌面空闲 CPU ~0.8 核残留（macOS M5）。
- [#127684](https://github.com/NousResearch/hermes-agent/issues/127684) 切换长会话首屏阻塞数秒，随运行时间恶化。
- [#32337](https://github.com/NousResearch/hermes-agent/issues/32337) signal-cli-rest-api 健康检查 404，需决策。

**P3 值得关注**
- [#176236](https://github.com/NousResearch/hermes-agent/issues/176236) Android 应用不支持系统 keystore，自托管 HTTPS 用户无法登录。
- [#118453](https://github.com/NousResearch/hermes-agent/issues/118453) `/model` 列出不可用模型（xAI Grok 4.7）。
- [#70881](https://github.com/NousResearch/hermes-agent/issues/70881) 未配置 MCP 时无限重试告警刷日志。

已关闭的修复包括飞书 `receive_id_type` 投递失败（[#78975](https://github.com/NousResearch/hermes-agent/issues/78975)、[#81169](https://github.com/NousResearch/hermes-agent/issues/81169)）、Ollama tools 数组缺失（[#32660](https://github.com/NousResearch/hermes-agent/issues/32660)）、WeChat Silk 语音 STT（[#32196](https://github.com/NousResearch/hermes-agent/issues/32196)）等，说明消息平台适配层在持续清账。

## 6. 功能请求与路线图信号

- **Kanban 验证工作流门控**（[#34009](https://github.com/NousResearch/hermes-agent/pull/34009)，priority-1、destination-core）：长期开放但 sweeper 已确认核心定位，若合并将显著增强多 agent 协作可信度——最有可能进入下个大版本。
- **`/loop` 工具集**（[#181222](https://github.com/NousResearch/hermes-agent/pull/181222)）与 **BrowseApps 移动自动化技能源**（[#181224](https://github.com/NousResearch/hermes-agent/pull/181224)）：均为今日新提案，反映“持续循环任务 + 手机自动化”方向。
- **项目级 memory 过滤**（[#33638](https://github.com/NousResearch/hermes-agent/issues/33638)，destination-core）与**更新后 skill/profile 漂移检查**（[#33314](https://github.com/NousResearch/hermes-agent/issues/33314)）：均已被 sweeper 标记 destination-core/value-medium，具备纳入 roadmap 的信号。
- **韩语 UI 支持**（[#33512](https://github.com/NousResearch/hermes-agent/issues/33512)，value-high）与今日非 ASCII 序列化修复 PR [#181220](https://github.com/NousResearch/hermes-agent/pull/181220)（韩文 `\uXXXX` token 浪费）形成呼应，i18n 是明显趋势。

## 7. 用户反馈摘要

- **满意点**：技能自主进化能力被认为是最佳特性之一（#136931）；插件目录快速接纳社区提交（Quran、obs-rust 等）获得投稿者好评。
- **痛点**：① Desktop 新界面默认启用后回归密集，部分用户希望回退到 classic shell；② 笔记本用户受睡眠中断 turn（#144503）和空闲 CPU 消耗（#122413）困扰；③ 自托管/本地模型用户遇到信任链（#176236）、自定义 provider 超时配置被忽略（[#34001](https://github.com/NousResearch/hermes-agent/issues/34001)）等边缘配置问题；④ 多机 A2A 用户对长任务不可完成感到沮丧（#78007）；⑤ CJK 用户持续反馈 i18n 与非 ASCII 处理细节（#181220、#181227）。
- **典型场景**：跨 CLI/Desktop/WebUI 的会话连续性、飞书/微信/Signal/Line 多平台网关、Kanban 多 worker 编排、Ollama 本地模型——用户群分布广泛，长尾配置问题占比高。

## 8. 待处理积压

- [#163051](https://github.com/NousResearch/hermes-agent/issues/163051)（12-02 创建，31 评论）：Desktop 回归追踪器仍在滚动新增，建议优先投入。
- [#129455](https://github.com/NousResearch/hermes-agent/issues/129455)（09-30）：默认安装测试失败，阻塞外部贡献，已拖 3 个月。
- [#34009](https://github.com/NousResearch/hermesResearch/hermes-agent/pull/34009)（05-28，priority-1）：Kanban 门控 PR 开放 7 个月+，needs-decision，需要维护者裁决。
- [#33638](https://github.com/NousResearch/hermes-agent/issues/33638)、[#33314](https://github.com/NousResearch/hermes-agent/issues/33314)、[#33512](https://github.com/NousResearch/hermes-agent/issues/33512)（均为 5 月底创建）：destination-core 标记已久但无落地 PR，属“被认可但停滞”类。
- [#127621](https://github.com/NousResearch/hermes-agent/issues/127621)：10 👍 的高影响 bug，标记 partial 修复，建议确认残余场景是否收敛。
- [#157230](https://github.com/NoussResearch/hermes-agent/issues/157230)（11-18）：本地补丁被更新丢弃，涉及用户数据安全，应尽快给出迁移文档或 re-apply 机制。

**健康度结论**：高吞吐、高响应、多平台生态快速扩张，核心风险集中在 Desktop 重构回归债务与 Windows 平台稳定性，建议近期将 #163051 追踪器与两个 P1 Windows bug 列为优先修复项。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*