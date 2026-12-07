# AI CLI 工具社区动态日报 2026-12-07

> 生成时间: 2026-12-07 01:51 UTC | 覆盖工具: 7 个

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

# AI CLI 工具生态横向对比分析报告（2026-12-07）

## 1. 生态全景

AI CLI 工具已从单纯的命令行编码助手演化为覆盖本地 CLI、桌面端、IDE 扩展、云端 Agent 和多代理编排的完整开发平台。当前生态呈现**两个明显梯队**：Codex、Gemini CLI、OpenCode、Qwen Code 保持高频版本迭代（Codex 24 小时连发 6 个 alpha，Gemini/Qwen 均有新版本），而 Claude Code 与 Copilot CLI 处于稳定期、无新 Release。共性痛点高度收敛：**Windows 平台质量、子代理（subagent）可靠性、配额/计费透明度、安全过滤误伤**是全行业性问题，社区声音正从“功能可用”转向“可预测、可观测、可恢复”。

## 2. 各工具活跃度对比

| 工具 | Issue 更新 | PR 更新 | Release | 关键事件 |
|---|---|---|---|---|
| Claude Code | 50 条 | 0 | 0 | Chrome 扩展封锁 amazon.com（147 评论/180 👍） |
| OpenAI Codex | 高（30+ 热门） | 10+ | **6 个 alpha**（v0.176.0-alpha.23~28） | `/undo` 请求 510 👍；Windows 沙箱回归 |
| Gemini CLI | 30+ 条（`area/agent` 集中） | 10 条 | 1（nightly v0.73.0） | Subagent workstream 大规模整理 |
| Copilot CLI | 12 条（5 条新增） | 0 | 0 | 桌面 1.6.x 沙箱超时回归；Gemini 4 Neon 集成缺陷 |
| Kimi Code CLI | 0 | 0 | 0 | 无活动 |
| OpenCode | 高（汇总帖 443 评论） | 10 条 | 0 | cross-spawn 供应链安全告警（high） |
| Qwen Code | 高 | 10 条 | **v0.29.5 + Desktop + SDK** | Rust 双轨性能专项密集合并 |

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **子代理可靠性** | Gemini、OpenCode、Codex | 挂起/假成功/丢失任务（Gemini #21409、#22323；OpenCode #56862、#68782）；wait 超时不生效（Codex #24951） |
| **配额与计费透明** | Codex、OpenCode、Qwen、Claude | Pro 周配额 13 小时耗尽（Codex #65931）；免费层配额汇总（OpenCode #59387）；额度查询（Qwen #19337）；auto-compact 失效烧穿 token（Claude #114268） |
| **可撤销性 / 恢复** | Codex、OpenCode、Claude | `/undo`（510 👍）；坏附件重放致会话卡死；RECOVERY_BLOCKED 无恢复路径 |
| **搜索与会话管理** | Claude、Codex、Qwen | 会话内 Ctrl+F（#65858）、Session Find、transcript 索引加速 |
| **Windows 平台质量** | Claude、Codex、OpenCode、Copilot | 沙箱/安全环境错误、黑窗闪烁、Git Bash 逃逸、Smart App Control 拦截 |
| **上下文/压缩经济性** | Claude、Gemini、OpenCode | auto-compact 失效、AST-aware 读取（Gemini #22745）、压缩时序缺陷 |
| **署名/归属与信任** | Claude、OpenCode | Co-Authored-By 默认关闭请求（#114295） |

## 4. 差异化定位分析

- **Claude Code**：企业/生产场景深耕，安全边界与权限体系（Auto mode、hooks、PreToolUse）是其特色，也因此成为“过度安全”误伤的重灾区（amazon.com 封锁、SECRET 变量静默丢弃）。
- **OpenAI Codex**：全端覆盖（CLI/App/IDE/Cloud），TUI 性能是当前主战场，Cloud 与本地融合（TUI 暴露 Cloud tasks）是独有方向；节奏最快（6 alpha/日）。
- **Gemini CLI**：技术前瞻性最强——零依赖 OS 沙箱、AST-aware 工具链、Token 经济（36.6k/turn 基线优化），带有明显的 Google 研究工程文化色彩。
- **Copilot CLI**：依托 GitHub 生态，聚焦 Skills、ACP 协议、多模型路由（Fusion Auto），头部用户是 CI/容器/headless 的企业自动化场景。
- **OpenCode**：开源/自托管定位，NixOS 模块、SDK、模型目录治理显示其对“可控性”的强调；供应链与内存安全是短板。
- **Qwen Code**：性能工程最极致（Rust 双轨 fast path、SQL 削减、索引缓存），面向大 session 与托管 Agent 场景，中文生态特色明显。

## 5. 社区热度与成熟度

- **最活跃**：Claude Code（单一 issue 147 评论/180 👍 的集中爆发力）、OpenCode（443 评论聚合帖）——用户基数大，处于“成熟但欠账多”阶段。
- **快速迭代**：Codex（6 alpha/日 + copyberry 高频合入）、Qwen Code（稳定版 + 10 PR）、Gemini（nightly + workstream 整理）——处于工程攻坚期。
- **平稳/低活跃**：Copilot CLI（issue 量少但新增集中，版本驱动清账）；Kimi Code CLI 无活动，社区基本沉寂。
- 成熟度信号：Qwen 的 CI 噪音（#18342 240 评论）和 Claude 的 3 个月未修 issue 显示，两者维护负载已接近饱和。

## 6. 值得关注的趋势信号

1. **"Fail-loud" 正成为社区共识**：Claude 的静默跳过、Gemini 的假成功、OpenCode 的静默截断均被点名——“最伤调试效率的是静默失败”，工具选型时应优先考察日志与可观测性。
2. **安全与可用性的张力白热化**：安全分类器误伤（Claude 封锁亚马逊、Codex Windows 沙箱、Smart App Control 拦截）多发生在付费生产场景，2027 年安全边界的精细化将是差异化关键。
3. **配额计量可信度成为付费转化瓶颈**：Codex、OpenCode、Qwen、Claude 四家同时被质疑计量不准/不透明，计费可预测性将直接影响订阅留存。
4. **Subagent 是下一轮竞争主战场**：Gemini 以 30+ issue 的 workstream 系统性投入，Codex/OpenCode 还在修单点 bug——可靠性差距将拉开梯队。
5. **对开发者的实用建议**：生产环境避免立即跟进桌面端自动更新（Copilot 1.6.x、Codex 桌面端均出现严重回归）；Windows 用户在多家工具上均属“重灾区”，建议保持 Linux/macOS 主力环境或等待回归修复；集成 SDK 时注意资源生命周期与依赖锁定策略（cross-spawn 事件）。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-07）

