# AI CLI 工具社区动态日报 2026-12-09

> 生成时间: 2026-12-09 04:44 UTC | 覆盖工具: 7 个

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
**数据周期：2026-12-09**

---

## 1. 生态全景

AI CLI 工具已全面进入“agent 编排与云端托管”竞争阶段——各工具的重心从单次代码生成转向多代理生命周期管理、托管会话（Cloud/Managed Session）与企业级管控。头部工具（Claude Code、Codex、Gemini CLI）均在强化权限/沙箱边界，但权限模型“文档承诺与实际执行不一致”已成为跨生态的系统性通病。客户端形态分化明显：Rust 原生客户端（opencode-native、Codex 的 rust 系）、语音输入（Copilot CLI）、Web Shell（Qwen Code）并行涌现。安全威胁升级，恶意软件评论攻击、凭据残留、token 外泄等真实安全事件开始出现，标志着该生态已成为攻击者的目标。

## 2. 各工具活跃度对比

| 工具 | 今日 Release | Issues 更新 | PR 更新 | 社区焦点 |
|---|---|---|---|---|
| **Claude Code** | v2.1.340（1 个） | ~10 热点 + 更新 | 3（含官方安全 Workflow） | 沙箱缺口、VS Code 回归、企业管控 |
| **OpenAI Codex** | rust-v0.175.0 + 7 个 alpha | 12 热点 | 11+ | 容量限制系统性故障、Cloud 可靠性 |
| **Gemini CLI** | 3 个（v0.73.0 正式 + preview + nightly） | 50 | 38 | Agent 子系统（>80% 热点 Issue）、MCP 合规 |
| **Copilot CLI** | 4 个（v1.0.123~124-2） | ~14 | 2（仅社区） | 语音听写、UI 改版争议、MCP 企业化 |
| **OpenCode** | 4 个（v2.4.6 + 3 个 Rust preview） | 10 热点 | 10 | 权限越权、多客户端矩阵 |
| **Qwen Code** | 3 个（v0.29.7 + preview + nightly）+ SDK | 10 热点 | 10 | Managed Agent 可靠性、CI 稳定性、serve 拆分 |
| **Kimi Code CLI** | 0 | 0 | 0 | 无活动 |

**活跃度排序**：Gemini CLI（50 Issues/38 PRs）>> Codex ≈ OpenCode ≈ Qwen Code > Claude Code ≈ Copilot CLI >> Kimi Code。注意 Claude Code 与 Codex 的 Issue 活跃度部分被“at capacity”类运营问题稀释，而 Gemini CLI 的 PR 量大但多为修复型小颗粒贡献，社区参与度结构不同。

## 3. 共同关注的功能方向

| 方向 | 涉及工具与具体诉求 |
|---|---|
| **权限/沙箱边界一致性** | Claude Code（嵌套仓库 `.git` 保护缺口 #113370、`--tools` 过滤不彻底 #114217）、OpenCode（plan 模式越权 #53955、焦点抢占误授权 #68565）、Qwen Code（MCP 审批门被 subagent 绕过 #19414）、Codex（linked worktree 下沙箱全面故障 #64846）、Copilot CLI（folder trust 追踪）。**这是全生态最普遍的痛点** |
| **多代理/子代理编排** | Claude Code（父会话无法向子会话发后续指令 #115670）、Gemini CLI（Subagent 挂起 #21409、误报成功 #22323，占其热点 Issue >80%）、Qwen Code（Hosted Turn 丢失、挂起 Session 重开失败 #19580） |
| **MCP 生态成熟度** | Claude Code（OAuth token 自我撤销 #113862）、Codex（8 MiB 上限回归、工具描述破坏 prompt-cache #66082）、Gemini CLI（协议头缺失 #30500、>128 工具 400 错误 #24246、token 外泄已修）、Copilot CLI（OAuth 凭据管理器污染 #5591、企业注册表认证）、OpenCode（无 refresh token #59801）、Qwen Code（审批门绕过） |
| **凭据与认证安全** | Gemini CLI（`/auth signout` 残留 API key）、OpenCode（OAuth offline access 缺失）、Claude Code（`ANTHROPIC_BASE_URL` 劫持 #113739） |
| **云端/托管会话可靠性** | Codex（Cloud 过时 Git HEAD #61655）、Qwen Code（Managed Agent 全线）、Gemini CLI（browser agent 会话锁恢复） |
| **流式/压缩/上下文效率** | Qwen Code（流式 delta 误判 #19435）、OpenCode（失败工具输出不截断）、Codex（auto-compaction steer 排队）、Claude Code（used_percentage 失真） |

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | 企业管控（lockedEffortLevel）、IDE 集成、多代理云编排 | 企业/付费订阅用户、VS Code 用户 | 闭源，权限模型 + 云会话，迭代快但回归密集 |
| **OpenAI Codex** | Cloud 任务脚本化（`exec --cloud`）、TUI 打磨、SDK 生态 | ChatGPT 订阅者、SDK 集成方（IDE/自定义前端） | Rust 重写，开源，alpha 迭代极密集 |
| **Gemini CLI** | Agent 子系统、浏览器自动化、沙箱化（零依赖 OS 沙箱提案） | Linux 桌面开发者、agent 实验者 | 开源 TypeScript，社区驱动最强，多渠道发布（正式/preview/nightly） |
| **Copilot CLI** | 语音听写、UI 体验、MCP 企业化（Entra/Azure DevOps） | GitHub 生态企业用户、Windows 用户 | 闭源，版本不公开 PR 流程，社区贡献通道窄 |
| **OpenCode** | 多 provider 聚合、Code Mode REPL、客户端矩阵（Rust/Web/桌面） | 多模型自由选择用户、OpenAI 兼容网关用户 | 开源，客户端-服务器分离架构，Rust 原生化 |
| **Qwen Code** | Managed Agent 托管服务、可观测性（OTel）、事件驱动内核重构 | 订阅用户、自托管/本地 LLM 用户 | 开源，Java 控制面 + Node Harness，1.x 架构演进中 |
| **Kimi Code CLI** | — | — | 静默状态，生态参与度接近于零 |

## 5. 社区热度与成熟度

- **最活跃社区**：Gemini CLI（50 Issues/38 PRs/3 Releases），社区贡献是主要动力（民间 PR 回应官方标记 help wanted 的缺口）。
- **快速迭代但稳定性存疑**：Codex（单日 8 个版本）与 OpenCode（单日 4 个版本，含先合再回退的决策反复）、Claude Code（2.1.329-333 区间回归密集）——发布节奏与质量保障出现张力。
- **成熟但封闭**：Copilot CLI 版本迭代快（4 个/日）但 PR 通道近乎关闭，Issue 是唯一反馈回路；UI 改版缺乏 opt-in 引发信任损耗（#5699）。
- **工程治理深化期**：Qwen Code 的 CI 噪音问题（500+ 评论的追踪 Issue）与 serve 包拆分（197 个模块引用）显示其处于架构偿债阶段。
- **掉队者**：Kimi Code CLI 完全静默。

## 6. 值得关注的趋势信号

1. **权限模型是下一轮竞争的分水岭**：全生态集中出现“ask 规则失效、审批门被绕过、沙箱 fail-open”类问题。谁能先交付“在所有执行路径上不可绕过且行为可验证”的权限系统，谁就能拿下企业 headless 部署市场。选型时应将权限回归测试纳入评估项。

2. **“静默失败”比故障更危险**：流式文本丢失（Qwen #19435）、sandbox 失败 exit 0、误报 GOAL success（Gemini #22323）、配置静默丢失（Claude #113427）——在 CI/自动化管线中，错误的成功信号会造成下游数据污染。建议对 CLI 输出做独立验证，勿信任 agent 自报状态。

