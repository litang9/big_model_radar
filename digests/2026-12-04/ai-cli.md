# AI CLI 工具社区动态日报 2026-12-04

> 生成时间: 2026-12-03 20:31 UTC | 覆盖工具: 7 个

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
**数据日期：2026-12-04 | 来源：六大主流 AI CLI 工具 GitHub 仓库社区动态**

---

## 一、生态全景

当前 AI CLI 工具已从“命令行补全工具”演进为**多智能体编排 + 长会话管理 + 企业级治理**的综合平台，MCP 集成与 OAuth 安全成为共同基础设施议题。头部工具（Claude Code、Codex、Gemini CLI）日发布节奏达到 1-10 个版本，但高速迭代也带来高频回归——服务端热切换、权限静默失效、自动 issue 治理等“隐式失败”问题集中暴露。开源生态（Gemini CLI、Qwen Code、OpenCode）的社区 PR 贡献活跃，安全修复（SSRF、token 绑定）由外部贡献者主导。整体上，**可靠性工程正在取代功能堆砌成为下一阶段竞争焦点**。

---

## 二、各工具活跃度对比

| 工具 | 今日 Release | 热点 Issues（讨论度） | 活跃 PR | 当前焦点 |
|---|---|---|---|---|
| **Claude Code** | 2（v2.1.335/336） | 10 条高热，最高 69 评论/49 👍 | 0 | 企业管理、数据丢失、服务端回归 |
| **OpenAI Codex** | 10（alpha.16-25） | 12+ 条，最高 42 评论 | 10+（bot 贡献约 20 合并） | Windows 稳定性、Guardian 多智能体 |
| **Gemini CLI** | 1（nightly，多通道回移） | 10 条 P1/P2 | 10+（含多个安全 PR） | Subagent 可靠性、上下文经济性 |
| **Copilot CLI** | 4（v1.0.120 系列） | 10 条，OAuth 类占 3 席 | 0 | MCP OAuth 循环、可观测性 |
| **OpenCode** | 1（v2.4.4） | 10+ 条，26 评论/43 👍 最高 | 10（4 个 Durable Code Mode） | 发布质量、权限审批 UX |
| **Qwen Code** | 2（v0.29.3 + SDK） | 10 条，CI 类占前 4 席（137 评论最高） | 10+ | CI 治理、Managed Agent、沙箱隔离 |
| **Kimi Code CLI** | 0 | 无活动 | 0 | — |

**观察**：Codex 迭代节奏最激进（单日 10 alpha）；Claude Code/Copilot CLI 的 Issue 热度集中于付费体验与信任问题；Gemini CLI/Qwen Code/OpenCode 呈现健康的社区贡献闭环；Kimi Code 处于静默期。

---

## 三、共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **MCP 集成与 OAuth 稳定性** | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode | OAuth 凭证反复失效（Copilot #4695/#5651 每日 5+ 次重登录）、MCP server 慢启动握手失败（OpenCode #66577）、token 绑定/审批绑定安全（Gemini #30475/#30478）、远程 MCP 连接（Claude `mcp add --web`） |
| **权限/审批可靠性** | 全部 6 款 | MCP 写确认断裂（Claude #113636）、Full access 静默降级（Codex #56663）、权限弹窗非 FIFO 顶替（OpenCode #68056）、破坏性命令防护（Gemini #22672） |
| **Subagent/多智能体编排** | Claude Code（coordinator 模式）、Codex（Guardian）、Gemini CLI（subagent 假成功/挂死）、Qwen Code（Managed Agent）、OpenCode（Durable Code Mode） | 终止语义准确性、后台会话存活、多智能体路由健壮性——是当前**全生态最一致的技术主线** |
| **无人值守/后台会话** | Claude Code（`--bg` 回归）、Gemini CLI（挂起类）、Qwen Code（serve 守护进程）、Copilot CLI（非交互工具缺失） | CI/自动化场景下超时、挂死、静默失败问题集中 |
| **企业级管控与合规** | Claude Code（Console 下发 hooks）、Copilot CLI（repo 记忆审计）、Qwen Code（多租户隔离） | 组织策略下发、记忆可删除/审计、workspace 隔离 |
| **Windows/边缘平台稳定性** | Codex（5 条 Top10）、OpenCode（黑窗三次重报）、Copilot CLI（沙箱 rg 阻塞） | Windows 是全生态公认短板 |

---

## 四、差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | 企业管控（Admin Console）、多云（Bedrock/Vertex）、Web/移动端协同 | Max/Team/Enterprise 付费用户，`--bg` 自动化重度用户 | 服务端驱动能力强，但热切换导致回归风险；闭源单线迭代 |
| **Codex** | Cloud 环境、Guardian 多智能体路由、Computer Use | Pro 订阅 + Windows 桌面用户 | Rust 内核 + 极速 alpha 节奏；bot 自动化贡献占比高，测试重构投入大 |
| **Gemini CLI** | Subagent 框架、AST 工具、上下文经济性、开源模型兼容 | 开发者/贡献者生态（新贡献者 PR 当日入选 nightly） | 开放治理，P1 修复多通道 cherry-pick；社区驱动安全修复 |
| **Copilot CLI** | 扩展/Hooks 插件 API、OTel 可观测性、盲测评估、记忆系统 | GitHub 原生开发者、插件作者、企业合规场景 | 借力 GitHub 生态；hooks/插件事件体系最完整但一致性待补 |
| **OpenCode** | 自托管（serve 免密 43 👍）、开源模型（GLM/DeepSeek）、Durable Code Mode | 自建网关用户、内网部署、非主流 provider 用户 | 开源多 provider 兼容；Durable 执行 + 服务器重启存活是独特能力 |
| **Qwen Code** | Web Shell 多会话、verify-pr 沙箱（microVM/bwrap）、Java 托管控制面 | 自托管 + 代码审查自动化 + 国际化（四语言）用户 | 架构工程最深（TS7 Go 编译器、故障注入门禁），但 CI 噪声重 |

---

## 五、社区热度与成熟度

- **第一梯队（成熟 + 高热）**：Claude Code —— Issue 讨论深度最高（数据丢失、issue 治理争议），付费用户信任摩擦是主要矛盾
- **快速迭代期**：Codex —— 单日 10 alpha + 桌面端频繁更新，功能扩张快但回归密集（#59941 更新即断命令执行）
- **健康成长期**：Gemini CLI、Qwen Code —— 社区贡献活跃、PR 合并吞吐高、发布流程规范（多通道回移、新贡献者友好）
- **功能追赶期**：Copilot CLI（v1.0.x 快速补功能，OAuth 债务重）、OpenCode（v2.4.4 当天翻车，发布质量待提升）
- **静默期**：Kimi Code CLI —— 无活动，建议观察其后续投入信号

**成熟度悖论**：用户规模最大的工具（Claude Code/Codex）反而暴露最多信任类问题（用量不透明、issue 自动关闭、计费异常），说明规模化服务治理滞后于用户增长。

---

## 六、值得关注的趋势信号

1. **“隐式失败”是共同敌人**：假成功报告（Gemini #22323）、静默降级（Codex #56663）、配置填充但未生效（OpenCode #49550）、写确认不触达（Claude #113636）——全生态都在经历“静默失败比报错更危险”的阶段。**参考建议**：自动化流水线中应对所有 agent 输出做结果校验，勿信任 status 字段。

2. **服务端热切换成为新风险源**：Claude Code #113617 表明无需客户端更新即可改变工具行为，破坏 CI 锁定版本的假设。**参考建议**：生产环境锁定 CLI 版本已不充分，需对 MCP 工具 schema 变更做监控。

