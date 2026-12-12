# AI CLI 工具社区动态日报 2026-12-12

> 生成时间: 2026-12-12 10:30 UTC | 覆盖工具: 7 个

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

# AI CLI 工具生态横向对比分析报告 · 2026-12-12

## 1. 生态全景

AI CLI 工具已从单一终端助手演进为覆盖「CLI + Desktop + Web/移动端 + 托管后台任务」的多端 agent 平台，Claude Code、Codex、Gemini CLI 均将桌面端、云会话和定时任务纳入核心版图。竞争焦点正从模型能力转向**工程可靠性**（超时、挂起、误报、状态机死角）与**成本透明度**（隐性 token 消耗、缓存失效、无上限自主任务）。同时，多 agent 协作（Gemini 的 subagent、Codex 的 Team Mode 提案、Qwen 的 Managed Agent）和 MCP 生态深度集成成为下一代架构的主线。安全边界治理（沙盒、安全过滤器误报、供应链防护）在所有工具中同步收紧。整体上，头部工具进入“能力扩张 + 债务偿还”并行阶段，Windows 平台质量是全行业公认的短板。

## 2. 各工具活跃度对比

| 工具 | 今日热点 Issues | 今日活跃 PR | Release | 备注 |
|---|---|---|---|---|
| Claude Code | 10 条（MCP 连接器、成本、Routines 为主） | 0 条 | v2.1.346 | Issue 积压批量 stale 关闭，节奏平稳 |
| OpenAI Codex | 10 条（容量故障、Windows、模型回归） | 10 条 | rust-v0.177.3 | GPT-6.3 Astra 上线首日，PR 迭代密集 |
| Gemini CLI | 10 条（subagent 生态为主） | 10 条 | v0.75.0-nightly | 安全类 PR 密集落地，修复节奏快 |
| GitHub Copilot CLI | 10 条（企业策略、认证） | 1 条 | v1.0.126-0/-1/-2 三连发 | 密集修复企业策略/沙Box问题 |
| Kimi Code CLI | 0 | 0 | — | 无活动 |
| OpenCode | 10 条（Windows、会话稳定性） | 10+ 条 | opencode-pty 0.6.1 + native preview.6 | Rust 重写客户端为亮点 |
| Qwen Code | 10 条（CI、Managed Agent） | 10 条 | v0.29.10 三线同步 | CI 噪声大（#14724 近 700 评论），serve 拆包进行中 |

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **成本控制与归因** | Claude Code（#106539 无超时烧 76 万 token、#103018 隐藏消耗、#92087 现金额度开关）、OpenCode（#64733 子代理无上限耗费 $35、#70135 成本展示）、Codex（#61679 工具目录膨胀、PR #67347）、Copilot CLI（#5741 BYOK 计费、#5751 缓存失效） | 全行业痛点：自主任务需步数/时长/成本上限，消耗需可归因 |
| **长会话与后台任务可靠性** | Claude Code（#109016 定时任务重投、#96713 自动 Compact）、Gemini CLI（#22323 误报成功、#21409 挂起、#30781 OOM）、OpenCode（#50775 会话卡死、#36347 权限请求丢失）、Qwen Code（#17383 RECOVERY_BLOCKED） | 无人值守场景的状态管理与故障恢复路径均不成熟 |
| **安全过滤器/误判** | Claude Code（#109174 漏洞赏金被拦、#106981 指令遵循退化）、Codex（#28015 DevOps 误判）、Copilot CLI（#5747 HTTP 422 误报）、Gemini CLI（多 PR 收紧 + #30769 修复误报） | 误报既打断工作又不指明触发点，可解释性缺失 |
| **Windows 平台质量** | Codex（热点榜近半）、OpenCode（#52266 黑窗 28 评论）、Copilot CLI（#5734 进程争锁） | 登录、编码、进程创建、数据一致性全面落后 |
| **MCP 生态兼容** | Claude Code（多店铺/项目粒度）、Gemini CLI（超时、structuredContent、128 工具上限）、Codex（PR #67353 rmcp 升级） | 重度 MCP 用户的超时治理、数量限制、OAuth 复用 |
| **缓存与 token 效率** | Copilot CLI（#5751）、OpenCode（#69686 schema 键序破坏前缀缓存，已修）、Gemini CLI（#22745 AST 感知、PR #65812 类比 Codex） | 精细化 token 预算管理成为工程共识 |

## 4. 差异化定位分析

- **Claude Code**：多端一体化最完整（CLI/Desktop/Remote Control/Routines/MCP 连接器矩阵），重心在企业工作流集成与连接器生态广度，但连接器与 Web UI 存在能力断层。目标用户为企业开发者与主题/多租户工作流团队。
- **OpenAI Codex**：模型驱动型节奏最激进——GPT-6.3 Astra 同日完成“默认模型 + 订阅分层路由 + Bedrock/Vertex 企业云”三线落地，工程侧 Guardian 安全审查、Cloud 线程管理迭代密集。适合追新模型且可容忍首日容量风险的用户。
- **Gemini CLI**：以 subagent 生态为核心演进主线（自主调用、并行协作、后台运行），同步探索 AST 感知工具与复杂度路由等前沿方向，PR 中安全硬化纪律性最强。偏向开源社区驱动、技术尝鲜者。
- **GitHub Copilot CLI**：差异锚点是**企业托管策略与 GitHub 原生集成**（组织级指令、Entra SSO、策略刷新），BYOK 支持显式面向自定义模型用户。适合已深度绑定 GitHub/微软生态的企业。
- **Qwen Code**：All-in 托管/服务化架构（Managed Agent、`qwen serve` 拆包、守护进程治理），三端同步发布纪律好，但 CI 基础设施噪声（近 700 评论）暴露测试治理欠账。适合自托管与本地模型场景。
- **OpenCode**：开源中立定位，ACP 双向支持（客户端 + 外部代理后端）显式做多 agent 生态枢纽，Rust 重写客户端（native preview）是技术上最激进的客户端现代化尝试。本地/vLLM/自托管用户占比高。

## 5. 社区热度与成熟度

- **活跃度第一梯队**：Codex、Gemini CLI、Qwen Code、OpenCode —— PR 与 Issue 双侧均在 10+ 条，处于快速迭代期。
- **成熟稳定期**：Claude Code（今日零活跃 PR，Issue 以积压清理为主，功能面已宽，节奏转维护型）、Copilot CLI（修复导向的三连发，问题集中在企业部署可靠性）。
- **信号解读**：Gemini CLI issue 编号（#30731 vs 数月前 #22xxx）增长极快，社区扩张最猛；Qwen 的 CI 追踪 issue 692 条评论反映贡献者规模大但基础设施跟不上；Kimi Code CLI 沉寂，暂无生态存在感。
- 各工具 issue 回应速度分化明显：Copilot CLI 当日建当日关（#5752），Qwen 当天提修（#20025→#20118），而 Claude Code 的 #96713 类长期诉求反复被关闭。

## 6. 值得关注的趋势信号

