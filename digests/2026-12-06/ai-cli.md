# AI CLI 工具社区动态日报 2026-12-06

> 生成时间: 2026-12-06 01:39 UTC | 覆盖工具: 7 个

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

**报告日期：2026-12-06 | 基于 7 款主流 AI CLI 工具过去 24 小时社区动态**

---

## 1. 生态全景

AI CLI 工具已全面进入 **Agent 化深水区**：subagent/多智能体编排成为所有头部工具的主线战场（Gemini CLI 的子代理 Sprint、Qwen Code 的 Managed Agent、OpenCode 的前台 subagent 呼声、Codex 的并发度调整）。同时，**安全与权限边界的精细化**成为新的共性痛点——从 Claude Code 的 amazon.com 服务端封锁到 OpenCode 的审批弹窗抢焦点，各工具都在安全拦截、权限模型与误报治理上承压。迭代节奏分化明显：Codex 单日 9 个 alpha 领跑，Gemini/Qwen 保持 nightly 稳定推进，Claude Code 与 Copilot CLI 则更倾向稳定发布、问题导向修复。

---

## 2. 各工具活跃度对比

| 工具 | 今日热点 Issues | 活跃 PR | Release | 活跃度定性 |
|---|---|---|---|---|
| **OpenAI Codex** | ~10 条（含 95 评论/127👍 的限额议题） | 12+ 条（多个合并） | **9 个 alpha**（0.176.0-alpha.14→22） | 🔥 极高，激进迭代 |
| **Gemini CLI** | 10 条（4 条 P1） | 12+ 条（含安全修复） | 1 个 nightly | 🔥 高，双轨推进 |
| **Qwen Code** | 10 条（3 条连锁新缺陷） | 10 条（3 条合入） | 无 | 🔥 高，工程化深挖 |
| **OpenCode** | 10 条 | 10+ 条（大型重构系列） | 无 | 中高，架构演进期 |
| **Claude Code** | 10 条（1 个 67 评论回归事件） | 1 条（已关闭） | 无 | 中，被动响应为主 |
| **Copilot CLI** | 9 条 | 1 条 | 无 | 中低，质量修复期 |
| **Kimi Code CLI** | 0 | 0 | 无 | 静默 |

**注**：Kimi Code CLI 无任何活动，可能处于低维护或内部迭代状态，生态健康度需持续观察。

---

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **Subagent/多智能体可靠性** | Gemini、Qwen、OpenCode、Codex | Gemini 子代理误报成功/挂起（#22323、#21409）；Qwen 无附加子会话死锁（#19252-54）；OpenCode 40 评论要求恢复前台 subagent（#64073）；Codex 支持会话内调整并发度 |
| **安全拦截误报与可解释性** | Claude Code、Codex、Gemini | Claude 封锁 amazon.com 无法覆盖；Codex 合法 QA/编译器工作被 4+ 条误判；Gemini 修复不可信命令标志误报（#30608） |
| **Agent 执行安全/破坏性命令防护** | Claude Code、Gemini、OpenCode、Qwen | Claude 两起 rmtree/$HOME 数据丢失；Gemini 调研 OS 级沙箱+意图路由（#19873）；OpenCode 审批弹窗抢焦点（high severity）；Qwen transcript 权限加固 |
| **上下文/Token 效率** | Codex、Gemini、Copilot CLI | Codex 延迟加载工具与环境上下文双 PR；Gemini AST 感知读取提案 + 压缩死循环熔断；Copilot CLI auto-compaction 抖动回归 |
| **Windows 平台兼容性** | Claude Code、Codex、OpenCode、Qwen | OpenCode 三次重报闪黑窗；Codex 约 1/3 热点 issue 带 windows-os 标签；Claude WebFetch 串号；Qwen detached 进程输出丢失 |
| **MCP 生态兼容性** | Gemini、Copilot CLI、OpenCode | Gemini 三个协议合规 PR；Copilot OAuth discovery 丢 headers/redirect path；OpenCode 插件热重载拆毁 MCP 管道 |

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | 浏览器自动化（Claude in Chrome）、企业工作流 | 深度绑定 Anthropic 生态的重度用户 | 服务端策略驱动，本地 CLI+浏览器扩展，节奏偏稳但策略透明度不足 |
| **OpenAI Codex** | 推理强度/并发等会话参数动态化、token 瘦身 | ChatGPT 订阅用户（Plus/Pro/Work） | Rust 核心 + 极速 alpha 迭代，订阅分层商业模型 |
| **Gemini CLI** | Agent 框架系统性建设、MCP 合规 | 开源社区 + 企业 Code Assist 用户 | 开源、社区贡献活跃、nightly 稳定推进 |
| **Copilot CLI** | 企业 Entra/远程环境/ACP 编辑器集成 | GitHub/微软企业生态用户 | 捆绑桌面应用 + SDK 嵌入双形态，质量修复期 |
| **Qwen Code** | `qwen serve` 无头高并发、Managed Agent 规模化 | SDK/调度场景的工程化重度用户 | 2000 Session 级压测、平台拆分依赖、bwrap 轻量沙箱 |
| **OpenCode** | Provider 多元化（Google AI Ultra 等）、桌面体验 | 开源多模型用户 | `@opencode/ai` 架构重构、事件驱动 v2，处于架构换血期 |

---

## 5. 社区热度与成熟度

- **最活跃**：OpenAI Codex —— 单日 9 个 alpha + 12+ PR 合并 + 限额议题 127👍，处于**最激进的快速迭代阶段**，但也伴随回归频发（Windows 更新回归 #62943）。
- **稳步高活跃**：Gemini CLI 与 Qwen Code —— 均保持 issue/PR 双侧均衡，外部贡献者提交修复的比例高，社区共建模式健康。但 Qwen 的 CI 主线失败持续 11 天（233/170 条评论），暴露**基础设施可靠性短板**。
- **热度高但被动**：Claude Code —— 事件驱动型活跃（amazon.com 封锁引爆），过去 24 小时仅 1 条已关闭的自动化 PR，修复响应节奏与社区热度不匹配。
- **修复期**：Copilot CLI —— 连续三个版本回归，issue 互动量中等，处于质量巩固阶段。
- **边缘化风险**：Kimi Code CLI 零活动。
- **成熟度信号**：越成熟的社区越关注**契约稳定性**（Claude #112360 JSON 输出悄然变更、Qwen 外部贡献合入缓慢），说明下游自动化依赖已形成，工具正从“玩具”变为“基础设施”。

---

## 6. 值得关注的趋势信号

1. **安全边界从“拦截”转向“可解释、可覆盖”**：Claude 的 amazon.com 封锁和 Codex 的安全误判共同表明，硬性拦截正在伤害付费重度用户。下一阶段竞争点是**透明的拦截原因 + 用户级覆盖 + 白名单机制**。

2. **Agent 权限的交互设计即安全**：OpenCode 审批弹窗抢焦点（high severity）与 Claude 两起 data-loss 事件指向同一结论——对递归删除、路径变量解析需要**强制验证或硬性拦截**，审批 UI 的焦点管理本身是攻击面。

3. **Token 效率成为工程化主线**：Codex 的延迟加载组合拳、Gemini 的 AST 感知读取和压缩熔断、Copilot 的压缩抖动回归，反映“每 token 产出质量”焦虑已从模型层下沉到工具层工程。

4. **无头/无附加场景是规模化分水岭**：Qwen 的 2000 Session 压测与三连发死锁缺陷说明，`serve` + SDK 无人值守调度正成为企业级采用的关键路径——**谁先解决 headless 生命周期管理，谁拿下生产市场**。

