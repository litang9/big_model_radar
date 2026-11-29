# AI CLI 工具社区动态日报 2026-11-29

> 生成时间: 2026-11-29 01:14 UTC | 覆盖工具: 7 个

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
**日期：2026-11-29 | 覆盖 7 款主流 AI CLI 工具**

---

## 一、生态全景

AI CLI 工具已从单纯的命令行编码助手演进为覆盖桌面端、移动端、远程控制、托管服务的全平台 Agent 系统，各家的竞争重心正从“对话能力”转向**会话持久化、多设备协作、沙箱安全与企业级治理**。头部玩家（Claude Code、Codex、Gemini CLI）均在经历“功能扩张→回归收敛”的周期，桌面端与 Windows 平台成为质量洼地。同时，社区治理问题（auto-close 机器人、stale 机制）首次成为与技术缺陷同级的热点，反映出用户基数激增后开源维护模式的压力。

---

## 二、各工具活跃度对比

| 工具 | 热点 Issues | PR 动态 | Release | 焦点议题 |
|---|---|---|---|---|
| **Claude Code** | 10 条（含 157👍 信任危机帖） | 10 条（2 关闭，8 open） | 无 | bot 关闭 6000+ issue、Windows 内存泄漏 |
| **OpenAI Codex** | 10 条（59 评论额度帖） | 5 条（均已合入/关闭） | 无 | 12 月额度政策、桌面端回归潮 |
| **Gemini CLI** | 10 条（3 个 P1） | 10+ 条（新开 7 条活跃） | 无 | subagent 可靠性、沙箱安全 |
| **Copilot CLI** | 10 条（6 条为新提） | 0 条 | 无 | 会话恢复、ACP 非交互模式、Entra 认证 |
| **Qwen Code** | 10+ 条（4 个 P1） | 10 条 | **v0.29.0 全线发布** ✅ | 安全绕过漏洞、托管 Agent 体系 |
| **OpenCode** | 10 条（419 评论汇总帖） | 10+ 条（架构级重构集中） | 无（v2.4.2 回填） | 免费额度、跨机器架构、v2 兼容性 |
| **Kimi Code CLI** | 0 | 0 | 无 | 无活动 |

**要点**：Qwen Code 是今日唯一发版方；Gemini CLI PR 活跃度最高（7 条新开）；OpenCode 处于架构重构密集期；Kimi Code 完全静默。

---

## 三、共同关注的功能方向

### 1. 会话持久化与可恢复性（全生态最强共识）
- **Claude Code** #112876（resume 状态显示）、#108975（iOS 中途消息）
- **Copilot CLI** #5612（磁盘转录恢复失败会话）、#2284（持久化目录授权）
- **Qwen Code** v0.29.0 核心特性即 Broker failover 后恢复中断 Turn
- **Codex** #61348（连续工程工作区）、#61773（线程唤醒 API）

**信号**：长时运行 Agent 的“崩溃不死”能力已成各家的竞争主线。

### 2. 团队协作与共享记忆
- **Claude Code** #38536（团队共享记忆，讨论量第一）
- **Codex** #61348（跨产品持久记忆）
- **Gemini CLI** #18287（并行协作 + 共享内存）

**信号**：企业团队场景是下一波付费转化的主战场，个人记忆→组织记忆的演进方向明确。

### 3. Token/上下文成本优化
- **Claude Code** #112264（nonce 导致缓存全量重写，直接增加账单）
- **Copilot CLI** #5607（reasoning tokens 重复计数致过早压缩 19 次/107 分钟）
- **Qwen Code** #15486（P1，pending tool result 重复计数 + 20K pad）
- **Codex** #35300 等暴露 `prompt_cache_key`

**信号**：上下文估算准确性是各工具共同的 P1 级技术债，重度用户的成本焦虑高度一致。

### 4. 沙箱与权限安全
- **Qwen Code** #18621（Deny 规则 9 种绕过，P1 安全漏洞）
- **Codex** #62967（沙箱网络配置被静默覆盖）+ 沙箱 PR 占今日合入大头
- **Gemini CLI** #19873（零依赖 OS 沙箱提案）
- **Copilot CLI** #3655（autopilot 范围蔓延）

### 5. Windows 平台系统性缺陷
- **Claude Code** #94478（每日 200 万 git 进程）+ #94198（6GB/日内核泄漏）
- **Codex** #55812 / #63009（内核池泄漏 + token 泄漏 3GB）
- **OpenCode** 跨机器路径（Windows 盘符/UNC 兼容）

**信号**：NT 内核态资源泄漏在两款工具中独立出现，指向共享的技术根因（可能是 Electron/沙箱/进程管理的组合），Windows 用户需自设定期重启策略。

---

## 四、差异化定位分析

| 工具 | 技术路线侧重 | 目标用户 | 今日独特性 |
|---|---|---|---|
| **Claude Code** | 全平台覆盖（CLI + 桌面 + iOS 远程控制），记忆与团队协作 | 企业开发者、重度 Pro 用户 | 唯一强调移动端 Remote Control 工作流；信任治理危机 |
| **Codex** | 沙箱安全与产品线整合（ChatGPT + Work + Codex） | ChatGPT 订阅生态用户 | 商业政策成为核心议题（12 月额度合并）——唯一被商业决策主导情绪的社区 |
| **Gemini CLI** | Subagent 体系、AST 感知工具链、浏览器 Agent | 开源开发者、技术探索者 | 社区功能提案质量最高（架构级 Epic），但 P1 执行可靠性短板 |
| **Copilot CLI** | ACP 嵌入式集成、微软企业生态（Entra）认证 | GitHub/企业微软生态用户 | ACP 非交互模式是与各家差异最大的集成路线；认证摩擦最集中 |
| **Qwen Code** | 托管 Agent / 多租户 / K8s 服务化 | 服务化部署、私有化场景 | 唯一今日发版；托管 Agent（Managed Harness）路线最深入 |
| **OpenCode** | 跨机器协作、workerd/Cloudflare 边缘运行时 | 开源免费层 + 自托管用户 | 架构最激进（O(1) 内存流式、SQLite blob、Durable Objects），免费额度是最大情绪源 |

---

## 五、社区热度与成熟度

- **Claude Code**：热度最高（issue 编号已达 11 万级），但**成熟度出现信任裂缝**——auto-close 治理失败（PR #112436 被关闭）是全生态最严重的社区健康信号。
- **Gemini CLI / OpenCode**：处于**快速迭代期**，新开 PR 密集、社区提案活跃，但回归 bug 频发，典型成长期特征。
- **Codex**：迭代节奏稳定（bot 批量合入沙箱修复），正进入**稳定性收敛阶段**（今日 PR 无一新功能）。
- **Qwen Code**：发布节奏最规律（preview/nightly/desktop/SDK 全线配套），工程化流程成熟，但自建 CI 基建的运维债在显性化。
- **Copilot CLI**：活跃度中等，issue 增长健康（6 条新提），但 PR 完全静默，透明度较低。
- **Kimi Code CLI**：无活动，生态处于观望/早期阶段。

---

## 六、值得关注的趋势信号

1. **"Agent 可靠性 > Agent 能力"成为分水岭**：四款工具不约而同暴露“误报成功”类问题（Gemini subagent GOAL 误报、Codex MultiAgentV2 审计缺失、Claude Opus 5.5 回退）。对开发者的启示：**终止原因的真实性**应作为工具选型硬指标。

