# AI CLI 工具社区动态日报 2026-12-22

> 生成时间: 2026-12-22 02:07 UTC | 覆盖工具: 7 个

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

# AI CLI 工具生态横向对比分析报告 · 2026-12-22

## 一、生态全景

当前 AI CLI 工具已进入“模型快速迭代 × 平台工程化”并行的阶段：Claude Opus 5.6 / Sonnet 5.6 双双落地 1M 上下文并被多家工具（Claude Code、Copilot CLI）同日接入，说明模型层的更新正被 CLI 侧快速消化。头部工具（Codex、OpenCode、Qwen Code）普遍进入 Rust/原生客户端或 daemon 架构演进周期，性能工程已深入毫秒级与冷启动层面。与此同时，Windows 平台稳定性、计费透明度、安全沙箱误伤成为三大跨厂商共性债务——工具能力越强，回归与静默失败带来的信任成本越高。子代理/多会话编排是所有工具共同的功能主战场，但其可靠性（终止原因、恢复机制、权限模型）恰是当前 bug 最密集的区域。

## 二、各工具活跃度对比

| 工具 | 今日热点 Issues（列举数） | 热度代表数据 | PR 动向 | Release |
|---|---|---|---|---|
| Claude Code | 10+ | Amazon 拦截 271 评论 / 372👍；单日 0 功能 PR | 仅 1 条文档 PR（安全维护） | v2.1.354（新模型双发） |
| OpenAI Codex | 10+ | #69963 单日烧 4,147 credits；#69123 38👍 | 10+ 条 PR 合并，节奏健康 | 6 个 alpha（v0.180.0-alpha.14→20） |
| Gemini CLI | 10 | #26116 思维死循环 P1 | 10 条 PR，含 3 条 P1/安全级修复 | 无 |
| Copilot CLI | 10+ | #4438 技能不可达 23👍 | 仅 1 条社区 PR | 3 个版本（v1.0.130-0/1/2） |
| Kimi Code CLI | — | — | 无活动 | 无 |
| OpenCode | 10+ | #59387 免费层 501 评论 mega-thread | 10+ 条 @Hona 性能/安全 PR | cli-rs preview.7（Rust 原生客户端） |
| Qwen Code | 10 | #20732 CI 失败 159 评论 | 10 条 PR（@wenshao 高产） | 无 |

**关键观察**：Codex 与 OpenCode、Qwen Code 呈“PR 密集型”快速迭代；Claude Code 和 Copilot CLI 呈“Release 驱动型”（发版多、社区运营重、PR 少——闭源属性决定）；Kimi Code CLI 完全静默，活跃度掉队明显。

## 三、共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **子代理可靠性** | Claude Code（Project Coordinator 争议）、Gemini CLI（#22323 MAX_TURNS 伪装成功）、OpenCode（#72277 子代理假完成）、Copilot CLI（#5822 后台代理无工具） | 终止原因真实、恢复机制、并行协作 |
| **计费/成本透明与控制** | Claude Code（#119428 headless 静默 API 计费、#97679 用量横幅）、Codex（#69123 静默降级、#69963 失控烧 credits）、Copilot CLI（Flex tier、BYOK）、OpenCode（501 评论免费层帖） | 用量可审计、消耗可中止，是**跨厂商最尖锐的共同痛点** |
| **安全沙箱 vs 可用性平衡** | Claude Code（Amazon 全域拦截、Opus 5.6 过度拒绝）、Gemini CLI（#29863 路径误判、GIT_* 注入）、Codex（沙箱提权回归）、Qwen Code（#18621 权限九种绕过）、OpenCode（#53465 凭证泄露） | 一刀切安全策略误伤工作流；同时各仓库自身 CI 安全（Codex 恶意 PR、Gemini/Qwen 的 CI 隔离）都在补洞 |
| **长会话/上下文效率** | Qwen Code（分块压缩 #21805）、Gemini CLI（AST 感知 Epic）、OpenCode（O(n²) 渲染）、Codex（图片 token 估算防过早 compaction） | 1M 上下文时代，压缩与检索策略成为核心竞争力 |
| **Windows 平台质量** | Codex（12/30 热点 Issue）、Qwen Code（#21828）、Copilot CLI（沙箱 CA） | Windows 是公认的“第二公民”平台 |

## 四、差异化定位分析

| 工具 | 技术路线 | 目标用户与侧重 |
|---|---|---|
| **Claude Code** | 闭源、桌面+CLI 双形态、模型深度绑定 | 重度 AI 原生开发者与企业订阅用户；强在模型能力与 Agent 自主化（远程控制、无人值守），弱在回归响应速度（17 天未修的 P0） |
| **Codex** | Rust 重写、密集 alpha 发布、Skydive/Computer Use 集成 | 桌面自动化与云端任务混合场景；迭代最快但 Windows 质量欠账最重，商业化成熟度受计费争议拖累 |
| **Gemini CLI** | 开源、Issue/PR 修复闭环最完整（Issue→PR 同日配对） | IDE/ACP 集成与开源生态用户；透明度高，P1 修复响应是本次观察中最好的 |
| **Copilot CLI** | 企业特性最全（Entra、managed settings、MCP 治理） | 企业开发者与 GitHub 生态深度用户；多模型路由（含 Claude 模型），但多架构测试与技能规范一致性不足 |
| **OpenCode** | 开源、Rust 原生客户端 + 可编程插件平台 | 自部署与平台化二次开发者；性能工程最极致（1ms 级），免费层运营是软肋 |
| **Qwen Code** | serve/Web Shell/Managed Agent 架构演进 | 远程与多端场景；性能 PR 高产但 CI 债务严重，主干可靠性存疑 |
| **Kimi Code CLI** | — | 无活动，竞争力边际化 |

## 五、社区热度与成熟度

- **最活跃社区**：Claude Code（单 Issue 271 评论）、Codex（热度广度第一）、OpenCode（501 评论 mega-thread）——三者用户基数领先。
- **工程透明度最高**：Gemini CLI（P1 Issue 均有同日修复 PR）、OpenCode 与 Qwen Code（性能 PR 附前后证据图，可审计）。
- **快速迭代期**：Codex（6 alpha/日）、OpenCode（Rust 客户端 preview.7）、Qwen Code（架构演进中）——均属“能力扩张优先于稳定性”阶段。
- **成熟但响应偏慢**：Claude Code 功能最完整，但回归修复与社区诉求（Project Coordinator 强推、横幅不可关）响应迟缓；Copilot CLI 回归响应尚可（1.0.128 修复及时）但测试覆盖不足。
- **风险信号**：Kimi Code CLI 零活动；Codex Windows 用户被官方日报级建议“暂缓更新 26.1215 MSIX”。

## 六、值得关注的趋势信号

