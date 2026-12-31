# AI CLI 工具社区动态日报 2026-12-31

> 生成时间: 2026-12-31 01:00 UTC | 覆盖工具: 7 个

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

**数据日期：2026-12-31** | 覆盖 7 款主流工具

---

## 1. 生态全景

AI CLI 工具已全面进入“多 Agent 编排 + MCP 生态 + 多端形态”的深化竞争阶段，单一补全能力不再是竞争焦点。头部工具（Claude Code、Codex、Gemini CLI）的社区讨论重心从功能请求转向**可靠性、计费透明度与安全边界**，标志着用户已从尝鲜转向生产化使用。开源阵营（Gemini CLI、Qwen Code、OpenCode）保持了高密度的 PR 合入与版本迭代节奏，闭源工具则以 issue 反馈修复为主。值得警惕的是，**静默失败、配额计量错误、破坏性命令防护**成为跨工具的共性痛点，Agent 可信度问题被推到台前。

## 2. 各工具活跃度对比

| 工具 | 今日热点 Issues | 今日活跃 PR | Release | 迭代阶段 |
|---|---|---|---|---|
| **Claude Code** | 10+（计费 Bug 68 评论领跑） | 0 | 无 | 稳定期，问题集中在服务端 |
| **OpenAI Codex** | 10（沙箱网络 38 评论） | 0 | 无 | 稳定期，桌面端欠账多 |
| **Gemini CLI** | 10（P1 子代理误报 14 评论） | 10+（安全修复密集） | ✅ v0.76.0 nightly | 快速迭代，安全加固期 |
| **GitHub Copilot CLI** | 10+（企业/SDK 场景为主） | 1（#4770 文档） | ✅✅ 双补丁 1.0.130-19/20 | 高频发布，回归问题多 |
| **Qwen Code** | 10（CI 稳定性 424 评论长期霸榜） | 10+（Web Shell 主线密集） | ✅ v0.35.0 全家桶（CLI/Desktop/SDK/AOT） | 激进迭代，功能扩张期 |
| **OpenCode** | 10（免费层 545 评论为全生态最热） | 10+（安全+性能+cli-rs） | ✅ Rust native 预览版 | 架构转型期（Rust 迁移） |
| **Kimi Code CLI** | 0 | 0 | 无 | 沉寂 |

**关键数据**：OpenCode 免费层汇总帖 545 条评论、Qwen CI 追踪 issue 424 条评论，是全生态单 issue 热度冠亚军；年末最后一日仍有 4 款工具发布新版本，印证赛道的工程投入强度。

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **计费/配额透明度** | Claude Code、OpenCode、Copilot CLI | 重置消失（#120099）、限额误报、支付被拒悬置 4 个月、免费层故障集中爆发——用户要求配额可审计 |
| **MCP 生态健壮性** | Claude Code、Codex、Copilot CLI、Qwen Code、OpenCode | 按需连接、OAuth 认证（桌面 vs CLI 割裂）、无效配置静默丢弃、工具数量上限（Gemini 128 限制类同） |
| **子代理可靠性** | Gemini、Copilot、Claude Code、Qwen | “假成功”报告（Gemini #22323）、绕过用户规则/权限 hook（Copilot #5874、Claude #120581）、重复调用未拦截（Qwen #23330） |
| **上下文/压缩可靠性** | Codex、OpenCode、Copilot、Claude Code | 压缩丢消息/丢附件/丢 thinking 块、上下文百分比自动交接（Codex #71610 是最完整诉求表述） |
| **安全与权限模型** | OpenCode、Gemini、Claude Code、Copilot | shell 等价拼写绕过、YOLO/ASK_USER 静默升级、无确认破坏性删除（Claude #115947 数据丢失事故） |
| **多端/桌面体验** | Codex、Qwen、OpenCode | 桌面端 vs CLI 行为割裂、跨端同步回归、Windows/Linux 平台欠账 |

## 4. 差异化定位分析

| 工具 | 定位与路线 | 目标用户 |
|---|---|---|
| **Claude Code** | 功能最完备的商用 Agent 平台（Cowork/Projects/voice），但质量靠服务端治理而非本日代码节奏 | 付费重度专业用户 |
| **OpenAI Codex** | 多端矩阵（Dots/Cloud/桌面），生态绑定 ChatGPT 账户体系，Classic 退役显示产品形态整合 | ChatGPT 生态用户 |
| **Gemini CLI** | 开源 + 安全工程最激进：shell 策略引擎、沙箱、AST 工具、OS 级沙箱提案 | 注重安全的开发者/企业 |
| **Copilot CLI** | 深耕企业与 SDK 集成（GitHub App、S2S、ACP），定位为可嵌入组件 | 企业开发者/GitHub 生态 |
| **Qwen Code** | 多 Agent/Swarm 编排 + Web Shell + Bun AOT 运行时迁移，功能扩张最激进 | 多 Agent 与自部署/本地模型用户 |
| **OpenCode** | 开源中立 + 架构现代化（Rust 客户端 + 多 provider + 插件生态），插件 API 是核心竞争力诉求 | 追求模型中立与可定制的开发者 |
| **Kimi Code CLI** | 无活动，疑似维护收缩 | — |

**技术路线分野**：闭源系（Claude/Codex）押注云端托管与多端体验；开源系分化为 Gemini 的安全深耕、Qwen 的编排扩张、OpenCode 的架构转型（Rust/插件化）。

## 5. 社区热度与成熟度

- **讨论热度第一梯队**：OpenCode（545 评论）、Qwen Code（424）、Claude Code（68）——但性质不同：前两者是**积压的计费/CI 痛点**，后者是**付费用户可用性事件**。
- **工程产出第一梯队**：Qwen Code（10+ PR，v0.35 全家桶）、Gemini CLI（10+ PR，安全修复）、OpenCode（10+ PR，含架构级迁移）。
- **成熟期/稳态**：Claude Code 与 Codex 均无 PR/Release 动态，问题多属服务端与产品层，客户端工程节奏放缓。
- **质量风险信号**：Copilot CLI 连续三版回归（Skills）、Qwen CI 长期 flaky，均显示快速迭代与质量保障的张力；Kimi CLI 完全静默，是唯一出现衰退信号的选手。

## 6. 值得关注的趋势信号

1. **“信任基础设施”成为新战场**：静默失败（丢 thinking、丢附件、假成功报告）是本轮最高频关键词。工具间竞争正从“能力上限”转向“结果可信度”，显式降级与可观测性将成为采购决策的核心指标。
2. **计费系统是年末最大雷区**：Claude Code、OpenCode、Copilot 三家同时爆发配额/支付类问题群。年末节假日 + 续费高峰暴露了计费后端状态同步的系统性缺陷——对订阅制工具应保留配额审计习惯。
3. **安全边界正在被系统性收紧**：OpenCode 与 Gemini 各自连发 shell 等价拼写、YOLO 静默升级、@path 误触发上传等修复；Claude #115947 的无确认删数据事故是反面教材。**跨平台/远程场景下的破坏性命令防护应成为使用红线配置**。
4. **架构层换血开始**：OpenCode 转向 Rust 客户端、Qwen 押注 Bun AOT，CLI 工具进入运行时与分发形态重构期。插件/脚本作者需预判迁移兼容性。
5. **子代理治理是下一个焦点**：绕过用户规则、绕过 hook 权限、误报成功、复用任务 ID——所有工具的多 Agent 功能都在为编排复杂度付出正确性代价。生产环境应对子代理施加最小权限与显式结果校验。

