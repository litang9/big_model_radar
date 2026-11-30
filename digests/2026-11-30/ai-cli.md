# AI CLI 工具社区动态日报 2026-11-30

> 生成时间: 2026-11-30 01:55 UTC | 覆盖工具: 7 个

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

# AI CLI 工具生态横向对比分析报告 · 2026-11-30

## 1. 生态全景

当前 AI CLI 工具已从“终端里的补全助手”全面演化为**多端 Agent 平台**（Desktop、iOS、远程会话、语音交互成为标配竞争面）。**MCP/连接器生态的可靠性**（OAuth、多账户、事件订阅）取代模型能力成为第一痛点来源。同时，各工具普遍进入**多 Agent 编排时代**（swarm、subagent、Automations、Hosted Harness），但 subagent 可靠性与安全边界问题集中暴露。商业层面的**免费层/配额透明度**纠纷正在成为影响用户留存的新变量。

## 2. 各工具活跃度对比

| 工具 | Issue 更新 | PR 更新 | Release | 当日核心事件 |
|---|---|---|---|---|
| Claude Code | ~17+ 热点 issue | 1 | 无 | Connector 多账户需求持续发酵（506👍/329 评论），PR 流水近乎停滞 |
| OpenAI Codex | ~10 热点 issue | 10+（多数已关闭） | 无 | TUI 配置层系统性重构合入；Windows 回归 9 天未解 |
| Gemini CLI | ~10 热点 issue | 10+ | 无 | Subagent 可靠性 P1 问题集中；社区 PR 密集但多为边缘修复 |
| Copilot CLI | ~47 条更新 | 0 | 无 | 讨论 70% 聚焦 MCP 认证；无 PR 活动 |
| Kimi Code CLI | 0 | 0 | 无 | 完全静默 |
| OpenCode | ~10 热点 issue | 10+ | **v2.4.3** | Desktop Automations 落地；沙箱逃逸安全修复合入 |
| Qwen Code | ~39 条更新 | ~50 条更新 | **v0.29.1** | work-pull 调度交付；CI 可靠性成最大痛点 |

**观察**：Qwen Code（89 条活动）与 Copilot CLI（47 条更新）在原始互动量上领先；Claude Code 单 issue 热度极高（506👍 为全生态之最）但工程产出停滞；OpenCode 与 Qwen Code 是唯二发布版本的工具，迭代节奏最快。

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **MCP/连接器 OAuth 与生命周期** | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Qwen Code（全部） | token 后台刷新丢失（Gemini #29577、Copilot #4929）、scope 缺失（Claude #110197）、掉线不重试（Copilot #4598）、URL 强制改写（OpenCode #67182）、OAuth DCR 兼容（Qwen #18694）——**这是全生态第一大共性痛点** |
| **Subagent/后台 Agent 可靠性** | Claude Code、Gemini CLI、Copilot CLI、OpenCode | 虚假成功上报（Gemini #22323）、无限挂起（Gemini #21409、Copilot #4850）、token 空转烧钱（Claude #112735、Codex #64647） |
| **上下文/token 效率** | Gemini CLI、Copilot CLI、Claude Code、OpenCode | 系统+工具定义挤占 73% 窗口（Copilot #3539）、36.6k tokens/turn 基线（Gemini）、AST 精准读取提案 |
| **沙箱与安全边界** | Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code | Linux seccomp 回归（Claude）、macOS 强制禁网（Codex）、只读模式多路径绕过（OpenCode #67049）、AUTO 信任绕过分类器（Qwen #17854）、沙箱逃逸修复（OpenCode #67211） |
| **Windows 平台质量** | Codex、Copilot CLI、OpenCode | Codex 热点 issue 1/3 带 windows 标签、cmd.exe TUI 卡死（OpenCode #67191）、UAC 反复弹窗 |
| **国际化/非英语体验** | Claude Code、Copilot CLI、Qwen Code | zh-CN 本地化（Copilot，今日最高👍）、日语 IME（Claude）、多字节身份泄露（Qwen #18625） |
| **远程/多端会话一致性** | Claude Code、Codex、OpenCode、Qwen Code | SSH 断线丢会话、iOS/桌面数据不同步、跨客户端状态漂移 |

## 4. 差异化定位分析

- **Claude Code**：**连接器生态 + 移动办公**路线，重度企业用户（多租户、多账户）是声量主体；痛点集中于信任问题（静默覆盖设置、自更新无视配置）。产品成熟但社区工程响应最弱（1 个 PR）。
- **OpenAI Codex**：**桌面 IDE 化 + 订阅分层（Plus/Pro/Max）体验**，回归管理是短板（11.21 更新 9 天未解）；工程侧正在系统性重构 TUI 配置层与安全审批链路（Guardian）。
- **Gemini CLI**：**开源社区驱动**模式，边缘体验修复大量来自外部 PR（WSL2、symlink、ACP）；探索方向偏“工具智能”（AST 感知、Tactful Extraction），与模型侧 Gemini 原生 bash 能力协同。
- **Copilot CLI**：**企业身份集成**是最重包袱（Entra ID、managed-settings、VS Code 联动），MCP 认证问题密度全生态最高；今日零 PR，工程闭环最弱。
- **OpenCode**：**产品迭代最快**（v2.4.3 + Desktop Automations + decision inbox），押注“Code Mode 多代理 swarm + 人机协作队列”方向，Code Mode 限制扩至 64 agents；但免费层信任危机（425 评论汇总帖）与 Windows 短板明显。
- **Qwen Code**：**基础设施工程化**最深（Hosted Harness、work-pull 调度、verify-pr 验证协议），社区出现高质量安全审计型贡献者，“proposal → 交付”闭环效率高；但 CI 可靠性自伤严重。
- **Kimi Code CLI**：24 小时完全静默，生态参与度最低。

## 5. 社区热度与成熟度

| 层级 | 工具 | 判断依据 |
|---|---|---|
| 高热度 + 快速迭代 | Qwen Code、OpenCode | 唯二发版，PR 合入密集，功能面持续扩张 |
| 高热度 + 成熟稳定期 | Claude Code、Codex | 单点热度极高但无发版，问题以回归/信任类为主，新增功能少 |
| 中热度 + 社区修补期 | Gemini CLI、Copilot CLI | 依赖外部贡献与 workaround，官方 triage 周期长（Gemini 约半数 issue 停在 need-retesting） |
| 低活跃 | Kimi Code CLI | 无活动信号 |

## 6. 值得关注的趋势信号

1. **“认证疲劳”是下一阶段迁移成本**：全生态 MCP OAuth 缺陷密集（7 个工具无一幸免），提示开发者在选型时应将**连接器健康度与重授权诊断能力**列为评估指标，而非只看模型能力。
2. **Agent 可信度危机催生“验证工程”**：Qwen 的 verify-pr 保真度协议、OpenCode 的 decision inbox、Codex 的 Guardian 归因诉求——行业正从“让 Agent 干活”转向“**验证 Agent 真干了**”。虚假成功上报（Gemini、Codex 压缩循环）是信任流失的直接诱因。
3. **多 Agent 编排上限竞赛开启**：OpenCode swarm 64 agents、Qwen Hosted Harness work-pull、Codex parallel tool calls——规模化编排成为新的护城河，但 subagent 生命周期管理仍是普遍短板。
4. **成本可见性成为合规级需求**：$500 无操作轮询、两天耗尽周配额、静默压缩循环——用户要求**行为级用量归因**，这对 build-vs-buy 决策者意味着：无预算护栏的多 Agent 系统不应进生产。
5. **静默变更是信任红线**：Claude 服务端实验覆盖用户设置、Codex 沙箱强制禁网无视配置——“无通知不变更”正成为社区共识性契约，开源/透明配置的工具（Gemini、OpenCode、Qwen）在此维度天然占优。
6. **Windows 与非英语市场是洼地**：三大工具的 Windows 问题占比 1/3，zh-CN 本地化获最高点赞——对工具厂商而言这是低成本差异化机会，对开发者则是选型时的实际摩擦来源。