1. **计费可审计性将成为选型硬指标**。Codex 静默降级（38👍）、重连循环烧 credits、Claude Code headless 静默 API 计费、OpenCode 免费层 501 评论——信任危机集中爆发在“钱”上。建议企业用户优先核查 headless/自动化路径的计费日志，并为失控消耗设置硬熔断。
2. **安全机制进入“误伤 vs 绕过”双向博弈期**。新模型上线即过度拦截（Opus 5.6 误拒安全测试代码、Amazon 全域拦截），而另一侧 deny 规则又有九种绕过方式。行业需要从一刀切策略走向分层信任模型。
3. **子代理编排是下一个可靠性主战场**。所有头部工具都在该区域出现 P1 级 bug（假成功、孤儿进程、工具缺失）。评估工具时，“失败是否如实上报”应比“任务能否完成”权重更高。
4. **1M 上下文推动上下文工程军备竞赛**。AST 感知检索、分块压缩、图片 token 精算、指令文件去重——token 成本压力正在重塑 Agent 的读取策略。
5. **Rust/原生客户端成为架构共识**。Codex 与 OpenCode 的 Rust 线、Qwen 的 Bun AOT 讨论、daemon 版本漂移问题的暴露，预示 CLI 工具正从 Node 脚本走向长驻系统服务——随之而来的是状态管理、进程生命周期等新 bug 类别。
6. **对开发者的直接建议**：生产环境避免当日跟进 alpha/preview 版本（Codex 26.1215、Intel Mac 崩溃）；Windows 用户在 Codex 与 Qwen Code 上需降级预期；自部署 OpenCode 用户立即检查 #53465 凭证泄露风险。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（截至 2026-12-22）

> 说明：本期 PR 数据中评论数为缺失状态，以下排行综合 PR 编号活跃度、Issue 交叉引用及更新时间判断关注度。

---

## 一、热门 Skills 排行（PR 维度）

