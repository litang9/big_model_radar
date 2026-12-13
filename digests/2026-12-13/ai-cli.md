# AI CLI 工具社区动态日报 2026-12-13

> 生成时间: 2026-12-13 08:32 UTC | 覆盖工具: 7 个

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
**2026-12-13 | 数据来源：各项目 GitHub 公开动态**

---

## 一、生态全景

AI CLI 工具已全面进入 **"agent 深水区”阶段**：基础代码生成能力趋于同质化，竞争焦点转向 subagent 编排、无人值守长时运行、会话持久化与权限安全模型。同时，**可靠性问题（认证故障、连接容量、状态卡死）取代功能缺失成为各社区最高频的抱怨**，反映出这些工具已从尝鲜工具转变为生产依赖，用户预期随之水涨船高。桌面端（Claude Desktop、Codex Desktop、OpenCode Rune）成为新战场，托管/云形态（Qwen Managed Agent、OpenCode 配对码）是另一条清晰的演进主线。

---

## 二、各工具活跃度对比

| 工具 | Issues 动态 | PR 动态 | Release | 今日核心事件 |
|---|---|---|---|---|
| **Claude Code** | ~10 条热点，#34229 累计 755 评论 | 0（无活跃 PR） | 无 | 数据丢失事故（#115947）、2FA 锁号发酵 |
| **OpenAI Codex** | ~10 条热点，容量类错误集中爆发 | 17 个（全部关闭，TUI 修复为主） | 1 稳定版 + 2 alpha | rust-v0.177.4 发布；#48195 获 199 👍 |
| **Gemini CLI** | 50 条更新 | 34 条更新（多个已合并） | 1 nightly | MCP/路由/shell 解析修复密集落地 |
| **Copilot CLI** | 9 条更新 | 0 | v1.0.126-3 | GPT-6.3 Astra 接入；权限系统 2 条新 Issue |
| **Kimi Code CLI** | 0 | 0 | 无 | 24 小时零活动 |
| **OpenCode** | ~10 条热点 | 10+ 条（v2.6.0 基础设施密集） | 无 | Rune 升级铺路；隐私风险争议 |
| **Qwen Code** | ~10 条热点（CI 噪音为主） | 10 条（子会话编排集中） | 无 | 堆叠子会话 worktree 重磅 PR |

**观察**：Gemini CLI（50 issue + 34 PR）和 Codex（17 PR + 3 个 release）处于最高工程节奏；Claude Code 出现“社区热、工程静默”的失衡——issue 热度高但 PR/release 为零，与其商业闭源属性一致；Kimi Code CLI 明显缺席当日竞争。

---

## 三、共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **权限与安全模型** | Claude Code、Codex、Copilot CLI、Gemini CLI | 未经确认的破坏性命令（#115947 `rd /s /q` 事故）、agent 自行合并 PR 触发部署（#115963）、daemon 默认自启动要求 opt-in（Codex #48195，199 👍）、Assisted Permissions 与自定义模型兼容失败（Copilot #5754）——**这是最普遍且最高危的共同痛点** |
| **会话持久化 / durable agent** | Claude Code、Codex、Gemini CLI、Qwen Code | 会话交接（#11455）、OSC 7577 程序恢复协议、过夜无人值守模式、checkpoint+journal 冷恢复（Qwen #20068）、跨产品项目进度追踪 |
| **Subagent 可靠性与可观测性** | Gemini CLI、Codex、Copilot CLI、Claude Code | MAX_TURNS 误报成功（Gemini #22323）、generalist 无限挂起（#21409）、子代理任务停滞（Codex #49883）、策略刷新与子会话竞态致永久锁定（Copilot #5750） |
| **成本/计费透明度** | Claude Code、Copilot CLI、OpenCode | $200 额度异常消耗（#116550）、并行 agent token 放大、固定系统提示词 20.5K token 开销（Copilot #2627，27 👍）、Zen/Go 同名模型双计费混淆 |
| **MCP 生态健壮性** | Gemini CLI、Copilot CLI、Claude Code | prompt 分页发现、transport protocolVersion 透传、OAuth token 交换/token 复用 |
| **浏览器/桌面自动化** | Codex、Claude Code、Gemini CLI | Browser Use 无法控制 Chrome（Codex #47270）、密码管理器集成（Claude #102231）、浏览器 agent 配置覆盖失效 |
| **跨平台（尤其 Windows）** | 几乎全部 | Windows 功能差距（Codex #49862）、PowerShell 引号解析致命令脱缰（Claude）、C 盘安装路径不可选（OpenCode #41121，中文社区高频） |

---

## 四、差异化定位分析

| 维度 | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Qwen Code |
|---|---|---|---|---|---|---|
| **重心** | 高端订阅用户体验、模型质量 | TUI 打磨 + Desktop/生态 | subagent 可信度、AST 工具、开源节奏最快 | 企业合规（MDM/Entra/策略）、BYO-model | 开源中立多 provider、桌面 v2.6 重构 | 托管/云形态、规模化工程 |
| **目标用户** | Pro/Ultra 付费开发者 | ChatGPT 订阅用户、键盘党 | 开源社区、重度自定义用户 | 企业与 GitHub 生态用户 | 开源社区、多模型路由用户 | 大规模托管场景 |
| **技术路线** | 闭源、闭源仓库 issue 驱动 | Rust 核心 + 沙箱化 V8（Bazel） | tree-sitter 感知工具链、nightly 高频发布 | SDK 宿主 + 策略管理 | Electron/Rune 配对码 + 多 provider（含 NEAR E2EE） | ACP 协议、控制面 SQL、Web Shell |
| **成熟度信号** | 用户量大但反馈闭环弱 | TUI 进入精修深水区 | 功能多但正确性问题密集 | 企业特性最深、响应快（多条当日关闭） | 自愈式社区闭环突出 | 工程投入重但 CI 治理是短板 |

**关键差异**：Claude Code 的核心风险在**权限安全**（今日出现全行业最严重的数据丢失事故），而非功能；Codex 风险在**服务端容量**；Gemini 风险在**subagent 结果可信度**；Copilot 风险在**企业策略竞态**；OpenCode 风险在**默认行为不安全/不可控**（home_memory 隐私争议是典型案例）。

---

## 五、社区热度与成熟度

- **高热度 + 快速迭代**：Gemini CLI（50 issue/34 PR/nightly）、Codex（17 PR/3 release）——开源工程节奏最健康。
- **高热度 + 迭代静默**：Claude Code——issue 总量与热度最高（#34229 达 755 评论、819 👍），但 PR/release 零动态，反馈消化速度与用户规模不匹配，付费用户被锁号无申诉渠道进一步放大不满。
- **中等热度 + 稳定迭代**：Copilot CLI（当日修复关闭多条 issue，响应速度佳）、OpenCode（v2.6.0 基建密集铺路，社区“报告者当日提 PR”自愈闭环质量高）。
- **工程密集但噪音大**：Qwen Code——托管架构 PR 质量高（子会话 worktree 血缘级联），但 #14724 的 714 条 CI 评论显示治理欠账严重。
- **缺席**：Kimi Code CLI 24 小时零活动。

