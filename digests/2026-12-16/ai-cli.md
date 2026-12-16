# AI CLI 工具社区动态日报 2026-12-16

> 生成时间: 2026-12-16 09:11 UTC | 覆盖工具: 7 个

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
**日期：2026-12-16 | 数据来源：GitHub 各官方仓库过去 24 小时动态**

---

## 一、生态全景

AI CLI 工具已全面进入 **"Agent 工作流时代”**：各工具的社区讨论重心从基础命令补全转向 subagent 编排、异步任务、跨会话持久化等复杂场景。**用量与计费透明度成为全行业头号痛点**，Claude Code 和 Codex 同期出现配额消耗异常报告，付费用户对计量口径的不信任正在累积。模型层竞争（GPT-6.3 Astra 默认化、DeepSeek V4.1 Flash 集成）与平台层演进（MCP 协议深化、插件/技能可移植化）并行推进。闭源厂商靠 Issue 反馈驱动、开源项目靠 PR 竞速修复，两种社区模式泾渭分明。

---

## 二、各工具活跃度对比

| 工具 | 热点 Issues（Top 10 评论/👍） | PR 更新 | Release | 今日焦点 |
|---|---|---|---|---|
| **Claude Code** | 最高热度：#34229（757 评论/818👍）；新热点 #116200 限额异常 | 仅 1 条（闭源模式） | v2.1.348 | 限额消耗异常、hooks 附件能力 |
| **Codex** | #58530（153 评论/191👍，官方回应） | **10+ 条，copyberry[bot] 高频合入** | rust-v0.178.0 正式版 + 2 条 alpha | 容量故障、配额合并争议 |
| **Gemini CLI** | 均较低（最高 9 评论），但 Issue 量大（50 条/日更新） | **10 条，含 2 个 P1** | v0.76.0 nightly | Subagent 路线图（Epic→Sprint） |
| **Copilot CLI** | #5611（16 评论/4👍） | 0 条 | **3 个补丁版本**（v1.0.128 系列） | 认证问题、Agent Plugins 1.1 |
| **OpenCode** | #55378（20 评论）；#8689（29👍 长期需求） | 10+ 条，竞速修复 | 无 | DeepSeek 空响应、Desktop 稳定性 |
| **Qwen Code** | #14724（**786 条评论**，CI 长期债务） | 10 条，多数已合并 | v0.30.3（CLI+Desktop 同步） | 托管多租户架构、Web Shell UX |
| **Kimi Code CLI** | — | 0 | 无 | 无活动 |

**要点**：Codex PR 活动最活跃；Qwen/Claude 各有一个 786/757 评论的“霸榜”长期 Issue；Copilot 发版节奏最密集；Kimi Code 今日静默。

---

## 三、共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **1. 用量/成本透明度**（最热） | Claude Code、Codex、OpenCode、Qwen | Claude #116200 与 Codex #67784 均报告 12 月起配额消耗异常加快（10-20 分钟耗 50%+）；Codex #58530 反对 Chat/Codex 配额合并；OpenCode 要求模型价格显示与防止隐性 "max" 推理档位；Qwen #19337 要求订阅额度展示 |
| **2. Subagent/Agent 编排** | Gemini CLI、Claude Code、Qwen、Copilot | Gemini 70% Issue 围绕 subagent（异步、可恢复、A2A 认证）；Qwen 关注 hook 与子代理上下文传递；Copilot 推出 Agent Plugins 1.1 可移植 hooks/skills |
| **3. MCP 生态健壮性** | Gemini CLI、Codex、Qwen、Copilot | Gemini 修复 MCP 静默挂起 10 分钟、密钥泄漏到磁盘；Codex 合入 MCP 异步任务与混合输出；Qwen 修复 MCP trust 边界绕过（P1 安全）；Copilot 社区要求优先调用 WebMCP 工具 |
| **4. 多模型/模型生命周期管理** | Codex、Copilot、OpenCode | Codex 默认切换 GPT-6.3 Astra；Copilot 修复模型退役自动切换（gpt-5.5 已退役）；OpenCode 深度绑定 DeepSeek V4.1 Flash 并暴露兼容性 bug |
| **5. 上下文/Token 经济** | Gemini CLI、OpenCode、Qwen | Gemini "Tactful Extraction"（36.6k/轮基线）；Qwen 预压缩与缓存命中优化；OpenCode compaction 检查点转义 |
| **6. Windows 平台等权** | 全部有 Windows 专项问题 | Codex 沙盒 ACL/EFS 加密；Copilot Credential Manager 泄漏；OpenCode 字体渲染卡顿；Claude 桌面端回归；Qwen 更新脚本死循环 |

---

## 四、差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | Hooks 自动化、全屏 TUI 交互打磨、企业安全（可信设备） | 重度付费专业开发者/团队 | 闭源发布 + Issue 反馈驱动；单一模型深度优化 |
| **Codex** | Feature policy 管控体系、企业级策略执行、非交互参数化（`--effort` 等） | 从 Plus 到 Pro 500（$2000 档）的全价位段 | Rust 重写、GPT-6.3 Astra 默认化、alpha 快速迭代 |
| **Gemini CLI** | Subagent 矩阵、零依赖 OS 沙箱、Remote Agents/A2A | 开发者 + 企业远程协作场景 | 开源、Epic→Sprint 系统化路线图、模型 bash 亲和力设计 |
| **Copilot CLI** | 企业身份集成（Entra/M365）、远程/移动会话、插件可移植 | GitHub 生态企业用户 | 紧贴 GitHub 账号体系与组织策略，多模型（含第三方 deepseek） |
| **OpenCode** | 多模型接入、成本控制、开源可复现构建 | 价格敏感、模型自由的开发者 | Bun/TS 技术栈、模型无关、社区竞速修复 |
| **Qwen Code** | 托管多租户架构、Web Shell 嵌入 API、平台化部署 | 嵌入式宿主/平台集成方 | serve 包拆分、SDK + daemon 架构，明显向 B2B 平台演进 |

---

## 五、社区热度与成熟度

- **高热度 + 成熟期**：**Claude Code**（单 Issue 818👍 的用户基数）、**Codex**（官方正面回应用户反馈，PR 合入最频繁）——两者均为闭源，社区只能“发声”不能“贡献”
- **高热度 + 快速迭代期**：**Gemini CLI**（Issue 更新量最大但单条热度低，路线图最系统化）、**Qwen Code**（版本节奏稳定，但 786 评论的 CI 债务显示工程管理跟不上规模）
- **中等热度 + 修复响应极快**：**OpenCode**（Issue 当天即有修复 PR 竞速，开源社区模式的典型优势；但 Desktop 口碑承压出现“下架”诉求）
- **密集发版 + 集中痛点**：**Copilot CLI**（一天三补丁，但认证问题占 Issue 的 40%+，Windows 侧尤其严重）
- **观察期**：**Kimi Code CLI** 今日零活动

---

## 六、值得关注的趋势信号

1. **计量口径信任危机是行业级风险信号**。Claude Code（12/10 前后）与 Codex（12 月起）**几乎同期**出现配额消耗异常报告，或与大模型服务端计费/限流策略变更相关。对开发者的建议：留存本地 token 用量数据，重度用户考虑多工具分摊风险。