| # | Skill / PR | 功能与状态 | 社区热点 |
|---|---|---|---|
| 1 | **mcp-builder 修复** [#1742](https://github.com/anthropics/skills/pull/1742) | 支持 `mcp>=2.0.0` 的 `streamable_http_client` 新导入路径及自定义 HTTP 头（关联 Issue #1668）｜OPEN | MCP 生态版本升级兼容是当前最集中的技术痛点，mcp-builder 作为核心官方 Skill 受持续关注 |
| 2 | **skill-creator 触发评估修复** [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离 trigger evals、修复 Windows 与运行时失败导致的假阴性｜OPEN | 与热门 Issues #556、#1352、#1383 直接呼应——skill 触发率为 0% 是社区最大抱怨，多人提交修复但均未合并 |
| 3 | **pyxel 复古游戏开发 Skill** [#525](https://github.com/anthropics/skills/pull/525) | Pyxel 复古 2D 游戏构建/调试/试玩，含像素美术与音效｜OPEN（3 月提交、12 月仍活跃更新） | 最长寿的开源社区贡献 PR，跨季度持续维护，代表性创意类 Skill |
| 4 | **Notion 规格转实施 + 简历审计 Skill** [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 Spec 拆解为 Notion 任务及验收标准｜OPEN | 对应 Issue #228 的组织内工作流自动化诉求 |
| 5 | **webapp-testing 安全加固** [#1980](https://github.com/anthropics/skills/pull/1980) | 移除 `shell=True`，消除命令注入风险（CWE-78）｜OPEN | 12 月密集批次中安全问题受重视，与 Issue #492 安全讨论形成呼应 |
| 6 | **md2video-audio Skill** [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → Marp 幻灯 → 带真人配音的 MP4 视频，零成本｜OPEN | 媒体生成类 Skill 的代表，体现“文档到多媒体”方向 |
| 7 | **document-typography Skill** [#514](https://github.com/anthropics/skills/pull/514) | 控制 AI 生成文档的排版质量（孤行、寡行、编号对齐）｜OPEN | 直击 Claude 生成文档的普遍缺陷，普适性强 |
| 8 | **@AdityaxDeore 修复批次**（11/14 五连发）：#2211 mcp-builder 评估报错、[#2212](https://github.com/anthropics/skills/pull/2212) PDF 表单字段、#2214 react-resizable-panels 版本锁定、[#2215](https://github.com/anthropics/skills/pull/2215) GIF 帧 RGBA 转换 | 高质量 bug 修复集群，每位对应具体 Issue｜OPEN | 近期最有贡献力的社区维护者，修复粒度细、可追溯 Issue |

---

## 二、社区需求趋势（Issue 维度）

1. **信任与安全机制**（最热，47 评论）[#492](https://github.com/anthropics/skills/issues/492)：社区 Skill 冒用 `anthropic/` 命名空间造成权限滥用，呼吁官方签名/命名空间隔离。伴随 #1980 注入修复，安全是本季第一诉求。
2. **组织级 Skill 分发** [#228](https://github.com/anthropics/skills/issues/228)：企业内共享 Skill 库、免手动上传，工作流自动化方向的高票需求。
3. **Skill 评估/触发可靠性**：[#556](https://github.com/anthropics/skills/issues/556)、#1352、#1383 持续高热度——skill-creator 的评估脚本在多 worker、Windows 下系统性误报，涉及 YAML 解析（[#1997](https://github.com/anthropics/skills/pull/1997)）等底层缺陷。
4. **上下文/token 效率**：[#1487](https://github.com/anthropics/skills/issues/1487) claude-api skill 一次注入 ~156k token；#1329 compact-memory 提案用符号化压缩 agent 状态。
5. **描述质量与 Skill 触发准确性**：[#2064](https://github.com/anthropics/skills/issues/2064)、#202——SKILL.md 描述应写“何时使用”而非“是什么”，是提升触发率的内容侧抓手。
6. **跨平台兼容**：Windows 上的 AF_UNIX 崩溃（[#1120](https://github.com/anthropics/skills/issues/1120)）、select() 失败等，文档/办公 Skill 普遍存在平台适配欠账。
7. **质量门禁类提案**：#1385（推理质量三道门流水线）、#412（agent 治理）——AI 输出验证与治理是新兴方向。

---

## 三、高潜力待合并 Skills

- **#1298 skill-creator 触发评估修复**——命中三个高热度 Issue（#556/#1352/#1383），合并优先级最高
- **#1742 mcp-builder MCP v2 兼容**——阻塞 MCP 新版本用户，且 #2211 从另一角度补充评估逻辑修复
- **#2211–#2215 @AdityaxDeore 修复批次**——每个对应已确认 Issue，工程质量高，短期合并概率大
- **#525 pyxel Skill**——维护近 10 个月、持续更新，是最接近合入的创意类新 Skill
- **#1792 docx LibreOffice 超时报错** + **#2019 xlsx 作用域 defined_names**——文档技能稳定性的关键补丁

---

## 四、生态洞察（一句话总结）

**社区当前最集中的诉求是“可信与可靠”：即通过命名空间治理解决 Skill 信任边界问题、通过修复 skill-creator 评估链路让 Skill 触发率真实可信——官方基础设施类 Skill（mcp-builder、skill-creator、文档套件）的修复远比新 Skill 提案更受关注。**

---

# Claude Code 社区动态日报 · 2026-12-22

## 1. 今日速览

Claude Code 发布 v2.1.354，重磅推出 **Claude Opus 5.6 与 Sonnet 5.6**，均支持 1M 上下文，并成为多数套餐/提供商的默认模型。社区最大热点仍是 Chrome 端 Amazon 全域被安全策略拦截的回归 Bug（271 条评论）。此外，社区围绕 Project Coordinator 模式与经典 Projects 的取舍、主题定制覆盖范围、以及 GitHub 集成 404 问题展开激烈讨论。

## 2. 版本发布

**v2.1.354**
- 新增 Claude Opus 5.6（`claude-opus-5-6`），1M 上下文，$4/$20 per Mtok，现为多数套餐默认 Opus 模型
- 新增 Claude Sonnet 5.6（`claude-sonnet-5-6`），1M 上下文，$2/$10 per Mtok，现为多数套餐默认 Sonnet 模型

## 3. 社区热点 Issues

| Issue | 亮点 |
|---|---|
| [#114233](https://github.com/anthropics/claude-code/issues/114233) | 🔥 今日最高热度：12 月 5 日起 Chrome 端 Claude 拦截所有 amazon.com 页面（含 Ads、KDP），影响大量电商从业者。271 评论 / 372 👍，持续 17 天未修复，是典型的高优先级回归 |
| [#119431](https://github.com/anthropics/claude-code/issues/119431) | 新模型上线即出问题：Opus 5.6 权限行为类报告，配合 [#119435](https://github.com/anthropics/claude-code/issues/119435)（Opus 5.6 误判拒绝安全测试代码），新默认模型的过度安全拦截值得关注 |
| [#119428](https://github.com/anthropics/claude-code/issues/119428) | ⚠️ 成本风险：`deniedModels` 仅在 managed settings 生效，headless `-p` 模式下会静默使用 API Key 计费——对混合使用订阅+API 的开发者是真金白银的问题 |
| [#118773](https://github.com/anthropics/claude-code/issues/118773) / [#114715](https://github.com/anthropics/claude-code/issues/114715) | Project Coordinator 强制默认引发老用户强烈反弹，社区呼吁保留经典 Projects 切换能力，反映“新工作流不应替代旧范式”的普遍诉求 |
| [#103864](https://github.com/anthropics/claude-code/issues/103864) | 安全功能反噬可用性："Require trusted devices" 静默阻断 agent 与 Remote Control 会话的交互，无设备端批准兜底 |
| [#110560](https://github.com/anthropics/claude-code/issues/110560) | Windows 桌面端 `start_session` "offer" 结果强制终止当前 turn，导致用户应得的剩余回复被丢弃 |
| [#104161](https://github.com/anthropics/claude-code/issues/104161) | Headless 运行中 `ScheduleWakeup` 报告成功但永不触发（v2.1.307 仍存在）——影响自动化定时任务的可靠性 |
| [#119164](https://github.com/anthropics/claude-code/issues/119164) | 🔒 安全面：workflow-hardening 检查运行 PR 自带的 checker，恶意 PR 可自我豁免 Claude-job 安全规则，与 [#119433](https://github.com/anthropics/claude-code/issues/119433)（恶意内联评论未被隐藏）同属仓库安全防线缺口 |
| [#97679](https://github.com/anthropics/claude-code/issues/97679) | 高频 UX 痛点：周用量 75% 警告横幅无法持久关闭，重度用户每个会话都要手动点掉 |
| [#110545](https://github.com/anthropics/claude-code/issues/110545) | 主题 mods（`$.theme.set`）无法覆盖桌面端全部 UI（含 Chat 标签页），新 issue [#119434](https://github.com/anthropics/claude-code/issues/119434) 同样要求覆盖对话框/图片查看器，主题定制是持续增长的需求方向 |

## 4. 重要 PR 进展

过去 24 小时仅 1 条 PR 更新：

- [#53949](https://github.com/anthropics/claude-code/pull/53949)（CLOSED）— 更新 SECURITY.md 中的 HackerOne 提交表单与项目页链接，属于文档维护性质。今日无功能性 PR 动静，开发活动集中在 Release 与 Issue 运营上。

## 5. 功能需求趋势

1. **桌面端 Agent 自主化**：嵌套子会话免确认启动（[#105099](https://github.com/anthropics/claude-code/issues/105099)）、预批准任务的延时无人值守启动（[#112933](https://github.com/anthropics/claude-code/issues/112933)）——社区希望把人工确认成本降下来
2. **UI 主题深度定制**：主题 mods 覆盖对话、对话框、Chat 标签页等全部区域（#110545、#119434）
3. **经典工作流保留**：Project Coordinator 与经典 Projects 并存，反对强制迁移（#118773、#114715）
4. **成本可见与控制**：用量横幅可关闭（#97679）、用户级模型限制（#119428）
5. **可访问性**：TUI 动词自定义（[#24968](https://github.com/anthropics/claude-code/issues/24968)，79 👍）

## 6. 开发者关注点

- **新模型的安全拦截倾向**：Opus 5.6 上线首日即出现误拒安全测试代码的反馈，模型升级后的行为回归需密切观察
- **计费静默风险**：headless 模式绕过模型限制直接消耗 API 额度，企业/个人都应核查
- **自动化可靠性缺口**：ScheduleWakeup 不触发、start_session offer 截断回复等问题，表明 headless/多会话编排路径仍不够健壮
- **平台安全攻防**：恶意 PR 自我豁免检查、恶意内联评论漏拦——作为高曝光仓库，claude-code 自身的 CI 安全是持续战场
- **回归 Bug 响应速度**：Amazon 拦截问题 17 天未解决且热度持续攀升，安全策略误判的修复优先级是社区最大不满

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-12-22

## 一、今日速览

Codex 团队今日发布 6 个 Rust alpha 版本（最高至 **v0.180.0-alpha.20**），迭代节奏密集。社区方面，Windows 平台仍是问题重灾区：Skydive 启动失败、沙箱提权回归、NtFC 内核内存泄漏等高热度 Issue 持续发酵；同时一条指控 5x 订阅被静默降级模型的问题获得 38 个 👍，引发广泛共鸣。PR 侧合并了多个 TUI 体验与会话可靠性修复，速度稳定。

---

## 二、版本发布

过去 24 小时连续发布 6 个 alpha 版本，无独立 Release Notes，均为例行迭代构建：

- [rust-v0.180.0-alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.20)（最新）
- [rust-v0.180.0-alpha.19](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.19)
- [rust-v0.180.0-alpha.18](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.18)
- [rust-v0.180.0-alpha.16](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.16) / [alpha.15](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.15) / [alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.14)

从 PR 流向推测，0.180 线主要涵盖 TUI 交互改进、会话历史可靠性、沙箱并行优化等（详见 PR 部分）。

---

## 三、社区热点 Issues（Top 10）

| # | Issue | 重要性 | 社区反应 |
|---|---|---|---|
| 1 | [#69290](https://github.com/openai/codex/issues/69290) Windows Skydive 启动报 "Unexpected Skydive process"（Store 包位于副盘时） | 新功能 Skydive 在 Windows 上无法正常启动，直接影响可用性 | 🔥 57 评论 / 24 👍，近 3 天新增 |
| 2 | [#68860](https://github.com/openai/codex/issues/68860) Dots 列出 gpt-6.3-astra 但原生云子代理启动被拒 | 模型列表与实际支持不一致，阻断 subagent 工作流 | 56 评论 / 31 👍 |
| 3 | [#69123](https://github.com/openai/codex/issues/69123) 指控 5x 订阅静默将 Astra 模型降级为 luna 且仍扣 5x 配额 | 涉及计费诚信与模型透明度，属最敏感类别 | 17 评论 / **38 👍**，社区情绪强烈 |
| 4 | [#69384](https://github.com/openai/codex/issues/69384) MSIX 26.1215 沙箱回归：`CreateProcessWithLogonW failed: 3` | 从 0.178 升级到 0.179 后提权沙箱破坏，属版本回归 | 35 评论，今日仍在更新 |
| 5 | [#16374](https://github.com/openai/codex/issues/16374) Codex 桌面版间歇性冻结 Windows Shell/UI | 长期未决（自 2026-03），影响系统级体验 | 34 评论，9 个月后仍活跃 |
| 6 | [#69963](https://github.com/openai/codex/issues/69963) codex-tui 重连循环失控烧毁 ~4,147 credits / 31 分钟 | 严重的静默计费事故，含 4,664 个 Guardian review 进程 | 今日新建，值得跟踪 |
| 7 | [#65876](https://github.com/openai/codex/issues/65876) / [#58641](https://github.com/openai/codex/issues/58641) / [#56160](https://github.com/openai/codex/issues/56160) NtFC 非分页内核池泄漏系列 | 32 GB 机器 2 小时耗尽内存，多个版本复现，Windows MSIX 顽疾 | 多 Issue 叠加，尚未根治 |
| 8 | [#69277](https://github.com/openai/codex/issues/69277) Windows 所有新建本地项目不可用 | $100/月付费用户核心功能完全受阻 | 4 评论，描述为 "Critical" |
| 9 | [#57190](https://github.com/openai/codex/issues/57190) macOS 重启后已有会话中 browser 误报禁用 | 浏览器自动化可靠性问题 | 24 评论 |
| 10 | [#49551](https://github.com/openai/codex/issues/49551) Dots 委派任务缺少 Chrome 工具（手动创建正常） | 子代理与主会话能力不一致，暴露工具注入缺陷 | 22 评论 / 10 👍 |

**其他值得注意**：[#38332](https://github.com/openai/codex/issues/38332) 周度配额重置日期漂移（第三次出现）；[#67604](https://github.com/openai/codex/issues/67604) MXC 安全环境 0x8007000F 阻断 exec 与浏览器自动化。

---

## 四、重要 PR 进展（Top 10）

1. [#69975](https://github.com/openai/codex/pull/69975) **压缩 token 估算优化**：用预处理后的图片尺寸估算 token，避免小图触发过早 compaction
2. [#69968](https://github.com/openai/codex/pull/69968) **历史索引损坏恢复**：从已保存的 rollout 重建损坏的 SQLite 线程历史索引，修复分页恢复被阻断的问题
3. [#69954](https://github.com/openai/codex/pull/69954) **登出清理 Gateway OAuth 会话**：防止旧凭证在登出后复活会话，安全相关
4. [#69934](https://github.com/openai/codex/pull/69934) **新增 `--auth-credentials-store` 启动选项**：支持 file/keyring/auto/ephemeral 凭证存储选择
5. [#69926](https://github.com/openai/codex/pull/69926) **TUI 侧栏文件夹浏览**：Enter 进入子目录、Backspace 返回，完整的本地文件导航体验
6. [#69936](https://github.com/openai/codex/pull/69936) **本地 TUI 聊天引用 Cloud 任务**：@ 提及可读取关联的云端任务，且线程链接不授予访问权（权限设计谨慎）
7. [#69938](https://github.com/openai/codex/pull/69938) **Linux 沙箱并行优化**：不可读 glob 复检改为多线程（上限 12），缩短挂载检查耗时
8. [#69961](https://github.com/openai/codex/pull/69961) **旧 daemon 模型列表说明**：模型选择器显示 server/CLI 版本差异，指引 `/daemon` 更新——直接回应“为什么看不到新模型”类问题
9. [#69973](https://github.com/openai/codex/pull/69973) + [#69937](https://github.com/openai/codex/pull/69937) **插件发现缓存失效修复**：解决其他线程安装插件后缓存不同步的问题
10. [#69942](https://github.com/openai/codex/pull/69942) **Daybreak 偏好在后台任务中生效**：后台 turn 尊重用户的访问程序偏好，避免静默切换访问模式

---

## 五、功能需求趋势

- **Windows 平台稳定性**：今日 30 条热门 Issue 中约 12 条涉及 windows-os，覆盖沙箱、MSIX、内存泄漏、安装器（[#28321](https://github.com/openai/codex/issues/28321) winget 别名缺失）——最突出的需求方向
- **Skydive / Computer Use 集成**：新组件 Skydive 上线即出问题，同时社区提出正向需求，如 [#68062](https://github.com/openai/codex/issues/68062) 希望将桌面 UI 任务委派给 Skydive
- **模型选择透明度**：subagent 模型支持、静默降级、daemon 版本差异导致的模型列表问题集中出现
- **TUI/CLI 工作流打磨**：文件夹浏览、重命名建议、建议 prompt 重新生成（[#54317](https://github.com/openai/codex/issues/54317)）等细节体验诉求
- **计费与配额可见性**：配额重置漂移、静默 credit 消耗、5x 降级争议，用户强烈要求用量可审计

---

## 六、开发者关注点（痛点总结）

1. **Windows 沙箱/提权链路脆弱**：`CreateProcessWithLogonW`、`CreateProcessSecurityEnvironment`、admin token 保留（[#46018](https://github.com/openai/codex/issues/46018)）多处断裂，且每次 MSIX 更新易引入回归
2. **NtFC 内核泄漏未根治**：跨多个版本（26.1027 → 26.1201）持续复现，AppData junction 重定向场景加剧，用户需杀进程止损
3. **静默降级与失控消耗**：模型降级不提示、重连循环烧 credits，付费用户信任受损——建议关注官方对 #69123 和 #69963 的回应
4. **长驻 daemon 版本漂移**：磁盘升级后内存中 daemon 仍是旧版，引发模型列表、行为不一致（#69963 根因之一），PR #69961 是缓解方向
5. **会话状态可靠性**：rollout 迁移、历史索引损坏、线程列表 UI 异常（[#60212](https://github.com/openai/codex/issues/60212)）表明本地状态管理仍需加固

**今日整体判断**：开发节奏健康（PR 合并与版本发布高频），但 Windows 桌面端质量欠账明显，建议 Windows 用户暂缓跟进 26.1215 MSIX 更新，等待沙箱回归修复。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-22

## 今日速览

今日无新版本发布，社区动态以 Bug 修复和功能补丁为主。一个值得注意的高优先级安全修复（[#30996](https://github.com/google-gemini/gemini-cli/pull/30996)）修掉了 shell 沙箱拒绝检查中 `exitCode` 判空逻辑错误；同时官方维护者提交了针对“子代理恢复掩盖真实终止原因”问题（[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)）的修复 PR（[#30994](https://github.com/google-gemini/gemini-cli/pull/30994)）。ACP 协议相关的 Issue/PR 活跃度显著上升，多个进程生命周期与配置加载问题正在被集中修复。

## 版本发布

过去 24 小时无新 Release。（相关背景：0.74.1 因 esbuild 打包膨胀问题携带了 70.4 MB 无用 chunk，修复 PR #30978 已合并。）

## 社区热点 Issues

1. **[#26116](https://github.com/google-gemini/gemini-cli/issues/26116) 思维死循环长达数小时** — P1 级核心 Bug：模型陷入 thinking loop，2 分钟任务跑 2 小时，最新版本引入的回归。16 条评论、多次复现，是本周影响面最大的可用性问题，已标 Stale 待复测。

2. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) 子代理 MAX_TURNS 中断被伪装成 GOAL 成功** — P1：`codebase_investigator` 达到轮次上限后报告 `success`，掩盖了真实的失败。官方已提交配套修复 PR #30994，进入修复倒计时。

3. **[#30816](https://github.com/google-gemini/gemini-cli/issues/30816) ACP stdio 关闭泄漏进程** — EOF 关闭管道时 `agent.dispose()` 未被调用，gemini 进程与 MCP 子进程永久挂起。直接对应 PR #30818，ACP/IDE 集成用户受影响明显。

4. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) 工具数 >128 触发 API 400 错误** — P2：大量 MCP 工具注册时直接崩溃。对应 PR #30934（截断至 128 个 function declarations），重度 MCP 用户的核心痛点。

5. **[#30834](https://github.com/google-gemini/gemini-cli/issues/30834) /rewind 无法回滚 CRLF 文件写入** — write_file 不记录换行符类型导致 Smart revert 失败。PR #30839 已跟进，属典型跨平台细节缺陷。

6. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) 模型几乎不主动调用 skills 和子代理** — P2：即使任务高度相关，模型也不会自主使用自定义 skill，需显式指令。反映工具选择策略是当前 Agent 行为的短板。

7. **[#29842](https://github.com/google-gemini/gemini-cli/issues/29842) functionCall 流式中断导致历史回滚与孤儿 functionResponse** — 连接断开后工具照常执行但对话历史被回滚，下一轮请求携带悬空响应，上下文一致性风险高。

8. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) GSD output hook 导致 CLI 崩溃** — P1：`get-shit-done` 模式输出摘要时反复崩溃。

9. **[#29863](https://github.com/google-gemini/gemini-cli/issues/29863) 路径含 node_modules 时误报“越出工作区”** — 文件系统工具对 node_modules 路径的沙箱判断有误，前端项目日常使用中频繁踩中。

10. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) AST 感知的读取/搜索/代码库映射评估** — P2 Epic：探索用 AST 精确定位方法边界、减少 token 噪声，是 Agent 上下文效率方向的重要投资，关注度 7 评论。

## 重要 PR 进展

1. **[#30996](https://github.com/google-gemini/gemini-cli/pull/30996) [P1/安全] 修复沙箱拒绝判空逻辑** — `exitCode !== undefined` 改为 `!== null`，修正后台运行命令被误判拒绝的问题。

2. **[#30994](https://github.com/google-gemini/gemini-cli/pull/30994) [P1] 保留子代理真实终止原因** — 恢复轮次不再把 MAX_TURNS/TIMEOUT/ERROR 覆写为 GOAL，直接修 #22323。

3. **[#30934](https://github.com/google-gemini/gemini-cli/pull/30934) [P2] function declarations 截断至 128** — 解决工具过多时的 Gemini API 400 错误（#24246）。

4. **[#30991](https://github.com/google-gemini/gemini-cli/pull/30991) [P1/安全] 剥离影响执行的 GIT_* 环境变量** — 防止 `.env` 注入 GIT_*/SSH_ASKPASS 篡改内部 git 调用，供应链安全加固。

5. **[#30978](https://github.com/google-gemini/gemini-cli/pull/30978) [P0/已关闭] esbuild 前清理 bundle/** — 修复 0.74.1 携带 70.4 MB 无用 chunk 及 nightly 发布失败，已合并。

6. **[#30818](https://github.com/google-gemini/gemini-cli/pull/30818) ACP EOF 时正确 dispose agent** — 修 #30816，关闭 stdio 管道后进程与 MCP 子进程可正常退出。

7. **[#30817](https://github.com/google-gemini/gemini-cli/pull/30817) session/load 恢复加载工作区配置** — 修 #30815：IDE 从非工作区目录启动时不再丢失 `.gemini/settings.json`。

8. **[#30839](https://github.com/google-gemini/gemini-cli/pull/30839) write_file 结果记录换行符类型** — 修 #30834 的 CRLF 回滚失败问题。

9. **[#30833](https://github.com/google-gemini/gemini-cli/pull/30833) shell 工具保留登录 shell 包装** — `bash -lc` 恢复读取 profile 文件，nvm/rbenv/pyenv/Homebrew 环境的 PATH 可用。

10. **[#30995](https://github.com/google-gemini/gemini-cli/pull/30995) [P1] 加固链式 E2E 工作流** — 上下文校验、权限与 fork 门控强化，防止外部 fork 触发不可信 CI 执行。

## 功能需求趋势

- **Agent 行为与自主性**：占据绝对主导。子代理可靠性（终止原因、恢复机制、并行协作 #18287）、模型自主调用 skills/子代理的意愿（#21968）、破坏性操作防护（#22672）是三大主线。
- **上下文与 token 效率**：AST 感知工具（#22745/#22746）、"Tactful Extraction" 精准读取（#19561）、持久化任务追踪替代 WriteToDo（#18836），反映社区对 context 膨胀的持续焦虑。
- **ACP / IDE 集成**：12 月新增 Issue 集中在 ACP 进程生命周期、配置加载、认证持久化，是最活跃的新兴方向。
- **底层执行能力**：零依赖 OS 沙箱 + bash 原生亲和（#19873）、MCP OAuth 跨域端点（#30992）等系统层改进。

## 开发者关注点

1. **稳定性回归是最大痛点**：思维死循环（#26116）、崩溃（#22186）、交互提示卡死（#22465）等可用性问题评论量最高，用户对“新版本变慢/变差”容忍度低。
2. **沙箱与安全边界**：路径误判（#29863）、命令替换硬阻塞浪费 token（#27400）、GIT_* 注入等，安全机制频繁与日常开发工作流冲突，需要更智能而非一刀切的策略。
3. **工具/MCP 生态规模化**：工具超 128 即崩溃暴露了 Agent 对大规模工具集的适配不足，重度 MCP 用户首当其冲。
4. **可观测性与可评估性缺失**：社区呼吁子代理轨迹可通过 `/chat share` 查看（#22598）、建立子代理 eval 体系（#22601），调试 Agent 行为目前门槛过高。
5. **跨平台细节**：CRLF（#30834）、Wayland browser agent 失败（#21983）表明 Windows/Linux 适配仍有明显长尾。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-22** | 数据来源：[github/copilot-cli](https://github.com/github/copilot-cli)

---

## 📌 今日速览

过去 24 小时内 Copilot CLI 连发三个版本（v1.0.130-0/-1/-2），新增 Claude Opus 5.6 与 Sonnet 5.6 支持、捆绑技能直连及 Flex 低成本服务层。社区反馈集中在 1.0.128/1.0.130 的回归问题：macOS Intel 架构 SIGSEGV 崩溃、插件技能 frontmatter 校验过严等。MCP 认证与权限模型仍是讨论热点。

---

## 🚀 版本发布

### v1.0.130-2（最新）
- **新增**：支持 Claude Opus 5.6 与 Claude Sonnet 5.6
- **改进**：Assisted Permissions 更快批准常规操作，减少手动确认频率；当 shell 环境可能加载无法展示的启动代码时，会审查脚本内容

### v1.0.130-1
- 修复与变更（常规修复版本）

### v1.0.130-0
- **新增**：Copilot Connector 连接后可在 CLI 中直接使用捆绑技能（如 `/workiqmcp`）
- **新增**：prompt 模式（`-p`）支持 `--service-tier flex`，在支持的模型上以更低成本发起请求，含可配置超时及可选的标准层回退

---

## 🔥 社区热点 Issues

1. **[#4438](https://github.com/github/copilot-cli/issues/4438) [OPEN] `disable-model-invocation: true` 使技能完全不可达**
   配置该字段的技能既不能被模型调用，也无法手动调用（`Skill not found`），与字段语义相悖。18 条评论、23 👍，是技能系统最受关注的 bug。

2. **[#5774](https://github.com/github/copilot-cli/issues/5774) [CLOSED] 1.0.128 回归：插件技能加载失败**
   严格校验拒绝了 VS Code 官方文档中记载的 `user-invocable`、`argument-hint` 字段，导致插件技能大面积失效。已修复，说明团队对 1.0.128 的回归响应及时。

3. **[#5827](https://github.com/github/copilot-cli/issues/5827) [OPEN] macOS Intel x64 原生二进制 SIGSEGV 崩溃**
   1.0.129 与 1.0.130-1 均崩溃，1.0.126 正常，Intel Mac 用户目前被阻塞在旧版本，需优先关注。

4. **[#5762](https://github.com/github/copilot-cli/issues/5762) [OPEN] `@` 导入展开后未去重，指令文件重复加载**
   典型场景：`CLAUDE.md` 内仅含 `@AGENTS.md`，导致 AGENTS.md 加载两次，浪费上下文并可能造成指令重复执行。双工具共存仓库的普遍问题。

5. **[#5799](https://github.com/github/copilot-cli/issues/5799) [OPEN] 恢复会话后残留旧 MCP 身份**
   切换 Entra 账号后 resume 的会话仍以旧账号身份发送 Dataverse 读取请求，存在潜在数据边界风险。

6. **[#5794](https://github.com/github/copilot-cli/issues/5794) [OPEN] 沙箱 CA 重复导致 macOS git/curl 报错**
   CA 同时存在于 Keychain 和 bundle 中，沙箱内 `git fetch`/`curl` 报 "cert already in hash table"。

7. **[#5806](https://github.com/github/copilot-cli/issues/5806) [OPEN] MCP Entra 登录忽略 RFC 9728 元数据**
   Entra fast path 始终签发默认 `/v2.0` token，不使用服务器通告的授权端点，可能违反 Entra ID 的租户隔离期望。

8. **[#5830](https://github.com/github/copilot-cli/issues/5830) [OPEN] MCP 来源技能的权限模型不一致**
   同一任务用 MCP 工具一次审批即可，用技能却需三次审批，阻碍技能的实际采用。

9. **[#5834](https://github.com/github/copilot-cli/issues/5834) [OPEN] `allowManagedMcpServersOnly` 阻止托管插件的 MCP 服务器**
   企业管理策略行为与文档不符，影响托管部署场景。

10. **[#5823](https://github.com/github/copilot-cli/issues/5823) [OPEN] 异步后台 shell 完成通知被长任务阻塞**
    并发 async 命令时，短命令完成通知要等长命令也结束才触发，影响自动化工作流。

其他值得注意：[#5822](https://github.com/github/copilot-cli/issues/5822) 后台子代理偶尔无工具可用（`availableToolCount: 0`）、[#5829](https://github.com/github/copilot-cli/issues/5829) BYOK 模型 resume 后 `--reasoning-effort` 被重置为 medium、[#5826](https://github.com/github/copilot-cli/issues/5826) 请求插件语义化版本固定（pin）。

---

## 🔀 重要 PR 进展

本周期仅 1 条活跃 PR：

- **[#4770](https://github.com/github/copilot-cli/pull/4770) [OPEN] 文档化 WebSocket responses 退出机制**
  作者 @1fanwang。当网络阻断 WebSocket 或出现 "400 input item ID does not belong to this connection" 错误时，用户缺乏文档化的逃生通道，此 PR 补充该配置文档。反映了社区对传输层可观测与可控性的需求。

> 📎 注：过去 24 小时仅 1 条 PR 更新，推测团队工作集中在近期连发的三个 release 上。

---

## 📈 功能需求趋势

1. **MCP 生态深化**：身份切换（#5799）、Entra 合规（#5806）、懒加载（#2901）、托管策略（#5834）、权限一致性（#5830）——MCP 相关议题占比最高，且从“能不能连”演进到“怎么连得安全、快、可控”。
2. **权限与安全体验**：Assisted Permissions 在新版本中明显增强，但社区对审批粒度（#5830、#5828）和沙箱证书管理（#5794）仍有持续诉求。
3. **成本控制**：Flex service tier（v1.0.130-0）和 BYOK 支持（#5829）表明社区对降低 token 成本的强烈兴趣。
4. **技能系统成熟度**：frontmatter 兼容性（#5774）、可发现性（#4438）、MCP 技能权限——技能作为新能力交付单元，其规范一致性是当前最大痛点。
5. **跨设备/会话管理**：#5825（设备身份 REST API）、#5833（remote on 失败）显示多设备协作场景需求上升。

---

## ⚠️ 开发者关注点

- **升级风险**：1.0.128 引入的严格校验与 1.0.129+ 的 Intel 崩溃提醒团队，**多架构回归测试覆盖不足**，建议升级前查看 release notes 中已知问题。
- **企业部署摩擦**：managed-settings、Entra 租户隔离、沙箱 CA 等企业功能与文档/实际行为存在偏差，是 IT 管理员的主要痛点。
- **上下文浪费**：指令文件重复加载（#5762）会静默消耗 context window，长会话用户应留意。
- **会话状态一致性**：resume 后身份残留（#5799）、参数重置（#5829）表明会话快照恢复逻辑是 bug 高发区。

---

*本日报基于过去 24 小时公开 GitHub 数据自动汇总，仅供参考。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-22

## 📌 今日速览

OpenCode 发布了全新 Rust 终端客户端 `opencode-native` 的第 7 个预览版（cli-rs-v0.1.0-preview.7），原生客户端加速走向成熟。社区贡献者 @Hona 今日密集合入十余个桌面端性能与安全修复 PR，覆盖 UI 线程卡顿、哈希安全、日志脱敏等多个方向。此外，Bedrock 兼容性、免费层配额等长期问题持续获得社区关注。

---

## 🚀 版本发布

### cli-rs-v0.1.0-preview.7: opencode-native
- 全新 Rust 编写的终端客户端，外观与操作体验与现有 `opencode` TUI 一致，复用同一 server（随包附带）
- 目前为 preview 阶段，已在 Linux x64 验证；macOS / Windows / Linux arm64 以相同方式构建
- [Release 链接](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7)

---

## 🔥 社区热点 Issues（Top 10）

1. **[#59387] zen 免费层问题汇总帖（501 评论）**
   免费层「额度用尽但重置永不发生」等问题持续发酵，是社区声量最大的单帖，官方将其设为集中上报入口。
   [链接](https://github.com/anomalyco/opencode/issues/59387)

2. **[#37844] core：缓存 Location 导致 MCP 子进程成倍堆积**
   性能/资源问题，一个健康服务快照下发现约 10 组重复 MCP 进程组。对长时间运行的服务端用户影响显著，已标记为 2.0 核心问题。
   [链接](https://github.com/anomalyco/opencode/issues/37844)

3. **[#53465] API 返回已解析的明文凭证**
   安全问题：`{env:ACME_API_KEY}` 形式的密钥配置在 `/api/model`、`/api/config` 等接口中被解析成字面值返回，绕过了磁盘配置文件的安全设计。
   [链接](https://github.com/anomalyco/opencode/issues/53465)

4. **[#50761] opencode-go 路由依赖的上下文限制导致长会话偶发 HTTP 400**
   同一模型由多个上游提供但上下文限制不同，长会话是否失败取决于路由，问题间歇性出现，排查成本高。
   [链接](https://github.com/anomalyco/opencode/issues/50761)

5. **[#74760] iOS PWA 冷启动 splash 崩溃（panic）**
   20 分钟内复现 3 次，属桌面/Web 团队需紧急关注的稳定性问题。
   [链接](https://github.com/anomalyco/opencode/issues/74760)

6. **[#62711] 恢复 Ollama 会话时启动报 ModelUnavailable**
   已复现，影响本地模型用户的会话连续性。
   [链接](https://github.com/anomalyco/opencode/issues/62711)

7. **[#74792] `provider` vs `providers` 配置键不匹配引发静默回退**
   使用复数键配置 lmstudio 等自定义 provider 时被静默忽略，报出误导性的 ECONNREFUSED / baseURL 错误——典型的“错误信息指向错误方向”陷阱。
   [链接](https://github.com/anomalyco/opencode/issues/74792)

8. **[#74827] models.dev 错误响应可能清空可用目录**
   一次坏响应即可将可用 provider 目录替换为空，且 ETag 被缓存，离线重启后仍为空。健壮性问题值得注意。
   [链接](https://github.com/anomalyco/opencode/issues/74827)

9. **[#74834] 图片数量超限的错误未被识别，恢复机制失效**
   abliteration.ai 的超限报错文案不在 `provider-error.ts` 的分类范围内，导致“丢弃旧图重试”恢复逻辑不触发，会话卡死。
   [链接](https://github.com/anomalyco/opencode/issues/74834)

10. **[#74852] Desktop 插件 `Process.WriteBytes(bytes, true)` 未关闭子进程 stdin**
    API 文档与实现不符，依赖 stdin EOF 的子进程会阻塞直至超时被杀。
    [链接](https://github.com/anomalyco/opencode/issues/74852)

其他值得留意：#72929（工具调用挂起 101 分钟后随用户交互立即执行，已关闭）、#72277（子代理仍在运行却提前显示完成）、#74679（`--session` 恢复会话为空，已关闭）。

---

## 🔧 重要 PR 进展（Top 10）

1. **[#74911] fix(desktop): 为 20 处不可信 wire-key 哈希表切换 SipHash**
   防御 DoS 类哈希碰撞攻击，覆盖 17 个文件，安全加固。
   [链接](https://github.com/anomalyco/opencode/pull/74911)

2. **[#74907] fix(desktop): export-logs 全量脱敏 JSON 对象键**
   修复 PII 脱敏预过滤只检查 `/`、`\`、`://`、`@` 的漏洞，键名本身也可能含敏感信息。
   [链接](https://github.com/anomalyco/opencode/pull/74907)

3. **[#74894] perf(desktop): 消除每 2.05 秒一次的 ~1ms UI 线程抖动**
   ColdPackInspector 由 HashMap 重建改为目录查找。
   [链接](https://github.com/anomalyco/opencode/pull/74894)

4. **[#74898] perf(desktop): 浏览器历史 SQLite 写入与 WAL checkpoint 移出 UI 线程**
   解决页面加载/标题更新时的可见卡顿。
   [链接](https://github.com/anomalyco/opencode/pull/74898)

5. **[#74897] perf(desktop): browser.poll 共享 800µs 帧切片预算**
   修复同帧多轮 poll 各自重启 4ms 时间片造成的多毫秒级帧停滞。
   [链接](https://github.com/anomalyco/opencode/pull/74897)

6. **[#74910] perf(desktop): 桌面 guardrails 检查提速 2–3.5×**
   arch-check / tables-check 单遍扫描 + 32 位 FNV-1a，输出与退出码完全一致，直接加快所有桌面 PR 的 CI。
   [链接](https://github.com/anomalyco/opencode/pull/74910)

7. **[#74908] perf(desktop): 工具画廊查找与 dedup 去二次方化**
   长助手回合（大量工具调用/图片/shell）渲染不再有 O(n²) 行为。
   [链接](https://github.com/anomalyco/opencode/pull/74908)

8. **[#74896] / [#74901] fix(core): Bedrock 别名不再向其他请求体注入 AWS region**
   双 PR（人工 + bot）同日修复 #74895，canonical 继承时过滤 AWS 连接设置。
   [链接](https://github.com/anomalyco/opencode/pull/74896)

9. **[#66707] fix(server): `GET /api/vcs` 不再冷启动整个 Location（含 MCP）**
   只读取 Git/Mercurial 元数据，避免重量级初始化。
   [链接](https://github.com/anomalyco/opencode/pull/66707)

10. **[#74882] fix(core): Claude web 搜索在空文件夹中执行**
    此前 Claude Code 会用 `rg` 列出整个 temp 目录，已修复。
    [链接](https://github.com/anomalyco/opencode/pull/74882)

另有 [#74904](https://github.com/anomalyco/opencode/pull/74904)（NVDA 实测后的屏幕阅读器 browse 模式打磨）与 [#67111](https://github.com/anomalyco/opencode/pull/67111)（machine links 可恢复、relays 改为 opt-in）持续演进中。

---

## 📈 功能需求趋势

- **桌面端体验打磨成为重心**：今日 30 个热点 Issue 中约半数来自 Desktop v2.6.6（macOS/Linux/Windows/iOS PWA），用户在快速迭代中暴露大量 UI 细节问题（侧栏闪烁、tab 拖拽、状态指示器、过滤器点击区域等）
- **插件与嵌入式 API 走深**：`Process.WriteBytes`、`@` 提及插件、`OPENCODE_CONFIG_CONTENT` 配置权威性（#45492）——社区正在把 OpenCode 当作可编程平台使用
- **可访问性（a11y）投入显性化**：屏幕阅读器 browse 模式、NVDA 联调 PR 出现，且 Linux PRIMARY selection（#43176）、大字号 TUI 可读性（#37173）等需求持续积累
- **多 Provider 兼容性**：Bedrock、Ollama、lmstudio、abliteration.ai 等第三方 provider 的边缘行为是 bug 高发区
- **原生 Rust 客户端线**：opencode-native 预览版节奏稳定，预计将成为 TUI 的长期替代

---

## 🎯 开发者关注点（痛点总结）

1. **错误信息可诊断性差**：多个 issue 的共同主题——web 搜索失败无具体原因（#70496）、`providers` 键静默回退（#74792）、路由依赖的 400 错误（#50761）。社区强烈期望“报错时告诉用户下一步该做什么”
2. **长期运行/恢复场景不可靠**：MCP 进程堆积（#37844）、会话恢复 ModelUnavailable（#62711）、`--session` 恢复为空（#74679）、工具调用挂起直至用户交互（#72929）——“放着不管就出问题”是信任杀手
3. **免费层/订阅体验**：501 评论的 mega-thread 表明配额重置失败等问题直接影响用户留存
4. **性能工程已进入毫秒级**：@Hona 的系列 PR 追踪 1–3ms 级 UI 抖动，说明基础性能已优化到深水区，但长会话/多子代理场景仍有 O(n²) 渲染问题
5. **安全细节**：凭证通过 API 泄露（#53465）、日志脱敏漏洞、哈希碰撞防护——建议自部署用户尽快关注 #53465 并避免将 API 端口暴露给不可信网络

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-22

## 1. 今日速览

今日无新版本发布，社区活动集中在 `qwen serve` / Web Shell 的性能优化与 Managed Agent 架构演进上。@wenshao 延续高产节奏，一天内推进十余个性能与功能 PR（会话列表缓存、GraphQL 单次调用决策、SSH worktree 支持等）。同时 CI 稳定性问题依旧突出——#20732（159 条评论）等 CI 失败工单持续占据讨论榜首，两个新的 P1 级用户侧 Bug（cron 任务重复投递、Windows 会话录制失效）值得关注。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI | 159 条评论，持续一周未关闭，CI 无法定位失败测试，反映主干 CI 的稳定性债务已较严重 |
| 2 | [#17734](https://github.com/QwenLM/qwen-code/issues/17734) Managed Agent loop verification 失败 | 83 条评论后今日关闭，长周期 CI 工单终于收敛 |
| 3 | [#20962](https://github.com/QwenLM/qwen-code/issues/20962) Managed Agent per-Turn Session 锁压测提案 | 34 条评论，"测量优先"的并发锁方案设计精细，衍生出 #21254 等系列性能工单 |
| 4 | [#21268](https://github.com/QwenLM/qwen-code/issues/21268) 评估 Bun AOT 加速 CLI/ACP 冷启动 | 22 条评论，P3 性能提案，聚焦冷启动延迟与内存占用，是 Bun 迁移讨论的延续（#11607 后续） |
| 5 | [#18621](https://github.com/QwenLM/qwen-code/issues/18621) Deny 规则/审批/PreToolUse 钩子可被九种方式绕过 | P1 安全漏洞，路径 deny 规则不覆盖 MCP 工具等，安全模型存在系统性缺口 |
| 6 | [#16514](https://github.com/QwenLM/qwen-code/issues/16514) 外部 PR CI 用一次性隔离 Runner | P1 安全项，防止贡献者控制的自托管 CI 暴露宿主机凭据 |
| 7 | [#21825](https://github.com/QwenLM/qwen-code/issues/21825) 已删除 cron 任务提示词反复投递 | P1 新 Bug：`cron_delete` 后 20 分钟内仍收到 12+ 次用户轮投递，通知队列溢出所致 |
| 8 | [#21828](https://github.com/QwenLM/qwen-code/issues/21828) Windows no-follow 身份守卫恒失败 | P1 新 Bug：stat 与 fstat 的 dev 值不一致导致会话录制与 auto-memory 在 Windows 上全面失效 |
| 9 | [#21400](https://github.com/QwenLM/qwen-code/issues/21400) 可配置流中断重试预算 | P2 核心功能：流式传输中途断连后的重放/续传策略，改善弱网体验 |
| 10 | [#21805](https://github.com/QwenLM/qwen-code/issues/21805) 历史超窗时的分块压缩 | P2 新提案：compaction 模型窗口放不下时的分阶段压缩路径，解决长会话痛点 |

## 4. 重要 PR 进展

| # | PR | 内容 |
|---|----|------|
| 1 | [#21783](https://github.com/QwenLM/qwen-code/pull/21783) | 会话列表持久化 overlay + 客户端请求去重，附完整前后性能证据图 |
| 2 | [#21785](https://github.com/QwenLM/qwen-code/pull/21785) | GraphQL 单次调用 PR 决策、SWR/ETag 读路由、bindings 扫描缓存 |
| 3 | [#21766](https://github.com/QwenLM/qwen-code/pull/21766) | Managed Agent 支持 SSH_LOCAL 存储上的每会话 Git worktree 隔离 |
| 4 | [#21784](https://github.com/QwenLM/qwen-code/pull/21784) | 工作区会话 bootstrap 缓存与 session_register 重载去重，加速会话加载 |
| 5 | [#21786](https://github.com/QwenLM/qwen-code/pull/21786) | 修复 git-ignore 缓存绕过、稳定 transcript 304、turn-index 重放去重 |
| 6 | [#21824](https://github.com/QwenLM/qwen-code/pull/21824) | 发布门禁遇 GitHub compare 300 文件上限时回退本地 git diff，避免误判失败 |
| 7 | [#21799](https://github.com/QwenLM/qwen-code/pull/21799) | #21321 评审跟进：SSRF 守卫、部分持久化、编辑对话框修复 |
| 8 | [#20718](https://github.com/QwenLM/qwen-code/pull/20718) | Web Shell 展示会话模型历史，可零足迹切回上一模型 |
| 9 | [#17296](https://github.com/QwenLM/qwen-code/pull/17296) | daemon 直接 git/版本探测 spawn 补齐 `windowsHide: true`（9 处） |
| 10 | [#21833](https://github.com/QwenLM/qwen-code/pull/21833) | 32 MiB 压缩候选重组上限回归测试（已合并关闭） |

## 5. 功能需求趋势

- **性能与延迟优化（最热）**：Bun AOT 冷启动（#21268）、锁粒度压测（#20962）、后台预压缩（#20769）、流式回复间隔（#21254）、分块压缩（#21805）——大量需求聚焦会话生命周期各环节的开销。
- **Managed Agent / serve 架构演进**：多逻辑工作区共享存储（#21793）、Android 官方伴侣客户端（#11704）、serve 独立包拆分（#19476，P1 in-progress）。
- **安全加固**：外部 PR CI 隔离（#16514）、权限绕过修复（#18621）。
- **可靠性与容错**：流中断重试预算（#21400）、弱网下的 Web Shell 静态资源投递。

## 6. 开发者关注点

1. **CI 稳定性是最大痛点**：头部 10 条 Issue 中 8 条为 CI 失败工单，"no test identified" 类失败反复出现，主干可靠性消耗了大量维护精力（相关补救：#21824、#21372 自动 Draft 修复工作流）。
2. **Windows 平台体验欠佳**：#21828（录制失效）、#21821（文件读取 404 仍输出结论）显示 Windows 路径/文件身份处理存在系统性问题。
3. **长会话管理**：压缩窗口超限、session retirement 测试失败、会话列表轮询开销等，反映用户在长上下文场景下遇到的实际瓶颈。
4. **弱网/断连韧性**：流式传输中途断连的重放与续传是明确的高频需求。
5. **安全边界待补**：权限规则对 MCP 工具的覆盖缺口需要优先修复。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*