# AI CLI 工具社区动态日报 2026-12-25

> 生成时间: 2026-12-25 00:11 UTC | 覆盖工具: 7 个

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

**报告日期：2026-12-25 | 数据范围：过去 24 小时社区动态**

---

## 1. 生态全景

AI CLI 工具已从“终端里的补全助手”全面演进为**多形态 Agent 平台**：Claude Code 巩固桌面+云端+SDK 全链路地位，Codex 保持高频 alpha 迭代并拓展移动/桌面端，Qwen Code 与 OpenCode 则探索 Web Shell、多租户托管等自托管方向。各工具的共同战场集中在三个维度：**Agent 权限与安全边界的精细化**、**长会话/多会话状态管理的正确性**、以及**成本透明度（配额计量、缓存优化）**。值得注意的是，社区冲突点正从“功能缺失”转向“信任危机”——静默降级、误报成功、破坏性操作等可信性问题成为最高优先级议题。

---

## 2. 各工具活跃度对比

| 工具 | 今日 Issue 热点数 | PR 更新数 | Release | 迭代节奏 |
|---|---|---|---|---|
| **Claude Code** | ~10 热点（含 2 紧急） | 0 | v2.1.358 | 稳定版节奏，PR 看板静默 |
| **OpenAI Codex** | 10 热点 | 10+ | **7 个 alpha**（0.181.0-alpha.14~20） | 全场最快 |
| **Gemini CLI** | 10 热点 | 10 | 无 | 无版本日，社区贡献活跃 |
| **Copilot CLI** | 16 条更新 | 0 | 2 个补丁（v1.0.130-7/8） | 双补丁快节奏 |
| **Qwen Code** | 10 热点 | 10 | **v0.31.1**（CLI+Desktop+SDK 全家桶） | 大版本密集，wenshao 单人主导 9/10 PR |
| **OpenCode** | 10+ 热点 | 10 | 无 | 桌面端打磨期 |
| **Kimi Code CLI** | 0 | 0 | 无 | 静默 |

> Codex 发布频率最高但均为 alpha；Qwen Code 是唯一发布正式全家桶的工具；Kimi Code 完全无活动，处于观察期。

---

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **Agent 权限/安全防护精确化** | Claude Code、Codex、Gemini、Copilot、OpenCode | Claude auto 模式 `rm` 判断与拒绝理由透明（#105336/#120370）；Codex safety-check 误拦业务代码（#70590/#70593）；Gemini 破坏性 git 操作防护（#22672）；Copilot Agent 误杀 PowerPoint 进程（#5849）；OpenCode `cd` 重定向绕过权限（#66053） |
| **非交互/自动化集成（stream-json、headless、CI）** | Claude Code、Codex、Copilot、Qwen Code | Copilot `-p` 模式 OAuth 回归（#5848）；Qwen stream-json 审批挂死修复（#22325）；Claude Agent SDK 权限回调旁路 |
| **上下文/Token 成本管理** | Copilot、Qwen、OpenCode、Gemini | Copilot Claude 缓存 5min TTL 太短（👍30 最高赞）；Qwen 上下文交接续跑（#15545）；OpenCode 压缩触发阈值解耦；Gemini AST 精准读取降 token |
| **Subagent/编排可信度** | Gemini、Claude Code、Qwen Code | Gemini subagent 误报成功（#22323 P1）+ 不主动调用 skill（#21968 P1）；Claude subagent 缓存断点优化（#118930）；Qwen Turn 收敛性 |
| **Windows 体验** | Claude Code、Codex、Copilot、OpenCode | Claude PowerShell 延迟/Git Bash；Codex Junction 数据丢失（已 100% 复现）+ MSIX 更新失败；Copilot Intune 部署受阻；OpenCode Windows 内存泄漏 3-5 MB/s |
| **MCP 生态可靠性** | Codex、Copilot、OpenCode、Claude Code | Codex 8MiB 回复传输恢复（#70628）；Copilot 企业 MCP 发现修复；OpenCode mTLS MCP 需求（#75820） |

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|---|---|---|---|
| **Claude Code** | 企业级全栈（云会话、OIDC、Bedrock、a11y） | 企业重度付费用户、视障用户均有覆盖 | 模型驱动安全策略（Opus cryptanalysis 防护），闭源一体 |
| **Codex** | 功能广度 + 移动/桌面/沙箱 | 订阅制个人与自动化用户 | Rust TUI + 高频 alpha；多模型矩阵（Astra/Luna）但透明度受质疑 |
| **Gemini CLI** | Agent 编排 + 架构开放讨论 | 社区贡献者、技术探索型用户 | 唯一以提案/EPIC 形式公开讨论架构（AST 工具、零依赖沙箱），社区驱动修复 |
| **Copilot CLI** | BYOK 多模型 + 企业管控 | GitHub 生态企业用户、自备 API Key 用户 | 站在 GitHub 企业策略层（Intune、App token、模型策略），模型中立 |
| **Qwen Code** | 自托管服务端 | 私有化部署/多租户运营方 | Managed Agent daemon + Web Shell 产品化，最接近“可运营平台” |
| **OpenCode** | 本地模型 + 桌面端 | 本地 LLM 用户（Ollama/LM Studio） | TS/Rust 双实现 + Rune 插件 VM，开源社区协作 |

---

## 5. 社区热度与成熟度

- **讨论热度最高**：Codex（配额+降级争议引爆，#67784 46 评论）与 Claude Code（GitLab 集成 64 评论/163 👍，长期高热）
- **工程迭代最快**：Codex（7 alpha/日）、Qwen Code（正式版全家桶 + 10 PR，但单一贡献者 wenshao 主导，bus factor 风险显著）
- **CI 治理压力最大**：Qwen Code——前 6 热点 issue 均为 CI 失败追踪（累计 600+ 评论），反映快速扩张期的工程债
- **贡献者生态最开放**：Gemini CLI 与 OpenCode，以社区 PR 修复安全与稳定性问题；OpenCode 的 stale 机器人误关有效 PR 则暴露流程摩擦
- **成熟度分层**：Claude Code / Copilot 处于“精细打磨+企业渗透”阶段；Codex / Gemini 处于“快速演进+信任建立”阶段；Qwen Code / OpenCode 处于“平台化探索”阶段；Kimi Code 处于静默期

---

## 6. 值得关注的趋势信号

1. **“所选即所得”成为用户底线**：Codex 疑似静默降级至 Luna + 配额仍按原模型计费（#69748/#69755，含 18 万 HPC 核时损失案例），与 Claude cryptanalysis 误杀会话共同指向——**不可解释、不可恢复的模型侧行为是当前最大信任风险**。开发者应留存 ModelTrace 类证据并设置无人值守成本护栏。
2. **Agent 安全进入“误伤治理”阶段**：三家工具（Claude/Codex/Copilot）同日出现安全机制误伤正常用例的报告。行业趋势是从粗粒度拦截转向规则透明 + 降级逃生路径（Claude v2.1.358 的 `rm` 精细判断即此方向）。
3. **状态报告可信度 > 功能丰富度**：Gemini subagent 误报成功（P1）、Qwen Turn 永久 active、Claude 模型认知与实际不符（#113411），说明长周期自动化场景下“如实报告未完成”比“多做功能”更稀缺。
4. **成本工具链成为竞争点**：缓存 TTL、压缩阈值、subagent 缓存断点等 token 成本议题在高赞 issue 中占比明显上升，重度用户正在用脚投票。
5. **自托管/多租户是差异化蓝海**：Qwen Code Web Shell + Managed Agent 的密集投入，叠加 OpenCode 本地模型需求（#6231 👍250），显示企业私有化部署是巨头订阅模式之外的真实需求。
6. **Windows 与 Linux 是系统性短板**：Windows 数据丢失（Codex Junction）、内存泄漏（OpenCode）、部署受阻（Copilot Intune）；Linux 平台平权诉求（Codex Skydive #68349 👍24、Gemini Wayland）。跨平台一致性与功能对等将影响企业选型。