2. **Agent 治理与安全成为新的架构战场**。Codex 的 FeaturePolicy/Audience 体系、Qwen 的 MCP trust 边界修复、Gemini 的 OS 沙箱设计、Claude 的可信设备与 agent 冲突——共同指向：**agent 自主性越强，权限管控体系越关键**。当前多数工具的 trust/沙箱边界仍存在可绕过漏洞。

3. **“状态移出上下文”成为 token 经济共识**。Gemini 的任务追踪文件化、Qwen 的预压缩、OpenCode 的 compaction 检查点、Claude 用户要求的“活计划”工件——长任务的外置化持久状态是各团队不约而同的方向。

4. **MCP 从“能连”进入“连得稳、连得安全”阶段**。密钥泄漏、静默挂起、trust 逃逸等问题的集中修复说明 MCP 用户基数已足够大，协议边界的正确性审计将是 2027 年的重点。

5. **商业模式分化明显**：闭源工具靠订阅分层变现并遭遇配额争议，开源工具（OpenCode/Qwen）则通过模型自由度和成本可控性吸引用户。**Claude 和 Codex 的配额不满正在为开源替代创造迁移窗口**。

6. **Windows 是全行业的二等公民**。七个工具中六个存在 Windows 专项未解问题，Windows 重度用户在选型时应重点评估各工具的平台成熟度。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
*数据截止：2026-12-16 · 来源：anthropics/skills*

---

## 一、热门 Skills 排行（按社区关注度）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **mcp-builder 修复**（#1742）| 适配 mcp>=2.0 的 `streamable_http_client` 重命名及自定义 header 配置 | MCP 生态升级导致旧 API 失效，是工具链兼容性刚需 | OPEN |
| 2 | **skill-creator 触发评估隔离**（#1298）| 修复触发评估的假阴性：Windows `select()` 兼容、worker 竞争 | 对应 #556/#1352 等多个高热度 Issue，评估可信度是核心痛点 | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor**（#1245）| 将产品/技术 Spec 转换为 Notion 实施任务，含验收标准和进度追踪 | 工作流自动化方向最受期待的新增 Skill 之一 | OPEN |
| 4 | **pyxel 复古游戏开发**（#525）| Python 复古 2D 游戏构建、调试与试玩 | 持续 9 个月仍在更新（至 12-13），长尾维护意愿强 | OPEN |
| 5 | **webapp-testing 安全修复**（#1980）| 移除 `shell=True`，消除命令注入风险（CWE-78）| Skill 脚本安全性问题，呼应 #492 信任边界讨论 | OPEN |
| 6 | **proofcore-contract-auditor**（#1771）| Solidity/Rust 合约静态分析 + TON 链上审计公证 | Web3 场景 Skill；需注意其商业协议属性 | OPEN |
| 7 | **md2video-audio**（#1703）| Markdown 一键生成带真人配音的 MP4 视频 | "零成本多媒体内容生成"是新兴方向 | OPEN |
| 8 | **document-typography**（#514）| 排版质量控制：孤行、寡行、编号对齐 | 解决 AI 生成文档的普遍通病，通用性极强 | OPEN |

---

## 二、社区需求趋势（Issues 提炼）

1. **触发与评估可信度**：skill-creator 的 `run_eval.py` 触发率系统性为 0（#556, 13 评论；#1352, 6 评论），说明社区正把 Skill 评测当作工程化基础设施对待。
2. **Skill 分发与治理**：`anthropic/` 命名空间下社区 Skill 冒充官方，构成信任边界风险（#492，**46 评论，全场最高**）；组织内 Skill 共享是高频诉求（#228, 17 评论）。
3. **上下文效率**：`claude-api` Skill 一次性注入 ~156k token 耗尽上下文（#1487），插件重复安装加剧浪费（#189）——轻量化是明确方向。
4. **质量与治理类新 Skill**：Reasoning Quality Gate 三道质检管线提案（#1385）、agent-governance 治理模式（#412）、compact-memory 紧凑符号记忆（#1329）。
5. **跨平台与健壮性**：Windows 兼容问题反复出现（#1120、#1298），提示 Skill 脚本的工程质量短板。

---

## 三、高潜力待合并 Skills