2. **托管化是下一个战场**：Qwen 的 Managed Harness、Codex 的 Work、OpenCode 的 paired machines——CLI 工具正在“长出服务端”。自托管用户需关注 K8s/多租户隔离成熟度（Qwen #18625 的 workspace 泄漏是警示样本）。

3. **成本可观测性是刚需**：缓存重写、压缩过早、审批模型不可配置——用户对“每个 token 去哪了”的知情要求在提高。重度使用者建议监控实际 context 占用 vs 触发压缩的时机。

4. **机器人治理危机值得关注**：Claude Code 的 6000+ issue 批量关闭 + Gemini CLI 社区 PR 疑似被 stale 关闭，说明规模化开源维护正撞上自动化治理的边界。贡献者提交 PR 前应确认仓库的 stale 政策。

5. **对企业选型的建议**：
   - 重度 Windows 环境暂缓押注 Claude Code/Codex 桌面端
   - 需要嵌入式集成 → Copilot CLI（ACP）或 Qwen Code（serve/ACP，但注意 #18621 安全绕过）
   - 追求最新功能与免费额度 → OpenCode / Gemini CLI，但需接受回归风险
   - 稳定性优先 → 等待各家完成当前回归收敛周期（预计 1-2 个版本）

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据来源：github.com/anthropics/skills ｜ 数据截止：2026-11-29

---

## 一、热门 Skills 排行

由于本次抓取的 PR 评论数均为空值，以下按**更新活跃度、关联 Issue 讨论热度和功能影响力**综合排序：

