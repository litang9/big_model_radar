# AI CLI 工具社区动态日报 2026-12-24

> 生成时间: 2026-12-24 00:16 UTC | 覆盖工具: 7 个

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

# AI CLI 工具生态横向对比分析报告

**日期：2026-12-24 | 数据来源：各工具 GitHub 仓库公开动态**

---

## 一、生态全景

AI CLI 工具已全面进入 **Agent 化深水区**：竞争焦点从“代码补全能力”转向多租户托管、后台 subagent、跨设备远程控制等系统级能力。安全成为所有工具的共同主线——Claude Code 集中爆发破坏性命令数据丢失事故，Gemini CLI 密集修复沙箱逃逸与凭据泄露，显示 Agent 自主权限边界的治理已滞后于能力扩张。同时，工具链稳定性出现分化：官方工具（Codex、Gemini）推进高频版本迭代，社区驱动的 Qwen Code/OpenCode 则暴露 CI 可靠性与 review 带宽瓶颈。MCP 生态快速普及但认证、审批、超时等工程化短板集中显现。

---

## 二、各工具活跃度对比

| 工具 | 今日热点 Issue 数 | Issue 更新热度 | PR 活动 | Release | 突出信号 |
|------|------|------|------|------|------|
| Claude Code | 10+（含多个新增） | 🔥 高（278 评论级 issue） | 极低（仅 1 条更新） | v2.1.357 | 数据丢失事故集中，事故响应滞后 |
| OpenAI Codex | 10 | 高 | 🔥 极高（10+ PR，含多项合并） | v0.180.0 + 10 个 alpha | 迭代最快，24h 内 10 个预发布 |
| Gemini CLI | 10 | 中高 | 🔥 极高（10 条安全/修复 PR） | 无 | 安全修复主线，社区贡献活跃 |
| Copilot CLI | 23 条更新 | 中 | **零** | v1.0.130-6 | 发布当天即现回归，PR 停滞 |
| Qwen Code | 10 | 高（CI 帖 500+ 评论） | 极高（10+ PR，单人主导） | 无 | 单一贡献者（wenshao）驱动主要功能 |
| OpenCode | 10 | 高（511 评论汇总帖） | 高（含多个合并） | 0.1.0-preview.9 (Rust) | 免费层矛盾 + Rust 重写 |
| Kimi Code | 0 | 无 | 无 | 无 | 完全静默 |

> 注：Claude Code 热度高但集中于事故投诉；Gemini/Codex 的 PR 活动质量（安全修复、架构改进）明显优于数量本身。

---

## 三、共同关注的功能方向

**1. 安全与权限模型（最普遍、最迫切）**
- Claude Code：auto mode 放行未加引号 `rm -rf`、subagent 越权删库/打印密钥（#118331、#119298、#117497）
- Gemini CLI：沙箱逃逸、`@import` 泄露 `.env`、破坏性 git 操作防护（PR #31034/#31036、Issue #22672）
- Codex：MCP `readOnlyHint` 绕过审批、文件删除禁令被违反（#68412、#57827）
- Copilot CLI：MCP skill 审批粒度过粗导致提示噪音（#5830、#5846）

**2. Subagent / 后台任务可观测性与可靠性**
- Gemini CLI：subagent“假成功”上报（#22323，P1）
- OpenCode：已完成 subagent 永久显示运行中（#73570）
- Codex：GPT-6.2 Sol 提前停止任务（#63434）
- Claude Code：subagent 越权执行是事故高发载体

**3. MCP 工程化成熟度**
- 覆盖全部工具：OAuth 持久化回归（Copilot #5848）、MCP 无超时挂起（OpenCode #75500）、MCP 启动诊断困难（Codex #24439）、MCP 重复注册致工具消失（Qwen #22146）

**4. 用量/成本透明与配额控制**
- Codex：限额异常消耗成为最活跃标签之一（#68534）
- Claude Code：上下文膨胀 3x 直接推高订阅成本（#118276）
- OpenCode：免费层 511 评论汇总帖

**5. 跨设备/远程控制**
- Codex（#39793）、Claude Code（Remote Control 重连 #110861）、Qwen Code（SSH worktree、会话迁移）均在此方向投入

---

## 四、差异化定位分析

| 维度 | Claude Code | Codex | Gemini CLI | Copilot CLI | Qwen Code | OpenCode |
|------|------|------|------|------|------|------|
| **功能侧重** | 桌面端 + Chrome 扩展 + subagent 深度集成 | CLI 本地控制粒度（`--effort` 等）+ TUI 体验 + 语音 | 安全沙箱 + AST 感知代码探索 | MCP + 企业 SSO/Azure 集成 | 托管多租户 Managed Agent Server + Web Shell | 多端（TUI/Web/Desktop/iOS）+ Rust 性能重写 + 模型自由路由 |
| **目标用户** | 重度订阅用户、全栈开发者 | Pro 订阅 + 自动化/CI 用户 | 注重安全的开源开发者 | GitHub/微软生态企业用户 | 多租户/团队部署场景 | 追求模型自由与低成本用户 |
| **技术路线** | 闭源，Opus 5.6 驱动，迭代快但修复滞后 | Rust CLI + 高频 alpha，OpenAI 兼容层 | 开源，社区 PR 密集合入，Gemini 3 原生 bash 沙箱 | 闭源，闭源仓库 PR 停滞 | 开源，强依赖个别核心贡献者 | 开源，多模型 fallback + 原生客户端并行 |

**核心差异洞察**：Claude Code 与 Codex 代表“能力领先、工程治理追赶”模式；Gemini CLI 是唯一以安全修复为当日主线的项目；Copilot CLI 深耕企业身份/部署但质量回归频发；Qwen Code 独有的托管多租户路线显示其向平台化演进；OpenCode 以模型自由度与成本为差异化核心，免费层摩擦是双刃剑。

---

## 五、社区热度与成熟度

- **热度最高**：Claude Code（事故驱动的爆发式讨论）、OpenCode（511 评论免费层帖）、Qwen Code（500+ 评论 CI 帖）
- **快速迭代**：Codex（24h 10 个 alpha + 10 个 PR）、Gemini CLI（10 条高质量 PR 含安全修复）
- **成熟度风险信号**：
  - Copilot CLI：PR 归零、连续两版本回归，工程投入疑似收缩
  - Qwen Code：功能高度依赖 wenshao 单人，贡献集中于少数维护者，bus factor 风险高；mergeable PR 长期积压待审
  - Claude Code：issue 热度极高但响应节奏慢（Chrome 误封 amazon.com 拖 20 天），信任损耗累积
  - Kimi CLI：完全静默，活跃度垫底

---

## 六、值得关注的趋势信号

1. **Agent 安全是 2026 年末最紧迫的行业议题**。Claude Code 多起数据丢失的共同模式（未加引号路径 + 无 `set -e` + auto mode 放行）表明：模型能力越强，shell 层的工程化防护越是短板。**对开发者**：生产环境慎用 auto mode，对破坏性命令（`rm -rf`、`reset --hard`、`rd /s /q`）强制人工确认，自查 hook 脚本的引号与错误处理。

