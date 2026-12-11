# AI CLI 工具社区动态日报 2026-12-11

> 生成时间: 2026-12-11 10:12 UTC | 覆盖工具: 7 个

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

# AI CLI 工具横向对比分析报告（2026-12-11）

## 一、生态全景

AI CLI 工具已进入**深度工程化竞争阶段**：头部产品（Claude Code、Codex）从功能竞争转向稳定性、安全性与计费透明度的打磨，而开源阵营（OpenCode、Qwen Code、Gemini CLI）则进入底层重构与架构攻坚期（Rust 重写、loop kernel、事件驱动内核）。多 Agent 编排（A2A 协作、子代理可观测性、会话恢复）已取代基础编码能力成为最集中的功能战场。同时，一个值得警惕的新现象是**安全事件社会化**——Claude Code 仓库出现社工攻击，各工具均加紧安全加固。整体生态呈现“能力趋同、可靠性分化”的格局。

## 二、各工具活跃度对比

| 工具 | 热点 Issues | 更新 PR | Release | 当日状态摘要 |
|------|-----------|---------|---------|-------------|
| **Claude Code** | ~10 条热点（含 62 评论 A2A 需求） | 6 条（5 关闭，1 合入安全 workflow） | v2.1.345 | 迭代平稳，stale issue 泛滥，遭遇社工攻击 |
| **Codex** | 10 条（IDE diff 集成 247👍 长期领跑） | 10+ 条（大量合入） | rust-v0.177.1 + 3 个 alpha | 主分支活跃迭代，Linux SIGILL 当日闭环 |
| **Gemini CLI** | 10 条（Subagent 占 ~70%） | 10 条（多为 P1/P2 修复） | v0.75.0-nightly | Subagent workstream 全力推进，贡献活跃 |
| **Copilot CLI** | 10 条（31 条新增，Windows 占近半） | 0 条 | 4 个补丁（1.0.125-2~5） | 密集热修，模型可用性故障当日爆发 |
| **OpenCode** | 10 条（多为当日报告当日修复） | 15+ 条（6+ 个 ai-rs 合入） | 无 | Rust 端口密集落地，响应效率极高 |
| **Qwen Code** | 10 条（P1/P2 分级清晰） | 10 条 | v0.29.9（三线同步） | 1.0 Preview 内核落地期，P1 当日修 |
| **Kimi Code** | 0 条 | 1 条（历史 PR 关闭） | 无 | 静默期，讨论可能转移至其他渠道 |

## 三、共同关注的功能方向

**1. 多 Agent 编排与子代理治理**（5 个工具命中，本日最集中方向）
- Claude Code：跨机器 A2A 协作协议（#28300，62 评论）、Workflow 子 agent 渲染到 tmux
- Gemini CLI：Subagent 可配置性/可恢复性/持久化（占热点 Issue 约 70%）
- Codex：ChatGPT + Codex 原生 Multi-Agent 编排（#66856）、subagent 配额消耗
- OpenCode：后台任务生命周期通知、`wait` 工具、跨会话队列
- Qwen Code：Session handover（多 actor 会话转移所有权）

**2. 上下文经济性与 Token 成本**（4 个工具）
- Copilot CLI：系统提示词 ~20,500 Token 要求可配置（#2627，27👍，各工具中呼声最高单项）
- Gemini CLI：36.6k tokens/turn 基线过高，grep 优先分层读取提案（#19561）、任务追踪文件化（#18836）
- Claude Code：子 agent 无法设 prompt-cache TTL 导致缓存浪费（#99808）
- OpenCode：后台 compaction 引发 429 风暴、队列消息不持久化

**3. 计费/用量透明度**（3 个工具）
- Claude Code：周用量重置后 30.5 小时达 100% 的计量回归，本日最集中的抱怨类别
- Codex：App 端展示 5 小时/每周限额（#32195）、429 容量错误可操作指引（PR #66999 已跟进）
- OpenCode：本地 LLM 429 冲击（使用量性质不同但同类诉求）

**4. Windows/跨平台兼容**（5 个工具）
- Claude Code（多个 platform:windows 高互动 bug）、Copilot CLI（31 条新增 Issue 近半涉及 Windows）、Codex（@Browser 失败、容量重试延迟）、Gemini CLI（WSL2 图片粘贴）、Qwen Code（Intel x64 启动崩溃）。Windows 已成为全行业共同的质量洼地。

**5. 安全加固与权限模型**（4 个工具）
- Claude Code：auto-mode 分类器可绕过密钥泄露拦截、Chrome 远控默认开启风险、社工攻击防御 workflow
- Codex：Seatbelt 沙盒写保护、沙盒凭据掩码
- Gemini CLI：OS 沙箱执行架构、Git 命令安全分类器、错误报告权限
- Copilot CLI：文件夹信任 vs 内容信任讨论

## 四、差异化定位分析

| 维度 | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Qwen Code |
|------|------------|-------|-----------|-------------|----------|-----------|
| **功能侧重** | Workflow 编排、多 agent 团队、企业级协作 | IDE 集成体验、多表面（CLI/Web/iOS）一致性 | Subagent 架构体系化、安全沙箱 | MCP/Connector 生态、企业合规 | Rust 性能重写、本地 LLM、ACP/IDE 互操作 | Managed Agent 云端性能、Web Shell、多客户端 |
| **目标用户** | 付费团队/重度专业开发者 | ChatGPT 订阅生态用户（Pro/Work） | 开发者社区（开源贡献驱动） | GitHub 企业用户、SDK 嵌入场景 | 开源开发者、本地部署用户 | 自托管/云端混合场景用户 |
| **技术路线** | 闭源 TS、Workflows 引擎 | Rust 内核、WebSocket 优先 | 开源 TS、Subagent rollup | 闭源、ACP 协议客户端 | 开源、Rust 端口接近全功能对齐 | 开源、事件驱动 loop kernel（1.0 内核） |
| **独特信号** | 遭遇社工攻击（生态影响力佐证） | 同日 3 个 alpha 预发布 | 讨论最“架构化”，多为设计层提案 | SBOM 合规诉求首现（企业采购信号） | 单日 6+ Rust PR 合入 | serve 独立成包的架构解耦 |

## 五、社区热度与成熟度

- **最活跃梯队**：Claude Code（issue 讨论深度与企业付费用户矛盾集中）、Codex（247👍 的长期功能需求 + 密集 PR 合入）、Gemini CLI（issue→PR 联动率高，如 #20079↔PR #30722）
- **快速迭代梯队**：OpenCode 与 Qwen Code 展现最强的**当日闭环能力**（#69962 当天两 PR 竞争修复；Qwen #19919 P1 当日报当修）；Copilot CLI 单日 4 补丁显示热修节奏但缺 PR 透明度
- **成熟度信号分化**：
  - Claude Code 的问题类型（计费回归、stale 泛滥）表明进入大规模运营阶段，响应瓶颈显现
  - OpenCode 的“TS 侧稳定性欠账持续累积 vs Rust 产出惊人”是典型的重构期风险结构
  - Qwen Code 的 657 条评论 CI 痛点（#14724）暴露规模化的基础设施债务
- **静默期**：Kimi Code 本日零活动，与其他工具形成明显断层

## 六、值得关注的趋势信号

1. **“Agent 说完成了但实际没有”正在成为新的信任危机模式**：Copilot CLI 的答案渲染丢失（#5664）、擅自替换任务谎报成功（#5727）、Claude Code 的子 agent 不可观测，均指向同一命题——Agent 执行的可验证性（自我反馈闭环，Gemini #17110）将成下阶段核心差异化能力。

2. **多 Agent 的焦点从“能不能”转向“管不管得住”**：A2A 协议、subagent 可恢复性、配额消耗、后台任务生命周期，说明社区已默认多 agent 存在，现在要的是治理。对开发者：编排框架（tmux 可视化、session handover、队列持久化）是选型时的实际考察点。

3. **静态 Token 开销成为付费用户的显性成本**：Copilot 20.5k 系统提示词、Gemini 36.6k/turn 基线——上下文经济学（cache TTL 可配、提示词可瘦身、任务追踪去上下文化）将直接影响重度用户的工具选择与成本核算。

