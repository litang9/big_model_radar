# AI CLI 工具社区动态日报 2026-12-30

> 生成时间: 2026-12-30 01:19 UTC | 覆盖工具: 7 个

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

# AI CLI 工具生态横向对比分析报告 · 2026-12-30

---

## 1. 生态全景

AI CLI 工具已从“命令行补全工具”演进为覆盖桌面端、SDK/runtime、远程会话、多代理编排的完整开发平台。当前生态呈现三条主线：**多代理与子代理体系深化**（Claude Code、Gemini CLI、Qwen Code 均重度投入）、**服务端托管形态兴起**（Qwen Managed Agent、Codex Cloud、OpenCode Web Remote），以及**成本与权限可控性成为付费用户的核心诉求**。值得注意的是，所有头部工具都进入了“功能扩张 → 回归频发 → 收紧安全边界”的循环，版本质量波动与模型行为漂移成为普遍信任风险。

---

## 2. 各工具活跃度对比

| 工具 | 版本发布 | 热点 Issue 焦点 | PR 活跃度 | 整体状态 |
|---|---|---|---|---|
| **Claude Code** | 无 | 站点封锁误伤（297 评论）、限额重置消失、Opus 5.6 行为退化 | 仅 3 个 PR 更新，无功能合并 | 维护模式，问题积压 |
| **OpenAI Codex** | 无 | 模型路由/计费质疑、WebSocket 稳定性（4 月至今） | 仅 2 个 PR 更新，明显偏低 | 社区不满升温 |
| **Gemini CLI** | 无 | Subagent 可信度、Token 成本焦虑 | **10+ 安全/修复 PR 密集合入** | 社区共建最活跃 |
| **Copilot CLI** | **2 个版本**（v1.0.130-16/17） | SDK 僵尸进程、Fusion judge 降级、BYOK 配置失效 | 无 PR 更新 | 发布节奏快，回归频发 |
| **Kimi Code** | — | — | — | 过去 24h 无活动 |
| **OpenCode** | **v2.7.0** | 服务死锁、subagent 压缩失败 | **10+ PR，含语音/专注模式等实验性功能** | 快速迭代期 |
| **Qwen Code** | **2 个版本**（v0.34.1-preview + SDK） | P1 消息路由缺陷、CI 失效追踪（400 评论） | **10+ PR，Managed Agent 密集落地** | 工程投入最重 |

**发布节奏**：Copilot CLI、OpenCode、Qwen Code 持续发版；Claude Code 与 Codex 停留在社区问题处理阶段。

---

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **子代理体系可靠性** | Gemini（误报成功、不主动调用）、OpenCode（压缩失败、model 参数越权）、Copilot（子代理绕过 hooks）、Qwen（跨 workspace 委派）、Claude（缓存静默失效） | 各家都在做，但**可信度与权限边界**是共性短板 |
| **成本透明度与计费可控** | Claude（限额重置消失、subagent 缓存烧配额）、Codex（astra→luna 降级路由质疑、34.6M token 轮询）、Gemini（36.6k/turn 基线）、OpenCode（Go 额度切换报错） | 付费用户对“没做什么却烧了配额”的容忍度在快速下降 |
| **权限/安全模型收紧** | Gemini（Plan Mode 旁路、YOLO 提权 5 项安全 PR）、Copilot（子代理跳过 hooks）、OpenCode（worktree 删除权限、`opencode_api` 白名单）、Qwen（受监管 Git 命令） | 从“提示词约束”向“运行时强制”演进是明确共识 |
| **跨设备/远程会话** | Codex（跨设备同步 72👍 最高需求）、Claude（Remote Control 生态 4 条）、OpenCode（Web Remote）、Qwen（Web Shell） | 移动端/远程接管是下一个竞争焦点 |
| **MCP 集成可靠性** | Copilot（5xx 硬失败无重试）、OpenCode（无效回复挂起 12 小时）、Gemini（MCP URL 校验） | 错误传播与重试机制普遍缺失 |
| **回归频发与版本质量** | Claude（2.1.349 skills 越权）、Copilot（skills 加载连续三版回归）、Codex（Windows 系统性问题） | 升级前冒烟测试已成社区共识建议 |

---

## 4. 差异化定位分析

- **Claude Code**：企业级付费用户为主，Chrome 扩展/Gmail 连接器显示其定位是**全工作流覆盖**（不只编码），但安全护栏误伤商业场景是独特痛点；Issue 编号已达 12 万级，用户基数最大。
- **OpenAI Codex**：模型能力与订阅价值是核心卖点，也因此**计费/路由透明度质疑的杀伤力最大**；Cloud + GHE 企业支持是差异化方向。Windows 生态明显滞后。
- **Gemini CLI**：**开源社区共建模式最健康**——社区 PR 直接修复安全漏洞（Plan Mode 旁路、GH Actions 凭据），AST 感知读取、OS 沙箱等架构级讨论开放进行。技术路线偏研究/工程前沿。
- **Copilot CLI**：借力 **GitHub 生态与 SDK/ACP 第三方客户端扩张**（Slack、IntelliJ、Fusion 路由），定位是“可嵌入 runtime”，集成缺口是其增长伴随的问题。
- **OpenCode**：桌面端（Rune）体验创新最快——专注模式、语音听写、模态编辑 API，面向**重度交互用户**；服务稳定性仍是软肋。
- **Qwen Code**：**工程化投入最重**（CI 治理、测试 deflake 机器人、TS/Java 双端契约），Managed Agent/Web Shell 显示其向**服务端托管形态**纵深演进。

---

## 5. 社区热度与成熟度

| 层级 | 工具 | 判断依据 |
|---|---|---|
| 高热度·成熟但问题积压 | **Claude Code**（Issue #12 万级、单 Issue 297 评论/402👍）、**Codex**（18960 持续 8 个月未解） | 用户量大但维护响应跟不上 |
| 高共建·快速迭代 | **Gemini CLI**、**OpenCode**、**Qwen Code** | 社区 PR 密集合入、当日报告当日修 |
| 快节奏·回归风险高 | **Copilot CLI** | 日发双版本，但 skills 连续三版回归 |
| 低活跃 | **Kimi Code** | 24h 零活动 |

**成熟度悖论**：用户量最大的工具（Claude、Codex）PR 活跃度反而最低，反馈单向积压；开源共建型工具虽然热度数字较小，但问题闭环速度明显更快（OpenCode “当日报告当日修”、Gemini 安全 PR 密集合入）。

---

## 6. 值得关注的趋势信号

