# AI CLI 工具社区动态日报 2026-12-08

> 生成时间: 2026-12-08 06:44 UTC | 覆盖工具: 7 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比

# AI CLI 工具生态横向对比分析报告 · 2026-12-08

---

## 1. 生态全景

AI CLI 工具已从单纯的命令行问答助手演进为**集账户体系、沙箱安全、子代理编排、多客户端同步于一体的完整开发平台**。头部工具（Claude Code、Codex、Gemini CLI、Copilot CLI）均在向“桌面/Web/CLI 跨端一体”+“企业级治理”方向收敛，而 OpenCode、Qwen Code 等追赶者在多模态、多 Provider 接入和自托管路线上快速差异化。值得注意的是，**账户/认证/配额可信度问题已成为全生态共同的头号用户痛点**，Windows 平台体验普遍落后于 macOS/Linux，反映出快速迭代下的工程债集中爆发。

---

## 2. 各工具活跃度对比

| 工具 | Issue 更新（24h） | PR 更新 | Release | 本日焦点 |
|---|---|---|---|---|
| **Claude Code** | 50 条 | 2 条（均关闭） | v2.1.339 | 多账户管理、300GB 数据覆盖事故 |
| **OpenAI Codex** | 高（≥6 个新容量类 Issue） | ≥10 条（密集合并） | 9 个 alpha（v0.176.0-alpha.31~39） | 容量错误爆发、Guardian/沙箱架构 |
| **Gemini CLI** | 中高（10+ P1/P2） | 10 条（多为已合并） | v0.72.1 + nightly | 子代理可靠性、安全加固 |
| **Copilot CLI** | 25 条 | 1 条 | 3 个（v1.0.123-0/1/2） | 企业认证、MCP OAuth |
| **OpenCode** | 中高（10 热点） | 10 条（含重量级合并） | v2.4.6 | 音视频读取、Anthropic 增量发送 |
| **Qwen Code** | 中（10 热点，多为性能治理） | 10 条 | v0.29.6（CLI/Desktop/SDK 同步） | serve 守护进程性能风暴 |
| **Kimi Code CLI** | 0 | 0 | 无 | 无活动 |

---

## 3. 共同关注的功能方向

### ① 账户、认证与配额（最普遍痛点）
- **Claude Code**：多账户管理 1166 👍（历史 Top 需求）、Passkey、误封禁后状态不同步
- **Codex**：容量错误 6+ 条、配额异常消耗 Meta 帖 119 评论（信任危机级别）
- **Copilot CLI**：GHE.com 企业更新失败、MCP OAuth 凭据丢失（每日重复登录 5+ 次）
- **Gemini CLI/OpenCode**：Google AI Ultra 登录与月度配额适配（OpenCode 当日落地 PR）

### ② Windows 平台体验
- **Claude Code**（skill.md 大小写冲突、passkey 弹窗死循环）、**Codex**（500MB 循环重下、token 缺字段）、**Gemini CLI**（PSModulePath 剥离、tmp 泄漏）、**Copilot CLI**（UNC 路径误拒）、**OpenCode**（路径大小写分裂项目身份）——全生态欠账。

### ③ 沙箱与安全审查
- **Codex**（Guardian v3 并行审查、加密 MCP 审查、NAT64 封堵）、**Gemini CLI**（MCP trust 改 SHA-256 首见确认、a2a-server 认证加固）、**Copilot CLI**（PII 检测提案、preToolUse fail-open）、**Qwen Code**（子会话权限超时）——共同方向是**安全策略的“精确化”，减少误伤**。

### ④ 会话/检查点管理
- **Codex** `/rewind` 检查点（235 👍）、**Claude Code** `--resume` 停滞、**OpenCode** OSC7577 终端恢复、**Qwen Code** 跨客户端 slug 不一致——长会话可恢复性是刚需。

### ⑤ 安全机制误伤正常工作流
- Codex（Kafka offset 被网络安全警告拦截）、Claude Code（Chrome 扩展误拦 Amazon）、Gemini CLI（Nemotron VL 拒绝猫照片）、Copilot CLI（TOKEN 环境变量过度脱敏）——“过度谨慎”的治理成本已成系统性问题。

---

## 4. 差异化定位分析

| 维度 | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Qwen Code |
|---|---|---|---|---|---|---|
| **功能侧重** | 账户/生态整合、插件体系 | 安全审查架构、托管执行 | 子代理编排、AST 上下文效率 | 企业治理（GHEC、数据驻留） | 多模态、多 Provider 接入 | 守护进程性能、托管 Agent |
| **目标用户** | 全栈开发者 + 订阅生态用户 | ChatGPT 订阅深度用户 | Google 生态用户 | GitHub 企业客户 | 自托管/多模型自由派 | 大规模部署、中文用户 |
| **技术路线** | 封闭生态 + 插件扩展 | Rust 核心 + Guardian 安全层 + 托管 executor | 沙箱收紧 + 原生 bash 亲和 | 微软企业安全栈集成 | 开放聚合（Anthropic/Google/Bedrock 全接） | 自研 serve 架构 + OSS 分发 |
| **特色亮点** | 跨账户提醒、Haiku 5.5 | 9 alpha/日、增量字节 97.6% 节省（OpenCode 对 Anthropic） | MCP 2025-06-18 structuredContent | IT 策略下沙箱降级重试 | 音视频直接读取 | maxTurns 编译期校验 |

---

## 5. 社区热度与成熟度

- **最活跃/信任压力最大**：**Claude Code**（Issue 量最大，历史高票需求集中）与 **Codex**（配额信任危机 + 119 评论 Meta 帖，合并节奏最快）。
- **快速迭代阶段**：**Codex**（日发 9 alpha）、**Copilot CLI**（日发 3 版，但回归频发：1.0.121/1.0.108 回归）、**OpenCode**（v2.4.6 + 密集 PR）。
- **工程治理成熟**：**Qwen Code**（带 profiling 数据的性能 PR、P1/P2 标签规范、CI 治理议题），但社区热度偏内核维护者向。
- **系统性投入但可靠性承压**：**Gemini CLI**（P1/P2 issue 矩阵显示官方投入，`need-retesting` 状态表明修复验证中）。
- **静默期**：**Kimi Code CLI** 零活动，与其他工具形成明显断层。

---

## 6. 值得关注的趋势信号

1. **配额/用量透明度是下一个竞争战场**：Codex #41220（119 评论）、Claude Code #108851、Codex #66323、OpenCode token 归因提案——用户对“看不见的消耗”容忍度已到临界点，**用量可审计将成为选购关键指标**。

2. **安全审查从“有无”进入“精度”竞争**：Codex Guardian v3 并行审查、Gemini MCP SHA-256 首见确认、Copilot PII 检测——误伤率直接决定企业可用性，可观察各家误报治理成效作为成熟度代理指标。

3. **Headless/SDK/自动化是“二等公民”但需求刚性**：Claude Code（-p 模式静默失败、用量无法编程管理）、Codex（SDK 丢最终答案）、Copilot（SDK 配置失效 + fail-open）。若你的场景以 CI/自动化为主，需重点验证各工具 SDK 契约稳定性。

