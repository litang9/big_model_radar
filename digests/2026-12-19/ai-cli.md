# AI CLI 工具社区动态日报 2026-12-19

> 生成时间: 2026-12-18 23:40 UTC | 覆盖工具: 7 个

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
**数据日期：2026-12-19**

---

## 1. 生态全景

AI CLI 工具已从单一命令行助手演化为覆盖本地 CLI、桌面端、Web 会话、后台 Agent 的多形态产品矩阵，竞争焦点转移到**服务化架构（serve/daemon）、安全沙箱、MCP 生态深度集成**三大方向。工程侧进展普遍扎实（沙箱加固、子代理体系、可观测性），但**社区侧正在积累信任债务**——限额政策、stale 机器人误关、版本回归成为消耗用户耐心的主要变量。跨平台成熟度差异明显，Windows 生态几乎在所有工具中都是问题重灾区。整体正处于“能力快速扩张”与“稳定性/治理能力追赶”的赛跑阶段。

---

## 2. 各工具活跃度对比

| 工具 | 今日热点 Issue | 今日活跃 PR | Release | 当前阶段特征 |
|---|---|---|---|---|
| **Claude Code** | 10+（含大量 stale 批量关闭） | 1 | v2.1.353 | 功能 GA 期（MCP Skills），issue 治理受质疑 |
| **OpenAI Codex** | 10+（#58530 已 239 评论） | ~20 | 4 个 alpha（0.180.0 系列） | 高强度 alpha 迭代，安全体系（Guardian v3）收敛 |
| **Gemini CLI** | 10（子代理可靠性为主线） | 15+（含安全告警） | v0.76.0-nightly | 子代理体系深化，出现漏洞 PoC 探测 |
| **Copilot CLI** | 10 | 0 | v1.0.129 | 仓库即配置推进，但新版回归密集 |
| **OpenCode** | 10 | ~15（单人贡献约 15 个） | v2.6.4 | 架构重构期（Rune/Runtime crate 化） |
| **Qwen Code** | 10+ | 20+（@wenshao 主导） | 无 | 服务化架构主线，CI 噪音突出 |
| **Kimi CLI** | 0 | 0 | 无 | 无活动 |

---

## 3. 共同关注的功能方向

### 3.1 MCP 生态稳定性与 OAuth（6 家中 5 家）
- Claude Code：OAuth 存储中途被清空（#80422）、stdio 懒重连工具不可见（#108287）
- Codex：跨会话工具调用失败（#67776）、OAuth token 刷新全链路验证（PR #69248）
- Copilot：混合模型会话 MCP 命名空间 400（#5793）、多租户身份残留（#5799）
- Gemini CLI：发现机制快速失败修复
- Qwen Code：Java SDK 进程内 MCP 运行时（#21298）

**结论**：MCP 已成基础设施，但认证、动态工具可见性、跨会话稳定性是全行业未解的共性问题。

### 3.2 用量透明与成本可观测性（4 家）
- Codex：#58530（248 👍 / 239 评论，本月最大话题）+ #24182 用量持久显示
- Copilot：缓存 TTL 过短（#5220，29 👍）、上下文估算虚高 20 倍（620k vs 31k）
- Claude Code：未文档化设置的隐私/成本影响（#60955）、headless `earlier_results`
- Qwen Code：诊断面板、健康告警密集建设

### 3.3 权限/沙箱安全设计（4 家）
- Codex：Guardian v3 证据收敛、Linux 沙箱双加固
- Gemini CLI：破坏性命令防护（#22672）、OS 沙箱提案（#19873）
- OpenCode："Allow once" 默认主按钮（#72109 安全设计争议）
- Copilot：沙箱 TCP 阻断、autopilot 权限摩擦

### 3.4 多会话/后台 Agent 管理（5 家）
- Claude Code：Agent View 后台会话（#118091）
- Codex：上下文满自动分支续接、Dot 任务恢复唤醒
- OpenCode：Sessions 侧边栏（v2.6.4 核心）
- Qwen Code：Managed Agent 守护进程监管
- Gemini CLI：子代理后台化、可分享轨迹

### 3.5 Skills/子代理调度（3 家）
- Claude Code：MCP Skills GA 但短名执行失败（#118605）
- Gemini CLI：模型不主动使用 skills/子代理（#21968）、状态误报成功（#22323）
- OpenCode：提示中间 Skill 补全（#40689）

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | MCP Skills 生态、headless/CI 集成、Agent View 多会话 | 企业开发者、重度 Agent 用户 | 模型能力驱动，节奏稳健但 issue 治理薄弱 |
| **Codex** | Guardian v3 安全审查、沙箱、Skydive Computer Use | 付费 ChatGPT 用户（Plus/Pro/Work） | Rust 核心 + alpha 快速收敛，安全工程投入最重 |
| **Gemini CLI** | 子代理可靠性、AST 感知代码理解、token 效率 | 开发者 + 开源社区 | 模型原生能力（bash）+ OS 沙箱架构级提案 |
| **Copilot CLI** | ACP/编辑器生态（Zed）、仓库即配置、模型路由 | GitHub 生态用户、企业 Entra 租户 | 生态集成驱动，深度绑定 GitHub 工作流 |
| **OpenCode** | 自研 UI（Rune）、Runtime crate 化、多 provider | 多模型/多 key 高级用户、无障碍敏感用户 | 开源架构驱动的桌面端重写 |
| **Qwen Code** | Managed Agent + serve 服务化、Web Shell、MySQL | 自托管/企业本地部署场景 | 从 CLI 向本地服务架构演进的路线最激进 |

---

## 5. 社区热度与成熟度

**热度排序**（综合互动量与 PR 节奏）：
1. **Codex**：单 issue 239 条评论的行业级话题，20 PR/日，活跃度最高
2. **Qwen Code / OpenCode**：单人/核心贡献者高强度驱动（@wenshao 20+ PR、@Hona 15 PR），社区讨论相对集中于少数贡献者
3. **Gemini CLI**：issue 讨论质量高（架构级提案），但 PR 以修复为主
4. **Claude Code**：issue 活动以 stale 批量关闭为主，当日仅 1 条 PR——表面活跃度下降，且治理信任受损
5. **Copilot CLI**：无 PR 活动，处于“发版-收反馈”模式
6. **Kimi CLI**：无活动，生态基本缺位

**成熟度判断**：
- 快速迭代期：Codex（alpha 阶段）、Qwen Code（1.0 preview 内核落地中）、OpenCode（Rune 重写过渡期）
- 成熟但治理承压：Claude Code、Copilot CLI
- 质量追赶期：Gemini CLI（子代理“从能用到可信”）

---

## 6. 值得关注的趋势信号

### 6.1 工具形态从 CLI 走向“本地服务”
Qwen Code 的 Managed Agent + MySQL + Web Shell、Claude Code 的 Agent View 后台会话、Codex 的 Dot 任务，共同指向**长驻进程 + 多客户端接入**架构。对开发者的参考：构建在 AI CLI 之上的工作流应假设其将以 daemon/service 形态存在，关注 ACP 等标准协议接入。