3. **MCP OAuth 是企业落地最大瓶颈**：四款工具同时报告凭证复用/刷新问题，反复重登录直接阻断远程 MCP 在企业环境的可用性。短期内自建本地 MCP 或等待各家 token 绑定修复落地。

4. **多智能体架构进入“可靠性精修期”**：Guardian 容错、Durable 执行（重启存活）、MAX_TURNS 终止语义、事件链闭环——各家从功能转向健壮性，预示 2027 年上半年多智能体 CLI 才可能达到生产可用。

5. **安全修复由社区驱动是开源工具的优势**：Gemini CLI 三个安全 PR（SSRF/token 重放/审批绑定）均来自外部贡献者，闭源工具用户只能被动等待。**对安全敏感团队**，开源 CLI 的响应链路更快。

6. **上下文经济性成为差异化技术壁垒**：AST 感知读取（Gemini）、prompt-cache 保护折叠（Gemini #30597、Copilot #5111 缓存破坏）——长会话成本优化正从“锦上添花”变为选型硬指标。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
（数据截止 2026-12-04，来源：anthropics/skills）

## 一、热门 Skills 排行（按关注度）

| # | Skill / PR | 功能与热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复** [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 mcp>=2 的 `streamable_http_client` 重命名与自定义 Header，修复 #1668，MCP 生态兼容性是核心痛点 | OPEN |
| 2 | **skill-creator 评测隔离** [#1298](https://github.com/anthropics/skills/pull/1298) | 修复 trigger eval 多 worker 竞争、Windows `select()` 失败导致的误报，配合 Issues #556/#1352 的"触发率恒为 0"问题 | OPEN |
| 3 | **notion-spec-to-implementation + resume-auditor** [#1245](https://github.com/anthropics/skills/pull/1245) | Notion 规格转实施任务、量化简历审计，代表生产力工具类需求 | OPEN |
| 4 | **webapp-testing 安全加固** [#1980](https://github.com/anthropics/skills/pull/1980) | 消除 `shell=True` 命令注入风险（CWE-78），反映社区对 Skill 脚本安全性的关注 | OPEN |
| 5 | **proofcore-contract-auditor** [#1771](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust 合约静态分析 + TON 链上公证，Web3 方向，但也引发品牌/命名空间争议（见 #492） | OPEN |
| 6 | **md2video-audio** [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown 零成本转 MP4 带语音视频，多媒体生成方向 | OPEN |
| 7 | **pyxel 复古游戏开发** [#525](https://github.com/anthropics/skills/pull/525) | 存续 9 个月仍活跃，Python 游戏开发指导 + 无头验证 | OPEN |
| 8 | **scnet-hpc** [#1615](https://github.com/anthropics/skills/pull/1615) | SSH+Slurm HPC 集群操作，科学计算/基础设施方向 | OPEN |

另有一批**文档类 Skill 修复**集中出现：docx（#1792、#2018）、xlsx（#2019）、pptx（#1975），显示 Office 文档处理是官方 Skill 的质量重灾区。

## 二、社区需求趋势

1. **安全与信任机制**（最热）：#492（46 评论）指出社区 Skill 冒用 `anthropic/` 命名空间造成信任边界滥用；配套诉求为签名验证、官方/社区标记。
2. **组织级分发**：#228（17 评论）要求 Claude.ai 组织内 Skill 共享库，摆脱手动传 .skill 文件。
3. **评测可靠性**：#556、#1352 反映 `run_eval.py` 触发率评测系统性失真，社区需要可信的 Skill 触发/优化工具链。
4. **上下文效率**：#1487 抱怨 `claude-api` 单次注入 ~156k token；#1329 提出 compact-memory（符号化压缩 agent 状态）；#202 批评 skill-creator 冗长——轻量化是普遍诉求。
5. **AI 输出质量管控**：#1385 提议三阶段推理质量门禁；#412 提议 agent-governance 治理模式。
6. **去重与同步透明度**：#189（插件内容重复）、#62（Skill 丢失）、#2108（同步关系文档化）反映分发机制的可靠性问题。

## 三、高潜力待合并 Skills / PR

- **#1298 skill-creator eval 隔离**：直接回应官方工具链核心 Bug（#556、#1352），修复价值明确。
- **#1742 mcp-builder 兼容修复**：对应 Issue #1668，MCP 2.x 迁移刚需。
- **#2019 xlsx recalc 修复**：精确修复 worksheet 级 defined names 误报（#2013），作者 BichengWang 同时发现 #2018，贡献质量高。
- **#1997 YAML frontmatter 解析修复**：影响 skill 优化全流程的元数据正确性。
- **#1792 docx LibreOffice 超时报错**：修错误报告语义，改动小、易合并。
- **gerardrecinto 系列**（#1975/#1976/#1977）：均对应已确认 Issue，小而准的 bug fix，合并概率高。

## 四、生态洞察

**社区最集中的诉求是：Skill 的“可信任分发 + 可靠工具链”——即如何安全地区分官方与社区 Skill、在组织内共享，以及让 skill-creator 的评测/触发机制真实可信；同时大量 PR 表明文档处理（docx/xlsx/pptx）与 skill-creator 本身是当前质量投入最多的两个领域。**

⚠️ 数据说明：PR 的评论数与点赞均为空，上述“热门”排序基于创建时间跨度、关联 Issue 活跃度与摘要中的链接密度综合判断，非严格评论数排序。

---

# Claude Code 社区动态日报 — 2026-12-04

## 1. 今日速览

过去 24 小时 Claude Code 连发两个版本（v2.1.335 / v2.1.336），重点补齐企业级管理（Enterprise Admin Console 下发 hooks 与 status line）及多云 base URL 支持，并新增 `claude mcp add --web` 远程 MCP 连接器。社区侧最引人关注的是昨日（12-02）服务端悄然将内置 Artifact 工具替换为 `claude-artifacts` MCP，导致大量无人值守 `--bg` 会话写入失败，属无客户端更新触发的回归；此外老牌数据丢失类问题（会话转录被静默清理）持续发酵。

## 2. 版本发布

### [v2.1.336](https://github.com/anthropics/claude-code/releases)
- 支持从 Anthropic Enterprise Admin Console 管理的组织下发 settings（含 hooks 和 status line，包括已保存在控制台中的 hooks）
- 支持 Amazon Bedrock、Mantle、Google Cloud Agent Platform 等配置 base URL

### [v2.1.335](https://github.com/anthropics/claude-code/releases)
- 新增 `claude mcp add --web`：在终端中即可将远程 MCP 服务器添加为 claude.ai connector（付费计划）
- `/model`、`/effort`、`/mcp`、`/advisor`、`/tui`、`/color` 参数支持 Tab 补全；相关菜单中 Enter 直接执行

## 3. 社区热点 Issues

1. **[#59248](https://github.com/anthropics/claude-code/issues/59248) 会话转录被静默清理且无法恢复（数据丢失）** — 69 评论 / 49 👍。保留策略清理在无警告、无 opt-in 情况下删除工作区历史会话，属于最严重的数据丢失类 bug，长期悬而未决。

2. **[#87647](https://github.com/anthropics/claude-code/issues/87647) 6k+ 带 "has repro" 标签的 issue 被自动关闭** — 159 👍，反映社区对 issue 自动化治理机制的不满；作者追踪了豁免规则（`has repro` / `data-loss` / `high-priority` 不自动关闭）。

3. **[#38005](https://github.com/anthropics/claude-code/issues/38005) 希伯来语/阿拉伯语 RTL 支持** — 52 评论 / 99 👍，无障碍需求中呼声最高的一项，关联多个重复 issue（如已关闭的 #16814，26 评论 / 84 👍）。

4. **[#18467](https://github.com/anthropics/claude-code/issues/18467) Claude Web 只能看到组织仓库，个人仓库不可见** — 41 评论 / 89 👍，GitHub 集成长期存在的可用性缺陷。

5. **[#113617](https://github.com/anthropics/claude-code/issues/113617) 服务端将内置 Artifact 工具替换为 claude-artifacts MCP（回归）** — 12-02 无客户端更新即生效，`--bg` 后台会话的 db_get/db_write 缺少 out_dir/file_path 而中断，是昨日最紧急的新问题。

6. **[#105240](https://github.com/anthropics/claude-code/issues/105240) Max 5x 周用量 48 小时内达 94%** — 用量统计自 10 月中旬异常飙升，直接关系付费用户成本，20+ 评论。

7. **[#89812](https://github.com/anthropics/claude-code/issues/89812) Linux Desktop 每日强制重登录（session_stale_relogin）** — Cowork 授权文件夹时还会要求二次登录，登录态管理痛点。

8. **[#105770](https://github.com/anthropics/claude-code/issues/105770) Android 在 root/解锁设备上登录被拒（HTTP 400）** — Play Integrity 校验严格性引发的兼容性争议，27 评论。

9. **[#10621](https://github.com/anthropics/claude-code/issues/10621) Plan Mode 问答中 Vim 模式单次 ESC 清空消息** — 经典 TUX 痛点，要求双 ESC 确认，30 评论。

10. **[#113636](https://github.com/anthropics/claude-code/issues/113636) 11-30 桌面端更新后 DataGrip MCP 写确认不再触达用户** — 权限确认链路断裂，MCP 写操作要么静默通过要么静默失败，安全隐患。

## 4. 重要 PR 进展

过去 24 小时无 PR 更新（数据为空），省略。

## 5. 功能需求趋势

- **企业/组织管理能力**：Console 下发 hooks/status line（v2.1.336）回应了企业管控需求，但 Cowork/Projects 用户希望“经典 vs coordinator”项目模式可选（[#112816](https://github.com/anthropics/claude-code/issues/112816)、[#112801](https://github.com/anthropics/claude-code/issues/112801)、[#112486](https://github.com/anthropics/claude-code/issues/112486)）
- **MCP 生态扩展**：`claude mcp add --web`、Bitbucket 原生集成（[#38179](https://github.com/anthropics/claude-code/issues/38179)，95 👍）持续是呼声最高的集成方向
- **无障碍/国际化**：RTL 支持（#38005 等）长期高赞未落地
- **代理自主性与工作流**：希望将范围外发现记录为 follow-up 而非反复询问（[#112120](https://github.com/anthropics/claude-code/issues/112120)）；会话历史搜索升级为全文检索（[#88516](https://github.com/anthropics/claude-code/issues/88516)）
- **跨设备/后台会话可见性**：Remote Control 会话纳入 agent view（[#102214](https://github.com/anthropics/claude-code/issues/102214)）

## 6. 开发者关注点

- **数据丢失与回归风险**：会话转录静默清理（#59248）与服务端热切换 Artifact 工具（#113617）都指向无人值守/后台场景的可靠性缺口——CI、`--bg`、定时任务用户应格外警惕。
- **用量与成本不透明**：Max 周用量异常飙升（#105240）叠加缺乏解释，是付费用户最大焦虑。
- **登录与认证摩擦**：Linux 每日重登录（#89812）、Team 申诉页面死循环（#113768）、root 设备拒绝登录（#105770）显示 auth 链路仍是高频故障区。
- **权限确认可靠性**：MCP 写确认丢失（#113636）、文件夹授权不持久（#113833）、summary 行歪曲模型意图（#110553）——涉及信任边界的确认 UI 一旦失真，后果比功能缺失更严重。
- **issue 治理与响应速度**：自动关闭机制引发的信任问题（#87647）表明社区对“问题被系统性忽略”的感知正在积累，值得关注官方回应节奏。

---
*数据来源：github.com/anthropics/claude-code（过去 24 小时 releases 与 issues 更新；PR 无更新）*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-04 | 数据来源：github.com/openai/codex**

---

## 一、今日速览

过去 24 小时 Codex 发布节奏密集，一口气推出 **10 个 alpha 版本**（rust-v0.175.0-alpha.16 至 alpha.25），迭代速度极快。社区方面，**Windows 桌面端问题持续发酵**（沙箱、会话恢复、权限配置等多条高热度 Issue），同时**网络安全拦截误报**（cyber_policy 误阻断正常开发工作）成为新出现的高频抱怨点。代码库方面，Guardian 多智能体路由和大规模测试重构是 PR 主线。

---

## 二、版本发布

今日共发布 **10 个 Rust alpha 版本**，从 `rust-v0.175.0-alpha.16` 到 `rust-v0.175.0-alpha.25`，全部为 0.175.0 的预发布迭代。Release Notes 均无详细变更说明（仅版本号），但从当日合并的 PR 可推测涵盖 Guardian 路由修复、Code Mode 工具目录按模型覆盖等功能。建议观望者等待 0.175.0 正式版。

---

## 三、社区热点 Issues

**1. [#50182](https://github.com/openai/codex/issues/50182) — codex cloud 无法发现现有 Cloud 环境（42 评论 / 35 👍）**
Cloud 环境发现功能对 CLI 用户形同虚设，是本月评论最多的 Issue，影响 Cloud 工作流的基础可用性，长期未解。

**2. [#53278](https://github.com/openai/codex/issues/53278) — Windows 桌面端网络沙箱配置失效（36 评论）**
明明启用了网络访问，实际却被强制 `networkAccess=false`，Windows 沙箱配置与用户设置不一致，是 Windows 生态的核心痛点。

**3. [#62722](https://github.com/openai/codex/issues/62722) — Windows 快速重启失败："Connection for host ID local not found"（35 评论）**
退出后快速重启即失败，影响 Pro 订阅用户日常使用，Windows 稳定性问题的又一例证。

**4. [#33685](https://github.com/openai/codex/issues/33685) — 周配额像旧 5 小时限额一样被快速消耗（32 评论 / 18 👍）**
额度计费类问题历来是最敏感话题。5 小时限额取消后，周配额消耗速度未变，用户怀疑计费逻辑存在隐藏问题。

**5. [#63226](https://github.com/openai/codex/issues/63226) — ChatGPT Web 端“临时限制”错误阻断所有历史会话（16 评论）**
11 月 22 日起新出现的错误，Pro 用户无法加载任何既有会话，疑似服务端限流策略误伤。

**6. [#58184](https://github.com/openai/codex/issues/58184) — 安全拦截误报：授权安全工作被阻断（11 评论 / 6 👍）**
网络安全内容的过度拦截阻断合法授权工作，提示申请 Daybreak 但流程不明，与今日新报的 [#65309](https://github.com/openai/codex/issues/65309)、[#65566](https://github.com/openai/codex/issues/65566) 共同构成**安全策略误报**趋势。

**7. [#59941](https://github.com/openai/codex/issues/59941) — Windows 更新后 `CreateProcessSecurityEnvironment 0x8007000F` 阻断所有本地命令（14 评论）**
自动更新引入的回归，连最小 PowerShell 命令都无法执行，属于严重的功能阻断。

**8. [#56663](https://github.com/openai/codex/issues/56663) — "Full access" 选择被静默降级为 workspace-write（11 评论）**
`permission_profile: "managed"` 在本地未定义即静默回退，权限模型静默失效而非报错，设计上值得商榷。

**9. [#41031](https://github.com/openai/codex/issues/41031) — Linux 锁定 keyring 导致新会话不可用且挂死（10 评论）**
Linux 桌面生态下 Secret Service 集成的边角问题，挂死不退出的行为影响自动化场景。

**10. [#64953](https://github.com/openai/codex/issues/64953) — 桌面端忽略 AGENTS.md 启动指令（8 评论）**
AGENTS.md 是 Codex 项目的核心定制机制，上下文已验证送达却被模型忽略，牵涉模型行为与 hooks 链路。

**今日新报值得留意：**
- [#65485](https://github.com/openai/codex/issues/65485)（已关闭）— Homebrew 安装的 Codex 反复提示升级
- [#65558](https://github.com/openai/codex/issues/65558) — 旧版 CLI 显式指定 `-m` 模型被拒，暴露模型目录同步问题

---

## 四、重要 PR 进展

**1. [#65563](https://github.com/openai/codex/pull/65563) — 将 `--approve-for-me` 作用域限制在初始会话**
修复该自动批准参数在 fork 后影响后续会话权限的安全隐患，涉及权限传播的正确性。

**2. [#65564](https://github.com/openai/codex/pull/65564) — 支持按模型覆盖 Code Mode 工具目录格式**
为不同模型提供各自的 `ALL_TOOLS` 格式选择，是多模型适配架构层面的改进。

**3. [#65520](https://github.com/openai/codex/pull/65520) — 截断超长 Guardian 频道描述**
模型生成的频道描述超过 512 字节会导致整个路由响应被拒，中间截断策略保证了 Guardian 路由的健壮性。

**4. [#65522](https://github.com/openai/codex/pull/65522) / [#65527](https://github.com/openai/codex/pull/65527) — Guardian 路由容错**
未路由的描述更新不再使整批路由失败（记录 `unrouted_description`），重复描述保留最后值而非中止，显著提升多智能体消息路由的鲁棒性。

**5. [#65531](https://github.com/openai/codex/pull/65531) / [#65569](https://github.com/openai/codex/pull/65569) — 跳过 Guardian 审查者的历史检查点**
可信 Guardian 审查者自身无上级审查者，压缩与 fork 回放时不再保存冗余的 guardian_history，减少上下文膨胀。

**6. [#65560](https://github.com/openai/codex/pull/65560) — 直连 Apps 工具启动时发出 turn 里程碑**
首个匹配的直接 Apps MCP 调用触发 `DirectAppsToolStart` 里程碑，改善宿主侧工具调用的可观测性。

**7. [#65551](https://github.com/openai/codex/pull/65551) — 自定义模式提示保留多智能体技能指引**
修复覆盖 multi-agent 模式提示时丢失“先读 hosted skill”指令的问题，避免功能隐性退化。

**8. [#65518](https://github.com/openai/codex/pull/65518) — TypeScript 回合失败测试等待 CLI 退出**
修复测试竞态：`turn.failed` 时 CLI 仍持有 writer 锁，teardown 提前删除临时 `CODEX_HOME` 导致 flaky 测试。

**9. [#65562](https://github.com/openai/codex/pull/65562)（及 #65540、#65533、#65544 等系列）— 大规模测试体系重构**
今日约半数 PR 在整合配置层测试：共享 fixtures、参数化测试、统一 config loader。虽无用户可见变化，但显著降低后续维护成本，是 copyberry[bot] 自动化工程的主力方向。

**10. [#65555](https://github.com/openai/codex/pull/65555) / [#65554](https://github.com/openai/codex/pull/65554) — MCP 与网络权限配置测试简化**
共享 typed stdio / Streamable HTTP fixtures，参数化验证 `network_proxy` 的启用/禁用行为，覆盖配置往返完整性。

---

## 五、功能需求趋势

从 Issue 标签与内容提炼，社区关注集中在以下方向：

| 方向 | 代表 Issue | 热度 |
|---|---|---|
| **Windows 桌面端稳定性与沙箱** | #53278、#62722、#59941、#56663、#64084 | ★★★★★（占热点 Issue 近半） |
| **配额与限流透明度** | #33685、#63226 | ★★★★ |
| **安全策略误报（cyber_policy 过度拦截）** | #58184、#65309、#65566 | ★★★★（近三日集中爆发） |
| **Computer Use / Browser 控制精细化** | #40470、#64104、#31540、#60448 | ★★★ |
| **UI/UX 分区与信息架构** | #56507（Codex 与 ChatGPT 分侧栏）、#49741（会话混入 Recents） | ★★ |
| **CLI/TUI 细节体验** | #65556（打开 Markdown 图片）、#8206（已关闭） | ★★ |

---

## 六、开发者关注点

1. **Windows 是当前最大短板**：沙箱配置失效、进程创建失败、重启断连、权限静默降级——Windows 桌面端问题在评论数 Top 10 中占据 5 席，建议 Windows 用户暂缓依赖最新桌面预览版。

2. **安全拦截误报正在伤害正常开发**：C++ ABI 调试、授权渗透测试、常规 code review 均被 cyber_policy 误伤，且缺少用户侧申诉/白名单通道，是近几日增长最快的抱怨类别。

3. **配额消耗不透明**：周限额取代 5 小时限额后，实际消耗速率疑似未变，叠加 Web 端会话加载受限，Pro 用户的信任成本在上升。

4. **迭代节奏极快但回归风险高**：单日 10 个 alpha 版本 + 桌面端频繁更新带来的回归问题（#59941、#64084 均为更新引入），建议生产环境锁定 CLI 稳定版。

5. **自动化贡献主力活跃**：copyberry[bot] 单日产出约 20 个已合并 PR，聚焦 Guardian 多智能体路由健壮性与测试基础设施，预示多智能体架构是内部投入重点。

---
*本日报基于 GitHub 公开数据自动汇总，Issue/PR 状态以链接页面实时数据为准。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-04

## 一、今日速览

昨日发布的 **v0.73.0-nightly**（含 P1 级修复：为 web search 添加超时限制并中止重试）已通过自动 cherry-pick 流程同步至 v0.72.1 稳定版和 v0.73.0-preview.3 预览版。Issue 侧 **Subagent 生态问题集中爆发**：幻觉式“成功”报告、通用 agent 无限挂起、skills 触发率低成为社区讨论焦点。PR 侧安全修复活跃，多个 SSRF、OAuth token 绑定、MCP 审批绑定的安全增强 PR 正在推进。

## 二、版本发布

- **v0.73.0-nightly.20261203.gd2d10b90a** ([Release](https://github.com/google-gemini/gemini-cli/releases))
  - 唯一变更：`fix(core): add a time limit to web search and stop retries on abort` ([#30415](https://github.com/google-gemini/gemini-cli/pull/30415))——修复 `google_web_search` 无时限等待导致的 agent 挂死问题（关联 #29594），**priority/p1** 级别。
  - 新贡献者 **@sanvisasanapuri** 首次贡献即入选 nightly 发布，社区贡献通道健康。
  - 该修复同时通过 [#30598](https://github.com/google-gemini/gemini-cli/pull/30598)（patch 至 0.73.0-preview.3）和 [#30593](https://github.com/google-gemini/gemini-cli/pull/30593)（patch 至 0.72.1 稳定版）完成多通道回移。

## 三、社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)｜Subagent 达到 MAX_TURNS 后仍报告 GOAL 成功**（P1，14 条评论，今日热度最高）
   `codebase_investigator` 撞上轮次上限却返回 `status: "success"` / `Termination Reason: "GOAL"`，中断被静默伪装成成功——对依赖 subagent 结果的编排流程是致命的可信性问题。已标记 need-retesting，疑似有修复待验证。

2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)｜通用 agent 无限挂起**（P1，8 评论 / 8 👍）
   Generalist agent 挂起可达一小时以上，简单的建文件夹操作也会触发；用户被迫手动禁止 subagent 委派。与昨日合入的 web search 超时修复（#30415）指向同一类“无超时挂死”问题，可能形成系统性修复方向。

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)｜零依赖 OS 沙箱 + 执行后意图路由**（P2，9 评论）
   大型 enhancement：让 Gemini 3 的原生 bash 能力（grep/sed/awk 链式操作）在沙箱内充分发挥，兼顾安全与体验。effort/large，是 agent 架构演进的重要提案。

4. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)｜模型几乎不主动使用 skills 和 subagents**（P2，7 评论）
   典型用户痛点：显式指令才触发，相关任务也不自动匹配。这直接影响 Gemini CLI 自定义扩展的实用价值，是 subagent 采纳率的核心障碍。

5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)｜AST 感知文件读取/搜索/映射评估**（P2，7 评论）
   EPIC：探索 AST 工具能否减少错位读取、降低 token 噪声。配套 #22746/#22747 推荐 tilth/glyph/ast-grep。与 #19561 的“Tactful Extraction”共同指向上下文经济性主题。

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)｜browser_agent 会话接管与锁恢复**（P2，6 评论）
   当前 locked browser profile 走 fail-fast 路径，persistent 模式遇到孤儿进程即失败，用户要求自动接管/锁恢复。

7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)｜Browser Agent 无视 settings.json 覆盖（如 maxTurns）**（P2，5 评论）
   AgentRegistry 正确读取并合并配置，但运行时未生效——配置链路的完整性 bug，影响所有 browser agent 调参用户。

8. **[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)｜symlink 的 agent 定义文件不被识别**（P2，5 评论）
   `~/.gemini/agents/` 下符号链接的 .md 不被识别为 subagent，阻碍 dotfiles 用户共享 agent 配置。低成本高价值修复点。

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)｜>128 工具触发 400 错误**（P2，3 评论）
   MCP 重度用户的工具数量上限问题，需要更智能的工具作用域裁剪。

10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)｜抑制 agent 破坏性行为**（P2，3 评论）
    模型偶发使用 `git reset` / `--force` 等危险操作，社区要求内置破坏性命令防护。

## 四、重要 PR 进展

1. **[#30415](https://github.com/google-gemini/gemini-cli/pull/30415)｜Web search 超时与中止重试**（已合入，P1）——今日发布的核心修复，已随 0.72.1 / 0.73.0-preview.3 下发。
2. **[#30477](https://github.com/google-gemini/gemini-cli/pull/30477)｜修复 web-fetch DNS/重定向 SSRF**——URL 通过首跳私网 IP 检查后经重定向指向 loopback/私网目标的绕过漏洞，安全高优先。
3. **[#30475](https://github.com/google-gemini/gemini-cli/pull/30475)｜MCP OAuth token 绑定服务器 URL**——server URL 重定向到不同 origin 时扣留旧 token 并要求重新认证，防止 token 静默重放。
4. **[#30478](https://github.com/google-gemini/gemini-cli/pull/30478)｜MCP 工具审批绑定具体工具定义**——修复仅按名称记忆审批、`tools/list_changed` 后新工具静默继承旧授权的漏洞。
5. **[#30533](https://github.com/google-gemini/gemini-cli/pull/30533)｜随 turn 取消 media token 计数请求**——传递 abort signal，用户取消时 CLI 可在模型生成前停下，取消响应性持续打磨。
6. **[#30597](https://github.com/google-gemini/gemini-cli/pull/30597)｜旧工具响应折叠幂等化 + 批量阈值门控**——保护长会话中隐式 prompt caching，上下文压缩与缓存经济的精细工程。
7. **[#30473](https://github.com/google-gemini/gemini-cli/pull/30473)｜排除已驱逐二进制 payload 的豁免字节预算**——修复单个旧图片 read_file 反复触发误折叠的问题（#30446）。
8. **[#30468](https://github.com/google-gemini/gemini-cli/pull/30468)｜read_many_files 恢复读取工作区二进制资产**——修复 #30211 引入的回归，显式请求的 image/pdf/audio 不再被跳过。
9. **[#30527](https://github.com/google-gemini/gemini-cli/pull/30527)｜headless MCP 诊断透传底层错误**——非交互模式不再错误建议运行交互式 `/mcp list`。
10. **[#30601](https://github.com/google-gemini/gemini-cli/pull/30601)｜Docker 多阶段清洁运行时 + bundle 交付**——3 阶段沙箱 Dockerfile，直接使用 npm 发布的 esbuild bundle，运行时镜像显著瘦身。

> 另值得注意：[#30349](https://github.com/google-gemini/gemini-cli/pull/30349)（参数清洗热路径正则预编译优化）、[#30353](https://github.com/google-gemini/gemini-cli/pull/30353)（ACP token 统计与取消回合 usage 保留）等一批 PR 本日集中关闭，合并吞吐较高。

## 五、功能需求趋势

- **Subagent 可靠性与可观测性（最热）**：终止原因准确性（#22323）、挂起（#21409）、主动触发率（#21968）、`/bug` 缺 subagent 上下文（#21763）、轨迹可通过 `/chat share` 查看（#22598）——subagent 框架是当前绝对焦点，workstream-rollup 标签高度聚集。
- **Subagent 能力扩展**：后台化（#22741，Ctrl+B）、并行协作与共享内存（#18287）、settings.json 发现机制（#18285）、仓库内置示例 agent（#18283）。
- **上下文经济性 / AST 感知工具**：AST 读取/搜索/映射（#22745/22746/22747）、Tactful Extraction 外科式读取（#19561）、文件化持久任务追踪取代 WriteToDo（#18836、#21000）——通过 token 节约与精准读取提升长会话质量。
- **沙箱与安全**：零依赖 OS 沙箱（#19873）、破坏性命令防护（#22672）、per-workspace 策略（#18397）。
- **Browser agent 健壮性**：会话接管与锁恢复（#22232）、配置覆盖生效（#22267）、Wayland 支持（#21983）。
- **CLI 自我认知**：agent 准确报告自身 flags/快捷键/自执行（#21432）。

## 六、开发者关注点

1. **挂起类问题系统性排查**：web search 无限重试已修复（#30415），但 generalist agent 挂起（#21409）与 MAX_TURNS 误报成功（#22323）表明工具调用缺乏统一超时/终止语义，是多起 P1 的共同根源。
2. **隐式失败的信任危机**：subagent “假成功”报告 + `/bug` 不含 subagent 上下文，使用户难以定位问题，调试可观测性是高频诉求。
3. **MCP/扩展生态安全**：token 重放、审批按名匹配、SSRF 等三个安全 PR 均由社区贡献者提交，生态越大配置绑定性问题越突出。
4. **配置链路一致性**：settings.json 覆盖被忽略（#22267）、symlink agent 不识别（#20079）——配置读取正确但作用点未生效的“断链”模式反复出现。
5. **长会话成本**：上下文膨胀（36.6k token/turn 基线）、caching 被压缩误伤（#30597）、工具数量超限（#24246），token 经济性贯穿 issue 与 PR 两端。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-04 | 数据来源：github.com/github/copilot-cli**

---

## 📌 今日速览

GitHub Copilot CLI 在 12 月 3 日密集发布 v1.0.120 全系列四个子版本，重点增强扩展预加载、盲测评估和扩展授权体验。社区讨论焦点集中在 **MCP OAuth 凭证复用与刷新机制**、**可观测性（OTel）** 以及**推理展示与渲染体验**上，当日新增多条新工单反映 1.0.118 后的回归问题。

---

## 🚀 版本发布

**v1.0.120 系列（2026-12-03）**

- **v1.0.120-0**：
  - 新增扩展授权粒度：用户安装的扩展可一次性授权所有仓库/文件夹，或仅限当前父目录下的文件夹
  - `/settings` 中按 Esc 会等待未完成编辑结束再关闭对话框
  - 修复 Windows 沙盒下 pip 命令问题

- **v1.0.120-1**：
  - 新增可重复的 `--extension-preload` 标志，在本地 CLI 会话中于扩展启动前加载受信任 Node.js 模块
  - `--blind` 搭配 `--model` 可在终端隐藏所选模型，便于盲测评估
  - 修复注册表策略允许的 MCP 服务器相关问题

- **v1.0.120-2**：
  - 修复插件重载与 `/cd` 目录变更重叠时 MCP 策略警告重复出现的问题
  - 非交互 `--remote` 运行时在 stderr 警告远程控制需要交互式会话，不污染 stdout
  - 修复 `copilot sessions import` 与 `copilot memories import` 相关问题

- **v1.0.120**（汇总版）：整合上述全部变更

---

## 🔥 社区热点 Issues（Top 10）

1. **[#4805](https://github.com/github/copilot-cli/issues/4805)**（已关闭）会话无法恢复：崩溃主机遗留的 `inuse.<pid>.lock` 永不被回收。数据未损坏但会话被锁死，属生命周期管理的硬伤，值得关闭后验证修复效果。

2. **[#4695](https://github.com/github/copilot-cli/issues/4695)**（开放）HTTP MCP 服务器的 OAuth token 不能可靠跨会话复用，重复 cache-key 迫使用户反复重新认证。MCP OAuth 是当前社区最高频痛点。

3. **[#5651](https://github.com/github/copilot-cli/issues/5651)**（开放）远程 MCP 服务器每天要求多次交互式重新登录，持久化 OAuth 凭证变得不可读、刷新授权丢失。有用户报告每日 5+ 次，与 #4695 共同构成 OAuth 生态信任危机。

4. **[#5636](https://github.com/github/copilot-cli/issues/5636)**（开放）短时 access token（30 分钟）过期时，MCP list-change 订阅恢复在 token 刷新完成前放弃，导致模型误判“服务器宕机”。补齐 token 刷新与订阅恢复的时序竞争问题至关重要。

5. **[#1719](https://github.com/github/copilot-cli/issues/1719)**（开放，👍 7）agent 自动存储的 repo 级记忆无法删除或审计，管理员缺乏控制手段。企业合规场景的刚需，关注度最高的功能请求之一。

6. **[#2930](https://github.com/github/copilot-cli/issues/2930)**（开放）请求本地自动记忆（agent 发起、无远程存储），解决安全敏感组织禁用云端 Memory 后的知识积累空白。

7. **[#5577](https://github.com/github/copilot-cli/issues/5577)**（已关闭）v1.0.115 远程会话切换挂起并伴随内存泄漏与 auth 日志风暴，已处理但反映远程会话稳定性仍有挑战。

8. **[#5111](https://github.com/github/copilot-cli/issues/5111)**（开放）图片上限硬编码 50，忽略 `modelCapabilities.limits.vision.max_prompt_images`，且每次淘汰都重写 prompt-cache 前缀、破坏缓存。新工单 #5669 同日要求提升上限，说明需求集中。

9. **[#5664](https://github.com/github/copilot-cli/issues/5664)**（开放，新）Opus 5.5 的 `narration` 块被当作 reasoning 展示，1.0.118 后 `task_complete` 不再复述最终答案，用户“看不到答案”。渲染层回归风险高。

10. **[#5655](https://github.com/github/copilot-cli/issues/5655)**（开放，新）`preToolUse` 与 `permissionRequest` 对同一 MCP 工具报告不同的 `toolName` 格式（`server-tool` vs `server/tool`），单一 matcher 无法同时覆盖两种事件，插件作者呼声强烈。

---

## 🔀 重要 PR 进展

过去 24 小时内无活跃 PR 更新（共 0 条）。今日动态全部来自 Release 与 Issue 侧；建议关注 v1.0.120 系列对应的合并落地情况。

---

## 📈 功能需求趋势

1. **MCP OAuth 稳定性**：token 复用、刷新、机密 client secret 支持（#4695、#5636、#5651、#5632）——最集中的需求方向
2. **可观测性增强**：OTel span 丰富化——skill 级 span（#3725）、交付上下文注入（#4967）、`gen_ai.tool.call.arguments` 格式规范化（#5661）、工具调用 ID 贯穿 hooks（#5261）
3. **记忆管理可控化**：本地化记忆（#2930）、repo 级记忆的删除与审计（#1719）
4. **推理/渲染体验**：恢复完整持久推理输出（#5666）、自动折叠 Thought 块（#5531）、narration 渲染（#5664）
5. **多语言与本地化**：语音转录语言可配置（#5226）

---

## ⚠️ 开发者关注点（痛点汇总）

- **OAuth 认证循环**是信任杀手：反复重新登录（每日多次）直接影响远程 MCP 在企业环境的可用性
- **非交互模式工具缺失**：1.0.117 起 `edit` 工具在非交互 `--available-tools` 中被静默忽略（[#5620](https://github.com/github/copilot-cli/issues/5620)），影响 CI/自动化场景
- **缓存与上限硬编码**：50 图片上限破坏 prompt-cache 前缀，长会话成本与延迟显著上升
- **Windows 体验短板**：沙盒模式下 powershell 开放 stdin 管道导致 `rg` 无路径调用永久阻塞（[#5662](https://github.com/github/copilot-cli/issues/5662)）
- **Hooks/插件 API 一致性**：toolName 格式不统一（#5655）、事件粒度不足（#2838、#5261），插件生态可靠性受制约
- **细节体验**：复制文本丢失行首空格（#5663）、`/every` 定时任务静默漏触发（#5665）

---

*本报告基于过去 24 小时 GitHub 公开数据自动汇总，评论数排序展示。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-04

## 📰 今日速览

OpenCode 发布 v2.4.4，最亮眼的功能是 HTTP Hooks 支持自定义模型响应（`event.response`），插件可直接拦截/模拟模型请求。但新版本翻车不少：Ubuntu 26.04 上启动崩溃（SIGILL）、AMD Token Lab provider 全面失效，多位用户当天报告回归问题。Core 团队（jlongster）一天内合并了 4 个 Durable Code Mode 相关 PR，是今日最密集的开发主线。

## 🚀 版本发布

### v2.4.4
- **Custom Model Responses in HTTP Hooks**：使用 `session.http.request` hook 的插件现在可以通过设置 `event.response` 直接应答模型的 HTTP 请求，让自定义网关、mock 服务和请求拦截变得简单直接。（[PR #67635](https://github.com/anomalyco/opencode/pull/67635)）

⚠️ 注意：v2.4.4 在 Ubuntu 26.04 上存在启动崩溃问题（见下方 #68012），Linux 用户升级需谨慎。

## 🔥 社区热点 Issues

1. **#68012 [已关闭] v2.4.4 在 Ubuntu 26.04 上启动崩溃** — 版本发布当天即报告：后台服务被 SIGILL 信号终止，无论是否在 `bwrap` 沙箱内。直接影响新版本可用性，已被快速处理关闭。
   https://github.com/anomalyco/opencode/issues/68012

2. **#67907 [已关闭] AMD provider 全面失效（v2.4.4）** — AMD provider 无模型列表；AMD Token Lab 报 `Invalid Token Lab API key`；且缺少自定义 provider 配置选项。三个问题叠加，AMD 用户当天基本不可用。
   https://github.com/anomalyco/opencode/issues/67907

3. **#55446 [开放] 会话侧栏按项目分组** — 最热讨论（26 评论 / 16 👍）：请求像 Codex Projects 视图那样，侧栏按项目折叠分组，显示完整项目路径和图标，替代当前的扁平会话列表。桌面/Web 长期用户的核心体验诉求。
   https://github.com/anomalyco/opencode/issues/55446

4. **#43039 [开放] `opencode serve` 支持免密 flag** — 👍 43 是全部 Issue 中最高：v2 的 serve 默认带认证，v1 没有。社区强烈要求加 `--no-auth` 类 flag，反映自托管/内网部署场景需求旺盛。
   https://github.com/anomalyco/opencode/issues/43039

5. **#52266 [开放] Windows 控制台黑窗闪烁** — 三次重报的老问题：进程 spawn 未传 `CREATE_NO_WINDOW`，git.exe 每秒弹一次黑窗。16 评论，Windows 用户长期痛点，仍未修复。
   https://github.com/anomalyco/opencode/issues/52266

6. **#66577 [开放，已复现，回归] MCP 慢启动本地服务器握手失败** — 2.4.0 起 `protocol: auto` 的 5 秒探测超时后，在同一 stdio 连接上发 `initialize`，导致慢启动的 MCP server 失败。标记为回归，v2.4.x MCP 稳定性问题之一。
   https://github.com/anomalyco/opencode/issues/66577

7. **#68060 [已关闭] v2 丢弃无签名 thinking blocks** — Anthropic 兼容 provider + 开源模型（GLM/DeepSeek）返回 `signature: ""` 的 thinking 块，2.x 不回传，导致模型丢失上下文记忆。当天关闭，配套修复 PR #68062 已合并（见下）。
   https://github.com/anomalyco/opencode/issues/68060

8. **#49550 [开放，已复现] agent 级 `request.body/settings` 从未到达 provider** — 配置被填充但请求路径上从未使用，属于“配置静默失效”类 bug，对依赖 per-agent 自定义 headers/body 的高级用户影响大。
   https://github.com/anomalyco/opencode/issues/49550

9. **#58781 [已关闭] Desktop 免费模型全部报 "Free Usage Exceeded"** — 16 评论 / 10 👍，涉及免费额度与订阅策略的争议性话题，社区反应强烈，处于关闭/分诊中。
   https://github.com/anomalyco/opencode/issues/58781

10. **#68056 / #68040 [开放] Desktop 权限弹窗 UX 两连击** — 新权限请求直接顶替屏幕上的请求（非 FIFO 排队），长命令撑满窗口且无法滚动，用户被迫 Deny 再让 agent 拆分命令。权限审批 UX 是集中爆发区。
    https://github.com/anomalyco/opencode/issues/68056 · https://github.com/anomalyco/opencode/issues/68040

## 🔧 重要 PR 进展

1. **#68045 [已合并] Durable 工具调用可在服务器重启后存活** — durable execute 的 `start` 返回时保存调用状态，优雅重启后可继续。Durable Code Mode 计划的核心落地。
   https://github.com/anomalyco/opencode/pull/68045

2. **#68046 [已合并] Code Mode execute 作为 durable 工具运行** — 计划第 4a 步：`execute` 变为 `Tool.durable`，`start` 在独立 fiber 中准备并运行程序。
   https://github.com/anomalyco/opencode/pull/68046

3. **#68041 [已合并] 可丢弃的 Code Mode 快照文件服务** — Durable Code Mode 的地基工作：新增 `CodeModeSnapshotFile` 服务，尚未接线。
   https://github.com/anomalyco/opencode/pull/68041

4. **#68042 [已合并] Shell 输出保留至调用读取** — 修复已完成的 shell 命令在读取结果前被驱逐（每 Location 保留 25 个退出 shell）的问题。长会话稳定性修复。
   https://github.com/anomalyco/opencode/pull/68042

5. **#68062 [已合并] Schema 接受 `compatibility.requireSignature`** — 关闭 #68060：允许配置保留无签名 thinking blocks，解决开源模型（GLM/DeepSeek）上下文丢失问题。
   https://github.com/anomalyco/opencode/pull/68062

6. **#68029 [已合并] New question UI 修复悬停选项误提交** — 修复 `onPointerMove` 在输入框聚焦时抢占 active option，导致 Ctrl+Enter 提交悬停预设而非用户输入。
   https://github.com/anomalyco/opencode/pull/68029

7. **#68061 [开放] TUI 权限提示中的命令语法高亮** — 解决 #54700：bash 命令以纯文本展示，而 write/edit 已有高亮。社区期待已久的 TUI 可读性改进。
   https://github.com/anomalyco/opencode/pull/68061

8. **#67909 [开放] 粘贴附件存入 blob store 并给 agent 路径** — 粘贴/上传的附件变为真实文件，工具可直接打开；弃用 SQLite 内嵌字节的 `blob` 表。架构层面的清理。
   https://github.com/anomalyco/opencode/pull/67909

9. **#68047 [开放] New question UI 全量默认开启** — 从本地 dev 环境推广到所有 build，composer 直接回答问题的交互将成为默认。
   https://github.com/anomalyco/opencode/pull/68047

10. **#61328 [开放] v2 恢复 doom loop 检测（内部插件）** — v2 目前没有 doom-loop 检测（v1 有），`doom_loop` action 仍被接受但无实现。作者主动提交设计评审。
    https://github.com/anomalyco/opencode/pull/61328

## 📈 功能需求趋势

- **会话/项目管理**：按项目分组会话（#55446，26 评论）是呼声最高的 UI 需求，对标 Codex Projects 视图。
- **自托管与认证**：`serve` 免密 flag（#43039，43 👍）反映内网/自动化部署场景对轻量认证的强烈需求。
- **权限审批 UX**：权限弹窗 FIFO 排队（#68056）、长命令可滚动（#68040）、命令语法高亮（#68061/#54700）、改进命令展示（#38526）——今日集中爆发的方向。
- **开源模型 / Provider 兼容性**：无签名 thinking blocks（#68060）、agent 级 request 透传（#49550）、AMD provider（#67907）、`/model` 对话框按环境变量排序（#67207）——社区大量使用自建网关和开源模型。
- **Code Mode 可靠性**：durable 执行、doom loop 检测、子调用中断记录等，配套的 PR 流水线显示这是官方当前投入最大的方向。
- **跨端体验一致性**：iOS 状态栏模糊（#56969）、移动端 agent picker 缺失（#62332）、Office 文件拖放（#27689）。

## 🎯 开发者关注点

- **v2.4.4 发布质量堪忧**：Ubuntu 崩溃（#68012）和 AMD provider 失效（#67907）均为当天报当天关，但暴露发布前回归测试覆盖不足，Linux/非主流 provider 用户是主要受害者。
- **v2.4.0 起的 MCP 回归链**：慢启动握手失败（#66577）加上此前“本地 MCP server 崩溃后不重启”（#53226），MCP 稳定性是 v2.4.x 最集中的技术债。
- **Windows 体验长期欠账**：控制台黑窗（#52266）已是第三次重报，仍未修复。
- **自动审批与提示音逻辑矛盾**（#48579）：auto-approve 开启时权限音仍每次播放，反映权限子系统内部状态传递不彻底。
- **“配置静默失效”类 bug** 值得警惕：agent `request.body` 填充了但从未使用（#49550），此类问题难以被用户察觉，建议加强端到端配置验证。

---
*数据截至 2026-12-04，来源：github.com/anomalyco/opencode*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-04

## 一、今日速览

Qwen Code 发布 **v0.29.3 稳定版**（同捆 TypeScript SDK v0.1.44），Web Shell 交互与本地化体验继续打磨。社区方面，**CI 稳定性是最大痛点**——Managed Agent gate 与 E2E 测试的失败 Issue 占据活跃榜前列，多位贡献者提交 CI 优化 PR 试图止血。功能侧，Managed Agent 架构演进（Harness 事件链、remote session 访问）与 verify-pr 沙箱隔离（microVM / bwrap）是两条清晰的主线。

## 二、版本发布

- **v0.29.3**（[Release](https://github.com/QwenLM/qwen-code/releases)）
  - Web Shell 流式状态栏增强：新增耗时预估 tooltip、可点击停止按钮、更清晰的 Esc 取消提示，四种语言本地化耗时显示（[#18703](https://github.com/QwenLM/qwen-code/pull/18703)）
  - 补全 Web Shell 中文本地化
- **sdk-typescript v0.1.44**：打包 CLI v0.29.3，已发布至 [npm](https://www.npmjs.com/package/@qwen-code/sdk/v/0.1.44)
- **v0.29.2-nightly.20261202.6a8017e8**：含 CI verify 强制取消修复、Managed Agent 相关更新

## 三、社区热点 Issues

1. [#18258](https://github.com/QwenLM/qwen-code/issues/18258) — Managed Agent gate 在 MySQL 容错门禁测试失败（137 条评论）。持续 10 天的高热度 CI 问题，进程崩溃去重/伪造检测受阻，反映 hosted 服务容错逻辑复杂度。
2. [#18252](https://github.com/QwenLM/qwen-code/issues/18252) — E2E Tests cron-tools 默认注册测试失败（91 条评论），主分支 E2E 长期红。
3. [#18264](https://github.com/QwenLM/qwen-code/issues/18264) — Qwen Code CI “no test identified”（82 条评论，已关闭），CI 失败追踪机制本身的可靠性问题。
4. [#18269](https://github.com/QwenLM/qwen-code/issues/18269) / [#18288](https://github.com/QwenLM/qwen-code/issues/18288) — Managed Agent gate MySQL 故障注入门禁与 Java 快速通道持续失败，托管 Java 控制面质量是关注焦点。
5. [#18631](https://github.com/QwenLM/qwen-code/issues/18631) — **P1**：External Workspace 首轮文件写入 Turn 卡死且丢失原始 Harness 附件，直接影响外部工作区可用性。
6. [#18489](https://github.com/QwenLM/qwen-code/issues/18489) — **P1 性能**：v0.28.7 worktree 保留逻辑在 30 万文件快照上产生 O(N²) `regularFiles.includes`，导致事件循环冻结 6–8 分钟，长驻 serve 守护进程不可用。
7. [#18460](https://github.com/QwenLM/qwen-code/issues/18460) — Managed Agent 拒绝嵌入外部运行时客户端的 workspace 文件，限制 Java 宿主自定义扩展能力。
8. [#18465](https://github.com/QwenLM/qwen-code/issues/18465) — Android/Termux 上 `os.cpus()` 返回 0 → 负载 ratio=Infinity，新会话被永久 503 拒绝。移动端边缘环境适配问题。
9. [#18544](https://github.com/QwenLM/qwen-code/issues/18544) — 功能请求：外部 Files 会话允许共享 worker 但使用不同工作目录，多租户隔离需求。
10. [#18524](https://github.com/QwenLM/qwen-code/issues/18524) — 已修复：开发者文档仍使用 `npm install`，绕过 pnpm lockfile 导致与 CI 环境不一致。

## 四、重要 PR 进展

1. [#19101](https://github.com/QwenLM/qwen-code/pull/19101) — **perf(build)**：双轨别名引入 TypeScript 7.0.2 原生 Go 编译器，保留 5.8.3 供工具链使用，构建性能升级值得期待。
2. [#19119](https://github.com/QwenLM/qwen-code/pull/19119) — feat(serve, web-shell)：浏览器直接访问远端子会话 + 只读 Host 会话视图（Phase 1），多会话可观测性大幅增强。
3. [#19124](https://github.com/QwenLM/qwen-code/pull/19124) — fix(managed-agent)：DRAINING 状态的放置拒绝改为可重试，替代硬 409，提升会话切换平滑度。
4. [#19128](https://github.com/QwenLM/qwen-code/pull/19128) — 修复 main 分支两个独立红灯（重复 Hosted shard 条目 + 过期 Code Mode 测试），解除所有 PR 的 unit lane 阻塞。
5. [#18858](https://github.com/QwenLM/qwen-code/pull/18858) — feat(verify-pr)：Linux 上为 trusted-shared-kernel 轮次新增 bwrap 轻量沙箱后端，降低隔离成本。
6. [#18581](https://github.com/QwenLM/qwen-code/pull/18581)（已合并）— verify-pr microVM Phase 2 收尾：离线 ext4 golden 镜像派生 + 完整 guest 生命周期，零仓外胶水代码。
7. [#18555](https://github.com/QwenLM/qwen-code/pull/18555)（已合并）— web-shell 会话分支即使后续切换失败/中止也展示源告警，避免信息静默丢失。
8. [#18557](https://github.com/QwenLM/qwen-code/pull/18557)（已合并）— Harness 事件摄取第三片段：新 Turn 事件交付交由 Harness 处理，完成托管事件链闭环。
9. [#17894](https://github.com/QwenLM/qwen-code/pull/17894) — 压缩请求超窗时保留用户原始输入文本，不被 4000 字符截断，用户体验细节修复。
10. [#19091](https://github.com/QwenLM/qwen-code/pull/19091) / [#19090](https://github.com/QwenLM/qwen-code/pull/19090) — CI 治理：PR 级取消进行中的运行 + 收窄触发路径，跳过纯文档/SDK 变更的 E2E push 运行，直接回应 CI 资源浪费痛点。

## 五、功能需求趋势

- **Managed Agent 架构深化**：外部 Workspace、Session Store、Runtime Broker、Harness 事件链、AgentDefinition 版本固定（[#18416](https://github.com/QwenLM/qwen-code/issues/18416)）、worker 共享多目录（#18544）——Java 托管控制面是需求最密集的方向。
- **验证与隔离**：`/verify-pr` 的 microVM 硬件隔离、bwrap 沙箱、事件门禁，代码审查自动化信任链建设持续投入。
- **Web Shell / 多会话体验**：远端会话直访、只读 Host 视图、状态栏交互与四语言本地化。
- **性能**：TS 7 原生编译器、serve 守护进程事件循环冻结修复（#18489）、大规模文件快照的算法复杂度。
- **第三方 Provider**：DeepInfra 预设 + `service_tier` 路由 + 交互式模型选择面板（[#18082](https://github.com/QwenLM/qwen-code/pull/18082)）。
- **边缘环境**：Android/Termux 兼容（#18465）。

## 六、开发者关注点

1. **CI 噪声失控**：活跃 Issue 榜前 8 几乎全是 bot 报告的 CI 失败，累计评论数百条；“Provisional” 报告（新 push 未跑完）加剧误报，社区正在通过路径过滤与并发取消（#19090/#19091）系统性治理。
2. **serve 长驻进程稳定性**：O(N²) 快照扫描、事件循环冻结、多 workspace 下的资源泄漏被多位开发者实证报告。
3. **CI/开发环境一致性**：文档要求 `npm install` 但仓库用 pnpm lockfile，新贡献者易踩坑（#18524 已修，提示文档与工具链同步需加强）。
4. **文档化的“证据标准”**：绑定退役需要何种 drain receipt / loss 证据（#19120）说明托管组件的运维文档正在成形，是生产可用性的积极信号。
5. **压测与容错门禁的脆弱性**：MySQL/RocketMQ 故障注入测试间歇性失败（#18258、#19040 等），分布式容错路径的测试确定性有待提升。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*