4. **数据安全防护缺口值得开发者自建兜底**：Claude Code 300GB 覆盖事故、OpenCode 静默失败普遍——**在 agent 执行环境外维护快照/版本控制，不应依赖 CLI 自身的防护机制**。

5. **多客户端一致性与会话可恢复性**（跨端同步、检查点、终端恢复）是全生态未竟之功，短期内的选型应假设“客户端之间不通”，以单一客户端为主工作流更稳妥。

6. **选型建议速查**：企业 GitHub 深度用户 → Copilot CLI；ChatGPT 订阅用户 → Codex（但当前容量故障高发）；需要多模型/多 Provider 灵活性 → OpenCode；大规模守护进程部署 → Qwen Code；账户生态整合最完整 → Claude Code。

---
*数据来源：各仓库公开 Issues / PRs / Releases，统计窗口 2026-12-08 过去 24 小时。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-08）

## 1. 热门 Skills 排行（按 PR 关注度）

| # | Skill / PR | 功能 | 热点与状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复** — [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 `mcp>=2.0.0` 的 `streamable_http_client` 新导入及自定义 HTTP header 配置 | 修复上游 breaking change，属核心 MCP 构建链路；OPEN，讨论活跃 |
| 2 | **skill-creator 触发评估修复** — [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离 trigger eval、支持 Windows、处理运行时失败 | 与高热 Issue #556/#1352（eval 0% 触发率误报）直接相关，是社区痛点修复；OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 Spec 转为 Notion 可执行任务；量化简历审计 | 工作流自动化方向代表性贡献；OPEN |
| 4 | **webapp-testing 安全修复** — [#1980](https://github.com/anthropics/skills/pull/1980) | 消除 `shell=True` 命令注入风险（CWE-78） | 安全类修复，与 #492 信任边界议题呼应；OPEN |
| 5 | **docx 修复（LibreOffice 超时）** — [#1792](https://github.com/anthropics/skills/pull/1792) | 超时报错而非假成功，并校验修订标记真正清除 | 文档 Skill 可靠性改进；OPEN |
| 6 | **md2video-audio** — [#1703](https://github.com/anthropics/skills/pull/1703) | 零成本将 Markdown 编译为带配音的 MP4 视频（Marp 管线） | 内容创作自动化新方向；OPEN |
| 7 | **pyxel 复古游戏开发** — [#525](https://github.com/anthropics/skills/pull/525) | Pyxel 游戏实现、调试、无头验证 | 存活 9 个月的长尾贡献，反映社区技能多元性；OPEN |
| 8 | **document-typography** — [#514](https://github.com/anthropics/skills/pull/514) | AI 生成文档排版质量控制（孤行、孤词、编号对齐） | 精准解决“用户不会主动要求但影响所有文档”的问题；OPEN |

## 2. 社区需求趋势（Issues 提炼）

- **工作流/组织级 Skill 共享**（#228，17 评论）：组织内直接共享 Skill 库，替代手工 Slack 传输 + 上传
- **Skill 触发可靠性**（#556、#1352，合计 19 评论）：eval 脚本系统性误报 0% 触发率，需求是可信的触发评估工具链
- **Skill 安全与信任边界**（#492，46 评论，最高热）：社区 Skill 冒用 `anthropic/` 命名空间造成信任滥用，呼吁命名/签名隔离机制
- **上下文效率**（#1487）：`claude-api` Skill 单次注入 ~156k token 耗尽上下文，需求是渐进式/按需加载
- **Agent 记忆与质量门禁**（#1329、#1385）：紧凑符号化记忆表示；三段式推理质量门禁管线
- **跨平台兼容性**（#1120、#189）：Windows 支持（AF_UNIX 崩溃）、插件重复安装去重

## 3. 高潜力待合并 Skills（活跃且未合并）

- [#1298](https://github.com/anthropics/skills/pull/1298) — skill-creator eval 修复，直击多个高热 Issue，落地价值最高
- [#1742](https://github.com/anthropics/skills/pull/1742) — mcp-builder 兼容 mcp>=2，生态关键链路
- [#1997](https://github.com/anthropics/skills/pull/1997) — YAML frontmatter 标量解析修复（skill-creator 元数据准确性）
- [#2019](https://github.com/anthropics/skills/pull/2019) — xlsx recalc.py 工作表级 defined names 误报修复
- [#1730](https://github.com/anthropics/skills/pull/1730) — academy-guide 失效 URL 修复（12 月仍有更新，接近收尾）
- [#525](https://github.com/anthropics/skills/pull/525) — pyxel skill，长期存续或表明在维护者队列中

## 4. 生态洞察（一句话）

**当前社区最集中的诉求是：官方 Skills 的工程质量（触发可靠性、跨平台兼容、上下文效率）与安全信任机制（命名空间防冒用），而非单纯追求新 Skill 数量**——修复型 PR 已成为仓库活跃度的主导力量。

---

# Claude Code 社区动态日报 · 2026-12-08

## 1. 今日速览

Claude Code 发布 **v2.1.339**，新增 Haiku 5.5 模型（Bedrock/Vertex/Foundry）及跨账户对话提醒机制。今日社区焦点集中在**账户与认证体验**：多账户管理需求（1166 👍）、Passkey 登录、认证系统误封禁等问题持续升温。同时出现一例严重的 **300GB 数据被覆盖**数据丢失事故报告，值得警惕。

## 2. 版本发布

**v2.1.339**（[Release](https://github.com/anthropics/claude-code/releases)）
- Haiku 5.5 加入 `/model` 选项，覆盖 Bedrock、Vertex 和 Foundry
- 当对话在不同账户/组织间继续时，终端会弹出提示，可选择退出、切换登录或在副本中继续
- 新增 "don't ask again" 选项

## 3. 社区热点 Issues

1. **[#18435](https://github.com/anthropics/claude-code/issues/18435)** — Desktop 应用多账户管理与快速切换（1166 👍 / 274 评论）。历史最热门需求之一，与本次 v2.1.339 的跨账户提示功能方向吻合，社区期待完整的 profile 切换体验。

2. **[#84862](https://github.com/anthropics/claude-code/issues/84862)** — Passkey (WebAuthn) 全端登录（263 👍）。安全登录是仅次于多账户的第二大 auth 需求。

3. **[#114393](https://github.com/anthropics/claude-code/issues/114393)** — Chrome 扩展误拦截 amazon.com 及 Seller/Vendor Central（12-05 回归，19 评论）。近期回归 bug，影响电商从业者日常使用。

4. **[#113960](https://github.com/anthropics/claude-code/issues/113960)** — 用户报告 sync 命令因路径错误覆盖 300GB 数据。虽疑似用户误操作，但引发对 CLI 危险操作防护（确认机制、垃圾回收站）的讨论。

5. **[#96326](https://github.com/anthropics/claude-code/issues/96326)** — 长会话中模型漂移回英文，无视 CLAUDE.md 的日语规则。多语言用户的核心痛点，45 👍。

6. **[#51588](https://github.com/anthropics/claude-code/issues/51588)** — Trust & Safety 已解封但认证系统仍拒绝登录，需工程修复。账户状态同步问题的典型案例。

7. **[#87984](https://github.com/anthropics/claude-code/issues/87984)** — 会话后台化后生成新 session id，`--resume` 出现停滞重复项。影响会话管理可靠性，已复现。

8. **[#94247](https://github.com/anthropics/claude-code/issues/94247)** — Gmail connector 将正文中 URL 改写为 google.com 重定向链接。影响邮件起草质量，已复现。

9. **[#92031](https://github.com/anthropics/claude-code/issues/92031)** — 账户级 plugins 在 Claude Code Web 端不同步（skills 正常同步）。Web/桌面端能力不一致问题。

10. **[#108851](https://github.com/anthropics/claude-code/issues/108851)** — 请求以非交互方式（`-p`/SDK）读取和兑换用量重置。headless/自动化场景的基础能力诉求。

## 4. 重要 PR 进展

今日仅 2 个 PR 更新，均已关闭，无新 PR 合入：

1. **[#25879](https://github.com/anthropics/claude-code/pull/25879)** — persistent-identity 插件：为 Claude Code 实例提供持久名称与记忆，源自多实例编排工具 Magnus，最终被关闭。

2. **[#65286](https://github.com/anthropics/claude-code/pull/65286)** — 为 plugin-dev 补充缺失的 `plugin.json` manifest，修复插件发现与安装机制，已关闭。

## 5. 功能需求趋势

- **账户与认证**（最热）：多账户管理、Passkey、账户状态同步、OAuth scope 修复——auth 是当前压倒性的需求方向
- **用量与成本控制**：额度重置非交互化（#108851）、"Full reset" 失效（#114835）、额度误判（#115049）
- **桌面/Web 客户端体验**：侧边栏会话分组设置（#104506）、远程控制消息送达（#114361）、PR 自动合并（#115064）
- **权限系统精细化**：Bash 权限语法规则化（#111979）、Auto 模式分类器误拦截（#103432）
- **上下文效率**：压缩 deferred-tool 索引（#111461，约 700 个 MCP 工具场景）
- **多语言稳定性**：非英语会话语言漂移（#96326）

## 6. 开发者关注点

- **危险操作防护不足**：300GB 覆盖事故凸显 sync 类命令缺少破坏性写入确认和撤销机制，是社区信任层面的风险点
- **Headless/SDK 场景二等公民感**：`-p` 模式静默忽略畸形 settings 文件（#115032）、无法编程式管理用量、TaskStop 竞态返回错误（#115033），自动化集成的健壮性问题集中
- **误判类问题频发**：安全分类器误拦 Amazon、CPU 查询触发 safeguard、PR 合并被拒，模型层面的"过度谨慎"影响工作流连续性
- **Windows 体验相对落后**：今日新 bug 中 Windows 平台占比高（大小写不敏感文件系统导致的 skill.md 冲突 #85786、passkey 弹窗死循环 #115068 等）

---
*数据来源：github.com/anthropics/claude-code · 统计窗口：过去 24 小时（50 条 Issue 更新，2 条 PR 更新）*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-12-08

## 一、今日速览

今日 Codex 仓库高度活跃：24 小时内连发 **9 个 alpha 版本**（rust-v0.176.0-alpha.31 至 alpha.39），迭代节奏极快。社区侧最突出的信号是 **"Selected model is at capacity" 容量错误大规模爆发**（#66299、#66102、#66322 等，跨平台、跨订阅层级），且 Meta 追踪帖 #41220（配额异常消耗）评论数已达 119 条。合并侧由 copyberry[bot] 主导，涵盖 Windows 沙箱、网络代理、Guardian 审查和 MCP 等多项基础设施改进。

## 二、版本发布

过去 24 小时发布 **9 个 alpha 版本**：

- rust-v0.176.0-alpha.39 / alpha.38 / alpha.37 / alpha.36 / alpha.35 / alpha.34 / alpha.33 / alpha.32 / alpha.31

均为常规 alpha 迭代，无独立 changelog 正文，主要面向内部与预发布通道。对比 Issues 中提到的 CLI 0.173.0/0.174.0-alpha.17 稳定版本，0.176.0 系列尚未广泛推送至用户。密集的 alpha 发布节奏表明主线正快速向下一个稳定版推进，当日合入的 PR（沙箱、代理、Guardian 等）很可能包含在其中。

## 三、社区热点 Issues

1. **[#41220](https://github.com/openai/codex/issues/41220) — [Meta] 配额异常消耗与用量核算不一致跨报告追踪**
   仓库当前讨论热度最高的 Issue（119 条评论）。核心症状：订阅配额/购买额度消耗速度远超用户基线与本地 token 证据预测。作为跨报告追踪帖，是观察配额体系信任危机的最佳入口，今日仍有更新。

2. **[#66299](https://github.com/openai/codex/issues/66299) — codex not working（容量错误）**
   今日新开、当日即获 7 条评论。"每个模型都显示 full capacity"——与下述多个容量类 Issue 共同构成今日最大故障面。

3. **[#66102](https://github.com/openai/codex/issues/66102) — 账号级持续性容量错误（300-374s 重试循环）**
   Pro 用户配额仅用约 10%，却跨 Desktop/CLI/ChatGPT Work 全线触发容量错误。服务器返回结构化的 5 分钟级重试等待，指向账号路由/限流侧问题而非真实容量。

4. **[#66322](https://github.com/openai/codex/issues/66322) / [#66326](https://github.com/openai/codex/issues/66326) — 全模型容量错误 + 25 分钟卡顿后失败**
   Pro 用户记录 Dec 5-8 期间 129 个事件、300-373 秒服务器指令等待；另一用户报告回合卡顿 ~25 分钟后失败。两者都指向服务端容量调度问题。

5. **[#11626](https://github.com/openai/codex/issues/11626) — CLI `/rewind` 检查点恢复（235 👍）**
   高票功能需求：Esc 回滚仅还原对话上下文，不回滚 Codex 应用的代码改动。60 条评论、235 个赞，是社区呼声最强的 TUI 增强项。

6. **[#40182](https://github.com/openai/codex/issues/40182) — Windows 主运行时每小时重复下载 501.8 MB**
   EPERM 激活失败（不可重试）后更新器每小时重下完整 500MB 包，严重影响带宽与可用性，25 条评论，是 Windows 侧最严重的 bug 之一。

7. **[#62732](https://github.com/openai/codex/issues/62732) — 本地文件链接在侧栏打开而非系统默认应用**
   `file_opener` 配置完全不生效（35 👍）。值得注意的是，今日 PR #66293 “自动在侧栏预览本地文件” 从官方方向上强化了侧栏预览行为，与用户期望的 OS 默认应用打开存在方向冲突，值得关注后续走向。

8. **[#25416](https://github.com/openai/codex/issues/25416) — `permissions.<id>.network.unix_sockets` 未注入 macOS Seatbelt 策略**
   配置 schema 接受、`codex doctor` 校验通过，但 allowlist 从未写入生成的 SBPL——配置静默失效类 bug 的典型样本，对依赖 Unix socket 的 MCP 工具链影响较大。

9. **[#59410](https://github.com/openai/codex/issues/59410) — Windows 认证失败：token 缺少 `chatgpt_account_id`**
   token 结构缺陷导致 "Account authentication unavailable"（432 错误），Free 账号在 Web 正常但 Desktop 完全不可用。Windows 认证类问题（另见 #63967 FIDO2 后仍索要邮箱验证码）持续未解。

10. **[#64701](https://github.com/openai/codex/issues/64701) — 跨会话渐进式性能退化**
    Plus 用户报告新会话中 agent 性能逐步退化、过早终止（premature finalization）、资源消耗增加，可能与 #41220 的配额/上下文核算问题同根同源。

## 四、重要 PR 进展（均已合并/关闭）

1. **[#66296](https://github.com/openai/codex/pull/66296) — Windows 沙箱启动前应用必需读权限**
   修复后台 ACL helper 繁忙时，提权沙箱内首个命令无法读取工作目录/白名单路径的问题。直击 Windows 可用性痛点。

2. **[#66295](https://github.com/openai/codex/pull/66295) — 网络代理限制覆盖 NAT64 目标**
   封堵安全绕过：NAT64 可将 IPv6 路由至 IPv4 目的地址，此前代理的 deny/review 规则未覆盖此路径。

3. **[#66293](https://github.com/openai/codex/pull/66293) — 本地文件自动在 Codex 侧栏预览**
   `open_in_codex` 预览不再绑定模型沙箱权限，本地守护进程对小文件免确认。与 #62732 用户诉求方向相悖，值得跟踪。

4. **[#66308](https://github.com/openai/codex/pull/66308) — Guardian 支持审查加密 MCP 工具调用**
   此前加密 MCP 的审批请求只暴露密文给审查者；现 Guardian 可通过 Responses 解密参数并按 schema 审查，是安全审查架构的重要补全。

5. **[#66317](https://github.com/openai/codex/pull/66317) — Windows 支持启动器提供的 MCP 命名管道**
   将 launcher 提供的 MCP 端点从 Unix 扩展到 Windows 命名管道，且发送前验证监听者身份。Windows MCP 生态的关键一步。

6. **[#66286](https://github.com/openai/codex/pull/66286) — 托管网络代理支持 executor-only 托管**
   控制器可将网络策略执行委托给远程 executor，无需本地绑定监听器或访问 CA 文件——面向托管/云端部署场景的架构增强。

7. **[#66292](https://github.com/openai/codex/pull/66292) — Vertex AI 尊重 Responses Lite 与工具模式设置**
   修复 Vertex provider 强制直接工具调用并禁用 Responses Lite、覆盖模型目录配置的问题，利好 Google Cloud 用户。

8. **[#66285](https://github.com/openai/codex/pull/66285) — Guardian v3 支持并行审查（会话分叉）**
   同一 actor 的重叠审查此前需串行等待可复用会话；现在临时会话分叉运行，阴影审查也不再被跳过。

9. **[#66328](https://github.com/openai/codex/pull/66328) — 允许带本地执行约束的 Cloud CLI 连接**
   修复托管设置约束本地执行时 Cloud 连接被拒的问题——Cloud 自带任务策略，不应受本地 sandbox/web search 配置限制。

10. **[#66314](https://github.com/openai/codex/pull/66314) — Guardian 审查历史保留异步消息**
    审查者此前可能只看到 "Yes" 而看不到其回答的异步问题，上下文缺失导致审查误判。配合 #66308，Guardian 审查质量整体在快速补强。

## 五、功能需求趋势

- **用量透明与配额可信度（最热）**：#41220（119 评论）、#57854（用量显示为 0 数小时）、#66323（会话级配额/积分消耗展示）。社区对“看不见的消耗”容忍度已到临界点。
- **TUI 回滚/检查点**：#11626（235 👍）——恢复对话 + 代码改动的统一 checkpoint 是呼声最高的单项功能。
- **跨端一致性与移动端**：#47552（Web/Desktop 删除不同步）、#44642（Android Remote 剪贴板图片被拒）、#49508（Android 浏览器集成 Codex）。
- **MCP/插件深度集成**：#37903（MCP server 缺少 workspace root 信号，hooks 有 cwd 而 MCP 没有）——插件开发者持续在 MCP 协议表达力上提出诉求。
- **安全审查误报治理**：#66327（Kafka offset 代码审查被网络安全警告反复拦截）、#66298（Daybreak 误触发）。safety-check 的精确度成为新的高频抱怨点。
- **SDK 可靠性**：#66279（Python SDK TurnHandle.run() 丢弃 turn/completed 中的最终答案）。

## 六、开发者关注点

1. **容量/限流危机是当前头号痛点**：今日新增的容量错误 Issue 至少 6 条（#66299、#66102、#66322、#66326、#65823、#66178），特征一致——服务器指令的 300-374 秒重试等待、跨全模型、跨平台、与实际配额余量无关，且与 #41220 的用量核算问题可能相关。官方尚未给出统一响应。
2. **Windows 平台体验显著落后**：更新器 500MB 循环重下（#40182）、认证 token 缺字段（#59410）、FIDO2 流程断裂（#63967）。但合并 PR 显示团队正在集中补课（沙箱 ACL、MCP 命名管道、Cloud 连接）。
3. **安全机制误伤正常开发任务**：网络安全警告拦截 Kafka offset 审查、本地 E2E 测试浏览器导航被管理员策略阻断（#66306）——安全策略的“精确制导”能力不足，普通后端/测试工作流被频繁误判。
4. **配置静默失效问题**：#25416（unix_sockets 未生效）、#62732（file_opener 无效）、#60379（cached_tokens 归零）——配置被接受但不生效的模式让用户难以自诊断，`codex doctor` 的校验深度需要加强。
5. **CLI 版本碎片化**：Issues 中同时出现 0.147.0、0.162.1、0.166-0.174 各版本，alpha 通道日发多版，社区排障时版本基线混乱，建议在报告 Issue 时固定版本并区分 alpha/stable 行为差异。

---
*数据截至 2026-12-08，来源：github.com/openai/codex 公开 Issues / PRs / Releases。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-08

## 一、今日速览

今日 Gemini CLI 发布 **v0.72.1 补丁版本**及 v0.73.0 nightly 构建。社区活跃度集中在 **agent/子代理（subagent）可靠性**方向——大量 P1/P2 级 issue 集中更新，包括子代理假成功、generalist agent 挂起、browser agent 配置失效等核心问题。此外，安全类修复 PR 持续推进，涵盖 a2a-server 认证加固与 MCP 信任机制改进。

---

## 二、版本发布

**v0.72.1**（补丁版）
- Cherry-pick 修复 PR #30593，修补 v0.72.0 发布分支
- [完整更新日志](https://github.com/google-gemini/gemini-cli/compare/v0.72.0...v0.72.1)

**v0.73.0-nightly.20261208**
- [PR #30629](https://github.com/google-gemini/gemini-cli/pull/30629)：为被取代的 sandbox 镜像打上 `update-available` 生命周期标签（@DavidAPierce）

---

## 三、社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (P1) `codebase_investigator` 子代理触碰 MAX_TURNS 后仍上报 `status: success / GOAL`，中断被伪装成成功。评论 14 条为今日最热，状态准确性直接影响上层任务编排的可信度。

2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** (P1) Generalist agent 永久挂起，简单如创建文件夹也会卡死，用户需等 1 小时后手动取消。👍 8 个，多个 issue 标记为 `need-retesting`，疑似近期有修复待验证。

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** (P2) 大型增强提案：利用 Gemini 3 模型原生的 bash 亲和性，实现零依赖 OS 沙箱 + 执行后意图路由。方向性设计讨论，评论 9 条。

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** (P2) EPIC：评估 AST 感知的文件读取、搜索与代码库映射，可精确读取方法边界、降低 token 噪声。与 #22746/#22747 组成一组技术调研。

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** (P2) 模型几乎不主动使用自定义 skills 和 sub-agents，需显式指令才触发——代理调度策略是社区高频痛点。

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** (P3) browser_agent 遇到锁定的浏览器 profile 时 fail-fast，请求自动会话接管与锁恢复。

7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** (P2) Browser Agent 完全忽略 `settings.json` 覆盖（如 maxTurns），AgentRegistry 读取后未生效。

8. **[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)** (P2) `~/.gemini/agents/` 中的 symlink 文件不被识别为 agent，影响 dotfiles 工作流用户。

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** (P2) 工具数量 >128 时 API 返回 400，需更智能的工具作用域裁剪。

10. **[#30676](https://github.com/google-gemini/gemini-cli/issues/30676)** 今日新报：`mkdtemp` 临时目录在清理回调注册前失败导致泄漏（涉及 `WindowsSandboxManager.ts` 等三处）。

---

## 四、重要 PR 进展

1. **[#30675](https://github.com/google-gemini/gemini-cli/pull/30675)** 修复：从 PowerShell 5.1 子进程环境中剥离 `PSModulePath`，解决从 pwsh 7 启动时 ACL 检查失败。
2. **[#30645](https://github.com/google-gemini/gemini-cli/pull/30645)** 修复：`settings.json` 中 `null` 段（如 `advanced: null`）导致启动 TypeError 崩溃。
3. **[#30672](https://github.com/google-gemini/gemini-cli/pull/30672)**（已合并）默认 sandbox 镜像不再预装全局 npm/npx，收紧攻击面，提供 opt-in 文档。
4. **[#30417](https://github.com/google-gemini/gemini-cli/pull/30417)**（已合并）a2a-server 三重安全修复：强制 Bearer 认证、Host/Origin 校验、修复 restore 路径穿越，移除硬编码凭据。
5. **[#30669](https://github.com/google-gemini/gemini-cli/pull/30669)** MCP server 级 `trust: true` 不再永久跳过确认，改为按工具定义 SHA-256 摘要做首见确认。
6. **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552)** taint/build 检查尊重活动中的受信任 YOLO 模式（复活被 lifecycle bot 误关的前作 #30268）。
7. **[#30554](https://github.com/google-gemini/gemini-cli/pull/30554)** 保留 MCP 2025-06-18 `structuredContent` 载荷，不再丢弃或报解析错误。
8. **[#30551](https://github.com/google-gemini/gemini-cli/pull/30551)** `safeJsonStringify` 修复共享非循环引用被误判为循环（影响 OpenTelemetry 序列化）。
9. **[#30671](https://github.com/google-gemini/gemini-cli/pull/30671)** 初始化时清扫 `projects.json` 孤儿 tmp 文件——每次 `--version` 都会遗留 0 字节垃圾文件。
10. **[#29382](https://github.com/google-gemini/gemini-cli/pull/29382)** cli_help agent 改用运行时参考数据，消除 CLI flag/热键幻觉（如建议已弃用的 `--yolo`）。另有 [#30590](https://github.com/google-gemini/gemini-cli/pull/30590) 新增 `tools.callTimeout` 单工具调用超时配置。

---

## 五、功能需求趋势

- **Subagent 质量与可靠性**：绝对主线。状态上报准确性（#22323）、挂起（#21409）、调度触发率（#21968）、eval 体系（#22601）、轨迹可分享（#22598）构成完整 issue 矩阵，显示官方正系统性投入。
- **上下文效率**：AST 感知读取/搜索（#22745、#22746、#22747）、"Tactful Extraction" 精简读取（#19561）、文件化任务跟踪替代 in-context todo（#18836）——目标都是降 token、抗 context rot。
- **沙箱与安全**：bash 原生工作流 + OS 沙箱（#19873）、破坏性命令防护（#22672）、MCP 信任粒度精细化（PR #30669）。
- **代理自我认知**：CLI 自身知识准确性（#21432、PR #29382）。

## 六、开发者关注点

1. **子代理可用性信任危机**：假成功 + 挂起 + 不触发三连，是当前最影响实际使用的痛点，多个 P1 处于 `need-retesting` 阶段，值得跟踪验证。
2. **配置机制失灵**：Browser Agent 忽略 settings.json、symlink agent 不识别、null 配置段崩溃——配置读取/合并链路脆弱。
3. **资源与文件卫生**：模型乱写 tmp 脚本（#23571）、tmp 目录泄漏（#30676）、`projects.json` 垃圾文件（PR #30671），Windows 用户受影响尤为明显。
4. **工具数量上限**：>128 工具触发 400 错误，重度 MCP 用户会撞到天花板。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报 — 2026-12-08

## 1. 今日速览

今日 Copilot CLI 连发三个迭代版本（v1.0.123-0 至 v1.0.123-2），重点改进 Windows 沙箱策略容错、会话日志画布能力，并新增技能预算提示与程序化工具调用选项。社区方面，过去 24 小时有 25 条 Issue 更新，围绕企业认证、MCP OAuth 凭据持久化、SDK 会话权限失效等企业级痛点讨论活跃，另有多名开发者（@fbzbr）集中提交了一批安全与可观测性功能提案。

## 2. 版本发布

**v1.0.123-2**（过去 24 小时）
- Windows 沙箱改进：当 IT 策略阻止沙箱创建时，自动以更窄权限重试
- 沙箱中途阻断命令后，可添加路径让 Copilot 续跑，无需重复已执行步骤

**v1.0.123-1**
- Agent 可加载、查看、配置和导航 Session Log Viewer 画布
- 修复：内容过滤停止回复时，"模型无内容"提示不再重复出现
- 修复：压缩后保留 pytest 的独立 warnings 与 tracebacks

**v1.0.123-0**
- 新增：技能信息因超出 prompt 预算被截断时发出警告，指向 `SKILL_CHAR_BUDGET` 配置
- 新增：`/settings` 中可开启程序化工具调用（默认关闭，需重启生效）

**v1.0.122**（2026-12-07）
- 组织可配置"仅允许在强制沙箱下使用 allow-all 模式"，外部工具单独授权
- MCP 配置支持 `workspaceIndependent: true`，加速本地 MCP 工具跨工作区可用

## 3. 社区热点 Issues（精选 10 条）

1. **[#5571](https://github.com/github/copilot-cli/issues/5571)** — GHE.com 企业账号自动更新失败（未提供 token）。涉及企业认证/安装，7 条评论持续讨论中，企业用户升级受阻。
2. **[#5651](https://github.com/github/copilot-cli/issues/5651)** — 远程 MCP 服务器 OAuth 凭据丢失，用户每天需重复登录 5 次以上。已被标记 needs-human 人工介入，属高影响体验问题。
3. **[#5615](https://github.com/github/copilot-cli/issues/5615)** — SDK 会话中 `sandbox`、`disabledSkills` 配置不生效，`preToolUse` 守卫在超时/异常输出时 fail-open。安全防线失效，值得高度关注。
4. **[#5692](https://github.com/github/copilot-cli/issues/5692)** — 1.0.121 回归：名为 TOKEN 的短值环境变量被全局脱敏，污染 `sessionId` 并破坏 `--session-id` 恢复。脱敏机制过度泛化。
5. **[#5690](https://github.com/github/copilot-cli/issues/5690)** — Gemini 4 Neon 模型下 `additionalProperties` 数组参数解析畸形，破坏 `ask_user` 选项。新模型兼容性问题。
6. **[#5702](https://github.com/github/copilot-cli/issues/5702)** — ACP 模式下 `sessionEnd` hook 永不在会话真正结束时触发，一次性清理逻辑失效。今日新提。
7. **[#5698](https://github.com/github/copilot-cli/issues/5698)** — 功能提案：发送前对 prompt/附件做 PII 检测（姓名、邮箱、电话）。隐私安全方向的高质量提案。
8. **[#5699](https://github.com/github/copilot-cli/issues/5699)** — 请求恢复经典完整 transcript 作为 opt-in（1.0.120 移除）。已有 2 个 👍，反映新精简版信息不足。
9. **[#4082](https://github.com/github/copilot-cli/issues/4082)** — Copilot CLI 与桌面应用跨端会话同步需求，19 个 👍，长期高关注功能。
10. **[#5586](https://github.com/github/copilot-cli/issues/5586)** — Windows 上已有 UNC 路径被内容排除策略误拒（1.0.108 起回归），影响企业环境路径访问。

> 关闭动态：#4378（GHEC 数据驻留下 MCP registry 401/403）、#5436（403 错误信息被掩盖为认证失败）、#5487（插件 turn ID）、#5697（后台 agent steering 回归）等在本期关闭，部分与近期版本修复对应。

## 4. 重要 PR 进展

本期仅 1 条 PR 更新：

- **[#4770](https://github.com/github/copilot-cli/pull/4770)** — 补充文档：WebSocket responses 的退出机制。当网络封锁 WebSocket 或出现 "400 input item ID does not belong to this connection" 报错时，文档化可用的关停方案。来自社区贡献者 @1fanwang，9 月提交后仍在推进中。

## 5. 功能需求趋势

- **安全与治理**：PII 检测（#5698）、供应链安装检查（#5694）、preToolUse 权限信息增强（#5696）——@fbzbr 一日连发多个安全提案，反映 agent 自主操作下的治理需求上升。
- **可观测性**：按工具调用维度归因 token 消耗（#5695）、完整 transcript 恢复（#5699）。
- **跨端一致性**：CLI 与桌面应用会话同步（#4082）持续高热度。
- **交互体验**：以聊天而非表单形式追问澄清（#4865）、复制任意历史回复（#5484）。
- **企业部署**：GHEC 数据驻留、UNC 路径、长路径（#5095）等 Windows/企业环境兼容性问题集中。

## 6. 开发者关注点

- **凭据与认证仍是最大痛点**：GHE.com 登录更新失败（#5571）、MCP OAuth 反复失效（#5651）、Free 账户无可用模型（#5700），企业/免费用户两端均有阻塞。
- **配置生效边界不清晰**：SDK 会话与交互会话行为不一致（#5615、#5697），配置热更新失效会削弱安全预期。
- **脱敏与回归质量**：环境变量过度脱敏破坏 session 恢复（#5692）说明 redaction 需更精细的上下文判断；近期多个 1.0.1xx 系列回归提示快速迭代下回归测试压力。
- **SDK 生态稳定性**：SDK 包重命名无别名/说明（#5492，已关闭）引发过破坏，插件作者期望更稳定的 API 契约（#5487）。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-08

## 1. 今日速览

OpenCode 今日发布 **v2.4.6**，核心亮点是 Gemini 原生 API 支持直接读取音视频文件。社区方面，OpenCode Go 模型输出的 XML/DSML 畸形工具调用问题（#50206）持续发酵，免费版 Nemotron VL 视觉模型全面不可用（#68970）引发关注。PR 侧活动密集：Google AI Ultra 计划登录与月度配额管理、Anthropic 增量消息发送（节省 97.6% 请求字节）等重量级功能同日推进。

## 2. 版本发布

**v2.4.6**（[#69038](https://github.com/anomalyco/opencode/pull/69038)）
- **音视频文件读取**：在 Gemini 原生 API（`generate-content` 和 `interactions`）上，可通过 `read` 工具直接读取支持的音视频文件，并为滚动媒体预算和压缩大小估算提供专门支持。

## 3. 社区热点 Issues

1. **[#28030](https://github.com/anomalyco/opencode/issues/28030)（已关闭）Desktop 支持删除项目**
   长期高热需求（23 评论 / 26 👍），历经近 7 个月终于关闭，说明项目生命周期管理补齐。

2. **[#50206](https://github.com/anomalyco/opencode/issues/50206)（OPEN）OpenCode Go 模型输出畸形 XML/DSML 工具调用**
   高严重性问题，模型频繁输出非法工具调用 payload 导致工具执行失败（21 评论），直接影响 OpenCode Go 的可用性。

3. **[#53914](https://github.com/anomalyco/opencode/issues/53914)（OPEN）ACP 提前结束已注册命令的流式输出**
   已复现：Zed 等 ACP 客户端调用长命令时，后续执行周期未完成即被结束（11 评论），影响 IDE 集成体验。

4. **[#68970](https://github.com/anomalyco/opencode/issues/68970)（OPEN）免费 Nemotron VL 拒绝所有图片**
   连猫的照片都被内容安全过滤拦截，免费视觉层完全不可用（11 评论，昨日新报）。

5. **[#52501](https://github.com/anomalyco/opencode/issues/52501)（OPEN）Windows 路径大小写敏感性静默分裂项目身份**
   同一项目因路径大小写不同被识别为两个项目，会话列表为空、MCP/插件重复初始化，且无任何错误提示。

6. **[#31657](https://github.com/anomalyco/opencode/issues/31657)（OPEN）不新建会话即可清除上下文**
   社区希望 `/clear` 保持会话 ID 不变（对标 Claude Code 行为），已获 6 👍。

7. **[#64404](https://github.com/anomalyco/opencode/issues/64404)（OPEN）Code Mode execute 工具全部解析失败**
   `code` 参数尾部被追加多余 `{}`，导致所有 JSON 解析失败，Code Mode 核心功能受阻。

8. **[#61318](https://github.com/anomalyco/opencode/issues/61318)（已关闭）主 Agent 与子 Agent 并行时互相驱逐缓存**
   已关闭，缓存竞争问题得到修复，对并行子 Agent 场景的成本影响显著。

9. **[#53107](https://github.com/anomalyco/opencode/issues/53107)（已关闭）HTTP 413 后会话无法恢复**
   已复现已修复：内联图片会话在 413 拒绝后即使有充足 token 容量也无法继续，修复打通了 413 与压缩恢复的联动。

10. **[#66462](https://github.com/anomalyco/opencode/issues/66462)（OPEN）TUI 支持 OSC7577 会话恢复**
    请求在终端重启后恢复对话（Rex、herdr 已支持），获得 7 👍，是终端体验的热点方向。

## 4. 重要 PR 进展

1. **[#69032](https://github.com/anomalyco/opencode/pull/69032) feat(ai): Anthropic message threads 增量发送**
   实测 97.6% 的请求字节为重复内容，改用 message threads 后只发送新消息，显著降低带宽与延迟。

2. **[#67859](https://github.com/anomalyco/opencode/pull/67859) Google AI Ultra 计划登录**
   开启 Google 账号登录（AI Ultra）、更新 provider 文档及首页入口，删除灰度 flag，默认启用。

3. **[#69031](https://github.com/anomalyco/opencode/pull/69031) 处理 Google AI Ultra 月度配额**
   适配 Google 将每日单模型限制改为全模型共享的月度配额及其新错误格式。

4. **[#69018](https://github.com/anomalyco/opencode/pull/69018)（已合并）Responses WebSocket 45 分钟轮换**
   修复 OpenAI/Azure/Codex 长连接在 60 分钟被服务端断开的问题，轮换点从 55 分钟提前至 45 分钟。

5. **[#69042](https://github.com/anomalyco/opencode/pull/69042) Code Mode fetch 尊重 redirect 模式**
   修复 `fetch` 忽略 `redirect: "manual"` / `"error"`、总是跟随 3xx 的行为，与 Bun/Node 语义对齐。

6. **[#66148](https://github.com/anomalyco/opencode/pull/66148) Bedrock 原生 Runtime 推理 API**
   新增对 Chat Completions、Responses、Anthropic Messages 三类 AWS Bedrock 原生 API 的支持。

7. **[#69037](https://github.com/anomalyco/opencode/pull/69037)（已合并）codemode_repl 本地/开发版默认启用**
   Code Mode REPL 从 opt-in 转为默认开启，逐步扩大灰度。

8. **[#69039](https://github.com/anomalyco/opencode/pull/69039) 配对会话有效期延长至密码轮换**
   取消配对设备 30 天过期上限，iOS/Desktop/浏览器在服务端密码轮换前保持登录。

9. **[#68526](https://github.com/anomalyco/opencode/pull/68526) / [#68523](https://github.com/anomalyco/opencode/pull/68523) OpenCode Go 拒绝时的“下一步”指引**
   当 Go 拒绝或限制请求时，Desktop/Web/TUI 展示 Console 返回的后续操作建议，改善受限场景体验。

10. **[#69033](https://github.com/anomalyco/opencode/pull/69033) 修复会话搜索链接在表重建迁移中被破坏**
    修复 `session_v2` 等表重建/重命名迁移时搜索外链丢失的数据库完整性问题。

## 5. 功能需求趋势

- **多媒体能力扩展**：音视频读取（v2.4.6）、内联图片会话稳定性（#47721、#53107）持续演进，多模态工作流成为主线。
- **云服务商生态整合**：Google AI Ultra 登录/月度配额、Bedrock 原生 API，自托管推理与托管服务双线扩张。
- **IDE/编辑器集成深化**：ACP 协议（#53914）、OSC7577 终端恢复（#66462）、Code Mode 工具注册（#69003）。
- **会话与项目生命周期管理**：项目删除（#28030 已解决）、上下文原地清理（#31657）、会话移动（#69013）、远程访问管理策略（#59683）。
- **企业管控**：MDM 部署下的远程访问策略控制（#69034）显示面向组织的功能在增加。

## 6. 开发者关注点

- **Windows 平台体验是最大痛点**：路径大小写分裂（#52501）、Git Bash 命令被改写（#57278）、多客户端竞争重启服务（#68983）、MSYS2 zsh PATH 缺失（#66973）——Windows 专项修复亟需系统化推进。
- **推理输出可靠性**：畸形 DSML 工具调用（#50206）、`execute` JSON 解析失败（#64404）、模型切换后的 `reasoning_content` 缺失（#55096）表明多模型兼容仍是核心工程负担。
- **长会话稳定性**：压缩后切换 Responses API 卡死会话（#68981）、子 Agent 后台命令被静默终止（#69040）、缓存互驱（已修复），长时间多 Agent 并行会话是高频故障场景。
- **资源泄漏与资源占用**：KDE 下 inotify 泄漏（#64914）、图片累积超 50 张上限（#47721）。
- **静默失败普遍存在**：多个 issue 均提及“无错误提示”（#52501、#68941），提升失败可见性是用户强烈诉求。

---
*数据来源：github.com/anomalyco/opencode（过去 24 小时）*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 — 2026-12-08

## 今日速览

v0.29.6 正式发布（CLI / Desktop / SDK 同步），核心亮点是扩展子代理的 maxTurns 编译期校验与 Hosted Harness 可靠性改进。社区活动焦点集中在 `qwen serve` 守护进程的性能治理——@wenshao 一天内密集提交多个带实测数据的 perf PR/Issue，覆盖事件循环阻塞、内存泄漏与 SQL 热路径。CI 稳定性问题（E2E / Managed Agent gate 持续失败）仍是悬而未决的工程债务。

## 版本发布

- **v0.29.6**（CLI / Desktop / SDK TypeScript v0.1.47 同步发布）
  - 扩展子代理可声明编译期校验的 maxTurns 上限，并按 Turn 强制执行模型轮次上限（[#19280](https://github.com/QwenLM/qwen-code/pull/19280)）
  - Hosted Harness 可靠性：失效的会话持有者立即关闭排队中的 prompt
  - Nightly 版本 `v0.29.6-nightly.20261207.38f7c8bf` 同步放出
  - 链接：[Release v0.29.6](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.6)

## 社区热点 Issues

1. **[#18342](https://github.com/QwenLM/qwen-code/issues/18342) Main CI: E2E Tests 无测试标识失败**（243 评论）— 长期存在的 CI 噪音问题，多为 provisional 报告，但持续消耗维护者精力，是 CI 治理的头号议题。
2. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258) Managed Agent gate 失败：HostedMonitorRunFaultGatesIT**（220 评论）— 涉及 Java SDK 全量故障门禁（MySQL 8.4 / Java 21），关系 Hosted Harness 的核心可靠性验证。
3. **[#19232](https://github.com/QwenLM/qwen-code/issues/19232) Managed Agent 已结算 Turns 丢失与调度积压提案**（26 评论，P2，in-progress）— 基于实测吞吐数据（15/s 控制）提出修复方案，是 Managed Agent 性能治理的主线。
4. **[#18486](https://github.com/QwenLM/qwen-code/issues/18486) Desktop AppImage 灰屏：Mesa + 捆绑 libwayland-client 缺失接口**（5 评论，P2）— Linux 打包兼容性问题，EGL 加载失败导致完全不可用，影响 Linux 桌面用户。
5. **[#14112](https://github.com/QwenLM/qwen-code/issues/14112) vLLM 后端的 OpenAI 兼容提供方全量 400 错误**（5 评论，P2）— 无参工具序列化与 `tool_choice:"required"` 不被 vLLM 支持，阻碍第三方模型接入。
6. **[#19380](https://github.com/QwenLM/qwen-code/issues/19380) 跨客户端 workspace slug 不一致：VSCode 会话在 Desktop 不可见**（5 评论，P2）— core 0.29.1 与 extension 0.29.5 计算出不同的 slug，暴露多客户端会话存储的兼容性裂缝。
7. **[#19401](https://github.com/QwenLM/qwen-code/issues/19401) serve 热路径：评论归因扫描引发 3.2s 阻塞 + 903MB RSS 峰值**（4 评论）— 带完整 profiling 数据，是今日性能风暴的典型样本。
8. **[#19442](https://github.com/QwenLM/qwen-code/issues/19442) 多工作区会话目录缓存抖动占 >80% CPU**（3 评论，P1）— 17 个工作区、5.33 GiB 转录文件的实测场景，daemon 大规模部署的核心瓶颈。
9. **[#19312](https://github.com/QwenLM/qwen-code/issues/19312) Desktop 自动更新卡在 0.28.4：OSS 镜像 403 InvalidAccessKeyId**（4 评论，P1，已关闭）— 全体 Desktop 用户更新停滞近两周，已修复，值得复盘分发链路。
10. **[#16430](https://github.com/QwenLM/qwen-code/issues/16430) Windows 微软拼音 IME 中文标点需按两次键**（3 评论，P2）— 影响中文用户输入体验的基础性 UI bug，长期未解。

## 重要 PR 进展

1. **[#19480](https://github.com/QwenLM/qwen-code/pull/19480)（已合并）** 加固 Managed Agent `/acp` 与 TS SDK HTTP/SSE、WebSocket 传输的真实互操作性，落地 P1 对齐遗留项。
2. **[#19469](https://github.com/QwenLM/qwen-code/pull/19469)（Open）** 导出转录渲染资源从 unpkg 迁移至阿里云 OSS，基于 sha384 SRI 摘要做内容寻址，一年不可变缓存。
3. **[#19458](https://github.com/QwenLM/qwen-code/pull/19458)（Open）** 消除活跃工作区会话目录缓存抖动与同步目录枚举，解决大工作区秒级列表延迟（对应 #19442）。
4. **[#19468](https://github.com/QwenLM/qwen-code/pull/19468)（Open）** Desktop 新增 Conversations 目录自定义设置，回应 macOS 用户 iCloud 同步困扰（#19428）。
5. **[#19456](https://github.com/QwenLM/qwen-code/pull/19456)（已合并）** 修复 gh 子进程跨重启泄漏与空闲 ACP 子进程回收，对应 #19448 的 3 GiB RSS + 僵尸进程问题。
6. **[#19426](https://github.com/QwenLM/qwen-code/pull/19426)（Open）** ask-user 问题选项新增结构化 `recommended` 字段并补全 CLI i18n，替换硬编码英文 "(Recommended)"。
7. **[#19257](https://github.com/QwenLM/qwen-code/pull/19257)（Open）** 为非附属子会话的权限等待增加可选超时上限（默认关闭），防止权限挂起拖垮后台会话。
8. **[#19258](https://github.com/QwenLM/qwen-code/pull/19258)（Open）** 新增可选的子会话分发前准备握手与运行时工具服务器管理，覆盖 HTTP 与 ACP 双传输。
9. **[#18526](https://github.com/QwenLM/qwen-code/pull/18526)（Open）** 支持单存储多版本工作区扩展：不同工作区可安装同名扩展的不同版本，共享用户本地存储。
10. **[#18196](https://github.com/QwenLM/qwen-code/pull/18196)（Open）** 保留扁平 OpenAI 兼容错误体，改善第三方提供方报错可读性，与 #14112 同属兼容性改进方向。

## 功能需求趋势

- **`qwen serve` 守护进程性能**：今日绝对主导方向，@wenshao 一个人贡献了近十条带实测数据的 Issue/PR（事件循环阻塞、内存泄漏、缓存抖动、SQL 削减、HTML 导出阻塞），社区对大工作区/多工作区场景的可扩展性需求明确。
- **Managed Agent / ACP 协议演进**：Hosted Harness 可靠性、Turns 结算正确性、与 Daemon `/acp` 对齐（#19386）、maxTurns 门禁——托管代理是当前架构投入的重心。
- **多客户端一致性**：VSCode / Desktop / Web Shell 之间的会话存储、设置与语言同步问题反复出现（#19380、#16398）。
- **打包与分发可靠性**：Desktop 自动更新、AppImage Linux 兼容、npm 子进程开销（#14686）。
- **第三方 OpenAI 兼容提供方**：vLLM 类后端的工具序列化与错误体兼容需求持续。
- **架构解耦**：`qwen serve` 拆分为独立包的 P1 提案（#19476），预示 1.x 方向的模块化重构。

## 开发者关注点

- **CI 噪音拖累迭代**：E2E / Managed Agent gate / CodeQL 的自动失败报告占据了评论量最高的 Issues（243 / 220 / 115 条），大量 "provisional" 误报，开发者亟需更精准的门禁去重机制。
- **长驻进程资源泄漏**：daemon 运行数小时后 RSS 数 GiB、僵尸 `gh` 进程、同步 fsync 阻塞——生产环境长时运行的稳定性是首要痛点。
- **Windows 体验欠账**：IME 标点输入、npm 更新检查超时、语言设置丢失等基础体验问题长期挂起，中文用户群体受损明显。
- **跨客户端升级不同步**：core 与扩展版本错位导致会话不可见，提示发布协调流程需要改进（Desktop 更新曾停摆两周）。
- **大仓库/大会话场景**：数千文件、GiB 级转录文件的工程化使用正在成为默认假设，性能优化需求从“锦上添花”变为“上线门槛”。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*