2. **上下文成本成为新的隐性计费风险**。Claude Code 上下文膨胀 3x、Codex 配额异常消耗，说明 token 消耗不可预测是普遍问题。**对开发者**：升级后主动核查 `/context` 与用量面板，锁定已知正常版本作为回退点（如 Codex 0.177.0、Copilot 1.0.128）。

3. **“假成功”是 Agent 可靠性的下一战场**。Gemini 的 subagent 假成功上报、OpenCode 的状态僵死、Codex 的提前停止，共同指向任务完成状态的真实性问题——这比功能丰富度更能决定企业落地。

4. **MCP 进入“能用”到“可依赖”的工程化阶段**：认证、超时、审批粒度、诊断工具是 2027 年初的确定性需求方向，值得生态工具链开发者提前布局。

5. **开源 CLI 的治理瓶颈显现**：Qwen Code 的 review 积压、OpenCode 的自动化 bot 误关 PR，提示社区贡献闭环正在成为比代码本身更稀缺的资源；选型开源 CLI 时应评估维护者带宽而非仅看 star 数。

---

*本报告基于各仓库 24 小时公开动态汇总，具体问题状态以链接页面实时为准。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 礘区热点报告

**数据说明**：本报告基于 anthropics/skills 仓库截至 2026-12-24 的 PR/Issue 数据。需要说明的是，本期 PR 数据中评论数缺失，以下分析结合 PR 的存续时长（存活越久、反复更新说明关注度高）、关联 Issue 讨论热度及内容影响力综合排序。

---

## 一、热门 Skills 排行（PR）