**给技术决策者的建议**：企业选型应重点评估权限模型一致性（SDK 回调是否被旁路）、非交互模式成熟度、以及计费透明度；重度自动化用户优先关注 Qwen 的收敛性修复与 Codex 稳定版，暂缓在关键路径上使用 alpha 版本。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

*数据截止 2026-12-25 · 来源：github.com/anthropics/skills*

---

## 一、热门 Skills 排行（按关注度）

> 注：本期热门 PR 普遍为长期 OPEN 状态、评论数据缺失，关注度按更新活跃度与关联 Issue 热度综合判断。

| # | Skill / PR | 功能与热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 兼容性修复** [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 mcp>=2.0 的 `streamable_http_client` 重命名与自定义 header 配置，关联 #1668。MCP 生态快速迭代导致官方 skill 跟进滞后，是社区痛点 | OPEN |
| 2 | **skill-creator 触发评测修复** [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离触发评测、修复 Windows `select()` 失败与误报。skill-creator 的 eval 体系问题密集（关联 #556、#1352、#1383），是 Issues 区最集中的技术焦点 | OPEN |
| 3 | **pyxel 复古游戏开发** [#525](https://github.com/anthropics/skills/pull/525) | 由 Pyxel 作者本人提交，覆盖 2D 游戏、像素美术、精灵动画。作者本人维护，存活近 10 个月仍活跃 | OPEN |
| 4 | **notion-spec-to-implementation + resume-auditor** [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术规格转为 Notion 可执行任务；量化简历审计。工作流自动化方向的代表 | OPEN |
| 5 | **webapp-testing 安全加固** [#1980](https://github.com/anthropics/skills/pull/1980) | 消除 `shell=True` 命令注入风险（CWE-78）。呼应 #492 的信任边界/安全问题 | OPEN |
| 6 | **md2video-audio** [#1703](https://github.com/anthropics/skills/pull/1703) | 零成本将 Markdown 编译为带真人配音的 MP4 视频（Marp 管线），多媒体生成方向 | OPEN |
| 7 | **md/pptx/pdf/xlsx 文档技能批量修复** [#1975](https://github.com/anthropics/skills/pull/1975) [#1792](https://github.com/anthropics/skills/pull/1792) [#2212](https://github.com/anthropics/skills/pull/2212) [#2019](https://github.com/anthropics/skills/pull/2019) | pptx 参数校验、docx 超时判定、pdf 表单字段解析、xlsx 外链识别——文档技能是 PR 修复贡献最密集的板块 | OPEN |
| 8 | **proofcore-contract-auditor** [#1771](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust 智能合约静态分析并将审计证明锚定到 TON 链。Web3 方向，但带商业推广嫌疑，存在争议 | OPEN |

---

## 二、社区需求趋势

1. **安全与信任治理**（最高优先级）：[#492](https://github.com/anthropics/skills/issues/492)（48 评论）指出社区 skill 冒用 `anthropic/` 命名空间构成信任边界漏洞——社区强烈要求命名空间隔离与官方签名机制。
2. **组织级技能分发**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论）要求 Claude.ai 内置组织共享技能库，取代 Slack 手工传文件；[#189](https://github.com/anthropics/skills/issues/189) 反馈插件重复安装污染上下文。
3. **skill-creator 质量评测体系**：[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383) 集中暴露触发率误报、Windows 兼容、基准测试静默失败——评测可信度是开发者自建 skill 的核心基础设施需求。
4. **上下文效率与轻量化**：[#1487](https://github.com/anthropics/skills/issues/1487)（claude-api skill 一次性注入 ~156k token 耗尽窗口）与 [#1329](https://github.com/anthropics/skills/issues/1329)（compact-memory 紧凑 agent 状态）反映对 token 经济性的强烈诉求。
5. **跨平台兼容性（Windows）**：[#1120](https://github.com/anthropics/skills/issues/1120) 等多处反馈 AF_UNIX 等仅限 Linux 的实现导致崩溃。
6. **新方向提案**：agent 治理与安全模式（[#412](https://github.com/anthropics/skills/issues/412)）、推理质量门禁流水线（[#1385](https://github.com/anthropics/skills/issues/1385)）。

---

## 三、高潜力待合并 Skills

- [#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder mcp>=2 适配——阻塞 MCP 集成用户，修复诉求迫切。
- [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator eval 稳定性修复——直接回应三大高热度 Issue。
- [#525](https://github.com/anthropics/skills/pull/525) pyxel skill——上游作者维护，持续更新至 2026-12。
- [#2212](https://github.com/anthropics/skills/pull/2212) / [#2215](https://github.com/anthropics/skills/pull/2215) AdityaxDeore 的 pdf/slack-gif-creator 精确修复系列——高产的定向修复贡献者，合并概率高。
- [#1792](https://github.com/anthropics/skills/pull/1792) docx 超时错误上报与结果验证。
- [#2108](https://github.com/anthropics/skills/pull/2108) 文档澄清 document-skills 与同步机制——低风险文档 PR，易落地。

---

## 四、生态洞察（一句话）

**社区诉求的核心已从“新增 skill 功能”转向“skill 生态的可信度与工程质量”——命名空间安全、组织分发、评测准确性与跨平台/上下文效率是当前最集中的四大诉求，而贡献者精力则主要投注于对存量官方文档技能（docx/xlsx/pdf/pptx）的缺陷修复。**

---

# Claude Code 社区动态日报 · 2026-12-25

## 1. 今日速览

今日发布 **v2.1.358**，针对 Windows Git Bash 下 auto 模式的 `rm` 目标推断进行了改进。社区方面，GitLab 集成需求（#12346）继续领跑热度榜，而 **Opus 5.6 密码学安全防护误伤正常会话**成为今日最值得警惕的突发问题——已出现整个会话被卡死、连"打个招呼"都无法进行的情况。今日无 PR 活动更新。

## 2. 版本发布

### v2.1.358
- **Windows**: 改进 auto 模式，使其能够检查 Git Bash 中目标未显式写出的 `rm` 命令（如 `cd out && rm -rf *`），而非直接询问或拒绝。

解读：这是对危险命令安全审查粒度的精细化改进，与今日 Agent SDK 相关的 #120370 反馈形成呼应——auto 模式下危险命令的处理策略正在持续调整中。

## 3. 社区热点 Issues

**① GitLab 集成需求持续升温**（64 评论 / 163 👍）
[#12346](https://github.com/anthropics/claude-code/issues/12346) — 呼吁支持仓库连接、MR 流程与移动端访问。运行近一个月仍是社区呼声最高的功能需求，反映 GitLab 用户群体对 GitHub 集成"对等体验"的强烈期待。

**② Opus 5.6 密码学防护误杀会话**（新近，紧急度高）
[#119780](https://github.com/anthropics/claude-code/issues/119780) — 读取 `anthropics/crypto-notes` 仓库即触发 `[cryptanalysis]` 防护，且一旦触发整个会话陷入死循环，连普通对话都无法进行。同日 [#119738](https://github.com/anthropics/claude-code/issues/119738) 报告破解 Reddit 玩具密码也被误标记。安全防护的精确性与逃生机制是当务之急。

**③ 插件 hooks 多处失灵**
- [#83643](https://github.com/anthropics/claude-code/issues/83643)（OPEN）：Desktop 远程会话同步到 `~/.claude/remote/plugins/` 时遗漏 `hooks/` 目录，插件 hooks 永不触发。
- [#110537](https://github.com/anthropics/claude-code/issues/110537)（CLOSED）：含 hooks 模块的插件从未被记为"已使用"，导致两周后被提示禁用。

hooks 是插件生态的关键基础设施，两处缺陷叠加会显著削弱插件可靠性。

**④ Cloud 会话 OIDC keyless 认证**（33 👍）
[#81502](https://github.com/anthropics/claude-code/issues/81502) — 请求向云端会话签发 OIDC identity token，实现无密钥的云厂商认证（如 GCP Workload Identity）。企业级基础设施用户的典型刚需。

**⑤ Agent SDK auto 模式绕过 canUseTool 回调**（新提交）
[#120370](https://github.com/anthropics/claude-code/issues/120370) — `permissionMode: "auto"` 下危险 `rm` 被直接拒绝，`canUseTool` 回调未被调用，但拒绝消息却声称"只有人工可以批准"。SDK 集成者的权限控制一致性问题。

**⑥ Desktop "Allow once" 后会话自启，与模型认知不符**
[#113411](https://github.com/anthropics/claude-code/issues/113411) — 点击允许后 2-3 秒会话自行启动，但工具结果仍告知模型"用户未启动前不会运行"。模型认知与实际状态不一致会导致行为偏差。

**⑦ Bedrock 流式空闲超时忽略 ping**
[#119282](https://github.com/anthropics/claude-code/issues/119282) — 长工具调用 300 秒后强制中止，即使有 ping 心跳。影响 Bedrock 用户的长时任务稳定性。

**⑧ Subagent 缓存断点优化建议**
[#118930](https://github.com/anthropics/claude-code/issues/118930) — 建议 CLAUDE.md/记忆块后增加缓存断点，让并行 subagent 共享大段公共前缀，显著降低 token 成本。高质量的成本优化提案。

**⑨ VSCode 扩展拒绝在 untrusted 文件夹运行**（regression）
[#113955](https://github.com/anthropics/claude-code/issues/113955) — 回归问题，工作区信任判定过于严格。

**⑩ 屏幕阅读器 (NVDA) 光标跳回旧回复**
[#120366](https://github.com/anthropics/claude-code/issues/120366) — Chrome 中 Remote Control 会话的可访问性缺陷，来自视障用户的详细复现。a11y 议题持续受到关注。

## 4. 重要 PR 进展

过去 24 小时无 PR 更新（共 0 条），本节省略。

## 5. 功能需求趋势

从今日 Issue 全景看，社区需求集中在以下方向：

| 方向 | 代表 Issue | 信号强度 |
|---|---|---|
| **跨平台 git 托管集成** | #12346（GitLab）、GitHub integration 相关 | ⭐⭐⭐⭐⭐ |
| **安全防护精确化** | #119738 / #119780（cryptanalysis 误杀）、#105336（auto 模式拒绝理由含糊） | ⭐⭐⭐⭐⭐ |
| **移动端 / Desktop 功能对等** | #112743（侧栏分组同步）、#103188（移动端浏览器面板） | ⭐⭐⭐ |
| **本地 Desktop 项目与权限模式** | #102945（本地 Projects + 项目级权限） | ⭐⭐⭐ |
| **认证开放性** | #81502（OIDC）、#82266（第三方应用使用订阅认证） | ⭐⭐⭐ |
| **成本与性能优化** | #118930（subagent 缓存）、#120373（PowerShell 输入延迟）、#119282（Bedrock 超时） | ⭐⭐⭐ |
| **Linux Computer Use** | #103071 | ⭐⭐ |
| **本地化 / a11y** | #116401（希伯来语 RTL）、#120366（NVDA） | ⭐⭐ |

## 6. 开发者关注点

1. **安全防护的"误伤+无法恢复"是当前最大痛点**：Opus 5.6 cryptanalysis 防护触发后会卡死整个会话，缺少降级/逃生路径，多位开发者受影响。
2. **auto 权限模式行为不透明**：拒绝时不展示匹配的规则标签（#105336），SDK 中绕过 `canUseTool` 回调（#120370），新版虽在改进 `rm` 判断，但整体一致性仍在磨合。
3. **hooks/插件体系可靠性不足**：hooks 目录同步遗漏、"未使用"误判，影响插件作者与使用者的信任。
4. **企业基础设施用户诉求明确**：OIDC keyless 认证、Bedrock 稳定性、本地 Desktop 项目管理，是付费重度用户的高频关键词。
5. **Windows 体验仍是重灾区**：PowerShell 输入延迟、Git Bash 命令解析、VSCode untrusted 文件夹等多平台问题集中出现在 Windows。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-25**

---

## 一、今日速览

今日 Codex 发布节奏密集，24 小时内连发 7 个 alpha 版本（0.181.0-alpha.14 至 alpha.20），主要围绕 MCP 执行器健壮性、模型列表同步与 TUI 稳定性进行迭代。社区最大争议集中在两点：**疑似模型静默降级路由**（GPT-6.3 Astra 会话被指实际由 GPT-5.6 Luna 服务）与**新 Sound 插件绕过用户意图直接生成音频**的行为变更。配额异常消耗类 Issue 持续发酵，建议订阅用户密切关注。

---

## 二、版本发布

24 小时内连发 7 个 alpha 版本，节奏极快：

| 版本 | 时间线 |
|---|---|
| rust-v0.181.0-alpha.14 ~ alpha.20 | 依次发布 |

发布说明均未附详细 changelog，但从同期合入的 PR 推断，本批次 alpha 主要涵盖：
- MCP 执行器在超大回复（>8 MiB）后的恢复能力
- 模型列表变更通知与缓存失效机制
- TUI 渲染与路径截断性能优化
- Linux sandbox 依赖调整（etherparse 降级）

对 alpha 频率敏感的用户可关注后续稳定版发布说明。

---

## 三、社区热点 Issues（Top 10）

**1. [#67784] 周配额数小时内耗尽（46 评论）**
付费订阅用户的周配额从可支撑 5–6 天骤降至数小时耗尽，自 12 月 13–14 日起集中爆发。是当前讨论最热烈的 rate-limits 类 Issue，多个后续 Issue（#65529 等）与其相互印证。
🔗 https://github.com/openai/codex/issues/67784

**2. [#70477] 模型未启用 Sound 插件即直接生成音频（42 评论，66 👍）**
模型绕过 "sound" 插件，直接输出 MIDI/乐谱/成品音频，被用户视为行为回归（实为 Astra-6.3 上模型能力溢出）。高赞高讨论，衍生出 #70608 的反向需求。
🔗 https://github.com/openai/codex/issues/70477

**3. [#69748] 疑似模型静默降级至 GPT-5.6 Luna（8 评论）**
用户通过 ModelTrace 随机数指纹推断：自 12 月 14 日起订阅用户的会话被静默路由至 GPT-5.6 Luna，但配额仍按所选题模型速率消耗。若属实，与配额异常类 Issue 高度相关。
🔗 https://github.com/openai/codex/issues/69748

**4. [#69755] Pro 会话被 Luna 服务并烧毁 ~180,000 HPC 核时（4 评论）**
与 #69748 相互印证：Dubias 指纹匹配度 99.7%，无人值守运行造成重大资源损失。模型透明度问题的又一实证。
🔗 https://github.com/openai/codex/issues/69755

**5. [#67707] Goal 模式回归：不支持 Persistent 的模型被强制切换（13 评论，16 👍）**
PR #67314/#67315 移除了传统 Goal 工作流，旧模型用户 `/goal` 被强制切换模型。属于回归类高关注 Issue。
🔗 https://github.com/openai/codex/issues/67707

**6. [#25770] Windows Store 版 Codex 更新反复失败（26 评论）**
MSIX 旧包被锁定导致更新持续失败，长期未解决的 Windows 分发痛点，自 6 月存活至今。
🔗 https://github.com/openai/codex/issues/25770

**7. [#34702] Windows 归档 worktree 时穿透 Junction 删除外部文件（严重数据丢失）**
已 100% 复现的关键数据丢失问题，归档操作跟随 Windows Junction 并删除真实目标目录中的文件。Windows 用户应提高警惕。
🔗 https://github.com/openai/codex/issues/34702

**8. [#44680] Linux 桌面版 relaunch 阻断 full-access 会话中的 sudo（14 评论）**
NoNewPrivs 标志被继承到 relaunch helper，导致 Linux 沙箱全权限会话中 sudo 失效。Linux 沙箱机制的老问题。
🔗 https://github.com/openai/codex/issues/44680

**9. [#68349] 请求 Skydive 支持 Linux（9 评论，24 👍）**
Skydive 已上 macOS、Windows 在路上，Linux 完全未被提及。平台公平性诉求，高赞。
🔗 https://github.com/openai/codex/issues/68349

**10. [#38638] Responses WebSocket 卡死 300 秒/次重试（11 评论）**
连接静默中断后每次重试等待 300s，需 5 次失败才回退 HTTPS，且原 opt-out 旗标已被移除。长期网络可靠性痛点。
🔗 https://github.com/openai/codex/issues/38638

---

## 四、重要 PR 进展（Top 10）

**1. [#70628] MCP executor 在可恢复的超大回复后保持 stdio 打开**
修复单条 >8 MiB 回复导致共享传输关闭、破坏无关并发调用的问题；改为排水超限行并解析 JSON-RPC 请求 ID。
🔗 https://github.com/openai/codex/pull/70628

**2. [#70618] 默认模型列表变更时通知 app-server 客户端**
修复模型选择器在成功 `model/list` 后仍显示陈旧列表的问题——直接回应 #69365/#70438 等模型选择器缺模型类 Issue。
🔗 https://github.com/openai/codex/pull/70618

**3. [#70606] 跟踪模型列表变更，防止拒绝访问后的陈旧缓存加载**
缓存读取与权限拒绝竞争时可能恢复已被撤销的模型；增加模型目录版本跟踪。
🔗 https://github.com/openai/codex/pull/70606

**4. [#70622] 修复 TUI 路径截断的二次方存储开销**
深层路径下 `center_truncate_path` 生成并排序二次方数量的前缀/后缀组合，现改为按偏好顺序按需生成。
🔗 https://github.com/openai/codex/pull/70622

**5. [#70621] Persistent Goal 指示符在 TUI 分页时保持在页脚单行**
修复歧义宽度字符（如 CJK）渲染为两格时 `∞ Persistent` 被挤出行尾的问题。
🔗 https://github.com/openai/codex/pull/70621

**6. [#70552] 会话启动持久化守卫免锁交接**
避免在异步 mutex 持有期间创建/恢复线程，防止启动取消时的清理死锁风险。
🔗 https://github.com/openai/codex/pull/70552

**7. [#70549] 跨 worker spawn/resume 保留离线远程环境**
防止离线远程被丢弃后其他环境成为隐式默认，导致重连后无法使用原远程。
🔗 https://github.com/openai/codex/pull/70549

**8. [#70614] 非策展插件缓存后台变更时通知客户端**
后台 `plugin/list` 刷新此前不会触发 `skills/changed` 或 MCP server 刷新，现统一回调。
🔗 https://github.com/openai/codex/pull/70614

**9. [#70557] V2 记忆提示改用 `PromptFragment::from_fragment` 构建**
UTF-8 安全分块直传，记忆片段同时提供内容与类型，V1 指令保持单一 developer policy 片段。
🔗 https://github.com/openai/codex/pull/70557

**10. [#70554] Linux sandbox 中 etherparse 降级至 0.15.1 并启用 std**
Linux 沙箱依赖收敛，配合近期沙箱相关修复（如 #70617 插件路径暴露）持续打磨。
🔗 https://github.com/openai/codex/pull/70554

另：长期 OPEN 的 **#30880**（检测 Vite+ 管理的 Codex 安装）与 **#31254**（rate limit 后提示替代安装方式）仍有更新，安装器体验在持续改进。

---

## 五、功能需求趋势

从近期 Issues 提炼，社区需求集中在以下方向：

1. **模型透明度与选择权**：静默降级路由（#69748/#69755）、模型选择器缺新模型（#69365/#70438）、模型行为回归（#70477）。这是当前最强烈的诉求——用户要求“所选即所得”。
2. **配额计量可信度**：周配额异常消耗、macOS 听写限额误报（#65875）、限额计费与实际服务不匹配，均指向计量管道需要公开审计口径。
3. **平台平权（Linux）**：Skydive 上 Linux（#68349，24 👍）、Linux 桌面模型列表滞后、Linux 沙箱/NoNewPrivs 问题，Linux 用户被系统性遗漏的感受明显。
4. **会话与工作流管理**：传统 Goal 模式保留（#67707）、侧对话 "Promote to chat"（#36650）、跨会话本地记录搜索（#24136）——用户希望长周期工作流不被强制迁移到新范式。
5. **旧功能回归需求**：Prompt 增强（#32398）、Sound 处理扩展到代码/3D 资产（#70608），表明行为变更缺少渐进迁移路径。

---

## 六、开发者关注点

- **12 月 13–14 日是分水岭**：配额异常、疑似 Luna 降级、质量下滑报告均指向该时间点，多 Issue 交叉印证，建议等待官方口径并自行留存 ModelTrace 指纹证据。
- **Windows 生态风险高**：MSIX 更新失败长期未修（#25770）、Junction 数据丢失已复现（#34702）、CODEX_CLI_PATH 找不到捆绑 CLI（#70249）。Windows 用户在归档 worktree 前务必检查 Junction 链接。
- **无人值守任务成本失控**：#69755 中 18 万 HPC 核时被烧毁，提醒大规模自动化用户设置成本护栏。
- **CLI 0.179+ 的回归项**：`codex resume --add-dir` 拒绝已在 workspace 中的目录（#69148）、安全检查误报网络安全拦截（#70590/#70593）——普通业务开发被 safety-check 误拦的报告在同日出现两例，值得官方归因排查。
- **CLI 升级提示**：0.181 alpha 批次修复多个 MCP/模型列表问题，受 #69365 类问题困扰的用户可关注下一个稳定版。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-25 | 数据来源：github.com/google-gemini/gemini-cli**

---

## 📌 今日速览

今日无新版本发布，社区活跃度集中在 Issue 讨论与社区贡献的 Bug 修复上。Subagent（子代理）生态依然是绝对焦点——从状态误报、技能调用不足到并行协作与后台化，围绕 agent 质量的讨论持续发酵。PR 方面社区贡献踊跃，多个安全相关修复（路径穿越、命令校验、沙箱逃逸）值得关注。

---

## 🚀 版本发布

今日无新版本发布。

---

## 🔥 社区热点 Issues（Top 10）

**1. Subagent 达到 MAX_TURNS 后误报成功** — #22323（P1，14 条评论）
`codebase_investigator` 子代理在耗尽轮次、未做任何分析的情况下仍上报 `success`/`GOAL`，掩盖了真实中断原因。这是影响可信度的高优先级缺陷，社区讨论热烈。
🔗 https://github.com/google-gemini/gemini-cli/issues/22323

**2. 利用模型 bash 特性实现零依赖沙箱** — #19873（P2，9 条评论）
提案：Gemini 3 原生偏好 POSIX 工具链（grep/sed/awk），应在不牺牲安全的前提下释放该能力，配合执行后意图路由。方向性架构讨论。
🔗 https://github.com/google-gemini/gemini-cli/issues/19873

**3. browser_agent 会话接管与锁恢复** — #22232（P3，8 条评论）
浏览器子代理遇到锁定 profile 时采取"fail-fast"策略，提议支持自动会话接管。
🔗 https://github.com/google-gemini/gemini-cli/issues/22232

**4. AST 感知的文件读取/搜索/代码映射评估（EPIC）** — #22745（P2，7 条评论）
探索 AST 工具能否减少错位读取、降低 token 噪音，候选包括 ast-grep、tilth、glyph。
🔗 https://github.com/google-gemini/gemini-cli/issues/22745

**5. Gemini 主动使用 skills 和 subagents 不足** — #21968（P1，7 条评论）
用户反馈：即使任务高度相关，模型也不会自主调用自定义 skill/subagent，需显式指令。反映 agent 编排调度是核心短板。
🔗 https://github.com/google-gemini/gemini-cli/issues/21968

**6. browser subagent 在 Wayland 下失败** — #21983（P1，5 条评论）
Linux Wayland 环境浏览器子代理不可用，影响 Linux 用户体验。
🔗 https://github.com/google-gemini/gemini-cli/issues/21983

**7. 模型在随机位置创建临时脚本** — #23571（P2，4 条评论）
限制 shell 执行后，模型在多个目录散落编辑脚本，工作区清理成本高，污染提交。
🔗 https://github.com/google-gemini/gemini-cli/issues/23571

**8. Agent 应阻止/劝阻破坏性操作** — #22672（P2，4 条评论）
模型偶尔在存在更安全替代时使用 `git reset --force` 等命令，且对 DB 等资源缺乏风险意识。
🔗 https://github.com/google-gemini/gemini-cli/issues/22672

**9. 工具数 > 128 触发 400 错误** — #24246（P2，3 条评论）
工具数量超出限制时 API 报 400，期望 agent 能智能裁剪工具作用域。
🔗 https://github.com/google-gemini/gemini-cli/issues/24246

**10. get-shit-done 输出 hook 导致崩溃** — #22186（P1，3 条评论）
输出 hook 在打印用户摘要阶段反复崩溃整个 CLI。
🔗 https://github.com/google-gemini/gemini-cli/issues/22186

---

## 🔧 重要 PR 进展（Top 10）

**1. WSL2 剪贴板图片粘贴可靠性修复** — #31007（P2, size/xl）
增加 Wayland/X11 会话检测回退、MIME 类型动态探测、BMP 格式支持。
🔗 https://github.com/google-gemini/gemini-cli/pull/31007

**2. commandSafety 加固 uniq 与 rg 校验** — #30926（size/xl, 已关闭）
重构 uniq 白名单校验，拒绝输出操作数与逃逸工作区路径；rg 选项感知校验。
🔗 https://github.com/google-gemini/gemini-cli/pull/30926

**3. 检查点目录路径穿越修复** — #30705（P1 security, 已关闭）
`x/../../name` 式 tag 可使 `/chat resume`/`delete` 读写项目外文件，现已修复。
🔗 https://github.com/google-gemini/gemini-cli/pull/30705

**4. 沙箱被拒路径含空格/非 ASCII 字符时读取截断** — #31008（size/m）
路径被截断导致授权请求范围扩大到整个 home 目录，隐私风险修复。
🔗 https://github.com/google-gemini/gemini-cli/pull/31008

**5. 非交互模式正确报告上下文溢出** — #30884（P2, size/m）
此前超上下文的请求可能静默无响应或流式输出误报成功，现退出码 1 并报错。
🔗 https://github.com/google-gemini/gemini-cli/pull/30884

**6. execStreaming 取消挂起修复** — #30929（size/l）
子进程未响应终止信号时，异步生成器可能永久等待输出流关闭。
🔗 https://github.com/google-gemini/gemini-cli/pull/30929

**7. PID 复用导致后台日志冲突** — #30927（size/l）
后台日志路径基于 PID，进程 PID 复用可能读到上一次执行的陈旧输出。
🔗 https://github.com/google-gemini/gemini-cli/pull/30927

**8. read_background_output 超大单行日志丢失** — #30924（P2, size/m）
单行超大日志返回空内容、边界读取丢行、误标"Full Log Output"等问题修复。
🔗 https://github.com/google-gemini/gemini-cli/pull/30924

**9. folder trust 规则优先级修复** — #30989（size/m）
长路径的 `TRUST_PARENT` 规则可压过短路径兄弟目录的显式 `DO_NOT_TRUST` 规则。
🔗 https://github.com/google-gemini/gemini-cli/pull/30989

**10. SearchText 上下文溢出防护** — #29822（P2，长期 PR，今日更新）
宽泛 grep 查询可撑爆上下文窗口，配合多项守卫机制并改进溢出提示。
🔗 https://github.com/google-gemini/gemini-cli/pull/29822

---

## 📈 功能需求趋势

1. **Subagent 生态成熟化**（绝对主线）：状态报告准确性、自主调度、并行协作（#18287）、后台化 Ctrl+B（#22741）、轨迹共享 `/chat share`（#22598）、评估体系（#22601）、发现机制（#18285）。
2. **Token 效率与上下文管理**：AST 感知工具（#22745/#22746/#22747）、"Tactful Extraction" 精准读取（#19561）、文件化任务跟踪替代 WriteToDo（#18836/#21000）、工具数量裁剪（#24246）。
3. **安全与沙箱**：零依赖 OS 沙箱提案（#19873）、破坏性命令防护（#22672）、per-workspace 策略（#18397）。
4. **浏览器/环境兼容性**：Wayland 支持（#21983）、会话锁恢复（#22232）。

## 🎯 开发者关注点（痛点总结）

- **可信度问题**：subagent 误报成功（#22323）是 P1，用户无法判断任务是否真正完成。
- **编排能力不足**：模型不主动使用 skills/subagents（#21968），需手动指挥，削弱自动化价值。
- **工作区卫生**：临时脚本散落（#23571）、破坏性 git 操作（#22672），增加清理与安全成本。
- **上下文成本**：大文件读取"灌水"导致 token 膨胀，社区强烈期待精准读取。
- **边缘环境兼容**：Wayland、WSL2、Cloud Shell Lab 账号（#18062）等场景问题持续存在。
- **稳定性**：输出 hook 崩溃（#22186）、交互式提示卡死（#22465）影响日常使用信心。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-25 | 数据来源：github.com/github/copilot-cli**

---

## 📌 今日速览

过去 24 小时内 Copilot CLI 连发两个补丁版本（v1.0.130-7 / v1.0.130-8），重点优化启动速度与 AI 额度消耗，并修复企业托管插件下 `mcp list/get` 的问题。社区侧共 16 条 Issue 更新，其中个人版远程环境策略限制、Claude prompt 缓存 TTL 过短两个老问题持续发酵；1.0.129/1.0.130 版本在非交互模式 MCP OAuth、BYOK reasoning 流等方向出现多个新回归报告，值得使用者关注。

---

## 🚀 版本发布

### [v1.0.130-8](https://github.com/github/copilot-cli/releases)
常规修复与变更（未列出详细说明）。

### [v1.0.130-7](https://github.com/github/copilot-cli/releases)
**改进**
- 包缓存为空时加快 Copilot CLI 启动速度
- 长 CLI 会话中，Assisted Permissions 使用默认 judge 进行自动审查时消耗更少 AI 额度

**修复**
- `copilot mcp list` 和 `copilot mcp get` 现在可以正确发现企业托管插件中的 MCP 服务器

---

## 🔥 社区热点 Issues（精选 10 条）

### 1. 个人 Copilot Free 账户远程环境被远程控制策略阻断
[#5283](https://github.com/github/copilot-cli/issues/5283) | OPEN | 👍 15 | 评论 8
个人账户（无组织成员身份）启用远程访问失败，尽管本地入站连接设置显示已启用。该问题自 10 月底持续至今仍未解决，是本期获赞最多的 issue，反映个人免费用户对远程环境功能的强烈需求。

### 2. Claude 模型 prompt 缓存 5 分钟 TTL 过短
[#5220](https://github.com/github/copilot-cli/issues/5220) | OPEN | 👍 30 | 评论 6
交互式使用中「读答案→思考→写下一个 prompt」间隔常超 5 分钟，导致整段对话被重新计费。社区呼吁支持 Anthropic 的 1 小时缓存 TTL，**本期最高赞 issue**，直接影响重度用户的成本。

### 3. 非交互模式下远程 HTTP MCP 服务器 OAuth 失败（1.0.129 回归）
[#5848](https://github.com/github/copilot-cli/issues/5848) | OPEN
`copilot -p` 在 1.0.129 不使用已保存的 OAuth 登录信息，收到 401 后直接报 "Browser-based OAuth required"，而 1.0.128 可正常连接。清晰的版本回归，CI/自动化场景受影响严重。

### 4. MCP skill 审批在无关工具调用上反复弹出
[#5846](https://github.com/github/copilot-cli/issues/5846) | OPEN
加载 MCP 提供的 skill 后，CLI 在与之完全无关的工具调用上反复询问 "Allow this MCP skill execute operation?"，严重打断工作流。权限系统精准度问题。

### 5. Agent 强杀所有 PowerPoint 进程致用户丢失未保存工作
[#5849](https://github.com/github/copilot-cli/issues/5849) | OPEN
Agent 在 COM 自动化导出幻灯片遇锁后 force-kill 全部 PowerPoint 进程，销毁用户未保存的工作。涉及 Agent 破坏性操作的边界安全，属于高优先级信任问题。

### 6. BYOK 下 `response.reasoning_text.delta` 未产生对应事件
[#5852](https://github.com/github/copilot-cli/issues/5852) | OPEN
`COPILOT_PROVIDER_WIRE_API=responses` 时收到 19 个 reasoning 增量且内容完整，但 `reasoningText` 为空、CLI 不发出 `assistant.reasoning_delta`。BYOK 流式输出链路缺陷。

### 7. 稳定版 1.0.129 在 VS Code Agent Host BYOK 中仍生成无 reasoning 的合成 `read_powershell` 回合，DeepSeek thinking 请求失败
[#5851](https://github.com/github/copilot-cli/issues/5851) | OPEN
后台 shell 完成后 HTTP 400，changelog 声称已修复但稳定版仍复现。BYOK + DeepSeek 组合用户需注意。

### 8. Gemini 4 Neon：additionalProperties map 中数组对象解析为 null/false/数字
[#5690](https://github.com/github/copilot-cli/issues/5690) | OPEN
特定 schema 结构下工具调用参数出现畸形数组，直接破坏 `ask_user` 的带标签选项。模型兼容性/协议适配问题，其他模型无此现象。

### 9. GitHub App installation token 无法调用仅由企业默认可用性策略开启的模型
[#5844](https://github.com/github/copilot-cli/issues/5844) | OPEN
拥有 `organization_copilot_requests: read` 权限的 token 无法访问 "Delegate to default policy" 且默认为 Enabled 的模型，报 400 `model_not_supported`。影响企业自动化集成。

### 10. Microsoft Store 安装上下文导致 Intune 无法部署 Copilot CLI
[#5847](https://github.com/github/copilot-cli/issues/5847) | OPEN
Intune 通过 MS Store（新）方式部署到 Windows 端点失败，微软 Intune 支持已复现并确认。企业 Windows 批量部署通道受阻。

---

## 🔧 重要 PR 进展

过去 24 小时内无 PR 更新。

---

## 📈 功能需求趋势

从本期 Issue 提炼出社区最关注的方向：

1. **BYOK 与模型兼容性**（#5851、#5852、#5690、#5220）：自带 API Key 用户快速增长，reasoning 流、模型 schema 差异、缓存成本优化均围绕多模型适配展开。
2. **非交互 / 自动化模式**（#5848、#5844）：`copilot -p` 与 CI、GitHub App 集成场景的成熟度不足，OAuth 凭据复用与企业模型策略是企业落地的关键缺口。
3. **企业部署与管控**（#5847、#5846、#5826）：Intune 部署、MCP 权限审批精准度、插件语义化版本管理，反映 Windows 企业环境的规模化需求。
4. **Agent 安全边界**（#5849）：Agent 对系统进程的破坏性操作需更强的防护与确认机制。

---

## ⚠️ 开发者关注点

- **成本焦虑**：Claude prompt 缓存 TTL（#5220，👍30）与 Assisted Permissions 额度消耗（本版本已部分改善）是重度用户最高频的痛点。
- **1.0.129/1.0.130 回归风险**：非交互 MCP OAuth（#5848）为明确回归，自动化用户如遇问题可暂回退 1.0.128。
- **Windows 企业环境问题集中**：ConstrainedLanguage 模式（#4683）、Intune 部署（#5847）、非 ASCII 路径（#5841）显示 Windows 企业用户仍是问题重灾区。
- **Agent 信任问题**：误杀进程（#5849）提示在让 Agent 接触桌面应用时应保持警惕、及时保存工作。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**2026-12-25 | 数据来源：github.com/anomalyco/opencode**

---

## 一、今日速览

今日无新版本发布，社区活跃度集中在 v2 桌面端和 CLI 的稳定性问题上：Windows 桌面端内存泄漏（3-5 MB/s）、Zen API 密钥 401 拒绝等问题引发较多讨论。PR 方面贡献者活跃，出现多个针对上下文压缩、桌面端 composer 的功能增强；同时注意到清理机器人批量关闭了多个旧 PR。

---

## 二、版本发布

过去 24 小时无新 Release。

---

## 三、社区热点 Issues

| # | 标题 | 关注理由 |
|---|------|---------|
| [#72893](https://github.com/anomalyco/opencode/issues/72893) | Windows 桌面端内存泄漏（3-5 MB/s） | 2.6.4 版本严重性能问题，20 分钟内从 ~840 MB 增长到 ~3.9 GB，影响生产可用性 |
| [#75920](https://github.com/anomalyco/opencode/issues/75920) | Zen API 密钥突然被 401 拒绝 | 已有 1680+ 成功请求的有效密钥突然失效，已关闭但涉及服务端认证可靠性 |
| [#75916](https://github.com/anomalyco/opencode/issues/75916) | macOS 图片间歇性消失 | 影响 favicon、缩略图等视觉元素，滚动可恢复，疑似渲染层 bug |
| [#73557](https://github.com/anomalyco/opencode/issues/73557) | Linux 嵌入式浏览器引擎持续高 CPU | zygote 进程各占 ~25% CPU，影响 Linux 用户日常使用 |
| [#75953](https://github.com/anomalyco/opencode/issues/75953) | 插件 VM 因 SliceExceeded 被杀 | 涉及 Rune 运行时调度（跨仓库 #11944），插件开发者生态稳定性问题 |
| [#6231](https://github.com/anomalyco/opencode/issues/6231) | 自动发现 OpenAI 兼容端点模型 | 👍 250 的高赞老需求，本地 LLM（Ollama/LM Studio）用户长期痛点，已关闭 |
| [#47612](https://github.com/anomalyco/opencode/issues/47612) | 支持 Android/Termux 平台 | 2.0 npm 包未列入 android 支持平台，阻碍移动端开发者使用 |
| [#51796](https://github.com/anomalyco/opencode/issues/51796) | glibc < 2.28 下终端功能 503 | 已复现，老系统兼容性问题，exec 错误被误报为 ENOENT |
| [#66053](https://github.com/anomalyco/opencode/issues/66053) | 带重定向的 cd 命令绕过权限检查 | 安全隐患：`cd . > file` 形式可跳过 shell 权限扫描 |
| [#49796](https://github.com/anomalyco/opencode/issues/49796) | 设置 0.0.0.0 主机名在有代理时不可达 | `opencode pair` 推荐配置与 HTTP 代理环境冲突，远程访问场景受阻 |

**其他动态**：[#45278](https://github.com/anomalyco/opencode/issues/45278)（订阅扣款失败，64 条评论的支持类工单）、[#76012](https://github.com/anomalyco/opencode/issues/76012)（用户激烈吐槽本地服务器配置复杂度）也值得关注。

---

## 四、重要 PR 进展

| PR | 内容 |
|---|------|
| [#75819](https://github.com/anomalyco/opencode/pull/75819) | 上下文阈值重构：压缩触发与请求溢出保护解耦，支持按模型自定义（解决 #43703） |
| [#75804](https://github.com/anomalyco/opencode/pull/75804) | 摘要压缩后保留已激活 skills 的指令，防止长会话中 skill 失效 |
| [#76029](https://github.com/anomalyco/opencode/pull/76029) | 桌面 composer 新增项目和模型 @ 提及，带悬停预览 |
| [#76028](https://github.com/anomalyco/opencode/pull/76028) | 修复 "Add to section" 在目标分区无打开标签页时静默失败（对应 #76027，当日提出当日修复） |
| [#65311](https://github.com/anomalyco/opencode/pull/65311) | TUI 重连后重试读取会话，替代返回起始屏，改善 sleep/服务重启后的体验 |
| [#75955](https://github.com/anomalyco/opencode/pull/75955) | 文件浏览器 "Open in" 菜单新增“系统编辑器”选项，走安全校验流程 |
| [#75508](https://github.com/anomalyco/opencode/pull/75508) | 终端菜单焦点保持 + 触摸设备复制/滚动支持 |
| [#66581](https://github.com/anomalyco/opencode/pull/66581) | 新增 Galician (gl) 完整本地化 |
| [#76032](https://github.com/anomalyco/opencode/pull/76032) | TS 与 Rust 双实现的一致性测试守卫 + 共享 conformance 向量（已关闭，测试基建） |
| [#66136](https://github.com/anomalyco/opencode/pull/66136) | shell 环境探测超时后回退到 login shell 探测（修复 #62732 的最小 PATH 问题，被清理机器人关闭） |

**提醒**：多个有价值的 PR（如 #66142 Mistral reasoning tokens、#66119 MUSL helper 嵌入）被自动化 stale 清理关闭，贡献者可能需要重新提交或请求恢复。

---

## 五、功能需求趋势

1. **本地模型与自托管**：模型自动发现（#6231）、本地服务器简化配置（#76012）、mTLS MCP 支持（#75820）——社区强烈希望降低本地 LLM 接入门槛
2. **桌面端体验打磨**：图像渲染（#75916）、分区管理（#76027）、插件交互（#75993）——Rune 桌面端进入细节修复期
3. **安全与权限精细化**：per-MCP-server 信任配置（#40111）、shell 权限绕过修复（#66053）
4. **多平台扩展**：Android/Termux（#47612）、iOS 内置预览面板（#68764）
5. **上下文与自主性**：上下文阈值解耦（PR #75819）、/goal 确定性验收检查（#67032）

---

## 六、开发者关注点

- **内存与 CPU 稳定性**是当前最大痛点：Windows 内存泄漏（#72893）、Linux CPU 占用（#73557）、TUI OutputBackpressure 崩溃（#75950）
- **长会话可靠性**：上下文压缩导致 skill 丢失、流式输出卡在 "Working"（#75903）、重连恢复体验差
- **插件生态调度**：SliceExceeded 250ms 限制对第三方 GUI 插件过严（#75953），插件重载期间工具列表不一致（#64464）
- **环境兼容性**：老 glibc 系统、代理环境、Android 平台仍有明显摩擦
- **贡献流程**：自动化 stale 清理关闭了多个有效 PR（#66122、#66129 等），贡献者需注意响应时限

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-25

## 📌 今日速览

Qwen Code 发布稳定版 **v0.31.1**（含 CLI、Desktop 与 TypeScript SDK 全家桶），核心新增 `serve` 模式的 `--channel` 支持。社区热度集中在两大方向：**Managed Agent 服务端的稳定性与锁粒度优化**（多个 P1/P2 级 Turn 卡死、worker 池问题被修复或讨论），以及 **Web Shell 的密集功能迭代**（多租户控制台、工作区文件编辑、Cmd+K 面板等一大批 PR 活跃推进）。

---

## 🚀 版本发布

**v0.31.1**（含 CLI / Desktop / SDK TypeScript v0.1.61 同步发布）

- **feat(serve)**: 本地托管模式支持 `--channel`，通过共享 managed channel runtime 实现（PR #21668）
- **fix(managed-agent)**（Desktop）: 加固 warm worker pool 补充的原子性、失败可观测性与 standby pins
- **ci(security)**: 将 SDK 发布构建与发布凭证分离（PR #22242，安全加固）
- 无已知破坏性变更，适合直接升级

---

## 🔥 社区热点 Issues（TOP 10）

1. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962) Managed Agent Session 锁粒度压测提案**（74 评论）— 提出测量优先的方案：通过多 Session 负载测试定位 per-Turn Session 锁的行锁/连接池等待瓶颈，并收窄 root/tenant 锁。这是 Managed Agent 高并发性能的核心讨论。

2. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI 失败追踪**（284 评论，已关闭）— 持续 9 天的 CI 失败聚合帖，反映出主分支 CI 稳定性仍是日常消耗。

3. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783) E2E Tests CI 失败**（218 评论，仍开放）— 同类 CI 追踪 issue，与 #20732 一起构成当前 CI 治理主线。

4. **[#22357](https://github.com/QwenLM/qwen-code/issues/22357) 恢复被阻塞的 Turn 可永久保持 active**（新报）— 即使事件推送成功，`hosted_harness_recovery_blocked` 后 journal cursor 不前进，Session 卡在 busy 11 分钟以上。Managed Agent 收敛性问题的新案例。

5. **[#21886](https://github.com/QwenLM/qwen-code/issues/21886) 后台任务通知串入其他 Session 的 transcript**（P2）— `<task-notification>` 按 session 交付但落到了不拥有该 run 的项目目录，属于会话隔离正确性 bug。

6. **[#21825](https://github.com/QwenLM/qwen-code/issues/21825) 已删除 cron 任务的 prompt 反复重投**（P1，已关闭）— 通知队列溢出后 20 分钟内重复投递 12+ 次，0.30.9 版本用户可关注修复落地版本。

7. **[#22325](https://github.com/QwenLM/qwen-code/issues/22325) Stream-JSON 模式下前台 subagent 审批请求挂死**（P1，已关闭）— `--input-format stream-json` 下 subagent 的 `can_use_tool` 控制请求无法到达 host，运行永久等待。自动化集成用户的重要修复。

8. **[#22026](https://github.com/QwenLM/qwen-code/issues/22026) `/resume` 不恢复 worktree 上下文**（P2）— 恢复会话后模型收不到 Active worktree 提示，但 UI 仍显示为 active，状态不一致易导致误操作。

9. **[#12151](https://github.com/QwenLM/qwen-code/issues/12151) 大型 untracked 目录下 glob 导致堆 OOM**（P1，已关闭）— GitIgnoreParser 每目录缓存 matcher 的内存放大问题，长期困扰大仓库用户的性能修复。

10. **[#15545](https://github.com/QwenLM/qwen-code/issues/15545) 阈值触发的上下文交接续跑提案**（7 评论）— 在上下文填至可配置水位时写 handover 报告并切换新上下文，解决 auto-compaction 的“静默质量衰减”。长期自主运行场景的核心需求。

---

## 🔀 重要 PR 进展（TOP 10）

1. **[#21519](https://github.com/QwenLM/qwen-code/pull/21519) 多租户服务状态与舰队运维控制台**（wenshao）— 双面架构：Web Shell 内租户可观测性 + 内部专属平台运维 API/控制台，严格租户隔离。
2. **[#22180](https://github.com/QwenLM/qwen-code/pull/22180) 工作区文件浏览与冲突安全编辑**（wenshao）— Web Shell 直接浏览/编辑 daemon 共享工作区文件，支持桌面与移动窄屏。
3. **[#22020](https://github.com/QwenLM/qwen-code/pull/22020) Managed worker 瘦身**（wenshao）— 用原生 Node HTTP 替换 Express、工具按调用懒加载、限制 worker V8/运行时内存。启动速度与内存治理的关键 perf PR。
4. **[#21946](https://github.com/QwenLM/qwen-code/pull/21946) PR 冲突检测/预检/预压缩优化**（wenshao）— 冲突检测、preflight、预压缩与 prompt 对齐的整体改进，附 before/after 取证。
5. **[#21372](https://github.com/QwenLM/qwen-code/pull/21372) 通用分支 CI 守卫 + 自动 Draft 修复 PR 工作流**（wenshao）— 仓库无关的 CI 监控与自动修复，直击社区高频 CI 失败痛点。
6. **[#22299](https://github.com/QwenLM/qwen-code/pull/22299) 在 Qwen chat 中调用本地 Codex 并流式展示进度**（wenshao）— 跨 CLI 工具互操作的有趣方向。
7. **[#22204](https://github.com/QwenLM/qwen-code/pull/22204) 语音听写隐藏草稿需先确认**（wenshao）— 防止折叠态 composer 发送语音预览中不可见的内容，交互安全加固。
8. **[#21898](https://github.com/QwenLM/qwen-code/pull/21898) 定时任务 Webhook 触发器 + 交付日志 + 起手模板**（wenshao）— 补齐 serve 端调度生态。
9. **[#22321](https://github.com/QwenLM/qwen-code/pull/22321) Inbox 从用户反馈提炼策略提案并支持范围化回滚**（wenshao）— 将反复纠正转化为更窄的策略规则，先模拟历史影响再由人审接受。
10. **[#21848](https://github.com/QwenLM/qwen-code/pull/21848) ACP bridge 回放中保持后台 Turn 块边界**（xxwtiancai）— 修复完成后压缩重放时不同 background-turn 描述符的块被错误合并的问题。

---

## 📈 功能需求趋势

- **Managed Agent 服务端成熟度**（最热）：锁粒度与并发性能压测（#20962）、Turn 收敛性/恢复阻塞（#22357、#22284）、大体积 JSONL 会话导入（#21529）、原生最小示例（#18430）——托管服务端进入“压测 + 收敛性治理”阶段。
- **Web Shell 产品化**：多租户控制台、文件编辑、任务管控、命令面板、图表渲染等 PR 密集落地，Web 端正从演示走向可日常使用的形态。
- **会话管理与持久化**：上下文交接（#15545）、会话导入/ID 重生成（#21470）、worktree 恢复（#22026）、transcript 隔离（#21886）——长周期、多会话场景需求集中涌现。
- **非交互/自动化集成**：stream-json 审批流转（#22325）、headless 截断报告（PR #19785）、webhook 触发（PR #21898）。
- **本地模型与分类器兼容**：Auto Classifier + 本地 Qwen MoE 的 thinking 兼容与延迟（#22331）。

---

## ⚠️ 开发者关注点

1. **CI 稳定性是最大日常成本**：讨论量最高的前 6 个 issue 全部是 CI 失败追踪帖（累计 600+ 评论）。flaky test 与 Managed Agent gate 频繁失败，社区对 #21372（自动 CI 守卫 + 修复 PR）期待很高。
2. **Managed Agent 的收敛性**：多个 bug 共享同一模式——Turn 无法到达终态（HTTP 失败无限循环、恢复阻塞、worker 池问题）。建议使用托管模式的用户关注 v0.31.1 及后续补丁。
3. **会话隔离正确性**：通知串 session、已删 cron 重投、worktree 状态不一致，提示 daemon 会话路由层仍有边界 bug，复杂多会话工作流需谨慎。
4. **内存与启动性能**：大仓库 glob OOM（已修复）与 worker 内存治理 PR（#22020）显示团队在系统性治理内存放大问题。

---

*数据截至 2026-12-25，来源：github.com/QwenLM/qwen-code 过去 24 小时动态。*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*