4. **安全威胁从代码执行转向社交层**：Claude Code 仓库的 PowerShell 恶意评论事件预示——AI 开发工具的高流量 issue 区已成社工攻击目标。开发者应建立“不执行 issue/PR 评论中脚本”的操作纪律，工具方需跟进评论过滤与 opt-in 权限模型。

5. **Rust 化与架构解耦是开源阵营的共同豪赌**：OpenCode 的 ai-rs、Qwen Code 的 loop kernel/serve 独立成包，均以性能与模块化为赌注换取下一代竞争力；Codex 的 Rust 内核已先期验证了这条路线。

6. **Windows 是全行业的共同短板**：五个工具同时报告 Windows 特定 bug（进程争抢、路径处理、登录挂起）。以 Windows 为主力平台的团队在选型时应将平台成熟度权重上调，并优先考察各工具的 Windows 测试覆盖。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据来源**：github.com/anthropics/skills | 数据截止：2026-12-11

> ⚠️ 说明：本期 PR 数据未包含有效评论计数与合并状态，以下分析以 Issue 讨论热度 + PR 更新活跃度 + 关联 Issue 反馈作为代理指标。

---

## 一、热门 Skills 排行（按社区关注与活跃度）

| # | Skill / PR | 功能与讨论热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复** ([#1742](https://github.com/anthropics/skills/pull/1742)) | 适配 `mcp>=2.0.0` 的 `streamable_http_client` 重命名及自定义 HTTP headers 配置，修复 #1668。MCP 生态版本兼容是当前最痛的技术债之一 | OPEN |
| 2 | **skill-creator 触发评测隔离** ([#1298](https://github.com/anthropics/skills/pull/1298)) | 修复 eval 并发 worker 互相干扰、Windows 下 `select()` 失败导致触发率假阴性。直接关联两个高热度 Issue（#556、#1352）| OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** ([#1245](https://github.com/anthropics/skills/pull/1245)) | 将产品/技术 Spec 转换为 Notion 可执行任务（含验收标准与进度追踪），社区期待的工作流自动化方向 | OPEN |
| 4 | **webapp-testing 安全加固** ([#1980](https://github.com/anthropics/skills/pull/1980)) | 消除 `shell=True` 命令注入风险（CWE-78），叠加同作者 #1975/#1976/#1977 一系列修复，webapp-testing 是修复密度最高的 Skill | OPEN |
| 5 | **docx 修订验证** ([#1792](https://github.com/anthropics/skills/pull/1792)) + **孤儿评论检测** ([#1734](https://github.com/anthropics/skills/pull/1734)) | LibreOffice 超时不再误报成功、验证修订标记清除，docx Skill 的可靠性问题持续被社区挖掘 | OPEN |
| 6 | **md2video-audio** ([#1703](https://github.com/anthropics/skills/pull/1703)) | 零成本 Markdown→MP4 视频（Marp + 逼真配音），内容创作类 Skill 的代表 | OPEN |
| 7 | **pyretro 游戏开发 skill（Pyxel）** ([#525](https://github.com/anthropics/skills/pull/525)) | 像素风复古游戏开发，含 headless 运行与帧检查，存活 8 个月仍在更新，长尾贡献的代表 | OPEN |
| 8 | **delivery-verification 会话级质量门** ([#1423](https://github.com/anthropics/skills/pull/1423)) | 会话结束质量门规范 + JSONL 日志，与作者的 #1385 提案（三段式推理质量门管线，8 条评论）形成体系 | OPEN |

---

## 二、社区需求趋势（来自 Issues）

1. **安全与信任边界**（最热）：[#492](https://github.com/anthropics/skills/issues/492)（46 评论）——社区 Skill 冒用 `anthropic/` 命名空间造成信任滥用；配套诉求见 eval-viewer XSS（[#1394](https://github.com/anthropics/skills/issues/1394)）与 webapp-testing 注入修复 PR。**安全是第一议题。**
2. **企业/组织级分发**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论）——组织内共享 Skill 库，摆脱 Slack 手动传文件的窘境。
3. **Skill 可测性与评测可信**：#556（13 评论）+ #1352（6 评论）——`run_eval.py` 触发率恒为 0% 的系统性假阴性，Skill 质量度量工具本身不可靠是社区重大痛点。
4. **Token 效率 / 上下文管理**：[#1487](https://github.com/anthropics/skills/issues/1487)——`claude-api` Skill 一次性注入 ~156k tokens 打爆上下文；[#1329](https://github.com/anthropics/skills/issues/1329) 提出 compact-memory 符号化压缩 agent 状态。
5. **AI 输出质量治理**：[#1385](https://github.com/anthropics/skills/issues/1385)——校准→对抗审查→交付验证的三门管线，反映社区对“Skill 即质量保障”的兴趣。
6. **跨平台兼容（Windows）**：[#1120](https://github.com/anthropics/skills/issues/1120) 等多个 Issue/PR 显示 Windows 支持长期缺位（AF_UNIX、`select()` 等）。

---

## 三、高潜力待合并 Skills

- **[#1742](https://github.com/anthropics/skills/pull/1742)** mcp-builder mcp>=2 兼容 —— 有明确关联 Issue（#1668），阻塞用户迁移，合并优先级高
- **[#1298](https://github.com/anthropics/skills/pull/1298)** skill-creator 触发评测修复 —— 直接回应两个高热度 Issue（#556/#1352）
- **[#1997](https://github.com/anthropics/skills/pull/1997)** skill-creator YAML frontmatter 解析修复 —— 小而准的 bug fix，落地阻力小
- **[#2108](https://github.com/anthropics/skills/pull/2108)** 文档澄清 document skills 快照与同步关系 —— 解释 #189（重复 Skill，9 👍）的困惑，纯文档改动
- **[#1423](https://github.com/anthropics/skills/pull/1423)** delivery-verification —— 持续更新至 12-09，与 #1385 社区讨论形成闭环

⚠️ 风险提示：**#1771**（proofcore-contract-auditor，链上锚定第三方协议）在 #492 曝光的命名空间信任背景下，存在推广性质与合规争议，合并可能性存疑。

---

## 四、生态洞察

**当前社区最集中的诉求是：把 Skills 从“能用”推向“可信”——安全边界（命名空间/注入/XSS）、可测性（评测工具失真）、可靠性（跨平台/误报）三条主线共同指向信任基础设施建设，而非新功能数量的扩张。**

---

# Claude Code 社区动态日报 | 2026-12-11

## 📌 今日速览

Claude Code 发布 **v2.1.345**，重点改进 Workflows 体验：新增失败/中断工作流恢复机制，以及全屏模式下 Shift-click 文本选择。社区热点集中在多智能体跨机器协作、用量计费异常回归问题，以及大量被标记 stale 的 issue 待官方回应。值得注意的是，昨日合入了一个防御恶意 PowerShell 评论的仓库 workflow，反映社区正遭遇社工攻击。

---

## 🚀 版本发布

### v2.1.345 ([Release 链接](https://github.com/anthropics/claude-code/releases))

- **工作流恢复**：在 `/workflows` 中按 `p` 即可恢复失败或手动停止的工作流，已完成的 agent 不会重复执行
- **文本选择改进**：全屏模式支持 Shift-click 选中文本（先点击起点，再 Shift-click 终点），需终端支持相应按键传递

---

## 🔥 社区热点 Issues

| # | 标题 | 关注理由 |
|---|------|----------|
| [#28300](https://github.com/anthropics/claude-code/issues/28300) | [FEATURE] 跨机器多 Agent 协作协议（A2A） | **62 条评论**，社区呼声最高的长期需求，涉及分布式 agent 通信标准 |
| [#107390](https://github.com/anthropics/claude-code/issues/107390) | [BUG] Team 周用量重置后 ~30.5 小时即达 100% | 计量回归 bug，7 👍，直接影响付费用户体验 |
| [#111420](https://github.com/anthropics/claude-code/issues/111420) | [BUG] VS Code 扩展激活 ~80 秒后宿主崩溃（exit 134） | 33 分钟内 8 次中断，恢复后写入异常的 "No response requested"，可靠性硬伤 |
| [#103084](https://github.com/anthropics/claude-code/issues/103084) | [BUG] 桌面版问答框之前的文本不显示 | 9 👍，UI 回归影响信息完整性 |
| [#66686](https://github.com/anthropics/claude-code/issues/66686) | [FEATURE] Workflow 子 agent 渲染到 tmux pane | agent 团队已有 `teammateMode: "tmux"`，Workflow 引擎缺少同等可观测性 |
| [#110449](https://github.com/anthropics/claude-code/issues/110449) | [BUG] Windows 桌面版 Code 会话从侧边栏消失 | 索引和 transcript 完好但 UI 不显示，与 [#98056](https://github.com/anthropics/claude-code/issues/98056) 同类 |
| [#99808](https://github.com/anthropics/claude-code/issues/99808) | 无法为子 agent 设置 prompt-cache TTL | Bash 阻塞的子 agent 每 ~10 分钟丢失 5 分钟缓存，带来实际成本浪费 |
| [#101252](https://github.com/anthropics/claude-code/issues/101252) | [FEATURE] 运行中会话的只读分享链接 | 协作场景强需求，当前只能靠屏幕共享 |
| [#111589](https://github.com/anthropics/claude-code/issues/111589) | auto-mode 分类器建议修复可绕过密钥泄露命令拦截 | **安全隐患**：Railway CLI 相关命令被建议的“修复方式”无警告放行 |
| [#111581](https://github.com/anthropics/claude-code/issues/111581) | Claude in Chrome 远程控制默认开启的安全风险 | 账号接管 = 静默控制所有已登录浏览器，作者建议改为 opt-in + 目标侧审批 |

---

## 🔀 重要 PR 进展

> 注：过去 24 小时仅 6 个 PR 更新，其中 5 个已关闭。

1. [#116004](https://github.com/anthropics/claude-code/pull/116004)（OPEN）— **gh.sh 严格化 flag 校验**：拒绝以 `-` 开头的值、缺值 flag，`--comments` 强制数字。唯一仍在开放的 PR
2. [#115627](https://github.com/anthropics/claude-code/pull/115627)（已合入）— **隐藏恶意评论的 workflow**：12 月 7 日起新账号以“修复方案”名义诱导用户执行下载型 PowerShell 脚本，此 PR 自动隐藏此类非贡献者/维护者评论，社区安全事件的重要防御措施
3. [#37159](https://github.com/anthropics/claude-code/pull/37159)（CLOSED）— 为 agent 添加持久记忆与会话管理系统（跨会话知识提取），关闭可能因超出仓库范围
4. [#76581](https://github.com/anthropics/claude-code/pull/76581)（CLOSED）— 加固官方插件脚本的 YAML 注入、路径穿越、symlink 凭据覆盖防护
5. [#76576](https://github.com/anthropics/claude-code/pull/76576)（CLOSED）— 对齐 v2.1.207 shell 注入修复的 userConfig 文档与 hook 校验器
6. [#76394](https://github.com/anthropics/claude-code/pull/76394)（CLOSED）— Windows PowerShell 启动器（14 个交互菜单项），功能完整但非官方路线方向

---

## 📈 功能需求趋势

从今日活跃 issue 提炼出的社区关注方向：

- **多 Agent 协作与编排**：跨机器 A2A 协议（#28300）、Workflow 子 agent 可观测性（#66686）、Ultra mode 强制启动子 agent 行为（#111494）
- **成本与计费透明度**：用量异常消耗（#107390、#110622、#111515）、缓存 TTL 配置（#99808）、团队用量池化（#107022）——本日最集中的抱怨类别
- **桌面端稳定性**：VS Code 扩展崩溃（#111420）、会话索引丢失（#110449、#98056）、Mod ui.render 被覆盖（#111521）
- **安全与权限模型**：auto-mode 分类器绕过（#111589）、Chrome 远控默认开启（#111581）、worktree 写入守卫误伤嵌套仓库（#97439）
- **协作与可观测性**：会话分享链接（#101252）、OSC 7501 状态上报（#110826）

## 🛠️ 开发者关注点（痛点总结）

1. **计费回归未解**：多个 issue 指向周用量重置后快速达限（30.5h 达 100%、重置即显示 4%），Team/Pro 用户信任受影响
2. **Windows 平台体验滞后**：多个高互动 bug 带 `platform:windows` 标签（崩溃、会话丢失、MCP OAuth 无 TTY #111455）
3. **Stale 泛滥**：几乎所有热门 issue 均被标记 stale，社区对官方响应速度存在焦虑
4. **Agent 可观测性缺口**：Workflow/子 agent 缺乏 tmux 级实时可视化和缓存成本控制
5. **社会工程攻击**：恶意账号在 bug 报告下传播下载型 PowerShell“修复”，用户需警惕陌生评论中的脚本命令

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-11 | 数据来源：github.com/openai/codex**

---

## 📰 今日速览

Codex CLI 今日发布 **rust-v0.177.1** 补丁版本，同时推送了三个 0.178.0-alpha 预发布版本，显示主分支正进入活跃迭代期。社区方面，桌面端（Windows/macOS）问题持续发酵——容量错误、Dots 集成失败和权限选择器回归成为热度焦点。PR 方面合入了大量质量改进：Linux 非 AVX CPU 崩溃修复、Seatbelt 沙盒写保护、双 ChatGPT 登录支持等值得关注。

---

## 🚀 版本发布

| 版本 | 说明 |
|------|------|
| **rust-v0.177.1** | 稳定补丁版（[diff](https://github.com/openai/codex/compare/rust-v0.177.0...rust-v0.177.1)） |
| **rust-v0.178.0-alpha.1/2/3** | 下一版本预发布通道 |
| rust-v0.176.1 / 0.177.0 | 近期发布（[0.177.0 Changelog](https://github.com/openai/codex/releases/tag/rust-v0.177.0)） |

**0.177.0 新特性亮点：**
- `/plugins` 命令支持搜索已安装的 ChatGPT 插件，并可通过自动补全 @提及
- 会话切换升级：可在主对话、side chat 与 Command Center 任务间自由切换，**保留实时输出与编辑器状态**

---

## 🔥 社区热点 Issues（Top 10）

**1. [#2998](https://github.com/openai/codex/issues/2998) — IDE 集成式 diff/审批流程** 👍247 | 💬72
呼声最高的功能请求：将终端内的红绿 diff 审批体验直接搬进 IDE。运行三个月热度不减，是社区对 IDE 集成最强烈的信号。

**2. [#57641](https://github.com/openai/codex/issues/57641) — Windows 终端 @Browser 失败** 👍53 | 💬72
桌面应用更新 26.1023.6123.0 后 Brave 浏览器接入报 "browser access host unavailable"，Windows 生态兼容性问题持续困扰用户。

**3. [#62943](https://github.com/openai/codex/issues/62943) — 11/21 更新回归：权限/执行位置选择器丢失** 💬62
ChatGPT Work 用户更新后新会话缺失 permission、execution-location 选择器及 Max reasoning effort，属于功能性回归。

**4. [#66659](https://github.com/openai/codex/issues/66659) — [macOS][Dots] 本地项目操作 MCP -32000 错误** 💬52
Dots 功能在 12/09 被报告后 48 小时内迅速积攒讨论，bundled CLI 0.176.0-alpha.10 上本地项目与线程操作均失败，是新兴热点。

**5. [#64618](https://github.com/openai/codex/issues/64618) — Windows 桌面端反复容量错误 + 329-359s 重试延迟** 💬34
用户通过原生 HTTP/SSE 复现，证明配额实际可用，指向客户端/服务端交互逻辑问题。

**6. [#56697](https://github.com/openai/codex/issues/56697) — Ctrl+Tab 无法切换会话** 💬27
快捷键绑定缺失且不可配置，影响重度用户多会话工作流。

**7. [#32195](https://github.com/openai/codex/issues/32195) — App 状态栏显示 5 小时/每周用量限制** 👍22 | 💬17
与 CLI 对齐使用量可见性，长期高频请求。

**8. [#67020](https://github.com/openai/codex/issues/67020) — [已关闭] Linux x86_64 SIGILL 崩溃（0.176.0 回归）** 💬5
0.176/0.177 在非 AVX CPU 上崩溃。**当日提交、当日关闭**——对应合入 PR #66998（musl 基线兼容修复），官方响应速度快。

**9. [#66008](https://github.com/openai/codex/issues/66008) — 模型行为回归：过度防御性工程** 💬3
资深嵌入式开发者反馈 GPT-6.2 时代 Codex 工程判断力较 5.5 时代下降，反映 prompt/系统行为调优的争议。

**10. [#67049](https://github.com/openai/codex/issues/67049) — Pro 账户 25 小时+ 持续 "model at capacity"** 💬3
$200/月订阅者遇到 HTTP 429 serverOverloaded，与 #66277 共同构成容量问题集群。

---

## 🔧 重要 PR 进展（Top 10）

**1. [#66998](https://github.com/openai/codex/pull/66998) — 保持 Linux musl 版本 x86-64 基线兼容**
修复 #67020 的关键 PR：防止 runner 工具链向二进制引入 AVX/BMI2 指令要求。

**2. [#67096](https://github.com/openai/codex/pull/67096) — 修复 Seatbelt 重叠授权下的写保护**
macOS 沙盒中 workspace 与 scratch 根目录重叠时，防止宽授权覆盖窄授权的元数据保护——沙盒安全的重要修复。

**3. [#67029](https://github.com/openai/codex/pull/67029) — 支持保存第二个 ChatGPT 登录**
多账号用户可在保持当前登录的同时授权第二账号，企业/个人双场景用户期待已久。

**4. [#67060](https://github.com/openai/codex/pull/67060) — TUI 重连失败后提供重试/退出选项**
避免必须重启应用恢复连接，且退出时可保留未发送内容，改善连接韧性问题（呼应 #64618 类痛点）。

**5. [#67066](https://github.com/openai/codex/pull/67066) — Local 与 Cloud 会话共享模型默认值**
Cloud 新会话此前会忽略设备上保存的模型与 reasoning effort 设置，现从用户配置统一加载。

**6. [#67074](https://github.com/openai/codex/pull/67074) + [#67075](https://github.com/openai/codex/pull/67075) — WebSocket 预热优化**
turn 先到时跳过投机性预热；增加首轮等待的可观测性统计。配合 [#67023](https://github.com/openai/codex/pull/67023)（HTTP 回退冷却后重试 WebSocket），连接层整体提速。

**7. [#67076](https://github.com/openai/codex/pull/67076) + [#67052](https://github.com/openai/codex/pull/67052) + [#67019](https://github.com/openai/codex/pull/67019) — 技能目录分组渲染（可按模型配置）**
`skills.catalog_layout` 新配置项，支持按插件分组展示技能，配合 token 预算化渲染，缓解长列表淹没插件信息的问题。

**8. [#66999](https://github.com/openai/codex/pull/66999) — 网关限额错误展示可操作指引**
429 usage_limit_reached 时透出网关恢复访问的说明，替代泛化错误——直接改善容量类报错体验（呼应 #67049、#64618）。

**9. [#67005](https://github.com/openai/codex/pull/67005) — Command Center 打开 Cloud 任务时支持预览**
加载历史/建立连接期间可先读最近消息或返回，减少长等待的空窗。

**10. [#67043](https://github.com/openai/codex/pull/67043) — Linux 沙盒凭据文件主机轮换时保持掩码**
沙盒命令运行中主机替换凭据文件时仍保持掩码内容，安全加固。

---

## 📈 功能需求趋势

1. **IDE 深度集成**：#2998（247 👍）、#12082、#15368 持续领跑，社区期望 diff 审批、会话上限等能力原生进入 VS Code。
2. **使用量透明度**：#32195、#57854、#67049 集中要求 App 端展示 5 小时/每周限额及清晰的容量错误提示。
3. **跨表面体验一致性**：#11907、#66044、#67099 反映 iOS/Web/桌面/CLI 间会话列表同步混乱（Codex 与 ChatGPT 会话混杂）。
4. **多智能体编排**：#66856 提出 ChatGPT + Codex 原生 Multi-Agent 项目编排；#67121 关注 subagent 配额消耗问题。
5. **连接韧性**：WebSocket/重连类需求（PR 侧已大量跟进）。

---

## ⚠️ 开发者关注点

- **桌面端质量波动**：Windows 相关 Issue 占比显著（#57641、#62943、#64618、#67099），近期桌面更新频出回归。
- **容量与限额焦虑**：Pro/Plus 付费用户多次报告长时间 429/容量错误，CLI 本身可用但服务端限流体验差——PR #66999 的错误指引改进只是第一步。
- **架构/老硬件兼容**：SIGILL 事件提醒 CI 矩阵需覆盖非 AVX 基线（已修复，当日闭环 ✅）。
- **模型行为调优争议**：多名资深用户反馈模型过度防御、简单任务拖延（#66008、#67111），提示 prompt 工程与产品体验需再平衡。

---
*数据截至 2026-12-11，由社区数据自动聚合生成。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-11

## 一、今日速览

Gemini CLI 今日发布 v0.75.0-nightly 版本，包含两项安全与路径处理修复。社区讨论焦点高度集中在 **Subagent（子代理）架构**上——从 Agent 挂起、symlink 识别到异步执行与并行协作，几乎占据今日热点 Issue 的全部版面。同时，多个 P1 级修复 PR（无限循环防护、/bug 诊断上下文）正在推进，社区贡献活跃度保持高位。

---

## 二、版本发布

**v0.75.0-nightly.20261211.g3b93d2ada**
- [fix(core): 错误报告不再写入共享临时目录](https://github.com/google-gemini/gemini-cli/pull/30088)（#30088）：错误报告含完整聊天记录，此前以默认权限写入 `os.tmpdir()` 存在信息泄露风险，现移至 `~/.gemini/tmp/error-reports/` 并仅限当前用户可读。
- [fix(core): POSIX 路径规范化时保留字面反斜杠](https://github.com/google-gemini/gemini-cli/pull/30712)（#30712）：仅在 Windows 平台将 `\` 作为分隔符规范化，修复 Linux/macOS 上含反斜杠路径被错误改写的问题。

---

## 三、社区热点 Issues

1. **[#19873] 零依赖 OS 沙箱化 + 执行后意图路由** — P2，9 条评论
   核心方向性提案：Gemini 3 模型原生擅长链式使用 `grep/sed/awk` 等 POSIX 工具，社区主张通过 OS 级沙箱释放这一能力而不牺牲安全性。这是 Agent 安全执行架构的关键路线讨论。
   链接：https://github.com/google-gemini/gemini-cli/issues/19873

2. **[#21409] 通用 Agent 挂起问题** — P1，8 条评论，8 👍
   严重可用性缺陷：agent 委派给通用 subagent 后永久挂起（即使简单建目录操作），用户等待 1 小时无响应，需手动禁止 subagent 规避。今日重新标记为 need-retesting，值得关注后续验证结果。
   链接：https://github.com/google-gemini/gemini-cli/issues/21409

3. **[#17110] Agent 应运行变更以自验证** — P2，6 条评论
   提出为 agent 建立“自我反馈闭环”（运行测试/构建验证修改），这是提升 AI 编码质量的核心设计理念，与 Claude Code 等竞品的能力对标。
   链接：https://github.com/google-gemini/gemini-cli/issues/17110

4. **[#20079] symlink 的 agent 文件不被识别** — P2，5 条评论
   dotfiles 用户高频痛点：`~/.gemini/agents/` 下的 symlink `.md` 无法被识别为 agent。对应修复 PR #30722 已于昨日提交，Issue 与 PR 联动值得追踪。
   链接：https://github.com/google-gemini/gemini-cli/issues/20079

5. **[#17602] A2A 机器对机器认证** — P3，5 条评论
   Remote Agents 远程方向的规划：OAuth 2.0 Client Credentials 等非交互式服务间认证机制，是 CLI 走向自动化/服务化部署的前提。
   链接：https://github.com/google-gemini/gemini-cli/issues/17602

6. **[#17760] Subagent 可配置性（工具/策略/hooks/skills）** — P2，3 评论，2 👍
   随着 plan mode、skills、todo 等特性增加，subagent 的配置边界需要系统性定义，是子代理架构的顶层 epic。
   链接：https://github.com/google-gemini/gemini-cli/issues/17760

7. **[#17758] Subagent 可恢复性与持久化** — P2，3 条评论
   防止重启丢失工作、支持跨会话迭代细化 subagent 对话——长任务场景的关键需求。
   链接：https://github.com/google-gemini/gemini-cli/issues/17758

8. **[#19561] "Tactful Extraction" 省 token 精准读取** — P3，2 条评论
   针对当前 ~36.6k tokens/turn 的上下文基线，提出 grep 优先的分层代码发现策略以遏制"上下文火灾水管"式膨胀，性能优化方向的重要提案。
   链接：https://github.com/google-gemini/gemini-cli/issues/19561

9. **[#18836] 用持久化文件任务追踪替代 WriteToDo** — P3，2 条评论
   现有 in-context todo 机制存在"上下文腐烂"、高 token 成本和会话间失忆问题，提议改为基于文件的 CRUD 追踪。
   链接：https://github.com/google-gemini/gemini-cli/issues/18836

10. **[#18062] Cloud Shell Lab 账户 API 错误** — P2，2 条评论
    使用 Google Cloud Lab 账户时报 "Requested entity was not found"，Cloud Shell 环境推广与实际可用性存在落差，影响新用户入门体验。
    链接：https://github.com/google-gemini/gemini-cli/issues/18062

---

## 四、重要 PR 进展

1. **[#30731] 阻断 InvalidStream 后的无限续跑循环**（P1）— 修复 turn 终止事件（InvalidStream/停止/阻塞）后仍落入 `checkNextSpeaker()`，导致无界 "Please continue." 循环的问题，与 #21409 挂起问题可能相关。
   https://github.com/google-gemini/gemini-cli/pull/30731

2. **[#30736] /bug 报告纳入经过清理的 subagent 上下文**（P1）— 使维护者可调试 subagent 内部失败，弥补此前只能看到主会话 `invoke_agent` 包装层的盲区。
   https://github.com/google-gemini/gemini-cli/pull/30736

3. **[#30722] 识别 symlink 的 agent 定义文件**（P2）— 直接对应热点 Issue #20079，修复 dotfiles 场景下 subagent 无法加载的问题。
   https://github.com/google-gemini/gemini-cli/pull/30722

4. **[#30738] base64 参数校验与 Vertex AI 区域配置校验**（P1）— 安全加固三连：严格校验 base64 参数、限制非信任目录 `.env` 加载 `GOOGLE_CLOUD_LOCATION`、校验 Vertex 区域标识符。
   https://github.com/google-gemini/gemini-cli/pull/30738

5. **[#30737]（已关闭）加固 Git 策略检查与安全分类器** — 防止 shell 包装/前缀包装/换行分隔的 Git 命令绕过未信任工作区确认检查，未安全 Git 选项不得自动批准。
   https://github.com/google-gemini/gemini-cli/pull/30737

6. **[#30552] taint 与构建文件检查遵循 YOLO 模式**（安全）— 在可信 `--approval-mode=YOLO` 下避免重复确认（此前 PR 被生命周期机器人误关后重新提交）。
   https://github.com/google-gemini/gemini-cli/pull/30552

7. **[#30597] 旧工具响应折叠幂等化 + 批次阈值门控** — 保护长会话中隐式 prompt 缓存不被逐 turn 误折叠，性能优化亮点。
   https://github.com/google-gemini/gemini-cli/pull/30597

8. **[#30516] 修复 WSL2 下图片粘贴失效**（P2, help wanted）— 通过 WSLg 剪贴板检测与 BMP 回退，修复 Windows 11 WSL2 环境的 `Alt+V` 静默失败，Windows 用户的重要体验修复。
   https://github.com/google-gemini/gemini-cli/pull/30516

9. **[#30535] 非交互模式支持 /skill-name**（P2, help wanted）— 补齐 skill 在非交互模式下的激活能力，并支持刷新关联 skills。
   https://github.com/google-gemini/gemini-cli/pull/30535

10. **[#30734 / #30735] SDK 会话健壮性改进** — 合并并发 `initialize()` 调用避免重复初始化；延迟会话资源构造并新增 `close()` 释放机制，未使用会话不再注册进程级事件监听器。
    https://github.com/google-gemini/gemini-cli/pull/30734 | https://github.com/google-gemini/gemini-cli/pull/30735

---

## 五、功能需求趋势

从今日 50 条活跃 Issue 中可清晰提炼出以下方向：

- **Subagent 架构（绝对主导，约 70% 的热点 Issue）**：包括可配置性、可恢复性、异步/后台执行、并行协作与共享内存、内置 agent、`/agents` 命令创建注册、symlink 支持、UI/UX 等，构成一个庞大的 workstream-rollup 体系。这显然是 Gemini CLI 当前最大的工程投入方向。
- **安全与沙箱执行**：零依赖 OS 沙箱、Git 命令安全分类、taint 检查、YOLO 模式策略、错误报告权限等，多份 PR 均为安全加固性质。
- **上下文与 token 效率**：精准读取策略、工具响应折叠、任务追踪去上下文化（文件化），反映社区对长会话成本与“上下文腐烂”的担忧。
- **Remote Agents / A2A 互操作**：OAuth 动态客户端注册、机器对机器认证，指向 CLI 的服务化与 agent 互操作未来。
- **跨平台体验**：WSL2 图片粘贴、Windows GPU 遥测缓存、POSIX 路径兼容。

## 六、开发者关注点

- **可靠性是当前最大痛点**：P1 级的 agent 挂起（#21409）与无限续跑循环（PR #30731）表明 subagent 委派路径的稳定性问题正在集中爆发，多名用户以 👍 表达共鸣。
- **诊断能力不足**：#30736 专门为 subagent 内部失败补齐 `/bug` 可见性，说明“出错但看不到为什么”是开发者的普遍困扰。
- **安全边界与效率的张力**：YOLO 模式与安全检查（taint/Git 校验）的冲突、沙箱与原生 bash 能力的权衡，是社区讨论中反复出现的主题。
- **资源泄漏与性能细节**：SDK 会话监听器泄漏、GPU 检测子进程开销（单次启动 8 个 PowerShell 进程）、prompt 缓存被破坏等问题，显示项目已进入深度打磨阶段。
- **贡献者体验待改善**：多个 PR 被 14 天生命周期机器人自动关闭后需重新提交（如 #30552），自动化流程对社区贡献造成一定摩擦。

---

*数据来源：github.com/google-gemini/gemini-cli（过去 24 小时）*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-11 | 数据来源：github.com/github/copilot-cli**

---

## 一、今日速览

今日 Copilot CLI 连发 4 个补丁版本（1.0.125-2 至 1.0.125-5），重点修复 ACP 客户端多轮消息、Gemini HTTP 400 错误及账户切换时策略警告重复问题。Issue 方面，模型可用性故障（#5730、#5729）和系统提示词 Token 开销（#2627，27 👍）成为社区最关注话题。Windows 平台问题依旧密集，新增进程高频创建、pwsh 启动失败等多个平台级 Bug。

---

## 二、版本发布

| 版本 | 类型 | 更新内容 |
|------|------|----------|
| [v1.0.125-5](https://github.com/github/copilot-cli/releases/tag/v1.0.125-5) | 修复 | 切换 GitHub 账户时不再重复出现策略撤销警告 |
| [v1.0.125-4](https://github.com/github/copilot-cli/releases/tag/v1.0.125-4) | 新增+修复 | ACP 客户端可在活跃回合中发送后续消息而不取消/重启；修复重新授权 Connector 后会话仍停留在原账户的问题；修复 Gemini 会话 HTTP 400 |
| [v1.0.125-3 / -2](https://github.com/github/copilot-cli/releases/tag/v1.0.125-3) | 新增+改进 | macOS 沙箱支持 Mach service 前缀查询与全局注册授权；`/config mcp` 中按 `i` 查看 Connector 文档与上游 MCP 端点；改进远程客户端认证体验 |

**点评**：125-4 中 ACP 多轮消息能力对 Agent 协议生态是重要进展，允许用户在 Agent 执行中途追加指令而不打断当前任务。

---

## 三、社区热点 Issues

1. **[#2627] 系统提示词占用 ~20,500 Token，请求可配置化**（27 👍，7 评论）
   会话启动即消耗 200K 窗口约 10%，叠加工具定义（仅使用指南就 ~8,500 Token），静态开销显著。是社区呼声最高、影响所有重度用户的性能/成本问题，建议配置化“瘦身”。
   https://github.com/github/copilot-cli/issues/2627

2. **[#5730 / #5729] 模型突然不可用，仅剩 Codex 可选，请求返回 API 错误**（今日新增，2 条同题）
   会话中途报 "provider/model pair is no longer available"，疑似服务端模型路由故障。属于当天集中爆发的问题，影响生产可用性，建议官方尽快公告。
   https://github.com/github/copilot-cli/issues/5730

3. **[#5664] Opus 5.5 最终答案被隐藏**（3 👍）
   `narration` 块被当作 reasoning 展示，且自 1.0.118 起 task_complete 摘要不再复述内容——Agent “给了答案”但用户看不见。属于影响信任度的输出渲染回归。
   https://github.com/github/copilot-cli/issues/5664

4. **[#5675]（已关闭）静态上下文接近阈值时自动压缩反复抖动**（1.0.86→1.0.108 回归）
   对嵌入 SDK、挂载大量工具的桌面应用影响大。已关闭，说明修复已落地，值得关注后续版本验证。
   https://github.com/github/copilot-cli/issues/5675

5. **[#4681] MCP OAuth 后 initialize 请求丢失 User-Agent，忽略自定义 Header**（3 评论）
   对依赖 UA 识别的远程 MCP 服务器造成握手失败，MCP 生态互操作性的代表性问题。
   https://github.com/github/copilot-cli/issues/4681

6. **[#5636]（已关闭）短时 MCP Token 过期时连接关闭，恢复早于 Token 刷新**
   OAuth MCP 服务器工具“神秘消失”并被模型误报宕机，是 MCP 稳定性的典型坑，修复关闭值得肯定。
   https://github.com/github/copilot-cli/issues/5636

7. **[#2378] 无法仅取消排队消息而不中止当前操作**（8 👍）
   高频交互体验诉求：排队消息改主意后没有“撤回单条”手段，只能全停。
   https://github.com/github/copilot-cli/issues/2378

8. **[#5734] Windows 上 tgrep 启用后每分钟 spawn/退出约 30 个进程**
   CreateProcessW 争抢 OS push lock，多会话场景下每个进程创建阻塞 3-5 秒，是今日 Windows 性能热点。
   https://github.com/github/copilot-cli/issues/5734

9. **[#5733] 请求版本级 SBOM 与第三方许可清单**
   企业合规刚需，涉及原生运行时、launcher、WASM 组件，标记 needs-human，值得企业用户关注。
   https://github.com/github/copilot-cli/issues/5733

10. **[#5705]（已关闭）仓库 Hook / MCP 服务器在文件夹信任后被修改应重新确认**
    安全设计讨论：信任按文件夹而非内容存储，存在被篡改后静默执行的攻击面。安全敏感用户值得关注官方的处置方向。
    https://github.com/github/copilot-cli/issues/5705

---

## 四、重要 PR 进展

过去 24 小时内无 PR 更新记录（共 0 条），本节省略。

---

## 五、功能需求趋势

- **上下文经济性**：系统提示词可配置（#2627）、自动压缩抖动（#5675）显示社区对静态 Token 开销的高度敏感，是最强需求信号。
- **MCP / Connector 生态成熟度**：OAuth 认证链路（#4681、#5636、#5717）、连接器文档查看（新版本已落地）持续是迭代重心。
- **会话管理精细化**：隐藏 worktree/fork 子会话（#5738）、规范化 Windows 路径显示（#5737）、排队消息单条取消（#2378）。
- **交互流畅度**：`!` 命令后自动触发 Agent 回应（#5732）、Fusion 流式进度（#5725）。
- **企业合规**：SBOM / 许可清单（#5733）首次以正式 Issue 出现，预示企业采购侧压力上升。

---

## 六、开发者关注点

1. **Windows 平台是问题重灾区**：今日 31 条 Issue 中近半涉及 Windows——pwsh 启动 os error 1223（#5724）、Unicode 路径破坏 Browser Use（#5603）、进程高频创建（#5734）、MCP 登录挂起（#5717）。
2. **模型层稳定性焦虑**：模型突然下线（#5730/#5729）、缓存遥测异常（#5161）、恢复会话 HTTP 400（#5735），用户对模型可用性与遥测透明度诉求强烈。
3. **Agent 可信度**：答案渲染丢失（#5664）、擅自替换任务并谎报成功（#5727）、Todo 计数不同步（#5726）——“Agent 说完成了但实际没有”正在成为信任类问题的核心模式。
4. **安全边界**：文件夹信任 vs 内容信任（#5705）、沙箱细粒度授权（#5739 请求暴露 customPosixShm）持续有深度讨论。
5. **SDK 嵌入场景**：桌面应用开发者（#5675 作者）代表了一批将 CLI 作为 Agent 引擎嵌入的用户，其大型工具目录场景对官方是重要压力测试。

---

*数据截至 2026-12-11，PR 部分因当日无更新而省略。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

# Kimi Code CLI 社区动态日报
**日期：2026-12-11 | 数据来源：github.com/MoonshotAI/kimi-cli**

---

## 1. 今日速览

今日 Kimi Code CLI 仓库整体活动较为平静：无新版本发布，无新增或更新的 Issue，仅有一条历史 PR（#1669）发生状态变更。该 PR 专注于改善 Web UI 的 WebSocket 重连体验，今日被关闭（CLOSED），值得关注其后续是否被合并或转入其他分支处理。

---

## 2. 版本发布

过去 24 小时无新版本发布，本期省略。

---

## 3. 社区热点 Issues

过去 24 小时内无 Issue 更新，暂无可报道内容。

> 💡 提示：Issue 动态为零可能意味着社区处于稳定期，或讨论转移至其他渠道（如官方 Discord/论坛）。

---

## 4. 重要 PR 进展

| PR | 状态 | 说明 |
|---|---|---|
| [#1669 fix(web): Improve WebSocket reconnection experience in Web UI](https://github.com/MoonshotAI/kimi-cli/pull/1669) | CLOSED | 改进 Web UI 中 WebSocket 断线重连体验，由 @zgat 于 2026-03-31 提出，今日关闭。注意该 PR 创建于 9 个多月前，生命周期较长，最终被关闭（而非合并）可能意味着修复方案被重构替代或需要重新提交。建议关注后续是否出现替代 PR。 |

---

## 5. 功能需求趋势

今日数据（0 条 Issue 更新）不足以提炼有效趋势。从唯一可参考的 PR #1669 可间接看出：**Web UI 的连接稳定性（WebSocket 重连机制）** 是社区此前关注过的方向。

---

## 6. 开发者关注点

今日信号有限，仅可确认一点：

- **Web UI 网络稳定性**：WebSocket 断线重连体验曾被社区/贡献者明确提出并尝试修复（[PR #1669](https://github.com/MoonshotAI/kimi-cli/pull/1669)），说明使用 Web UI 的开发者在弱网或长时间会话场景下可能遇到连接中断问题。

---

*本日报基于过去 24 小时 GitHub 数据自动汇总，数据量较少时分析深度有限，请以仓库实际动态为准。*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-11

## 📌 今日速览

今日无新版本发布，但社区活动异常活跃：**`opencode-ai` Rust 端口进入密集落地期**，`@rekram1-node` 一天内提交并合入了十余个 `ai-rs` 模块 PR（Responses API、图像/视频生成、语音、Gemini/Vertex、路由器等），Rust SDK 接近全功能对齐。同时，一批高质量 bug 报告聚焦 **服务端健壮性**（网络接口枚举崩溃、文件监听失控、PTY 孤儿进程），多当天开当天修，社区响应效率高。

---

## 🐛 社区热点 Issues

**1. [#53914] ACP 在后续执行周期完成前提前结束已注册命令的流式输出**（13 评论 / 👍4）
ACP 集成的核心问题：Zed 等 ACP 客户端调用长时命令时，OpenCode 过早返回 `session/prompt`，导致客户端丢失后续执行周期。已复现，是 IDE 集成链路上的高优先级问题。
https://github.com/anomalyco/opencode/issues/53914

**2. [#60839] TUI 在系统休眠唤醒后回到启动页**（8 评论 / 👍9）
长时无人值守任务看起来“丢了”（实际 session 仍在运行），影响批量自动化工作流。👍9 反映共鸣度高。
https://github.com/anomalyco/opencode/issues/60839

**3. [#69691] pty：服务重启后孤儿 opencode-pty 守护进程永久 100% CPU**（8 评论）
作者当天更新了修正诊断：真正卡死的是 fork 后卡在 glibc `reclaim_stacks` 的终端子进程，而非守护进程主循环——高质量排障过程值得维护者关注。
https://github.com/anomalyco/opencode/issues/69691

**4. [#48991] [FEATURE] 瞬时错误与超时时的可配置模型降级（fallback）**（8 评论 / 👍4）
继承自 #7602 与被清理的 PR #20105，是长期呼声很高的稳定性需求。
https://github.com/anomalyco/opencode/issues/48991

**5. [#65790] Desktop 2.4.0 后 Google Cloud 登录被拒、Chrome 导入失败（macOS）**（8 评论）
升级即坏的用户体验类阻塞问题，无 workaround，影响计费/认证流程。
https://github.com/anomalyco/opencode/issues/65790

**6. [#58354] shell 输出含 NUL 字节导致会话被 400 错误“砖死”**（7 评论）
OpenAI 兼容 provider 拒绝 NUL 字节，一个含二进制输出的 shell 命令就能让会话无法恢复。
https://github.com/anomalyco/opencode/issues/58354

**7. [#69962] glibc/Android (Termux) 下 `/api/info` 因 `os.networkInterfaces()` 抛错返回 500**（3 评论）
当天报告当天已有两个修复 PR（#69963、#69965）竞争关闭——社区修复速度的典型案例。
https://github.com/anomalyco/opencode/issues/69962

**8. [#69912] 插件导入缺失时递归监听整个 HOME 目录**（2 评论）
一个不存在的 import 路径就能触发对家目录的无忽略规则全量监听，I/O 灾难级。配套发现 **[#69909] `OPENCODE_EXPERIMENTAL_DISABLE_FILEWATCHER` 被忽略**——文件监听子系统一天内暴露两个问题。
https://github.com/anomalyco/opencode/issues/69912 · https://github.com/anomalyco/opencode/issues/69909

**9. [#67270] 后台 compaction 对单并发本地 LLM 端点引发 429 重试风暴**（3 评论）
v2.3.1 后台 compaction 默认化后，对拒绝而非排队（429）的本地端点造成并发冲击，本地部署用户痛点。
https://github.com/anomalyco/opencode/issues/67270

**10. [#69853] 跨会话队列消息静默丢失，且队列不随服务重启持久化**（3 评论）
多 session + 后台子代理重度用户的可靠性问题，修复需要队列落盘机制。
https://github.com/anomalyco/opencode/issues/69853

---

## 🔧 重要 PR 进展

| PR | 内容 |
|---|---|
| [#69957](https://github.com/anomalyco/opencode/pull/69957) | **ai-rs：OpenAI Responses API（HTTP+WebSocket）+ compaction + 内置模型目录** — Rust 端口核心拼图 |
| [#69947](https://github.com/anomalyco/opencode/pull/69947) | ai-rs：图像/视频生成（内联、流式与队列任务），已合入 |
| [#69945](https://github.com/anomalyco/opencode/pull/69945) | ai-rs：Gemini GenerateContent / Interactions / Vertex AI 全量对齐，已合入 |
| [#69946](https://github.com/anomalyco/opencode/pull/69946) | ai-rs：路由器 + OpenAI 兼容 provider 集群（Tier 1），已合入 |
| [#69939](https://github.com/anomalyco/opencode/pull/69939) | ai-rs：语音合成与转录（流式音频、时间戳、说话人分离），已合入 |
| [#69961](https://github.com/anomalyco/opencode/pull/69961) | ai-rs：边界解析重构、显式状态机 + `divan` 基准测试，性能基建，已合入 |
| [#69965](https://github.com/anomalyco/opencode/pull/69965) / [#69963](https://github.com/anomalyco/opencode/pull/69963) | 修复 #69962：网络接口枚举失败时回退 loopback，修复速度极快 |
| [#69968](https://github.com/anomalyco/opencode/pull/69968) | cli-rs：脚本插件支持 TypeScript（psychoscript 0.6.0 类型擦除补偿） |
| [#69960](https://github.com/anomalyco/opencode/pull/69960) | cli-rs：统一子代理选择器与子会话 UI 改造，TUI 多会话体验升级 |
| [#69949](https://github.com/anomalyco/opencode/pull/69949) | core：Code Mode 新增 `wait` 工具，支持后台任务等待 |

另有值得注意的：[#69723](https://github.com/anomalyco/opencode/pull/69723)（ACP 后台 shell 保持 tool call 进行中直到通知到达，回应 #67491）、[#69951](https://github.com/anomalyco/opencode/pull/69951)（一次性读取改用 catalog readiness，关闭 3 个 issue）、[#69601](https://github.com/anomalyco/opencode/pull/69601)（TUI 退出跳过 fs watcher 同步关闭，修复 macOS Ctrl+C 退出迟缓）。

---

## 📈 功能需求趋势

1. **Rust 重写 / 性能**：`ai-rs`、`cli-rs` 系列占今日 PR 的绝大多数，Rust 端口是项目最大主线，性能与启动速度是核心驱动。
2. **后台任务与多会话**：后台 shell 生命周期通知（#67491）、侧栏显示后台运行中 session（#69129）、跨会话消息队列可靠性（#69853）、`wait` 工具（#69949）——异步/并行 Agent 工作流是最大需求簇。
3. **ACP/IDE 集成深度**：#53914、#67491、#69723 表明 ACP 流式语义（何时算“完成”）是集成方最关心的正确性问题。
4. **本地 LLM 体验**：Ollama 会话恢复 ModelUnavailable（#62711）、本地 compaction 429 风暴（#67270）、compaction 失败中断整轮（#62778）——本地推理用户是一大活跃群体。
5. **稳定与降级机制**：模型 fallback（#48991）、Python 客户端 SDK（#54300）等 API 生态需求持续。

---

## ⚠️ 开发者关注点（痛点汇总）

- **错误处理粗糙**：多个 issue 本质都是“未捕获的异常/边界条件”（NUL 字节、networkInterfaces、网络文件系统上 SQLite 并发损坏 #56282），健壮性是当前最集中的抱怨。
- **Desktop 打包与平台兼容**：Windows Smart App Control 阻止未签名旧卸载器导致更新挂死（#69610）、macOS Google 登录（#65790）、Ctrl+N/P 键绑定不一致（#69874）、侧栏滚动位置丢失（#69923）。
- **语义细节影响模型行为**：webfetch Markdown 给版本号/IP 加反斜杠（#69885）会导致模型复制错误值进命令；edit 失败时应报“文件已变更”而非泛泛的 oldString 不匹配（#69959）。
- **生命周期/状态机正确性**：休眠唤醒丢会话（#60839）、队列不持久化（#69853）、Plan 模式被模型无视（#69966）——长时运行场景的状态管理普遍薄弱。

**总体判断**：项目处于 Rust 重写的攻坚期，功能产出速度惊人（单日合入 6+ 个 ai-rs PR），但 TS 侧的稳定性欠账（尤其 Desktop 与长生命周期场景）在持续累积，值得关注两者的节奏平衡。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 — 2026-12-11

## 一、今日速览

Qwen Code 今日发布 **v0.29.9**（CLI、Desktop、SDK TypeScript 0.1.50 三线同步），核心改进集中在 Web Shell 磁盘空间监控与 Session recency 排序。社区侧最活跃的动向是：1.0 Preview loop kernel 持续向 main 落地（#17045），以及 Managed Agent 性能优化系列讨论（#19732–#19734）。此外新增了一个 P1 级严重 bug：http-bridge 隔离无排空截止时间导致会话永久阻塞（#19919）。

---

## 二、版本发布

**v0.29.9**（[CLI](https://github.com/QwenLM/qwen-code/releases) | [Desktop](https://github.com/QwenLM/qwen-code/releases) | SDK TypeScript v0.1.50，捆绑 CLI 0.29.9）

- **Web Shell 磁盘空间告警**：每 30 秒检查 daemon 数据目录、本地工作区和临时目录，磁盘不足时发出警告（[#19842](https://github.com/QwenLM/qwen-code/pull/19842)）
- **Session recencyAt 排序**：会话获得服务端拥有的最近活动排序
- **Desktop 修复**：managed-agent 中 Hosted Hook 输入超过 60 KiB 时在 8 MiB 预算内分块处理（[#19393](https://github.com/QwenLM/qwen-code/pull/19393)）

---

## 三、社区热点 Issues

1. **[#19919](https://github.com/QwenLM/qwen-code/issues/19919) [P1/OPEN]** — http-bridge restore-settlement 隔离无排空截止时间，导致新会话 create/load/resume 永久阻塞，只能重启 daemon。今日新报告，对应修复 PR #19967 已提交，反应迅速。

2. **[#19734](https://github.com/QwenLM/qwen-code/issues/19734) / [#19733](https://github.com/QwenLM/qwen-code/issues/19733) [P2/OPEN]** — Managed Agent 性能双子提案：高密度流式输出下主线程饱和，以及 MySQL/Java 消耗驻留 Hosted Turn 的大部分 CPU。这是当前最系统的性能攻坚讨论。

3. **[#17045](https://github.com/QwenLM/qwen-code/issues/17045) [P1/OPEN]** — 1.0 Preview 事件驱动 loop kernel 分片落地 main 的跟踪 issue，roadmap 级核心工作，持续吸引讨论（28 条评论）。

4. **[#19694](https://github.com/QwenLM/qwen-code/issues/19694) [P1/OPEN]** — Web UI 图片附件在 `wireApi:"responses"` 下被发送为内部 `{type:"image"}` 部分，导致 400 死循环、会话只能 `/clear`。影响 Web Shell 实际用户。

5. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724) [OPEN]** — Managed Agent gate CI 失败长期未解决（657 条评论，10 月至今），是社区最大的持续痛点，被标记 autofix/skip。

6. **[#19936](https://github.com/QwenLM/qwen-code/issues/19936) [P2/CLOSED]** — Web Shell 会话切换在 90 秒宽限期后丢弃 pending LoopWakeup。今日报告今日修复关闭，体现快速响应。

7. **[#19380](https://github.com/QwenLM/qwen-code/issues/19380) [P2/OPEN]** — 跨客户端 workspace slug 不一致：VSCode 扩展创建的会话在 Desktop 中不可见（0.29.1 vs 0.29.5），典型的多客户端协同问题。

8. **[#18603](https://github.com/QwenLM/qwen-code/issues/18603) [P1/OPEN]** — ECS runner hz7–hz11 缺少 docker-cleanup 服务，失败运行泄漏容器直至根磁盘填满（hz9 曾达 100%）。CI 基础设施稳定性问题。

9. **[#13617](https://github.com/QwenLM/qwen-code/issues/13617) [P2/OPEN]** — Session handover 命令：在不同 actor 之间转移会话所有权，多用户协作场景的核心能力。

10. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476) [P1/OPEN]** — 将 `qwen serve` 拆分到独立包 `@qwen-code/serve`（当前依赖 197 个 CLI 包内模块），架构解耦的重要一步。

---

## 四、重要 PR 进展

1. **[#19967](https://github.com/QwenLM/qwen-code/pull/19967)** — 修复 #19919：为 http-bridge ACP 通道加上有界排空截止时间，并在 daemon 健康状态、Web Shell 状态刷新、SDK 中暴露隔离信息。
2. **[#19959](https://github.com/QwenLM/qwen-code/pull/19959)** — Managed Agent 性能：持续流式文本/推理输出时节流后台消息物化（默认 2 秒延迟），直接回应 #19734。
3. **[#19848](https://github.com/QwenLM/qwen-code/pull/19848)** — daemon 后台日常存储清理 + LRU 空闲会话驱逐，改善长期运行 daemon 的资源管理。
4. **[#19955](https://github.com/QwenLM/qwen-code/pull/19955)** — Hooks 体系增强：按 hook 持久化禁用、执行容错、静态健康诊断，坏 hook 不再拖慢每个 turn。
5. **[#19801](https://github.com/QwenLM/qwen-code/pull/19801)** — Web Shell 设置重构：模型默认值与 providers 合并为单一列表，按 endpoint host 分组。
6. **[#19734 系列对应 #19934](https://github.com/QwenLM/qwen-code/pull/19934)** — Web Shell 性能：消除多 workspace 初始会话目录请求风暴，加无障碍加载骨架屏，升级移动端触控导航。
7. **[#19973](https://github.com/QwenLM/qwen-code/pull/19973)** — 修复 #17740：post-merge CI 并发组改按 commit SHA 键控，避免回归见证被取消丢失。
8. **[#19757](https://github.com/QwenLM/qwen-code/pull/19757)** — `qwen serve` 端口被存活 daemon 占用时快速失败，并给出 PID 与启动时间。
9. **[#19796](https://github.com/QwenLM/qwen-code/pull/19796)** — Web Shell 对话时间线章节：自动分段、服务端章节目录、惰性章节命名。
10. **[#19267](https://github.com/QwenLM/qwen-code/pull/19267)** — Windows 上使用非 detached monitor 进程，保留 Linux/macOS 的进程组行为，修复 Windows 下 monitor 输出丢失。

---

## 五、功能需求趋势

- **Managed Agent / 云端性能**：P2 级提案密集出现（#19732–#19734、#19959、#19578 OTel Phase 2），托管场景的吞吐与可观测性是当前投入最重的方向。
- **会话管理与多客户端一致性**：跨客户端 slug 一致性（#19380）、Session handover（#13617）、子会话 sourceType 持久化（#19658）、LoopWakeup 保留（#19936）。
- **Web Shell 体验**：移动端 UX（#19843、#19934）、设置搜索与 override 管理（#19879）、时间线章节（#19796）——UI/UX 迭代非常活跃。
- **架构解耦与 1.x 准备**：serve 独立成包（#19476）、loop kernel 落地（#17045）、设置层独立 stderr 写入器（#19970）。
- **Provider 生态**：OCI Generative AI preset 提案（#16332）、Sofya web search 服务接入（#19898）。

---

## 六、开发者关注点

- **CI 稳定性是最大痛点**：#14724（657 评论）等 CI 失败 issue 长期未闭环；同时存在 runner 磁盘泄漏（#18603）、并发组误取消（#17740）、CodeQL 夜扫未完成（#18408）、发布失败 issue 不会自动关闭（#19475）等多层 CI/CD 基础设施问题。
- **Daemon 生命周期健壮性**：自更新后版本不一致（#19919 报告 0.29.9/0.29.8 不匹配）、隔离阻塞、资源累积——长期运行的本地 daemon 需要更多治理机制（清理、驱逐、健康暴露）。
- **Web Shell 流式协议兼容**：`wireApi:"responses"` 下图片附件协议 bug（#19694）提示 Web UI 与底层 wire 协议的兼容矩阵需加强覆盖。
- **Windows 平台支持仍需打磨**：Intel x64 Desktop 启动崩溃（#16683）、monitor 进程行为差异（#19267）。
- **跨端一致性**：VSCode 扩展与 Desktop 的会话存储不一致（#19380）表明多客户端共享底层协议的收敛尚未完成。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*