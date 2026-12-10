# AI CLI 工具社区动态日报 2026-12-10

> 生成时间: 2026-12-10 08:48 UTC | 覆盖工具: 7 个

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

**报告日期：2026-12-10 | 数据来源：各项目 GitHub 公开动态**

---

## 一、生态全景

当前 AI CLI 工具已进入**功能深化与可靠性攻坚并行**的阶段：头部工具（Claude Code、Codex、Gemini CLI）基本完成基础能力建设，竞争焦点转向 Subagent/远程会话等复杂工作流的可靠性；**MCP 生态连接与 OAuth 令牌生命周期**成为所有工具共同的基础设施难题；权限与沙箱安全在各家均暴露出执行链路层面的缺陷（而非单纯配置问题）；同时分化明显——服务端容量的稳定性问题（Codex）与客户端工程治理问题（Qwen Code CI）分别代表着“云依赖”与“自建可控”两条路线的代价。

---

## 二、各工具活跃度对比

| 工具 | 今日 Issue 热点数 | PR 更新数 | Release | 今日核心事件 |
|---|---|---|---|---|
| **Claude Code** | 10（含 3 条今日新报） | 4 | v2.1.341 | customHeadersHelper 落地；Issue 区出现 PowerShell 恶意脚本社工攻击 |
| **OpenAI Codex** | 10+（容量类占 1/3+） | ~20 | 7 个 alpha（0.177.0 系列） | 单日 20 PR 密集合入；容量错误跨平台刷屏 |
| **Gemini CLI** | 10 | 10 | v0.75.0-nightly | 安全审计收尾（SSRF/OAuth/授权绑定多项 PR 关闭） |
| **GitHub Copilot CLI** | 10 | 1 | 2（v1.0.125-0/1） | `sessions list` 非交互命令、沙盒按 OS 分规则 |
| **Kimi Code CLI** | 0 | 0 | 无 | 过去 24 小时无活动 |
| **OpenCode** | 10 | 10+ | 2（v2.5.1 + native 0.1.0-preview.5） | Rust 原生终端客户端预览；权限重载窗口期安全修复 |
| **Qwen Code** | 10 | 10+ | v0.29.8 + SDK 0.1.49 | 拆包治理进入执行期；性能提案系列高技术含量 |

**观察**：Codex PR 合入节奏最快（约 20 条/日），但 Issue 侧负面信号最强；Gemini CLI 与 OpenCode 呈现健康的“Issue 驱动 PR 闭环”；Copilot CLI 发布节奏稳定但社区互动量级最小；Kimi Code CLI 静默，社区活跃度显著落后。

---

## 三、共同关注的功能方向

### 1. MCP 生态健壮性（全工具共同痛点）
- **OAuth 凭据生命周期**：Codex（#5651 每日重复登录 5+ 次）、Copilot CLI（#5651/#5636 静默刷新）、OpenCode（#69605 scope 导致 400，每 52 分钟断连）三家同时出问题；Gemini CLI 今日集中关闭 OAuth token 绑定服务器 URL 等安全 PR，是唯一系统性解决的。
- **MCP 进程/连接管理**：Codex（stdio 子进程残留 PR #66779）、Claude Code（Windows 本地 MCP 无法连接 #116047）、Gemini CLI（工具数 >128 报 400）。

### 2. 权限与安全执行正确性
- 权限规则被绕过或语义错误：Claude Code（auto 模式绕过 permissions.allow，#115744）、OpenCode（配置重载后 deny 短暂失效 #69119、Plan 模式越权执行 #53955）、Codex（Browser Use 误拦已放行页面 #35549）。
- 共同趋势：权限检查正从“二值允许/拒绝”走向语义化（Qwen Code #12055 拒绝理由回传模型、Codex PR #66818 宿主禁用预批准）。

### 3. 远程/长会话生命周期管理
- Claude Code（Remote Control 掉线、静默更新丢会话，4+ 个交叉 Issue）、Copilot CLI（lock 文件阻塞恢复 #4805）、Codex（线程切换丢视图）、Gemini CLI（/fork 非破坏性分支）。

### 4. Windows 平台体验（持续短板）
- Claude Code（内核池泄漏 #91265、拼写检查不可关）、Codex（间歇卡顿 #63779）、OpenCode（git.exe 每秒闪黑窗 #52266）、Copilot CLI（沙盒 DLL 重定位 #5718）。

### 5. 本地化 / 国际化
- Claude Code（中文 IME 失效 #105839）、OpenCode（TUI i18n 硬编码英文 #37216、中文 Markdown 渲染）、Copilot CLI（多语言拼写词典）。

---

## 四、差异化定位分析

| 维度 | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Qwen Code |
|---|---|---|---|---|---|---|
| **功能侧重** | Remote Control / 桌面-移动协同、插件生态 | 云端 TUI、app-server 宿主协议、企业托管 | Subagent 工作流、AST 上下文效率、安全加固 | 沙盒策略、语音/多模态、ACP 嵌入式集成 | 桌面端体验、Rust 原生客户端、本地模型 | 架构治理（1.0 拆包）、Hosted Harness 吞吐 |
| **目标用户** | 重度 Pro 用户、远程工作流 | ChatGPT 订阅全档用户、企业 | 技术型开发者、安全敏感场景 | GitHub/企业 Entra 生态用户 | 多客户端/本地模型用户、国际化用户 | 自托管/可控优先的开发者 |
| **技术路线** | 模型行为治理（提示词级约束，PR #26056） | 协议契约化（ToolPolicy、UI 渲染版本化） | 事件驱动 + 安全审查驱动 | 发布节奏稳定的渐进演进 | 多语言重构（Rust/TS 并行） | 深度拆包 + 实测数据驱动的性能工程 |

**关键差异**：Codex 的风险集中在**服务端容量与信任透明度**（付费用户连续 24h+ 不可用、#64320 计费争议），而其他工具的问题主要是客户端工程缺陷——前者对订阅决策的影响更直接。Gemini CLI 是唯一今日完成成体系安全审计闭环（SSRF/重放/授权绑定）的项目，供应链与凭证安全方向领先。

---

## 五、社区热度与成熟度

- **高热度 + 快速迭代**：Codex（PR 量最大、alpha 日发 7 版，但 Issue 负面占比最高）、Gemini CLI（43 条 PR 更新，workstream 式系统推进）。
- **高热度 + 成熟稳定期**：Claude Code（Issue 互动量级最高，#34229 达 746 评论/819 👍，但老 Issue 积压明显、PR 响应放缓至 4 条）。
- **中等热度 + 精细打磨**：OpenCode（Issue→PR 当日闭环效率高，如 #69605 修复 PR #69608 当天提交）。
- **稳定但低互动**：Copilot CLI（发布节奏规律，但社区讨论规模最小，多数 Issue 个位数评论）。
- **工程攻坚期**：Qwen Code（CI 治理已成专项，#14724 累计 611 条评论）。
- **观望期**：Kimi Code CLI（无活动，生态活跃度存在明显差距）。

---

## 六、值得关注的趋势信号

1. **“假成功”是新型信任危机**：Gemini CLI Subagent 误报 GOAL 成功（#22323，P1）与 Qwen Code headless 静默截断退出码 0（#15328）本质相同——**agent 声称完成但实际失败**，比功能缺失更伤信任。开发者应在关键工作流引入结果独立校验，而非信任 agent 自述。

2. **MCP OAuth 已成系统性行业短板**：四个工具同日暴露令牌刷新/绑定缺陷。若依赖远程 MCP 服务器，建议评估各工具的凭证持久化机制，或优先走本地 stdio MCP。

3. **权限模型正在语义化升级**：从二值 allow/deny 走向“拒绝附理由回传模型”（Qwen）、“宿主强制审批”（Codex）、“绑定具体工具定义”（Gemini）。自建 agent 框架的团队应预留权限语义通道。