1. **Agent 可信度成为新战场**：Gemini subagent 误报 GOAL 成功（#22323）、Claude Routines 重复投递（#109016）、Codex 模型行为回归（#65805）——当 agent 被授权自主运行，“结果可验证性”比“能力上限”更影响采用决策。选型时应评估工具的错误上报与状态机可靠性。
2. **成本失控是无人值守场景的上线门槛**：单次任务烧 $35（OpenCode）、76 万 token（Claude Code）表明，成本上限、超时机制、消耗归因将从“nice to have”变为企业采购硬性要求。
3. **多 agent 编排是下一代共识方向**：Codex Team Mode 提案、Gemini subagent 体系、Qwen 跨 actor 会话移交、OpenCode ACP 代理后端——工具间互操作（ACP、MCP）正在形成事实标准，避免深度绑定单一 agent 框架是明智策略。
4. **缓存工程价值凸显**：prefix cache 失效问题（Copilot #5751、OpenCode #69686）说明请求组装的键序稳定性直接影响账单，自建 agent 系统应将缓存命中率纳入可观测性指标。
5. **Windows 是全行业洼地**：登录、进程、编码、数据一致性问题集中，Windows 重度团队短期内应优先考虑跨平台表现更稳的工具，或保持谨慎的版本升级节奏（OpenCode 2.4.4 的 Gemini 回归 #69899 是警示案例）。
6. **企业部署需求加速分化产品路线**：Copilot 的托管策略、Codex 的 Bedrock/Vertex、Claude 的项目级连接器隔离——企业级配置一致性（组织指令、策略刷新、SSO）正成为厂商间新的竞争维度，而非模型本身。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

*数据截止 2026-12-12 | 来源: github.com/anthropics/skills*

---

