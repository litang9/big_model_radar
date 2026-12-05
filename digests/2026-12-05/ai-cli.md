# AI CLI 工具社区动态日报 2026-12-05

> 生成时间: 2026-12-05 02:24 UTC | 覆盖工具: 7 个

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

# AI CLI 工具横向对比分析报告

**日期：2026-12-05 | 数据来源：各工具 GitHub 仓库 24 小时活跃数据**

---

## 1. 生态全景

AI CLI 工具已从单纯的“终端问答助手”全面演进为 **多端（CLI/桌面/Web）、多代理（子代理/托管代理）、长时自动化运行的开发 orchestrator 平台**。头部工具（Claude Code、Codex、Gemini CLI）均处于高频迭代期，但迭代副作用（回归 bug、资源泄漏）与功能扩张同步放大。共同主战场已经明确：**子代理可靠性、额度/成本透明度、无人值守自动化、企业受管环境兼容性**——这四个方向在几乎所有工具的社区反馈中交叉出现。Windows 平台则成为所有工具共同的稳定性短板。

---

## 2. 各工具活跃度对比

| 工具 | 今日 Issue 动态 | 今日 PR 动态 | Release 节奏 | 活跃画像 |
|------|----------------|--------------|--------------|----------|
| **Claude Code** | 热点 10 条，账号/Windows/回归问题主导 | 仅 1 条（社区 PR 极少） | v2.1.337（正式版，稳定单发） | Issue 量大、PR 封闭，修复靠 release |
| **OpenAI Codex** | 热点 10 条，Windows/额度问题主导 | **约 20 条密集合入** | **9 个 alpha 版本**（0.176.0-alpha.2~13） | 全场最高工程节奏，官方主导开发 |
| **Gemini CLI** | 热点 10 条，子代理可靠性主导 | **10+ 条**（含多个社区 PR） | v0.73.0-nightly | 社区共建氛围最浓，PR 通道开放 |
| **GitHub Copilot CLI** | 46 条更新，企业环境/OTel/会话主导 | 仅 1 条 | 三日三版（v1.0.121/122-0/122-1） | Release 高频，issue 活跃但 PR 安静 |
| **OpenCode** | 热点 10 条，免费层信任危机主导 | **10+ 条密集合并** | v2.4.5（正式版） | V2 重写后修复期，迭代快 |
| **Qwen Code** | 热点 10 条，**过半为 CI 失败报告** | **10+ 条**（WebShell 贡献密集） | v0.29.4-nightly | 社区贡献活跃但维护者带宽不足 |
| **Kimi Code CLI** | 无 | 无 | 无 | 当日无活动 |

---

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|------|----------|----------|
| **子代理（Subagent）可靠性** | Gemini CLI（最尖锐）、Codex、Qwen Code | Gemini：子代理虚报成功（#22323）、永久挂起（#21409）；Codex：子代理以 HIGH 推理档位运行致额度分钟级耗尽（#64133/#65766）；Qwen：扩展子代理审批模式（PR #19176）。**结论：子代理是所有工具的“能力放大器”同时是“故障放大器”** |
| **额度/成本透明与控制** | Codex、OpenCode、Copilot CLI | Codex：用量明细不含 GPT-6.2 Astra（#62442）、缺成本警告（#56899）；OpenCode：免费层信任危机（#59387，440 条评论）+ 压缩静默切换免费模型（#68181）；Copilot：OTel 计量漏算 subagent（#5650） |
| **无人值守 / 长时自动化** | Claude Code、Codex、Gemini CLI、Copilot CLI | Claude：免确认嵌套会话（#105099）、artifact 唤醒回归（#113677）；Codex：`monitor` 事件唤醒工具提案（#29922）；Copilot：归档会话恢复（#3518）、定时任务（#2129） |
| **Windows / 受管环境兼容** | **全部主流工具** | Claude：内核非分页池泄漏（#96870）；Codex：沙箱泄漏 lsass 会话（#35940）；Copilot：ConstrainedLanguage 假报错（#5679）；Gemini：WSL2 粘贴修复（PR #30516）。企业 WDAC/AppLocker 环境几乎全线不可用 |
| **上下文/Token 效率** | Codex、Gemini CLI、OpenCode | Codex：Skill 目录省略描述、路径压缩；Gemini：AST 感知读取评估（#22745）、36.6k tokens/turn 基线被诟病；OpenCode：缓存前缀保护（PR #68391）直接降 API 成本 |
| **静默失败与可诊断性** | Codex、Copilot CLI、OpenCode、Gemini CLI | Codex：MSBuild 静默失败（#60794）+ turn ID 保留 PR；Copilot：MCP 静默丢弃（#4378）、插件文件静默忽略（#5440）；Gemini：`/bug` 缺子代理上下文 |

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|------|----------|----------|----------|
| **Claude Code** | 认证体系、桌面端体验、插件生态（`/plugin install`） | Max 订阅开发者，全端覆盖 | 封闭开发 + issue 驱动，PR 通道基本不接社区代码 |
| **OpenAI Codex** | 企业策略、多推理源、Guardian 审计、托管网关 | 企业/Work 场景权重高 | 官方团队密集自研（~20 PR/日），alpha 高速通道 |
| **Gemini CLI** | 子代理委派、AST 工具链、沙箱设计、Docker 分发 | 开源共建开发者、多平台用户 | 社区 PR 开放度最高，实验性设计先行（零依赖 OS 沙箱） |
| **GitHub Copilot CLI** | 组织级沙箱管控、OTel 可观测、MCP 复用、GHEC | **企业 SSO/合规场景最深** | Release 驱动，1.0 阶段的企业治理路线 |
| **OpenCode** | 插件 API、成本优化、多 provider（含 Antigravity ACP） | 价格敏感的免费/付费混合用户 | V2 重写后的开源快速修复模式 |
| **Qwen Code** | 托管 Agent、WebShell UI、CI 自动化验证 | 中文社区 + 自托管服务化场景 | managed-agent 架构，向 hosted 企业级演进 |
| **Kimi Code CLI** | — | — | 当日无活动，观察期 |

---

## 5. 社区热度与成熟度

**活跃度梯队：**

- **第一梯队（工程节奏）**：OpenAI Codex —— 20 PR/日 + 9 alpha/日，团队投入最强；Gemini CLI、OpenCode 紧随其后（10+ PR/日）
- **第一梯队（用户规模）**：Claude Code —— issue 噪音最大（账号体系需求 #84862 达 253 👍）、但代码贡献封闭，属于“规模成熟型”
- **成熟稳定型**：Claude Code、Copilot CLI 已进入正式版稳定通道；Codex/OpenCode 兼顾；Gemini/Qwen 仍在 nightly
- **治理压力型**：Qwen Code 活跃 issues 过半为 CI flaky 报告，**维护者带宽不足导致社区贡献流失风险上升**（#18724、多 PR 标 stale）
- **风险信号**：OpenCode 免费层 440 条评论主贴反映商业化信任问题；Kimi CLI 无活动

---

## 6. 值得关注的趋势信号

