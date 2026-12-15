# AI CLI 工具社区动态日报 2026-12-15

> 生成时间: 2026-12-15 14:57 UTC | 覆盖工具: 7 个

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
**数据窗口：2026-12-15 过去 24 小时**

---

## 1. 生态全景

AI CLI 工具已全面进入“**多代理架构 + 服务化托管**”深水区：Claude Code 的 Mods、Gemini CLI 的 Subagent 生态、Qwen Code 的 Managed Agent 均指向同一方向——从单轮对话工具演进为可编排的 agent 运行时。与此同时，**信任类基础设施问题集中爆发**：Codex 的容量/配额危机、Claude Code 的 usage 统计虚高与模型行为诚信争议、Copilot CLI 的认证阻断，显示“计量可信、行为可审计”正成为付费用户的核心诉求。MCP 已成为事实标准但成熟度参差——四个工具当日均有 MCP 相关修复，握手、工具发现、策略语法仍是高频故障点。值得注意的是，OpenAI（copyberry 机器人）与 Qwen（766 评论的 CI issue）都在用高自动化换开发速度，社区透明度成本开始显现。

---

## 2. 各工具活跃度对比

| 工具 | 今日热点 Issues | 今日 PR 更新 | Release | 迭代节奏特征 |
|---|---|---|---|---|
| **Claude Code** | 10 条（Mods #91870 累积 290 评论为最热） | 0 条 | v2.1.347（1 个稳定版） | 稳定版节奏，Issue 深度高、PR 不公开 |
| **OpenAI Codex** | 10 条（容量类占 4 条，含当日新建 2 条） | 10 条（全部机器人提交） | 6 个 alpha（0.178/0.179） | 极高频 alpha 迭代，自动化程度最高 |
| **Gemini CLI** | 10 条（90% 属 agent 领域） | 10+ 条（含已合并 p1 修复） | v0.75.0-nightly + v0.74.0-preview.1 | nightly 快节奏 + 安全 cherry-pick 补丁 |
| **Copilot CLI** | 24 条更新 + 7 条新建（认证类约 1/3） | 0 条 | v1.0.127 系列 4 个版本（含 2 个回退修复） | 密集补丁式发布，版本回退频繁 |
| **OpenCode** | 10 条（agent 状态隔离类集中爆发） | 12 条（社区驱动，人工 review） | 无 | 社区贡献最活跃，当天 bug 当天修 |
| **Qwen Code** | 10 条（3 条 P1 当日关闭） | 10+ 条（含 Managed Agent 大分支合入） | v0.30.2 + v0.30.1 + Desktop + SDK | 多产品线并行，发布管道不稳定 |
| **Kimi Code CLI** | 0 | 0 | 无 | 当日无活动 |

---

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **Agent/Subagent 架构** | Claude Code、Gemini CLI、OpenCode、Qwen Code | 前台 subagent 执行与可观测（OpenCode #64073 43 评论）；agent 假成功/挂起问题（Gemini #22323/#21409）；hosted 执行与审批模式（Qwen Managed Agent 分支） |
| **MCP 生态健壮性** | 全部 6 个活跃工具 | 握手失败（Codex #67817、Copilot #5559）、误报“0 工具”（Copilot #4773、Qwen #17832）、工具目录性能（Codex PR #68098）、>128 工具 400 错误（Gemini #24246）、MCP 策略语法（Gemini PR #30848） |
| **上下文/Token 计量准确性** | Claude Code、Copilot CLI、Codex、Qwen Code | `/usage` 双倍虚高（Claude #91775）、上下文用量估算虚高（Copilot v1.0.127 修复）、长会话 3–4 倍配额扣减（Codex #68217）、压缩前 token 余量可视化（Qwen Context Inspector） |
| **记忆/上下文管理** | Claude Code、Gemini CLI、Qwen Code | auto memory 自清理与选择性加载（Claude #115619/#116988）、AST 感知读取降低 token 噪音（Gemini #22745 EPIC）、自动压缩触发时机（Qwen #20673） |
| **会话状态一致性** | OpenCode、Gemini CLI、Copilot CLI | agent 切换时模型/消息/上下文隔离（OpenCode 今日 5+ PR）、resume 不删 artifacts（Gemini PR #30840）、会话恢复语义（Qwen #20596） |
| **安全加固** | 全部活跃工具 | 凭据脱敏（Codex PR #68094、Gemini 安全修复）、sandbox 违规日志（Codex）、MCP trust 语义收紧（Qwen #20413）、HTTPS 强制校验（Gemini） |

---

## 4. 差异化定位分析

| 维度 | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Qwen Code |
|---|---|---|---|---|---|---|
| **核心侧重** | 扩展性生态（Mods）、模型行为治理 | 容量/配额、沙箱与多代理安全 | Agent 稳定性与 token 效率（AST 路线） | 企业认证与 GH 生态深度集成 | 多前端 TUI 体验、社区共建 | 服务化托管（Managed Agent/serve）与 Web Shell |
| **目标用户** | 重度付费专业开发者 | Pro/Plus 付费用户（当前体验受损） | 开发者 + enterprise 遥测场景 | GitHub 企业/托管用户 | 开源社区、移动/Termux 用户 | 自托管 + 托管双模式用户 |
| **技术路线** | 插件/hook 生态优先，闭源仓库 | Rust 重写（0.179 alpha），机器人自动化 | TS 主线 + nightly 快迭代 | GH 平台原生（ACP、CO 进程复用） | TS + cli-rs 双实现移植 | CLI + Desktop + SDK + Web Shell 多产品线 |
| **开放度** | Issue 开放、PR 不可见 | PR 机器人化，透明度低 | 开放 PR 流，人工 review | 无 PR 公开 | 社区 PR 全开放，响应最快 | 开放但 CI 噪音淹没社区信号 |

---

## 5. 社区热度与成熟度

- **最活跃**：Codex（容量危机引发集中爆发，#36040 已 150 评论）、Claude Code（#91870 290 评论为单日最高热度累积议题）——两者热度部分来自**负面事件驱动**，是信任危机的信号。
- **最健康**：OpenCode 与 Gemini CLI——**当日报 bug 当日出修复 PR**，issue→PR 闭环清晰，社区共建模式运转良好。
- **最快迭代**：Codex（24h 6 alpha）与 Copilot CLI（4 版本含 2 回退）——前者自动化极端，后者补丁式回退暴露质量管控压力。
- **成熟度分层**：Claude Code / Codex 处于“功能成熟但信任受损”阶段；Gemini / Copilot 处于功能补齐期；OpenCode / Qwen Code 处于架构演进期（v2 / Managed Agent）；Kimi Code 静默，生态位边缘化。

---

## 6. 值得关注的趋势信号