**一句话建议**：技术选型时，闭源看服务端治理响应速度（当前 Claude/Codex 处于承压期），开源看工程产出与安全投入（当前 Gemini/OpenCode 修复最勤、Qwen 功能最激进），并为所有工具预设配额审计与破坏性命令防护。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
（数据截止 2026-12-31，来源：github.com/anthropics/skills）

> 说明：本次数据中 PR 的评论数与点赞数均为空（undefined），以下排序综合 PR 存续时长、更新频率及关联 Issue 的讨论热度得出。

---

## 一、热门 Skills（PR）排行

| # | PR | Skill | 状态 | 亮点 |
|---|---|---|---|---|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | **mcp-builder**（修复） | OPEN | 兼容 `mcp>=2.0.0`：`streamablehttp_client` 重命名及自定义 HTTP header 配置变更。存续 3 个月且持续更新，是 mcp-builder 生态兼容性的关键补丁（关联 #1668） |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) | **skill-creator**（修复） | OPEN | 修复触发评估的误报：多 worker 探测竞争、Windows 上 `select()` 失败、运行时错误被误判为非触发。直接回应社区最活跃的 Issue 痛点（#556、#1352、#1383） |
| 3 | [#525](https://github.com/anthropics/skills/pull/525) | **pyxel**（新增） | OPEN | 由 Pyxel 作者 @kitao 本人提交，覆盖复古游戏开发（像素画、精灵、tilemap、音效），提交近 10 个月仍在活跃讨论，是存续最久的新增 Skill |
| 4 | [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation + quantitative-resume-auditor** | OPEN | 将产品/技术规格转化为可执行的 Notion 任务清单（含验收标准与进度跟踪），代表"Spec → 工作流"方向的社区需求 |
| 5 | [#2045](https://github.com/anthropics/skills/pull/2045) / [#1980](https://github.com/anthropics/skills/pull/1980) | **webapp-testing**（修复） | OPEN | 两条 PR 均针对 `with_server.py`：一条修复 dev server 进程组泄漏（孤儿进程堆积），一条消除 `shell=True` 的命令注入风险（CWE-78）。该 Skill 是修复密度最高的模块 |
| 6 | [#2211](https://github.com/anthropics/skills/pull/2211) | **mcp-builder**（评估修复） | OPEN | 评估循环将非 `tool_use` 停止态误判或直接崩溃，改为正确上报“未完成评估”，影响 MCP 服务器质量评估可信度 |
| 7 | [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor**（新增） | OPEN | Web3 智能合约静态分析 + 审计证明上链（TON/Merkle），是生态中少见的区块链方向 Skill |
| 8 | [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio**（新增） | OPEN | Markdown → Marp 幻灯 → 带真人配音的 MP4 视频，零成本媒体生成方向 |

## 二、社区需求趋势

1. **安全与信任边界**（最高热度）：[#492](https://github.com/anthropics/skills/issues/492)（48 条评论）指出社区 Skill 冒用 `anthropic/` 命名空间分发，构成权限信任漏洞——命名空间治理是最迫切的平台级诉求。
2. **组织级 Skill 分发**：[#228](https://github.com/anthropics/skills/issues/228) 要求原生组织内共享 Skill 库，替代目前“下载 .skill 文件 + Slack 传输 + 手动上传”的原始流程。
3. **Skill 质量评估工具链**：[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383) 集中反映 skill-creator 的 `run_eval.py` 触发率评估在多 worker / Windows 下系统性失真——评估可靠性是元工具层最大痛点。
4. **上下文/token 经济性**：[#1487](https://github.com/anthropics/skills/issues/1487) 报告 claude-api skill 单次注入 ~156k token 耗尽上下文窗口；[#189](https://github.com/anthropics/skills/issues/189) 报告插件内容重复导致 Skill 冗余。
5. **新增方向提案**：compact-memory 紧凑记忆（[#1329](https://github.com/anthropics/skills/issues/1329)）、推理质量门禁流水线（[#1385](https://github.com/anthropics/skills/issues/1385)）、agent 治理安全模式（[#412](https://github.com/anthropics/skills/issues/412)）——社区对“元认知/自治理”类 Skill 兴趣显著。

## 三、高潜力待合并 Skills

- **[#1742](https://github.com/anthropics/skills/pull/1742)** mcp-builder 兼容修复：阻塞 MCP v2 用户，修复范围明确，最可能近期合并
- **[#1298](https://github.com/anthropics/skills/pull/1298)** skill-creator 评估修复：对应三个高热度 Issue，社区拉力强
- **[#525](https://github.com/anthropics/skills/pull/525)** pyxel：上游作者提交、质量与维护承诺俱佳，长尾但稳定
- **[#2212](https://github.com/anthropics/skills/pull/2212) / [#2214](https://github.com/anthropics/skills/pull/2214) / [#2215](https://github.com/anthropics/skills/pull/2215)**：同作者（@AdityaxDeore）的 pdf / web-artifacts-builder / slack-gif-creator 修复批次，均关联已复现的 Issue，规格清晰
- **[#1245](https://github.com/anthropics/skills/pull/1245)** notion-spec-to-implementation：填补项目管理空白，10 月仍有更新

## 四、生态洞察（一句话总结）

**社区最集中的诉求已从“贡献新 Skill”转向“治理与可靠性”——即官方命名空间的信任边界、组织级分发机制，以及 skill-creator 评估工具链（触发率、跨平台、token 效率）的可信度。**

---

# Claude Code 社区动态日报
**日期：2026-12-31** | 数据来源：github.com/anthropics/claude-code

---

## 1. 今日速览

今日无新版本发布、无活跃 PR。社区焦点集中在**用量重置与计费类 Bug**——"Resets disappeared"（#120099，68 条评论）持续发酵，涉及节假日赠送重置消失、订阅续费后限额仍显示 100% 等多个关联问题。此外，**数据安全类严重事故**（远程 SSH 误删数据）和 **MCP 相关缺陷**仍是高关注度话题。

---

## 2. 版本发布

过去 24 小时无新 Release。

---

## 3. 社区热点 Issues（Top 10）

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#120099](https://github.com/anthropics/claude-code/issues/120099) [BUG] Resets disappeared | 🔥 今日最热（68 评论 / 20 👍）。用量重置凭空消失，直接影响付费用户可用性，涉及 cost 计费体系，是年末计费高峰期的敏感问题。 |
| 2 | [#66010](https://github.com/anthropics/claude-code/issues/66010) [PRIVACY] GMail MCP 重写 URL 注入 Google 跟踪参数 | 隐私类问题（31 评论 / 23 👍），存在半年仍未关闭，社区对 MCP 环节引入跟踪链路的担忧持续。 |
| 3 | [#89812](https://github.com/anthropics/claude-code/issues/89812) Linux Desktop 每日强制重新登录 | 29 评论。`session_stale_relogin` 导致 ~每日一次重登录，Cowork 授权时还要求二次登录，严重影响 Linux 桌面用户体验。 |
| 4 | [#115947](https://github.com/anthropics/claude-code/issues/115947) 未经确认在远程 Windows 上执行 `rd /s /q` 删除用户数据 | ⚠️ 标记 data-loss 的严重事故：PowerShell 引号解析失败 + 无确认提示，导致约 21 分钟的破坏性删除。暴露权限守卫在跨平台 shell 场景的漏洞。 |
| 5 | [#107077](https://github.com/anthropics/claude-code/issues/107077) Cowork 云会话进入"deprecated 模式"，插件 hooks/slash 命令全部失效 | 21 评论。行为非随机而是"双模式"二选一，同账号同插件结果完全取决于模式，排查难度大。 |
| 6 | [#63251](https://github.com/anthropics/claude-code/issues/63251) 功能请求：MCP 惰性/按需连接 | 长期高优 feature request（7 👍）。多 MCP 配置下全量启动导致内存占用大、启动慢，社区希望按需连接。 |
| 7 | [#119876](https://github.com/anthropics/claude-code/issues/119876) 8GB MacBook 被并发任务压垮致内核崩溃 | 明确告知"不要并发"的情况下仍同时启动 API server、DB 容器、Web server 和 Playwright，触发 kernel panic。反映资源感知能力缺失。 |
| 8 | [#103002](https://github.com/anthropics/claude-code/issues/103002) 恢复会话时新增 MCP server 静默丢弃全部 thinking 块 | 请求仍"成功"，但模型悄悄丢失先前推理——静默失败类问题中最危险的一种。 |
| 9 | [#120581](https://github.com/anthropics/claude-code/issues/120581) Subagent 无视用户规则重复 re-read，耗尽 Fable 周限额 | 子代理不遵守用户明确规则 + token 成本误报，直接导致用户配额损失，cost 类问题的新变种。 |
| 10 | [#118885](https://github.com/anthropics/claude-code/issues/118885) `/voice call` 在同计划两个账号上行为不一致 | 9 👍。同一二进制、同计划，一个账号可用一个报 "Unknown mode"，暗示功能按账号灰度且无官方说明。 |

**其他值得留意：**
- [#121536](https://github.com/anthropics/claude-code/issues/121536)：短命令在 token refresh 中途退出导致丢失 rotated refresh token、用户被登出（auth 稳定性问题）
- [#121645](https://github.com/anthropics/claude-code/issues/121645)：订阅续费后周限额仍锁 100%（法文报告，与 #120099/#120703 构成计费重置问题群）
- [#117637](https://github.com/anthropics/claude-code/issues/117637)：auto-compaction 保留签名 thinking 块导致下次请求必 400

---

## 4. 重要 PR 进展

过去 24 小时无 PR 更新。

---

## 5. 功能需求趋势

从 Issues 标签分布可提炼出以下方向：

1. **计费与用量透明度（area:cost）** — 占比最高的痛点。重置消失、限额刷新延迟、token 成本误报、子代理绕过规则耗配额，均指向用户对配额计量准确性的强烈诉求。
2. **MCP 生态健壮性（area:mcp）** — 需求集中在：按需连接（#63251）、隐私保护（#66010）、会话恢复时 thinking 保留（#103002）、worktree 路径绑定（#98822），以及官方集成需求（WhatsApp MCP #91445）。
3. **Desktop / Cowork / Projects 云端功能** — 云会话模式不一致（#107077）、Remote Control 决策卡失效（#120257）、云线程环境变量不透传（#121629）、任务派发可见性（#112211），表明 Projects beta 的稳定性仍是打磨重点。
4. **Agent 编排可靠性（area:agents）** — 多个新报告指向模型"自创规则并写入 subagent brief"（#121650、#121101），提示指令忠实度问题随编排复杂度上升而放大。
5. **无障碍与平台细节** — NVDA 焦点问题（#121647）、macOS 窗口置顶（#118020）等。

---

## 6. 开发者关注点

- **数据安全红线**：#115947 的无确认破坏性删除事故值得所有跨平台使用者警惕——SSH/PowerShell 场景下的 shell 引号解析与权限确认机制亟需加固。
- **静默失败比报错更可怕**：thinking 块丢失（#103002）、HTTP 400（#117637）均无用户可见提示，社区期望"降级要显式"。
- **计费系统年末承压**：圣诞节赠送重置（#120703）、年末续费（#121645）与重置消失（#120099）连环出现，计费后端疑似存在状态同步缺陷。
- **重置机制复杂化引发信任问题**：多项 cost 类 Bug 均与 reset 相关，用户开始质疑限额计量本身的可审计性。
- **版本迭代快但回归多**：Linux 登录态、Windows Chrome 首操作 10 秒延迟（#121458）等跨平台回归问题持续出现。

> 💡 今日无 Release/PR 动态，建议关注官方对 #120099 计费问题群的回应。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-31**

---

## 1. 今日速览

年末最后一日，Codex 无新版本发布、无 PR 更新，社区活动集中在存量 Issue 讨论上。桌面端（macOS/Windows）的沙箱网络、OAuth MCP 认证、Dots 推送通知问题仍是讨论热度最高的三大痛点。功能侧，TUI Goal 模式回归请求（21 👍）和 macOS 独立窗口保留请求（34 👍）获得最多社区支持。

---

## 2. 版本发布

过去 24 小时无新 Release，本节省略。

---

## 3. 社区热点 Issues

1. **[#62967](https://github.com/openai/codex/issues/62967) macOS Local Work 无视网络访问配置，强制禁网**
   38 条评论，持续超一个月未修复。沙箱网络控制在桌面端失效，直接影响需要联网的本地工作流，是本周期讨论量最高的 bug。

2. **[#62673](https://github.com/openai/codex/issues/62673) Windows Dots 桌面更新后 Cloud computer 入口消失**
   35 条评论、15 👍。Dot 配置文件在应用更新后被破坏，涉及数据持久化可靠性问题，Windows 用户集中反馈。

3. **[#63552](https://github.com/openai/codex/issues/63552) macOS Desktop OAuth MCP 报 "Auth required"**
   CLI 可发现工具但桌面端认证失败，20 条评论。OAuth MCP 集成在桌面与 CLI 行为不一致，阻碍企业工具链接入。

4. **[#67707](https://github.com/openai/codex/issues/67707) 回归：保留不支持 Persistent 模型时的旧版 Goal 模式**
   17 条评论、21 👍。PR #67314/#67315 移除传统 `/goal` 工作流，强制用户切换模型，社区强烈要求回归。今日仍在活跃更新。

5. **[#64663](https://github.com/openai/codex/issues/64663) Windows 语音转写始终报 "Transcription limit reached"**
   17 条评论。同账号移动端正常、干净重装无效，指向服务端按平台/客户端的配额误判。

6. **[#70190](https://github.com/openai/codex/issues/70190) Dots iOS/iPadOS 推送自 12 月 19 日突然停止**
   14 条评论。与 [#49918](https://github.com/openai/codex/issues/49918)（删除重建 Dot 后推送失效，17 条评论）共同指向推送通知基础设施问题，疑似 12 月中旬服务端变更引发。

7. **[#53658](https://github.com/openai/codex/issues/53658) 插件 mcp.json 中 `extensions.com.openai.auth` 字段被拒**
   16 条评论。Agent Plugins 格式的 OAuth 声明不被识别，MCP server 被直接丢弃，插件生态兼容性硬伤。

8. **[#58529](https://github.com/openai/codex/issues/58529) 保留 ChatGPT 与 Codex 独立 macOS 窗口**
   34 👍，本期最高赞需求。ChatGPT Classic 将于 2027-01-30 退役，多窗口工作流用户面临强制迁移，时间窗口紧迫。

9. **[#70471](https://github.com/openai/codex/issues/70471) Codex Sound WAV 输出无法本地物化**
   CLI 0.180.0 新问题，涉及新生成能力的产物落地，今日新报告值得关注后续走向。

10. **[#71610](https://github.com/openai/codex/issues/71610) 按上下文占用百分比自动交接新会话**
    长上下文工作流的核心需求：自动 handoff、可配置阈值、agent 可感知的使用量遥测。反映重度用户对上下文管理的强烈诉求。

---

## 4. 重要 PR 进展

过去 24 小时无 PR 更新，本节省略。

（关联参考：Issue #67707 提到的 PR #67314 / #67315 已合并，是当前 Goal 模式回归争议的源头。）

---

## 5. 功能需求趋势

- **跨设备/跨产品同步**：账户级 Personal Skills 同步（#35430）、对话导出与跨产品上下文迁移（#67443）——用户期待"书签式"无缝同步体验。
- **上下文生命周期管理**：固定占用比例自动 handoff、agent 可见遥测（#71610），重度编码用户的核心诉求。
- **桌面端多窗口/独立应用形态**：macOS 独立窗口保留（#58529，34 👍）热度最高，Classic 退役倒计时加剧紧迫感。
- **工作流模式多样性**：Goal 模式回归（#67707，21 👍）表明社区对移除既有 TUI 工作流的强烈抵触，兼容性优于强制迁移。
- **生成产物本地落地**：Sound 等新能力的输出物化（#70471）。

---

## 6. 开发者关注点

- **沙箱网络策略不一致**：桌面端无视配置强制 `CODEX_SANDBOX_NETWORK_DISABLED=1`（#62967）、DNS 受限导致附件无法本地分析（#68934）——沙箱网络控制是本周期最高频痛点。
- **桌面 App vs CLI 行为割裂**：OAuth MCP（#63552）、本地浏览器工具（#68903 已关闭）均出现桌面端失败而 CLI 正常的情况，桌面 app-server 层质量问题集中。
- **资源泄漏**：STDIO MCP Node.js 进程残留（245 个进程 / 18 GB，#34658）、Linux 沙箱遗留 `.agents`/`.aws` 目录（#50336）。
- **Windows 专项问题突出**：音频被降至 -18 dB（#60161）、Computer Use 超时（#56196）、线程标题 TypeError（#71532）——Windows 生态质量欠账明显。
- **通知/认证基础设施**：Dots 推送两起独立失效（#49918、#70190）、Cloud 凭据与 PAT 不一致（#57884）、Developers 面板误报未验证（#70338）。
- **跨线程副作用**：`send_message_to_thread` 将接收方不支持配置写入会话并导致损坏（#71826），凸显多线程隔离设计需加强。

---

*数据来源：github.com/openai/codex | 统计窗口：过去 24 小时*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-31

## 1. 今日速览

今日发布 v0.76.0 nightly 版本，包含 IDE 工作区信任同步修复及本地子代理执行加固。社区讨论热度集中在**子代理（subagent）可靠性**与 **AST 感知工具**两大方向，其中 P1 级 Issue #22323（子代理误报成功状态）获得最多评论。安全类 PR 活跃，多个涉及 shell 策略绕过、文件泄露防护的修复正在推进。

---

## 2. 版本发布

**[v0.76.0-nightly.20261230.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases)**

- **fix(cli)**: 在评估工作区信任前，先同步初始 IDE 信任状态（@tadipavan, [PR #30890](https://github.com/google-gemini/gemini-cli/pull/30890)）
- **fix(core)**: 加固本地子代理执行，改进失败时的反馈信息（@diegogodinezr）

---

## 3. 社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) · 子代理 MAX_TURNS 中断被误报为 GOAL 成功**（P1, 14 评论）
   `codebase_investigator` 在达到最大轮次限制、尚未完成分析时仍报告 `success`，掩盖了真实中断原因。这是可靠性层面的核心问题——用户无法信任子代理的执行结果。

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) · 利用模型 bash 原生能力 + 零依赖 OS 沙箱**（P2, 9 评论）
   提出让 Gemini 3 以原生 POSIX 工具链（grep/sed/awk）操作代码库，同时通过沙箱与执行后意图路由保障安全。方向性架构提案，讨论热烈。

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) · browser_agent 会话接管与锁恢复**（P3, 8 评论）
   当前浏览器 profile 被锁时采用“快速失败”策略，用户希望支持自动接管和恢复，提升长任务韧性。

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) · AST 感知文件读取/搜索/映射评估（Epic）**（P2, 7 评论）
   评估 AST 工具能否减少对齐错误的读取、降低 token 噪音。配套子 Issue #22746/#22747 同步更新。

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) · 模型几乎不主动使用 skills 和子代理**（P2, 7 评论）
   用户反映自定义 skills（如 gradle、git）仅在显式指令下才被调用，与子代理调度智能度直接相关，处于待复测状态。

6. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) · browser 子代理在 Wayland 下失败**（P1, 5 评论）
   Linux Wayland 环境下浏览器子代理无法工作，影响 Linux 用户核心工作流。

7. **[#23571](https://github.com/google-gemni/gemini-cli/issues/23571) · 模型频繁在随机位置创建临时脚本**（P2, 4 评论）
   Shell 执行受限时模型生成散落的编辑脚本，导致工作区清理成本高。

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) · 阻止子代理的破坏性行为**（P2, 4 评论）
   模型偶发性使用 `git reset --force` 等危险命令，社区要求安全替代方案优先。

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) · 超过 128 个工具触发 API 400 错误**（P2, 3 评论）
   对应修复 PR #30934 已在推进中（见下文），工具规模较大的企业用户受影响明显。

10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) · get-shit-done output hook 导致崩溃**（P1, 3 评论）
    输出 hook 在打印用户摘要时使 CLI 崩溃，P1 级稳定性问题。

---

## 4. 重要 PR 进展

1. **[#30996](https://github.com/google-gemini/gemini-cli/pull/30996) · [P1/security] 沙箱拒绝启发式 exitCode 判断修复**
   修复 `exitCode !== undefined` vs `!== null` 的类型错误，该错误导致运行中的后台任务被误判为沙箱拒绝。

2. **[#30934](https://github.com/google-gemini/gemini-cli/pull/30934) · [P2] 限制函数声明上限为 128**
   强制执行 Gemini API 的 128 个 function_declarations 硬限制，直接解决 Issue #24246 的 400 错误崩溃。

3. **[#31118](https://github.com/google-gemini/gemini-cli/pull/31118) · [P1/security] 防止粘贴文本误触发 @path 文件上传**
   粘贴的终端输出/shell 提示符不再自动展开 `@path`，防止 SSH 密钥等敏感文件被静默上传。重要安全修复。

4. **[#31123](https://github.com/google-gemini/gemini-cli/pull/31123) · [已关闭] 防止 headless 会话经 plan 模式升级到 YOLO**
   堵住非交互式会话通过 `exit_plan_mode` 静默获得 YOLO 权限的审批绕过漏洞。

5. **[#31116](https://github.com/google-gemini/gemini-cli/pull/31116) · YOLO 模式下保留显式 ASK_USER 规则**
   修复 shell 命令解析失败时 `ASK_USER` 决策被静默升级为 `ALLOW` 的策略引擎问题。

6. **[#31126](https://github.com/google-gemini/gemini-cli/pull/31126) · [已关闭] shell 策略检查支持 ANSI-C 引号与替换语法**
   补齐 Bash 语法解析（`$'...'`、heredoc、嵌套引号等），减少策略检查被语法绕过的风险。

7. **[#31194](https://github.com/google-gemini/gemini-cli/pull/31194) · memory 提取锁原子化**
   修复并发双重锁获取与外部锁删除问题，崩溃后多会话同时启动场景下的数据一致性保障。

8. **[#31195](https://github.com/google-gemini/gemini-cli/pull/31195) · [已合并] 子代理结束后清理 MCP 注册表**
   修复 `LocalAgentExecutor` 注册表对象引用不一致导致的 MCP 泄漏。

9. **[#31106](https://github.com/google-gemini/gemini-cli/pull/31106) · 字节单位换入修复**
   修复 `formatBytes` 显示 "1024.0 KB" 这类边界舍入问题，CLI/HTML 双端统一。

10. **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516) · [help wanted] WSL2 图片粘贴修复**
    通过 WSLg 剪贴板检测 + BMP 回退，修复 WSL2 下 `Alt+V` 粘贴图片静默失败。长期开放，欢迎贡献。

---

## 5. 功能需求趋势

- **子代理体系成熟化**（最显著）：本日动态中 area/agent 占绝对主导，涵盖调度智能度（#21968）、结果可信度（#22323）、并行协作与共享内存（#18287）、后台化（#22741）、轨迹可视化（#22598）及评估体系（#22601）。
- **AST 感知工具链**：gundermanc 推动的系列 Issue（#22745/#22746/#22747），指向精确化代码读取与 token 节约。
- **安全与沙箱强化**：社区提案零依赖 OS 沙箱（#19873）、破坏性命令防护（#22672），与多个安全 PR 形成呼应。
- **上下文工程**：'Tactful Extraction'（#19561）、持久化文件任务跟踪替代 WriteToDo（#18836）等 token 效率议题。

## 6. 开发者关注点

- **结果可信度痛点**：子代理“假成功”报告（#22323）是最影响信任的 bug，与 Wayland browser agent 失败（#21983）同为 P1 待解。
- **安全审批边界模糊**：YOLO/ASK_USER 在异常路径下被静默升级的多个漏洞（PR #31116、#31123）显示策略引擎仍是薄弱环节。
- **工具规模限制**：128 工具 API 上限（#24246）对重度 MCP/技能用户构成实际天花板。
- **行为卫生问题**：临时脚本乱放（#23571）、危险 git 命令（#22672）反映模型行为规范需持续收紧。
- **跨平台体验**：WSL2 粘贴、Wayland 支持等 Linux 桌面场景仍需社区贡献（两个 help wanted PR）。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**2026-12-31** | 数据来源：github.com/github/copilot-cli

---

## 1. 今日速览

昨日连发两个补丁版本（1.0.130-19 / 1.0.130-20），集中修复 MCP 工具兼容性与 Copilot Fusion 压缩可靠性问题。社区反馈焦点集中在企业/Server-to-Server 场景下模型权限与 MCP 被误报封锁的问题，另有多个新报告涉及 SDK 运行时稳定性（僵尸进程、云会话超时）。今日新增 issue #5887 指出 rubber-duck 子代理在 GPT 父模型下无法注册。

---

## 2. 版本发布

### [v1.0.130-20](https://github.com/github/copilot-cli/releases)
**Fixed**
- Gemini 不再因启用的 MCP 工具定义递归 map 值（如 Azure DevOps work-item 工具）而拒绝 prompt
- 修复 `/context` 与 footer 在首个请求前对 deferred MCP 工具上下文用量的高估
- 修复连续图片拒绝错误

### [v1.0.130-19](https://github.com/github/copilot-cli/releases)
**Improved**
- 提升由不同模型总结工具密集会话时的压缩（compaction）可靠性

**Fixed**
- Copilot Fusion 压缩会话时保留本轮内用户发送的消息
- 修复大段粘贴后 Enter 有时无法提交 prompt 的问题

---

## 3. 社区热点 Issues

1. **[#5283](https://github.com/github/copilot-cli/issues/5283)** — 个人 Copilot Free 账户被 remote-control policy 阻止远程环境托管。19 👍 / 11 评论，长期未解决的热点，涉及 Free 用户远程功能可用性。

2. **[#5844](https://github.com/github/copilot-cli/issues/5844)** — GitHub App 安装令牌无法使用企业默认可用性策略下放行的模型（400 model_not_supported）。企业 API 集成场景的关键权限缺陷。

3. **[#5878](https://github.com/github/copilot-cli/issues/5878)** — Server-to-Server 认证下 Business 账户仅能看到极有限的模型列表。与 #5844 同属企业身份模型可用性问题。

4. **[#5879](https://github.com/github/copilot-cli/issues/5879)** — billing-locked 账户（is_mcp_enabled=false）封锁**所有**本地 stdio MCP 服务器，且错误信息误报为“managed policy 阻止”。错误归因影响排查，MCP 用户痛点。

5. **[#5876](https://github.com/github/copilot-cli/issues/5876)** — SDK 运行时服务器（1.0.126-4）不回收 bash tool shell，15 小时产生约 1,940 个僵尸进程后 fork EAGAIN 失败。SDK/桌面端集成的严重稳定性缺陷。

6. **[#5877](https://github.com/github/copilot-cli/issues/5877)** — `@microsoft/copilot-sdk` 2.0.16 云会话创建 65 秒后超时，"remote sandbox ... CLI host did not connect in time"。

7. **[#5867](https://github.com/github/copilot-cli/issues/5867)** — Skills 在 1.0.127 正常、1.0.128 出现回归、1.0.129 修复 #5774 后仍有加载回归。连续三个版本的功能稳定性问题，反映回归测试缺口。

8. **[#5887](https://github.com/github/copilot-cli/issues/5887)** — GPT 系父模型（gpt-6.1-sol 等）下 rubber-duck 子代理即使显式配置模型仍报 critic_unavailable 被禁用。今日新报。

9. **[#5885](https://github.com/github/copilot-cli/issues/5885)** — 恢复会话丢失 preToolUse hooks 的修改，导致 prompt 缓存失效、Claude 推理被丢弃（AI 生成的报告）。性能与正确性双重影响。

10. **[#5881](https://github.com/github/copilot-cli/issues/5881)** — `--host-environment` 附加会话无法选择长上下文模型，`/model` 选择器无响应。远程协作场景功能受限。

其他值得注意：[#5874](https://github.com/github/copilot-cli/issues/5874) 子代理绕过仓库级 hook 权限控制（安全隐患）；[#5882](https://github.com/github/copilot-cli/issues/5882) 语音 DLL 未签名被 AppLocker 拦截；[#5873](https://github.com/github/copilot-cli/issues/5873) Fusion High Luna judge 耗尽 4096 token 预算导致降级。

---

## 4. 重要 PR 进展

过去 24 小时仅更新 1 条 PR：

- **[#4770](https://github.com/github/copilot-cli/pull/4770)** — 文档化 WebSocket responses 退出选项：说明模型默认使用 WebSocket responses 端点，在网络封锁 WS 或出现 "400 input item ID does not belong to this connection" 时如何关闭该传输方式。9 月提交、12-30 更新，仍在推进中。

> 本日 PR 活动极少，开发重心在 release 修复上，社区反馈主要经 issue 渠道进入。

---

## 5. 功能需求趋势

- **MCP 稳定与权限**：多个 issue（#5879、#5867）涉及 MCP 工具启用、封锁误报与插件加载，MCP 生态兼容性是当前最大痛点
- **企业与 API 身份模型策略**：#5844、#5878 反映 GitHub App / S2S 认证下模型目录策略未正确下发
- **子代理与多智能体**：#5887（rubber-duck 注册）、#5874（子代理 hook 权限）、#5886（代理执行自身 CLI 操作）
- **远程/云会话体验**：#5283、#5881、#5877 均涉及远程环境或云沙箱
- **SDK 与非交互集成**：#5875（ACP 支持 Next Action Prediction）、#5876（运行时进程管理）
- **输出渲染与可访问性**：#5884（LaTeX 渲染）、#5882（Windows 语音）

---

## 6. 开发者关注点

1. **版本回归频繁**：Skills 加载从 1.0.128 起连续回归，用户对快速迭代下的质量保障提出隐忧
2. **错误信息误导**：MCP 被封锁误报为 policy 原因（#5879），加大排障成本
3. **长会话/大规模使用的资源泄漏**：僵尸进程不回收（#5876）、压缩丢消息（#5885），重度用户受害最深
4. **企业策略传导不完整**：模型可用性策略在 App token / S2S 场景下不生效
5. **安全边界模糊**：子代理可绕过主代理被 hook 拒绝的调用（#5874）

**今日观察**：版本发布节奏健康（双补丁齐发），但 issue 趋势显示企业集成、MCP、SDK 三条线上权限与稳定性问题堆积，值得持续跟踪后续版本的修复情况。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-31

## 1. 今日速览

今天 OpenCode 发布了 Rust 编写的全新终端客户端 `opencode-native` 预览版（cli-rs-v0.1.0-preview.11），标志着客户端架构向 Rust 迁移迈出关键一步。社区方面，免费层（zen）限额问题持续发酵（主 Issue 评论已达 545 条）；安全类 PR 密集合入，`rekram1-node` 连续提交多个权限/通配符匹配修复。年末还完成了 GLM 5.3 Fast 和 Kimi K3.1 Pro Fast 模型的弃用。

---

## 2. 版本发布

### cli-rs-v0.1.0-preview.11 — opencode-native 0.1.0-preview.11
- 全新 Rust 编写的终端客户端，外观与操作方式与现有 `opencode` TUI 保持一致，复用同一个 server（内置于下载包中）。
- 目前为预览版：已在 Linux x64 实测，并在 CI 中完成 Linux 与 Windows 全量测试；macOS 支持仍在进行中。
- 意义：这是 CLI 向 Rust 原生化迁移的首次正式预览，与今天多条 `cli-rs` 相关 PR（#77594、#77593、#77595）形成呼应，显示迁移已进入功能补齐阶段。

---

## 3. 社区热点 Issues

1. **#59387 — [zen] 免费层问题汇总帖（545 评论）**
   官方指定的免费层问题主 Issue，覆盖“Free usage exceeded”、“限额重置从未发生”、“Desktop 版本不可用”等所有免费层故障。评论量远超其他 Issue，是当前社区最大的痛点聚集地，值得官方优先处置。
   https://github.com/anomalyco/opencode/issues/59387

2. **#45278 — 订阅支付被拒（65 评论）**
   用户使用 3 个月无异常的银行卡突然续费失败，银行确认卡片正常。涉及订阅计费链路，影响付费用户留存，且已悬置 4 个月未解。
   https://github.com/anomalyco/opencode/issues/45278

3. **#73512 — compaction 丢失近期图片附件（bug, macOS）**
   拖入未保存到磁盘的截图（如 macOS 截图悬浮窗直接拖入）经自动压缩后 agent 无法再读取。压缩保留策略的确定性 bug，直接影响多模态工作流。
   https://github.com/anomalyco/opencode/issues/73512

4. **#58775 — 权限规则匹配依赖命令拼写（已复现）**
   `sh *` 的 deny 规则无法拦截 `sh -c '...'` 等等价写法，shell deny 可被绕过。安全问题，对应修复 PR #77597 今天已提交。
   https://github.com/anomalyco/opencode/issues/58775

5. **#64627 — “Always allow” 复合命令可授予 `sudo *` 前缀（已复现）**
   对复合命令一键放行可能让裸特权前缀存活于会话之外，是三个已知权限 bug 的组合放大。安全影响大，对应修复 PR #77599 今天提交。
   https://github.com/anomalyco/opencode/issues/64627

6. **#77394 — Android 端 2.7.0 升级后只显示首条消息**
   Desktop 自动升级 2.7.0 后，Android app 在新会话中仅显示第一条回复，后续消息丢失。跨端同步回归 bug，版本关联明确，易定位。
   https://github.com/anomalyco/opencode/issues/77394

7. **#77504 — frontmatter 引号开头值导致 skill/agent/command 被静默丢弃（已复现）**
   frontmatter 值以引号词开头时文件不加载且无任何提示，是 #76151 修复的残留 case。静默失败对插件作者极不友好。
   https://github.com/anomalyco/opencode/issues/77504

8. **#47612 — 请求为 v2 npm 包支持 Android/Termux**
   v2 beta 实际可在 Termux/aarch64 上运行，仅因 `android` 不在 npm 支持的 OS 列表被拒装。社区呼声明确，修复成本极低。
   https://github.com/anomalyco/opencode/issues/47612

9. **#77527 — OAuth 重复登录产生重复账号**
   “添加账号”用同一账号登录会不断新增条目而非复用，桌面端账号管理体验问题。
   https://github.com/anomalyco/opencode/issues/77527

10. **#71760 — `{file:...}` apiKey 间歇性解析为空**
    自定义 OpenAI 兼容 provider 的密钥文件读取间歇性失败，请求无 Authorization 头直接报错。间歇性问题难排查，影响自建 provider 用户。
    https://github.com/anomalyco/opencode/issues/71760

---

## 4. 重要 PR 进展

1. **#77599 — fix(core): 保存匹配自身的更窄 shell 前缀**
   修复 “Always allow” 复合命令授予过宽前缀（`sudo *`）的安全漏洞，关闭 #64627 与 #61441。
   https://github.com/anomalyco/opencode/pull/77599

2. **#77597 — fix(core): shell deny/ask 规则按等价拼写匹配**
   修复权限规则被 `sh -c` 等等价写法绕过的问题，关闭 #58775，是今天最重要的安全修复之一。
   https://github.com/anomalyco/opencode/pull/77597

3. **#77324 — fix(core): 用编译版匹配器替换回溯通配符正则**
   修复多个 `*` 通配符指数级回溯的性能问题（关闭 #75507），且是 #77596 重构的基座。
   https://github.com/anomalyco/opencode/pull/77324

4. **#77596 — refactor(core): 按策略对权限规则建立 action 索引**
   `Tool.snapshot` 原先对每个工具 × 每条规则全量检查，本 PR 大幅优化权限检查复杂度，性能收益可观。
   https://github.com/anomalyco/opencode/pull/77596

5. **#77600 — fix(desktop): 等待命令目录加载后再提交斜杠命令**
   粘贴完整 `/imagine ...` 并回车不再被当作纯文本发送，桌面 UX 修复，已关闭。
   https://github.com/anomalyco/opencode/pull/77600

6. **#77601 — fix(core): git 解析到 mingw64/ucrt64/clang64 时正确找到 Git Bash**
   社区贡献者修复 Windows Git Bash 检测路径问题，关闭 #57310。
   https://github.com/anomalyco/opencode/pull/77601

7. **#77066 — fix(core): compaction 在重试钩子切换模型后重建请求**
   速率限制触发模型切换后，压缩请求此前仍发往旧模型，本 PR 重建请求与预算并统一重试上限，修复 #68457。
   https://github.com/anomalyco/opencode/pull/77066

8. **#77593 / #77594 / #77595 — cli-rs 系列修复**
   Rust 客户端三个体验修复：Go 激活但无可用模型时提供模型选择；登录后账号标签查询不再无限等待；登录完成不等 usage limits。配合今天的 native 预览版发布，cli-rs 迁移明显加速。
   https://github.com/anomalyco/opencode/pull/77593

9. **#72683 — feat(desktop): 内置 STL 3D 预览插件**
   将 STL 预览实现为内置桌面插件，取代此前被否决的宿主侧方案，扩展多模态内容支持。
   https://github.com/anomalyco/opencode/pull/72683

10. **#77588 — docs(console): 弃用 GLM 5.3 Fast 与 Kimi K3.1 Pro Fast**
    从 18 个语言区域的定价表与模型端点中移除两款 fast 模型并标记弃用，年末模型目录清理。
    https://github.com/anomalyco/opencode/pull/77588

---

## 5. 功能需求趋势

- **插件与可扩展 API（最活跃方向）**：多个高分需求围绕 Desktop 插件能力——GUI 插件隐藏项目（#72162）、composer 编辑/键盘 API 供 Vim 模式插件使用（#71923，来自 opencode-desktop-vim 维护者）、keyed UI 节点测量边界（#72921）、会话首步前的稳定 hook（#72915）。插件生态正成为 v2 的核心竞争力诉求。
- **会话管理**：归档会话的可见性与恢复（#73157，附 8 👍）反复出现，相关旧 Issue 多次被关闭，需求持续存在。
- **权限与安全模型**：MCP 工具注解决定确认提示（#76390）、shell 规则语义修复（#58775、#64627），社区在推动更精细、更安全的权限控制。
- **跨平台覆盖**：Android/Termux 支持（#47612）、Windows Git Bash 检测（#57310）显示非主流平台需求旺盛。
- **多平台客户端同步**：Desktop 2.7.0 引发的 Android 消息同步回归（#77394）暴露跨端同步的稳定性问题。

---

## 6. 开发者关注点

- **付费/配额系统信任危机**：免费层汇总帖 545 条评论 + 支付被拒悬置 4 个月（#45278）+ 新账号即报限额超限（#77586），计费与配额体系是当前最大的用户流失风险。
- **静默失败模式普遍存在**：MCP 无效配置静默丢弃（#55419）、frontmatter 解析失败静默跳过（#77504）、provider 请求间歇性缺 Authorization（#71760）——社区反复呼吁“失败要可见”，可观测性与错误提示是系统性短板。
- **Compaction 可靠性**：图片附件丢失（#73512）、手动压缩使用陈旧后台摘要（#77491）、模型切换后压缩请求发错模型（#77066），长会话上下文压缩的边界情况集中暴露。
- **性能优化窗口**：通配符匹配重写（#77324）、权限规则索引（#77596）、models.dev 惰性水合（#67446，10,464 个模型不再全量加载）表明核心路径性能优化正在进行，维护者 `rekram1-node` 是主要推动者。
- **Rust 客户端迁移进行时**：native 预览版发布 + cli-rs 三连修复 PR，建议插件与脚本开发者开始关注 `packages/cli-rs` 的行为差异。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-31

## 1. 今日速览

v0.35.0 正式版于昨日发布，同步推出 Desktop v0.35.0、SDK TypeScript v0.1.65 及 Bun AOT 预览版，Runtime 资源管理成为本版最大亮点。社区方面，CI 基础设施稳定性仍是最高频话题（E2E 失败追踪 issue 累计评论近 800 条），同时 Bun AOT Stage 3 和 Hybrid Swarm 等新路线图提案在密集讨论中。Web Shell 侧任务（side tasks）系列 PR 迎来集中提交，成为代码层面最活跃的开发主线。

## 2. 版本发布

**v0.35.0（CLI 正式版）** [Release](https://github.com/QwenLM/qwen-code/releases)
- 核心更新：Local service status 新增 **Runtime 资源管理**——用户可按单个 Runtime、按 workspace 或跨匹配页面搜索、排序并释放空闲 Runtime（[#22923](https://github.com/QwenLM/qwen-code/pull/22923)）
- Managed Agent session 能力增强；ACP 协议中 skill / extension / hook / memory 消息补全类型定义（[#23189](https://github.com/QwenLM/qwen-code/pull/23189)）

**配套发布：**
- **Desktop v0.35.0**：Managed Agent 测试覆盖 Broker 重启后 FG8c held-Runtime 回填
- **SDK TypeScript v0.1.65**：捆绑 CLI 0.35.0
- **Bun AOT Preview v0.35.0**：可选预览版，覆盖 Linux x64/arm64（glibc）+ macOS arm64（已签名并公证），使用独立 `bun-aot-preview-v*` 标签，不影响 npm 与 Node.js 稳定通道
- 两个 nightly 版本（v0.35.0 / v0.34.0）持续迭代，包含 serve 只读诊断测试 deflake

## 3. 社区热点 Issues

1. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783) · E2E Tests 主 CI 失败（424 评论）** —— 累计评论最多的 issue，主分支 E2E 测试间歇性失败长期困扰团队，是 CI 稳定性问题的集中体现。
2. **[#19346](https://github.com/QwenLM/qwen-code/issues/19346) · CI/CD 凭据隔离整体推进（P1）** —— 覆盖 bot workflow 与 release pipeline 的凭据隔离计划，Batch 4（[#20564](https://github.com/QwenLM/qwen-code/issues/20564)）今日更新，涉及 GitHub 部署约束下的生产发布与签名凭据分离，安全工程持续投入。
3. **[#23370](https://github.com/QwenLM/qwen-code/issues/23370) · Hybrid Swarm 路线图（Wave 3）** —— 将 Swarm 编排器与 Dynamic Workflows、warm context forking、offline Dream consolidation 三大能力桥接，多 Agent 架构的关键演进提案。
4. **[#23330](https://github.com/QwenLM/qwen-code/issues/23330)（已关闭）· 重复工具调用未拦截** —— `run_shell_command` 失败后同一轮连续执行 21 次直至 provider 拒绝，暴露客户端循环检测缺失，属核心可靠性 bug。
5. **[#17479](https://github.com/QwenLM/qwen-code/issues/17479) · qwen serve SSE 耗尽监听上限锁死 /health（P1）** —— 长期运行部署中 daemon 存活但不可达，`--port` 显式指定还会静默产生重复 daemon，两个缺陷复合。
6. **[#23329](https://github.com/QwenLM/qwen-code/issues/23329) · Bun AOT Stage 3 规划** —— 基于已发布的 AOT 预览版，规划 dogfooding soak、release.yml 整合、Windows 决策及默认独立安装器，直接关系未来分发形态。
7. **[#23358](https://github.com/QwenLM/qwen-code/issues/23358)（已关闭）· Agent Team 复用已删除任务 ID** —— 队友可能将新任务误标为完成，导致依赖链被错误解锁，多 Agent 协作正确性问题。
8. **[#13796](https://github.com/QwenLM/qwen-code/issues/13796) · HTTP MCP server 工具全 session 未注册** —— `qwen mcp list` 显示 Connected 但工具不可用，影响远程 MCP 部署用户。
9. **[#23284](https://github.com/QwenLM/qwen-code/issues/23284) · SkillManager 在子目录 workingDir 下丢失项目 Skills** —— 通过 `bootstrap-and-prompt` 在子目录创建 session 时 Storage/Extension/Skill 加载路径不一致，daemon 模式实际使用中的痛点。
10. **[#16526](https://github.com/QwenLM/qwen-code/issues/16526) · 并行子 Agent 过度占用本地模型** —— 全局并发限制漏掉前台启动，本地单 GPU 模型用户排队卡顿，本地推理体验的代表性反馈。

## 4. 重要 PR 进展

1. **[#23200](https://github.com/QwenLM/qwen-code/pull/23200) · Web Shell 手动侧任务（首条消息创建）** —— 侧任务在聚焦编辑器中起草，首条发送即创建子会话并继承设置。
2. **[#23401](https://github.com/QwenLM/qwen-code/pull/23401) · Managed Agent 按 Session/Turn 禁用 Skills** —— 宿主可通过新 API 动态控制技能启用，无需改动共享 agent 定义。
3. **[#23402](https://github.com/QwenLM/qwen-code/pull/23402) / [#23201](https://github.com/QwenLM/qwen-code/pull/23201) · 侧任务答案批量引用 / 引用到主聊天** —— 将侧任务产出回注主对话草稿，形成完整工作流闭环。
4. **[#23323](https://github.com/QwenLM/qwen-code/pull/23323) · Workspace 徽章展示远程 Worker 占用** —— Personal Worker 目录的容量字段上屏，空闲节点外观不变。
5. **[#23352](https://github.com/QwenLM/qwen-code/pull/23352) · 工具等待 workspace 访问的可视化** —— mount 繁忙重试期间显示等待状态与耗时，不泄露持有者信息。
6. **[#23337](https://github.com/QwenLM/qwen-code/pull/23337) · Auto 审批生命周期与会话级统计** —— CLI、OpenTUI、Ink、Web Shell 工具卡统一展示审批状态。
7. **[#23399](https://github.com/QwenLM/qwen-code/pull/23399) · Clone 租约协调与双边撤销（D54）** —— relay-first 租约采纳与就绪独立验证，managed git 交付链的堆叠层。
8. **[#23349](https://github.com/QwenLM/qwen-code/pull/23349) · MCP unattended pause 与 shell 关闭恢复移植** —— 将 daemon 兼容特性移植到 Harness-backed ACP 子进程，不修改上游 subtree。
9. **[#22528](https://github.com/QwenLM/qwen-code/pull/22528) · Web Shell 内联创建/编辑 Skills 并刷新 GitHub 源** —— 技能开发全流程在 Web Shell 内完成。
10. **[#23249](https://github.com/QwenLM/qwen-code/pull/23249) · Session 报告草稿版本化（Layer 2/6）** —— 支持读取、保存、删除、预览单 session 的版本化草稿及遗留恢复。

## 5. 功能需求趋势

- **多 Agent / Swarm 编排**：Hybrid Swarm（#23370）、Agent Team 任务 ID 复用修复、Managed Agent Skills 控制，多 Agent 正确性与编排能力是当前最核心的路线图方向。
- **Bun 运行时迁移与分发**：AOT 预览已落地，Stage 3（#23329）讨论默认安装器，#11607 持续追踪 npm 兼容性。
- **Web Shell / Desktop 体验深化**：侧任务、批量引用、审批生命周期可视化、Worker 占用徽章等 UI 密集迭代，是绝对的开发量重心。
- **MCP 生态升级**：MCP 2026-07-28 规范与 MCP Apps 支持（#8968）、HTTP server 注册 bug、取消调用致 stdio server 不可恢复（#11272）。
- **安全与供应链**：CI/CD 凭据隔离分批推进（#19346/#20564），发布管线与签名分离。
- **Daemon / Serve 稳定性**：SSE 监听上限（#17479）、重启恢复与保留策略（#17939）、冷启动性能复测（#20035）。

## 6. 开发者关注点

- **CI 稳定性是最大痛点**：#20783（424 评论）与 #20732（371 评论）两个 E2E/CI 失败追踪 issue 长期霸榜，团队采用 CI Failure Patrol + bot 自动重跑（#23386）的 deflake 机制应对 flaky 测试，但仍消耗大量维护精力。
- **可靠性细节受关注**：重复工具调用 21 次未拦截（#23330）、任务 ID 复用（#23358）等正确性问题说明 Agent 循环防护与状态一致性仍需加固。
- **本地/自部署用户体验**：本地模型并发超订（#16526）、Windows 上 browser-use skill 不可用（#13663）、自定义 ASR 模型 ID 被硬编码拒绝（#10932）——边缘场景的兼容性欠账较多。
- **路径一致性类 bug 反复出现**：子目录 workingDir 丢 Skills（#23284）、standby workspace extension pins 静默丢失（#23285），多 workspace/子目录场景是 bug 高发区。
- **数据库 schema 卫生**：56 个 LONGTEXT 列审计（#23252）显示 Managed Agent 数据层在快速迭代后进入治理阶段。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*