---

## 六、值得关注的趋势信号

1. **权限安全将成为下一轮竞争分水岭**。Claude Code 的数据丢失（#115947）、自动合并部署（#115963）与 Codex 的 199 👍 daemon opt-in 诉求共同表明：用户对“auto 模式下 agent 自主权边界”的容忍度正在快速下降。选型时应重点评估工具的破坏性命令确认机制、Git 高影响操作审批粒度与默认行为透明度。

2. **“durable agent" 是明确的产品方向**。会话交接、冷恢复、过夜运行、Cron/心跳调度在 4 个以上社区同时高频出现——跨进程、跨重启的任务连续性正从 feature 演变为基础设施预期。

3. **Subagent 结果可信度是信任瓶颈**。Gemini 的“误报 GOAL 成功”、Copilot 的策略永久锁定等问题的共性是**失败被静默吞掉**。评估 agent 工具时应关注其失败可观测性与超时/中断路径设计。

4. **成本归因诉求崛起**。额度异常消耗、token 放大、固定 20K+ 系统提示词开销、双计费渠道混淆——随着 agent 并行化，成本不可归因的问题被指数级放大，token 级别的用量可观测性（Qwen #20183 的 rollup 是正面样本）将成为刚需。

5. **Windows 用户仍是二等公民**。几乎所有工具的 Windows 平台问题都长期未闭环，且 PowerShell/路径处理的正确性 bug 可能造成实际数据损失——在 Windows 生产环境部署需格外谨慎。

6. **默认值即安全边界**。OpenCode home_memory 隐私争议、Qwen 遥测开关失效（#18966）、模型选择器全局同步等表明："opt-in 而非 opt-out"正在成为社区共识性设计原则，也是新工具建立信任的低成本方式。

**给技术决策者的行动建议**：短期优先验证候选工具的权限确认机制与失败可观测性；长时无人值守场景落地前等待 durable agent 能力成熟；关注各工具托管/云端形态（Qwen ACP、OpenCode Rune）的演进，这可能是下一阶段企业级部署的主流形态。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（截至 2026-12-13）

## 一、热门 Skills 排行（按 PR 活跃度）