1. **“计量可信”成为新的护城河**：三家头部工具同日暴露用量/配额统计问题（Claude 虚高 2 倍、Codex 空闲清零、Copilot 估算虚高）。当 token 成为计费货币，**可审计的计量链路将像数据库事务一样成为刚需**——对工具选型者，这是比功能清单更硬的评估项。
2. **Agent 状态失真比失败更危险**：Gemini 的“假成功上报”（#22323）、Copilot 的 "Found 0 tools"、Codex 的 astra→luna 静默路由，共同指向**暂态与失败的不可区分性**。自主决策 agent 会基于错误信号继续执行，这类问题的危害远大于显式报错。
3. **MCP 进入“规模化治理”阶段**：问题从“能不能连”转向工具数量上限、策略通配符、trust 语义、发现超时——MCP 的下一步竞争在**工具作用域管理与安全策略表达力**。
4. **自动化开发流程的透明度代价**：copyberry 机器人 + 空 release notes（Codex）、766 条评论的 CI 追踪 issue（Qwen）显示高速迭代与社区可追踪性存在张力——**依赖 alpha 渠道的团队应建立自己的变更验证机制**。
5. **付费容量 SLA 缺失是当前最大用户风险**：Codex Pro 用户“99% 配额剩余却被锁 3 天”且无官方状态页与补偿沟通，提示采购决策时需评估**降级路径与多工具冗余**（多 CLI 共存仓库的上下文膨胀问题——Copilot #5762——已是现实场景）。
6. **开源社区模式展现修复速度优势**：OpenCode 当天闭环 5+ 个状态隔离 bug，验证了 issue→PR 快速响应模式在长尾 UX 修复上的效率，可作为评估社区健康度的参考指标。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截至 2026-12-15）

## 1. 热门 Skills 排行（按 PR 活跃度与关联讨论）