4. **远程/无人值守场景仍不可信赖**：Claude Code Remote Control 的会话保持缺陷与 OpenCode pair 隧道故障表明，多 Issue 交叉指向同一根因（会话生命周期 × 自动更新/网络中断）。**暂缓生产环境依赖无人值守远程 agent**。

5. **供应链社工攻击首次在 Issue 区成规模出现**（Claude Code 恶意 PowerShell 评论）。任何评论区“一键修复脚本”均不应执行；自维护开源项目应考虑部署类似的自动隐藏 workflow。

6. **透明度成为付费用户的次级诉求**：Codex 容量错误刷屏 + 计费透明度质疑（#64320）说明，在能力趋同后，**状态页透明度、限额可观测性**（如 Codex TUI 花费预警 PR #66772）将成为差异化竞争点。

7. **上下文效率进入工程化深水区**：Gemini CLI AST 感知读取（EPIC #22745）与 Codex 工具输出负载裁剪（PR #66770）指向同一方向——**上下文 token 预算管理**正从提示词技巧演变为可测量的系统工程。

---

**一句话总结**：头部工具的能力差异正在收敛，下一轮竞争的分水岭是**可靠性（会话生命周期、权限正确性）、可信度（结果真实性、计费透明）与上下文效率**——开发者选型时，建议优先考察目标工作流在这些维度的实测表现，而非功能清单长度。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
（数据截止 2026-12-10，来源：github.com/anthropics/skills）

---

## 一、热门 Skills 排行（按 PR 活跃度）

> 注：本批 PR 数据评论数/点赞数均为空，按更新活跃度与关联 Issue 热度排序。