1. **“无人值守”成为下一阶段竞争核心**。语音通知、免确认嵌套会话、事件唤醒（`monitor`）、归档恢复等诉求在各社区同步爆发——agent 从“人机对话”转向“后台服务”是明确方向，但当前各工具的自动化链路均不可靠（Gemini 子代理虚报成功、Claude artifact 唤醒回归是典型反面案例）。**参考价值：生产环境自动化前必须验证成功上报的真实性。**

2. **子代理是 2026 年最大的“双刃剑”**。它放大能力也放大故障：额度分钟级耗尽（Codex）、结果不可信（Gemini）、磁盘爆炸（Codex #34061）。**参考价值：采购/选型时应重点评估子代理的成本控制与失败语义，而非只看能力演示。**

3. **企业受管环境是尚未解决的蓝海**。ConstrainedLanguage、GHEC 数据驻留、代理网络配置在所有工具上均有阻断性 bug，而 Codex/Copilot 又在密集发布企业管控功能——需求明确、供给不足。**参考价值：企业 Windows 环境部署当前需自建 wrapper/验证方案。**

4. **Token 成本从“体验问题”升级为“架构问题”**。缓存前缀保护、Skill 目录压缩、AST 精确读取、压缩模型降级等问题密集出现，且开始直接驱动 PR（OpenCode #68391）。**参考价值：关注工具的缓存友好性设计，可显著降低 API 账单。**

5. **回归频发提示“升级纪律”**。Claude 2.1.334 artifact 回归、Copilot 1.0.86→1.0.108 压缩抖动回归均由社区发现而非官方测试拦截。**参考价值：生产环境锁定版本，升级前跑自动化链路冒烟测试。**

6. **开放度分化**：Gemini/OpenCode/Qwen 走社区共建路线，Claude/Codex 走封闭快速迭代路线。前者生态可定制性强但治理成本高，后者体验一致但用户只能“等修复”——选型时应据此权衡组织自身工程能力。

---

*本报告基于 2026-12-05 各仓库 24 小时公开数据自动汇总生成。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-05）

> 注：本周期 PR 评论数据缺失（评论数均为 undefined），排序参考 PR 活跃度（创建/更新时间跨度）、Issues 互动量及关联 Issue 讨论热度综合判断。

## 1. 热门 Skills 排行