1. **“信任与透明”取代“能力”成为第一竞争维度**：Claude 的护栏误伤、Codex 的降级路由质疑、各家的配额黑箱，说明用户已默认模型能力够用，**计费可解释性、护栏可申诉性**是下一个购买决策因素。
2. **子代理安全旁路是共性盲区**：Copilot 子代理跳过 hooks、OpenCode subagent model 越权——多代理架构天然绕开单代理的权限设计，**运行时强制权限模型**（而非提示词约束）将成为标配，Gemini 本周 5+ 安全 PR 值得全行业参考。
3. **服务端托管是明确演进方向**：Qwen Managed Agent + 受监管 Git、Codex Cloud、OpenCode Web Remote 三家同时押注，**跨设备会话接管**（Codex 72👍 最高需求）是用户侧最强验证信号。
4. **模型行为漂移正成为“基础设施级”风险**：Opus 5.6 任务膨胀（compaction 33→79 次）、Codex 订阅版基准劣于 API 版，提示开发者需要**建立自己的模型行为回归测试**，不能依赖厂商版本号。
5. **实操建议**：升级前做 skills/权限冒烟测试（Copilot、Claude 均有回归前科）；长任务中避免中途插话（Qwen P1 缺陷）；对 SDK 嵌入场景监控进程生命周期（Copilot 2000 僵尸进程）；私有部署或高安全场景优先考察 Gemini CLI / OpenCode 的权限粒度进展。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

*数据截止 2026-12-30 · 来源：github.com/anthropics/skills*

---

