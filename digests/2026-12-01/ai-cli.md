# AI CLI 工具社区动态日报 2026-12-01

> 生成时间: 2026-12-01 09:22 UTC | 覆盖工具: 7 个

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
**数据基准日：2026-12-01**

---

## 1. 生态全景

当前 AI CLI 工具已全面进入**多 Agent 编排 + 桌面/Web 一等公民**阶段，各产品均在向 subagent 协作、托管运行时和会话持久化演进。与此同时，**Windows 平台质量与安全护栏**成为共性短板，几乎所有主流工具都在该平台上集中暴露回归性 bug 和权限设计缺陷。安全工程（沙箱、凭据管理、OAuth 信任边界）正从“事后补丁”转向系统性建设，Codex 的 Guardian v3 影子验证、Qwen 的 Bubblewrap 沙箱、Gemini CLI 的三重 a2a 加固均是信号。商业化层面，用量限额透明度（Claude Code 限额异常、OpenCode 误报、Codex 自动扣费）成为付费用户最集中的不满。

---

## 2. 各工具活跃度对比

| 工具 | 今日热点 Issue | 重要 PR | Release | 备注 |
|---|---|---|---|---|
| **Claude Code** | 10（含1条高危安全） | 3（仅1条有实质价值） | v2.1.333 | 稳定版节奏；社区以 issue 反馈为主，外部 PR 贡献极少 |
| **OpenAI Codex** | 10（含4条今日突发同源 bug） | 10+ | **5 个 alpha**（v0.174.0-alpha.10~14） | 迭代最密集；alpha 与桌面端版本不同步引发事故 |
| **Gemini CLI** | 10 | 10 | 2 个 nightly | subagent workstream 集中推进，安全 PR 密集 |
| **GitHub Copilot CLI** | 10 | 0 | v1.0.118-3 | 稳定节奏；v1.0.114 起回归 bug 集中曝光 |
| **OpenCode** | 10 | 10 | 无 | 社区 PR 贡献活跃（含外部贡献者），Free tier 帖 429 条评论 |
| **Qwen Code** | 10 | 10 | 1 个 nightly | CI 基础设施问题主导讨论；架构演进活跃 |
| **Kimi Code CLI** | 0 | 0 | 无 | 过去 24 小时无活动 |

> 注：各日报 Top 10 均为筛选后热点，绝对数量不可直接横向比较，但方向与质量分布具有参考意义。

---

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **Subagent/多 Agent 可靠性与编排** | Claude Code、Codex、Gemini CLI、Qwen Code | 挂起/误报成功（Gemini #22323、#21409）、agent 任务边界（Claude #112120）、A2A 协议可靠性（Qwen #17823）、持续工作区（Codex #61348，49 评论最热） |
| **Windows 平台质量** | **全部 6 个活跃工具** | hook 挂起（Claude #95354）、连接失效（Codex #62918）、插件钩子失效（Copilot #5621）、闪黑窗/进程泄漏（OpenCode #52266/#52965）、ARM64 启动崩溃（Codex #63783） |
| **安全护栏与权限模型** | Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code | 凭据明文存储（Claude #113150）、审批默认放行（Claude #112983）、always-allow 规则过宽（Qwen #18752）、沙箱/信任边界（Gemini #30552、Qwen #18155、OpenCode #48411） |
| **MCP 生态与 OAuth 兼容性** | Copilot、OpenCode、Gemini CLI、Qwen | issuer 格式容错、token 过期处理、structuredContent 保留、per-agent mcpServers 丢失 |
| **长会话稳定性与上下文管理** | Claude Code、Codex、Copilot、OpenCode | VS Code 长会话无响应（Claude #113245）、压缩后丢任务（Codex #59866）、推理 token 重复计费压缩（Copilot #5607）、doom loop（OpenCode #61328） |
| **用量/成本透明度** | Claude Code、Codex、OpenCode | 限额异常消耗（Claude #105621）、额度误报（OpenCode #62529）、自动扣费 opt-out（Codex #62694） |

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | 深度工程化（code review 规范、workflow、Projects 编排） | Max 订阅重度开发者/企业 | 闭源 SaaS，VS Code/桌面多端，Gateway 计费体系 |
| **Codex** | 沙箱安全架构（JWT 代理、Guardian v3）、Cloud 会话、可观测性基建 | ChatGPT Pro/Work/Business 用户 | Rust 重写，alpha 快速迭代，turn 里程碑度量 |
| **Gemini CLI** | subagent workstream、AST 精准代码操作、YOLO 信任边界 | 开发者 + Google 生态用户 | 开源、nightly 节奏、P1/P2 分级管理成熟 |
| **Copilot CLI** | 会话可读性（时间线折叠）、SDK/Agent Host、MCP OAuth | GitHub 企业用户、CI 脚本化场景 | Node/CLI + SDK 双轨，BYOK 扩展中 |
| **OpenCode** | 开放 provider 生态（Ollama、Antigravity）、多模型聚合 | 本地模型用户、模型自由度需求者 | 开源社区驱动，社区 PR 占比最高 |
| **Qwen Code** | Managed Agent 托管运行时（Pull 调度）、Web Shell、Hosted 沙箱 | 云端托管 agent 场景、阿里云生态 | 从本地 CLI 向分布式 Java 控制面 + Harness 架构迁移 |
| **Kimi Code** | — | — | 活动缺失，暂无法评估 |

---

## 5. 社区热度与成熟度

- **最活跃/最大社区声量**：Claude Code（issue 编号已达 11 万级，单 issue 32 评论）与 Codex（issue 6 万级，单 issue 49 评论），用户基数最大，但外部 PR 贡献几乎为零——闭源生态特征。
- **快速迭代阶段**：Codex（24h 内 5 个 alpha）、Gemini CLI（subagent workstream 系统推进）、Qwen Code（架构大规模演进，从 CLI 转向托管运行时）。
- **社区驱动最健康**：OpenCode——外部贡献者提交了懒加载重构、doom loop 检测、Entra OAuth 修复等高质量 PR，是开源协作模式的最强代表。
- **成熟稳定但回归风险高**：Copilot CLI 稳定版节奏良好，但 v1.0.114 起连续多版回归（Windows 钩子、非交互工具、SDK 安全绕过），测试覆盖短板明显。
- **工程管理成熟**：Gemini CLI 的 P1/P2/workstream 标签体系最清晰；Qwen Code 反面——CI 门禁失败占据热点半数，基础设施噪音治理失败。

---

## 6. 值得关注的趋势信号

1. **“一次性工具 → 持续工作区”是最大共识**：Codex #61348（49 评论）、Claude 的 Projects/记忆方向、OpenCode 的任务持久化，用户明确要求跨会话记忆与 subagent 协同。开发者选型时应关注工具的会话/记忆架构深度，而非单轮能力。

2. **多端/多版本同步是新的故障源**：Codex 桌面端 bundled CLI 与独立 CLI 配置基准不一致导致今日 4 条同源阻断性 bug；Claude 桌面端模型漂移（#104555）疑似导致限额异常。**建议生产环境锁定单一运行时版本，混用桌面端 + CLI 需谨慎。**

3. **安全默认值不可信，需外层兜底**：凭据明文入库、审批默认放行、钩子 fail-open（Copilot #5615）在三个工具中同时出现。**企业用户应对 AI CLI 的 permission 配置做独立审计，不依赖产品默认护栏。**