| 排名 | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | [#1245](https://github.com/anthropics/skills/pull/1245) notion-spec-to-implementation + quantitative-resume-auditor | 将 Notion 产品/技术 Spec 转化为 Claude Code 可执行的任务拆解；简历量化审计 | Spec → 任务化的工作流自动化是社区长期讨论方向，存活周期长达 4 个月仍在更新 | OPEN |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator 触发词评测修复 | 隔离 trigger evals、修复 Windows select() 失败 | 直接回应 #556 / #1352（run_eval.py 触发率为 0% 的系统性 bug，是社区最痛的调试问题之一） | OPEN |
| 3 | [#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder MCP 客户端兼容修复 | 适配 mcp>=2.0 的 API 重命名（streamable_http_client）与自定义 Header | MCP 生态快速演进导致官方 Skill 掉队，关联 Issue #1668 | OPEN |
| 4 | [#525](https://github.com/anthropics/skills/pull/525) Pyxel 复古游戏开发 | Python 复古游戏的创建、调试、无头运行验证 | 作者为 Pyxel 原作者 kitao，权威性高，存活超 8 个月仍未合并，引发对社区贡献门槛的讨论 | OPEN |
| 5 | [#514](https://github.com/anthropics/skills/pull/514) document-typography | 控制 AI 生成文档的排版问题（孤行、寡段、编号错位） | “用户不会主动要求好排版”的产品洞察获得共鸣 | OPEN |
| 6 | [#1703](https://github.com/anthropics/skills/pull/1703) md2video-audio | Markdown 一键编译为带真人配音的 MP4 视频（Marp 流水线） | 零成本多媒体内容生成，跨媒体输出方向 | OPEN |
| 7 | [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing 安全加固 | 消除 shell=True 命令注入风险（CWE-78） | 与 #492（命名空间信任滥用）共同构成安全主题热点 | OPEN |
| 8 | [#1792](https://github.com/anthropics/skills/pull/1792) docx 修订验收修复 | LibreOffice 超时正确报错、验证修订标记已清除 | 文档 Skill 的“假成功”可靠性问题（同 #2018 merge_runs 写坏 XML） | OPEN |

## 2. 社区需求趋势

从 Issues 中可提炼出五大方向：

- **企业级 Skill 分发与治理**（最热）：[#492](https://github.com/anthropics/skills/issues/492)（46 条评论，社区之最）警示社区 Skill 冒用 `anthropic/` 命名空间造成权限信任边界滥用；[#228](https://github.com/anthropics/skills/issues/228) 强烈要求组织内 Skill 共享库，替代 Slack 手传 .skill 文件。
- **Skill 触发与评测可靠性**：[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352) 揭示 skill-creator 评测框架系统性失效（触发率恒为 0%），严重影响 Skill 迭代效率。
- **上下文经济性**：[#1487](https://github.com/anthropics/skills/issues/1487) 报告 claude-api skill 单次注入 ~156k token 击穿上下文窗口，反映对渐进式加载（lazy loading）的强烈需求。
- **Agent 记忆与推理质量**：[#1329](https://github.com/anthropics/skills/issues/1329) 提议 compact-memory 符号化压缩 agent 状态；[#1385](https://github.com/anthropics/skills/issues/1385) 提出三阶段推理质量门禁流水线。
- **治理与安全类 Skill**：[#412](https://github.com/anthropics/skills/issues/412) 提议 agent-governance（策略执行、威胁检测、审计链）。

## 3. 高潜力待合并 Skills（活跃但未合并）

- [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator evals 修复 —— 修复的是官方工具链核心 bug，落地价值最高
- [#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder mcp>=2 适配 —— 阻塞 MCP 新版本用户，修复紧迫
- [#2019](https://github.com/anthropics/skills/pull/2019) xlsx 外部链接误报修复 —— 有明确 Issue（#2013）对应，闭环概率高
- [#1997](https://github.com/anthropics/skills/pull/1997) YAML frontmatter 解析修复 —— 作者 BichengWang 同时报出 docx 相关 bug（#2018），是活跃贡献者
- [#2108](https://github.com/anthropics/skills/pull/2108) 文档 Skill 快照状态说明 —— 澄清同步机制，低风险易合并
- gerardrecinto 系列（[#1975](https://github.com/anthropics/skills/pull/1975) / [#1976](https://github.com/anthropics/skills/pull/1976) / [#1977](https://github.com/anthropics/skills/pull/1977)）—— 小而美的精准 bug 修复集，合并阻力最小

## 4. Skills 生态洞察（一句话）

**社区最集中的诉求已从“写更多 Skill”转向“可信地分发与可靠地运行 Skill”——即安全治理（命名空间、命令注入）、组织级共享、评测准确性（触发率失真）与上下文效率，这是 Skills 生态从数量扩张走向质量治理的转折信号。**

---

# Claude Code 社区动态日报
**日期：2026-12-05 | 数据来源：github.com/anthropics/claude-code**

---

## 1. 今日速览

Claude Code 发布 v2.1.337，改进 mods 面板 UI 体验并新增终端内 `/plugin install` 直接安装 Git 插件的能力。社区讨论热度最高的仍是账号体系（Passkey 登录、多账号切换）与 Windows 平台的内核资源泄漏问题。今日新增一条回归报告指向 2.1.334 引入的 artifact 唤醒失效，值得升级用户留意。

---

## 2. 版本发布

### v2.1.337
- Mods 面板增加 `overflowY="scroll"` 滚动支持、`ui.key` 解绑 chords、运行中 `Progress` 显示 spinner、Markdown 中文件路径可点击
- 新增 `/plugin install <git address>`：终端中可直接输入或粘贴 `git@`、`https://` 或 `owner/repo` 地址安装插件

---

## 3. 社区热点 Issues（精选 10 条）

| # | 主题 | 为什么值得关注 |
|---|------|----------------|
| [#84862](https://github.com/anthropics/claude-code/issues/84862) | Passkey (WebAuthn) 全平台登录 | 253 👍 / 57 评论，社区呼声最高的功能请求，涉及所有客户端的认证体验 |
| [#96870](https://github.com/anthropics/claude-code/issues/96870) | Windows MSIX 内核非分页池泄漏 | has repro，与 bindflt.sys 的 junction 处理 bug 相关，属系统级资源泄漏，长期运行影响显著 |
| [#89785](https://github.com/anthropics/claude-code/issues/89785) | 多账号支持与切换 | 15 评论 / 19 👍，与 #102392 共同构成多账号痛点生态 |
| [#54186](https://github.com/anthropics/claude-code/issues/54186) | VS Code 重启后本地会话历史丢失 | 自 4 月持续未修复的老 bug，19 👍，涉及数据可靠性 |
| [#111239](https://github.com/anthropics/claude-code/issues/111239) | Desktop Activity 面板无法固定 | 标记 regression、15 👍，11 月新近引入的桌面端回归 |
| [#20536](https://github.com/anthropics/claude-code/issues/20536) | VS Code 扩展中 bypassPermissions 不生效 | 今日关闭，属权限/安全类高频问题，11 评论 / 21 👍，关闭后可观察后续版本是否彻底解决 |
| [#82886](https://github.com/anthropics/claude-code/issues/82886) | fullscreen TUI 破坏鼠标文本选择 | Windows Terminal 下的渲染与交互冲突，影响日常操作 |
| [#113677](https://github.com/anthropics/claude-code/issues/113677) | 2.1.334 回归：artifact 唤醒失效 | 明确的版本回归点（watch 返回 not_armed / no_address），升级用户需注意 |
| [#113251](https://github.com/anthropics/claude-code/issues/113251) | Chrome 集成 OAuth scope 卡死 | 重登也无法恢复，Claude in Chrome 相关问题本周持续发酵 |
| [#114125](https://github.com/anthropics/claude-code/issues/114125) | --resume 隐式 fork 产生新会话 ID | 今日新报，涉及会话数据模型，对依赖 session ID 做自动化/审计的用户有直接影响 |

---

## 4. 重要 PR 进展

过去 24 小时仅 1 条 PR 更新：

- [#80195](https://github.com/anthropics/claude-code/pull/80195) — 由 EMP_Agent 自主贡献的 PR，声称修复“Max 订阅秒触用量上限”问题。此仓库 PR 流量极低（社区贡献主要通过 issue 反馈），该 PR 自 7 月挂起至今，合并可能性低。

> 注：本仓库 issue 量大但 PR 稀少，修复节奏主要通过 release 体现。

---

## 5. 功能需求趋势

从今日活跃 issue 提炼出社区最关注的方向：

1. **账号与认证体系**：Passkey 登录（#84862）、多账号切换（#89785）、跨账号 Projects 同步（#102392）——需求量最大且持续升温
2. **桌面端（Desktop/Code tab）体验**：面板固定、任务 chips 折叠（#99530）、后台任务归属混乱（#113989）、Windows 下的各类兼容性 bug，桌面端已超过 CLI 成为问题主战场
3. **权限与自动化流程**：bypassPermissions 修复（#20536）、受信嵌套会话免确认（#105099）、Chrome 扩展权限弹窗频率（#101654）——无人值守场景的诉求强烈
4. **会话与状态管理**：resume 隐式 fork（#114125）、会话历史持久化（#54186）、模型选择会话级默认（#110992）
5. **插件生态**：`/plugin install` 已在 v2.1.337 落地，插件面板的命名与关闭交互（#112943）已在跟进
6. **非主流平台支持**：Linux ppc64 大端打包请求（#113919）、WSL 环境的长期问题（#89223）

---

## 6. 开发者关注点

- **Windows 问题是重灾区**：内核池泄漏（#96870）、孤儿 find.exe 进程（#91523）、TUI 鼠标选择（#82886）、Cowork egress 403（#93677），多与 MSIX/Git Bash/系统驱动交互相关
- **回归回归频发**：#111239（面板固定）、#113677（artifact 唤醒）、#94536（桌面回复弹窗），近期快速迭代引入的副作用值得测试关注
- **无人值守工作流是核心痛点**：开发者希望 Claude Code 长时间自主运行——语音通知阻塞（#108145）、免确认嵌套会话（#105099）、Remote Control 空闲归档（#100743）均指向这一场景
- **升级版本需谨慎**：2.1.334 引入的 artifact 唤醒回归提示生产环境用户应在升级前验证自动化链路

---

*数据截至 2026-12-05，统计口径为过去 24 小时内活跃的 releases / issues / PRs。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-12-05

## 一、今日速览

Codex CLI 团队今日密集合入约 20 个功能与修复 PR，重点覆盖 TUI 状态展示、Web 搜索后端选择、Skill 目录精简及 Windows 兼容性优化；同时连续发布了 0.176.0-alpha.2 至 alpha.13 共 9 个 alpha 版本，节奏极快。社区方面，Windows 桌面端稳定性问题（连接失败、沙箱日志会话泄漏）持续发酵，子代理（subagent）大量消耗额度的问题成为新焦点。

## 二、版本发布

过去 24 小时发布 **9 个 alpha 版本**（0.176.0-alpha.2 ~ alpha.13），处于高频迭代通道，无正式 changelog。建议关注后续 alpha → stable 的功能聚合公告。

## 三、社区热点 Issues

1. **[#62722](https://github.com/openai/codex/issues/62722) Windows 快速重启失败：Connection for host ID local not found**（38 评论 / 👍10）— Windows 桌面端高频启动问题，Pro 用户受影响，同类问题 #64186 也在持续出现，是当前最高热度 issue。
2. **[#62975](https://github.com/openai/codex/issues/62975) Windows Work 版权限选择器消失，会话受限**（37 评论 / 👍15）— Work 环境强制 Cloud/TPP 沙箱且无本地选项，企业用户体验受阻。
3. **[#29922](https://github.com/openai/codex/issues/29922) 功能建议：agent 可调用的 `monitor` 工具**（26 评论 / 👍12）— 让 Codex 在日志/文件/CI 事件时被唤醒而非轮询，是呼声很高的架构级增强，长期占据热度榜。
4. **[#34061](https://github.com/openai/codex/issues/34061) 子代理导致磁盘用量爆炸**（25 评论）— macOS 上的性能痛点，涉及会话与性能设计。
5. **[#35940](https://github.com/openai/codex/issues/35940) Windows 沙箱每次调用泄漏一个登录会话（lsass 持续增长）**（23 评论）— 严重的系统级资源泄漏，需重启解决。
6. **[#64133](https://github.com/openai/codex/issues/64133) Plus 五小时额度重置后 25 分钟耗尽**（3 评论）— 大量继承的子代理上下文重复编排导致额度异常消耗，与 #65766（4 分钟耗尽）构成一类新问题，值得 Plus 用户警惕。
7. **[#62442](https://github.com/openai/codex/issues/62442) GPT-6.2 Astra 未出现在桌面用量明细中**（17 评论）— 额度透明度问题，模型覆盖不全。
8. **[#48894](https://github.com/openai/codex/issues/48894) 登录失败：workspace routing discovery 超时**（11 评论 / 👍12）— Ubuntu 上的连接性回归，影响跨平台可用性。
9. **[#59686](https://github.com/openai/codex/issues/59686) MCP 一次性 Guardian 审批后 UNKNOWN 状态不可调和**（17 评论）— 安全审批流与 MCP 调用结果对账逻辑的深层设计问题。
10. **[#57410](https://github.com/openai/codex/issues/57410) [已关闭] Dots 浏览器全站返回 Forbidden**（3 评论）— 今日关闭，说明云浏览器权限问题已有处理进展。

## 四、重要 PR 进展

1. **[#65816](https://github.com/openai/codex/pull/65816)** TUI 状态栏显示已暂存的 Cloud 模型选择 — 修复模型切换后状态栏显示旧模型的问题。
2. **[#65815](https://github.com/openai/codex/pull/65815)** app-server 客户端可按线程选择 Web 搜索后端（Search MCP vs 原生搜索），新增实验参数 `useSearchMcp`。
3. **[#65814](https://github.com/openai/codex/pull/65814)** `UserPromptSubmit` 钩子放行 prompt 时也能上报消息 — 补齐 hook 双向反馈能力。
4. **[#65812](https://github.com/openai/codex/pull/65812)** 默认从模型可见的 Skill 目录中省略描述 — 上下文预算优化，`omit_skill_descriptions` 转为稳定。
5. **[#65810](https://github.com/openai/codex/pull/65810)** 托管网关注册下允许审批的推理提供商 — 企业策略与多推理源并存的关键能力。
6. **[#65807](https://github.com/openai/codex/pull/65807)** 生命周期事件与历史中保留客户端 turn ID — 改善崩溃恢复后的请求匹配。
7. **[#65798](https://github.com/openai/codex/pull/65798)** Apps MCP 目录支持宿主侧持久化 — 连接初始化期间即可广播缓存工具。
8. **[#65786](https://github.com/openai/codex/pull/65786)** Windows 插件 checkout 支持 Git 长路径 — 修复 `CODEX_HOME` 下嵌套路径超过 `MAX_PATH` 导致的失败，直接惠及 Windows 用户。
9. **[#65791](https://github.com/openai/codex/pull/65791) / [#65788](https://github.com/openai/codex/pull/65788)** Skill 路径压缩与托管插件可读名称 — 一组持续降低 prompt 中 Skill 目录开销的优化。
10. **[#65797](https://github.com/openai/codex/pull/65797) / [#65777](https://github.com/openai/codex/pull/65777)** Guardian 相关：用户报告附带 Guardian 消息板快照、修复坏模型回复后 housekeeper 路由中断 — 审计与稳定性双向增强。

## 五、功能需求趋势

- **额度透明度与子代理成本控制**：#64133、#65766、#62442、#56899 集中反映额度消耗明细、子代理模型选择失控、用量预估缺失，是近期最密集的需求方向。
- **后台事件驱动的 agent 能力**：#29922 的 `monitor` 工具持续获得关注，社区期待从“轮询式”走向“事件唤醒式”。
- **Skill 系统打磨**：#63957 希望桌面端斜杠菜单展示项目 Skill；PR 侧也在持续优化 Skill 目录的 token 开销。
- **MCP/Guardian 安全流完善**：#59686 等提出审批状态机与 MCP 调用结果的对账需求。
- **企业/Work 场景可用性**：沙箱策略（#62975、#51579）、网关多推理提供商（PR #65810）等 Work 环境议题活跃。

## 六、开发者关注点

1. **Windows 平台是问题重灾区**：热门 issue 中过半涉及 Windows——连接失败、沙箱会话泄漏（#35940）、PATH 膨胀（#64662）、MSBuild 并行构建静默失败（#60794）。团队已有针对性 PR（长路径支持等），但系统性稳定性仍待验证。
2. **额度消耗不可控的焦虑**：子代理自动以 HIGH 推理档位运行、大上下文继承，导致额度分钟级耗尽，用户对“模型/成本不匹配警告”（#56899）有明确诉求。
3. **资源占用问题长期未解**：磁盘占用（#34061）和系统会话泄漏（#35940）均为 7 月提交的老 issue，至今仍高热度。
4. **可观测性与可调试性**：PR 侧在补齐 turn ID 保留、Guardian 消息板导出等诊断能力，与社区对“静默失败”（如 #60794）的不满形成呼应。

---
*数据截至 2026-12-05，来源：github.com/openai/codex。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-05 | 数据来源：google-gemini/gemini-cli**

---

## 一、今日速览

今日发布 **v0.73.0-nightly** 版本，核心变化在于 Docker 架构重构：改为基于 Node 22 的多阶段构建并直接打包发布版 CLI。社区讨论焦点集中在**子代理（Subagent）可靠性**上——`codebase_investigator` 虚假上报成功、Generalist 代理挂起等多个 P1 级问题今日均有活跃更新。PR 方面，依赖批量更新（含 zod 大版本升级）和多个社区贡献的修复值得关注。

---

## 二、版本发布

### v0.73.0-nightly.20261205.g8ba1fdb29
- **Docker 架构重构**：采用干净的多阶段 Node 22 运行时，直接打包发布版 CLI（[#30601](https://github.com/google-gemini/gemini-cli/pull/30601)，by @DavidAPierce）
- **依赖与沙箱运行时锁定版本更新**（[#30594](https://github.com/google-gemini/gemini-cli/pull/30594)）

> 简评：Docker 镜像从“安装 workspace tarball + 完整 node_modules”切换为 esbuild 自包含 bundle，镜像体积与构建速度应显著改善。

---

## 三、社区热点 Issues

| # | Issue | 优先级 | 看点 |
|---|-------|--------|------|
| 1 | [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) Subagent 达到 MAX_TURNS 后虚报 GOAL 成功 | P1 | 14 条评论，今日最热。子代理被截断却上报“成功”，掩盖真实中断，直接影响结果可信度 |
| 2 | [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) Generalist 代理永久挂起 | P1 | 8 👍。简单如创建文件夹的操作也会挂起一小时，用户只能手动禁止子代理委派 |
| 3 | [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) 零依赖 OS 沙箱 + bash 后置意图路由 | P2 | 前瞻性设计：Gemini 3 原生擅长链式 POSIX 工具，需在安全与 UX 间找到放行方案 |
| 4 | [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) 模型几乎不主动使用 skills 和子代理 | P2 | 用户普遍痛点：自定义 gradle/git skills 只在被显式要求时才使用 |
| 5 | [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) AST 感知的文件读取/搜索/代码库映射评估 | P2 | EPIC 级调研：AST 工具可一次调用精确读取方法边界，减少 token 噪声 |
| 6 | [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) Browser Agent 忽略 settings.json 覆盖 | P2 | AgentRegistry 正确读取合并了配置但未被生效，典型配置链路断点 |
| 7 | [#22186](https://github.com/google-gemini/gemini-cli/issues/22186) get-shit-done output hook 导致崩溃 | P1 | 社区流行的 output hook 在输出用户摘要时反复触发崩溃 |
| 8 | [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) browser 子代理在 Wayland 下失败 | P1 | Linux 桌面（Wayland）用户被排除在 browser agent 之外 |
| 9 | [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) 工具数 >128 时触发 400 错误 | P2 | 大量自定义工具场景下的硬上限问题，需智能工具范围裁剪 |
| 10 | [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) symlink 的 agent 定义文件不被识别 | P2 | 影响用 dotfiles 管理配置的用户，属低成本可修复问题 |

**其他动态**：[#21763](https://github.com/google-gemini/gemini-cli/issues/21763)（`/bug` 报告缺失子代理上下文）、[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)（模型在随机目录散落临时脚本）今日也有更新。

---

## 四、重要 PR 进展

1. **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516)** WSL2 图片粘贴修复（P2, help wanted）
   修复 WSLg 环境下 `Alt+V` 剪贴板检测失败 + BMP 回退，Windows 11 WSL 用户刚需。

2. **[#30535](https://github.com/google-gemini/gemini-cli/pull/30535)** 非交互模式支持 `/skill-name`（P2）
   补齐 skill 激活在非交互/管道模式的缺口，是 skill 体系完善的重要一环。

3. **[#30491](https://github.com/google-gemini/gemini-cli/pull/30491)** Hooks 输入加入 `tool_call_id`（P3）
   BeforeTool/AfterTool hook 可按 id 配对前后事件，替代不可靠的“名称+参数+顺序”推断。

4. **[#30489](https://github.com/google-gemini/gemini-cli/pull/30489)** write_file diff 计算规范化 CRLF
   修复 Windows 换行符导致 diff/diffStat 误报，与 edit.ts 行为对齐。

5. **[#30609](https://github.com/google-gemini/gemini-cli/pull/30609)** 会话删除错误传播修复
   EACCES/EPERM 等非 ENOENT 错误此前被吞掉，导致删除“假成功”。

6. **[#30608](https://github.com/google-gemini/gemini-cli/pull/30608)** 不可信命令标记误报修复
   `/dev/null`、只读系统二进制等良性场景不再触发 "Untrusted Command Flags" 告警。

7. **[#30496](https://github.com/google-gemini/gemini-cli/pull/30496)** checkpoint 恢复失败时保留历史
   恢复失败不再清空 UI/模型历史，也不会重放 checkpoint 的工具调用。

8. **[#30629](https://github.com/google-gemini/gemini-cli/pull/30629)** 沙箱镜像生命周期标记（size/l）
   发布新镜像时自动给旧 digest 打 `update-available` 标签，便于镜像治理。

9. **[#30359](https://github.com/google-gemni/gemini-cli/pull/30359) / [#30626](https://github.com/google-gemini/gemini-cli/pull/30626)** zod 3→4 大版本升级
   注意：zod v4.6.6 源仓库曾遭恶意提交，升级时供应链安全需留意。

10. **[#30526](https://github.com/google-gemini/gemini-cli/pull/30526)** npm 12 兼容修复
    `@google/*` 解析源与 Wombat registry 不一致导致 `npm ci` 失败（EALLOWREMOTE），设置 `allow-remote=root` 解决。

---

## 五、功能需求趋势

从今日活跃的 50 条 Issues 中可提炼出以下方向：

1. **子代理（Subagent）可靠性** —— 绝对主战场：虚假成功上报、挂起、委派不足、上下文缺失、symlink 识别失败、不可后台化（Ctrl+B）等十余条 issue 聚焦于此，`workstream-rollup` 标签显示这是官方内部工作流重点。
2. **AST 感知的代码工具链**（#22745/#22746/#22747）—— 评估 tilth、glyph、ast-grep 等工具，目标是降低 token 消耗并提升读取/搜索精度。
3. **Browser Agent 健壮性**（#22232/#22267/#21983）—— 会话接管、锁恢复、配置覆盖、Wayland 支持均是缺口。
4. **安全与破坏性行为防护**（#22672/#19873）—— 阻止 `git reset --force` 类危险操作，同时探索放宽 bash 能力的沙箱方案。
5. **上下文效率优化**（#19561/#18836）—— 从 36.6k tokens/turn 的基线出发，推动"外科手术式读取”和文件化任务追踪以对抗 context rot。

---

## 六、开发者关注点

- **子代理结果不可信**是当前最尖锐的痛点：用户无法依赖子代理的 success/GOAL 报告，且挂起问题需要人工干预，严重影响自动化工作流。
- **配置覆盖链路脆弱**：settings.json 的 `maxTurns` 等覆盖项在 Browser Agent 中被静默忽略，提示配置系统存在多个“读取了但未生效”的断点。
- **跨平台体验差异**：Wayland、WSL2 等环境反复出现兼容性问题，非主流平台用户依赖社区 PR 补齐。
- **诊断能力不足**：`/bug` 报告不含子代理上下文、subagent 轨迹无法通过 `/chat share` 查看，排障时缺少关键信息。
- **token 成本敏感**：单轮 36.6k 的上下文基线和大文件"firehose"式读取持续被诟病，社区在推动更精细的读取策略。

---
*本报告基于 GitHub 公开数据自动汇总，如需原始详情请点击各条目链接。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-05 | 数据来源：github.com/github/copilot-cli**

---

## 1. 今日速览

过去 24 小时，Copilot CLI 连续发布 **v1.0.121 / v1.0.122-0 / v1.0.122-1** 三个版本，重点强化组织级沙箱管控、MCP 跨工作区复用与 Browser Use 升级。Issue 活跃度较高（46 条更新），社区聚焦 **企业安全环境兼容性（PowerShell ConstrainedLanguage）、OTel 可观测性缺口、会话管理** 三大主题，多起企业场景阻断性 bug 被上报。

---

## 2. 版本发布

**v1.0.122-1**
- 新增：组织可设定“仅在强制沙箱执行时允许 allow-all 模式”，外部工具保持独立授权 —— 面向企业安全管控的收紧选项。

**v1.0.122-0**
- 新增：MCP 配置中设置 `workspaceIndependent: true`，本地 MCP 服务器工具可跨工作区更快复用。
- 改进：`COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES` 支持本地 OTel 导出按大小滚动（存档不自动删除）。

**v1.0.121**（2026-12-04）
- 新增 `transparentBackground` 设置，使用 GitHub 主题时保留终端背景与透明度。
- 支持从 HTTPS ZIP 安装 marketplace 插件，可选 SHA-256 校验。
- 显示此前失败的后续问题。

---

## 3. 社区热点 Issues（Top 10）

| # | Issue | 要点 |
|---|---|---|
| 1 | [#92](https://github.com/github/copilot-cli/issues/92) `/ask mode` | 长期热门需求（👍10，评论 9）：希望增加“仅问答、不改代码不跑命令”模式，反映用户对 agent 行为精细分级的强烈诉求。 |
| 2 | [#5440](https://github.com/github/copilot-cli/issues/5440) Agent Plugins 1.0 指令文件被静默忽略 | Plugin 打包场景下 `.instructions.md` 与 `applyTo` frontmatter 失效，直接影响插件生态可移植性。 |
| 3 | [#5679](https://github.com/github/copilot-cli/issues/5679) PowerShell ConstrainedLanguage 致每条命令假报错 | 企业 WDAC/AppLocker 环境下 wrapper 调用 .NET 非核心类型，命令成功却返回 exitCode=1；与 [#4683](https://github.com/github/copilot-cli/issues/4683)（5 评论）同源，企业 Windows 适配是明显短板。 |
| 4 | [#5675](https://github.com/github/copilot-cli/issues/5675) 大工具目录下 auto-compaction 反复抖动 | 1.0.86→1.0.108 回归：静态上下文（系统提示+数百工具定义）逼近阈值导致压缩风暴，SDK 嵌入方受影响严重。 |
| 5 | [#5611](https://github.com/github/copilot-cli/issues/5611) macOS 上 Microsoft Entra 登录窗口无法键入/粘贴 | v1.0.117 认证阻断性问题，企业 SSO 用户被完全挡在门外。 |
| 6 | [#4378](https://github.com/github/copilot-cli/issues/4378) GHEC 数据驻留实例 MCP 注册表 401/403 | 企业云 agent 静默丢弃所有用户自配 MCP 服务器，仅剩平台默认。 |
| 7 | [#5673](https://github.com/github/copilot-cli/issues/5673) 模型退役后会话永久卡死 | model_switch 压缩仍跑在已退役模型上，返回 400。已关闭（或已修复/有结论）。 |
| 8 | [#4468](https://github.com/github/copilot-cli/issues/4468) `--server --stdio` 扩展宿主进程泄漏 | 每会话泄漏 4 个进程直至服务器退出，Windows 桌面端长期宿主场景的资源隐患。 |
| 9 | [#5650](https://github.com/github/copilot-cli/issues/5650) OTel AI 单位统计漏算 subagent | 官方文档推荐的 AI credits 度量方式实际会少算，影响企业成本核算。 |
| 10 | [#3518](https://github.com/github/copilot-cli/issues/3518) 归档会话无法恢复（👍12） | 误归档长生命周期 orchestrator 会话后无法找回，会话数据不可逆。 |

---

## 4. 重要 PR 进展

过去 24 小时仅 1 条 PR 更新：

- [#5680](https://github.com/github/copilot-cli/pull/5680)（已关闭）**build(deps): 容器 debian 基础镜像升级**（a72b443 → 8aa5a7b，trixie-slim），由 dependabot 自动提交的常规依赖维护，无功能性变更。

> 本期 PR 通道安静，主线功能迭代主要体现在 Release 节奏中（三日三版）。

---

## 5. 功能需求趋势

1. **会话生命周期管理**：恢复归档会话（#3518）、resume/suspend 工具（#5549）、worktree 会话恢复（#5683）、循环/定时任务（#2129）——用户正在把 Copilot CLI 当长驻 orchestrator 用。
2. **可观测性与供应链透明**：OTel 相关密集提案（#5658 插件溯源、#5659 MCP 传输细节、#5650 计量准确性），企业侧对审计与成本追踪需求上升。
3. **交互模式分级**：`/ask` 只读模式（#92）、`askUser` 开关（#4260）、思考块自动折叠（#5531）、`/clear` 保留 in-session 模型/MCP 选择（#5629）。
4. **企业受管环境兼容**：ConstrainedLanguage、GHEC 数据驻留、组织级沙箱策略——与本期 Release 的企业管控方向高度呼应。
5. **插件生态成熟度**：Agent Plugins 1.0 格式兼容性（#5440）、ZIP 插件分发（已在 v1.0.121 落地）。

---

## 6. 开发者关注点（痛点总结）

- **企业 Windows 环境是重灾区**：ConstrainedLanguage 假报错（#5679/#4683）+ 进程泄漏（#4468），受管环境基本不可用。
- **上下文预算压力**：大工具目录触发压缩抖动（#5675），模型退役后的压缩死锁（#5673），暴露上下文管理对规模化部署的欠考虑。
- **静默失败缺少诊断信息**：MCP 服务器静默丢弃（#4378）、插件文件静默忽略（#5440），用户难以定位根因。
- **认证与多环境体验**：Entra 登录窗口键盘失效（#5611）、远程会话切换挂起（#5577）。
- **配置作用域粒度不足**：设置全局 vs 会话级二选一（#5629、#4260），多进程并行用户诉求强烈。

---

*本报告基于 24 小时内 GitHub 公开数据自动汇总，链接均指向对应 Issue/PR 原文。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-05

## 1. 今日速览

今日 OpenCode 发布 **v2.4.5**，核心改进是 MCP 服务器的断线容错能力。Issue 区最受关注的仍是免费层限制问题（#59387 已积累 440 条评论），同时涌现多个 v2 新 Bug（TUI 撤销粘贴剪贴板、Web UI 快捷键冲突等）。PR 方面，Code Mode 的 Tear 模型测试与修复系列（#68400–#68402）密集合并，TUI 插件 API 和 Antigravity ACP 后端等新功能也在推进。

---

## 2. 版本发布

### v2.4.5（2026-12-04）
- **MCP 服务器断线存活**：MCP 服务器掉线后其工具仍保持可用，下次调用时自动重连；新会话直接使用已保存的工具列表启动，无需等待连接建立（[#67926](https://github.com/anomalyco/opencode/pull/67926)）

---

## 3. 社区热点 Issues

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#59387](https://github.com/anomalyco/opencode/issues/59387) 免费层问题汇总帖（440 评论） | 官方指定的免费层问题主贴，涵盖额度重置失败、订阅提示误报等，是社区情绪的集中宣泄口，持续活跃一个多月 |
| 2 | [#51209](https://github.com/anomalyco/opencode/issues/51209) 向插件开放 V2 TUI Composer（16 评论） | V1 的 `appendPrompt` 能力在 V2 缺失，插件生态迁移的关键阻塞点，已有对应 PR #68393 推进 |
| 3 | [#68312](https://github.com/anomalyco/opencode/issues/68312) 撤回提示自动粘贴剪贴板内容 | 新近报告的 TUI Bug，涉及数据安全风险（剪贴板中的敏感内容可能被意外注入会话） |
| 4 | [#68237](https://github.com/anomalyco/opencode/issues/68237) Caps Lock 开启时 Ctrl+key 误触发 Ctrl+Shift 快捷键 | Web UI 键盘处理缺陷，影响所有 Caps Lock 用户的日常操作 |
| 5 | [#48991](https://github.com/anomalyco/opencode/issues/48991) 模型瞬态错误/超时的可配置回退（👍4） | 长期需求，历经两次 Issue/PR 轮回，涉及生产环境可靠性核心场景 |
| 6 | [#62554](https://github.com/anomalyco/opencode/issues/62554) 一次性提示破坏缓存前缀 | 影响成本——keep-alive、compaction 等提示抢占缓存断点，导致前缀缓存失效、费用上升，已有 PR #68391 修复 |
| 7 | [#68181](https://github.com/anomalyco/opencode/issues/68181) 自动压缩切换会话模型到免费模型 | compaction 在免费层用 `opencode/big-pickle` 写摘要后会话模型被永久切换，与 #59387 的免费层信任问题相呼应 |
| 8 | [#41722](https://github.com/anomalyco/opencode/issues/41722) AVIF 图片附件被静默丢弃 | 多模态支持盲区：`to-llm-message.ts` 白名单不含 AVIF，用户无任何警告 |
| 9 | [#50476](https://github.com/anomalyco/opencode/issues/50476) 浏览器工具不遵守服务器代理设置 | 企业网络环境的关键缺陷，浏览器隧道是唯一绕过代理配置的出站路径 |
| 10 | [#54401](https://github.com/anomalyco/opencode/issues/54401) 会话标题请求无输出上限，本地思考模型失控 | 标题生成缺少 `max_completion_tokens`，本地模型进入无限推理循环，浪费算力 |

---

## 4. 重要 PR 进展

| # | PR | 内容 |
|---|-----|------|
| 1 | [#68400](https://github.com/anomalyco/opencode/pull/68400) Code Mode 修复三连击（已合并） | 修复 handoff 拒绝、失败 handoff 结算、取消任务清理——Tear 模型测试发现的三大 Bug |
| 2 | [#68401](https://github.com/anomalyco/opencode/pull/68401) Code Mode 运行时修复（已合并） | 取消 agent 脚本轮询、收紧 fetch 响应追踪、停止唤醒已死 worker |
| 3 | [#68406](https://github.com/anomalyco/opencode/pull/68406) 新增 Antigravity ACP turn 后端 | 通过用户本地安装的 `agy acp` 代理路由交互式会话，扩展 provider 生态 |
| 4 | [#68391](https://github.com/anomalyco/opencode/pull/68391) Hook 追加消息移出缓存前缀 | 修复 #62554，插件在 context hook 中追加的消息不再破坏缓存，直接降低 API 成本 |
| 5 | [#68393](https://github.com/anomalyco/opencode/pull/68393) TUI 插件插入提示文本 | 新增实验性 `ui.prompt.text()`/`insert()`/`focus()` API，补齐 V2 插件能力缺口 |
| 6 | [#68397](https://github.com/anomalyco/opencode/pull/68397) 重放时规范化工具 PDF 媒体 | 与 #68361 配合，修复已有会话中 text-only 模型收到 PDF 媒体的问题 |
| 7 | [#66377](https://github.com/anomalyco/opencode/pull/66377) Chat 重放保留 hosted 工具历史 | 修复 Chat Completions 拒绝含 provider 执行工具结果的助手历史问题 |
| 8 | [#68407](https://github.com/anomalyco/opencode/pull/68407) 过期配置保存不应用到 UI（已合并） | 修复 #68403：主题预览在用户最终选择后又被旧队列覆盖的“回放”问题，与 #68405 并行修复 |
| 9 | [#68395](https://github.com/anomalyco/opencode/pull/68395) 隐藏提示快捷键提示（已合并） | 新增 `prompt.hints` 设置，解决长期被要求隐藏 `tab agents`/`ctrl+p commands` 的诉求 |
| 10 | [#67909](https://github.com/anomalyco/opencode/pull/67909) 粘贴附件存入 blob store | 粘贴/上传的附件变为真实文件，agent 工具可直接打开，与生成视频共用同一存储 API |

---

## 5. 功能需求趋势

1. **插件/扩展 API 完整性**：TUI Composer 插件化（#51209）、插件文本插入（#68393）——V1→V2 迁移中被削弱的插件能力是社区最迫切的回归需求。
2. **成本与缓存优化**：缓存断点保护（#62554、#68391）、标题请求限流（#54401）——用户对 token 成本敏感度明显上升。
3. **可配置的模型回退与稳定性**：瞬态错误回退（#48991）、模型意外切换（#68314、#68181）——长时间无人值守运行的可靠性需求集中出现。
4. **多模态健壮性**：AVIF 丢弃（#41722）、大写 MIME 误判（#68349）、非视觉模型收到图片导致会话卡死（#68346）——图片处理边界情况密集暴露。
5. **代理/企业网络支持**：浏览器工具代理配置（#50476）、ACP 长命令流式（#53914）。
6. **本地化质量**：中文机器翻译错误（#51868，如“壳牌/出口”）对应修复 PR #66374 已在推进。

---

## 6. 开发者关注点

- **免费层信任危机持续发酵**：#59387 一枝独秀的 440 条评论，加上压缩静默切换免费模型（#68181）、模型自行切换到免费档（#68314），用户对“被悄悄降级”高度敏感。
- **TUI/Web 双端体验不一致**：diagnostics 在 TUI 显示但 Web 丢失（#57180）、插件工具调用 Web 无法展开（#55961）——V2 重写后两个 UI 表面的功能对齐是长期债务。
- **自动化/长时运行场景可靠性**：Code Mode 相关修复（#68400–#68402）密集合并，显示核心团队正在集中攻坚无人值守执行链路的稳定性。
- **键盘/输入边界情况**：Caps Lock 快捷键冲突（#68237）、撤销粘贴剪贴板（#68312）——桌面端输入处理的细节问题影响日常体验。
- **性能**：并行会话下每个服务器事件遍历整个目录存储（#54295）、RPC 事件订阅溢出（#68023），多会话工作流下仍有优化空间。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-05

## 1. 今日速览

Qwen Code 发布 **v0.29.4-nightly.20261204**，主要包含 Rust session scanner 设计文档标记为已实现及 managed-agent 激活修复。社区讨论仍高度集中在 **CI 基础设施稳定性**上——Managed Agent gate、E2E Tests 等持续失败占据了 Issues 榜前列；同时 WebShell 交互体验（Split View、复制菜单、语音触发器）成为 PR 贡献最活跃的领域。

---

## 2. 版本发布

**v0.29.4-nightly.20261204.dc0f3308**（2026-12-04）
- docs(design): 将 Rust session scanner 设计标记为已实现（#19117，@wenshao）
- fix(managed-agent): 修复激活相关行为

---

## 3. 社区热点 Issues

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#18342](https://github.com/QwenLM/qwen-code/issues/18342) E2E Tests CI 失败（OPEN） | 最新失败（2026-12-05），229 条评论，被标记为 "Provisional"，可能随新推送自愈，但反映出 main 分支 CI 持续不稳定 |
| 2 | [#18258](https://github.com/QwenLM/qwen-code/issues/18258) Managed Agent gate 失败：MySQL 故障门测试（OPEN） | 167 条评论，涉及进程崩溃“不重复不伪造”数据完整性门禁，是托管 Agent 可靠性的核心保障 |
| 3 | [#19192](https://github.com/QwenLM/qwen-code/issues/19192) WebShell 审批先于工具结果到达时误标失败（OPEN，P1） | 真实用户可见 UI Bug：审批事件与工具结果时序竞态导致卡片永久显示“Execution failed” |
| 4 | [#19131](https://github.com/QwenLM/qwen-code/issues/19131) 全仓库 `pull_request_target` workflow 启动即失败（已关闭，P1） | 曾阻塞所有自动审查/审批数小时，由 @wenshao 报告，对自动化协作链路影响极大 |
| 5 | [#18724](https://github.com/QwenLM/qwen-code/issues/18724) 请求维护者审查 PR #15924（OPEN，P2） | 社区贡献者的 review 升级请求：opt-in 稳定提取窗口（前缀复用，+2072 行），可合并但缺乏维护者 triage |
| 6 | [#16332](https://github.com/QwenLM/qwen-code/issues/16332) OCI Generative AI provider preset（OPEN，P3） | 8 条讨论，新云厂商接入需求，等待维护者按 Tier 1 流程确认是否接受 |
| 7 | [#18252](https://github.com/QwenLM/qwen-code/issues/18252) E2E Tests: cron tools 默认注册测试失败（已关闭） | 103 条评论，跨 73+ 测试用例的批量失败，典型 flaky 噪音源 |
| 8 | [#19211](https://github.com/QwenLM/qwen-code/issues/19211) overload copy guard 扩展延后跟进（OPEN） | 今日新建，记录 PR #19134 五轮修复后的收敛决策，体现仓库的审查轮次治理规则 |
| 9 | [#14724](https://github.com/QwenLM/qwen-code/issues/14724) Managed Agent gate 长期失败（CLOSED） | 546 条评论的历史 CI 巨型议题，今日关闭，标志一段长期不稳定期的结束 |
| 10 | [#18287](https://github.com/QwenLM/qwen-code/issues/18287) SDK Java fault gates 失败（OPEN） | 15 条评论，与 #18258 同源的进程崩溃门测试在另一 workflow 复现，提示系统性问题 |

---

## 4. 重要 PR 进展

| PR | 内容 | 价值 |
|---|------|------|
| [#19134](https://github.com/QwenLM/qwen-code/pull/19134) | fix(web-shell): 隔离阿拉伯语阈值、仲裁慢路由表 | 关闭 7 项非阻塞审查延后项，i18n 阈值判定 + 性能路由修复 |
| [#18858](https://github.com/QwenLM/qwen-code/pull/18858) | feat(verify-pr): bwrap 轻量沙箱后端 | `/verify-pr` 在 Linux 上新增 Bubblewrap 受信共享内核后端，验证提速的关键基础设施 |
| [#19155](https://github.com/QwenLM/qwen-code/pull/19155) | perf: 批量 autofix-pr watch 轮询 + 克隆去重（已合并） | 明显降低后台轮询与磁盘开销的性能优化 |
| [#19176](https://github.com/QwenLM/qwen-code/pull/19176) | feat(managed-agent): 扩展子代理支持 `approvalMode`（已关闭） | 扩展子代理可声明审批模式，增强权限治理粒度 |
| [#19194](https://github.com/QwenLM/qwen-code/pull/19194) | perf(managed-agent): work poll 对已加载 claims 保持打开（已合并） | 消除控制平面与 Harness 间的重复下发，减少无效轮询 |
| [#16612](https://github.com/QwenLM/qwen-code/pull/16612) | feat(web-shell): Split View 面板显示浮动 Todo 面板 | 长期打开的社区 UI 贡献，补齐分屏视图功能缺口 |
| [#17276](https://github.com/QwenLM/qwen-code/pull/17276) | fix(web-shell): 选区落在行装饰时显示复制菜单 | 复制菜单边界条件修复，典型的细节体验打磨 |
| [#16571](https://github.com/QwenLM/qwen-code/pull/16571) | feat(web-shell): Split View 固定已读 turn prompt | 延续 #16095，分屏场景的提示词固定 |
| [#14952](https://github.com/QwenLM/qwen-code/pull/14952) | fix(core): 文件爬虫使用捆绑的 ripgrep | 修复 `@` 文件引用依赖 PATH 上 rg 的隐式假设，安装即用性改进 |
| [#18086](https://github.com/QwenLM/qwen-code/pull/18086) | fix(core): 压缩后待发消息只计一次 | 修复 compaction 后输出预算被错误压到 1 token 的估算 Bug |

另值得关注：[#19210](https://github.com/QwenLM/qwen-code/pull/19210)（QQ 定时消息重试字符保留测试）、[#19209](https://github.com/QwenLM/qwen-code/pull/19209)（web_fetch 文档澄清）。

---

## 5. 功能需求趋势

- **托管 Agent / 服务端可靠性**：最大主轴。fault gates、failover E2E、EventTransport 多节点等测试矩阵，说明产品正朝企业级 hosted/managed 方向演进。
- **WebShell / 桌面端体验**：Split View（todo 面板、固定 prompt）、复制菜单、Live Voice、图像路径识别，UI 打磨是社区 PR 最密集方向。
- **沙箱与验证安全**：bwrap 后端、trusted-shared-kernel 分类，说明 PR 自动验证链路在追求更低开销。
- **新 Provider 接入**：OCI Generative AI preset 请求待维护者确认。
- **CLI 实用性**：`/stats` 日期区间、扩展安装的无终端 fail-closed 行为、Windows 兼容。

---

## 6. 开发者关注点

1. **CI 稳定性是最大痛点**：过去 24 小时活跃 Issues 中绝大多数为 CI 失败报告（Managed Agent gate、E2E、SDK Java），且多为 flaky/provisional 噪音，开发者需要反复甄别真实回归。
2. **缺乏维护者带宽**：#18724 显示可合并的社区 PR 长期无人审查；多个 PR 标记 `status/stale`，贡献流失风险上升。
3. **时序竞态类 Bug**：#19192（审批先于结果）、多项 fault gates 测试表明异步事件顺序是当前主要 Bug 来源。
4. **无终端环境的 fail-closed 语义**：一批 PR（#15044、#15037）专门处理 stdin 非 TTY 时的挂起问题，反映无头/CI 使用场景占比高。
5. **跨平台一致性**：Windows 脚本兼容（#15034）、macOS/Windows 单测失败，说明平台覆盖仍是持续成本。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*