- [#1742 mcp-builder 修复](https://github.com/anthropics/skills/pull/1742) — 修复上游库破坏性变更，合并动机最强
- [#1298 skill-creator 评估修复](https://github.com/anthropics/skills/pull/1298) — 直接回应 #556/#1352 两个高热度 Bug
- [#2019 xlsx 外链定义名修复](https://github.com/anthropics/skills/pull/2019) — 修复 #2013，精确且低风险
- [#1997 YAML frontmatter 解析修复](https://github.com/anthropics/skills/pull/1997) — 元数据准确性问题，影响 Skill 触发描述
- [#1792 docx LibreOffice 超时报错](https://github.com/anthropics/skills/pull/1792) — 静默失败的典型修复
- [#2108 文档 Skills 快照状态说明](https://github.com/anthropics/skills/pull/2108) — 澄清同步机制（`~/.claude/skills/synced/`），低摩擦易合并

---

## 四、生态洞察

**社区最集中的诉求是：让 Skills 从“能用”走向“可信”——包括可靠的触发评估、安全可审计的分发边界（命名空间治理）、以及不吞噬上下文窗口的轻量化实现。**

*注：PR 数据中评论数与点赞数字段缺失（undefined），排行依据为标题信息、更新持续时长及与热门 Issue 的关联强度综合推断。*

---

# Claude Code 社区动态日报
**日期：2026-12-16 | 数据来源：github.com/anthropics/claude-code**

---

## 一、今日速览

Claude Code 发布 **v2.1.348**，主要增强了 hooks 附件能力和全屏模式的键盘交互。社区方面，**用量计费相关话题持续发酵**：多名用户报告自 12 月 10 日前后 5 小时限额消耗速度异常加快，另有 Windows 桌面端因 12 月 13 日 Web 端更新丢失用量环形指示器的回归性问题，值得重度用户密切关注。

---

## 二、版本发布

### v2.1.348
- **Hooks 增强**：`UserPromptSubmit` hooks 输入新增 `attachments` 字段，包含随提示词发送的图片和文档（每张图片附带文件路径）——为自动化校验附件内容（如安全审查、格式检查）打开了空间。
- **全屏模式键盘交互**：空提示符下按 `Shift+Left` 显示光标可开始选择文本，`Ctrl+]` 用于打开链接。

---

## 三、社区热点 Issues

| # | Issue | 重要性 |
|---|-------|--------|
| 1 | [#34229](https://github.com/anthropics/claude-code/issues/34229) 手机验证 Bug | 长期霸榜的老问题，757 评论 / 818 👍，影响大量用户登录，标记为 invalid 仍未解决 |
| 2 | [#116200](https://github.com/anthropics/claude-code/issues/116200) 12/10 起限额消耗异常加快 | **近期最受关注的新问题**，用户报告相同工作负载下限额提前耗尽，疑似与并行 agents/subagents 计费方式变更有关 |
| 3 | [#47509](https://github.com/anthropics/claude-code/issues/47509) Team 计划需要 Max 20x 等效档位 | 211 👍，反映重度团队用户（CTO/技术负责人）的额度痛点 |
| 4 | [#116860](https://github.com/anthropics/claude-code/issues/116860) Windows 桌面端用量环形指示器消失 | 12/13 Web 端更新引发的回归，涉及用量可见性 |
| 5 | [#76022](https://github.com/anthropics/claude-code/issues/76022) 全屏 TUI 点击链接打开两次 | 已复现（reproduced），与本次发布的全屏模式键盘更新直接相关 |
| 6 | [#22931](https://github.com/anthropics/claude-code/issues/22931) Cowork 聊天归档后丢失 | 外部依赖问题，44 条评论，数据丢失类 Bug 用户容忍度低 |
| 7 | [#103864](https://github.com/anthropics/claude-code/issues/103864) “要求可信设备”静默阻断 agent 操作 | 安全特性与 agent 工作流的冲突，缺少设备端批准覆盖机制 |
| 8 | [#113407](https://github.com/anthropics/claude-code/issues/113407) 空闲压缩在用量“超前”时被跳过 | 控制测试数据扎实（103 次休息仅 14 次触发压缩），重度用户缓存重写成本高 |
| 9 | [#116730](https://github.com/anthropics/claude-code/issues/116730) 模型能力被“削弱” | 主观感受类报告，但与 #110773 一起反映近期模型/计费行为变化的普遍感知 |
| 10 | [#98437](https://github.com/anthropics/claude-code/issues/98437) 多会话 /login 状态不一致 | 账号显示已切换但配额未切换，多账号用户高频踩坑 |

---

## 四、重要 PR 进展

过去 24 小时仅 1 条 PR 更新：

- **[#27717](https://github.com/anthropics/claude-code/pull/27717)**（已关闭）：文档修复，补充插件开发 frontmatter 参考中缺失的 5 个官方字段（`name`、`user-invocable`、`context`、`agent`、`hooks`），与官方 skills 文档对齐。

> 注：Claude Code 仓库 PR 活动极少（闭源发布模式），社区贡献主要通过 Issues 反馈。

---

## 五、功能需求趋势

1. **额度与计费透明度（最热）**：限额消耗异常、更高档位需求、闲置压缩策略、计费与容量不匹配——cost 标签 Issues 占据热点。
2. **多账号/身份管理**：个人+工作账号同时登录（#117216）、多会话登录状态同步。
3. **桌面端体验补齐**：状态栏移植（#41456，80 👍）、自动章节固定、多语言拼写检查。
4. **长任务跨会话管理**：可持久化的“活计划”工件（#115511），含问题清单、决策日志与审批门。
5. **主题定制**：`auto` 主题切换自定义亮/暗主题（#93034）。
6. **跨项目记忆**：期望引用本项目之外的历史聊天偏好（#117787）。

---

## 六、开发者关注点

- **限额异常疑云**：多个独立报告（#116200、#110773）指向 12 月 10 日前后限额计算方式变化，建议重度用户留存本地 token 用量数据以便对比。
- **安全机制副作用**：“Require trusted devices” 与 agent 工作流冲突（#103864），启用前需评估对 Remote Control 自动化的影响。
- **Windows 桌面端稳定性**：12/13 Web 更新引发多处回归（#116860、#116970），Windows 用户升级需谨慎。
- **误报风控**：多条今日新 Issue 报告 safeguard 警告误触发，包括请求使用 sequential thinking 工具被标记（#117781）。
- **hooks 自动化机会**：新版 `attachments` 字段可用于构建提交前附件审查流水线，值得 hooks 深度用户跟进。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-12-16

## 今日速览

版本方面，Codex 发布了正式版 **rust-v0.178.0**（GPT-6.3 Astra 成为默认模型、新增 `/goal` 工作流），同时推进 0.179/0.180 两条 alpha 线。社区侧，"Selected model is at capacity / server_overloaded" 容量类故障与 **Chat/Codex 配额合并** 引发的用量争议持续发酵，成为当日 Issue 区的绝对主线。开发侧则以 feature policy 体系、Windows 沙盒修复和 CLI 参数增强为主，copyberry[bot] 高频合入十余个 PR。

---

## 版本发布

- **[rust-v0.178.0](https://github.com/openai/codex/releases)**（正式版）
  - 新会话默认使用 GPT-6.3 Astra（适用于未配置模型的符合条件的消费者与商业账户）；可点击 **Try in this thread** 临时切换而不改变默认设置（#67276, #67370, #67380）
  - 新增 `/goal` 工作流支持
- **rust-v0.179.0-alpha.4 / alpha.5、rust-v0.180.0-alpha.2**：例行 alpha 迭代，无公开 changelog

---

## 社区热点 Issues（Top 10）

1. [#58530 — 12月配额调整：保留 Plus 用户对 ChatGPT High 和 Codex/Work 的访问](https://github.com/openai/codex/issues/58530)｜153 评论 / 191 👍
   社区对 Chat/Codex 配额合并方案的最强反馈帖，OpenAI 团队正面回应，关注度全站第一。

2. [#28507 — "Selected model is at capacity" 持续出现](https://github.com/openai/codex/issues/28507)｜65 评论
   半年老 bug，Pro 订阅用户中持续复现，容量类故障的标杆 Issue。

3. [#25220 — Windows 商店版内置插件全部不可用（EFS 加密文件 copyfile 失败）](https://github.com/openai/codex/issues/25220)｜55 评论
   Windows 中国区用户长期痛点：Computer Use、Browser 等捆绑插件无法加载。

4. [#62732 — CLI 文件链接在侧栏查看器打开，file_opener 配置无效](https://github.com/openai/codex/issues/62732)｜25 评论 / 62 👍
   👍 数最高的 CLI 问题，`file_opener` 完全失效是明显的回归。

5. [#67447 — 账号级持续 server_overloaded（306-374 秒退避）](https://github.com/openai/codex/issues/67447)｜18 评论
   Plus + Credits 充足仍触发容量错误，指向账号/工作区层面的服务端问题。

6. [#67404 — [Pro 500] 工具执行后持续 server_overloaded，Web 端正常](https://github.com/openai/codex/issues/67404)｜17 评论
   高级付费用户（$2000 档）受影响，且 Desktop/CLI 与 Web 表现不一致，隔离了客户端因素。

7. [#58742 — 反对合并 Chat 与 Codex/Work 用量](https://github.com/openai/codex/issues/58742)｜16 评论
   与 #58530 呼应：重度 Chat 用户担心 Work 吞掉对话配额，反映真实使用模式冲突。

8. [#46792 — Windows 桌面端 Projects 内新建会话缺少语音入口](https://github.com/openai/codex/issues/46792)｜15 评论 / 12 👍
   Windows 平台功能缺失的代表，长期未修复。

9. [#67784 — 周配额数小时内耗尽（往年可用 5-6 天）](https://github.com/openai/codex/issues/67784)｜14 评论
   12 月新出现的配额消耗异常，与 #67899（Astra High 1 分钟耗 20% 配额）、#68344 共同指向计量回归。

10. [#68096 — 事故恢复后仍存在账号级 server_overloaded](https://github.com/openai/codex/issues/68096)｜13 评论 / 6 👍
    官方状态页显示恢复后部分账号仍被卡住 300-370 秒重试循环，影响信任度。

---

## 重要 PR 进展（Top 10）

1. [#68404 — 将宿主权限与 feature 发布阶段解耦](https://github.com/openai/codex/pull/68404)
   引入 `Audience` 与 `FeaturePolicy` API，是 feature 管控体系的基础性重构。
2. [#68422 / #68431 / #68436 — Feature policy 三连强化](https://github.com/openai/codex/pull/68422)
   在托管设置、配置合并、CLI 三层统一执行宿主策略，防止被禁功能被绕过。
3. [#68448 — Windows 沙盒按需授权 profile 列举权限](https://github.com/openai/codex/pull/68448)
   最小权限原则落地：读访问才允许列目录，避免泄露被拒绝的子项名称。
4. [#68439 — 修复 Windows 沙盒 ACL 更新时的共享冲突](https://github.com/openai/codex/pull/68439)
   改用最小权限打开用户 profile 目录，解决沙盒初始化失败——直接关联 #25220 类 Windows 问题。
5. [#68372 — 支持 MCP 工具调用返回任务（异步 task ID）](https://github.com/openai/codex/pull/68372)
   MCP 协议重要扩展：可跟踪长任务到完成而不阻塞其他调用。
6. [#68392 — MCP 直接调用支持混合输出（opt-in）](https://github.com/openai/codex/pull/68392)
   新增 `mcp_direct_call_mixed_output` 特性，结构化 JSON 与文本/图像可同时传给模型。
7. [#68370 / #68374 / #68378 — `codex exec/review` 新增 `--effort` / `--verbosity` / `--reasoning-summary`](https://github.com/openai/codex/pull/68370)
   非交互场景下的模型控制能力补全，云 exec 也支持持久化 effort 设置。
8. [#68399 / #68387 — Daybreak 偏好在账号切换与元数据不完整时的正确保留](https://github.com/openai/codex/pull/68399)
   修复 Daybreak（离线/低带宽模式）两处保存偏好被覆盖的 bug。
9. [#68384 — HTTPS CONNECT 隧道内逐请求审查](https://github.com/openai/codex/pull/68384)
   代理拦截场景的安全增强：隧道内每个 HTTPS 请求单独过 policy 审查。
10. [#68467 — `experimentalFeature/list` 支持名称过滤与紧凑响应](https://github.com/openai/codex/pull/68467)
    app-server API 性能优化，客户端按需拉取 feature flag。

另值得关注：[#68393](https://github.com/openai/codex/pull/68393)（分析投递失败改用结构化警告，避免泄露隐私数据）、[#68425](https://github.com/openai/codex/pull/68425)（修复 `/cd` 与 worktree 创建的后台终端误报）。

---

## 功能需求趋势

- **配额与用量透明度**（最热）：Chat/Codex 配额合并的反对声、配额消耗速率异常报告集中爆发（#58530、#58742、#68137 等），用户要求独立配额或至少透明的计量口径
- **CLI/TUI 可控性**：`--effort` / `--verbosity` / `--reasoning-summary` 等参数化控制（本日已合入）；`file_opener` 生效、`/goal` 旧模式保留（#67707）
- **Windows 平台等权**：沙盒 ACL、EFS 加密文件、MCP 命名管道（#64173、#23017）——Windows 专属故障占 Issue 相当比例
- **MCP 生态增强**：异步任务、混合输出、命名管道稳定性，社区对本地 MCP 集成依赖度高
- **桌面端 UI 自定义**：隐藏 Recents、快捷键重绑定（#42957、#60661）

## 开发者关注点

1. **容量故障疑云**："server_overloaded" 在配额充足、事故恢复后仍存在，且呈账号级特征——多个 Issue（#67447、#68230）怀疑是服务端账号级限流/标记问题，缺官方根因说明是最大痛点
2. **计量口径回归**：多位用户报告 12 月后 5 小时/周配额消耗速率异常（10-20 分钟耗 50%+），若属实属计费级 bug，需要官方数据核对
3. **Windows 沙盒可用性**：ACL/共享冲突系列 PR 显示团队正在集中修复，但 MS Store 分发渠道的加密文件问题（#25220）仍未解决
4. **企业/高级订阅用户不满**：Pro 500、Team/Business 成员均报告被容量错误阻断，付费层级体验与 SLA 预期差距扩大
5. **更新节奏**：桌面端更新过频（#30122）、alpha 版本号推进快，用户对稳定分支的诉求持续存在

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-16）

## 📌 今日速览

Gemini CLI 发布 v0.76.0 nightly 与 v0.75.0 preview，版本迭代节奏稳定。Issue 动态几乎全部围绕 **Subagent/Agent 能力矩阵**展开——从沙箱安全、异步执行到持久化与 UI/UX，agent 工作流成为核心路线图。PR 方面则聚焦 **MCP 集成健壮性与配置安全**，多个高优先级修复今日更新，其中两个 P1 级别的 MCP 停挂与代理登录文档修复尤为值得关注。

---

## 🚀 版本发布

| 版本 | 要点 |
|---|---|
| [v0.76.0-nightly.20261216](https://github.com/google-gemini/gemini-cli/releases) | nightly 构建，含 v0.75.0-preview.0 与 v0.74.0 的 changelog |
| [v0.75.0-preview.0](https://github.com/google-gemini/gemini-cli/releases) | preview 通道 |
| [v0.74.0](https://github.com/google-gemini/gemini-cli/releases) | **web 搜索超时修复**（中止时停止重试）、**Docker 镜像重构**：多阶段 Node 22 运行时捆绑 CLI |

---

## 🔥 社区热点 Issues（10 条）

1. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — 零依赖 OS 沙箱 + 执行后意图路由**（9 评论）
   争议最高的设计议题：Gemini 3 模型天生偏好用 POSIX 工具链（grep/sed/awk）操作，如何在不牺牲安全的前提下释放这种"bash 亲和力"，涉及沙箱架构的根本取舍。

2. **[#17110](https://github.com/google-gemini/gemini-cli/issues/17110) — Agent 自验证变更**（6 评论）
   LLM 非确定性决定了反馈循环是 coding agent 质量的关键，追踪让 agent 运行并验证自己的修改。

3. **[#17602](https://github.com/google-gemini/gemini-cli/issues/17602) — [Remote Agents] A2A 机器间认证**（5 评论）
   OAuth 2.0 Client Credentials Flow 等服务间认证机制，是 Remote Agents 落地企业场景的前置条件。

4. **[#21000](https://github.com/google-gemini/gemini-cli/issues/21000) — 用原生文件工具维护任务追踪器**（4 评论）
   客户投诉驱动，与 #18836 的 WriteToDo 重构同属"任务状态外置化"方向。

5. **[#20195](https://github.com/google-gemini/gemini-cli/issues/20195) — Local Subagent Sprint 1**（3 评论）
   Subagent 路线图的首个冲刺，是理解后续 subagent 功能时间线的锚点。

6. **[#17760](https://github.com/google-gemini/gemini-cli/issues/17760) — Subagent 可配置性（工具/策略/hooks/skills/schema）**（3 评论，2 👍）
   Plan mode、skills、todo 等新能力如何映射到 subagent，用户呼声较高（2 👍）。

7. **[#17758](https://github.com/google-gemini/gemini-cli/issues/17758) — Subagent 可恢复性与持久化**（3 评论）
   重启不丢工作、跨会话迭代细化，主 agent 可恢复与 subagent 的对话。

8. **[#17757](https://github.com/google-gemini/gemini-cli/issues/17757) — 本地 agent 异步启动（免手动后台化）**（3 评论）
   模型自主判断长时任务应非阻塞执行，并要求配套行为评估。

9. **[#19561](https://github.com/google-gemini/gemini-cli/issues/19561) — 'Tactful Extraction' 精准上下文读取**（2 评论）
   当前每轮基线约 36.6k tokens，大文件读取曾造成 +15k/轮的膨胀；目标是建立 grep 优先的"外科手术式"代码发现层级，token 经济性是硬指标。

10. **[#18062](https://github.com/google-gemini/gemini-cli/issues/18062) — Cloud Shell Lab 账户 API 报错**（2 评论）
    唯一进入热度榜的运行时 bug：Lab 环境中 CLI 被积极推广却报 "Requested entity was not found"，仍处 need-retesting 状态，值得 Cloud Shell 用户关注。

---

## 🛠️ 重要 PR 进展（10 条）

1. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835)（P1）— MCP 发现错误快速失败 + 独立超时**
   修复 MCP 服务器返回不匹配的 JSON-RPC ID 或挂起时 CLI 静默挂 10 分钟的问题，将 discovery/connect 超时与工具执行超时分离。

2. **[#30683](https://github.com/google-gemini/gemini-cli/pull/30683)（P1）— 代理登录排障文档**
   区分畸形代理 URL、407 认证失败、证书信任错误，并新增不泄露值的代理环境变量诊断输出。

3. **[#30690](https://github.com/google-gemini/gemini-cli/pull/30690) — `mcp add/remove` 保留其他服务器的 `$VAR` 占位符**
   修复重写 settings.json 时将变量占位符展开为真实值——**可能将密钥持久化到磁盘**的严重安全问题。

4. **[#30691](https://github.com/google-gemini/gemini-cli/pull/30691) — 保留 agent 的 mcp_servers 于 overrides 下**
   `AgentRegistry.applyOverrides()` 按固定字段重建定义，导致自定义 agent 的内联 MCP 服务器配置被静默丢弃。

5. **[#30860](https://github.com/google-gemini/gemini-cli/pull/30860)（P2）— 沙箱内转发 `GOOGLE_GENAI_API_VERSION`**
   修复自定义 base URL 在开启 `GEMINI_SANDBOX` 时 404 的环境变量透传遗漏。

6. **[#30819](https://github.com/google-gemini/gemini-cli/pull/30819) — ACP approvalMode 跨会话持久化**
   防止降级到 plan 模式的会话在适配器重启后静默回退到 yolo 模式——安全相关的状态管理修复。

7. **[#30597](https://github.com/google-gemni/gemini-cli/pull/30597)（已合）— 历史工具响应折叠幂等化**
   上下文压缩改按可回收字节阈值批量触发，长会话中保留隐式 prompt 缓存，兼顾性能与 token 成本。

8. **[#30622](https://github.com/google-gemini/gemini-cli/pull/30622)（已合）— 支持 MCP `structuredContent`**
   补齐 MCP 2025-06-18 规范的结构化内容字段，此前仅读 `content` 导致部分服务器响应被丢弃。

9. **[#30692](https://github.com/google-gemini/gemini-cli/pull/30692) — `mcp add` 对未知前置 flag 报错**
   修复 `gemini mcp add srvA --command /bin/echo` 静默写出空 command 并返回成功的问题。

10. **[#30686](https://github.com/google-gemni/gemini-cli/pull/30686) — 嵌套 gitignore 目录模式不再锚定单层**
    修复 `web/sub/node_modules` 等深层的 vendored 目录未被正确忽略，误入上下文的问题。

> 另值得关注（已合）：[#30557](https://github.com/google-gemini/gemini-cli/pull/30557) 后台 shell 保留初始输出、[#30566](https://github.com/google-gemini/gemini-cli/pull/30566) ACP 空文件编辑分类为 modify、[#30564](https://github.com/google-gemini/gemini-cli/pull/30564) Windows GPU 检测缓存（每次启动省去 8 个 PowerShell 子进程）。

---

## 📈 功能需求趋势

- **Subagent 体系化**（压倒性主线）：过去 24 小时更新的 50 条 Issue 中约 70% 属于 agent 工作流——异步执行（#17754/#17757）、可恢复性（#17758）、并行协作（#18287/#17120）、内置 agent（#17762）、`/agents` 注册（#15975）、Remote Agents/A2A OAuth（#17602/#17604）。维护者正以 Epic → Sprint 的方式系统推进。
- **上下文与 token 经济**：Tactful Extraction（#19561）、Context Trimming vNext++（#21420）、压缩批量化（PR #30597）、WriteToDo 文件化（#18836）——共同主题是把状态移出 LLM 上下文。
- **Agent 自验证闭环**：#17110、#21418（deep validation opt-in）反映对"改完自己跑一遍"的强需求。
- **MCP 生态健壮性**：PR 层面大量修复集中在 MCP 超时、分页、structuredContent、配置安全，显示 MCP 用户基数庞大且痛点密集。

---

## ⚠️ 开发者关注点

1. **MCP 集成的稳定性与安全**：10 分钟静默挂起（#30835）、密钥泄漏风险（#30690）、空配置静默写入（#30692）——使用自定义 MCP 服务器的用户应关注这三个 PR 的合入版本。
2. **长会话 token 成本**：36.6k/轮的基线与历史响应折叠、上下文裁剪相关 issue 持续活跃，重度用户对 token 消耗敏感。
3. **沙箱与环境变量透传**：`GOOGLE_GENAI_API_VERSION` 不透传（#30860）这类"沙箱开了就出问题"的坑仍有出现；更大的 OS 级沙箱设计（#19873）尚未定论。
4. **Cloud Shell / Lab 环境**：#18062 的 "Requested entity was not found" 长期未闭环，处于 need-retesting 状态。
5. **代理网络环境**：企业代理用户的登录排障是持续的痛点来源（#6333 → PR #30683）。

---
*数据来源：github.com/google-gemini/gemini-cli（过去 24 小时）| 由 AI 技术分析师生成*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-16 | 数据来源：github.com/github/copilot-cli**

---

## 📋 今日速览

过去 24 小时内 Copilot CLI 密集发布 v1.0.128 系列三个补丁版本，重点引入 Agent Plugins 1.1（可移植 hooks、skills 与 MCP profiles/扩展）及音频附件支持。社区方面，认证问题仍是最大痛点：Windows Credential Manager 凭据堆积问题持续发酵，今日新增 6 个 Issue，其中模型退役导致首条 prompt 失败（gpt-5.5 已不可用）问题值得关注。

---

## 🚀 版本发布

### v1.0.128-2（最新）
- **新增**：Agent Plugins 1.1 支持，包括可移植 hooks 和 skills，以及 MCP profiles 和扩展
- **新增**：使用 GPT-6.3 Astra 时可附带 WAV、MP3、M4A、WebM、Ogg 录音
- **改进**：设备策略下，Copilot 在设置加载后进入备用屏幕

### v1.0.128-1
- **修复**：当前模型被退役或对账户禁用时自动切换到可用模型
- **修复**：等待活动 `!` shell 命令完成后再响应后台任务完成通知
- **修复**：Assisted Permissions 下审批符合条件的 shell 命令时避免二次确认

### v1.0.128-0
- **新增**：组织可配置新 CLI 会话优先使用用户保存的模型而非组织默认模型
- **改进**：Windows 上 PowerShell 命令启动更快（PowerShell 7.6+ 不再默认支持调试器命名管道附加）

### v1.0.127（2026-12-15）
- 修复 GPT 托管工具搜索加载 MCP 工具后上下文用量估算虚高的问题
- 重启 `copilot --host-environment` 时保留已连接客户端添加的项目及 ID
- 沙盒 shell 命令中支持 .NET SourceLink 构建

---

## 🔥 社区热点 Issues（10 条精选）

1. **#5766 [models] 新会话首条 prompt 失败：回退到已退役的 gpt-5.5**
   ⚡ 今日新报，与昨日发布的“模型退役自动切换”修复直接相关。Copilot Free 账户新会话报 `Model "gpt-5.5" is not available`，用户可能仍在旧版本上，需验证 128-1 修复是否覆盖此场景。
   https://github.com/github/copilot-cli/issues/5766

2. **#5591 [auth/windows/mcp] Copilot CLI 向 Windows Credential Manager 灌入大量条目，导致 CredWrite 错误 8**
   高影响问题：凭据库被灌满后**整机所有应用**均无法写入凭据（如 `az devops login` 失败），属跨应用破坏性 bug。
   https://github.com/github/copilot-cli/issues/5591

3. **#5473 [auth/windows/mcp] 过期 copilot-keychain-chunk 凭据堆积耗尽 Credential Manager**
   与 #5591 同根源，两个 Issue 今日均有更新，说明团队正在跟进此 Windows 认证存储泄漏问题。
   https://github.com/github/copilot-cli/issues/5473

4. **#5771 [auth/windows] Windows Entra 登录失败 AADSTS65002**
   1.0.127 上无法完成 Microsoft Entra ID 登录访问 M365 Copilot 模型，OneAuth broker 请求 Graph token 被 Entra 拒绝。
   https://github.com/github/copilot-cli/issues/5771

5. **#5611 [auth] macOS 上 Microsoft Entra 登录窗口无法键盘输入/粘贴**
   评论 16 条、累计 👍 4，是本期热度最高的 Issue，影响企业用户登录流程。
   https://github.com/github/copilot-cli/issues/5611

6. **#5770 [sessions] GitHub Mobile 排队 CLI prompts，重开聊天可见但无法 steering**
   远程会话 steering 可用性问题，与移动端体验直接相关，今日新报。
   https://github.com/github/copilot-cli/issues/5770

7. **#5767 [models/tools] deepseek-flash-v4.1-1214 返回 400**
   thinking 模式下 `content[].thinking` 必须回传 API，当前请求未携带导致失败，涉及第三方模型兼容。
   https://github.com/github/copilot-cli/issues/5767

8. **#4792 [sessions] in-flight skill-context 轮次中 steering 复用 turn_index 覆盖用户消息**
   会话持久化层的正确性问题，随 Agent Plugins/skills 功能扩展，此类底层 bug 影响面会扩大。
   https://github.com/github/copilot-cli/issues/4792

9. **#3410 [input] VS Code 集成终端中光标跳出到文件，prompt 误输入 .md 文件**
   长期未修复（5 月创建）的 IDE 集成体验问题，今日有新评论。
   https://github.com/github/copilot-cli/issues/3410

10. **#5765 [mcp] Copilot CLI 不使用网页的 WebMCP 工具，而是模拟点击 UI**
    功能改进诉求：优先调用 WebMCP 工具、无工具时再回退到 UI 点击，与 v1.0.128-2 的 MCP 扩展方向契合。
    https://github.com/github/copilot-cli/issues/5765

---

## 🔀 重要 PR 进展

过去 24 小时无 PR 更新。

---

## 📈 功能需求趋势

- **MCP 生态深化**：MCP 相关 Issue 密集（#5591、#5473、#5765），且 v1.0.128-2 刚加入 MCP profiles/extensions，社区对 WebMCP 工具优先调用、凭据管理稳定性需求强烈
- **多模型支持与生命周期**：模型退役切换（#5766）、第三方模型兼容（#5767 deepseek）、组织/用户模型偏好（128-0 新功能），模型管理是当前活跃方向
- **远程/移动会话**：GitHub Mobile steering（#5770）、Agent Merge（#5769）显示远程会话编排是增长中的使用场景
- **Agent Plugins 可移植性**：1.1 版 hooks/skills 支持，配合 GPT-6.3 Astra 音频输入，向多模态代理平台演进

---

## ⚠️ 开发者关注点

1. **认证稳定性是最大痛点**：12 条 Issue 中 5 条涉及认证（Entra 登录 ×3、凭据堆积 ×2），Windows 平台问题尤其集中
2. **Windows Credential Manager 泄漏属高危**：可导致整机凭据写入失败，波及无关应用，建议 Windows 用户监控 `copilot-keychain-chunk.*` 条目数量
3. **模型退役切换风险**：使用 auto/Fusion 的用户若在新会话首条 prompt 报 gpt-5.5 不可用，建议升级到 v1.0.128-1 及以上
4. **升级建议**：Windows + PowerShell 用户建议升级至 v1.0.128-0+ 获取启动性能改进；依赖 MCP OAuth 的用户需留意凭据管理器状态

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 — 2026-12-16

## 📌 今日速览

今日无新版本发布，但社区活动异常活跃：DeepSeek V4.1 Flash 相关的“空响应静默结束”问题持续发酵（#55378、#71596），官方 bot 已连发多个修复 PR；Desktop（Rune）性能与稳定性成为吐槽焦点，甚至有用户要求将其从官网下架（#71587）；同时 core 层出现多个高质量安全/健壮性修复，包括 compaction 检查点 XML 注入转义（#71618-71620）和 AI SDK 错误分类（#71626-71627）。

## 🚀 版本发布

过去 24 小时无新 Release。

---

## 🔥 社区热点 Issues

**1. [#55378](https://github.com/anomalyco/opencode/issues/55378) — Assistant 回合以纯 reasoning 结束后静默停止（20 评论）**
DeepSeek V4.1 Flash “finish=stop 但无输出”的老问题在 OpenCode 2 上复现，自 10 月挂起至今，是当前最长尾的高影响 bug，已有 reproduced 标签，社区等待官方修复。

**2. [#8689](https://github.com/anomalyco/opencode/issues/8689) — 支持从 AI 消息处 revert/fork（17 评论，29 👍）**
高赞老需求：目前只能从用户消息分叉，编辑 AI 回复并重试的场景缺失，交互设计讨论充分。

**3. [#71591](https://github.com/anomalyco/opencode/issues/71591) — "unknown finish reason" 报错（5 评论）**
今日中午起使用 OpenCode Go / DeepSeek V4.1 Flash 的用户集中报错，疑似服务端/版本不兼容，影响面广，需官方尽快确认。

**4. [#71587](https://github.com/anomalyco/opencode/issues/71587) — 建议 Desktop 从官网下载入口下架（3 评论）**
激进但反映真实情绪的诉求：Desktop 稳定性/性能问题累积，与今日多个 Desktop 卡顿、livelock、渲染 bug 形成呼应。

**5. [#71549](https://github.com/anomalyco/opencode/issues/71549) — Windows 上 Dev 版明显比旧版 Rune 卡顿（6 评论，已关闭）**
同机同状态对比 dev-1467 vs dev-611，滚动和会话切换卡顿，团队已快速跟进（见 #71562/#71615 修复链）。

**6. [#56288](https://github.com/anomalyco/opencode/issues/56288) — external_directory 权限规则对 shell 不生效（8 评论，severity:high）**
安全类问题：文件工具会询问，但 shell 工具直接绕过 `external_directory: ask` 限制，存在越权写入风险。

**7. [#71524](https://github.com/anomalyco/opencode/issues/71524) — 新会话静默使用 "max" 推理档位（已关闭）**
TUI 新会话强制物化 catalog 最高推理变体，覆盖 agent 配置和 reasoningEffort，对昂贵模型意味着**隐性成本飙升**。

**8. [#71626](https://github.com/anomalyco/opencode/issues/71626) — 确定性 AI SDK 错误被当未知错误重试（2 评论）**
`failure()` 只处理 `APICallError`，参数错误等本地确定性错误也被盲目重试，浪费 token 且掩盖真实错误。已有三个竞速修复 PR。

**9. [#71618](https://github.com/anomalyco/opencode/issues/71618) — Compaction 检查点未转义闭合标签（2 评论）**
summary 内容若含 `</summary>` 等闭合标签会破坏注入的 XML 上下文结构，类似 prompt 注入风险，修复 PR 已就位。

**10. [#71603](https://github.com/anomalyco/opencode/issues/71603) — 中文标点在拉丁字母后渲染为缺字符方块（3 评论）**
Windows dev-1467 上 `a，` 等中英混排触发字体回退失败，对中文用户是高频可见的体验问题。

---

## 🔧 重要 PR 进展

| PR | 内容 |
|---|---|
| [#71620](https://github.com/anomalyco/opencode/pull/71620) / [#71619](https://github.com/anomalyco/opencode/pull/71619) / [#71627](https://github.com/anomalyco/opencode/pull/71627) | 官方 bot 与社区贡献者竞速修复 compaction 转义和 AI SDK 错误分类，issue 提出当天即有修复，响应速度值得肯定 |
| [#68557](https://github.com/anomalyco/opencode/pull/68557) | 修复中断的 subagent 丢失子会话 ID 问题（关闭 #67948）：在子执行前持久化链接 |
| [#71628](https://github.com/anomalyco/opencode/pull/71628) | 用 Thorn 从源码构建 headless CLI，锁定 2.5.1 + bun 1.4.4 + ripgrep，改善可复现构建 |
| [#71632](https://github.com/anomalyco/opencode/pull/71632) / [#71631](https://github.com/anomalyco/opencode/pull/71631) | Desktop 崩溃诊断增强：last-fault.txt 增加 RVA 栈帧、panic 元数据，导出日志强制 24h 过滤 |
| [#71624](https://github.com/anomalyco/opencode/pull/71624) / [#71622](https://github.com/anomalyco/opencode/pull/71622) | 修复 i18n 构建打包问题，解除 Windows 拖拽/响应性能修复（#71562/#71615）的发版阻塞 |
| [#71579](https://github.com/anomalyco/opencode/pull/71579) | dev 渠道每 6 小时更新但 What's New 仅手动维护——改为自动生成发布亮点 |
| [#71623](https://github.com/anomalyco/opencode/pull/71623) | 支持多个命名 LiteLLM 网关独立登录（设计评审草稿） |
| [#71500](https://github.com/anomalyco/opencode/pull/71500) | 将 CommandCode 消息拒绝分类为上下文溢出，长会话 HTTP 400 不再误报 |
| [#71257](https://github.com/anomalyco/opencode/pull/71257) | 冷打开会话时保留滚动位置（关闭 #71254 subagent 返回后跳底问题） |
| [#68154](https://github.com/anomalyco/opencode/pull/68154) | 实验性 MXC 沙箱运行 shell 命令，替代宿主全权限执行，与权限绕过 issue #56288 形成呼应 |

---

## 📈 功能需求趋势

- **成本可见性与控制**：模型选择器显示价格（#14524）、`/usage` 成本报告（#41915）、`/models` 显示付费价格（#60856）、防止隐性 "max" 推理档位（#71524）——用户对 token 花费的掌控欲明显上升。
- **Desktop 成熟度**：会话管理菜单（#66190）、时间戳（#62857）、diff 语法高亮（#71600）、消息操作布局可配置（#63268）——Desktop 功能补齐需求密集。
- **会话/分支操作增强**：从 AI 消息 fork（#8689）是长期高赞需求。
- **推理档位控制**：minimax.io DeepSeek Flash 无法设置 reasoning effort（#71609）。
- **可配置性**：goal 30 分钟 idle 看门狗硬编码不可配（#70361）。

## ⚠️ 开发者关注点（痛点汇总）

1. **静默失败/错误分类粗糙**：空 stop 被当成功（#71596）、确定性错误被重试（#71626）、finish reason 未知报错（#71591）——错误处理链路是当前最集中的痛点。
2. **权限/沙箱安全**：shell 绕过 external_directory 询问（#56288），MXC 沙箱 PR 值得关注。
3. **Desktop 性能与稳定性**：Windows 卡顿、renderer livelock、字体渲染、IPC 失败——Rune 桌面端口碑承压，甚至出现下架诉求。
4. **Prompt 注入面**：compaction 检查点未转义闭合标签（#71618）提示 XML 结构化上下文需系统性加固。

---
*数据来源：github.com/anomalyco/opencode | 统计窗口：过去 24 小时*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-16

## 一、今日速览

Qwen Code 今日发布 **v0.30.3 稳定版**（CLI 与 Desktop 同步），核心更新为 Session PR 详情卡新增 Update Branch / Dismiss Requested Changes 操作。社区焦点集中在 CI 稳定性（Managed Agent gate 长期失败 issue 已积累 786 条评论）、`qwen serve` 包拆分重构进入 Block U 阶段，以及一批 Web Shell UX 与托管 Agent 性能优化 PR 落地。

## 二、版本发布

### v0.30.3（CLI + Desktop 同步发布）
- Session PR 详情卡片新增 **Update Branch** 和 **Dismiss Requested Changes** 操作，会话头部 PR 入口支持单条 PR 刷新（[#20346](https://github.com/QwenLM/qwen-code/pull/20346)）
- Sessions 在压缩后自动重试待处理请求
- Desktop 版 v0.30.3 与 CLI 同源发布

### v0.30.2 系列
- **Goal verifier 反馈持久化**：反馈会保留至到达模型，被拒绝的补全能保留原因（[#20597](https://github.com/QwenLM/qwen-code/pull/20597)）
- 新增一键 **Care Mode** 预设（高对比度配色）

### SDK
- **sdk-typescript v0.1.55** 捆绑 CLI 0.30.3；v0.1.54 捆绑 0.30.2

## 三、社区热点 Issues（Top 10）

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724)** — Main CI 失败：Managed Agent gate 无法识别测试。**786 条评论**，自 10 月持续至今，是当前项目最大的 CI 债务，值得维护者优先收敛。
2. **[#20878](https://github.com/QwenLM/qwen-code/issues/20878)** — CI 路由表测试失败（注册的 135 条路由顺序不匹配），今日新建并已关闭，提示 serve 路由近期变更频繁，测试契约需跟上。
3. **[#18601](https://github.com/QwenLM/qwen-code/issues/18601)** — Arch Linux 打包依赖 `nodejs-lts-krypton` 与 Node 26 冲突。9 条评论，涉及发行版兼容性，Linux 打包维护者关注点。
4. **[#20676](https://github.com/QwenLM/qwen-code/issues/20676)** — managed-agent：最终模型输出与 assistant 消息合并为单一 journal 事务持久化（P2 性能，已关闭，说明已实现）。
5. **[#19337](https://github.com/QwenLM/qwen-code/issues/19337)** — Qwen Subscription 登录下展示**周度额度用量**（`/usage`、statusline、`--json`）。6 条评论，订阅用户的强需求。
6. **[#18984](https://github.com/QwenLM/qwen-code/issues/18984)** — Windows 更新脚本 `qwen-update.bat` 在 PID 已死时陷入等待死循环。6 条评论，Windows 独立安装的顽固 bug。
7. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476)** — P1 重构：将 `qwen serve` 从 CLI 包拆分为独立 `@qwen-code/serve` 包。今日有新进展（PR #20885 为 Block U 首个 PR）。
8. **[#13259](https://github.com/QwenLM/qwen-code/issues/13259)** — 路径条件规则（`.qwen/rules` + `paths:`）在上下文被逐出后**永远不会重新注入**。核心记忆/上下文管理的正确性 bug。
9. **[#20751](https://github.com/QwenLM/qwen-code/issues/20751)** — **P1 安全问题**：扩展自带 subagent frontmatter 的 `mcpServers` 保留 `trust: true`，绕过 MCP 确认。是 #20574 修复的遗留第二入口。
10. **[#14477](https://github.com/QwenLM/qwen-code/issues/14477)** — `SubagentStart` hook 的 `additionalContext` 无法到达子代理首轮请求。Hooks/子代理集成的高频痛点。

## 四、重要 PR 进展（Top 10）

1. **[#20885](https://github.com/QwenLM/qwen-code/pull/20885)**（已合并）— serve 包拆分 Block U 第一步：接入 settings 包、迁移 skill 设置。
2. **[#20880](https://github.com/QwenLM/qwen-code/pull/20880)**（已合并）— 修复冷压缩请求仅标记 system prompt，解决 DashScope 流式请求双 cache 标记问题，改善压缩时的缓存命中。
3. **[#20641](https://github.com/QwenLM/qwen-code/pull/20641)**（已合并）— 归档会话改造 Phase 2：持久化 `archivedAt`，daemon 端排序 + SDK + Web Shell 归档视图。
4. **[#20450](https://github.com/QwenLM/qwen-code/pull/20450)** — 三个 P0 修复：协调内存中与持久化 PR 状态、后台任务优先级，长会话可见性一致性。
5. **[#20809](https://github.com/QwenLM/qwen-code/pull/20809)** — 新增 `POST /session/:id/external-records`，供嵌入式宿主直接写入原生 JSONL 转录，多租户平台集成关键能力。
6. **[#20889](https://github.com/QwenLM/qwen-code/pull/20889)** — 性能优化：延迟仅光标变化的 Hosted 事件推送（批量化 64 信封/信标触发）。
7. **[#20865](https://github.com/QwenLM/qwen-code/pull/20865)** — Web Shell 独立嵌入 API 增强：附件、capabilities、draft scope、composer 控制等 5 个向后兼容扩展点。
8. **[#20896](https://github.com/QwenLM/qwen-code/pull/20896)** — SDK 修复：释放未使用的 daemon 响应体、SSE unsubscribe 加 5 秒超时，解决请求槽泄漏（对应 #20893）。
9. **[#20838](https://github.com/QwenLM/qwen-code/pull/20838)** — 修复 fork review 流水线 422 失败：锚点解析前置 + re-compose 兜底。
10. **[#20887](https://github.com/QwenLM/qwen-code/pull/20887) / [#20883](https://github.com/QwenLM/qwen-code/pull/20883)** — Web Shell 移动端会话头部空间优化（PR/Watch 图标并排）+ 浅色主题视觉分层改进。

## 五、功能需求趋势

- **托管/多租户架构（最热）**：managed-agent 性能（journal 事务合并 #20676、Hosted Hook 延迟 #20843）、serve 包独立化（#19476）、外部记录写入端点（#20809）——面向平台级部署的演进明显加速。
- **Web Shell / 桌面 UX 密集打磨**：今日 PR 近半数涉及 Web Shell（主题、hover 交互、移动端布局、嵌入 API），桌面端体验是当前迭代主战场。
- **上下文与记忆管理**：预压缩（prepared compaction #20769）、路径条件规则重注入（#13259）。
- **可观测性**：订阅额度展示（#19337）、daemon 资源余量告警（PR #20820）。
- **安全加固**：MCP trust 边界（#20751、#20830 toolCallId 透传）。

## 六、开发者关注点

- **CI 稳定性是最大痛点**：#14724（786 评论）长期未解，路由表测试等契约类失败反复出现，社区对主干稳定性信任度受损。
- **Windows 体验**：更新脚本死循环（#18984）、API key 401（#19914）等平台问题持续发酵。
- **Hook 与 Subagent 生命周期**：additionalContext 丢失（#14477）、Hook 失败处理文档不清（#20821）、PostToolUse 契约对齐（PR #20890）——扩展机制的行为一致性需求强烈。
- **终端兼容性**：CLI 退出后终端模式未恢复导致 mc 方向键失灵（#19430），提示 raw-mode 清理路径存在缺口。
- **MCP 协议正确性**：分页发现缺失（#20416，已修）、trust 逃逸（#20751），协议边界处理需系统性审计。

---
*数据来源：GitHub QwenLM/qwen-code，统计窗口 2026-12-15 ~ 2026-12-16（UTC）。*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*