4. **安全护栏进入工程化阶段**：Guardian v3 影子模式验证（Codex）、Bubblewrap 只读沙箱（Qwen）、JWT 代理授权（Codex）表明头部产品在系统性建设，但护栏误报（Codex #64956）提示准确性与能力间仍在权衡。

5. **可观测性成为基建竞争点**：Codex 的 turn 里程碑 crate、回退原因记录，Copilot 的 OTel span、Gemini 的 trajectory 分享诉求——诊断“agent 到底做了什么”是下一阶段差异化关键。

6. **Windows 是全行业欠债平台**：六个活跃工具无一幸免。Windows 重度用户选型时应将平台成熟度作为首要权重，并优先验证 hook/插件/沙箱链路。

7. **Kimi Code CLI 静默**：24h 无任何社区活动，在头部玩家密集迭代背景下，可能处于蓄力或资源收缩期，选型时需评估其持续投入承诺。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-01）

## 1. 热门 Skills 排行（按 PR 活跃度/评论关注）

| # | Skill / PR | 功能与讨论热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 兼容性修复**（[#1742](https://github.com/anthropics/skills/pull/1742)，@Kuldeeep18） | 修复 MCP Python SDK ≥2.0 的 `streamable_http_client` 重命名及自定义 header 传参方式，关联上游生态升级，是 mcp-builder 维护焦点 | OPEN |
| 2 | **skill-creator 触发评估修复**（[#1298](https://github.com/anthropics/skills/pull/1298)，@MartinCajiao） | 修复 trigger eval 在多 worker 竞争、Windows `select()`、运行时失败误判为非触发等问题；与 Issues #556、#1352 共同构成 skill-creator 评测链的修复主线 | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor**（[#1245](https://github.com/anthropics/skills/pull/1245)） | 将 Notion 规格/技术文档拆解为带验收标准的可执行任务，是“工作流自动化”方向的代表性新 Skill | OPEN |
| 4 | **pyxel 复古游戏开发**（[#525](https://github.com/anthropics/skills/pull/525)，@kitao） | 覆盖实现、无头运行、帧检查、状态断言，存活 8 个月以上的长寿 PR，是游戏开发类 Skill 标杆 | OPEN |
| 5 | **md2video-audio**（[#1703](https://github.com/anthropics/skills/pull/1703)） | Markdown → Marp 幻灯 → MP4 视频 + 真人语音，零成本内容创作 Skill | OPEN |
| 6 | **scnet-hpc**（[#1615](https://github.com/anthropics/skills/pull/1615)） | 基于 SSH + Slurm 的 HPC 集群操作，体现“专业基础设施运维”方向 | OPEN |
| 7 | **document-typography**（[#514](https://github.com/anthropics/skills/pull/514)，@PGTBoos） | 修复 AI 生成文档的孤行、寡行段落、编号错位——高频痛点 + 很少有人主动提及的隐性质量需求 | OPEN |
| 8 | **webapp-testing 安全加固**（[#1980](https://github.com/anthropics/skills/pull/1980)） | 修复 `shell=True` 导致的命令注入风险（CWE-78），安全类修复持续涌现 | OPEN |

> 注：文档类 Skill（docx/xlsx/pptx）虽单 PR 讨论不多，但 #1792、#2019、#1975、#1976、#1977 等修复 PR 密集，是该仓库最活跃的维护面。

## 2. 社区需求趋势（来自 Issues）

- **信任与安全边界**：[Issue #492](https://github.com/anthropics/skills/issues/492)（46 条评论，最热 Issue）——社区 Skill 冒用 `anthropic/` 命名空间伪装官方，权限提升风险，呼声最高的治理诉求
- **组织内 Skill 分发/共享**：[Issue #228](https://github.com/anthropics/skills/issues/228)（17 条评论）——期望官方提供企业级 Skill 库与共享链接，替代手动 Slack 传 `.skill` 文件
- **评测工具可信度**：[#556](https://github.com/anthropics/skills/issues/556)（13 条评论）、[#1352](https://github.com/anthropics/skills/issues/1352)——skill-creator 的触发率评测系统性误报（多 worker 下 0% 触发），社区强烈要求修复
- **上下文经济性**：[#1487](https://github.com/anthropics/skills/issues/1487)——`claude-api` skill 单次注入 ~156k tokens 打爆上下文；[#202](https://github.com/anthropics/skills/issues/202)（已关闭）批评 skill-creator 文风冗长
- **新 Skill 方向提案**：compact-memory 紧凑 agent 状态符号（[#1329](https://github.com/anthropics/skills/issues/1329)）、Reasoning 质量门禁流水线（[#1385](https://github.com/anthropics/skills/issues/1385)）、agent-governance（[#412](https://github.com/anthropics/skills/issues/412)）

## 3. 高潜力待合并 Skills（活跃但未合并）

- [#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder：直接对应已确认的 Issue #1668，修复路径明确，合并概率高
- [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator：与 #556/#1352 两大热 Issue 呼应，修复意图明确
- [#2019](https://github.com/anthropics/skills/pull/2019) xlsx recalc：修复已确认 Issue #2013，附具体错误场景
- [#1792](https://github.com/anthropics/skills/pull/1792) docx：修复 LibreOffice 超时误报成功 + 输出校验，属典型可快速合并的 bug fix
- [#1681](https://github.com/anthropics/skills/pull/1681) / [#1997](https://github.com/anthropics/skills/pull/1997) skill-creator 工具链修复：独立、可验证、影响面小
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing 安全修复：消除 CWE-78，优先级天然高

## 4. 生态洞察（一句话）

> 当前社区最集中的诉求是 **Skills 的可信度问题**——包括安全信任边界（命名空间治理）、评测可靠性（触发率误报）与上下文效率（token 注入失控），三者共同指向“让 Skill 从演示走向可生产依赖”。

---

# Claude Code 社区动态日报 · 2026-12-01

## 1. 今日速览

Claude Code 发布 v2.1.333，为 `/code-review` 增加 REVIEW.md 规范支持，并允许工作流中单独停止某个 agent。安全方面，一条高危 Issue 引发关注：批准凭据类命令时 "Yes, and don't ask again" 会将密钥明文写入 `permissions.allow`。此外社区围绕桌面端 Effort 切换交互退化和用量限额异常消耗展开密集讨论。

## 2. 版本发布

**v2.1.333** ([Release](https://github.com/anthropics/claude-code/releases))
- `/code-review` 支持 REVIEW.md：本地代码审查将遵循仓库默认分支根目录的 REVIEW.md 规范
- 工作流增强：可在工作流运行中单独停止一个 agent，其余继续执行
- Gateway：新增 `error.details.error_code: spend_limit_reached` 错误码

## 3. 社区热点 Issues

1. **[#95354](https://github.com/anthropics/claude-code/issues/95354)（OPEN，32 评论）** Windows + VS Code 下 PreToolUse hook 返回后会话中途挂起、工具永不派发。自 9 月持续至今，是本周期评论最多的稳定性 bug，Hook 重度用户受影响明显。

2. **[#113150](https://github.com/anthropics/claude-code/issues/113150)（OPEN）** 安全问题：授权凭据命令后，"don't ask again" 规则以明文形式存储密钥（车队数据 119 条含密规则中 115 条如此）。涉及密钥管理盲区，建议关注。

3. **[#102095](https://github.com/anthropics/claude-code/issues/102095)（OPEN，14 评论，👍13）** 桌面端 Effort 切换从 1 次点击变为 3 次菜单操作，高频用户每日多出约 100 次点击。交互退化类反馈的典型代表。

4. **[#105621](https://github.com/anthropics/claude-code/issues/105621)（OPEN，14 评论）** 10 月中旬以来 Max 订阅在 Windows 桌面端用量限额异常快速耗尽，工作流未变。与桌面端新会话默认模型异常（#104555）可能相关。

5. **[#112120](https://github.com/anthropics/claude-code/issues/112120)（OPEN，👍11）** 功能建议：超出目标的发现应记录为 follow-up 而非反复追问 "should I also fix…?"。触及 agent 任务边界管理的核心体验。

6. **[#104555](https://github.com/anthropics/claude-code/issues/104555)（OPEN）** Windows 桌面端新会话总是回退到 Fable 5.1，忽略 settings.json 中的 model/effortLevel 配置。可能直接导致 #105621 的限额异常消耗。

7. **[#98171](https://github.com/anthorphics/claude-code/issues/98171)（OPEN）** Remote Control 同一会话在主机与客户端显示不同 Effort 标签，反映多端状态同步问题。

8. **[#112983](https://github.com/anthropics/claude-code/issues/112983)（OPEN）** Projects 协调器将未答复的审批卡默认视为 "Yes"，直接运行付费 subagent——审批机制形同虚设，成本与安全双重风险。

9. **[#113245](https://github.com/anthropics/claude-code/issues/113245)（OPEN，今日新建）** VS Code 扩展长会话中反复出现 "stopped responding"，最后消息丢失。与 #95354 一起构成 VS Code 长会话稳定性问题群。

10. **[#113145](https://github.com/anthropics/claude-code/issues/113145)（OPEN）** 直接对比 Cursor Projects：协调器看不到仓库/CI，导致发布日损失。Projects 编排能力是当前口碑短板。

## 4. 重要 PR 进展

今日仅 3 条 PR 更新，无高价值社区 PR：
- **[#112684](https://github.com/anthropics/claude-code/pull/112684)（CLOSED）** 官方维护 PR：stale sweep 现在会在打标时发布评论通知，且每次最多标记 100 条 issue。改善 #46083 中反馈的“打标无邮件警告”问题。
- #82981、#58673 为低质量/无实质内容 PR，无参考价值，已略。

## 5. 功能需求趋势

- **Read-aloud 无障碍访问（高频爆发）**：#111462、#112267、#112308、#112891、#112929 共 5 条集中要求 Projects/threads 补齐朗读按钮，多位阅读障碍用户发声，是今日最密集的需求方向。
- **桌面端交互与状态一致性**：Effort 切换、模型记忆、双端 Effort 标签（#102095/#104555/#98171）。
- **Agent/会话间通信**：共享团队记忆（#111973）、session 邮箱与白名单（#113261）、SendMessage @ 地址冲突（#112703）。
- **会话可观测性**：VS Code per-tab 忙碌指示（#87508）、Channels 通知在 IDE 中被丢弃（#110309）。
- **代码审查体验**：桌面端 diff 面板缺代码导航（#113260）。

## 6. 开发者关注点

- **安全与密钥管理**：凭据明文入库（#113150）+ 审批卡默认放行付费 subagent（#112983），两条叠加提示企业用户需收紧 permissions 配置。
- **限额/成本透明度**：用量异常消耗（#105621）与新会话模型漂移（#104555）疑有关联，Max 用户建议核对每次会话实际生效模型。
- **Windows 平台质量**：本期热点 issue 中 Windows 标签占比显著，从 hook 挂起到模型记忆问题均有涉及。
- **长会话稳定性**：VS Code 扩展长会话无响应/消息丢失（#113245、#87508）是 IDE 用户持续痛点。
- **CLAUDE.md 规则遵从度**：#112420 报告模型为其他 agent 编写计划时忽略显式规则，提示复杂多 agent 场景下指令遵循仍需验证。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**2026-12-01 | 数据来源：github.com/openai/codex**

---

## 一、今日速览

今日 Codex 发布了 5 个 alpha 预发布版本（v0.174.0-alpha.10 至 alpha.14），迭代节奏密集。**最突出的社区事件是 12 月 1 日集中爆发的 "elastic section minimums 126000 vs 128000" 配置校验错误**，导致多个平台用户无法发送消息或恢复会话，涉及 macOS 与 Windows 桌面端，短时间内出现至少 4 个相关 Issue。PR 方面，合入节奏稳定，涵盖安全（JWT 代理授权）、Windows 路径安全、TUI 性能与 Cloud 会话恢复等多个方向。

---

## 二、版本发布

过去 24 小时连续发布 5 个 Rust 预发布版本：

| 版本 | 链接 |
|---|---|
| v0.174.0-alpha.14 | [Release](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.14) |
| v0.174.0-alpha.13 | [Release](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.13) |
| v0.174.0-alpha.12 | [Release](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.12) |
| v0.174.0-alpha.11 | [Release](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.11) |
| v0.174.0-alpha.10 | [Release](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.10) |

Release notes 均无详细说明，为高频率 alpha 迭代。结合今日 PR 内容推测，主要涉及 JWT bearer 授权、Cloud 会话恢复、TUI 性能优化等底层改动。值得注意的是，桌面端捆绑的仍是 0.171.0-alpha.13.2，CLI 稳定版为 0.172.0——**alpha 分支与桌面端运行时版本不同步，可能与今日爆发的配置校验错误有关**。

---

## 三、社区热点 Issues

### 🔥 今日突发：配置校验错误集群（重点关注）

**1. [#64848](https://github.com/openai/codex/issues/64848) Windows 配置校验失败（126000 vs 128000 tokens）**
今日新增，12 条评论。Desktop 26.1120.6357.0 配置校验报 `elastic section minimums` 不匹配，CLI 正常工作。**同一错误在多个 Issue 中复现，疑似版本同步问题**。

**2. [#64916](https://github.com/openai/codex/issues/64916) [macOS] 无法提交消息：elastic section minimums mismatch**
今日新增，macOS Apple Silicon 用户同样遇到 128000 vs 126000 错误，证实**问题跨平台且影响消息提交核心路径**。

**3. [#64865](https://github.com/openai/codex/issues/64865) [Windows] 同类配置校验失败**
今日新增，环境为 Desktop 26.1120.6357.0 + 独立 CLI 0.172.0，进一步指向运行时与 CLI 版本间配置基准不一致。

**4. [#64863](https://github.com/openai/codex/issues/64863) [macOS] 桌面端无法恢复本地线程**
今日新增，bundled CLI 0.171.0-alpha.13.2 环境下报 elastic minimums 总和 126000 而非 128000，**影响既有会话恢复**。

### 持续高热议题

**5. [#61348](https://github.com/openai/codex/issues/61348) 功能请求：ChatGPT + Work + Codex 打造持续工程工作区**（49 条评论，本周最热）
用户期待 Codex 从“一次性任务工具”演进为持久化工程工作区，涵盖 subagent、session memory 与 remote 协同。反映了核心用户群体对长期记忆和持续上下文的最强诉求。

**6. [#62918](https://github.com/openai/codex/issues/62918) [Windows] 新 Work 聊天无法发送消息 + "Connection for host ID local not found"**（31 条评论，👍11）
连接性问题持续发酵，用户在旧会话中可正常发送但新会话被禁用 Send 按钮，主进程报错指向 app-server 连接管理。

**7. [#62669](https://github.com/openai/codex/issues/62669) [Windows] 文件路径面包屑在特定窗口宽度下持续闪烁**（27 条评论，👍9）
UI 渲染 bug，虽非功能性故障但长期未修复，引发 Pro 付费用户不满。

**8. [#63783](https://github.com/openai/codex/issues/63783) [Windows ARM64] 更新后启动报 "Missing scope instance"**（16 条评论，👍14）
Business 用户升级到 26.1120.6357.0 后应用直接无法启动，👍 数高说明受影响面广，ARM64 生态支持仍需加强。

**9. [#63226](https://github.com/openai/codex/issues/63226) [ChatGPT Web] "A temporary limit is preventing this chat from loading" 阻断 Pro 用户所有历史会话**（12 条评论）
11 月 22-23 日起出现的新型限流错误，**Web 端历史会话完全无法加载**，疑似服务端限流策略问题。

**10. [#63582](https://github.com/openai/codex/issues/63582) [macOS 27.2.1] 唤醒解锁后在 CFUUIDCreateString 崩溃**（12 条评论）
桌面端在显示器唤醒后确定性崩溃，macOS 用户日常使用体验受严重影响。

---

## 四、重要 PR 进展

**1. [#64942](https://github.com/openai/codex/pull/64942) 将 JWT bearer 授权绑定到 HTTPS 代理钩子**
安全架构升级：沙箱客户端可向允许的 HTTPS 端点认证而无需持有上游 JWT，通过代理钩子交换作用域受限的 guest bearer alias。**增强沙箱网络隔离能力**。

**2. [#64893](https://github.com/openai/codex/pull/64893) 拒绝 Windows 上含冒号的插件归档路径**（安全修复）
tar 条目中的嵌套盘符前缀可能使解压路径逃逸出插件暂存目录，属路径遍历类安全修复，含 Windows 专用回归测试。

**3. [#64932](https://github.com/openai/codex/pull/64932) 通过分页 TUI 历史恢复 Cloud 会话**
Cloud 会话历史可能超出 TUI 重连扫描范围，现允许基于有界近期历史验证会话状态完成恢复。直接改善 remote/cloud 用户体验。

**4. [#64882](https://github.com/openai/codex/pull/64882) 按视口尺寸调整 transcript 布局缓存**
高终端下固定 64 条缓存不足，压缩模式的隐藏推理条目挤占缓存槽位。**TUI 渲染性能优化**。

**5. [#64935](https://github.com/openai/codex/pull/64935) + [#64920](https://github.com/openai/codex/pull/64920) turn 里程碑关键路径快照与一次性监听**
新增 `codex-turn-milestones` crate，宿主可测量单次 turn 内中间事件的延迟与关键路径。**可观测性基建，利好延迟诊断**。

**6. [#64839](https://github.com/openai/codex/pull/64839) 支持持久化线程的预备创建**
允许 ThreadStore 在 Core 启动前完成准备工作并通过单次使用的 preparation 状态传递。改善线程创建流程的可扩展性。

**7. [#64923](https://github.com/openai/codex/pull/64923) 记录 Responses WebSocket 回退 HTTP 的原因**
回退计数器现附带触发回退的 Codex 错误类型与 HTTP 状态码。**与近期多个 SSE/连接性 Issue 直接相关，有助于诊断 #64713 类问题**。

**8. [#64833](https://github.com/openai/codex/pull/64833) 修复统一 exec 启动取消时的清理逻辑**
取消远程命令时可能跳过 exec server 的启动清理，导致会话无法恢复。修复退出宽限期内的进程生命周期管理。

**9. [#64829](https://github.com/openai/codex/pull/64829) 在多次线程恢复间保留只读权限**
冷恢复保存的具体读路径会使配置文件失效回退，修复 read-only profile 在重复 resume 中的复用问题。

**10. [#64836](https://github.com/openai/codex/pull/64836) 追踪 Guardian v3 影子裁决的就绪状态**
为 `codex.guardian_v3.shadow.pair` 计数器增加 `v3_ready` 标签。**表明安全护栏系统正在从 v2 向 v3 平滑迁移（影子模式验证中）**。

其他值得关注：[#64891](https://github.com/openai/codex/pull/64891) 插件描述保留换行、[#64837](https://github.com/openai/codex/pull/64837) 模型目录可省略 writable-root 语句、[#64899](https://github.com/openai/codex/pull/64899) skill 依赖 OAuth 使用当前 MCP 运行时上下文。

---

## 五、功能需求趋势

从 Issue 分布看，社区关注方向集中在：

1. **持续工作区与长期记忆**（#61348，49 条评论为最热）：session memory、跨任务上下文延续、subagent 协同是最大呼声，用户希望 Codex 从“工具”变为“工作伙伴”。
2. **Windows 平台质量**：今日热点 Issue 中约半数带 `windows-os` 标签，覆盖连接性、UI、ARM64、沙箱、配置等，**Windows 端稳定性是当前最大短板**。
3. **多仓库/Remote SSH 工作流**：#35389 请求 Remote SSH 项目支持多源文件夹，与 #25202（移动端 remote 媒体渲染）共同反映远程协同的成熟需求。
4. **可配置性**：#34070 请求 Windows App 尊重 `CODEX_DIR`/`CODEX_HOME` 环境变量，与 CLI 行为对齐。
5. **计费与用量透明度**：#62694 要求对 CLI 自动消耗购买额度提供强制 opt-out，并有合规审查请求。

---

## 六、开发者关注点

- **⚠️ 版本同步风险**：今日集中爆发的 elastic minimums 校验错误（#64848/#64916/#64865/#64863）疑似源于桌面运行时、bundled CLI 与独立 CLI 的配置基准不一致。使用 Desktop + CLI 混合环境的用户建议暂缓升级，关注 v0.174.0 稳定版发布。
- **连接性/容量问题持续**：`server_is_overloaded`、SSE 失败、329-359 秒服务端重试延迟（#64618、#64713）在多个模型上复现，官方 PR #64923 的回退原因记录将改善此类问题的可诊断性。
- **模型行为退化投诉**：上下文压缩后丢失活跃任务（#59866）、GPT-6.2 指令遵循与 token 消耗异常（#64086）、响应挂起近 50 分钟（#64565），提示长会话场景仍是可靠性薄弱点。
- **安全检查误报**：CLI 0.172.0 对合法本地 RISC-V 架构验证工作触发网络安全拦截（#64956），配合 Guardian v3 的影子验证（PR #64836），安全护栏准确性是下一阶段重点。
- **沙箱升级流程**：#64946 反馈工作区标记为 trusted 后，活跃会话仍拒绝沙箱升级（Linux），需要重启会话才能生效，建议官方明确文档说明。

---

*本日报基于过去 24 小时 GitHub 公开数据自动汇总，Issue/PR 状态以链接页面实时内容为准。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-01

## 一、今日速览

今日发布两个 nightly 版本（v0.73.0-nightly.20261130 / 20261201），核心变更包括 IDE CLI 命令路径在 Windows 上的引号修复。Issue 活动高度集中在 **Subagent（子代理）体系**——多个 P1 级 bug（子代理挂起、MAX_TURNS 误报成功、bug 报告缺失子代理上下文）被集中重新验证，显示团队正在系统性推进 subagent 的 workstream。PR 方面安全类修复密集，涉及 a2a-server、MCP SA impersonation 和 YOLO 模式信任边界。

## 二、版本发布

- **v0.73.0-nightly.20261201.g60f8082b1**（[Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261130.g60f8082b1...v0.73.0-nightly.20261201.g60f8082b1)）—— 日常 nightly bump
- **v0.73.0-nightly.20261130.g60f8082b1**（[Release](https://github.com/google-gemini/gemini-cli/releases)）—— 包含 v0.71.0 changelog 整理及 `fix(core): quote IDE CLI comm...`（即 PR #30390：Windows 上含空格路径的 IDE CLI 引用修复）

## 三、社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)｜P1｜Subagent 达到 MAX_TURNS 后误报 GOAL 成功**（14 评论）
   `codebase_investigator` 在达到轮次上限时仍报告 `status: "success"`、终止原因 `GOAL`，掩盖了任务被中断的事实。这直接误导上层 agent 的决策，是 subagent 可靠性的核心问题。

2. **[#21409](https://github.com/google-gemni/gemini-cli/issues/21409)｜P1｜通用 agent 挂起**（8 评论，👍8）
   gemini-cli 转交给 generalist agent 后永久挂起，连简单建目录操作也会卡住一小时以上。社区共鸣度高，属于可用性硬伤。

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)｜P2｜零依赖 OS 沙箱 + 执行后意图路由**（9 评论）
   社区提案：利用 Gemini 3 原生 bash 亲和性，通过 OS 级沙箱执行链式 POSIX 命令，兼顾能力发挥与安全。方向性讨论活跃。

4. **[#30494](https://github.com/google-gemini/gemini-cli/issues/30494)｜执行优先验证 + 移动端/Termux 桥接提案**（8 评论）
   请求“先运行验证再返回代码”的模式、可移植项目快照、授权的移动端桥接。反映用户对“可信输出”的强烈诉求。

5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)｜P2｜AST 感知文件读取/搜索/映射评估**（7 评论）
   评估 AST 工具能否减少错位读取、降低 token 噪声，提升 agent 质量。关联子任务 #22746/#22747（推荐 tilth/glyph/ast-grep）。

6. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)｜P2｜Gemini 几乎不主动使用 skills 和 sub-agents**（7 评论）
   自定义 skill（如 gradle、git）在有明确指令时才被调用，相关任务中不会自主触发。是 agent 调度智能性的典型痛点。

7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)｜P2｜Browser Agent 无视 settings.json 配置**（5 评论）
   `AgentRegistry` 读取合并了配置但 Browser Agent 不生效（如 maxTurns），配置管线存在断裂。

8. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)｜P1｜browser subagent 在 Wayland 下失败**（4 评论）
   终止原因报 GOAL 但实际失败，Linux/Wayland 环境兼容性问题。

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)｜P2｜工具数 >128 触发 400 错误**（3 评论）
   摘要与正文数字（128/400）存在出入，但核心问题明确：工具数量上限应更智能地裁剪，限制了重度扩展用户。

10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)｜P1｜get-shit-done output hook 导致崩溃**（3 评论）
    输出打印用户摘要时稳定崩溃，P1 级稳定性问题。

## 四、重要 PR 进展

1. **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552)｜安全｜YOLO 模式下的 taint/构建文件检查尊重信任边界**
   使 `--approval-mode` 下的 YOLO 信任决策延伸到污点分析与构建文件检查。前序 PR #30268 通过审查但被 14 天生命周期机器人误关，本次重启。

2. **[#30417](https://github.com/google-gemini/gemini-cli/pull/30417)｜安全｜a2a-server 三重加固**
   修复 `@google/gemini-cli-a2a-server` 三个漏洞：强制 Bearer 认证 + Host/Origin 本地校验、加硬 createTask 信任边界、封堵 restore 路径穿越，并移除硬编码凭据。

3. **[#30456](https://github.com/google-gemini/gemini-cli/pull/30456)｜安全｜MCP SA impersonation 令牌外泄防护**
   限制服务账号模拟令牌只发送至 host allowlist 内的接收方并强制 scopes，堵住无验证投递带来的令牌外泄风险。

4. **[#30415](https://github.com/google-gemini/gemini-cli/pull/30415)｜P1｜web search 增加时限并在 abort 时停止重试**
   修复 #29594 的挂起问题：`google_web_search` 此前无时限等待，服务端持续可重试错误时 agent 永久卡死。

5. **[#30557](https://github.com/google-gemini/gemini-cli/pull/30557)｜后台 shell 输出补全**
   命令转入后台时返回被遗漏的初始输出和工具提示，改善 Ctrl+B 后台化体验。

6. **[#30554](https://github.com/google-gemini/gemini-cli/pull/30554)｜MCP structuredContent 保留**
   保留 MCP 2025-06-18 规范的 `structuredContent` 载荷，不再丢弃或报解析错误，提升 MCP 工具结果质量。

7. **[#30538](https://github.com/google-gemini/gemini-cli/pull/30538)｜P2｜支持符号链接的 agent 定义文件**
   修复 #20079：`~/.gemini/agents/` 下的 symlink `.md` 现可被识别为 agent，方便 dotfiles 用户共享配置。

8. **[#30459](https://github.com/google-gemini/gemini-cli/pull/30459)｜simple-git unsafe 配置回归测试**
   为 #30416 的生产修复补齐回归测试（实际修复已在 #30441 落地）。

9. **[#30312](https://github.com/google-gemini/gemini-cli/pull/30312)｜已合并｜Windows shell 准确描述**（已关闭）
   向模型如实描述实际选中的 Windows shell（含 PowerShell 5.1 引号行为），提升模型生成命令的准确性。

10. **[#30316](https://github.com/google-gemini/gemini-cli/pull/30316)｜已合并｜自定义模型别名生成设置修复**（已关闭）
    修复 #30238：别名指向模型 tier（如 flash-lite）时，`applyModelSelection()` 字符串比对失败导致自定义生成设置被丢弃。

## 五、功能需求趋势

- **Subagent 体系成熟化（最主流）**：今日活跃 Issue 中过半打有 `area/agent` + `workstream-rollup` 标签，涵盖可靠性（挂起/误报）、可观测性（trajectory 分享、bug 报告上下文）、并行协作与后台化（#22741）。团队显然将 subagent 作为核心方向推进。
- **安全与沙箱执行**：多个安全 PR 密集落地（a2a-server、MCP、YOLO 信任），叠加社区对零依赖 OS 沙箱、防破坏性命令（#22672）的呼声。
- **AST 感知的精准代码操作**：#22745/#22746/#22747 系列，追求 token 节省与读取精度，配合"Tactful Extraction"（#19561）的 token 经济学方向。
- **可信执行流**：执行优先 + 验证（#30494）诉求反映用户不满足于“未经检验的代码片段”。
- **任务追踪持久化**：用文件系统 CRUD 替代 in-context WriteToDo（#18836、#21000），对抗上下文腐化。

## 六、开发者关注点

1. **挂起/卡死类 P1 bug 是最大痛点**：generalist agent 挂起（#21409）、web search 无限等待（#30415 修复中）、vite 创建交互提示卡死（#22465），共同侵蚀日常可用性。
2. **Agent 行为可观测性不足**：MAX_TURNS 误报成功、`/bug` 不含子代理上下文（#21763）、子代理轨迹难分享（#22598）——用户难以诊断 agent 到底做了什么。
3. **配置生效链路不透明**：settings.json 覆盖被 Browser Agent 无视（#22267）、模型别名导致自定义设置丢失（#30316 已修），配置合并逻辑需更可预测。
4. **上下文/token 成本**：36.6k token/轮的基线与大文件读取“消防水管”效应（#19561）引发持续关注。
5. **模型自主性问题**：不主动调用 skill/subagent（#21968）、在随机位置生成临时脚本（#23571）、偶发破坏性 git 操作（#22672），反映社区希望 agent 更“懂事”。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-01 | 数据来源：github.com/github/copilot-cli**

---

## 1. 今日速览

Copilot CLI 发布 **v1.0.118-3**，重点优化会话记录展示（工具调用折叠为单行 + Ctrl+O 分级视图），并新增 SDK 会话级扩展排除选项。过去 24 小时社区活跃度较高：26 条 Issue 更新，多条 MCP OAuth 相关问题被关闭，同时一批围绕 v1.0.115–1.0.117 的**回归性 Bug 被集中曝光**（Windows 插件钩子失效、非交互模式工具缺失、Sandbox 证书校验失败等），值得使用者关注。

---

## 2. 版本发布：v1.0.118-3

**New**
- 默认显示精简的会话记录：每轮工具调用折叠为一行；**Ctrl+O** 可在折叠/分组/详细三种视图间切换；可通过 `/settings timelineExpansion` 设置默认视图。

**Added**
- 新增 SDK 会话选项：可排除会话自有扩展（session-owned extensions），同时保留其他扩展来源。

> 简评：这是对 CLI 可读性的一次针对性改进，直接回应了长期以来“工具调用刷屏”的社区抱怨；SDK 扩展排除选项则面向构建 Agent Host 的开发者。

---

## 3. 社区热点 Issues（TOP 10）

| # | Issue | 状态 | 为什么值得关注 |
|---|---|---|---|
| 1 | [#1481 Shift+Enter 应换行却直接执行提示词](https://github.com/github/copilot-cli/issues/1481) | 已关闭 | 交互习惯痛点，28 条评论、19 👍，是社区呼声最高的输入体验问题之一 |
| 2 | [#5611 macOS 上 Microsoft Entra 登录窗口无法输入/粘贴](https://github.com/github/copilot-cli/issues/5611) | 开放 | v1.0.117 新问题，企业用户（Entra ID）登录被完全阻断 |
| 3 | [#5621 Windows 插件钩子自 1.0.114 起失效](https://github.com/github/copilot-cli/issues/5621) | 开放 | 明确回归：1.0.112 正常，114/115/117 均坏，影响依赖 sessionStart/preToolUse 的插件生态 |
| 4 | [#5620 非交互模式下 edit 工具未进入模型工具目录](https://github.com/github/copilot-cli/issues/5620) | 开放 | 1.0.117 中 `--available-tools` 显式包含 edit 却未生效，直接影响 CI/脚本化使用场景 |
| 5 | [#5615 SDK 会话忽略 sandbox/disabledSkills，preToolUse 钩子超时后 fail-open](https://github.com/github/copilot-cli/issues/5615) | 开放 | **安全问题**：用户设置的安全限制被静默绕过，阻断型钩子在异常时放行调用 |
| 6 | [#5619 Sandbox 凭据代理证书缺少 AKI，被 Python 3.13+ 拒绝](https://github.com/github/copilot-cli/issues/5619) | 开放 | 启用沙箱后 Python 3.13 的 `VERIFY_X509_STRICT` 校验失败，影响隔离环境中的网络请求 |
| 7 | [#5607 推理模型在窗口 30–40% 时就触发压缩](https://github.com/github/copilot-cli/issues/5607) | 开放 | BYOK + thinking 模型下 107 分钟压缩 19 次，上下文估算把历史推理 token 重复计入，是性能/成本痛点 |
| 8 | [#4606 Google Workspace MCP OAuth 尾斜杠 issuer 不匹配](https://github.com/github/copilot-cli/issues/4606) | 已关闭 | MCP OAuth 兼容性系列问题之一，与 #3838、#4662 一同在近期关闭，显示认证问题正在被集中修复 |
| 9 | [#5366 Entra 保护的远程 MCP：token 过期后调用失败但 mcp.list 仍显示已连接](https://github.com/github/copilot-cli/issues/5366) | 开放 | 影响 Teams/Outlook 类远程 MCP 的长会话稳定性，只能重启恢复 |
| 10 | [#1504 自定义主题支持（可分享 JSON）](https://github.com/github/copilot-cli/issues/1504) | 开放 | 26 👍 的长期功能诉求，主题可定制化与可分享性是高频需求方向 |

**其他值得关注**：[#4935 Slack 内置 MCP 请求超全量 OAuth scope（含写权限）](https://github.com/github/copilot-cli/issues/4935)——最小权限原则问题；[#5622 OTel 子 Agent span 丢失 gen_ai.usage 属性](https://github.com/github/copilot-cli/issues/5622)——可观测性细节问题，面向企业用户。

---

## 4. 重要 PR 进展

过去 24 小时无 PR 更新，本节略。

---

## 5. 功能需求趋势

从近期 Issue 中可提炼出以下方向：

1. **MCP 生态稳定性与 OAuth 兼容性**（最大热点）：issuer 格式容错、token 生命周期管理、连接状态真实性、通知降噪（#5034、#4907 呼声集中）。
2. **SDK / 非交互模式的平权**：大量问题显示 SDK 会话与非交互模式落后于交互 CLI（工具目录、沙箱、钩子、扩展管理），是当前回归 Bug 的重灾区。
3. **安全与权限模型的严谨性**：最小 scope OAuth、钩子 fail-closed、沙箱配置生效、凭据代理证书规范。
4. **输入与终端渲染体验**：Shift+Enter 换行、自定义主题、文本选择区域冲突（#5624）等“手感”类诉求持续存在。
5. **BYOK / 多模型支持**：OpenRouter 集成（#2943，16 👍）、Gemini xhigh reasoning effort（#5527，已关闭）表明社区希望更灵活的模型接入。
6. **可观测性**：OTel span 属性完整性、skills 截断告警（#5488）。

---

## 6. 开发者关注点（痛点总结）

- **升级回归风险**：v1.0.114 起多个能力静默失效（Windows 插件钩子、非交互 edit 工具），建议生产用户升级前在目标平台验证插件与脚本化流程。
- **企业认证仍是雷区**：Entra ID 登录窗口（macOS）与远程 MCP token 过期处理（#5611、#5366）尚未解决，使用企业身份的用户升级需谨慎。
- **安全默认值偏弱**：SDK 会话绕过沙箱/技能禁用、preToolUse 钩子 fail-open（#5615），自建 Agent Host 的开发者应在外层做兜底校验。
- **上下文管理成本**：推理模型频繁压缩（#5607）会导致会话历史丢失与额外 token 消耗，BYOK 用户影响最直接。
- **好消息**：MCP OAuth 系列（#3838、#4606、#4662、#5079）在近期集中关闭，配合本次发布的时间线折叠改进，核心体验正在稳步收敛。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 — 2026-12-01

## 一、今日速览

今日无新版本发布，但社区活跃度依然很高：Free tier 使用限制问题集中讨论帖 [#59387](https://github.com/anomalyco/opencode/issues/59387) 评论已突破 429 条，持续发酵；同时今日涌现多个高质量 PR，涵盖 Ollama 上下文配置修复、models.dev 性能优化（懒加载 + 稀疏缓存）、以及 MCP OAuth 对 Microsoft Entra 多租户的支持。新 Issue 中 ACP 相关的 bug 报告明显增多，值得关注。

## 二、版本发布

过去 24 小时无新版本发布，省略。

## 三、社区热点 Issues（Top 10）

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — [zen] Free tier 问题集中反馈帖**
   评论 429 条，为 free tier 所有报错（"Free usage exceeded"、"reset never happens" 等）的主集散地，是当前社区最大痛点，官方尚未完全解决。

2. **[#62529](https://github.com/anomalyco/opencode/issues/62529) — ChatGPT 订阅共享额度误报**
   用户明明还有 89% 的 5 小时额度，却收到 `subscription_sharing_usage_limit_exceeded` 错误。涉及 OpenCode 2.2.5 的用量计量逻辑，付费用户受影响，优先级应较高。

3. **[#48411](https://github.com/anomalyco/opencode/issues/48411) — 更好的执行权限与沙箱机制（FEATURE）**
   请求改进权限模式入口、细粒度执行控制和沙箱隔离，安全敏感用户长期关注的方向。

4. **[#55378](https://github.com/anomalyco/opencode/issues/55378) — Assistant 轮次仅含 reasoning 时 agent 静默停止**
   已复现的模型行为 bug（从 OpenCode 1 时代遗留），影响 DeepSeek 等模型的工具调用链路稳定性。

5. **[#52266](https://github.com/anomalyco/opencode/issues/52266) — Windows 下每个子进程闪黑窗（~1次/秒）**
   spawn 未传 `CREATE_NO_WINDOW` 导致 git.exe 频繁闪窗，为多次重报仍未修复的 Windows 长期顽疾。

6. **[#52965](https://github.com/anomalyco/opencode/issues/52965) — MCP 服务器进程堆积（~6.3GB RAM）**
   单个 opencode 进程累积 110+ 孤儿进程（5× mcp-reva.exe 等），Windows 平台资源泄漏严重。

7. **[#59644](https://github.com/anomalyco/opencode/issues/59644) — 二进制 tool result 破坏后续所有请求**
   `application/octet-stream` 无对应 modality，直接传给 provider 导致整个 session 后续请求全部失败，已复现。

8. **[#67471](https://github.com/anomalyco/opencode/issues/67471) — OpenAI Chat 在 finish_reason 后丢弃已完成的 tool calls**
   并行工具调用被 finish chunk 之后的内容整体判失败，会丢失之前已完成的结果，影响数据完整性。

9. **[#65419](https://github.com/anomalyco/opencode/issues/65419) — 内置 Antigravity provider（FEATURE）**
   通过 `antigravity-acp` runtime 接入 Google Antigravity CLI，反映社区对新型 provider 生态的期待。

10. **[#67415](https://github.com/anomalyco/opencode/issues/67415) — MCP 已连接但工具未注册（已关闭）**
    Unreal Engine MCP 显示连接 3 个工具但会话中调用报 Unknown tool，是 MCP 工具注册链路的典型问题，今日被关闭。

## 四、重要 PR 进展（Top 10）

1. **[#67482](https://github.com/anomalyco/opencode/pull/67482) — 使用 Modelfile num_ctx 作为 Ollama 上下文限制**
   修正从 GGUF 训练最大值取上下文的问题，避免给未加载模型分配超大上下文。

2. **[#67485](https://github.com/anomalyco/opencode/pull/67485) — 使用 Ollama 已加载模型的实际窗口**
   与 #67482 配套，运行时按真实加载状态取上下文窗口。

3. **[#67446](https://github.com/anomalyco/opencode/pull/67446) — models.dev 懒加载与稀疏缓存重构**
   不再在启动时解包全部 329 个 provider（10,464 个模型），改为按需 + 分 provider 分片缓存，启动性能大优化。

4. **[#64886](https://github.com/anomalyco/opencode/pull/64886) — 支持 Entra 的 `{tenantid}` issuer 模板**
   修复 Microsoft Entra 多租户 MCP OAuth 登录失败，企业用户关键修复。

5. **[#67339](https://github.com/anomalyco/opencode/pull/67339) — 成功 step 后清除残留的 free-limit 重置状态**
   直指 #59387 主反馈帖的桌面端状态残留问题。

6. **[#67156](https://github.com/anomalyco/opencode/pull/67156) — 请求前剔除 NUL 字节**
   Shell 输出中的 NUL 字节留存 session 后会被 provider 拒绝，此 PR 在发送前清理。

7. **[#61328](https://github.com/anomalyco/opencode/pull/61328) — v2 恢复 doom loop 检测（内部插件）**
   v2 丢失了死循环检测能力，此贡献 PR 以插件形式恢复，正在等待设计评审。

8. **[#67462](https://github.com/anomalyco/opencode/pull/67462) — 持久终端以 login shell 启动**
   修复 `PersistentPty.create` 未透传 `-l` 参数的问题，保证 shell 环境变量正确加载。

9. **[#67157](https://github.com/anomalyco/opencode/pull/67157) — 单条权限规则非法时不再让整个 agent 失效**
   配置容错性改进：仅报错该条目，而不是整个 agent 初始化失败。

10. **[#62043](https://github.com/anomalyco/opencode/pull/62043) — 后台 Tab 权限自动审批**
    将权限自动审批逻辑从 core 移出，改善多 Tab 并行使用体验。

## 五、功能需求趋势

- **用量与计费透明度**：Free tier 限额（#59387）与订阅共享额度误报（#62529）是社区声量最大的方向，用户要求明确、可预期的限额展示与恢复。
- **安全与权限控制**：沙箱、细粒度执行权限（#48411）持续获得 👍，安全默认值成为高频诉求。
- **本地模型体验（Ollama）**：上下文窗口、模型加载状态（#67482/#67485/#67246）修复密集，本地推理是重点投入方向。
- **ACP / IDE 集成深化**：今日多条新 Issue（#67465、#67491、#67437）指向 ACP 生命周期事件、后台命令结构化更新的缺失，IDE 集成的完整性是下一阶段焦点。
- **多模态输入**：语音输入（#33300，17 👍）与附件上传供工具读取（#46173）代表“输入通道多元化”需求。
- **新 Provider 生态**：Antigravity provider（#65419）显示用户期待通过 ACP runtime 接入更多厂商 agent。

## 六、开发者关注点

- **Windows 体验仍是重灾区**：闪黑窗（#52266）、进程堆积内存泄漏（#52965）、版本更新后无法打开（#67430）等问题反复出现且跨版本存在。
- **Provider 兼容性健壮性**：OpenAI 兼容端在 finish_reason 后的容错（#67471）、二进制 tool result 处理（#59644）、模型“只 reasoning 无输出”静默停止（#55378）都表明 tool call 流水线对非规范流式输出的防御不足。
- **TUI/桌面细节体验**：鼠标滚轮只滚 composer 不滚对话区（#64154）、转义序列被当作输入（#60268）、"What's new" 提示 TUI 不存在的快捷键（#61237）等 UX 碎片问题累积消耗用户耐心。
- **资源与性能**：MCP 进程回收缺失导致 6GB+ 内存占用、models.dev 全量加载（5.6MB×每次刷新）等问题推动社区提交性能优化 PR，方向正确且需求迫切。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-01

## 📰 今日速览

今日发布 v0.29.1-nightly，主要修复 CI 代理链路问题。社区热点集中于 **CI 基础设施稳定性**（多条 Managed Agent / E2E 门禁失败告警持续发酵）与 **Managed Agent 架构演进**（Pull 调度提案 #18514 引发热议）。Web Shell 生态持续活跃，多个 PR 聚焦交互体验打磨。

---

## 🚀 版本发布

**v0.29.1-nightly.20261201.1948bd1f**
- 唯一变更：`fix(ci)` — 将 legacy transcript renderer 的资源请求路由改为通过 proxy、npm registry mirror 和 verified cache，由 @wenshao 提交。
- 定位：夜间版 CI 稳定性修复，无用户侧功能变更。

---

## 🔥 社区热点 Issues（Top 10）

1. **[#18342](https://github.com/QwenLM/qwen-code/issues/18342) Main CI E2E Tests 失败（147 条评论）** — 持续一周未收敛的 E2E 门禁失败，评论量全站第一，反映 CI 基础设施问题已成为社区最大焦虑点。

2. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258) Managed Agent gate 失败（77 条评论）** — MySQL 8.4 下进程崩溃不重复/不伪造测试失败，涉及 fault gate 核心可靠性验证。

3. **[#18252](https://github.com/QwenLM/qwen-code/issues/18252) E2E cron-tools 注册失败（68 条评论）** — 与 #18342 同源的 E2E 失败浪潮，均为 "Provisional" 状态，等待更新 push run 结果。

4. **[#18514](https://github.com/QwenLM/qwen-code/issues/18514) 提案：Hosted Harness Pull 调度（20 条评论）** — 今天最有分量的架构讨论：让 Harness 通过 HTTP 长轮询从 Java 控制面拉取 Session 任务，替代 Push 模型，是社区最活跃的设计讨论。

5. **[#18264](https://github.com/QwenLM/qwen-code/issues/18264) Qwen Code CI 失败（31 条评论）** — CI 基础门禁反复失败，仍处 needs-triage。

6. **[#18397](https://github.com/QwenLM/qwen-code/issues/18397) 每日依赖 CVE 审计失败（6 条评论）** — 安全审计流水线中断，可能存在新高危漏洞或 npm audit 端点不可用，需关注。

7. **[#18408](https://github.com/QwenLM/qwen-code/issues/18408) Nightly CodeQL 扫描未完成（5 条评论）** — Security 面板无法更新，与 CVE 审计失败叠加，安全可见性出现缺口。

8. **[#18752](https://github.com/QwenLM/qwen-code/issues/18752) Always-allow 保存裸解释器规则（安全，P2）** — `curl | sh` 场景下生成 `Bash(sh)` 无参规则，会匹配任意 `sh <script>`，属于真实的安全放权过宽问题。

9. **[#18769](https://github.com/QwenLM/qwen-code/issues/18769) TUI 重复/杂散空白行（P2，v0.29 回归）** — Linux 下终端渲染自 ~v0.29.0 起出现 tool-call 行重复，会话历史正常，属用户可直接感知的渲染回归。

10. **[#18795](https://github.com/QwenLM/qwen-code/issues/18795) Team 队友收不到 MCP 工具（P2）** — in-process teammate 的 per-agent `mcpServers` 在 spawn 时被丢弃，影响 Agent Team + MCP 组合工作流。

---

## 🔧 重要 PR 进展（Top 10）

1. **[#18837](https://github.com/QwenLM/qwen-code/pull/18837) Harness claim demand gauge 指标（P5.5a）** — 配合 #18514 零-Push 设计，Java 上报待领取的 Session 需求量，支撑 Pod 自动扩缩容。

2. **[#18834](https://github.com/QwenLM/qwen-code/pull/18834) Lifecycle v2：拒绝在有活跃 automation turn 时关闭 Session** — 在 admission lock 下检查 journal，防止数据丢失，是 Managed Agent 生命周期健壮性的关键一环。

3. **[#18730](https://github.com/QwenLM/qwen-code/pull/18730)（已合并）子代理默认运行在 event-bus 内核** — 架构层面的默认切换，含 Hosted session 的 workflow agents，可通过实验开关回退。

4. **[#18702](https://github.com/QwenLM/qwen-code/pull/18702) Web Shell `/pr` 命令免排队直执行** — 活跃 turn 期间不再进 prompt 队列，提升 PR 工作流响应速度。

5. **[#18215](https://github.com/QwenLM/qwen-code/pull/18215) 恢复非本 daemon 会话的后台 shell 存活检测** — 修复 daemon 重启后 detached background shell 状态不可知的问题。

6. **[#18155](https://github.com/QwenLM/qwen-code/pull/18155) Hosted Workspace Shell 沙箱化（Bubblewrap）** — 每条命令获得只读私有镜像 + 独立 tmpfs，安全隔离的重大改进。

7. **[#17823](https://github.com/QwenLM/qwen-code/pull/17823) A2A 任务在 transcript 读取错误后可恢复** — 返回可重试错误 `-32012`，避免任务状态永久卡死。

8. **[#18762](https://github.com/QwenLM/qwen-code/pull/18762)（已合并）0.28 → Harness 设置自动迁移** — 幂等原地迁移 `~/.qwen/settings.json`，降低升级摩擦。

9. **[#18832](https://github.com/QwenLM/qwen-code/pull/18832) 子会话任务 Stop 控制** — Web Shell 右侧任务面板新增停止按钮，复用现有 cancel 通道。

10. **[#18820](https://github.com/QwenLM/qwen-code/pull/18820) Generated UI 开关即时生效** — 关闭设置即刻从运行中会话收回工具与 skill，而非等会话重建。

---

## 📈 功能需求趋势

- **Managed Agent / 托管运行时架构**：最主导的方向。Pull 调度（#18514）、外部 Workspace profile（#15512）、生命周期 v2 等密集讨论，项目正从本地 CLI 转向分布式托管架构。
- **Web Shell 体验深化**：智能 UI（#14019）、远程会话活动指示器（#18776）、会话跨 workspace 迁移等，Web 端正在成为一等公民界面。
- **多 Agent 协作**：A2A 协议可靠性、sub-session 可观测性需求持续增长。
- **Provider 生态**：OCI Generative AI preset（#16332）等新云厂商接入请求仍在排队。

---

## ⚠️ 开发者关注点

- **CI 稳定性是最大痛点**：前 10 热点 Issue 中近半为 CI 门禁失败（#18342/#18258/#18252/#18264/#18781 等），"Provisional" 报告机制引发大量无效讨论，社区对 CI 噪音治理呼声高。
- **v0.29.x 回归问题**：TUI 渲染重复行（#18769）、MCP 工具丢失（#18795）、shell 编码锁死（#18770）均为近期版本可感知退化。
- **本地 LLM 接入受阻**：#18717 反映 Desktop 连接本地 OpenAI 兼容端点被私网/凭据校验拦截，本地推理用户受阻。
- **安全护栏精细度**：Always-allow 规则过宽（#18752）提示权限系统需要更严格的规则推导。
- **升级路径兼容性**：设置迁移（#18762）、旧版 MCP 删除异常（#1569）显示版本间配置兼容仍是摩擦点。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*