| # | Skill / PR | 功能 | 热点与状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复** — [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 MCP ≥ 2.0：修复 `streamable_http_client` 重命名及自定义 HTTP 头配置 | 解决上游依赖断裂问题（关联 #1668），9–10 月持续更新，**OPEN** |
| 2 | **skill-creator 触发评测修复** — [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离 trigger evals，修复 Windows `select()` 失败及误报 | 直接回应 #556 / #1352 两大热门评测 bug，讨论关联度高，**OPEN** |
| 3 | **skill-creator YAML 解析修复** — [#1997](https://github.com/anthropics/skills/pull/1997) | 修正 `parse_skill_md` 对 frontmatter 标量的解析 | skill-creator 是生态基石，连续多个修复 PR（另见 [#1681](https://github.com/anthropics/skills/pull/1681)），**OPEN** |
| 4 | **webapp-testing 安全加固** — [#1980](https://github.com/anthropics/skills/pull/1980) | 移除 `shell=True`，消除命令注入风险（CWE-78） | 安全主题 PR 中最受关注之一，配套修复 [#1976](https://github.com/anthropics/skills/pull/1976)，**OPEN** |
| 5 | **notion-spec-to-implementation** — [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 Spec 转为 Notion 可执行任务与验收标准 | 6 月提交、10 月仍在更新，是存活最久的新 Skill PR，**OPEN** |
| 6 | **pyxel 复古游戏开发** — [#525](https://github.com/anthropics/skills/pull/525) | Pyxel 游戏的创建、无头运行与帧级验证 | 上游作者本人提交，3 月至今持续跟进，**OPEN** |
| 7 | **docx 可靠性系列修复** — [#1792](https://github.com/anthropics/skills/pull/1792)、[#1734](https://github.com/anthropics/skills/pull/1734) | LibreOffice 超时正确报错、输出校验、孤儿评论检测 | 文档 Skills 使用量最大，bug 修复需求密集（关联 #2018），**OPEN** |
| 8 | **md2video-audio** — [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown 直出带配音的 MP4 视频（Marp + TTS） | "零成本多媒体生成"方向代表，**OPEN** |

---

## 二、社区需求趋势（来自 Issues）

1. **安全与信任边界**（46 评论，最热）— 社区 Skill 冒用 `anthropic/` 命名空间引发信任滥用担忧（[#492](https://github.com/anthropics/skills/issues/492)），配套诉求是官方签名/校验机制。
2. **组织级分发与管理** — 期待 Skill 在组织内直接共享、共享库或分享链接（[#228](https://github.com/anthropics/skills/issues/228)），以及消除插件重复安装（[#189](https://github.com/anthropics/skills/issues/189)）。
3. **触发评测可靠性** — `run_eval.py` 多 worker 下触发率恒为 0 的问题引发大量讨论（[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)），Skill 触发质量成为开发者最关心的工程问题。
4. **上下文效率** — claude-api Skill 单次注入 ~156k token 耗尽上下文（[#1487](https://github.com/anthropics/skills/issues/issues/1487)），呼应 #202 对 skill-creator“说教式冗长”的批评：**Skill 应是操作指令而非文档**。
5. **Agent 记忆与治理** — 紧凑符号化 agent 记忆（[#1329](https://github.com/anthropics/skills/issues/1329)）、三段式推理质量门控（[#1385](https://github.com/anthropics/skills/issues/1385)）、agent 治理安全模式（[#412](https://github.com/anthropics/skills/issues/412)），反映社区对**长时程 agent 可靠性**的兴趣。
6. **Skill 描述规范** — description 应写“何时触发”而非“是什么”（[#2064](https://github.com/anthropics/skills/issues/2064)）。

---

## 三、高潜力待合并 Skills（活跃且 OPEN）

- **#1742 mcp-builder MCP 2.0 适配** — 上游破坏性变更的必修修复，落地概率高。
- **#1997 + #1681 skill-creator 系列修复** — 对应多个高热度 Issue，是评测体系可信度的前提。
- **#2019 xlsx 外部链接误报修复** — 修复 #2013，边界清晰的正确性 bug。
- **#1245 Notion Spec→实现** — 覆盖“spec 驱动开发”工作流空白，存活 4+ 月仍在维护。
- **#525 Pyxel** — 上游维护者提交、带完整验证方案的质量范本。
- **#1950 claude-api pause_turn 文档更新** — 跟随 Python SDK 1.1.0 行为，时效性修复。

---

## 四、生态洞察

**社区最集中的诉求是“Skill 的可信度工程”：从命名空间安全、触发评测准确性到上下文效率——大家已经不缺 Skill，缺的是能安全、精准、轻量地被触发和分发的 Skill。**

---

# Claude Code 社区动态日报
**日期：2026-11-29** | 数据来源：github.com/anthropics/claude-code

---

## 1. 今日速览

今日无新版本发布。社区焦点集中在两大议题：**机器人自动关闭问题的治理**（#87647 揭示超 6000 个带 "has repro" 标签的 issue 被批量关闭，获 157 👍，且相关治理 PR #112436 今日被关闭）以及 **Windows 桌面端性能问题**（git 进程风暴导致每日 6GB 内核内存泄漏）。同时，团队协作类功能需求（共享记忆、共享任务工作区）持续升温。

---

## 2. 版本发布

过去 24 小时无新 Release，省略。

---

## 3. 社区热点 Issues

**① #87647 — 超 6000 个 "has repro" issue 被 auto-close（27 评论 / 157 👍）**
自 2026 年 3 月起，大量已复现、高影响的 bug 被机器人自动关闭，社区对此反应强烈。这是当前信任度危机的核心 issue，直接催生了 PR #112436 和 #112684 的治理尝试。
🔗 https://github.com/anthropics/claude-code/issues/87647

**② #94478 — Windows 桌面端每秒生成约 17 个 git 进程（19 评论）**
每秒 15-20 次 `git.exe` 启动（含 conhost），单日约 200 万个短命进程，并放大内核池泄漏至每日约 6GB。对 Windows 用户影响严重，属于高优先级性能缺陷。
🔗 https://github.com/anthropics/claude-code/issues/94478

**③ #38536 — 功能请求：团队共享记忆（37 评论 / 12 👍）**
当前记忆系统仅限个人，团队知识交接、评审上下文无法跨成员传递。讨论量最高，反映企业团队场景的强烈需求。
🔗 https://github.com/anthropics/claude-code/issues/38536

**④ #95157 — 账号同步插件无法删除（13 评论）**
从桌面端和 claude.ai 移除插件后会自动重现，且 CLI 端不可见，插件生命周期管理存在明显缺陷。
🔗 https://github.com/anthropics/claude-code/issues/95157

**⑤ #108975 — iOS 端消息在回合结束前无法送达 Claude（13 评论 / 7 👍，回归）**
移动端中途打断/补充指令的能力失效，影响 Remote Control 工作流的核心交互。
🔗 https://github.com/anthropics/claude-code/issues/108975

**⑥ #97117 — Opus 5.5 严重 scope creep，任务聚焦能力较 4.6 回退（12 评论）**
在 18 个会话的长项目中，5.5 版本频繁扩展范围、丢失任务焦点，用户被迫切回 4.6。模型质量回归的代表性报告。
🔗 https://github.com/anthropics/claude-code/issues/97117

**⑦ #112264 — Code Mode 事件 nonce 导致 prompt cache 全量重写（6 评论）**
nonce 使用进程级密钥重新生成，每次 resume 都从首个工具结果处重写缓存——直接影响 API 成本，值得计费敏感用户关注。
🔗 https://github.com/anthropics/claude-code/issues/112264

**⑧ #102264 — 要求恢复桌面端新会话页的使用统计面板（4 评论 / 108 👍）**
点赞数第二高的 issue，版本更新后面板被移除引发大量用户不满。
🔗 https://github.com/anthropics/claude-code/issues/102264

**⑨ #94198 — CoworkVMService 非分页池泄漏（9 评论）**
Windows 上的 ntfs.sys/NtFC 泄漏，重启可清除但关机不能，与 #94478 共同构成 Windows 内存问题群。
🔗 https://github.com/anthropics/claude-code/issues/94198

**⑩ #112876 — /resume 选择器应显示会话运行状态（3 评论，昨日新开）**
多会话并行场景下容易重复 resume 同一会话，涉及会话生命周期管理的基础体验改进。
🔗 https://github.com/anthropics/claude-code/issues/112876

---

## 4. 重要 PR 进展

**① #112436 [已关闭] — 不将可复现/高影响 issue 标记为 stale**
尝试让 sweep 机制跳过 `has repro`、`data-loss`、`high-priority` 标签。该 PR 今日被关闭，与 #87647 争议直接相关，治理路径仍不明朗。
🔗 https://github.com/anthropics/claude-code/pull/112436

**② #112684 [OPEN] — stale sweep 加评论 + 单次限 100 条**
要求机器人在标记 stale 时同步发布说明，并限制单次处理量，是 stale 流程透明化的重要一步。
🔗 https://github.com/anthropics/claude-code/pull/112684

**③ #112436 相关工具链 #80508 [OPEN] — auto-close-duplicates 补齐分页**
修复评论和 reactions 读取未分页（默认 30 条）导致重复关闭逻辑误判的问题。
🔗 https://github.com/anthropics/claude-code/pull/80508

**④ #82358 [OPEN] — MCP Guard 插件：MCP 配置安全加固**
响应 `claude mcp get` 明文输出 bearer token 的安全问题（#82351），防止密钥泄漏进会话记录。
🔗 https://github.com/anthropics/claude-code/pull/82358

**⑤ #89404 [OPEN] — 修复 validate-agent.sh 提前中止及误报**
`set -euo pipefail` 与算术表达式交互导致插件校验脚本在警告处即退出，误杀合法 agent 文件。
🔗 https://github.com/anthropics/claude-code/pull/89404

**⑥ #95698 [OPEN] — 修复内置插件 hook 路径未加引号问题**
ralph-wiggum 等 3 个官方插件的 hook 以裸路径注册，修复为经 bash 执行带引号路径。
🔗 https://github.com/anthropics/claude-code/pull/95698

**⑦ #86626 [OPEN] — 为 CLI 添加 bash/zsh/fish 补全脚本**
兼容 macOS 原生 bash 3.2，长期被社区期待的基础 CLI 体验改进。
🔗 https://github.com/anthropics/claude-code/pull/86626

**⑧ #83738 [OPEN] — 修复 `%h` 占位符导致的符号链接损坏**
部分 Linux 安装中 `~/.local/bin/claude` 指向字面量 `%h` 路径而非展开后的 home 目录。
🔗 https://github.com/anthropics/claude-code/pull/83738

**⑨ #94847 [OPEN] — diff 面板仅在存在可列文件时才打开**
首次 Edit/Write 不再弹出空白的 "No tracked changes" 面板，改善 UI 噪音。
🔗 https://github.com/anthropics/claude-code/pull/94847

**⑩ #87077 [OPEN] — 修复 pr-review-toolkit 全部 agent 的无效 YAML frontmatter**
多行对话式 description 未加引号导致 YAML 解析失败、agent 元数据为空。
🔗 https://github.com/anthropics/claude-code/pull/87077

---

## 5. 功能需求趋势

| 方向 | 代表 Issue | 信号强度 |
|---|---|---|
| **团队协作/共享记忆** | #38536（共享记忆）、#112020（任务分配 + GitHub 同步） | 讨论量最高，企业场景刚需 |
| **桌面端 UI 回退不满** | #102264（恢复统计面板，108 👍） | 点赞集中，用户强烈要求恢复 |
| **多会话/会话管理** | #112876（resume 状态显示）、#112254（终端侧会话）、#112914（cwd 键控历史） | 高频新开，反映并行工作流普及 |
| **Remote Control / 移动端体验** | #108975（iOS 中途消息）、#101956（环境无法移除）、#112890 | 跨设备工作流是增长痛点 |
| **权限交互精细化** | #112913（在批准前编辑 Write/Edit 内容） | TUI 可控性需求 |

---

## 6. 开发者关注点

1. **Issue 治理信任危机**：auto-close/stale 机器人已关闭大量有效 bug（#87647，157 👍），而治理 PR #112436 被关闭、bot 生成的 #112684 方向存疑，社区对官方维护响应的信任在下滑——这是当前最需官方表态的问题。
2. **Windows 桌面端系统性性能缺陷**：#94478（进程风暴）+ #94198（内核池泄漏）表明 Windows 平台长期处于二等公民状态。
3. **成本敏感**：#112264 的缓存重写 bug 直接增加 API 账单，prompt cache 完整性是重度用户的核心关切。
4. **模型回归报告持续**：#97117 反映 Opus 5.5 聚焦能力退步，多位用户通过降级模型自保。
5. **插件生态基础质量**：多个 PR（#89404、#95698、#87077）指向同一事实——官方捆绑插件本身的校验和 YAML 问题尚未收敛，插件开发者体验仍粗糙。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-11-29 | 数据来源：github.com/openai/codex**

---

## 📌 今日速览

今日无新版本发布，社区焦点集中在 **12 月 ChatGPT/Codex 合并额度政策** 的持续发酵（#58530 评论已达 59 条，90 👍）以及 **11 月 21 日桌面端更新引发的多项回归 bug**。仓库合入了一批以 copyberry[bot] 为主的沙箱与 UI 修复 PR，重点覆盖 Windows/Linux 沙箱权限策略。

---

## 🚀 版本发布

过去 24 小时无新 Release。

---

## 🔥 社区热点 Issues（Top 10）

1. **[#58530](https://github.com/openai/codex/issues/58530) | 12 月使用限额：请求保留 Plus 用户对 ChatGPT High 与 Codex/Work 的访问**
   最热议题（59 评论 / 90 👍）。用户恳请 OpenAI 在 12 月合并额度政策落地后不要削减 Plus 订阅者的核心能力，牵动大量个人开发者。

2. **[#28058](https://github.com/openai/codex/issues/28058) | 回归：加密的 MultiAgentV2 消息破坏任务审计链路**
   142 👍 的高关注度老问题。消息体加密后本地无法读取子代理任务轨迹，对依赖审计与可观测性的团队影响巨大，持续 5 个月未解。

3. **[#61348](https://github.com/openai/codex/issues/61348) | 功能请求：将 ChatGPT + Work + Codex 打造为连续工程工作区**
   47 评论。用户期望跨会话/跨产品的持久记忆与连续工作流，而非一次性任务，反映社区对“长期工程伙伴”形态的强烈诉求。

4. **[#62943](https://github.com/openai/codex/issues/62943) | [Windows][Work] 11 月 21 日更新回归：权限、执行位置选择器消失，Max 推理档位不见**
   43 评论，是近期桌面端更新回归潮的代表案例，多平台用户均在复现类似问题。

5. **[#62967](https://github.com/openai/codex/issues/62967) | [macOS] Local Work 忽略已启用的网络访问设置，强制注入 `CODEX_SANDBOX_NETWORK_DISABLED=1`**
   沙箱配置被静默覆盖，直接影响需要网络访问的本地工作流，24 条评论持续排查中。

6. **[#37380](https://github.com/openai/codex/issues/37380) [已关闭] | Azure Responses 拒绝空的 functions namespace description（0.147.0 回归）**
   自定义 Azure 提供商用户的高痛点，43 👍。已关闭，对 Azure 集成用户是好消息。

7. **[#62700](https://github.com/openai/codex/issues/62700) [已关闭] | macOS 26.1117.31558 回归：本地 skills 从 slash 菜单消失**
   23 评论，已修复关闭，说明团队在快速响应桌面端回归。

8. **[#63093](https://github.com/openai/codex/issues/63093) | [macOS][Work] 新建聊天时本地/云端运行选择器缺失**
   与 #62943 同源的 UI 回归，中文用户详尽报告，追问“是故障还是有意移除”，反映了用户对产品方向不透明的焦虑。

9. **[#55812](https://github.com/openai/codex/issues/55812) | [Windows] Codex Desktop 触发严重内核非分页池内存泄漏（Tag: NtFc）**
   长时间运行导致系统级内存泄漏，与 #63009（内核 token 泄漏 ~3 GB）共同指向 Windows 沙箱架构的资源管理问题。

10. **[#64238](https://github.com/openai/codex/issues/64238) | 安全检查提示“Extra care for cybersecurity”但不说明触发原因**
    Pro 用户任务被反复中断且无诊断信息，暴露安全拦截机制的透明度缺陷，可解释性诉求强烈。

---

## 🔧 重要 PR 进展

过去 24 小时共 5 个 PR 更新（均已关闭/合入，主要来自 copyberry[bot]）：

1. **[#64416](https://github.com/openai/codex/pull/64416) | Windows 沙箱遵守声明的文件系统权限**
   修复 MXC 卷扩展生成的子授权覆盖目录别名限制的问题，以及 restricted-token 后端误拒合法 workspace 策略的兼容性检查缺陷。直接回应 #58450、#62967 等沙箱权限类反馈。

2. **[#64415](https://github.com/openai/codex/pull/64415) | Linux 沙箱在可写 symlink 别名间保留限制**
   修复 bind mount 排序问题：父挂载晚于子挂载时可能覆盖已应用的 deny mask 和只读挂载。安全相关的重要加固。

3. **[#64422](https://github.com/openai/codex/pull/64422) | 探测 Bubblewrap 前要求已解析的文件系统策略**
   防止在沙箱元数据保护生效前对候选可执行文件做不合规探测。

4. **[#64425](https://github.com/openai/codex/pull/64425) | 远程测试中保持 MCP guardian elicitation fixtures 本地化**
   修复远程执行环境下 Python MCP fixtures 无法访问本地环境的问题，改进测试基础设施。

5. **[#64411](https://github.com/openai/codex/pull/64411) | Agent Command Center 分组标题自适应面板宽度**
   UI 打磨：窄面板下截断过长标题，避免分组信息被裁切。

**趋势观察：** 今日 PR 集中于沙箱安全与测试基建，无一涉及新功能，显示团队正进入稳定性收敛阶段。

---

## 📈 功能需求趋势

- **额度与商业政策**：12 月 ChatGPT/Codex 共享 token 限额是最大情绪源（#58530、#62938），涉及付费用户权益边界。
- **连续工作区与持久记忆**：跨会话、跨产品的记忆连续性（#61348）以及线程唤醒 API（#61773）呼声渐高。
- **Prompt 缓存优化**：GPT-5.6 `prompt_cache_breakpoint` / `prompt_cache_key` 暴露（#35300、#21796、#29377）是多会话编排场景的长期诉求，可显著降低成本与延迟。
- **多代理可观测性**：MultiAgentV2 加密导致的审计链路缺失（#28058）是 subagent 生态的关键堵点。

---

## ⚠️ 开发者关注点

1. **桌面端回归频发**：11 月 21 日更新后，Windows/macOS 双平台出现选择器消失、skills 丢失、沙箱配置被覆盖等多类回归，UI 迭代与质量保障之间的张力明显。
2. **Windows 沙箱资源泄漏**：内核非分页池泄漏（#55812）与 token 对象泄漏（#63009）表明沙箱登录机制存在系统性问题，长时间使用可耗尽系统资源。
3. **错误信息不可解释**：安全拦截（#64238）、模型不支持（#47784）等报错缺乏上下文，用户无法自助排查。
4. **自定义提供商（Azure）兼容性**：wire-level 协议细节（空字段、模型刷新报错）持续困扰企业集成用户，部分已修复（#37380、#22205）。
5. **沙箱权限信任问题**：`exec resume` 绕过 `--sandbox read-only`（#40149，已关闭）等历史问题表明权限边界的可靠性仍是核心关切。

---

*本日报基于 GitHub 公开数据自动汇总，评论/点赞数为截至抓取时的快照。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-11-29）

## 📰 今日速览

今日无新版本发布。Issue 区焦点集中在 **subagent 体系**的可靠性问题上——多个 P1 级 bug 反映子代理挂起、错误上报“成功”状态、缺乏调试上下文等；PR 方面社区活跃度较高，新增一批覆盖 OAuth 安全、MCP 兼容、WSL2 支持的修复，同时 11 月中旬的一批社区 PR 已关闭（多数疑似被 stale 处理）。

---

## 🔥 社区热点 Issues（Top 10）

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) 子代理超 MAX_TURNS 后误报 GOAL 成功**（P1，14 评论）
   子代理达到轮次上限却被标记为“成功”，掩盖了任务中断事实。这是 agent 可观测性核心问题，评论量最高，等待复测确认。

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) 零依赖 OS 沙箱 + 执行后意图路由**（P2，9 评论）
   利用 Gemini 3 原生 bash 能力（grep/sed/awk 链式调用）同时保证安全性的架构提案，effort/large，影响 agent 执行模型设计。

3. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) Generalist agent 无限挂起**（P1，8 评论，👍 8）
   简单操作（如建文件夹）也会挂起最长一小时，用户只能手动禁止 subagent 委派。👍 数最高，痛点极强。

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) AST 感知文件读取/搜索/映射评估**（P2，7 评论）
   评估 AST 工具能否减少 token 噪声、提高读取精度，带动 #22746/#22747 两个子议题，是 agent 效率方向的信号性 Epic。

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) Gemini 不主动使用 skills 和子代理**（P2，7 评论）
   自定义 skill 与 subagent 几乎只在显式指令下触发，暴露了工具选择/路由的系统性短板。

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) browser_agent 会话接管与锁恢复**（P2，6 评论）
   当前 persistent 模式遇浏览器 profile 锁定即 fail-fast，需自动恢复能力，浏览器自动化稳定性需求明确。

7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) Browser Agent 忽略 settings.json 配置**（P2，5 评论）
   AgentRegistry 读到了配置但未生效（如 maxTurns），配置合并链路存在断点。

8. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) browser 子代理在 Wayland 下失败**（P1，4 评论）
   Linux Wayland 环境 browser agent 直接失败，且以误导性的 "GOAL" 终止，与 #22323 同源的终止原因上报问题。

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) 工具数 >128 时触发 400 错误**（P2，3 评论）
   大量 MCP 工具启用时 API 报错，agent 需要更智能的工具作用域裁剪，是 MCP 生态扩展的关键瓶颈。

10. **[#21763](https://github.com/google-gemini/gemini-cli/issues/21763) /bug 报告不含子代理上下文**（P1，2 评论）
    故障排查时无法看到 subagent 内部状态，与 #22323/#21409 共同指向“subagent 可观测性”这一核心主题。

---

## 🔧 重要 PR 进展（Top 10）

**新开 PR：**

1. **[#30519](https://github.com/google-gemini/gemini-cli/pull/30519) 修复 OAuth DCR 回退逻辑**
   MCP 存储令牌被 401/403 撤销后，不再用空 redirect_uris 触发未验证的 OAuth 发现/DCR，改为抛出可操作的 UnauthorizedError。安全相关。

2. **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516) WSL2 图片粘贴修复**（P2，help wanted）
   WSLg 下 Alt+V 粘贴静默失败：剪贴板检测未覆盖 WSL2 + BMP 格式回退，双问题修复。

3. **[#30512](https://github.com/google-gemini/gemini-cli/pull/30512) 沙箱拒绝启发式的 null 判断修正**（P1）
   `exitCode: null`（信号杀死）被误判为非零，导致误入拒绝检测逻辑。XS 级精准修复。

4. **[#30509](https://github.com/google-gemini/gemini-cli/pull/30509) 403 CONSUMER_INVALID 翻译为可操作提示**
   将 GCP 项目缺失的晦涩报错转为“缺少项目”明确提示，修复 #22009。

5. **[#30504](https://github.com/google-gemini/gemini-cli/pull/30504) MCP 透传协议版本与 sessionId**
   McpComplianceTransport 未转发 setProtocolVersion，导致无状态服务器请求失败。

6. **[#30507](https://github.com/google-gemini/gemini-cli/pull/30507) headless 模式中断提示优化**
   SIGINT 中断 MCP 工具调用后，提示“操作可能已生效”，避免 --resume 后模型误判。

7. **[#30513](https://github.com/google-gemini/gemini-cli/pull/30513) A2A 服务器系统级设置加载修复**
   系统默认/覆盖设置此前未参与合并，工具限制被错误保留。

**近期关闭 PR：**

8. **[#30279](https://github.com/google-gemini/gemini-cli/pull/30279) 保留函数调用名的空白**（agent 区）
   带空白前后的函数名导致 400 INVALID_ARGUMENT，修复历史记录中的名称一致性。

9. **[#30277](https://github.com/google-gemini/gemini-cli/pull/30277) 沙箱拒绝检测与环境兼容**（P2）
   容器化/受限环境中的 POSIX 沙箱拒绝检测改进。

10. **[#30267](https://github.com/google-gemini/gemini-cli/pull/30267) 源码安装误判导致意外自动更新**
    源码 checkout 误判为全局 npm 安装，触发后台 `npm install -g`，安装检测逻辑修复。

> ⚠️ 注意：11-13 批次的多个社区 PR（#30268、#30273、#30281 等）在 11-28 集中关闭，多带 `pr-nudge-sent` 标记，部分可能被 stale 机制关闭而非真正合入，贡献者可关注是否需要重新提交。

---

## 📈 功能需求趋势

- **Subagent 体系深化**（最热方向）：挂起修复、终止原因准确性、后台运行（#22741）、并行协作与共享内存（#18287）、本地发现（#18285）、trajectory 分享（#22598）
- **Agent 可观测性与调试**：/bug 上下文、chat share、状态上报真实性
- **AST 感知工具链**：精确读取、代码库映射、token 节约型"surgical reads"（#19561、#22745/46/47）
- **安全与沙箱**：OS 级零依赖沙箱、破坏性命令防护（#22672）、YOLO 模式策略
- **任务管理持久化**：以文件 CRUD 替代 in-context todo，对抗 context rot（#18836）
- **浏览器代理健壮性**：锁恢复、Wayland 支持、配置生效

## 🎯 开发者关注点

1. **Subagent 可靠性是当前最大痛点**：挂起、误报成功、无调试上下文三个 P1 问题叠加，社区已形成明显的信任损耗（“让它别用 subagent 才能干活”）。
2. **状态上报语义混乱**：`Termination Reason: GOAL` 被多个 issue 引用为误导信号，建议统一终止原因规范。
3. **配置生效链路脆弱**：settings.json 的 maxTurns、A2A 系统设置、symlink agent（#20079）等多处配置被静默忽略。
4. **规模化 MCP 用户受限于 128 工具上限**，工具裁剪机制急需改进。
5. **多环境兼容性**：WSL2、Wayland、容器化环境仍有边缘 case 待修复。

---
*数据来源：github.com/google-gemini/gemini-cli | 生成时间：2026-11-29*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-11-29**

---

## 一、今日速览

今日无新版本发布，但社区活跃度依然很高：过去 24 小时内共有 28 条 Issue 更新，其中 6 条为今日/昨日新提（#5612、#5611、#5610、#5609、#5608 等）。焦点集中在三方面：**Agent 会话持久化与可恢复性**、**ACP 非交互模式的路由与内容过滤行为**，以及 **Entra/微软认证在 macOS 上的多个问题**。

---

## 二、版本发布

无。过去 24 小时内无新 Release。

---

## 三、社区热点 Issues

以下 10 条 Issue 值得重点关注（按重要性与热度排序）：

1. **#2284 [OPEN] - 持久化 `/add-dir` 允许目录**（👍 21，评论 4）
   老牌高票需求：`/add-dir` 授权仅限当前会话，重启即失效。多条相关 Issue（#1740、#1409）近期同步关闭，暗示该方向可能已落地或合并处理。
   https://github.com/github/copilot-cli/issues/2284

2. **#5612 [OPEN] - 被中断的 Agent 会话应可从磁盘转录恢复**（今日新提）
   后台会话因编辑器崩溃、模型端点重启等原因进入 `failed/cancelled` 终态后无法复活，即使磁盘上有完整 transcript。这对长时运行 agent 场景是关键可靠性问题。
   https://github.com/github/copilot-cli/issues/5612

3. **#5607 [OPEN] - 推理模型上下文估算重复计入旧 reasoning tokens，导致过早压缩**
   BYOK 推理模型会话在 107 分钟内压缩 19 次，实际上下文占用仅 30-40%。直接影响长会话体验与成本，属于上下文管理核心缺陷。
   https://github.com/github/copilot-cli/issues/5607

4. **#5604 [OPEN] - ACP 模式忽略 `fusionTier=high`，回退 Standard 路由**
   同一 prompt 在 `copilot -p` 走 HydraFusion，`--acp` 却走 `auto_v2`。非交互模式与交互模式行为不一致，对依赖 ACP 的客户端是正确性问题。
   https://github.com/github/copilot-cli/issues/5604

5. **#5602 [OPEN] - ACP：内容过滤拦截后返回 `end_turn` 且无任何消息**
   被过滤的响应让 ACP 客户端看到“正常结束但空回复”，用户完全无法得知原因。错误信号传递缺失。
   https://github.com/github/copilot-cli/issues/5602

6. **#5608 [OPEN] - 辅助审批应允许配置轻量决策模型**
   每次权限审查都调用完整 LLM（消耗 ~0.1 AI credits），即使决策很简单。可配置轻量模型是明确的成本优化需求。
   https://github.com/github/copilot-cli/issues/5608

7. **#3655 [OPEN] - Autopilot 模式“范围蔓延”：自答澄清问题并执行未请求操作**
   Agent 将窄请求扩展为未授权操作，且用户明确 "stop" 后仍继续。这是 agent 自主性边界的经典安全问题，持续未解。
   https://github.com/github/copilot-cli/issues/3655

8. **#5589 [OPEN] - CLI 反复无视 commit 指令（拒绝添加 Co-authored-by 仍被加入）**
   用户三次拒绝命令后模型才应用规则，暴露 context-memory 对用户指令的持久遵循能力不足。
   https://github.com/github/copilot-cli/issues/5589

9. **#5600 / #5611 [OPEN] - macOS Entra 认证两连坑**
   #5600：MSAL keychain 保存失败（错误 -34018），每次会话弹账户选择器；#5611：v1.0.117 登录窗口无法键入/粘贴。微软生态认证在 macOS 上问题集中爆发。
   https://github.com/github/copilot-cli/issues/5600 | https://github.com/github/copilot-cli/issues/5611

10. **#5605 [OPEN] - Copilot App 创建的 Fork PR 无法启用 "Allow edits by maintainers"**
    `maintainer_can_modify` 被静默忽略，且事后 PATCH 也不生效。影响 agent 驱动的开源贡献工作流。
    https://github.com/github/copilot-cli/issues/5605

---

## 四、重要 PR 进展

过去 24 小时内无 PR 更新，本节省略。

---

## 五、功能需求趋势

从本期 Issue 中可提炼出以下社区关注方向：

- **会话持久化与可恢复性**（最热趋势）：持久化目录授权（#2284）、会话目录配置（#1740，已关闭）、中断会话恢复（#5612）、`/rewind` 在 fork 会话中失效（#3285，已关闭）。多个相关 Issue 同日关闭，可能已有整体方案落地。
- **ACP 非交互模式成熟度**：路由不一致（#5604）、内容过滤无反馈（#5602）、MCP config 传递（#1255，已关闭）。ACP 作为嵌入式集成入口的需求快速增长，但其行为与交互模式不一致成为新痛点。
- **上下文与成本效率**：上下文估算重复计数（#5607）、审批决策模型可配置（#5608）、MCP 工具按需加载（#5481）。BYOK 用户对 token 消耗与压缩时机高度敏感。
- **Agent 自主性约束**：autopilot 范围蔓延（#3655）、指令遵循失效（#5589）、沙箱明确授权仍触发 bypass 提示（#5601）。
- **可配置性诉求**：禁用双击 Esc 清空 prompt（#5610）、启动消息措辞澄清（#4475，已关闭）。

---

## 六、开发者关注点

综合本期反馈，开发者核心痛点集中在：

1. **认证摩擦（macOS + 企业环境）**：Entra 登录窗口输入失效、keychain 写入失败、企业代理下语音模式运行时下载失败（#4083，已关闭）——企业用户环境适配仍是重灾区。
2. **权限系统精度不足**：路径 dash/underscore 转换导致 OneDrive 权限死循环（#1409，已关闭）、明确读写授权仍触发沙箱 bypass（#5601）。
3. **Windows 生态细节**：通知 toast 无法聚焦原会话（#5609）、Unicode 路径破坏 Browser Use 插件（#5603）。
4. **上下文/记忆可靠性**：指令遵循失败（#5589）、压缩过早（#5607）、已删除会话仍出现在 chronicle insights（#3811）。
5. **渲染体验**：折叠转录组仍渲染完整命令文本（#5427）、冗长对话回滚导航困难（#4995）。

**观察**：本日多条权限/会话持久化相关 Issue 被关闭（#1740、#1409、#1255、#3285），值得期待下个版本在会话持久化方面的实质改进。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-11-29

## 今日速览

今日无新版本发布，v2.4.2 的 release 回填 PR（#66487）已合入 dev 分支。社区围绕 v2 桌面端与移动端的可用性缺陷持续活跃：免费额度问题汇总帖（#59387）评论已达 419 条，成为最大热点。核心贡献者 @kitlangton 和 @rekram1-node 集中提交了一批围绕跨机器（paired machines）、workerd 运行时与核心数据模型的重构 PR，方向值得关注。

---

## 社区热点 Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) [zen] Free tier 汇总帖** — 419 条评论、31 👍。免费额度不重置、"Free usage exceeded" 等问题是目前社区最集中的抱怨，官方设为唯一反馈入口，说明已影响大量用户。

2. **[#66944](https://github.com/anomalyco/opencode/issues/66944) 插件热重载每次泄漏约 16 MiB 堆内存** — 16 条评论，今日关闭。无论 dispose 超时如何设置，重载本地插件都会稳定增长堆内存，是桌面端长期运行的稳定性隐患，关闭意味着修复在途或已修。

3. **[#51497](https://github.com/anomalyco/opencode/issues/51497) v2 性能问题：每次 LLM 调用重读全量会话历史** — O(n²) 复杂度，长会话性能劣化的根本原因之一，属于架构级问题。

4. **[#56218](https://github.com/anomalyco/opencode/issues/56218) v2 不再支持根命令 `-m provider/model`** — v1→v2 迁移兼容性断点，5 👍 反映影响面较广，工作流被打断的老用户不满。

5. **[#58080](https://github.com/anomalyco/opencode/issues/58080) macOS 本地网络隐私限制阻断后台服务的 LAN 访问** — 需签名 .app bundle 才能解决，是 macOS 15+ 用户的硬性障碍。

6. **[#48411](https://github.com/anomalyco/opencode/issues/48411) 增强执行权限与沙箱机制** — 16 条评论、7 👍，长期开放的功能讨论，安全与易用性的平衡是社区反复争论的焦点。

7. **[#67002](https://github.com/anomalyco/opencode/issues/67002) v2.3.0 更新后 ChatGPT 登录的 6.2 系列模型不可用** — 已关闭，升级引发的模型可用性回归，使用 ChatGPT 订阅的用户受影响。

8. **[#56386](https://github.com/anomalyco/opencode/issues/56386) `opencode run` 用 `$PWD` 而非进程 cwd 解析工作区** — 已复现，影响 systemd、subprocess 等无 shell 场景，今日已有对应修复 PR（#67047）。

9. **[#67030](https://github.com/anomalyco/opencode/issues/67030) Desktop 新 Question UI 自定义输入框无法打字** — 新 UI 回归 bug，且弹窗遮挡用户正在输入的 prompt，交互设计本身也引发质疑。

10. **[#59339](https://github.com/anomalyco/opencode/issues/59339) `doom_loop` 检测器在 v2 中失效** — 权限 schema 保留该字段但无任何断言，重复工具调用可无限循环消耗额度，作者已有实现方案待对齐。

---

## 重要 PR 进展

1. **[#66487](https://github.com/anomalyco/opencode/pull/66487) release: v2.4.2**（已合并）— 将 v2.4.2 的版本号与 changelog 回填到 dev 分支。

2. **[#67047](https://github.com/anomalyco/opencode/pull/67047) fix(cli): `run`/`mini` 使用进程 cwd 而非 `$PWD`** — 直接修复 #56386，消除非 shell 调用场景下的工作区解析错误。

3. **[#67035](https://github.com/anomalyco/opencode/pull/67035) 在配对机器上启用 ripgrep 的 grep/glob** — 修复跨机器场景下 grep/glob 全部失败的问题，并处理 Windows 盘符/UNC 路径，是跨机器功能补全的关键一步。

4. **[#67039](https://github.com/anomalyco/opencode/pull/67039) 统一 Shell 生命周期并以 O(1) 内存流式输出** — 解决跨机器 `outputPath` ENOENT 与 workerd 128MB isolate OOM，架构级重构。

5. **[#67037](https://github.com/anomalyco/opencode/pull/67037) 空闲后台定时器改为按需驱动** — 让 workerd Durable Objects 可休眠，降低空闲 CPU 唤醒，对长驻部署（如 Cloudflare 边缘）意义重大。

6. **[#67038](https://github.com/anomalyco/opencode/pull/67038) 通过 Environment.files 发现 AGENTS.md** — 修复 workspaces 与配对机器上的项目指令发现，避免冷唤醒挂起的沙箱。

7. **[#67016](https://github.com/anomalyco/opencode/pull/67016) 实验性 SQLite blob API** — BlobStore 从散落文件迁移到 SQLite 表，解决生成视频等文件一周后被自动删除的问题。

8. **[#66595](https://github.com/anomalyco/opencode/pull/66595) MCP stdio 服务器初始化拒绝时回退 legacy 协议** — 修复 5 秒探测超时后慢速服务器连接失败的问题。

9. **[#66867](https://github.com/anomalyco/opencode/pull/66867) 明确 worker 版本不匹配被拒绝的原因** — 此前只报 "pro is offline"，现在会提示升级 opencode-worker，显著改善可诊断性。

10. **[#66486](https://github.com/anomalyco/opencode/pull/66486)（已合并）终端支持 DECSCUSR 光标形状转义序列** — Neovim 普通模式的块状光标现在可正确显示，桌面端终端仿真质量提升。

---

## 功能需求趋势

- **跨机器/多设备协作**：配对机器的 grep/glob、AGENTS.md 发现、输出流式化集中进入 PR 阶段，是当前核心开发主线。
- **会话管理体验**：TUI 标签自动分组与子代理会话（#61573）、隐藏 compaction 摘要（#56435）、Home 页项目过滤混乱（#65362）——桌面端会话组织能力被频繁要求改进。
- **可观测性与错误诊断**：多个 Issue 要求透出真实错误详情（MCP 401 丢弃服务器诊断体 #67044、generic HTTP 500 #66993），用户对"generic error"容忍度下降。
- **沙箱与权限模型**：更好的执行权限与沙箱（#48411）+ doom_loop 检测恢复（#59339），安全与防失控是长期方向。
- **移动端与 Web 端成熟度**：iOS /goal 命令 500 错误、Firefox Zen 模态框不可聚焦等，多端一致性需求上升。

## 开发者关注点

1. **免费额度问题仍在发酵**——#59387 已成全库最热 Issue，额度重置失效直接影响 zen 免费层用户的信任。
2. **v1→v2 迁移兼容性**——`-m` 标志被移除（#56218）、行为回归等，说明 v2 破坏面较大，自动化脚本用户首当其冲。
3. **长会话性能**——历史重读 O(n²)（#51497）与 TUI 转录全量重建（#63358）叠加，重度用户的卡顿痛点集中。
4. **内存与稳定性**——插件重载堆泄漏（#66944）、后台服务 ensure 死循环（#64225），桌面端长期运行可靠性仍是短板。
5. **headless/嵌入场景支持不足**——无控制终端时不重布局（#67031，Android/Termux）、`PWD` 依赖（#56386），反映嵌入与容器化部署场景的边缘 case 需要系统性覆盖。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-11-29

## 一、今日速览

Qwen Code 正式发布 **v0.29.0**（含 preview、nightly、Desktop 及 TypeScript SDK v0.1.40 全线配套），核心亮点是 Hosted Harness 在 Broker 故障转移后可恢复被中断的 Turn。安全方面需重点关注：#18621 报告了 Deny 规则与 PreToolUse hooks 存在 **9 种绕过方式**，属 P1 级漏洞。基础设施方面，自托管 Runner hz9 磁盘爆满事故（#18603）暴露了 CI 清理服务缺口。

---

## 二、版本发布

### [v0.29.0](https://github.com/QwenLM/qwen-code/releases)
- **核心改进**：Hosted Harness 在 Broker failover 后可恢复中断的 Turn，待结果与 checkpoint 校验通过后继续原 Turn（[#18455](https://github.com/QwenLM/qwen-code/pull/18455)、#18463）
- **managed-agent**：修复 Harness 替换时 Action parking 状态丢失（[#18453](https://github.com/QwenLM/qwen-code/pull/18453)，by @doudouOUC）
- **kubernetes**：启用双成员配置（feat）

### 配套发布
- [v0.29.0-preview.0](https://github.com/QwenLM/qwen-code/releases) / [v0.29.0-nightly.20261128](https://github.com/QwenLM/qwen-code/releases)：与主线内容一致
- [desktop-v0.29.0](https://github.com/QwenLM/qwen-code/releases)：包含 DingTalk 测试修正与 serve 文档更新
- [sdk-typescript-v0.1.40](https://github.com/QwenLM/qwen-code/releases)：捆绑 CLI 0.29.0

---

## 三、社区热点 Issues（Top 10）

| # | Issue | 关注理由 |
|---|---|---|
| 1 | [#18621](https://github.com/QwenLM/qwen-code/issues/18621) **P1 安全** | 路径/主机/工具 Deny 规则、审批与 PreToolUse hooks 有 9 种绕过方式，例如 path deny 不作用于 MCP 工具。安全边界被系统性击穿，最需立即关注 |
| 2 | [#15486](https://github.com/QwenLM/qwen-code/issues/15486) **P1** | 自动压缩后将 pending tool result 重复计数并加 20K pad，导致 turn 被截断或以 `max_tokens: 1` 发送。长期存在的核心 token 管理缺陷，11 条讨论 |
| 3 | [#18625](https://github.com/QwenLM/qwen-code/issues/18625) **P1** | 多字节身份标识下 Managed schedule 列表泄漏**其他 Workspace 的调度**——`SUBSTRING` 按字符而 `OCTET_LENGTH` 按字节计算导致截断错误，属隔离性/安全问题 |
| 4 | [#18606](https://github.com/QwenLM/qwen-code/issues/18606) **P1** | 外部 Workspace 首次 provision 未完成时 DELETE 无法收尾，悬挂状态影响 managed-agent-server 可靠性 |
| 5 | [#18603](https://github.com/QwenLM/qwen-code/issues/18603) **P1 CI 基建** | hz7–hz11 Runner 缺少 docker-cleanup 服务，hz9 根盘 100% 满（containerd 占 106G），距 ENOSPC 仅几分钟，需人工救火 |
| 6 | [#18629](https://github.com/QwenLM/qwen-code/issues/18629) | Gemini 2.5 Pro/Flash 输出被限 8K 而非 64K——输出表只覆盖 Gemini 3/4，2.5 落入旧版 fallback。同类问题：[#18627](https://github.com/QwenLM/qwen-code/issues/18627) Kimi K3 裸名被限 32K 而非 128K |
| 7 | [#18562](https://github.com/QwenLM/qwen-code/issues/18562) | `/advisor` model picker 向 settings.json 写入含空字节和 URL 的损坏值，导致 advisor 无法初始化。数据破坏型 bug |
| 8 | [#18258](https://github.com/QwenLM/qwen-code/issues/18258) / [#18342](https://github.com/QwenLM/qwen-code/issues/18342) | Main CI 的 Managed Agent gate 与 E2E 测试持续失败（78/51 条评论），MySQL 故障注入门测试不稳定成为近期最大噪音源 |
| 9 | [#18484](https://github.com/QwenLM/qwen-code/issues/18484) | MCP HTTP 401 后成功刷新 token 却拒绝重试，还报误导性的"可能已执行完成"错误——影响 MCP 可用性 |
| 10 | [#15686](https://github.com/QwenLM/qwen-code/issues/15686) | Active Goal 运行期间 Enter 输入和粘贴文本被无限排队，只有 `/goal` 命令能打断——交互体验长期痛点 |

其他值得留意：[#18620](https://github.com/QwenLM/qwen-code/issues/18620) `qwen serve`/ACP 会话下 MCP 和 skill 过滤器失效（安全相关）；[#18595](https://github.com/QwenLM/qwen-code/issues/18595) Vim mode 吞掉 Ctrl+X 导致外部编辑器不可用。

---

## 四、重要 PR 进展（Top 10）

1. [#16661](https://github.com/QwenLM/qwen-code/pull/16661) — 修复被中断的 tool call 拆毁 MCP 连接的问题：abort 后自动重连，避免会话持有死连接。
2. [#16674](https://github.com/QwenLM/qwen-code/pull/16674) — 新增仓库级 `.worktreeinclude` 文件（gitignore 语法），gitignored 本地状态可自动复制到新 worktree，很实用的功能增强。
3. [#16664](https://github.com/QwenLM/qwen-code/pull/16664) — ACP 会话中输出恢复仍截断时正确上报 `max_tokens`，不再静默吞掉截断信息。
4. [#16185](https://github.com/QwenLM/qwen-code/pull/16185) — 媒体类型拒绝消息中明确指出模型名和对应设置，改善可诊断性。
5. [#16522](https://github.com/QwenLM/qwen-code/pull/16522) — 写入工具全部被 deny 时跳过 managed auto-memory 提取，避免必失败的 fork 开销。
6. [#16420](https://github.com/QwenLM/qwen-code/pull/16420) — GitHub 回复在歧义送达结果后不再重发，防止重复回复。
7. [#16570](https://github.com/QwenLM/qwen-code/pull/16570) — Split View 面板显示"滚动到底部"按钮，对齐主视图体验。
8. [#15837](https://github.com/QwenLM/qwen-code/pull/15837) — SDK `initialize` 响应延迟到配置初始化完成后发送，修复竞态。
9. [#16578](https://github.com/QwenLM/qwen-code/pull/16578) — `qwen serve` 对重复 WebSocket 升级拒绝日志限流至每分钟一条，防日志洪水。
10. [#15868](https://github.com/QwenLM/qwen-code/pull/15868) — review 探针失败（非断言失败）保持 inconclusive，避免误判回归覆盖。

注：多个早期 PR（#12912、#11708、#12115 等）进入 stale 状态，社区贡献的维护节奏值得关注。

---

## 五、功能需求趋势

1. **托管/服务化（Managed Agent）**：占据今日 Issue 的绝对主体——Workspace 生命周期、Broker 故障恢复、多租户隔离（#18606、#18618、#18625），与 v0.29.0 的 Harness 恢复特性呼应，明显是当前投入重心。
2. **多模型输出限制准确性**：Gemini 2.5（#18629）、Kimi K3（#18627）接连暴露模型元数据表覆盖不全的问题，社区对第三方模型支持的准确性诉求强烈。
3. **MCP 生态健壮性**：401 重试（#18484）、连接修复（PR #16661）、过滤器在 serve/ACP 下的失效（#18620）——MCP 集成的边界情况集中涌现。
4. **会话/上下文管理**：压缩后 token 估算（#15486）、模型切换后 context window 残留（#15202）、Goal 期间输入排队（#15686）。
5. **开发者体验（DX）**：文档与实际工具链不一致（#18524，npm vs pnpm）、Arch Linux Node 26 兼容（#18601）。

---

## 六、开发者关注点

- **安全绕过风险成最高优先级**：#18621 + #18620 表明权限体系在 MCP、serve、ACP 等非标准路径下存在系统性缺口，建议托管部署用户立即评估暴露面。
- **CI 不稳定拖累节奏**：MySQL 故障门测试反复失败（#18252、#18258、#18352）加上 Runner 磁盘事故（#18603），自建基建的运维债正在显性化。
- **Token/上下文管理是长期痛点**：#15486（P1，11 评论）一个月未解决，直接影响长会话可用性。
- **配置写入完整性**：/advisor 损坏 settings.json（#18562）提示对用户配置写入缺乏校验。
- **SDK 发布流程脆弱**：#18471 记录了 SDK v0.1.37 发布失败，发布自动化需要加固。

**今日建议动作**：升级至 v0.29.0（Harness 恢复显著提升托管可靠性）；若使用 MCP + 权限规则，先审计 #18621 列出的绕过路径。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*