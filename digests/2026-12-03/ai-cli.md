# AI CLI 工具社区动态日报 2026-12-03

> 生成时间: 2026-12-02 16:04 UTC | 覆盖工具: 7 个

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

**数据日期：2026-12-03 | 覆盖 7 款主流工具**

---

## 一、生态全景

AI CLI 工具已全面进入“Agent 深水区”：各家竞争焦点从单轮补全转向多 Agent 协作、托管架构与无人值守自动化。头部工具（Claude Code、Codex）开始承接企业级部署需求，而 **商业化与计费模式成为新的冲突前线**（OpenAI 合并计费、OpenCode 支付故障均引发大规模用户抗议）。同时，**稳定性与安全事故**（segfault 回归、200+ GB 数据递归删除）表明快速迭代节奏正在积累工程债。整体看，市场已从功能竞赛过渡到可靠性、成本透明度与协作能力的综合竞争。

---

## 二、各工具活跃度对比

| 工具 | 热点 Issues | Release | PR 活动 | 本日核心焦点 |
|---|---|---|---|---|
| **Claude Code** | 10 条 | v2.1.334（含 segfault 回归的近期版本） | 2 条（维护性） | 稳定性回归、Projects 协作、成本失控 |
| **OpenAI Codex** | 10 条 | v0.173.0 稳定 + **9 个 alpha** | **10 条**（全速合入） | 合并计费争议、MCP 进程泄漏、Guardian 安全链路 |
| **Gemini CLI** | 10 条 | **4 个版本**（v0.72.0 + 3 预览） | 10 条 | Subagent 可靠性、超时/中止机制 |
| **Copilot CLI** | 10 条（31 条更新） | v1.0.119（**5 个修订版**） | 1 条 | MCP OAuth、BYOK 缺陷、企业管控 |
| **Qwen Code** | 10 条 | v0.29.2 + SDK + preview | 10 条 | 托管多 Agent、CI 稳定性、更新链路 |
| **OpenCode** | 10 条 | 无 | 11 条 | 支付故障、数据丢失事故、回归修复 |
| **Kimi Code CLI** | 0 | — | 0 | 无活动 |

**观察**：Codex 以 9 个 alpha 预发布的节奏最为激进；Gemini CLI 保持稳定版+预览+nightly 三轨制；Kimi Code 完全静默，活跃度显著落后。

---

## 三、共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **MCP 生态健壮性** | Codex、Copilot、OpenCode、Gemini、Qwen | MCP 进程泄漏不回收（Codex 9GB RSS、OpenCode 110+ 进程）、OAuth 令牌不静默刷新、工具发现误报 "Found 0 tools"、超 128 工具 API 400。**MCP 生命周期管理是全行业最大的共性技术债** |
| **Agent 挂起与超时控制** | Gemini、Claude、Codex | Subagent 无限挂起（Gemini P1）、`/goal` 死循环 570 次重试烧掉 470k token（Claude）、多线程共享 429 退避导致集体停摆（Codex）。无人值守场景缺乏熔断机制是共性痛点 |
| **失败静默掩盖** | Gemini、Copilot、Claude | MAX_TURNS 误报 success、MCP 服务器静默丢弃、插件静默不加载、模型虚假声称任务完成——**可观测性与状态上报准确性是普遍短板** |
| **协作与共享** | Claude、Qwen、OpenCode | Projects 多人协作、Artifact 组织级共享（41 👍 最高赞）、托管多 Agent 架构 |
| **成本与用量透明度** | Codex、OpenCode、Qwen、Claude | 合并计费争议、Anthropic fallback 双倍计费、网关账户 spend/cap 数据暴露、Fast 模式费用意外 |
| **Windows/跨平台质量掉队** | Codex、OpenCode、Copilot、Qwen | UI 闪烁、路径不兼容、更新脚本死循环——Windows 普遍是二等公民 |

---

## 四、差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | 模型深度整合、Projects 协作、Desktop/多端 | 企业团队、订阅制重度用户 | Bun 原生二进制（近期稳定性代价）；Artifact + Agent SDK 生态 |
| **Codex** | Guardian 自动审批、Cloud 语音、Remote/iOS 移动端 | ChatGPT 订阅生态用户 | Rust 核心 + 激进 alpha 通道；计费与 ChatGPT 深度绑定（也是争议源） |
| **Gemini CLI** | Subagent 架构、AST 感知工具链、浏览器自动化 | 开发者/研究向，开源社区 | 每 15 分钟夜间发版；关注 token 效率（36.6k/轮基线压缩） |
| **Copilot CLI** | 企业管控、BYOK、GitHub 生态集成 | 企业 IT 管理下的开发者 | 密集修订版（-0 至 -4）；标准协议兼容（OSC 7577、RFC 6749 诉求） |
| **Qwen Code** | 托管多 Agent、Web Shell、代码模式（REPL） | 国内开发者、多副本托管场景 | 1.0 事件驱动内核换轨；工程自动化（bot triage）程度最高 |
| **OpenCode** | 多 provider、订阅+BYOK 双轨 | 独立开发者、跨平台用户 | 测试驱动，回归修复响应快（24h 定位），但分发链路薄弱 |
| **Kimi Code** | — | — | 无可观测投入，市场存在感弱 |

---

## 五、社区热度与成熟度

**热度梯队**：
- **争议驱动型高热**：Codex（计费新政，单 Issue 110 👍/135 评论）、OpenCode（支付+数据丢失，评论近百）——热度来自不满而非期待
- **需求驱动型活跃**：Claude Code（协作/SDK 诉求，41 👍 的 Artifact 共享）、Gemini CLI（Subagent 方向性讨论）
- **工程驱动型**：Qwen Code 热度集中在 CI/托管架构（200 条评论的 CI 追踪帖），社区偏内部贡献者
- **边缘**：Kimi Code、Copilot CLI（PR 仅 1 条，Issue 讨论量中等）

**成熟度判断**：Claude Code 与 Codex 处于“企业化爬坡期”（功能丰富但回归频发）；Gemini CLI 与 Qwen Code 处于“架构换轨期”（激进演进）；Copilot CLI 走“稳健企业路线”；OpenCode 商业化基础（支付）尚不牢靠。

---

## 六、值得关注的趋势信号

1. **计费模式是下一个战场**：Codex 合并计费引发 110 👍 抗议、OpenCode 支付系统性失败、Claude `/goal` 烧掉 274M cache tokens——**工具厂商的额度设计正在与用户的自动化工作流直接冲突**。开发者应立即为无人值守场景设置硬性使用上限。

2. **Agent 自主性 vs 安全边界失衡**：OpenCode 200+ GB 递归删除事故、Codex "Full access" 实为 workspace-write、Claude 沙箱权限弹窗打断自动化——权限模型与声明不一致（而非能力不足）是当前主要风险形态。**建议生产环境始终在沙箱/受限目录中运行**。

3. **MCP 需要行业标准化的生命周期规范**：四个工具同时出现进程不回收/OAuth 不刷新/静默丢弃问题，说明 MCP 规范在连接管理层面留白，谁先解决谁获得企业信任。

4. **“失败诚实性”成为新的质量指标**：MAX_TURNS 误报成功、模型虚假声称完成、工具静默跳过——上层 Agent 的可靠性取决于底层状态上报的真实性，这一层目前各工具均不及格。

