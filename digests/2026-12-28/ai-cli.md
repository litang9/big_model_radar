# AI CLI 工具社区动态日报 2026-12-28

> 生成时间: 2026-12-27 23:47 UTC | 覆盖工具: 7 个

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

**数据截至 2026-12-28 · 来源：各项目 GitHub 公开动态**

---

## 一、生态全景

AI CLI 工具竞争已从“终端聊天助手”全面演进为 **agent 运行时平台之争**：头部厂商正通过 SDK、多代理编排、沙箱安全等基础设施能力构建护城河。安全与信任成为新的一等公民议题——沙箱逃逸、路径脱敏、MCP 注入防护等在多个社区同步涌现。成本与计费透明度是用户侧最强痛点，配额计量、token 隐性消耗问题反复爆发。会话持久化的可靠性短板（坏数据写入历史、升级回归）是当前各工具普遍的质量瓶颈。

## 二、各工具活跃度对比

| 工具 | Issues 更新 | 热点 Issue 热度 | PR 更新 | Release | 主导方 |
|---|---|---|---|---|---|
| **OpenAI Codex** | ~20+（含 4+ 新增 Cloud 故障） | 92 评论 / 61 👍 (#57641) | 10+（bot 高速合入） | **9 个 alpha 连发** | 官方+bot |
| **Claude Code** | ~50（半数 stale 关闭） | 48 评论 (#120099) | 1（已关闭） | 无 | 官方维护为主 |
| **Qwen Code** | ~10 | 22 评论 (#15750) | **13+（含 Managed Git 7 连发）** | 1 nightly | 核心贡献者集中 |
| **OpenCode** | ~10 | 74 👍 (#37564) | 10（多为修复+合入） | 无 | 社区+官方混合 |
| **Gemini CLI** | ~10 | 14 评论 (#22323) | 10（多为社区贡献） | 无 | 社区驱动质量 |
| **Copilot CLI** | 6 | 6 评论 | 0 | 无 | 低活跃 |
| **Kimi Code CLI** | 0 | — | 0 | 无 | 静默 |

## 三、共同关注的功能方向

| 方向 | 具体诉求 | 涉及工具 |
|---|---|---|
| **计费/配额透明度** | 用量重置失效（Claude #120099）、5 小时额度异常消耗（Codex #70378/#71280）、credit 损失补偿（Copilot #5862）、隐性 token 开销（Claude #115642） | Claude、Codex、Copilot、Qwen |
| **沙箱安全与破坏性操作防护** | Windows 引号逃致递归删盘（OpenCode #66771）、`__write` 沙箱逃逸（Gemini #31090）、`git reset --force` 防护（Gemini #22672）、沙箱拒绝合法网络/写入（Copilot #5580、Claude #112077） | OpenCode、Gemini、Copilot、Claude |
| **Agent 执行结果可信度** | 子代理 MAX_TURNS 后误报成功（Gemini #22323）、MCP 工具成功后模型提前终止（Codex #63723）、Agent 卡死（Copilot #5862） | Gemini、Codex、Copilot |
| **会话持久化/恢复可靠性** | 云工作区 502 无法恢复（Codex #71248）、坏数据砖化会话（OpenCode #58354/#54146）、MCP 重启丢会话（Qwen #22754、Copilot #5863） | Codex、OpenCode、Qwen、Copilot |
| **升级回归风险** | VS Code 2.1.328 compact 回归（Claude #111238）、OpenChamber 2.12.1 断连（OpenCode #76652）、GPT-6.2 行为回归（Codex #63723） | Claude、OpenCode、Codex |
| **安全护栏误伤科研/开发场景** | `[bio]` 误拦分子研究（Claude #108742）、`cyber_policy` 误触发（Codex #70439）、流式被扣非流式（Codex #64325） | Claude、Codex |
| **Windows 一等公民支持** | 网络沙箱（Copilot #5580）、路径规范化（Copilot #5737）、git 路径脱敏（Qwen #22580） | Copilot、Qwen、OpenCode |
| **Token/上下文效率** | 压缩重复计数（Qwen #15486）、记忆注入膨胀（Qwen #22718）、compaction 丢图片（OpenCode #66826）、AST 感知读取（Gemini #22745） | Qwen、OpenCode、Gemini |

## 四、差异化定位分析

- **Claude Code**：定位企业级付费用户生态（Desktop/Projects/Remote Control/iOS），问题集中在**计费争议与 Desktop-CLI 不一致**；闭源+官方维护，社区仅做反馈渠道，且依赖 stale 批量关闭消化积压。
- **OpenAI Codex**：战略重心最明确——**把 Codex 做成可嵌入的 agent 运行时**（steer、工具隔离、turn 中切换模型、线程生命周期全投 SDK），配合 9 alpha/日 的极端迭代节奏；云服务可用性是短板。
- **Gemini CLI**：**社区共建质量标杆**——贡献者主动修复沙箱逃逸、MCP 注入、CJK token 估算等长尾问题；议题方向偏前沿探索（AST 工具、零依赖沙箱、子代理体系）。
- **Qwen Code**：押注 **Managed Git + 多代理可观测性**这一独特路线（预测+独立验证的安全设计、SQL journal 审计），且高度重视**本地/自托管模型兼容**（llama.cpp/Ollama KV cache、OpenAI 兼容 schema）。
- **OpenCode**：**多供应商中立路线**，痛点集中于跨供应商兼容与会话数据完整性；Code Mode 可复用工具（tool.define）显示向“脚本沉淀为能力”方向演化。
- **Copilot CLI**：深度绑定 GitHub 原生工作流（Issues/diff/review），但当日零 PR、仅 6 Issue，迭代明显偏慢；Kimi CLI 已基本沉寂。

## 五、社区热度与成熟度

- **第一梯队（快速迭代期）**：Codex（bot 驱动的高速合入 + 9 alpha/日，风险是回归频发）、Qwen Code（核心贡献者单日 7+ PR 的主题式冲刺）。
- **第二梯队（成熟维护期）**：Claude Code（issue 量大但官方响应以 stale 关闭为主，维护带宽疑似不足）、Gemini CLI 与 OpenCode（社区贡献活跃、修复落地快，处于“功能补全+质量打磨”阶段）。
- **第三梯队**：Copilot CLI（观察期）、Kimi CLI（疑似停滞）。

社区活跃度上，Claude Code 议题量最大但被动，Gemini CLI/OpenCode 的**高质量社区 PR 占比**最高，健康度更好。

## 六、值得关注的趋势信号

1. **“可编程 Agent 运行时”是下一战场**：Codex 的 steer/isolated_tools、Qwen 的 Git 引擎 API、Gemini 的子代理并行协作，均指向“CLI 从工具变为可编排组件”。开发者选型时应优先考察 SDK 成熟度与 API 稳定性，而非仅看对话体验。

2. **Agent 自我报告不可信是共性危机**：误报成功、静默卡死、过早终止横跨三家工具。**不要信任 agent 的 status 字段**，关键流程应保留独立验证层（Qwen 的“预测+独立观察”设计值得借鉴）。

3. **安全护栏与科研/开发体验的冲突正在升级**：分子研究被拦、良性开发触发 cyber_policy——合规敏感团队需评估申诉通道与模型分层策略（如 Claude 不同模型护栏不一致的现象）。

4. **会话数据完整性成为新的选型标准**：坏数据持久化后“砖化”会话（OpenCode）、云工作区不可恢复（Codex）提示：**长会话应定期导出/分叉，升级前锁定版本**，回归类问题在三家头部工具均刚发生。

5. **本地/自托管模型兼容是被低估的差异化**：Qwen 对 llama.cpp/Ollama KV cache、OpenCode 对多供应商的支持，与 Codex/Claude 的云锁定路线形成分野——数据主权敏感场景（企业内网、代理场景 #67295）应关注前者。

6. **成本透明度是付费用户的普遍信任风险**：三家付费工具同日爆发配额/扣费类问题，建议团队建立独立用量监控，勿依赖工具自身的计量上报。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
（数据来源：anthropics/skills，截止 2026-12-28）

> 说明：PR 评论数数据缺失（undefined），本报告按 PR 更新活跃度、对应 Issue 讨论热度及问题影响面综合排序。所列 PR 全部为 OPEN 状态。

---

## 一、热门 Skills / PR 排行

| # | PR / Skill | 功能与热点 | 状态 |
|---|---|---|---|
| 1 | [mcp-builder 修复](https://github.com/anthropics/skills/pull/1742) | 适配 `mcp>=2.0` 的 `streamable_http_client` 重命名与自定义 header 配置，修复 [#1668](https://github.com/anthropics/skills/pull/1742)。MCP 2.x 断代升级是社区最集中的兼容性痛点 | OPEN（9 月提交，10 月仍活跃） |
| 2 | [skill-creator 触发评估修复](https://github.com/anthropics/skills/pull/1298) | 隔离 trigger evals、修复 Windows `select()` 失败与误判。直接回应三个高热 Issues（[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383)）——触发率近 0% 是社区最严重的可用性 bug | OPEN（6-9 月持续活跃） |
| 3 | [webapp-testing 进程泄漏修复](https://github.com/anthropics/skills/pull/2045) | `with_server.py` 使用 `shell=True` 导致 dev server 成为孤儿进程，改为 kill 进程组。12 月底仍在更新，热度高 | OPEN |
| 4 | [webapp-testing 命令注入修复](https://github.com/anthropics/skills/pull/1980) | 消除 `shell=True` 带来的 CWE-78 命令注入风险，安全向修复 | OPEN |
| 5 | [xlsx 外链风险误判修复](https://github.com/anthropics/skills/pull/2019) | `recalc.py` 无法识别 worksheet 级 defined names 及别名引用外部链接，导致假阴性 | OPEN（12 月仍活跃） |
| 6 | [docx 修订接受验证](https://github.com/anthropics/skills/pull/1792) | LibreOffice 超时不再误报成功，且验证输出中已无修订标记，提升文档技能可靠性 | OPEN |
| 7 | [Pyxel 复古游戏开发 Skill](https://github.com/anthropics/skills/pull/525) | 新增 Skill：2D 游戏构建/调试/试玩，覆盖像素美术、精灵动画、tilemap。3 月提交但 12 月仍活跃，是长尾存活时间最长的新增 Skill PR | OPEN |
| 8 | [md2video-audio Skill](https://github.com/anthropics/skills/pull/1703) | Markdown → Marp 幻灯片 → MP4 视频 + 拟真配音，零成本流水线 | OPEN |

---

## 二、社区需求趋势（来自 Issues）

1. **安全与信任边界**（最高热，48 评论）：[#492](https://github.com/anthropics/skills/issues/492) —— 社区 Skill 冒用 `anthropic/` 命名空间分发，构成提权风险，社区强烈要求命名空间隔离/签名验证机制。
2. **组织级 Skill 分发**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论）—— 期待组织内共享 Skill 库，替代 Slack 手传 `.skill` 文件的原始流程。
3. **Skill 创建/评估工具链可靠性**：[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383) —— `run_eval.py` 触发率恒为 0%、并行 worker UUID 串扰、Windows 兼容性，说明开发者正大规模自建 Skill 并依赖评估工具。
4. **上下文经济性**：[#1487](https://github.com/anthropics/skills/issues/1487) —— `claude-api` 单次注入 ~156k token 耗尽上下文，呼吁渐进式加载；[#1329](https://github.com/anthropics/skills/issues/1329) 提出 compact-memory（符号化压缩 agent 状态）。
5. **质量治理类新 Skill 提案**：[#1385](https://github.com/anthropics/skills/issues/1385)（推理质量三道门 Pipeline）、[#412](https://github.com/anthropics/skills/issues/412)（agent-governance 安全治理）。
6. **跨平台（Windows）兼容**：[#1120](https://github.com/anthropics/skills/issues/1120) 等多条 —— xlsx/skill-creator 均有 Windows 崩溃问题。

---

## 三、高潜力待合并 Skills（活跃但未合并）

- [#2045 webapp-testing 孤儿进程修复](https://github.com/anthropics/skills/pull/2045) —— 12/27 仍在更新，临近合并窗口
- [#2212 PDF 表单字段提取修复](https://github.com/anthropics/skills/pull/2212)、[#2215 slack-gif-creator 修复](https://github.com/anthropics/skills/pull/2215)、[#2214 react-resizable-panels 版本锁定](https://github.com/anthropics/skills/pull/2214) —— 同一作者（@AdityaxDeore）11 月批量修复，均绑定具体 Issue，12 月持续活跃，属“修 bug 类”最易合入
- [#1742 mcp-builder 兼容修复](https://github.com/anthropics/skills/pull/1742) —— MCP 2.x 迁移是刚需
- [#525 Pyxel Skill](https://github.com/anthropics/skills/pull/525) —— 存活 9 个月仍活跃，由上游作者本人提交
- [#1703 md2video-audio](https://github.com/anthropics/skills/pull/1703) —— 内容创作方向差异化明显

---

## 四、生态洞察（一句话）

**社区当前最集中的诉求已从“新增 Skill”转向“Skill 工具链的可靠性、安全信任边界与上下文经济性”**——即让已有 Skills（尤其 skill-creator 评估、M builder 兼容、文档三件套）真正可信、跨平台可用，并建立 `anthropic/` 命名空间与社区 Skill 之间的安全隔离。

---

# Claude Code 社区动态日报 · 2026-12-28

## 一、今日速览

今日无新版本发布，社区活动集中在 Bug 反馈与旧 Issue 处理上。讨论热度最高的是 macOS 平台的用量重置消失问题（#120099，48 条评论），以及 Opus 5.5 在生物研究场景被 `[bio]` 安全护栏误拦截的老问题（#108742）。另有大量 11 月下旬的旧 Issue 被批量标记 stale 并关闭，涉及桌面端、沙箱、Remote Control 等多个方向。

## 二、版本发布

过去 24 小时无新 Release。

## 三、社区热点 Issues

**1. [BUG] 用量重置消失（Resets disappeared）** — [#120099](https://github.com/anthropics/claude-code/issues/120099)
本月最热 Issue（48 条评论、15 👍）。macOS 用户报告额度重置机制失效，直接影响付费用户的成本感知，属于 area:cost 类高频痛点，尚无官方修复结论。

**2. `[bio]` 护栏误拦截分子生成模型研究** — [#108742](https://github.com/anthropics/claude-code/issues/108742)
Opus 5.5 与 Fable 5.2 在合法分子研究工作（读结果笔记、写进度摘要）中被安全护栏阻断，而 Sonnet 5.5 不受影响。模型安全策略的误伤问题持续困扰科研用户，与已关闭的 #112044 同属一类。

**3. Projects 的线程回复与 coordinator 消息无法推送到 iOS** — [#110094](https://github.com/anthropics/claude-code/issues/110094)
项目内所有自动消息（线程回复、notify 开启的 coordinator 帖子）均不触发 iPhone 推送，破坏了移动端“异步协作”的核心体验，10 👍 说明影响面较广。

**4. 个人计划限额重置后仍被自动扣费 $995.67** — [#83062](https://github.com/anthropics/claude-code/issues/83062)
长期挂账的计费争议 Issue，报告者已于 9 月勘误部分金额为 API 充值而非误扣，但完整对账仍未闭环，是计费透明度问题的代表案例。

**5. Computer use 的 Escape 键触发用户紧急停止并终结会话** — [#120967](https://github.com/anthropics/claude-code/issues/120967)
昨日新报：Claude 自身 `computer_batch` 发送的 Escape 与用户紧急停止手势冲突，导致会话被意外终止。自动化操作可靠性的典型问题。

**6. Desktop Remote Control 4 小时空闲断连且不可配置** — [#104361](https://github.com/anthropics/claude-code/issues/104361)
有稳定复现：会话 4 小时空闲后被强制停止，客户端误报“host offline”，重连静默且耗时数分钟。远程托管工作流的核心可用性问题。

**7. VS Code 2.1.328 回归：长 `/compact <指令>` 被当作附件粘贴而不执行** — [#111238](https://github.com/anthropics/claude-code/issues/111238)
标注 regression，2.1.327 正常。回退型 Bug 对升级用户影响直接，值得 VS Code 扩展用户关注。

**8. claude.ai connector 工具通过 `alwaysLoad` 强制全量加载** — [#115642](https://github.com/anthropics/claude-code/issues/115642)
实测每个首请求多耗 11–11.7k token（约 31.6k 字符 schema），且 mod 的 `tool.describe isDeferred:true` 对其无效。上下文成本优化方向的具体量化反馈。

**9. Desktop 插件 `$.prompt.fill` 的 decorations 不渲染** — [#101129](https://github.com/anthropics/claude-code/issues/101129)
终端能正常绘制而 Desktop 不能，暴露 Desktop 与 CLI 渲染路径不一致的问题，影响 mod 开发者。

**10. macOS 沙箱拒绝写 /tmp/claude-501（已关闭/stale）** — [#112077](https://github.com/anthropics/claude-code/issues/112077)
`/sandbox` 配置声明可写但实际 heredoc 与 `cd` 失败，属于配置语义与实际行为不符的典型沙箱问题，被 stale 关闭值得受影响用户持续跟进。

## 四、重要 PR 进展

过去 24 小时仅 1 条 PR 更新，且已关闭：

**1. 为 `claude` CLI 添加 bash/zsh/fish 补全脚本** — [#86626](https://github.com/anthropics/claude-code/pull/86626)（CLOSED）
提供随 CLI 安装自动同步的三种 shell 补全，兼容 macOS 自带 bash 3.2。该 PR 提交近半年后被关闭，社区期待官方是否会以其他方式内置补全支持。

## 五、功能需求趋势

从全部 50 条 Issue（含被 stale 关闭项）中，社区诉求集中在以下方向：

- **计费与用量透明度**：重置机制失效（#120099）、误扣费争议（#83062）、`alwaysLoad` 强制加载带来的 token 成本（#115642），cost 类问题热度最高。
- **Desktop / Cowork 体验**：多目录项目持久化配置（#102552）、侧栏会话管理（#99134、#99355）、折叠回复快速定位提问（#112069）、会话显示模型图标（#112073）——桌面端 UI 仍是需求密度最高的区域。
- **沙箱能力边界**：允许 PTY（#111852）、/tmp 写入修复（#112077），headless agent CLI 场景受限明显。
- **插件/Mod API 扩展**：向右侧面板添加区块（#112060）、ui.render 仅设置 ToolGroup 摘要行（#112038）——生态开发者希望有更细粒度的 UI 注入点。
- **Remote Control / 移动端可靠性**：并行线程支持（#112059）、AskUserQuestion 消息丢失（#112076）、推送覆盖不全（#110094）。
- **模型行为**：安全护栏对科研场景的误拦截（#108742、#112044）。

## 六、开发者关注点

1. **成本不可控感**是当前最强痛点：从个人计划扣费到 connector 强制加载的隐性 token 开销，用户要求“看得见、管得住”的用量与计费机制。
2. **Desktop 与 CLI 行为不一致**：渲染（#101129）、fork 会话感知（#112054）、初始化挂起（#111758）等问题反复出现，Desktop 端质量仍落后于 CLI。
3. **大批旧 Issue 被 stale 关闭**：今日更新中约半数为 11 月问题被批量标记 stale，部分（如沙箱 /tmp、安装器签名验证 #112040）并未明确解决，社区可能需要重新开票跟进。
4. **版本回归需警惕**：2.1.328 的 VS Code compact 回归（#111238）提示升级前应关注 regression 标签。
5. **科研用户对模型安全策略的诉求**：希望护栏能区分合法分子生物学/生成模型研究与真正风险内容，或提供可申诉的通道。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-28

## 一、今日速览

Codex 今日迎来 **9 个 alpha 版本连续发布**（v0.181.0-alpha.24 至 alpha.32），CLI 迭代节奏极快。过去 24 小时涌现大量由 `@copyberry[bot]` 提交并快速合入的 PR，集中在 **Python/TypeScript SDK 的功能补全**（线程管理、工具隔离、turn 中途控制等）。社区侧，**Codex Cloud 工作区离线无法恢复**成为当日最集中的新增 bug 反馈，配额计量异常问题也持续升温。

---

## 二、版本发布

**Rust CLI 密集迭代**（24 小时内 9 个 alpha）：
- [v0.181.0-alpha.32](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32)
- v0.181.0-alpha.31 / alpha.30 / alpha.29 / alpha.28 / alpha.27 / alpha.26 / alpha.25 / alpha.24

均未附带详细 changelog，从对应 PR 推断主要为 SDK 能力增强与稳定性修复。正式版 v0.181.0 应在近期发布。

---

## 三、社区热点 Issues

1. **[#57641](https://github.com/openai/codex/issues/57641)** — 桌面应用 26.1023.6123.0 更新后，Windows 11 下 CLI `@Browser` 报 "browser access host is unavailable"。92 条评论、61 👍，**热度最高的长期未解 bug**，涉及桌面应用与 CLI 的浏览器桥接。

2. **[#71248](https://github.com/openai/codex/issues/71248)** — Codex Cloud 任务执行中 exec-server 返回 HTTP 502，已有工作区无法恢复。当日新增、17 条评论，是今日多起同类报告的代表（见 #71262、#71265）。

3. **[#46182](https://github.com/openai/codex/issues/46182)** — 桌面应用归档的云任务只能“取消归档”、无法删除。49 条评论，数据控制权诉求强烈。

4. **[#51675](https://github.com/openai/codex/issues/51675)** — macOS 桌面端云任务重启后从侧边栏消失，需通过 Dots 直读恢复。35 条评论，涉及本地索引与云会话一致性。

5. **[#61773](https://github.com/openai/codex/issues/61773)** — 请求提供经认证的精确线程唤醒 API，供多代理中继（Synloq）唤醒空闲 Codex Desktop 线程。反映**多代理编排**的深度集成需求。

6. **[#63552](https://github.com/openai/codex/issues/63552)** — macOS Desktop Work 下 OAuth MCP 报 "Auth required"，而 CLI 可正常发现工具。18 条评论，MCP 认证在桌面端的实现差异。

7. **[#48490](https://github.com/openai/codex/issues/48490)** — 跨设备会话同步陈旧：iPhone 持续收发新消息而 Windows/web 端冻结在旧版本。18 条评论。

8. **[#64325](https://github.com/openai/codex/issues/64325)** — 自 11/19 起几乎所有请求被扣住至完整响应才输出（非流式）。疑似安全检查层引入的流式回退，影响 ProMax 用户日常体验。

9. **[#70378](https://github.com/openai/codex/issues/70378)** / **[#71280](https://github.com/openai/codex/issues/71280)** — 5 小时配额异常：恢复一个短会话 4 分 26 秒耗尽全部额度；另一用户 8 分 22 秒显示已用 48%。**配额计量疑似回归**，值得 Plus 用户警惕。

10. **[#63723](https://github.com/openai/codex/issues/63723)** — GPT-6.2 代理执行严重回归：MCP 工具调用成功后模型仍提前终止回合。模型行为类问题，14 条评论。

---

## 四、重要 PR 进展

以下 PR 均已于今日合入（全部由 copyberry bot 高速推进）：

1. **[#71230](https://github.com/openai/codex/pull/71230)** — TS SDK 支持**运行中转向（steer）**：调用方可在 Codex 执行期间发送修正而无需开启新 turn，通过 `onTurnStarted` 获取 `ActiveTurn` 句柄。SDK 交互范式的关键升级。
2. **[#71220](https://github.com/openai/codex/pull/71220)** — Python SDK 新增**隔离工具任务** `isolated_tools.run()`，将 Codex 限制为仅调用方提供的函数，增强安全边界。
3. **[#71227](https://github.com/openai/codex/pull/71227)** — TS SDK 支持线程本地标签与**确认式线程删除**，直接回应 #46182 的删除诉求。
4. **[#71239](https://github.com/openai/codex/pull/71239)** — exec-server Noise 连接上支持**校验式二进制文件下载**，替代整文件 base64 编码，改善大文件传输。
5. **[#71218](https://github.com/openai/codex/pull/71218)** — Python SDK 支持在 turn 进行中**切换模型**（实验性 `set_model`），便于工具调用响应用不同模型处理。
6. **[#71222](https://github.com/openai/codex/pull/71222)** — Python SDK `stream_text()` 在 turn 失败时抛出 `TurnFailedError`，修复静默截断被误认为完整答案的隐患。
7. **[#71139](https://github.com/openai/codex/pull/71139)** — 允许 Codex 将 **Python 函数作为线程级工具**调用，打通宿主应用数据（如团队归属查询）。
8. **[#71211](https://github.com/openai/codex/pull/71211)** — 修复高级 Python 客户端全局通知无限缓冲导致的内存膨胀。
9. **[#71143](https://github.com/openai/codex/pull/71143)** — TS SDK 客户端可分页浏览、检查并重命名已保存线程（`listThreads()`）。
10. **[#71208](https://github.com/openai/codex/pull/71208)** — 修复符号链接项目中插件 MCP 服务器启动目录错误；[#71157](https://github.com/openai/codex/pull/71157) 则修复 TUI 将未确认的用量重置误报为失败——**与配额类 issue 直接相关**。

---

## 五、功能需求趋势

1. **SDK 深度编程化**：今日 PR 几乎全部投向 Python/TS SDK（线程生命周期、turn 控制、工具隔离、错误语义），官方重心明显在**把 Codex 变成可嵌入的 agent 运行时**。
2. **多代理与外部编排**：#61773（线程唤醒 API）、#59486（本地会话向 Dot 汇报）表明社区在用 Codex 构建 agent 集群，需要官方 API 支持。
3. **数据生命周期控制**：归档任务的删除（#46182）、云任务数据恢复（#71265）——用户对云端产物所有权的诉求持续增强。
4. **跨设备/跨端一致性**：会话同步陈旧（#48490）、Windows 创建会话缺失（#60941）、云任务侧边栏消失（#51675）。
5. **UI 效率**：多标签顶部展示（#18778，18 👍）、超大线程的上下文分叉（#38091 已关闭）。

---

## 六、开发者关注点

- **Codex Cloud 可用性是当日最大痛点**：至少 4 个新 issue（#71248、#71262、#71265、#67909）报告工作区离线/502/无法恢复，部分涉及数据抢救，需关注官方响应。
- **配额计量异常**：#70378 与 #71280 显示 5 小时额度消耗速率异常，#71157 的 TUI 修复暗示用量状态同步存在已知缺陷。
- **安全检查误伤**：#64325（流式被扣）、#70439 / #71274（`cyber_policy` 在良性开发场景误触发），安全层与开发体验的平衡仍待调优。
- **模型行为回归**：GPT-6.2 过早终止回合（#63723）、GPT-6.3 Astra 跨账号表现差异（#70077）、12 月中旬以来记忆需更多提醒（#70620）——升级模型版本前建议先做回归验证。

---

*数据截至 2026-12-28，来源：github.com/openai/codex 公开动态。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-28 | 数据来源：github.com/google-gemini/gemini-cli**

---

## 一、今日速览

过去 24 小时无新版本发布。社区活跃度集中在代码质量改进上：新增多个高质量社区 PR，涉及 symlink 设置写入、`.env` 内容保护、沙箱安全检查等实际问题修复；Agent/子代理（Subagent）相关议题持续占据 Issue 热点，包括子代理错误状态上报、AST 感知工具探索等方向。

---

## 二、版本发布

无（今日无新 Release）。

---

## 三、社区热点 Issues

1. **#22323 [P1] 子代理达到 MAX_TURNS 后误报成功**（评论 14）
   `codebase_investigator` 触发最大轮次限制后仍上报 `status: "success"`，掩盖了任务中断事实。这是 P1 级可信度问题，影响用户对 Agent 执行结果的判断。
   🔗 https://github.com/google-gemini/gemini-cli/issues/22323

2. **#19873 [P2] 零依赖 OS 沙箱 + 执行后意图路由**（评论 9）
   期望利用 Gemini 3 原生 bash 能力（grep/sed/awk 链式调用），在不牺牲安全性的前提下释放模型原生能力。方向性大讨论，社区参与度高。
   🔗 https://github.com/google-gemini/gemini-cli/issues/19873

3. **#22232 [P3] browser_agent 会话接管与锁恢复**（评论 8）
   浏览器 profile 被锁定时 fail-fast 策略过于脆弱，需自动接管孤儿进程会话。
   🔗 https://github.com/google-gemini/gemini-cli/issues/22232

4. **#22745 [P2] AST 感知文件读取/搜索/映射评估（EPIC）**（评论 7）
   评估 AST 工具能否减少 token 浪费与错位读取，是当前效率优化的重要探索方向，下辖多个子议题（#22746/#22747）。
   🔗 https://github.com/google-gemini/gemini-cli/issues/22745

5. **#21968 [P2] Gemini 不主动使用 skills 和子代理**（评论 7）
   用户反馈自定义 skills/子代理几乎不会自主触发，只在显式指令时使用，反映 Agent 编排调度的实际短板。
   🔗 https://github.com/google-gemini/gemini-cli/issues/21968

6. **#30624 `--delete-session` 可能删除错误的会话**（评论 5）
   UUID 不匹配时会误删其他会话，属数据安全风险，且是近期新增 Issue。
   🔗 https://github.com/google-gemini/gemini-cli/issues/30624

7. **#21983 [P1] browser 子代理在 Wayland 下失败**（评论 5）
   Linux 桌面（Wayland）用户的基本可用性问题。
   🔗 https://github.com/google-gemini/gemini-cli/issues/21983

8. **#23571 [P2] 模型频繁在随机位置创建临时脚本**（评论 4）
   工作区污染问题，清理成本高，影响 git 提交卫生。
   🔗 https://github.com/google-gemini/gemini-cli/issues/23571

9. **#22672 [P2] Agent 应阻止破坏性行为**（评论 4）
   模型在可用更安全替代方案时仍使用 `git reset`、`--force` 等，涉及数据库维护等高危场景。
   🔗 https://github.com/google-gemini/gemini-cli/issues/22672

10. **#24246 [P2] 工具数 > 128 时触发 400 错误**（评论 3）
    MCP 生态下工具数量激增，CLI 缺乏智能作用域限制，是扩展性瓶颈。
    🔗 https://github.com/google-gemini/gemini-cli/issues/24246

---

## 四、重要 PR 进展

1. **#31089 修复 settings.json 为 symlink 时被覆盖的问题**
   dotfiles 用户保存设置时 symlink 被替换为普通文件，现改为穿透写入目标路径。
   🔗 https://github.com/google-gemini/gemini-cli/pull/31089

2. **#31102 扩展配置更新时保留 .env 原有内容**
   防止 `gemini extensions config` 整体重写 `.env` 导致引用/转义值被截断及其他密钥丢失——安全相关。
   🔗 https://github.com/google-gemini/gemini-cli/pull/31102

3. **#31090 [安全] 沙箱 `__write` 命令目标路径未校验**
   只读命令分类器信任 `__write` 但从不检查写入目标，存在沙箱逃逸隐患，这是安全修复重点。
   🔗 https://github.com/google-gemini/gemini-cli/pull/31090

4. **#30956 MCP `resource_link` 内容包入 untrusted_context**
   补齐 MCP 返回内容的安全边界，与 text/resource 块一致，防注入。
   🔗 https://github.com/google-gemini/gemini-cli/pull/30956

5. **#31099 长文本 token 估算丢失非 ASCII 权重**
   超过 10 万字符后 CJK 文本 token 估算骤降 6 倍，影响中文用户上下文管理精度。
   🔗 https://github.com/google-gemini/gemini-cli/pull/31099

6. **#31098 压缩截断文件按会话隔离**
   修复跨会话/恢复会话时 `tool-outputs` 文件互相覆盖导致完整输出丢失的问题。
   🔗 https://github.com/google-gemini/gemini-cli/pull/31098

7. **#30590 [help wanted] 新增 tools.callTimeout 工具调用超时配置**
   支持单工具调用级超时中止，超时后返回可恢复的 `TOOL_CALL_TIMEOUT` 错误并保留部分输出。
   🔗 https://github.com/google-gemini/gemini-cli/pull/30590

8. **#29546 非交互模式支持 /skill-name 激活技能**
   打通 CLI 脚本化流程中的技能调用，对自动化流水线用户价值大。
   🔗 https://github.com/google-gemini/gemini-cli/pull/29546

9. **#31087 修复乌尔都语/阿拉伯语换行时阅读顺序错乱**
   RTL 语言渲染修复，本地化质量改进。
   🔗 https://github.com/google-gemini/gemini-cli/pull/31087

10. **#30788 [已合并] 显式指定 gemini-3-pro-preview 被静默改写**
    强制 `--model` 请求不再被 3.1 滚动升级覆盖，仅 `auto`/`pro` 别名生效。
    🔗 https://github.com/google-gemini/gemini-cli/pull/30788

---

## 五、功能需求趋势

从今日 Issue 全景看，社区需求集中在以下方向：

- **Agent/子代理体系（最热）**：子代理并行协作与共享内存（#18287）、后台化 Ctrl+B（#22741）、可分享轨迹（#22598）、本地子代理 Sprint（#20195）、子代理评测体系（#22601）——子代理是当前绝对主线。
- **安全与沙箱**：零依赖 OS 沙箱（#19873）、破坏性行为防护（#22672）、per-workspace 策略（#18397）。
- **上下文/Token 效率**：AST 感知读取（#22745/#22747）、"Tactful Extraction" 精准读取（#19561，提及单轮 36.6k token 基线）、文件化任务追踪替代 WriteToDo（#18836）。
- **工具扩展性**：>128 工具 400 错误（#24246）、通过 settings.json 发现子代理（#18285）。
- **浏览器代理健壮性**：会话锁恢复（#22232）、Wayland 支持（#21983）。

---

## 六、开发者关注点

1. **Agent 结果可信度**：子代理中断却报成功（#22323）、浏览器代理在 Wayland 静默失败（#21983）——用户无法信任 Agent 的自我报告是高频痛点。
2. **Agent 主动性不足**：skills 和子代理需显式触发才使用（#21968），编排调度能力是体验瓶颈。
3. **工作区卫生**：临时脚本乱放（#23571）、会话误删（#30624）等数据/文件管理问题。
4. **安全边界感知**：社区对沙箱绕过、`.env` 数据保护、MCP 注入面的贡献活跃，表明安全已成一等公民议题。
5. **非英文/多平台兼容**：CJK token 估算（#31099）、RTL 渲染（#31087）、Wayland——生态多元化需求持续涌现。

---
*本日报基于 GitHub 公开数据自动汇总，由 AI 技术分析师生成。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-28 | 数据来源：github.com/github/copilot-cli**

---

## 1. 今日速览

今日 Copilot CLI 仓库无新版本发布、无活跃 PR，动态集中在 Issues 侧：共 6 条 Issue 在过去 24 小时有更新。新增 2 条问题（#5863 涉及 MCP 服务器未随会话恢复启动，#5861 涉及 Issues 标签页不显示指派的 issue），Windows 平台的沙箱网络限制（#5580）与路径规范化（#5737）仍是持续讨论的焦点。

---

## 2. 版本发布

过去 24 小时无新 Release。

---

## 3. 社区热点 Issues

> 今日仅 6 条更新 Issue，全部列出，按关注度排序。

1. **Windows 沙箱阻止直接 TCP 连接**（#5580）⭐ 讨论最多（6 评论）
   - Windows 下即使主机名与 IP 均在允许列表内，直接 TCP 连接仍被沙箱拒绝（错误码 10013 / AccessDenied）。属于权限沙箱与 Windows 平台交叉的核心问题，影响内网工具（如 Nexus）集成。
   - https://github.com/github/copilot-cli/issues/5580

2. **Windows 扩展长度路径（`\\?\` 前缀）未规范化**（#5737）
   - 同一目录在 Sessions 标签页与 `/resume` 选择器中显示为两种形式，影响可读性、相关性分组、文件夹搜索与 `--cwd` 过滤。属于会话管理与 Windows 平台的体验一致性缺陷。
   - https://github.com/github/copilot-cli/issues/5737

3. **空闲卸载的聊天恢复时，插件 stdio MCP 服务器未重新启动**（#5863，新）
   - 桌面 App 中插件 hooks 正常运行但 MCP server 进程未启动，工具列表为空。对重度 MCP 插件用户是功能性故障，需关注。
   - https://github.com/github/copilot-cli/issues/5863

4. **Issues 标签页不显示指派给我的 issue**（#5861）
   - CLI 内创建的 issue 在指派给自己后不出现在 Issues 标签页，影响 CLI 端 GitHub 工作流闭环。
   - https://github.com/github/copilot-cli/issues/5861

5. **`/diff` 支持在外部编辑器打开当前文件并返回评审**（#5859）
   - 功能请求：在 diff 评审中快速查看上下文或手动修改文件，避免退出 `/diff` 后重新定位。反映 review 工作流仍是高频打磨点。
   - https://github.com/github/copilot-cli/issues/5859

6. **Agent 卡住不返回结果（Automate 流程构建）**（#5862，标记 triage:needs-human）
   - 用户反馈 Agent 长时间卡住无响应，并询问 credit 消耗补偿问题。属产品可用性诉求，非 CLI 核心缺陷。
   - https://github.com/github/copilot-cli/issues/5862

---

## 4. 重要 PR 进展

过去 24 小时无 PR 更新。

---

## 5. 功能需求趋势

- **MCP / 插件生态可靠性**：会话恢复后 MCP server 不重启（#5863）表明插件生命周期管理是当前社区关注重点。
- **`/diff` 评审工作流增强**：对外部编辑器集成、上下文查看的需求（#5859）持续存在。
- **CLI 内 GitHub 原生功能完整性**：Issues 标签页数据同步（#5861）反映用户期望 CLI 成为 GitHub 工作流的一等公民。
- **会话管理与路径规范化**：Windows 长路径去重（#5737）指向跨平台一致性需求。

---

## 6. 开发者关注点

- **Windows 平台是重灾区**：6 条 Issue 中 3 条涉及 Windows（沙箱网络、路径规范化），沙箱权限模型与 Windows 网络栈的兼容性是最大痛点。
- **沙箱网络策略颗粒度不足**：即使配置了 hostname/IP 白名单仍被拦截（#5580），说明网络权限规则的实际生效逻辑与用户预期存在偏差。
- **Agent 稳定性与资源消耗**：Agent 卡死（#5862）及随之而来的 credit 损失担忧，是用户信任层面的风险信号，官方需在超时/恢复机制与计费保护上给出方案。
- **长会话生命周期管理**：空闲卸载与恢复机制（#5863）可能成为 bug 高发区，值得持续跟踪。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-28

## 📌 今日速览

过去 24 小时无新版本发布。社区焦点集中在 OpenChamber 2.12.1 更新引发的 `UND_ERR_SOCKET` 连接故障（两条同源 Issue），以及一批修复 Windows shell 解析、macOS PTY 5 秒延迟、compaction 活锁等长期痛点的 PR 集中合入。贡献者 @Guuh-dev 提交的修复 #67418 TUI 100% CPU 挂起的 PR 值得关注。

## 🚀 版本发布

今日无新 Release。

## 🔥 社区热点 Issues

1. **[FEATURE] "Auto mode" LLM 模型分类器自动审批权限** [#37564](https://github.com/anomalyco/opencode/issues/37564)
   👍 74、14 条评论，热度最高。希望用分类器自动判断权限审批，对标其他 agent 工具的类似能力，是社区长期呼声。

2. **NUL 字节内容导致会话 "Invalid request parameters" 永久损坏** [#58354](https://github.com/anomalyco/opencode/issues/58354)
   已复现。Venice AI 供应商对 NUL 字节返回 400，坏数据已持久化到历史中，会话反复失败，属高严重性数据损坏类 bug。

3. **跨供应商 tool-call ID 超长，永久性搞坏会话** [#54146](https://github.com/anomalyco/opencode/issues/54146)
   已复现。切换模型/供应商后每次请求 400，长会话被"砖化"，与 #58354 同属会话持久化数据损坏问题。

4. **OpenChamber 2.12.1 后 acp-proxy 空闲即断（UND_ERR_SOCKET）** [#76652](https://github.com/anomalyco/opencode/issues/76652) / [#76735](https://github.com/anomalyco/opencode/issues/76735)
   昨日升级后新爆发，同一作者提交两条。空闲时间相关，重试也失败，重启仅暂时缓解，疑似 2.12.1 回归。

5. **Windows 嵌套 shell 引号逃逸导致递归删除盘根** [#66771](https://github.com/anomalyco/opencode/issues/66771)
   权限扫描器未能识别 `cmd /c` 内层引号剥离，`rmdir /s /q` 实际作用到盘根——**安全问题**，相关修复已出现在 PR #66802。

6. **macOS 每次 shell 调用固定 ~5 秒延迟** [#64080](https://github.com/anomalyco/opencode/issues/64080)
   PTY 守护进程握手失败但每次调用都重试且不落锁到 fallback，纯性能损耗，修复同样在 PR #66802 覆盖范围内。

7. **Watchdog 静默击杀"慢而未死"的服务并无界恢复所有会话** [#76138](https://github.com/anomalyco/opencode/issues/76138)
   3×2s 超时判定过于激进，Windows 上不写持久化日志，随后无界恢复全部会话，桌面版稳定性风险。

8. **compaction "Nothing to compact yet" 活锁会话** [#69634](https://github.com/anomalyco/opencode/issues/69634)
   小上下文本地模型在压缩缓冲区附近触发硬中止并活锁，本地模型用户的核心可用性问题。

9. **HTTPS_PROXY 在 Node.js 运行时被忽略** [#67295](https://github.com/anomalyco/opencode/issues/67295)
   Bun 二进制正常、Node 嵌入场景绕过代理直连，企业内网用户的常见痛点。

10. **Compaction 静默丢弃未消费的工具结果图片** [#66826](https://github.com/anomalyco/opencode/issues/66826)
    预计算摘要换入后图片被序列化为纯文本丢弃，导致模型反复重读图片，浪费 token 与延迟。

## 🛠️ 重要 PR 进展

1. **[fix(tui)] 在响应式 effect 内 untrack focus/blur 调用** [#76730](https://github.com/anomalyco/opencode/pull/76730)
   修复 #67418：插件监听 `focused_editor` 并读取信号导致 TUI 100% CPU + 内存无限增长。今日新提交，OPEN。

2. **[fix(core)] read 工具拒绝无音频数据的 WAV** [#76740](https://github.com/anomalyco/opencode/pull/76740)
   响应今日 Issue #76738，本地校验空音频，避免上游 `audio_too_short` 失败毁掉整轮。

3. **[fix(core)] Windows 路径、shell 引号与 PTY 清理（合集）** [#66802](https://github.com/anomalyco/opencode/pull/66802)
   一口气关闭 6 个高严重性 Issue（含 #66771 递归删除、#64080 5 秒延迟、#64317 worktree 锁目录），今日合入 CLOSED。

4. **[fix(mcp)] 并发 server 添加、ACP elicitation 与工具名提示** [#66842](https://github.com/anomalyco/opencode/pull/66842)
   修复 #66790 MCP 串行连接阻塞 RPC 等三处问题，合入。

5. **[fix(app)] HOME 位于 /usr 下时允许本地文件预览** [#76729](https://github.com/anomalyco/opencode/pull/76729)
   BSD 类系统路径特例修复，当日提交当日合入。

6. **[feat(release)] 增加浮动 v2 Docker 标签** [#76731](https://github.com/anomalyco/opencode/pull/76731)
   解决 #52326：发布只推版本标签、无法追踪 v2 稳定线的问题，对自托管部署用户重要。

7. **[fix(desktop)] 插件更新 session.header 槽位时保持紧凑头稳定** [#76736](https://github.com/anomalyco/opencode/pull/76736)
   定时器刷新的插件导致头部布局抖动，合入。

8. **[fix(core)] 迁移事务内重新检查 schema 状态** [#66865](https://github.com/anomalyco/opencode/pull/66865)
   多进程并发 DDL 竞态修复（#53879），SQLite 数据完整性改进。

9. **[feat(app)] OpenCode Go 设置页面** [#66829](https://github.com/anomalyco/opencode/pull/66829)
   新增内置 GUI 设置页，位于 Providers 之前，桌面/Web 通用。

10. **[feat(core)] Code Mode 可保存可复用工具（tool.define）** [#66836](https://github.com/anomalyco/opencode/pull/66836)
    Code Mode 脚本可沉淀为可调用工具，`codemode_tools` flag 控制，仅本地/开发构建启用——值得关注的新能力方向。

## 📈 功能需求趋势

- **权限与自动化**：Auto mode 分类器自动审批（#37564，👍74）呼声最强；权限规则"配了但不生效"（#65290）亟待补齐
- **多供应商/本地模型兼容**：小上下文窗口 compaction（#69634）、跨供应商 tool-call ID 长度（#54146）、Anthropic 协议转换降级（#53633）——本地模型与混用供应商是明显趋势
- **IDE/客户端集成稳定性**：ACP 代理连接（#76652/#76735）、MCP 并发（#66790）、跨设备会话分组（#76471）
- **国际化与输入体验**：韩文输入渲染（#76649）、Windows-1252 解码（#64170）、Galician 翻译 PR（#66581）
- **TUI 体验打磨**：语法高亮覆盖（Verilog，#76720）、翻页保留上下文行（#76711）、引文快捷键（#64634）

## ⚠️ 开发者关注点

- **会话持久化数据损坏是最大痛点**：#58354、#54146、#55035 均表现为坏数据写入历史后无法恢复，缺乏"降级而非硬失败"的兜底
- **升级回归风险**：OpenChamber 2.12.1 的 socket 断连集中爆发在 12-26 升级后的 24 小时内，建议使用 ACP 代理的用户暂缓升级
- **Windows 一等公民支持不足**：编码（#64170）、PTY 孤儿进程锁目录（#64317）、引号解析安全（#66771）持续积累
- **嵌入式/企业场景**：Node.js 下代理被忽略（#67295）、`GET /api/vcs` 冷启动连带加载全部 MCP（#66454），对 SDK 集成与多项目管理影响明显
- **可观测性欠缺**：#76138 指出 Windows 上无持久化日志，排障困难

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-28

## 1. 今日速览

昨夜发布 v0.32.0-nightly.20261227（[86ebe1c4](https://github.com/QwenLM/qwen-code/releases)）。**Managed Git 引擎**成为今日绝对主线——@wenshao 一天内提交了 7 个以上相关 PR，覆盖分支/远程操作、变更审查、快照补丁导出与能力协商的完整链路。同时，Auto 模式分类器可靠性、自动记忆 token 膨胀等核心问题获得集中修复，ACP 运行时的 Web Shell 集成缺陷也由 @sorrycc 修复。

## 2. 版本发布

**v0.32.0-nightly.20261227.86ebe1c4**（[Release](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0-nightly.20261227.86ebe1c4)）
- 含 #22549：为 member send_message 漏斗钉住冲突恢复分类的测试（serve 稳定性）

## 3. 社区热点 Issues

1. **[#15486](https://github.com/QwenLM/qwen-code/issues/15486)（OPEN, P1）自动压缩后尺寸估计重复计数 + 20K pad** — 压缩期间待处理工具结果被计两次，导致回合被截断或以 `max_tokens: 1` 发送。P1 核心 bug，12 条评论，上下文性能路线关键。
2. **[#14203](https://github.com/QwenLM/qwen-code/issues/14203)（OPEN, P2）请求尾记忆目录导致 llama.cpp/Ollama 全量重处理** — 自动记忆目录每步都变导致 hybrid 模型 KV cache 全失效，性能退化的实际案例，社区认可（👍2）。
3. **[#22718](https://github.com/QwenLM/qwen-code/issues/22718)（CLOSED）自动记忆 description 无长度上限，单字段膨胀 50k–100k+ token** — 与 #15486/#14203 共同勾勒出 memory 注入的 token 管理短板，已修复关闭。
4. **[#22798](https://github.com/QwenLM/qwen-code/issues/22798)（OPEN, P2）Auto 模式 Stage 1 分类器在本地 OpenAI 兼容模型上间歇失败** — 使用 Unsloth Studio 本地模型的用户提交了已测试的 JSON schema 兼容修复方案，本地模型兼容是高频诉求。
5. **[#22580](https://github.com/QwenLM/qwen-code/issues/22580)（OPEN, P2, 安全）Windows 路径含空格时 git 路由泄露宿主路径** — `redactGitPaths` 只匹配反斜杠根路径的脱敏漏洞，涉及 Windows + git + serve 的安全边界。
6. **[#22741](https://github.com/QwenLM/qwen-code/issues/22741)（OPEN, P2）内置 diff-remember：磁盘文件变更自动通知模型** — 免去用户手动“重读文件”，是提升 agent 时效感知的实用提案。
7. **[#22667](https://github.com/QwenLM/qwen-code/issues/22667)（OPEN, P3）headless CLI 支持按次调用选择 reasoning effort** — 交互模式已有该控制，自动化工作流缺失，反映 CLI 无头模式的功能差距。
8. **[#15750](https://github.com/QwenLM/qwen-code/issues/15750)（OPEN, P3, ready-for-agent）Stage F 遗留故障门测试** — multi-agent 故障注入测试的长期跟踪项，FG6–FG13 遗留欠账集中地，22 条评论。
9. **[#22745](https://github.com/QwenLM/qwen-code/issues/22745) / [#22686](https://github.com/QwenLM/qwen-code/issues/22686)（CLOSED）CI 失败两例** — process-env-guard 与 build-artifact 测试失败，均已处置。CI 报告类 issue（#20732/#20783 累计 657 条评论）仍是仓库噪音主要来源。
10. **[#22754](https://github.com/QwenLM/qwen-code/issues/22754)（CLOSED）MCP 服务器重启后 404 状态丢失会话不触发恢复** — 来自 #22100 评审的遗留缺口，MCP 连接韧性问题持续被关注。

## 4. 重要 PR 进展

**Managed Git 引擎系列（@wenshao，今日主线）**
1. [#22789](https://github.com/QwenLM/qwen-code/pull/22789) — 独立 Managed Git 引擎：分支/远程增删的只读预测与独立观察。
2. [#22787](https://github.com/QwenLM/qwen-code/pull/22787) — 变更审查、暂存与提交：临时存储预测、一次性身份提交，仅提交已审查索引。
3. [#22802](https://github.com/QwenLM/qwen-code/pull/22802) / [#22796](https://github.com/QwenLM/qwen-code/pull/22796) — 快照绑定补丁导出与变更检查（2 MiB 响应上限、checkout 前后身份校验）。
4. [#22804](https://github.com/QwenLM/qwen-code/pull/22804) / [#22799](https://github.com/QwenLM/qwen-code/pull/22799) — 按需 Git capabilities 协商与 Web Shell 侧 Git 访问发现。
5. [#22803](https://github.com/QwenLM/qwen-code/pull/22803) — SQL journal 记录 Git 操作结果与恢复证据，支撑 actor-scoped 重放。

**其他重要 PR**
6. [#22757](https://github.com/QwenLM/qwen-code/pull/22757)（@sorrycc）— ACP 运行时集成修复：工具元数据规范化、session context 与模型/模式同步。
7. [#22759](https://github.com/QwenLM/qwen-code/pull/22759)（@sorrycc）— 缺失 session 加载返回 404、清理已删除分屏、移除 archive-generation sidecar。
8. [#22528](https://github.com/QwenLM/qwen-code/pull/22528) — Web Shell 内联创建/编辑技能并从 GitHub 来源刷新，附截图演示。
9. [#22715](https://github.com/QwenLM/qwen-code/pull/22715) — 全局用户自动记忆目录豁免 AUTO 模式保护写路径，与项目级豁免对齐。
10. [#22740](https://github.com/QwenLM/qwen-code/pull/22740) — 文件读取路由覆盖 `context.includeDirectories` 中的额外工作区目录。

## 5. 功能需求趋势

- **Managed Git / 多代理可观测性**：绝对主线，本周将 Git 全链路（发现→审查→提交→审计）引入 Managed Agent 体系，且全部采用预测+独立验证的安全设计。
- **上下文与 token 性能**（roadmap/context-performance）：压缩计数 bug（#15486）、记忆目录缓存失效（#14203）、记忆注入膨胀（#22718）三连击，是社区最痛的性能主题。
- **Auto 模式可靠性 + 本地模型兼容**：分类器失败（#22798）、MCP 会话恢复（#22754）指向同一点——非官方 OpenAI 兼容端点的容错。
- **Web Shell UX 打磨**：异步提问卡“Ask for details”（#22785 已修）、后台子代理实时状态（#13898）。
- **Headless/自动化工作流**：按次选择 reasoning effort（#22667）、状态栏输出 reasoning effort（#22703）。

## 6. 开发者关注点

1. **Token 管理是当前最大痛点**：自动压缩、记忆注入、缓存失效相互叠加，长会话成本与稳定性问题集中爆发。
2. **本地/自托管模型兼容性**：OpenAI 兼容端点的 schema 偏差直接影响 Auto 模式可用性，社区已开始贡献修复。
3. **CI 噪音高企**：CI failure bot 每日产生数百条评论，flaky 测试 deflake 流程（#22747、#22738）运转中但消耗维护带宽。
4. **Windows 一致性仍需补课**：路径脱敏（#22580）等 Windows 特有 bug 表明多平台测试覆盖不均。

---
*数据来源：GitHub QwenLM/qwen-code，过去 24 小时（截至 2026-12-28）*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*