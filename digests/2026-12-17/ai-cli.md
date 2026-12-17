# AI CLI 工具社区动态日报 2026-12-17

> 生成时间: 2026-12-17 01:24 UTC | 覆盖工具: 7 个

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

# AI CLI 工具横向对比分析报告 · 2026-12-17

## 一、生态全景

AI CLI 工具已进入“Agent 平台化”深水区：各工具竞争焦点从代码补全转向 **Agent 编排、多端桌面体验（Desktop/Web Shell/移动端）与企业级治理（沙箱、审计、计费透明度）**。头部产品（Claude Code、Codex、Copilot CLI、Gemini CLI）均呈现“日更版本 + 高密度 Issue 互动”的快速迭代节奏，但**静默失败、安全误杀、计费不透明**成为跨厂商的共性信任痛点。开源阵营（OpenCode、Qwen Code）靠社区 PR 驱动功能追赶，工程重心偏向架构拆分与 CI 治理。

## 二、各工具活跃度对比

| 工具 | 今日 Issues 动态 | PR 动态 | Release | 社区热度指标 |
|---|---|---|---|---|
| Claude Code | ~50 条更新 | 1 条（关闭） | 3 版（v2.1.349–351） | 头条 Issue 249 评论/350 👍 |
| OpenAI Codex | 10+ 热点 Issue | ~20 个合并 PR | 2 个 alpha | 头条 Issue 189 评论/223 👍 |
| Gemini CLI | ~30 热点 Issue | 10+ 活跃 PR | 1 nightly (v0.76.0) | 头条 Issue 14 评论（P1） |
| Copilot CLI | 37 条更新 | 0 条 | 4 版（1.0.128–129-1） | 头条 Issue 17 评论 |
| OpenCode | 10+ 热点 Issue | 10+ PR（单人提交 10+） | 无 | 头条 Issue 478 评论/34 👍 |
| Qwen Code | ~50 条（含大量 CI 噪音） | 10+ PR | 1 版（v0.30.5） | 热点多为工程追踪项 |
| Kimi Code CLI | 无活动 | — | — | 静默 |

**判断**：Issue 热度最高的是 Claude Code 与 Codex（且均为负面情绪聚集——回归 Bug 与限额政策），PR 产出最健康的是 Codex 与 Gemini CLI；OpenCode 出现“单日单人 10+ PR”的核心贡献者依赖；Qwen Code Issue 噪音比高（约 1/3 为 CI 追踪）。

## 三、共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **Agent/Subagent 可靠性** | 全部活跃工具 | Gemini subagent 误报 success（#22323）、Claude fork transcript 断裂（#98120）、OpenCode 工具参数静默丢失（#71837）、Codex 音频输出污染会话（#62212）——“静默失败”是共性头号痛点 |
| **安全策略精度** | Claude、Codex、Gemini、Copilot | Claude 封锁 amazon.com/误伤家谱研究；Codex 误杀 bug 复现、拒绝 GrapheneOS；Gemini untrusted flag 误报；均指向**过滤一刀切误伤合规用户** |
| **MCP 生态兼容** | Claude、Gemini、Copilot、OpenCode | 工具名冲突/截断（Gemini #30867、Claude #112627）、OAuth 生命周期（Copilot #3015）、发现超时（Gemini #30835）、>128 工具 400 错误 |
| **多端桌面一致性** | Claude、Codex、Copilot、OpenCode、Qwen | Windows 是共同重灾区：Copilot Credential Manager 灌满 + tgrep 进程风暴、Codex capacity 错误、Claude hook 提示刷屏 |
| **计费/限额透明度** | Codex、OpenCode、Qwen | Codex 共享限额政策（#58530）、OpenCode 免费层重置失灵（478 评论）、计量与文档不符（Codex #67942 实测 1.06x vs 文档 0.33x） |
| **会话/上下文管理** | Claude、Gemini、OpenCode、Qwen | 跨模型压缩（OpenCode #71912）、上下文溢出重试（Qwen #20861）、token 效率（Gemini AST 感知读取，基线 36.6k tokens/turn） |

## 四、差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | Hooks/Plugins/MCP 深度集成，多端（Chrome/Desktop/Remote Control） | Pro→Ultra 全层级，重度 Agent 用户 | 闭源、不收外部 PR，功能激进但回归频发 |
| **OpenAI Codex** | 企业身份/安全（Guardian v3、broker 交换）、模型前沿（GPT-6.3 Astra 多模态） | Plus→Pro 500，ChatGPT 生态用户 | 开源仓库 + 服务端强管控，限额政策是主要摩擦面 |
| **Gemini CLI** | Agent/subagent 编排、token 效率、browser agent | 开发者社区（真开源，社区 PR 活跃） | 社区驱动贡献，安全沙箱路线（零依赖 OS 沙箱提案） |
| **Copilot CLI** | 企业合规（SSO/Entra/托管策略）、沙箱治理、插件生态 | GitHub 企业用户 | VS Code 生态延伸，认证流程是最大短板 |
| **OpenCode** | 桌面端信息架构、多服务器、provider 生态（Perplexity/BYOK/SAP） | 长周期工作台用户、自定义 provider 用户 | 完全社区驱动，v2 架构迁移中 |
| **Qwen Code** | Web Shell PR 管理、Managed Agent 服务端性能、1.x 模块化拆分 | 自托管/托管混合场景，国内生态 | 测量先行的性能工程，CI 治理欠账较多 |

## 五、社区热度与成熟度

- **热度第一梯队**：Claude Code、Codex——负面热度（回归 Bug、限额政策）与用户基数共同驱动，表明用户已将其用于**生产级商业工作流**（Amazon Ads、KDP 报表受阻即为证据）。
- **快速迭代期**：Copilot CLI（4 版/日 + 回归集中爆发）、Qwen Code（发布失败次日补救）——功能跑在质量前面。
- **工程成熟度较高**：Gemini CLI（PR 质量高、P1/P2 分级清晰）、Codex（每日 ~20 PR，安全/可观测性体系化投入）。
- **依赖风险**：OpenCode 依赖核心贡献者（jlongster、@Hona）；Kimi CLI 无活动，生态存在感弱。

## 六、值得关注的趋势信号

1. **“静默失败”是行业级信任危机**：三个工具同时出现“失败被伪装成成功”（Gemini subagent 假 success、Claude exit 0 截断、OpenCode 参数丢失）——**开发者在 CI/生产中必须建立独立的 hook 日志与结果校验**，不可信任 CLI 自身的成功信号。
2. **安全过滤进入“误伤调优期”**：各厂商的安全分类器普遍过宽，商业用户受损最重。选型时应评估目标工作域（如电商平台操作）是否在误杀名单内。
3. **计费透明度成为竞争变量**：Codex 限额政策持续反弹、实测消耗与文档不符，为 BYOK/自托管方案（Qwen、OpenCode）创造了差异化机会。
4. **MCP 兼容性细节是落地摩擦点**：工具数上限、名称冲突、OAuth 生命周期——重度 MCP 用户应做兼容性 PoC 而非假设开箱即用。
5. **Windows 是系统性短板**（除 Gemini/Qwen 外全线重灾区）：Windows 企业环境部署建议延后一个版本观察。
6. **升级策略建议**：Claude Code v2.1.349 新功能（MCP 事件订阅）、Copilot CLI 1.0.128（插件 1.1）均处磨合期，生产环境建议等待 2–3 个修复版后再跟进。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
（数据截止 2026-12-17，来源：github.com/anthropics/skills）

## 一、热门 Skills 排行