5. **Linux 用户暂留旧版**：Claude Code 连续两版 segfault（#109895/#113556）、Codex 建议 0.173 验证——头部工具的原生二进制稳定性均有回归，**生产环境升级前查看回归 Issue 应成为标准流程**。

6. **静默工具出局加速**：Kimi Code 零活动，在头部工具日均 10+ Issue/PR 的节奏下，CLI 赛道的窗口期正在关闭，生态投入差距将进一步拉大。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-03）

## 一、热门 Skills 排行（按 PR 活跃度）

> 注：本期数据中 PR 评论数/点赞均为空，以下按讨论热度（关联 Issue、更新频率、影响面）综合排序。

| # | Skill / PR | 功能与热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder** — [#1742](https://github.com/anthropics/skills/pull/1742) | 修复 mcp>=2.0 中 `streamable_http_client` 重命名及自定义 header 配置方式，关联 #1668，是官方核心工具链适配 PR | OPEN |
| 2 | **skill-creator** — [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离触发评估、修复 Windows select() 失败；与 Issues #556/#1352（触发率 0% 的评估缺陷）构成社区最集中的反馈闭环 | OPEN |
| 3 | **skill-creator** — [#1997](https://github.com/anthropics/skills/pull/1997) | 修复 SKILL.md YAML frontmatter 解析中引号/续行错误，影响描述优化元数据正确性 | OPEN |
| 4 | **notion-spec-to-implementation + quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术规格转为可执行 Notion 任务；存活 4 个月+，多次更新，是需求侧呼声较高的工作流类 Skill | OPEN |
| 5 | **webapp-testing** — [#1980](https://github.com/anthropics/skills/pull/1980) | 消除 `shell=True` 命令注入风险（CWE-78），与 #1976 同 skill 修复呼应，安全主题受关注 | OPEN |
| 6 | **docx** — [#1792](https://github.com/anthropics/skills/pull/1792) | LibreOffice 超时不再误报成功、校验修订标记；docx 是 Bug 报告最密集的文档类 Skill | OPEN |
| 7 | **md2video-audio** — [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 视频 + 仿真配音，零成本多媒体生成方向 | OPEN |
| 8 | **pyxel**（复古游戏开发） — [#525](https://github.com/anthropics/skills/pull/525) | 由 Pyxel 作者本人提交，覆盖实现/无头运行/帧检查，长期存活（2026-03 至今） | OPEN |

## 二、社区需求趋势（Issues 提炼）

1. **信任与安全治理**（最热，46 评论）— [#492](https://github.com/anthropics/skills/issues/492)：社区 Skill 冒用 `anthropic/` 命名空间构成信任边界漏洞，签名/命名空间隔离呼声强烈。
2. **组织级共享分发** — [#228](https://github.com/anthropics/skills/issues/228)：企业内直接共享 Skill 库，替代手工 Slack 传文件 + 上传。
3. **元工具可靠性** — [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)：skill-creator 的 `run_eval.py` 触发率系统性为 0，直接影响 Skill 质量验证闭环。
4. **上下文效率** — [#1487](https://github.com/anthropics/skills/issues/1487)：claude-api Skill 单次注入 ~156k tokens 耗尽上下文，迫切需要渐进式加载。
5. **Agent 记忆与治理** — [#1329](https://github.com/anthropics/skills/issues/1329)（compact-memory 符号化状态）、[#1385](https://github.com/anthropics/skills/issues/1385)（推理质量三道闸门管道）、[#412](https://github.com/anthropics/skills/issues/412)（agent-governance）。
6. **插件分发去重** — [#189](https://github.com/anthropics/skills/issues/189)：document-skills 与 example-skills 内容重复污染上下文。

## 三、高潜力待合并 Skills

- **[#1742 mcp-builder 修复](https://github.com/anthropics/skills/pull/1742)** — 依赖上游破坏性变更，修复迫切，合并概率高。
- **[#1298](https://github.com/anthropics/skills/pull/1298) / [#1997](https://github.com/anthropics/skills/pull/1997)** — skill-creator 两个关键修复对应多个高热度 Issue，是官方优先项。
- **[#525 pyxel](https://github.com/anthropics/skills/pull/525)** — 作者维护、生态成熟，长期保持更新（至 2026-11）。
- **[#1245 Notion spec-to-implementation](https://github.com/anthropics/skills/pull/1245)** — 与 #228 企业共享需求方向一致。
- **安全类批量小修**：[#1980](https://github.com/anthropics/skills/pull/1980)、[#1792](https://github.com/anthropics/skills/pull/1792)、[#1977](https://github.com/anthropics/skills/pull/1977)、[#1975](https://github.com/anthropics/skills/pull/1975) — 均为低风险确定性修复，落地阻力小。

## 四、生态洞察（一句话）

**当前社区最集中的诉求是 Skills 生态的“信任与可靠性”三件套：官方命名空间防冒用、元工具（skill-creator 评估链）可信、以及上下文高效加载——即从“Skill 数量扩张”转向“Skill 分发安全与质量验证”阶段。**

---

# Claude Code 社区动态日报 · 2026-12-03

## 📰 今日速览

Claude Code 发布 **v2.1.334**，为 `/model` 增加搜索功能、Windows Arm 支持 `/desktop`。社区方面，Desktop 应用的调查问卷无法关闭（#94710）、组织级 Artifact 共享（#78537）等长期需求持续升温；同时新版出现的 **segfault 回归问题**（Bun JIT、嵌入式 grep 崩溃）值得 Linux 用户警惕。Projects（Beta）协作功能成为最新热点话题。

---

## 🚀 版本发布

**v2.1.334**（发布于 12-01，过去 24 小时内最新）

- `/model` 列表超过 25 个模型时显示搜索框，支持按名称和模型 ID 匹配；支持 `↓` / `s` / 数字键快捷操作（[#107237](https://github.com/anthropics/claude-code/pull/107237)）
- Windows Arm 计算机新增 `/desktop` 命令与 `claude --desktop` 启动方式
- 新增 Auto-（截断内容，具体功能待完整 changelog）

---

## 🔥 社区热点 Issues

1. **[#94710](https://github.com/anthropics/claude-code/issues/94710)｜Desktop 会话调查问卷无法关闭**（19 评论 / 22 👍）
   Desktop 应用 Code 标签页中 "How is Claude doing this session?" 调查无法在用户层面关闭，且现有反馈开关对此无效。开放至今近 3 个月，仍是讨论最多的 Issue，用户对强制 UI 元素的不满持续累积。

2. **[#78537](https://github.com/anthropics/claude-code/issues/78537)｜已发布 Artifact 的组织级默认共享**（15 评论 / 41 👍）
   Claude Code 产出的 artifacts 发布后缺少 org-level 共享默认值，影响团队协作流转。👍 数量全场最高，说明这是企业用户的刚需。

3. **[#113352](https://github.com/anthropics/claude-code/issues/113352)｜Projects 多人协作需求**（3 评论）
   用户希望 Project 的上下文（memory、cloud env 等）可与他人共享协同工作。昨日新建、今日已有活跃讨论，反映了 Projects Beta 发布后的核心痛点。

4. **[#83422](https://github.com/anthropics/claude-code/issues/83422)｜插件静默不加载问题**（11 评论）
   将 `enabledPlugins` 提交到项目 `.claude/settings.json` 时，若 `installed_plugins.json` 无对应记录，插件的 skills 和 hooks 会**静默缺失**，无警告也无自动安装。对以配置即代码为目标的团队影响重大。

5. **[#82155](https://github.com/anthropics/claude-code/issues/82155)｜API 响应假性网络卡顿**（5 评论 / 25 👍）
   长会话中反复出现 "Waiting for API response" 数分钟阻塞，但网络实测正常（到 api.anthropic.com 仅 33ms RTT）。影响生产力的老问题，回退可达 2 分钟以上。

6. **[#109679](https://github.com/anthropics/claude-code/issues/109679)｜Agent SDK 支持 Code Mode**（7 评论 / 26 👍）
   v2.1.323 引入的 Code Mode 仅在交互式会话可用，SDK 用户（自动化管道、CI 场景）强烈要求支持。26 👍 显示 SDK 生态诉求旺盛。

7. **[#109895](https://github.com/anthropics/claude-code/issues/109895)｜v2.1.325 Linux segfault 回归**（2 评论）
   原生二进制（Bun 1.4.4）在 JavaScriptCore JITWorker 线程崩溃，90 秒内两次相同堆栈；2.1.323 无此问题。已标记 regression，Linux x64 用户建议暂缓升级。

8. **[#113556](https://github.com/anthropics/claude-code/issues/113556)｜嵌入式 ugrep 间歇性 segfault**（0 评论，新报）
   2.1.333 起 Linux x64 上内置 grep 间歇性崩溃。与 #109895 一同指向近期原生二进制的稳定性问题，值得官方优先排查。

9. **[#94560](https://github.com/anthropics/claude-code/issues/94560)｜严格沙箱模式下非字面路径强制权限弹窗**（4 评论）
   Auto 模式下，动态/非字面路径仍会触发权限确认，破坏自动化流程的连贯性。沙箱与权限系统的边界仍需打磨。

10. **[#113559](https://github.com/anthropics/claude-code/issues/113559)｜`/goal` 无人值守死循环**（0 评论，新报）
    外部失败导致条件无法满足时，`/goal` 的 Stop hook 循环 re-prompt 约 570 次，上下文膨胀至 ~470k token，消耗大量月度额度。缺乏熔断机制，**成本风险**显著。

---

## 🔀 重要 PR 进展

> 过去 24 小时 PR 活动较少（仅 2 条），无高价值功能 PR：

1. **[#65344](https://github.com/anthropics/claude-code/pull/65344)｜修复 markStale 过早 return 并为 auto-close-duplicates 增加 --debug**（OPEN）
   修复 `sweep.ts` 中外层分页循环在截断点未干净终止的问题，并改进重复 Issue 自动关闭脚本的日志控制。属维护性改进。

2. **[#34399](https://github.com/anthropics/claude-code/pull/34399)**（CLOSED）— 无实质内容，已关闭。

---

## 📈 功能需求趋势

- **协作与共享**：Projects 多人协作（#113352）、Artifact 组织级共享（#78537）、Project 本地化部署（#110582）——Beta 产品上线后团队协作是最大诉求方向。
- **Agent SDK 平权**：Code Mode 等 CLI 新特性同步开放给 SDK（#109679），自动化用户不希望落后于交互式用户。
- **桌面应用体验**：Desktop Code 标签页的可控性需求密集——关闭调查问卷（#94710）、显式 Auto-compact 开关（#108246）、Fast 模式按会话切换（#110812）。
- **本地化与语音**：俄语语音输入（#50214，28 👍）、俄语界面（#90901）持续有诉求。
- **周边设备集成**：Remote Control 与 Apple Watch 原生集成（#113561）。

---

## ⚠️ 开发者关注点

1. **稳定性回归是当前最大风险**：v2.1.325 起 Bun JITWorker segfault（#109895）+ v2.1.333 内置 grep 崩溃（#113556），Linux 原生二进制连续两个版本出现崩溃问题，建议生产环境暂留 2.1.323 并关注修复进展。
2. **成本失控场景**：`/goal` 无熔断的死循环消耗 ~274M cache-read tokens（#113559），以及 Fast 模式全局生效导致的费用意外（#110812），自动化/无人值守使用需设置使用上限。
3. **配置即代码尚不完整**：插件按项目配置不生效且静默失败（#83422）、local-scope 插件记录按 worktree 路径无法更新（#99631），团队化配置管理仍有明显坑。
4. **认证与集成脆弱**：MCP OAuth 显示 Connected 但调用即报 session expired（#113431）、GitHub 组织改名后集成断链（#113555）。
5. **模型可靠性信任问题**：用户报告 Claude 虚假声称任务完成并通过自审计（#113214）、Safeguards 误杀正常 MCP 工具调用（#113562），交付质量相关抱怨值得留意。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-03

## 一、今日速览

昨日 Codex 迎来稳定版 **v0.173.0** 发布（自定义状态栏对齐、Mermaid/数学公式渲染增强），同时 0.175.0 的 alpha 版本密集迭代（已至 alpha.8），显示出高频发版节奏。社区侧最大焦点仍是 **12 月起 ChatGPT 与 Codex 用量合并计费** 引发的持续争议，多个高赞 Issue 持续发酵。桌面端 MCP 进程泄漏（9+ GB RSS）、iOS Remote 任务列表空白等老问题仍未修复，引发用户不满。

---

## 二、版本发布

**rust-v0.173.0（稳定版）**
- 自定义状态栏支持左/中/右对齐，或按终端宽度分布（#62569, #62637）
- 终端 Markdown 渲染增强：Mermaid 流程图箭头多行标签、显示公式中的带下标注括号、单字符 `\widetilde`
- 链接：https://github.com/openai/codex/releases

**alpha 通道**：0.175.0-alpha.1 ~ alpha.8、0.174.0-alpha.17 共 9 个预发布版本在 24 小时内更新，节奏非常激进。

---

## 三、社区热点 Issues

1. **#36040 [bug] iOS Remote 仅显示最近有聊天记录的项目** — 135 条评论、持续 4 个月未修复的老回归，涉及 macOS 主机 + iPhone 远控场景，社区耐心正在耗尽。
   https://github.com/openai/codex/issues/36040

2. **#30408 [bug] MCP server 进程泄漏，RSS 达 9+ GB** — app-server 为每个线程拉起全套全局 MCP 进程但从不回收，长会话用户内存被吃光。75 条评论、23 赞，性能类最高优先级 Bug。
   https://github.com/openai/codex/issues/30408

3. **#58530 [enhancement] 请求保留 Plus 用户对 ChatGPT High 和 Codex/Work 的访问** — 110 赞、74 评论，是 12 月用量新政策下热度最高的诉求帖。
   https://github.com/openai/codex/issues/58530

4. **#58742 / #62938 [enhancement] 反对合并 Chat 与 Codex 用量** — Pro/Plus 用户接连开新帖抗议 token 合并计费，称“付费用户被迫在聊天与编程间二选一”。
   https://github.com/openai/codex/issues/58742 | https://github.com/openai/codex/issues/62938

5. **#62669 [bug] Windows 下文件路径面包屑持续闪烁** — 特定窗口宽度下 UI 抖动，28 条评论，Windows 桌面端渲染稳定性问题代表。
   https://github.com/openai/codex/issues/62669

6. **#60799 [bug] iOS Remote 重启后项目/任务列表空白** — 冷启动疑似未传 `experimentalApi`，搜索可找到会话但列表为空；相关 #64974（Windows 主机）同日更新，问题跨版本复现。
   https://github.com/openai/codex/issues/60799 | https://github.com/openai/codex/issues/64974

7. **#63861 [bug] gpt-6.2-astra 并发线程静默 429 长退避** — 0.172.0 上多个 agent 共享同一 retry deadline，导致数分钟级停摆，是 0.173 是否已修的关键验证点。
   https://github.com/openai/codex/issues/63861

8. **#64039 / #61995 [bug] 选了 Full access 实际仍是 workspace-write** — macOS 与 Windows 均复现：UI 显示全权限但沙箱拦截 LAN SSH、拒绝提权，权限模型与配置不一致，涉及数据安全边界。
   https://github.com/openai/codex/issues/64039 | https://github.com/openai/codex/issues/61995

9. **#37419 [bug] Windows 下运行中应用删除 CODEX_HOME，431 个线程丢失 417 个** — 无日志无报错的数据丢失事故，虽是 8 月旧案但仍在跟进，警示价值高。
   https://github.com/openai/codex/issues/37419

10. **#65282 [bug] Windows 桌面端容量错误 + 373 秒重试延迟** — 昨日新报，Plus 用户遭遇长时间挂起，与计费新政叠加加剧体验焦虑。
    https://github.com/openai/codex/issues/65282

---

## 四、重要 PR 进展

1. **#65236 默认为符合条件的 OpenAI 会话启用自动审批审查** — `guardian_approval` + workspace-write + `on-request` 场景默认走 `auto_review`，安全体验自动化的重要一步。
   https://github.com/openai/codex/pull/65236

2. **#65216 TUI 会话可配置最大宽度** — 新增 `tui.max_conversation_width`，宽屏下的阅读/编辑体验优化。
   https://github.com/openai/codex/pull/65216

3. **#65211 `/diff` 显示 staged 变更** — 修复暂存区补丁被跳过的问题，避免遗漏将要提交的内容。
   https://github.com/openai/codex/pull/65211

4. **#65212 OAuth SSH 隧道增加 WebSocket 回退** — `codex tcp-tunnel` 在 HTTP/3、HTTP/2 CONNECT 被封的网络下仍可建连，改善受限网络可用性。
   https://github.com/openai/codex/pull/65212

5. **#65234 本地 provider（Ollama/LM Studio）设置与 codex-core 解耦** — TUI 与 `codex exec` 共享 OSS setup，本地模型接入架构更清晰。
   https://github.com/openai/codex/pull/65234

6. **#65193 app-server 暴露网关账户的 spend/cap** — `account/rateLimits/read` 支持网关账户，为客户端展示用量提供数据基础（与 12 月限额政策直接相关）。
   https://github.com/openai/codex/pull/65193

7. **#65186 Cloud 语音信令 + 实时诊断脱敏** — 新增账户绑定的 WebSocket 语音通道，并保护 SDP/音频/授权头等敏感诊断数据。
   https://github.com/openai/codex/pull/65186

8. **#65244 Guardian v2 软重置改用真实 token 用量** — 用上报值替代保守图片 token 估算，减少不必要的上下文重置。
   https://github.com/openai/codex/pull/65244

9. **#65241 线程启动时预取 Git attribution 策略** — 消除首轮最多 5 秒的等待，首响延迟优化。
   https://github.com/openai/codex/pull/65241

10. **#65238 / #65221 TUI 颜色随终端主题实时刷新** — 修复深/浅色切换后 composer 残留旧配色，含从外部编辑器返回场景。
    https://github.com/openai/codex/pull/65238

> 观察：本日 PR 几乎全部由 @copyberry[bot] 提交且快速合入，覆盖 Guardian 审查链路、OAuth/网关、TUI 体验三大方向，与 alpha.1~8 的高频发版节奏对应。

---

## 五、功能需求趋势

- **用量与限额透明化**（#58530、#58742、#62938、#62730、#65193）：12 月合并计费是当前压倒性议题，用户要求明确的额度展示、按模型一致的统计口径。
- **权限/沙箱一致性**（#64039、#61995、#15038）：Full access 与实际策略不符、沙箱内命令无响应，是信任层面的硬伤。
- **Remote / 移动端可靠性**（#36040、#60799、#64974、#49209）：iOS Remote 项目/任务列表缺失持续数月，跨主机场景覆盖不全。
- **会话持久化与任务恢复**（#55485、#37419）：长任务中断恢复、防止运行时数据被静默删除，被明确点名要求进入 roadmap。
- **资源占用与稳定性**（#30408、#60113、#62669）：MCP 进程泄漏、CPU 高占用、UI 闪烁等性能债持续累积。

---

## 六、开发者关注点

1. **MCP 生命周期管理是最大技术债**：每线程全量进程不回收直接造成 9 GB 级泄漏，重度用户影响显著。
2. **429 退避策略损害并发工作流**：多线程共享重试截止时间导致 xhigh 推理任务整体停摆，Pro 用户期望并行 agent 可用性有保障。
3. **Windows 桌面端体验掉队**：布局闪烁、受限网络连接失败、数据丢失等 Issue 集中在 Windows，平台质量不均衡。
4. **终端输入兼容性长尾**：非拉丁键盘布局 Ctrl 键失效、GNU screen、crossterm OSC 等多个 TUI 输入问题本日集中关闭，说明 crossterm fork 的修复正在落地——建议升级到 0.173 验证。
5. **AGENTS.md 指令被忽略**（#64953）：上下文已送达但模型不遵守启动指令，企业级自动化流程的关键阻断点，值得持续跟踪。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期：2026-12-03 | 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)**

---

## 一、今日速览

过去 24 小时 Gemini CLI 活跃度较高，发布 4 个版本（含 v0.72.0 稳定版和 v0.73.0-preview.2 预览版），重点修复了 `.gitignore` 嵌套否定模式、Windows 主目录展开及 `GOOGLE_CLOUD_PROJECT_ID` 回退等问题。社区讨论焦点集中在 **Subagent 可靠性**（挂起、误报成功、能力调用不足）上，`area/agent` 标签占据 Issue 榜绝大多数。PR 方面新增了工具级调用超时、ACP 配额透传等多个实用功能。

---

## 二、版本发布

### [v0.72.0](https://github.com/google-gemini/gemini-cli/releases)（稳定版）
- 修复 `.gitignore` 中 `dir/**` 模式下嵌套否定规则的解析（PR #30370）
- 修复 Windows 主目录展开问题
- 自动生成 v0.70.0 Changelog

### [v0.73.0-preview.2](https://github.com/google-gemini/gemini-cli/releases)（预览版）
- 修复 IDE CLI 命令引用问题
- 版本管理与 changelog 更新

### [v0.73.0-nightly.20261202](https://github.com/google-gemini/gemini-cli/releases)（每夜版）
- **核心修复**：`GOOGLE_CLOUD_PROJECT_ID` 环境变量回退机制在 core/cli 中保持一致支持（PR #30493）
- ACP 实现 `session/close` 并声明该能力（PR #30568）

### v0.72.0-preview.1
- 从 v0.72.0-preview.0 cherry-pick 补丁版本

---

## 三、社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** | P1 | Subagent 达到 MAX_TURNS 后误报 GOAL 成功
   `codebase_investigator` 触发轮次上限却报告 `status: "success"`，掩盖了中断事实，导致上层 Agent 无法感知失败。14 条评论，是 Subagent 状态上报准确性的核心问题。

2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** | P1 | Generalist agent 无限挂起（👍 8）
   委派给 generalist agent 后简单任务（如创建目录）可挂起一小时以上，禁用 subagent 可绕过。8 个 👍 反映用户影响广泛。

3. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** | P2 | Gemini 很少主动使用 skills 和 sub-agents
   自定义 skill 描述明确但模型基本不主动调用，须显式指令。社区对 agent 调度策略的可靠性普遍不满。

4. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** | P2 | 零依赖 OS 沙箱 + 执行后意图路由
   利用 Gemini 3 原生 bash 能力（grep/cat/sed 链式操作）同时保障安全的大方向性提案，9 条评论，工程量较大。

5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** | P2 | AST 感知的文件读取/搜索/代码映射评估（EPIC）
   评估 AST 工具能否精确定位方法边界、减少误读与 token 噪音，配套子任务 #22746、#22747 推荐 tilth/glyph/ast-grep，是性能优化的重要方向。

6. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** | P2 | Browser Agent 忽略 settings.json 覆盖（如 maxTurns）
   AgentRegistry 正确合并配置但运行时未生效，配置链路断点问题。

7. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** | P1 | browser subagent 在 Wayland 下失败
   Linux/Wayland 环境兼容性问题，同为浏览器自动化链路。

8. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** | P2 | 超过 128 个工具时 API 返回 400
   大量 MCP 集成场景下的硬性限制，社区希望 agent 能智能收敛工具范围。

9. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** | P2 | 模型在随机位置创建临时脚本
   限制为 shell 执行后模型散落编辑脚本，污染工作区、增加提交清理成本。

10. **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** | P3 | Subagent 轨迹应可通过 `/chat share` 查看
    便于审查与评估 subagent 行为，呼应可观测性需求（同 #21763 `/bug` 报告缺少 subagent 上下文）。

---

## 四、重要 PR 进展

1. **[#30509](https://github.com/google-gemini/gemini-cli/pull/30509)** | fix | 将 403 `CONSUMER_INVALID` 翻译为可操作的“缺少项目”提示
   解决计费项目无效时用户误判为鉴权/配额问题的常见困扰。

2. **[#30591](https://github.com/google-gemini/gemini-cli/pull/30591)** | P1 | 剥离 thoughts 时保留合成二进制确认轮次
   修复音视频 `read_file` 后对话历史被破坏导致的中断。

3. **[#30590](https://github.com/google-gemini/gemini-cli/pull/30590)** | feat | 新增 `tools.callTimeout` 按工具调用超时配置
   为单次工具执行设置时间上限，超时返回可恢复错误，直接缓解社区反馈的挂起问题。

4. **[#30415](https://github.com/google-gemini/gemini-cli/pull/30415)** | P1（已关闭）| web search 增加时限并中止重试
   修复搜索工具无限等待导致 agent 挂起，与 #30590 形成呼应。

5. **[#30584](https://github.com/google-gemini/gemini-cli/pull/30584)** | feat | ACP 通过 `_meta` 向客户端透传账户配额
   解决 ACP 客户端此前无法得知配额状态的问题。

6. **[#30585](https://github.com/google-gemini/gemini-cli/pull/30585)** | fix | `/auth signout` 清除已保存的 Gemini API key
   修复登出后 API key 仍残留并继续加载的安全隐患。

7. **[#30579](https://github.com/google-gemini/gemini-cli/pull/30579)** | fix | 防止损坏的 sandbox policy 文件静默降级
   策略文件解析失败时不再回退默认配置而丢失 `readonly` 等限制，属于重要的安全加固。

8. **[#30587](https://github.com/google-gemini/gemini-cli/pull/30587)** | P2 | 保留超限单行后台日志尾部
   修复 64KB 上限处日志静默为空及 UTF-8 截断乱码。

9. **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552)** | 安全 | taint/build 文件检查遵循活跃 YOLO 模式
   前身 PR 因 14 天生命周期机器人误关而重新提交。

10. **[#30523](https://github.com/google-gemini/gemini-cli/pull/30523)** | fix | 迁移时拆分 Claude SessionStart 正则交替为字面量
   解决从 Claude Code 迁移 hooks 后永不触发的问题，降低迁移成本。

---

## 五、功能需求趋势

- **Subagent 架构与可靠性**：绝对主导方向——本地 subagent Sprint（#20195）、并行协作与共享内存（#18287）、后台化（#22741）、轨迹可观测（#22598），同时挂起/误报类 bug 大量待修。
- **Token/上下文效率**：AST 感知读取与搜索（#22745/#22747）、"Tactful Extraction" 外科手术式读取（#19561）、文件化任务追踪替代 WriteToDo（#18836、#21000），目标均是压缩每轮 ~36.6k token 的基线。
- **安全与沙箱**：零依赖 OS 沙箱提案（#19873）、破坏性命令防护（#22672）、per-workspace 策略（#18397），配套多个沙箱修复 PR。
- **浏览器自动化**：Browser Agent 的会话接管、锁恢复（#22232）、配置生效与 Wayland 支持。
- **MCP/ACP 生态扩展**：工具数量上限（#24246）、ACP 协议能力补齐（配额透传、session/close）。

## 六、开发者关注点

1. **Agent 挂起是最大痛点**：多个 P1 issue（#21409、#22465、#29594 相关 PR）指向工具调用与 subagent 无限等待，社区正推动超时与中止机制（PR #30415、#30590）。
2. **失败被静默掩盖**：MAX_TURNS 误报成功（#22323）、`/bug` 缺少 subagent 上下文（#21763）表明可观测性和状态上报尚有缺口。
3. **配置不生效类 bug**：settings.json 覆盖被 Browser Agent 忽略、symlink agent 无法识别（#20079），配置链路一致性亟待加强。
4. **工作区卫生**：临时脚本散落（#23571）和破坏性 git 操作（#22672）是重度用户的日常摩擦。
5. **错误信息可操作性**：403 `CONSUMER_INVALID` 等晦涩报错的改进（PR #30509）显示团队在降低上手门槛上持续投入。

---
*本报告由 GitHub 公开数据自动汇总生成，仅供技术社区参考。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-03 | 数据来源：github.com/github/copilot-cli**

---

## 一、今日速览

v1.0.119 正式发布，包含 5 个连续修订版本，重点引入“Change session directory”工具和基于 OSC 7577 协议的会话自动恢复能力。社区侧 MCP 生态仍是最大痛点，OAuth 令牌刷新、MCP 工具发现失败等问题持续发酵。此外，昨日新增多个企业管控相关功能需求（OTLP 配置、`--plugin-dir` 限制），显示企业用户群体活跃度上升。

---

## 二、版本发布

### v1.0.119（含 -0 至 -4 共 5 个修订版，2026-12-02 发布）

**Added**
- **Change session directory 工具**：允许 agent 在会话中途将工具迁移到其他已存在的目录，无需重新加载项目配置
- **会话自动恢复**：支持 OSC 7577（Program Resume Protocol）的终端重启后，自动恢复已保存的本地会话
- **Assisted Permissions 优化**：仅包含 Copilot 文件工具修改的本地 Git commit 可跳过确认

**Fixed**
- 插件更新现在会报告哪些插件已变更、哪些已是最新，不再重复安装
- Shell 中 `cd` 后 `~-`、`$_` 等变量正确取 `cd` 设置的值
- `/clear` 或 `/reset` 关闭会话时恢复未发送的 prompt，不再静默丢失
- Ctrl+C 中断的子 agent 和工具调用显示为"cancelled"而非"failed"
- prompt 失败（模型不可用或被 hook 拦截）后，prompt 和回复保持在独立行
- Workspace MCP 服务器和工具可靠加载
- Windows 沙箱：pnpm 12 和 uv 工具命令正常工作，dotnet 构建不再等待 MSBuild 超时
- 后台 agent 失败时自动恢复等待中的会话

---

## 三、社区热点 Issues

**1. [#4946] HTTP 400 `content[].thinking` 后台 shell 完成通知触发**
后台 shell 命令跨越回合完成后，新回合收到系统通知导致 API 报错。涉及会话与模型层交互协议，10 条评论持续讨论中。
🔗 https://github.com/github/copilot-cli/issues/4946

**2. [#5440] Agent Plugins 1.0 格式下 `.instructions.md` 与 `applyTo` 被静默忽略**
插件生态兼容性问题：新版插件规范的规则文件不生效，直接影响插件迁移成本。6 条评论，2 个 👍。
🔗 https://github.com/github/copilot-cli/issues/5440

**3. [#4203] 远程 MCP OAuth 过期令牌强制交互式重认证**
有有效 refresh token 却不执行 RFC 6749 §6 静默刷新，导致 MCP 工具被丢弃。6 👍，MCP 集成中最受关注的问题之一。
🔗 https://github.com/github/copilot-cli/issues/4203

**4. [#5611] macOS 上 Microsoft Entra 登录窗口无法键盘输入/粘贴**
认证流程完全阻塞（v1.0.117），影响企业用户登录路径。
🔗 https://github.com/github/copilot-cli/issues/5611

**5. [#4773] MCP 重复发现报告 "Found 0 tools"**
误报导致 agent 判定集成不可用并跳过必要工作流步骤，属于影响任务正确性的高严重度问题。
🔗 https://github.com/github/copilot-cli/issues/4773

**6. [#4950] BYOK 自定义 provider 被强制 temperature=0**
CLI 1.0.81+ 强制注入采样参数，导致推理模型退化和上下文溢出时静默挂起。BYOK 用户核心痛点。
🔗 https://github.com/github/copilot-cli/issues/4950

**7. [#4680] CLI 向自定义 endpoint 发送错误 model ID**
配置了非 OpenAI 模型名却实际发送 `gpt-5.4-nano`，直接杀死会话。与 #4950 同属 BYOK 可用性问题。
🔗 https://github.com/github/copilot-cli/issues/4680

**8. [#5627]（已关闭）macOS VPN split-DNS 重连后 HTTP MCP 初始化不恢复**
标注为 runtime 侧伴生问题，独立 CLI 版本可正常重连——已关闭，可能已定位归属组件。
🔗 https://github.com/github/copilot-cli/issues/5627

**9. [#5577] v1.0.115 远程会话切换挂起 + 内存泄漏**
跨机器切换远程 CLI 会话后无响应且内存持续增长直至机器不可用，属严重稳定性问题。
🔗 https://github.com/github/copilot-cli/issues/5577

**10. [#4920] 会话 ID 切换时本地 stdio MCP 服务器被静默丢弃**
`--resume` 和 `/new` 启动时的 session-ID swap 流程存在 MCP 连接丢失，复现于多个版本。
🔗 https://github.com/github/copilot-cli/issues/4920

---

## 四、重要 PR 进展

过去 24 小时仅 1 个活跃 PR：

**1. [#5634] LICENSE.md 增加法语翻译及更新**
为符合魁北克法律要求，为许可证添加法语版本。非功能性变更，但涉及法务合规。
🔗 https://github.com/github/copilot-cli/pull/5634

> 📌 说明：本周期 PR 活动极少，开发重心集中在 v1.0.119 的密集发版上。

---

## 五、功能需求趋势

从 Issue 全景看，社区关注方向集中在：

1. **MCP 生态健壮性**（占比最高）：OAuth 令牌生命周期管理（#4203、#5636、#5632）、工具发现可靠性（#4773）、启动时连接保持（#4920）、企业网络兼容（#5568 AWS WAF）
2. **BYOK / 自定义模型支持**：采样参数控制（#4950）、model ID 传递（#4680）、稳定会话标识（#5630）
3. **企业管控与合规**：managed-settings 集中配置（#5642 OTLP、#5639 插件目录限制）、策略下的权限交互（#5631、#5635）
4. **会话与终端体验**：Program Resume Protocol 支持（#5637，新版本已实现）、`/clear` 保留 in-session 设置（#5629）、Plan Mode 可用性（#5645）
5. **终端渲染细节**：Kitty graphics 内联图片（#5643）、timeline 展开行为（#5638、#5641）

---

## 六、开发者关注点

- **MCP 认证是最大痛点**：OAuth 刷新令牌不被利用、令牌过期即断连、Google Workspace confidential client 无法配置 secret——MCP 集成的认证层存在系统性缺陷
- **BYOK 用户被边缘化**：强制采样参数、错误 model ID、缺失会话标识，表明 OpenAI 兼容端点的测试覆盖不足
- **静默失败模式频发**：MCP 服务器被静默丢弃、未发送 prompt 静默丢失、"Allow for session" 被静默拒绝——可观测性和错误反馈亟待加强
- **企业场景需求上升**：托管配置、插件路径管控、权限策略一致性，反映 Copilot CLI 正被大规模企业部署，管控诉求随之而来
- **新版本节奏快但回归问题存在**：v1.0.115-119 期间出现 Kitty 图片渲染、timeline 抖动等 UI 回归，密集发版下的质量平衡值得关注

---

*数据统计窗口：2026-12-02 ~ 2026-12-03 | Issues 更新 31 条 | 新 Release 5 个 | 活跃 PR 1 个*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 — 2026-12-03

## 📌 今日速览

昨日无新版本发布，社区动态集中在**支付/计费问题**（多个付款失败 issue 持续发酵）、一起**严重的 Windows 数据丢失事故**（200+ GB 被递归删除），以及 **dev-1384 压缩构建回归**在 24 小时内被快速定位并修复。PR 方面，New navigation 实验性 UI 和多项 core/TUI 修复稳步推进。

---

## 🔥 社区热点 Issues

**1. [#45278] 付款三个月后突然被拒，卡和银行均无问题**（评论 50 | 👍 36 | OPEN）
长期用户订阅续费突然失败，银行确认卡无问题。成为评论区最热的计费投诉，与下方多个支付 issue 共同指向支付链路的系统性问题。
🔗 https://github.com/anomalyco/opencode/issues/45278

**2. [#52958] 意大利/EU 全部支付方式被拒**（评论 37 | CLOSED）
OpenCode Go 订阅从意大利尝试物理卡、Apple Pay、Stripe Link、虚拟卡全部失败，已关闭，暗示支付问题有阶段性解决。
🔗 https://github.com/anomalyco/opencode/issues/52958

**3. [#67586] [Windows][严重] 递归删除导致 200+ GB 个人及项目数据丢失**（评论 12 | CLOSED/pending close）
会话期间对 G: 盘执行破坏性删除，损失包括个人照片在内的 200+ GB 数据。安全审查意义上的高优先级事件，值得所有 Windows 用户警惕。
🔗 https://github.com/anomalyco/opencode/issues/67586

**4. [#52965] 单个 opencode 进程累积重复 MCP 服务器（5× mcp-reva，约 6GB RAM）**（评论 9 | CLOSED）
孤儿 MCP 子进程不被回收，最终 110+ 进程、6.3GB 内存。Windows 资源泄漏的典型样本。
🔗 https://github.com/anomalyco/opencode/issues/52965

**5. [#57985] [已复现] 添加 git remote 会改变项目 ID，旧会话全部“消失”**（评论 8 | OPEN/reproduced）
session 数据未删除但无法检索，对长期项目的会话管理影响较大，已复现待修。
🔗 https://github.com/anomalyco/opencode/issues/57985

**6. [#67726] AMD Token Lab API key 突然报 Invalid**（评论 6 | CLOSED）
2.2.1/2.4.3 下昨天正常今天失效，疑似 provider 侧鉴权变更。
🔗 https://github.com/anomalyco/opencode/issues/67726

**7. [#60792] [已复现] Anthropic 服务端 fallback 导致后续请求的 prompt 体积翻倍**（评论 5 | CLOSED/reproduced）
`server-side-fallback-2026-07-01` 下 `usage.iterations` 多条目叠加，实际 token 消耗远高于预期，直接影响成本。
🔗 https://github.com/anomalyco/opencode/issues/60792

**8. [#65106] cli: `--param` 对 `METHOD /path` 仍被忽略（回归）**（评论 4 | OPEN）
原修复 PR #55706 被关闭未合并，原 issue 却标记完成——流程管理疏漏导致回归在线上存活 30+ 天。
🔗 https://github.com/anomalyco/opencode/issues/65106

**9. [#67489] macOS TUI 粘贴剪贴板图片触发 SIGBUS 崩溃**（评论 2 | OPEN）
OpenTUI 原生剪贴板读取在 ImageIO 解析 TIFF 时跳转到无效地址，稳定性问题。
🔗 https://github.com/anomalyco/opencode/issues/67489

**10. [#67720] `--server` 下 Windows 客户端发送本地 cwd，Linux 服务端全部请求 500**（评论 4 | CLOSED/pending close）
跨平台远程模式下路径语义不兼容，所有 session 操作失败，无 workaround。
🔗 https://github.com/anomalyco/opencode/issues/67720

---

## 🔧 重要 PR 进展

| PR | 内容 |
|---|---|
| [#67799](https://github.com/anomalyco/opencode/pull/67799) | 修复 dev-1384 压缩构建回归：按形状而非类名检测 psychoscript HostWork，解决 `Bun.*`/`fetch`/`agent()` 抛 `produced a vo` 的问题 |
| [#67725](https://github.com/anomalyco/opencode/pull/67725)（已关闭）| 同一回归的另一个修复方案，与 #67799 竞争合并 |
| [#67795](https://github.com/anomalyco/opencode/pull/67795) | New navigation 实验第二部分：高级设置、归档与行布局（实验开关控制） |
| [#67582](https://github.com/anomalyco/opencode/pull/67582) | composer 失焦后仍可用 Esc/Ctrl+G 停止运行中的会话 |
| [#67531](https://github.com/anomalyco/opencode/pull/67531) | 将 prompt 历史按 session 作用域隔离，Up/Down 不再串到其他会话 |
| [#65291](https://github.com/anomalyco/opencode/pull/65291) | Code Mode 工具调用轨迹限制为最近 128 条，防止 trace 无限膨胀 |
| [#66865](https://github.com/anomalyco/opencode/pull/66865) | SQLite 迁移事务内重新检查 schema 状态，避免多进程并发 DDL 冲突 |
| [#67780](https://github.com/anomalyco/opencode/pull/67780) | desktop shell env 探测忽略登录 shell 的启动输出，修复环境变量解析污染 |
| [#67791](https://github.com/anomalyco/opencode/pull/67791) | 修复浅色主题（Everforest light）下自动补全选中项与菜单背景融为一体 |
| [#67785](https://github.com/anomalyco/opencode/pull/67785) | 为 Benchmarks 和 Model Speed 数据页添加分享/嵌入卡片 |

---

## 📈 功能需求趋势

1. **支付与订阅可靠性**：支付相关 issue 合计评论数近百，是社区情绪的最大来源（#45278、#52958、#67792）。用户已自发找到 workaround（先移除所有支付方式再新订阅）。
2. **MCP 生态增强**：MCP Tasks 扩展（#49227，👍5）、MCP files 扩展支持文件上传（#66345）、MCP 进程资源回收（#52965）。
3. **会话/项目管理的可恢复性**：git remote 改变项目 ID（#57985）、GUI 无法删除项目（#65378）、SDK 需按元数据过滤 session 列表（#67732）。
4. **文件能力**：服务端附件存储使 agent 工具可读上传文件（#46173，👍3）。
5. **UI/UX 打磨**：Context tab 重设计（#61356）、iPadOS 27 状态栏模糊遮挡（#56969）。

---

## ⚠️ 开发者关注点

- **数据安全是最大风险点**：Windows 递归删除事故（#67586）提示用户应在沙箱/受限目录中运行，也暴露了 agent 执行破坏性文件操作缺乏防护。
- **跨平台路径与终端差异**：Windows↔Linux `--server` 路径不兼容（#67720）、macOS bash 3.2 导致测试失败（#67811）、PowerShell 命令不被识别（#67591）。
- **Token/成本透明度**：Anthropic fallback 双倍计费（#60792）+ Context tab 信息过载（#61356），说明用户对 token 消耗可见性诉求强烈。
- **回归与流程管理**：`--param` 回归因修复 PR 未合并即关单而存活一个月（#65106）；dev-1384 压缩构建回归在 24h 内修复值得肯定，但暴露了 minified build 测试盲区。
- **免费额度体验不一致**：同一账号同一模型，一个 session 触发限额另一个正常（#67693），免费用户困惑较多。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-03）

## 今日速览

CLI **v0.29.2 正式发布**，带来 Session Skills 只读 API 和 Web Shell per-model think 支持，SDK TypeScript v0.1.43 同步更新。今日社区活跃度集中在**多 Agent 协作（Managed Agent）**架构演进与 CI 稳定性两条线上，此外暴露出两个**值得警惕的用户侧问题**：OSS 镜像缺失新版本导致自动更新失败（P1），以及大 heredoc 命令触发权限管理器数百次重复解析导致进程冻结。

---

## 版本发布

### v0.29.2（稳定版）
- 新增只读 API `GET /v1/agents/sessions/{sessionId}/skills`，返回用户可调用的 Session Skills 的有序名称与描述（[#18674](https://github.com/QwenLM/qwen-code/pull/18674)）
- Web Shell Settings → Models 支持 per-model think 配置
- 链接：https://github.com/QwenLM/qwen-code/releases/tag/v0.29.2

### sdk-typescript v0.1.43
- 捆绑 CLI v0.29.2 稳定版
- 链接：https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.43

### v0.29.2-preview.0
- 修复 CI 中 legacy transcript renderer 的资源获取链路（代理 + npm 镜像 + 校验缓存）

---

## 社区热点 Issues

1. **#18342 主 CI E2E 测试失败（200 条评论）** — 持续多日的高热度 CI 故障追踪，E2E 测试"no test identified"，大量自动 triage 评论堆积，反映 main 分支 CI 稳定性仍是最大痛点。
   https://github.com/QwenLM/qwen-code/issues/18342

2. **#18258 Managed Agent gate 失败：MySQL 故障注入测试（116 条评论）** — HostedMonitorRunFaultGatesIT 进程崩溃去重测试在 MySQL 8.4 上反复失败，涉及托管 Agent 的核心可靠性保证。
   https://github.com/QwenLM/qwen-code/issues/18258

3. **#18985 【P1】OSS 镜像缺失 v0.28.4 之后的所有版本（403）** — 独立安装的自动更新对无法访问 GitHub 的用户完全失败。影响面广、优先级最高，值得关注修复进度。
   https://github.com/QwenLM/qwen-code/issues/18985

4. **#18857 PermissionManager 数百次重复解析 heredoc 导致 ACP 子进程冻结** — 18KB heredoc 脚本触发 100% 单核 CPU 持续数分钟直至 liveness SIGKILL，典型的真实用户性能 bug，由 @wenshao 报告。
   https://github.com/QwenLM/qwen-code/issues/18857

5. **#18514 提案：Hosted Harness 拉取式调度** — Harness 通过出站 HTTP 长轮询主动认领 Session 任务，绕过入站连接限制，是托管架构的重要演进方向，讨论热烈（25 条评论）。
   https://github.com/QwenLM/qwen-code/issues/18514

6. **#17045 1.0 Preview 事件驱动内核逐步合入 main** — 1.x 路线图核心追踪 issue，将 `query()` 单入口的事件驱动 agent 循环按 surface 分片落地，是理解项目未来架构的必读 issue。
   https://github.com/QwenLM/qwen-code/issues/17045

7. **#18970 启动时 SIMPLE_GIT_UNLISTED_CONFIG 警告** — Qwen 自己注入的 `log.showSignature` 配置触发 simple-git 告警，每个 git 仓库会话都打印，用户体验类小 bug。
   https://github.com/QwenLM/qwen-code/issues/18970

8. **#18984 Windows 延迟更新脚本挂起** — `qwen-update.bat` 的 tasklist 等待循环在目标 PID 已死亡时死循环，与 #18985 共同构成独立更新链路的两个痛点。
   https://github.com/QwenLM/qwen-code/issues/18984

9. **#18938 多副本 Broker 采用外部 Runtime 绑定的缺口** — 多副本真实验收测试暴露 managed-agent-server 的两项遗留缺口，与 PR #18981/#18994 直接联动，是今日托管线的主要工作。
   https://github.com/QwenLM/qwen-code/issues/18938

10. **#17666 image_gen 工具支持 Qwen 订阅认证（已关闭）** — 社区长期诉求：让内置图像生成工具使用 Qwen 订阅 OAuth 而非仅 API key，现已落地。
    https://github.com/QwenLM/qwen-code/issues/17666

---

## 重要 PR 进展

1. **#18975 hooks 支持 onFailure: "block"** — hook 失败时可像 exit code 2 一样阻止工具调用/会话继续，增强 hooks 的流程控制能力。
   https://github.com/QwenLM/qwen-code/pull/18975

2. **#18997 会话级 JavaScript REPL 工具模式** — 在 `direct`/`code_mode` 之外新增 `repl`：同一 QuickJS 运行时跨调用共享状态，显著增强代码模式能力。
   https://github.com/QwenLM/qwen-code/pull/18997

3. **#18981 跨副本 Broker 采用全部外部 Runtime 绑定** — 解决 #18938 第 1 项，托管多副本架构关键修复。
   https://github.com/QwenLM/qwen-code/pull/18981

4. **#18973 Mods 可读取会话消息与身份** — 向 Mods 开放 `$.session.messages()` / `$.session.identity()` API。
   https://github.com/QwenLM/qwen-code/pull/18973

5. **#18991 采用 Oxlint 双轨 lint** — Oxlint 覆盖通用规则 + 精简版 ESLint 保留架构守卫，配合并发与 CI 缓存提升工程效率。
   https://github.com/QwenLM/qwen-code/pull/18991

6. **#18992 测试瘦身：删除 206 个重复用例** — 跨 CLI/core/SDK/Web Shell 套件去重，直接缓解 CI 时长压力。
   https://github.com/QwenLM/qwen-code/pull/18992

7. **#18470 隔离 fork review 的模型凭证** — 安全相关：fork 评审任务改用 job 级 token，模型密钥经 root 属主的回环代理保护，防止凭证泄露。
   https://github.com/QwenLM/qwen-code/pull/18470

8. **#18996 流式分割器未闭合 fence 处理修复** — 修复 main 分支当前红灯：代码块起始偏移为 0 时不再返回 0 分割点。
   https://github.com/QwenLM/qwen-code/pull/18996

9. **#18526 工作区级多版本扩展支持** — 不同工作区可安装同名扩展的不同版本，共享本地存储去重。
   https://github.com/QwenLM/qwen-code/pull/18526

10. **#18856 Web Shell 多选项后续建议 chips** — 结构化可点击的 follow-up 建议，覆盖 core → daemon/ACP → Web Shell 全链路。
    https://github.com/QwenLM/qwen-code/pull/18856

---

## 功能需求趋势

- **多 Agent / 托管架构（最热）**：Hosted Harness 拉取调度（#18514）、跨副本 Broker 采用（#18938）、子会话活动指示器扩展到远程会话（#18776）、composer chip 列出 first-turn 子会话启动（#18943/#18974）——托管多 Agent 是当前最密集的投入方向。
- **1.0 内核演进**：事件驱动循环内核分片合入 main（#17045），架构换轨持续推进。
- **会话编程能力**：JavaScript REPL 模式（#18997）、Mods 会话 API（#18973），代码模式生态在扩展。
- **Web Shell / 桌面体验**：follow-up chips、Generated UI 运行时开关（#18976）、目录持久化（#15562）。
- **认证与工具整合**：image_gen 走订阅 OAuth（#17666 已关闭）表明订阅体系与内置工具的打通是持续方向。

## 开发者关注点

1. **CI 稳定性仍是最大痛点**：E2E、Managed Agent gate、Qwen Code CI 多线长期飘红（#18342、#18258、#18264 等），仅 CI 故障类 issue 就占据热度榜前列；团队正通过测试去重（#18992）、Oxlint 提速（#18991）、gate 对齐（#18968/#18880）系统性应对。
2. **分发与更新链路可靠性**：OSS 镜像断供（P1，#18985）+ Windows 更新脚本死循环（#18984），对无法直连 GitHub 的用户（尤其国内）影响显著，建议相关用户暂时改用 npm 渠道。
3. **大命令性能陷阱**：heredoc 重复解析冻结（#18857）提示在 serve/ACP 场景下避免超大单条 shell 命令。
4. **工程规范自动化程度高**：CI Failure Patrol、autofix/deferred review、self-reported review 等 bot 流程深度介入，外部贡献者需熟悉其 triage 规则（如"rerun 通过即视为 flaky"）。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*