### 6.2 安全工程成为差异化主战场
Codex Guardian v3、Gemini OS 沙箱提案、OpenCode 权限 UX 修正，安全正从“可选项”变为竞争门槛。特别值得注意：**权限 UX 即安全**——OpenCode #72109（"Allow once" 被藏入下拉）说明默认选项设计直接决定实际安全水位。

### 6.3 自动优化的“逃生开关”成为必备
Qwen Code #21297（unchanged-read 去重导致非思考模型死循环且不可关闭）和 Claude Code stale 机器人误关 issue 是同一类问题的两面：**智能机制需要用户可退出的降级路径**。自建 agent 工具链时应引以为鉴。

### 6.4 信任透明度是付费产品的隐形 KPI
限额骤降（Codex #58530）、隐藏设置（Claude Code #60955）、缓存 TTL 与路由不透明（Copilot）显示：模型能力的差距在缩小，**用量可见性与政策透明度**正在成为用户迁移的触发因素。

### 6.5 Windows 是全行业欠账
Claude Code、Copilot、OpenCode、Codex 的 Windows 问题密度均显著偏高（孤儿进程、凭据累积、MSIX 回归、ACL）。若团队主力平台为 Windows，选型时需将平台成熟度权重上调；Linux/macOS 用户体验明显更完整。

### 6.6 开源治理质量直接影响社区信任
Gemini CLI 出现针对 OSS VRP 的工作流漏洞 PoC、Claude Code 的 sweep 脚本缺陷 PR 挂起 6 个月——基础设施脚本（CI、stale、安全）的维护质量正成为社区健康度的显性指标。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据来源：github.com/anthropics/skills | 截止 2026-12-19**

---

## 一、热门 Skills 排行（按 PR 热度与持续关注度）