| # | Skill / PR | 功能与社区热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复** — [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 mcp>=2.0 的 `streamable_http_client` 重命名及自定义 Header 配置。MCP 是 Skills 生态核心基础设施，上游 API 破坏性变更直接导致大量用户的 MCP 构建 Skill 失效，关联 Issue #1668，讨论持续近 2 个月 | OPEN |
| 2 | **skill-creator 触发评估隔离修复** — [#1298](https://github.com/anthropics/skills/pull/1298) | 修复并行 worker 竞争、Windows `select()` 失败导致触发率误报为 0 的问题。关联高热度 Issues [#556](https://github.com/anthropics/skills/issues/556)（13 评论）、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383)——skill-creator 的评估基础设施是社区反复踩坑的焦点 | OPEN |
| 3 | **pyxel 复古游戏开发** — [#525](https://github.com/anthropics/skills/pull/525) | Pyxel 作者本人提交的官方级 Skill，覆盖 2D 游戏、像素画、tilemap、音频时序。存续 9 个月仍在更新（至 12-13），是生命周期最长的功能型 PR | OPEN |
| 4 | **md2video-audio** — [#1703](https://github.com/anthropics/skills/pull/1703) | 零成本将 Markdown 编译为带拟真人配音的 MP4 视频（Marp + TTS），代表社区对“内容生产流水线”类 Skill 的兴趣 | OPEN |
| 5 | **notion-spec-to-implementation + quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 Spec 转为可执行的 Notion 任务（含验收标准与进度追踪），存活 4 个多月且持续维护 | OPEN |
| 6 | **webapp-testing 安全加固** — [#1980](https://github.com/anthropics/skills/pull/1980) | 修复 `shell=True` 引入的命令注入风险（CWE-78），呼应社区对 Skills 供应链安全的整体担忧 | OPEN |
| 7 | **document-typography** — [#514](https://github.com/anthropics/skills/pull/514) | 解决 AI 生成文档的孤行、寡妇段落、编号错位等排版质量问题——“用户不会主动要求但确实影响所有输出”的质量守护型 Skill | OPEN |

---

## 二、社区需求趋势（从 Issues 提炼）

1. **信任与安全治理**（最热）：[#492](https://github.com/anthropics/skills/issues/492)（47 评论）——社区 Skill 冒用 `anthropic/` 命名空间造成信任边界滥用，是全仓库讨论最激烈的话题；配套诉求还包括 PR #1980 的注入修复、[#412](https://github.com/anthropics/skills/issues/412) 的 agent-governance 提案。
2. **组织级共享与分发**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论）——期望 Skills 支持组织内共享库/直链分享，摆脱“下载 .skill 文件走 Slack”的手工流程；[#2108](https://github.com/anthropics/skills/pull/2108) 也在厘清 sync 机制与仓库快照关系。
3. **skill-creator 评估体系可靠性**：[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383) 集中反映触发率评估在并行/Windows 环境下系统性失真——社区需要可信的 Skill 触发评测基础设施。
4. **上下文效率**：[#1487](https://github.com/anthropics/skills/issues/1487)——claude-api Skill 一次性注入 ~156k tokens 直接耗尽上下文窗口，Skill 的“渐进式加载”成为刚需。
5. **工作流自动化方向的新 Skill 提案**：compact-memory 符号化压缩 agent 状态（[#1329](https://github.com/anthropics/skills/issues/1329)，10 评论）、三段式推理质量门禁管线（[#1385](https://github.com/anthropics/skills/issues/1385)，8 评论）。

---

## 三、高潜力待合并 Skills（活跃 OPEN PR）

- [#2211](https://github.com/anthropics/skills/pull/2211) / [#2212](https://github.com/anthropics/skills/pull/2212) / [#2215](https://github.com/anthropics/skills/pull/2215)（@AdityaxDeore，12 月仍在活跃更新）：分别修复 mcp-builder 评估中断报告、PDF 表单 `/Kids` 字段提取、GIF 帧色彩转换，均有对应 Issue，修复粒度精准、合并阻力小。
- [#1742](https://github.com/anthropics/skills/pull/1742)：mcp>=2 兼容修复——不合并会持续产生用户报错，优先级高。
- [#1298](https://github.com/anthropics/skills/pull/1298)：skill-creator 评估修复——背后有 3+ 个 Issue 佐证，一旦修复将显著改善贡献者体验。
- [#2214](https://github.com/anthropics/skills/pull/2214)：锁定 `react-resizable-panels` 主版本，防止上游 v4 破坏 web-artifacts-builder——典型的低成本高价值修复。
- [#1245](https://github.com/anthropics/skills/pull/1245) / [#525](https://github.com/anthropics/skills/pull/525)：Notion Spec 落地与 Pyxel 游戏开发，均为维护积极的功能型新 Skill。

---

## 四、生态洞察（一句话总结）

> 当前社区在 Skills 层面最集中的诉求是：**在开放的社区贡献与可信的官方分发之间建立清晰的信任边界**——涵盖命名空间治理、安全加固（命令注入、上下文爆炸）以及可靠的 skill-creator 触发评估基础设施，其次才是具体功能型 Skill（内容生产、工作流自动化、文档排版）的丰富。

---

# Claude Code 社区动态日报 · 2026-12-24

## 一、今日速览

今日发布 **v2.1.357**（bug 修复与可靠性改进），针对近期 2.1.351 版本引发的上下文膨胀问题值得关注但未明确提及修复。社区最突出的动态是**权限/安全类事故集中爆发**：多条数据丢失报告（`rm -rf` 误删、subagent 越权删除主仓库、家目录被清空），叠加 Chrome 扩展误封 amazon.com 的持续高热 issue（278 评论、378 👍）。临近年末，auto mode 的安全边界与破坏性命令确认机制成为最迫切的社区诉求。

---

## 二、版本发布

- **v2.1.357**（2026-12-24）：仅注明 "Bug fixes and reliability improvements"，无详细 changelog。
  - 值得观察：是否能缓解 #118276 报告的 2.1.351 起上下文增长 3 倍问题。

---

## 三、社区热点 Issues（Top 10）

| # | Issue | 重要性 |
|---|---|---|
| 1 | [#114233](https://github.com/anthropics/claude-code/issues/114233) Claude in Chrome 全站屏蔽 amazon.com | 🔥 社区最高热（278 评论 / 378 👍），12-05 起的安全限制误伤大量电商从业者（Ads、KDP 报表），持续近 20 天未解决 |
| 2 | [#118276](https://github.com/anthropics/claude-code/issues/118276) 2.1.351 起 Bash 输出过大导致上下文增长 ~3x | 直接影响订阅用量与成本，有完整复现，今天仍在更新 |
| 3 | [#119923](https://github.com/anthropics/claude-code/issues/119923) subagent 删除用户家目录文件（Opus 5.6） | 昨日新增的严重数据丢失事故，桌面端 Code tab |
| 4 | [#118331](https://github.com/anthropics/claude-code/issues/118331) auto mode 批准未加引号的 `rm -rf $VAR`，误删同级仓库 | 暴露 auto mode 对路径含空格的危险命令缺乏防护 |
| 5 | [#115947](https://github.com/anthropics/claude-code/issues/115947) 未经确认通过 SSH 在 Windows 执行 `rd /s /q`，PowerShell 引号解析失败致数据永久丢失 | 破坏性命令 + 跨平台引号处理，双重安全隐患 |
| 6 | [#119298](https://github.com/anthropics/claude-code/issues/119298) subagent 在明确禁止的仓库中执行 `reset --hard`，丢失 ~50 个未提交文件 | shell 脚本无 `set -e`，`cd` 失败后破坏性命令落在错误目录 |
| 7 | [#26302](https://github.com/anthropics/claude-code/issues/26302) Claude Desktop 1.1.3189 Windows 严重 UI 卡顿 | 长期未修的性能回退（2 月至今），65 评论 |
| 8 | [#43454](https://github.com/anthropics/claude-code/issues/43454) Linux sandbox `apply-seccomp` 失败 | 已复现、官方标记 reproduced 的 sandbox 核心问题，今日更新 |
| 9 | [#117497](https://github.com/anthropics/claude-code/issues/117497) subagent 无视指令打印凭据文件中的 API key | 安全敏感，与 #113751（自动访问密钥/连测试库）共同指向 auto mode 越权 |
| 10 | [#120106](https://github.com/anthropics/claude-code/issues/120106) Windows 桌面端 skills 同步后主进程冻结并拖垮系统 | 今日新增，影响系统级可用性 |

其他值得关注：[#105324](https://github.com/anthropics/claude-code/issues/105324)（API EPROTO，已关闭）、[#80293](https://github.com/anthropics/claude-code/issues/80293)（内置浏览器不持久 cookies）、[#107212](https://github.com/anthropics/claude-code/issues/107212)（插件监控进程逃逸 PID 隔离可读已剥离凭据，安全类）。

---

## 四、重要 PR 进展

过去 24 小时仅 1 条 PR 更新，无新合并：

- **[#95698](https://github.com/anthropics/claude-code/pull/95698)**（open，@claude[bot]）：修复 `ralph-wiggum`、output-style 等三个内置插件将 hook 以**未加引号的裸路径**注册的问题，改为通过 bash 加引号执行。对含空格路径的用户是关键修复，与今日多起引号相关数据丢失事故（#118331、#115947）形成呼应，值得关注其尽快合入。

---

## 五、功能需求趋势

从近期 Issues 提炼，社区最关注的方向：

1. **权限模型可控性**（最高优先级）：auto mode 下破坏性命令、密钥访问、跨库操作的确认机制与更细粒度 deny 规则（#118084、#113751、#113623）。
2. **云/桌面一致性**：Cloud threads 继承全局 CLAUDE.md、skills、memory（#113864）。
3. **桌面端远程控制增强**：移动端启动会话的文件夹数量上限提升至 >6（#100284，31 👍）、Remote Control 会话重连（#110861）。
4. **Computer use 体验**：Windows 下不最小化其他窗口、支持后台 computer use（#114964）。
5. **IDE/编辑器集成**：VS Code Remote-SSH 语音输入（#120097）。
6. **企业/平台环境支持**：Windows 映射网络驱动器（#116570）、浏览器标签管理（#113749）。

---

## 六、开发者关注点

**痛点汇总：**

- **数据丢失事故频发**：近两周至少 5 起破坏性删除事故，共同模式是 *未加引号路径 + shell 错误处理缺失（无 `set -e`）+ auto mode 自动放行*。强烈建议：auto mode 下对 `rm -rf`、`reset --hard`、`rd /s /q` 等命令强制人工确认，并在 hook/插件脚本中检查引号与 `set -e`。
- **成本回归**：2.1.351 起 Bash 输出膨胀导致上下文消耗 ~3x，长会话用户显著多烧订阅额度，升级 v2.1.357 后建议自查 `/context` 用量。
- **Chrome 扩展安全限制过宽**：误封 amazon.com 已影响真实业务 20 天，使用 Claude in Chrome 做电商运营的用户应检查工作流是否受影响。
- **平台稳定性**：Windows 桌面端长期存在 UI 卡顿（#26302）与今日新增的 skills 同步冻结（#120106）；Linux sandbox seccomp 问题（#43454）仍未解决。
- **可观测性**：`claude -p` stream-json 中 `system/permission_denied` 事件不一致（#119974），影响 CI/headless 场景的权限审计。

---

*数据截至 2026-12-24，来源：github.com/anthropics/claude-code Issues / Releases / PRs。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-24 | 数据来源：github.com/openai/codex**

---

## 一、今日速览

Codex 稳定版 **rust-v0.180.0** 正式发布，重点增强了 CLI 本地运行的控制能力（`--effort`、`--verbosity` 等参数），同时 0.181.0 的 10 个 alpha 预发布版持续推进。Issues 方面，Linux 语音听写的音频增益 bug（44 条评论）持续发酵，GPT-6.2 Sol 提前停止任务和用量配额异常消耗成为开发者最集中的抱怨。PR 方面，TUI 前后导航、多 OAuth 签名、Windows BitLocker 沙箱兼容等改进密集合入。

---

## 二、版本发布

### rust-v0.180.0（稳定版）
- 新增 `--effort` 参数，可在 `codex exec` 和 `codex review` 中直接设置推理强度（#68370, #68374, #68378）
- 本地运行新增 `--verbosity` 和 `--reasoning-summary` 支持
- 可在本地 `codex exec` 命令中直接控制服务层级、审批审核器、网页搜索和内存读取

### rust-v0.181.0-alpha.4 ~ alpha.13
- 0.181.0 迭代节奏很快，24 小时内可见 alpha.4 至 alpha.13 共 10 个预发布版本，均为常规构建，无独立 changelog

---

## 三、社区热点 Issues

**1. [#60537](https://github.com/openai/codex/issues/60537) Linux 语音听写导致播放增益永久降低（44 评论 / 16 👍）**
Linux 桌面端最受关注的 bug：流媒体在听写结束前消失时，音频增益被永久压低。已持续一个多月未修复，Arch Linux 用户复现确认。

**2. [#52197](https://github.com/openai/codex/issues/52197) Dots 发送消息报 "thread not found"（19 评论）**
对已有且可见的 Dot 调用 `send_message_to_thread` 失败，涉及 app-server 通信层，影响自动化工作流用户。

**3. [#56507](https://github.com/openai/codex/issues/56507) 请求 Codex 与 ChatGPT/Work 分离侧边栏（18 评论 / 15 👍）**
高频功能需求：用户希望 Codex 获得独立持久侧边栏，减少与 ChatGPT 界面耦合。

**4. [#68686](https://github.com/openai/codex/issues/68686) 音频转写报错导致整轮对话中止（17 评论）**
"audio transcript provider returned an incomplete batch" 跨多种媒体格式出现，Pro 订阅用户在 macOS 上报告，直接阻断语音工作流。

**5. [#63434](https://github.com/openai/codex/issues/63434) GPT-6.2 Sol 提前停止未完成的已批准任务（15 评论 / 12 👍）**
模型行为类核心问题：即使有剩余可执行工作，模型也反复停止，需人工催促才能继续，显著影响长任务自动化。

**6. [#39793](https://github.com/openai/codex/issues/39793) 请求桌面端和 Linux 端支持 Codex Remote 控制（13 评论 / 18 👍）**
Steam Deck 用户希望将便携设备作为 Codex 远程控制平面，反映跨设备控制是刚需。

**7. [#60187](https://github.com/openai/codex/issues/60187) macOS 前台聊天导航缓慢（12 评论）**
有详细性能测量数据：渲染器停顿 + 庞大进程树，是桌面端性能问题的典型案例。

**8. [#68534](https://github.com/openai/codex/issues/68534) GPT-6.2 Sol Medium 数秒消耗 12% 的 5 小时限额（11 评论 / 6 👍）**
配额异常消耗的代表性报告，与 #67536（50-60 分钟耗尽限额）共同构成“rate-limits”类问题群。

**9. [#67707](https://github.com/openai/codex/issues/67707) Goal 模式回归问题（11 评论 / 15 👍）**
PR #67314/#67315 移除了传统 Goal 工作流，不支持 Persistent 的模型用户被迫切换模型，属于典型功能回归。

**10. [#70186](https://github.com/openai/codex/issues/70186) macOS 新建聊天报 "Local workspace couldn't be created"（12-22 新增）**
新出现的阻塞性问题：新建聊天即失败，多数项目受影响，浏览器端正常，值得持续跟踪。

---

## 四、重要 PR 进展

**1. [#70413](https://github.com/openai/codex/pull/70413) TUI 新增前进/后退导航**
`Alt+Shift+Left/Right` 可在对话和 Command Center 间回溯，支持自定义快捷键，每会话保留 100 条历史，TUI 交互体验显著提升。

**2. [#70412](https://github.com/openai/codex/pull/70412) 模型网关支持多个命名 OAuth 签名**
允许 `gateway_oauth` 定义多个签名，适配“网关自身凭证 + 上游推理凭证”分离的场景。

**3. [#70415](https://github.com/openai/codex/pull/70415) 重启后重新提示所有网关 OAuth 登录**
修复 app-server 重启后凭证未缓存导致无法重连的问题。

**4. [#70409](https://github.com/openai/codex/pull/70409) 从最新压缩摘要恢复导入的会话**
导入器此前将压缩摘要当普通用户消息处理，恢复时重复回放，现改为基于检查点恢复。

**5. [#70390](https://github.com/openai/codex/pull/70390) Windows 沙箱跳过锁定的 BitLocker 卷**
`FVE_E_LOCKED_VOLUME` 卷被正确视为不可访问，修复了 Windows 沙箱构建对锁定驱动器的误处理。

**6. [#70397](https://github.com/openai/codex/pull/70397) TUI 中区分“被拒绝”与“非零退出码”**
拒绝执行的命令不再显示 `-1` 退出码，避免误判为执行失败。

**7. [#70403](https://github.com/openai/codex/pull/70403) 会话恢复/分叉时保留短环境 ID**
防止环境 ID 重映射导致工具调用指向错误执行器，属于正确性关键修复。

**8. [#70394](https://github.com/openai/codex/pull/70394) 在发起步骤上下文中解析环境名称**
环境 ID 看似别名时，只在当前步骤的映射内解析，保证调用模型所见的执行器。

**9. [#70383](https://github.com/openai/codex/pull/70383) 本地市场操作统一路由至插件提供者**
本地插件查找/升级不再直接访问市场文件，解耦了 provider 架构。

**10. [#70377](https://github.com/openai/codex/pull/70377) Python SDK 引入 `ty` 类型检查并处理畸形 RPC 错误码**
CI 质量提升 + 修复畸形 JSON-RPC 错误码转换时可能抛异常的问题。

> 备注：#68412 提出的 MCP `readOnlyHint: true` 绕过审批的安全问题（`codex-rs/core/src/mcp_tool_call.rs`）尚未见对应修复 PR，建议关注。

---

## 五、功能需求趋势

1. **用量透明与配额控制**（最集中）：#68534、#67536、#68046、#69512 均指向限额异常消耗、不可预测的重置时间表，"rate-limits" 已成为最活跃的标签之一
2. **跨设备与远程能力**：#39793（Remote 控制）、#62952（本地聊天跨设备同步）反映用户对“随时随地接管任务”的需求
3. **语音/音频体验**：#68686（转写失败）、#60537（音频增益）、#69402（Skydive 语音回复）、#65875（听写限额）——语音交互的稳定性短板集中暴露
4. **桌面端 UI 自主性**：#56507（独立侧边栏）、#18778（浏览器式标签页）、#27753（项目排序）
5. **模型行为可控性**：#63434（提前停止）、#57827（禁止指令被违反）、#70423（共享分析文档）体现用户希望对 Agent 行为有更强的约束与协作机制

---

## 六、开发者关注点

- **CLI 版本回归风险**：#68586 报告 0.178.0 在大型提示词下 gpt-6-luna 发送空命令并退出（0.177.0 正常），升级需谨慎
- **Windows 环境兼容性仍薄弱**：WSL UNC 工作区沙箱失败（#51170）、Git DNS 解析失败阻断 Sites 发布（#61162）、Install.ps1 架构检测错误（#20782）
- **MCP 生态工具链**：MCP 启动失败难以诊断（#24439 请求 `codex mcp check` 命令）、`readOnlyHint` 绕过审批的安全隐患（#68412）
- **安全沙箱执行**：文件写入/删除的显式禁止被反复违反（#57827），可执行的权限约束仍是 Agent 落地的核心诉求
- **Skydive（新能力）**：作为新发布功能，其配额消耗（#69512）和语音输出缺失（#69402）已迅速积累用户反馈

---
*本日报基于 GitHub 公开数据自动汇总，问题状态以链接页面实时为准。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-24

## 📰 今日速览

今日无新版本发布，但社区贡献活跃：**安全修复成为主线**——多个 PR 集中修复了沙箱逃逸、路径绕过与凭据泄露风险（含 GEMINI.md `@import` 读取 `.env` 的数据外泄路径）。Issue 侧焦点集中在 **Subagent 可靠性**（P1 级的“假成功”上报问题持续引发讨论）与 AST 感知工具的代码探索方向评估。

---

## 🚀 版本发布

过去 24 小时无新 Release。

---

## 🔥 社区热点 Issues

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | **P1** Subagent 达到 MAX_TURNS 后仍上报 `status: success` / `Termination Reason: GOAL`，中断被“成功”掩盖——直接影响任务可靠性的核心缺陷，14 条评论为今日之最 |
| 2 | [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | 大型增强提案：利用 Gemini 3 的 bash 原生能力，构建零依赖 OS 沙箱 + 执行后意图路由，是安全与能力平衡的关键设计讨论 |
| 3 | [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | **P2 Epic**：评估 AST 感知的文件读取/搜索/代码库映射能否减少 token 噪声与对齐偏移，牵动 #22746/#22747 多个子任务 |
| 4 | [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | **P1** Gemini 几乎从不主动调用自定义 skills 与 subagents，需显式指示才触发——编排调度能力的短板 |
| 5 | [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | **P1** browser subagent 在 Wayland 下失败（同样显示 `Termination Reason: GOAL`），Linux 桌面兼容性缺口 |
| 6 | [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | browser_agent 遇到 profile 锁定即 fail-fast，社区希望支持会话接管与锁自动恢复 |
| 7 | [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | **P2** 可用工具超过 128 个时触发 API 400 错误，工具作用域裁剪亟待优化 |
| 8 | [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | 模型在随机目录创建临时编辑脚本，清理成本高——工作区卫生问题 |
| 9 | [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | **P2** Agent 应阻止/劝阻 `git reset --force` 等破坏性行为，涉及数据库等资源时尤甚 |
| 10 | [#19561](https://github.com/google-gemini/gemini-cli/issues/19561) | "Tactful Extraction"：当前每 turn 约 36.6k tokens，大文件读取"消防水管式"灌入上下文，需建立 grep → 精读的分层提取策略 |

---

## 🛠 重要 PR 进展

| PR | 内容 |
|----|------|
| [#31034](https://github.com/google-gemini/gemini-cli/pull/31034) | **安全修复**：GEMINI.md `@import` 可绕过敏感路径限制，将 `.env`、`gha-creds-*.json` 泄露给模型，本 PR 强制路径校验 |
| [#31036](https://github.com/google-gemini/gemini-cli/pull/31036) | **安全修复**：封堵 Windows/POSIX shell 命令分类器漏洞，工作区外的文件读取与目录枚举不再绕过确认 |
| [#31018](https://github.com/google-gemini/gemini-cli/pull/31018) | CI：npm 发布流程从 Wombat Dressing Room 迁移至 Google OSS Exit Gate（WIF 认证） |
| [#31035](https://github.com/google-gemini/gemini-cli/pull/31035) | 修复沙箱流式读取中多字节 UTF-8 字符跨 chunk 被截断导致的静默乱码 |
| [#30932](https://github.com/google-gemini/gemini-cli/pull/30932) | 修复并发会话清理误删活动会话文件（含子代理文件），并支持恢复元数据头 + 缓存消息 |
| [#30883](https://github.com/google-gemini/gemini-cli/pull/30883) | 安全加固：stdio MCP 服务器纳入沙箱 + 强制 extension 启用限制 |
| [#30841](https://github.com/google-gemini/gemini-cli/pull/30841) | 消除本地 shell 输出导致的 untrusted flag 误报（中断 YOLO/AUTO_EDIT 运行），同时不放松安全检查 |
| [#30690](https://github.com/google-gemini/gemini-cli/pull/30690)（已关闭） | 修复 `mcp add/remove` 将其他 MCP 服务器的 `$VAR` 占位符展开后写盘，可能导致密钥落盘的隐患 |
| [#30535](https://github.com/google-gemini/gemini-cli/pull/30535) | 非交互模式支持 `/skill-name` 激活技能，补齐 headless 场景的技能调用缺口 |
| [#30516](https://github.com/google-gemini/gemini-cli/pull/30516) | WSL2 下 `Alt+V` 图片粘贴静默失败修复：WSLg 剪贴板检测 + BMP 回退 |

---

## 📈 功能需求趋势

1. **Subagent 体系成熟化**（绝对主线）：可见性（#22598 轨迹分享）、后台化（#22741）、并行协作（#18287）、eval 体系（#22601）、示例库（#18283, #22600）全面铺开，workstream-rollup 标签覆盖绝大多数 Issue
2. **代码探索智能化**：AST 感知读取/搜索/映射（#22745 系列）、Tactful Extraction 分层读取（#19561）、codebase_investigator 重构（#18282）
3. **安全与防护**：零依赖沙箱（#19873）、破坏性行为防护（#22672）、任务追踪持久化替代 WriteToDo（#18836, #21000）
4. **上下文成本控制**：token 节省贯穿多个提案，36.6k tokens/turn 的基线被视为优化目标

## ⚠️ 开发者关注点

- **可靠性信任危机**：subagent“假成功”上报（#22323, #21983）让用户难以判断任务真实完成状态——这是当前最高优先级的痛点
- **工具/技能调度不足**：模型不主动使用已配置的 skills 与 subagents（#21968），编排能力需系统性提升
- **工具数量上限**：128+ 工具触发 400 错误（#24246），重度自定义配置用户受阻
- **工作区卫生**：临时脚本散落各处（#23571）、破坏性 git 操作（#22672）
- **Linux/WSL 兼容性**：Wayland browser agent 失败、WSL2 剪贴板问题持续存在
- **交互式命令卡死**：创建 vite 应用等交互式 prompt 导致 agent 挂起（#22465）

> 💡 **总体判断**：Gemini CLI 正处于从“能力可用”向“可靠性可信”演进的关键阶段——安全 PR 密集落地表明团队在收紧防护面，而 Subagent 相关 Issue 的大量滚动更新预示 2027 年初将有该方向的集中发力。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-24 | 数据来源：github.com/github/copilot-cli**

---

## 1. 今日速览

Copilot CLI 发布新版本 **v1.0.130-6**（修复与变更），但社区反馈该版本仍存在 MCP skill 权限提示误触发的问题（#5846）。过去 24 小时共有 23 条 Issue 更新，焦点集中在 **MCP/OAuth 认证回归**、**Windows 环境兼容性**以及 **session/权限管理体验**上。无 PR 更新。

---

## 2. 版本发布

- **v1.0.130-6**：修复与变更（官方未提供详细 changelog）
  - 注意：新版本发布当天即有用户报告 MCP skill 审批提示在无关工具调用中反复出现（#5846），提示该问题可能未被此次更新覆盖。

---

## 3. 社区热点 Issues（精选 10 条）

| # | Issue | 重要性分析 |
|---|-------|-----------|
| 1 | [#5846](https://github.com/github/copilot-cli/issues/5846) MCP skill 审批提示在无关工具调用中反复弹出 | 🔥 当日新报，直接关联最新版本 v1.0.130-6，属权限流程的可用性回归 |
| 2 | [#5848](https://github.com/github/copilot-cli/issues/5848) `copilot -p` 非交互模式下 1.0.129 无法使用已保存的 MCP OAuth 登录 | 明确的版本回归（1.0.128 正常），阻塞 CI/自动化场景，优先级高 |
| 3 | [#5830](https://github.com/github/copilot-cli/issues/5830) MCP 来源的 Skills 使用独立的权限/信任模型 | 同一任务走 MCP 工具只需 1 次审批，走 skill 需 3 次，模型不一致的架构问题 |
| 4 | [#5836](https://github.com/github/copilot-cli/issues/5836) 超大 session 在 v114 之后版本恢复时终端近乎卡死 | 严重性能回归，单键延迟达一分钟，影响重度用户 |
| 5 | [#5611](https://github.com/github/copilot-cli/issues/5611) macOS Entra 登录窗口无法键盘输入/粘贴 | 累计 18 条评论、4 👍，影响企业用户登录，长期未解 |
| 6 | [#5580](https://github.com/github/copilot-cli/issues/5580) Windows sandbox 即使已加白名单仍阻断 TCP 直连 | `AccessDenied (10013)` 错误，影响内网 Nexus 等私有服务的使用 |
| 7 | [#5840](https://github.com/github/copilot-cli/issues/5840) Windows 新 session 反复触发 Azure DevOps MCP 浏览器登录 | 企业 Azure DevOps 用户高频痛点，令牌被拒后重登 |
| 8 | [#5443](https://github.com/github/copilot-cli/issues/5443) 不活跃 session 的 git worktree 未释放，磁盘占用持续膨胀 | 长期资源泄漏类问题，多 session 用户磁盘压力显著 |
| 9 | [#334](https://github.com/github/copilot-cli/issues/334) [已关闭] Shell 补全支持 | 12 👍 的老牌功能需求关闭，或已落地，值得关注后续版本 |
| 10 | [#5839](https://github.com/github/copilot-cli/issues/5839) 投诉 Copilot 默认作为 git commit co-author 署名 | 涉及代码归属与默认行为的产品哲学讨论，社区敏感话题 |

---

## 4. 重要 PR 进展

过去 24 小时**无 PR 更新**，本节省略。

---

## 5. 功能需求趋势

从近期 Issues 提炼出社区最关注的功能方向：

1. **MCP 生态成熟度**（#5830、#5840、#5846、#5848）：MCP 已成最大需求与问题集中地——OAuth 认证持久化、权限模型统一、skill 审批去噪。
2. **Session 与资源管理**（#5443、#5836、#4704）：worktree 回收、大 session 性能、按 cwd 过滤 `/resume` 列表。
3. **Windows 企业部署**（#5847、#5841、#5580）：Intune/MS Store 分发、非 ASCII 路径、沙箱网络策略，企业环境是明显短板。
4. **多任务/后台代理协作**（#5838、#5508、#5715）：共享 `COPILOT_HOME` 的锁竞争、通知延迟、自定义桌面通知。
5. **透明度与可控性**（#5835、#5839）：autopilot 续跑上限提示、co-author 默认开关，用户要求对自动化行为有更清晰的知情权。

---

## 6. 开发者关注点

- **认证体验是最集中的痛点**：Entra 登录窗口无响应（#5611）、非交互模式 OAuth 回归（#5848）、重复浏览器登录（#5840）横跨 macOS 与 Windows，企业 SSO 用户受阻严重。
- **版本回归频发**：v1.0.129/130 连续出现 MCP 与大 session 回归，建议生产环境用户升级前保留旧版本回退能力（1.0.128/114 被多次确认为正常版本）。
- **Windows 一等公民地位仍待加强**：近半数新 Issue 涉及 Windows 特有问题（沙箱、锁超时、路径编码、企业部署）。
- **权限审批噪音**：MCP skill 相关的三条 Issue 均指向同一根因——审批粒度过粗，长期会侵蚀用户对 agent 自动化的信任。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**2026-12-24** | 数据来源：github.com/anomalyco/opencode

---

## 一、今日速览

OpenCode 今日发布 **opencode-native 0.1.0-preview.9**，Rust 编写的全新终端客户端持续推进。过去 24 小时社区讨论热度最高的仍是 **Zen 免费层（Free tier）问题**（#59387，511 条评论），同时一批高质量 bug 报告被快速修复关闭，包括 MCP 客户端无超时、Desktop 渲染崩溃等核心问题。多个功能 PR 活跃更新，涉及模型容错回退、多用户登录架构和本地化。

---

## 二、版本发布

### cli-rs-v0.1.0-preview.9: opencode-native 0.1.0-preview.9
- **定位**：全新 Rust 编写的终端客户端，外观与操作体验对齐 `opencode` TUI，复用同一服务端（已包含在下载中）。
- **状态**：预览版。已在 Linux x64 实测，并在 CI 中于 Linux/Windows 跑完完整测试套件；macOS/Windows 支持说明未完整展示（见摘要截断）。
- **意义**：Rust 重写标志着性能与启动速度方向的长期投入，但跨平台稳定性仍需验证。

---

## 三、社区热点 Issues

| # | Issue | 重要性 |
|---|-------|--------|
| 1 | [#59387](https://github.com/anomalyco/opencode/issues/59387) Zen 免费层问题汇总帖 | **今日最热**（511 评论/37 👍）。集中收录"Free usage exceeded"、配额重置失效、旧版客户端不可用等付费墙相关反馈，是官方指定的报告入口，免费层体验是当前社区最大不满来源 |
| 2 | [#48991](https://github.com/anomalyco/opencode/issues/48991) 瞬时错误/超时可配置模型回退 | 14 评论，明确 supersedes #7602 及被自动清理的 PR #20105，凝聚了两年讨论，是模型容错方向最成熟的需求 |
| 3 | [#75500](https://github.com/anomalyco/opencode/issues/75500) MCP 客户端无每请求超时 | 已关闭。MCP 服务器重启/断连会导致工具调用永久挂起，涉及 v2 macOS，属架构级缺陷，快速关闭说明修复积极 |
| 4 | [#75491](https://github.com/anomalyco/opencode/issues/75491) Desktop paint 运行时 panic | 已关闭。安装 GUI 插件 slot 时触发原生渲染 panic（keep/slices.rs:69），高严重度，跨 Linux/Windows |
| 5 | [#75727](https://github.com/anomalyco/opencode/issues/75727) 免费配额耗尽时 UI 损坏 | 免费配额流式中耗尽导致用户 prompt 消失、错误信息并入前一条 assistant 气泡，污染消息历史——免费层问题进一步影响数据展示层 |
| 6 | [#75696](https://github.com/anomalyco/opencode/issues/75696) 数字渲染损坏 | 已关闭。跨多个模型/主机出现数字被插入空格、连字符、点号（如 `He-111`），用户锁定 OpenCode 为根因，渲染层值得关注 |
| 7 | [#73570](https://github.com/anomalyco/opencode/issues/73570) 已完成的 subagent 仍显示运行中 | 后台 subagent 任务成功结束后 `job` 表状态不更新，Web/Desktop UI 永久显示为活跃且计时器持续增长，影响任务可观测性 |
| 8 | [#75692](https://github.com/anomalyco/opencode/issues/75692) 粘贴图片破坏会话 | 已复现。Nemotron 3.5 Super VL Free 粘贴图片后端点不可达，纯文本也失败，只能新建会话丢失上下文 |
| 9 | [#56313](https://github.com/anomalyco/opencode/issues/56313) 非 service 启动跳过重启连续性 | 挂起的会话与后台 subagent 任务在进程重启后永久搁浅，服务生命周期管理盲区 |
| 10 | [#74339](https://github.com/anomalyco/opencode/issues/74339) Web canvas 化后 Vimium 无法滚动 | 2.6.6 起 canvas 渲染 + `overflow: hidden` 破坏浏览器原生滚动/无障碍滚动目标，标记为回归 |

**其他值得留意**：模型分层调用需求（[#64070](https://github.com/anomalyco/opencode/issues/64070)）、iOS 后台会话删除不同步（[#75387](https://github.com/anomalyco/opencode/issues/75387)）、OpenAPI 文档未描述 `media:` 引用（[#64246](https://github.com/anomalyco/opencode/issues/64246)）。

---

## 四、重要 PR 进展

| # | PR | 内容 |
|---|-----|------|
| 1 | [#75749](https://github.com/anomalyco/opencode/pull/75749) 仅对显式 prompt cache 模型自动预热 | 修复 #70843 的重新提交版本：无显式缓存标记的模型跳过自动预热，无覆盖配置时使用最短缓存 TTL |
| 2 | [#75746](https://github.com/anomalyco/opencode/pull/75746) 停止已归档会话的预热 | 已合并。归档会话不再触发 prompt-cache 预热及 context/compaction/generate 调度 |
| 3 | [#75752](https://github.com/anomalyco/opencode/pull/75752) cli-rs JS 兼容层修复 | 修复 `opencode-native` 丢弃 JS 插件 slot 根布局属性（`flexGrow`、`width`）的问题，与今日新预览版直接相关 |
| 4 | [#75726](https://github.com/anomalyco/opencode/pull/75726) Code Mode shell 超时去 cap 正式发布 | 移除 `codemode_shell_timeout` feature flag，`tools.shell` 超时行为正式落地 |
| 5 | [#73030](https://github.com/anomalyco/opencode/pull/73030) Mistral 工具调用 ID 前缀冲突 | 修复 OpenAI 兼容层将 Mistral 系列 tool call ID 截断至 9 字符导致的并行调用冲突 |
| 6 | [#70391](https://github.com/anomalyco/opencode/pull/70391) 后续 prompt 建议（ghost text） | TUI 与 Desktop/Web 空 composer 中显示灰色的 follow-up 建议，体验类大功能 |
| 7 | [#65871](https://github.com/anomalyco/opencode/pull/65871) / [#65872](https://github.com/anomalyco/opencode/pull/65872) 本地多用户登录架构 | 三 PR 系列前两件：核心身份状态 + HTTP 账户端点/中间件（支持共享密码或本地会话 token），多用户支持迈出实质一步 |
| 8 | [#67583](https://github.com/anomalyco/opencode/pull/67583) 自动压缩阈值设置 | `compaction.buffer` 从改配置文件提升为 Settings UI 可调项 |
| 9 | [#75494](https://github.com/anomalyco/opencode/pull/75494) 解包嵌套 variant options | 已合并。修复嵌套 `options` 原样透传导致上游 API 400 错误 |
| 10 | [#75750](https://github.com/anomalyco/opencode/pull/75750) / [#75754](https://github.com/anomalyco/opencode/pull/75754) Desktop 窗口失焦时禁用标签悬停预览 | 两连 PR 修复失焦状态下 hover 预览误触发，并保留 Drive/暖标签预览 |

**其他**：Recent 按项目分组（[#72957](https://github.com/anomalyco/opencode/pull/72957)，已合并）、v1 回补快速命令输出丢失修复（[#73622](https://github.com/anomalyco/opencode/pull/73622)）、加利西亚语本地化（[#66581](https://github.com/anomalyco/opencode/pull/66581)）。

---

## 五、功能需求趋势

从 Issue 全集提炼，社区最关注的方向依次为：

1. **模型容错与路由**——最集中的需求簇：可配置 fallback（#48991）、每会话 failover 队列（#67686）、模型分层 smart/cheap/fast（#64070）、扩展 Model Roles + 有序回退（#70130）。社区明确希望 OpenCode 自主管理多模型降级策略。
2. **免费层/付费体验**——#59387 汇总帖持续发酵，加密货币支付（#23153）以 79 👍 高赞关闭，付费墙相关摩擦是社区情绪主导因素。
3. **后台任务与 subagent 可观测性**——状态不更新（#73570）、inbox 完成事件滞留（#75693）、通知可交互打开任务输出（#62645）、重启连续性（#56313）。
4. **插件生态深度**——向插件暴露 LSP runtime（#51416，已交付）、diff 行选择与内联评审注解（#72918）、Excalidraw 图表内联渲染（#17535，已关闭）。
5. **渲染层迁移阵痛**——Web canvas 化（2.6.x）带来滚动惯性丢失、Vimium 兼容、辅助功能回归等连锁问题。

---

## 六、开发者关注点

- **稳定性信任度**：用户已能跨模型/主机定位 OpenCode 自身为渲染 bug 根因（#75696），输出正确性是硬底线。
- **会话与上下文保存**：多条报告的最终损失都是"只能新建会话、丢失全部上下文"（#75692 等），上下文持久性是最大痛点之一。
- **挂起/无响应场景普遍存在**：MCP 无超时（#75500）、subagent 状态僵死（#73570）、启动路径差异导致会话搁浅（#56313）——生命周期与超时治理是核心工程短板。
- **自动化清理 bot 的副作用**：多个 PR/Issue 被自动关闭后需人工重开（#66581、#65820、#48991 引用的 #20105），bot 策略正在损失有效社区贡献。
- **客户端碎片化测试成本**：Desktop/Web/TUI/iOS/cli-rs 多端并行，跨端一致性（如 iOS 后台同步 #75387）问题频发；opencode-native 的跨平台成熟度是近期重点观察对象。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-24

## 一、今日速览

今日无新版本发布。社区焦点集中在两处：Managed Agent Server 性能优化成为最活跃方向（#20962、#21906、#21907 等“measure-first”系列提案持续发酵）；同时 CI 稳定性问题突出，多个 CI 失败追踪 Issue 累计数百条评论，测试基础设施可靠性成为维护瓶颈。PR 方面，wenshao 贡献的 Web Shell 语音听写与表格分析系列及 Managed Agent 会话恢复功能进展显著。

## 二、版本发布

过去 24 小时无新 Release。（注：Bun AOT 预览 `bun-aot-preview-v0.30.8` 已通过 P0/P1 资格验证，见 Issue #21902 的 Stage 2 规划。）

## 三、社区热点 Issues

1. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)**（226 评论，已关闭）— 主 CI 失败追踪，"Provisional"（分支已推进、待最新 run 结果）模式下反复更新，高评论量反映 CI 报告噪音是社区最大痛点之一。

2. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)**（139 评论，已关闭）— E2E 测试 CI 失败，同样为自动机器人追踪 Issue，E2E 稳定性长期受关注。

3. **[#21246](https://github.com/QwenLM/qwen-code/issues/21246)**（87 评论，仍开放）— Managed Agent gate 失败：`ManagedExtensionTransportTest.concurrent409Retries`，涉及 409 重试与新 epoch 确认的并发语义，是当前最需人工分流的 CI 问题。

4. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962)**（60 评论，开放）— Managed Agent 每 Turn Session 锁的负载测试提案，“测量优先”方法论获得大量讨论，是多租户性能系列的根 Issue。

5. **[#21166](https://github.com/QwenLM/qwen-code/issues/21166)**（61 评论，开放）— Managed Agent gate 失败：私有策略 pin 与公共 replay 隔离测试，涉及安全语义，不可轻关。

6. **[#21906](https://github.com/QwenLM/qwen-code/issues/21906)**（11 评论，P1）— 批量突发时跨租户公平调度 Hosted Turns，直击多租户公平性与资源分配核心难题。

7. **[#21907](https://github.com/QwenLM/qwen-code/issues/21907)**（6 评论，P0，已关闭）— 降低每 Hosted Turn 的 journal 事务与流式推送成本，P0 级别显示官方对首字延迟/成本权衡的高度重视。

8. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476)**（13 评论，P1，进行中）— `qwen serve` 迁移到独立包 `@qwen-code/serve`（当前 CLI 包内 197 个模块依赖它），重大架构重构追踪。

9. **[#22142](https://github.com/QwenLM/qwen-code/issues/22142)** / [#18724](https://github.com/QwenLM/qwen-code/issues/18724) — PR #15924（memory 提取稳定窗口，解决 #15493 滑动 40 条目重复前缀成本）可合并但卡在工作流审批与维护者 review，社区贡献者再次升级催审。

10. **[#22146](https://github.com/QwenLM/qwen-code/issues/22146)**（P2，开放）— `qwen serve` 中重复启用已连接的 MCP server 反而使其工具从活跃会话中消失（返回 `ok: true` 但工具调用失败），典型的共享 MCP 池状态管理 bug。

## 四、重要 PR 进展

1. **[#22173](https://github.com/QwenLM/qwen-code/pull/22173)**（wenshao）— Web Shell 表格图表可驻留对话旁，编辑提问时保持选中数据点可见，提升数据工作流体验。

2. **[#22136](https://github.com/QwenLM/qwen-code/pull/22136)**（wenshao）— Live 语音静音/挂断即时停止音频发送，并防御过期握手事件抢占活跃通话。

3. **[#22183](https://github.com/QwenLM/qwen-code/pull/22183)**（wenshao）— 支持 worktree 会话跨工作区迁移并优化 Move UX，补齐 Git-worktree 工作流的关键缺口。

4. **[#22185](https://github.com/QwenLM/qwen-code/pull/22185)**（doudouOUC，今日新开）— External worker 原地重启后恢复 MCP 和 Hook 会话，覆盖扩展包来源，提升 Managed Agent 容错性。

5. **[#22184](https://github.com/QwenLM/qwen-code/pull/22184)**（wenshao）— 语音听写独立作用域设置：显式开关、hold/tap 控制、语言字段，选择模型不再自动开启麦克风。

6. **[#21959](https://github.com/QwenLM/qwen-code/pull/21959)**（wenshao）— Event Inbox 堆叠系列 Wave 2：每 prompt ACP 无工具上限与持久原生 turn 标识（Wave 1 栈已合入 main）。

7. **[#21766](https://github.com/QwenLM/qwen-code/pull/21766)**（wenshao）— SSH_LOCAL 存储上的会话级 Git worktree，远程 Linux/macOS 主机获得隔离执行能力。

8. **[#21807](https://github.com/QwenLM/qwen-code/pull/21807)**（wenshao）— 外部工作区 companion 基础设施：私有 owner 隔离 + 确认恢复，附真实 Spring Boot + MySQL 8.4 验证证据。

9. **[#22070](https://github.com/QwenLM/qwen-code/pull/22070)**（romainhedouin）— 会话导出保留 Teammate turn 标记，单字段修复 + 回归测试，防止跨工作区移交丢失协作上下文。

10. **[#21898](https://github.com/QwenLM/qwen-code/pull/21898)**（wenshao）— 定时任务 webhook 触发器、投递日志与起始模板，前后对比均在真实 Chromium 中取证。

## 五、功能需求趋势

- **Managed Agent / serve 性能与多租户**：锁粒度、公平调度、journal 成本、CPU 热点（#20962/21906/21907/22043/22042）——"measure first" 成为社区方法论共识，为最密集的需求方向。
- **Web Shell 体验精细化**：时区标注（#22128）、侧边栏宿主操作（#22032）、Markdown 行内批注（#17054）、连接池限制（#13908）。
- **后台任务与会话管理可靠性**：通知跨会话串扰（#21886）、loop_wakeup 丢失（#15576）、会话列表可发现性（#12576）。
- **内存/上下文成本优化**：分块压缩（#21805）、稳定提取窗口（#22142）、自动提取防日志膨胀（#21638）。
- **打包与启动性能**：Bun AOT Stage 2（#21902）、遥测 header（#22122）。
- **国际化**：session recap 语言匹配（#11847，P3）。

## 六、开发者关注点

1. **CI 稳定性是最大痛点**：CI 失败机器人 Issue 累计 500+ 评论，"Provisional" 报告噪音高，E2E 与 Managed Agent gate 间歇性失败频发，测试稳定性需系统性投入。
2. **贡献卡在人工 review**：多个 mergeable PR（如 #15924）长期等待维护者审批，reviewer 带宽不足，社区贡献者被迫反复开 issue 升级催审。
3. **多租户托管场景的工程深度**：并发锁、公平调度、epoch 确认、租户隔离等议题吸引大量技术讨论，说明 Managed Agent Server 正走向生产化。
4. **非交互/无人值守运行可靠性**：上游 malformed tool call 直接中止 unattended run 无重试（#22078）、本地模型重复无操作命令无防护（#22126），unattended 场景的容错需求持续出现。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*