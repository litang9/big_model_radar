# OpenClaw 生态日报 2026-12-20

> Issues: 397 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-19 22:59 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报（2026-12-20）

## 1. 今日速览

OpenClaw 昨日保持高活跃度：397 条 Issue 更新（新开/活跃 273，关闭 124）、500 条 PR 更新（待合并 275，合并/关闭 225），并发布 2 个新版本（v2026.12.16 稳定版 + v2026.12.18-beta.2）。社区贡献焦点集中在性能优化（长会话读取、SQLite 写扫描）与升级/更新链路稳定性上，后者已成为近期最高频的 Bug 来源。整体看项目处于“高速迭代 + 长尾稳定性债务累积”并存状态，P0 级问题今日新增 3 个，值得维护者警惕。

## 2. 版本发布

### v2026.12.18-beta.2（[Release](https://github.com/openclaw/openclaw/releases)）
- 新增 Gemini Helium 模型支持（`google/gemini-helium`）：可通过 Google API key 或 Google AI Ultra 计划使用，thinking 等级从 `minimal` 到 `xhigh`（#227424，感谢 @obviyus）。
- 识别 NemoChonk Nano / Flash preview 及其 Mistral 5 命名。
- 迁移注意：beta 通道，生产环境不建议直接启用。

### v2026.12.16（稳定版）
- 规模：288 commits · 239 PRs · 66 位贡献者，体量较大的一个稳定版本。
- 完整变更见[官方 Release Notes](https://docs.openclaw.ai/releases/20)。
- 注意：v2026.12.16 发布当日即出现 macOS App WKWebView 缓存相关的升级后问题（见第 5 节 #228040），升级前建议查阅已知问题。

## 3. 项目进展

今日 PR 活动质量较高，多条高价值修复已进入“ready for maintainer look”状态：

- **性能优化持续落地**：
  - [#228279](https://github.com/openclaw/openclaw/pull/228279)：会话字节统计时跳过冗余事件读取，减少数千次表查询（对应 #185111 长会话题材）。
  - [#228383](https://github.com/openclaw/openclaw/pull/228383)：SQLite 准入注册表避免 O(N) 全量写范围扫描。
  - [#228192](https://github.com/openclaw/openclaw/pull/228192)：修复长聊天 Files 面板每次重开都重建文件列表的问题（>512KiB 缓存失效场景）。
  - [#228379](https://github.com/openclaw/openclaw/pull/228379)：Update 页面无更新时的状态轮询提速。
- **功能演进**：
  - [#227655](https://github.com/openclaw/openclaw/pull/227655)：新增原生 Mistral Vibe 聊天运行时（`@openclaw/vibe`），支持运行中纠偏，替代每次回复重启的旧路径——配合 beta.2 中 NemoChonk/Mistral 支持，Mistral 生态集成明显加速。
  - [#228320](https://github.com/openclaw/openclaw/pull/228320)：Control UI 新建会话时可用 `/devices` 选择 SSH 机器，修复了“看起来像移动工作区实际不是”的混淆。
  - [#228382](https://github.com/openclaw/openclaw/pull/228382)：Gemini 聊天支持直接发送录音（配合 Gemini 音频能力）。
  - [#227719](https://github.com/openclaw/openclaw/pull/227719)：允许用户隐藏助手执行过程文本，只看最终答案（已等待 maintainer 合并）。
- **测试/工程化**：[#218040](https://github.com/openclaw/openclaw/pull/218040)（Vitest 5.1.2 升级）、[#228381](https://github.com/openclaw/openclaw/pull/228381)、[#228388](https://github.com/openclaw/openclaw/pull/228388) 等持续加固测试基础设施。

整体推进幅度可观：一日内 225 条 PR 合并/关闭，涉及网关性能、多模型接入、UI 体验三个主线的实质性前进。

## 4. 社区热点

| Issue | 讨论热度 | 核心诉求 |
|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111)（P1，33 评论） | 🔥 最高 | 23 万事件的 Telegram 长会话每次快照读取 19–25 秒——大上下文会话性能是重度用户最强痛点，今日已有修复 PR #228279 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662)（P2，26 评论） | 高 | npm 更新期间 Gateway 停机约 19 分钟且逐版本恶化，自托管运维用户对更新链路可靠性不满 |
| [#209231](https://github.com/openclaw/openclaw/issues/209231)（24 评论） | 高 | 文档站从 main 构建无版本标注，用户读到与自己安装版本不符的行为——文档版本化诉求强烈 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588)（P1，14 评论） | 中高 | 插件加载在主线程同步复制全部依赖闭包（2.5–11.7 秒卡顿），插件系统架构瓶颈 |
| [#212013](https://github.com/openclaw/openclaw/issues/212013)（10 评论） | 中 | `systemAgent` 职责耦合（Gateway 维护 + 未归属流量兜底），运维配置粒度需求 |

## 5. Bug 与稳定性（按严重程度）

**P0 / Release Blocker：**
- [#228040](https://github.com/openclaw/openclaw/issues/228040)：macOS App 在 Gateway 升级到 2026.12.16 后 Reload 无法清除陈旧 WKWebView 缓存（"Importing a module script failed"）。**无 fix PR。**
- [#213783](https://github.com/openclaw/openclaw/issues/213783)：Windows 上 "Sign in with ChatGPT" 重新授权失败 `invalid_authorize_client`。**无 fix PR。**
- [#159660](https://github.com/openclaw/openclaw/issues/159660)（P0 Feature）：Control UI 缺少自助浏览器引导配对路径。**无 fix PR。**

**P1：**
- [#185111](https://github.com/openclaw/openclaw/issues/185111)：长会话上下文读取全量扫描。✅ 有相关 PR #228279。
- [#211588](https://github.com/openclaw/openclaw/issues/211588)：插件加载主线程卡顿。❌ 无 fix PR。
- [#227551](https://github.com/openclaw/openclaw/issues/227551)：**回归**——2026.12.15 中 per-agent `tools.deny` 不再移除 MCP 工具（12.14 正常），安全影响，需关注。❌ 无 fix PR。
- [#214687](https://github.com/openclaw/openclaw/issues/214687)：`openclaw update` 重启后 Codex harness 线程锁死（"already has an active writer"），消息丢失。❌ 无 fix PR。
- [#227608](https://github.com/openclaw/openclaw/issues/227608)（已关闭）：`update recover` 拒绝恢复 macOS 符号链接布局的安装。

**P2（数据损失/状态损坏类）：**
- [#211218](https://github.com/openclaw/openclaw/issues/211218)：升级 2026.12.1 后 GitHub 发布失败（SQLite 缺列）。❌
- [#216984](https://github.com/openclaw/openclaw/issues/216984)：2026.12.3→12.6 升级回滚，"file is not a database (errcode 26)"。❌
- [#228218](https://github.com/openclaw/openclaw/issues/228218)：更新重启耗尽 325 秒关闭死线等待 prepared-models。❌
- [#228242](https://github.com/openclaw/openclaw/issues/228242)：长 turn 超过 60 秒插件 drain 预算后插件收敛欠账。✅ 有对应 PR #228378（今日提交）。
- [#228040 相关链路]：整体看，**升级/更新路径是本日 Bug 最大聚集区**（#181662、#198514、#216984、#228218、#227608、#214687 均属此类）。

## 6. 功能请求与路线图信号

- **Mistral 生态双线推进**：beta.2 的 NemoChonk 识别 + PR #227655 的原生 Vibe 运行时，Mistral 集成极可能在下一稳定版落地。
- **多模态语音**：[#209246](https://github.com/openclaw/openclaw/issues/209246)（语音笔记原始音频直达模型）已有今日 PR #228382 解决 Gemini 一侧；[#164965](https://github.com/openclaw/openclaw/issues/164965)（voice-call 语言设置）长期待决策。
- **展示体验**：#227719（隐藏过程文本）状态“waiting on maintainer”，有望纳入下版。
- **文档版本化**（#209231）与 **systemAgent 拆分**（#212013）均有大量 `needs-product-decision` 标签，等待产品侧定夺。
- **沙箱代理访问 skill_workshop**（[#91676](https://github.com/openclaw/openclaw/issues/91676)）已挂 `needs-security-review`，是少数推进较深的老 Feature。

## 7. 用户反馈摘要

**满意点**：
- 错误分类文案（billing/rate_limit 等）被认为远优于泄漏原始 provider 文本（#167341 中用户肯定了这一设计）。
- 发布节奏快、社区响应活跃，66 位贡献者参与 2026.12.16。

**痛点（按频率）**：
1. **升级即出事**：跨多个版本的用户报告升级后数据库 Schema、授权、网关停机问题（#211218、#216984、#213783、#181662）——自托管运维用户普遍执行“克隆生产环境预演升级”（如 #196210），说明社区已对升级缺乏信任。
2. **长会话性能**：超大上下文用户（Telegram 机器人、长期保留会话）持续受读取延迟折磨（#185111、#209249）。
3. **Provider prompt-cache 失效**：多个报告指向中途上下文维护重建历史导致缓存前缀作废（#209249、#217111），直接影响成本。
4. **回退降级体验**：Chat 中模型回退显示 "Reason: unknown"（#227504），信息透明度不足。
5. **国际化缺位**：语音通话仅 en-US（#164965）、英文错误文案不可定制（#167341）。

## 8. 待处理积压（维护者关注）

- **P1 长期无 fix PR**：[#211588](https://github.com/openclaw/openclaw/issues/211588)（插件主线程卡顿，12-03 起）、[#133296](https://github.com/openclaw/openclaw/issues/133296)（Secrets auth-profile 路由错误，安全相关，08-30 起）。
- **P0 安全类积压**：#159660（浏览器自助配对，09-27 起）。
- **stale 状态但有实际影响的**：[#150238](https://github.com/openclaw/openclaw/issues/150238)（Skill Workshop 超大会话无预算保护，09-16 起）、[#177989](https://github.com/openclaw/openclaw/issues/177989)（Kimi Code 回归，10-20 起）、[#196210](https://github.com/openclaw/openclaw/issues/196210)（doctor 挂死不退出）。
- **流程性障碍**：[#219073](https://github.com/openclaw/openclaw/issues/219073)——proof 政策要求 Telegram Test Server 凭据，fork 贡献者无法满足，正在抑制外部贡献；当前 PR 流高度依赖 `roboclaw-bot`/核心贡献者，需注意贡献者单一化风险。
- **PR 积压**：#227719、#228320、#228374、#228274 等多条已 "ready for maintainer look"，建议尽快批量评审，避免积压。

---
**健康度小结**：迭代速度优秀（贡献、版本节奏均处高位），但升级链路可靠性、长会话性能与缓存失效三大主题的 Bug 积压呈结构性特征，若不在近期版本中系统性处理，可能侵蚀自托管重度用户的信任。

---

## 横向生态对比

# 个人 AI 助手/智能体开源生态横向对比分析报告（2026-12-20）

## 1. 生态全景

个人 AI 助手/自主智能体开源生态当前处于高速迭代与产品化并行的阶段：项目普遍呈现“贡献量第一梯队 + 稳定性债务累积”的双重特征。用户群体正从早期尝鲜者转向日常重度使用者（尤其是自托管、多机部署用户），对升级可靠性、长会话性能、国际化等“产品化细节”的容忍度快速下降。插件生态成为项目外围贡献的主增长面（Hermes plugin-catalog 爆发式扩充、OpenClaw 沙箱访问 skill_workshop 讨论推进），模型接入侧则以多模型/多模态（Mistral、Gemini 音频）为主要竞赛点。两大头部项目 Issue 净流入均为正（OpenClaw +149/日、Hermes +271/日），社区涌入速度持续快于消化速度。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issues 更新（新开/活跃 / 关闭） | 397（273 / 124） | 423（347 / 76） |
| PR 更新（待合并 / 合并关闭） | 500（275 / 225） | 500（292 / 208） |
| Release | v2026.12.16 稳定版（288 commits · 239 PRs · 66 贡献者）+ v2026.12.18-beta.2 | canary.20261219T064340Z-v1.0.7 |
| Issue 关闭率 | ~31% | ~18% |
| 关键发布策略 | 稳定 + beta 双通道 | canary + ci-reviewed 快速验证通道 |
| 核心工作主线 | 性能优化（长会话/SQLite）、升级链路稳定性、Mistral/Gemini 多模态集成 | Desktop 重设计回归收敛（#163051）、移动端功能补齐、插件目录扩充 |
| 健康度评估 | 高迭代 + 结构性债务（升级链路 P0×3、P1×4 无 fix PR）；贡献者单一化风险（依赖 roboclaw-bot） | 活跃度更高但净流入压力更大；移动端语音链路两条关键缺口（#171167/#171166）；长期积压（#46082 内存泄漏自 6 月未修）；Rust 重写长期悬置 |

## 3. OpenClaw 在生态中的定位

**优势**：
- **模型接入广度与速度**：Gemini Helium（thinking 等级至 xhigh）、NemoChonk 系列、原生 Mistral Vibe 聊天运行时（运行中纠偏替代逐次重启），多模型集成节奏领先。
- **版本治理更成熟**：稳定版贡献规模可观（66 位贡献者/单版），稳定+beta 双通道优于 Hermes 的纯 canary 快速通道。
- **错误处理工程质量高**：结构化错误分类（billing/rate_limit）被用户公认优于泄漏原始 provider 文本。

**劣势**：
- **升级链路是系统性短板**：本日 Bug 最大聚集区（#181662 网关停机 19 分钟、#216984 数据库损坏、#213783 P0 授权失败等 6+ 条），社区被迫“克隆生产环境预演升级”，信任侵蚀明显。
- 安全相关积压：per-agent `tools.deny` 回归（#227551）、Secrets auth-profile（#133296）、浏览器自助配对 P0（#159660）。

**技术路线差异**：OpenClaw 走网关/网关性能+多模型接入路线（SQLite 准入注册表、Gateway 事件流量）；Hermes 走多端产品化路线（Desktop/macOS/移动 beta/浏览器终端）并向 17-crate 纯 Rust 重写演进以解决 GIL 饥饿与空闲 CPU 问题。社区规模两者同量级（PR 更新均达 500/日上限），OpenClaw 略偏核心贡献者集中，Hermes 外围插件贡献更分散繁荣，但 proof 凭据政策正在抑制 OpenClaw 的外部贡献。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 共同诉求 |
|---|---|---|---|
| **更新/升级零停机与可靠性** | #181662、#214687、#228218、#216984 | #125437（半安装无恢复）、#173291（隔离式 Webapp acceptor + fail-closed 守卫） | 更新是双项目最大 Bug 聚集区，零停机更新均列为架构级目标 |
| **长会话/大上下文性能** | #185111（23 万事件读取 19-25s，PR #228279 修复中）、#209249 | #155151（transcript 行重复污染记忆）、#170752（transcript 滚动） | 重度用户最强痛点，影响搜索、记忆与成本 |
| **多模态语音输入** | #228382（Gemini 录音直发）、#164965（voice-call 语言） | #171166（Android 语音不经 STT）、#171167（iOS GPT-Live 无接管） | 语音链路是双项目共同功能缺口，Hermes 缺口更严重 |
| **国际化** | #167341（错误文案不可定制）、#164965（仅 en-US） | #148341（移动端 17 语言缺位） | 国际用户（尤其中文）诉求一致且声量上升 |
| **插件/技能生态安全与治理** | #227551（tools.deny 安全回归）、#91676（沙箱访问 needs-security-review） | plugin-catalog 爆发式增长 | 插件繁荣与安全治理的张力同步放大 |
| **贡献流程与治理** | #219073（Telegram 凭据阻断 fork 贡献） | #7335（开放 issue 破千） | 社区规模扩张带来的治理压力 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多模型网关性能、Control UI 设备编排（SSH /devices）、模型回退/错误分类工程化 | 多端产品（Desktop 重设计、iOS/Android beta、浏览器终端）、Bot Chat 投递语义、gVisor 容器隔离 |
| 目标用户 | 自托管重度运维用户（Telegram 长会话机器人、多机网关运营者） | 多机多客户端日常用户（远程 gateway + 多 Desktop）、移动 beta 人群、插件开发者 |
| 技术架构 | 网关中心化 + SQLite 状态层，macOS WKWebView 桌面壳 | 向 17-crate Rust 核心重写（#172721）演进，子进程隔离监听，gVisor 沙箱 |
| 生态策略 | 模型接入广度竞赛（Mistral/Gemini 双线） | 插件 catalog 规模竞赛（lancedb、nexus、agent-org-chart 等） |

## 6. 社区热度与成熟度

- **第一梯队（日均 400+ Issue / 500 PR 更新）**：两项目均为社区交互第一梯队，但成熟度分层不同。
- **OpenClaw：快速迭代 + 部分质量巩固**。性能优化 PR 质量高（多条 ready for maintainer），但升级链路呈结构性债务，P0 新增 3 条需警惕；处于“高速迭代 + 长尾债务”并存态。
- **Hermes：典型快速迭代期，质量风险更集中**。Issue 关闭率仅 18%（vs OpenClaw 31%），净流入 +271/日；Desktop 重设计回归追踪器（#163051）是最大单点维护负担；移动端质量缺口构成声誉风险。#125437 一周闭环显示热点响应能力，但 #46082 六个月无进展暴露长尾遗忘问题。
- **共同风险**：双方均存在“PR 待评审积压”，批量评审节奏成为下一阶段瓶颈。

## 7. 值得关注的趋势信号

1. **零停机更新是下一个架构竞赛点**：Hermes #173291（子进程隔离 + fail-closed 守卫）与 OpenClaw 更新链路 Bug 集群共同表明，更新可靠性将从“运维细节”上升为核心竞争力，自托管用户已用“预演升级”行为投票。
2. **Rust 重写解决 Python 网关瓶颈成为行业路径**：Hermes GIL 饥饿（69-84% take_gil）、空闲烧核 0.5-1.2 核与 OpenClaw SQLite 写扫描/主线程卡顿指向同一结论——智能体网关的并发模型需要系统性重做。
3. **长上下文会话性能 = 成本问题**：缓存前缀失效（OpenClaw #209249/#217111）与大上下文重读直接影响 provider 账单，性能优化正与成本优化合流，是 AI 智能体开发者最应投入的工程方向。
4. **插件/技能生态进入“治理期”**：爆发式增长（Hermes catalog）与安全审查需求（OpenClaw tools.deny 回归、沙箱 needs-security-review）同步出现，插件权限模型的精细化是必要前置投资。
5. **“self-improving agent” 需要可验证性基础设施**：Hermes #96704（skills 效果评测 harness RFC）长期无回应，提示行业叙事与工程验证之间存在真空，率先补齐评测 harness 的项目将获得信任溢价。
6. **用户画像迁移信号**：中文/国际用户在输入习惯（Enter 配置）与 i18n 上的高频诉求表明市场正全球化，i18n 基建的迁移成本已低于用户流失成本。

**对开发者的核心建议**：优先投资升级链路可靠性、长会话读取性能与缓存命中、插件权限模型三项；同时警惕贡献者单一化与 issue 净流入失衡两大治理风险。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 · 2026-12-20

## 1. 今日速览

过去 24 小时 Hermes Agent 呈现高活跃度状态：Issues 更新 423 条（新开/活跃 347、关闭 76），PR 更新 500 条（待合并 292、已合并/关闭 208），单日社区交互量在开源 Agent 项目中属第一梯队。昨日发布 canary 版本 `canary.20261219T064340Z-v1.0.7`，Desktop 端持续高频迭代。当前工作重心集中在三条线：Desktop 12 月初 UI 重设计后的回归收敛（#163051 追踪器）、移动端（iOS/Android beta）功能补齐、以及插件生态（plugin-catalog）的爆发式扩充。Issue 关闭数/更新数比约 18%，说明社区涌入速度仍快于消化速度。

---

## 2. 版本发布

**canary.20261219T064340Z-v1.0.7**（2026-12-19）

- canary 频道版本，提供 Hermes Desktop macOS Apple Silicon (M-series) DMG 等多平台安装包。
- 结合 PR 活动判断，本版包含 Desktop 流式回复稳定性修复（#173288、#173289）及 Bot Chat 投递重试逻辑调整（#173349）。
- canary 渠道定位为快速验证通道，**不建议生产环境使用**；升级前注意 #125437 反映的"更新失败导致半安装状态无恢复路径"问题尚未彻底闭环。

Release: https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7

---

## 3. 项目进展

今日 208 个 PR 合并/关闭，代表性进展：

**核心修复（ci-reviewed，已关闭/待合并）**
- **#173288** fix(desktop): 流式回复中途失败时不再清空已展示文本——修复"空失败消息抹掉已读内容"的回归。
- **#173289** fix(desktop): resume 后保留重复修正与部分回复（打捞自 #170928），重连不再丢失 tool call 与推理内容。
- **#173349** fix: Bot Chat 永久拒收的消息停止无限重试，三次明确拒绝后记为投递失败。
- **#173374** fix(state): gVisor 9p 挂载点保持 WAL（区分同内核 9p 与跨 VM 边界），改善容器场景 SQLite 一致性。
- **#173375** fix(webapp): Firefox 下恢复浏览器终端的原生剪贴板粘贴（Ctrl+Shift+V）。

**架构/平台**
- **#173291** feat(gateway,update): 隔离式 Linux Webapp acceptor + fail-closed 暂停守卫——Webapp 监听移入子进程，替换子进程时 session 不掉线，更新期间拒绝移动。这是向零停机更新迈进的重要一步。
- **#172721** [OPEN] 17-crate 纯 Rust 重写持续同步上游（f3effc8），长期观察项。

**插件生态（今日合并多个 catalog 条目）**
- #173373（Giljo HQ / Meeting.ai 升版）、#170922、#170938、#171162、#172964（agent-org-chart）、#173379（lancedb-suite v1.10.0）、#173340（nexus 0.22.93）等。插件目录增长速度显著，是当前项目最活跃的外围贡献面。

**整体评估**：Desktop 会话/流式稳定性问题集中收敛中，canary + ci-reviewed 快速通道运转顺畅；但 Desktop 重设计回归修复尚未覆盖全部追踪清单（见 #163051）。

---

## 4. 社区热点

| Issue | 互动 | 看点 |
|---|---|---|
| [#38519](https://github.com/NousResearch/hermes-agent/issues/38519) Desktop 前端独立安装 | 29 评论 / 51 👍 | 长期热门需求：agent 与 frontend 分机部署场景，Windows 用户呼声最高 |
| [#125437](https://github.com/NousResearch/hermes-agent/issues/125437) 更新失败导致半安装、无产品内恢复 | 24 评论，已关闭 | 一周 15 个 Discord 线程的痛点集群；关闭或已有修复，值得在 canary 验证 |
| [#7335](https://github.com/NousResearch/hermes-agent/issues/7335) 开放 issue 超 1000 | 24 评论，已关闭 | 社区治理议题 |
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) Desktop 重设计回归追踪器 | 21 评论 | 12-02 起 UI 重设计为默认后的集中回归账本，当前维护工作量最大的单点 |
| [#148341](https://github.com/NousResearch/hermes-agent/issues/148341) 移动端无 i18n | 19 评论 | Desktop/网页已有 17 语言，移动 beta 仅英文，国际化用户明显不满 |
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) Enter 发送/换行可配置 | 15 评论 / 9 👍，已关闭 | 中文用户高频诉求，对应 PR #132852 可能即将落地 |

**诉求分析**：互动最密的 issue 均围绕"安装/更新可靠性"与"输入交互习惯"两大主题——反映用户群正从早期尝鲜者转向日常重度使用者，对产品化细节（更新恢复、快捷键、i18n）的容忍度快速下降。

---

## 5. Bug 与稳定性（按严重度）

**P1**
- **#171167** [OPEN] iOS GPT-Live：音频正常但无 agent 接管，session 值无效——16 评论，暂无 fix PR，移动端核心功能阻断。
- **#125437** [CLOSED] 更新失败半安装无恢复路径——已关闭，验证 canary 是否已含修复。
- **#155151** [CLOSED] 压缩后 transcript 行重复（同 message_uid 写两次），长期污染搜索与记忆。

**P2**
- **#170752** [CLOSED] 长会话中 transcript 不再自动跟随底部，跨越历次修复（f40cda1702），今日关闭。
- **#145363** [OPEN] 含空格的模型 ID 切换失败（use_session_mutation_model）——无 fix PR。
- **#171166** [OPEN] Android 语音消息作为普通附件投递、不经 STT——移动端，无 fix PR。
- **#171300** [OPEN] 远程 gateway WebSocket 每 ~30s 被 client 端关闭（code=1000），CLI 与 MS Store 版均现——P4 标签但影响自托管多客户端场景。
- **#167593** [OPEN] 答复被折叠进 "Worked for…" 后消失。
- **#167160** [CLOSED] macOS computer_use 因签名 allowlist 拒绝 bundled cua-driver 失败。

**性能/资源**
- **#153727** [CLOSED] 15 profile 下 gateway 事件循环 GIL 饥饿（69–84% take_gil），exit 75 看门狗重启。
- **#156339** [CLOSED] 多 profile 空闲时烧 0.5–1.2 核。
- **#46082** [OPEN] Dashboard 内存泄漏至 5.2GB 被 OOM kill——**自 6 月未修，长期积压**。

**稳定性总评**：P1 会话状态/更新链路问题今日关闭较多，是好的信号；移动端（#171166/#171167）是当前最明显的开放缺口；GIL/空闲 CPU 类性能问题与 Rust 重写方向（#172721）形成呼应。

---

## 6. 功能请求与路线图信号

| 需求 | 状态 | 落地判断 |
|---|---|---|
| Enter/换行可配置 + 发送手势（#132852） | PR OPEN，关联 #49422/#52952 均已关闭 | **大概率进入下个正式版**，issue 关闭是强信号 |
| Linux Webapp 隔离监听 + 零停机更新（#173291） | PR OPEN | 架构级改造，或随下个 canary 灰度 |
| Desktop 前端独立安装（#38519，51 👍） | needs-decision | 用户呼声高，尚无对应 PR |
| 移动端 17 语言 i18n（#148341） | OPEN | Desktop 侧 i18n 基建已就绪，迁移成本可控 |
| 会话间消息 intercom（#81885） | OPEN，needs-decision | RFC 讨论中，未见表态 |
| Agent-written skills 效果评测 harness（#96704） | OPEN | 直指"self-improving agent"叙事的可验证性，值得维护者关注 |
| ty 检查超时可配置（#173358） | PR OPEN | 小型 DX 改进，快速合入预期 |

---

## 7. 用户反馈摘要

- **重度自托管用户**：多机部署（远程 gateway + 多 Desktop 客户端）是主流场景，痛点集中在 pin 同步错乱（#152798）、WebSocket 30s 断连（#171300）、空闲 CPU 占用（#156339）。这类用户贡献的 issue 质量极高（带 profile 分析、commit 复现），是项目最宝贵的反馈源。
- **中文/国际用户**：快捷键习惯（#49422）与 i18n（#148341）诉求明确，Enter 误发送被称为"极不人性"。
- **移动 beta 用户**：语音链路（#171166/#171167）两条关键路径均不通，iOS GPT-Live 的"听得到但派不出活"是信任杀手。
- **满意面**：插件目录扩充速度、ci-reviewed 快速合并通道、Desktop 流式修复响应速度获得社区认可；#125437 一周内闭环显示维护团队对高热痛点集群反应能力不错。
- **不满面**：更新可靠性长期口碑不佳；Desktop 12 月重设计引发一轮 UX 回归（#163051），"为了新界面牺牲了可用性"是反复出现的批评。

---

## 8. 待处理积压（提醒维护者）

- **#46082** Dashboard 内存泄漏（5.2GB OOM）——自 2026-06 开启，无修复进展，Linux 用户持续受影响。
- **#96704** skills/记忆自改进评测 harness RFC——2026-08 提出，needs-decision，与项目核心叙事直接相关却无回应。
- **#81885** 跨会话 intercom——2026-08 提出，needs-decision。
- **#171167 / #171166** 移动端语音两条 P1/P2 缺口——刚提出但无 assign 迹象，移动 beta 声誉风险。
- **#127468** `hermes pause` 后 5/6 dispatch 调用点忽略 ESTOP 哨兵——暂停的 host 仍在派生 worker，语义级正确性问题。
- **#145363** 含空格模型 ID 切换失败——自定义 endpoint 用户被硬阻断。
- **PR 侧**：#172721（Rust 重写）体量极大，需要明确长期接纳策略；#173291 架构改造需要尽快获得 review。

**健康度结论**：社区活跃度与贡献量优秀（插件生态尤其繁荣），但 issue 净流入仍为正（+271/日）、移动端质量缺口、更新可靠性历史欠账是三大风险点。建议优先收敛 #163051 回归追踪器与移动端语音链路。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*