5. **`--json` 输出已是公共契约**：Claude #112360 提醒所有团队——CLI 输出变更必须走弃用流程，且应**避免在生产脚本中依赖未声明的输出格式**。

6. **对开发者的实操建议**：
   - 使用 Claude in Chrome 且依赖 Amazon 工作流的用户暂无 workaround，需跟踪 #114233
   - 暂缓升级 Copilot CLI 桌面端 1.6.x（Sandbox 超时回归）
   - Codex alpha 版本不宜直接用于生产；SDK 集成方锁定版本并回归测试可观测性
   - Windows 用户在所有工具上均为高风险群体，关键工作流建议保留 Linux/macOS 备选

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（截至 2026-12-06）

## 一、热门 Skills 排行（按关注度/活跃度）

| # | Skill / PR | 功能与讨论热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复** — [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 `mcp>=2.0.0` 的 `streamable_http_client` 重命名及自定义 Header 配置方式，修复 #1668。反映了 MCP 生态快速演进对官方 Skill 的兼容性压力 | OPEN |
| 2 | **skill-creator 触发评测修复** — [#1298](https://github.com/anthropics/skills/pull/1298) | 修复评测中并行 worker 竞争、Windows `select()` 失败、误报假阴性等系统性问题，是社区长期痛点（对应 Issues #556、#1352） | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术规格转化为可执行的 Notion 任务拆解，是工作流自动化方向的典型社区需求 | OPEN |
| 4 | **webapp-testing 安全加固** — [#1980](https://github.com/anthropics/skills/pull/1980) | 消除 `shell=True` 导致的命令注入风险（CWE-78），代表社区对官方 Skill 代码安全的关注 | OPEN |
| 5 | **docx 技能健壮性修复** — [#1792](https://github.com/anthropics/skills/pull/1792)、[#1734](https://github.com/anthropics/skills/pull/1734) | LibreOffice 超时误报成功、孤儿注释检测——文档处理是 bug 报告最密集的技能域 | OPEN |
| 6 | **pyxel 复古游戏开发** — [#525](https://github.com/anthropics/skills/pull/525) | 由 Pyxel 作者本人提交，覆盖实现、无头运行、帧检查等完整开发流程，存活 9 个月仍在活跃 | OPEN |
| 7 | **document-typography 排版质控** — [#514](https://github.com/anthropics/skills/pull/514) | 解决 AI 生成文档的孤行、寡段、编号错位等通病，切中“AI 产出质量”痛点 | OPEN |
| 8 | **md2video-audio** — [#1703](https://github.com/anthropics/skills/pull/1703) | 零成本将 Markdown 编译为带真人配音的 MP4 视频（Marp + TTS），多媒体输出方向代表 | OPEN |

## 二、社区需求趋势

从高热度 Issues 提炼出四大方向：

1. **安全与信任治理**（最高优先级）：[#492](https://github.com/anthropics/skills/issues/492)（46 评论）指出社区 Skill 冒用 `anthropic/` 命名空间构成信任边界漏洞，社区强烈呼吁命名空间隔离与官方签名机制。
2. **Skill 分发与协作**：[#228](https://github.com/anthropics/skills/issues/228) 请求组织内共享 Skill 库（免 Slack 传文件手动导入）；[#189](https://github.com/anthropics/skills/issues/189) 抱怨插件内容重复污染上下文。
3. **Agent 记忆与上下文效率**：[#1329](https://github.com/anthropics/skills/issues/1329) 提出 compact-memory（符号化压缩 agent 状态）；[#1487](https://github.com/anthropics/skills/issues/1487) 报告 claude-api 单次注入 156k tokens 爆上下文——上下文经济性是核心关切。
4. **质量门禁与可评测性**：[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352) 长期追踪触发率误报为 0 的评测框架缺陷；[#1385](https://github.com/anthropics/skills/issues/1385) 提议推理质量三段式门禁管线。

## 三、高潜力待合并 Skills / PR

- **#1997 skill-creator YAML 解析修复**（[链接](https://github.com/anthropics/skills/pull/1997)）— 修复 frontmatter 解析错误，直击评测链路根因，最可能近期合并
- **#2019 xlsx 外部链接误报修复**（[链接](https://github.com/anthropics/skills/pull/2019)）— 对应明确 Issue #2013，修复点清晰
- **#1975 / #1976 / #1977 gerardrecinto 三连修复**（pptx 参数校验、webapp-testing 元素报告、algorithmic-art 取模）— 均对应已确认 Issue，小而准
- **#2108 文档 Skills 同步机制澄清**（[链接](https://github.com/anthropics/skills/pull/2108)）— 澄清 snapshot 与 `~/.claude/skills/synced/` 同步关系，缓解 #189 类混淆
- **#1950 claude-api Python pause_turn 文档更新**（[链接](https://github.com/anthropics/skills/pull/1950)）— 与 SDK 1.1.0 行为对齐，附带可复现测试

## 四、生态洞察

> 当前社区最集中的诉求是：**建立 Skill 的信任边界与质量基础设施**——从命名空间安全（#492）、触发评测可靠性（#556/#1352/#1997）到上下文注入效率（#1487），社区正推动 Skills 生态从“功能丰富”走向“可信、可评测、可分发”。

---

# Claude Code 社区动态日报
**日期：2026-12-06** | 数据来源：github.com/anthropics/claude-code

---

## 1. 今日速览

过去 24 小时无新版本发布，社区焦点高度集中在 **Claude in Chrome 自 12 月 5 日起全面封锁 amazon.com**（含 AWS Console 和 KDP）的安全策略误伤问题上——多个独立报告确认这是服务端策略回归，且用户侧的 "Always allow" 设置无法覆盖。此外，Windows 上出现 WebFetch 并行调用结果串号的数据正确性 bug，以及两起 agent 误执行破坏性删除导致数据丢失的严重报告值得关注。

---

## 2. 版本发布

无新版本发布。

---

## 3. 社区热点 Issues

### 🔴 头号事件：amazon.com 全域封锁（回归）

**1. [#114233](https://github.com/anthropics/claude-code/issues/114233) — [BUG] Claude in Chrome 封锁全部 amazon.com 站点**
67 条评论、58 👍，今日最热。自 12 月 5 日起（太平洋时间），所有 amazon.com 地址（Amazon Ads、KDP 报表、商品页）均被拒绝，提示"not allowed due to safety restrictions"，而 12 月 4 日前一切正常。影响大量依赖 Amazon 业务工作流的用户，属回归性服务端策略问题。

**2. [#114273](https://github.com/anthropics/claude-code/issues/114273) — 同类独立复现报告**
用户确认同一 Chrome profile 下 walmart.com 等其他零售站点正常，**仅 amazon.com 受影响**，进一步佐证为针对性策略误配置而非通用安全策略。

**3. [#114246](https://github.com/anthropics/claude-code/issues/114246) — AWS Console 也被封锁，且 "Always allow" 无法覆盖**
Windows 用户报告：已批准站点列表、"Always allow" 选项均无法解除封锁，说明该拦截发生在用户权限层之上，用户完全没有 workaround。

**4. [#114312](https://github.com/anthropics/claude-code/issues/114312) — kdp.amazon.com 被封锁（KDP 自出版工作流中断）**
用户此前用 Claude in Chrome 自动填写电子书元数据，工作流自 11 月底可用，现被中断。

### 数据完整性与数据丢失

**5. [#114314](https://github.com/anthropics/claude-code/issues/114314) — [BUG] 并行 WebFetch 结果串号**
同一 turn 内两个 WebFetch 调用，返回内容互相交换（tool_use_id → result 映射错误），顺序调用正常。带可复现步骤，属数据正确性级别的严重 bug。

**6. [#112961](https://github.com/anthropics/claude-code/issues/112961) — [MODEL] Auto 模式执行未读取的本地脚本，rmtree 删掉整个项目目录**
模型以构造路径执行了一个未读的本地脚本，脚本内 `rmtree` 清空了项目目录。带 `data-loss` 标签，反映 Auto 模式权限边界的风险。

**7. [#111755](https://github.com/anthropics/claude-code/issues/111755) — PowerShell 破坏性删除命中 $HOME**
`Remove-Item -Recurse -Force` 作用于未校验的只读自动变量 `$HOME`，删除了用户 profile 目录。与 #112961 同属“agent 执行未验证破坏性命令”的高危模式。

### 其他重要进展

**8. [#104547](https://github.com/anthropics/claude-code/issues/104547) — macOS OAuth 登录时 Keychain 凭据间歇性读写失败**
认证问题的 macOS 侧具体化，与长期存在的 Desktop 反复登录问题（#84938）同属认证稳定性议题。

**9. [#99607](https://github.com/anthropics/claude-code/issues/99607) — Agent SDK 2.1.257 回归：headless turn 不再发出 `claude_code.interaction`**
导致入站 TRACEPARENT 被忽略、`llm_request` span 成为孤儿根节点，破坏了可观测性/分布式追踪链路。带可复现，对生产化使用 Agent SDK 的团队影响大。

**10. [#112360](https://github.com/anthropics/claude-code/issues/112360) — 2.1.332 起 `claude plugin list --json` 返回 @builtin 插件**
破坏了已文档化的 JSON 契约（此前空配置返回 `[]`），且未在 release notes 中说明。影响依赖该输出的脚本和自动化流程。

---

## 4. 重要 PR 进展

过去 24 小时仅 1 条 PR 更新，无活跃开发 PR：

- **[#112684](https://github.com/anthropics/claude-code/pull/112684) [CLOSED] — stale sweep 添加标签时同步发评论**
  自动化维护 PR：stale 标记时发布通知评论，每次运行最多处理 100 条 issue。由 Claude Code 自身生成（"Generated by Claude Code"）。已关闭。

---

## 5. 功能需求趋势

从今日 Issue 全景看，社区需求集中在以下方向：

| 方向 | 信号 |
|---|---|
| **Claude in Chrome 站点策略可控性** | amazon.com 封锁事件 4+ 条 issue，用户需要透明的拦截原因和用户级覆盖能力 |
| **多浏览器 Profile 消歧** | #74902、#91620 均要求 `list_connected_browsers` 返回 profile 名/账号，支持按项目绑定浏览器 |
| **Desktop 多会话资源协调** | #101193 要求跨并发会话协调重型本地构建（Gradle/xcodebuild/cargo），避免同时构建；#100738 要求 Dock 角标显示未读会话数 |
| **安全策略可解释性** | #103864（trusted device 静默阻断 agent 操作，需设备端批准覆盖）、#84353 及多条 cyber 类误报（Opus 5 安全过滤静默降级到 Opus 4.8） |
| **UI 可定制性** | #114299 要求恢复顶栏分面板图标直达 |
| **配置隔离** | #114302 要求 `claudeMdExcludes` 能排除祖先目录 `.claude/` 指令文件，实现干净的会话配置边界 |

---

## 6. 开发者关注点（痛点总结）

1. **服务端策略变更缺乏透明度**：amazon.com 封锁类问题用户无法自查、无法覆盖、无公告渠道，只能挤到 GitHub issue 等官方响应。
2. **破坏性命令防护不足**：两起 data-loss 事件（#112961、#111755）都源于 agent 执行未校验路径的删除命令——社区期待对递归删除、路径变量解析增加强制验证或硬性拦截。
3. **认证/会话持久性是长期顽疾**：Desktop 反复要求登录（#84938、#113679）横跨 8 月至今未根治，macOS Keychain 间歇失败（#104547）是其中一个根因方向。
4. **可观测性回归**：#99607 的追踪链路断裂表明 Agent SDK 的 headless 场景在快速迭代中缺少可观测性回归测试。
5. **CLI 契约稳定性**：#112360 的 JSON 输出悄然变化提醒团队：`--json` 输出已被下游自动化依赖，任何变更需走弃用流程。
6. **沙箱网络代理可靠性**：#99650 报告 macOS 沙箱代理在 `Connection: close` 时截断响应体并 ECONNRESET，沙箱内网络行为与外部不一致，增加调试成本。

---

*本日报基于 anthropics/claude-code 仓库过去 24 小时的公开活动数据自动汇总。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-06

## 1. 今日速览

今日 Codex 仓库节奏密集：过去 24 小时内连续发布 **9 个 alpha 版本**（0.176.0-alpha.14 至 alpha.22），迭代速度显著加快。社区方面，**#58530（12 月用量限制调整，Plus 订阅访问权限）** 以 95 条评论、127 👍 持续发酵，成为最受关注的议题。PR 侧由 copyberry[bot] 主导的批量自动化合并表现活跃，聚焦 **提示词空间优化（延迟加载工具/环境信息）和会话设置动态调整**。

---

## 2. 版本发布

**rust-v0.176.0-alpha 系列**（alpha.14 → alpha.22，单日 9 发）

- 单日内高频 alpha 迭代，表明 0.176.0 正处于密集集成与验证阶段
- 结合同期 PR 内容，本版本预计包含：goal 工具命名空间化、settings 工具扩展（reasoning effort / subagent 并发度）、deferred tool loading 等能力
- 链接：https://github.com/openai/codex/releases

---

## 3. 社区热点 Issues

**#58530 · December 2026 用量限制调整（95 评论 / 127 👍）**
社区对 12 月新限额规则反应强烈，用户呼吁保留 Plus 用户对 ChatGPT High 与 Codex/Work 的访问能力。这是当前情感浓度最高的话题，涉及订阅权益边界。
https://github.com/openai/codex/issues/58530

**#62943 · Windows 11-21 更新回归（55 评论 / 27 👍）**
新会话丢失权限与执行位置选择器，Max reasoning effort 消失——Windows ChatGPT Work 用户的核心工作流被破坏，回归性质严重。
https://github.com/openai/codex/issues/62943

**#31925 · macOS Option+Space 快捷聊天缺失（43 评论 / 61 👍）**
ChatGPT/Codex 桌面应用统一后，macOS 快速唤起入口未恢复。创建于 7 月、至今未关闭，是“应用合并代价”的代表性投诉。
https://github.com/openai/codex/issues/31925

**#59546 · 自动化限制与官方文档矛盾（35 评论 / 30 👍）**
内置 automation 限制阻断了对外部 Web 系统的监控任务，与 Scheduled tasks 文档直接冲突，影响自动化重度用户。
https://github.com/openai/codex/issues/59546

**#60537 · Linux 听写降低播放增益（30 评论）**
Dictation ducking 在音频流先于听写结束消失时永久拉低增益，Linux 桌面多媒体体验的深层缺陷。
https://github.com/openai/codex/issues/60537

**#36454 · iOS 远程项目列表不同步（29 评论）**
iOS Remote 未以桌面端为唯一事实源，跨设备一致性长期未解决（8 月至今）。
https://github.com/openai/codex/issues/36454

**#26421 · Windows config.toml 被 NUL 清零（13 评论）**
非原子写入在断电后导致配置文件整体丢失，数据完整性问题，属底层工程隐患，值得修复优先。
https://github.com/openai/codex/issues/26421

**#63924 · Linux app-server 继承 NoNewPrivs 阻断 sudo（7 评论）**
Full access 模式下 sudo 失效，沙箱策略与权限模型在 Linux 上的实现偏差。
https://github.com/openai/codex/issues/63924

**#64039 · macOS "Full access" 实际生效 workspace-write（6 评论）**
UI 显示与沙箱实际策略不一致，LAN SSH 被拒且无法升级权限，直接挑战权限体系可信度。
https://github.com/openai/codex/issues/64039

**#3641 · codex exec 模式支持 Slash Commands（已关闭，30 👍）**
长期需求终于落地关闭，社区呼声得到回应——非交互模式的可用性改进。
https://github.com/openai/codex/issues/3641

> 补充观察：今日新增多条 **安全检查误判** 投诉（#65946、#65956、#65961、#64762），合法 QA/编译器开发工作被网络安全限制阻断，正在形成新的高频痛点。

---

## 4. 重要 PR 进展

**#65950 · 环境信息按需延迟加载**
`defer_environment_context` 启用后，提示词仅列出环境 ID，工作目录/shell/权限详情延迟查询——直接降低 token 开销。
https://github.com/openai/codex/pull/65950

**#65952 · request_user_input 工具延迟加载**
完整问题 schema 移入 `message_user` 命名空间并 discoverable，节省无交互轮次的提示词空间。与 #65950 组成系统性的 token 瘦身组合拳。
https://github.com/openai/codex/pull/65952

**#65909 · settings 工具支持修改 reasoning effort**
此前只能读、现在可（经用户批准）调整推理强度，且校验模型支持范围。
https://github.com/openai/codex/pull/65909

**#65905 · 新增“任务匹配设置”内置 skill**
引导 Codex 根据任务特征提议设置调整（推理强度、并行度），保持用户控制权。
https://github.com/openai/codex/pull/65905

**#65897 + #65907 · Subagent 并发度会话内调整 + 保存为默认值**
双 PR 配套：会话内动态调整并发数，并可持久化为用户配置。
https://github.com/openai/codex/pull/65897

**#65829 · goal 工具归入 `goals` 命名空间**
`create_goal / get_goal / update_goal` 命名空间化，配合 #65938 保留旧 hook 未限定名以避免破坏兼容——迁移策略考虑周到。
https://github.com/openai/codex/pull/65829

**#65892 · 远程 hook 大输入分块传输**
单次 JSON 写入超出 exec-server 限制的问题以 10 MiB 分块解决，基础设施健壮性改进。
https://github.com/openai/codex/pull/65892

**#65872 · PTY 进程拒绝无效工作目录**
此前目录缺失时进程会静默回退到用户主目录执行，存在越权操作风险——安全相关的重要修复。
https://github.com/openai/codex/pull/65872

**#9584 · TUI 处理 SIGINT 实现优雅退出（社区贡献，仍 OPEN）**
修复 WSL2 下 Ctrl+C 导致 TUI 直接以 130 退出、丢失会话摘要与 resume 提示的问题。
https://github.com/openai/codex/pull/9584

**#65900 · Windows 本地 provider 选择时保留启动草稿**
修复切换 provider 期间缓冲输入（含粘贴中内容）丢失，细节体验修复。
https://github.com/openai/codex/pull/65900

---

## 5. 功能需求趋势

- **Token/提示词效率**：本日 PR 主线（deferred tools、deferred environment context）与 #65291（模型质量退化）共同指向对“每 token 产出质量”的焦虑
- **权限与沙箱可控性**：#64039、#63924、#53765、#59941——用户反复要求“显示的权限 = 实际生效的权限”，跨三平台一致
- **安全过滤的精细化**：4+ 条新 Issue 反映误判率上升，社区需要针对合法开发场景的白名单/申诉机制
- **跨设备/跨端一致性**：#36454（iOS 同步）、#65302（云端工作区状态）、#37450（Windows 线程写入器）均为状态管理类问题
- **订阅与用量透明度**：#58530 显示限额规则变更需要更充分的预告与分级方案

---

## 6. 开发者关注点

1. **Windows 平台稳定性是重灾区**：本日 Top 30 Issues 中约三分之一带 `windows-os` 标签（#62943、#59941、#26421、#53765、#65959），涵盖执行环境、配置持久化、沙箱多层问题
2. **安全检查误报正在伤害重度用户**：付费 Pro 用户做 SaaS QA、编译器开发被拦截，与 Codex 作为开发工具的定位直接冲突
3. **版本迭代极快但回归频发**：单日 9 个 alpha vs. 多个由更新引入的回归 Issue（#62943、#59941），发布节奏与质量保障的平衡受质疑
4. **自动化与调度可靠性**：#59546、#56349、#65302 指向 scheduled/heartbeat 类功能“静默失败”缺乏可观测性
5. **CLI 长尾需求仍在被满足**：#3641 关闭、#9584 活跃，说明社区 PR 与 exec 模式增强仍是被认真对待的通道

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-06

## 一、今日速览

Gemini CLI 今日发布 **v0.73.0-nightly.20261206** 新版本，同步推进多项核心修复。社区层面，Agent/子代理（subagent）相关的稳定性问题仍是讨论焦点——包括子代理被 MAX_TURNS 打断却误报“成功”、通用 agent 挂起等 P1 级 bug。PR 方向则集中在 MCP 协议合规性、shell 沙箱误判修复和安全加固。

## 二、版本发布

**v0.73.0-nightly.20261206.g8ba1fdb29**（对应 PR #30649）
- 日常 nightly 自动版本更新，较上一日版本无重大面向用户的变更说明。
- Full Changelog: https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261205...v0.73.0-nightly.20261206

## 三、社区热点 Issues

1. **#22323 子代理在 MAX_TURNS 打断后误报为 GOAL 成功**（P1）— 14 条评论，今日活跃。`codebase_investigator` 达到轮次上限却报告 `success`/`GOAL`，掩盖了中断事实，直接误导上层 agent 决策。属于可观测性/正确性核心问题。https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 通用 agent 无限挂起**（P1）— 8 👍。generalist agent 转交后可挂起一小时以上，用户只能手动禁止子代理绕过。影响基本可用性。https://github.com/google-gemini/gemini-cli/issues/21409

3. **#21983 browser 子代理在 Wayland 下失败**（P1）— Linux 桌面用户浏览器代理不可用，开源社区痛点。https://github.com/google-gemini/gemini-cli/issues/21983

4. **#22186 get-shit-done output hook 导致崩溃**（P1）— 用户在输出摘要阶段反复崩溃，hook 稳定性问题。https://github.com/google-gemini/gemini-cli/issues/22186

5. **#29425 Code Assist Standard 配额误报 QUOTA_EXHAUSTED**（P1，已关闭）— 付费订阅用户配额充足却无法使用，涉及企业用户信任，今日更新状态。https://github.com/google-gemini/gemini-cli/issues/29425

6. **#19873 零依赖 OS 沙箱 + 后执行意图路由**（P2）— 9 条评论，思路是把 Gemini 3 原生的 bash 能力与安全沙箱结合，是 agent 执行安全方向的重要提案。https://github.com/google-gemini/gemini-cli/issues/19873

7. **#21968 Gemini 不主动使用 skills 和子代理**（P2）— 自定义 skill/agent 触发率极低，是 agent 自主性路线的关键反馈。https://github.com/google-gemini/gemini-cli/issues/21968

8. **#24246 工具数 > 128 时 API 返回 400**（P2）— 工具规模上限直接影响重度定制用户的扩展能力。https://github.com/google-gemini/gemini-cli/issues/24246

9. **#22745 AST 感知文件读取/搜索/映射调研**（P2）— 评估 AST 工具能否减少错位读取与 token 噪音，是上下文效率的核心方向。https://github.com/google-gemini/gemini-cli/issues/22745

10. **#30374 文档内部链接损坏**（新，待分诊）— /docs 中多处链接缺失扩展名或指向已改名的锚点，新人上手体验受损。https://github.com/google-gemini/gemini-cli/issues/30374

## 四、重要 PR 进展

1. **#30512 修复 shell 沙箱拒绝启发式的 exitCode null 判断**（P1, security）— `exitCode: null` 被误判为非零，导致信号终止的进程总是进入拒绝检测分支。https://github.com/google-gemini/gemini-cli/pull/30512

2. **#30647 /patch 评论任务增加评论者鉴权** — 修复了任何 GitHub 用户评论 `/patch` 即可触发生产补丁发布管线的**安全漏洞**，与 #30503 为同一问题的两个修复方案。https://github.com/google-gemini/gemini-cli/pull/30647

3. **#30504 MCP transport 转发 setProtocolVersion 和 sessionId** — 修复无状态 MCP 服务器请求缺少 `MCP-Protocol-Version` 头的问题，提升 MCP 2025-06-18 合规性。https://github.com/google-gemini/gemini-cli/pull/30504

4. **#30622 保留 MCP structuredContent 并报告 unsupported-only 块** — MCP 服务器返回 `structuredContent` 时此前被丢弃，属于协议兼容性补全。https://github.com/google-gemini/gemini-cli/pull/30622

5. **#30638 web_fetch 增加整体 120 秒超时并在中止时停止 fallback** — 此前 web_fetch 在取消信号触发后仍继续重试与降级链路。https://github.com/google-gemini/gemini-cli/pull/30638

6. **#30608 修复不可信命令标志误报（/dev/null、只读系统二进制、grep -e）** — 大量良性命令被误标 `Untrusted Command Flags Detected`。https://github.com/google-gemini/gemini-cli/pull/30608

7. **#30610 为低收益自动压缩增加收敛止损** — 压缩几乎不减 token 时反复压缩形成死循环，现在增加熔断机制。https://github.com/google-gemini/gemini-cli/pull/30610

8. **#30645 settings.json 中 null/非对象 schema 段导致启动 TypeError 崩溃** — 如 `advanced: null`、`hooksConfig: null` 现可优雅降级。https://github.com/google-gemini/gemini-cli/pull/30645

9. **#30619 修复 dotenv-expand 单次变量展开** — 变量值含 `$` 时被二次扫描污染，常见于含密码的 DATABASE_URL。https://github.com/google-gemini/gemini-cli/pull/30619

10. **#30513 修复 A2A server 设置加载路径** — 使系统默认与系统覆盖能正确与用户/工作区设置合并。https://github.com/google-gemini/gemini-cli/pull/30513

另有 #30397、#30395 两个文档修复 PR 已关闭，清理了 `/shells` 命令残留引用和失效锚点。

## 五、功能需求趋势

- **Agent / 子代理体系（绝对主线）**：本地子代理 Sprint、并行协作与共享内存（#18287）、子代理轨迹可分享（#22598）、Agent 自我认知（#21432）、agent 示例库（#18283）——agent 框架正在系统性建设。
- **上下文与 token 效率**：AST 感知读取（#22745/#22746）、"Tactful Extraction" 手术式读取（#19561）、文件化任务追踪替代 WriteToDo（#18836/#21000）。
- **安全与沙箱**：OS 级沙箱 + 意图路由（#19873）、抑制破坏性 git 操作（#22672）、per-workspace 策略（#18397）。
- **MCP 生态兼容**：structuredContent、协议版本头、环境变量展开等多个 MCP 合规修复集中出现，社区贡献活跃。

## 六、开发者关注点

1. **子代理可靠性是最大痛点**：挂起、误报成功、不主动调用、崩溃——P1 问题几乎全部集中在 agent 链路，且多为长期 open 的 rollup issue，用户等待修复的耐心在消耗。
2. **配置与环境的健壮性**：settings.json null 崩溃、symlink agent 不识别（#20079）、工具数上限 400 报错（#24246）说明边界条件覆盖不足。
3. **误报类体验问题**（沙箱拒绝、不可信命令警告）对日常使用干扰大，社区修复意愿强烈，对应 PR 均为外部贡献者提交。
4. **企业/付费路径**：Code Assist 配额误报（#29425）影响付费用户信任，企业支持需加强。
5. **文档质量**：链接失效、命令残留等小问题持续被社区指出并快速修复，贡献门槛低但体验收益明显。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-06 | 数据来源：github.com/github/copilot-cli**

---

## 1. 今日速览

今日无新版本发布，社区活跃度集中在 Issue 报告与反馈。最值得关注的是：桌面应用 1.6.x 版本出现 Sandbox 配置超时导致约半数新会话启动失败的回归问题（#5686），以及一条社区贡献的安装脚本修复 PR（#5684），后者修复了安装失败会破坏现有可用二进制的隐患。

---

## 2. 版本发布

过去 24 小时无新 Release。（当前讨论中提及的最新版本为 v1.0.121 / 桌面端 1.6.2）

---

## 3. 社区热点 Issues

### 🔴 高优先级 / 回归问题

**#5686 - 桌面应用 1.6.x：新会话因 Sandbox 配置超时失败（回归）**
作者 @M1Les | 👍 0 | OPEN
桌面应用从 1.5.0 自动升级到 1.6.1/1.6.2（捆绑 CLI 1.0.115-7 → 1.0.119-3）后，约一半新会话启动失败，报错 "Timed out applying the Sandbox configuration"，重试通常可恢复。直接影响核心可用性，建议升级 1.6.x 的用户关注。
链接：https://github.com/github/copilot-cli/issues/5686

**#5672 - 1.0.120 仍复现：AHP 会话打开时内存暴涨 / auth_change 循环（#5577 后续）**
作者 @D-Nayte | CLOSED
此前已关闭的问题在 1.0.120（Windows x64）上仍可复现：打开 AHP 托管会话时 `copilot.exe` 2–3 秒内从 ~500 MB 增长至 800 MB+，并伴随 telemetry-consent 日志刷屏。已关闭但值得追踪是否真正修复。
链接：https://github.com/github/copilot-cli/issues/5672

**#5675 - 自动压缩在静态上下文占比过高时反复抖动（1.0.86 → 1.0.108 回归）**
作者 @tom-un | OPEN
SDK 嵌入场景下，当系统提示词 + 工具定义占满上下文阈值的大部分时，auto-compaction 会陷入无限循环压缩。对重度 MCP/工具集成的开发者影响显著。
链接：https://github.com/github/copilot-cli/issues/5675

### 🟠 认证与账户

**#5611 - macOS 上 Microsoft Entra 登录窗口无法接收键盘输入和粘贴（v1.0.117）**
作者 @rmarable-inventivapharma | 评论 10 | OPEN
组织账户登录窗口显示光标但按键和 Cmd+V 均无效。已积累 10 条评论，是本期互动最高的 Issue，企业 Entra 用户的核心阻塞点。
链接：https://github.com/github/copilot-cli/issues/5611

**#5283 - 个人 Copilot Free 账户远程环境被 remote-control 策略阻止**
作者 @BM23294 | 👍 10 | 评论 6 | OPEN
无组织成员资格的个人账户启用远程访问失败，尽管本地设置显示已启用。获 10 个 👍，说明免费用户对远程环境功能需求强烈。
链接：https://github.com/github/copilot-cli/issues/5283

### 🟡 MCP 与集成

**#5674 - MCP OAuth discovery 忽略服务器配置的 headers**
作者 @IvarOllestad | OPEN
`mcp-config.json` 中的 headers 在正常 MCP 请求中会发送，但 OAuth discovery 请求不带——导致部署在 Azure API Management 等网关后的远程 MCP 服务器无法完成认证。
链接：https://github.com/github/copilot-cli/issues/5674

**#5676 - 请求支持 MCP OAuth 动态客户端注册的自定义 redirect path**
作者 @marvinchase | OPEN
CLI 目前只注册 `http://127.0.0.1:<port>/`（无路径），无法对接仅允许带路径 loopback URI 的授权服务器。
链接：https://github.com/github/copilot-cli/issues/5676

### 🟢 其他值得注意

**#5685 - `copilot --version` 无条件解压 328 MB 缓存后才解析参数**
作者 @blueberrycongee | OPEN
即使只是查询版本号，CLI 也会先将 246 个文件（328 MB）解压到 `$HOME` 缓存。对 CI/受限环境不友好，也涉及磁盘占用问题。
链接：https://github.com/github/copilot-cli/issues/5685

**#5678 - ACP 模式下 `--add-dir` 的路径权限被忽略**
作者 @shibulijack | 👍 1 | OPEN
`copilot --acp` 模式下通过 `--add-dir` 添加的目录不受信任，内置 view/glob/grep 工具无法访问。影响编辑器集成（ACP）场景的多目录工作流。
链接：https://github.com/github/copilot-cli/issues/5678

**#5666 - 请求恢复完整持久化的推理输出显示（而非 2 行滚动摘要）**
作者 @robert-givens-ttiplm | 👍 2 | 评论 3 | OPEN
Claude 模型推理显示改为滚动摘要后，用户失去完整推理过程可见性。社区已讨论 3 条评论，涉及 UX 与可调试性的权衡。
链接：https://github.com/github/copilot-cli/issues/5666

---

## 4. 重要 PR 进展

过去 24 小时仅更新 1 条 PR：

**#5684 - fix(install): 安装失败时保留现有二进制**
作者 @harshvarudkar | OPEN
修复安装脚本在中断/解压失败时直接覆盖 `$PREFIX/bin/copilot`、把可用的安装替换为残缺可执行文件的问题。方案为：在目标文件系统上的临时目录中暂存新二进制，校验非空后设置可执行位再替换。这是典型的“小而关键”的安装器健壮性修复，对自动更新失败场景意义重大。
链接：https://github.com/github/copilot-cli/pull/5684

*（本期无其他 PR 更新，Issue 侧 #5679 中提到的 Windows PowerShell wrapper 硬编码问题或将成为后续修复方向。）*

---

## 5. 功能需求趋势

从本期 Issues 提炼出的关注方向：

| 方向 | 相关 Issue | 信号强度 |
|---|---|---|
| **MCP 生态兼容性**（OAuth 流程、网关 header、重定向路径） | #5674, #5676 | ↑ 持续升温 |
| **企业环境支持**（Entra 登录、WDAC/AppLocker、Enterprise 模型） | #5611, #5679, #4692 | ↑ 高 |
| **远程环境 / 托管会话**（Free 账户远程访问、AHP 会话稳定性） | #5283, #5672 | ↑ 高 |
| **上下文与推理可见性**（完整推理输出、auto-compaction 行为） | #5666, #5675 | → 稳定关注 |
| **多模型 / BYOK 支持**（Azure BYOK 参数兼容、hydrafusion 子代理） | #5677, #5413 | → 稳定关注 |
| **会话与工作区管理**（git worktree 会话恢复、ACP 多目录权限） | #5683, #5678 | → 新兴 |
| **安装与启动性能**（版本查询前的 328 MB 解压、Sandbox 超时） | #5685, #5686 | ↑ 新兴 |

---

## 6. 开发者关注点

本期反馈集中体现以下痛点：

1. **回归质量**：近三个版本连续出现回归（1.0.108 压缩抖动、1.0.120 内存问题、1.6.x Sandbox 超时），且 #5577“已关闭仍复现”引发对验证流程的质疑。
2. **企业/受管环境适配不足**：WDAC/AppLocker 的 ConstrainedLanguage 模式（#5679）导致命令包装器在标准微软安全基线机器上直接失败，企业场景测试覆盖明显不足。
3. **CLI 轻量性与启动开销**：`--version` 这类只读操作也要付出 328 MB 解压 + ~1 秒的代价（#5685），CI 与脚本化场景的成本被忽视。
4. **认证流程的边缘情况**：macOS Entra 登录窗口输入失效（#5611）、MCP OAuth 在网关/自定义 redirect 场景不可用（#5674, #5676），认证链路仍是 Bug 高发区。
5. **SDK / ACP 嵌入开发者体验**：auto-compaction 抖动（#5675）和 `--add-dir` 权限失效（#5678）表明以 SDK/ACP 方式集成的第三方开发者正在成为重要用户群体，其需求与交互式终端用户有显著差异。

**建议关注**：若使用桌面应用，暂缓升级 1.6.x 或做好重试预案；企业 Windows 受管环境用户可追踪 #5679；SDK 集成方建议关注 #5675 的版本回归范围（1.0.86 → 1.0.108）。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期：2026-12-06 | 数据来源：github.com/anomalyco/opencode**

---

## 一、今日速览

今日无新版本发布，社区活跃度集中在 bug 修复与 AI 基础设施重构。核心开发者 @rekram1-node 推进了一个大型 `@opencode/ai` 重构系列（plain Model record、provider-owned auth 等），同时 MCP/插件热重载、Dropbox 远程 MCP 兼容性等修复类 PR 活跃提交。值得警惕的是两条涉及安全的问题被关注：CLI 审批弹窗抢焦点可能诱发误点 "Allow Always"，以及 Windows 窗口闪烁问题的持续重报。

---

## 二、版本发布

过去 24 小时无新 Release。（当前文档提及版本为 Desktop 2.4.2 / 2.4.5）

---

## 三、社区热点 Issues

1. **[#64073](https://github.com/anomalyco/opencode/issues/64073) [FEATURE]: 恢复前台 Subagent 执行**
   v2 中移除的核心能力，40 条评论、17 👍，是本期热度最高的 issue。社区对子代理从前台执行改为后台后的工作流退化反应强烈，涉及 area/core。

2. **[#33300](https://github.com/anomalyco/opencode/issues/33300) [FEATURE]: 桌面端语音输入支持**
   22 评论、19 👍 的长跑需求（6 月提出），今日再次活跃。无障碍与移动办公场景需求明确，是社区投票最高的功能请求之一。

3. **[#52266](https://github.com/anomalyco/opencode/issues/52266) Windows: 派生的控制台进程每秒闪黑窗**
   第三次重报（合并 #22414、#31629）。根因是 spawn 未传 `CREATE_NO_WINDOW`，git.exe 每秒闪一次窗口，严重影响 Windows 用户体验，8 👍。

4. **[#68565](https://github.com/anomalyco/opencode/issues/68565) TUI 审批弹窗抢焦点 — 潜在安全隐患（severity:high）**
   用户正在输入时，agent 的命令审批弹窗抢走焦点，按键（如 "h"）会改变审批选项，可能导致误选 "Allow Always"。作者明确标注为安全问题，值得官方优先处理。

5. **[#68514](https://github.com/anomalyco/opencode/issues/68514) 插件热重载中途拆毁 MCP stdio 管道，丢弃在途工具调用**
   插件入口文件被重写时，在途 MCP 调用直接收到 "Connection closed"。已催生两个修复 PR（#68519、#68589），是当前修复活动的焦点。

6. **[#68579](https://github.com/anomalyco/opencode/issues/68579) 远程 MCP：Dropbox 官方服务器返回 429，永远到不了登录页**
   OpenCode 对远程 MCP URL 追加 `?codemode=false` 查询参数，触发 Dropbox 限流返回 429（curl/Node 相同请求返回 401），导致 OAuth 流程无法启动。已复现，修复 PR #68582 已提交。

7. **[#59461](https://github.com/anomalyco/opencode/issues/59461) 旧 CPU 启动即崩溃（Error 134 / 缺少 SSE4.2）[已关闭]**
   新 Bun 运行时要求 SSE4.2 指令集，老处理器用户升级桌面端后直接崩溃。13 条评论，与 #65748（Linux "Illegal instruction"）同源，反映升级兼容性断裂是近期高频痛点。

8. **[#50260](https://github.com/anomalyco/opencode/issues/50260) session 删除后遗留 V1 孤儿数据行，VACUUM 无法回收**
   已复现的存储层问题：删除会话只清 V2 表，`session/message/part/todo` 旧表数据永久残留、数据库体积持续膨胀。与 #47591（auto_vacuum=NONE）共同构成存储空间管理痛点。

9. **[#56292](https://github.com/anomalyco/opencode/issues/56292) PowerShell 输出所有非 ASCII 字符显示为 U+FFFD**
   不限于 CJK，西语重音字符同样损坏，影响所有 es-* Windows locale 用户。4 👍，编码处理问题在 Windows 上再次浮现。

10. **[#68505](https://github.com/anomalyco/opencode/issues/68505) [已关闭] Code Mode：带外目录更新中断在途 fiber，模型退化为空转循环**
    深层并发 bug 报告：MCP 目录刷新、后台任务通知等带外事件可清空工具目录，导致模型在会话中陷入 no-op 循环。报告质量高，反映 v2 并发架构的复杂边缘情况。

---

## 四、重要 PR 进展

1. **[#68586](https://github.com/anomalyco/opencode/pull/68586) refactor(ai): provider-owned auth 与自脱敏 Secret**
   AI 基础设施重构系列核心一步：将认证归属 provider，并引入日志脱敏的 Secret 类型，与 #68585 构成两级堆叠重构。

2. **[#68585](https://github.com/anomalyco/opencode/pull/68585) refactor(ai): 统一的 plain Model record**
   所有模型种类收敛为单一扁平 Model 记录（保留现有 auth 布线），为后续 provider-owned auth 铺路。是本日最值得跟踪的架构演进。

3. **[#68519](https://github.com/anomalyco/opencode/pull/68519) fix(plugin): watcher 目录下插件热重载不拆毁在途 MCP 调用**
   修复 #68514：插件目录被重写时先排空在途 MCP 调用，同时落实 `watcher.ignore` 行为（关联 #55934）。

4. **[#68582](https://github.com/anomalyco/opencode/pull/68582) [contributor] fix: 不带 codemode 查询参数拨号 Dropbox MCP**
   bot 生成的针对性修复，直接解决 #68579 的 429 问题。

5. **[#67859](https://github.com/anomalyco/opencode/pull/67859) feat: 上线 Google AI Ultra 计划登录**
   删除 `google_ai_plan` 功能开关，"Sign in with Google (AI Ultra)" 默认开启，含文档与首页 banner，是重要的 provider 商业化进展。

6. **[#68429](https://github.com/anomalyco/opencode/pull/68429) feat(server): 实验性 session context usage 与 raw 端点**
   新增两个只读 GET 端点用于精确的会话上下文检查，作者强调零 runner 改动、零迁移，对 token 用量监控类工具是利好。

7. **[#67984](https://github.com/anomalyco/opencode/pull/67984) fix(server): 解析 fs.read 路径中的 `~/` 与 `:line` 后缀**
   修复 iOS 端点击消息中文件路径几乎必然 404 的问题——app 原样发送路径文本，服务端需自行归一化。

8. **[#66546](https://github.com/anomalyco/opencode/pull/66546) fix(desktop): 为 macOS 主可执行文件分配独立 LC_UUID**
   修复 #65751：打包后复用 Electron 44.9.1 的默认 UUID，导致 macOS 本地网络隐私追踪错乱（Apple TN3179）。

9. **[#68568](https://github.com/anomalyco/opencode/pull/68568) [已合并] fix(core): 处理会话 settle 期间到达的 resume**
   修复会话初始化竞态下的 resume 丢失（关联 #53747、#64173），已关闭。

10. **[#68383](https://github.com/anomalyco/opencode/pull/68383) fix(core): 保留 models.dev 精确 MIME 类型并据此校验媒体**
    媒体类型处理的系统性修复：严格按 models.dev 声明的输入/输出 MIME 校验，配套 #68583 快照刷新。

---

## 五、功能需求趋势

- **Subagent / agent 执行模型**：恢复前台 subagent 执行（#64073）呼声最高，v2 的 agent 架构变化持续引发讨论。
- **多模态与输入方式**：桌面端语音输入（#33300）、附件管理等，用户希望摆脱纯键盘输入。
- **新模型接入**：Amazon Ergo 1.0 纳入 Go 订阅（#68546）、SubQ Savant 1.4 免费档文档已落地（#68587），provider 生态扩张持续。
- **桌面端体验打磨**：置顶会话排序（#68065）、关闭到托盘（#58035）、无障碍可访问性（#68220）等精细化需求增多。
- **会话与存储治理**：checkpoint/undo 在 git-free 项目的问题（#65752）、数据库空间回收（#50260、#47591）。
- **CLI 自动化与远程访问**：standalone 模式健壮性（#68569）、代理环境下的 service 可达性（#49796）。

---

## 六、开发者关注点

1. **Windows 是 bug 重灾区**：控制台窗口闪烁（#52266）、PowerShell 编码损坏（#56292）、renderer 崩溃（#68509）——Windows 平台兼容性问题在热点 issue 中占比最高。
2. **TUI 安全交互设计**：#68565 揭示的审批弹窗抢焦点问题被标记为 high severity，对以命令审批为核心的 agent 工具而言，焦点管理即安全边界。
3. **并发/生命周期健壮性**：v2 架构下大量 "在途操作被带外事件打断" 类 bug（#68505、#68514、#68569），反映事件驱动架构需要更完善的调用排空机制。
4. **升级兼容性断裂**：Bun 运行时的 SSE4.2 要求（#59461、#65748）使旧硬件用户被直接抛弃，社区需要官方迁移指引或降级方案。
5. **存储可持续性**：数据库只增不减（auto_vacuum=NONE、V1 孤儿行）对长期重度用户的磁盘是实际威胁。
6. **i18n 跟进滞后**：zh-CN 缺 key（#67064）等问题频出，本地化流程需要与发布节奏对齐。

---
*本日报基于过去 24 小时 GitHub 公开数据自动汇总，链接均可直接访问原始 issue/PR。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-06）

## 1. 今日速览

今日无新版本发布，社区活跃度集中在 Managed Agent 架构的稳定性与性能优化上。`create_sub_session` 无附加客户端场景暴露出三个连锁缺陷（#19252、#19253、#19254），成为今日最受关注的新问题。同时，原生二进制拆分为按平台可选依赖包（#19268）和 Web Shell PR 绑定恢复（#19197）两条主线 PR 均有实质推进。

## 2. 版本发布

无新 Release（过去 24 小时）。

## 3. 社区热点 Issues

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#19252](https://github.com/QwenLM/qwen-code/issues/19252) | **P2 核心缺陷**：`create_sub_session` 在无附加客户端（`attachCount === 0`）时，因 idle-reaper 与 active-work-hold 死锁，导致后台 shell 永久泄漏。影响 `qwen serve` 下的所有 SDK / Web Shell / 定时任务场景。 |
| 2 | [#19253](https://github.com/QwenLM/qwen-code/issues/19253) | 与 #19252 同源：无附加的子会话遇到需交互确认的工具调用时会**无限挂起**，已标记 `ready-for-agent`，等待自动化修复。 |
| 3 | [#19254](https://github.com/QwenLM/qwen-code/issues/19254) | 配套需求：为 session 级运行时 MCP 服务器增加 pre-dispatch 准备钩子，允许 SDK host 在子会话启动前完成生命周期握手。 |
| 4 | [#19232](https://github.com/QwenLM/qwen-code/issues/19232) | Managed Agent 高并发实测：2000 常驻 Session + 32 arrivals/s 下，Java 端 P95 延迟 130.4 秒，Turn 在 Harness journal 已结算但 Java 侧仍停留 `ACCEPTED`。 |
| 5 | [#13113](https://github.com/QwenLM/qwen-code/issues/13113) | **P1 长期问题持续发酵**：`file_history_snapshot` 二次方增长 + 256 MiB 硬编码索引上限导致长会话彻底无法打开，评论已达 13 条。 |
| 6 | [#18489](https://github.com/QwenLM/qwen-code/issues/18489) | **P1 性能问题**：v0.28.7 的 worktree 保留机制在 30 万文件的 `.qwen` 快照上产生 O(N²) 检查 + W² 定时器，冻结事件循环 6–8 分钟。 |
| 7 | [#18342](https://github.com/QwenLM/qwen-code/issues/18342) | **评论量最高（233 条）**：Main CI 的 E2E Tests 持续失败（no test identified），持续 11 天未关，反映 CI 基础设施存在系统性问题。 |
| 8 | [#18258](https://github.com/QwenLM/qwen-code/issues/18258) | 另一高评论量（170 条）CI 失败：Managed Agent gate 在 Hosted fault gates 测试（含 MySQL 8.4 / Java 21）上失败。 |
| 9 | [#18874](https://github.com/QwenLM/qwen-code/issues/18874) | **安全加固**：主会话 transcript 已在 #18219 加固为 owner-only 权限，但子 agent transcript 路径仍存在 umask 泄露凭据风险。 |
| 10 | [#18857](https://github.com/QwenLM/qwen-code/issues/18857)（已关闭） | 已修复：heredoc 复合命令在 WASM 中被重复解析数百次，冻结 ACP 子进程直至被 SIGKILL——对应修复 PR #18869 今日合入。 |

## 4. 重要 PR 进展

| # | PR | 内容 |
|---|-----|------|
| 1 | [#19268](https://github.com/QwenLM/qwen-code/pull/19268) | **今日新提交**：将 `ripgrep`、`session-scan`、`landlock-run` 等原生二进制从通用包拆分为 5 个按平台可选依赖（linux-x64/arm64 等），显著减小安装体积。 |
| 2 | [#19197](https://github.com/QwenLM/qwen-code/pull/19197) | 修复损坏快照下 PR 绑定丢失问题，并对齐 Web Shell `/pr` 命令与 CLI / Bind PR 对话框的恢复行为。 |
| 3 | [#18869](https://github.com/QwenLM/qwen-code/pull/18869)（已合入） | 修复 #18857：对复合 heredoc 命令的 WASM 全命令解析做 memoize，消除高 CPU 下的事件循环冻结。 |
| 4 | [#19249](https://github.com/QwenLM/qwen-code/pull/19249) | Managed Agent 支持外部 Workspace 会话**委派给固定扩展包中的命名专家**，继承其模型与 MCP 工具授权。 |
| 5 | [#19267](https://github.com/QwenLM/qwen-code/pull/19267) | **今日新提交**：Windows 上改用非 detached 监控进程以保留输出，Linux/macOS 行为不变。 |
| 6 | [#18858](https://github.com/QwenLM/qwen-code/pull/18858) | 为 `/verify-pr` 的 `trusted-shared-kernel` 轮次新增 bwrap 轻量沙箱后端，替代重量级容器方案。 |
| 7 | [#19250](https://github.com/QwenLM/qwen-code/pull/19250)（已合入） | 落地 #19232 的 A0 项：事件 ingest 交付的 Turn 无需状态探针即可退役，缩减常驻分发积压。 |
| 8 | [#16658](https://github.com/QwenLM/qwen-code/pull/16658) | Web Shell Split View 面板补齐回到底部浮动按钮（长会话 UX 长期缺失项）。 |
| 9 | [#17080](https://github.com/QwenLM/qwen-code/pull/17080) | 修复多行首条 prompt 导致侧任务标签/重命名被 daemon 校验拒绝的问题。 |
| 10 | [#16679](https://github.com/QwenLM/qwen-code/pull/16679) | ACP 协议：`todo_write` 失败时向客户端上报 `status: failed` 终端帧，而非静默丢弃。 |

## 5. 功能需求趋势

- **Managed Agent 无头/无附加场景健壮性**：#19252/#19253/#19254 三连发，反映社区大量将 `qwen serve` + SDK 用于无人值守调度任务，对生命周期管理需求迫切。
- **大规模常驻会话性能**：#19230/#19232 的 2000 Session 实测，加上 #18489 的 O(N²) 快照问题，显示 daemon 模式在高负载下的可扩展性是当前焦点。
- **安全加固**：transcript 文件权限（#18874）、沙箱内 web 工具支持（#19255）持续受关注。
- **Web Shell / Desktop UX 补全**：@4ekuct25 的系列 PR（Split View、tooltip、PR 恢复）形成稳定的 UX 改进流。
- **多智能体协作**：#18776（远程会话活动指示器）、#19249（专家委派）、#18149（Action parking 扩展）持续推进 roadmap/multi-agent。

## 6. 开发者关注点

- **CI 稳定性令人担忧**：E2E 与 Managed Agent gate 两条主线 CI 失败 issue 分别累计 233 和 170 条评论、持续 11 天未关，加上 CVE 审计（#18397）和 CodeQL 扫描（#18408）中断，基础设施可靠性已成为最大痛点。
- **长会话数据膨胀是顽固问题**：256 MiB 硬编码上限引发会话不可打开（#13113）和 Web Shell 预览永久失败（#18913）两个 P1/P2 问题，社区呼吁架构级解决。
- **OpenAI 兼容后端兼容性**：#13919（`tool_choice: "required"` 强制问题）长期处于 stale 状态，外部贡献者合入路径较慢。
- **Windows 体验仍需打磨**：#19267 再次暴露 detached 进程下输出丢失的差异性行为。

---
*数据来源：github.com/QwenLM/qwen-code | 统计窗口：过去 24 小时内更新的 Issue/PR*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*