## 一、热门 Skills 排行（按社区讨论热度）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **mcp-builder 修复** ([#1742](https://github.com/anthropics/skills/pull/1742)) | 修复 mcp>=2.0 中 `streamable_http_client` 重命名及自定义 header 传参问题 | MCP 协议升级导致的兼容性断裂，社区核心痛点（关联 Issue #1668） | OPEN |
| 2 | **skill-creator 触发评估修复** ([#1298](https://github.com/anthropics/skills/pull/1298)) | 隔离并行 worker 评估竞争、修复 Windows select() 失败 | 直击社区最大痛点——skill 触发率虚报 0% 的评估器可靠性问题 | OPEN |
| 3 | **Notion Spec → Implementation** ([#1245](https://github.com/anthropics/skills/pull/1245)) | 将产品/技术 Spec 拆解为 Notion 可执行任务、验收标准与进度追踪 | 工作流自动化方向的代表性社区贡献 | OPEN |
| 4 | **webapp-testing 安全修复** ([#1980](https://github.com/anthropics/skills/pull/1980)) | 消除 `shell=True` 导致的命令注入风险（CWE-78） | Skills 脚本安全性议题的典型样本 | OPEN |
| 5 | **docx 修订验证修复** ([#1792](https://github.com/anthropics/skills/pull/1792)) | LibreOffice 超时正确报错，并校验输出 DOCX 无残留修订标记 | 文档类 Skill 输出可靠性 | OPEN |
| 6 | **md2video-audio** ([#1703](https://github.com/anthropics/skills/pull/1703)) | Markdown → 专业 MP4 视频 + 真人感配音（零成本） | 内容生成类创新方向 | OPEN |
| 7 | **Pyxel 复古游戏开发** ([#525](https://github.com/anthropics/skills/pull/525)) | Python 复古游戏创建、调试与无头验证 | 存活 9 个月的长尾 PR，创作者本人维护 | OPEN |
| 8 | **document-typography** ([#514](https://github.com/anthropics/skills/pull/514)) | 排版质量控制（孤行、孤字换行、编号错位） | 解决 AI 生成文档的普遍性排版缺陷 | OPEN |

> 注：全部 50 条热门 PR 均为 OPEN 状态，显示**社区 PR 合并速度显著滞后**，是本生态的明显特征。

---

## 二、社区需求趋势（Issues 提炼）

1. **⚠️ 安全与信任边界（最高热度，46 评论）** — Issue [#492](https://github.com/anthropics/skills/issues/492)：社区 Skill 冒用 `anthropic/` 命名空间分发，用户误授予高权限。签名/来源验证是生态最迫切的基础设施需求。
2. **组织级 Skill 分发** — [#228](https://github.com/anthropics/skills/issues/228)（17 评论）：企业内共享 Skill 库，替代手动传 `.skill` 文件的原始流程。
3. **Skill 触发/评估可靠性** — [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)：`run_eval.py` 并行 worker 交叉污染导致触发率恒为 0%，评估体系存在系统性缺陷。
4. **上下文经济性** — [#1487](https://github.com/anthropics/skills/issues/1487)：`claude-api` skill 单次注入 ~156k token 耗尽上下文；Skill 的 token 效率成为准入标准呼声。
5. **AI 输出质量门禁** — [#1385](https://github.com/anthropics/skills/issues/1385)：校准 → 对抗审查 → 交付验证的三段式质量流水线提案，社区哲学讨论活跃。
6. **Agent 记忆与治理** — [#1329](https://github.com/anthropics/skills/issues/1329)（compact-memory 符号化压缩）、[#412](https://github.com/anthropics/skills/issues/412)（agent-governance）。
7. **跨平台健壮性** — Windows 兼容问题反复出现（[#1120](https://github.com/anthropics/skills/issues/1120)、#1298），社区要求 Skill 脚本跨 OS 测试。

---

## 三、高潜力待合并 Skills（活跃但未合并）

- **[#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder MCP 2.x 兼容修复** — 修复关键生态兼容性问题，落地优先级最高
- **[#1298](https://github.com/anthropics/skills/pull/1298) skill-creator 评估隔离修复** — 与 #556/#1352 两大热门 Issue 直接呼应
- **[#2019](https://github.com/anthropics/skills/pull/2019) xlsx 外链风险误报修复** — 已有明确 Issue 对应（#2013），指向性强
- **[#1997](https://github.com/anthropics/skills/pull/1997) YAML frontmatter 解析修复** — 影响所有 Skill 元数据准确性
- **[#1245](https://github.com/anthropics/skills/pull/1245) Notion Spec-to-Implementation** — 持续更新 4 个月，作者响应积极
- **[#1423](https://github.com/anthropics/skills/pull/1423) delivery-verification 质量门禁** — 12 月仍在更新，与 #1385 提案形成闭环

---

## 四、生态洞察（一句话总结）

**社区最集中的诉求是"信任与可靠性"**——从命名空间冒用（安全）、0% 触发率（评估失效）、156k token 注入（上下文滥用）到 Windows 崩溃（兼容性），社区正推动 Skills 生态从"功能堆叠期"进入"工程可信期"，而大量长期未合并的 PR 也表明官方审核吞吐量已成为生态瓶颈。

---

# Claude Code 社区动态日报 · 2026-12-12

## 1. 今日速览

Claude Code 发布 **v2.1.346**，为 macOS 沙盒新增 `sandbox.allowNewRepositories` 配置，允许沙盒内克隆/创建 git 仓库，并改进了插件卸载的密钥清理提示。今日社区无活跃 PR，Issue 区以积压的老问题批量进入 `stale` 关闭流程为主，多焦点集中在 MCP 连接器（Shopify、Gmail、Google Drive、Microsoft 365）和 Desktop Code 标签页的体验改进。

## 2. 版本发布

**v2.1.346**
- 新增 macOS 配置项 `sandbox.allowNewRepositories`：开启后，沙盒内命令可在项目内克隆或创建 git 仓库。
- `claude plugin uninstall` 与 `/plugin` 现在会在插件遗留的选项或密钥可能未被删除时给出警告及处理指引。

## 3. 社区热点 Issues

1. **#99407** Shopify 连接器无法同时连接多个开发店铺（12 评论）— 主题开发者通常在一个组织内管理 9 个店铺（源码店、CI 店、每开发者一店），而连接器一个 Claude 实例只能连一个店，是多租户工作流的硬伤。[链接](https://github.com/anthropics/claude-code/issues/99407)
2. **#92087** 订阅计划需支持关闭现金 Usage Credits（5 👍）— 长时间无人值守任务可能烧掉额外现金，用户强烈要求可切换开关。[链接](https://github.com/anthropics/claude-code/issues/92087)
3. **#96713** 模型可调用、权限门控的 Compact 工具（6 评论）— 长会话中"persist → compact → re-read"工作流的自动化诉求，此前多次被关闭但社区持续追问。[链接](https://github.com/anthropics/claude-code/issues/96713)
4. **#106539** 浏览器工具调用卡死 23 分钟无超时，浪费 76 万 token（Windows）— 工具层缺少超时机制的典型案例，直接影响成本。[链接](https://github.com/anthropics/claude-code/issues/106539)
5. **#102436** 按项目粒度启停 connectors / skills（4 评论）— 全局配置污染各项目，用户要求项目级隔离。[链接](https://github.com/anthropics/claude-code/issues/102436)
6. **#99609** Remote Control 移动端无法批准 computer-use 的 "Request Full Control" — 权限卡片卡在 "Running…"，移动端远程操控的关键断点。[链接](https://github.com/anthropics/claude-code/issues/99609)
7. **#101157** Gmail 连接器停止返回 Workspace 别名邮件 — 2026-10-05 之后同一封件 Gmail App 可见、Claude 查不到，疑似连接器索引回归。[链接](https://github.com/anthropics/claude-code/issues/101157)
8. **#103018** Desktop 内置 `ccd_turn` 工具（任务列表/回合框）计入 plan 限额且 /usage 无法归因 — 隐藏成本问题，报告者已两次修订成本估算，质量高。[链接](https://github.com/anthropics/claude-code/issues/103018)
9. **#108839** `claude --resume` 在 Remote Control 后台服务器派生的会话上会误附加到服务器 — jobId 注册逻辑错误，影响后台多会话管理。[链接](https://github.com/anthropics/claude-code/issues/108839)
10. **#109016** 云端定时任务在最后一轮结束后约 1 分钟被重投到同一会话 — Routines 可靠性问题，可能导致意外的重复执行。[链接](https://github.com/anthropics/claude-code/issues/109016)

## 4. 重要 PR 进展

过去 24 小时无活跃 PR 更新，本节省略。

## 5. 功能需求趋势

- **MCP 连接器能力升级**：多店铺/多仓库支持（#99407、#108314）、按项目/按次运行的粒度启停（#102436、#96832）、Google Drive/Sheets 细粒度编辑（#95178）、二进制附件读取（#102390）。这是当前最密集的需求方向。
- **成本控制与透明度**：Usage Credits 开关（#92087）、隐藏 token 消耗归因（#103018、#106539）。
- **Desktop / 多端体验**：侧栏会话整理与 inbox 化（#109182、#104002）、企业系统拉起会话（#104844）。
- **长会话自治工作流**：自动 Compact 工具（#96713）、定时任务可靠性（#109016、#103724）。

## 6. 开发者关注点

- **成本失控是最大痛点**：无超时的工具调用可烧掉数十万 token（#106539）；无人值守任务的现金扣费（#92087）与无法归因的隐性消耗（#103018）反复被提及。
- **Routines / 后台会话可靠性不足**：定时任务重复投递（#109016）、OAuth 过期后任务假报 SUCCEEDED（#103724）、`--resume` 附着错对象（#108839）。
- **连接器功能不对称**：Web UI 能做的事（多仓库 cloud session、别名邮件、Sheet 单元格编辑）CLI/连接器做不到，形成能力断层。
- **指令遵循退化**：多个 issue 反映模型无视 memory 中的零自主性指令自行改代码（#106981、#108906），标记为 regression，值得关注后续模型侧修复。
- **误判安全过滤**：合法漏洞赏金工作被安全过滤器误拦（#109174）。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-12-12

## 1. 今日速览

Codex 正式发布 **rust-v0.177.3**，GPT-6.3 Astra 成为默认模型并登陆 Amazon Bedrock 和 Google Vertex AI。但新模型上线后 **"at capacity" 容量报错** 成为当日最集中的投诉，多个用户在零配额使用率下遭遇长时间重试阻塞。同时，Windows 桌面端长期积累的体验问题（登录重定向、config 损坏、侧栏泄漏 ChatGPT 会话）仍在持续发酵。

---

## 2. 版本发布

**rust-v0.177.3**（[#67276](https://github.com/openai/codex/issues/67276)）
- **新特性**：GPT-6.3 Astra 成为内置目录默认模型，并可通过 Amazon Bedrock 与 Google Vertex AI 使用
- **修复**：隐藏 Bedrock/Vertex 上不支持的 Persistent reasoning 选项，以及 Vertex 上不支持的 Fast mode

---

## 3. 社区热点 Issues

1. **[#28015](https://github.com/openai/codex/issues/28015)** CLI 网络安全误判反复打断正常本地仓库维护（26 评论）。正常 DevOps 操作被误标记为网络攻击风险，干扰付费会话，是运行时间最长的安全检查误报类 issue。
2. **[#39989](https://github.com/openai/codex/issues/39989)** Windows 桌面重启后"最近"列表仍显示已删除会话（21 评论），影响多桌面同步的数据一致性问题。
3. **[#39467](https://github.com/openai/codex/issues/39467)** Windows 登录强制跳转手机号验证页导致桌面端完全不可用（14 评论），免费用户被完全挡在门外。
4. **[#26421](https://github.com/openai/codex/issues/26421)** 非原子写入导致断电后 `config.toml` 被清零为 NUL 字节（14 评论）。缺少 `FlushFileBuffers`，属数据丢失级严重缺陷。
5. **[#56663](https://github.com/openai/codex/issues/56663)** 选择"Full access"实际发送未定义的 `permission_profile: "managed"`，静默降级为 workspace-write（12 评论），涉及沙箱权限安全问题。
6. **[#67099](https://github.com/openai/codex/issues/67099)** Codex 侧栏泄漏 ChatGPT 项目与置顶聊天（11 评论，昨日新增），跨产品数据隔离问题，一天内迅速聚集关注。
7. **[#65805](https://github.com/openai/codex/issues/65805)** GPT-6.2 模型行为质量反馈：过度工程、功能回退、验证不足（10 评论），反映模型行为在新旧版本切换期的回归。
8. **[#61679](https://github.com/openai/codex/issues/61679)** Apps 工具目录全量随请求发送，新会话即超出上下文窗口并触发压缩循环（8 评论），严重浪费 token。
9. **[#67410](https://github.com/openai/codex/issues/67410)** Local mode 自 12/10 起持续 `server_overloaded`（4 评论，今日新增），与 #67428、#67435 同为 GPT-6.3 上线后的容量故障。
10. **[#67427](https://github.com/openai/codex/issues/67427)** 疑似 GPT-6.3 发布后图像生成审核出现回退（3 评论，今日新增），普通游戏美术素材被误拒。

---

## 4. 重要 PR 进展

1. **[#67412](https://github.com/openai/codex/pull/67412)** 用 Bazel 构建沙箱化 V8，为 Code Mode host 的 Cargo 构建优化依赖下载逻辑。
2. **[#67380](https://github.com/openai/codex/pull/67380)** 按订阅计划选择 TUI 默认模型：消费者/企业账户默认 `gpt-6.3-astra` Light，其他工作区账户默认 `gpt-6.2-sol` Medium，并尊重升级 opt-out。
3. **[#67370](https://github.com/openai/codex/pull/67370)** TUI 中提供线程级 GPT-6.3 Astra 试用，含新会话动画欢迎与"在此线程试用"入口。
4. **[#65812](https://github.com/openai/codex/pull/65812)** 默认从面向模型的目录中省略 skill 描述（`omit_skill_descriptions` 转为 stable 默认开启），直接缓解 #61679 类上下文膨胀问题。
5. **[#67359](https://github.com/openai/codex/pull/67359)** 升级 `rmcp` 至 3.12.1 并保持 MCP 客户端兼容，解决 refresh 时 `scope` 丢失导致授权拒绝的问题。
6. **[#65367](https://github.com/openai/codex/pull/65367)** Windows TUI 启用 bracketed paste，修复虚拟终端输入模式下 `Shift+Enter` 退化为 `Enter` 的问题。
7. **[#67360](https://github.com/openai/codex/pull/67360) / [#67361](https://github.com/openai/codex/pull/67361)** TUI Cloud 线程按视口需求分页加载历史，并保持连接 Cloud 期间草稿可编辑——一组提升 Cloud 多端体验的改进。
8. **[#67353](https://github.com/openai/codex/pull/67353)** 调整 `AGENTS.md` 指令与附加上下文的注入顺序，规范化提示组装逻辑。
9. **[#67347](https://github.com/openai/codex/pull/67347) / [#67352](https://github.com/openai/codex/pull/67352)** Guardian 安全审查优化：从历史中剔除父模型加密推理密文（节省预算），并改为按审查者自判 `p_deny` 请求 rationale，移除固定 90% 阈值。
10. **[#67324](https://github.com/openai/codex/pull/67324)** 凭证整文件掩码时保留尾部换行符，避免破坏面向行的读取器——细节级安全修复。

---

## 5. 功能需求趋势

- **容量与稳定性**：GPT-6.3 上线引发大量 capacity / server_overloaded 投诉（#67410、#67428、#67435、#66593），是当前最紧迫的服务端问题。
- **多 agent 协作**：#67334 提出 Team Mode——多专家 agent 共享 token 预算、自主协作，反映社区对 agent 编排的期待。
- **终端共享与可视化**：#60826 希望桌面端提供 agent 与人类共享的可见终端，支持授权交接。
- **云与企业集成**：Bedrock/Vertex 支持已落地（v0.177.3），但配套选项兼容性仍在修补；Cloud 线程管理是 PR 端的活跃方向。
- **本地/自定义模型支持**：#67431 反映自定义 API provider 下 GPT-6.3 缺失于模型选择器。

---

## 6. 开发者关注点

- **安全检查误报是长期痛点**：#28015、#66057、#60060 显示合法 DevOps/DBMS/本地维护工作被反复打断，社区呼吁更精准的判定或白名单机制。
- **Windows 桌面质量欠账较多**：登录不可用（#39467）、config 原子性写入（#26421）、沙箱权限降级（#56663）、侧栏数据泄漏（#67099）——Windows 专属 issue 占热点榜近半，是最需投入的平台。
- **模型行为回归**：GPT-6.2 时代的过度工程/提前终止（#65805、#63325），加上 GPT-6.3 首日的容量故障与疑似审核回退（#67427），用户对模型切换的稳定性明显不满。
- **上下文/token 效率**：工具目录全量注入（#61679）与 Guardian 历史加密负载（PR #67347）都指向 token 预算管理，官方已在 PR 侧积极优化。

**总体判断**：GPT-6.3 Astra 的发布节奏激进（默认模型 + 试用引导 + 企业云三线并进），但服务端容量与首日回归问题集中爆发；产品工程侧（TUI、Cloud、安全审查）迭代密集，PR 活跃度健康。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-12）

## 一、今日速览

今日发布了 **v0.75.0-nightly** 版本，核心修复聚焦于流中断和 agent markdown 文件的识别问题。Issue 区围绕 subagent（子代理）生态展开大量讨论，尤其是 #22323（subagent 达到 MAX_TURNS 后误报成功）热度最高。PR 方面安全类修复密集落地，包括 base64 参数校验、GIT_* 环境变量阻断、shell 解析对齐 bash 规范等。

---

## 二、版本发布

**v0.75.0-nightly.20261212.g2ecf9dce4**
- fix(core): 阻止 InvalidStream 和 hook 终止的轮次落入 checkNextSpeaker 逻辑（#30731 by @tadipavan）
- fix(core): 识别符号链接形式的 agent markdown 文件（by @duvanka-prasad）

链接：https://github.com/google-gemini/gemini-cli/releases

---

## 三、社区热点 Issues

1. **#22323 Subagent 触发 MAX_TURNS 后误报 GOAL 成功**（14 评论，P1）
   `codebase_investigator` 达到轮次上限却报告 `success`/`GOAL`，掩盖了实际中断。这是可信度问题——用户可能基于错误结果继续操作，值得高度关注。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 通用 agent 挂起**（8 评论，8 👍，P1）
   agent 挂起超过一小时无响应，简单操作（如创建文件夹）也卡死，用户只能显式禁止 subagent 才能绕过。影响面广。
   https://github.com/google-gemini/gemini-cli/issues/21409

3. **#19873 零依赖 OS 沙箱 + 执行后意图路由**（9 评论，P2）
   提出 Gemini 3 原生偏好 bash 工具链（grep/cat/sed/awk），应通过沙箱释放这种能力而不牺牲安全。方向性增强提案。
   https://github.com/google-gemini/gemini-cli/issues/19873

4. **#22745 AST 感知的文件读取/搜索/映射评估**（7 评论，EPIC）
   探索 AST 工具（ast-grep、tilth、glyph）能否减少误读、降低 token 噪音，可能重塑 codebase_investigator 底层能力。
   https://github.com/google-gemini/gemini-cli/issues/22745

5. **#21968 Gemini 不主动使用 skills 和 subagents**（7 评论，P2）
   用户配置了 gradle/git skills 后模型几乎从不自主调用，需显式指令。反映 agent 路由决策质量的核心痛点。
   https://github.com/google-gemini/gemini-cli/issues/21968

6. **#24246 超过 128 工具时触发 400 错误**（3 评论，P2）
   工具数量过多直接报错，缺少作用域内的工具数量限制策略。MCP 重度用户会遇到。
   https://github.com/google-gemini/gemini-cli/issues/24246

7. **#22267 Browser Agent 忽略 settings.json 覆盖配置**（5 评论，P2）
   AgentRegistry 正确读取了配置但实际未生效（如 maxTurns），配置链路存在断裂。
   https://github.com/google-gemini/gemini-cli/issues/22267

8. **#30781 headless 运行因 chats 目录膨胀导致 OOM 崩溃**（今日新增）
   循环执行约 1 万次后，session 清理一次性读取所有 session 文件导致堆内存溢出。CI/自动化场景的关键新问题。
   https://github.com/google-gemini/gemini-cli/issues/30781

9. **#21983 browser subagent 在 Wayland 下失败**（4 评论，P1）
   Linux 桌面生态（Wayland 已成主流）兼容性问题，且与 #22323 类似误报 GOAL。
   https://github.com/google-gemini/gemini-cli/issues/21983

10. **#23571 模型频繁在随机位置创建临时脚本**（4 评论，P2）
    限制 shell 后模型散落编辑脚本于各目录，污染工作区，提交前清理成本高。
    https://github.com/google-gemini/gemini-cli/issues/23571

---

## 四、重要 PR 进展

1. **#30738（P1）base64 参数与路径严格校验**
   实现 BSD/GNU base64 参数校验，防止 URL 解码路径遍历，统一大小写和 `.exe` 变体的危险命令分类。安全硬化的重点 PR。
   https://github.com/google-gemini/gemini-cli/pull/30738

2. **#30773（已合并）阻断影响执行的 GIT_* 环境变量**
   在项目 `.env` 和 getSafeGitEnv 中拦截 `GIT_SSH_COMMAND`、`GIT_EXEC_PATH` 等可被注入执行代码的变量。重要供应链安全修复。
   https://github.com/google-gemini/gemini-cli/pull/30773

3. **#30748 shell 注释与续行解析对齐 bash 词边界**
   修正 tree-sitter-bash 将换页/垂直制表符等误判为词分隔符导致的命令安全判断偏差。
   https://github.com/google-gemini/gemini-cli/pull/30748

4. **#30777（P2）复杂度分数路由到可配置模型**
   新增 `modelConfigs.numericalRouting`，简单请求走 Flash Lite、常规任务用指定模型、难题保留 Pro。灵活的模型分层路由。
   https://github.com/google-gemini/gemini-cli/pull/30777

5. **#30754 read_file 不再阻塞于 FIFO**
   修复无写者的 FIFO 读取挂起、4 次之后拖垮 libuv 线程池的问题，非普通文件报错、安全读取加 `O_NONBLOCK`。
   https://github.com/google-gemini/gemini-cli/pull/30754

6. **#30768 压缩摘要失败时优雅降级**
   阻止 ChatCompressionService 辅助 LLM 调用的瞬时错误中断用户整轮对话。
   https://github.com/google-gemini/gemini-cli/pull/30768

7. **#30775（已合并）MCP 工具发现超时从 10 分钟降至 30 秒**
   修复慢/死 MCP 服务器导致 CLI 启动长时间阻塞的问题（#28355），实用性显著。
   https://github.com/google-gemini/gemini-cli/pull/30775

8. **#30779 CI 补丁发布前强制 actor 授权校验**
   发布工作流从“信任评论”改为 fail-closed 授权检查，防止未授权用户触发 prod 发布。
   https://github.com/google-gemini/gemini-cli/pull/30779

9. **#30766 保留 MCP structuredContent 响应**
   对齐 MCP 2025-06-18 规范，不再丢弃 `structuredContent` 数据，提升 MCP 工具数据完整性。
   https://github.com/google-gemini/gemini-cli/pull/30766

10. **#30769 /dev/null 等虚拟设备路径免除安全确认**
    修复 untrustedContextTracker 对 `/` 开头 token 一刀切触发安全弹窗的误报，降低交互噪音。
    https://github.com/google-gemini/gemini-cli/pull/30769

---

## 五、功能需求趋势

- **Subagent 体系成熟化**（最热方向）：修复误报状态（#22323）、挂起（#21409）、自主调用不足（#21968）、bug 报告缺 subagent 上下文（#21763）、轨迹可分享（#22598）、并行协作与共享内存（#18287）、后台运行 Ctrl+B（#22741）——subagent 已成为核心演进主线。
- **AST 感知代码工具**：#22745/#22746/#22747 系列 EPIC，探索 ast-grep 等，目标是精确方法边界读取、token 节省。
- **Token 效率**：#19561 提出“精准提取”分层读取策略，降低 36.6k/turn 的上下文基线。
- **模型路由灵活性**：#30777 数值分类路由 + Flash Lite 分层，响应低成本场景需求。
- **Browser Agent 健壮性**：会话接管与锁恢复（#22232）、Wayland 支持（#21983）、配置生效（#22267）。
- **任务持久化**：#18836/#21000 主张用文件 CRUD 替换 WriteToDo，解决上下文腐化和跨会话记忆丢失。

---

## 六、开发者关注点

1. **可靠性是最大痛点**：agent 挂起、误报成功、OOM 崩溃（#30781）、hook 崩溃（#22186）——自动化/headless 用户尤其受影响。
2. **安全性与可用性的平衡**：社区既希望放开 bash 原生能力（#19873），又要求抑制 `git reset --force` 等破坏性行为（#22672）；维护者今日的多个安全 PR 显示团队正系统化收紧命令信任边界，同时修复误报（#30769）。
3. **工作区卫生**：临时脚本乱放（#23571）影响可提交性。
4. **MCP 生态兼容**：超时治理（#30775）、structuredContent（#30766）、工具数量上限（#24246）是 MCP 重度用户的核心关切。
5. **可观测性**：/bug 报告缺 subagent 上下文、轨迹难以导出评估（#22601 eval 基础设施），调试体验仍是短板。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报 — 2026-12-12

## 今日速览

昨日 Copilot CLI 连发三个修复版本（v1.0.126-0 至 126-2），集中解决托管策略刷新、沙箱隔离和 MCP 连接反馈等问题，与近日 #5744、#5752 等企业策略相关 Issue 的大量反馈形成呼应。社区方面，MCP OAuth 令牌复用、BYOK 计费准确性以及企业策略刷新失败成为讨论焦点。

## 版本发布

**v1.0.126-2 / 1.0.126-1 / 1.0.126-0（近 24 小时密集发布）**
- **策略与安全**：修复托管设置刷新失败时 `--yolo` 禁用状态被误保持的问题；沙箱错误提示更完善（`$` 转义、denied path 变量提示）；沙箱 shell 在全平台隔离 `GH_CONFIG_DIR`（修复 Windows 下 `gh --version`）
- **MCP / 插件**：`/mcp add` 失败时显示服务器端解释；大 marketplace 插件安装/更新卡顿修复；会话压缩时长参数名工具搜索回放失败修复
- **体验优化**：系统休眠/断网唤醒后下一条 prompt 延迟降低；粘贴文件路径后按 Backspace 的行为修复
- **延续 v1.0.125**：ACP 客户端可在活跃 turn 中发送后续消息（不再取消/重启）；macOS 沙箱支持 Mach 服务前缀授权

## 社区热点 Issues

1. **[#5750](https://github.com/github/copilot-cli/issues/5750)** [OPEN] 托管设置后台刷新与子代理会话竞争，将 "Superseded" 误判为 Failed 并永久置位 `policy_failed: true` — 长会话 + 子代理场景下策略被错误锁死，企业用户影响大。
2. **[#5744](https://github.com/github/copilot-cli/issues/5744)** [CLOSED] 无托管策略时刷新失败导致排队 turn 暂停 — 已关闭，疑似被 1.0.126-2 修复，与 #5750、#5752 同族。
3. **[#5752](https://github.com/github/copilot-cli/issues/5752)** [CLOSED] 无策略配置下反复报 "Managed plugin policy could not be applied" — 当日创建当日关闭，响应速度快。
4. **[#5741](https://github.com/github/copilot-cli/issues/5741)** [OPEN] 纯 BYOK 使用仍消耗 premium requests / AI Credits 余额 — 计费准确性问题，对重度自定义模型用户是直接成本问题。
5. **[#5751](https://github.com/github/copilot-cli/issues/5751)** [OPEN] `/compact` 因 system prompt 与 tool_choice 变化错失 prompt cache，压缩请求全量重写缓存 — 直接影响长会话成本。
6. **[#2165](https://github.com/github/copilot-cli/issues/2165)** [OPEN] Ubuntu keychain 支持损坏且文档有误 — 👍 24、存活近 9 个月，Linux 认证长期痛点。
7. **[#5611](https://github.com/github/copilot-cli/issues/5611)** [OPEN] macOS 上 Microsoft Entra 登录窗口无法输入/粘贴 — 15 条评论，企业 SSO 用户被阻断。
8. **[#5734](https://github.com/github/copilot-cli/issues/5734)** [OPEN] Windows 上启用 tgrep 后每分钟约 30 次进程创建/退出，CreateProcessW 争锁可阻塞 3-5 秒 — 多会话场景的实打实性能问题。
9. **[#5745](https://github.com/github/copilot-cli/issues/5745)** [OPEN] 请求 CLI 加载 GitHub 组织级自定义指令（与 IDE 对齐）— 👍 5，企业配置一致性诉求。
10. **[#5747](https://github.com/github/copilot-cli/issues/5747)** [OPEN] 普通编码会话被反复误判为网络安全风险（HTTP 422）且不提示触发点 — 误报中断合法工作，影响体验。

其他值得留意：#5748（消息书签功能提案）、#5743（Entra broker MCP 令牌跨会话不复用，从 #4695 拆分）、#4695 已关闭（HTTP MCP OAuth 复用修复）。

## 重要 PR 进展

过去 24 小时仅 1 条 PR 更新：

- **[#5684](https://github.com/github/copilot-cli/pull/5684)** [OPEN] fix(install): 安装失败时保留现有二进制 — 目前中断的解压会直接覆盖 `$PREFIX/bin/copilot`，导致可用安装被部分损坏的可执行文件替换。该 PR 改为先在目标文件系统的临时目录中暂存替换文件，校验非空并设置可执行位后再落地。对自动更新链路的可靠性提升明显，建议关注合入进度。

## 功能需求趋势

- **企业/托管策略可靠性**：#5750、#5744、#5745、#5752 密集出现，说明企业部署规模在扩大，策略刷新、组织指令加载的稳定性与 IDE 一致性是当前最强诉求。
- **BYOK 与自定义模型**：#5741、#5371、#5749 反映自定义 provider 的计费、环境变量识别和 Fusion 模型路由透明度均有待完善。
- **成本与缓存效率**：#5751 的 prompt cache 命中问题显示社区开始精细化关注 token 成本。
- **沙箱能力扩展**：#5739（MXC `customPosixShm`）表明 agent 沙箱场景的用户在深挖细粒度权限。
- **上下文工具增强**：#5746（LSP 工具补齐符号范围、code actions、诊断）指向减少 grep/整文件读取的上下文消耗。
- **远程/移动会话体验**：#5117（移动端附件）、#3021（Docker/CI 会话状态持久化）持续有回声。

## 开发者关注点

1. **认证与令牌生命周期**是最高频痛点：OSX Entra 登录窗 (#5611)、Ubuntu keychain (#2165)、Entra broker MCP 令牌不复用 (#5743)、MCP OAuth 缓存键混乱（#4695 已修）——跨平台凭据管理仍是薄弱环节。
2. **长会话稳定性**：自动审批约 1 小时后失效 (#4764)、调度器静默漏触发 (#5665)、策略失败锁死 (#5750) 表明长时间运行会话的状态管理需要系统性加固。
3. **Windows 平台性能**：进程高频创建争锁 (#5734) 与 reasoning 时间轴缺失 (#5742) 提示 Windows 体验落后于 macOS/Linux。
4. **误报与可观测性**：安全误报 (#5747) 不指明触发内容、模型路由无提示 (#5749) 都指向“黑盒”体验，社区要求更透明的错误反馈。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 — 2026-12-12

## 一、今日速览

OpenCode 今日发布两个版本：**opencode-pty v0.6.1**（进程守护修复更新）和重磅预览版 **opencode-native v0.1.0-preview.6**——一个用 Rust 重写的终端客户端。社区方面，Windows 平台的黑窗闪烁问题（#52266，28 条评论）持续发酵，成为当日讨论最热烈的 Issue；PR 侧 ACP 外部代理后端支持（#68406）是架构层面的重要进展。

---

## 二、版本发布

### 1. process-daemon v0.6.1（opencode-pty 0.6.1, protocol 9）
- 发布至 npm：`@opencode/pty@0.6.1`
- 来自 `packages/process-daemon` 包，协议版本升至 9

### 2. opencode-native v0.1.0-preview.6 ⭐
- 全新 Rust 编写的终端客户端，外观与操作方式与现有 `opencode` TUI 一致
- 复用相同的服务端（服务端已包含在下载中）
- **注意：这是预览版**，目前仅在 Linux x64 上实测通过；macOS、Windows 与 Linux arm64 构建方式相同但未经充分验证

---

## 三、社区热点 Issues

1. **#52266 [OPEN]** — Windows 上每个被拉起的控制台进程（如 git.exe，约 1 次/秒）都会闪现黑色窗口。原因是 spawn 未传 `CREATE_NO_WINDOW`，是 #22414 / #31629 的再次上报。28 条评论、15 👍，Windows 用户的核心痛点。[链接](https://github.com/anomalyco/opencode/issues/52266)

2. **#28030 [CLOSED]** — Desktop 应用支持删除项目。29 👍、24 条评论，高需求功能今日关闭，说明已实现。[链接](https://github.com/anomalyco/opencode/issues/28030)

3. **#36347 [OPEN]** — V2 中权限请求与问答表单是进程本地的，服务重启会摧毁挂起的请求。需要持久化机制，关系到管理服务重启的连续性，属架构级问题。[链接](https://github.com/anomalyco/opencode/issues/36347)

4. **#25142 [OPEN]** — 请求 tui.json 配置控制内容区最大宽度/水平边距，宽终端下可读内容被压缩，影响日常体验。[链接](https://github.com/anomalyco/opencode/issues/25142)

5. **#64733 [OPEN]** — 会话与子代理默认无步数/时间/成本上限，真实使用中任务自主运行 2–3.5 小时耗费约 $35 后需手动中止，涉及成本安全。[链接](https://github.com/anomalyco/opencode/issues/64733)

6. **#69899 [OPEN]** — 2.4.4 升级后 Gemini 请求全部 400 "Invalid JSON payload"（回归问题），请求体混入 OpenAI/Responses 风格字段。[链接](https://github.com/anomalyco/opencode/issues/69899)

7. **#59664 [OPEN]** — TUI 在 OSC52 仅"尝试"复制时也显示成功 toast，VTE 终端（不支持 OSC52）用户被误导。[链接](https://github.com/anomalyco/opencode/issues/59664)

8. **#50775 [OPEN]** — 一个畸形工具结果导致整个会话永久卡死（"Failed to drain Session"），单晚出现 33 次，稳定性问题。[链接](https://github.com/anomalyco/opencode/issues/50775)

9. **#69686 [CLOSED]** — MCP 工具 schema 首次请求的键序与后续不同，破坏前缀缓存（增加成本），今日已修复关闭，值得关注缓存优化方向。[链接](https://github.com/anomalyco/opencode/issues/69686)

10. **#70310 [OPEN]** — 插件缓存 `~/.cache/opencode/npm` 无限增长且永不回收，长期磁盘占用隐患。[链接](https://github.com/anomalyco/opencode/issues/70310)

---

## 四、重要 PR 进展

1. **#68406 [OPEN]** — 支持外部 ACP 代理作为 turn 后端（首个支持 Antigravity）。OpenCode 已支持 ACP 客户端侧，现在打通代理侧，架构级扩展。[链接](https://github.com/anomalyco/opencode/pull/68406)

2. **#70206 [OPEN]** — 修复 Azure 与 Google Vertex 上 provider identity token 的传递，保留调用方授权信息。[链接](https://github.com/anomalyco/opencode/pull/70206)

3. **#70135 [OPEN]** — TUI mini footer 显示会话总成本，含 resume/reconnect 场景，呼应成本可见性需求。[链接](https://github.com/anomalyco/opencode/pull/70135)

4. **#70266 [OPEN]** — codemode 工具数据归一化避免 JSON 文本往返拷贝，大字符串场景的性能优化。[链接](https://github.com/anomalyco/opencode/pull/70266)

5. **#69613 [OPEN]** — 修复粗体标记紧邻中文文本时渲染为星号的问题，改善中文用户体验。[链接](https://github.com/anomalyco/opencode/pull/69613)

6. **#69027 [OPEN]** — 新建 PowerShell 脚本写入 UTF-8 BOM，解决 Windows PowerShell 5.1 以 ANSI 读取非 ASCII 脚本的问题。[链接](https://github.com/anomalyco/opencode/pull/69027)

7. **#68430→已关闭 / #68406 之外** — **#68430 [CLOSED]**：修复 openai-compatible-responses 丢弃 `reasoning_text.delta`，vLLM 推理过程此前不可见。[链接](https://github.com/anomalyco/opencode/issues/68430)

8. **#66992 [OPEN]** — 导出 `SessionContext`/`SessionRequest` 插件 hook 类型并文档化工具重命名，改善插件开发者体验。[链接](https://github.com/anomalyco/opencode/pull/66992)

9. **#70267 [OPEN]** — 修复工具结果元数据含 undefined 导致调用无法结算，归一化插件元数据后再发布会话事件。[链接](https://github.com/anomalyco/opencode/pull/70267)

10. **#70362 [OPEN]** — GUI 插件改进大 Markdown 文件预览与行链接导航，宽 GFM 表格渲染优化。[链接](https://github.com/anomalyco/opencode/pull/70362)

此外，今日有多个 flaky 测试修复（#70329/#70330/#70334）快速关闭对应 issue，CI 稳定性维护节奏很快。

---

## 五、功能需求趋势

- **Rust 客户端**：opencode-native 预览版发布，社区关注跨平台验证进展
- **成本与安全控制**：会话/子代理的步数、时长、成本上限（#64733）；TUI 成本展示（#70135）是热点
- **会话管理体验**：不新建会话即可清除上下文（#31657）、长会话转写大纲与消息跳转（#64367）、Desktop 删除项目（#28030，已实现）
- **TUI/Web/Desktop 一致性**：copy-on-select 移植到 Desktop（#65902）、TUI 布局可配置（#25142）、导航实验反馈（#70343）
- **外部代理生态集成**：ACP 代理后端（Antigravity）、PocketClaw iOS/Mac 客户端进入生态文档（#70370）

---

## 六、开发者关注点

1. **Windows 体验仍是最大痛点**：控制台黑窗闪烁、PowerShell 编码、CI CRLF 问题（#70322）频发
2. **会话稳定性**：畸形工具结果卡死会话（#50775）、NUL 字节破坏请求（#58354）、权限请求重启丢失（#36347）——数据归一化与持久化是修复主线
3. **版本升级回归**：2.4.4 引入 Gemini 请求破坏（#69899），提示升级需谨慎
4. **成本敏感**：MCP schema 键序破坏前缀缓存（已修复）、子代理无成本上限，社区对 token 成本高度敏感
5. **插件开发者体验**：插件重载导致运行中 turn 失败（#69988）、类型导出缺失（#66992）、缓存无限增长（#70310）
6. **本地/自托管模型支持**：vLLM 推理流（#68430）、Venice/NVIDIA NIM 等 OpenAI 兼容端点的问题报告增多

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 — 2026-12-12

## 1. 今日速览

Qwen Code 今日发布 **v0.29.10**（CLI + Desktop + TypeScript SDK 三线同步更新），无破坏性变更。社区活跃度集中在 Managed Agent / serve 架构持续重构与性能优化上，wenshao 一人贡献了多条高质量 PR（目录缓存、SSE 多路复用、守护进程自动清理）。CI 稳定性问题（#14724 累计 692 条评论）仍是最大噪声源，同时 hooks/ACP 生命周期泄漏类 bug 今天集中暴露并已有对应修复 PR 提交。

## 2. 版本发布

- **v0.29.10**（[CLI](https://github.com/QwenLM/qwen-code/releases)）
  - 无已知破坏性变更
  - Feature: Web Shell 的 PR 列表将活跃 PR 排在已合并/关闭之前，并在 summary 徽章中突出最新活跃 PR
- **[desktop-v0.29.10](https://github.com/QwenLM/qwen-code/releases)**：桌面版同步发布，含 managed-agent 测试与修复
- **[sdk-typescript-v0.1.51](https://github.com/QwenLM/qwen-code/releases)**：捆绑 CLI v0.29.10

## 3. 社区热点 Issues

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724)** — Main CI Managed Agent gate 失败（无定位测试），累计 **692 条评论**，长期高噪声主 CI 追踪 issue，是 CI 稳定性的“慢性病”代表。
2. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258)**（已关闭）— MySQL 8.4 / Java 21 故障门控测试失败（进程崩溃不重复/不伪造语义），256 条评论后关闭，说明故障注入测试体系在收敛。
3. **[#17383](https://github.com/QwenLM/qwen-code/issues/17383)** — Managed Runtime Broker 会话卡死在 `RECOVERY_BLOCKED` 且无用户恢复路径。托管运行时的可用性硬伤，P2。
4. **[#20115](https://github.com/QwenLM/qwen-code/issues/20115)** — 一张超大图片导致 400 重试时丢弃请求中全部图片，误报“模型不支持图片输入”。直接影响本地 vision 模型用户体验，今天新报。
5. **[#13617](https://github.com/QwenLM/qwen-code/issues/13617)** — Session handover 命令：跨 actor 转移会话所有权。会话管理体系的重要拼图，已 ready-for-human。
6. **[#20025](https://github.com/QwenLM/qwen-code/issues/20025)** — PermissionRequest hook 替换输入后未释放被替代的 invocation，存在资源泄漏。当天已出修复 PR（#20118），响应速度快。
7. **[#20027](https://github.com/QwenLM/qwen-code/issues/20027)** — ACP 共享循环中 PreToolUse 上下文在取消回合时仍被投递，与文档语义不符。
8. **[#20098](https://github.com/QwenLM/qwen-code/issues/20098)** — `mergeSummaryPrs` 仅按 PR 编号去重，跨仓库同编号 PR 被误删。serve 目录正确性 bug。
9. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476)** — 将 `qwen serve` 从 CLI 包拆分为独立 `@qwen-code/serve` 包（P1，无行为变更）。影响面大的架构性重构。
10. **[#18408](https://github.com/QwenLM/qwen-code/issues/18408)** — 每晚 CodeQL 扫描被取消，安全标签页数据停滞，持续未解决。

## 4. 重要 PR 进展

1. **[#20118](https://github.com/QwenLM/qwen-code/pull/20118)** — 修复 PermissionRequest hook 替换后旧 invocation 未释放，与 #20025 配对，当天提出当天修。
2. **[#20117](https://github.com/QwenLM/qwen-code/pull/20117)** — ACP 回合取消时丢弃 PreToolUse 上下文，对齐文档与 legacy 循环行为，对应 #20027。
3. **[#19905](https://github.com/QwenLM/qwen-code/pull/19905)** — 跨工作空间会话搜索改为单流式请求 + 进度反馈，取代浏览器端爬取，Web Shell 搜索体验大改。
4. **[#19844](https://github.com/QwenLM/qwen-code/pull/19844)** — 守护进程自动后台清理：磁盘压力监控触发的清理、旧版本垃圾回收、手动/dry-run 清理命令。
5. **[#19886](https://github.com/QwenLM/qwen-code/pull/19886)** — Split View 外层 SSE 去重 + 多会话 SSE 多路复用，突破浏览器 HTTP/1.1 六连接上限。
6. **[#20006](https://github.com/QwenLM/qwen-code/pull/20006)**（已合并）— 消除大型 usage 记录的 JS 全量回放回退，单文件重放并行化，U+2028/U+2029 等边界直接处理。
7. **[#20047](https://github.com/QwenLM/qwen-code/pull/20047)** / **[#20053](https://github.com/QwenLM/qwen-code/pull/20053)** — Managed Agent 两项性能优化：空用户消息 claim 走无锁读、journal 资源引用合并为单条 SQL。
8. **[#20103](https://github.com/QwenLM/qwen-code/pull/20103)** — 状态溢出时保留 retained / 高权限 PR 绑定，并收尾 #19800 全部遗留 review 线程。
9. **[#19801](https://github.com/QwenLM/qwen-code/pull/19801)** — 设置页模型与 provider 合并为单一列表，按端点主机分组，显著简化配置 UX。
10. **[#20112](https://github.com/QwenLM/qwen-code/pull/20112)** — feat 分支 PR 补齐 Managed Agent Java 检查流程，降低分支合并风险。

## 5. 功能需求趋势

- **托管/服务化架构（Managed Agent + qwen serve）**：绝对主线——session 所有权移交、Action parking 门控、serve 拆包、故障注入门控测试，占高优 issue/PR 大头。
- **Web Shell 移动端与多会话体验**：触控侧栏拖拽、Split View 支持定时任务会话、模型设置合并、跨平台 UI 适配。
- **性能优化**：catalog 页面缓存、SSE 连接复用、usage 回放消除、SQL 批量化——多 PR 并行的系统性性能投入。
- **hooks/ACP 语义正确性**：生命周期（释放、取消、上下文投递）成为新的高密度 bug 带。
- **SDK 一致性**：Python/TypeScript SDK 的会话 fork、stdout 排空等边角持续修复。

## 6. 开发者关注点

- **CI 不稳定是最大痛点**：主 CI/E2E/Managed Agent gate 失败 issue 长期霸榜（#14724 已近 700 评论），CI Failure Patrol 每天标记大量 flaky 测试，deflake 类 issue（#20086/#20094/#20099/#20120 等）批量出现——测试基础设施可靠性亟需系统性治理。
- **托管运行时的故障恢复路径不完整**：`RECOVERY_BLOCKED` 卡死（#17383）等状态机死角让部署者缺少自救手段。
- **多模态错误信息误导**：图片 400 重试误报"模型不支持图片输入”（#20115），本地 vision 模型用户排查成本高。
- **资源生命周期纪律**：invocation 泄漏、stdout 未排空、socket 错误类型丢失等，反映异步代码路径的清理一致性还需加强。
- **每晚 CodeQL 中断**（#18408）使安全扫描数据出现盲区，建议优先修复。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*