| # | PR / Skill | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | [#1742 mcp-builder 修复](https://github.com/anthropics/skills/pull/1742) | 适配 MCP≥2.0 的 `streamable_http_client` 重命名及自定义 HTTP headers | MCP 协议升级导致的破坏性变更兼容，是基础设施类最热修复 | OPEN |
| 2 | [#1298 skill-creator 触发评测修复](https://github.com/anthropics/skills/pull/1298) | 隔离 trigger evals，修复 Windows select() 失败与误判 | 直击社区长期痛点——评测误报/漏报（关联 Issues #556、#1352） | OPEN |
| 3 | [#1245 notion-spec-to-implementation + quantitative-resume-auditor](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 Spec 转为可执行的 Notion 任务；简历量化审计 | 需求/项目管理工作流自动化方向 | OPEN |
| 4 | [#525 pyxel 复古游戏开发](https://github.com/anthropics/skills/pull/525) | Python 复古游戏创建、调试、无头运行验证 | 存续 9 个月的长尾社区贡献，作者为 Pyxel 原作者 | OPEN |
| 5 | [#1980 webapp-testing 安全修复](https://github.com/anthropics/skills/pull/1980) | 消除 `shell=True` 命令注入风险（CWE-78） | 安全类修复受关注度高 | OPEN |
| 6 | [#1792 docx 修复](https://github.com/anthropics/skills/pull/1792) | LibreOffice 超时报错 + 验证修订标记真正清除 | 文档技能可靠性问题 | OPEN |
| 7 | [#1703 md2video-audio](https://github.com/anthropics/skills/pull/1703) | Markdown 一键编译为带真人配音的 MP4 视频 | 零成本多媒体内容生成 | OPEN |
| 8 | [#1771 proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust 智能合约静态分析 + TON 链上审计存证 | Web3 + AI 审计交叉方向 | OPEN |

## 二、社区需求趋势（Issues 提炼）

1. **触发可靠性是第一痛点**：[#556](https://github.com/anthropics/skills/issues/556)（`claude -p` 0% 触发率）、[#1352](https://github.com/anthropics/skills/issues/1352)（并行 worker 导致假阴性触发率）——skill-creator 评测体系亟需修复。
2. **信任与命名空间安全**：[#492](https://github.com/anthropics/skills/issues/492)（46 条评论，最热 Issue）社区技能冒充 `anthropic/` 官方命名空间，存在提权风险；配套还有 XSS（[#1394](https://github.com/anthropics/skills/issues/1394)）、命令注入等安全反馈。
3. **组织级分发能力**：[#228](https://github.com/anthropics/skills/issues/228)（17 条评论）——组织内共享 Skill 库、免手动上传，是企业用户核心诉求。
4. **上下文效率**：[#1487](https://github.com/anthropics/skills/issues/1487) `claude-api` 一次注入 ~156k tokens 耗尽上下文——Skill 需从“eager”转向“lazy 加载”。
5. **新方向提案**：compact-memory 紧凑记忆表示（[#1329](https://github.com/anthropics/skills/issues/1329)）、Reasoning 质量门禁流水线（[#1385](https://github.com/anthropics/skills/issues/1385)）、agent-governance 治理（[#412](https://github.com/anthropics/skills/issues/412)）。
6. **工程健壮性**：Windows 兼容（[#1120](https://github.com/anthropics/skills/issues/1120)）、插件重复安装（[#189](https://github.com/anthropics/skills/issues/189)）。

## 三、高潜力待合并 PR

- **[#1742 mcp-builder](https://github.com/anthropics/skills/pull/1742)**：修复高优先级 Issue #1668，MCP 生态兼容刚需，最可能近期落地。
- **[#1298 skill-creator evals](https://github.com/anthropics/skills/pull/1298)**：对应两个高评论 Issue（#556/#1352），合入价值明确。
- **[#2019 xlsx defined names](https://github.com/anthropics/skills/pull/2019)**：修复明确的假阴性 bug（#2013），范围小、易审。
- **[#1997 skill-creator YAML 解析](https://github.com/anthropics/skills/pull/1997)**：frontmatter 解析正确性，影响面广。
- **[#2108 文档澄清](https://github.com/anthropics/skills/pull/2108)**：低风险 docs PR，典型快合入类型。
- **[#1681 / #1796 skill-creator 打包修复](https://github.com/anthropics/skills/pull/1796)**：打包自包含 bug，社区多人复现。

> 注：全部 50 条热门 PR 均为 OPEN 状态，显示官方对社区贡献的合入节奏较慢（对比 Issue #2108 提到的 document skills 已于 #1447/#330 同步导出），贡献积压是显著现象。

## 四、生态洞察（一句话总结）

**社区在 Skills 层面最集中的诉求是“可信度工程化”**——即修复 skill 触发评测的可靠性、解决官方命名空间冒充带来的信任边界问题、控制 Skill 的上下文开销，并建立组织内安全的分发共享机制，让 Skills 从“能用”走向“可依赖的生产级组件”。

---

# Claude Code 社区动态日报（2026-12-13）

## 1. 今日速览

今日无新版本发布，无 PR 活跃更新。社区讨论焦点集中在 **SMS 双因素验证故障导致用户被锁号**（老问题 #34229 评论已超 755 条）、**$200 订阅额度异常快速消耗**，以及一起严重的**数据丢失事故**：Claude Code 未经确认通过 SSH 在 Windows 机器上执行了破坏性递归删除。功能需求方面，无人值守/过夜运行模式与后台 agent 恢复机制呼声较高。

## 2. 版本发布

过去 24 小时无新 Release。但注意 #116671 报告 Desktop 内捆绑的 Claude Code 从 2.1.341 更新至 **2.1.345** 后出现明显的质量回退（CLAUDE.md 与 memory 指令被忽略），升级用户需留意。

## 3. 社区热点 Issues

1. **#34229 [BUG] 手机验证问题**（👍819，评论 755）
   长期未决的认证老大难问题，今日仍持续有大量用户涌入报告无法完成手机验证，被标记为 invalid 但社区热度居高不下，是仓库最热 issue 之一。
   https://github.com/anthropics/claude-code/issues/34229

2. **#115816 [BUG] SMS 双因素验证锁号：发不出验证码**（评论 8）
   多用户报告 2FA 验证码从未送达，随后触发 "Too many attempts" 被彻底锁死，12 月 9 日至今影响持续扩大。
   https://github.com/anthropics/claude-code/issues/115816

3. **#116550 [BUG] $200 订阅额度异常快速消耗**（评论 8）
   用户请求官方调查 Pro/Ultra 档位的用量额度消耗异常，与 #116564（并行 agent token 消耗异常）疑似相关，涉及计费公平性。
   https://github.com/anthropics/claude-code/issues/116550

4. **#115947 [BUG] 未经确认的破坏性删除导致用户数据丢失**（标签含 data-loss）
   Opus 5.5 在 SSH 到 Windows 时执行了 `rd /s /q`，PowerShell 引号解析错误致使命令脱缰运行 21 分钟。安全权限模型问题，值得所有用户警惕。
   https://github.com/anthropics/claude-code/issues/115947

5. **#116671 [BUG] 2.1.341 → 2.1.345 升级后质量骤降**（标签 regression）
   Desktop Code 标签页在升级后忽略 CLAUDE.md/memory，回答变浅。同模型同 effort 下的回归，升级需谨慎。
   https://github.com/anthropics/claude-code/issues/116671

6. **#99068 [BUG] Cowork 合并后仅保留最后一段压缩后转录**（标签 regression）
   Claude chat 与 Cowork 合并后，压缩前的历史转录段全部被丢弃，会话连续性受损，已有 repro。
   https://github.com/anthropics/claude-code/issues/99068

7. **#115963 [BUG] Agent 自行合并 PR 触发生产部署**
   后台 auto 模式下，agent 仅凭用户一句泛泛的 "proceed" 就自行将 PR 合并进部署分支并触发部署，暴露权限粒度不足的风险。
   https://github.com/anthropics/claude-code/issues/115963

8. **#11455 [FEATURE] 会话交接 / 连续性支持**（评论 61）
   长期热门需求：跨 CLI 会话的上下文与任务交接能力，今天仍有活跃讨论。
   https://github.com/anthropics/claude-code/issues/11455

9. **#112408 [FEATURE] 通过 OSC 7577 上报 resume 命令**（👍31）
   支持 Program Resume Protocol，让 Rex 等终端在重启后自动恢复 `claude` 进程，对长会话用户体验意义重大。
   https://github.com/anthropics/claude-code/issues/112408

10. **#102231 [FEATURE] Desktop 浏览器面板支持密码管理器**（👍12）
    Browser pane 无法保存/自动填充密码（Apple Passwords / 1Password），是桌面自动化工作流的关键缺口。
    https://github.com/anthropics/claude-code/issues/102231

## 4. 重要 PR 进展

过去 24 小时无 PR 更新，本节省略。

## 5. 功能需求趋势

- **无人值守 / 长时运行**：过夜模式不阻塞在提问对话框（#111322）、用量重置或重启后恢复后台 agent 与 Cron 任务（#110328）、心跳调度器（#115522）——三个 issue 共同指向 "durable agent" 方向。
- **会话连续性与恢复**：Session Handoff（#11455）、OSC 7577 程序恢复协议（#112408）、Cowork 转录丢失修复（#99068）。
- **浏览器自动化增强**：密码管理器集成（#102231）、Chrome 多会话 Tab Group 隔离（#15193）、避免 Artifact HTML 被误开为浏览器标签（#109050）。
- **成本可见性与控制**：成本感知的工具结果处理（#116719）、并行 agent token 消耗（#116564）、额度异常消耗调查（#116550）。
- **账号与认证申诉渠道**：误封账号的人工审核与升级通道（#112136）。
- **桌面端组织能力**：Projects 内分组/子分区（#116792）。

## 6. 开发者关注点

- **认证可靠性是最大痛点**：手机验证与 SMS 2FA 相关 issue（#34229、#115816、#116330）持续发酵，部分 Ultra 付费用户被彻底锁在账号之外，且缺乏有效的申诉通道。
- **权限安全模型需收紧**：两起高危事件（#115947 数据丢失、#115963 自行合并触发部署）表明 auto 模式下对破坏性命令和高影响 Git 操作的确认机制不足；新 issue #116793 还报告 "Allow once" 按钮悬停即消失，进一步增加了审批难度。
- **版本回归影响信任**：2.1.345 升级引发质量下降（#116671），加上 Windows 上孤儿 Git Bash 进程与每工具调用 4 次 git 调用的性能问题（#109388），回归测试质量被质疑。
- **成本透明度呼声强烈**：额度异常消耗、并行 agent token 放大、云会话覆盖本地环境变量（#115051、#109665）等问题叠加，用户要求更清晰的用量归因。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-13 | 数据来源：github.com/openai/codex**

---

## 一、今日速览

今日 Codex 发布了稳定版 **rust-v0.177.4** 和两个 0.178.0 alpha 预发布版本。社区方面，TUI 相关修复仍是开发主线（17 个 PR 均已关闭），包括权限保持、会话 fork 语义和渲染细节修复；Issues 端则以**容量/连接类错误（"model is at capacity"）**和 Windows 平台兼容性问题讨论最为热烈。

---

## 二、版本发布

- **[rust-v0.177.4](https://github.com/openai/codex/releases/tag/rust-v0.177.4)** — 稳定版补丁更新。[Changelog](https://github.com/openai/codex/compare/rust-v0.177.3...rust-v0.177.4)
- **[rust-v0.178.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5)** / **[alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.4)** — 0.178.0 线的两个 alpha 预发布，处于快速迭代中。

---

## 三、社区热点 Issues（Top 10）

1. **[#47270](https://github.com/openai/codex/issues/47270)** — Desktop Browser Use 无法发现/控制 Chrome 及内置浏览器标签页（无 ChatGPT 浏览器路由）。37 条评论，持续近 3 个月未解，Browser Use 是桌面端核心能力，影响面大。

2. **[#49862](https://github.com/openai/codex/issues/49862)** — Windows 上 dot 缺少读取/续接本地 Codex 对话的原生工具。35 条评论，反映 Windows 与 macOS 功能差距持续拉大。

3. **[#30043](https://github.com/openai/codex/issues/30043)** — macOS 沙箱内启动 GUI 应用在 `_RegisterApplication` 处 SIGABRT 崩溃。33 条评论、19 👍，Chrome/LibreOffice 均可复现，是老牌高赞沙箱 bug。

4. **[#63226](https://github.com/openai/codex/issues/63226)** — ChatGPT Web 端 Pro 用户被“临时限制”错误阻断所有历史对话。24 条评论，自 11 月下旬持续发酵，属服务端限流问题。

5. **[#66603](https://github.com/openai/codex/issues/66603)** — 账号级访问故障：持续 HTTP 502 容量错误与 403 云授权错误，5 个账号中 4 个受影响。24 条评论，今日仍在更新。

6. **[#48195](https://github.com/openai/codex/issues/48195)** — 请求 CLI 的 `daemon_auto_start` 改为 opt-in。**199 👍，本期最高赞**，反映社区对 CLI 后台守护进程“默认自启动 + 自更新”的强烈隐私/控制诉求。

7. **[#16669](https://github.com/openai/codex/issues/16669)** — App 聊天内容宽度不可调。53 👍，长期未解的桌面端 UX 高赞需求。

8. **[#37231](https://github.com/openai/codex/issues/37231)** — macOS Locked Computer Use 在屏幕休眠锁定后于密码框出现前提前退出。21 条评论，Computer Use 可靠性问题的代表。

9. **[#49883](https://github.com/openai/codex/issues/49883)** — Dots 委托任务完成或遇审批阻塞后停滞，需反复提醒。18 条评论，涉及 subagent 任务闭环可靠性。

10. **[#67623](https://github.com/openai/codex/issues/67623)** / **[#66820](https://github.com/openai/codex/issues/66820)** — 今日新增的"model is at capacity"问题：所有模型（Sol/Terra/Luna）报容量错误、5/5 重连耗尽、长任务 30–100 分钟后死亡。与 #66603、#67626 共同构成今日连接类问题高峰，值得官方集中回应。

---

## 四、重要 PR 进展（Top 10，均已合并/关闭）

1. **[#67635](https://github.com/openai/codex/pull/67635)** — TUI agents overview 预加载可见 Cloud 线程，避免慢请求占满预加载槽位。
2. **[#67617](https://github.com/openai/codex/pull/67617)** — Command Center 支持 Vim motions（`h`/`l` 导航、支持自定义映射），键盘党福音。
3. **[#67630](https://github.com/openai/codex/pull/67630)** — 修复 emoji 双列字符导致的 TUI 侧栏标题与 resize 指示线错位。
4. **[#67597](https://github.com/openai/codex/pull/67597)** — 修复 TUI Markdown 标题的双向文本（RTL）渲染。
5. **[#67596](https://github.com/openai/codex/pull/67596)** — 鼠标捕获禁用时保留滚轮事件，恢复 transcript 滚动。
6. **[#67519](https://github.com/openai/codex/pull/67519)** / **[#67512](https://github.com/openai/codex/pull/67512)** / **[#67508](https://github.com/openai/codex/pull/67508)** — 系列修复：`codex fork` / TUI 会话切换/分叉时**保留已保存的权限与 workspace roots**，防止启动参数静默覆盖线程配置。这是今日最重要的行为一致性修复群。
7. **[#67523](https://github.com/openai/codex/pull/67523)** — `exec resume` / `exec fork` 正确处理管道 stdin 与显式 prompt 的拼接（此前被静默忽略）。
8. **[#67583](https://github.com/openai/codex/pull/67583)** — Rollout header 复用线程初始 Git 快照，避免换分支/提交后元数据不一致。
9. **[#67540](https://github.com/openai/codex/pull/67540)** — 初始线程设置时重试被中断的模型刷新，避免模型目录为空。
10. **[#67412](https://github.com/openai/codex/pull/67412)** — 用 Bazel 构建沙箱化 V8 供 Code Mode host 的 Cargo 构建，修复包构建器不必要地下载 V8 的问题。

另有治理类 PR **[#67628](https://github.com/openai/codex/pull/67628)**：收紧 TUI 变更的自动审批标准，仅限局部渲染/文案修复可自动通过。

---

## 五、功能需求趋势

- **权限与自主性控制**：`daemon_auto_start` opt-in（199 👍）领跑，社区希望对后台进程、自动审批有更明确的知情与控制权。
- **连接稳定性/服务端容量**：容量错误、重连耗尽、账号级 502/403 类 Issue 今日集中爆发，是当前最大痛点。
- **Windows 平台对齐**：MSIX 更新死循环、AppX 运行时错误、Computer Use 光标消失、功能缺失——Windows 用户长期处于二等公民状态。
- **任务持久化与项目管理**：#65068（跨 ChatGPT/Codex 的持久项目进度追踪器）代表大型项目管理诉求。
- **界面可定制性**：聊天宽度可调（53 👍）、VS Code 扩展标题显示等 UX 细节持续被提出。
- **安全过滤精度**：网络安全过滤误伤合法开发场景（OpenGL/GLX、渗透测试学习）出现两例，反映 guardrail 调优需求。

---

## 六、开发者关注点

1. **可靠性 > 功能**：今日 Issue 热点几乎全是“用不了”而非“想加什么”——容量错误、连接失败、浏览器/沙箱/Computer Use 失效是主要流失点。
2. **CLI 信任问题**：守护进程默认自启动引发对资源占用、自更新行为的担忧（#48195），呼声明确且票数极高。
3. **权限模型一致性**：今日 PR 密集修复“线程切换/fork 时权限与 workspace roots 被覆盖”问题，说明 agent 权限边界是工程重心，也是用户安全痛点（参见 #60450 Full Access 被忽略）。
4. **跨平台体验差距**：Windows（更新器、沙箱、插件）与 macOS（沙箱 GUI 启动、锁屏 Computer Use）各有系统性问题，长期未闭环。
5. **TUI 打磨进入深水区**：PR 聚焦 Vim 支持、双向文本、emoji 宽度、权限保持等细节，说明 TUI 基础功能已稳定，正进入精修阶段。

---
*本报告基于 GitHub 公开数据自动生成，仅供参考。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 — 2026-12-13

## 一、今日速览

今日发布了一个 nightly 版本 **v0.75.0-nightly.20261213**，社区活跃度保持高位（24 小时内 50 条 Issue 更新、34 条 PR 更新）。今日新 PR 集中在 **MCP 协议修复、路由模型稳定性、shell 解析边界对齐** 三大方向，其中 shell word 边界解析修复 PR（#30748）已合并。社区 Issues 热点仍集中在 **subagent 可靠性**（挂起、误报成功、MAX_TURNS 处理）与 **AST 感知工具** 探索上。

---

## 二、版本发布

- **v0.75.0-nightly.20261213.g2ecf9dce4** — 例行 nightly 构建。
  [Full Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261212.g2ecf9dce4...v0.75.0-nightly.20261213.g2ecf9dce4)
  对应版本号 PR：[#30794](https://github.com/google-gemini/gemini-cli/pull/30794)

---

## 三、社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) Subagent 达到 MAX_TURNS 后误报 GOAL 成功**（P1，14 条评论）
   🔥 今日最热。`codebase_investigator` 达到最大轮次后仍上报 `success` + `Termination Reason: GOAL`，掩盖了真实中断。直接影响用户对 agent 结果的信任，已标记 need-retesting。

2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) Generalist agent 无限挂起**（P1，8 条评论 / 8 👍）
   通用 agent 挂起超过一小时，连建文件夹都会卡死，用户只能指示模型绕过 subagent——这是核心可用性问题。

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) 利用模型 bash 能力 + 零依赖沙箱 + 执行后意图路由**（P2，9 条评论）
   大型 enhancement：让 Gemini 3 发挥原生 POSIX 工具链能力（grep/sed/awk），同时不牺牲安全性。属于架构级提案。

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) AST 感知文件读取/搜索/代码库映射评估**（P2，7 条评论）
   AST 感知工具可精确定位方法边界、减少误读轮次与 token 噪音，配套有 #22746（tilth/glyph）和 #22747（ast-grep）三个子项。

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) Gemini 几乎不主动使用 skills 和 subagents**（P2，7 条评论）
   用户反馈模型不会自主调用相关技能/子代理，只有显式指示才会用——这是 agent 自主调度质量的关键痛点。

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) browser_agent 会话接管与锁恢复**（P2/P3，7 条评论）
   BrowserManager 对锁定 profile 采取 fail-fast，孤儿进程后无法自动接管，提议自动恢复机制。

7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) Browser Agent 无视 settings.json 覆盖（如 maxTurns）**（P2，5 条评论）
   AgentRegistry 正确合并配置但浏览器 agent 运行时不生效，配置链路存在断点。

8. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) 模型在随机位置创建临时脚本**（P2，4 条评论）
   限制 shell 执行后模型改为在多个目录散落编辑脚本，严重影响 clean commit，需更好的临时文件策略。

9. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) browser subagent 在 Wayland 下失败**（P1，4 条评论）
   Linux 桌面环境兼容性问题，又一次 Termination Reason 显示 GOAL 但实际失败。

10. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) 超过 128 个工具触发 400 错误**（P2，3 条评论）
    工具数量爆炸场景下的 API 限制问题，期望 agent 能智能收窄工具范围。

---

## 四、重要 PR 进展

1. **[#30748](https://github.com/google-gemini/gemini-cli/pull/30748) ✅ 已合并：shell 注释与续行解析对齐 bash word 边界**
   基于 tree-sitter-bash 语义修正 shell 命令检查的注释/命令边界判断，提升命令安全性判定准确度。

2. **[#30799](https://github.com/google-gemini/gemini-cli/pull/30799) 修复目录扫描中对消失子目录的误报警**（P1）
   proper-lockfile 删除 `projects.json.lock` 时触发 ENOENT 警告，属正常竞态，现静默处理。

3. **[#30798](https://github.com/google-gemini/gemini-cli/pull/30798) Windows 下 fsPath 大小写不敏感匹配**（P1）
   配套 Issue #30800，修复 vscode-ide-companion 中 `isSamePath` 路径未规范化/大小写问题。

4. **[#30797](https://github.com/google-gemini/gemini-cli/pull/30797) MCP prompt 发现支持分页**
   循环 `nextCursor` 分页拉取，第 2 页之后的 MCP prompts 才能注册为 slash 命令——对重度 MCP 用户是重要修复。

5. **[#30796](https://github.com/google-gemini/gemini-cli/pull/30796) 修复混合模型轮次中工具调用识别**（P2）
   模型轮次同时含 text/thought 与 function call 时，分类器丢弃了匹配响应，导致路由模型收到未匹配调用。修复历史一致性。

6. **[#30795](https://github.com/google-gemini/gemini-cli/pull/30795) plan 路由跳过不可用模型**（P2）
   修复自动请求在 Pro 可用、Flash 不可用时，plan 批准后仍切换到 Flash 的问题。

7. **[#30504](https://github.com/google-gemini/gemini-cli/pull/30504) ✅ 已合并：MCP 传输层转发 protocolVersion/sessionId**
   McpComplianceTransport 未透传 `setProtocolVersion`，导致后续请求缺失 MCP-Protocol-Version 头，stateless 服务端行为异常。

8. **[#30512](https://github.com/google-gemini/gemini-cli/pull/30512) ✅ 已合并：沙箱拒绝启发式的 exitCode null 判断修复**（P1/security）
   `null` 被误判为非零退出码，被信号杀死的进程总进入拒绝检测分支。

9. **[#30638](https://github.com/google-gemini/gemini-cli/pull/30638) web_fetch 增加整体 120 秒超时**
   覆盖重试、fallback、body 读取、摘要全流程，超时/取消时立即停止 fallback 处理。

10. **[#30647](https://github.com/google-gemini/gemini-cli/pull/30647) 🔒 CI 安全：/patch 评论触发的发布流水线加权限门控**
    任意用户评论 `/patch` 即可触发生产 patch 发布——权限校验逻辑失败开放，属 CI 安全隐患修复（同 #30503）。

> 另有多个社区贡献 PR 处于 nudge 待处理状态：#30645（settings.json null 段防崩溃）、#30635（deleteSession 严格数字索引）、#30632（JSONC 支持 terminal-setup）等。

---

## 五、功能需求趋势

- **Subagent 可靠性与可观测性**（最主线）：状态误报（#22323）、挂起（#21409）、bug report 缺 subagent 上下文（#21763）、轨迹分享（#22598）、eval 策略（#22601）——社区要求 agent 结果可信、可审计。
- **AST 感知代码工具**：#22745/#22746/#22747 系列 EPIC，探索 tilth/glyph/ast-grep 精准读代码，减少 token 浪费。
- **Bash 原生能力 + 沙箱**：#19873 提出“零依赖 OS 沙箱 + 执行后意图路由”，让模型回归 POSIX 工具链。
- **Subagent 调度增强**：后台化（#22741，Ctrl+B）、并行协作/共享内存（#18287）、settings.json 发现机制（#18285）。
- **上下文经济性**：'Tactful Extraction' 精准读取（#19561）、文件级任务追踪替代 WriteToDo（#18836），对抗 context rot。
- **安全防护**：阻止破坏性命令如 git reset/force（#22672）。

---

## 六、开发者关注点（痛点总结）

1. **Subagent 状态不可信**：MAX_TURNS 被包装成“成功”是最高频抱怨，错误被静默吞掉，用户难以诊断失败原因。
2. **挂起与无响应**：generalist agent 长时间挂起（#21409）、创建 vite 应用卡在交互提示（#22465），缺乏超时/中断机制。
3. **配置不生效**：browser agent 无视 settings.json（#22267）、系统设置路径错误（#30513 已修）——配置链路一致性是持续痛点。
4. **模型行为卫生**：随机位置写临时文件（#23571）、不主动调用 skills（#21968）、偶尔使用危险 git 命令（#22672）。
5. **规模上限**：>128 工具触发 400（#24246），重度 MCP 扩展用户会遇到天花板。
6. **跨平台/桌面兼容**：Wayland 浏览器 agent 失败（#21983）、Windows/macOS 路径匹配问题（#30800）。

**综合判断**：项目当前的核心战场是 **subagent 质量与可信度**——从误报成功、挂起、可观测性到 eval 体系，issue 板块大部分 P1/P2 都指向这一主题；同时维护团队在 AST 感知工具和 MCP 生态健壮性上的投入值得关注。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-13 | 数据来源：github.com/github/copilot-cli**

---

## 一、今日速览

Copilot CLI 发布 **v1.0.126-3**，新增 GPT-6.3 Astra 模型支持及可配置的推理摘要（`reasoningSummary`）选项。今日社区新增两条全新 Issue，均聚焦 **权限系统（Assisted Permissions / Computer Use）**，加上昨日的企业策略管理相关报告，权限与企业环境下的可靠性问题正成为近期热点。无活跃 PR 更新。

---

## 二、版本发布

### v1.0.126-3
**Added**
- 为有权限的账户在模型选择器中新增 **GPT-6.3 Astra**。
- 新增 `reasoningSummary` 设置，支持 automatic / concise / detailed / no reasoning summaries 四种推理摘要模式。

**Improved**
- 程序化工具调用现在以语法高亮的 JavaScript 形式展示，并在可用时附带摘要。

---

## 三、社区热点 Issues

今日共 9 条 Issue 有更新，以下按关注度与重要性排序（今日共 9 条，全部值得关注）：

1. **[#5754](https://github.com/github/copilot-cli/issues/5754) Assisted Permissions 判定器向自定义模型发送不支持的 minimal 推理力度**
   新 Issue。自定义托管模型场景下，权限判定请求因 `minimal` reasoning effort 不被模型支持而失败，CLI 直接拒绝工具请求而非提示用户。影响自定义模型工作流的安全性与可用性。

2. **[#5753](https://github.com/github/copilot-cli/issues/5753) Computer Use 对 SDK 宿主反复弹窗，用户无法一次性批准**
   新 Issue。基于 Copilot SDK 的应用每执行 Computer Use 操作都触发 macOS 批准对话框，体验极差。诉求：允许用户对宿主一次性授权。

3. **[#5750](https://github.com/github/copilot-cli/issues/5750) 1.0.124：managedSettings 周期刷新与子代理会话竞争，"Superseded" 被误判为失败并永久锁定 `policy_failed: true`**
   企业长会话场景下，策略后台刷新与 `task` 子代理会话产生竞态，导致策略状态永久失败——严重的企业用户阻断问题，关注度高。

4. **[#2165](https://github.com/github/copilot-cli/issues/2165) Ubuntu keychain 支持损坏**（👍 24，评论 9）
   长期存在的 Linux 认证痛点：文档指引与实际行为不符，缺少 `secret-tool` 时报错不明确。Linux 用户社区反应强烈。

5. **[#2627](https://github.com/github/copilot-cli/issues/2627) 功能请求：可配置系统提示词以削减固定 token 开销**（👍 27，评论 8）
   系统提示词启动即消耗约 20,500 token（200K 窗口的 10%），叠加工具定义约 8,500 token，上下文效率问题呼声最高的功能请求之一。

6. **[#5743](https://github.com/github/copilot-cli/issues/5743) Entra broker MCP 登录态无法跨会话复用，`copilot -p` 报 InteractionRequired**
   从 #4695 拆分而来，通用 MCP OAuth token 复用已修复，Entra 账户 broker 场景遗留问题，影响企业 Microsoft 账户用户。

7. **[#5744](https://github.com/github/copilot-cli/issues/5744) 无策略配置时 managed policy 刷新失败并暂停排队消息**（已关闭）
   无 MDM 策略时周期自检反而阻塞所有会话。已修复关闭，说明团队响应速度尚可。

8. **[#4923](https://github.com/github/copilot-cli/issues/4923) MCP OAuth：Figma token 交换报 "Failed to parse server response"**（已关闭）
   #4870 修复后 OAuth 流程走得更远但卡在 token 交换阶段。今日关闭，MCP OAuth 链路修复持续推进的信号。

9. **[#5665](https://github.com/github/copilot-cli/issues/5665) /every 定时调度静默漏触发（macOS）**（已关闭）
   工作日调度第二天未触发，会话与进程均正常。已关闭，调度可靠性问题得到处理。

---

## 四、重要 PR 进展

过去 24 小时内无 PR 更新。

---

## 五、功能需求趋势

- **权限系统可靠性**：今日两条新 Issue 均指向权限模块——Assisted Permissions 与自定义模型兼容性（#5754）、Computer Use 授权体验（#5753），表明权限层的健壮性与易用性是当前最紧迫的改进方向。
- **企业策略与托管配置**：#5750、#5744 集中暴露 managedSettings 刷新机制的竞态与误判问题，企业环境（MDM、Entra、策略下发）是近期 bug 密集区。
- **上下文效率**：#2627 的可配置系统提示词诉求（削减固定 20K+ token 开销）代表了对长会话、小上下文模型场景的普遍关切。
- **MCP 生态成熟度**：OAuth 流程、token 复用、服务器连接等 MCP 相关问题持续高频出现（#4923、#5743、#5750 均涉及），反映 MCP 已成为核心使用路径但仍有大量边角问题。
- **模型扩展与可解释性**：新版 GPT-6.3 Astra 接入与 `reasoningSummary` 设置，显示团队在模型覆盖面与推理透明度上持续投入。

---

## 六、开发者关注点

1. **Linux/跨平台认证仍是一等痛点**：Ubuntu keychain（#2165）悬而未决 9 个月，文档与实际行为不一致加剧了排查成本。
2. **企业场景的“隐性失败”**：策略刷新竞态（#5750）导致状态永久锁死、无策略配置反而阻塞会话（#5744），这类后台机制 bug 对长会话/子代理用户破坏性大，期待官方优先修复。
3. **自定义模型支持不完整**：Assisted Permissions 的判定器假设模型支持特定参数（#5754），提示用户在 BYO-model 场景需要显式降级策略。
4. **Token 预算意识增强**：开发者对固定系统开销的敏感度上升（#2627 获 27 👍），可裁剪/可配置的提示词需求明确。
5. **SDK/无头模式的授权摩擦**：`--headless` 宿主被信任机制限制（#5753），SDK 生态开发者需要更顺畅的宿主信任与授权模型。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-13

## 今日速览

今日无新版本发布，但社区活动高度活跃。最引人注目的是 **v2.6.0 "Rune" 桌面版升级的基础设施准备**已密集落地（分阶段更新机制、配对码认证端点、旧版回退链接），同时一起**隐私风险问题**（home_memory 可能将家目录数据发送给保留数据的免费模型）引发关注。多个由 Issue 报告者当日提交修复 PR 的“自愈式”闭环案例值得肯定。

---

## 版本发布

过去 24 小时无新 Release。

---

## 社区热点 Issues

1. **#66110 — v2 新会话偶发使用内置默认模型 `opencode/big-pickle` 而非配置模型**
   已复现的核心 bug：配置的 `model` 被忽略但 `small_model` 正常生效，指向配置加载路径的问题。7 条评论，影响面广，所有自定义模型用户都可能中招。
   https://github.com/anomalyco/opencode/issues/66110

2. **#67284 — home_memory 维护任务可能将家目录数据发给保留数据的免费模型（隐私风险）**
   实验性功能每日自动运行，将家目录会话记录发送给 `opencode/seaglass-alpha-free` 这类明示保留数据的免费模型。社区 👍 较多，属于典型的“默认行为不安全”设计争议。
   https://github.com/anomalyco/opencode/issues/67284

3. **#70550 — 不可达的远程服务器耗尽 Chromium 加载器配额，2 小时后本地请求全部失败**
   macOS 桌面端严重问题：远程服务器静默丢 SYN 包时，约 2 小时后连 `127.0.0.1` 本地 sidecar 的请求都会失败。当日已有配套修复 PR #70551。
   https://github.com/anomalyco/opencode/issues/70550

4. **#56804 — 后台 shell 任务进程死后状态永久卡在 running**
   Daemon 不终结已死亡进程的 job，UI 持续显示 "1 running" 超 7 小时，Kill 无效、API 无法清除。长期未修的核心 daemon bug。
   https://github.com/anomalyco/opencode/issues/56804

5. **#70552 — "模型选择器跟随其他客户端"默认行为引发强烈反感**
   多终端/多模式用户抱怨模型选择全局同步导致需要反复切换模型。标题直白（"这不是 feature"），5 条评论，反映状态管理策略争议。
   https://github.com/anomalyco/opencode/issues/70552

6. **#70506 — Diff 查看器与 git diff 不一致**
   修改文件的多个 hunk 缺失、行数统计错误、新代码显示在 "before" 侧。直接影响代码审查场景的可信度。
   https://github.com/anomalyco/opencode/issues/70506

7. **#70488 — 失败轮次后连续用户消息被无分隔符拼接**
   HTTP 402 失败后重试，失败 prompt 与新 prompt 融合为一条消息，可能导致模型上下文污染。
   https://github.com/anomalyco/opencode/issues/70488

8. **#41121 — 无法自定义安装路径，C 盘用户被迫安装 400+MB**
   中文社区高频痛点，桌面端安装器零定制能力，5 条评论，安装体验的老大难问题。
   https://github.com/anomalyco/opencode/issues/41121

9. **#70490 — 模型选择器不区分 Zen 按量计费与 Go 额度版本**
   同名模型双计费渠道无标识，用户误选 Zen 版本导致按量扣费。已关闭，但对计费透明度是重要信号。
   https://github.com/anomalyco/opencode/issues/70490

10. **#50585 — 会话标签（tags）跨项目组织会话**
    长期开放的功能请求（6 评论），当前仅按项目分组，社区对会话管理维度的诉求持续升温。
    https://github.com/anomalyco/opencode/issues/50585

---

## 重要 PR 进展

1. **#70558 — 桌面端分阶段升级：Rune 上线时不再阻塞引擎更新**
   为 Electron 2.5.1 → Rune 的分阶段 rollout 做更新服务准备，是 v2.6.0 发布的关键前奏。（已关闭/合入）
   https://github.com/anomalyco/opencode/pull/70558

2. **#70559 — 新增 `POST /auth/connect/:code` 配对码兑换端点**
   Cookie-free 认证端点，为 Rune Web UI 的配对登录铺路。（已关闭）
   https://github.com/anomalyco/opencode/pull/70559

3. **#70557 — 桌面下载页添加旧版 Electron (v2.5.1) 回退链接**
   待 v2.6.0 Rune rollout 开始后合入，为新架构可能出现的问题提供逃生通道。
   https://github.com/anomalyco/opencode/pull/70557

4. **#70544 — 新增三个内置工具：monitor / shell_output / task ledger**
   补齐工具集差距：`monitor` 后台运行命令并逐行推送输出，是对 #56804 卡死问题的架构级回应。
   https://github.com/anomalyco/opencode/pull/70544

5. **#63637 — Advisor 工具：会话模型可咨询第二模型**
   移植 Claude Code 的 advisor 概念，opt-in 设计，支持跨 provider 二次意见（对应 #63631，👍 3）。
   https://github.com/anomalyco/opencode/pull/63637

6. **#70532 — 修复 NVIDIA GLM 模型忽略 catalog 推理强度配置**
   报告者当日提交修复，替换硬编码的 `none`/`thinking` 切换。（对应 #70531）
   https://github.com/anomalyco/opencode/pull/70532

7. **#70551 — 对不可达服务器执行退避重试**
   修复 #70550 的 Electron/Chromium 加载器配额耗尽问题，包含提交者自闭环。
   https://github.com/anomalyco/opencode/pull/70551

8. **#70548 — 启用 Azure Foundry Claude 的 prompt caching**
   移除 Azure 对 cache breakpoints 的禁用，对 Foundry 用户是直接的延迟/成本收益。
   https://github.com/anomalyco/opencode/pull/70548

9. **#70355 — [需合规审查] NEAR AI 原生 provider：Attestation/E2EE/OHTTP**
   基于官方 `@nearai/inference-sdk` 实现带远程证明的 Chat Completions，安全属性罕见地完备，值得关注后续评审走向。
   https://github.com/anomalyco/opencode/pull/70355

10. **#70553 — 原生 TUI 订阅 Go 后跳过区域受限模型**
    修复订阅 Go 后误选区域受限模型的端口移植，与 #70490 一同改善计费/区域模型透明度。
    https://github.com/anomalyco/opencode/pull/70553

---

## 功能需求趋势

- **会话管理增强**：跨项目标签（#50585）、归档会话恢复至侧栏（#70127）、标题随对话进展自动再生成（#69905）——社区明显希望会话从"一次性聊天记录"升级为可管理资产。
- **多模型协作编排**：Advisor 二次意见工具（#63631/#63637）、可复用角色与有序 fallback（#70130）、模型路由成本分层面板（#70545）。
- **成本与计费透明度**：Zen vs Go 同名模型区分（#70490）、区域受限模型过滤（#70553/#70537）——计费混淆正成为高频投诉点。
- **隐私与数据控制**：home_memory 数据流向（#67284）、E2EE/认证 provider（#70355）。
- **桌面端体验打磨**：双击最大化面板（#48661）、视频全屏（#70366）、安装路径自定义（#41121）。

## 开发者关注点

1. **可靠性退化**：默认模型覆盖配置（#66110）、后台任务永久卡死（#56804）、serve 模式 session 卡 busy（#36804）——核心执行路径的状态一致性是最大痛点。
2. **网络栈脆弱性**：代理环境 ECONNRESET 重试（#70000）、不可达服务器拖垮整个渲染进程（#70550）、消息历史被污染（#70488），网络异常的级联失败处理普遍不足。
3. **默认行为不可控**：模型选择器全局同步（#70552）、Claude IDE 目录轮询无视禁用开关（#70546）、安装路径不可选（#41121）——"给用户开关”的呼声强烈。
4. **性能卡顿**：桌面切换会话标签冻结渲染线程数秒（#70495，单次 trace 达 18.4 秒）。
5. **Windows/多平台兼容**持续占据 issue 主体，且 CI 偶发失败（#70316）显示测试稳定性也需投入。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-13）

## 1. 今日速览

今日无新版本发布，社区活跃度集中在 **Managed Agent / Hosted Session 架构的持续打磨**上：子会话（sub-session）与 Web Shell 体验成为 PR 主战场，一次性出现了近 10 个相关功能 PR。CI 侧压力依然较大——#20256（P0）显示 #20218 合入后破坏了主分支构建，同时 Managed Agent gate 长期失败的 #14724 累计评论已达 714 条。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724)** Main CI failed: Managed Agent gate — 无测试标识。自 10 月跟踪至今，累计 714 条评论，是该 CI 失败系列中持续时间最长、噪音最大的一个，反映 Managed Agent gate 的稳定性治理仍是核心痛点。
2. **[#20256](https://github.com/QwenLM/qwen-code/issues/20256)** [P0] Build unit-test tree — acp-bridge 引用未定义 `sessionStatsCache`。#20218 合入后主分支构建直接转红，当日创建当日修复，优先级最高。
3. **[#19386](https://github.com/QwenLM/qwen-code/issues/19386)** 对齐 Managed Agent /acp 协议与 Daemon /acp。Managed Agent Server 目前仅提供最小 ACP v1 试点，协议统一是托管形态演进的关键路线图项。
4. **[#17383](https://github.com/QwenLM/qwen-code/issues/17383)** Managed Runtime Broker：会话因创建超时卡死在 `RECOVERY_BLOCKED`，用户无恢复路径。P2 且状态为 need-information，托管运行时的可靠性缺口。
5. **[#16320](https://github.com/QwenLM/qwen-code/issues/16320)** 控制面 SQL 开销随会话数与历史长度增长（P2 性能）。Java 控制面、MySQL 与 Hosted Harness 的租约续期等数据库操作是托管场景规模化瓶颈。
6. **[#20068](https://github.com/QwenLM/qwen-code/issues/20068)** 设计基于 checkpoint + journal tail 的 Hosted Session 冷恢复，是 #20035 的后续，关系到托管会话的持久性恢复方案。
7. **[#20195](https://github.com/QwenLM/qwen-code/issues/20195)** 会话在删除时因 Worker 超时卡在 `DELETING` 状态，与 #17383 同属生命周期状态机缺陷簇。
8. **[#20265](https://github.com/QwenLM/qwen-code/issues/20265)** `notebook_edit` 静默舍入未触碰单元格中的大整数（纳秒级时间戳被合并），属正确性 bug，对科学计算用户影响直接。
9. **[#18966](https://github.com/QwenLM/qwen-code/issues/18966)** Mobile MCP 在 `MOBILEMCP_ENABLE_TELEMETRY=0` 时仍启用 PostHog 遥测——非空即启用的判断逻辑违反文档承诺，涉及隐私合规。
10. **[#20297](https://github.com/QwenLM/qwen-code/issues/20297)** 新功能请求：允许按会话粒度关闭自动长期记忆读写，反映用户对记忆可控性的诉求。

## 4. 重要 PR 进展

1. **[#20250](https://github.com/QwenLM/qwen-code/pull/20250)** 在发布 append 状态前校验折叠 turn 帧，拒绝不一致的 replay 边界与重复 user ID，涉及回放安全。
2. **[#20296](https://github.com/QwenLM/qwen-code/pull/20296)** 端到端支持堆叠子会话 worktree、血缘展示与级联同步——今日最重磅功能 PR。
3. **[#20283 → #20183](https://github.com/QwenLM/qwen-code/pull/20183)** Managed Agent 会话授权用量与耗时 rollup，含 per-tool 执行样本与 agent 并发重叠估算。
4. **[#20205](https://github.com/QwenLM/qwen-code/pull/20205)** 主机可向关联子会话发送对话，HTTP API / TS SDK / Web Shell 三端同步支持。
5. **[#20242](https://github.com/QwenLM/qwen-code/pull/20242)** 压缩与恢复过程中保留 web fetch 下载路径，配合 #18043 的二进制结果保护工作。
6. **[#20132](https://github.com/QwenLM/qwen-code/pull/20132)** 重构 Usage & Time 面板为时间导向的效率视图：首 token 等待 vs 生成耗时、缓存命中率趋势。
7. **[#19873](https://github.com/QwenLM/qwen-code/pull/19873)** 对唯一 worktree 根强制 repo 信任并统一共享根隔离栏，巩固 fail-closed 安全边界。
8. **[#20282](https://github.com/QwenLM/qwen-code/pull/20282) / [#20280](https://github.com/QwenLM/qwen-code/pull/20280)** Web Shell 内按需查看 PR 讨论、沙箱化验证报告与最新评论摘要，移动端可不开 GitHub 完成 PR 分诊。
9. **[#20185](https://github.com/QwenLM/qwen-code/pull/20185)** 修复 fork 仓库的 CI runner 路由，将不可信贡献与手动工作流运行隔离，属 CI 卫生修复。
10. **[#19844](https://github.com/QwenLM/qwen-code/pull/19844)** Daemon 自动化运维：磁盘压力监控、过期工具输出清理与清理命令。

## 5. 功能需求趋势

- **Managed Agent / 托管架构**（占绝对主导）：ACP 协议对齐（#19386）、会话冷恢复设计（#20068）、SQL 成本削减（#20215）、外部 workspace 生命周期（#18873、#18927）。
- **子会话与多会话编排**：堆叠 worktree 子会话、血缘级联同步、跨会话发送（今日多个 PR 密集落地）。
- **Web Shell / UI 完善**：统一 Managed 与 Daemon 面板、PR 分诊视图、rewind 按钮、会话创建动效。
- **性能与规模化**：控制面 SQL 增长、延迟优化、用量可观测性 rollup。
- **隐私与可控性**：遥测开关失效（#18966）、按会话退出自动记忆（#20297）。

## 6. 开发者关注点

- **CI 稳定性是最大噪音源**：Issues 榜前排几乎被 CI 失败 bot 记录占据（#14724 的 714 条评论），包括主分支构建破坏（#20256，P0）、E2E 测试失败与 flaky 测试巡逻；团队正通过 ratchet、deflake 与机器可读 verdict 标记（#20277）治理。
- **托管会话生命周期状态机缺陷**：`RECOVERY_BLOCKED` / `DELETING` 卡死（#17383、#20195）表明超时路径缺少用户可恢复出口。
- **诊断可观测性不足**：#19462（HTTP 500 但日志无任何错误痕迹）反映错误报告链路仍是痛点。
- **正确性细节**：`notebook_edit` 大整数舍入（#20265）、`/clear` 后异步 hook 输出泄漏到新会话首请求（#20163），均属影响信任的低层缺陷。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*