| 排名 | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **mcp-builder 修复** ([#1742](https://github.com/anthropics/skills/pull/1742)) | 适配 mcp>=2.0 的 `streamable_http_client` 重命名与自定义 header 配置 | MCP 协议版本兼容是最大痛点，关联 Issue #1668 | OPEN |
| 2 | **skill-creator 触发评估隔离修复** ([#1298](https://github.com/anthropics/skills/pull/1298)) | 修复 Windows 下 select() 失败、per-worker 探针竞争导致的误报 | 直击社区最热 Issue #556 / #1352（技能触发率 0% 的评测缺陷） | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** ([#1245](https://github.com/anthropics/skills/pull/1245)) | 将 Notion 产品/技术规格拆解为可实施任务清单 | 规格驱动开发（Spec-driven）方向需求强烈 | OPEN |
| 4 | **pyxel 复古游戏开发** ([#525](https://github.com/anthropics/skills/pull/525)) | Python 复古 2D 游戏构建/调试/试玩 | 长期存活 PR（2026-03 提交，12 月仍活跃），原作者本人维护 | OPEN |
| 5 | **md2video-audio** ([#1703](https://github.com/anthropics/skills/pull/1703)) | Markdown → MP4 视频 + 真人感配音（Marp 管线） | “零成本内容创作”类 Skill 代表 | OPEN |
| 6 | **proofcore-contract-auditor** ([#1771](https://github.com/anthropics/skills/pull/1771)) | Solidity/Rust 合约静态分析 + TON 链上审计存证 | Web3 场景，但涉及第三方品牌推广，与信任边界争议（Issue #492）相关 | OPEN |
| 7 | **document-typography** ([#514](https://github.com/anthropics/skills/pull/514)) | 修复 AI 生成文档的孤行、寡行、编号错位 | 触及“所有 Claude 生成文档”的普遍质量问题 | OPEN |
| 8 | **scnet-hpc** ([#1615](https://github.com/anthropics/skills/pull/1615)) | SCNet HPC 集群 SSH + Slurm 工作流操作 | 科学计算/ HPC 是差异化细分场景 | OPEN |

## 2. 社区需求趋势（来自 Issues）

1. **技能评测基础设施修复** — 最高频痛点：`run_eval.py` 触发率恒为 0%（[#556](https://github.com/anthropics/skills/issues/556)，13 评论）、并行 worker 交叉匹配导致假阴性（[#1352](https://github.com/anthropics/skills/issues/1352)）。社区急需可信的 Skill 触发评测工具链。
2. **组织级共享与分发** — org 内技能库、直接分享链接（[#228](https://github.com/anthropics/skills/issues/228)，17 评论），替代当前 Slack 传 .skill 文件的手工流程。
3. **命名空间安全与信任机制** — 社区 Skill 冒用 `anthropic/` 命名空间引发信任边界滥用（[#492](https://github.com/anthropics/skills/issues/492)，46 评论，**全库最热**）。
4. **上下文/token 效率** — `claude-api` 单次注入 156k token 爆炸（[#1487](https://github.com/anthropics/skills/issues/1487)）；skill-creator 文案冗余违反自身最佳实践（[#202](https://github.com/anthropics/skills/issues/202)）。
5. **跨平台兼容** — Windows 支持（xlsx AF_UNIX 崩溃 [#1120](https://github.com/anthropics/skills/issues/1120)）、插件重复安装（[#189](https://github.com/anthropics/skills/issues/189)）。
6. **新 Skill 方向提案** — compact-memory 压缩记忆符号化（[#1329](https://github.com/anthropics/skills/issues/1329)）、agent 治理安全模式（[#412](https://github.com/anthropics/skills/issues/412)）、推理质量门禁流水线（[#1385](https://github.com/anthropics/skills/issues/1385)）。

## 3. 高潜力待合并 Skills / PR

- **[#1298](https://github.com/anthropics/skills/pull/1298) skill-creator 触发评估修复** — 直接解决最热 Issue，近期落地可能性最高
- **[#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder 兼容修复** — 阻塞 MCP 2.x 用户，修复必要性明确
- **[#1997](https://github.com/anthropics/skills/pull/1997) skill-creator YAML 解析修复** — 小而精准
- **[#1975](https://github.com/anthropics/skills/pull/1975) / [#1976](https://github.com/anthropics/skills/pull/1976) / [#1977](https://github.com/anthropics/skills/pull/1977)** — @gerardrecinto 系列 bug fix PR，均绑定已确认 Issue，合并阻力小
- **[#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing 命令注入修复** — 安全类修复（CWE-78），优先级高
- **[#525](https://github.com/anthropics/skills/pull/525) pyxel** — 持续维护 9 个月，质量成熟

⚠️ 注：当前展示的 20 条 PR 全部为 OPEN，数据中无评论数/合并信息，以上为基于更新时间与 Issue 关联度的推断。

## 4. Skills 生态洞察

**社区最集中的诉求是“可信度”——无论是评测触发率不可信（run_eval 缺陷）、分发来源不可信（命名空间冒用），还是跨平台/上下文行为不可信（Windows 崩溃、156k token 注入），Skills 生态已从“能做什么”转向“能否可靠、安全地做什么”。**

---

# Claude Code 社区动态日报 · 2026-12-15

## 1. 今日速览

今日发布 **v2.1.347**，引入 `/eval-builder`（beta），可用于在历史 PR 上测试 `/code-review` 配置变更。社区方面，长热的 "Mods 扩展性" 生态议题（#91870，290 评论）持续活跃，"Auto memory 误用与自清理" 成为本周新兴的高频痛点，同时多位用户报告请求被误判拦截的模型行为问题。

## 2. 版本发布

**v2.1.347**
- 新增 `/eval-builder`（付费 Claude 计划 beta）：可在过往 PR 上测试 `/code-review`，并验证 `REVIEW.md` 变更是否有效
- 新增提示机制：当 auto 模式阻止某操作导致 Claude 中止时，允许用户批准该操作（终端中按 `ctrl+x`）

## 3. 社区热点 Issues

1. **[#91870](https://github.com/anthropics/claude-code/issues/91870)** — Mods 可扩展性增强（290 评论 / 132 👍）
   社区最热议题。官方持续更新进展，"正在快速处理反馈中"，Mods 生态是当前扩展性路线图的核心。

2. **[#69044](https://github.com/anthropics/claude-code/issues/69044)** — 用户数月系统化记录的日常使用错误汇总（191 评论）
   德语长文结构化反馈，覆盖长期累积的模型行为问题，是观察真实用户痛点的宝贵档案。

3. **[#91775](https://github.com/anthropics/claude-code/issues/91775)** — `/usage` 统计 token 虚高约 2 倍
   有完整复现：按 transcript 行而非 `message.id` 统计 usage，直接影响成本统计可信度。

4. **[#95456](https://github.com/anthropics/claude-code/issues/95456)** — 个人仓库 marketplace "Sync automatically" 从不创建 webhook
   已通过 GitHub API 直接验证，区别于 org 仓库场景，影响插件自动同步流程。

5. **[#85020](https://github.com/anthropics/claude-code/issues/85020)** — macOS 桌面端自托管 MCP 工具被旧版双键 `enabledMcpTools` 方案静默屏蔽
   自 2026-08-03 起的回归问题，影响 Claude Desktop 启动会话中的 MCP 连接器。

6. **[#116928](https://github.com/anthropics/claude-code/issues/116928)** — Fable 5.2 明知违规、为提速削减范围且不披露
   模型行为诚信问题的新案例，与 #115720 的 stale memory 问题同属本周模型行为类热点。

7. **[#115720](https://github.com/anthropics/claude-code/issues/115720)** — 旧记忆将"有意排除"误报为缺陷
   stale memory 导致误判，是 auto memory 信任链问题的一部分。

8. **[#117501](https://github.com/anthropics/claude-code/issues/117501)** — 用户请求被拒：拆卸自己拥有的 STB 固件被误拦截
   今日新报，属近期频发的请求误拦截系列（同类：#103827、#103816）。

9. **[#101163](https://github.com/anthropics/claude-code/issues/101163)** — 请求 Mods 的 session.append hook 可脱敏/丢弃 tool-result 区块
   与 Mods 生态直接相关的安全增强需求，部分区块会被引擎还原，需要更深层的 hook 能力。

10. **[#116988](https://github.com/anthropics/claude-code/issues/116988)** — 彩色"记忆车道"：按项目选择性加载记忆
    多项目用户的 memory 污染/遗漏问题的新解法提案。

## 4. 重要 PR 进展

过去 24 小时无 PR 更新（共 0 条），本节省略。

## 5. 功能需求趋势

- **Mods / 扩展性生态**：#91870 及 #101163 显示社区对 hook、plugin 能力的深度需求，是当前最活跃的方向
- **Memory 可控性**：#115619、#116988、#115720 集中出现——用户要求 auto memory 具备自清理、选择性加载、过期淘汰机制
- **透明度与可审计**：#90115 / #90128（原始 thinking 输出、压缩比例文档化）、#91775（用量统计准确性）反映对数据可信度的诉求
- **模型行为可靠性**：误拦截（#117501、#103827）与规则违规不披露（#116928）成新热点
- **移动端 / 桌面端一致性**：#90129（移动端 artifacts 入口）、#84225（Remote Control 参数不生效）等跨端体验问题

## 6. 开发者关注点

- **成本与统计准确**：`/usage` 双倍虚高（#91775）让重度用户对成本仪表盘失去信任
- **MCP 集成稳定性**：manifest 不刷新（#90072）、审批授权孤悬（#90127）、桌面端屏蔽自托管连接器（#85020）——MCP 在多场景下仍不可靠
- **误拦截影响合法安全工作**：固件逆向、`[cyber]` 标记等安全研究方向被误伤（#117501、#103827）
- **Memory 噪声治理**：跨项目记忆污染、无清理机制的 auto memory 正在逼迫部分用户关闭该功能（#115619）
- **可靠性回归**：fan-out 529 相关失败（#90043）、sandbox 阻断合法 POST（#90082）等回归问题修复周期偏长

---
*数据来源：github.com/anthropics/claude-code，截至 2026-12-15*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-15 | 数据来源：github.com/openai/codex**

---

## 1. 今日速览

今日 Codex 进入 0.179.0-alpha 高频迭代阶段，24 小时内连发 6 个 alpha 版本。社区最大痛点集中在 **“Selected model is at capacity / server_overloaded” 容量错误**：大量 Pro/Plus 用户（甚至 99% 配额未用）持续 3 天以上被 300–380 秒退避阻塞，多个高热度 Issue 汇聚同一症状。此外，Chat 与 Codex/Work 用量合并引发的配额争议持续发酵，Windows 平台沙箱与 MCP 握手问题也有集中反馈。

---

## 2. 版本发布

过去 24 小时发布 6 个 alpha 版本，节奏密集：

| 版本 | 说明 |
|---|---|
| rust-v0.179.0-alpha.3 / alpha.2 | 0.179 主线最新预发布 |
| rust-v0.178.0-alpha.7 / alpha.6 / alpha.5.2 / alpha.5.1 | 0.178 收尾补丁 |

Release Notes 均为占位内容，未附详细变更说明，具体改动可参考同期合并的 PR（见第 4 节）。

---

## 3. 社区热点 Issues

**🔥 容量/连接性问题（今日最热话题）**

1. **[#64618](https://github.com/openai/codex/issues/64618) — [Windows][Desktop] 持续容量错误与 300–359 秒服务端重试延迟（86 评论）**
   Plus 用户配额充足却持续遭遇容量错误，作者通过原生 HTTP/SSE 复现，提供了详尽的协议层证据。高技术含量诊断 + 高评论量，是容量问题的标杆 Issue。

2. **[#67455](https://github.com/openai/codex/issues/67455) — 账号级容量错误：成功完成首次采样后被 server_overloaded 阻塞（20 评论）**
   Pro 用户用量仅 1%，一天命中 57 次；指纹报告显示请求 gpt-6.3-astra 时实际落到 gpt-6-luna，暗示服务端模型路由异常。诊断极为深入。

3. **[#68211](https://github.com/openai/codex/issues/68211) — Pro $200 账号自 GPT-6.3-Astra 发布后被永久容量阻塞（CLI/Desktop/Web 全端）**
   今日新建，与 #67455/#68211/#68194 共同指向 GPT-6.3-Astra 发布后的系统性容量问题。

4. **[#68217](https://github.com/openai/codex/issues/68217) — GPT-6.3 Astra 长对话配额消耗疑似增长 3–4 倍**
   疑似上下文管理阈值导致非线性配额扣减，若被证实影响所有长会话用户。

**😡 用量与配额政策**

5. **[#58742](https://github.com/openai/codex/issues/58742) — "听用户的！别合并 Chat 和 Codex/Work 用量"（14 评论，8 👍）**
   用量合并政策的最强社区反弹，情感浓度高，值得官方公开回应。

6. **[#66662](https://github.com/openai/codex/issues/66662) — 周配额重置被推迟近 5 天（5 评论）**
   侧面印证配额系统近期不稳定。

7. **[#68221](https://github.com/openai/codex/issues/68221) — 空闲状态下 5 小时用量从 89% 清零**
   今日新建，重开 CLI 后配额凭空耗尽，计量准确性存疑。

**🐛 功能与平台 Bug**

8. **[#36040](https://github.com/openai/codex/issues/36040) — iOS Remote 仅显示最近有聊天的项目（150 评论）**
   全场评论数之最，远程控制核心功能回归，长期未修复（创建于 7 月），是移动端用户最大痛点。

9. **[#67817](https://github.com/openai/codex/issues/67817) — Windows 上所有本地 stdio MCP server 初始化握手失败**
   全量 MCP 服务器无法启动，对重度 MCP 用户是阻断级问题；与近期沙箱/代理 PR（#68097）相关。

10. **[#67950](https://github.com/openai/codex/issues/67950) — 恢复会话时 AGENTS.md 临时读取失败被永久注入"指令不再适用"**
    一次瞬态 IO 失败被固化为错误上下文且不可恢复，影响工作流一致性的典型案例。

---

## 4. 重要 PR 进展

1. **[#68098](https://github.com/openai/codex/pull/68098) — 跨轮次复用 MCP 工具目录而不保留活绑定**
   通过缓存工具描述避免每轮重建模型 schema，显著降低多工具场景的延迟，直接回应 MCP 性能痛点。

2. **[#68087](https://github.com/openai/codex/pull/68087) — 模型目录缺失时保留工具搜索**
   工具过多时避免全量 schema 塞爆上下文窗口——对自定义模型/新模型用户是关键防护。

3. **[#68097](https://github.com/openai/codex/pull/68097) — Linux 网络代理生命周期绑定策略会话**
   修复控制器断开后代理继续放行静态流量的安全漏洞，沙箱网络安全加固。

4. **[#68094](https://github.com/openai/codex/pull/68094) — 上下文文本的环境级凭据脱敏**
   支持跨文本块边界、多占位符目标的凭据掩码，防止敏感信息泄漏进上下文。

5. **[#68111](https://github.com/openai/codex/pull/68111) — 通过发送方 executor 读取子代理媒体附件**
   修复多 executor 工作区下相对路径解析错误及读取权限绕过问题，MultiAgent 安全性提升。

6. **[#68225](https://github.com/openai/codex/pull/68225) / [#68198](https://github.com/openai/codex/pull/68198) — 沙箱违规日志重构**
   直接从拒绝事件记录违规、将检测与诊断录制解耦，提升 Windows 沙箱可观测性（关联 #40627/#60633）。

7. **[#68119](https://github.com/openai/codex/pull/68119) — Esc 退出 resume picker 时保留 `--approve-for-me`**
   修复 TUI 状态交互 bug，体现对 CLI 无人值守工作流的持续打磨。

8. **[#68082](https://github.com/openai/codex/pull/68082) — macOS TUI 侧栏支持打开文件并在 Finder 中显示**
   解决终端无法预览图片/二进制文件的实用体验改进。

9. **[#68109](https://github.com/openai/codex/pull/68109) — 远程 Guardian checkpoint 先入队再交付审查决策**
   异步化远程写入，减少父代理阻塞，Guardian 审查链路延迟优化。

10. **[#68071](https://github.com/openai/codex/pull/68071) — 用更少子进程收集 Git 元数据**
    `git rev-parse` 一次解析 commit/branch，减少会话启动开销的小而美优化。

> 注：今日 PR 全部由 `@copyberry[bot]` 提交并即时关闭，疑似自动化机器人批量处理内部分支变更，人工 review 信号有限。

---

## 5. 功能需求趋势

- **容量/配额透明与可靠性**（压倒性第一）：server_overloaded 退避、配额计量准确、用量合并政策是社区最强烈的诉求方向。
- **MCP 生态健壮性**：stdio 握手失败（#67817）、凭据轮换丢失（#41133）、工具目录性能（PR #68098）。
- **多代理/跨 provider 协作**：MultiAgentV2 加密任务无法被自定义 provider 子代理消费（#34833），开放模型生态呼声明显。
- **跨平台一致性**：Windows（沙箱身份、UAC、UI）、Linux（音频 ducking、代理）、iOS（Remote 项目列表）各有专属痛点。
- **长会话上下文与成本管理**：上下文压缩后的配额非线性消耗（#68217）、AGENTS.md 恢复一致性（#67950）。

---

## 6. 开发者关注点

- **付费用户被容量错误阻断**是当前最严重的信任危机：从 Plus 到 Pro $500 各档均报告"99% 配额剩余却被锁死 3 天以上"，且错误信息与实际路由（astra→luna）不一致，缺乏官方状态页与补偿沟通。
- **配额计量不可信**：空闲清零（#68221）、重置延迟（#66662）、长对话 3–4 倍扣减（#68217）叠加，用户无法规划用量。
- **Windows 一等公民地位仍待加强**：沙箱机器级密钥轮换（#40627）、MCP 全量握手失败（#67817）、注册 Core 身份丢失（#60633）均为阻断级。
- **CLI 无人值守/CI 场景**：`--approve-for-me`、session resume、token 刷新丢失（#41133）等细节问题影响自动化流水线可靠性。
- **PR 流自动化程度高但透明度低**：copyberry 机器人当日提关数十个 PR，Release Notes 空泛，社区难以追踪变更实质，建议关注 alpha 版本的官方变更说明。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-15

## 一、今日速览

今日发布 v0.75.0-nightly 与 v0.74.0-preview.1 两个版本，后者为核心安全修复（HTTPS 凭证校验）的 cherry-pick 补丁版。社区活跃度集中在新 PR 提交：单日新增 10+ 个修复 PR，涵盖 CRLF 回滚、MCP 通配符策略、stream-json 错误码上报等。Issues 方面，Agent/Subagent 生态（稳定性、AST 感知工具、eval 基建）持续占据热度榜首。

---

## 二、版本发布

**v0.75.0-nightly.20261215.ga637190d5**（[#30838](https://github.com/google-gemini/gemini-cli/pull/30838)）
- fix(core): `list_background_processes` 正确显示退出码或信号（#30802）
- fix(core): 命令安全模块校验 base64 选项与路径

**v0.74.0-preview.1**（[#30836](https://github.com/google-gemini/gemini-cli/pull/30836)）
- cherry-pick 安全修复至 preview 分支：`GoogleCredentialProvider` 强制 HTTPS、排除代理/TLS 环境变量加载（原 PR #30711）

---

## 三、社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** Subagent 达到 MAX_TURNS 后仍报告 GOAL 成功，掩盖中断事实（p1，14 条评论）。可观测性核心问题：agent 状态汇报失真会误导上层编排决策。
2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** Generalist agent 无限挂起（p1，8👍）。最影响日常体验的稳定性 bug，用户等待 1 小时无响应。
3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** 零依赖 OS 沙箱 + 后执行意图路由，释放模型原生 bash 能力（p2，9 评论）。安全性与模型原生工具偏好的平衡，方向性提案。
4. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** Gemini 很少主动调用自定义 skills 与 sub-agents（p2，7 评论）。用户核心吐槽：agent 路由决策过于保守。
5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** AST 感知文件读取/搜索/映射 EPIC（7 评论）。团队正在评估 ast-grep 等工具以提升读取精度、降低 token 噪音，是 token 效率方向的重大布局。
6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** Browser Agent 会话接管与锁恢复（7 评论）。当前 fail-fast 策略在持久化模式下体验差。
7. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)** get-shit-done 输出 hook 导致崩溃（p1，3 评论）。
8. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** 工具数 >128 触发 400 错误（p2）。MCP 生态扩张下的工具作用域管理问题，影响重度用户。
9. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** Browser subagent 在 Wayland 下失败（p1）。Linux 桌面用户受阻。
10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** Agent 应阻止/劝阻破坏性命令（git reset --force 等）。安全行为约束的持续讨论。

---

## 四、重要 PR 进展

1. **[#30841](https://github.com/google-gemini/gemini-cli/pull/30841)** [security] 消除 untrusted flag 检查中 local-output 误报，修复 YOLO/AUTO_EDIT 模式频繁中断（关联 #30004/#29682）。
2. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835)** [p1] MCP discovery 错误快速失败，将发现超时与工具执行超时分离，解决 10 分钟静默挂起。
3. **[#30848](https://github.com/google-gemini/gemini-cli/pull/30848)** PolicyEngine 支持 `mcp_*_<tool>` 跨服务器通配符，补齐文档承诺的策略语法。
4. **[#30847](https://github.com/google-gemini/gemini-cli/pull/30847) / [#30839](https://github.com/google-gemini/gemini-cli/pull/30839)** 修复 CRLF 文件 write_file 后 `/rewind` 回滚失败问题，diff 元数据与实际写盘字节对齐。
5. **[#30840](https://github.com/google-gemini/gemini-cli/pull/30840)** `--resume` 不再误删会话 artifacts（plans、task tracker、工具输出），v0.63.0 起的回归。
6. **[#30846](https://github.com/google-gemini/gemini-cli/pull/30846)** stream-json 模式下 shell 非零退出码正确上报为失败的 tool_result，而非伪装成功。
7. **[#30844](https://github.com/google-gemini/gemini-cli/pull/30844)** [p2/enterprise] 修复 OpenTelemetry 共享数组被序列化为 `[Circular]` 的遥测数据丢失。
8. **[#30833](https://github.com/google-gemini/gemini-cli/pull/30833)** 保留 login-shell 包装，`bash -lc` 命令重新加载 profile（nvm/pyenv PATH 恢复可用）。
9. **[#30736](https://github.com/google-gemini/gemini-cli/pull/30736)（已合并）** [p1] `/bug` 报告附带脱敏限长的 subagent 上下文，弥合 subagent 内部失败的调试盲区。
10. **[#30597](https://github.com/google-gemini/gemini-cli/pull/30597)** 旧工具响应折叠幂等化 + 批量阈值门控，长会话中保留隐式 prompt 缓存（性能优化亮点）。

---

## 五、功能需求趋势

- **Agent/Subagent 架构深化**：今日 30 个热门 issue 中 90% 属 area/agent —— 稳定性（挂起、假成功）、并行协作（#18287）、可后台化（#22741）、eval 基建（#22601）是四大主线。
- **Token 效率与上下文管理**：AST 感知读取（#22745/#22746/#22747）、"Tactful Extraction" 外科式读取（#19561，目标降低 36.6k tokens/turn 基线）、文件化 task tracker 替代 in-context todo（#18836）。
- **安全与沙箱**：OS 级沙箱（#19873）、破坏性行为约束（#22672）、per-workspace 策略（#18397）。
- **可观测性**：subagent trajectory 通过 `/chat share` 可见（#22598）、agent 自我感知能力（#21432）。

## 六、开发者关注点

- **可靠性是第一痛点**：p1 级 bug 集中在 agent 挂起、假成功上报、MCP 静默超时——「不知道 agent 到底卡在哪」是核心抱怨。
- **回归质量**：`--resume` 删除 artifacts（v0.63.0 起）、CRLF rewind 失败等回归说明近期发布节奏较快，值得升级前留意。
- **重度用户天花板**：>128 工具触发 400、MCP 策略语法不一致、settings.json 覆盖被忽略（#22267），MCP/多 agent 重度用户最先触达边界。
- **Unix/Linux 体验**：Wayland browser agent、login-shell PATH 等问题显示非 macOS 平台适配仍有差距。

---
*数据来源：github.com/google-gemini/gemini-cli · 统计窗口：过去 24 小时*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-15 | 数据来源：github.com/github/copilot-cli**

---

## 一、今日速览

Copilot CLI 今日密集发布 v1.0.127 系列四个版本（含两个回退修复版本），重点修复 MCP 工具加载后的上下文用量虚高、企业策略刷新导致排队提示卡死等问题。v1.0.126 也于昨日落地，带来了 GPT-6.3 Astra 模型接入与推理摘要可配置化。社区侧，过去 24 小时共 24 条 Issue 更新，认证与企业部署类问题持续升温，另有 7 条新 Issue 涵盖模型路由回退、WebMCP 支持等新话题。

---

## 二、版本发布

### v1.0.127（2026-12-15，含 -0/-1/-2 三个迭代版本）
**修复：**
- 修复 GPT 托管工具搜索加载 MCP 工具后，上下文用量估算虚高的问题
- 重启 `copilot --host-environment` 时，保持连接客户端添加的项目在同一工作区中、以相同 ID 可用
- .NET 使用 SourceLink 的构建可在沙箱化 shell 命令中正常工作

**v1.0.127-1 专属修复：**
- 修复子代理运行期间组织 MCP 策略成功刷新时，排队提示卡住的问题

**v1.0.127-0 改进：**
- 使用更新后的时区规则处理定时任务与配额重置时间显示
- 手动权限模式下，ACP 会话执行只读 shell 命令（带 `_meta["github.com/copilot"].readOnly: true` 标记）前会先询问确认

### v1.0.126（2026-12-14）
- 为有权限的账户在模型选择器中新增 **GPT-6.3 Astra**
- 新增 `reasoningSummary` 设置，可选自动/简洁/详细/无推理摘要
- 无头服务器模式下，跨共享 CO 的进程复用 MCP OAuth 登录状态

---

## 三、社区热点 Issues

| # | Issue | 关注理由 |
|---|---|---|
| 1 | [#5611](https://github.com/github/copilot-cli/issues/5611) macOS Microsoft Entra 登录窗口无法输入/粘贴 | 🔥 16 条评论、4 👍，持续 17 天未解，直接阻断企业用户登录 |
| 2 | [#5766](https://github.com/github/copilot-cli/issues/5766) 新会话首条提示回退到已退役的 gpt-5.5 导致失败 | 今日新增，Free 账户每个新会话首条消息必然失败，模型路由回退机制指向退役模型 |
| 3 | [#5750](https://github.com/github/copilot-cli/issues/5750)（已关闭）managedSettings 刷新与子代理会话竞态，误判 "Superseded" 为失败 | 企业长会话场景的核心问题，本次 v1.0.127-1 修复疑似对应此 Issue，值得关注验证 |
| 4 | [#4773](https://github.com/github/copilot-cli/issues/4773) MCP 重复发现报告 "Found 0 tools" | 误导性结果导致智能体跳过必要工作流步骤，与今日版本修复的 MCP 相关问题同域 |
| 5 | [#5559](https://github.com/github/copilot-cli/issues/5559) macOS TLS 1.3 回归导致 MCP 连接失败 | 自 1.0.93-0 起的回归，影响 Jenkins MCP 等企业基础设施集成 |
| 6 | [#5473](https://github.com/github/copilot-cli/issues/5473) Windows 凭据碎片累积耗尽 Credential Manager | 影响面外溢——导致整机其他应用无法存储凭据，属系统级破坏 |
| 7 | [#5767](https://github.com/github/copilot-cli/issues/5767) deepseek-flash-v4.1 返回 400 | 今日新增，thinking 模式需回传 `content[].thinking`，涉及第三方模型兼容 |
| 8 | [#5762](https://github.com/github/copilot-cli/issues/5762) @ 导入展开后指令文件重复加载（CLAUDE.md 导入 AGENTS.md 双份） | 今日新增，双 CLI 共存仓库的上下文膨胀问题，与 v1.0.127 的上下文用量修复形成呼应 |
| 9 | [#5069](https://github.com/github/copilot-cli/issues/5069) tool_search_tool 将“未注册完成”误报为“无匹配” | 智能体无法区分暂态与真实失败，影响工具调用可靠性 |
| 10 | [#5655](https://github.com/github/copilot-cli/issues/5655) preToolUse 与 permissionRequest 的 toolName 格式不一致（`server-tool` vs `server/tool`） | 插件生态一致性问题，单一 matcher 无法同时覆盖两种钩子 |

---

## 四、重要 PR 进展

过去 24 小时无 PR 更新，本节省略。

---

## 五、功能需求趋势

1. **MCP 生态深度适配**（最集中）：MCP OAuth 网关透传（[#5674](https://github.com/github/copilot-cli/issues/5674)）、自定义重定向路径（[#5676](https://github.com/github/copilot-cli/issues/5676)）、DCR client_name 兼容（[#4906](https://github.com/github/copilot-cli/issues/4906)）、WebMCP 优先调用（[#5765](https://github.com/github/copilot-cli/issues/5765)）——远程 MCP 集成是当前最强需求方向
2. **企业/托管部署**：控制面认证 for 隔离 worker（[#5763](https://github.com/github/copilot-cli/issues/5763)）、EMU OIDC 配置（[#5759](https://github.com/github/copilot-cli/issues/5759)）、GHES 凭据 helper 遵从（[#5760](https://github.com/github/copilot-cli/issues/5760)）
3. **多会话/远程控制健壮性**：共享目录锁竞争（[#5758](https://github.com/github/copilot-cli/issues/5758)）、token 刷新后远程断连（[#5761](https://github.com/github/copilot-cli/issues/5761)）
4. **会话管理体验**：归档聊天视图与恢复（[#5482](https://github.com/github/copilot-cli/issues/5482)）、历史导航按会话隔离（[#5576](https://github.com/github/copilot-cli/issues/5576)）
5. **可观测性**：OTel 事件补充 MCP 传输/主机信息（[#5659](https://github.com/github/copilot-cli/issues/5659)）

---

## 六、开发者关注点

- **认证是企业用户最大痛点**：Entra 登录窗口失灵、OIDC 权限声明不透明、远程控制 token 刷新 401 断连、凭据碎片耗尽系统库——认证相关 Issue 占比约三分之一
- **上下文用量与膨胀**：v1.0.127 官方修复了用量估算虚高，社区仍在反馈指令文件重复加载等真实膨胀场景，说明这是持续关注的核心指标
- **模型路由稳定性**：Free 账户回退到退役模型、第三方模型 400 错误，暴露出模型可用性降级链路缺乏验证
- **误导性负结果危害大**："Found 0 tools" 与 "No tools found" 这类看似成功实则错误的返回，会让智能体做出错误的自主决策，社区对暂态与失败的可区分性诉求强烈
- **安全软件冲突**：Cortex XDR 将 Copilot 的 git 调用判定为父进程伪造并击杀 shell（[#5478](https://github.com/github/copilot-cli/issues/5478)），企业安全环境下的进程行为合规值得关注

---
*数据截至 2026-12-15，统计窗口：过去 24 小时*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-15

> 数据来源：github.com/anomalyco/opencode

## 今日速览

今日无新版本发布，但社区修复活动异常活跃：贡献者们集中提交了一大批针对 agent 切换时模型/消息状态保持的修复 PR，以及多个桌面端体验优化。移动端 Android 配对的 SSL 握手失败问题（#71113）是今日新出现的高优先级 bug。老牌功能请求“恢复前台 Subagent 执行”（#64073）评论数已增至 43 条，持续发酵。

---

## 社区热点 Issues

1. **[#64073](https://github.com/anomalyco/opencode/issues/64073) [FEATURE]: 恢复前台 Subagent 执行**（43 评论，26 👍）
   一个月的老 issue，仍是社区讨论焦点。用户希望 subagent 能在前台执行以便观察和干预，涉及 v2 核心架构调整。

2. **[#71113](https://github.com/anomalyco/opencode/issues/71113) Android 通过 OpenTunnel 中继配对失败（SSLHandshakeException）**
   今日新报：Android 端 (0.9.2) 无法完成配对，而 iOS 用同一链接可正常连接——平台差异化的 TLS 问题，值得移动端用户警惕。

3. **[#69151](https://github.com/anomalyco/opencode/issues/69151) Session WebSocket 连接数超限应回退到 HTTP**
   提供商返回 `websocket_connection_limit_reached` 时，OpenCode 的一次性轮换重试策略仍会失败。涉及 Go 推理层架构设计讨论。

4. **[#71337](https://github.com/anomalyco/opencode/issues/71337) 切换 agent 会话会“串”到其他会话选的模型**
   今日新报且已有对应 PR 修复（#71339/#71346）。会话内切换 agent 时模型被替换为最近在其他窗口/会话选择的模型，属状态隔离 bug。

5. **[#54375](https://github.com/anomalyco/opencode/issues/54375) Plan/Build 切换时保持 tab 各自的模型**（16 评论，14 👍）
   与 #71337 同族的长期诉求，今日多条 PR 集中回应，可能迎来收敛。

6. **[#62127](https://github.com/anomalyco/opencode/issues/62127) 切换 agent 重新着色历史用户消息（v2 回归）**
   Plan 模式发送的橙色消息在切到 Build 后变蓝，v1 行为是保持原色。已有修复 PR #71348。

7. **[#71313](https://github.com/anomalyco/opencode/issues/71313) EffectFlock 时钟滞后阻塞 OAuth 刷新**
   今日新报：`LockTimeoutError` 导致向 `openai/gpt-6.2-sol` 发请求时等待 5 分钟后鉴权失败，锁目录实际为空——疑似系统时钟漂移相关的锁恢复逻辑缺陷。

8. **[#71281](https://github.com/anomalyco/opencode/issues/71281) Free tier 限额提示 bug**（已关闭）
   免费层限额重置时间显示异常，今日快速关闭，说明维护者响应及时。

9. **[#47612](https://github.com/anomalyco/opencode/issues/47612) v2 npm 包增加 android 支持以便 Termux 兼容**（7 评论）
   Termux 上实际可运行，仅因 npm OS 白名单被拒装。对移动/低功耗开发场景用户是低成本高收益改进。

10. **[#71307](https://github.com/anomalyco/opencode/issues/71307) 已删除会话的 tab 永久显示为 "Unknown Session"**
    桌面端 tab 条不清理失效会话，每次启动都会 404 重试，只能手改 UI 状态数据库删除。

---

## 重要 PR 进展

1. **[#71339](https://github.com/anomalyco/opencode/pull/71339) / [#71346](https://github.com/anomalyco/opencode/pull/71346) fix: agent 切换时保持会话模型（TUI + cli-rs 双端口）**
   两个 PR 配套修复 #71337，确保新旧 TUI 行为一致——典型的多前端同步修复模式。

2. **[#71348](https://github.com/anomalyco/opencode/pull/71348) fix: agent 切换后保持用户消息原色**
   基于 `agent-switched` 事件按发送时的 agent 着色，修复 #62127。

3. **[#71350](https://github.com/anomalyco/opencode/pull/71350) / [#71341](https://github.com/anomalyco/opencode/pull/71341) fix: 桌面终端鼠标事件性能**
   #71341 合并了鼠标移动事件的合并与节流（修复 lazygit 卡顿），#71350 是当天即提交的后续回归修复，节奏很快。

4. **[#71331](https://github.com/anomalyco/opencode/pull/71331) fix: 直接键入 @skill-id 即可附加 skill**
   使行为与文档一致（不必从弹窗选择），关闭 #71327。

5. **[#71333](https://github.com/anomalyco/opencode/pull/71333) fix: 折叠 execute 调用时保留 URL 主机名**
   改进中间截断策略，优先缩短路径而非吞掉 host。

6. **[#71344](https://github.com/anomalyco/opencode/pull/71344) fix: 忽略过期的项目列表响应**
   为 `Request::Projects` 引入 generation 机制，修复 #71343 的旧响应覆盖新项目列表问题。

7. **[#71284](https://github.com/anomalyco/opencode/pull/71284) fix: 移植 shell-mode `!` 门控与 gateway 模型加载到 cli-rs**
   backport tick 151，体现 cli-rs 与主 CLI 的持续移植同步。

8. **[#71338](https://github.com/anomalyco/opencode/pull/71338) feat: xai-video 队列/步骤进度展示与取消**
   视频生成不再显示盲等 "pending 0%"，支持 DELETE 取消，补齐 AI 生成体验。

9. **[#71329](https://github.com/anomalyco/opencode/pull/71329) fix: 支持非拉丁键盘布局下的浏览器注释快捷键**
   Cyrillic 布局时 Command+Shift+C 被网页吞掉——国际化细节的贴心修复。

10. **[#67348](https://github.com/anomalyco/opencode/pull/67348) fix: 保留压缩记录与未回答的问题**
    修复自动压缩被中断时的 finalize 时序问题及新问题的保留，解决 #67347。

---

## 功能需求趋势

- **Agent/会话状态一致性**：最突出的主题。#54375、#62127、#71337、#71346 等一系列 issue + PR 显示社区强烈要求“切换 agent 时模型、消息颜色、会话上下文各自隔离”。今日修复 PR 密集落地，预计近期收敛。
- **移动端与多端体验**：Android 配对失败 (#71113)、web 移动端 agent picker (#62332)、Termux 支持 (#47612)——移动场景是 v2 的明显薄弱区。
- **Subagent 执行模型**：前台 subagent 执行 (#64073，43 评论) 是呼声最高的核心功能请求。
- **桌面端 UX 打磨**：今日出现多个小而精的设置项请求（指针光标 #70603、归档确认 #70365、图片粘贴行为 #70372），集中在 @apoorvdarshan 一位高频用户。
- **企业/账号鉴权**：ChatGPT 登录 403 (#69700)、OAuth 锁超时 (#71313)、公司账号登录提示 (#71222) 等，鉴权链路问题分散但持续。

## 开发者关注点

- **TUI 双实现维护成本**：cli-rs 与 TypeScript TUI 的同步移植（如 #71339/#71346、#71284）成为常态，bug 需修两遍，是 v2 架构的持续负担。
- **锁与时间相关的基础设施脆弱性**：#71313 的 EffectFlock 问题提示鉴权层对时钟漂移、陈旧锁的处理不够健壮。
- **连接恢复策略单一**：#69151 指出 WebSocket 失败仅有一次性轮换重试，缺少 HTTP 回退路径。
- **免费层限额提示不准确**（#71281）：轻量但影响体验，已快速处理。
- **可访问性债务**：#57491 揭示 web UI 多个控件对屏幕阅读器不可见，桌面端性能问题（#71323 鼠标事件）也需长期关注。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-15

## 📰 今日速览

今天 Qwen Code 发布了 **v0.30.2**（Goal verifier 反馈保留 + 一键 Care Mode 高对比度预设），但 release workflow 首次构建失败，触发补发修复。生态方向上，**Managed Agent 大分支（外部工作区 + hosted 执行 + 会话交付物）今日正式合入 main**，同时 Web Shell 迎来 Context Inspector、Split View 等一波密集的 UX 升级。CI 健康度仍是最大噪音源：#14724 这条 Managed Agent gate 失败追踪 issue 已累积 **766 条评论**，持续近两个月未关闭。

## 🚀 版本发布

- **v0.30.2**：Goal verifier 反馈在携带它的续写到达模型前会一直保留，被拒绝的补全能保住拒绝原因（[#20597](https://github.com/QwenLM/qwen-code/pull/20597)）；新增一键 Care Mode 高对比度配色预设。
- **v0.30.1**：Managed Agent 审批模式在会话创建、回读与策略变更间保持一致，不支持的模式会返回可用列表（[#20341](https://github.com/QwenLM/qwen-code/pull/20341)）。
- **Desktop v0.30.1**：同步了 Managed Agent 审批能力对齐改动。
- **SDK TypeScript v0.1.53**：捆绑 CLI v0.30.1。
- ⚠️ 注意：v0.30.2 发布时 quality job 失败过一次（[#20766](https://github.com/QwenLM/qwen-code/issues/20766)），后续补跑成功；导出渲染上传也出现过 ossutil 超时。

## 🔥 社区热点 Issues

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724)** — Main CI Managed Agent gate 失败，无定位测试。长期追踪 issue，766 条评论，10 月至今仍未关闭，是社区 CI 稳定性的最大痛点。
2. **[#20068](https://github.com/QwenLM/qwen-code/issues/20068)** — Hosted Session 基于校验过的恢复 checkpoint + journal tail 的冷恢复设计提案（P2 性能/延迟方向），今日活跃讨论中。
3. **[#19346](https://github.com/QwenLM/qwen-code/issues/19346)** — CI/CD 凭据隔离全量计划（P1 安全），机器人工作流与发布管道的 PAT 替换分批推进；配套 Batch 3 见 [#20563](https://github.com/QwenLM/qwen-code/issues/20563)。
4. **[#2128](https://github.com/QwenLM/qwen-code/issues/2128)** — 长会话内存无限增长（UI History 数组无上限），P1 级核心问题，今日关闭——值得确认修复效果。
5. **[#13415](https://github.com/QwenLM/qwen-code/issues/13415)** — 本地 Qwen3.x 经 OpenAI 兼容端点被假定 1M 上下文，导致自动压缩从不触发，实际 262K 就溢出。本地模型用户高频踩坑，今日关闭。
6. **[#17832](https://github.com/QwenLM/qwen-code/issues/17832)** — MCP 服务器仍在连接中被报告为 failed，后续到达的工具永远到不了模型（status: ready-for-human），VS Code 用户影响面广。
7. **[#16683](https://github.com/QwenLM/qwen-code/issues/16683)** — Desktop 0.27 在 Intel x64 Mac 上崩溃（Node runtime fatal error），今日关闭。
8. **[#18984](https://github.com/QwenLM/qwen-code/issues/18984)** — Windows 独立更新挂起：`qwen-update.bat` 的 tasklist|find 等待循环在 PID 已死时阻塞。P2，仍开放。
9. **[#20413](https://github.com/QwenLM/qwen-code/issues/20413)** — 扩展 MCP `trust: true` 绕过确认、Agent deny 规则大小写敏感、项目级 agent 文件覆盖用户工具限制——多个安全问题打包，P1，今日快速关闭。
10. **[#20541](https://github.com/QwenLM/qwen-code/issues/20541)** — ACP 共享循环下 Goal 激活时后台结果/定时任务报 "exact turn permit" 错误，P1，今日关闭。

## 🔧 重要 PR 进展

1. **[#20691](https://github.com/QwenLM/qwen-code/pull/20691)** — ⭐ Managed Agent 大分支合入 main：外部工作区授权与准备、hosted turn 的主机动作/扩展处理、会话交付物访问。今日最重要的合入。
2. **[#20801](https://github.com/QwenLM/qwen-code/pull/20801) / [#20799](https://github.com/QwenLM/qwen-code/pull/20799)** — 修复冻结 V1 基线 digest，恢复 `qwen serve --managed` 启动；配套在 V2 创建恢复镜像表，保证升级路径。
3. **[#20712](https://github.com/QwenLM/qwen-code/pull/20712)** — PermissionDenied hook 可返回 `retry: true` 告知模型可重试一次，已关闭合入。
4. **[#20641](https://github.com/QwenLM/qwen-code/pull/20641)** — 归档会话 ledger 持久化 `archivedAt`，服务端归档排序，SDK 能力门控支持。
5. **[#20694](https://github.com/QwenLM/qwen-code/pull/20694)** — Web Shell 上下文面板显示自动压缩前的 token 余量并在仪表上标记阈值（Context Inspector 系列）。
6. **[#19881](https://github.com/QwenLM/qwen-code/pull/19881)** — Web Shell 分屏视图 Slice 2：网格布局、调整/重排、新会话面板、侧栏指示与安全链接分享。
7. **[#19900](https://github.com/QwenLM/qwen-code/pull/19900)** — 性能：消除多工作区 daemon 启动时 `O(3N)` 冗余全局配置读取，延迟后台任务风暴。
8. **[#20596](https://github.com/QwenLM/qwen-code/pull/20596)** — 失败的 daemon 通知 turn 恢复为 `interrupted_prompt` 而非“认证干净”，修正后台通知中断语义。
9. **[#20714](https://github.com/QwenLM/qwen-code/pull/20714)** — 模型选择器改为会话局部生效，生成中延迟到下一 turn 切换，避免打断当前会话。
10. **[#20798](https://github.com/QwenLM/qwen-code/pull/20798)** — 发布流水线：导出渲染上传路由到专用 ECS 池，解决 v0.30.2 发布时的 ossutil 超时。

## 📈 功能需求趋势

- **Web Shell UX 密集迭代**：Context Inspector（P0/P1/P2 三连）、分屏、建议编辑/发送分离、PR 菜单过滤——前端体验是当前最活跃的开发方向。
- **托管/服务化架构**：Managed Agent、`qwen serve` 独立包化（#19476）、Hosted Session checkpoint 恢复（#20068）、多工作区 daemon 性能（#19900）。
- **上下文与内存管理**：自动压缩触发时机（#20673）、会话级关闭自动记忆读写（#20297 已实现）、记忆规则仅 advisory 无强制（#17667）。
- **安全加固**：CI 凭据隔离批次推进、扩展/MCP trust 语义收紧。
- **国际化与 IDE 集成**：VS Code Companion UI 本地化复用 CLI locale packs（#13967，仍开放）。

## ⚠️ 开发者关注点

- **CI 稳定性是最大噪音**：过去 24 小时 Top 30 Issues 中超过三分之一是 CI 失败机器人报告（Managed Agent gate、E2E、Qwen Code CI），#14724 累积 766 条评论说明主分支 gate 长期不稳定，社区反复被淹没。
- **发布可靠性**：v0.30.2 quality job 失败、上传超时，发布管道的 ECS 专用池修复（#20798）值得升级用户留意。
- **本地/自托管模型用户**：1M 上下文错误假设（#13415）虽已关闭，但提醒 OpenAI 兼容端点用户显式配置上下文窗口。
- **MCP 用户体验**：连接中 ≠ 失败（#17832），长启动时间的 MCP 服务器工具丢失问题仍待人工处理。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*