> 说明：PR 的评论数据缺失（undefined），以下排行基于 Issues 的实际评论数与 PR 列表排序综合判断。

## 1. 热门 Skills 排行（按社区关注度）

| # | Skill / PR | 功能与讨论热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复**（#1742） | 适配 mcp>=2.0 的 `streamable_http_client` 重命名与自定义 Header 机制，修复 MCP 连接构建核心功能 | Open |
| 2 | **skill-creator 触发评测修复**（#1298） | 隔离 trigger evals、修复 Windows `select()` 失败，解决误报触发率问题——与社区热议的 Issue #556/#1352 直接相关 | Open |
| 3 | **Notion Spec 转 Implementation + 简历审计**（#1245） | 将产品/技术规格拆解为 Notion 任务（含验收标准与进度追踪），社区需求旺盛的工作流自动化方向 | Open |
| 4 | **webapp-testing 安全加固**（#1980） | 移除 `shell=True`，修复命令注入风险（CWE-78），安全议题持续受关注 | Open |
| 5 | **docx 修订可靠性修复**（#1792） | LibreOffice 超时正确报错并校验输出，避免假成功；与 #1734（孤儿评论检测）、#2018（merge_runs XML 损坏）共同反映 docx Skill 质量问题集中 | Open |
| 6 | **md2video-audio**（#1703） | Markdown 一键转 MP4 视频 + 拟人配音，零成本多媒体生成，新颖度高 | Open |
| 7 | **Pyxel 复古游戏开发**（#525） | 指导用 Python 创建/调试/验证复古游戏，含 headless 运行与帧检查，存活期长（3月至今仍活跃更新） | Open |
| 8 | **document-typography**（#514） | 解决 AI 生成文档的排版问题（孤行、寡段、编号错位）——"用户没要求但都需要"的隐性痛点 | Open |

## 2. 社区需求趋势（来自 Issues）