| # | Skill / PR | 功能 | 热点与状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复** [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 mcp≥2.0 的 `streamable_http_client` 重命名及自定义 header | MCP 生态版本迁移引发的实际兼容性断裂，跨月持续讨论（9月创建，10月更新）。**OPEN** |
| 2 | **skill-creator 触发评估修复** [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离 trigger evals、修复 Windows 与运行时故障 | 对应多个高热度 Issue（#556、#1352、#1383），是社区反馈最集中的元技能。**OPEN** |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 Spec 转为 Notion 可执行任务；简历量化审计 | 工作流自动化 + 职业文档双方向，讨论跨度长达 4 个月。**OPEN** |
| 4 | **pyxel 复古游戏开发** [#525](https://github.com/anthropics/skills/pull/525) | Python 复古 2D 游戏构建/调试/试玩 | 存续 9 个月仍未合并的长寿 PR（3月→12月仍有更新）。**OPEN** |
| 5 | **webapp-testing 安全加固** [#1980](https://github.com/anthropics/skills/pull/1980) | 移除 `shell=True`，修复命令注入风险（CWE-78） | 安全议题驱动，呼应 Issue #492 的信任边界讨论。**OPEN** |
| 6 | **docx / pptx / xlsx 文档技能修复**（[#1792](https://github.com/anthropics/skills/pull/1792)、[#1975](https://github.com/anthropics/skills/pull/1975)、[#2019](https://github.com/anthropics/skills/pull/2019)） | LibreOffice 超时报错、thumbnail 参数校验、外部链接误报 | 文档技能是使用最广的官方 Skills，修复类 PR 密集。**OPEN** |
| 7 | **md2video-audio** [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 视频 + 逼真人声配音（零成本） | 内容创作自动化的典型代表。**OPEN** |
| 8 | **document-typography** [#514](https://github.com/anthropics/skills/pull/514) | AI 生成文档的排版质控（孤行、寡段、编号对齐） | 直击"所有 Claude 生成文档的通病"。**OPEN** |

---

## 二、社区需求趋势（从 Issues 提炼）

1. **信任与安全治理**（最热 Issue，47 条评论）：社区 skill 冒用 `anthropic/` 命名空间造成权限滥用风险 → 呼吁官方命名空间隔离（[#492](https://github.com/anthropics/skills/issues/492)）
2. **组织级技能共享**：要求 org 内 skill 库 / 分享链接，替代手动 Slack 传文件（[#228](https://github.com/anthropics/skills/issues/228)，17 评论）
3. **skill-creator 元工具可靠性**：触发率评估 0%、并行 worker 误判、Windows 兼容性（[#556](https://github.com/anthropics/skills/issues/556) 13 评论、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383)）——社区想要**可靠地创建和评估自定义 Skills**
4. **AI 输出质量门禁**：推理质量三级验证流水线提案（[#1385](https://github.com/anthropics/skills/issues/1385)）、Agent 治理安全模式（[#412](https://github.com/anthropics/skills/issues/412)）
5. **上下文效率**：紧凑符号化 agent 记忆（compact-memory，[#1329](https://github.com/anthropics/skills/issues/1329)）、claude-api skill 单次注入 156k token 撑爆上下文（[#1487](https://github.com/anthropics/skills/issues/1487)）
6. **平台基础体验**：插件重复安装污染上下文（[#189](https://github.com/anthropics/skills/issues/189)）、skill 文件莫名丢失（[#62](https://github.com/anthropics/skills/issues/62)）

---

## 三、高潜力待合并 Skills（活跃但未合并）

- **[#1298](https://github.com/anthropics/skills/pull/1298) skill-creator 触发评估修复** — 直接回应三个高热度 Issue，合并动机最强
- **[#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder 兼容 mcp≥2** — MCP 版本迁移刚需，阻塞上游用户
- **[#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing 安全修复** — 命令注入属安全级别，优先级高
- **[#1245](https://github.com/anthropics/skills/pull/1245) Notion spec→任务** — 需求明确的工作流类 skill
- **[#525](https://github.com/anthropics/skills/pull/525) pyxel** — 12 月仍有维护更新，作者持续投入，"高龄"但存活
- **[#1681](https://github.com/anthropics/skills/pull/1681) / [#1997](https://github.com/anthropics/skills/pull/1997) skill-creator 脚本与 YAML 解析修复** — 小而确定的修复，落地门槛低

---

## 四、生态洞察（一句话）

> **社区最集中的诉求是"可信与可控"**：既要解决冒用官方命名空间的信任安全问题，又迫切需要 skill-creator 等元工具能可靠地创建、评估和分享 Skills——即从"有什么 Skill 可用"转向"如何安全、可靠地生产与分发 Skill"。

---

# Claude Code 社区动态日报 — 2026-12-19

## 1. 今日速览

Claude Code 发布 **v2.1.353**，最大亮点是 **MCP Skills 正式 GA（Generally Available）**，并新增 `ctrl+x d` 拒绝快捷键和 headless 模式的 `earlier_results` 输出字段。社区讨论焦点集中在 TUI 主题定制、Windows 平台会话/进程残留问题，以及 Agent View 后台会话体验。当天仅 1 条 PR 更新，issue 活动以旧问题集中批量关闭（stale）为主。

---

## 2. 版本发布

### v2.1.353
- **MCP Skills 正式 GA**：来自 MCP 服务器的 Skills 功能全面开放
- **`earlier_results` 字段**：`claude -p --output-format json` 新增此前轮次的回答，便于后台任务发起多轮对话时获取完整上下文
- **`ctrl+x d` 快捷键**：拒绝被拦截的站点或命令，直接跳到下一个提示
- 其他改进（changelog 截断）

---

## 3. 社区热点 Issues（Top 10）

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#73837](https://github.com/anthropics/claude-code/issues/73837) Markdown 行内代码无法应用自定义主题覆盖 | 👍 29、评论 13。渲染器绕过合并主题直接读 base 调色板，主题定制能力存在明显缺口，长期未修 |
| 2 | [#101957](https://github.com/anthropics/claude-code/issues/101957) Cloud 会话支持向 GitHub Issue/PR 上传截图 | 👍 43。最高赞需求，Web 会话与 GitHub 集成的工作流打通诉求强烈 |
| 3 | [#60955](https://github.com/anthropics/claude-code/issues/60955) 未记录文档的"Classify session states"及其隐私/成本影响 | 👍 25。设置项未文档化，涉及隐私与计费透明度，社区敏感度高 |
| 4 | [#80362](https://github.com/anthropics/claude-code/issues/80362) macOS node fork 风暴耗尽 48GB 内存致内核崩溃 | 已关闭（stale）。曾造成 3 次 kernel panic，附完整取证数据，关闭时未确认修复 |
| 5 | [#80422](https://github.com/anthropics/claude-code/issues/80422) MCP OAuth 存储会话中途被清空 | 已关闭（stale）。CLI 静默注册新动态客户端，导致所有远程 MCP 认证失效，影响企业用户 |
| 6 | [#106483](https://github.com/anthropics/claude-code/issues/106483) Windows 后台 `tail -f \| grep` 管道孤儿进程 | 原始 issue #77593 被 stale 自动关闭未修复，2.1.316 仍复现，用户被迫重开——反映 stale 机器人机制的副作用 |
| 7 | [#89512](https://github.com/anthropics/claude-code/issues/89512) /resume 列表丢失会话但 JSONL 文件仍在 | Windows 用户数据“消失”问题，会话文件存在但索引不可见，影响数据可恢复性信任 |
| 8 | [#117298](https://github.com/anthropics/claude-code/issues/117298) Windows 桌面版升级 MSIX 后会话列表不再保存 | 12-15 新报的回归 bug，商店分发切换引发，直接影响日常使用 |
| 9 | [#108287](https://github.com/anthropics/claude-code/issues/108287) 懒重连的 stdio MCP 服务器不发送 tools/list | 具有完整复现，横跨多个版本（2.1.160–2.1.319），后续添加的工具不可见，MCP 动态工具更新链路问题 |
| 10 | [#118091](https://github.com/anthropics/claude-code/issues/118091) 后台会话提示“重启以更新”但 /restart 不存在 | Agent View 多会话工作流中的体验断裂，提示与可用命令不匹配 |

**注**：当日大量 7 月创建的 issue 被 stale 机器人批量关闭（#80053、#80034、#79990、#79858、#80563、#80407、#80527、#80427、#111063 等），其中数个无明确修复记录。

---

## 4. 重要 PR 进展

过去 24 小时仅 1 条 PR 更新：

- **[#68423](https://github.com/anthropics/claude-code/pull/68423)** `fix(scripts): sweep 不自动关闭已分配的 issue`
  修复 `scripts/sweep.ts` 中 `closeExpired` 阶段不跳过已分配 issue 的逻辑不一致：`markStale` 会跳过有人认领的 issue，但 `closeExpired` 不会，导致维护者正在处理的问题也可能被强制关闭。**开源 6 个月后仍处于 OPEN 状态**，与近期 stale 批量关闭风波形成呼应——社区治理脚本的质量正成为隐性痛点。

---

## 5. 功能需求趋势

1. **MCP 生态深化**：Skills from MCP GA 落地；剩余诉求集中在 MCP 工具动态可见性（#108287）、OAuth 稳定性（#80422）、连接器认证（#111063）
2. **GitHub 集成**：Cloud 会话直接上传截图到 Issue/PR（#101957，43 👍），CI/工作流打通需求明显
3. **TUI 定制与体验**：主题覆盖（#73837）、`/model` 列表缓存（#116087）、Mods Input 点击定位光标（#116701）、Windows Ctrl+X 剪切（#113255）
4. **Agent View / 多会话管理**：后台会话更新提示（#118091）、daemon 会话规则继承（#79858）、emoji 会话名渲染偏移（#105454）
5. **透明度与文档**：隐藏设置项的隐私/成本说明（#60955）

---

## 6. 开发者关注点

- **Windows 平台是重灾区**：今日 Top 30 issue 中过半为 Windows——会话列表丢失（#89512、#117298）、孤儿进程（#106483）、MCP 认证失败（#91812）、Glob/Grep 路径解析（#104991、#117877）
- **Stale 自动关闭机制引发信任问题**：多个有完整复现、附取证数据的 issue 被 stale 关闭后由用户重新提交（#106483 即为 #77593 的重开），PR #68423 指出的 sweep 脚本缺陷与之直接相关
- **长会话/后台会话稳定性**：进程 fork 风暴（#80362）、任务工具丢失（#80034）、会话静默分叉（#80427）
- **headless/JSON 输出可观测性改善中**：新版本 `earlier_results` 是对 CI 集成场景的直接回应，但 `/context` 统计归类不准（#80527）等问题仍存在
- **Skills 体系尚有粗糙边缘**：插件 skill 短名无法执行而 autocomplete 却会补全（#118605），随 GA 落地预计该方向反馈将增多

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-19** | 数据来源：github.com/openai/codex

---

## 1. 今日速览

过去 24 小时 Codex 进入高强度迭代期，一次性发布 4 个 alpha 版本（v0.180.0-alpha.4 至 alpha.8），同时合入约 20 个 PR，重点覆盖 Guardian v3 安全审查体系、Linux 沙箱加固和 TUI 体验优化。社区侧，**12 月使用限额骤降问题持续发酵**（#58530 已积累 239 条评论），Skydive 连接故障和 GPT-6.3 Astra 模型可用性问题成为新热点。

---

## 2. 版本发布

**rust-v0.180.0-alpha.8 / alpha.7 / alpha.5 / alpha.4**（今日密集发布 4 个 alpha 版本）

- 0.180.0 系列处于快速 alpha 迭代阶段，单日连发 4 个版本，节奏非常激进，说明核心（尤其沙箱与 Guardian 相关改动）正在快速收敛，正式版发布临近。

---

## 3. 社区热点 Issues

| # | Issue | 关注理由 |
|---|---|---|
| 1 | **#58530** [enhancement, rate-limits] 12 月限额变更：Plus 用户呼吁保留 ChatGPT High 与 Codex/Work 访问 | 本月最大社区话题，239 条评论、248 👍，持续近 2 个月，反映限额政策对付费用户的直接冲击。[链接](https://github.com/openai/codex/issues/58530) |
| 2 | **#67784** [bug, rate-limits] 每周额度数小时内耗尽（此前可用 5-6 天） | 12/13-14 出现的额度异常消耗，多用户复现，疑似后端计量变更。[链接](https://github.com/openai/codex/issues/67784) |
| 3 | **#68860** [bug, dots] GPT-6.3 Astra 可选但原生云 subagent 启动被拒 | 新模型支持不一致：UI 列出 Astra，实际调用报“模型不支持”，30 条评论，影响 Dots 用户核心工作流。[链接](https://github.com/openai/codex/issues/68860) |
| 4 | **#68518** [bug] Skydive 在 macOS 上所有任务报 "Couldn't connect"（TimeoutError 23） | Skydive 刚发布的 Computer Use 功能出现系统性连接故障，12 条评论。[链接](https://github.com/openai/codex/issues/68518) |
| 5 | **#62212** [bug, tool-calls] 桌面端不支持的音频工具输出导致后续回合 HTTP 400 | 41 条评论，一次错误输出可污染整个会话，是会话状态管理的典型 bug。[链接](https://github.com/openai/codex/issues/62212) |
| 6 | **#69243** [bug, sandbox] Windows 上 Skydive 因 FILE_DELETE_CHILD ACL 报“无法加载任务” | 今日新报，Windows ACL 权限过宽反而破坏 Skydive，社区已定位到具体权限项。[链接](https://github.com/openai/codex/issues/69243) |
| 7 | **#24182** [enhancement] 在 App 中持久显示 5 小时/每周用量 | 与限额争议共振的高频需求：用户希望用量透明可见，18 条评论。[链接](https://github.com/openai/codex/issues/24182) |
| 8 | **#67776** [bug, mcp] 桌面端 MCP 工具调用跨会话失败（-32000） | MCP 集成稳定性问题，影响 Plus 用户日常工具链。[链接](https://github.com/openai/codex/issues/67776) |
| 9 | **#67357** [bug, windows-os] Windows 桌面端模型选择器缺少 GPT-6.3 Astra | 通过 0.177.3 模型目录可恢复，社区已找到 workaround，指向桌面端 CLI 版本滞后问题。[链接](https://github.com/openai/codex/issues/67357) |
| 10 | **#69244** [bug, auth, rate-limits] Cloud 403 与账号级 "model at capacity" 持续报错 | 今日新报，跨 Pro/Plus 层级的账号级准入/路由问题，可能与容量调整相关。[链接](https://github.com/openai/codex/issues/69244) |

---

## 4. 重要 PR 进展

1. **#69251** 允许符合条件的 cyber 拒绝后一次性模型降级重试 —— 提升安全拒绝对用户的中断体验。[链接](https://github.com/openai/codex/pull/69251)
2. **#69232** Guardian v3 证据范围收敛至用户意图 —— 仅路由用户消息、验证答案与手动批准，移除不构成授权的助手/工具记录。[链接](https://github.com/openai/codex/pull/69232)
3. **#69245 / #69234** Guardian 阴影审查的 actor 历史回放 —— 持久阴影审查者可单独获取 actor transcript，且不暴露 Auto Review 关闭期间的活动。[链接](https://github.com/openai/codex/pull/69245)
4. **#69238** 为 Guardian 审查邮件预算 transcript 证据 —— 防止重叠审查请求超出上下文窗口。[链接](https://github.com/openai/codex/pull/69238)
5. **#69252 / #69225** Linux 沙箱双加固：嵌套可写挂载间固定目录 + 用文件描述符固定 bind 源 —— 防止路径重命名导致沙箱外逃逸。[链接](https://github.com/openai/codex/pull/69252)
6. **#69257** TUI 转录选择模式支持 Vim 计数前缀（如 `10k`、`2w`、`y3w`）—— 重度终端用户的高价值体验改进。[链接](https://github.com/openai/codex/pull/69257)
7. **#69247** 验证 executor 安装的 workspace 插件 hooks —— 堵住“已安装插件跳过校验”的信任链漏洞。[链接](https://github.com/openai/codex/pull/69247)
8. **#69248** 追踪 MCP OAuth token 刷新全链路 —— HTTP 200 不等于刷新成功，补充凭据持久化验证。[链接](https://github.com/openai/codex/pull/69248)
9. **#69224** 未变更的直接工具命名空间可按名返回 —— 减少上下文中冗余的工具定义重复，节省 token。[链接](https://github.com/openai/codex/pull/69224)
10. **#69207** 修复持有 `active_turn` 时 await mailbox 锁的并发问题 —— 消除 sampler 的潜在挂起风险。[链接](https://github.com/openai/codex/pull/69207)

---

## 5. 功能需求趋势

- **用量透明与限额治理**：多条 issue（#58530、#24182、#38911、#67784、#69244）指向同一诉求——用量可见、可预测、可分析。这是当前社区最强共识方向。
- **Computer Use / Skydive 跨平台可用性**：macOS 连接故障（#68518）、Windows ACL 问题（#69243）、Linux 移植请求（#68349，8 👍）表明 Skydive 是最脆弱也最受期待的新能力。
- **会话/线程管理增强**：上下文满时自动分支续接（#67692）、工作区多标签（#54928）、Dot 任务可恢复唤醒（#68267），多任务长会话需求集中涌现。
- **新模型（GPT-6.3 Astra）接入一致性**：CLI/桌面/云端各端口模型可用性不同步（#68860、#67357）。
- **可观测性与 API 完整性**：`--json` 流中暴露工具/技能目录（#31088）等，面向构建 Codex 上层工具的开发者。

---

## 6. 开发者关注点

1. **限额骤降是 12 月最大痛点**：付费用户从"5-6 天用量"变为"数小时耗尽"，叠加账号级容量报错（#69244），信任损耗明显。
2. **桌面端质量稳定性**：MCP 工具失败（#67776）、Windows 沙箱/exFAT/MSIX 多项未解 bug（#65658、#55718）、旧会话加密内容失效（#13724），桌面端（尤其 Windows）成为 bug 重灾区。
3. **移动端与远程访问短板**：iOS 流式响应卡死（#50674）、Flora CCA 配置失败（#66790）、远程下载 PDF 不可用（#36263）。
4. **版本同步滞后**：桌面端捆绑 CLI 版本落后导致新模型/功能缺失，社区被迫手动替换模型目录。
5. **平台覆盖缺口**：Linux 用户在 Skydive 上被官方公告“遗忘”，社区主动请愿。

> **趋势判断**：工程侧（Guardian v3、沙箱加固、MCP OAuth）进展扎实，但社区侧的限额政策与桌面端稳定性正在消耗用户耐心，二者将成为下一阶段口碑的关键变量。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-19）

## 1. 今日速览

今日发布 nightly 版本 v0.76.0，核心修复聚焦 MCP 发现机制快速失败与工具输出字节上限。社区最活跃的讨论仍集中在 **子代理（subagent）可靠性** 方向——多条 P1/P2 issue 均与子代理状态误报、执行崩溃相关。此外，今日出现多个可疑 PR（疑似安全探测/漏洞报告 PoC），值得维护者警惕。

## 2. 版本发布

**v0.76.0-nightly.20261218.gd2cc59adf**
- `fix(core)`: MCP 发现错误时快速失败（fail fast），并将发现超时独立处理（PR #30835）
- `fix(core)`: 工具输出字节上限改为基于 JSON 转义后的 UTF-8 长度计算（PR by @ssabat94）

## 3. 社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)（P1）子代理达到 MAX_TURNS 后误报 success**
   `codebase_investigator` 达到最大轮次却报告 `GOAL` 成功，掩盖中断事实。14 条评论为今日最多，直接影响子代理可观测性与可信度。

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)（P2）利用模型的 bash 原生能力：零依赖 OS 沙箱 + 执行后意图路由**
   旨在让 Gemini 3 发挥 POSIX 工具链原生优势同时兼顾安全，是大型架构级提案。

3. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)（P2）Gemini 不会主动使用 skills 和子代理**
   用户普遍反馈：即便有相关 skill，模型也几乎不自主调用，需要显式指令，暴露调度策略短板。

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)（P2）AST 感知的文件读取/搜索/代码库映射评估 EPIC**
   探讨用 AST 精确定位方法边界，减少 token 浪费与错位读取，配套多个子 issue（#22746、#22747）。

5. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)（P1）browser 子代理在 Wayland 下失败**
   Linux 用户核心场景受损，标记为 customer-issue。

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)（P3）browser_agent 韧性：会话接管与锁恢复**
   当前浏览器 profile 被锁定时直接 fail-fast，用户要求自动恢复机制。

7. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)（P2）超过 128 个工具触发 API 400 错误**
   请求工具数超过 Gemini API 硬上限时直接崩溃，对应修复 PR #30934 已在今日提交。

8. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)（P1）get-shit-done 输出 hook 导致崩溃**
   输出用户摘要阶段反复崩溃，仍需补充信息。

9. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)（P2）模型频繁在随机目录创建临时脚本**
   工作区被脚本碎片污染，增加 commit 清理成本。

10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)（P2）代理应阻止/劝阻破坏性操作**
    `git reset --force`、数据库修改等高风险命令缺乏防护，安全设计呼声持续。

## 4. 重要 PR 进展

1. **[#30934](https://github.com/google-gemini/gemini-cli/pull/30934)（P2）函数声明上限 128，防止 API 400**
   直接修复 #24246，强制执行 Gemini API 128 声明上限。⭐ 今日关键修复。

2. **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851)（P2, 已关闭）加固本地子代理执行与失败反馈**
   修复重试历史损坏、压缩失败，并用结构化提示替代原始 JSON 错误，与 #22323 方向呼应。

3. **[#30895](https://github.com/google-gemini/gemini-cli/pull/30895)（L）按父会话与端点隔离远程 A2A 会话状态**
   防止 `contextId`/`taskId` 跨会话泄漏。

4. **[#30932](https://github.com/google-gemini/gemini-cli/pull/30932)（XL）清理时保护活跃并发会话**
   修复另一终端的 `cleanupExpiredSessions()` 误删活跃会话文件的问题。

5. **[#30924](https://github.com/google-gemini/gemini-cli/pull/30924)（P2）`read_background_output` 保留超大单行尾部**
   修复单行超大日志返回空、边界行丢失及误标"完整输出"三类问题。

6. **[#30929](https://github.com/google-gemini/gemini-cli/pull/30929)（L）防止 execStreaming 取消挂起**
   子进程未响应终止信号时异步生成器无限等待的修复。

7. **[#30927](https://github.com/google-gemini/gemini-cli/pull/30927) / [#30928](https://github.com/google-gemini/gemini-cli/pull/30928) PID 复用导致后台日志冲突**
   两个独立 PR 同时修复 #30902（`background-${pid}.log` 冲突），存在重复劳动。

8. **[#30926](https://github.com/google-gemini/gemini-cli/pull/30926)（XL）加固 commandSafety 的 uniq/ripgrep 校验**
   更精细的命令安全白名单，拒绝工作区外路径与未知参数。

9. **[#30866](https://github.com/google-gemini/gemini-cli/pull/30866)（M）解析绝对路径与 `~` 的 customIgnoreFilePaths**
   修复忽略规则被静默失效导致敏感文件仍可读取的问题（安全相关）。

10. **[#23917](https://github.com/google-gemini/gemini-cli/pull/23917)（XL）StyleSpan 抽象减少逐字符分配**
    引入 RLE 消除 ink 渲染 280MB+ 堆膨胀，性能优化大手笔。

⚠️ **安全提醒**：今日出现多个可疑已关闭 PR（#30938、#30935、#30933、#30931、#30906），其中 #30906 为针对 OSS VRP 的工作流漏洞 PoC（E2E 在 PR 代码中暴露仓库 secret）。建议维护者审计 CI 权限与 secret 传递路径。

## 5. 功能需求趋势

- **子代理体系深化**（绝对主线）：并行协作（#18287）、后台化 Ctrl+B（#22741）、共享内存、可分享轨迹（#22598）、通用化更名（#18282）、eval 体系（#22601）——社区正推动子代理从“能用”走向“可信、可评估”。
- **AST 感知代码理解**：tilth/glyph/ast-grep 等工具评估（#22745/#22746/#22747），目标是一次调用精读方法边界，降低 token 成本。
- **Token 效率**："Tactful Extraction" 手术式读取（#19561）、文件化任务追踪替代 WriteToDo（#18836、#21000），缓解 36.6k/turn 的上下文基线。
- **安全与沙箱**：破坏性命令防护（#22672）、bash 原生能力 + OS 沙箱（#19873）、per-workspace 策略（#18397）。
- **浏览器代理韧性**：锁恢复与会话接管（#22232）、Wayland 支持（#21983）。

## 6. 开发者关注点

1. **子代理状态不可信**：中断被误报为成功（#22323），失败反馈为原始 JSON（#30851 正在修复）——调试体验是最大痛点。
2. **自主调度不足**：模型不主动使用 skills/子代理（#21968），编排能力弱于能力储备。
3. **上下文成本高**：文件“firehose”读取导致每轮 +15k tokens 膨胀（#19561），任务追踪依赖对话历史引发“context rot”（#18836）。
4. **工作区卫生**：临时脚本乱放（#23571）、破坏性 git/DB 操作无防护（#22672），清理与安全负担转嫁给用户。
5. **工具上限脆弱**：>128 工具直接 400 崩溃（#24246），缺乏智能工具裁剪。
6. **交互挂起类 bug**：vite 交互提示卡死（#22465）、流取消挂起（#30929）——长时间任务可靠性仍待加强。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-19 | 数据来源：github.com/github/copilot-cli**

---

## 1. 今日速览

v1.0.129 发布，带来目录权限持久化（`/add-dir --save`）与项目级 skills / MCP 配置加载（`.copilot/skills/`、`.copilot/mcp-config`），进一步强化仓库即配置的工作流。社区方面，1.0.128 引入的严格 skill frontmatter 校验造成插件回归问题，Intel Mac 二进制无法启动是当前最受关注的新 Bug。过去 24 小时无活跃 PR 更新。

---

## 2. 版本发布

### v1.0.129（2026-12-18）
- **目录访问持久化**：`/add-dir <dir> --save` 可为同一仓库保存目录访问授权；`/list-dirs` 查看、`/remove-dir` 撤销。
- **项目级配置加载**：从 `.copilot/skills/` 加载项目 skills，从 `.copilot/mcp-config` 加载 MCP 服务器配置。
- 同日发布 **v1.0.129-5**，包含若干修复。

---

## 3. 社区热点 Issues

1. **[#5283](https://github.com/github/copilot-cli/issues/5283)** Copilot Free 个人账号远程环境被 remote-control 策略阻断。开放超一个月仍标记 `triage:needs-human`，12 👍，是账号/策略层面的高频痛点。

2. **[#5774](https://github.com/github/copilot-cli/issues/5774)** **1.0.128 回归**：严格 skill 校验拒绝 VS Code 官方文档支持的 frontmatter 字段（`user-invocable`、`argument-hint`），插件 skills 加载失败。升级用户直接受影响，8 👍。

3. **[#5782](https://github.com/github/copilot-cli/issues/5782)** **1.0.128 Intel Mac 二进制无法启动**（dyld thread-local 错误），2019 款 Intel MacBook 用户升级即坏。

4. **[#5220](https://github.com/github/copilot-cli/issues/5220)** Claude 提示缓存 5 分钟 TTL 太短，希望支持 1 小时 TTL。29 👍 为全列表最高，交互使用中缓存频繁过期导致费用浪费，模型成本类诉求代表。

5. **[#5473](https://github.com/github/copilot-cli/issues/5473)** Windows `copilot-keychain-chunk.*` 凭据无限累积可耗尽 Credential Manager，进而影响整机其他应用的凭据存储——影响面超出 CLI 本身。

6. **[#5783](https://github.com/github/copilot-cli/issues/5783)** autopilot 模式下 Assisted Permissions 拒绝已批准/预批准的操作且无提示确认路径，是新版权限机制的可用性问题。

7. **[#5604](https://github.com/github/copilot-cli/issues/5604)** ACP 模式忽略 `fusionTier=high`，与 `-p` 模式路由行为不一致，凸显 ACP/交互模式功能对齐需求。

8. **[#5580](https://github.com/github/copilot-cli/issues/5580)** Windows 沙箱在 IP/主机名均已加白的情况下仍以 AccessDenied 阻断 TCP 直连（错误 10013），网络权限配置形同虚设。

9. **[#5793](https://github.com/github/copilot-cli/issues/5793)** 混合模型会话中，非 OpenAI 模型调用动态 MCP 工具后切换到 OpenAI Responses API 触发 400 "Missing namespace for function_call"。

10. **[#5799](https://github.com/github/copilot-cli/issues/5799)** 重新认证（切换 Entra 账号）后恢复会话仍携带旧 MCP 身份，涉及多租户安全语义，值得关注。

---

## 4. 重要 PR 进展

过去 24 小时无 PR 更新（共 0 条），本节省略。

---

## 5. 功能需求趋势

- **ACP / 非交互模式功能对齐**：多个 Issue（#4233、#4363、#5198、#5604、#5514）围绕 `--acp` 与交互模式的差距——usage 上报、成本字段、mid-turn steering、路由一致性、权限失败语义。ACP 生态（Zed 等编辑器接入）是社区投入最集中的方向。
- **模型路由透明度**：#5688（Fusion/Auto 当前实际用哪个模型）、#3823（reasoning effort 静默降级）、#5220（缓存 TTL），用户希望对模型路由与成本有更强可见性。
- **配置仓库化**：v1.0.129 的 `.copilot/skills/` 与 `.copilot/mcp-config` 正面回应了项目级配置共享诉求；#5765 提出 WebMCP 优先于 UI 点击。
- **权限系统易用性**：#5753（Computer Use 重复确认）、#5783、#5580 反映权限/沙箱机制在自动化场景下摩擦较大，社区希望“一次授权、长期生效”。
- **记忆管理**：#5797 希望在终端（含 headless 环境）直接查看/管理 personal memories。

---

## 6. 开发者关注点

1. **版本质量风险集中在 1.0.128/129**：Intel Mac 启动失败（#5782）与插件 skill 校验回归（#5774）均由最新版本引入，Intel Mac 与插件用户建议暂缓升级。
2. **Windows 平台问题密度高**：Credential Manager 累积（#5473）、沙箱 TCP 阻断（#5580）、WezTerm 粘贴（#3347），Windows 生态兼容性是长期欠账。
3. **成本与 token 计量**：上下文估算虚高导致不必要的 compaction（#5514 关联 #5517：620k 估算 vs 31k 实际）、缓存 TTL 过短（#5220）、ACP 缺成本字段（#4363）——token/费用可观测性是付费用户最直接的诉求。
4. **自动化场景的权限体验**：headless/ACP/autopilot 模式下权限失败被静默记录为“用户拒绝”（#5514、#5783），影响 agent 工作流可靠性。
5. **账号/企业策略摩擦**：Free 账号远程环境受限（#5283）等策略类问题需要人工 triage，解决周期长。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报（2026-12-19）

## 1. 今日速览

OpenCode 发布 v2.6.4，重点回归并增强了 Sessions 侧边栏（支持标签/侧边栏切换、按项目分组、共享分区）。与此同时，v2.6 Rune 重写带来的回归问题持续发酵：Windows 无障碍访问完全失效（#72299）、macOS 冻结（#73123）、视频预览崩溃（#72769）成为最热议题。核心贡献者 @Hona 继续高强度推进桌面端架构重构（Runtime crate 化 + 性能优化），单日提交约 15 个 PR。

## 2. 版本发布

### [v2.6.4](https://github.com/anomalyco/opencode/releases)
- **Sessions 侧边栏回归并整合**：可保留顶部 Tabs 模式，或切换为侧边栏以获得干净、无分组的打开标签列表（支持自定义顺序或显示所有最近会话）；还可按项目分组打开标签、添加共享分区、分组 Recent 会话。

## 3. 社区热点 Issues

| # | 标题 | 关注理由 |
|---|------|---------|
| [#72299](https://github.com/anomalyco/opencode/issues/72299) | Rune 重写导致 Windows 屏幕阅读器（NVDA）完全无法使用 | 15 条评论，已关闭但影响严重：自绘 UI 取代 DOM 后盲人用户被排除，是 v2.6 迁移的标志性无障碍回归 |
| [#63920](https://github.com/anomalyco/opencode/issues/63920) | 空闲会话在服务重启后获得 time_updated 并跳至列表顶部 | 长期未修复（11 月起），14 条评论，影响会话排序可靠性 |
| [#37844](https://github.com/anomalyco/opencode/issues/37844) | 缓存 Location 导致 MCP 子进程成倍繁殖 | 性能/资源问题标杆：单个服务观察到约 10 组重复 MCP 进程组，11 条评论持续讨论 |
| [#40689](https://github.com/anomalyco/opencode/issues/40689) | 支持在提示中间自动补全 Skill 调用 | 高需求功能（5 👍），目前 Tab 补全仅在提示开头生效 |
| [#41746](https://github.com/anomalyco/opencode/issues/41746) | Windows 重装后挂在 "Starting background server..." | 9 👍、10 评论，典型安装升级类问题已关闭 |
| [#72894](https://github.com/anomalyco/opencode/issues/72894) | 官方安装脚本无法安装指定 V1 版本 | 影响 V1 存量用户升级路径，npm 包内二进制名错误，已关闭 |
| [#72109](https://github.com/anomalyco/opencode/issues/72109) | 权限提示将 "Allow once" 藏在下拉菜单，引导用户选 "Always allow" | 11 👍 高赞，涉及安全设计伦理，社区反响强烈；已有对应修复 PR #73250 |
| [#71940](https://github.com/anomalyco/opencode/issues/71940) | macOS 磁盘写入超限（SQLite 高频小提交） | 桌面端后台服务触发系统资源告警，写放大约 50 倍，值得性能团队关注 |
| [#72769](https://github.com/anomalyco/opencode/issues/72769) | 视频预览导致 GUI 崩溃 | v2.6.3 新回归，破坏性体验（需结束任务才能恢复） |
| [#64632](https://github.com/anomalyco/opencode/issues/64632) | Undo 删除被 ignore 的文件（.env、build/） | 高严重度：撤销编辑 .gitignore 的步骤会连带删除用户未提交的敏感文件，且 Redo 无法恢复 |

## 4. 重要 PR 进展

- [#73250](https://github.com/anomalyco/opencode/pull/73250) — **fix(desktop): 将 "Allow once" 设为权限提示主按钮**，直接回应 #72109 的安全设计争议。
- [#73251](https://github.com/anomalyco/opencode/pull/73251) — **fix(core): context hook 运行后重新计算输出上限**，修复 hook 修改 prompt 后 maxTokens 尺寸错误。
- [#73237](https://github.com/anomalyco/opencode/pull/73237) — **feat(core): 会话固定到同一 provider 的某个已保存账户**，支持双聊天并行使用不同 API key。
- [#73241](https://github.com/anomalyco/opencode/pull/73241) — **refactor(desktop): child_summary 与 TranscriptEdits 迁移至 opencode-runtime**，桌面逻辑 Runtime crate 化的持续推进。
- [#73245](https://github.com/anomalyco/opencode/pull/73245) — **refactor(desktop): 抽取 plugin-boot 独立 feature crate**，插件启动模块解耦。
- [#73242](https://github.com/anomalyco/opencode/pull/73242) / [#73243](https://github.com/anomalyco/opencode/pull/73243) / [#73240](https://github.com/anomalyco/opencode/pull/73240) — **perf(desktop) 三连**：FxHash 替换 SipHash、每帧视图 key 改用栈缓冲、放宽 BuildHasher 边界，零行为变化的编译级优化。
- [#73234](https://github.com/anomalyco/opencode/pull/73234) — **fix(desktop): 浏览器面板转发右键按下/拖动/释放事件**，修复网页鼠标手势与 canvas 交互（对应 #73232）。
- [#73239](https://github.com/anomalyco/opencode/pull/73239) — **fix(desktop): 修复 Linux Secret Service D-Bus 接口名**，影响 cookie 读取等场景。
- [#66728](https://github.com/anomalyco/opencode/pull/66728) — **fix(core): 保留子代理报告中早期终端回复**，修复后台 shell 与 subagent 结算时序冲突。
- [#73252](https://github.com/anomalyco/opencode/pull/73252) — **chore(desktop): bump rune pin**，跟进上游 Rune 框架（NodePath、HoverDelays 等 8 个提交）。

## 5. 功能需求趋势

1. **Rune 迁移稳定性**：v2.6 自绘 UI 的回归（无障碍、冻结、崩溃、滚动、右键拖动、完成音效误触发 #73207）是当前最大反馈集中区，社区明显希望新 UI 达到旧 DOM 版的成熟度。
2. **权限与安全 UX**：#72109 及其修复显示用户强烈要求最小权限默认（Allow once 优先）。
3. **多账户/多 provider 并行**：#73237 反映同一 provider 多 key 会话隔离需求。
4. **Skill/补全体验**：#40689（提示中间的 Skill 补全）与 #54364（自定义标签颜色）体现对长会话/多会话工作流管理的需求。
5. **资源效率**：MCP 进程繁殖（#37844、#66454）、macOS 磁盘写放大（#71940）表明后台资源治理是持续痛点。
6. **本地/自托管模型兼容**：Mistral 系严格 chat template 的连续 user 消息问题（#73194、#19840）再次被提出。

## 6. 开发者关注点

- **Rune 重写的过渡代价**：自绘 UI 带来性能收益的同时，牺牲了 DOM 生态（无障碍、PDF、右键交互、滚动语义），多平台回归密集出现。
- **后台服务生命周期管理**：会话排序异常（#63920）、启动挂起（#41746）、工具调用挂起 101 分钟直到用户交互（#72929）、`browser/attach` RPC 无限挂起（#63384）——提示存在统一的“空闲/挂起”类调度问题。
- **安装与分发可靠性**：安装脚本 V1 回退失败（#72894）、%APPDATA% 不可执行导致启动失败（#56016）。
- **存储写放大**：SQLite 提交策略在 macOS 上触发系统级告警，需要批量写入或 WAL 调优。
- **Undo 安全性**：#64632 的文件删除风险高，建议用户在修复前对重要 ignore 文件保持警惕。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-19

## 一、今日速览

过去 24 小时 Qwen Code 无新版本发布，社区活动高度活跃：核心贡献者 @wenshao 密集提交了 20+ 个 Web Shell / Serve / Managed Agent 相关的 PR，覆盖性能优化、可观测性和数据库支持（含 MySQL 集成）。CI 健康度仍是最大噪音源，多条 Main CI 失败议题持续累积评论；同时出现多个值得关注的用户侧回归报告（如 `read_file` 去重机制导致模型死循环）。

---

## 二、版本发布

今日无新 Release。

---

## 三、社区热点 Issues（Top 10）

**1. #19676 — TS 文件大小 ratchet 测试 CI 失败（OPEN，139 评论）**
累计评论数最高的活跃议题，反映仓库对单文件代码规模的约束机制持续与快速迭代冲突。CI 失败自动追踪机制带来的大量讨论值得维护者关注。
🔗 https://github.com/QwenLM/qwen-code/issues/19676

**2. #20732 — Main CI 失败：no test identified（OPEN，81 评论）**
自 12-15 起持续失败，且“未识别到具体失败测试”表明 CI 基础设施本身存在问题，而不仅是代码缺陷，已被标记 scope/ci-cd。
🔗 https://github.com/QwenLM/qwen-code/issues/20732

**3. #17045 — 1.0 Preview 循环内核落地主线（OPEN，P1，28 评论）**
1.x 路线图核心跟踪议题：将 `v1.0.0-preview` 的事件驱动内核按切片逐步合入 `main`，逐表面开放并支持回退。这是理解项目架构演进方向的关键入口。
🔗 https://github.com/QwenLM/qwen-code/issues/17045

**4. #21297 — unchanged-read 去重对 range 读返回占位符，非思考模型死循环（OPEN，P2，12-18 新增）**
用户 @timwalls 报告 0.28.3 起 `read_file` 对未变更文件（含 `offset`/`limit` 范围读）返回“浪费调用”占位符且无法关闭，导致非思考模型反复重读陷入循环。**高优先级的用户侧回归，建议尽快评估热修。**
🔗 https://github.com/QwenLM/qwen-code/issues/21297

**5. #21254 — Managed Agent 流式回复间停顿超 1 秒（OPEN，P2）**
用户在排队消息加入活跃 Turn 时观察到两段流式回复间超过一秒的停顿，停顿集中在回复切换处，是托管路径的明显体验痛点。
🔗 https://github.com/QwenLM/qwen-code/issues/21254

**6. #10908 — CI 测试时间瓶颈在模块导入而非调度（OPEN，P2）**
量化诊断：cli workspace 的 collect 时间（2223s）远超测试断言时间（1372s）。对 CI 成本与迭代速度有全局影响，值得关注其解决方案（可能涉及 #21268 Bun AOT）。
🔗 https://github.com/QwenLM/qwen-code/issues/10908

**7. #19476 — `qwen serve` 独立成包（OPEN，P1，进行中）**
serve 模块从 CLI 包拆出为 `@qwen-code/serve`，当前 serve 代码引用了 CLI 包内 197 个模块，这是一次大规模架构解耦。
🔗 https://github.com/QwenLM/qwen-code/issues/19476

**8. #21268 — 评估 Bun AOT 提升 CLI/ACP 冷启动（OPEN，P3）**
测量 Bun 实验性 AOT 编译器能否加快 CLI 就绪时间、缩短 ACP worker 冷启动并降低内存占用，直接呼应 #10908 的导入成本问题。
🔗 https://github.com/QwenLM/qwen-code/issues/21268

**9. #21298 — Java SDK 进程内 MCP 工具运行时（OPEN，P2）**
允许 Java 应用注册本地工具处理器而无需单独 MCP server 进程，与长期悬置的 Python SDK 同类需求 #4889 形成“三 SDK 对齐”议题。
🔗 https://github.com/QwenLM/qwen-code/issues/21298
（关联：https://github.com/QwenLM/qwen-code/issues/4889）

**10. #21274 — TaskNotificationLeakFilter 文本丢失回归（已关闭）**
对已合并 #21138 的合并后复查发现两处 prose 丢失回归，体现社区严格的 post-merge review 文化，已被修复关闭。
🔗 https://github.com/QwenLM/qwen-code/issues/21274

> 另值得留意：CI Failure Patrol 机器人自动去抖动（deflake）议题集中出现（#21328/#21329/#21311），其中 `client.test.ts` 的 hooks fast-path 用例被同一 commit 两次标记，若 rerun 仍失败则可能是真实 bug。

---

## 四、重要 PR 进展（Top 10）

**1. #21277 — Managed Agent 本地模式支持 MySQL 数据库**（@wenshao，12-18 新增）
`qwen serve --managed` 可选 MySQL 8+ 后端，同时保留 H2 嵌入式作为零配置默认，保留本地回环/签名认证/私有 workspace 边界。**架构级功能扩展。**
🔗 https://github.com/QwenLM/qwen-code/pull/21277

**2. #21293 — 加速本地 Managed Agent 启动与优雅停机**（@wenshao）
移除主启动/停机瓶颈，H2 与 MySQL 控制面目录准入开销同步降低。
🔗 https://github.com/QwenLM/qwen-code/pull/21293

**3. #21316 — 监管 hosted-harness 重启并忽略 SIGQUIT**（@wenshao）
hosted-harness worker 异常退出时进行有界自动重启，提升本地托管模式健壮性。
🔗 https://github.com/QwenLM/qwen-code/pull/21316

**4. #21299 — ACP 标准 elicitation.form 支持 ask_user_question**（@yiliang114）
对应 Issue #21136，为 ACP 客户端的用户提问提供结构化表单（单选/多选），覆盖直接会话、共享循环工具批次和嵌套子代理审批。
🔗 https://github.com/QwenLM/qwen-code/pull/21299

**5. #21219 — autofix-pr 监视扩展：增量 worktree delta + 冷热分层 + ETag 304**（@wenshao）
显著扩展 Watch-and-Fix 的可伸缩性。
🔗 https://github.com/QwenLM/qwen-code/pull/21219

**6. #21220 — 并行化会话恢复检查 + 有界缓存 + 分阶段 profiling**（@wenshao）
针对 serve/ACP 路径的会话加载延迟优化。
🔗 https://github.com/QwenLM/qwen-code/pull/21220

**7. #21238 — Web Shell 快速模型健康告警与可操作的标题错误**（@wenshao，12-18 新增）
前端可观测性提升，附完整的 Desktop/Mobile before/after 对比。
🔗 https://github.com/QwenLM/qwen-code/pull/21238

**8. #20957 — 加固 PR Watch-and-Fix 的所有权、轮次与健康**（@wenshao）
守护进程显式记录 watch 所有权并在重启后保持，摆脱对通用 cron 的依赖。
🔗 https://github.com/QwenLM/qwen-code/pull/20957

**9. #21101 — 流解析器 chunk 边界不变性 PBT + 边界 bug 修复**（@wenshao）
通过属性测试（PBT）保证流解析在任意 chunk 切分下行为一致，并顺带修复解析器边界缺陷。
🔗 https://github.com/QwenLM/qwen-code/pull/21101

**10. #21282 — 本地守护进程状态诊断接入 Web Shell 健康同步**（@wenshao）
将进程内存、Actuator 失败详情、Harness 暂停计数、存储拆解、H2 备份元数据等本地诊断信息集成到 Web Shell。
🔗 https://github.com/QwenLM/qwen-code/pull/21282

> 其他活跃 PR：#20983（设置模型按 workspace 隔离）、#20735（按模型记忆 reasoning effort）、#20718（会话模型历史与临时切换）、#21319（同 Turn web 预览快照去重）。@wenshao 的 PR 普遍附 before/after 证据图和 A/B 数据，评审质量值得学习。

---

## 五、功能需求趋势

1. **托管/服务化（Managed Agent + `qwen serve`）是绝对主线**：占今日议题与 PR 的大半，涵盖 MySQL 支持、启动性能、进程监管、诊断面板——项目正从 CLI 工具向本地服务化架构演进。
2. **运行时性能与冷启动**：CI 导入成本（#10908）、Bun AOT（#21268）、流式停顿（#21254）、会话加载延迟（#21220）共同指向“更快的就绪与更低的延迟”。
3. **ACP / IDE 集成标准化**：ACP elicitation.form（#21136/#21299）、`tools.executionSandbox` 在 serve/ACP 中可用（#19577）。
4. **SDK 生态补齐**：Java SDK 进程内 MCP 运行时（#21298）、Python SDK 同类需求长期悬置（#4889）。
5. **架构解耦与 1.0 准备**：serve 独立成包（#19476）、1.0 内核逐片落地（#17045）。
6. **可观测性**：健康告警、连接诊断、daemon 状态面板等 UX 层诊断能力密集建设。

---

## 六、开发者关注点

- **CI 稳定性是最大噪音**：多数高评论 Issue 均为 bot 自动生成的 CI 失败报告，其中 "no test identified"（#20732）提示 CI 基础设施本身的问题；deflake 机器人虽然自动化了去抖动，但也产生大量低信号议题。
- **自动优化引发的回归风险**：#21297 的 unchanged-read 去重对非思考模型造成死循环且不可关闭，提示“聪明优化”需要逃生开关，是当前最紧急的用户痛点。
- **托管路径的延迟感知问题**：流式回复间 >1s 停顿（#21254）直接影响交互体验。
- **测试体系的脆弱性**：session-retirement、client hooks fast-path 等 flaky 测试反复出现，测试运行时间与导入成本的结构性问题待解。
- **维护节奏**：无 Release 但 PR 产出极高，版本发布与主干合入节奏的错位可能让用户侧回归（如 #21297）修复等待时间变长。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*