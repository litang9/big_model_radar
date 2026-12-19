# AI CLI 工具社区动态日报 2026-12-20

> 生成时间: 2026-12-19 22:59 UTC | 覆盖工具: 7 个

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
**数据日期：2026-12-20 | 覆盖 7 款主流工具**

---

## 一、生态全景

AI CLI 工具已从单机命令行助手演进为覆盖 CLI、桌面端、Web Shell、多租户服务的完整开发平台形态。当前生态呈现三条并行主线：**安全与信任边界**（auto 模式权限、沙箱 fail-open、Hook 绕过等风险集中暴露）、**成本可观测性**（上下文膨胀、cache 失效、token 归因成为跨工具最痛的隐性成本），以及**从工具向平台演进**（Codex/OpenCode 深耕桌面端，Qwen Code 押注 Web Shell 与多租户 daemon）。同时，各项目社区治理质量分化明显：stale 批量关闭、CI 噪音、疑似机器生成 PR 等问题开始侵蚀部分仓库的反馈信噪比。

---

## 二、各工具活跃度对比

| 工具 | Issues 更新 | PR 更新 | Release | 今日焦点 |
|---|---|---|---|---|
| **Claude Code** | 高（10+ 热点，含 2 条新 data-loss/cost regression） | 极低（2 条，无新提交） | 无 | 上下文 3 倍膨胀回归 + auto 模式误删数据 |
| **OpenAI Codex** | 高（50 条更新） | 高（19 条，多为合入） | 无 | Windows 质量债 + MCP 进程泄漏修复 |
| **Gemini CLI** | 中高（10+ 热点） | 高（10+ 条，安全类密集） | 无 | Subagent 可靠性 + 安全加固 PR 群 |
| **Copilot CLI** | 中（28 条更新） | 极低（1 条疑似垃圾 PR） | 无 | 推理档位静默降级 + ACP 无头模式缺陷 |
| **Qwen Code** | 高（含 114 评论热议帖） | 极高（15+ 大型 PR，单人主导） | **v0.30.6-nightly** | Managed Agent 稳定性 + Web Shell 全链路 |
| **OpenCode** | 中高 | 中高（10 条） | **v2.6.5** | 桌面端稳定性回退 + 免费层信任危机 |
| **Kimi Code CLI** | 0 | 0 | 无 | 静默 |

**要点**：Qwen Code 是唯一同时有版本发布、高 PR 吞吐、架构演进（1.0 内核）的项目；OpenCode 是另一发布方。Claude Code 与 Copilot CLI 的 PR 层近乎冻结，社区能量几乎全部沉淀在 Issue 讨论。

---

## 三、共同关注的功能方向

| 共同主题 | 涉及工具 | 具体诉求 |
|---|---|---|
| **1. 权限与安全边界** | Claude Code、Gemini CLI、Codex、OpenCode | Claude #118331（auto 模式放行 `rm -rf`）与 Gemini #22672（劝阻 `git reset --force`）几乎同构；Codex #52548 揭示 PostToolUse Hook 被绕过；Gemini CLI 今日连发 5+ 个 untrusted_context/沙箱 PR；OpenCode #72109 质疑“Allow once”被 UI 弱化。**“AI 自主执行破坏性命令的信任边界”已是全行业议题。** |
| **2. 后台进程/子代理生命周期** | Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code | MCP 进程泄漏（Claude #83771、Codex #38754）、子代理状态不收敛（OpenCode #73570、Gemini #22323）、PTY 收尾（OpenCode #73654/55）、Windows detached 进程（Qwen #19266）——多代理时代的进程管理是普遍短板。 |
| **3. 成本可观测性** | Claude Code、Copilot CLI、Qwen Code、OpenCode | Claude #106025（子代理 98% 重复上下文）与 #118276（3 倍膨胀）最尖锐；Copilot CLI 要求降级可观测（xhigh→medium 无告警）；Qwen Code 与 OpenCode 直接以 PR 落实（#21416 索引缓存、#64932 取消轮询降 token）。 |
| **4. 多供应商/协议兼容** | OpenCode、Copilot CLI、Gemini CLI | OpenCode #64792（Gemini 3.x reasoning 流 vs Anthropic 协议）；Copilot CLI #5820（BYOK 思考型模型 400）；工具间协议适配成为集成层新负担。 |
| **5. 无头/ACP 自动化体验** | Copilot CLI、Qwen Code、Gemini CLI | Copilot CLI 四条 ACP 缺陷集中爆发（响应挂起、路由不一致、工具门控）；Qwen Code 评估 Bun AOT 加速 ACP 冷启动。**headless 用户普遍被当二等公民。** |

---

## 四、差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | 单代理深度工程 + 多代理编排，Hooks/沙箱体系最完整 | Max 订阅重度个人用户/小团队 | 闭源内核，社区仅 Issue 反馈，模型能力主导 |
| **OpenAI Codex** | 桌面端（App）+ ChatGPT 生态融合 | ChatGPT 付费用户跨端延伸 | 开源仓库，bot 批量交付 PR，CLI 打磨快于桌面端 |
| **Gemini CLI** | 安全加固 + Subagent 生态 + AST 感知工具链 | 开发者（含 Linux/Wayland 等长尾平台） | 开源、安全工程最系统化（SHA-256、untrusted 边界、OS 沙箱讨论） |
| **Copilot CLI** | 企业托管策略 + ACP/SDK 集成 + BYOK | 企业 CI/自动化、GitHub 生态用户 | 多模型路由（HydraFusion）、策略层复杂，路由透明度是软肋 |
| **Qwen Code** | Managed Agent 多租户 + Web Shell + fleet 运维 | 团队/企业级部署 | 架构野心最大：event-driven 内核、Java 后端、Rust 预编译，向“服务化 CLI”演进 |
| **OpenCode** | 开源桌面端（Rune）+ 免费层（zen）获取用户 | 价格敏感的开源社区用户 | 快节奏发版（2.6.5），多端 UI 对齐中，付费路径信任度受挑战 |
| **Kimi Code CLI** | — | — | 当日静默，生态存在感最弱 |

---

## 五、社区热度与成熟度

- **热度第一梯队**：**Qwen Code**（PR 数量级领先，但 @wensho 单人贡献占比过高，巴士系数风险）、**Codex**（Issue/PR 双高，Windows 抱怨集中但修复速度也在加快）。
- **第二梯队**：**Claude Code**（Issue 讨论深度全行业最高——含根因分析的 #84863 类帖子，但 stale 批量关闭正在流失这类高价值内容）、**Gemini CLI**（安全 PR 质量最高，Subagent workstream 显示官方 roadmap 透明）、**OpenCode**（免费层集中帖 487 评论持续两月未根治，是最负面的社区信号）。
- **成熟度判断**：Claude Code 功能最成熟但工程反馈通道收窄；Codex CLI 成熟、桌面端欠债；Gemini CLI 处于“能力齐全但可靠性验证中”；Copilot CLI 处于模型路由层快速变动期；Qwen Code 与 OpenCode 均处快速迭代/架构重写阶段，不宜用于生产关键路径。

---

## 六、值得关注的趋势信号

1. **“静默失败/静默降级”是全行业信任度杀手**：Claude 的 cache 失效成本、Copilot CLI 的推理档位降级、Gemini CLI 的子代理谎报成功、Qwen 的 unchanged-read 死循环——共同教训是：**任何优化（省 token、缓存、去重）必须有开关、有告警、有可观测性**。工具选型时优先考察其降级透明度。

2. **Auto 模式的安全责任正在向厂商转移**：Claude #118331 的真实数据丢失 + Codex safety-check 误报拦不住该拦的、误伤合法工作，说明“classifier 把关破坏性命令”双向不可靠。短期内建议：**企业场景保留显式确认，不启用全 auto**；关注 Gemini CLI 的“执行后意图路由 + OS 沙箱”路线是否成为新范式。