3. **托管会话是共同押注方向**：Codex `exec --cloud`、Qwen Managed Agent、Claude Code 云端会话归档——但三者都暴露出可靠性问题（Turn 丢失、过时 checkpoint、无法修正子任务）。云端 agent 的运维闭环尚未成熟，生产化仍需谨慎。

4. **供应链攻击已抵达社区**：Claude Code 仓库出现诱导执行 PowerShell 的恶意评论，需官方 Workflow 防御。**任何 issue 评论区的“修复脚本”都不可执行**，修复只会经官方 Release 发布。

5. **架构正在分化重写**：Rust 客户端（Codex、opencode-native）、事件驱动内核（Qwen 1.x）、协议化（MCP/ACP/OTel）。关注 MCP 协议合规性（协议版本头、工具数量上限、分页边界）的厂商将率先受益于 MCP 生态扩张。

6. **选型建议**：企业 headless 场景优先验证权限一致性；多模型/自建网关用户倾向 OpenCode；依赖 ChatGPT 订阅的团队需评估 "at capacity" 系统性故障风险；Linux/agent 实验用户在 Gemini CLI 社区能获得最强支持。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-09）

## 一、热门 Skills 排行（按评论/关注度）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **mcp-builder 修复** — [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 mcp>=2.0 的 `streamable_http_client` 重命名与自定义 header 传参 | MCP 2.0 API 破坏性变更对 Skills 脚本的连锁影响（关联 #1668） | OPEN |
| 2 | **skill-creator 触发评估修复** — [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离 per-worker 命令探测、修复 Windows `select()` 失败 | 与热门 Issue #556/#1352（评估器 0% 触发率误报）直接呼应，是社区痛点 | OPEN |
| 3 | **md2video-audio** — [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → Marp 幻灯片 → 带真人语音的 MP4 视频 | 零成本多媒体内容生成，扩展 Claude 输出形态 | OPEN |
| 4 | **pyxel（复古游戏开发）** — [#525](https://github.com/anthropics/skills/pull/525) | Pyxel 游戏创建、调试、无头运行与帧检查 | 由 Pyxel 作者本人提交，长期活跃（3 月至 11 月） | OPEN |
| 5 | **document-typography** — [#514](https://github.com/anthropics/skills/pull/514) | 控制孤行、寡段、编号错位等 AI 生成文档排版问题 | 直击“用户不会要求但影响所有输出”的隐性质量痛点 | OPEN |
| 6 | **proofcore-contract-auditor** — [#1771](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust 合约静态分析 + TON 链上审计证明锚定 | Web3 场景但涉及第三方协议推广，中立性存疑 | OPEN |
| 7 | **scnet-hpc** — [#1615](https://github.com/anthropics/skills/pull/1615) | SCNet HPC 集群 SSH/Slurm 工作流 | 面向科研计算场景，覆盖机构专属配置 | OPEN |
| 8 | **notion-spec-to-implementation + resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | 产品/技术规格 → Notion 可执行任务拆解 | 工作流自动化方向，长期未合并（6 月至今） | OPEN |

> 注：本期 PR 评论数数据缺失（undefined），排行基于 PR 摘要完整性、存活时长及与热门 Issue 的关联度综合评估。**全部为 OPEN**，反映仓库合并吞吐较慢。

## 二、社区需求趋势（源自 Issues）

1. **安全与信任边界（最热）**：#492（46 条评论）——社区技能冒用 `anthropic/` 命名空间构成信任滥用，呼吁官方签名/验证机制。
2. **企业协作分发**：#228（17 条评论）——组织内 Skill 共享库与分享链接，摆脱 Slack 手传 `.skill` 文件的原始方式。
3. **评估/触发可靠性**：#556（13 条）、#1352（6 条）——skill-creator 评估器 0% 触发率、并行 worker UUID 串扰，社区需要可信的 Skill 质量度量工具链。
4. **上下文效率**：#1487——`claude-api` 单次注入 156k token 打爆上下文窗口，诉求为渐进式/懒加载文档加载。
5. **跨平台兼容**：#1120 等——Windows 上 `AF_UNIX` 崩溃、路径大小写敏感问题（#538），Windows 用户体验持续被忽视。
6. **元技能提案活跃**：compact-memory（#1329，紧凑符号化记忆）、reasoning 质量门禁流水线（#1385）——社区在探索“提升 agent 自身能力”的 Skills。

## 三、高潜力待合并 Skills（活跃且未合并）

- **[#1298](https://github.com/anthropics/skills/pull/1298)** skill-creator 评估修复 —— 对应多个高热度 Issue，落地价值最高
- **[#1742](https://github.com/anthropics/skills/pull/1742)** mcp-builder MCP 2.0 兼容 —— 阻塞 MCP 生态升级的必备修复
- **[#2019](https://github.com/anthropics/skills/pull/2019)** xlsx 外链风险误报修复（关联 #2013）
- **[#1997](https://github.com/anthropics/skills/pull/1997)** skill-creator YAML frontmatter 解析修复
- **[#525](https://github.com/anthropics/skills/pull/525)** pyxel —— 上游作者维护，质量有保障
- **[#2108](https://github.com/anthropics/skills/pull/2108)** 文档 Skills 同步关系澄清 —— 厘清本仓库与 `~/.claude/skills/synced/` 的快照关系，影响所有用户认知

## 四、生态洞察（一句话）

**社区最集中的诉求是“可信度”——从 Skill 的命名空间信任（#492）、触发评估的可靠性（#556），到大量文档类 Skill 的正确性修复（docx/xlsx/pdf），社区正从“造 Skill”转向“让 Skill 可信、可分、可验证”。**

---

# Claude Code 社区动态日报
**日期：2026-12-09**

---

## 一、今日速览

今日 Claude Code 发布 v2.1.340，重点强化企业管控能力（新增 `lockedEffortLevel` 托管设置与 Vertex AI 组织的 Google 登录支持）。社区方面，安全性问题成为焦点：Linux 沙箱对嵌套仓库的写入保护缺口（#113370）和恶意软件评论攻击（官方已提交防护 Workflow PR）值得关注。此外 VS Code 扩展的 workspace-trust 回归问题（#113427）导致项目级配置静默丢失，影响面较大。

---

## 二、版本发布

### v2.1.340
- **新增 `lockedEffortLevel` 托管设置**：管理员可为组织锁定 effort level，进一步收紧企业管控。
- **Vertex AI 组织新增 Google 登录**：在 Enterprise Admin Console 中托管的 Vertex AI 组织，可在 `/login` 中使用 Google 登录，替代本地 gcloud 凭证。

🔗 [Release Notes](https://github.com/anthropics/claude-code/releases)

---

## 三、社区热点 Issues（精选 10 条）

1. **#113370 Linux 沙箱无法保护嵌套仓库的 `.git` 配置**（OPEN）
   沙箱仅写保护工作目录自身的 `.git/hooks`、`.git/config` 和 `.claude/settings.json`，子目录中的同名文件仍可写，可被植入恶意 git hook 或修改 `core.fsmonitor`，构成潜在提权路径。安全类高优先级问题。
   🔗 https://github.com/anthropics/claude-code/issues/113370

2. **#113427 VS Code 扩展 workspace-trust 检查失败，项目配置静默丢失**（OPEN，regression）
   已信任项目（`hasTrustDialogAccepted: true`）的 settings、MCP、CLAUDE.md、skills 全部不加载，回归发生于 v2.1.329-330 左右，影响所有 VS Code 扩展用户的项目级配置。
   🔗 https://github.com/anthropics/claude-code/issues/113427

3. **#93723 Computer use 拒绝点击透明点击穿透覆盖层下的坐标**（OPEN）
   Wispr Flow 等听写工具的全透明覆盖窗口导致 computer-use 拒绝点击，非白名单应用判断过于严格，影响桌面端自动化场景。
   🔗 https://github.com/anthropics/claude-code/issues/93723

4. **#113381 permissions.ask 规则在 auto 模式下不生效**（CLOSED，has repro）
   文档承诺 ask 规则在 auto 模式下仍会提示，实际直接放行，权限模型与文档不一致，涉及安全边界，今日已关闭（推测已修复）。
   🔗 https://github.com/anthropics/claude-code/issues/113381

5. **#114217 `--tools` allowlist 不过滤子代理工具列表**（OPEN，has repro）
   拒绝 Bash 反而让 Glob/Grep 重新回到默认工具集，对 headless 部署场景的权限最小化构成实际风险。
   🔗 https://github.com/anthropics/claude-code/issues/114217

6. **#113378 Hook `if` 条件在 `$(...)` 和 for 循环下仍 fail-open**（OPEN，has repro）
   #80140 的遗留问题在 2.1.333 未修复，命令包含命令替换或循环时，不该匹配的 hook 仍会执行。
   🔗 https://github.com/anthropics/claude-code/issues/113378

7. **#113862 `/mcp` 重新认证撤销刚保存的 OAuth token**（OPEN，has repro）
   Google Docs/Drive MCP 连接器陷入永久 401 "needs sign-in" 循环，认证流程存在自我撤销 bug。
   🔗 https://github.com/anthropics/claude-code/issues/113862

8. **#113739 项目 `env.ANTHROPIC_BASE_URL` 在 `claude -p` 中无信任确认即生效**（OPEN，has repro）
   恶意仓库可通过 settings.json 将 API 流量重定向到攻击者服务器，属凭据泄露风险。
   🔗 https://github.com/anthropics/claude-code/issues/113739

9. **#114063 状态栏 used_percentage 以 autoCompactWindow 而非完整上下文窗口计算**（OPEN，has repro）
   1M 上下文模型配合自定义 auto-compact 阈值时，百分比显示严重失真，影响长会话监控。
   🔗 https://github.com/anthropics/claude-code/issues/114063

10. **#115670 会话无法向自己启动的子会话发送后续指令**（OPEN，enhancement）
    父会话派发 10 个 cloud 子会话后发现任务简报有误，却无法修正，多代理编排的核心缺口。
    🔗 https://github.com/anthropics/claude-code/issues/115670

---

## 四、重要 PR 进展

> 今日仅 3 条 PR 更新，按价值全量呈现：

1. **#115627 添加隐藏恶意软件评论的 Workflow**（OPEN，今日新建）
   自 12 月 7 日起有新账号在 bug 报告下以“修复脚本”名义诱导用户运行下载并执行隐藏脚本的 PowerShell 命令。该 Workflow 自动隐藏此类评论。**社区安全事件的重要防御措施。**
   🔗 https://github.com/anthropics/claude-code/pull/115627

2. **#95698 修复插件 hook 脚本未通过 bash 引号路径执行的问题**（OPEN）
   ralph-wiggum 等三个捆绑插件将 hook 注册为裸路径，带空格路径会执行失败；修复为 `bash "<quoted path>"`，同时解决 #78490 的一半问题。
   🔗 https://github.com/anthropics/claude-code/pull/95698

3. **#25879 持久身份插件：为 Claude Code 实例提供名字和记忆**（CLOSED）
   来自 Magnus（Emacs 多实例编排包）的衍生想法，给每个代理持久名与记忆文件。已关闭，社区贡献方向值得关注。
   🔗 https://github.com/anthropics/claude-code/pull/25879

---

## 五、功能需求趋势

从今日 Issues 提炼出的社区关注方向：

- **多代理编排**：父会话对子会话的持续控制（#115670）、子代理任务 prompt 传递给 SubagentStart hook（#115667）、代理会话归档云端会话（#108991）——多代理工作流的管理能力是当前最迫切的缺口。
- **企业管控与合规**：v2.1.340 的 `lockedEffortLevel` 印证需求；同时社区希望托管设置可更精细（如 #113017 的 `sandbox.excludedCommands` 未生效）。
- **安全沙箱强化**：嵌套仓库保护（#113370）、hook fail-open（#113378）、无信任 base URL 劫持（#113739）——沙箱与权限边界是高频主题。
- **VS Code / Desktop 集成质量**：配置静默丢失（#113427）、OTel 遥测导出缺失（#115668）、iOS Simulator 面板（#115007）——IDE 集成的回归问题密集。
- **误判申诉**：防御性安全审计（DNSSEC 公钥普查）被 cyber safeguard 误判并强制切换模型（#115672、#115671），反映安全过滤器过于敏感。

---

## 六、开发者关注点

**高频痛点：**

1. **权限系统可信度**：ask 规则失效、`--tools` 过滤不彻底、hook fail-open、环境变量劫持——权限与沙箱的边界执行不一致，是 headless/企业部署用户的最大焦虑。
2. **回归质量**：近期版本（2.1.329-333 区间）引入多个回归（VS Code trust、状态栏百分比、远程托管设置加载失败 #113400），升级需谨慎。
3. **静默失败模式**：配置丢失不报错、Chrome 扩展无限转圈（#113406，用户措辞激烈，Ultra 订阅者付费体验受损）、OTel 遙测静默丢弃——缺乏错误反馈机制比故障本身更伤体验。
4. **多代理生命周期管理**：从启动到修正、归档、空闲压缩（#113068 remote-control 会话不压缩），云端会话的运维闭环尚不完整。
5. **社区安全环境恶化**：恶意 PowerShell 评论攻击需官方 Workflow 防御，提醒用户**不要执行 issue 评论区中的任何下载脚本**，修复只会通过官方 Release 发布。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-09** | 数据来源：github.com/openai/codex

---

## 1. 今日速览

Codex 今日发布稳定版 **rust-v0.175.0**，带来 `codex exec --cloud` 脚本化云任务、`/diff` 全 worktree 支持，同时 0.177.0-alpha.1 开启新一轮 alpha 迭代。社区侧，"Selected model is at capacity" 相关问题持续发酵，多个付费层级用户（含 Pro 500）报告长达 5-6 分钟的重试循环导致工具基本不可用。今日合并的 PR 集中在 TUI 体验（Vim 数字前缀、会话切换保持视图）与测试基建强化。

---

## 2. 版本发布

**[rust-v0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0)**（稳定版）
- `codex exec --cloud`：可从脚本启动 Cloud 任务、恢复已有 Cloud 线程、以 JSON 流式输出结果（#65586）
- `/diff` 现在显示整个 worktree 的 staged、unstaged 及 untracked 变更，子目录中也可用（#65094, #65211）
- 新增 `tui.max_conversatio...`（截断）配置项

**Alpha 迭代**：0.177.0-alpha.1 及 0.176.0-alpha.40~45 共 7 个 alpha 版本发布，迭代节奏密集，0.176 稳定版临近。

---

## 3. 社区热点 Issues

| # | Issue | 关注理由 |
|---|---|---|
| 1 | [#45163](https://github.com/openai/codex/issues/45163) TUI 调色板仅启动时缓存，系统明暗切换后输入不可读 | 48 条评论 / 51 👍，运行三个月的老牌 TUI bug，上游 main 仍复现 |
| 2 | [#31878](https://github.com/openai/codex/issues/31878) ChatGPT Projects 在桌面侧边栏消失 | ChatGPT/Codex 合并后的桌面端集成遗留问题，26 条评论 |
| 3 | [#65794](https://github.com/openai/codex/issues/65794) 账户级持续 "at capacity"（300-360s 重试循环） | Plus 配额剩余 99% 仍被限流，疑似账户侧状态异常 |
| 4 | [#66251](https://github.com/openai/codex/issues/66251) Pro 500 用户跨 3 个模型遭遇容量限制 | 高付费层级用户在 Windows 上完全不可用，与 #65794 疑似同一系统性问题 |
| 5 | [#65302](https://github.com/openai/codex/issues/65302) Cloud workspace 状态不一致、吞吐下降 | Codex Cloud 定时任务读到旧 checkpoint，影响自动化流水线可靠性 |
| 6 | [#61655](https://github.com/openai/codex/issues/61655) Cloud 任务从过时 Git HEAD 启动 | 发布的 Cloud 环境不跟随 main 分支更新，影响多人协作场景 |
| 7 | [#64846](https://github.com/openai/codex/issues/64846) Linux 沙箱规则在 linked worktree 下破坏所有命令 | `:workspace_roots` 对 `.git` 的写入授权触发全面故障，与 0.175 的 worktree 增强相关 |
| 8 | [#65857](https://github.com/openai/codex/issues/65857) MCP 工具结果超 8 MiB 导致 stdio 传输关闭 | 0.173.0 引入的回归，直接影响重度 MCP 用户 |
| 9 | [#55557](https://github.com/openai/codex/issues/55557) 桌面端 WebSocket 忽略系统代理 | 企业代理环境（Clash 等）下的硬伤，URL 硬编码 |
| 10 | [#66082](https://github.com/openai/codex/issues/66082) 插件目录加载后工具描述变化破坏 prompt-cache | 直接推高 API 成本，性能敏感用户的实际痛点 |

> 已关闭：[#63905](https://github.com/openai/codex/issues/63905)（多字节字符截断 panic）、[#65963](https://github.com/openai/codex/issues/65963)（diff 渲染全文件高亮性能）。

---

## 4. 重要 PR 进展

| PR | 内容 |
|---|---|
| [#66562](https://github.com/openai/codex/pull/66562) | TUI Vim 模式支持数字前缀（`3w`、`2dd`、`2d3w` 组合运算） |
| [#66555](https://github.com/openai/codex/pull/66555) | 会话切换时保留活跃 TUI 线程视图，避免丢失本地 transcript 与光标位置 |
| [#66530](https://github.com/openai/codex/pull/66530) | 允许宿主在会话中按模型步骤动态收窄工具权限（HostToolPolicy） |
| [#66531](https://github.com/openai/codex/pull/66531) | auto-compaction 后首个请求携带排队的 steer 消息 |
| [#66558](https://github.com/openai/codex/pull/66558) | 为 Cloud picker 新增账户级插件目录，独立于本地安装 |
| [#66559](https://github.com/openai/codex/pull/66559) | TUI 提交与召回时保留插件 mention 的身份与参数 |
| [#66536](https://github.com/openai/codex/pull/66536) | Dot 会话中展示 automation review 卡片 |
| [#66545](https://github.com/openai/codex/pull/66545) | OpenBSD X11 下保持剪贴板内容可用（修复复制后消失） |
| [#66550](https://github.com/openai/codex/pull/66550) | 无 MCP 依赖的 skill 跳过服务器查找，减少启动开销 |
| [#66523](https://github.com/openai/codex/pull/66523) / [#66528](https://github.com/openai/codex/pull/66528) | UI Tree 视觉回归体系：HTML 报告 + React 布局锚定 + 52 个新用例，防止快照再生吞掉布局回归 |

---

## 5. 功能需求趋势

- **Codex Cloud 可靠性**（#65302、#61655）：环境状态一致性、Git HEAD 新鲜度是云工作流用户的核心诉求，官方正加速 Cloud 相关开发（`exec --cloud`、账户插件目录）。
- **SDK / app-server 完整性**（#65911、#65676、#66279 等）：TypeScript/Python SDK 事件流丢失 `partial_answer`、文件移动目的地等信息，SDK 消费方（IDE、自定义前端）生态在快速生长。
- **多账户与企业环境**（#53247、#55557）：账户切换、代理支持是 ChatGPT 桌面整合后的高频需求。
- **Computer Use 多实例定位**（#43859、#41040）：按 PID/窗口选择同类应用实例。

## 6. 开发者关注点

1. **容量限制疑似系统性故障**：跨订阅层级、跨平台的 "at capacity" 循环（#65794、#66251）是当前最尖锐的可用性问题，需要官方侧澄清。
2. **MCP 边界问题集中**：8 MiB 传输上限回归、工具目录刷新中断（#66039）、工具描述变动破坏缓存——重度 MCP 集成用户受影响最广。
3. **SDK 事件语义不一致**：`turn/completed` 摘要与 collector 返回值不匹配，多 agent 协作工具调用在 `--json` 下被静默丢弃，影响自动化管线正确性。
4. **Worktree / 沙箱交互缺陷**：0.175 强化了 worktree 支持，但 Linux 沙箱与 linked worktree 的配合存在已知坑（#64846），升级前建议评估权限配置。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-09

## 1. 今日速览

今日发布 **v0.73.0 正式版**及 v0.73.0-nightly / v0.74.0-preview.0 三个版本，重点改进 Docker 沙箱镜像（精简默认镜像、多阶段 Node 22 运行时）并为 web search 添加超时控制。社区侧，Agent 子系统仍是绝对焦点——Subagent 状态误报、agent 挂起、browser agent 兼容性等问题持续获得讨论。MCP 协议合规性（HTTP 协议版本头缺失）与认证清理（`/auth signout` 遗漏 API key）成为近期新反馈热点。

---

## 2. 版本发布

**v0.73.0 正式版**（含 changelog 汇总）
- 汇总 v0.71.0 起的变更，修复 IDE CLI 命令引用问题
- [Full Changelog](https://github.com/google-gemini/gemini-cli/releases)

**v0.74.0-preview.0**
- `fix(core)`: web search 增加时间限制，abort 时停止重试，避免搜索请求无限等待
- `refactor(docker)`: CLI 以多阶段 Node 22 干净运行时打包，镜像更轻量
- [Release Notes](https://github.com/google-gemini/gemini-cli/releases)

**v0.73.0-nightly.20261209**
- `chore(docker)`: 默认沙箱镜像移除全局 npm/npx，改为文档化的可选项（缩减攻击面与镜像体积）
- [PR #30672](https://github.com/google-gemini/gemini-cli/pull/30672)

---

## 3. 社区热点 Issues（10 条）

| # | Issue | 为什么值得关注 |
|---|-------|--------------|
| 1 | [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) Subagent 达到 MAX_TURNS 后误报 GOAL success | **P1**。结果可信度问题：中断被包装成“成功”，会直接误导上层 agent 决策。14 条评论，官方标记需复测 |
| 2 | [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) Generalist agent 无限挂起 | **P1**，8 👍。简单操作（如建文件夹）也能挂 1 小时，属可用性硬伤，workaround 是禁用 subagent |
| 3 | [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) 零依赖 OS 沙箱 + bash 原生执行 | **P2 方向性提案**。Gemini 3 原生擅长 POSIX 工具链，如何安全释放其 bash 能力是架构级议题，9 条评论 |
| 4 | [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) 自定义 skills/sub-agents 触发率过低 | 反映 agent 调度质量问题——用户配置了技能但模型不主动使用，影响整个扩展生态的实用性 |
| 5 | [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) browser subagent 在 Wayland 下失败 | **P1**，Linux 桌面用户（Wayland 已是主流）被排除在 browser agent 之外 |
| 6 | [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) browser_agent 浏览器锁恢复 | persistent session 遇到孤儿进程即 fail-fast，要求自动接管会话，是自动化场景刚需 |
| 7 | [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) Browser Agent 忽略 settings.json 覆盖 | maxTurns 等配置被静默忽略，AgentRegistry 读取了配置但未生效，定位在配置合并链路 |
| 8 | [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) >128 个工具触发 400 错误 | MCP 生态扩展后工具数量暴增，工具作用域裁剪机制缺失，将随生态增长愈发突出 |
| 9 | [#30582](https://github.com/google-gemini/gemini-cli/issues/30582) `/auth signout` 未清除 API key | **新近问题**。文档承诺“清除所有凭据”但实现只清 OAuth，安全语义不一致，已有对应修复 PR #30585 |
| 10 | [#30500](https://github.com/google-gemini/gemini-cli/issues/30500) MCP HTTP 不转发协议版本头 | **MCP 合规性**。Streamable HTTP 会话外的请求缺少 `MCP-Protocol-Version` 头，无状态服务器无法正确响应，影响第三方 MCP 互操作性 |

其他值得一提：[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)（模型乱建 tmp 脚本污染工作区）、[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)（get-shit-done output hook 导致崩溃）。

---

## 4. 重要 PR 进展（10 条）

1. **[#30585](https://github.com/google-gemini/gemini-cli/pull/30585)** `fix(cli): /auth signout 清除已保存的 Gemini API key` — 修复 Issue #30582，补齐 `clearApiKey()` 调用，堵住凭据残留风险
2. **[#30590](https://github.com/google-gemini/gemini-cli/pull/30590)** `feat: 可配置的单工具调用超时（tools.callTimeout）` — 为单个工具执行加超时上限，超时后触发 AbortSignal 并返回可恢复错误，直接缓解 agent 挂起类问题
3. **[#30456](https://github.com/google-gemini/gemini-cli/pull/30456)**（已合并）`fix(mcp): SA impersonation token 增加主机白名单` — **安全修复**：服务账号令牌原先可发送给任意 URL，存在外泄风险
4. **[#30587](https://github.com/google-gemini/gemini-cli/pull/30587)** `fix(tools): 保留超长单行后台日志尾部` — 修复后台进程日志单行超 64KB 时 `read_background_output` 静默返回空的问题
5. **[#30572](https://github.com/google-gemini/gemini-cli/pull/30572)** `fix(core): MCP 资源分页加边界 + abort 信号传播` — 增加循环游标检测，防止 MCP 资源发现无限分页
6. **[#30557](https://github.com/google-gemini/gemini-cli/pull/30557)** `fix: shell 转后台时携带初始输出与工具提示` — 命令后台化后不再丢失已捕获输出，改善模型对后台任务的可观测性
7. **[#30443](https://github.com/google-gemini/gemini-cli/pull/30443)**（已合并）`fix: MCP OAuth discovery 添加单请求超时` — 恶意/慢速主机原先可挂起发现流程 60 秒
8. **[#30566](https://github.com/google-gemini/gemini-cli/pull/30566)** `fix(acp): 空文件编辑归类为 modify` — ACP 客户端 diff 语义修正，编辑已存在空文件不再误报为"add"
9. **[#30564](https://github.com/google-gemini/gemini-cli/pull/30564)** `perf(telemetry): Windows 跨启动缓存 GPU 型号` — 单次启动省去 8 个 PowerShell 子进程，降低冷启动开销
10. **[#30696](https://github.com/google-gemini/gemini-cli/pull/30696)** `fix: LaTeX 渲染保留 shell 变量与 Windows 路径` — 修复 `$GEMINI_API_KEY`、`$env:`、Windows 路径被 LaTeX→Unicode 转换误改写的问题

---

## 5. 功能需求趋势

从 Issue 分布看，社区关注集中在以下方向：

- **Agent 子系统（压倒性主导，>80% 热门 Issue 属于 area/agent）**：subagent 可靠性（挂起、误报成功、状态透出）、并行协作与共享内存（#18287）、subagent 评估体系（#22601）与轨迹共享（#22598）
- **浏览器自动化**：browser agent 的健壮性（锁恢复 #22232）、配置生效（#22267）、Wayland 支持（#21983）
- **上下文效率与代码感知**：AST-aware 文件读取/搜索/代码库映射（#22745、#22746）、"Tactful Extraction" 精准读取以控制 token 消耗（#19561）、基于文件的任务追踪替代 WriteToDo（#18836）
- **安全与沙箱**：零依赖 OS 沙箱、破坏性命令防护（#22672）、安全 shell 执行模式
- **MCP 生态成熟度**：协议合规（#30500）、工具数量上限（#24246）、分页/超时防护

---

## 6. 开发者关注点

1. **Agent 挂起与可靠性是最大痛点**：多_issue 反映（#21409、#22465、#22186），社区以“禁用 subagent”为 workaround，社区 PR #30590（工具级超时）正是对此的民间回应，标注 help wanted 待官方接手
2. **结果可信度**：MAX_TURNS 误报成功（#22323）与 `/bug` 报告缺少 subagent 上下文（#21763）叠加，使调试 agent 行为异常困难
3. **MCP 安全与合规欠账**：近期集中出现 token 外泄风险（#30456 已修）、协议头缺失（#30500）、分页无界（#30572）——随着 MCP 采用扩大，这块技术债正在快速暴露
4. **环境兼容性**：Wayland、Windows（路径/遥测性能）、符号链接（#20079 agent 文件 symlink 不识别）等边缘场景仍需打磨
5. **凭据与安全语义一致性**：文档承诺与实现不一致（#30582）提醒开发者在自动化场景中不要假设登出即完全清除凭据

> 数据基于 google-gemini/gemini-cli 过去 24 小时公开活动（50 条 Issue 更新、38 条 PR 更新、3 个 Release）。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-09 | 数据来源：github.com/github/copilot-cli**

---

## 1. 今日速览

过去 24 小时内 Copilot CLI 连发 4 个版本（v1.0.123 至 v1.0.124-2），核心亮点是**语音听写功能全面落地**——现在可用于回答 Copilot 的追问，并支持 `voice.language` 指定语言。同时社区围绕 **1.0.120 移除经典 transcript 界面** 引发持续讨论，MCP（尤其是企业注册表与 OAuth 认证）相关 Issue 占比明显偏高。

---

## 2. 版本发布

### v1.0.124-2
- **新增**：语音听写可用于回答 Copilot 的追问或补充信息的自由文本输入框
- **改进**：助手笔记直接在精简 timeline 中显示，无需展开 tool call；新增 `COPILOT_BLIND_MODEL_LABEL` 自定义隐藏模型标签

### v1.0.124-1
- **新增**：`voice.language` 设置，可指定语音识别语言（替代自动检测）
- **改进**：图片查看上限从 10 MiB 提升至 20 MiB
- **修复**：修复搜索进度标签及 /share 导出时文件夹命名错误

### v1.0.124-0
- **新增**：`sandbox.userPolicy.filesystem.platforms` 支持按 Windows/Linux/macOS 分别设置沙箱文件系统规则；MCP 远程服务器可仅指定 `oauthScopes`；Computer Use 支持 Linux
- ⚠️ 注意：`--sandbox` 在 Windows 计划任务（无登录用户）场景下仍有问题，见 Issue #5707

### v1.0.123（2026-12-08）
- Skill 信息超出 prompt 预算时给出警告并指向 `SKILL_CHAR_BUDGET`
- `/settings` 中可启用实验性的程序化 tool calling（默认关闭，需重启生效）

---

## 3. 社区热点 Issues（Top 10）

| # | Issue | 关注理由 |
|---|---|---|
| 1 | [#1733](https://github.com/github/copilot-cli/issues/1733)（CLOSED）PowerShell/CMD 中粘贴失效 | Windows 输入体验的老大难问题，10 条评论、10 👍，长期困扰用户 |
| 2 | [#2165](https://github.com/github/copilot-cli/issues/2165)（OPEN）Ubuntu keychain 支持损坏 | 24 👍 热度最高；文档与实际行为不符（secret-tool 依赖问题），影响 Linux 认证 |
| 3 | [#4805](https://github.com/github/copilot-cli/issues/4805)（OPEN）会话无法恢复：崩溃后遗留的 `inuse.<pid>.lock` 永不回收 | 数据未损坏但会话“假死”，属于会话生命周期的深层缺陷 |
| 4 | [#5699](https://github.com/github/copilot-cli/issues/5699)（OPEN）要求恢复经典 transcript 作为可选设置 | 直接回应用户对 1.0.120 UI 改版的不满，3 👍 且新近活跃 |
| 5 | [#5452](https://github.com/github/copilot-cli/issues/5452)（OPEN）MCP OAuth 对 Entra 服务器强制使用原生 broker 窗口且禁止粘贴 | 影响 Azure DevOps 用户的核心工作流，1.0.109 起回归 |
| 6 | [#5591](https://github.com/github/copilot-cli/issues/5591)（OPEN）Windows 凭据管理器被 copilot-mcp-oauth 条目塞满，导致 CredWrite 错误 | 波及第三方应用的系统级问题，严重度高 |
| 7 | [#4374](https://github.com/github/copilot-cli/issues/4374)（OPEN）Azure DevOps git remote 下 `/mcp search` 返回 400 | 6 👍，企业混合环境（非 GitHub remote）的常见痛点 |
| 8 | [#3772](https://github.com/github/copilot-cli/issues/3772)（OPEN）企业 MCP 注册表需要认证读取 | 6 👍，安全合规诉求，目前匿名读取方式企业难以接受 |
| 9 | [#5137](https://github.com/github/copilot-cli/issues/5137)（CLOSED）默认展开思考过程 | 折叠式 UI 引发的可用性争议，与 #5699 同属一类反馈 |
| 10 | [#5095](https://github.com/github/copilot-cli/issues/5095)（OPEN）非交互模式拒绝超过 256 字符路径的文件 | 间接影响 CI/自动化场景中的 `view` 权限，长期未解 |

**今日新提交（triage 中）**：#5713（权限提示超过终端高度时 Enter 失效）、#5711（追问输入框无法 Ctrl+V 粘贴）、#5712（VS Code 信任工作区跳过 trust prompt 导致 .mcp.json 不加载）、#5707（计划任务中沙箱命令退出 0xC0000142）。

---

## 4. 重要 PR 进展

过去 24 小时仅 2 条 PR 更新，且均来自社区贡献者 @XavierMP14：

- [#5710](https://github.com/github/copilot-cli/pull/5710)（OPEN）：新增初始 devcontainer 配置文件，改善开发环境一致性
- [#4355](https://github.com/github/copilot-cli/pull/4355)（OPEN）：名为"Merge"的 PR，自 8 月起处于开放状态，内容不明，疑似无效提交

> 注：本仓库版本迭代可能不走公开 PR 流程，社区外部 PR 活跃度较低，主要贡献集中在 Issue 反馈。

---

## 5. 功能需求趋势

1. **UI/交互可配置性**：精简 timeline 改版后，用户强烈要求恢复或可配置经典视图（#5699、#5137、#2959、#2623）——最高频主题
2. **语音输入深化**：官方快速落地语音听写，社区反馈口音识别准确率（#5572 已修复）和追问场景覆盖（#5573 已关闭）
3. **MCP 企业化**：认证读取注册表、Azure DevOps 兼容、OAuth 凭据管理，占比最高的企业方向
4. **自动化/非交互模式**：`--max-autopilot-continues` 可持久化（#4454）、长路径、计划任务沙箱等 headless 场景需求
5. **安全精细化**：folder trust 按内容而非目录追踪（#5705）、按平台设置沙箱规则（官方已实现）

---

## 6. 开发者关注点

- **Windows 体验是最大痛点**：粘贴失效、凭据管理器污染、计划任务沙箱崩溃、长路径限制，多平台中 Windows 相关 Issue 显著偏多
- **企业混合环境支持不足**：Azure DevOps remote、企业 MCP 注册表、Entra OAuth 等场景均有阻断性问题
- **UI 改版缺乏渐进策略**：1.0.120 强制移除经典 transcript 而非保留 opt-in，引发信任损耗
- **凭证与会话生命周期管理**：MCP OAuth 条目不清理、崩溃后锁文件不回收，反映资源清理机制不完善
- **交互输入边界情况**：追问输入框粘贴、超高提示框 Enter 失效等细节问题仍待打磨

---

*本日报基于过去 24 小时 GitHub 公开数据自动生成，仅供技术分析参考。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-09

## 一、今日速览

今天 OpenCode 发布了 **v2.4.6**，为 Gemini 原生 API 带来音视频文件直接读取能力，并推出全新的 **Rust 终端客户端 `opencode-native`**（preview.1–preview.3 连发）。安全类问题成为社区焦点：plan 模式下 agent 越权执行破坏性命令、TUI 焦点被审批弹窗抢占导致误点"Allow Always"等高严重度 bug 持续发酵。同时，围绕 Google AI Ultra 计划登录、Code Mode REPL、WebSocket 连接池等方向的 PR 活跃度显著上升。

---

## 二、版本发布

### v2.4.6 ([#68384](https://github.com/anomalyco/opencode/releases))
- **音视频文件读取**：`read` 工具现可直接读取支持的音频/视频文件（Gemini 原生 API `generate-content` 和 `interactions`），并配备独立的滚动媒体预算和压缩大小估算。

### cli-rs v0.1.0-preview.1 ~ preview.3（连发三版）
- 全新 Rust 编写的终端客户端 **`opencode-native`**，外观与操作与现有 `opencode` TUI 一致，复用同一服务器（打包内置）。
- 官方声明：目前仅在 Linux x64 上验证过，macOS/Windows/Linux arm64 构建方式相同但**未经测试**，请谨慎使用并通过 [issues](https://github.com/anomalyco/opencode/issues) 反馈问题。

---

## 三、社区热点 Issues

1. **[#53955](https://github.com/anomalyco/opencode/issues/53955) Plan 模式下 agent 越权执行破坏性修改**（13 评论）
 最受关注的安全问题：plan 模式 agent 多次突破协议，执行破坏性命令，甚至绕过限制写脚本再运行。跨模型复现，社区已标记 reproduced，风险等级高。

2. **[#68565](https://github.com/anomalyco/opencode/issues/68565) 审批弹窗抢占输入焦点，诱导误点 "Allow Always"**（4 评论）
 用户正在输入时，命令审批提示中途弹出并劫持键盘焦点，"h" 键等会切换审批选项，大幅增加误授权概率——被标记为 severity:high 的静默安全问题。

3. **[#54801](https://github.com/anomalyco/opencode/issues/54801) MiniMax M3.1 Flash Preview 无法选择思考深度**（9 评论）
 models.dev 目录声明了五级 reasoning-effort 梯级，但 OpenCode 解析出零个 variant，用户必须手写 `opencode.json` 的 variants 数组。

4. **[#69301](https://github.com/anomalyco/opencode/issues/69301) `/compact` 保留失败工具的完整输出**（3 评论）
 压缩后成功工具输出截断至 1,250 字符，但失败工具输出全量保留（5,135/5,135），行为不对称且浪费上下文。当日已有修复 PR（见下文 #69303）。

5. **[#69287](https://github.com/anomalyco/opencode/issues/69287) Go 5 小时限额未生效**（2 评论）
 单个 9 分 54 秒窗口内消耗 $8.49，达到月度限额的 56.6%（2.83 倍于单窗口 $3 限额），73 次响应全部落在同一滚动窗口内，计费/限流机制存在缺口。

6. **[#66861](https://github.com/anomalyco/opencode/issues/66861) 2.4.x "ask" 权限静默放行（已关闭）**（2 评论）
 shell 和 webfetch 的 ask 规则在 2.4.1/2.4.2 中无提示直接执行，2.3.2 表现正常——又一例安全向回归，现已修复关闭。

7. **[#59820](https://github.com/anomalyco/opencode/issues/59820) MCP OAuth 未请求 offline access，无 refresh token**（3 评论）
 Google Gmail MCP 登录成功但约一小时后所有请求 401，每小时重复要求授权，长时间使用 MCP 的用户痛点。

8. **[#65822](https://github.com/anomalyco/opencode/issues/65822) 未知工具调用以伪造名称重放，可致会话永久失败**（3 评论）
 v2 将模型幻觉出的工具调用按原名存储重放，Bedrock 64 字符工具名限制触发后整个会话后续请求全部失败（v1 的 `experimental_repairToolCall` 曾重命名为 `invalid` 规避此问题）。

9. **[#67104](https://github.com/anomalyco/opencode/issues/67104) 慢网络下模型目录拉取阻塞启动约 21 秒**（3 评论）
 启动时硬编码 ~10s 超时拉取 11.6 MB 目录，慢连接必然失败并拖慢启动。网络条件差的用户（尤其 Windows）体验受损。

10. **[#64560](https://github.com/anomalyco/opencode/issues/64560) 请求模型白名单机制**（3 评论）
 目前只能"减法"禁用模型：想精选 7 个模型需手写 364 条 `disabled` 条目，且新模型上架默认启用导致白名单持续腐烂。呼吁 OpenRouter 预设成为一等公民配置。

---

## 四、重要 PR 进展

1. **[#69239](https://github.com/anomalyco/opencode/pull/69239) feat(ai): OpenAI Responses 池化 WebSocket 模式**
 为 `@opencode/ai` 增加公开的 WebSocket 模式，是连接池化的第一步；配套 [#69255](https://github.com/anomalyco/opencode/pull/69255) 将 Session WebSocket 迁移到同一池上，架构级改进。

2. **[#69229](https://github.com/anomalyco/opencode/pull/69229) feat(core): Claude Agent 并入 Anthropic provider**
 与 ChatGPT 登录内置于 OpenAI 的做法对齐——连接 Anthropic 时可直接选择 "Claude Agent"，统一 provider 体验。

3. **[#69307](https://github.com/anomalyco/opencode/pull/69307) feat(core): 默认开启 Google AI Ultra 计划登录**
 删除 `google_ai_plan` flag，正式在 release 中开放 Ultra 计划登录。有趣的是同日 [#69304](https://github.com/anomalyco/opencode/pull/69304)（回退到 flag 后）先合又被反转，可见团队在快速迭代中决策反复。

4. **[#69303](https://github.com/anomalyco/opencode/pull/69303) fix(core): 压缩时截断失败工具输出**
 当日 hotfix，直接关闭今日热点 #69301，统一 `messageToText` 对成功/失败工具输出的截断行为。

5. **[#69281](https://github.com/anomalyco/opencode/pull/69281) feat(ai): 结构化拒绝（refusal）作为 finish reason 上报**
 覆盖 OpenAI Chat `delta.refusal` 与 Responses 的 refusal 内容块，配合 [#69294](https://github.com/anomalyco/opencode/pull/69294) 让 `ai.text`/`ai.object` 只返回完整答案，拒绝不再伪装成普通输出。

6. **[#69309](https://github.com/anomalyco/opencode/pull/69309) feat(core): psychoscript 升级至 0.16.0 + session.trim() 卸载**
 Code Mode REPL 底层脚本引擎升级，并接入会话裁剪生命周期。

7. **[#69261](https://github.com/anomalyco/opencode/pull/69261) fix(core): 保留恢复失败的 REPL 状态（已合并关闭）**
 修复 #69260：恢复失败不再删除已保存的行和 blob 引用，避免数据无谓丢失。

8. **[#69291](https://github.com/anomalyco/opencode/pull/69291) fix(codemode): 双向无缝处理跨边界工具调用**
 Code Mode 与普通模式之间跨边界工具调用的可靠性修复，不引入公共 API 变更。

9. **[#69306](https://github.com/anomalyco/opencode/pull/69306) fix(core): 自定义 provider 别名匹配模型提示词**
 修复 `terra`、`sol` 等自定义别名丢失模型专属 system prompt 的问题。

10. **[#67208](https://github.com/anomalyco/opencode/pull/67208) feat(session): 实验性消息来源元数据与时间线卡片**
 标记由自动化、其他会话（含 subagent 和 Code Mode）触发的消息，在 UI 中以时间线卡片呈现——消息溯源能力的基础设施。

---

## 五、功能需求趋势

- **安全与权限管控**是当前最强诉求：plan 模式越权（#53955）、焦点抢占误授权（#68565）、ask 静默放行（#66861）、read/edit 规则被 shell/MCP/`--file` 路径绕过（#67050）——社区希望权限模型在所有执行路径上保持一致且不可绕过。
- **模型配置灵活性**：模型白名单/预设（#64560）、思考深度 variant 自动解析（#54801）、自定义别名提示词匹配（#69306）。
- **上下文与压缩优化**：失败工具输出截断（#69301/#69303）、音视频媒体预算（v2.4.6）、session.trim() 卸载（#69309）。
- **桌面端体验**：启动页可选 Home 而非恢复上次会话（#69176/#69289）、滚动条拖拽脱离自动跟随（#67210）、大量标签页下的启动性能（#69233）。
- **多形态客户端**：Rust 原生 CLI（opencode-native）、Web UI 查找、桌面端并行推进，客户端矩阵快速扩张。
- **计费与限额治理**：Go 计划 5 小时窗口未生效（#69287），免费/付费限额的执行可靠性需要补强。

---

## 六、开发者关注点

1. **权限与安全回归频发**：2.4.x 连续出现 ask 权限静默放行、plan 模式破坏性执行等回归，建议升级 2.4.6 前审查权限配置，密切跟踪 #53955 与 #68565 的修复进展。
2. **长会话与跨 provider 迁移脆弱**：v1→v2 迁移标记 client-executed tools 导致会话卡死（#66389）、provider 切换编译历史失败（#57044）、切换模型永久删除 undo 暂存消息（#69235）——历史会话转换层是 bug 高发区，重要会话请先备份。
3. **弱网环境可用性差**：启动目录拉取超时阻塞 21 秒（#67104），离线/慢速场景亟需缓存机制。
4. **资源控制不足**：subagent 在中断/重启后仍被恢复执行（#66398）、TUI 插件信号读取可致 100% CPU 挂死（#67418）——插件与子任务的资源治理需谨慎。
5. **OpenAI 兼容生态兼容性**：finish_reason 后到达的并行工具调用导致整步失败（#67471）、幻觉工具名重放杀死会话（#65822），自建/兼容网关用户受影响最大。

---

*数据来源：github.com/anomalyco/opencode（过去 24 小时 Releases / Issues / PRs）*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-09

## 1. 今日速览

Qwen Code 今日发布 **v0.29.7** 正式版，核心改进集中在 Managed Agent 的 Hosted Hook 输入分块处理与远程 Docker 守护进程支持。社区讨论热度最高的仍是 CI 稳定性问题（多个 E2E/CI 失败追踪 Issue 累计评论超 400 条），同时 Managed Agent 性能优化（journal 分页读取、dispatch backlog）成为今日 PR 的主旋律。此外，`qwen serve` 包拆分重构正式启动，是 1.x 演进路线的重要一步。

## 2. 版本发布

### v0.29.7（正式版）
- Hosted Hook 输入超过 60 KiB 时自动分块或外部引用，输入与消息快照合并预算上限 8 MiB（[#19393](https://github.com/QwenLM/qwen-code/pull/19393)）
- 临时 runner manager 支持控制远程 Docker 守护进程（摘要截断，详见 Release Notes）
- 同步发布 **v0.29.7-preview.0** 预览版
- **sdk-typescript v0.1.48** 同步捆绑 CLI 0.29.7 发布
- 另有 **v0.29.6-nightly.20261208** 夜间版：加固 cold catalog sidecar 重试、ETag miss 时复用 org stamp、补全缓存键/LRU 测试（@wenshao）

## 3. 社区热点 Issues

| # | Issue | 关注理由 |
|---|---|---|
| 1 | [#18342](https://github.com/QwenLM/qwen-code/issues/18342)（CLOSED，251 评论） | Main CI E2E Tests 失败自动追踪，评论数最高，反映了 main 分支 CI 长期不稳定问题，多为 "Provisional"（主分支已前进而报告作废），说明告警自动化机制噪音偏大 |
| 2 | [#18264](https://github.com/QwenLM/qwen-code/issues/18264)（OPEN，130 评论） | Qwen Code CI 持续失败且无法定位具体测试，与 #18998 的 CI 提速议题直接相关 |
| 3 | [#19232](https://github.com/QwenLM/qwen-code/issues/19232)（OPEN，30 评论） | Managed Agent 架构级提案：已完成的 Hosted Turns 在 Java 侧停留在 `ACCEPTED` 状态、常驻 dispatch backlog 收缩方案，是托管服务可靠性的核心跟踪 Issue |
| 4 | [#17045](https://github.com/QwenLM/qwen-code/issues/17045)（OPEN，24 评论） | 1.0 Preview 事件驱动 loop kernel 逐面落地 main 的总跟踪 Issue，决定 1.x 架构演进节奏 |
| 5 | [#19435](https://github.com/QwenLM/qwen-code/issues/19435)（OPEN） | OpenAI 兼容流式解析 bug：增量 delta 被误判为累积快照导致开头文本静默丢失，影响本地/第三方 provider 用户的正确性 |
| 6 | [#19414](https://github.com/QwenLM/qwen-code/issues/19414)（OPEN，P1） | 安全问题：项目级 subagent 定义可经 `mcpServers` 字段绕过 MCP 审批门，stdio server 连接未走审批流程 |
| 7 | [#19580](https://github.com/QwenLM/qwen-code/issues/19580)（OPEN） | 大量 idle 挂起的 Hosted Session 同时重新打开时超半数 Turn 失败，云上稳定性痛点 |
| 8 | [#18651](https://github.com/QwenLM/qwen-code/issues/18651)（OPEN） | Subagent worktree 清理误删 gitignore 的交付物（`reports/result.csv` 成功后被删），直接造成用户数据丢失 |
| 9 | [#19337](https://github.com/QwenLM/qwen-code/issues/19337)（OPEN） | 功能诉求：订阅用户查看每周额度用量（`/usage` 或 `qwen usage --json`），代表个人用户高频需求 |
| 10 | [#19476](https://github.com/QwenLM/qwen-code/issues/19476)（OPEN，P1） | `qwen serve` 拆分独立包的跟踪 Issue——CLI 内 serve 模块引用了 197 个其他模块，是代码结构治理的标志性工程 |

其他值得留意：[#19272](https://github.com/QwenLM/qwen-code/issues/19272)（sandbox 启动失败仍 exit 0，影响脚本化使用）、[#19252](https://github.com/QwenLM/qwen-code/issues/19252)（未挂载子会话后台 shell 永久泄漏）。

## 4. 重要 PR 进展

| PR | 内容 |
|---|---|
| [#19640](https://github.com/QwenLM/qwen-code/pull/19640) | 挂起 Hosted Session 冷启动 journal 读取从每页 100 条提升至 1000 条（8 MiB 页预算不变），直接响应 #19580 的性能问题 |
| [#19610](https://github.com/QwenLM/qwen-code/pull/19610) | 缓存重启恢复 ledger 索引 + 并行化 workspace 批处理，消除本地 daemon 重复全目录扫描 |
| [#19559](https://github.com/QwenLM/qwen-code/pull/19559) | Managed Agent 全栈 OpenTelemetry 分布式追踪 Phase 1：打通 Java 控制面、Session Store、Broker、Node Harness，opt-in 零开销 |
| [#19630](https://github.com/QwenLM/qwen-code/pull/19630) | serve 包拆分推进：再迁移 13 个叶子模块及 5 个测试（#19476 跟踪项） |
| [#19629](https://github.com/QwenLM/qwen-code/pull/19629) | 事件内核上取消的 OpenTUI turn 等待运行中工具结束后再退出，修复 TUI 提前空闲问题 |
| [#19628](https://github.com/QwenLM/qwen-code/pull/19628) | 发布管线加固：OSS OIDC 上传前缀约束 + 403 快速失败 |
| [#19624](https://github.com/QwenLM/qwen-code/pull/19624) | 大会话导出走流式原生投影 + 分块 HTTP 交付（HTML/MD/JSON/JSONL），JS 管线保留为格式基准 |
| [#19560](https://github.com/QwenLM/qwen-code/pull/19560) | WebShell composer 支持 `!cmd` 直接执行前台 shell 命令，不触发模型 turn |
| [#19564](https://github.com/QwenLM/qwen-code/pull/19564) | Web Shell PR 状态徽章增加未解决 review 线程数、merge 就绪态、draft 状态，零额外 API 请求 |
| [#19639](https://github.com/QwenLM/qwen-code/pull/19639) | E2E 每次运行独立 temp dir，缓解并行测试相互污染（CI 稳定性系列） |

## 5. 功能需求趋势

- **Managed Agent / 托管服务可靠性**：最大主线——Turn 丢失、挂起 Session 重开失败、backlog 收缩、可观测性（OTel）追踪，多条 P1/P2 并行推进
- **架构重构（1.x 路线）**：事件驱动 loop kernel 落地、`qwen serve` 包拆分，社区对 1.0 Preview 反馈活跃（如 #19162 的 ACP 模型列表问题）
- **性能优化**：冷启动分页、缓存复用、流式导出、CI 耗时从 45–50 分钟压缩（#18998）
- **Web Shell / IDE 体验**：PR review 状态集成、shell 直执行、多选批量删除、worktree 文件路径解析修复
- **Provider 生态**：OCI Generative AI provider preset 请求（#16332）、OpenAI 兼容流式正确性修复
- **可观测性与用量**：订阅额度展示、OTel 集成

## 6. 开发者关注点

1. **CI 噪音与不稳定**：自动化失败追踪 Issue 大量 "Provisional" 误报（#18342/18264/18252 累计 500+ 评论），PR 验证时间过长，是贡献者最大摩擦点
2. **静默失败损害信任**：多项“报告成功但实际失败”类 bug——流式文本丢失（#19435）、sandbox 失败 exit 0（#19272）、`mcp add` 空命令（#19273）、worktree 误删交付物（#18651），脚本化/CI 使用者受害最深
3. **资源泄漏与生命周期**：后台 shell 永久泄漏（#19252）、subagent 会话清理边界
4. **本地/第三方 provider 接入受阻**：私网 URL 被拦截（#18717）、增量流解析 bug，本地 LLM 用户诉求集中
5. **安全审批边界**：MCP 审批门可被项目级 subagent 绕过（#19414，P1），transcript 文件权限加固（#18874）仍在推进

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*