| # | Skill / PR | 功能 | 社区热点 | 状态 |
|---|---|---|---|---|
| 1 | **mcp-builder 修复**（[#1742](https://github.com/anthropics/skills/pull/1742)） | 适配 `mcp>=2.0` 的 `streamable_http_client` 重命名及自定义 header 传递 | MCP 协议升级导致的兼容性断裂，是连接层最痛的问题之一（关联 #1668） | OPEN |
| 2 | **skill-creator 触发评估修复**（[#1298](https://github.com/anthropics/skills/pull/1298)） | 隔离 trigger evals、修复 Windows `select()` 失败 | 直击社区最热 bug：**skill 触发率恒为 0%**（Issue [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)，均为高评论 Issue） | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor**（[#1245](https://github.com/anthropics/skills/pull/1245)） | 将产品/技术 Spec 拆解为 Notion 任务与验收标准；量化简历审计 | 10 月仍有更新，体现「Spec → 工作流落地」方向需求 | OPEN（长期） |
| 4 | **webapp-testing 安全加固**（[#1980](https://github.com/anthropics/skills/pull/1980)） | 移除 `shell=True`，消除命令注入风险（CWE-78） | 契合社区对 Skills 安全边界的持续担忧 | OPEN |
| 5 | **docx 修订验证修复**（[#1792](https://github.com/anthropics/skills/pull/1792)） | LibreOffice 超时不再误报成功，并验证修订标记已清除 | 文档 Skills 的「静默失败」问题被多次提出 | OPEN |
| 6 | **md2video-audio**（[#1703](https://github.com/anthropics/skills/pull/1703)） | Markdown 一键转 MP4 视频 + 拟人配音（零成本） | 创意内容生成方向，社区关注度较高 | OPEN |
| 7 | **pyxel 复古游戏开发**（[#525](https://github.com/anthropics/skills/pull/525)） | Python 复古游戏创建/调试/无头验证 | 存活 8 个月仍活跃（11 月更新），展示长尾 Skill 的韧性 | OPEN |
| 8 | **delivery-verification 质量门禁**（[#1423](https://github.com/anthropics/skills/pull/1423)） | 会话末端质量门禁 + 双向 JSONL 审计日志 | 与作者另一提案 [#1385](https://github.com/anthropics/skills/issues/1385)（三阶段推理质量管线，8 评论）形成「AI 输出治理」热点 | OPEN |

---

## 二、社区需求趋势（来自 Issues）

1. **安全与信任边界**（最高优先级）：社区 skill 伪装 `anthropic/` 官方命名空间进行分发，引发信任滥用担忧（[#492](https://github.com/anthropics/skills/issues/492)，46 条评论居首）；另有 eval-viewer XSS（[#1394](https://github.com/anthropics/skills/issues/1394)）。社区强烈要求官方签名/命名空间治理。
2. **Skill 触发可靠性**：`claude -p` 下 skill 触发率 0%（[#556](https://github.com/anthropics/skills/issues/556)）、并行 worker 误判触发率（[#1352](https://github.com/anthropics/skills/issues/1352)）——评估工具链的可信度是 skill 作者的核心痛点。
3. **组织级共享与分发**：要求 Claude.ai 支持组织内 skill 库、直接分享链接，替代手动传 .skill 文件（[#228](https://github.com/anthropics/skills/issues/228)，17 评论）。
4. **上下文效率**：`claude-api` skill 单次注入 ~156k token 打爆上下文窗口（[#1487](https://github.com/anthropics/skills/issues/1487)）；skill-creator 冗长文档风格被批评浪费 token（[#202](https://github.com/anthropics/skills/issues/202)）。
5. **AI 输出治理 / Agent 记忆**：质量门禁管线（[#1385](https://github.com/anthropics/skills/issues/1385)）、compact-memory 符号化压缩 agent 状态（[#1329](https://github.com/anthropics/skills/issues/1329)）——长会话与质量控制是新兴方向。
6. **跨平台稳定性**：Windows 兼容性问题集中爆发（xlsx 的 `AF_UNIX` 崩溃 [#1120](https://github.com/anthropics/skills/issues/1120)、trigger eval 的 `select()` 失败）。

---

## 三、高潜力待合并 Skills（活跃且未合并）

- **#1742 mcp-builder 兼容修复** — MCP v2 适配，属关键基础设施修复，合并概率高（[链接](https://github.com/anthropics/skills/pull/1742)）
- **#1298 skill-creator eval 修复** — 直接响应两大高热 Issue（#556 / #1352），社区刚需（[链接](https://github.com/anthropics/skills/pull/1298)）
- **#1980 webapp-testing 安全修复** — CWE-78 命令注入，安全类修复通常优先处理（[链接](https://github.com/anthropics/skills/pull/1980)）
- **#1997 skill-creator YAML 解析修复** — 修复 frontmatter 标量解析破坏元数据的问题（[链接](https://github.com/anthropics/skills/pull/1997)）
- **#1423 delivery-verification** — 12 月仍有更新，与作者的治理提案系列呼应（[链接](https://github.com/anthropics/skills/pull/1423)）
- **#2108 文档快照状态澄清** — 明确 document skills 与 Claude Code 同步关系，低风险易合并（[链接](https://github.com/anthropics/skills/pull/2108)）

---

## 四、生态洞察（一句话）

**社区最集中的诉求是「可信与可靠」**：即通过官方命名空间治理和 Skill 签名解决安全信任边界，同时修复 skill-creator 评估工具链的触发率失真问题，让 Skill 的触发、评估、分发全链路变得可验证、可信任。

---

# Claude Code 社区动态日报（2026-12-10）

## 一、今日速览

Claude Code 发布 **v2.1.341**，新增 `customHeadersHelper` 设置支持网关短时效令牌注入，并修复了顶层 `"defaultMode": "default"` 配置下会话仍以 auto 模式启动的问题。社区方面，Remote Control 体验成为焦点——Desktop 静默自动更新会话掉线、Android 状态指示点回归性丢失等问题集中爆发。安全层面值得注意：自 12 月 7 日起出现恶意新账号在 Issue 区散布含 PowerShell 下载命令的“修复脚本”，官方 PR 已着手自动隐藏此类恶意评论。

---

## 二、版本发布

### v2.1.341
- **新增 `customHeadersHelper`**：可通过命令为模型请求动态注入 HTTP headers，适配需要短时效 token 的网关场景。此项正是社区需求 #97949 的落地（该 Issue 今日已关闭）。
- **修复**：`"defaultMode": "default"` 写在 managed/user settings 顶层时，会话不再错误地以 auto 模式启动。

---

## 三、社区热点 Issues

**1. #34229 [BUG] 手机验证问题**（评论 746 | 👍 819）
- 长期高热的老 Issue，被标记为 invalid 但持续发酵，反映大量用户在注册/验证环节受阻，是社区信任度的长期痛点。
- 链接：https://github.com/anthropics/claude-code/issues/34229

**2. #95364 Desktop 静默自动更新导致 Remote Control 会话全部丢失**（评论 38 | 👍 38）
- macOS 上 app 在用户离开时自动重启，丢弃所有 Remote Control 会话，对远程使用 claude.ai/code 的日常用户是严重可用性故障。
- 链接：https://github.com/anthropics/claude-code/issues/95364

**3. #43454 apply-seccomp 在 Linux 上失败，无法写入 /proc/self/setgroups**（评论 33 | 👍 60）
- 带 has repro / regression / reproduced 标签的 Linux 沙箱回归问题，60 个 👍 表明影响面广，沙箱功能在 Linux 上可用性受损。
- 链接：https://github.com/anthropics/claude-code/issues/43454

**4. #58693 Windows 拼写检查无法关闭，输入文本难以阅读**（评论 34 | 👍 24）
- Desktop Windows 端长期体验问题，配套需求 #88502（多语言拼写词典）也持续活跃，国际化用户群体诉求明确。
- 链接：https://github.com/anthropics/claude-code/issues/58693

**5. #14920 支持禁用单个 Plugin Skill**（评论 20 | 👍 105）
- 一年前的增强请求，105 个 👍 位居需求前列，插件技能粒度控制仍是插件生态的核心短板。
- 链接：https://github.com/anthropics/claude-code/issues/14920

**6. #91265 Cowork VM 造成 Windows 内核池泄漏（Toke/File/SeAt），导致系统级 UI 劣化**（评论 13）
- 严重系统级性能问题：64GB/24 核高配机器也会出现全局 UI 卡顿，指向内核句柄泄漏，对重度用户影响显著。
- 链接：https://github.com/anthropics/claude-code/issues/91265

**7. #102534 Remote Control 空闲即断连，须从 Mac 端发消息才能恢复**（评论 8）
- 与 #95364 相互印证：Remote Control 的会话保持机制存在系统性设计缺陷，是多 Issue 交叉的独立根因。
- 链接：https://github.com/anthropics/claude-code/issues/102534

**8. #116045 Linux OAuth 登录在 Team 计划禁用 SSO 强制的情况下仍强制走 SSO**（评论 3）
- 今日新报，认证流程对企业 Team 用户造成直接阻断，值得团队管理员关注。
- 链接：https://github.com/anthropics/claude-code/issues/116045

**9. #116047 Desktop (Windows) 无法连接本地 MCP 服务器 + "+" 菜单丢失 "Add folder"**（评论 3）
- 今日新报，MCP 本地连接中断对工具链依赖者属于阻塞性问题。
- 链接：https://github.com/anthropics/claude-code/issues/116047

**10. #115744 Auto 模式分类器绕过 permissions.allow 精确规则拒绝了 MCP 工具调用**（评论 1）
- 权限体系正确性 Bug：6 次相同调用 5 次放行 1 次被拒，暴露权限规则与 auto 分类器之间的解析顺序缺陷，涉及安全性设计。
- 链接：https://github.com/anthropics/claude-code/issues/115744

---

## 四、重要 PR 进展

本周期 PR 数量较少（仅 4 条），均值得留意：

**1. #115627 新增自动隐藏恶意软件评论的 workflow**
- 针对 12 月 7 日起新账号在 Bug 报告下回复“运行此 PowerShell 命令即可修复”（实为下载执行隐藏脚本）的社工攻击，对非贡献者/维护者的此类评论自动隐藏。**提醒社区：不要执行 Issue 评论中的未知 PowerShell 命令。**
- 链接：https://github.com/anthropics/claude-code/pull/115627

**2. #116004 加严 gh.sh 脚本的 flag 值校验**
- 拒绝以 `-` 开头的参数值、拒绝缺值 flag、规范 `--comments` 数值类型，提升内部脚本健壮性。
- 链接：https://github.com/anthropics/claude-code/pull/116004

**3. #26056 修复 code-review 插件未加 `--comment` 也向 GitHub 发帖的问题**（已关闭）
- 通过顶层行为规则、条件门控步骤 8-9 及 Notes 中 NEVER-post 提示，强化模型在终端输出处可靠停止，是治理模型行为越界的典型案例（对应 #16606）。
- 链接：https://github.com/anthropics/claude-code/pull/26056

**4. #82981 库存自动化相关 PR**（已关闭，非核心，仅存档记录）
- 链接：https://github.com/anthropics/claude-code/pull/82981

---

## 五、功能需求趋势

1. **Remote Control 稳定性**（最集中）：Desktop 静默更新掉会话（#95364）、空闲断连（#102534）、Android 状态点丢失（#114109、#116042，回归两次）、sdk-cli 中 Artifact 工具不可用（#93796）——远程场景已成主力工作流，但其会话生命周期管理明显滞后。
2. **Desktop 项目/工作区模型重构**：每文件夹单任务、最多 6 个文件夹限制引发强烈不满（#115290）；嵌套会话视图（#112765）、非 Git 仓库误提 worktree（#114141）等新 UI 阵痛集中出现。
3. **权限与安全精细化**：插件技能单独禁用（#14920，👍105）、auto 模式下 permissions.allow 语义正确性（#115744）、customHeadersHelper 动态认证（#97949，本版已实现）。
4. **多语言/本地化体验**：Windows 拼写检查开关与多语言词典（#58693、#88502）、中文 IME 间歇失效（#105839）。
5. **CI/PR 集成增强**：PR 监控“检查通过时唤醒会话”的一次性触发（#115965），社区希望成功状态也能自动化推进。

---

## 六、开发者关注点

- **Remote Control 是最大痛点集群**：多条高互动 Issue 指向同一根因——会话保持与自动更新的冲突。依赖远程控制的开发者建议暂缓依赖其无人值守场景。
- **企业认证路径受阻**：Linux OAuth 强制 SSO（#116045）与本地 MCP 连接失败（#116047）对 Team 计划用户构成双重阻断，建议升级前确认认证环境。
- **Windows 系统资源健康**：Cowork 内核池泄漏（#91265）叠加拼写检查不可关闭（#58693），Windows 重度用户体验持续受损。
- **安全警讯**：Issue 区出现伪装成“官方修复”的 PowerShell 恶意脚本评论，在官方防护 workflow 上线前，请勿执行任何评论区命令。
- **正面信号**：`customHeadersHelper`（v2.1.341）展示了 Issue → 交付的快速闭环（#97949 从提出到落地约 2.5 个月），网关/自托管用户可开始评估迁移。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-10 | 数据来源：github.com/openai/codex**

---

## 一、今日速览

今天 Codex 团队发布节奏密集，一天内合入了约 20 个功能与修复 PR，覆盖 TUI 体验、MCP 稳定性、app-server 协议扩展等方向，同时放出了 7 个 alpha 版本（0.177.0 系列）。社区侧最大痛点依然是 **"Selected model is at capacity" 容量错误**——过去 24 小时内更新的 Issues 中超过三分之一与此相关，横跨 Plus / Pro / Business 订阅与桌面端 / CLI / IDE 扩展全平台。

---

## 二、版本发布

过去 24 小时发布 7 个 alpha 版本，迭代速度非常快：

| 版本 | 说明 |
|---|---|
| rust-v0.177.0-alpha.6 | 最新 alpha |
| rust-v0.177.0-alpha.5 / alpha.4 / alpha.3 | 0.177.0 系列连续推进 |
| rust-v0.177.0-alpha.2.1 / alpha.2 | 含热修复补丁 |
| rust-v0.176.0-alpha.10.1 | 0.176.0 分支补丁 |

从 PR 内容推断，0.177.0 系列主要包含：Cloud TUI 技能引用支持、Windows 守护进程 PID 文件修复、MCP 进程清理、上下文 token 估算优化等（各版本均无详细 changelog，具体以 tag 对比为准）。

---

## 三、社区热点 Issues（Top 10）

1. **#35549** [bug/safety-check] Chrome Browser Use 拦截了用户明确放行的微信视频号管理页 — 安全检查策略过于激进，26 条评论持续发酵，是 Browser Use 误伤问题的典型案例。[链接](https://github.com/openai/codex/issues/35549)

2. **#62732** [bug/CLI/config] 本地文件链接在侧边栏查看器打开而非系统默认应用，`file_opener` 配置不生效 — **44 👍，今日获赞最高**，CLI 用户对配置项形同虚设的不满集中爆发。[链接](https://github.com/openai/codex/issues/62732)

3. **#54520** [bug/browser] macOS Chat 模式下 `Browser.list_tabs` 报 "requires the originating browser context" — 24 条评论，浏览器上下文隔离问题长期未解。[链接](https://github.com/openai/codex/issues/54520)

4. **#65894** [bug/rate-limits] "Selected model is at capacity" — 14 条评论，Plus 用户持续多日无法正常使用。[链接](https://github.com/openai/codex/issues/65894)

5. **#66017** [bug/auth] Codex 连续 24+ 小时所有模型均返回容量错误，macOS 端几乎不可用 — 12/5 开始的故障仍在持续。[链接](https://github.com/openai/codex/issues/66017)

6. **#63779** [bug/Windows] 桌面端推理过程中间歇性卡顿、频繁重连并报容量错误 — 18 条评论，Windows 平台体验问题的代表。[链接](https://github.com/openai/codex/issues/63779)

7. **#66199** [bug/Windows] Pro $200 账户下 GPT-6.2 Sol Ultrafast 频繁被拒后降级回退，导致过载 — 涉及 service_tier 请求逻辑，疑似回退风暴。[链接](https://github.com/openai/codex/issues/66199)

8. **#64320** [bug/model-behavior] 用户指控未披露的账户限流、疑似静默模型替换与计费争议，支持响应消极 — 涉及透明度与信任的敏感问题。[链接](https://github.com/openai/codex/issues/64320)

9. **#16415** [enhancement] 请求桌面端提供“始终全部展开”的线程检查模式 — 27 👍 的长青需求，用户希望实时监督 agent 行为。[链接](https://github.com/openai/codex/issues/16415)

10. **#65922 / #65693 等** 容量错误已蔓延至 macOS、Codex Web 与 ChatGPT Pro 订阅（cloud 环境也不可用），跨平台集中爆发。[链接](https://github.com/openai/codex/issues/65922) | [链接](https://github.com/openai/codex/issues/65693)

**观察**：今日 Issue 热点几乎被容量错误刷屏，Windows 用户占比显著偏高，且 Plus / Pro / Business 各档订阅均有受影响报告，说明这更可能是服务端容量问题而非账户配额问题。

---

## 四、重要 PR 进展（Top 10）

1. **#66826** Cloud TUI 线程支持已上传技能（skill）引用 — 用户可在 TUI 中选择已上传到 ChatGPT 账户的技能。[链接](https://github.com/openai/codex/pull/66826)

2. **#66818** 允许宿主禁用 app 工具预批准 — 安全控制粒度增强，宿主可强制 app 工具走正常审批流程。[链接](https://github.com/openai/codex/pull/66818)

3. **#66812** app-server 回合元数据中暴露 MCP 工具调用 — 客户端可展示 MCP 工具读写的外部资源与应归功的 provider。[链接](https://github.com/openai/codex/pull/66812)

4. **#66798** 线程恢复时暴露 item revisions 以支持缓存复用 — 解决 resume 后分页数据失效判断问题，减少重复拉取。[链接](https://github.com/openai/codex/pull/66798)

5. **#66793** 修复 Windows 守护进程启动时 PID 文件发布失败 — 私有状态目录拒绝替换预留空文件的问题。[链接](https://github.com/openai/codex/pull/66793)

6. **#66784** Windows 沙箱设置遵循配置的读根目录 — 全盘读取策略下沙箱账户此前可能无法访问显式配置的路径，安全修复。[链接](https://github.com/openai/codex/pull/66784)

7. **#66779** Unix 上清理本地 stdio MCP 子进程 — 修复 `codex exec` 等短命令退出后 MCP 后代进程残留问题。[链接](https://github.com/openai/codex/pull/66779)

8. **#66772** TUI 中针对月度 provider 花费限额进行预警 — 预算透明度改进，无需手动查 `/status`。[链接](https://github.com/openai/codex/pull/66772)

9. **#66773** 为 UI 扩展引入 TUI 渲染契约版本化 — 自定义 statusline 可按客户端支持的特性降级，解决整包拒绝问题。[链接](https://github.com/openai/codex/pull/66773)

10. **#66789** 切换线程时保留 subagent 与 side-chat 视图 — 修复实时输出丢失的 TUI 体验问题。[链接](https://github.com/openai/codex/pull/66789)

**其他值得留意**：#66775（音频 token 估算优化）、#66770（解析模型上下文时裁剪工具输出负载）、#66792（Agents Overview 搜索复用首批历史数据）、#66774（自定义 MCP 状态栏转正）。

---

## 五、功能需求趋势

- **服务稳定性与容量**（绝对主导）：容量错误、SSE 失败、重连问题占今日 Issue 的最大份额，社区强烈要求透明的容量状态与排队机制。
- **Windows 平台体验**：大量 `windows-os` 标签 Issue，涉及连接、性能、沙箱（对应 PR #66793 / #66784 表明团队正在针对性投入）。
- **浏览器集成（Browser Use）**：安全检查误拦、浏览器上下文隔离两起高热度长期 Issue。
- **TUI 可观测性**：线程展开模式、关键路径采样耗时分解（PR #66771）、花费限额预警——用户对“看懂 agent 在做什么、花多少”的需求上升。
- **协议与扩展生态**：MCP 元数据暴露、UI 扩展版本化、技能（skills）引用，表明 app-server 正在向更完善的宿主-客户端契约演进。

---

## 六、开发者关注点（痛点总结）

1. **可用性焦虑**：付费用户（含 Pro $200）连续多天无法使用，叠加“换模型也无效”，正在侵蚀订阅信任；#64320 更将矛头指向限流与计费透明度。
2. **配置项不生效**：`file_opener`（#62732）等设置形同虚设，CLI 用户对配置可预期性要求提高。
3. **安全审批与效率的平衡**：Browser Use 误拦已放行页面（#35549）与预批准开关（PR #66818）同日出现，反映团队正在收紧/细化权限模型，社区需关注行为变化。
4. **长会话体验**：归档会话无法删除（#57777）、线程切换丢视图、上下文估算不准等，长时 agent 会话的健壮性是持续痛点。
5. **企业/托管集成**：app-server 的 ToolPolicy 契约（#52780）与托管网关限额读取（PR #66783）显示企业场景需求在增长。

---

*本日报基于过去 24 小时 GitHub 公开数据自动汇总，容量类错误建议同时关注 OpenAI 官方 status 页面。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-10

## 1. 今日速览

今日发布 v0.75.0-nightly.20261210 版本，PR 活跃度高（43 条更新），安全类修复密集：多人提交的 MCP 授权绑定、SSRF 防护、OAuth token 绑定等安全 PR 均已关闭，疑似完成一轮安全审查收尾。社区出现一个值得注意的良性安全测试 PR（Google OSS VRP 研究），验证 fork-PR 在 CI 中执行代码的风险。Issue 侧持续聚焦 **Subagent 子代理** 质量：误报成功、挂起、配置不生效等问题集中发酵。

---

## 2. 版本发布

**[v0.75.0-nightly.20261210.g35ffa2f5c](https://github.com/google-gemini/gemini-cli/releases)**

夜间例行构建，主要内容为版本号自动化提升（PR #30695）及 v0.74.0-preview.0 / v0.73 的 changelog 归档。无重大功能变化。

---

## 3. 社区热点 Issues

| # | Issue | 亮点 |
|---|---|---|
| 1 | [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) Subagent 达到 MAX_TURNS 后误报 GOAL 成功 | **P1**。子代理中断被伪装成“成功”，会误导上层 agent 的决策链路，属正确性问题而非单纯体验问题。14 条评论热度最高，标记 need-retesting。 |
| 2 | [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) Generalist agent 永久挂起 | **P1**。简单操作（建文件夹）挂起 1 小时以上，禁用 subagent 即恢复——8 👍，是今日用户共鸣最强的问题。 |
| 3 | [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) 零依赖 OS 沙箱 + 后执行意图路由 | 9 评论。利用 Gemini 3 的原生 bash 能力同时不牺牲安全性的架构提案，方向性讨论价值高。 |
| 4 | [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) AST 感知文件读取/搜索/映射评估 | **EPIC**。用 AST 工具精确读取方法边界、降低 token 噪音，是上下文效率的核心探索，关联 #22746、#22747。 |
| 5 | [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) 模型不主动使用 skills 和 subagent | 有 gradle/git skill 却不触发，反映 agent 自主调度能力是普遍痛点。 |
| 6 | [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) Browser Agent 无视 settings.json 覆盖 | AgentRegistry 正确合并配置但运行时忽略，配置链路断裂问题。 |
| 7 | [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) 工具数 >128 触发 400 错误 | 工具过多时 API 直接报错，暴露工具裁剪/作用域管理缺陷。 |
| 8 | [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) 模型随机位置生成临时脚本 | 工作区卫生问题，清理成本高，影响可交付性。 |
| 9 | [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) Browser subagent 在 Wayland 下失败 | Linux 桌面兼容性代表问题。 |
| 10 | [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) symlink 的 agent 定义文件不被识别 | dotfiles 管理用户的典型痛点，**今日已有对应修复 PR #30722**。 |

---

## 4. 重要 PR 进展

| # | PR | 内容 |
|---|---|---|
| 1 | [#30724](https://github.com/google-gemini/gemini-cli/pull/30724) 🔒 已关闭 | **安全测试 PoC**：验证未批准的 fork-PR 代码是否能在带 GEMINI_API_KEY 的 CI 中执行（OSS VRP 供应链研究）。虽为良性测试，但暴露 CI 供应链风险面。 |
| 2 | [#30477](https://github.com/google-gemini/gemini-cli/pull/30477) 已关闭 | **修复 web-fetch SSRF**：URL 重定向可绕过私网 IP 检查访问内网资源，现对每跳重定向做校验。 |
| 3 | [#30478](https://github.com/google-gemini/gemini-cli/pull/30478) 已关闭 | **MCP 工具授权绑定定义**：`ProceedAlways` 仅按名称记忆，工具重注册后旧授权被冒用，现绑定到具体工具定义。 |
| 4 | [#30475](https://github.com/google-gemini/gemini-cli/pull/30475) 已关闭 | **MCP OAuth token 绑定服务器 URL**：服务器 URL 被改指后旧 token 不再静默重放，改为要求重新认证。 |
| 5 | [#30722](https://github.com/google-gemini/gemini-cli/issues/30722) 开放 | 修复 symlink agent 文件识别（对应 #20079），含信任发现逻辑同步更新。 |
| 6 | [#30723](https://github.com/google-gemini/gemini-cli/pull/30723) 开放 | Windows cmd.exe 打开编辑器时路径含空格被拆分导致打开错误文件，统一加引号修复。 |
| 7 | [#30464](https://github.com/google-gemini/gemini-cli/pull/30464) 已关闭 | **新增 `/fork` 命令**：非破坏性对话分支 + rewind 中 fork，核心是 ChatRecordingService.forkAsync() API。 |
| 8 | [#30591](https://github.com/google-gemini/gemini-cli/pull/30591) 开放 | **P1**：Gemini 2/3+ 剥离 thoughts 时误删二进制注入的合成 ack turn，导致音视频读取后上下文错乱。 |
| 9 | [#30212](https://github.com/google-gemini/gemini-cli/pull/30212) 开放 | 新增 `tools.callTimeout` 可配置单次工具调用超时，超时后作为可恢复错误让模型换策略，直接针对 agent 挂起类问题。 |
| 10 | [#30671](https://github.com/google-gemini/gemini-cli/pull/30671) 开放 | 清理 `gemini --version` 等快速调用在 `~/.gemini/` 留下的孤儿 tmp 文件堆积。 |

其他值得关注：[#30585](https://github.com/google-gemini/gemini-cli/pull/30585)（/auth signout 未清除 API key，凭证残留）、[#30579](https://github.com/google-gemini/gemini-cli/pull/30579)（损坏的 sandbox.toml 会静默丢弃 readonly 限制，属安全降级问题）。

---

## 5. 功能需求趋势

1. **Subagent 可靠性**（压倒性主线）：错误成功上报（#22323）、挂起（#21409）、自主调用不足（#21968）、配置失效（#22267）、并行协作与共享内存（#18287）、后台化（#22741）、轨迹可视化/评测（#22598、#22601）——团队正在系统性推进 subagent 工作流（workstream-rollup 标签占比极高）。
2. **上下文效率与 AST 工具化**：AST 感知读写搜索（#22745/#22746/#22747）、"Tactful Extraction" 精准读取（#19561，降低 36.6k/turn 的基线 token）、文件化任务追踪替代 WriteToDo（#18836）。
3. **安全与沙箱**：bash 原生能力 + 零依赖沙箱（#19873）、破坏性命令防护（#22672）。
4. **浏览器自动化**：会话接管与锁恢复（#22232）、Wayland 支持（#21983）。
5. **Agent 可观测性**：bugreport 携带 subagent 上下文（#21763）、Agent 自我感知（#21432）。

---

## 6. 开发者关注点

- **可靠性信任危机**：Subagent “假成功” + 挂起是最大痛点——当 agent 声称完成但实际被中断，用户无法信任结果，这比功能缺失更伤。
- **配置一致性**：settings.json 在 Browser Agent 等路径上被忽略、symlink agent 不识别，说明配置加载存在多套不一致的实现。
- **工具规模上限**：MCP 生态扩张下 >128 工具触发 400 错误，工具动态裁剪成为刚需。
- **工作区卫生**：临时脚本乱写（#23571）、tmp 文件堆积（#30671），影响 git 提交和磁盘整洁。
- **安全审计密集**：今日多个安全 PR 关闭（SSRF、授权绑定、OAuth 重放），社区对供应链和凭证安全的关注度明显上升，外部安全研究者（Subhan1794 等人贡献多个修复）参与度高。

**今日一句话**：Subagent 正确性修复与安全加固是当前双主线，`/fork` 等会话管理能力在稳步落地。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-10 | 数据来源：github.com/github/copilot-cli**

---

## 一、今日速览

过去 24 小时内，Copilot CLI 连续发布 **v1.0.125-0 / v1.0.125-1** 两个版本，重点引入 `copilot sessions list` 非交互命令、沙盒多操作系统（Windows/Linux/macOS）规则分离及 Copilot Fusion 交互体验优化。社区侧共 31 条 Issue 更新，**认证/会话恢复类问题持续发酵**（如 #5611、#4805），另有多个新 Issue 集中在 Windows 沙盒兼容性（#5718）和 MCP OAuth 刷新机制（#5651、#5636）上。

---

## 二、版本发布

### v1.0.125-1
- **新增**：`copilot sessions list` 命令，无需打开交互式 CLI 即可列出本地/远程会话，支持 `--json` 输出，便于脚本化集成。

### v1.0.125-0
- **改进**：
  - 切换离开 Copilot Fusion 时，反馈问题以内联形式出现在对话中，不打断输入。
  - `/sandbox policy` 现在分区显示沙盒运行的操作系统、按 OS 配置的文件系统规则，以及与普通规则分离的锁定托管规则。

### v1.0.124（2026-12-09）
- 支持使用**语音听写**回答 Copilot 的自由文本提问。
- 新增 `voice.language` 配置，可指定听写语言，替代自动检测。
- 沙盒文件系统规则可按 Windows/Linux/macOS **分别设置**。

---

## 三、社区热点 Issues

| # | 标题 | 关注点 |
|---|------|--------|
| [#5611](https://github.com/github/copilot-cli/issues/5611) | macOS 上 Microsoft Entra 登录窗口无法键入/粘贴 | 认证链路核心 bug，13 条评论持续发酵，影响企业用户登录 |
| [#4805](https://github.com/github/copilot-cli/issues/4805) | 崩溃后遗留的 `inuse.<pid>.lock` 导致会话不可恢复 | 会话生命周期长期痛点，数据未损但被锁阻塞，与 #3255 同源 |
| [#5571](https://github.com/github/copilot-cli/issues/5571) | GHE.com 登录下更新器报 "credential owner did not provide a token" | 企业云用户自更新被阻断，需手动绕过 |
| [#5354](https://github.com/github/copilot-cli/issues/5354) | ACP 未暴露 Copilot Fusion 及层级配置 | 👍16 表明 ACP 集成生态呼声高，T3 Code 等客户端无法展示 Fusion |
| [#5651](https://github.com/github/copilot-cli/issues/5651) | 远程 MCP 服务器 OAuth 凭据失效，每天需重复登录 5+ 次 | 已标记 triage:needs-human，桌面+CLI 双端受影响 |
| [#4764](https://github.com/github/copilot-cli/issues/4764) | 自动批准模式约 1 小时后失效 | 权限模式稳定性问题，长期存在（自 1.0.83） |
| [#5664](https://github.com/github/copilot-cli/issues/5664) | Opus 5.5 `narration` 块被当作推理隐藏，最终答案丢失 | 模型渲染层 bug，用户收不到命令/步骤列表 |
| [#5718](https://github.com/github/copilot-cli/issues/5718) | Windows 沙盒中 protoc.exe 报 "Illegal System DLL Relocation" | 新报问题，Windows 沙盒对原生工具二进制兼容性存疑 |
| [#5721](https://github.com/github/copilot-cli/issues/5721) | 用户 marketplace 插件 `autoUpdate: true` 在会话启动时不生效 | 插件生态自动化更新机制与文档不符 |
| [#5637](https://github.com/github/copilot-cli/issues/5637) | 支持 OSC 7577 程序恢复协议（已关闭） | 终端重启后恢复会话的新协议支持，方向性功能落地 |

**新收尾动态**：#2411（Shift+Enter 换行）、#4203（OAuth 静默刷新）、#5155（Registry only MCP 策略误杀 repo 配置）等多个长期 Issue 今日关闭，显示认证与 MCP 修复正在批量合入。

---

## 四、重要 PR 进展

今日仅 1 条 PR 更新：

- **[#5000](https://github.com/github/copilot-cli/pull/5000)** 从已发布的 Copilot CLI Release 自动发布 npm tarball
  - 采用 **OIDC 受信发布**（trusted publishing）替代 npm token，npm 发布由 GitHub Release 触发，并提供显式 tag 手动恢复路径。
  - 意义：解决 npm 包更新滞后问题，改善包管理器分发渠道的可靠性，9 月提交至今仍在推进。

---

## 五、功能需求趋势

1. **MCP OAuth 令牌生命周期管理**（#5651、#5636、#4203）：静默 refresh_token 刷新、凭据持久化可读性，是近期最高频的诉求聚类。
2. **会话恢复与健壮性**（#4805、#3255、#5637）：锁文件回收、OSC 7577 等多路并进，社区期待“崩溃无感恢复”。
3. **非交互/SDK 集成**（#5354、#4504、#5592）：ACP/JSON-RPC 接口的配置暴露、配额数据正确性，反映 CLI 被嵌入 IDE/agent 框架的增长。
4. **沙盒策略精细化**：按 OS 分离规则已在 v1.0.124/125 落地，但 #5580、#5718 显示 Windows 沙盒的网络/DLL 兼容仍是短板。
5. **通知与多模态交互**：#5715 请求 agent 级自定义通知；语音听写已上线，交互形态持续扩展。

---

## 六、开发者关注点

- **认证摩擦是企业用户最大痛点**：Entra 登录窗口失焦（#5611）、GHE.com token 缺失（#5571）、WorkIQ OneAuth 2001（#5717），横跨 macOS/Windows 多平台。
- **Windows 沙盒兼容性**集中爆发：DLL 重定位（#5718）、TCP 直连被拒（#5580）、VS Code 信任工作区跳过 MCP 加载（#5712）。
- **长会话/大会话性能**：808 MB events.jsonl 直接打挂 stdio 传输（#5592），macOS 同步 bash 命令假死（#5720），云执行响应缓慢（#5716）。
- **可观测性缺口**：遥测批次失败不重试导致会话事件丢失（#5719），影响排障能力。
- **回答内容丢失类 bug**（#5664、#5722）直接打击用户信任，属高优先级修复方向。

---

*本日报基于 GitHub 公开数据自动汇总，链接可直接跳转对应 Issue/PR。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-10

## 1. 今日速览

OpenCode 桌面端发布 **v2.5.1** 修复版本，重点优化多标签页性能与模型选择器体验；同时 Rust 编写的原生终端客户端 **opencode-native 发布 0.1.0-preview.5 预览版**，仅完成 Linux x64 实测。社区方面，安全类问题受关注：配置重载后 tool.use deny 策略短暂失效已被复现，配套修复 PR 已提交；此外桌面端按项目分组会话侧边栏、TUI i18n 等长期需求持续发酵。

## 2. 版本发布

- **cli-rs-v0.1.0-preview.5**（opencode-native 0.1.0-preview.5）
  全新 Rust 编写的终端客户端，外观与操作与现有 `opencode` TUI 一致，复用同一 server（内置于下载中）。目前为预览版，仅在 Linux x64 上验证过，macOS / Windows / Linux arm64 构建方式相同但未实测。
- **v2.5.1**
  - 桌面端标签栏性能优化：标签栏不再为每个标签做全量工作，多标签窗口保持流畅（[#69411](https://github.com/anomalyco/opencode/pull/69411)）
  - Composer 中的模型/agent 选择器与其他客户端行为对齐

## 3. 社区热点 Issues

1. [#55446](https://github.com/anomalyco/opencode/issues/55446) 桌面端会话侧边栏按项目分组（类似 Codex Projects 视图）
   29 条评论 / 23 👍，长期高热度需求，用户希望以完整项目路径为分组的折叠式侧边栏替代当前的扁平列表。

2. [#37216](https://github.com/anomalyco/opencode/issues/37216) TUI 国际化支持
   29 条评论。App/Desktop 已支持 17+ 语言，但 TUI 界面仍硬编码英文，非英语用户体验割裂，呼声持续。

3. [#52266](https://github.com/anomalyco/opencode/issues/52266) Windows 下每个控制台进程闪黑窗（git.exe 约每秒一次）
   26 条评论 / 11 👍。spawn 未传 `CREATE_NO_WINDOW`，是 #22414、#31629 的再报告，Windows 用户痛点最集中的问题。

4. [#53955](https://github.com/anomalyco/opencode/issues/53955) Plan 模式下 Agent 仍执行破坏性编辑
   14 条评论，已复现。安全相关问题：Plan 模式 Agent 会越权运行破坏性命令，甚至写脚本绕过编辑限制。

5. [#69315](https://github.com/anomalyco/opencode/issues/69315) `opencode pair --remote` 因 OpenTunnel "storage unavailable" 失败
   9 条评论。隧道创建阶段即失败，疑似服务端问题，远程配对功能不可用。

6. [#69119](https://github.com/anomalyco/opencode/issues/69119) 配置重载后 deny 策略短暂失效约 0.5 秒
   已复现，安全敏感：`/api/location/reload` 后权限检查暂时放行被 deny 的命令，插件 permission.evaluate 钩子也被跳过。修复 PR #69603 已提交。

7. [#66562](https://github.com/anomalyco/opencode/issues/66562) 桌面端引用长代码段时评论框卡死
   8 条评论。引用越长输入延迟越严重，附有详细量化数据，反映桌面端渲染性能问题。

8. [#64792](https://github.com/anomalyco/opencode/issues/64792) Anthropic 协议未归一化重叠 reasoning 边界
   Gemini 3.x（经 Vercel AI Gateway）大部分 tool-call 轮次报 "reasoning start before end" 且会话无法恢复，属协议兼容层 bug。

9. [#59593](https://github.com/anomalyco/opencode/issues/59593) 桌面内置浏览器并发请求返回空 502
   本地开发页面因并发 plain-HTTP 请求导致 CSS/JS/字体/图片加载失败，有可复现 fixture。

10. [#69605](https://github.com/anomalyco/opencode/issues/69605) Samokat MCP OAuth 刷新时因携带 scope 失败
    新报问题：OpenCode 刷新令牌时发送 scope 导致 HTTP 400 invalid_scope，每约 52 分钟断连一次，修复 PR #69608 当天提交。

## 4. 重要 PR 进展

1. [#69603](https://github.com/anomalyco/opencode/pull/69603) **修复权限策略重载窗口期失效**
   等待插件激活完成后再评估权限请求，堵上 deny 策略被短暂绕过的安全缺口（对应 #69119）。

2. [#69608](https://github.com/anomalyco/opencode/pull/69608) **MCP OAuth 刷新失败时去掉 scope 重试**
   服务器拒绝 scope 时自动无 scope 重试，修复 Samokat 等 MCP 的周期性断连（对应 #69605）。

3. [#69530](https://github.com/anomalyco/opencode/pull/69530)（已合并）**修复 opencode-pty 守护进程 pipe fd 与内存泄漏**
   退出命令的 pipe 输出读尽后释放资源，解决 macOS 上 daemon 一天膨胀至 1.1 GB 的问题（对应 #67336）。

4. [#69611](https://github.com/anomalyco/opencode/pull/69611) **为模型请求配置 TCP keepalive**
   解决阿里云 NLB 等 900 秒空闲超时导致的推理中连接丢失，直接回应 ECONNRESET 类问题（#69607）。

5. [#69449](https://github.com/anomalyco/opencode/pull/69449) **TUI：防止输入中的文字误答弹出的权限提示**
   权限/询问提示替换输入框时，用户正在输入的内容不再被误当作答案提交。

6. [#69455](https://github.com/anomalyco/opencode/pull/69455)（已合并）**$HOME 为 Git worktree 时不再全量快照**
   修复 dotfiles 用户每轮对话都快照整个家目录的问题。

7. [#69613](https://github.com/anomalyco/opencode/pull/69613) **修复粗体 Markdown 与相邻中文的渲染**
   `**这是重点。**后面接文字` 不再把星号显示为文本，中文用户体验改进。

8. [#63562](https://github.com/anomalyco/opencode/pull/63562) **TUI 支持在提示中段用 `/` 引用 skills**
   Skills 之前只能通过 `@` 引用，现在可在提示任意位置用 `/` 补全。

9. [#69595](https://github.com/anomalyco/opencode/pull/69595) **Automation 运行超时可配置、code-action 取消固定 3 秒限制**
   合并解决 #68317 与 #62291 两个长期需求。

10. [#69601](https://github.com/anomalyco/opencode/pull/69601) **TUI 退出时跳过同步关闭 fs watcher**
    修复 macOS 上 Ctrl+C 退出 TUI 需等待数秒的问题。

## 5. 功能需求趋势

- **桌面端 UX 改进**是最大需求方向：按项目分组会话（#55446）、大段引用性能（#66562）、打开对话框回车行为（#69609，同日两报 #69546 已关闭）。
- **国际化与本地化**：TUI i18n（#37216）与本地量化模型语言漂移（#69566）。
- **MCP 生态健壮性**：MCP remove 命令（#49812）、skill 路径使用混乱（#69575）、资源读取丢文本（#69560）、OAuth 刷新（#69605）——MCP 相关问题占当日新报比例显著。
- **网络与代理兼容**：SSE 事件流超时与重试策略（#53498）、Firefox 双标签 SSE 阻塞（#55369）、内置浏览器 502（#59593），反映企业/代理网络环境用户增长。
- **性能与资源**：多标签页性能（v2.5.1 已修）、慢存储 WAL 模式自适应（#69526）。
- **平台覆盖**：Rust 原生 CLI 预览版持续推进（preview.4 → preview.5），Windows 体验仍是短板。

## 6. 开发者关注点

- **权限与安全可靠性**：Plan 模式越权执行（#53955）+ 策略重载窗口失效（#69119）表明权限执行链路存在多个薄弱点，社区对“沙箱/计划模式可信度”期望高。
- **Windows 平台体验**：闪黑窗问题长期未解（#52266），是 Windows 用户流失风险点。
- **长连接稳定性**：ECONNRESET、TCP idle 超时、SSE 重连策略等网络层问题集中出现，#69611 的 keepalive 方向获社区认可。
- **本地/自托管模型支持**：Ollama 上下文窗口误报（#69524）、量化模型语言漂移、Code Mode 工具滥用（#69588）——本地模型用户群体快速扩大但适配不足。
- **付费服务（OpenCode Go）**：网页登录受限（#69612）、限额提示优化（#69590）等 Go 套餐相关反馈增多，商业服务稳定性与文档透明度需加强。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-10）

## 1. 今日速览

Qwen Code 正式发布 **v0.29.8**，Web Shell 的 PR 徽章与 PR 监控视图显著增强。架构层面进入深度拆包与性能攻坚阶段：`qwen serve` 独立包迁移（#19476）推进到 settings 包落地，而 @doudouOUC 系列性能提案（从 #19232 拆分出 4 个子提案）聚焦 Hosted Harness 吞吐瓶颈。CI 稳定性问题依然突出，E2E 失败报告持续霸榜 Issues。

---

## 2. 版本发布

### v0.29.8
- Web Shell PR 徽章与会话详情现可显示未解决 review 线程数、可合并状态和草稿状态，无需额外 GitHub API 请求（[#19564](https://github.com/QwenLM/qwen-code/pull/19564)）
- PR watch 视图增加失败退避与限速处理

### v0.29.7-nightly.20261209
- 修复 serve/core 层冷 catalog sidecar 重试逻辑、ETag 未命中时复用 org stamp，并补全 cache-key/LRU 测试（@wenshao）

### SDK TypeScript v0.1.49
- 捆绑 CLI 0.29.8（与 CLI 同源同分支构建）

---

## 3. 社区热点 Issues

1. **#17045 [P1] 1.0 Preview 循环内核落地追踪**（[链接](https://github.com/QwenLM/qwen-code/issues/17045)）
   1.0 的事件驱动 agent 循环内核正分片合入 main，是通往 1.x 的核心路线图，今日更新，26 条评论，持续高关注。

2. **#19476 [P1] qwen serve 独立成包**（[链接](https://github.com/QwenLM/qwen-code/issues/19476)）
   `serve` 模块在 CLI 包内引用 197 个其他模块，拆包是 1.x 架构治理的关键一步，对应 PR #19822 今日已落地首个模块。

3. **#19232 → #19732/#19733/#19734 性能提案系列**（[#19232](https://github.com/QwenLM/qwen-code/issues/19232), [#19733](https://github.com/QwenLM/qwen-code/issues/19733), [#19734](https://github.com/QwenLM/qwen-code/issues/19734)）
   @doudouOUC 的深度性能分析：单 Harness 仅能维持 3-4 cold Turns/s，主线程饱和、MySQL/Java CPU 占用主导瓶颈。测量扎实、拆分清晰，是本日最有技术含量的讨论（原 issue 37 条评论已关闭并拆分）。

4. **#19684 [bug] E2E 失败：tui-checkpoint-restore**（[链接](https://github.com/QwenLM/qwen-code/issues/19684)）
   76 条评论，checkpoint 热恢复/冷续接的真实模型编辑测试失败，与 1.0 内核稳定性直接相关。

5. **#15328 [P2] Headless 模式静默截断**（[链接](https://github.com/QwenLM/qwen-code/issues/15328)）
   输出超限时 headless 运行以退出码 0 结束且无输出——CLI 非交互场景的可靠性痛点，8 条评论，长期未解。

6. **#12055 [P2] 工具权限拒绝附带理由回传模型**（[链接](https://github.com/QwenLM/qwen-code/issues/12055)）
   社区高价值交互设计需求，对应 ACP 实现 PR #19816 今日已提交，闭环在望。

7. **#18769 [P2] TUI 重复渲染工具调用行**（[链接](https://github.com/QwenLM/qwen-code/issues/18769)）
   v0.29.0 起终端输出出现重复行/空行（历史记录干净），是用户可直接感知的回归 bug。

8. **#19160 fork review 凭据隔离后续**（[链接](https://github.com/QwenLM/qwen-code/issues/19160)）
   #18470（已随 v0.29.4 发布）遗留的 fork PR 凭据安全验证跟进，社区对供应链安全的持续关注。

9. **#19597 [perf] serve 高频轮询端点缓存**（[链接](https://github.com/QwenLM/qwen-code/issues/19597)）
   为 4 个高频轮询端点引入 ETag/304 条件响应，与多个 PR（#19761、#19762）形成性能优化组合拳。

10. **#19697 [bug] data_inspection_failed 400 错误**（[链接](https://github.com/QwenLM/qwen-code/issues/19697)）
    API 端内容审查触发的不透明报错，用户排查体验差，反映认证/错误信息透明度需求。

---

## 4. 重要 PR 进展

1. **[#19822](https://github.com/QwenLM/qwen-code/pull/19822) 新增 `@qwen-code/settings` 包** — @qqqys
   #19476 拆包计划的首个落地模块（环境快照），架构治理进入执行期。

2. **[#19816](https://github.com/QwenLM/qwen-code/pull/19816) ACP 保留工具拒绝理由** — @blackirlsama
   ACP 客户端取消权限请求时可附理由，存入取消结果供模型下一轮读取，实现 issue #12055 的 ACP 侧。

3. **[#19824](https://github.com/QwenLM/qwen-code/pull/19824) 按需读取 session 引用** — @callmeYe
   四种界面共享的 turn 级 session 引用工具，首请求最多识别 16 个被提及 session，支持模型分页读取。

4. **[#19817](https://github.com/QwenLM/qwen-code/pull/19817) 降低事件摄取与消息物化锁竞争** — @doudouOUC
   无 schema/协议改动的数据库行锁优化，直击 #19733 吞吐瓶颈。

5. **[#19821](https://github.com/QwenLM/qwen-code/pull/19821) journal JSON 遍历去命名闭包** — @doudouOUC
   巧妙的 esbuild `keepNames` 微优化：命名函数表达式每次运行都会经过 name 赋值 helper，递归 JSON 校验热路径受累。

6. **[#19801](https://github.com/QwenLM/qwen-code/pull/19801) Web Shell 模型默认与 Provider 合并设置列表** — @qqqys
   Settings → Models 由两列表合一，按 endpoint host 分组、行内展开，UI 信息架构精简。

7. **[#19796](https://github.com/QwenLM/qwen-code/pull/19796) 会话时间轴章节** — @callmeYe
   长会话按日期/时间自动分章，含服务端章节目录与懒加载标题，长会话导航体验升级。

8. **[#19762](https://github.com/QwenLM/qwen-code/pull/19762) 批量轮询 + ETag 复用** — @wenshao
   daemon SDK 客户端缓存 ETag 与 JSON payload，重复读发送 `If-None-Match` 消费 304。

9. **[#19802](https://github.com/QwenLM/qwen-code/pull/19802) 加固本地 workflow 历史边界** — @wenshao
   保留 symlink 目标变化时的缓存、防止外部快照链接挤占本地保留预算。

10. **[#19707](https://github.com/QwenLM/qwen-code/pull/19707) 工作区扩展声明管理** — @yiliang114
    通过 `.qwen/extensions.json` 声明化管理工作区扩展选型与启用状态，`extensions sync` 显式同步，扩展系统走向可复现。

---

## 5. 功能需求趋势

- **性能与吞吐**（最热）：Hosted Harness 冷 Turn 速率、主线程 CPU、锁竞争、轮询端点缓存——今日 4+ 个提案/PR 均指向此方向，均有实测数据支撑
- **架构治理（1.x 拆包）**：serve、settings 独立成包，1.0 内核逐面切换，P1 级路线图密集推进
- **Web Shell / 多端 UI 体验**：会话章节、设置合并、流状态合并、工作区过滤等一批 UI PR，Web Shell 已成为一等公民界面
- **会话管理深化**：session 引用、子会话 source 持久化（#19658）、checkpoint 恢复稳定性
- **可观测性**：Managed Agent OpenTelemetry Phase 2（#19578），向全子系统追踪 + OTLP metrics 扩展
- **人机交互闭环**：拒绝理由回传模型（#12055/#19816），权限交互从二值走向语义化

---

## 6. 开发者关注点

- **CI 稳定性是最大痛点**：bot 自动报告的 CI 失败 issue 包揽评论榜前列（#14724 累计 611 条评论），E2E flaky 测试、CodeQL 扫描中断、macOS 依赖安装失败反复出现，CI 治理（预算钉扎、deflake）本身已成为一个工程专项
- **headless/自动化可靠性**：静默截断（#15328）等“静默失败”模式让脚本化使用难以排障
- **错误透明度**：API 侧 400 审查错误等外部错误信息不透明，用户只能贴 request_id 求助
- **升级回归敏感**：v0.29.0 引入的 TUI 渲染重复行等回归说明发布节奏与回归防护之间需要更好平衡
- **安全持续加固**：原型链污染（#19716）、fork 凭据隔离等安全修复仍在高频跟进

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*