**一句话总结**：当前选型的关键分水岭不在模型，而在**MCP 生态可靠性、Agent 行为可信度、成本可控性**三条工程基线——Qwen Code 与 OpenCode 在迭代速度上领先，Claude Code 与 Codex 在用户基数与单点需求深度上占优，Gemini CLI 与 Copilot CLI 需提升工程响应闭环。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-11-30 | 来源：github.com/anthropics/skills**

---

## 一、热门 Skills 排行（按关注度排序）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **security: 社区 Skill 仿冒官方命名空间** ([#492](https://github.com/anthropics/skills/issues/492)) | 非官方 Skill 以 `anthropic/` 命名空间分发 | 46 条评论，信任边界被滥用、权限提升风险，全库最高关注度 | OPEN |
| 2 | **org-wide 技能共享** ([#228](https://github.com/anthropics/skills/issues/228)) | 组织内共享 Skill 库 | 目前需 Slack 手动传 `.skill` 文件，社区强烈要求原生共享链接 | OPEN |
| 3 | **mcp-builder 修复** ([#1742](https://github.com/anthropics/skills/pull/1742)) | 适配 mcp>=2 的 `streamable_http_client` API 及自定义 header | MCP 2.0 破坏性变更的兼容性跟进，解决 #1668 | OPEN |
| 4 | **skill-creator 触发评估修复** ([#1298](https://github.com/anthropics/skills/pull/1298)) | 隔离 trigger evals、修复 Windows 兼容 | 直击社区两大痛点：#556（0% 触发率）与 #1352（并行 worker 假阴性） | OPEN |
| 5 | **新增 skills 集合：notion-spec + resume-auditor** ([#1245](https://github.com/anthropics/skills/pull/1245)) | Notion 规格转实施任务；简历量化审计 | 跨界 PR 同时提交两个生产力 Skill，持续更新至 10 月 | OPEN |
| 6 | **webapp-testing 安全修复** ([#1980](https://github.com/anthropics/skills/pull/1980)) | 移除 `shell=True`，消除命令注入（CWE-78） | 安全类修复活跃度显著上升 | OPEN |
| 7 | **claude-api 上下文爆炸** ([#1487](https://github.com/anthropics/skills/issues/1487)) | 单次调用注入 ~156k token | 内置 Skill 的 token 效率设计引发质疑 | OPEN |
| 8 | **文档技能快照澄清** ([#2108](https://github.com/anthropics/skills/pull/2108)) | 厘清 document skills 与 `~/.claude/skills/synced/` 同步关系 | 响应 #189 等重复安装困惑 | OPEN |

---

## 二、社区需求趋势

1. **Skill 触发可靠性**：`run_eval.py` 触发率为 0、并行 worker 假阴性（[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)）——社区最迫切的工程痛点，直接影响 Skill 可用性。
2. **组织级分发与治理**：org 内共享（#228）、命名空间安全（#492）——Skills 从个人走向团队/企业级部署的信号。
3. **Agent 记忆与推理质量**：compact-memory 符号化压缩记忆（[#1329](https://github.com/anthropics/skills/issues/1329)）、三段式推理质量门禁（[#1385](https://github.com/anthropics/skills/issues/1385)）——长会话 Agent 基础设施方向。
4. **文档处理深化**：docx 孤立评论检测、merge_runs XML 损坏（[#2018](https://github.com/anthropics/skills/issues/2018)）、xlsx 作用域 defined names——Office 类 Skill 仍是修复贡献最密集区。
5. **新兴场景**：Web3 合约审计（#1771）、Markdown 转视频（#1703）、HPC/Slurm 运维（#1615）、复古游戏开发（#525）——Skill 边界持续外扩。

---

## 三、高潜力待合并 Skills

- [#1298](https://github.com/anthropics/skills/pull/1298) — skill-creator eval 修复：解决多个高热度 Issue 的根因，合并优先级最高
- [#1742](https://github.com/anthropics/skills/pull/1742) — mcp-builder 适配 mcp>=2：阻塞下游 MCP 生态的关键兼容
- [#2019](https://github.com/anthropics/skills/pull/2019) — xlsx 外部链接风险误报修复（Fixes #2013）
- [#1245](https://github.com/anthropics/skills/pull/1245) — Notion spec→implementation：持续维护 4 个月，落地意愿强
- [#525](https://github.com/anthropics/skills/pull/525) — Pyxel 复古游戏开发：作者即框架作者，且 11 月仍在活跃更新
- 注：@gerardrecinto 一人贡献 #1975/#1976/#1977 三个精准 bugfix，均为低风险快速合并候选

---

## 四、生态洞察

**当前社区最集中的诉求：从「Skill 能用」转向「Skill 可信」——触发可靠性、命名空间安全、token 效率与组织级分发，标志着 Skills 生态正从个人实验期迈入企业生产期。**

---

# Claude Code 社区动态日报 · 2026-11-30

---

## 1. 今日速览

今日无新版本发布。社区动态集中在**连接器（Connector）多账户支持**（#27302，506 👍 / 329 评论）持续升温，以及一批新暴露的**claude.ai 连接器认证缺陷**：Meetings 连接器工具全线失效（#110197）和 Google Docs `read_doc` 读取失败（#112682）均于今日获得更新。此外，移动端 Remote Control 语音模式（#104372）和“Agent 烧 token 不干活”的行为问题（#112735）成为讨论焦点。

---

## 2. 版本发布

过去 24 小时无新 Release。

---

## 3. 社区热点 Issues（Top 10）

| # | Issue | 亮点 |
|---|---|---|
| 1 | [#27302](https://github.com/anthropics/claude-code/issues/27302) 多 Connector 账户支持 | 全站最高热度（506 👍 / 329 评论），同一 Connector 挂多个账户是重度用户（多团队/多租户）的刚性需求，今日继续活跃。 |
| 2 | [#14200](https://github.com/anthropics/claude-code/issues/14200) 插件支持 rules | 116 👍，插件生态目前无法携带行为规则，是插件体系走向成熟的明显缺口。 |
| 3 | [#43454](https://github.com/anthropics/claude-code/issues/43454) Linux 沙箱 apply-seccomp 回归 | 带 `regression` + `has repro` 标签的 Linux 沙箱失败，阻断沙箱启用，影响面广。 |
| 4 | [#12962](https://github.com/anthropics/claude-code/issues/12962) Monorepo settings 父目录遍历 | 73 👍，monorepo 子目录无法继承根目录 `.claude/settings.json`，导致配置重复维护。 |
| 5 | [#49790](https://github.com/anthropics/claude-code/issues/49790) Desktop SSH 远程会话断线恢复 | SSH 断开后远端 Claude Code 进程直接终止、无法 resume，长任务远程开发的硬伤。 |
| 6 | [#75607](https://github.com/anthropics/claude-code/issues/75607) 服务端实验静默覆盖用户设置 | 服务端实验禁用了 Opus 4.8 thinking summaries，且 `autoUpdates: false` 下 CLI 仍静默自更新——涉及用户信任的敏感问题。 |
| 7 | [#110197](https://github.com/anthropics/claude-code/issues/110197) Meetings 连接器 OAuth 权限缺失 | 20 👍，登录未申请 `user:projects:read` scope，Meetings 全部工具报权限错误，`/login` 重试也无效，今日更新。 |
| 8 | [#112682](https://github.com/anthropics/claude-code/issues/112682) Google Docs connector read_doc 失效 | 新 issue（11-27 创建）今日活跃，Drive 能读但 Docs 全部 "not found"，连接器质量问题的又一实例。 |
| 9 | [#104372](https://github.com/anthropics/claude-code/issues/104372) 移动端 Code 标签页语音模式 | 21 👍，为 Remote Control 会话增加语音交互，反映“手机即工作台”的移动办公趋势。 |
| 10 | [#112735](https://github.com/anthropics/claude-code/issues/112735) Agent 用付费 token 做模拟/无谓验证 | 汇总 40 个相关 issue 的“元 issue”，直指成本与行为质量的核心痛点。 |

其他今日值得留意：[#104631](https://github.com/anthropics/claude-code/issues/104631)（插件 eval 沙箱拒绝一切写入，regression）、[#91034](https://github.com/anthropics/claude-code/issues/91034)（remote control 每次重连泄漏 ccd-cli 进程）、[#90301](https://github.com/anthropics/claude-code/issues/90301)（为 Claude 提供秘密传递的安全通道，映射 18 个相关请求）。

---

## 4. 重要 PR 进展

过去 24 小时仅 1 个 PR 更新：

- **[#65344](https://github.com/anthropics/claude-code/pull/65344)** `fix(scripts)`：修复仓库维护脚本 `sweep.ts` 中 `markStale()` 分页迭代时提前 return 的逻辑 bug，并为 `auto-close-duplicates.ts` 增加 `--debug` 日志选项。属于仓库工具链修复，非产品功能变更，今日仍在 OPEN 状态。

> 注：今日 PR 流水近乎停滞，社区贡献热度集中在 Issues 讨论。

---

## 5. 功能需求趋势

从今日活跃 Issues 提炼出的方向：

1. **连接器 / MCP 生态成熟度**（最高声量）：多账户（#27302）、按计划启用 M365 写工具（#81317）、MCP OAuth scope 处理（#103778）、修复 Meetings/Docs 连接器。
2. **会话与进程生命周期管理**：SSH 远程断线恢复（#49790）、Remote Control 进程泄漏（#91034）、desktop 跨机器会话迁移（#69585）、peer 会话派生（#90349）。
3. **配置与工程化体验**：monorepo settings 继承（#12962）、插件 rules（#14200）。
4. **安全与隐私**：秘密传递原语（#90301）、feedback transcript 脱敏（#93138）、OAuth scope 透明化与最小化（#109755）。
5. **成本控制**：会话中途订阅→API 计费切换的预算执行（#70225）、暴露缓存参数（#91110）、Agent 行为性浪费（#112735）。
6. **移动 / 多端体验**：Remote Control 语音模式（#104372）、Windows 日语 IME 兼容（#113046）。

---

## 6. 开发者关注点（痛点总结）

- **静默变更损害信任**：服务端实验覆盖用户设置、`autoUpdates: false` 被无视（#75607），开发者强烈要求“无通知不变更”。
- **连接器可靠性与权限模型**：claude.ai 连接器（Meetings、Google Docs）登录 scope 设计有实际缺口，出错时缺少诊断/重新授权路径。
- **Linux 沙箱回归频发**：seccomp 失败（#43454）与插件 eval 沙箱全拒（#104631）叠加，Linux 用户对沙箱可用性信心下降。
- **长任务/远程场景的鲁棒性**：断线即丢会话、进程泄漏、定时任务冻结（#92753），说明远程与后台任务路径仍不成熟。
- **成本可见性**：$500 无操作轮询（#74547）、token 浪费行为模式，用户要求更细粒度的预算与开销控制。
- **国际化细节**：Windows 日语 IME 回车误发送（#113046）、Hooks stdin UTF-8 编码坑（#96285），非英语环境仍有明显毛刺。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-11-30

## 一、今日速览

今日无新版本发布，Codex 仓库的活跃度集中在 CI 机器人（copyberry）提交的一批已关闭 PR 上，核心主题是 TUI 配置层重构与 Git diff 修复。社区讨论热度最高的是 11 月 21 日更新引入的 Windows 端回归问题（#62943，45 条评论），以及多个长期未解的沙箱、认证与限额类 bug。另有新报告指出 Desktop 版存在上下文反复压缩导致使用量耗尽的循环问题（#64647），值得警惕。

## 二、版本发布

过去 24 小时无新 Release。

## 三、社区热点 Issues

1. **#62943 [bug] Windows/ChatGPT Work 11.21 更新回归** — 45 评论 / 22 👍
   新会话丢失权限与执行位置选择器，Max 推理力度选项消失。影响 Plus 用户日常使用，是当前社区反馈最激烈的回归问题。
   https://github.com/openai/codex/issues/62943

2. **#45163 [bug] TUI 启动时缓存调色板，系统切换深浅色后输入不可读** — 40 评论 / 48 👍
   0.154.0 起 TUI 仅在启动时缓存颜色方案，长时间会话遇到系统主题切换后输入区变不可读。与今日 TUI 配置层重构 PR 直接相关，可能即将修复。
   https://github.com/openai/codex/issues/45163

3. **#62967 [bug] macOS Local Work 强制禁用沙箱网络** — 26 评论
   macOS Desktop 忽略用户开启的网络访问设置，强制注入 `CODEX_SANDBOX_NETWORK_DISABLED=1`，直接阻断需要联网的本地任务。
   https://github.com/openai/codex/issues/62967

4. **#62722 [bug] Windows 快速重启报 "Connection for host ID local not found"** — 24 评论
   Pro 用户退出后快速重启即无法连接本地 host，是 Windows 桌面端稳定性高频问题。
   https://github.com/openai/codex/issues/62722

5. **#49665 [bug] 自定义 MCP 事件可发现但无法订阅** — 18 评论
   MCP 2.0 插件事件在 Chat 和 Work 中均无原生订阅动作，OAuth 工具本身可用，指向事件订阅能力缺失。
   https://github.com/openai/codex/issues/49665

6. **#49718 [bug] Windows 启动卡 Logo + 沙箱 setup 永远失败** — 16 评论
   渲染进程错过初始 connected 状态导致启动挂起，同时 Windows 沙箱报 "only managed permission profiles" 错误，双问题叠加严重阻塞使用。
   https://github.com/openai/codex/issues/49718

7. **#64238 [bug] “网络安全额外审查” 频繁中断任务且不说明原因** — 12 评论
   安全检查触发后不告知是哪个动作被拦，用户无从调整，可观测性诉求强烈。
   https://github.com/openai/codex/issues/64238

8. **#64647 [bug] Desktop 反复压缩上下文、循环执行相同命令直至额度耗尽** — 2 评论（今日新报）
   长任务中模型行为异常，与 #63630 限额问题叠加，是可能升级的质量风险点。
   https://github.com/openai/codex/issues/64647

9. **#63630 [bug] GPT-6 Astra High 两天耗尽周配额** — 3 评论
   历史上可持续的负载现在两天用完一周额度，配额消耗速率疑似异常，社区对限速策略的不满在积累（另见 #64434 的账号相关容量故障调查请求）。
   https://github.com/openai/codex/issues/63630

10. **#54441 [bug] Windows 提权沙箱反复弹 UAC** — 4 评论
    离线防火墙 `proxy_ports` 在项目级与守护线程间翻转，导致每次操作都触发 UAC 提示，体验极差。
    https://github.com/openai/codex/issues/54441

## 四、重要 PR 进展

1. **#64650/#64645/#64643/#64641（系列，已关闭）TUI 配置层重构**
   将 TUI 客户端偏好完全改为从配置层加载/热重载，贯穿启动草稿、onboarding、会话选择器。该系列与 #45163 调色板缓存问题架构相关，是今日最有分量的合入。
   https://github.com/openai/codex/pull/64650

2. **#64616（已关闭）修复 TUI Git diff 遗漏未跟踪文件**
   通过 NUL 分隔的 `git ls-files` 输出，修复文件名被 Git 引号包裹、首尾空格或中途消失时 untracked 文件被静默忽略的问题——影响 diff 审查可靠性。
   https://github.com/openai/codex/pull/64616

3. **#64653（已关闭）Guardian 网络审批对 mock origin 的验证**
   补齐路由测试：验证 Guardian 决策真正控制请求能否到达目的地，测试走 managed proxy 绕过 `NO_PROXY`。
   https://github.com/openai/codex/pull/64653

4. **#64651（已关闭）ThreadStore 元数据只读接口**
   新增 `ThreadStore::read_session_meta`，只读会话元数据无需加载完整 rollout 历史，对长会话性能有实质收益。
   https://github.com/openai/codex/pull/64651

5. **#64629（已关闭）Ctrl+C 可退出启动目录信任提示**
   区分“退出 Codex”与“返回 Agent Command Center”，改进启动交互。
   https://github.com/openai/codex/pull/64629

6. **#31092（OPEN）设备认证提示深色终端对比度修复**
   用前景色调暗替代固定 SGR 90 亮黑，钓鱼警告恢复全对比度。小而实用的可访问性改进，7 月至今未合。
   https://github.com/openai/codex/pull/31092

7. **#31328（OPEN）停止向直连 MCP 服务器暴露 Codex turn 上下文**
   安全性改动：用户配置的 MCP 服务器在信任边界之外，不应拿到原始 turn/thread/workspace/trace 上下文。与多个 MCP 相关 Issue 相关。
   https://github.com/openai/codex/pull/31328

8. **#31591（OPEN）Codex Apps 支持并行工具调用**
   新增 `codex_apps_parallel_tool_calls` 特性开关，宿主侧 Apps MCP 服务器可并行执行工具，潜在显著提速。
   https://github.com/openai/codex/pull/31591

9. **#31116（OPEN）multi-agent 子代理 reload 时保留环境选择**
   修复 reload 用 manager 默认值覆盖子代理显式选择的环境，对多代理编排正确性重要。
   https://github.com/openai/codex/pull/31116

10. **#31507（OPEN）远程技能发现批量读取**
    新增批量 `fs/readFiles` RPC，远程线程启动不再每个技能文件一次 RPC，是远程/连接器场景的启动性能优化。
    https://github.com/openai/codex/pull/31507

## 五、功能需求趋势

- **TUI / 终端体验**：颜色主题随系统切换（#45163）、登录提示对比度（#31092）——今日 PR 密集重构 TUI 配置层，说明官方正在系统性回应。
- **MCP / 连接器生态**：事件订阅能力（#49665）、OAuth 元数据读取（#47756）、插件加载失败（#63328）、上下文暴露边界（#31328）——MCP 集成的健壮性与安全是双向热点。
- **配额透明度与限速**：多个 Issue（#63630、#64434、#64623）反映配额消耗速率异常、限额重置后子代理需手动重启，用户要求更清晰的用量归因。
- **错误可观测性**：策略拦截无规则归因（#43881、#64238）、`turn.failed` 缺失 `x-request-id`（#63865）——开发者普遍要求“被拦了要说清楚为什么”。
- **远程 / 多端一致性**：iOS Remote 与桌面项目分组不一致（#47963）、上下文漂移迁移（#36584）。

## 六、开发者关注点

1. **Windows 平台是重灾区**：今日 30 条热门 Issue 中约 1/3 带 `windows-os` 标签（沙箱、认证、启动、UAC、npm 启动器 EPERM）。11.21 更新回归（#62943）已持续 9 天未解。
2. **沙箱网络控制不可靠**：macOS 强制禁网（#62967）与 Windows 沙箱 setup 失败（#49718）同时存在，跨平台的网络权限行为与配置不符。
3. **安全拦截缺乏反馈闭环**：策略拦截既无规则归因也无触发原因说明，叠加上下文压缩循环（#64647），长任务的失控成本（额度耗尽）由用户承担。
4. **App-server 稳定性**：事件丢失损坏恢复会话（#38234）、连接丢失（#62722）、devcontainer 首启崩溃（#33849）——作为多会话编排的核心接口，可靠性诉求持续存在。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-11-30

## 1. 今日速览

今日无新版本发布，社区活动以 Issue 讨论和 PR 评审为主。Subagent 可靠性仍是核心痛点——虚假成功上报、代理挂起、配置失效等问题持续发酵，多项 P1 级 Bug 标记为 need-retesting，等待社区验证修复。PR 方面，社区贡献集中在 CLI 边缘体验修复：ACP 沙箱模式挂起、MCP 诊断错误抑制、symlink agent 识别等。

## 2. 版本发布

无新 Release。

## 3. 社区热点 Issues

| # | 标题 | 亮点 |
|---|------|------|
| 1 | [Subagent 达到 MAX_TURNS 后误报为 GOAL 成功](https://github.com/google-gemini/gemini-cli/issues/22323) (P1) | `codebase_investigator` 未做任何分析即触碰轮次上限，却返回 `success/GOAL`，中断被完全掩盖。14 条评论为今日最多，可靠性问题受关注。 |
| 2 | [Generalist agent 无限挂起](https://github.com/google-gemini/gemini-cli/issues/21409) (P1) | 简单如建文件夹的操作也会挂起长达一小时，禁用 subagent 即恢复正常。8 👍，用户影响面广。 |
| 3 | [Gemini 不主动使用 skills 和 sub-agents](https://github.com/google-gemini/gemini-cli/issues/21968) (P2) | 用户配置了 gradle/git skills，模型几乎从不自主调用，需显式指令触发，反映编排策略问题。 |
| 4 | [零依赖 OS 沙箱 + 执行后意图路由](https://github.com/google-gemini/gemini-cli/issues/19873) (P2) | 建议利用 Gemini 3 原生 bash 能力（POSIX 工具链），配合沙箱实现安全又高效的操作方式，方向性提案获 9 条讨论。 |
| 5 | [AST 感知文件读取/搜索/映射评估](https://github.com/google-gemini/gemini-cli/issues/22745) (P2) | Epic：探索 AST 工具能否精确读取方法边界、减少 token 噪声、提升 agent 质量，配套子任务 #22746、#22747。 |
| 6 | [Browser Agent 忽略 settings.json 配置覆盖](https://github.com/google-gemini/gemini-cli/issues/22267) (P2) | `maxTurns` 等配置被 AgentRegistry 合并后被忽略；同类问题 #22232（锁定的浏览器 profile fail-fast）、#21983（Wayland 失败）表明 browser agent 是问题高发区。 |
| 7 | [MCP OAuth 后台刷新丢失 refresh_token/client_secret](https://github.com/google-gemini/gemini-cli/issues/29577) | 远程 MCP + Google OAuth 时 token 刷新失败，影响 Workspace API 集成场景，尚待 triage。 |
| 8 | [超过 128 个工具触发 400 错误](https://github.com/google-gemini/gemini-cli/issues/24246) (P2) | 工具数量上限问题，期望 agent 更智能地裁剪工具作用域。 |
| 9 | [模型在随机位置创建临时脚本](https://github.com/google-gemini/gemini-cli/issues/23571) (P2) | 限制 shell 执行后模型散落生成编辑脚本，污染工作区、增加 commit 清理成本，行为规范类问题。 |
| 10 | [Tactful Extraction：token 节约型精准读取](https://github.com/google-gemini/gemini-cli/issues/19561) | 基线约 36.6k tokens/turn，大文件读取曾膨胀 +15k/turn。提案建立 grep→精读的分级发现层次，与 AST 方向形成呼应。 |

## 4. 重要 PR 进展

| # | 标题 | 内容 |
|---|------|------|
| 1 | [ACP 模式跳过沙箱前的 stdin 读取](https://github.com/google-gemini/gemini-cli/pull/30400) | 修复启用沙箱时 `gemini --acp` 不响应 `initialize` 导致客户端挂起的问题。 |
| 2 | [支持 symlink 的 .md agent 文件](https://github.com/google-gemini/gemini-cli/pull/30538) | 直接修复 Issue #20079：`isFile()` 对 symlink 返回 false 导致 agent 无法加载，改用 `fs.stat` 判断。 |
| 3 | [hooks 文档补充 ask/approve 决策值](https://github.com/google-gemini/gemini-cli/pull/30539) | 修复 #28977，文档与 `HookDecision` 类型同步。 |
| 4 | [stream-json 模式正确报告失败命令状态](https://github.com/google-gemini/gemini-cli/pull/30521) | headless 模式下 shell 命令非零退出仍报 `success` 的问题，对 CI 集成用户关键。 |
| 5 | [取消 turn 时同时取消媒体 token 计数请求](https://github.com/google-gemini/gemini-cli/pull/30533) | 传递 abort 信号，用户取消后 CLI 能在模型生成前停止。 |
| 6 | [修复 a2a-server 未处理的 promise rejection](https://github.com/google-gemini/gemini-cli/pull/30405) | fire-and-forget 的 `scheduler.schedule()` 被拒后会拖垮整个 a2a-server 进程。 |
| 7 | [Checkpoint 名只剥离末尾 .json](https://github.com/google-gemini/gemini-cli/pull/30404) | 修复编辑 `package.json` 等文件时 checkpoint 名被破坏、`/restore` 失败的问题。 |
| 8 | [MCP 工具刷新时保留配置的 timeout](https://github.com/google-gemini/gemini-cli/pull/30401) | `tools/list_changed` 通知后的工具刷新误丢弃超时配置。 |
| 9 | [WSL2 图片粘贴支持](https://github.com/google-gemini/gemini-cli/pull/30516) | WSLg 剪贴板检测 + BMP 回退，修复 `Alt+V` 在 WSL2 上静默失败。 |
| 10 | [手动 skill 激活 `/skill-name`](https://github.com/google-gemini/gemini-cli/pull/30535) | 斜杠命令手动调用 skill，对齐 Claude Code 能力，同时缓解 #21968 的可用性问题。 |

已关闭：[excludeTools 文档修正](https://github.com/google-gemini/gemini-cli/pull/30305)（原示例写法实际不匹配任何命令）、[背景进程 null 退出码](https://github.com/google-gemini/gemini-cli/pull/30307)、[扫描期间目录消失的误告警](https://github.com/google-gemini/gemini-cli/pull/30306)。

## 5. 功能需求趋势

- **Subagent 可靠性与可观测性**（最热）：状态上报准确性（#22323）、挂起（#21409）、bug report 缺少 subagent 上下文（#21763）、轨迹共享（#22598）。
- **Token 效率与精准读取**：Tactful Extraction（#19561）、AST 感知工具（#22745/#22746/#22747）、基于文件的持久化任务跟踪（#18836、#21000）。
- **沙箱与安全**：零依赖 OS 沙箱（#19873）、阻止破坏性 git/DB 操作（#22672）。
- **Browser Agent 成熟度**：会话接管/锁恢复（#22232）、配置生效（#22267）、Wayland 支持（#21983）。
- **Skills/编排自主性**：模型主动调用 skills（#21968）、手动激活（PR #30535）、并行 subagent 协作（#18287）。
- **MCP 生态**：OAuth 刷新缺陷（#29577）、工具数量上限（#24246）、配置保持（PR #30401）。

## 6. 开发者关注点

1. **Subagent 信任危机**：虚假成功 + 挂起 + 配置不生效的组合，正在削弱用户对 agent 委托模式的信任，多个 workaround 是“禁用 subagent”——这是产品核心能力的流失信号。
2. **Headless/CI 场景被忽视**：stream-json 错误上报（PR #30521）、headless MCP 诊断（PR #30527）、ACP 沙箱挂起（PR #30400）均由社区发现，非交互路径质量欠佳。
3. **上下文成本**：36.6k tokens/turn 基线引发社区持续讨论，精准读取/AST 工具成为官方与社区的共同探索方向。
4. **跨平台体验**：WSL2、Wayland 等环境兼容性依赖社区 PR 推进，多个修复带 `help wanted` 标签。
5. **状态反馈滞后**：约 50 条 Issue 中绝大多数处于 need-retesting/need-information 状态，triage 周期偏长。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-11-30）

## 今日速览
过去 24 小时无新版本发布、无 PR 更新，社区活动集中在 Issue 互动上（共 47 条更新）。今日讨论焦点高度集中在 **MCP 认证与连接稳定性**：长期进程 token 失效、OAuth 流程失败、MCP 服务器中途掉线等问题持续发酵。此外，**上下文窗口被系统/工具定义挤占**导致自动压缩循环的问题也获得较多关注。

## 版本发布
过去 24 小时无新 Release。

## 社区热点 Issues

1. **[#4929](https://github.com/github/copilot-cli/issues/4929) 进程级 auth token 停止刷新，重启才能恢复**（已关闭）
   长时间运行的进程永久丢失认证，所有 prompt 失败，`/login` 也无法恢复。评论 15 条，是今日讨论最热烈的 issue，反映 token 刷新机制在长会话场景下不可靠。

2. **[#3838](https://github.com/github/copilot-cli/issues/3838) Drive MCP OAuth 成功但请求仍无凭证**（开放中）
   OAuth 浏览器流程显示成功、本地缓存已生成，但工具调用仍报 "missing required authentication credential"。评论 13 条，是少数仍开放的高热度认证 issue。

3. **[#3539](https://github.com/github/copilot-cli/issues/3539) 系统/工具定义占用 73% 上下文窗口**（已关闭）
   配置约 10 个 MCP 服务器后，System/Tools 部分占用 146k/200k token，新会话首条消息即触发自动压缩。👍 3，多 MCP 重度用户的核心痛点。

4. **[#4407](https://github.com/github/copilot-cli/issues/4407) 请求桌面应用支持中文（zh-CN）本地化**（开放中）
   👍 12，是今日点赞最多的 issue，国际化需求呼声明显。

5. **[#4795](https://github.com/github/copilot-cli/issues/4795) Atlassian MCP OAuth 回调 URL 端口不匹配**（已关闭）
   随机端口与注册的 33418 端口不匹配导致 OAuth 永远失败。👍 9，WSL 用户高频踩坑点。

6. **[#4847](https://github.com/github/copilot-cli/issues/4847) managed-settings 自动刷新破坏 IDE MCP 重载**（已关闭）
   企业管控设置刷新失败导致 `/allow-all` 被禁用，影响企业 VS Code 集成场景。👍 4。

7. **[#3622](https://github.com/github/copilot-cli/issues/3622) Windows 剪贴板复制静默失败**（已关闭）
   复制操作无报错但剪贴板内容未更新，1.0.48 正常、后续版本回归。👍 4。

8. **[#4850](https://github.com/github/copilot-cli/issues/4850) 后台 subagent 无限期卡在运行状态**（开放中）
   工具活动停止 15 分钟后状态仍为 running，父会话无法收尾，涉及 agent 生命周期管理缺陷。

9. **[#4598](https://github.com/github/copilot-cli/issues/4598) 18 个 MCP 服务器只连上 3 个且不重试**（已关闭）
   服务器静默连接失败 + 会话中句柄被销毁，双症状指向同一 MCP 生命周期子系统，是 MCP 稳定性问题的集中体现。

10. **[#4678](https://github.com/github/copilot-cli/issues/4678) ACP 模式下单个无响应 MCP 阻塞 session/new 192 秒**（已关闭）
    缺少有界启动时间预算，非交互/ACP 场景用户体验严重劣化，对 ACP 集成方尤其关键。

## 重要 PR 进展
过去 24 小时无 PR 更新，本节省略。

## 功能需求趋势
- **MCP 可靠性（最强烈）**：近 30 条热点 issue 中约 70% 与 MCP 相关——认证流程、连接生命周期、启动时序、JSON-RPC 序列化（[#4721](https://github.com/github/copilot-cli/issues/4721)）、schema 处理（[#4301](https://github.com/github/copilot-cli/issues/4301)）。
- **国际化**：zh-CN 本地化需求获最多点赞。
- **上下文效率**：系统/工具 token 开销、压缩循环（[#3542](https://github.com/github/copilot-cli/issues/3542)）。
- **Agent 生命周期管理**：后台 subagent 超时与收尾机制。
- **图像输入**：模型无法接收截图/图片像素（[#5405](https://github.com/github/copilot-cli/issues/5405)），多模态能力呼声初现。

## 开发者关注点
1. **MCP OAuth 是最大痛点**：Entra ID scope 缺失（[#4582](https://github.com/github/copilot-cli/issues/4582)）、client_credentials 不支持（[#3982](https://github.com/github/copilot-cli/issues/3982)）、keychain 反复弹窗（[#5434](https://github.com/github/copilot-cli/issues/5434)）、并发 token refresh 竞态（[#4472](https://github.com/github/copilot-cli/issues/4472)）——企业身份体系集成问题密集。
2. **企业管控策略与 MCP 冲突**：策略 fail-closed 会连带剥离所有 MCP 服务器和记忆功能（[#4602](https://github.com/github/copilot-cli/issues/4602)、[#4957](https://github.com/github/copilot-cli/issues/4957)）。
3. **会话内命令破坏状态**：`/clear`、`/restart` 后 MCP 失效需 `/mcp reload` 恢复（[#4772](https://github.com/github/copilot-cli/issues/4772)），会话状态隔离不彻底。
4. **Windows 平台体验**：终端转义码渲染异常（[#5234](https://github.com/github/copilot-cli/issues/5234)）、stdio MCP 子进程崩溃导致终端冻结（[#3067](https://github.com/github/copilot-cli/issues/3067)）。
5. **配置多 MCP 时的资源开销**：工具 schema 与系统提示挤占上下文、连接无重试机制，重度用户（10+ MCP 服务器）系统性受损。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-11-30

## 📌 今日速览

OpenCode 发布 **v2.4.3**，重点引入 Desktop 端的 Automations（自动化）管理面板。今日社区围绕 Code Mode swarm 限制提升（#67221）、沙箱隔离收紧（#67211）等多个核心 PR 活跃更新；MCP 错误渲染崩溃（#67222/#67220）、Windows TUI 卡死（#67191）等 v2.4.2/2.4.3 问题持续发酵，免费层问题汇总帖（#59387）评论已超 425 条。

---

## 🚀 版本发布

### v2.4.3
- **Desktop Automations**：可从侧栏或 Home 打开 Automations 面板，跨服务器查看计划任务与事件驱动自动化，追踪每个自动化唤醒的 session，支持暂停、恢复、删除。相关 PR: [#66393](https://github.com/anomalyco/opencode/pull/66393), #66899

---

## 🔥 社区热点 Issues

1. **#59387 [OPEN] 免费层问题汇总帖（425 评论）**
   汇总 `Free usage exceeded`、免费额度重置失效、“Desktop 版本不再支持”等提示问题，是社区负面情绪最集中的地方。免费层稳定性直接关系到用户留存，官方持续在此集中处置。
   🔗 https://github.com/anomalyco/opencode/issues/59387

2. **#67233 [OPEN] Go/deepseek-v4.1-flash 响应头等待 20–65 秒**
   针对 #66987/#63966 延迟问题的追击报告，这次附带客户端遥测数据，证明 gap 是“下一请求等待响应头”，非客户端工具耗时。诊断质量很高，是推理侧延迟定位的关键数据点。
   🔗 https://github.com/anomalyco/opencode/issues/67233

3. **#67222 [OPEN] browse MCP 调用失败渲染崩溃**
   失败的 browse 工具调用在 OpenCode 2.4.3 中渲染为 `undefined is not a function` 而非真实错误，掩盖了真正的失败原因，调试体验严重受损（同类问题 #67220，快照引用错误）。
   🔗 https://github.com/anomalyco/opencode/issues/67222

4. **#67218 [OPEN] VSCode 插件需要 standalone 模式开关**
   服务器已在别处运行时，VSCode 插件启动失败，需要增加 standalone 设置。这是 IDE 集成体验的典型痛点，v2.4.2 Windows/macOS 均受影响。
   🔗 https://github.com/anomalyco/opencode/issues/67218

5. **#67191 [OPEN] Windows cmd.exe 启动 TUI 卡死**
   从 cmd.exe 启动 TUI（含 `--standalone` 和 `opencode mini`）时 session 无限挂起在 Greeting 状态，`opencode run` 和 Desktop 正常。Windows 兼容性问题持续高发。
   🔗 https://github.com/anomalyco/opencode/issues/67191

6. **#67182 [OPEN] MCP 远程连接因 codemode 参数注入 401**
   `McpTarget.dialUrl` 强制改写 URL 为 `?codemode=false`，且 401 时不回退原始 URL，导致无需认证的 MCP 服务器无法连接。MCP 生态互操作性的回归问题。
   🔗 https://github.com/anomalyco/opencode/issues/67182

7. **#56250 [OPEN] step 上限 agent 触发 assistant prefill 400**
   设置 `steps: 2` 的 agent 在不支持 assistant prefill 的 provider（如 GitLab Duo 的 Anthropic 模型）上直接 400。已复现，限制类功能与 provider 兼容性冲突。
   🔗 https://github.com/anomalyco/opencode/issues/56250

8. **#67049 [OPEN] plan/explore 模式仍会改文件**
   多条路径（MCP 工具、插件工具、Code Mode execute、session.move）绕过只读限制。安全边界的系统性问题，涉及多个绕过向量，值得关注。
   🔗 https://github.com/anomalyco/opencode/issues/67049

9. **#67178 [OPEN] Desktop 侧栏缺失部分 session**
   远程服务器场景下，Desktop Sessions 侧栏只显示 `GET /api/session` 返回的子集，需通过搜索才能“拉回”显示；iOS 端却全部可见。跨客户端状态同步问题。
   🔗 https://github.com/anomalyco/opencode/issues/67178

10. **#61549 [CLOSED] iOS 推送通知为通用文案、安全配对未完成**
    通知内容为泛化标题/正文，加密绑定缺失导致 secure pairing 无法完成。iOS 端推送链路完整性与安全性问题，今日已关闭。
    🔗 https://github.com/anomalyco/opencode/issues/61549

---

## 🔧 重要 PR 进展

1. **#67221 [OPEN] Code Mode 提升 agent()/llm() 限制**
   默认限制从 16/100 agents、32/500 llm() 调用提升至 64/500 agents、128/2000 调用，并支持 `experimental.codemode_agent_limits` 逐字段覆盖。Code Mode 大规模 swarm 的关键扩容。
   🔗 https://github.com/anomalyco/opencode/pull/67221

2. **#67230 [OPEN] 修复 home_memory 死锁与 session 膨胀**
   一次性修复 `HomeMemoryPlugin` 四个 bug：激活 home location 时死锁、prompt 失败丢一天数据、单 session 无限增长、消息结论被截断。
   🔗 https://github.com/anomalyco/opencode/pull/67230

3. **#67211 [CLOSED] 收紧沙箱隔离与机器路径隔离**
   修复 `wrk_...` 沙箱可经 `Pty.create` 逃逸到宿主机的问题，强化 host 能力门控与跨 OS 路径隔离。今日合入，是重要安全修复。
   🔗 https://github.com/anomalyco/opencode/pull/67211

4. **#67224 [CLOSED] google-auth-library 升级至 10.9.1**
   修复 #66427：AWS Workload Identity Federation 认证失败（IMDS 返回 text/plain 时 token 解析错误），google-vertex provider 恢复可用。
   🔗 https://github.com/anomalyco/opencode/pull/67224

5. **#67223 [OPEN] 规范化 execute.after hook 替换的工具错误**
   修复 #67222：hook 用普通 `Error` 或对象展开替换 `event.error` 后不再是可 yield 的 `Tool.Error`，导致渲染崩溃。
   🔗 https://github.com/anomalyco/opencode/pull/67223

6. **#67228 [CLOSED] Inbox 侧栏新增 decision inbox**
   为实验性 Inbox 添加决策队列：agent 需要人工确认的事项集中在一条队列中，官方 Stefan 亲自需求驱动。
   🔗 https://github.com/anomalyco/opencode/pull/67228

7. **#67226 [OPEN] Code Mode agent() 子代理静默化**
   修复子代理向父 session 泄漏重复 `<background-result>` 唤醒、填满压缩 subagent 槽位的问题，减少父会话噪音与压缩膨胀。
   🔗 https://github.com/anomalyco/opencode/pull/67226

8. **#67231 [OPEN] 修复 core 测试的 Windows 假设**
   一次性清理 3 个 `unit (windows)` 失败（硬编码 `/bin/sh` 路径等），合并/取代 #67196、#67219、#67229。团队明显在加大 Windows CI 投入。
   🔗 https://github.com/anomalyco/opencode/pull/67231

9. **#67111 [OPEN] 机器链接可恢复、relay 改为 opt-in**
   加固实验性 machine 协议：对等控制请求超时按未知处理，peer 变为可恢复状态，relay 仅显式开启。
   🔗 https://github.com/anomalyco/opencode/pull/67111

10. **#67153 [OPEN] TUI 修复重复文件附件**
    编辑消息中重复的文件 mention 后不再产生重复附件：在 autocomplete chip 上保存完整 mention 元数据，删除后可恢复且不重复计数。
    🔗 https://github.com/anomalyco/opencode/pull/67153

其他值得一提：#67091（整文件写与 edit 串行化，已合入）、#67088/#67090/#67093（rekram1-node 的 AI 错误映射、session 投影、inbox 解码穷尽化重构系列，已合入）、#61563（按图片数上限截断，已合入）。

---

## 📈 功能需求趋势

- **Code Mode / 多代理规模化**：agent 数量上限、子代理调度、swarm 编排是当前最活跃的演进方向（#67221、#67226）。
- **自动化与工作流**：v2.4.3 的 Desktop Automations 落地，配合 #67228 decision inbox，指向“人机协作队列”的产品方向。
- **MCP 生态互操作**：MCP 连接兼容性（#67182、#52854）、事件订阅能力（#67149，SEP-3415）、错误传播（#67222）需求密集。
- **跨客户端一致性**：Desktop/Web/TUI/iOS 同一数据渲染不一致（#57180、#67178、#67189）是高频抱怨。
- **插件与 provider 兼容性**：插件模型 SDK 生命周期（#67116）、provider 特性差异（prefill、Workload Identity）持续暴露。
- **TUI 体验优化**：按环境变量智能排序 provider 列表（#67207）、压缩摘要模板改进（#67134）。

---

## ⚠️ 开发者关注点

1. **Windows 一等公民化滞后**：TUI 在 cmd.exe 卡死（#67191）、conhost.exe 进程堆积（#67107）、CI 大量 Windows 测试修复 PR——Windows 支持是当前最明显的短板。
2. **错误信息可观测性差**：MCP/browse 错误渲染为压缩后的 JS TypeError（#67222、#67220），掩盖真实失败原因，排障成本高。
3. **Go/deepseek 推理延迟**：20–65 秒响应头等待问题反复出现（#67233），用户已提供详尽遥测，等待服务端定位。
4. **免费层稳定性与信任**：#59387 长期高热度，额度重置失效直接影响新用户转化。
5. **安全边界不严密**：plan/explore 只读限制存在多个绕过向量（#67049），沙箱逃逸修复（#67211）说明团队在补强，但边界一致性仍需关注。
6. **会话数据完整性**：V1→V2 迁移后新增 V1 session 永不导入（#50130，已复现）、detached-HEAD worktree 导致 agent 提交无分支引用（#65784）——会话与 git 工作流的数据安全问题值得团队用户警惕。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-11-30）

## 1. 今日速览

Qwen Code 发布 **v0.29.1** 正式版，核心变化是 Hosted Harness 支持通过 work poll 认领已发布的 Session（替代轮询分配），默认关闭、可选开启。CI 稳定性问题持续发酵，多条 Managed Agent gate / E2E 流水线失败 Issue 长期占据评论区前列，成为社区最大痛点。此外，外部 Workspace（External Workspace）在 Managed Agent Server 场景下暴露出多个 P1 级 provisioning 缺陷，安全方向上 AUTO 模式 MCP 信任机制的设计争议仍在讨论中。

---

## 2. 版本发布

### v0.29.1（正式版）
- **Hosted Harness work-pull 机制**：Hosted Harness 现可通过工作轮询（work poll）认领已发布的 Session，取代原先的 round-robin 调度；加强了轮询健壮性，设置默认关闭（opt-in）。对应 [#18592](https://github.com/QwenLM/qwen-code/pull/18592)、[#18624](https://github.com/QwenLM/qwen-code/pull/18624)
- 文档更新：verify-pr 对抗与守门设计合并标记，及 zh-CN 措辞对齐（[#18591](https://github.com/QwenLM/qwen-code/pull/18591)）

### 配套发布
- **v0.29.0-nightly.20261129.d038c00f**：每日 nightly 构建
- **Desktop v0.29.1**：桌面端同步发版
- **SDK TypeScript v0.1.41**：捆绑 CLI 0.29.1，同源构建

---

## 3. 社区热点 Issues（TOP 10）

| # | Issue | 重要性 |
|---|---|---|
| 1 | [#18342](https://github.com/QwenLM/qwen-code/issues/18342) Main CI E2E 失败 — "no test identified"（**97 评论**） | 评论最多的 Issue，CI 基础设施可靠性问题的集中爆发点，已关闭但反映 CI 失败诊断流程混乱（大量 "Provisional" 误报） |
| 2 | [#18258](https://github.com/QwenLM/qwen-code/issues/18258) Managed Agent gate 失败：HostedMonitorRunFaultGatesIT（64 评论） | 进程崩溃故障注入门测试持续失败，正与本次 v0.29.1 的 work-poll 改动直接相关 |
| 3 | [#18252](https://github.com/QwenLM/qwen-code/issues/18252) E2E 失败：cron tools 注册测试（64 评论） | 与 cron / loop 工具链相关的 E2E 批量失败，#18665 已定位根因并修复 |
| 4 | [#18606](https://github.com/QwenLM/qwen-code/issues/18606) **P1**：外部 Workspace 删除无法收敛未完成的首次 provisioning（14 评论） | 用户 @rockybot2026 系列高质量实测报告之一，暴露 provisionRequestId 无法替换的架构缺陷 |
| 5 | [#18631](https://github.com/QwenLM/qwen-code/issues/18631) **P1**：外部 Workspace 首轮文件写入停滞，丢失原始 Harness 附件（13 评论） | 同为外部 Workspace 实测问题，Turn 卡死在 `turn.started` 与 `glob` 之间 |
| 6 | [#18514](https://github.com/QwenLM/qwen-code/issues/18514) 提案：Hosted Harness pull 调度（10 评论） | 社区提案，**已在 v0.29.1 落地**，展示了 proposal → 交付的高效闭环 |
| 7 | [#17854](https://github.com/QwenLM/qwen-code/issues/17854) **P1 安全**：AUTO 模式下 server 级 MCP trust 完全绕过 LLM 分类器 | 新增工具零审查即可执行，代码级分析扎实，安全设计讨论的焦点 |
| 8 | [#18651](https://github.com/QwenLM/qwen-code/issues/18651) **P2**：Subagent worktree 清理误删 gitignore 的交付物 | 前台 subagent 成功产出的 CSV 随 worktree 一起被清理，数据丢失类缺陷，用户敏感度高（已有对应 PR #18652） |
| 9 | [#18625](https://github.com/QwenLM/qwen-code/issues/18625) **P1 已修复**：多字节身份标识下 Managed 调度列表跨 Workspace 泄露 | MySQL `SUBSTRING` 按字符计数 vs `OCTET_LENGTH` 按字节导致中文等身份越权读取，数据隔离问题，已快速关闭 |
| 10 | [#18562](https://github.com/QwenLM/qwen-code/issues/18562) `/advisor` model picker 写入含 null 字节的损坏 advisorModel | settings.json 被写入 `"openai:<model>\0https://..."`，直接阻断 advisor 初始化，影响面较广 |

> 其他值得留意：[#18667](https://github.com/QwenLM/qwen-code/issues/18667)（MCP App 工具重连绕过 executor 边界守卫，安全）、[#18694](https://github.com/QwenLM/qwen-code/issues/18694)（GitHub 远程 MCP OAuth DCR 重发现缺陷）、[#18397](https://github.com/QwenLM/qwen-code/issues/18397)（每日依赖 CVE 审计失败）、[#18601](https://github.com/QwenLM/qwen-code/issues/18601)（Arch 打包 Node 26 兼容性）。

---

## 4. 重要 PR 进展（TOP 10）

1. **[#18700](https://github.com/QwenLM/qwen-code/pull/18700)** ci(triage)：用 `::stop-commands::` 包裹 agent transcript，防止转录文本中被引用的 workflow 命令被 runner 误执行——CI 安全加固
2. **[#18670](https://github.com/QwenLM/qwen-code/pull/18670)**（已合并）：修复两条 managed `/loop` E2E 失败——测试读取真实客户端 turn 而非注入的 permission snapshot，解决 #18665
3. **[#18652](https://github.com/QwenLM/qwen-code/pull/18652)** fix(core)：在删除 subagent worktree 前检查 gitignored 交付物（含 submodule），保留 checkout 和分支，直接对应 #18651
4. **[#18609](https://github.com/QwenLM/qwen-code/pull/18609)** feat(verify-pr)：引入保真度变换协议、容器 UID 检查和机械化 blocking-review 门禁——针对沙盒验证“误放行”的盲区修复
5. **[#18698](https://github.com/QwenLM/qwen-code/pull/18698)** feat(verify-pr)：新增 Web Shell iOS 浏览器验证边界、本地 recipe 与 path-gated WebKit，明确各层覆盖率不被过度宣称
6. **[#18699](https://github.com/QwenLM/qwen-code/pull/18699)** ci(verify)：`publish-verify` 必须检查 artifact 本身而非从 job conclusion 推断“有无报告”
7. **[#18701](https://github.com/QwenLM/qwen-code/pull/18701)** refactor(managed-agent)：loop 路由声明式重构——以 `PROFILE_KEYS` 不可变 map 替代 if/else 链与源文本 oracle
8. **[#18526](https://github.com/QwenLM/qwen-code/pull/18526)** feat(extensions)：单 store 多版本 workspace 扩展——不同 workspace 可安装同名扩展的不同版本
9. **[#18604](https://github.com/QwenLM/qwen-code/pull/18604)** fix(acp)：ACP 本地会话中 teammate 报告送达 leader，统一 team envelope
10. **[#18630](https://github.com/QwenLM/qwen-code/pull/18630)** fix(core)：Gemini 2.5 系列输出上限 8,192 → 65,536（含各种命名变体）

> 另有多条长期 PR 保持活跃：[#12958](https://github.com/QwenLM/qwen-code/pull/12958)（移除内部请求硬编码 temperature，适配 GPT-6 等新模型）、[#12134](https://github.com/QwenLM/qwen-code/pull/12134)（Web Shell 会话计划固定条）、[#18664](https://github.com/QwenLM/qwen-code/pull/18664)（Web Shell 后台轮次折叠）。

---

## 5. 功能需求趋势

- **Managed Agent / Hosted Harness（最热）**：work-pull 调度已交付，外部 Workspace（provisioner、Session 绑定、文件写入）成为最高频的缺陷与提案来源，且多为高优先级 P1
- **Web Shell 智能化 UI**：智能交互组件、计划固定条、触控友好侧边栏、iOS/WebKit 验证——官方开发者（@wenshao）密集投入
- **安全与信任模型**：AUTO 模式 MCP 信任粒度、executor 边界守卫、OAuth DCR 兼容性——社区出现多位深度安全审计型贡献者
- **验证流程工程化**：verify-pr 沙盒验证保真度成为独立工程方向（#18609、#18698、#18699），反映“AI 验证 AI 产出”的可靠性诉求
- **扩展生态**：多版本 workspace 扩展（#18526）、第三方媒体扩展提交通道（#14540）
- **新模型兼容**：Gemini 2.5 输出上限、temperature 参数兼容、自定义 32K 上下文 provider 指引（#12886）

---

## 6. 开发者关注点（痛点总结）

1. **CI 可靠性是第一大痛点**：过去数日评论最多的前 3 个 Issue 全部是 CI 失败自动报告，且误报（"Provisional"）与持续失败并存，加上 CodeQL 扫描未完成（#18408）、CVE 审计失败（#18397）、ECS runner 过期（#17085），CI 基础设施整体承压
2. **外部 Workspace 处于不稳定期**：v0.29.x 的 work-poll 转型期间，provisioning 竞态、Turn 停滞、claim 拒绝等 P1 连发，使用 managed 模式的用户需谨慎升级
3. **数据安全焦虑**：subagent 交付物被静默删除（#18651）、多字节身份跨 Workspace 泄露（#18625）直击用户对产物与隔离的信任
4. **审批体验过严**：Desktop 端 approver 阻断 grep/npm lint 等低风险命令（#18634），多项目并行用户呼吁可配置的宽松度
5. **升级兼容性**：设置文件损坏（#18562）、Arch/Node 26 打包（#18601）提示各发行渠道的版本升级摩擦
6. **多名长尾 PR 标记 stale**（#15603、#15607、#15612），维护者带宽对社区贡献的消化速度存在瓶颈

---

*数据来源：github.com/QwenLM/qwen-code 过去 24 小时活动 | 统计：39 条 Issue 更新、50 条 PR 更新*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*