说明：由于本批 PR 评论数数据缺失，以下按“更新活跃度 + 关联 Issue 热度 + 领域影响力”综合排序。

| # | Skill / PR | 功能与热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder** — [#1742](https://github.com/anthropics/skills/pull/1742) | 修复 mcp>=2.0 的 `streamable_http_client` 重命名及自定义 Header 传参问题。MCP 是生态核心，兼容性修复关注度最高 | OPEN |
| 2 | **skill-creator** — [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离 trigger 评测的 per-worker 竞争、修复 Windows 下 select() 失败，避免假阴性触发率。关联多个高热 Issue（#556、#1352）——社区公认评测触发率严重失真的问题 | OPEN |
| 3 | **skill-creator** — [#1997](https://github.com/anthropics/skills/pull/1997) | 修复 YAML frontmatter 标量解析（引号丢失、续行错误），保证评测与优化命令拿到正确元数据 | OPEN |
| 4 | **pyxel** — [#525](https://github.com/anthropics/skills/pull/525) | Py 作者本人提交的复古游戏开发 skill（像素画、精灵、tilemap），是运行时间最长的 PR 之一（2026-03 提交，12 月仍有更新），社区持续期待 | OPEN |
| 5 | **notion-spec-to-implementation + quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 Spec 转为 Notion 可执行任务；简历量化审计。代表“工作流自动化”方向的典型贡献 | OPEN |
| 6 | **webapp-testing** — [#1980](https://github.com/anthropics/skills/pull/1980) | 消除 `shell=True` 的命令注入风险（CWE-78），安全类修复的代表 | OPEN |
| 7 | **md2video-audio** — [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 视频 + 拟人配音，零成本方案，多媒体生成方向 | OPEN |
| 8 | **xlsx** — [#2019](https://github.com/anthropics/skills/pull/2019) | 修复 worksheet 级 defined names / 别名导致的外链误报；xlsx skill 也是 Windows 崩溃 Issue #1120 的重灾区 | OPEN |

## 二、社区需求趋势

1. **评测与触发可靠性**（最强烈）：`run_eval.py` 触发率恒为 0（[#556](https://github.com/anthropics/skills/issues/556)）、并行 worker UUID 串扰（[#1352](https://github.com/anthropics/skills/issues/1352)）——社区迫切需要可信的 skill 触发评测工具链。
2. **安全与信任边界**：社区 skill 冒充 `anthropic/` 官方命名空间（[#492](https://github.com/anthropics/skills/issues/492)，46 条评论，全仓库最热）、eval-viewer XSS（[#1394](https://github.com/anthropics/skills/issues/1394)）、PR #1980 命令注入——Skills 分发安全是最大痛点。
3. **组织级分享与治理**：org 内 skill 共享（[#228](https://github.com/anthropics/skills/issues/228)）、agent 治理模式提案（[#412](https://github.com/anthropics/skills/issues/412)）、推理质量门禁 pipeline（[#1385](https://github.com/anthropics/skills/issues/1385)）。
4. **上下文与 token 效率**：claude-api skill 一次性注入 ~156k token 打爆上下文（[#1487](https://github.com/anthropics/skills/issues/1487)）、skill-creator 文档冗长违反自身最佳实践（[#202](https://github.com/anthropics/skills/issues/202)）。
5. **Windows / 跨平台兼容**：AF_UNIX 崩溃（[#1120](https://github.com/anthropics/skills/issues/1120)）、PR #1298 的 Windows select() 问题。
6. **新 Skill 方向**：compact-memory 紧凑记忆表示（[#1329](https://github.com/anthropics/skills/issues/1329)）、Web3 合约审计（PR #1771）、HPC/Slurm 运维（PR #1615）、文档排版质检（PR #514）。

## 三、高潜力待合并 Skills

以下 PR 保持活跃更新但尚未合并，近期落地概率较高：

- **skill-creator 系列修复**：[#1298](https://github.com/anthropics/skills/pull/1298)、[#1681](https://github.com/anthropics/skills/pull/1681)、[#1796](https://github.com/anthropics/skills/pull/1796)、[#1997](https://github.com/anthropics/skills/pull/1997)——官方工具链缺陷修复，优先级最高（#1796、#1997 近期仍有更新）。
- **mcp-builder 兼容修复**：[#1742](https://github.com/anthropics/skills/pull/1742)——解决 MCP 2.x 破坏性变更。
- **pyxel skill**：[#525](https://github.com/anthropics/skills/pull/525)——长跑 9 个月仍活跃，上游作者提交。
- **PPTX 参数校验**：[#1975](https://github.com/anthropics/skills/pull/1975) 与 **algorithmic-art / webapp-testing 修复**：[#1977](https://github.com/anthropics/skills/pull/1977)、[#1976](https://github.com/anthropics/skills/pull/1976)——同一位高频贡献者的 issue 驱动修复，12 月仍有更新。
- **docx 超时修复**：[#1792](https://github.com/anthropics/skills/pull/1792)——修复 LibreOffice 超时误报成功。

## 四、生态洞察（一句话总结）

**当前社区最集中的诉求是：官方工具链（skill-creator 评测）的可靠性修复与 Skills 分发体系的信任边界安全**——即“让我能正确评测 skill 是否被触发，并安全地知道我装的 skill 是谁发布的”。

---

# Claude Code 社区动态日报 · 2026-12-17

## 📌 今日速览

过去 24 小时内 Claude Code 连发三个版本（v2.1.349–v2.1.351），其中 **v2.1.349 引入了两个值得关注的新功能**：MCP 服务器事件订阅（Pro/Max/Ultra 用户 Beta 开放）和内置的 Claude Platform 插件（用于搜索 Claude API 文档）。社区侧，最热 Issue 仍是 Claude in Chrome 全面封锁 amazon.com 的回归性 Bug（评论 249、👍 350，持续 12 天未解决），另有 50 条 Issue 更新、1 条 PR 动态，Hooks、Desktop、Plugins 三大区域依旧是问题高发区。

---

## 🚀 版本发布

| 版本 | 时间 | 核心内容 |
|---|---|---|
| **v2.1.351** | 今日 | Bug 修复与可靠性提升 |
| **v2.1.350** | 今日 | Bug 修复与可靠性提升 |
| **v2.1.349** | 今日 | ⭐ **新功能**：① 支持订阅 MCP 服务器事件（Pro/Max/Ultra 用户 Beta，[文档](https://code.claude.com/docs/en/mcp)）；② 新增内置插件 **Claude Platform**，可随输入搜索 Claude API 文档 |

> 版本节奏极快（3 版/日），但 349 之后仅是修复迭代，说明 349 的两个新功能可能引发了一些回归问题，或为假期前稳定性冲刺。

---

## 🔥 社区热点 Issues（Top 10）

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233) · Chrome 扩展全面封锁 amazon.com**（⭐ 今日头条）
   - 评论 249 / 👍 350，自 12-05 起所有 amazon.com 页面被 "safety restrictions" 拒绝，影响 Amazon Ads、KDP 报表等商业工作流，12 天未修复，是当前社区不满情绪最集中的回归性 Bug。

2. **[#118022](https://github.com/anthropics/claude-code/issues/118022) · 安全分类器误伤良性家谱研究会话**（今日新报）
   - 良性的家谱/DNA 项目研究会话被安全分类器反复中断，且模型在会话中**静默降级**未告知用户——与 #114233 共同指向安全过滤策略过宽的问题。

3. **[#117429](https://github.com/anthropics/claude-code/issues/117429) · Bash 编辑 diff 长期持有 inotify watch**
   - 每个会话对每个仓库目录各持一个 inotify watch，长会话/多仓库场景下资源占用值得关注，属可靠性/性能隐患。

4. **[#98120](https://github.com/anthropics/claude-code/issues/98120) · Remote Control fork 会话数据链断裂**（标记 data-loss）
   - `/teleport` 在 `--resume` 会话中写入 `parentUuid: null` 根条目，切断 transcript 链导致 fork 会话无法重连，**数据完整性级别**的问题。

5. **[#116688](https://github.com/anthropics/claude-code/issues/116688) · 工具输入中的 unicode 转义被静默解码**
   - 模型写入的 `\uXXXX` 在 Bash/Write 工具执行前被解码，transcript 中两种形式不一致，可能造成**命令语义偏差与审计困难**，有完整复现。

6. **[#95021](https://github.com/anthropics/claude-code/issues/95021) · `/goal` 评估器 schema 不符合 strict 后端规范**
   - `required` 数组缺失 `impossible` 字段，严格模式后端（如部分代理网关）直接拒绝所有评估，HTTP 400——影响第三方 provider 用户。

7. **[#112068](https://github.com/anthropics/claude-code/issues/112068) · `@claude review` 发现项被扣留不上传**
   - 代码审查结果标注 "found and not posted" 但无处展示，直接影响 Code Review 工作流的可信度。

8. **[#103055](https://github.com/anthropics/claude-code/issues/103055) + [#109252](https://github.com/anthropics/claude-code/issues/109252) · `claude plugin test` 管道输出截断且 exit 0**
   - 两个独立 Issue 报告同一根因（EAGAIN 被忽略、非阻塞写入丢失尾部），测试报告被截断却返回成功码——**CI 集成场景下会静默放行失败测试**，插件开发者应警惕。

9. **[#116922](https://github.com/anthropics/claude-code/issues/116922) · `preview_start` 名称错误时静默回退到唯一配置**
   - 未知启动配置名不报错，反而启动 launch.json 中唯一的配置——危险行为模式：错误被掩盖而非失败。

10. **[#110817](https://github.com/anthropics/claude-code/issues/110817) · Windows Desktop 每次工具调用都提示 hook 无有效响应**
    - "A hook gave no usable answer" 提示刷屏且**不指明是哪个 hook**，用户无从排查，Hooks 可观测性不足的典型体现。

---

## 🔀 重要 PR 进展

过去 24 小时仅 1 条 PR 更新，且为关闭状态：

- **[#40572](https://github.com/anthropics/claude-code/pull/40572) [CLOSED] · 全局 Hookify 规则支持**
  - 提议从 `~/.claude/` 加载跨项目生效的全局 Hookify 规则（与项目级 `.claude/` 并存）。PR 创建于 2026-03-29，拖延长达 9 个月后今日关闭，未合入——社区对**全局规则/配置机制**的需求仍未被官方方案承接，值得关注后续是否以原生功能形式落地。

> 注：该仓库 Issue 活跃但外部 PR 合并极少（claude-code 本体不采用公开 PR 贡献流程），PR 板块信息量天然有限。

---

## 📈 功能需求趋势

从今日 50 条更新 Issue 中提炼出五个方向：

1. **MCP 生态深化** —— v2.1.349 的事件订阅 Beta 是官方明确的方向信号；社区侧则有 #112627 反映 MCP 工具参数命名冲突会破坏类型生成，说明 MCP 兼容性细节仍是摩擦点。
2. **插件系统稳定性与可观测性** —— InstructionsLoaded hook 不触发（#114408）、`ui.render` 重复绘制（#116149）、theme 残留（#116210）、`plugin test` 输出截断（#103055/#109252）……插件 API 边缘 case 密集爆发，插件生态已足够大但工程细节欠打磨。
3. **Desktop / Remote Control 体验** —— 会话搜索找不到休眠会话（#115898）、计划任务打开旧 run（#116044）、手机端休眠状态无说明（#113917）、computer use 强制最小化所有窗口（#114964），多端一致性是高频诉求。
4. **安全分类器精度** —— #114233（封锁 amazon.com）与 #118022（误伤家谱研究）表明过滤规则的误报面过宽，商业用户受影响最重。
5. **可观测性与合规（OTel）** —— #98193 指出 `api_request` 事件覆盖不全，企业级用量监控数据不完整。

---

## ⚠️ 开发者关注点

- **升级建议**：v2.1.349 的 MCP 事件订阅值得尝鲜，但连续三个修复版说明新功能磨合期，生产环境可稍等稳定。
- **Hooks 排障成本高**：hook 失败不具名（#110817）、SessionStart systemMessage 静默丢弃（#96698）、插件 hook 不生效（#114408）——重度 Hooks 用户建议保留独立日志验证 hook 是否真正执行。
- **CI 慎用 `claude plugin test` 管道输出**：截断 + exit 0 会掩盖失败（#103055），建议临时改为文件落盘读取。
- **数据安全**：Remote Control + fork 场景存在 transcript 链断裂风险（#98120），重要会话建议定期手动备份 `~/.claude/projects` 下的 JSONL。
- **Windows Desktop 用户**：computer use 的 `request_access` 自动拒绝（#103373）与窗口最小化行为（#114964）尚未解决，自动化任务前先验证权限链路。

---

*数据截至 2026-12-17 · 来源：github.com/anthropics/claude-code*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-17** | 数据来源：github.com/openai/codex

---

## 一、今日速览

今日 Codex 连发两个 alpha 版本（0.180.0-alpha.2 与 0.179.0-alpha.5），合并了约 20 个功能 PR，覆盖 Guardian v3 审查机制、rollout 图片存储优化与身份认证增强。社区侧最突出的仍是 **12 月 ChatGPT/Codex 共享用量限额政策** 引发的持续反弹，多个高热 Issue 活跃讨论中；同时新版模型 GPT-6.3 Astra 被报告存在能力回归与限额消耗异常，值得关注。

---

## 二、版本发布

| 版本 | 说明 |
|---|---|
| [rust-v0.180.0-alpha.2](https://github.com/openai/codex/releases) | 最新 alpha 预发布 |
| [rust-v0.179.0-alpha.5](https://github.com/openai/codex/releases) | 0.179 系列第 5 个 alpha |

两个版本均无详细 Release Notes，从同期 PR 推断包含 Guardian v3 影子审查、rollout 图片 blob 存储、`env://` URI 等功能落地。

---

## 三、社区热点 Issues（Top 10）

1. **[#58530](https://github.com/openai/codex/issues/58530)｜12月限额政策：请求保留 Plus 用户对 ChatGPT High 和 Codex/Work 的访问**
   189 评论、223 👍，全库最热。Plus 用户对共享限额政策的集体请愿，持续发酵近一个半月，今日仍有新回复。

2. **[#64618](https://github.com/openai/codex/issues/64618)｜[Windows][Codex Desktop] 配额充足却反复出现 capacity 错误及 329–359s 强制重试**
   99 评论。用户通过原生 HTTP/SSE 复现了服务端下发的重试延迟，证据充分，是网络/容量类问题的重要样本。

3. **[#28507](https://github.com/openai/codex/issues/28507)｜"Selected model is at capacity" 持久报错**
   66 评论、53 👍，自 6 月起的长寿 issue，Pro 5x 用户也受影响，说明容量问题长期未解。

4. **[#66659](https://github.com/openai/codex/issues/66659)｜[macOS][Dots] 本地项目/线程操作 MCP -32000 失败**
   59 评论、25 👍。Dots 功能在 macOS 上的 MCP 协议层故障，影响面较广。

5. **[#62938](https://github.com/openai/codex/issues/62938)｜停止共享限额：保护付费用户、应对上涨的使用成本**
   18 评论、15 👍。Pro 用户对 token 化共享配额政策的具体成本分析，与 #58530 形成政策类议题双热点。

6. **[#68137](https://github.com/openai/codex/issues/68137)｜Chat/Work 合并后：仅用 12% 配额却少产出 51% token，且周重置提前**
   9 评论但 48 👍，数据详实的计量类报告，怀疑用量统计或计费逻辑有 bug。

7. **[#62212](https://github.com/openai/codex/issues/62212)｜音频工具输出导致后续纯文本轮次返回 HTTP 400**
   40 评论。会话状态污染类 bug，一次音频输出可永久破坏会话，影响可靠性。

8. **[#67942](https://github.com/openai/codex/issues/67942)｜GPT-6.3 Astra 与 6.2 消耗周配额速率相同（实测 1.06x，文档称约 0.33x）**
   精确的对照测量，文档与实际不符，对新模型定价透明度意义重大。

9. **[#38128](https://github.com/openai/codex/issues/38128)｜Remote Control 阻止官方未 root 的 GrapheneOS 注册 ChatGPT Android**
   39 评论。安全检查误伤合规设备，涉及隐私系统用户的基本可用性。

10. **[#68454](https://github.com/openai/codex/issues/68454)｜升级 0.178.0-alpha.5 后 GPT-6.3 Astra 出现严重能力回归**
    版本升级直接关联的模型行为退化报告，与 #67402（安全审查误杀复现请求）共同指向新版模型行为问题。

---

## 四、重要 PR 进展（Top 10）

1. **[#68695](https://github.com/openai/codex/pull/68695)｜支持 Guardian v3 持久影子审查**
   通过 `shadow_variant_split` 特性分流持久/专用轮次审查，为安全审查策略做 A/B 对比。配套 [#68692](https://github.com/openai/codex/pull/68692)（共享审查线程）、[#68691](https://github.com/openai/codex/pull/68691)（mailbox 接口）、[#68693](https://github.com/openai/codex/pull/68693)（订阅帖子队列），构成完整体系。

2. **[#68704](https://github.com/openai/codex/pull/68704)｜rollout 图片 opt-in blob 存储**
   图片独立存储 + 引用写入 rollout，配套 [#68674](https://github.com/openai/codex/pull/68674)（去重 SQLite 存储）和 [#68685](https://github.com/openai/codex/pull/68685)（按内容哈希分页存储），系统性解决重复 base64 负载问题。

3. **[#68699](https://github.com/openai/codex/pull/68699)｜CLI bug 报告可附带模型请求/响应**
   用户主动勾选时发送 `modelRequestShare` 字段，将大幅提升模型行为类 bug 的可诊断性（恰好回应近期大量 model-behavior 投诉）。

4. **[#68696](https://github.com/openai/codex/pull/68696)｜`codex app-server` 新增 `--forced-login-method`**
   限制服务器仅接受 chatgpt 或 api 单一登录方式，服务于企业认证管控场景。

5. **[#68687](https://github.com/openai/codex/pull/68687)｜`PathUri` 拼接路径时保留原生文件名**
   修复文件名含 `\t` 时 join 后指向错误 symlink 的安全隐患（`SKI\tLL.md` → `SKILL.md`），值得注意的路径安全修复。

6. **[#68680](https://github.com/openai/codex/pull/68680)｜Linux sandbox 配置遵守凭证文件掩码**
   `credential_masking` 启用时按权限配置继承链解析 `mask_files`，防止沙箱内凭证泄露。

7. **[#68671](https://github.com/openai/codex/pull/68671)｜为注册环境引入 `env://` URI**
   绝对路径不足以标识环境归属，新 URI 方案绑定环境注册 ID，为多环境文件引用打基础。

8. **[#68666](https://github.com/openai/codex/pull/68666)｜一次性 broker 交换获取工作负载身份授权**
   绕过推理 token 缓存，直接返回企业断言，面向企业级身份集成。

9. **[#68690](https://github.com/openai/codex/pull/68690)｜TS SDK 优先使用 `--effort` 参数**
   自动探测 CLI 能力选择正确参数，避免旧 CLI 重复执行 prompt，改善 SDK 兼容性。

10. **[#68701](https://github.com/openai/codex/pull/68701)｜对齐 TUI composer 上方的部分转录**
    修复短历史记录导致消息被推离底部的渲染问题；配套 [#68698](https://github.com/openai/codex/pull/68698)（修复 `∞`/`·` 双宽字符导致的定时器错位）等一批 TUI 细节修复。

---

## 五、功能需求趋势

从今日 Issue 画像可归纳出以下方向：

- **限额与计费透明度（最强声量）**：共享限额政策（#58530、#62938、#68617）+ 计量异常（#68137、#67942、#68583、#68683、#68675），合计占比极高，且从 Plus 到 Pro 500 各层级均有反馈。
- **模型行为可控性**：安全审查误杀（#67402）、忽略用户指令与 AGENTS.md（#67223、#67904）、升级后能力回归（#68454）。
- **桌面端稳定性**：Windows capacity 错误（#64618、#67378）、macOS Dots/MCP（#66659）、Skydive 连接失败（#68518、#68316）。
- **会话与数据可靠性**：音频输出污染会话（#62212、#68686）、goal 状态机问题（#29370、#67707）、WebSocket 假活（#17003）。

---

## 六、开发者关注点

1. **限额政策是当前最大矛盾**：官方将 ChatGPT 与 Codex 合并为单一 token 池后，付费用户普遍感到实际可用量下降且统计不透明（文档速率与实测不符、无使用时配额缩水、重置时间漂移）。建议团队优先公布计量口径。
2. **新版模型（GPT-6.3 Astra / Sol）交付质量波动**：多条 issue 反映升级后拒绝执行合法任务、能力下降，#68699 的 bug 报告附带模型对话能力有望缓解排障难度。
3. **Windows 桌面端体验明显落后**：capacity 错误、任务栏 badge、授权失败等问题集中在 Windows 平台。
4. **安全机制过于激进**：safety-check 误杀 bug 复现流程、Remote Control 拒绝 GrapheneOS，提示安全策略需要更精细的判别而非一刀切。
5. **工程侧积极信号**：Guardian v3 影子审查、凭证掩码、路径安全、`env://` URI 等 PR 显示团队在安全与可观测性上持续投入，PR 产出节奏保持每日约 20 个，迭代速度健康。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-17 | 数据来源：google-gemini/gemini-cli**

---

## 一、今日速览

今日发布 v0.76.0 nightly 版本，修复工具输出折叠幂等性及 CI linter 缓存问题。社区讨论焦点高度集中于 **Agent/Subagent 体系**——包括 subagent 中断误报成功、AST 感知工具、browser agent 健壮性等，几乎全部热门 Issues 都属于 agent 工作流。PR 方面，MCP 稳定性（发现超时、工具名冲突、structuredContent）与安全加固（扩展完整性、untrusted_context 标签）成为贡献热点。

---

## 二、版本发布

### v0.76.0-nightly.20261217.g34a994f4e
- [fix(core): make older tool response collapsing idempotent and batch-gated](https://github.com/google-gemini/gemini-cli/pull/30597) — 旧版工具响应折叠逻辑改为幂等并增加批处理门控
- [fix(ci): scope linter cache by runtime and ignore .gemini-linters](https://github.com/google-gemini/gemini-cli/pull/30871) — 修复 Runner 升级到 ubuntu-26.04（Python 3.14）后 Lint 工作流因陈旧虚拟环境缓存而全面失败的问题

---

## 三、社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) Subagent 达到 MAX_TURNS 后误报 GOAL 成功（P1）** — `codebase_investigator` 在未做任何分析即达轮次上限时，仍报告 `status: success`，掩盖了中断事实。14 条评论为今日最热，直接影响 agent 可观测性与可信度。

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) 零依赖 OS 沙箱 + 执行后意图路由（P2）** — 顺应 Gemini 3 模型原生 bash 能力（grep/sed/awk 链式调用）设计安全执行方案，9 条评论，是 agent 安全执行路线的重要提案。

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) Browser Agent 会话接管与锁恢复（P3）** — 当前 locked profile 场景下采用 fail-fast 策略过于脆弱，需要自动接管与锁恢复机制，8 条评论。

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) AST 感知文件读取/搜索/映射评估（P2 Epic）** — 评估 AST 工具能否减少错位读取、降低 token 噪音，7 条评论，社区对 token 效率诉求强烈。

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) Gemini 不会主动使用 skills 和 subagents（P2）** — 用户反馈自定义 skill/subagent 需显式指令才会触发，暗示编排能力调度存在感知缺陷，7 条评论。

6. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) Browser Agent 忽略 settings.json 覆盖（P2）** — AgentRegistry 初始化时正确读取了配置却未生效（如 maxTurns），配置管道存在断裂。

7. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) Browser subagent 在 Wayland 下失败（P1）** — Linux Wayland 显示协议兼容性问题，官方标记 need-retesting。

8. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) 模型在随机位置创建临时脚本（P2）** — 限制 shell 执行路径后模型到处写编辑脚本，工作区清理成本高，反映“工作区卫生”管理缺失。

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) 超过 128 个工具触发 400 错误（P2）** — 大量 MCP 工具注册时直接 API 报错，需要智能工具范围裁剪，对重度 MCP 用户影响大。

10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) get-shit-done output hook 导致崩溃（P1）** — 输出摘要打印阶段稳定复现崩溃，P1 级用户阻断问题，等待更多信息。

---

## 四、重要 PR 进展

1. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835) MCP 发现错误快速失败 + 独立超时（P1）** — 解决 MCP server JSON-RPC ID 不匹配时 CLI 静默挂起 10 分钟的问题，将连接/发现/执行超时分离。

2. **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851) 加固本地 subagent 执行（P2, XL）** — 防御中途重试历史损坏、压缩失败，并将原始 JSON 错误替换为结构化可操作的反馈，直击 #22323 一类问题。

3. **[#30867](https://github.com/google-gemini/gemini-cli/pull/30867) 截断后的 MCP 工具名保持唯一（P2）** — 超长 MCP 工具名截断后同名覆盖 ToolRegistry 的问题修复。

4. **[#30865](https://github.com/google-gemini/gemini-cli/pull/30865) 新增 Nano Banana 图像模型配置（P1）** — 将 Gemini 2.5 Flash Image 注册为可见模型并加入默认别名。

5. **[#30841](https://github.com/google-gemini/gemini-cli/pull/30841) 消除 untrusted flag 检查误报（安全）** — 修复本地 shell 输出误触发 YOLO/AUTO_EDIT 中断的问题，同时不放松安全检查强度。

6. **[#30875](https://github.com/google-gemini/gemini-cli/pull/30875) 截断时保护注入的音视频数据** — 修复 read_file 读取 >48KB 音视频时 base64 被截断导致的 400 错误。

7. **[#30862](https://github.com/google-gemni/gemini-cli/pull/30862) /clear 清空终端回滚缓冲区** — 让 `/clear` 在 inline 模式下彻底清理 scrollback，同时不影响 resize/Ctrl+L 行为。*(注：链接为笔误，正确为 [#30862](https://github.com/google-gemini/gemini-cli/pull/30862))*

8. **[#30861](https://github.com/google-gemini/gemini-cli/pull/30861) 编辑工具保留相对缩进回退** — 修复 `edit` 工具在 fuzzy/regex 匹配模式下 new_string 相对 dedent 被错误处理的问题。

9. **[#30866](https://github.com/google-gemini/gemini-cli/pull/30866) 解析绝对路径与 `~` 的 customIgnoreFilePaths** — 修复绝对路径 ignore 文件被静默拼接导致敏感文件仍可被工具读取的过滤失效问题。

10. **[#30819](https://github.com/google-gemini/gemini-cli/pull/30819) ACP approvalMode 持久化** — 防止 ACP 会话重启后 plan 模式静默回退为 yolo，安全相关。

---

## 五、功能需求趋势

- **Agent/Subagent 体系（绝对主线）**：今日 30 个热门 Issues 中约 90% 属于 area/agent。社区关注 subagent 可靠性（错误上报、执行加固）、并行协作（#18287 共享内存）、后台化（#22741 Ctrl+B）、轨迹分享（#22598）及 eval 体系（#22601）。
- **Token 效率与上下文工程**：AST 感知读取（#22745/#22746/#22747）、"Tactful Extraction" 外科手术式读取（#19561，当前基线约 36.6k tokens/turn）、文件化任务追踪替代 WriteToDo（#18836/#21000）。
- **Browser Agent 成熟化**：Wayland 支持、锁恢复、配置覆盖三条线并行推进。
- **安全与治理**：OS 级沙箱、破坏性命令防护（#22672）、每工作区策略（#18397）。
- **MCP 生态兼容**：工具数量上限、structuredContent、工具名冲突等兼容性问题密集出现。

---

## 六、开发者关注点

1. **Agent 结果可信度**：subagent 失败被伪装成成功（#22323）、browser agent 假成功（#21983），“假 GOAL"是用户最直接的信任痛点。
2. **长任务稳定性**：MCP 挂起 10 分钟、interactive prompt 卡死（#22465）、output hook 崩溃（#22186），交互场景下的挂起/崩溃频发。
3. **Token 成本焦虑**：上下文 firehose（单次读取 +15k tokens）驱动了对精准读取和文件化任务追踪的强烈需求。
4. **安全与便利的平衡**：untrusted flag 误报中断工作流、破坏性 git 操作防护，用户既要安全兜底又不能被误伤。
5. **配置一致性**：settings.json 覆盖在 Agent 侧失效、ACP 模式回退，配置“写了但不生效”是反复出现的工程细节痛点。

---
*本日报基于 2026-12-17 抓取的 GitHub 公开数据生成。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-17** | 数据来源：[github/copilot-cli](https://github.com/github/copilot-cli)

---

## 📌 今日速览

过去 24 小时内 Copilot CLI 连发多个版本（v1.0.128 / 128-2 / 129-0 / 129-1），重点落地 **Agent Plugins 1.1、GPT-6.3 Astra 音频附件、MCP sandboxing 默认禁用 Computer Use**。社区方面，37 条 Issue 更新中，**Windows 平台问题（Credential Manager 泄漏、tgrep 进程风暴、AppContainer 权限）和 1.0.128 回归问题**成为焦点，多人反馈升级后无法启动或插件技能加载失败。

---

## 🚀 版本发布

### v1.0.129-1
- **Added**: 受信任工作区可从 `.copilot/skills/` 加载项目技能，从 `.copilot/mcp-config.json` 加载 MCP 服务器
- **Fixed**: 修复 Windows AppContainer 中启动 PowerShell/Git 时报 "Access is denied" 错误；resume 命令提示现在反映实际权限

### v1.0.129-0
- **Added**: 启用 MCP sandboxing 时默认禁用内置 Computer Use；新增 `sandbox.computerUseBypass`（支持托管设置和 `/sandbox` 对话框）以选择非沙箱运行
- **Improved**: SSO 阻断所有 Connectors 时给出更清晰的说明

### v1.0.128 / v1.0.128-2（2026-12-16）
- **Agent Plugins 1.1 支持**：可移植 hooks 和 skills、MCP profiles 与 extensions
- 使用 GPT-6.3 Astra 时可附加 WAV / MP3 / M4A / WebM / Ogg 录音
- 组织可配置新会话优先使用用户保存的模型而非组织默认模型
- 设备策略下 Copilot 在设置加载后再进入 alternate screen

---

## 🔥 社区热点 Issues（Top 10）

1. **[#5611](https://github.com/github/copilot-cli/issues/5611)** macOS Microsoft Entra 登录窗口无法键盘输入/粘贴（17 评论）
   高频认证问题，影响企业用户登录流程，持续近一个月未解。

2. **[#5591](https://github.com/github/copilot-cli/issues/5591)** Windows Credential Manager 被 `copilot-mcp-oauth` / `copilot-keychain-chunk` 条目灌满，导致全局 CredWrite error 8
   最严重的 Windows 隐患之一：可致**整机所有应用无法写入凭据**，与 [#5473](https://github.com/github/copilot-cli/issues/5473) 互为印证。

3. **[#4735](https://github.com/github/copilot-cli/issues/4735)** 工具调用前的助手文本被错误归类为 reasoning，折叠进 "Thought for Ns"（👍5）
   核心输出渲染问题：用户实际看不到本应可见的回答内容。

4. **[#5774](https://github.com/github/copilot-cli/issues/5774)** 1.0.128 回归：插件 skills 因 SKILL.md frontmatter 使用 VS Code 官方文档字段（`user-invocable` 等）而加载失败（👍2）
   新版刚发布的 strict validation 与生态文档不一致，直接影响 Agent Plugins 1.1 可用性。

5. **[#5782](https://github.com/github/copilot-cli/issues/5782)** 1.0.128 Intel Mac 二进制无法启动（dyld thread-local 错误）
   升级即挂，老设备用户被完全阻断。

6. **[#5771](https://github.com/github/copilot-cli/issues/5771)** Windows Entra 登录报 AADSTS65002（1.0.127）
   与 #5611 同属企业认证故障线，Windows 侧新增案例。

7. **[#5734](https://github.com/github/copilot-cli/issues/5734)** tgrep 启用后每分钟 spawn/退出约 30 个进程；[#5787](https://github.com/github/copilot-cli/issues/5787)** 更进一步：孤儿 tgrep.exe 导致新会话被阻塞最长 3 小时
   tgrep 成为 Windows 稳定性重灾区，CreateProcessW 竞争可致每次进程创建延迟 3-5 秒。

8. **[#3015](https://github.com/github/copilot-cli/issues/3015)** MCP Streamable HTTP + OAuth 2.1：initialize 后后续 JSON-RPC 请求丢失 Authorization 头
   长期存在的 MCP 认证协议缺陷，影响自建 MCP server 用户。

9. **[#5781](https://github.com/github/copilot-cli/issues/5781)** NFSv4 上所有 MCP 配置读写失败（O_RDONLY fd 上 flock 导致 os_error=9）
   1.0.128 新引入的回归，1.0.116 无此问题，影响 Linux 企业共享主目录用户。

10. **[#5783](https://github.com/github/copilot-cli/issues/5783)** autopilot 模式下 Assisted Permissions 拒绝已批准/预批准的操作且无法再批准
    与已关闭的 [#4764](https://github.com/github/copilot-cli/issues/4764)（auto approval 一小时后失效）同属权限系统可靠性问题。

---

## 🔀 重要 PR 进展

过去 24 小时无 PR 更新（共 0 条），本节省略。

---

## 📈 功能需求趋势

1. **多模态输入扩展**：音频附件已落地（v1.0.128），社区立即跟进请求视频理解（[#5788](https://github.com/github/copilot-cli/issues/5788)）——GPT-6.3 Astra 视频读写能力是明确的下一步方向。
2. **成本控制**：BYOK 用户要求可配置 compaction 模型，避免常规摘要消耗 frontier 模型费用（[#5775](https://github.com/github/copilot-cli/issues/5775)）；BYOK reasoning effort 同步 bug（[#5776](https://github.com/github/copilot-cli/issues/5776)）反映 BYOK 用户群在扩大。
3. **可观测性 / 透明度**：实时完整显示 reasoning（[#5778](https://github.com/github/copilot-cli/issues/5778)）、raw transcript 视图默认化（[#5780](https://github.com/github/copilot-cli/issues/5780)）、sandbox 内外执行状态提示（[#5777](https://github.com/github/copilot-cli/issues/5777)）。
4. **沙箱与安全治理**：MCP sandboxing、Computer Use 旁路策略是官方主推方向，社区围绕其可用性提出细化需求。
5. **MCP 生态成熟度**：宿主环境变量检测（[#2107](https://github.com/github/copilot-cli/issues/2107)）、禁用状态通知（[#568](https://github.com/github/copilot-cli/issues/568)）等基础设施请求持续活跃。

---

## ⚠️ 开发者关注点（痛点总结）

- **Windows 是最大故障面**：Credential Manager 泄漏、AppContainer 权限、tgrep 进程/孤儿进程、Remote Control os error 5、Entra 登录失败——建议 Windows 用户暂缓在敏感环境升级，关注 129-1 的修复效果。
- **1.0.128 升级风险**：Intel Mac 启动失败、插件 skills 校验过严、NFS 挂载损坏三项回归集中爆发，升级前建议确认环境兼容性。
- **MCP OAuth 生命周期**仍不可靠：token 过期后假性 "connected"（[#5366](https://github.com/github/copilot-cli/issues/5366)）、认证头丢失，长期未根治。
- **认证流程是企业用户最大摩擦点**：Entra/SSO 相关 Issue 贯穿 macOS 与 Windows，且多为数周未解的存量问题。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期：2026-12-17**

---

## 📌 今日速览

今日无新版本发布。社区动态聚焦三大方向：**桌面端多服务器隔离**成为修复重点（@Hona 一天内提交 10+ 个 server-scope 相关 PR）、**免费层（Free tier）问题持续发酵**（主 Issue 累计 478 条评论）、以及 **/undo、/redo、/fork 会话管理相关 bug 集中暴露**。同时两个新功能 PR 值得关注：Perplexity 联网搜索接入与会话“稍后提醒”（snooze）功能。

---

## 🔥 社区热点 Issues（Top 10）

| # | Issue | 亮点 |
|---|---|---|
| 1 | **[#59387](https://github.com/anomalyco/opencode/issues/59387)** 免费层问题汇总帖 | 478 条评论、34 👍，是社区情绪的风向标。"Free usage exceeded" 提示后配额重置失灵等问题长期未解，热度持续到 12-16。 |
| 2 | **[#64073](https://github.com/anomalyco/opencode/issues/64073)** 恢复前台子代理执行 | 50 条评论、27 👍。v2 中子代理被移至后台执行影响部分工作流，是社区呼声最高的功能回退请求。 |
| 3 | **[#55446](https://github.com/anomalyco/opencode/issues/55446)** 侧边栏按项目分组会话 | 31 条评论、25 👍。对标 Codex 的 Projects 视图，反映桌面端信息架构的强烈需求。 |
| 4 | **[#52941](https://github.com/anomalyco/opencode/issues/52941)** Agent 编辑后文件树/预览不刷新 | 已复现、20 条评论。Review 面板显示陈旧内容是桌面端核心体验 bug，持续两个多月未修。 |
| 5 | **[#66110](https://github.com/anomalyco/opencode/issues/66110)** 新会话偶发使用默认模型而非配置模型 | v2.4.1 上 `opencode/big-pickle` 覆盖用户配置模型，属于计费正确性问题。 |
| 6 | **[#71755](https://github.com/anomalyco/opencode/issues/71755)** 免费额度重置时间过后警告仍存在 | 新报问题，已关闭（triaging），疑似与 #59387 同根因，显示免费层状态同步存在系统性缺陷。 |
| 7 | **[#70853](https://github.com/anomalyco/opencode/issues/70853)** 超时命令转入后台后每 ~15s 重复执行 | 高严重度：一条 `sleep 600` 变 7 个进程，实际工作负载可能导致资源耗尽，值得所有 v2 用户警惕。 |
| 8 | **[#61711](https://github.com/anomalyco/opencode/issues/61711)** 被中断响应的工具调用以 `{}` 参数回传模型 | 已复现。流式中断的空参数工具调用回传可能引发模型误操作，是核心可靠性问题。 |
| 9 | **[#71837](https://github.com/anomalyco/opencode/issues/71837)** 工具调用参数在传输中静默丢失 | 跨多个 MCP 服务器和内置工具间歇性出现，无任何错误提示，排查难度高。 |
| 10 | **[#71892](https://github.com/anomalyco/opencode/issues/71892) / [#71893](https://github.com/anomalyco/opencode/issues/71893)** Android 端 RTL 文本乱序 + 输入框无法定位光标 | 移动端国际化与基础编辑体验问题集中出现，提示移动端进入更多非英语市场。 |

---

## 🚀 重要 PR 进展（Top 10）

1. **[#71435](https://github.com/anomalyco/opencode/pull/71435)** `feat: Perplexity web search`
   新增 Perplexity 作为联网搜索 provider（`perplexity`），调 `/search` API。社区贡献，扩展搜索能力版图。

2. **[#71912](https://github.com/anomalyco/opencode/pull/71912)** `feat: 模型切换时按阈值触发压缩`
   实验性 `model_switch_compaction` 设置：长对话在大小模型间切换时按目标模型阈值自动 compact，解决跨模型上下文溢出痛点。

3. **[#71919](https://github.com/anomalyco/opencode/pull/71919) / [#71920](https://github.com/anomalyco/opencode/pull/71920)** `feat: 会话 snooze 功能`
   服务端持久化 `snoozedUntil`，用户输入自动唤醒，配合桌面 Inbox 侧边栏 UI（feature flag `session_snooze`）。

4. **[#71889](https://github.com/anomalyco/opencode/pull/71889)** `fix: 消除搁浅 pending 行的假 "Working" 状态`
   核心贡献者 jlongster 修复执行停止后 inbox 行仍显示 Working 的误导状态。

5. **[#71905](https://github.com/anomalyco/opencode/pull/71905) / [#71907](https://github.com/anomalyco/opencode/pull/71907) / [#71911](https://github.com/anomalyco/opencode/pull/71911) / [#71915](https://github.com/anomalyco/opencode/pull/71916)** 桌面端 server-scope 隔离系列修复（@Hona）
   今日最大批量工程：通知 toast、队列草稿、undo、离线副本、全文搜索、子代理 shells 等全部按 ServerKey 隔离，修复双服务器同 ID 串扰——反映多服务器连接已是桌面端主流用法。

6. **[#71906](https://github.com/anomalyco/opencode/pull/71906)** `fix: Files 面板 UTF-8 链接与非 ASCII 崩溃`
   修复含中日文字符内联代码路径（如 `` `a日本語/foo.rs` ``）导致的 panic。

7. **[#71918](https://github.com/anomalyco/opencode/pull/71918)** `fix: open-in 拖拽计时与 Office 清理`
   用 `rune::time::Instant` 替换 `std::time::Instant`，跨平台时间语义一致性。

8. **[#71924](https://github.com/anomalyco/opencode/pull/71924)** `chore: rune pin bump (13 commits)`
   配合 #71878 修复的 dev 构建问题（web-icons 解析失败曾阻塞 release workflow）。

9. **[#71922](https://github.com/anomalyco/opencode/pull/71922)** `docs: Go Teams 中途加入席位按比例计费`
   已关闭合并，文档同步 Console 生产变更（周期中途 $20 按剩余天数 prorate，最低 $1）。

10. **[#67536](https://github.com/anomalyco/opencode/pull/67536)** `fix: 后台脚本运行中的会话保持 Working`
    agent PR，因 legacy `packages/app` 已从 dev 移除而调整后关闭。

---

## 📈 功能需求趋势

1. **会话管理增强**：/goal 队列化（#67642）、/undo 后 fork 语义正确性（#71883）、snooze（#71919）、in-session 搜索 Cmd+F（#15602）——用户在把 OpenCode 当长周期工作台用。
2. **子代理编排**：恢复前台子代理执行（#64073，27 👍）呼声强烈，v2 的后台化改动与部分用户工作流冲突。
3. **桌面端信息架构**：按项目分组（#55446）、文件树实时刷新（#52941）。
4. **Provider 生态**：Perplexity 搜索 PR、SAP AI Core 认证（#56126）、BYOK workspace provider 丢失（#71504）——企业/自定义 provider 集成仍是活跃战场。
5. **多语言与移动端**：Android RTL 渲染、Windows 文本渲染缺失（#71886）。

---

## ⚠️ 开发者关注点

- **可靠性高于功能**：今日 issue 中"静默失败"类问题密集——工具参数静默丢失（#71837）、ask 权限静默放行（#71782）、文件树不刷新（#52941）、HTTP 200 包装的错误未被分类（#66602）。核心诉求：失败必须可见。
- **计费/模型正确性**：默认模型覆盖配置（#66110）、/redo 触发未请求的计费请求（#71896）、免费层重置失灵——直接影响用户成本。
- **性能**：Tool.snapshot 每步重复编译正则占服务 CPU 24-32%（#63099），高性能用户在用火焰图说话。
- **v2 迁移回归**：SAP AI Core 在 v2 不可用、v2 会话/fork/undo 语义问题集中出现，提示 v2 的会话状态机仍有打磨空间。
- **构建链路健康**：#71878 显示 rune pin bump 曾阻塞 release，依赖 pin 管理需更平滑的流程。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 — 2026-12-17

## 1. 今日速览

今天 Qwen Code 发布了 **v0.30.5**，核心亮点是 Web Shell 的 PR 管理能力大幅增强——拉取请求可在应用内详情视图查看变更文件与 CI 状态，并支持 Merge、Auto-merge 与 Draft PR。过去 24 小时社区活跃度集中在 **Managed Agent 服务端性能优化**（多个 Hosted dispatch 路径的数据库往返裁剪 PR 合并）、**Web Shell 交互体验打磨**（PR 修复建议、消息拖拽排序、骨架屏），以及持续困扰主仓库的 **CI 稳定性问题**。

## 2. 版本发布

### [v0.30.5](https://github.com/QwenLM/qwen-code/releases)
- **Web Shell PR 详情视图**：应用内直接查看 PR 变更文件与 CI 状态（[#20625](https://github.com/QwenLM/qwen-code/pull/20625), [#20790](https://github.com/QwenLM/qwen-code/pull/20790)）
- 新增 Merge、Auto-merge、Draft PR 支持
- 注：昨日 v0.30.4 发布流程曾失败（见 Issue [#20975](https://github.com/QwenLM/qwen-code/issues/20975)），v0.30.5 或为快速跟进修复。

## 3. 社区热点 Issues

| # | Issue | 为什么值得关注 |
|---|---|---|
| 1 | [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified | 今日最新更新，P0 级 CI 故障，需人工判定是否已被后续 push 覆盖 |
| 2 | [#18603](https://github.com/QwenLM/qwen-code/issues/18603) ci(ecs-runner): hz7–hz11 缺失 qwen-docker-cleanup 服务 | **P1**，11-28 曾导致 hz9 根磁盘 100% 占满（containerd 106G），泄漏容器风险仍未根治 |
| 3 | [#19476](https://github.com/QwenLM/qwen-code/issues/19476) tracking(serve): 将 qwen serve 拆为独立包 | **P1** 架构重构追踪项，`packages/cli/src/serve` 目前引用包内 197 个模块，是 1.x 关键拆分 |
| 4 | [#20564](https://github.com/QwenLM/qwen-code/issues/20564) ci(security): Batch 4 — 生产发布构建与签名凭证隔离 | **P1 安全**，发布链路凭证隔离是供应链安全的硬需求 |
| 5 | [#20962](https://github.com/QwenLM/qwen-code/issues/20962) proposal: per-Turn Session 锁压测 | Managed Agent 高并发下的行锁/连接池等待测量先行计划，性能路线图新提案 |
| 6 | [#20334](https://github.com/QwenLM/qwen-code/issues/20334) Main CI failed: server-default-bridge-wiring 测试失败 | 今日仍在更新，持续反映测试稳定性问题 |
| 7 | [#19587](https://github.com/QwenLM/qwen-code/issues/19587) bug(lsp): 扩展声明的 lspServers 启动时从未被发现 | 外部贡献者报告的确定性 bug：LSP 发现在扩展加载之前运行，功能性缺陷 |
| 8 | [#19444](https://github.com/QwenLM/qwen-code/issues/19444) perf(serve): worktree 会话创建双重 ACP 初始化 | 实测 `POST /session` 需 4.3–6.2 秒，有详尽基准数据，性能痛点明确 |
| 9 | [#14215](https://github.com/QwenLM/qwen-code/issues/14215) 自托管模型的 Context 不可变性 | 面向低 prompt 处理速度自部署场景的 roadmap 项，社区长期讨论（8 评论） |
| 10 | [#18302](https://github.com/QwenLM/qwen-code/issues/18302) tracking(web-shell): 归档会话搜索/过滤/排序 | 对 #17772 用户痛点的分阶段实施追踪，Web Shell 可用性核心诉求 |

> 值得注意的“噪音”：#14724（CI 失败追踪，792 条评论）为机器人长期追踪帖，信息密度低；#20975（v0.30.4 发布失败）已关闭。

## 4. 重要 PR 进展

| # | PR | 内容 |
|---|---|---|
| 1 | [#20862](https://github.com/QwenLM/qwen-code/pull/20862) feat(web-shell): 空闲会话中的 PR 修复建议 | 检测关联开放 PR 的冲突/失败检查/评审请求，主动提供后续操作；后续修复见 [#20961](https://github.com/QwenLM/qwen-code/pull/20961) |
| 2 | [#20848](https://github.com/QwenLM/qwen-code/pull/20848) feat(hooks): PostToolUse hook 可替换模型可见的工具输出 | 支持 `updatedToolOutput.llmContent`，可对工具输出做脱敏/裁剪——扩展性大更新 |
| 3 | [#20863](https://github.com/QwenLM/qwen-code/pull/20863) perf(managed-agent): 裁剪 Hosted dispatch 路径的连接池往返 | 削减控制平面等待 Harness 回复期间的两处重复数据库读取 |
| 4 | [#20842](https://github.com/QwenLM/qwen-code/pull/20842) fix: 限定 Hosted seal 等待恢复镜像发布的时长 | 修复 seal 前等待发布回复可耗尽 30s 超时的问题（对应 #20835，已关闭） |
| 5 | [#20861](https://github.com/QwenLM/qwen-code/pull/20861) fix(core): 上下文溢出重试时钳制输出上限 | 重试针对实际发送的 prompt 正确计算输出预算，上下文管理修复 |
| 6 | [#20845](https://github.com/QwenLM/qwen-code/pull/20845) feat(web-shell): 活跃 turn 中拖拽重排队列消息 | 消息及附件整体拖拽重排，UX 细节打磨 |
| 7 | [#20865](https://github.com/QwenLM/qwen-code/pull/20865) feat(web-shell): 改进独立嵌入方的 Embedder API | 附件、能力、draft scope、composer 控制共 5 个向后兼容扩展点 |
| 8 | [#20839](https://github.com/QwenLM/qwen-code/pull/20839) fix(cli): 队列/提醒缺少来源时省略 submitted_prompt | 终止伪造 prompt provenance（关联 E2E 失败 #20912） |
| 9 | [#20846](https://github.com/QwenLM/qwen-code/pull/20846) refactor(settings): 设置加载器环迁移至独立包 | 9 个相互引用的设置层模块整体迁移，服务化拆分持续推进 |
| 10 | [#20882](https://github.com/QwenLM/qwen-code/pull/20882) ci(desktop): 更新 CentOS Stream 10 root digest | 三处 digest-pinned 镜像引用轮换，修复 Desktop Checks（关联 #16860） |

## 5. 功能需求趋势

1. **Managed Agent / Hosted 服务端性能**（最热）：#20215（削减 Java↔Harness 固定 SQL 开销，已关闭）、#20676（单事务持久化，已关闭）、#20962（锁压测）——doudouOUC 持续输出测量先行的性能提案，且多数快速落地
2. **Web Shell 体验**：PR 详情/合并操作（本次发布主打）、归档会话管理（#17772/#18302）、PR 修复建议（#20862）、embedder API（#20865）
3. **架构模块化**：`qwen serve` 独立包（#19476）、settings 层迁移（#20846）、session-commit registry 清理（#16782）
4. **上下文与内存管理**：自托管 context 不可变性（#14215）、auto-memory 目录裁剪 playbook（#16184）、one-shot headless 启动延迟与内存基线（#12405）
5. **CI/发布工程与安全**：ECS runner 迁移（#10038）、凭证隔离（#20564）、容器泄漏清理（#18603）

## 6. 开发者关注点

- **CI 稳定性是最大痛点**：50 条 Issue 中约 1/3 是 CI 失败追踪（Qwen Code CI、SDK Java、E2E、Desktop Checks、tui-parity 轮番失败），且"Provisional"报告与真实失败混杂，判定成本高——建议关注 flake 降噪与 runner 基础设施治理
- **发布链路可靠性**：v0.30.4 发布失败（#20975）后次日即出 v0.30.5，发布流水线的凭证隔离（#20564）与 runner 迁移（#10038）紧迫性上升
- **Web Shell 的细节债务在快速偿还**：大量 UI bug（#14918 错误提示位置、#17570 reasoning effort 串会话、#15140 子代理轨迹未嵌套）近期密集关闭，产品成熟度明显提升
- **测试迁移趋势**：多个 PR 将 ACP 遗留 loop 测试迁往共享 agent loop（#20859、#20840），是降低长期维护成本的明确工程方向

---
*数据来源：GitHub QwenLM/qwen-code · 统计窗口：过去 24 小时*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*