- **企业/组织级 Skill 分发**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论）——组织内共享 Skill 库、免手动上传，是企业用户最集中的诉求。
- **Skill 触发评测的可靠性**：[#556](https://github.com/anthropics/skills/issues/556)（13 评论）、[#1352](https://github.com/anthropics/skills/issues/1352)（6 评论）——`run_eval.py` 触发率为 0、多 worker 误报，说明社区在**自建 Skill 并验证其效果**上投入大量精力。
- **安全与信任边界**：[#492](https://github.com/anthropics/skills/issues/492)（46 评论，全库最热）——社区 Skill 冒用 `anthropic/` 命名空间进行信任欺骗，命名空间治理是最大争议点。
- **Agent 记忆与治理**：[#1329](https://github.com/anthropics/skills/issues/1329)（紧凑符号化 agent 记忆）、[#412](https://github.com/anthropics/skills/issues/412)（Agent 治理与审计）、[#1385](https://github.com/anthropics/skills/issues/1385)（推理质量三道门流水线）。
- **上下文效率**：[#1487](https://github.com/anthropics/skills/issues/1487)——`claude-api` Skill 一次注入 156k token 打爆上下文，Skill 的按需加载呼声强烈。
- **跨平台健壮性**：Windows 兼容问题反复出现（#1120、#1298），平台适配是长期痛点。

## 3. 高潜力待合并 Skills / PR

- **[#1742](https://github.com/anthropics/skills/pull/1742)** mcp-builder 修复：修复被引用的 Issue #1668，属功能性阻塞修复，优先级高。
- **[#1298](https://github.com/anthropics/skills/pull/1298)** skill-creator 评测隔离：直击社区两大热门 Issue（#556、#1352），合并价值明确。
- **[#2019](https://github.com/anthropics/skills/pull/2019)** xlsx 外链误报修复、**[#1792](https://github.com/anthropics/skills/pull/1792)** docx 超时报错修复：均修复具体 Issue，且 xlsx 的 #1120 Windows 崩溃至今仍活跃（12-07 更新）。
- **[#1997](https://github.com/anthropics/skills/pull/1997)** YAML frontmatter 解析修复：影响所有 Skill 元数据读取，基础性修复。
- **[#2108](https://github.com/anthropics/skills/pull/2108)** 文档说明 PR：澄清 document skills 快照与同步关系（`~/.claude/skills/synced/`），与同步重复 Issue #189 呼应，合并阻力小。

## 4. 生态洞察（一句话总结）

**社区最集中的诉求是"可信且可验证的 Skill 生命周期"——从命名空间安全治理（#492）、组织级分发（#228），到触发评测可靠性（#556/#1352）与上下文效率（#1487），用户已从"要更多 Skill"转向"要可信、可控、可评估的 Skill 基础设施"。**

---

# Claude Code 社区动态日报 · 2026-12-07

## 1. 今日速览

今日最重磅的事件是 **Claude in Chrome 自 12 月 5 日起全面封锁 amazon.com**（含 Seller Central、KDP 报告等），主 Issue 已累积 147 条评论、180 个 👍，且新增多个 Windows/macOS 交叉平台的重复报告，疑似 Chrome 扩展的安全限制回归性误判。此外，社区围绕**搜索体验缺失**（VSCode 原生扩展无 Ctrl+F）、**Auto mode 权限判定失败**、以及**默认 commit 署名（Co-Authored-By）未经同意改写作者身份**等议题持续发酵。

## 2. 版本发布

过去 24 小时无新版本发布。

## 3. 社区热点 Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233) — Chrome 扩展封锁全部 amazon.com**（评论 147 / 👍 180）
   今日最高热度。12 月 5 日起所有 amazon.com 页面被 "safety restrictions" 拒绝，影响广告主与 KDP 卖家的日常运营。作为 regression 已持续 2 天，社区高度不满且集中在此贴追讨。

2. **[#114393](https://github.com/anthropics/claude-code/issues/114393) — Windows 上同样封锁 Seller/Vendor Central**（评论 12）
   证实亚马逊封锁问题跨平台存在，非单一环境偶发，指向服务端或扩展侧的策略回归。

3. **[#65858](https://github.com/anthropics/claude-code/issues/65858) — VSCode 原生扩展缺会话内 Ctrl+F 搜索**（评论 13 / 👍 17）
   开放 6 个月的老牌功能需求，今日再度活跃。社区普遍认为长对话中无法检索历史是硬伤。

4. **[#102351](https://github.com/anthropics/claude-code/issues/102351) — Auto mode 在工作目录内 Edit/Write 全部 fail-closed**（评论 5）
   Windows Git Bash + exFAT 环境下，2.1.299/300 服务端分类器返回 "no verdict" 导致所有写操作被拒，属于可用性回归。

5. **[#109300](https://github.com/anthropics/claude-code/issues/109300) — PreToolUse hook 的 updatedInput 使 Auto mode 拒绝整个工具调用批次**（评论 5）
   Hook 重写单个调用会连带作废同批次其他未涉及的 Write/Edit 调用，hook 与 auto mode 的交互设计存在缺陷。

6. **[#114268](https://github.com/anthropics/claude-code/issues/114268) — Auto-compact 迟迟不触发，上下文膨胀至 75 万+ token**（评论 1）
   2.1.337 上自动压缩失效，1M 窗口用到 75% 仍无压缩，直接烧穿用户额度，成本影响显著。

7. **[#96346](https://github.com/anthropics/claude-code/issues/96963) — Remote Control 的 bridge-pointer.json 从不写入，重启即轮换环境**（评论 7）
   带 repro 的 `--no-create-session-in-dir` 缺陷，使远程会话状态无法持久，3 个月未修。

8. **[#97299](https://github.com/anthropics/claude-code/issues/97299) — headersHelper 静默忽略名称含 SECRET 的环境变量**（评论 2）
   MCP + 安全相关：env var 命名含 "SECRET" 即被静默丢弃，排查成本高，今天仍在被顶起。

9. **[#90449](https://github.com/anthropics/claude-code/issues/90449) — 子目录 CLAUDE.md 仅 Read 工具可见，其他路径静默跳过**（评论 2）
   项目记忆文件加载不一致，容易导致模型“看不见”局部规范，属核心行为正确性问题。

10. **[#114295](https://github.com/anthropics/claude-code/issues/114295) — 要求 commit/PR 归属署名默认关闭**（评论 1）
    用户控诉默认添加 "Co-Authored-By: Claude" 和 "Generated with Claude Code" 改写了作者身份且无法完全撤销，涉及社区信任与开发者权益。

> 备注：@sworrl 今日集中关闭了一批 9 月提交的 `[Bug][cyber]` 安全分类器误报 issues（如 [#97608](https://github.com/anthropics/claude-code/issues/97608)、[#97605](https://github.com/anthropics/claude-code/issues/97605)），均标记为 duplicate 收口。

## 4. 重要 PR 进展

过去 24 小时无 PR 更新（共 0 条）。

## 5. 功能需求趋势

- **搜索体验**：会话内 Ctrl+F（#65858、#114709）、全局搜索与桌面端 Session Find（#111317）多点开花，搜索已成为最集中的功能诉求方向。
- **权限与 Hook 透明度**：要求在 PermissionDenied hook 中暴露 auto-mode 拒绝原因（#72589）、统一主会话与后台 subagent 的 hook 并发语义（#82150）。
- **平台覆盖**：官方 Arch Linux (pacman) 的 Claude Desktop 支持（#96963，👍 10）。
- **署名控制**：commit/PR attribution 应默认关闭（#114295）。
- **项目管理**：项目级会话共享（#114730）、Code mode 会话与项目关联（#114729）。

## 6. 开发者关注点

- **安全过滤误伤面扩大**：从 Chrome 封锁亚马逊（#114233/#114393）到历史 cyber 分类器误报批量关闭，安全边界“过度纠正”成为高频痛点，且多发生在付费生产场景。
- **Auto mode 可靠性**：分类器无裁决即 fail-closed（#102351）、与 hook 重写冲突（#109300）、拒绝原因不对 hook 开放（#72589）——auto mode 的可预测性和可观测性普遍被诟病。
- **成本失控风险**：auto-compact 失效导致上下文长期超载（#114268），直接放大 API 开销。
- **Windows 体验持续落后**：Git Bash 转义破坏（#110308）、Auto mode 回归、更新提示误报（#106316），Windows 用户是 bug 密集区。
- **静默失败模式**：headersHelper 忽略 SECRET 变量、CLAUDE.md 加载不一致（#90449），开发者反复强调“静默跳过”最伤调试效率，希望失败至少要有日志。

---
*数据来源：github.com/anthropics/claude-code · 过去 24 小时共 50 条 Issue 更新，0 条 PR 更新，0 个新 Release*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-12-07）

## 1. 今日速览

Codex 今日发布 6 个 alpha 版本（v0.176.0-alpha.23 至 alpha.28），迭代节奏极快，主线聚焦 TUI 性能与渲染优化。社区方面，Windows 桌面端问题持续发酵（CreateProcessSecurityEnvironment 错误阻塞本地命令执行引发广泛讨论），而 `/undo` 功能请求（510 👍）依然是呼声最高的长期热点。PR 方面由 copyberry 机器人高频合入，TUI 稳定性与 Cloud tasks 集成是本周开发重点。

## 2. 版本发布

过去 24 小时连发 6 个 alpha 版本，均为 Rust CLI 线（v0.176.0-alpha.23 ~ alpha.28），暂无详细 changelog，推测为针对 0.176 主线的快速迭代构建。

- [rust-v0.176.0-alpha.28](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.28)（最新）
- [rust-v0.176.0-alpha.23](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.23)

## 3. 社区热点 Issues（Top 10）

1. **#9203 请求恢复 `/undo` 命令**（510 👍 / 106 评论）—— 最受关注的功能请求。Codex 误删未被 git 跟踪的文件或修改未提交内容时无法回滚，用户痛点强烈。长期未解决，社区持续发酵。[链接](https://github.com/openai/codex/issues/9203)

2. **#57641 Browser Use 报 "browser access host is unavailable"**（67 评论）—— Windows 11 桌面端更新 26.1023.6123.0 后 CLI 的 @Browser 功能失效，影响面广。[链接](https://github.com/openai/codex/issues/57641)

3. **#59941 CreateProcessSecurityEnvironment 0x8007000F 阻塞所有本地命令**（23 评论，今日仍在活跃更新）—— 桌面端 26.1103.31037 自动更新后，连 `Get-Location` 这类最小命令都无法执行，属严重回归，值得 Windows 用户立即关注。[链接](https://github.com/openai/codex/issues/59941)

4. **#42587 Composer 增加上下文感知的下一步提示建议**（15 评论）—— 增强交互流畅度的方向性功能请求，涉及 CLI / App / IDE 扩展全端。[链接](https://github.com/openai/codex/issues/42587)

5. **#64392 对话长度上限无预警即触发**（5 评论）—— ChatGPT Work 账户下 16 条 prompt 即达 "Maximum length for this conversation"，且无计数器或提前警告，新近爆发、今日仍在讨论。[链接](https://github.com/openai/codex/issues/64392)

6. **#65931 Pro 周配额 13 小时内消耗约 125%**（3 评论，12-05 新建，今日活跃）—— 两个 GPT-6.2 Sol Medium agent 即耗尽额度，与 #42357（缓存输入下配额消耗异常快）共同指向计费/限额模型的可信度问题。[链接](https://github.com/openai/codex/issues/65931)

7. **#24951 multi_agent wait/spawn_agent 可阻塞 7.5 小时**—— `timeout_ms` 在运行时卡顿期间不生效，长任务场景下严重，subagent 可靠性老问题。[链接](https://github.com/openai/codex/issues/24951)

8. **#49688 macOS Daybreak 设置显示 "You're all set" 但 Trusted Access 未生效**—— 安装引导与实际权限状态不一致，误导性 UI 问题。[链接](https://github.com/openai/codex/issues/49688)

9. **#66076 请求将 `--no-daemon` 改名/提供 `--nice` 组合**—— 社区对 daemon 默认化等“借鉴 Claude 的反模式”表达不满，反映 CLI 启动行为变更引发的迁移摩擦。[链接](https://github.com/openai/codex/issues/66076)

10. **#66084 Python SDK：提前关闭 turn stream 未释放订阅**（今日新建）—— 影响中断/重试场景的正确性，SDK 开发者需关注。[链接](https://github.com/openai/codex/issues/66084)

## 4. 重要 PR 进展

1. [#66092 修复 TUI 面板切换时的 transcript 历史分页错误](https://github.com/openai/codex/pull/66092)—— 防止过期历史请求污染当前会话显示。
2. [#66091 TUI 实验菜单中暴露本地与 Cloud tasks](https://github.com/openai/codex/pull/66091)—— 用户可在本地 TUI 中选择加入 `/agents`，含 Cloud 线程归属过滤，为 Cloud/本地融合铺路。
3. [#66086 事件通道 detach 后保留当前显示线程](https://github.com/openai/codex/pull/66086)—— 修复会话切换后线程身份丢失的稳定性问题。
4. [#66071 升级 TypeScript SDK 构建/测试工具链](https://github.com/openai/codex/pull/66071)—— 迁移至 tsdown + 原生 TS 7.1 类型检查 + Oxlint，重大工程投入。
5. [#66068 subagent 模型选择按需查询（`list_agent_models`）](https://github.com/openai/codex/pull/66068)—— 模型目录可在 turn 中刷新，spawn_agent 前可见最新可用模型，位于 `model_catal...` feature flag 后。
6. [#66061 合并排队帧请求为单次绘制](https://github.com/openai/codex/pull/66061)—— TUI 渲染性能优化，消除冗余 draw。
7. [#66060 降低 patch 预览的渲染开销](https://github.com/openai/codex/pull/66060)—— 历史记录不再为判断可见性渲染完整 diff，短预览也避免全文件语法高亮。
8. [#66037 终端 cell 尺寸变化时刷新 Sixel 图片预览](https://github.com/openai/codex/pull/66037)—— 修复缩放后预览尺寸错误。
9. [#65973 TUI 遵循模型强制要求的 Daybreak 访问](https://github.com/openai/codex/pull/65973)—— 与 Issue #49688 相呼应，修复 Daybreak 显示与实际状态不一致。
10. [#65972 在 role instructions 中暴露可配置的 agent 并发上限](https://github.com/openai/codex/pull/65972)—— 让 agent 感知并自行调整并发槽位，subagent 调度灵活化。

## 5. 功能需求趋势

- **会话安全与可撤销性**：`/undo` 是历史级呼声（510 👍），反映出社区对 AI 误操作的兜底机制需求强烈。
- **Subagent 可靠性与可观测性**：wait_agent 超时不生效、模型选择查询、并发上限配置，subagent 生态是活跃方向。
- **Cloud / 本地融合**：TUI 中暴露 Cloud tasks、线程归属追踪，混合工作流正在成形。
- **配额透明度**：多个 issue 质疑用量计算（缓存输入仍快速扣减、后台 auto-review 成本、用量显示延迟时区不明），社区要求更透明的计量与预警（如 #64392 的长度上限警告）。
- **TUI 打磨**：性能、渲染、分页、多会话切换持续迭代，是当前开发主战场。

## 6. 开发者关注点

- **Windows 平台是重灾区**：本期 30 条热门 issue 中约 1/3 与 Windows 桌面端相关——沙箱安全环境错误（#59941）、多显示器/DPI 窗口溢出（#42493、#62233、#34023）、文字缩放导致 composer 裁剪（#52826）、Remote 项目路径失效（#56823）。桌面端更新质量亟需提升。
- **配额与计费焦虑**：Pro 用户 13 小时耗尽周配额、缓存输入仍快速扣费、每日用量显示为 0——限额模型的可预测性是付费用户的最大痛点。
- **模型可靠性回归**：多条 issue 报告 GPT-6.2 在 Codex 中出现确定性工具调用失败（#65652）和过度工程化倾向（#65805），模型升级的工程质量引发质疑。
- **CLI 行为变更的迁移成本**：daemon 默认化、alt-screen 等默认值变更引发老用户不满，社区希望保留 opt-out 路径。
- **SDK 细节正确性**：stream 提前关闭、事件句柄泄漏等长尾问题（#66084）提醒 SDK 集成方注意资源生命周期。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-07

## 1. 今日速览

今日发布 v0.73.0-nightly.20261207 夜间版本，配套版本 PR #30662 同步提交。Issue 活跃度高度集中在 **Subagent 体系**（约 30 条活跃 Issue 均带 `area/agent` 标签），显示团队正围绕子代理可靠性、AST-aware 工具链和沙箱安全进行大规模 workstream 整理。社区 PR 方面新增了会话删除修复、非交互模式优化及 hooks 迁移等多个实用修复。

## 2. 版本发布

- **v0.73.0-nightly.20261207.g8ba1fdb29**（[Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261206.g8ba1fdb29...v0.73.0-nightly.20261207.g8ba1fdb29)）
  - 配套版本 PR：[#30662 chore/release](https://github.com/google-gemini/gemini-cli/pull/30662)
  - 同时提交了大型依赖批量升级 PR #30659（66 个 npm 依赖更新，P1 优先级），预计将随夜间版本合入。

## 3. 社区热点 Issues

1. **#22323 Subagent 达到 MAX_TURNS 后被误报为 GOAL 成功**（14 评论，P1）— 子代理中断被成功状态掩盖，直接影响任务可靠性判断，为今日最热 Issue。[链接](https://github.com/google-gemini/gemini-cli/issues/22323)
2. **#19873 零依赖 OS 沙箱 + 执行后意图路由**（9 评论，P2）— 利用 Gemini 3 原生 bash 能力的安全架构提案，是 agent 安全方向的重要设计讨论。[链接](https://github.com/google-gemini/gemini-cli/issues/19873)
3. **#21409 Generalist agent 无限挂起**（8 评论，8 👍，P1）— 委托给子代理后挂死长达一小时，需手动禁止 subagent 才能规避，用户影响面大。[链接](https://github.com/google-gemini/gemini-cli/issues/21409)
4. **#22745 AST-aware 文件读取/搜索/映射评估 EPIC**（7 评论，P2）— 探索用 AST 工具减少读取噪音、降低 token 消耗，是 agent 效率方向的战略性调研。[链接](https://github.com/google-gemini/gemini-cli/issues/22745)
5. **#21968 模型主动调用 skills 和 subagents 不足**（7 评论，P2）— 反映自主调度能力的核心短板，即使有高度相关的 skill 也不主动使用。[链接](https://github.com/google-gemini/gemini-cli/issues/21968)
6. **#22232 browser_agent 会话锁恢复增强**（6 评论，P3）— 当前 fail-fast 策略在持久会话/孤儿进程场景体验差，请求自动接管机制。[链接](https://github.com/google-gemini/gemini-cli/issues/22232)
7. **#22267 Browser Agent 忽略 settings.json 配置**（5 评论，P2）— maxTurns 等覆盖项在 AgentRegistry 合并后未生效，配置链路 bug。[链接](https://github.com/google-gemini/gemini-cli/issues/22267)
8. **#21983 Browser subagent 在 Wayland 下失败**（4 评论，P1）— Linux 桌面生态兼容性问题，且同样涉及终止原因误报。[链接](https://github.com/google-gemini/gemini-cli/issues/21983)
9. **#24246 超过 128 个工具时遭遇 400 错误**（3 评论，P2）— 工具作用域管理问题，重度 MCP 用户会直接撞到。[链接](https://github.com/google-gemini/gemini-cli/issues/24246)
10. **#22186 get-shit-done output hook 导致崩溃**（3 评论，P1）— 汇总输出阶段稳定崩溃，影响完整工作流收尾。[链接](https://github.com/google-gemini/gemini-cli/issues/22186)

## 4. 重要 PR 进展

1. **#30661 支持删除短 ID 或含连字符的自定义会话** — 修复 `--session-id <name>` 短于 8 字符时无法删除/恢复的问题。[链接](https://github.com/google-gemini/gemini-cli/pull/30661)
2. **#30659 依赖批量升级（66 项，P1）** — 含 simple-git、@octokit/rest 等，今日新提交。[链接](https://github.com/google-gemini/gemini-cli/pull/30659)
3. **#30660 非交互模式跳过终端兼容性警告** — 解决 headless 模式下 256-color 警告污染 JSON 输出。[链接](https://github.com/google-gemini/gemini-cli/pull/30660)
4. **#30526 允许远程 tarball 以支持 npm 12** — 修复 npm 12 `allow-remote` 默认策略导致 `npm ci` EALLOWREMOTE 失败。[链接](https://github.com/google-gemini/gemini-cli/pull/30526)
5. **#30533 取消 turn 时同步取消媒体 token 计数请求** — 改善用户中断响应性。[链接](https://github.com/google-gemini/gemini-cli/pull/30533)
6. **#30523 Hooks 迁移时拆分正则 alternation 为字面量** — 修复 Claude SessionStart matcher 迁移后永不触发的问题。[链接](https://github.com/google-gemini/gemini-cli/pull/30523)
7. **#30521 stream-json 模式正确上报 shell 命令失败状态** — 修复失败命令被报为 `success` 且丢失 exit code 的问题，对 CI 集成至关重要。[链接](https://github.com/google-gemini/gemini-cli/pull/30521)
8. **#30524 保留 MCP server instructions 到 Tier 1 系统指令** — 确保 MCP 指令到达模型并跨异步刷新保持同步。[链接](https://github.com/google-gemini/gemini-cli/pull/30524)
9. **#30405（已关闭）a2a-server 处理 fire-and-forget 调度拒绝** — 未处理的 promise rejection 会拖垮整个 a2a-server 进程。[链接](https://github.com/google-gemini/gemini-cli/pull/30405)
10. **#30404（已关闭）仅剥离 checkpoint 名称尾部 .json** — 修复 `package.json` 等文件名导致 `/restore` 失败。[链接](https://github.com/google-gemini/gemini-cli/pull/30404)

> 注：#30400–#30406 系列今日集中关闭，加上 P1 依赖 PR #30628 被关闭后由 #30659 替代重提，显示批量 review/清理活动。

## 5. 功能需求趋势

- **Subagent 体系深化（绝对主线）**：大量 `workstream-rollup` Issue 覆盖本地子代理 Sprint（#20195）、并行协作（#18287）、后台化（#22741）、共享内存、eval 基建（#22601）及轨迹分享（#22598），表明 2027 年初重点方向是子代理的**可靠性与可观测性**。
- **AST-aware 工具链**：#22745/#22746/#22747 系列 EPIC 探索 ast-grep、tilth、glyph 等工具用于精准读取与代码库映射。
- **Token 经济**：#19561 “Tactful Extraction” 提出分层外科式读取，替代大文件 firehose（当前基线约 36.6k tokens/turn）。
- **沙箱与安全**：#19873 零依赖 OS 沙箱、#22672 破坏性命令防护、#21000/#18836 文件化任务追踪替代 WriteToDo。

## 6. 开发者关注点

- **子代理可靠性是最大痛点**：挂起（#21409）、假成功（#22323）、配置失效（#22267）、Wayland 失败（#21983）等多个 P1 bug 均指向子代理生命周期管理不成熟。
- **错误报告不透明**：#21763 `/bug` 报告缺少 subagent 上下文，用户排查困难。
- **Headless/CI 场景质量**：stream-json 错误状态（#30521）、非交互警告（#30660）、MCP 诊断（#30527）等 PR 反映自动化集成是社区刚需。
- **Token 成本与上下文膨胀**：上下文 rot、大文件读取膨胀是高频抱怨，驱动 AST 与任务追踪持久化方向。
- **工作区卫生**：模型在随机位置生成临时脚本（#23571）加大清理成本，需要行为约束机制。

---
*数据截至 2026-12-07 | 来源：google-gemini/gemini-cli*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-07** | 数据来源：github.com/github/copilot-cli

---

## 1. 今日速览

过去 24 小时无新版本发布，但社区活跃度较高：**12 条 Issue 更新，其中 5 条为今日新报**。新问题集中在三个方向：`task` 工具与后台 Agent 的模型校验缺陷、Gemini 4 Neon 模型的工具调用参数解析错误、以及桌面应用 1.6.x 版本升级引发的沙箱配置超时回归问题。

---

## 2. 版本发布

过去 24 小时无新 Release。（当前版本参考 Issue 中的信息：CLI 约为 1.0.121 / 1.0.119-3）

---

## 3. 社区热点 Issues（精选 10 条）

**🔥 今日新增（2026-12-06 创建）**

**1. [#5686](https://github.com/github/copilot-cli/issues/5686) — 桌面应用 1.6.x 新会话沙箱配置超时（严重回归）**
Windows 桌面应用从 1.5.0 升级到 1.6.1/1.6.2 后，约一半新会话启动失败，报错 "Timed out applying the Sandbox configuration"，重试可临时规避。属升级引发的回归问题，影响面广，值得优先跟踪。

**2. [#5689](https://github.com/github/copilot-cli/issues/5689) — `task` 工具模型校验缺陷致后台 Agent 立即失败**
`task` 工具接受了其 schema 未列出的 `model` 值，声称已启动后台 Agent，约 50ms 后即失败。暴露了工具参数校验与后台模型列表不同步的问题。

**3. [#5690](https://github.com/github/copilot-cli/issues/5690) — Gemini 4 Neon 工具调用参数解析错误**
使用 `gemini-4-neon` 时，`additionalProperties` 映射下的对象数组出现 `null`/`false`/数字等畸形值，直接破坏 `ask_user` 的选项展示。新模型集成质量问题的典型信号。

**4. [#5688](https://github.com/github/copilot-cli/issues/5688) — 请求在状态栏显示 Fusion (Auto) 当前实际使用的模型**
功能提案：Fusion 自动路由模式下，用户无法得知当前是哪个模型在应答。请求在 footer 实时显示并随路由切换更新。反映了社区对模型透明度的强烈诉求。

**5. [#5687](https://github.com/github/copilot-cli/issues/5687) — ACP 模式与非 ACP 模式会话标题不一致**
同一会话在 `--acp` 与 `--headless --stdio` 模式下生成不同的标题，影响会话管理一致性。

**📌 历史高关注 Issue 更新**

**6. [#2165](https://github.com/github/copilot-cli/issues/2165) — Ubuntu keychain 支持损坏**（👍 23，评论 8）
长期未解的 Linux 认证问题：文档描述有误，且 `secret-tool` 未安装时行为异常。是当前 👍 最高的活跃 Issue，Linux 用户的持续痛点。

**7. [#5685](https://github.com/github/copilot-cli/issues/5685) — `--version` 无条件解压 328MB 缓存**
即使是只读的 `--version` 参数，也会在解析 CLI 标志前将 328 MB / 246 个文件解压到 `$HOME` 缓存（耗时约 1 秒）。对 CI/容器环境不友好，是近期性能类问题的代表。

**8. [#5488](https://github.com/github/copilot-cli/issues/5488) — Skills 目录超出预算被截断时无告警（已关闭）**
`<available_skills>` 超出 `SKILL_CHAR_BUDGET`（默认 30,000 字符）后静默截断，请求发出结构化警告事件。已关闭，可能已实现或被采纳。

**9. [#5533](https://github.com/github/copilot-cli/issues/5533) — 上滚查看历史时时间线自动跳到底部（已关闭）**
阅读历史消息或 Ctrl+T 推理过程时，Agent 输出会打断阅读位置，跨平台复现。已关闭，属用户体验的重要修复。

**10. [#5686/#2145/#2103 等一批旧 Issue 批量关闭**
包括 [#3643](https://github.com/github/copilot-cli/issues/3643)（`/skills reload` 不生效）、[#2145](https://github.com/github/copilot-cli/issues/2145)（聊天历史含 `@(filename)` 时方向键卡死）、[#2103](https://github.com/github/copilot-cli/issues/2103)（PTY 边界处 ANSI 转义序列剥离导致输出乱码）。今日集中关闭 4 条 Issue，或与版本迭代清账相关。

---

## 4. 重要 PR 进展

过去 24 小时无 PR 更新。今日动态完全来自 Issue 侧。

---

## 5. 功能需求趋势

- **模型透明度与可观测性**：Fusion (Auto) 路由下显示实际模型（#5688）、结构化事件输出（#5488）
- **多模型集成质量**：Gemini 4 Neon 的工具调用兼容性（#5690）、后台 Agent 模型管理（#5689）
- **Skills 生态**：reload/list 的一致性（#3643，已关闭）、目录截断告警（#5488）
- **轻量化与启动性能**：`--version` 不应触发全量解压（#5685）
- **桌面应用稳定性**：1.6.x 沙箱配置回归（#5686）
- **跨模式一致性**：ACP 与非 ACP 模式的行为对齐（#5687）

---

## 6. 开发者关注点

1. **升级回归是当前最大痛点**：桌面端 1.6.x 升级后约 50% 新会话失败（#5686），社区对自动更新后的质量保障缺乏信心。
2. **Linux/平台适配长期欠账**：Ubuntu keychain 问题（#2165，23 👍）持续 9 个月未解决，且文档存在误导。
3. **企业/自动化场景兼容性**：CI、容器、headless 环境中的缓存膨胀（#5685）、ACP 一致性（#5687）问题表明非交互场景是重点使用群体。
4. **新模型支持的质量把关**：Gemini 4 Neon 与后台 Agent 的模型问题均在上线初期暴露，提示模型集成测试需要加强。

---
*本日报基于过去 24 小时的 Issues/PRs/Releases 数据自动生成。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-07

## 今日速览

今日无新版本发布。社区热度依然集中在 Free tier 配额问题（#59387 评论数已达 443），Windows 平台的进程创建与 Smart App Control 兼容性问题持续发酵。PR 方面，多位贡献者提交了 Code Mode 目录重构、REPL 并发支持及内存泄漏修复等核心改进。

---

## 版本发布

过去 24 小时无新 Release。

---

## 社区热点 Issues

**1. [zen] Free tier 配额问题汇总帖（443 评论）**
[#59387](https://github.com/anomalyco/opencode/issues/59387) — 官方指定的问题聚合帖，覆盖 "Free usage exceeded"、配额重置不生效、Desktop 版本失效等。作为长期追踪帖，是了解 zen 免费层现状的最佳入口。

**2. Windows 控制台进程每秒闪烁黑窗（23 评论）**
[#52266](https://github.com/anomalyco/opencode/issues/52266) — spawn 未传 `CREATE_NO_WINDOW` 导致 git.exe 等进程约 1 次/秒弹窗，是多次重报的老问题，Windows 用户体验痛点。

**3. MCP Apps 桌面端支持请求（62 👍）**
[#10884](https://github.com/anomalyco/opencode/issues/10884) — MCP Apps 规范已达稳定版（v2026-01-26），社区强烈希望在桌面端原生支持，👍 数最高。

**4. `OPENCODE_CONFIG_DIR` 在 v2 core 中行为变更**
[#32825](https://github.com/anomalyco/opencode/issues/32825) — 旧 loader 视其为附加目录，v2/core 却替换全局 XDG 目录，配置加载不一致会导致迁移坑。

**5. Subagent 上下文压缩失败**
[#56862](https://github.com/anomalyco/opencode/issues/56862) — 已复现。读取大文件后 compaction 持续失败，子代理任务链中断，影响多代理工作流可靠性。

**6. SDK 依赖 cross-spawn 7.0.6 存在 3 条安全公告**
[#68513](https://github.com/anomalyco/opencode/issues/68513) — `@opencode-ai/sdk` 精确锁版本，而修复在 7.1.1。供应链安全问题，Windows 用户尤其受影响，标记 severity:high。

**7. 密码保护 PDF 附件导致会话永久卡死**
[#68744](https://github.com/anomalyco/opencode/issues/68744) — Anthropic API 拒绝后，PDF 仍留在历史中每轮重放，会话无法恢复。典型的“坏附件无限重试”模式。

**8. Subagent 在首步前误触发压缩，丢失任务提示**
[#68782](https://github.com/anomalyco/opencode/issues/68782) — 创建 38ms 后即压缩且摘要为空，子代理丢失任务后“看似正常”地做无关工作，隐蔽性强。

**9. 空白 assistant turn 导致严格 Provider 400**
[#64771](https://github.com/anomalyco/opencode/issues/64771) — 已关闭。Bedrock/DeepSeek 拒绝空 content，会话卡死。对应修复 PR #56942 已合并，是“旧 issue 换新 PR 修复”的典型案例。

**10. 配额耗尽触发硬重启，取消所有后台任务**
[#68718](https://github.com/anomalyco/opencode/issues/68718) — 已关闭。免费层配额用尽时 50 次失败后运行时直接重启，社区呼吁优雅降级而非粗暴终止。

---

## 重要 PR 进展

**1. feat(core): 支持并发 REPL cells（psychoscript 0.14.3）**
[#68804](https://github.com/anomalyco/opencode/pull/68804) — 实验性 `codemode_repl` flag 门控的新能力，为 Code Mode 的交互式执行铺路。

**2. fix(server): 为新会话解析链接位置**
[#68803](https://github.com/anomalyco/opencode/pull/68803) — 修复 `/cd` 后新会话目录与 CLI 直接启动不一致的问题（#68693）。

**3. refactor(core): 简化 environment/machine/sdk 内部实现**
[#68802](https://github.com/anomalyco/opencode/pull/68802) — 零公共 API 变更的内部清理与边界加固，由核心成员 kitlangton 提交，已合并。

**4. fix(core): Code Mode 目录重构为 blocks + 精确增量更新**
[#68798](https://github.com/anomalyco/opencode/pull/68798) — 取代 #68759，确保目录增量更新与全新目录渲染一致，避免向模型传递过时计数。

**5. refactor(core): 释放过期的 REPL/会话/live step 注册项**
[#68799](https://github.com/anomalyco/opencode/pull/68799) — 修复进程级注册表的三处内存滞留，关联 #66280、#66901。

**6. fix(core): 在 ai-sdk 边界丢弃无内容的 assistant turn**
[#56942](https://github.com/anomalyco/opencode/pull/56942) — 已关闭。彻底修复 #64771（Bedrock/DeepSeek 400 错误），接管了因不活跃被自动关闭的 #23260。

**7. fix(ai): Anthropic Messages 上未知 provider 执行工具降级为文本**
[#55560](https://github.com/anomalyco/opencode/pull/55560) — 修复 `claude-code/*` 原生工具会话切换后继续时上下文断裂问题（#53633）。

**8. fix(cli-rs): Windows 锁目录删除竞态等待**
[#68795](https://github.com/anomalyco/opencode/pull/68795) — 原生客户端的 #68770 移植，缓解 Windows 上锁目录尚在删除时的启动失败。

**9. feat(nix): NixOS 声明式 server 模块**
[#68796](https://github.com/anomalyco/opencode/pull/68796) — 新增 `nixosModules.default`，支持以 systemd 服务声明式运行 `opencode serve`。

**10. fix(core): 符号链接目录中的 agents/commands 热重载**
[#68790](https://github.com/anomalyco/opencode/pull/68790) — 修复 #58904：通过 symlink 编辑 agent 后新会话不生效的问题。

---

## 功能需求趋势

- **MCP 生态深化**：MCP Apps 桌面支持（#10884，62 👍）是呼声最高的功能方向。
- **配额与用量可见性**：Claude Agent 5 小时/周限额在 Context tab 中展示（#68773）、免费层配额状态透明化持续被要求。
- **模型目录治理**：显式模型白名单 + OpenRouter preset 一等公民定义（#64560），当前“减法式”禁用 364 条目的方式不可维护。
- **桌面端 UX 打磨**：可折叠 Provider 分组（#68724）、path:line 链接跳转精度（#68727）。
- **API 表达能力扩展**：`/api/experimental/generate` 支持 system/messages/generation 参数（#49549）。
- **部署形态多样化**：NixOS 模块（#68796）等运维友好型需求上升。

## 开发者关注点

- **Windows 兼容性是最大痛点**：控制台黑窗闪烁（#52266）、Smart App Control 拦截未签名的 rg.exe/pty.exe（#68489、#63241）、后台服务启动失败（#62326）、锁目录竞态（#68795）——Windows 问题贯穿 Issue 与 PR。
- **Subagent/压缩可靠性**：多个独立 issue（#56862、#68782、#65316）指向子代理生命周期与 compaction 时序的系统性缺陷。
- **会话状态健壮性**：坏附件重放（#68744）、空 content turn（#64771）、provider 400 后会话无法自愈，“错误后恢复”是共性诉求。
- **资源泄漏**：KDE 上的 inotify 泄漏（#64914）、插件重复安装（#68747）、注册表滞留（#68799）显示长运行进程的内存/句柄管理需持续关注。
- **供应链安全**：cross-spawn 精确锁版本暴露于 3 条公告（#68513），依赖固定策略需要重新审视。
- **TUI 输入焦点管理**：question prompt 激活时吞掉全局快捷键与 Find 功能（#68745、#68730），模态状态下的键盘路由是近期回归高发区。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-07）

## 1. 今日速览

Qwen Code 发布 **v0.29.5** 稳定版，同步推出 Desktop v0.29.5 与 TypeScript SDK v0.1.46。性能优化成为主线：wenshao 提交的 Rust 双轨 fast path 系列（transcript 索引、catalog 扫描、usage 回放）密集合并，doudouOUC 继续推进 Java Session Store SQL 削减。Linux 平台上 sharp/SIGSEGV 崩溃问题（VS Code Companion）持续发酵，多个 P1 issue 待解。

## 2. 版本发布

- **v0.29.5**（CLI）：Session 级 JavaScript REPL 工具模式——同一活跃会话内多次调用共享一个 QuickJS 运行时（[#18997](https://github.com/QwenLM/qwen-code/pull/18997)）；托管 Agent 会话新增可选的受限 Shell profile，隔离命令执行
- **Desktop v0.29.5**：修复 CI 中 legacy transcript 渲染器资源获取路径（代理 + npm 镜像 + 校验缓存）
- **TypeScript SDK v0.1.46**：捆绑 CLI 0.29.5，CLI 与 SDK 同源构建
- Nightly：v0.29.4-nightly.20261206，含 Rust session scanner 设计文档标记为已实现（#19117）等

## 3. 社区热点 Issues

1. [#18342](https://github.com/QwenLM/qwen-code/issues/18342)（已关闭，240 评论）— Main CI E2E Tests 失败，史上评论最多的 CI 噪音 issue，反映出主分支 CI 稳定性是社区/维护者最大负担
2. [#18258](https://github.com/QwenLM/qwen-code/issues/18258)（190 评论）— Managed Agent gate 中 HostedMonitorRunFaultGatesIT MySQL 进程崩溃容错测试持续失败，托管 Agent 质量门仍未收敛
3. [#19232](https://github.com/QwenLM/qwen-code/issues/19232) — 提案：托管 Agent 不再丢失已完成的 Hosted Turns、缩减常驻分发积压，基于实测 15/s 负载数据，是当前性能专项的核心追踪 issue
4. [#19292](https://github.com/QwenLM/qwen-code/issues/19292)（P1）— Desktop 0.29.1 RPM 依赖元数据无效导致无法安装到 Fedora 45，Linux 打包兼容性硬伤
5. [#19263](https://github.com/QwenLM/qwen-code/issues/19263)（P1）— Linux VS Code 扩展 ACP agent 在 Electron 下 sharp 段错误、crash-loop；与 [#16127](https://github.com/QwenLM/qwen-code/issues/16127)（同为 sharp/SIGSEGV）构成一个系统性 Linux 原生依赖问题簇
6. [#19309](https://github.com/QwenLM/qwen-code/issues/19309)（P2）— 会话恢复总是从零重建 transcript 索引而不用缓存，大 session 打开慢的根因之一，已有对应修复 PR（#19323 已合并）
7. [#19337](https://github.com/QwenLM/qwen-code/issues/19337) — 用户请求在 Qwen Subscription 登录下查看周度额度用量（`/usage`、statusline、`--json`），反映 CLI 计费可见性需求
8. [#19255](https://github.com/QwenLM/qwen-code/issues/19255) — 请求在 bwrap/Landlock 沙箱运行时支持 `web_search`/`web_fetch`，工具沙箱能力完整性缺口
9. [#17383](https://github.com/QwenLM/qwen-code/issues/17383)（P2）— 托管 Runtime Broker 会话卡死在 `RECOVERY_BLOCKED` 且无用户恢复路径，影响可用性
10. [#18397](https://github.com/QwenLM/qwen-code/issues/18397) — 每日依赖 CVE 审计连续失败，安全侧的定时任务也需关注

## 4. 重要 PR 进展

1. [#19323](https://github.com/QwenLM/qwen-code/pull/19323)（已合并）— 冷启动会话恢复复用共享 transcript 索引缓存，直接解决 #19309
2. [#19325](https://github.com/QwenLM/qwen-code/pull/19325)（已合并）— Rust transcript 剪枝器单次磁盘读取内完成 SHA-256，配合并行分块校验，大幅加速大 session 验证
3. [#19326](https://github.com/QwenLM/qwen-code/pull/19326)（已合并）— 消除 daemon 会话服务三条热路径上的主线程同步 I/O，提升大工作区并发响应
4. [#19319](https://github.com/QwenLM/qwen-code/pull/19319)（已合并）— catalog 头扫描可越过 64 KiB 窗口扩展至 1 MiB 上限，处理大初始快照
5. [#19318](https://github.com/QwenLM/qwen-code/pull/19318) — Rust 助手加速冷会话 artifact 库扫描，双轨接入 core 与 daemon
6. [#19321](https://github.com/QwenLM/qwen-code/pull/19321) — Rust 双轨 usage 回放与月度 token 台账聚合，加速用量面板加载
7. [#19324](https://github.com/QwenLM/qwen-code/pull/19324) — journal 提交从 5 条 SQL 合并为 1 条锁定读，#19315 专项（SQL 削减）落地
8. [#19335](https://github.com/QwenLM/qwen-code/pull/19335) — Web Shell 侧边栏会话树嵌套层级与多选交互优化（含触屏）
9. [#19342](https://github.com/QwenLM/qwen-code/pull/19342) — 中英文设计文档标记 Rust transcript 索引为已实现并记录落地 commit
10. [#14335](https://github.com/QwenLM/qwen-code/pull/14335) — `qwen serve` 子会话完成后按可配置 TTL 自动清理（`serve.subSessionCompletionTtlHours`）

## 5. 功能需求趋势

- **性能（最热）**：会话/索引/扫描的 Rust 双轨加速、Java Session Store SQL 优化、daemon 主线程 I/O 消除——近半数活跃 issue/PR 属于性能专项
- **Linux 桌面/IDE 打包质量**：RPM 元数据、Electron 下 sharp 原生崩溃，P1 级阻塞用户安装与使用
- **沙箱与安全**：bwrap/Landlock 工具白名单补齐（web_search/web_fetch）、托管会话受限 Shell profile
- **计费可见性**：订阅额度用量查询（CLI/JSON/状态栏）
- **Web Shell / 托管 Agent 体验**：会话树交互、TTL 清理、项目上下文传递（#13057）、WebShell 能力面板对齐（#16546）

## 6. 开发者关注点

- **CI 噪音与稳定性**：CI 失败机器人 issue 累计评论数百条，E2E/Managed Agent gate 长期不稳定消耗维护精力
- **托管 Agent 可靠性**：Turns 丢失、`RECOVERY_BLOCKED` 卡死、child result relay 超时等容错路径问题反复出现
- **大 session 性能退化**：超 1 GiB transcript 处理（#16510）、大 attribution 快照触发 JS 慢路径（#19307）
- **双语文档合规**：多个设计文档缺少 zh-CN 版本，被机器人批量追踪，贡献门槛与文档一致性之间的张力
- **外部生态接入诉求**：Kling AI 官方插件申请进入 Ecosystem 列表（#19278），社区对插件市场互通期待较高

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*