## 一、热门 Skills 排行（按社区关注度）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **mcp-builder 修复** ([#1742](https://github.com/anthropics/skills/pull/1742)) | 适配 mcp>=2 的 `streamable_http_client` 导入变更与自定义 headers | MCP 协议版本升级导致官方 skill 断裂，是社区反复踩坑的核心工具 | OPEN |
| 2 | **pyxel 复古游戏开发** ([#525](https://github.com/anthropics/skills/pull/525)) | 用 Python 构建调试 2D 复古游戏（像素艺术、精灵、音效） | 原作者亲自提交，活跃周期长达 9 个月（3 月至今），跨平台游戏开发场景 | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** ([#1245](https://github.com/anthropics/skills/pull/1245)) | 将产品/技术规格转为 Notion 可执行任务；量化简历审计 | 规格驱动的项目管理自动化，Spec→Task 工作流需求旺盛 | OPEN |
| 4 | **skill-creator 触发评估修复** ([#1298](https://github.com/anthropics/skills/pull/1298)) | 隔离触发评估、修复 Windows 兼容与运行时失败 | 对应高热度 Issue #1352/#1383：评估器误报导致触发率系统性为 0 | OPEN |
| 5 | **md2video-audio** ([#1703](https://github.com/anthropics/skills/pull/1703)) | Markdown 一键编译为带真人配音的 MP4 视频 | 零成本内容视频化，创作者工作流自动化 | OPEN |
| 6 | **webapp-testing 系列修复** ([#2045](https://github.com/anthropics/skills/pull/2045) / [#1980](https://github.com/anthropics/skills/pull/1980)) | 修复 dev server 进程泄漏、消除 `shell=True` 命令注入风险（CWE-78） | 安全性与资源管理双热点，多 PR 并行修复同一 skill | OPEN |
| 7 | **docx 修复系列** ([#1792](https://github.com/anthropics/skills/pull/1792) / [#1734](https://github.com/anthropics/skills/pull/1734)) | LibreOffice 超时错误正确上报；检测孤儿批注 | 文档 skill 的可靠性与静默失败问题 | OPEN |
| 8 | **proofcore-contract-auditor** ([#1771](https://github.com/anthropics/skills/pull/1771)) | Solidity/Rust 智能合约静态分析，审计证明上链 TON | Web3 审计 + 区块链公证结合，但也涉及命名空间信任问题（见 #492） | OPEN |

---

## 二、社区需求趋势（Issues 提炼）

1. **Skill 可信度与安全分发**（最高热度）
   [#492](https://github.com/anthropics/skills/issues/492)（48 条评论）：社区 skill 假借 `anthropic/` 命名空间分发，构成信任边界漏洞——用户误以为是官方 skill 而授予高权限。

2. **组织级 Skill 共享**
   [#228](https://github.com/anthropics/skills/issues/228)：希望支持 org 内共享 skill 库/直达链接，取代手动传文件再上传的流程。

3. **Skill 评估与触发机制可靠性**
   [#556](https://github.com/anthropics/skills/issues/556)（触发率 0%）、[#1352](https://github.com/anthropics/skills/issues/1352)（并行 worker 交叉污染）、[#1383](https://github.com/anthropics/skills/issues/1383)：`run_eval.py` 系统性误报，直接阻碍 skill 迭代与验收。

4. **上下文效率**
   [#1487](https://github.com/anthropics/skills/issues/1487)：`claude-api` skill 单次注入约 156k token，瞬间耗尽上下文窗口——渐进式加载呼声强烈。

5. **新方向提案**：紧凑 agent 记忆表示（[#1329](https://github.com/anthropics/skills/issues/1329)）、推理质量三重门禁管线（[#1385](https://github.com/anthropics/skills/issues/1385)）、agent 治理安全模式（[#412](https://github.com/anthropics/skills/issues/412)）。

---

## 三、高潜力待合并 Skills（活跃但未合并）

- **[#1742](https://github.com/anthropics/skills/pull/1742)** mcp-builder mcp>=2 兼容 —— 关联 Issue #1668，属阻塞性修复，合并优先级高
- **[#2045](https://github.com/anthropics/skills/pull/2045) / [#1980](https://github.com/anthropics/skills/pull/1980)** webapp-testing 进程泄漏 + 注入修复 —— 最近仍在更新（12-27），安全相关，落地概率大
- **[#1298](https://github.com/anthropics/skills/pull/1298)** skill-creator 评估隔离与 Windows 支持 —— 直击三个高热度 Issues，社区期待度高
- **[#2212](https://github.com/anthropics/skills/pull/2212) / [#2215](https://github.com/anthropics/skills/pull/2215)** PDF 表单字段、GIF 帧转换修复（作者 11 月集中提交，均有对应 Issue 验证）
- **[#525](https://github.com/anthropics/skills/pull/525)** pyxel —— 持续维护近一年（最近更新 12-13），上游作者背书

---

## 四、生态洞察（一句话总结）

**社区最集中的诉求是“信任与可靠性”**：既要可信的 skill 分发机制（命名空间安全、组织内共享），也要可验证的 skill 质量保障（评估器不再误报、进程/上下文不泄漏、静默失败不再被掩盖）——Skills 生态正从“数量扩张”进入“质量与治理”阶段。

---

# Claude Code 社区动态日报 · 2026-12-30

## 今日速览

今日无新版本发布，社区焦点集中在 Claude in Chrome 的站点封锁问题——#114233（amazon.com 全域被 "safety restrictions" 拦截）持续发酵，297 条评论、402 个 👍，成为本日热度最高的 Issue。此外，限额重置机制异常（#120099）与 Opus 5.6 行为退化（#119868）两条今日更新的问题值得关注。

## 版本发布

过去 24 小时无新 Release。

## 社区热点 Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233) — Claude in Chrome 封锁整个 amazon.com（回归）**
   12 月 5 日起所有 amazon.com 页面（Ads、KDP、商品页）均被 "not allowed due to safety restrictions" 拒绝，而 12 月 4 日前一切正常。297 评论 / 402 👍，是本周最严重的 Chrome 扩展回归问题，影响依赖亚马逊后台的商业用户。

2. **[#95326](https://github.com/anthropics/claude-code/issues/95326) — Claude in Chrome 封锁 reddit.com（同类问题）**
   自 9 月 18 日起 reddit.com 及 redd.it 全部工具被安全限制拦截，与 #114233 同模式，说明站点级安全拦截策略存在系统性误伤，长期未修复。

3. **[#120099](https://github.com/anthropics/claude-code/issues/120099) — 用量重置消失（bug）**
   12 月 23 日报告，评论区 64 条讨论。限额重置（resets）凭空消失直接影响付费用户可用容量，属高优先级成本类问题。

4. **[#76272](https://github.com/anthropics/claude-code/issues/76272) — 允许用户自定周限额重置时间（feature）**
   请求可配置重置日或类似 Codex 的按需累积重置。69 👍 表明限额调度灵活性是长期痛点，与 #120099 形成呼应。

5. **[#108742](https://github.com/anthropics/claude-code/issues/108742) — `[bio]` 安全护栏误伤分子生成模型研究**
   Opus 5.5 和 Fable 5.2 在常规科研工作（读结果笔记、写进展总结）中被生物安全护栏拦截，Sonnet 5.5 不受影响，提示护栏的模型间判定不一致。

6. **[#119868](https://github.com/anthropics/claude-code/issues/119868) — Opus 5.6 过度扩展任务范围**
   升级后小请求膨胀为大改动，日压缩（compaction）次数从 33 升至 79，成本与可控性双退化，属模型行为质量反馈。

7. **[#120261](https://github.com/anthropics/claude-code/issues/120261) — Subagent 5 分钟缓存静默失效导致大量配额损耗**
   子代理上下文缓存仅 5 分钟且无任何警告，暂停后整段上下文重写，Ultra 计划用户在假期期间损失大量付费容量。暴露了“成本透明度”类问题。

8. **[#118732](https://github.com/anthropics/claude-code/issues/118732) — 请求撤回 /advisor 命令弃用（1 月 5 日生效）**
   29 👍。用户依赖它在不烧配额的前提下获取更强模型的二次意见，弃用后缺乏等效替代路径。

9. **[#94247](https://github.com/anthropics/claude-code/issues/94247) — Gmail 连接器将正文 URL 重写为 google.com 跳转链接**
   有稳定复现。草稿中的裸域名和 URL 被改写为 Google 重定向链接，污染对外发送的邮件内容。

10. **[#113824](https://github.com/anthropics/claude-code/issues/113824) — 桌面 App Bash 子进程无法访问摄像头（#82543 回归仍在）**
    嵌入的 claude-code.app 缺少 `NSCameraUsageDescription`，导致 ffmpeg 等工具采集不到帧，属长期未解决的沙盒权限配置缺陷。

## 重要 PR 进展

过去 24 小时仅更新 3 个 PR，无新增功能向合并：

1. **[#121251](https://github.com/anthropics/claude-code/pull/121251) — Issue 机器人权限收窄**（OPEN，12-29）
   将 triage 与 dedupe 机器人的 Bash 权限限制为白名单 helper 脚本，并在 settings 中用 hook 拒绝任何其他命令与 shell 语法。仓库自动化安全加固的积极信号。

2. **[#43180](https://github.com/anthropics/claude-code/pull/43180) — 文档链接修复**（CLOSED）
   修复 plugin-dev 文档中 CONTRIBUTING 与 LICENSE 断链。

3. **[#59151](https://github.com/anthropics/claude-code/pull/59151) — hookify prompt 模式映射修复**（CLOSED）
   将遗留 `event: prompt` + `pattern:` 规则正确映射到 `UserPromptSubmit` 的 `user_prompt` 字段，并附回归测试。

## 功能需求趋势

- **成本与限额控制**：#120099、#76272、#120261、#118732 集中反映限额调度、缓存失效透明度、低成本强模型咨询路径的强烈需求。
- **桌面 App 多会话编排**：#101193（并发重任务协调）、#113044（信任继承）、#112103（worktree 重复授权）、#120935（每会话环境变量）均指向 Desktop Code tab 的多会话/多 worktree 工作流成熟度不足。
- **Remote Control 生态扩展**：#119679 请求 CLI 作为 Remote Control 客户端、#120138 请求会话主动推送通知到 Duet、#121397/#121408 反映跨设备消息与项目指令传递的可靠性问题——远程会话是活跃的新需求方向。
- **安全护栏可控性**：#114233、#95326、#108742 显示站点/内容级安全拦截缺乏用户可申诉或白名单机制。
- **项目/会话 UI 组织**：#117663、#113972、#112138、#113541 关注聊天归属、分栏视图、本地链接与侧边栏可定制性。

## 开发者关注点

1. **安全拦截误伤商业与科研工作流**：Chrome 扩展的站点级封锁（Amazon、Reddit）已持续数周甚至数月，回归无修复时间表，是当前最大信任风险点。
2. **成本不可预期**：限额重置消失、subagent 缓存静默失效、Opus 5.6 任务膨胀导致压缩翻倍——付费用户反复报告“没做什么却烧了配额”，对计费透明度的诉求在上升。
3. **升级引入回归**：2.1.349 越权加载 sibling 仓库 skills（#118452）、Opus 5.6 行为漂移（#119868），提示近期版本与模型迭代质量波动。
4. **Desktop 多会话信任与权限继承缺失**：worktree/worktree 子会话反复要求授权，信任不随父子会话传递，拖累并行开发效率。
5. **弃用沟通不足**：/advisor 等能力的弃用缺乏迁移路径说明，引发用户抵触。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-30 | 数据来源：github.com/openai/codex**

---

## 📌 今日速览

今日无新版本发布，社区焦点集中在 **模型行为与计费质疑**（#70670 指控 gpt-6.3-astra 被静默降级路由至 gpt-5.6-luna，#69659 报告订阅版模型基准测试显著劣于 API 版）以及 **跨设备同步/远程功能** 的持续故障反馈。连接稳定性问题（WebSocket 重连、Request blocked）仍是长期高热度议题。

---

## 🚀 版本发布

过去 24 小时无新 Release。

---

## 🔥 社区热点 Issues（Top 10）

1. **[#18960](https://github.com/openai/codex/issues/18960)｜Codex App 频繁重连循环（websocket 被 server 关闭）** — 65 评论 / 57 👍，4 月至今未解决，是连接层最持久的痛点，大量 Pro 用户受影响。

2. **[#48324](https://github.com/openai/codex/issues/48324)｜Windows 桌面版无法加载组织设置** — 56 评论。Web 与 CLI 正常但桌面端 Composer 无法加载，Windows 生态独有问题。

3. **[#70670](https://github.com/openai/codex/issues/70670)｜计费与实际服务模型不匹配（astra 91.2% 计费但疑似服务 luna）** — 22 评论 / 17 👍，本周新发，涉及信任与计费透明度，敏感性高。

4. **[#21803](https://github.com/openai/codex/issues/21803)｜请求跨设备同步 Projects 和 Chats** — 72 👍，本期最高赞需求，与多个同步类 bug（#41470、#68472）形成功能诉求集群。

5. **[#67815](https://github.com/openai/codex/issues/67815)｜gpt-6.3-astra Persistent 模式 84% 回合 "Request blocked"** — 19 评论，疑似近期服务端变更导致，属紧急可用性问题。

6. **[#69659](https://github.com/openai/codex/issues/69659)｜订阅版 gpt-6.3-astra 固定基准测试显著低于 API 版** — 12 👍，与 #70670 互相印证，指向路由/降级策略。

7. **[#38495](https://github.com/openai/codex/issues/38495)｜exec 长任务静默退化为模型轮询，烧掉 34.6M tokens** — 14 评论 / 11 👍，CLI 架构层面的资源浪费缺陷，成本影响大。

8. **[#63924](https://github.com/openai/codex/issues/63924)｜Linux 桌面 app-server 继承 NoNewPrivs 阻断 Full Access 模式下的 sudo** — 21 评论，Linux 平台沙箱设计缺陷。

9. **[#56600](https://github.com/openai/codex/issues/56600)｜Android Codex Remote 配对（QR/手动码）双失败** — 25 评论，Remote 配对链路可靠性问题。

10. **[#70973](https://github.com/openai/codex/issues/70973)｜[Skydive] SendInput 自死锁，鼠标注入阻塞至重启** — 9 评论，computer-use 在 Windows 上的严重底层问题，与 #70880 相关联。

---

## 🔧 重要 PR 进展

> 本周期仅 2 条 PR 更新，本期 PR 数量明显偏低：

1. **[#71114](https://github.com/openai/codex/pull/71114)｜为 TypeScript SDK 添加文件检查点（已关闭）** — 新增 `runWithFileCheckpoint`，在撤销本地回合时保留未提交编辑，不影响 Git index 与会话历史。对构建可靠回滚机制的开发者是重要能力。

2. **[#15595](https://github.com/openai/codex/pull/15595)｜app-server 暴露网络审批的父级条目 ID** — 为 guardian 审查通知增加类型化的 `reviewId`/`parentToolItemId`，提升外部集成（IDE/自定义客户端）对审批流的可追溯性。

---

## 📈 功能需求趋势

- **跨设备/云端同步**（#21803 72👍、#68472、#49719）：最强烈的单一诉求，覆盖项目、会话与模型配置三层面。
- **企业/GHE 支持**（#12691 24👍）：Codex Cloud 对 GitHub Enterprise Data Residency（GHE.com）的支持呼声明确。
- **上下文窗口配置一致性**（#49719）：本地覆盖的 1M 上下文未能应用到 Cloud 线程。
- **桌面 UX 优化**（#55948、#65153）：Chat/Work/Codex 三种会话类型边界混乱、Local/Cloud 选择器消失。

---

## ⚠️ 开发者关注点

1. **模型路由与计费透明度**：#70670、#69659、#70771（Business 席位按账号差异降级、10.9× reasoning token 膨胀）集中出现，社区对“订阅版 = 缩水版”的怀疑在升温。
2. **连接层稳定性**：WebSocket 重连循环（#18960）、300s 停滞与 HTTPS 回退门槛过高（#38638）、Request blocked（#67815）构成长期未解的可用性黑洞。
3. **Token/配额消耗异常**：#38495 的轮询烧 token、#70825 配额过快消耗、#70289 compaction 后 reasoning token 计数为 0——成本可观测性是 CLI 用户核心关切。
4. **Windows 平台质量**：桌面版加载失败、Skydive 鼠标死锁、Remote 配对失败等系统性问题，Windows 用户体验明显滞后。
5. **客户端性能细节**：#67701 指出每次模型调用新建 HTTP client（13-27ms CPU + 新建连接），CLI 工程质量仍有优化空间。

---
*本报告基于过去 24 小时 GitHub 公开数据自动整理。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-30**

---

## 1. 今日速览

今日无新版本发布，社区活跃度集中在 Issue 讨论与一批安全/稳定性相关的社区 PR 上。子代理（Subagent）仍是核心焦点，围绕其终止状态误报、并行协作、可评估性涌现大量讨论。同时，多名社区开发者提交了多项安全加固 PR（Plan Mode 旁路、YOLO 模式提权、MCP URL 校验、GH Actions 凭据保护）值得关注。

---

## 2. 版本发布

过去 24 小时无新 Release。

---

## 3. 社区热点 Issues（Top 10）

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent 达到 MAX_TURNS 后误报 GOAL 成功 | **P1**。子代理耗尽轮次却报告“成功”，掩盖了被中断的事实，直接影响结果可信度。14 条评论，热度最高。 |
| 2 | [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini 不主动使用 skills 和子代理 | **P1**。用户反馈即使有高度相关的 skill/subagent，模型也几乎不自动调用，需显式指令才触发。 |
| 3 | [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — browser subagent 在 Wayland 下失败 | **P1**。Linux Wayland 环境下 browser 子代理直接失败，影响 Linux 用户可用性。 |
| 4 | [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 工具数 >128 时触发 API 400 错误 | Gemini API 对 function_declarations 有 128 的硬上限，CLI 未做裁剪，已有对应修复 PR（#30934）。 |
| 5 | [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST 感知的文件读取/搜索/映射评估 EPIC | 探索用 AST 工具（tilth、glyph、ast-grep）提升代理读取精度、减少 token 噪声，是架构级方向。 |
| 6 | [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — 零依赖 OS 沙箱 + 执行后意图路由 | 利用 Gemini 3 原生 bash 能力，通过系统级沙箱兼顾安全与模型优势，大工程量（effort/large）。 |
| 7 | [#22186](https://github.com/google-gemini/gemini-cli/issues/22186) — get-shit-done 输出 hook 导致崩溃 | P1。社区流行的 GSD 工作流在输出总结阶段反复崩溃 CLI。 |
| 8 | [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — 代理应阻止/劝阻破坏性操作 | 涉及 `git reset --force`、DB 修改等高危场景的安全行为约束。 |
| 9 | [#19561](https://github.com/google-gemini/gemini-cli/issues/19561) — "Tactful Extraction" 节省 token 的精细化读取 | 当前基线约 36.6k tokens/turn，大文件读取导致上下文膨胀（曾观察到 +15k/turn），提出分层读取策略。 |
| 10 | [#22741](https://github.com/google-gemini/gemini-cli/issues/22741) — 支持将本地子代理切到后台运行 | Ctrl+B 后台化非阻塞任务（构建、lint），提升交互效率。 |

**其他值得留意**：[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)（模型在随机目录创建临时脚本）、[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)（创建 Vite 应用卡在交互提示）、[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)（browser_agent 锁定恢复）。

---

## 4. 重要 PR 进展（Top 10）

| # | PR | 内容 |
|---|----|------|
| 1 | [#30996](https://github.com/google-gemini/gemini-cli/pull/30996) | **P1 安全修复**：沙箱拒绝启发式中 `exitCode !== undefined` 应为 `!== null`，修复后台运行命令被误判拒绝。 |
| 2 | [#30934](https://github.com/google-gemini/gemini-cli/pull/30934) | 将 function declarations 上限裁剪至 128，解决工具过多时的 API 400 崩溃（对应 Issue #24246）。 |
| 3 | [#31123](https://github.com/google-gemini/gemini-cli/pull/31123) | **安全修复**：阻止 headless 会话通过 `exit_plan_mode` 提权至 YOLO 模式。 |
| 4 | [#31163](https://github.com/google-gemini/gemini-cli/pull/31163) | 修复 `--allowed-tools` 允许列表绕过 Plan Mode 只读限制的漏洞。 |
| 5 | [#31159](https://github.com/google-gemini/gemini-cli/pull/31159) | **XL 级安全 PR**：强制执行内置 Deny gha-creds 规则，阻止 shell 访问 GitHub Actions 凭据等敏感路径。 |
| 6 | [#31162](https://github.com/google-gemini/gemini-cli/pull/31162) | 在 AUTO_EDIT 模式下保护 `.agents/` 和 `.geminiignore`，修改需用户确认。 |
| 7 | [#31117](https://github.com/google-gemini/gemini-cli/pull/31117) | `gemini mcp add` 的 sse/http 传输强制校验 http(s) URL，防止错误配置静默写入 settings.json。 |
| 8 | [#31160](https://github.com/google-gemini/gemini-cli/pull/31160) | `Scheduler.cancelAll()` 修复：正确 abort 活跃工具的 AbortSignal，取消操作真正生效。 |
| 9 | [#31157](https://github.com/google-gemini/gemini-cli/pull/31157) | 修复长对话 mask 时丢失会话历史、图片重复记录及 JSONL 读取超 Node 字符串限制的问题。 |
| 10 | [#31158](https://github.com/google-gemini/gemini-cli/pull/31158) | shell 模式历史导航与可视行边界对齐，改善多行命令下的键盘交互体验。 |

**已关闭**：一批 dependabot `tar` 依赖升级 PR（#31164–#31170，修复路径穿越等安全问题）已合并；npm 发布流程迁移至 OSS Exit Gate 的 [#31018](https://github.com/google-gemini/gemini-cli/pull/31018) 已关闭；另有一个 OSS VRP 研究 probe PR（#30975）被拒绝合入。

---

## 5. 功能需求趋势

- **子代理体系深化**（最主导方向）：并行协作与共享内存（#18287）、后台运行（#22741）、轨迹共享/回放（#22598）、Eval 体系（#22601）、通用化改名与结构重构（#18282）、本地子代理 Sprint（#20195）。
- **上下文效率工程**：AST 感知读取/搜索（#22745、#22746、#22747）、“Tactful Extraction” 精细化读取（#19561）、基于文件的持久化任务追踪替代 WriteToDo（#18836、#21000）。
- **安全与沙箱**：零依赖 OS 沙箱（#19873）、破坏性操作防护（#22672）、per-workspace 策略（#18397）。
- **工作区卫生**：临时脚本集中管理（#23571）、交互式提示卡死防护（#22465）。
- **代理自我认知**：准确报告自身 CLI 参数、快捷键并自我执行（#21432）。

## 6. 开发者关注点

1. **结果可信度问题最突出**：子代理达到上限却报“成功”（#22323）意味着自动化流程可能在静默失败上叠加错误结论，这是多个讨论的共同根源。
2. **技能/子代理触发率低**：精心编写的 skill 不被自动使用（#21968），反映路由与工具选择机制是当前体验瓶颈。
3. **Token 成本焦虑**：36.6k/turn 基线和大文件“消防水管式”读取引发持续讨论，社区强烈期待读取精细化。
4. **Linux/Wayland 兼容性**：browser subagent 失败（#21983）提示非 macOS 环境仍被边缘化。
5. **安全面持续收紧**：社区 PR 密集修复 Plan Mode 旁路、YOLO 提权、凭据保护，表明代理权限边界是维护重点，建议关注相关 PR 的合入时间以便及时升级。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-30 | 数据来源：github.com/github/copilot-cli**

---

## 📋 今日速览

过去24小时 Copilot CLI 连续发布 v1.0.130-16 与 v1.0.130-17 两个版本，重点优化 Copilot Fusion 路由到 GPT 模型时的首提示词响应速度，并显著缩减各平台安装包体积。社区侧共更新 22 条 Issues，其中新增 8 条待分诊问题，模型管理（reasoning effort、上下文预留）与 SDK/ACP 集成相关缺陷集中涌现，值得版本升级用户关注。

---

## 🚀 版本发布

### v1.0.130-17
- **Improved**
  - Copilot Fusion 路由到受支持的 GPT 模型时，首个提示词处理更快。
- **Fixed**
  - 即使已安装插件包含无效 manifest JSON，新会话与恢复会话中也能正常启动健康扩展。
  - 会话 AI credit 限额达到时 Autopilot 立即停止。

### v1.0.130-16
- **Improved**
  - 缩减 macOS、Windows、Linux 上的下载与安装体积。
- **Fixed**
  - 发送首条消息前，CLI footer 显示正确的上下文用量。
  - `/chronicle reindex` 在大型本地历史上运行更快，且中断时保留已完成索引。

---

## 🔥 社区热点 Issues

**1. #5876 - SDK 运行时产生近 2000 个僵尸进程，最终 fork 失败（OPEN, 新增）**
由桌面端捆绑的 runtime（1.0.126-4）不回收 bash tool 退出的 shell，15 小时累积约 1,940 个 `<defunct>` 进程后报 EAGAIN。影响长时间运行的 SDK 用户，属稳定性高危问题。
链接：https://github.com/github/copilot-cli/issues/5876

**2. #5873 - Fusion High 级联中 Luna judge 耗尽 4,096 token 预算（OPEN, 新增）**
judge 的三次尝试均将全部输出 token 用于 reasoning，无 token 输出 JSON 判定，99.8 秒后返回 `judge_invalid_output` 并触发降级。直接影响 Fusion 路由质量。
链接：https://github.com/github/copilot-cli/issues/5873

**3. #4735 - 工具调用前的用户可见文本被折叠进 "Thought for Ns"（OPEN）**
当模型输出 reasoning → 多段面向用户的文本 → tool call 时，文本块被错误归类为推理内容，用户完全看不到。长期存在的渲染分类缺陷，5 条评论持续跟进中。
链接：https://github.com/github/copilot-cli/issues/4735

**4. #5776 - BYOK 下 `/model` 切换 reasoning effort 后仍发送旧值（OPEN）**
自定义 provider（OpenAI Responses API）场景中，UI 显示 XHigh 但请求仍携带 Max 的 `reasoning.effort`。对 BYOK 用户是实际行为与配置不符的问题。
链接：https://github.com/github/copilot-cli/issues/5776

**5. #5871 - 从目录外模型切换后 `/model` 将 reasoning effort 封顶在 High（OPEN）**
使用 `--model gemini-4-carbon`（不在账户目录中）启动后再切换到 Claude Opus 5.6，无法调到超过 High 的档位。
链接：https://github.com/github/copilot-cli/issues/5871

**6. #4466 - 远程 MCP initialize 遇瞬时 5xx 即整会话标记失败，无重试/退避（OPEN）**
502 等瞬时错误导致该 server 在整个会话中永不重试，对依赖远程 MCP 的用户影响大。
链接：https://github.com/github/copilot-cli/issues/4466

**7. #5867 - Skills 加载回归仍未修复（OPEN）**
1.0.128 引入的 frontmatter 相关加载错误虽经 #5774 修复，1.0.129 仍存在另一处回归，1.0.127 可用的 skills 继续失败。版本回归值得升级用户警惕。
链接：https://github.com/github/copilot-cli/issues/5867

**8. #5877 - SDK 云会话 65 秒超时（OPEN, 新增）**
`@microsoft/copilot-sdk 2.0.16` 创建云会话时，远端 sandbox 启动超时导致 `session.create` 必然失败。
链接：https://github.com/github/copilot-cli/issues/5877

**9. #5874 - `COPILOT_ALLOW_ALL=true` 时子代理跳过仓库 hooks（OPEN, 新增）**
主代理受 `preToolUse` hook 约束，而 `task` 启动的子代理绕过同一 hook，存在权限/安全策略旁路隐患。
链接：https://github.com/github/copilot-cli/issues/5874

**10. #5879 - 账户 billing-locked 时误报“被托管策略阻断”（OPEN, 新增）**
计费锁定账户阻塞全部本地 stdio MCP server，但错误信息误导为 managed policy 所致，影响诊断效率。
链接：https://github.com/github/copilot-cli/issues/5879

其他动态：#3050（目录权限跨会话持久化，👍 14，已关闭）与 #5052（Ubuntu 26.04 bubblewrap 沙箱预检）在今日关闭，提示相关功能近期有进展。

---

## 🔧 重要 PR 进展

过去24小时内无 Pull Request 更新。

---

## 📈 功能需求趋势

1. **模型与推理控制**：BYOK reasoning effort 同步（#5776）、effort 档位封顶（#5871）、上下文窗口全额被输出预留挤占（#5722）集中出现，模型切换语义是当前最密集的痛点区域。
2. **SDK / ACP / Headless 集成**：ACP 会话缺模型列表（#5869）、云会话超时（#5877）、Slack 连接器在 SDK 会话缺失（#5868）、NAP 建议通过 `prompt_suggestions_update` 下发（#5875）——以 Copilot CLI 为 runtime 的第三方客户端生态正快速扩张并暴露集成缺口。
3. **MCP 可靠性**：无重试的硬失败（#4466）、WorkIQ 禁用状态未保存（#5872）、错误归因误导（#5879），MCP 状态管理与错误恢复需求强烈。
4. **沙箱与安全**：hooks 对子代理的旁路（#5874）、Linux 沙箱预检误判（#5052，已关闭）。
5. **IDE/工具兼容**：IntelliJ `/ide` 连接（#2891）、Windows 1252 编码保持（#3604）、禁用 Claude Code 兼容加载的配置项（#1845，👍 6）。

---

## 🎯 开发者关注点

- **长时运行稳定性**：#5876 的僵尸进程问题表明 SDK/desktop 场景下的进程生命周期管理需重点测试；建议 SDK 用户临时通过进程监控缓解。
- **升级回归频发**：skills 加载在 1.0.127 → 1.0.128 → 1.0.129 间连续出现回归（#5867），依赖 skills 的工作流升级前应做冒烟测试。
- **Fusion/推理链路质量**：judge token 预算被 reasoning 耗尽（#5873）与 UI 文本误折叠为推理（#4735）均指向 reasoning token 分配策略需改进。
- **BYOK 用户验证成本上升**：effort 值与 UI 不一致（#5776）意味着配置效果需通过 provider 侧日志二次确认。
- **关注 v1.0.130-17**：credit 限额即时停止与插件 manifest 容错两项修复，建议受影响的托管环境用户尽快升级。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-30

## 一、今日速览

OpenCode 发布 **v2.7.0**，最大亮点是 Code Mode 脚本现可通过 `fetch("opencode:///api/...")` 调用 OpenCode 内部 API（受新权限 `opencode_api` 控制），打通脚本与宿主之间的编程接口。社区侧，Linux 服务死锁、Go/免费额度切换报错等稳定性问题持续发酵，多位贡献者（@gsimone、@iamdavidhill）提交了子代理交互、语音听写、专注模式等一批桌面端实验性功能 PR。

---

## 二、版本发布

### v2.7.0
- **Code Mode 调用 OpenCode API**：脚本可通过 `fetch("opencode:///api/...")` 调用白名单内的 API 路由，由新的 `opencode_api` 权限控制（[#76688](https://github.com/anomalyco/opencode/pull/76688)、[#76081](https://github.com/anomalyco/opencode/p/76081)）
- 该版本已包含 Rune 新的 `set_caret_blink` hook（见 Issue #77261 反馈，见下文）

---

## 三、社区热点 Issues

1. **[#70743](https://github.com/anomalyco/opencode/issues/70743) Linux 后台服务死锁（13 评论）**
   `serve --service` 启动后约 2 分钟内死锁：约 22 个线程全部停在 `futex_do_wait`，CPU 0%，随后陷入 "Restarting service…" / 端口占用循环。Linux 服务端稳定性最严重的长期问题之一。

2. **[#56862](https://github.com/anomalyco/opencode/issues/56862) Subagent 上下文压缩持续失败（已复现，13 评论）**
   子代理读取大文件后压缩失败（如 119K 输入），在已知上下文限制内仍无法完成压缩。影响多代理工作流的核心可靠性。

3. **[#54816](https://github.com/anomalyco/opencode/issues/54816) TUI 本地 Markdown 链接被当作 HTTP URL 打开（10 评论，👍18）**
   在 Cursor 集成终端中点击本地文件链接报"仅支持 http/https"，实际应为编辑器打开。投票数高，属高价值易修问题。

4. **[#51071](https://github.com/anomalyco/opencode/issues/51071) v2 subagent 的 model 参数绕过用户授权（8 评论，👍12）**
   父模型可通过 `model` 参数为子代理指定模型，约束仅为提示词而非运行时强制，存在权限/成本控制缺口。

5. **[#71923](https://github.com/anomalyco/opencode/issues/71923) 请求在 Desktop Rune 暴露 composer 编辑/键盘 API（7 评论）**
   `opencode-desktop-vim` 插件维护者提出，反映插件生态对模态编辑能力的强烈需求。

6. **[#76080](https://github.com/anomalyco/opencode/issues/76080) Go 月度额度耗尽后切换免费模型仍报错（5 评论）**
   达到 Go 上限后按文档切换免费模型，运行一段时间后报"OpenCode Go is active"循环错误，inference 计费链路问题。

7. **[#77261](https://github.com/anomalyco/opencode/issues/77261) Web Remote 未接入 Rune 的 caret blink hook（3 评论）**
   Rune 已合并 `set_caret_blink_rate`（rune#13297）并进入 2.7.0，但 OpenCode Web 端从未调用。典型的"依赖升级但功能未接线"问题。

8. **[#77243](https://github.com/anomalyco/opencode/issues/77243) MCP 服务器返回无效回复导致工具调用挂起 12 小时（2 评论）**
   工具结果含 `NaN` 或截断 JSON 时，OpenCode 仅记日志不上报，直到 12 小时超时。错误传播机制需修复。

9. **[#73703](https://github.com/anomalyco/opencode/issues/73703) Linux x64 打包的 Bun 1.4.4 运行时反复 SIGSEGV（已关闭）**
   2.6.4/2.5.1 版本均崩溃于 Bun 内部。已关闭，但提示对打包运行时的持续观察必要。

10. **[#61121](https://github.com/anomalyco/opencode/issues/61121) `worktree_remove` 仅受 edit 权限门控（2 评论）**
    有文件编辑权限的代理可删除整个 worktree（含未提交工作），锁定的 headless 部署存在数据丢失风险。权限模型粒度问题。

---

## 四、重要 PR 进展

1. **[#75928](https://github.com/anomalyco/opencode/pull/75928) feat(desktop): 直接向 subagent 会话发送 prompt**
   桌面端/Web 端子代理会话显示常规 composer，允许用户实时干预运行中的子代理。关闭 #65144。

2. **[#75931](https://github.com/anomalyco/opencode/pull/75931) feat: 失败 session turn 的实验性重试**
   无需发送新消息或重放即可重试最后一次致命失败的 turn。关闭 #60563。

3. **[#77286](https://github.com/anomalyco/opencode/pull/77286) fix(client): opencode api 不再终止无响应服务**
   后台服务响应缓慢时，`opencode api` 不再走默认替换逻辑杀掉正在运行的 server 和活动会话。修复 #76138 关键路径。

4. **[#77292](https://github.com/anomalyco/opencode/pull/77292) fix(core): 启动时等待 SQLite 锁释放**
   替换后台服务时为 SQLite 层加入 `busyTimeout`，避免前任服务关闭 WAL 锁期间新实例打开失败。修复 #64978。

5. **[#75990](https://github.com/anomalyco/opencode/pull/75990) feat(server): 紧凑会话消息分页 + part 路由**
   读取最近 30 条消息不再下载完整工具输入/输出、推理等重数据，对长会话加载性能提升显著。

6. **[#75989](https://github.com/anomalyco/opencode/pull/75989) feat(server): 媒体存储支持 WebP 变体与字节区间**
   针对慢网络移动端优化图片加载。

7. **[#77151](https://github.com/anomalyco/opencode/pull/77151) feat(desktop): 实验性语音反应式听写反馈**
   Hex 听写期间的原生可视化反馈，含 Full screen 模式。

8. **[#77009](https://github.com/anomalyco/opencode/pull/77009) + [#77011](https://github.com/anomalyco/opencode/pull/77011) + [#77012](https://github.com/anomalyco/opencode/pull/77012) 桌面端专注模式三连 PR（已关闭）**
   Full panel Focus Mode、自适应磨砂玻璃材质、hover 布局托盘与面板快捷键。@iamdavidhill 的桌面 UX 改造系列。

9. **[#77287](https://github.com/anomalyco/opencode/issues/77287) 相关修复三连**：[#77289](https://github.com/anomalyco/opencode/pull/77289) / [#77293](https://github.com/anomalyco/opencode/pull/77293) 修复 Code Mode 误从模板字符串与块注释中剥离 `@input` 示例；[#77290](https://github.com/anomalyco/opencode/pull/77290) / [#77291](https://github.com/anomalyco/opencode/pull/77291) 修复侧线程标题截断产生孤立代理对（emoji 被切半）。当日报告当日修，响应速度值得肯定。

10. **[#77284](https://github.com/anomalyco/opencode/pull/77284) feat(ai): 解耦 @opencode/ai 发布并自动化 changelog**
    `@opencode/ai`（npm）与 `opencode-ai`（crates.io）的发布脱离主仓库节奏，统一 workflow 自动生成 conventional-commit changelog。

---

## 五、功能需求趋势

- **桌面端体验深化**：专注模式、语音听写反馈、面板布局快捷键、subagent 直接交互——桌面（Rune）是当前最活跃的产品方向。
- **插件生态开放**：社区要求暴露 composer 编辑/键盘 API（#71923）、嵌入表面可见性修复（#74871），显示模态编辑等高级插件正在涌现。
- **会话/工作流管理**：重试失败 turn（#75931）、紧凑消息分页（#75990）、附加本地文件夹到会话（#61218，👍14）、无项目的隔离 scratch 会话（#69370）。
- **权限与安全模型**：subagent model 授权（#51071）、worktree 删除权限粒度（#61121）、Code Mode API 白名单（v2.7.0）。
- **跨端一致性**：iOS 模型选择器缺失（#77101）、Web 端 caret blink 未接线（#77261）、移动端认证流程（#77240）。

## 六、开发者关注点

1. **服务稳定性是最大痛点**：Linux 死锁（#70743）、Bun SIGSEGV（#73703）、SQLite 启动锁（#64978）、MCP 12 小时挂起（#77243）——后台服务生命周期问题占高评论 Issue 的显著比例，今日多个针对性修复 PR 已入场。
2. **计费/配额切换**：Go 月度额度与免费模型之间的切换错误（#76080）影响付费用户体验，需优先处理。
3. **错误传播不及时**：多个 Issue（MCP 无效回复、压缩失败）暴露"只记日志、不上报调用方"的模式，建议系统性审计。
4. **国际化/文本正确性**：缅甸文渲染乱码（#77233）、emoji 截断产生孤立代理对（#77288），Unicode 边界处理需规范化（可推广 `TextBoundary` 工具）。
5. **权限模型收紧**：v2.7.0 引入 `opencode_api` 权限是好的开始，但 subagent model 覆盖与 worktree 删除仍待运行时强制约束。

*数据截至 2026-12-30，来源：github.com/anomalyco/opencode*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-30

## 一、今日速览

Qwen Code 发布 **v0.34.1-preview.0** 预览版及 **SDK TypeScript v0.1.64**，重点针对测试稳定性进行修复。功能开发方面，Managed Agent 与 Web Shell 持续高强度迭代：跨 Workspace 任务委派、受监管 Git 命令、延迟 worktree checkout 等一批重量级 PR 集中落地。值得关注的是一个 **P1 级核心 bug**（#23098）：mid-turn 排队消息陷入无限重投循环，以及 Windows nightly CI 长期失效的问题。

## 二、版本发布

- **v0.34.1-preview.0**：包含 serve 模块 readonly-diagnosis 禁止工具超时测试的去抖动（deflake）修复、managed-agent 相关特性。([Release](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.1-preview.0))
- **SDK TypeScript v0.1.64**：捆绑 CLI 0.34.0 版本（此前版本捆绑 0.33.1）。([Release](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.64))

## 三、社区热点 Issues

1. **#23098 [P1] Mid-turn 排队消息无限重投循环** — 用户在 agent 工作中途提交的消息可能永久卡在队列中被反复投递（实测一小时内重复 ~10 次），属核心消息路由缺陷，优先级最高。([链接](https://github.com/QwenLM/qwen-code/issues/23098))

2. **#20783 [OPEN] Main CI 失败：E2E Tests** — 累计 **400 条评论**，自 12-15 持续至今的 CI 失败追踪帖，反映出 E2E 测试稳定性是当前最大工程负担。([链接](https://github.com/QwenLM/qwen-code/issues/20783))

3. **#23090 [OPEN] Managed Agent gate 失败：WorkspaceGitAccessMySqlIT** — 昨日新增的 gate 失败，涉及 MySQL 持久化测试，33 条评论说明排查活跃。([链接](https://github.com/QwenLM/qwen-code/issues/23090))

4. **#18998 [P2] CI 流水线提速追踪** — 目标将 PR CI 时间从 **45–50 分钟压缩**，涵盖测试结构、构建缓存、workflow 触发治理等系统性优化。([链接](https://github.com/QwenLM/qwen-code/issues/18998))

5. **#22614 安全报告无回复** — 研究者 12-20 通过 security@service.alibaba.com 提交私有安全报告后未收到回执，公开询问确认方式，值得关注维护方响应流程。([链接](https://github.com/QwenLM/qwen-code/issues/22614))

6. **#22978 Windows nightly 长期失效** — 自 12-25 起 nightly 连续触顶 120 分钟限制，且 `--bail=1` 导致 1215 个测试文件仅运行 61 个，问题已关闭但值得复查。([链接](https://github.com/QwenLM/qwen-code/issues/22978))

7. **#23150 Windows nightly 脚本测试 OOM** — serve-pair.test.js 无限轮询导致内存耗尽，是拆分 Windows lane 后暴露的新问题。([链接](https://github.com/QwenLM/qwen-code/issues/23150))

8. **#23017 [P2] 图片回放丢失/错序** — 历史图片被文本标记替换时按首次出现排序，重复读取的图片可能被遗漏或错位，影响多模态会话回放。([链接](https://github.com/QwenLM/qwen-code/issues/23017))

9. **#23152 Web Shell 回答被折叠隐藏** — 后台 agent 通知到达时，turn collapse 会隐藏主 prompt 的 `end_turn` 答案，属 UI 逻辑缺陷，正在 review。([链接](https://github.com/QwenLM/qwen-code/issues/23152))

10. **#21209 ACP 共享协议包** — 提议为 daemon、ACP bridge 与客户端抽取统一的 wire contract 包，14 条讨论显示社区对架构重构的深度参与。([链接](https://github.com/QwenLM/qwen-code/issues/21209))

## 四、重要 PR 进展

1. **#23146 [已合并] Managed Agent 会话委派契约** — 跨 Workspace 委派的 Slice 1a：新增第四种子运行记录 "session delegation"，TS/Java 双端按同一规则校验与回放。([链接](https://github.com/QwenLM/qwen-code/pull/23146))

2. **#23159 [OPEN] 受监管的本地 Git 命令** — 为显式授权的 LOCAL checkout 接入统一 Git 策略：允许 preview/stage/commit/分支创建等操作，分支切换仍受限。([链接](https://github.com/QwenLM/qwen-code/pull/23159))

3. **#22465 [OPEN] Web Shell 延迟 checkout** — 合格的默认 Web Shell 会话保留隔离 worktree 与 pinned commit，但延迟实际 checkout 以提速启动。([链接](https://github.com/QwenLM/qwen-code/pull/22465))

4. **#23053 [OPEN] Web Shell 跨 Workspace 导航** — Channel 卡片可打开关联 session，聊天窗口可快捷跳回原 workspace 的频道日志。([链接](https://github.com/QwenLM/qwen-code/pull/23053))

5. **#23144 [OPEN] 技能调用元数据持久化** — 在 CLI、ACP 与历史回放中保留 skill 的调用方式（手动/自动触发/发现查询）。([链接](https://github.com/QwenLM/qwen-code/pull/23144))

6. **#23160 [OPEN] 可选 Clone 任务 + 硬配额检查** — 堆叠于 #23159 之上，为 Managed Agent 提供实时出流量监控与硬配额控制的克隆任务。([链接](https://github.com/QwenLM/qwen-code/pull/23160))

7. **#23141 [OPEN] Runner Fleet 延迟注销对账** — 本地清理后对账 GitHub runner 的延迟注销，修复状态漂移。([链接](https://github.com/QwenLM/qwen-code/pull/23141))

8. **#23154 [已合并] 修复发布打包** — 独立 CLI 归档中跳过仅沙箱镜像的 clone.mjs worker，避免发布被误判中止——这是保障 v0.34.1 顺利发布的关键修复。([链接](https://github.com/QwenLM/qwen-code/pull/23154))

9. **#17997 [OPEN] SDK 通知信封会话隔离** — 防止共享 WebSocket 将其他会话的告警/错误投递错会话，修复嵌套 ACP 通知的会话身份问题。([链接](https://github.com/QwenLM/qwen-code/pull/17997))

10. **#23165 [OPEN] Artifact 卡片增强** — 对话产物卡片增加描述、安全路径复制、元数据与受保护的"继续编辑"流程。([链接](https://github.com/QwenLM/qwen-code/pull/23165))

## 五、功能需求趋势

- **Managed Agent 多 Workspace 协作**：最热方向——跨 workspace 委派（#22906、#23146）、后台 Shell 与外部 Worker（#23127）、受监管 Git 操作（#23159/#23160），显示产品向服务端托管形态纵深演进。
- **Web Shell / IDE 嵌入体验**：UI 打磨需求密集（#23152、#23077、#23064），尤其窄侧边栏（340–380px）场景的适配问题多次出现。
- **CI/测试工程化**：CI 提速（#18998）、deflake 自动化（CI Failure Patrol + autofix 机器人体系）、Windows 平台专项修复，是仅次于功能的投入方向。
- **会话管理与历史回放**：归档会话独立于 workspace 运行时（#21729）、图片回放正确性（#23017）、skill 元数据回放（#23144）。
- **权限与安全**：Auto Mode 自然语言放行提示（#23149）、安全报告响应流程（#22614）。

## 六、开发者关注点

1. **消息路由可靠性**：#23098 的 mid-turn 无限重投是影响实际使用的最严重缺陷，P1 未解决前建议避免在长任务中途密集插话。
2. **Windows 平台 CI 形同虚设**：nightly 测试覆盖率极低（61/1215 文件）+ OOM，Windows 用户需注意近期回归风险。
3. **测试不稳定性（flakiness）居高不下**：大量 issue 由机器人自动创建并标记 deflake/autofix，人工分辨“真 bug vs 偶发抖动”的成本在上升。
4. **安全响应 SLA 缺失**：私有安全报告超 9 天无回执（#22614），是流程层面的明显短板。
5. **发布节奏健康**：v0.34.1-preview 与 SDK 同步发版，且 #23154 修复了归档打包误判，说明发布管线监控到位。

---
*数据来源：GitHub QwenLM/qwen-code（过去 24 小时）；共 50 条 Issue、50 条 PR 更新。*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*