3. **多代理=乘法成本，缺乏归因工具**：Claude #106025（24 亿 token、98% 重复）证明多代理在当前上下文管理下成本不可控。多代理编排适合有 token 预算监控的场景，否则单代理 + 精确读取（如 Gemini 的 AST 感知提案）更划算。

4. **无头/ACP 自动化是下一战场**：Copilot CLI 的 ACP 缺陷群表明交互模式的能力无法直接平移到 CI 管线。若你的场景以自动化为主，Qwen Code 与 Gemini CLI 的 ACP 投入值得跟踪。

5. **开源社区的信噪比治理成为新竞争力**：Qwen 的 CI 噪音（30 条热点半数为失败报告）、Claude 的 stale 关闭、Copilot CLI 的垃圾 PR——高噪音会掩盖真实问题。评估开源 CLI 时，看 issue triage 质量 的重要性正接近代码本身。

---

*本报告基于 2026-12-20 各仓库公开 GitHub 数据汇总；各 issue 状态请以官方仓库为准。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

*数据截止：2026-12-20 · 来源：anthropics/skills*

---

## 1. 热门 Skills 排行（按 PR 活跃度）

由于本批次 PR 评论数据缺失，按更新活跃度与 Issue 关联度综合排序：

| # | Skill / PR | 功能与讨论热点 | 状态 |
|---|---|---|---|
| 1 | [pyxe 复古游戏开发 #525](https://github.com/anthropics/skills/pull/525) | @kitao（Pyxel 作者本人）提交的 2D 复古游戏开发 Skill，涵盖像素画、精灵、tilemap、声音与输入时序。3 月提交后持续更新至 12 月，生命周期长达 9 个月仍未合并 | OPEN |
| 2 | [notion-spec-to-implementation + quantitative-resume-auditor #1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品/技术规格分解为可执行任务（含验收标准与进度跟踪）+ 量化简历审计。需求关联 #228 的组织级共享诉求 | OPEN |
| 3 | [mcp-builder 兼容性修复 #1742](https://github.com/anthropics/skills/pull/1742) | 修复 mcp>=2.0 中 `streamable_http_client` 重命名及自定义 header 传递方式。mcp-builder 是元 Skill（构建 MCP 的 Skill），破坏性变更影响面大 | OPEN |
| 4 | [skill-creator 触发评估隔离 #1298](https://github.com/anthropics/skills/pull/1298) | 修复多 worker 探测竞争、Windows `select()` 失败导致的触发率误报——直击 #556/#1352/#1383 三大社区痛点 | OPEN |
| 5 | [document-typography #514](https://github.com/anthropics/skills/pull/514) | AI 生成文档的排版质控（孤行、寡段、编号错位）。切中“用户不主动要求但确实需要”的隐性需求 | OPEN |
| 6 | [md2video-audio #1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 视频 + 仿真人配音，零成本方案（Marp 转slides） | OPEN |
| 7 | [proofcore-contract-auditor #1771](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust 合约静态分析 + TON 链上审计证明锚定。注意：带明显商业推广属性 | OPEN |
| 8 | [webapp-testing 安全修复 #1980](https://github.com/anthropics/skills/pull/1980) | 移除 `shell=True` 消除命令注入风险（CWE-78），属安全加固型贡献 | OPEN |

> **观察**：AdityaxDeore 在 11 月集中提交 4 个高质量修复 PR（#2215/#2214/#2212/#2211），覆盖 pdf、xlsx、web-artifacts-builder、slack-gif-creator、mcp-builder，呈现“文档处理 Skills 一站式扫雷”模式。

---

## 2. 社区需求趋势（Issues 提炼）

1. **安全与信任边界**（最热，47 评论）：[#492](https://github.com/anthropics/skills/issues/492) 社区 Skill 冒用 `anthropic/` 命名空间，权限提升风险亟待官方治理方案。
2. **组织级协作**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论）要求 org 内 Skill 共享库，替代 Slack 手传 .skill 文件的原始方式。
3. **Agent 记忆与状态压缩**：[#1329](https://github.com/anthropics/skills/issues/1329) compact-memory 符号化记法，节省长会话上下文——与 #1487（claude-api 一次性注入 156k tokens 撑爆上下文）共同指向 **token 效率** 是核心痛点。
4. **输出质量门禁**：[#1385](https://github.com/anthropics/skills/issues/1385) 校准→对抗评审→交付验证三段式质量管线。
5. **可评测性/可靠性工具链**：#556、#1352、#1383 均指向 skill-creator 的评估脚本缺陷（触发率误报、Windows 兼容、benchmark 静默失败）——Skill 框架自身的 QA 工具是最大薄弱环节。
6. **平台工程问题**：#189（插件重复安装）、#2108（文档 Skills 快照与同步关系澄清）显示分发/同步机制存在混乱。

---

## 3. 高潜力待合并 Skills

- **[#1298 skill-creator 触发评估修复](https://github.com/anthropics/skills/pull/1298)**：同时解决 3 个高热 Issue（#556/#1352/#1383），被合并概率最高。
- **[#1742 mcp-builder mcp>=2 适配](https://github.com/anthropics/skills/pull/1742)**：修复 #1668，属时效性破坏性变更修复。
- **[#525 Pyxel skill](https://github.com/anthropics/skills/pull/525)**：作者持续维护 9 个月、更新至 12 月中，长期候选中毅力最坚。
- **AdityaxDeore 四连修**（[#2215](https://github.com/anthropics/skills/pull/2215) / [#2214](https://github.com/anthropics/skills/pull/2214) / [#2212](https://github.com/anthropics/skills/pull/2212) / [#2211](https://github.com/anthropics/skills/pull/2211)）：均带精确 Issue 引用（#1886/#1893/#1883/#2201）和复现细节，修复类合并概率高。
- **[#1997 YAML frontmatter 解析修复](https://github.com/anthropics/skills/pull/1997)**：skill-creator 元数据解析正确性，影响评估链路。

---

## 4. 生态洞察

**一句话总结**：社区最集中的诉求已从“提交新 Skill”转向 **Skill 生态的可靠性治理**——即安全命名空间边界、可信赖的触发评估工具链、上下文 token 效率与组织级分发机制，而大量新 Skill PR（如 pyxel、notion-spec）长期滞留 open 状态，反映出官方对入库质量门槛的审慎与审核吞吐的瓶颈并存。

---

# Claude Code 社区动态日报
**日期：2026-12-20 | 数据来源：github.com/anthropics/claude-code**

---

## 一、今日速览

过去 24 小时无新版本发布，社区焦点集中在两条**高关注度的新 bug**：一是自 2.1.351 起 Bash 输出膨胀导致上下文增长约 3 倍、显著推高订阅用量（#118276）；二是 auto 模式下未加引号的 `rm -rf` 误删兄弟仓库的**数据丢失事故**（#118331）。同时大量 8 月的历史 issue 因 stale 被批量关闭，其中包含曾被热烈讨论的沙箱绕过问题（#84863）。

---

## 二、版本发布

过去 24 小时无新 Release。（当前社区讨论版本为 2.1.352）

---

## 三、社区热点 Issues

**1. [#118276] Bash 输出膨胀，上下文增长 3 倍（OPEN, regression）**
- **为什么重要**：自 2.1.351 起长会话上下文增长速度约为原来的 3 倍，直接推高 Max 订阅用量，属于影响面极广的成本回归。
- **社区反应**：6 条评论，有可复现步骤，已确认为回归 bug，2.1.352 仍存在。
- 🔗 https://github.com/anthropics/claude-code/issues/118276

**2. [#118331] auto 模式批准未加引号的 `rm -rf`，误删整个兄弟仓库（OPEN, data-loss）**
- **为什么重要**：路径含空格时 `$VAR` 未加引号展开为多个参数，classifier 判定 accept 后直接执行，造成真实数据丢失。是 auto 模式权限安全性的典型案例。
- 🔗 https://github.com/anthropics/claude-code/issues/118331

**3. [#84863] 沙箱文件系统读取不受限，agent 可通过修改 settings.json 自行突破沙箱（CLOSED, 18 评论）**
- **为什么重要**：`sandbox.filesystem` 仅有写白名单、无读取限制原语，且 agent 可静默篡改自身配置。安全模型的根本性问题，今日因 stale 被关闭。
- 🔗 https://github.com/anthropics/claude-code/issues/84863

**4. [#106025] 子代理 token 可见性与步数/上下文限制（OPEN, 11 评论）**
- **为什么重要**：24 亿 token 的多代理运行中 98% 是重复发送的上下文，单次任务即可耗尽 Max 20x 周额度，且运行中无任何信号。多代理成本控制是硬需求。
- 🔗 https://github.com/anthropics/claude-code/issues/106025

**5. [#116895] Desktop 新消息中断工具调用被误报为用户拒绝（OPEN, has repro）**
- **为什么重要**：Remote Control 场景下发消息会终止正在执行的工具，且向模型谎报为"用户拒绝"，污染模型对会话的理解。
- 🔗 https://github.com/anthropics/claude-code/issues/116895

**6. [#118867] 功能需求：新消息不应杀死运行中的命令，取消须注明原因（OPEN）**
- **为什么重要**：#116895 的对应功能请求，指出取消操作应可归因、可恢复，代表远程协作场景的核心体验诉求。
- 🔗 https://github.com/anthropics/claude-code/issues/118867

**7. [#83913] Hooks 的 additionalContext 变化导致 prompt cache 失效（CLOSED, 13 评论）**
- **为什么重要**：重建历史时改写仍有效的缓存前缀，每次用户输入后的首个请求都按 cache-write 费率重写，属于隐蔽但持续的额外成本。
- 🔗 https://github.com/anthropics/claude-code/issues/83913

**8. [#85053] 内置 workflow 未枚举进模型上下文，模型谎称命令不存在（CLOSED）**
- **为什么重要**：`deep-research`、`code-review` 可被调用且对用户暴露为斜杠命令，但模型不知道它们存在，直接影响功能可用性。
- 🔗 https://github.com/anthropics/claude-code/issues/85053

**9. [#83771] fork/resume 会话与 per-session MCP server 无限泄漏（CLOSED）**
- **为什么重要**：多天连续使用后累积大量后台进程，`tsc` 和 shell 执行明显变慢——长时运行场景的稳定性问题。
- 🔗 https://github.com/anthropics/claude-code/issues/83771

**10. [#84563] WSL2 沙箱初始化失败后静默降级为无沙箱执行（CLOSED）**
- **为什么重要**：硬编码 bind 路径失败时不报错而是悄悄放弃沙箱——"fail open"而非"fail closed"，安全隐患大于 bug 本身。
- 🔗 https://github.com/anthropics/claude-code/issues/84563

---

## 四、重要 PR 进展

今日仅 2 条 PR 更新，无新 PR 提交：

**1. [#116004] gh.sh 增加参数校验（OPEN）**
- `scripts/gh.sh` 收紧 flag 值校验：拒绝以 `-` 开头的值、拒绝缺值的 flag、`--comments` 搜索参数限定为数字。提升内部工具健壮性。
- 🔗 https://github.com/anthropics/claude-code/pull/116004

**2. [#24321] 修复 hookify 文件规则无法匹配 Write 工具内容（CLOSED）**
- 修复 `new_text` 解析只查 `new_string` 不查 `tool_input.content` 的问题，使针对文件内容的规则能匹配 `Write` 操作。10 个月前的社区贡献，今日关闭。
- 🔗 https://github.com/anthropics/claude-code/pull/24321

> 注：今日 PR 动量极低，社区贡献集中在 Issue 讨论。

---

## 五、功能需求趋势

从本期 Issue 中可提炼出以下方向：

1. **成本可观测性**（最突出）：子代理 token 用量、`rate_limits` 到达桌面端、cache 失效成本——用户要求"花钱看得见"（#106025、#83913、#84904）。
2. **权限与沙箱安全**：读取限制原语、fail-closed 而非 fail-open、auto 模式对危险命令的把关（#84863、#84563、#118331）。
3. **多代理/多会话编排**：会话状态语义、worktree 隔离、后台进程生命周期管理（#84868、#83953、#83771）。
4. **桌面端与远程协作体验**：Remote Control 中断工具调用、跨端渲染一致性、会话侧栏排序（#116895、#118867、#84965、#84540）。
5. **配置与 hooks 一致性**：worktree 中 hooks 缺失、内存文件新鲜度、配置目录枚举（#83953、#85075、#83951）。

---

## 六、开发者关注点

- **成本回归是当前最痛的痛点**：#118276（上下文 3 倍膨胀）与 #83913（cache 失效）叠加，订阅用户实际成本显著上升，且缺乏细粒度用量归因工具。
- **auto 模式信任边界存疑**：classifier 误放行 `rm -rf` 导致真实数据丢失（#118331），社区对"AI 自主批准破坏性命令"的容忍度正在下降。
- **指令遵循随会话衰减**：CLAUDE.md 明确禁止 emoji 仍在源码和 commit message 中出现（#84197），模型忽略自身记忆的问题也反复出现（#83789）。
- **stale 批量关闭引发信息丢失担忧**：多条有深度分析、含根因定位的 issue（如 #84863、#84712）被关闭，部分社区成员认为未真正解决。
- **长时运行可靠性**：MCP 进程泄漏、内存不释放（#84013，645MB renderer）表明"连跑数天"场景仍不被产品设计充分支持。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-20** | 数据来源：github.com/openai/codex

---

## 一、今日速览

过去 24 小时 Codex 仓库无新版本发布，但社区活跃度不减：共 50 条 Issues 更新、19 条 PR 更新。今日焦点集中在**桌面端稳定性问题**——Windows 平台的 MCP 进程泄漏、内置浏览器崩溃、WSL 环境切换故障等仍是高频痛点；同时大量 TUI 体验优化和插件系统增强的 PR 被合入，显示 CLI 端持续打磨中。

---

## 二、版本发布

今日无新 Release。

---

## 三、社区热点 Issues（TOP 10）

### 1. 🔥 Windows/WSL 项目创建与删除失败（已关闭）
**#41290** | 85 评论 / 54 👍 | `bug` `windows-os` `app`
Windows 端切换 Agent Environment 到 WSL 后项目创建/删除失败，累计 85 条评论，是近期 Windows 生态最受关注的问题。现已关闭，或已在近期版本修复。
🔗 https://github.com/openai/codex/issues/41290

### 2. 🔥 stdio MCP 服务器重复启动且不回收（仍开放）
**#38754** | 27 评论 | `bug` `windows-os` `mcp` `performance`
单个任务内每个 turn 都会重新 spawn 本地 stdio MCP 服务器进程且不复用、不回收，导致资源泄漏。今日有对应修复 PR #69475 合入（复用 thread 连接做完整状态请求），此 Issue 可能很快得到解决。
🔗 https://github.com/openai/codex/issues/38754

### 3. 🔥 每次启动静默创建空的 `~/Documents/Codex` 目录（已关闭）
**#20880** | 25 评论 / 51 👍 | `bug` `app`
高赞（51👍）老问题，反映用户对应用“未经许可写文件系统”的强烈不满，涉及隐私与目录整洁敏感人群。现已关闭。
🔗 https://github.com/openai/codex/issues/20880

### 4. 重复的网络安全误报阻断正常开发（仍开放）
**#65768** | 9 评论 | `bug` `app` `safety-check`
合法软件开发持续被安全检查误拦截，且用户因 Daybreak 计划不合格无法申诉。同日新报 #69483（CLI 端 gpt-6.1 同类误报），**safety-check 误报正在成为新聚集主题**。
🔗 https://github.com/openai/codex/issues/65768

### 5. 桌面端 MCP 工具跨聊天调用失败（仍开放）
**#67776** | 8 评论 | `bug` `mcp` `app-server`
macOS 桌面端工具请求报 `MCP -32000`，跨聊天一致失败，属于 MCP 基础设施层问题，与 #38754 同属 MCP 可靠性议题。
🔗 https://github.com/openai/codex/issues/67776

### 6. “Start from scratch” 项目默认父目录设置（已关闭）
**#19913** | 16 评论 / 45 👍 | `enhancement` `config`
高赞功能需求（45👍），要求允许自定义新项目的默认父目录。与 #20880 呼应，反映用户对文件存放位置的控制权诉求。已关闭。
🔗 https://github.com/openai/codex/issues/19913

### 7. Codex 会话泄露到 ChatGPT Recents（已关闭）
**#49741** | 8 评论 / 10 👍 | `bug` `session`
Windows ChatGPT 桌面端统一后，Codex 会话混入主聊天列表，暴露 ChatGPT/Codex 融合过程中的边界混乱问题。
🔗 https://github.com/openai/codex/issues/49741

### 8. Windows 关闭内置浏览器标签页导致主进程崩溃（已关闭）
**#54493** | 2 评论 | `bug` `browser`
`C0000005` 原生崩溃，根因疑似 webview 销毁时数据宿主生命周期问题。与 #48447（反复异常退出）共同指向**内置浏览器稳定性**这一持续雷区。
🔗 https://github.com/openai/codex/issues/54493

### 9. Project 内 Pin 聊天被提升到全局置顶区（已关闭）
**#51382** | 3 评论 | `enhancement` `session`
置顶行为与项目作用域不符，UX 语义混乱。小众但典型，反映 Projects 工作流细节仍在磨合。
🔗 https://github.com/openai/codex/issues/51382

### 10. PostToolUse Hook 对运行中命令被绕过（仍开放）
**#52548** | 1 评论 | `bug` `CLI` `hooks`
命令输出直接到达模型而未触发 Hook 调用，**安全隐患值得关注**——Hook 是用户控制模型输入面的关键机制，绕过行为削弱了可审计性。
🔗 https://github.com/openai/codex/issues/52548

---

## 四、重要 PR 进展（TOP 10）

> 今日合入的 PR 以 copyberry[bot] 批量交付为主，质量较高且每条均附 Why/What 结构，主要围绕 TUI 体验、MCP 可靠性与插件系统。

### 1. 复用 thread 连接处理完整 MCP 状态请求
**#69475**（已合入）
修复完整状态请求会额外 spawn 第二个 stdio 服务器进程的问题，直接对应热点 Issue #38754。
🔗 https://github.com/openai/codex/pull/69475

### 2. TUI 流式输出期间保持 working row 可见
**#69471**（已合入）
修复流式回答时 composer 移位、让回合“看似已结束”的误导性 UI 问题。
🔗 https://github.com/openai/codex/pull/69471

### 3. 支持有界并行的插件下载
**#69303**（已合入）
新增 `CODEX_MAX_PARALLEL_PLUGIN_DOWNLOADS`，最多 8 个插件并行下载、16 MiB 批量上限，显著加速插件 reconciliation。
🔗 https://github.com/openai/codex/pull/69303

### 4. 按模型 ETag 失配刷新模型目录
**#69310**（已合入）
修复单个模型 ETag 匹配就续期整个目录缓存的逻辑漏洞，从 SSE/WS 读取 `x-model-etag`，提升模型目录新鲜度。
🔗 https://github.com/openai/codex/pull/69310

### 5. 封装 turn 环境生命周期
**#69301**（已合入）
区分环境的选择、启动、连接状态，为 remote executor 的状态机可靠性打基础。
🔗 https://github.com/openai/codex/pull/69301

### 6. 限制 executor/MCP 发现期间的远程元数据查询
**#69297**（已合入）
为远程元数据查找添加超时边界，防止卡住的连接在 MCP 配置 RPC 超时启动前就拖死 discovery。
🔗 https://github.com/openai/codex/pull/69297

### 7. TUI 转录 Vim 计数前缀支持
**#69257**（已合入）
选择模式支持 `10k`、`2w` 等计数 motion 与 yank，CLI 键盘效率党的福音。
🔗 https://github.com/openai/codex/pull/69257

### 8. 独立控制成员用量与限额警告的显示
**#69322**（已合入）
`codex-hide-member-usage` 隐藏用量分析同时保留 token 计数与上下文窗口信息，尊重隐私偏好。
🔗 https://github.com/openai/codex/pull/69322

### 9. 跳过冗余的动态工具目录写入
**#69320**（已合入）
客户端仅以不同顺序重发相同工具时不再新增历史条目，减少线程历史膨胀。
🔗 https://github.com/openai/codex/pull/69320

### 10. TUI 顶部滚动加载更早消息的固定优化
**#69318**（已合入）
翻页加载历史时显示 "Loading earlier messages" 并自动定位，消除“再滚一次”的挫败感。
🔗 https://github.com/openai/codex/pull/69318

---

## 五、功能需求趋势

| 趋势方向 | 信号强度 | 证据 |
|---|---|---|
| **配置自主权 / 文件系统控制** | ⭐⭐⭐ | #19913（45👍，默认父目录）、#20880（51👍，静默建目录） |
| **MCP 可靠性与生命周期** | ⭐⭐⭐ | #38754、#67776 + 今日 3 个相关 PR |
| **远程开发 / SSH / WSL 环境** | ⭐⭐⭐ | #41290（85 评论）、#60302（SSH 开关复位）、#69268/#69301（remote executor PR） |
| **桌面端 UI 可定制性** | ⭐⭐ | #63221（终端停靠位置）、#27015（自定义打开目标应用） |
| **ChatGPT/Codex 融合边界** | ⭐⭐ | #49741（会话混入 Recents）、#65239（无法新建 Work chats） |

---

## 六、开发者关注点

1. **Windows 端质量债**：今日热榜前两名均为 Windows 特有问题（WSL 切换、MCP 进程泄漏），加上内置浏览器原生崩溃（#54493、#48447），Windows 桌面端是当前抱怨最集中的平台。
2. **Safety-check 误报成为新痛点**：#65768 与今日新报的 #69483 表明安全拦截的误报率正在实质性阻碍付费用户（Plus）完成正常工作，且申诉通道受限。
3. **内置浏览器是一致性弱点**：崩溃、权限撤销（#54849）、marketplace 文件加密问题（#52565）多点开花，底层 webview 生命周期管理亟待系统性修复。
4. **CLI/TUI 在快速变好**：今日 19 个 PR 中绝大多数面向 TUI 打磨（Vim 计数、滚动加载、working row、链接高亮），CLI 体验迭代速度明显高于桌面端。
5. **Hook 机制完整性存疑**：#52548 揭示 PostToolUse 可被绕过，对依赖 Hook 做安全管控的企业用户是实质性风险，建议关注后续修复。

---
*本日报基于过去 24 小时 GitHub 数据自动汇总，由技术分析师审校。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-20）

## 📌 今日速览

今日无新版本发布。社区活跃度集中在安全加固与工程细节修复：Whisper 模型下载 SHA-256 校验（两个 PR 竞相提交）、stdio MCP 服务器沙箱化等安全类 PR 密集更新；Issue 侧 Subagent 工作流（workstream-rollup）大批 issue 同步推进，`codebase_investigator` 子代理误报“成功”的 P1 问题持续引发讨论。

---

## 🚀 版本发布

过去 24 小时无新 Release。

---

## 🔥 社区热点 Issues（Top 10）

| # | Issue | 关注理由 |
|---|-------|----------|
| 1 | [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | **P1**：`codebase_investigator` 子代理达到 `MAX_TURNS` 后仍上报 `GOAL success`，中断被隐藏，影响任务可靠性。14 条评论，热度最高，待复测。 |
| 2 | [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | **P2 大工程**：利用 Gemini 3 的 bash 原生能力（grep/cat/sed/awk 链式调用）+ 零依赖 OS 沙箱与“执行后意图路由”，是 agent 执行架构的重要方向性讨论。 |
| 3 | [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | `browser_agent` 在浏览器 profile 锁定时 fail-fast，需支持自动会话接管与锁恢复，浏览器代理韧性是近期高频话题。 |
| 4 | [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | **EPIC**：评估 AST 感知的文件读取/搜索/代码库映射，目标是一次调用精确读取方法边界，降低 token 噪声，与 #22746/#22747 联动。 |
| 5 | [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | **P1 待复测**：Gemini 几乎不主动调用自定义 skills 和 subagents，需显式指令才用。与 #30953（skills 发现目录扩展）相关。 |
| 6 | [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | **P1**：browser subagent 在 Wayland 下失败，Linux 桌面兼容性问题。 |
| 7 | [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | 工具数量 >128 时遭遇 API 400 错误，需更智能的工具范围裁剪。 |
| 8 | [#22186](https://github.com/google-gemini/gemini-cli/issues/22186) | **P1**：get-shit-done 输出 hook 在打印用户摘要时导致 CLI 崩溃。 |
| 9 | [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | **P2**：agent 应阻止/劝阻 `git reset --force` 等破坏性行为，涉及 DB 等资源的操作安全意识。 |
| 10 | [#30962](https://github.com/google-gemini/gemini-cli/issues/30962) | **今日新报**：嵌套 `.gitignore` 的 `!` 重新包含规则不生效，`dir/**` 模式下文件被误判为忽略，导致 CLI “看不见”文件。 |

其他值得留意：[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)（模型乱建 tmp 脚本污染工作区）、[#19561](https://github.com/google-gemini/gemini-cli/issues/19561)（“Tactful Extraction”省 token 外科手术式读取，上下文每轮约 36.6k tokens）。

---

## 🔧 重要 PR 进展（Top 10）

| # | PR | 内容 |
|---|-----|------|
| 1 | [#30883](https://github.com/google-gemini/gemini-cli/pull/30883) | **安全**：stdio MCP 服务器沙箱化，堵住 `extensions.disabled`、损坏的 `extension-enablement.json` 等绕过用户管控的路径。 |
| 2 | [#30951](https://github.com/google-gemini/gemini-cli/pull/30951) / [#30949](https://github.com/google-gemini/gemini-cli/pull/30949) | **安全**：Whisper 模型下载增加 SHA-256 固定校验，防止仅靠字节数校验导致的错误文件静默安装（两 PR 同题竞争，合并前需去重）。 |
| 3 | [#30067](https://github.com/google-gemini/gemini-cli/pull/30067)（已关闭） | Browser Agent 硬编码默认值覆盖用户 `settings.json` 配置（如 maxTurns）的修复，P2 已落地。 |
| 4 | [#30953](https://github.com/google-gemini/gemini-cli/pull/30953) | Skills 发现路径扩展：支持 `.agents/skills` 目录，且不依赖 `.gemini` 目录存在。 |
| 5 | [#30877](https://github.com/google-gemini/gemini-cli/pull/30877) | **性能**：agent sanitization 工具增加廉价子串探针，良性文本跳过正则扫描，降低延迟。 |
| 6 | [#30878](https://github.com/google-gemini/gemini-cli/pull/30878) | 修复 `estimateTextTokens` 浮点累加漂移导致的 token 估算偏差（3 的整数倍被 floor 少算）。 |
| 7 | [#30952](https://github.com/google-gemini/gemini-cli/pull/30952) | 修复 `mcp add -e KEY=value` 在值含 `=` 或为空时被静默截断/丢弃的问题。 |
| 8 | [#30954](https://github.com/google-gemini/gemini-cli/pull/30954) / [#30956](https://github.com/google-gemini/gemini-cli/pull/30956) | **安全**：`untrusted_context` 标签大小写不敏感转义；MCP `resource_link` 内容块纳入 untrusted 边界包裹。 |
| 9 | [#30846](https://github.com/google-gemini/gemini-cli/pull/30846) | stream-json 模式下 shell 命令非零退出码此前被误报为成功 tool_result，现正确传递退出码。 |
| 10 | [#30882](https://github.com/google-gemini/gemini-cli/pull/30882) | `/rewind` 对 CRLF 文件的智能回退失败问题：`newContent` 现使用转换后的 `finalContent`。 |

其他：[#30961](https://github.com/google-gemini/gemini-cli/pull/30961)（ACP `/restore` 列表显示 checkpoint 名称）、[#30946](https://github.com/google-gemini/gemini-cli/pull/30946)（shell 模式历史导航需按两次上箭头）、[#30923](https://github.com/google-gemini/gemini-cli/pull/30923)（本地 admin 设置被忽略时启动警告）。

---

## 📈 功能需求趋势

1. **Subagent 生态成熟化**（最主导方向）：本地子代理并行/共享内存（#18287）、后台化 Ctrl+B（#22741）、轨迹经 `/chat share` 可见（#22598）、Eval 策略（#22601）——官方 workstream 大规模推进中。
2. **AST 感知代码工具**：精确读取方法边界、AST grep 搜索、代码库结构映射（#22745/22746/22747），核心目标是降 token。
3. **Bash 原生能力 + 沙箱**：发挥 Gemini 3 的 POSIX 工具链亲和性，配合 OS 级沙箱与意图路由（#19873）。
4. **任务管理文件化**：废弃 in-context WriteToDo，改为持久化文件 CRUD（#18836、#21000）。
5. **安全与防护**：破坏性命令防护（#22672）、提示注入边界强化（多个 untrusted_context PR）。

## 🛠️ 开发者关注点

- **子代理可靠性**：误报成功（#22323）、Wayland 失败（#21983）、不主动使用 skills/subagents（#21968）——能力“看起来有”但“不可信”是最大痛点。
- **上下文与 token 成本**：单轮 ~36.6k tokens 基线偏高，文件读取“firehose”问题促生手术式读取方案（#19561）。
- **工作区卫生**：模型乱建临时脚本（#23571），清理成本高。
- **工具数量上限**：>128 工具直接 400 错误（#24246），重度 MCP/扩展用户受影响。
- **静默失败类 bug**：env 值截断（#30952）、stream-json 退出码吞掉（#30846）、CRLF 回退失败（#30882）——提示 CLI 边缘路径测试覆盖仍有缺口。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-20 | 数据来源：github.com/github/copilot-cli**

---

## 1. 今日速览

今日无新版本发布，社区活跃度集中在 Issue 层面（28 条更新）。**推理档位（reasoning effort）降级问题**成为焦点——Gemini 系列模型（Neon、Hydrogen、Carbon、Helium）的 `xhigh` 请求被静默记录为 `medium`，同一用户（@MattPD）单日连发三个相关 Issue（#5814、#5813、#5518）。此外，ACP 无头模式的多项可用性缺陷（响应挂起、路由忽略、工具门控）集中暴露，值得自动化集成用户关注。

---

## 2. 版本发布

过去 24 小时无新 Release。（当前社区讨论版本为 1.0.129）

---

## 3. 社区热点 Issues

**① #5283 [OPEN] 个人 Copilot Free 账户远程环境被策略拦截**
远程环境托管因 remote-control 策略失败，本地设置显示已启用但实际被阻断。👍 12、7 条评论，为今日互动量最高，涉及 Free 层账户的远程能力可用性。
🔗 https://github.com/github/copilot-cli/issues/5283

**② #5814 [OPEN] gemini-4-carbon xhigh 被记录为 medium 且无告警事件**
task 工具调用中，父代理传入 `xhigh` 但子代理日志记录 `medium`，全程无降级警告。与 #5813、#5518 构成“Gemini 推理档位降级”系列问题，暴露遥测与能力声明不一致。
🔗 https://github.com/github/copilot-cli/issues/5814

**③ #5815 [OPEN] ACP 模式下 prompt 响应被挂起至 session.idle**
后台任务（异步 shell / 后台 agent）未结束时 `session.idle` 永不触发，ACP 客户端的提问得不到回答。对无头自动化集成是阻塞性问题。
🔗 https://github.com/github/copilot-cli/issues/5815

**④ #5604 [OPEN] ACP 模式忽略 fusionTier=high，改走 Standard 路由**
交互模式经 `-p` 走 HydraFusion，而 `--acp` 被 `auto_v2` 路由接管，同一提示词行为不一致。
🔗 https://github.com/github/copilot-cli/issues/5604

**⑤ #5807 [OPEN] 企业托管策略 hook 的 allow 决定被忽略**
managed policy hook 返回 `allow` 时，若无匹配的托管规则，请求仍需人工审核，`-p` 模式下直接被拒。直接影响企业 CI 自动化。
🔗 https://github.com/github/copilot-cli/issues/5807

**⑥ #5799 [OPEN] 会话恢复后保留旧 MCP 身份**
重新认证为不同 Entra 账户后，恢复的会话仍以旧身份发送 Dataverse MCP 读取请求，存在身份隔离/安全风险。
🔗 https://github.com/github/copilot-cli/issues/5799

**⑦ #5820 [OPEN] BYOK 思考型模型后台 shell 回传时报 400**
Kimi K3.1 Pro 等不可关闭 thinking 的模型，后台命令完成触发的轮次被禁用 thinking 发送，遭 provider 拒绝。
🔗 https://github.com/github/copilot-cli/issues/5820

**⑧ #5801 [OPEN] Windows 下多会话 AHP 发现导致高 WMI/内核 CPU**
多个 CLI 进程每 15 秒独立启动 PowerShell 枚举进程，多会话场景下造成可观 CPU 开销，属性能回归类问题。
🔗 https://github.com/github/copilot-cli/issues/5801

**⑨ #5812 [OPEN] 请求为 ACP 会话开放 manage_schedule 工具**
该工具仅交互式 TUI 启用，SDK 默认 false，headless 用户无法使用调度能力。
🔗 https://github.com/github/copilot-cli/issues/5812

**⑩ #2284 [CLOSED] /add-dir 目录权限持久化需求已关闭**
会话级目录白名单无法跨会话持久化的问题（👍 22）今日关闭，或已有方案落地，关注后续 Release 说明。
🔗 https://github.com/github/copilot-cli/issues/2284

**今日关闭的其他值得注意 Issue**：#5028（PR 创建成功却报错）、#4482（permissions-config.json 白名单不生效）、#3823（xhigh 静默降级）、#5630（BYOK 稳定会话 ID）、#5574（`-p` 模式无输出时报错）——权限与模型档位相关存量问题批量关闭，推测为近期修复落地。

---

## 4. 重要 PR 进展

今日仅 1 条 PR 更新：

- **#5816 [OPEN] "Dariandawnblixtleo hue patch 1"**（@dariandawnblixtleo-hue）
  无描述、无摘要、无评论，且标题模式疑似随机生成，**高度疑似垃圾/自动生成 PR**，建议维护者标记并关闭。
  🔗 https://github.com/github/copilot-cli/pull/5816

*说明：本日 PR 活动极度低迷（仅 1 条），无实质性代码变更动态。*

---

## 5. 功能需求趋势

| 方向 | 相关 Issue | 趋势解读 |
|---|---|---|
| **ACP / 无头自动化完善** | #5815、#5812、#5604、#5574 | ACP 客户端集成者集中反馈：响应挂起、路由不一致、工具不可用，是当前最迫切的补强方向 |
| **模型档位与路由透明度** | #5814、#5813、#5518、#3823 | xhigh 静默降级 + 无告警事件，用户要求“降级可观测” |
| **BYOK 深度适配** | #5820、#5630 | 思考型模型（Kimi K3.1）与稳定会话 ID，BYOK 用户寻求与官方模型同等的体验 |
| **企业托管与权限策略** | #5807、#5808、#4482 | 托管 hook 语义、权限配置持久化与生效逻辑是企业环境的持续痛点 |
| **新模型接入** | #5803（DeepSeek-V4.1-Flash） | 社区持续要求扩充官方模型/BYOK 列表 |
| **国际化与可访问性** | #5802（泰文字形重叠）、#5805（明暗主题实时切换） | 非英文终端渲染与主题动态适配开始受到关注 |

---

## 6. 开发者关注点

1. **静默降级缺乏可观测性**：推理档位（xhigh→medium）、路由（fusionTier 被忽略）均无警告事件，调试依赖用户主动比对遥测日志，是最集中的不满点。
2. **无头/自动化模式的二等公民待遇**：`--acp` / `-p` 模式在工具启用、路由策略、错误退出码、响应时机上与交互模式行为不一致，自动化管线开发者受影响最大。
3. **身份与会话生命周期**：会话恢复保留旧认证身份（#5799）、prompt cache 复用不完整（#5817），涉及安全与成本双重影响。
4. **权限摩擦**：重复的逐文件确认打断自主工程流程（#5818）、企业策略 allow 被忽略（#5807），权限模型在企业与重度用户两端都有怨言。
5. **Windows 平台开销**：AHP 发现循环造成 WMI/内核高 CPU（#5801），多会话并行的重度用户需留意。

---

*本报告基于过去 24 小时公开 GitHub 数据自动汇总，具体问题状态请以仓库为准。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-20

## 📌 今日速览

OpenCode 发布 v2.6.5，带来可配置的快捷键绑定与侧边栏快捷操作。社区焦点集中在桌面端（Rune）的稳定性问题：macOS Intel 平台 SIGBUS 崩溃、空闲会话被顶置、后台子代理状态卡死等 bug 引发热议。同时，UI 空间利用与权限提示设计成为功能讨论的高频话题。

---

## 🚀 版本发布

### v2.6.5（[Release](https://github.com/anomalyco/opencode/releases)）

- **可配置提示快捷键**：在 Settings › Shortcuts › Prompt 中可重新绑定全部 5 个发送/换行操作，支持 `Mod+Enter` 发送、`Enter` 换行的反转配置（[#73023](https://github.com/anomalyco/opencode/pull/73023)）
- **项目侧边栏操作**：侧边栏新增项目级快捷操作入口

---

## 🔥 社区热点 Issues

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#59387](https://github.com/anomalyco/opencode/issues/59387) [OPEN] **[zen] 免费层问题汇总帖** | 487 条评论、运行近两个月的官方集中反馈帖，覆盖免费额度不重置、版本验证失败等核心付费路径问题，是社区信任度的风向标 |
| 2 | [#72889](https://github.com/anomalyco/opencode/issues/72889) [OPEN] **macOS Intel (x64) 启动即 SIGBUS 崩溃** | 2.6.4 在 Intel 机型上启动崩溃，2.6.3 为最后可用版本，17 条评论，影响桌面端老硬件用户升级 |
| 3 | [#72109](https://github.com/anomalyco/opencode/issues/72109) [OPEN] **权限提示将“Allow once”藏入下拉菜单** | 14 👍，社区质疑 UI 暗示用户授予永久权限，涉及产品伦理与安全设计，反应强烈 |
| 4 | [#63920](https://github.com/anomalyco/opencode/issues/63920) [OPEN] **空闲会话在服务重启后跳至列表顶部** | 已复现（simulated），服务重启会刷新 `time_updated`，破坏会话排序体验 |
| 5 | [#73570](https://github.com/anomalyco/opencode/issues/73570) [OPEN] **后台子代理完成后仍显示 running** | 已复现，job 表状态未收敛导致 web/desktop UI 计时器无限增长 |
| 6 | [#64792](https://github.com/anomalyco/opencode/issues/64792) [OPEN] **Anthropic 协议未规范化重叠 reasoning 片段** | Gemini 3.x 经 Vercel AI Gateway 大多数工具调用轮失败（`reasoning start before end`），会话无法恢复，影响多供应商兼容性 |
| 7 | [#72769](https://github.com/anomalyco/opencode/issues/72769) [CLOSED] **2.6.3 视频预览致 GUI 崩溃** | 已关闭，媒体预览触发界面崩溃且需强杀进程，恢复成本高 |
| 8 | [#58245](https://github.com/anomalyco/opencode/issues/58245) [OPEN] **会话分屏视图（Split View）** | 7 👍，对标 Claude Code Desktop 的多会话并行能力，是长期热门需求 |
| 9 | [#73642](https://github.com/anomalyco/opencode/issues/73642) [CLOSED] **免费额度不重置** | 免费层集中帖的典型案例，升级后仍无法使用，与 #59387 相互印证 |
| 10 | [#73560](https://github.com/anomalyco/opencode/issues/73560) [CLOSED] **Firefox 下 HTTP/1.1 连接饥饿致 UI 卡死** | 已关闭，涉及连接复用策略，Web 端 Firefox 用户体验的关键修复 |

---

## 🔧 重要 PR 进展

1. **[#73654](https://github.com/anomalyco/opencode/pull/73654)** — 修复 terminate 无法停止被后代进程阻塞的 PTY reader（关闭 [#73650](https://github.com/anomalyco/opencode/issues/73650)），Unix PTY 生命周期管理的核心修复
2. **[#73655](https://github.com/anomalyco/opencode/pull/73655)** — 后台子进程占用终端时仍发布 PTY 退出事件（关闭 [#73652](https://github.com/anomalyco/opencode/issues/73652)），与上一 PR 构成组合修复
3. **[#73649](https://github.com/anomalyco/opencode/pull/73649) / [#73646](https://github.com/anomalyco/opencode/pull/73646)** — 两个并行 PR 修复 `automation.update` 静默丢弃未知字段/空更新的问题（#73644）
4. **[#73648](https://github.com/anomalyco/opencode/pull/73648)** — 生态文档新增 `opencode-hermes-panel` 插件（Desktop 2.6.4+ 嵌入本地 Hermes Agent webapp），待合规审查
5. **[#64902](https://github.com/anomalyco/opencode/pull/64902)** — Windows Store 应用的子进程保留在 pipe job 中，修复 Store PowerShell 7 场景下 git/测试命令进程管理
6. **[#64871](https://github.com/anomalyco/opencode/pull/64871)** — 非托管安装（pacman/Nix/手工二进制）收到更新通知而非尝试自安装（关闭 #49660，解决 `/update` 误提示）
7. **[#64937](https://github.com/anomalyco/opencode/pull/64937)** — Code Mode 运行时支持 `toLocaleString` 的 locale 和选项，修复报表/表格本地化格式
8. **[#64932](https://github.com/anomalyco/opencode/pull/64932)** — 阻止代理轮询后台 Code Mode 脚本，改为结束回合后被结果唤醒，显著降低 token 消耗
9. **[#64915](https://github.com/anomalyco/opencode/pull/64915)** — TUI 会话刷新跳过无变化的 transcript 重建（关闭 #63358），多会话场景性能优化
10. **[#64942](https://github.com/anomalyco/opencode/pull/64942)** — MCP OAuth 客户端注册名统一为 `OpenCode`，修复授权服务器显示混乱

> 注：#649xx 系列 PR 多为 11 月遗留的自动化清理关闭项，今日有效活跃 PR 集中在 #736xx（PTY/automation 修复与生态文档）。

---

## 📈 功能需求趋势

1. **UI 屏幕空间利用**（最高频）：聊天区固定宽度、Wide 模式仅 952px（[#73605](https://github.com/anomalyco/opencode/issues/73605)、[#73643](https://github.com/anomalyco/opencode/issues/73643)、[#73647](https://github.com/anomalyco/opencode/issues/73647)、[#5419](https://github.com/anomalyco/opencode/issues/5419)、[#16516](https://github.com/anomalyco/opencode/issues/16516)）——大屏用户持续呼吁可调节/更宽的内容区
2. **设置入口可达性**：多个 Issue 要求侧边栏常驻 Settings 入口（[#73606](https://github.com/anomalyco/opencode/issues/73606)、[#72360](https://github.com/anomalyco/opencode/issues/72360)、[#67266](https://github.com/anomalyco/opencode/issues/67266)）
3. **会话管理增强**：分屏视图（#58245）、归档会话 Tab 与恢复（[#73157](https://github.com/anomalyco/opencode/issues/73157)）、Web/桌面侧边栏功能对齐（#73571）
4. **权限与安全管控**：一次性授权 UI 重设计（#72109）、企业策略禁用内置浏览器/CEF（[#71216](https://github.com/anomalyco/opencode/issues/71216)）
5. **多供应商兼容**：Anthropic Messages 协议对 Gemini 3.x reasoning 流的适配（#64792）

---

## 🎯 开发者关注点

- **桌面端（Rune 2.6.x）稳定性回退**：Intel macOS SIGBUS（#72889）、视频预览崩溃（#72769）、Windows 窗口无边框（#73589），2.6.4 升级路径存在风险
- **免费层信任危机**：额度重置失败问题持续近两个月仍未根治（#59387、#73642），是当前最负面的社区信号
- **后台任务/进程生命周期**：子代理状态卡死（#73570）、PTY 退出事件丢失（#73652/#73650）暴露 process-daemon 层的收尾逻辑薄弱，今日核心 PR 均聚焦此领域
- **集成终端环境污染**：继承 `TERM_PROGRAM` 破坏 Oh My Posh 提示符（[#68013](https://github.com/anomalyco/opencode/issues/68013)），影响重度终端用户
- **Web/Desktop 体验不一致**：功能、布局在两端不同步，跨端使用体验割裂

---

*数据来源：GitHub anomalyco/opencode 过去 24 小时活动 | 生成时间：2026-12-20*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-20

## 一、今日速览

Qwen Code 发布 v0.30.6-nightly 版本，重点修复 Managed Agent 历史外部绑定的安全问题。今日社区动态高度聚焦 **Managed Agent 稳定性与 CI 健康度**——大量 CI 失败报告（含 114 评论的热议 issue）成为主要噪音；同时 @wenshao 密集提交 Web Shell / Serve 相关功能与性能 PR，1.0 Preview 内核（#17045）持续推进中。

---

## 二、版本发布

**v0.30.6-nightly.20261219.ae885622**（[Release](https://github.com/QwenLM/qwen-code/releases)）
- fix(managed-agent): 安全沉降历史外部绑定（[#18023](https://github.com/QwenLM/qwen-code/pull/18023)，by @yiliang114）
- fix(managed-agent): admit se（发布说明截断）

夜间版本节奏正常，本次以 Managed Agent 修复为主。

---

## 三、社区热点 Issues（Top 10）

1. **[#17045](https://github.com/QwenLM/qwen-code/issues/17045)** — 1.0 Preview 循环内核逐步落地 main（P1）
   核心架构工程：将 `v1.0.0-preview` 的 event-driven kernel（单一 `query()` 入口）逐面合并至 main，支持回退开关。是 1.x 路线图的关键跟踪 issue，评论区持续活跃（28 条）。

2. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** — Main CI 失败：无法定位失败测试（已关闭，**114 条评论**）
   今日讨论最热烈 issue。CI 失败但 "no test identified"，多为 main 领先于报告头部的临时性问题，但反复出现暴露了 CI 报告机制的改进空间。

3. **[#21250](https://github.com/QwenLM/qwen-code/issues/21250)** — Managed Agent gate: MySQL AdmissionLock 集成测试失败（仍 OPEN）
   MySQL 上的锁可见性测试失败，涉及真实并发语义，是 Managed Agent 持久层稳定性的重点排查对象。

4. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962)** — Managed Agent per-Turn Session 锁的性能压测提案（19 条评论）
   测量优先方案：多 Session 负载测试定位行锁/连接池饱和点，再收窄 root/tenant 级锁。社区讨论深入，与 #21254 配套。

5. **[#21254](https://github.com/QwenLM/qwen-code/issues/21254)** — 排队输入加入活跃 Turn 时流式回复间暂停超 1 秒（P2）
   用户可感知的延迟 bug，两个构建版本均复现，是 Managed Agent 体验优化的优先项。

6. **[#21297](https://github.com/QwenLM/qwen-code/issues/21297)** — unchanged-read 去根 stub 了 ranged re-read 且无法关闭，非思考模型陷入循环（P2）
   0.28.3 引入的 `read_file` 去重对 `offset/limit` 读取返回占位符，导致弱模型死循环。缺少开关是明显的设计缺口。

7. **[#21268](https://github.com/QwenLM/qwen-code/issues/21268)** — 评估 Bun AOT 加速 CLI/ACP 冷启动并降低内存（P3，13 条评论）
   性能方向的社区关注点：Bun 实验性 AOT 编译器能否缩短 ACP worker 启动时间。

8. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476)** — 拆分 `qwen serve` 为独立包 `@qwen-code/serve`（P1）
   当前 serve 引用了 CLI 包内 197 个模块，拆包属于纯重构但影响 1.x 架构演进，11 条评论跟踪进展。

9. **[#19577](https://github.com/QwenLM/qwen-code/issues/19577)** — VS Code Companion 中支持 `tools.executionSandbox`（已关闭）
   IDE 集成与沙箱能力的交汇点：终端已有的工具沙箱无法在 serve/ACP 模式使用。已解决。

10. **[#19266](https://github.com/QwenLM/qwen-code/issues/19266)** — Windows 下 monitor 丢失 detached cmd.exe（含 SSH）的 stdout/stderr（P2）
    Windows 用户实际痛点，0.29.4 可直接复现。

---

## 四、重要 PR 进展（Top 10）

1. **[#21418](https://github.com/QwenLM/qwen-code/pull/21418)** — Managed Agent 全文检索会话内容 + Web Shell 片段展示
   Java 后端全文搜索 + OpenAPI 契约 + CLI 能力对齐 + Web Shell，+2165 行的大切片（stack on #21417）。

2. **[#21519](https://github.com/QwenLM/qwen-code/pull/21519)** — 双面多租户服务状态与 fleet 运维控制台
   租户侧可观测性与内部运维 API 分离，保持严格租户隔离。

3. **[#21520](https://github.com/QwenLM/qwen-code/pull/21520)** — Daemon/Managed Agent 模型性能监控
   Metrics 页新增 per-route 模型性能对比，解决 daemon 重启后指标丢失问题。

4. **[#21434](https://github.com/QwenLM/qwen-code/pull/21434)** — turn/tool 阶段耗时诊断 + Trace ID 下钻
   Trajectory 计时 Wave 2：只读诊断 API + Web Shell P1 级耗时分解。

5. **[#21416](https://github.com/QwenLM/qwen-code/pull/21416)** — 成本感知的磁盘转录索引缓存 + 中断废弃扫描
   消除大 session 的冷重建风暴，附 A/B 性能证据。

6. **[#21487](https://github.com/QwenLM/qwen-code/pull/21487)** — SessionService 共享 stat 校验的 chats 目录索引缓存
   CLI/daemon 会话 ID 查找复用共享索引，替代反复全目录扫描。

7. **[#21343](https://github.com/QwenLM/qwen-code/pull/21343)** — Inbox Copilot 规模化：多批次规划、同 session PR 合并、可折叠 UI
   突破单次 24 事件的规划上限，面向高并发 daemon。

8. **[#21140](https://github.com/QwenLM/qwen-code/pull/21140)** — follow-up 建议跨 session 加载持久化
   切换/冷加载 session 后建议不再丢失，附桌面/移动前后截图。

9. **[#20101](https://github.com/QwenLM/qwen-code/pull/20101)** — workspace revoke/reload 时等待 worker 清理完成
   修复清理未完成即返回成功的一致性 bug。

10. **[#21410](https://github.com/QwenLM/qwen-code/pull/21410)** — session-scan 预编译覆盖扩展至 x64-darwin/x64-win32
    Rust 辅助工具预编译目标从 4 扩至 6 个平台。

> 另注：今日活跃 PR 几乎全部来自 @wenshao（约 15+ 个大型切片），覆盖 Web Shell、serve、managed-agent 全链路，是当前项目最活跃的贡献者。

---

## 五、功能需求趋势

1. **Managed Agent 稳定性与性能**（最强主线）：锁粒度优化（#20962）、流式延迟（#21254）、大量 MySQL 持久层 CI 失败——企业级多租户部署是当前投入重心。
2. **可观测性/诊断**：阶段耗时分解（PR #21434）、模型性能监控（PR #21520）、daemon 日志查看（PR #21206）、fleet 控制台。
3. **Web Shell 体验**：会话全文搜索、shell 队列、follow-up 持久化、PR triage 批量操作——Web Shell 已成为核心 UI 载体。
4. **性能与冷启动**：Bun AOT 评估（#21268）、session 索引缓存系列 PR。
5. **IDE 集成**：VS Code Companion 沙箱支持（#19577）、code-server 连接问题（#15747）。
6. **架构演进（1.x）**：event-bus 内核落地（#17045）、serve 拆包（#19476）。
7. **核心工具健壮性**：read_file 去根 bug（#21297）、Windows monitor 输出丢失（#19266）、取消 turn 的 hook（#13633）。

---

## 六、开发者关注点（痛点总结）

- **CI 噪音问题**：过去 24 小时 30 条热门 issue 中约半数是 CI 失败报告，"no test identified" 类报告缺乏可操作性，开发者普遍呼吁改进 triage 机制（如 #20732、#21381）。
- **流式响应延迟**：排队输入场景下超 1 秒的回复间暂停直接影响交互体验。
- **工具行为不可控**：unchanged-read 去根缺少开关且破坏 ranged read，弱模型陷入死循环——提示“智能优化”需要逃生门。
- **Windows 平台质量**：monitor 输出丢失、Windows CI 失败（#20832）持续存在。
- **测试不稳定性（flaky tests）**：多个 deflake issue（#21311、#21328、#21454）由 CI Failure Patrol 自动标记，非确定性失败消耗维护带宽。

---

*数据截至 2026-12-20，来源：github.com/QwenLM/qwen-code*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*