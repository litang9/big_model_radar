# AI CLI 工具社区动态日报 2026-12-26

> 生成时间: 2026-12-25 23:57 UTC | 覆盖工具: 7 个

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

# AI CLI 工具横向对比分析报告
**数据窗口：2026-12-26 | 数据来源：各项目 GitHub 公开动态**

---

## 1. 生态全景

AI CLI 工具已从单一命令行助手演进为**多端（CLI + 桌面 + Web Shell + 远程控制）、多代理、托管化**的开发平台。头部工具（Claude Code、Codex、Qwen Code）的竞争焦点已转向**额度透明度、Agent 可靠性和上下文工程**，而供应侧的不确定性（配额异常、模型路由回落、免费层锁死）成为跨厂商的共同痛点。社区贡献高度活跃——圣诞假日仍未中断迭代，Gemini CLI 当日仍有 6 个新 PR。MCP 生态成为事实标准，各工具均在强化沙箱、权限治理与插件体系。

---

## 2. 各工具活跃度对比

| 工具 | 热点 Issues（24h） | PR 动态（24h） | Release | 当前焦点 |
|---|---|---|---|---|
| **Claude Code** | ~15（含 #120439 争议帖 26 评论） | 1（已关闭） | 无 | 假日额度失效争议、Remote Control 中断 |
| **Codex** | 10+（额度类集中爆发） | 1（安全修复，已关闭） | 2 个 alpha（0.181.0-alpha.21/22） | 配额异常消耗、模型路由回落疑云 |
| **Gemini CLI** | 10 | 10+（6 个圣诞日新 PR） | 无 | Subagent 假成功、AST 工具、压缩/rewind 修复 |
| **Copilot CLI** | 9（5 条 Windows 相关） | 0 | **3 个版本（v1.0.130-9/10/11）** | Windows 启动挂起、BYOK reasoning 缺失 |
| **OpenCode** | 10（#59387 累计 524 评论） | 10 | 无 | 免费层配额锁死、内存泄漏专项治理 |
| **Qwen Code** | 10（CI 类占近半） | 10 | 1（bun-aot-preview-v0.31.1） | CI flaky 治理、Web Shell 平台化 |
| **Kimi Code** | 0 | 1（长尾 PR 关闭） | 无 | 年末静默期 |

---

## 3. 共同关注的功能方向

### 3.1 额度/成本透明度（最大公约数，5/7 工具）
- **Claude Code**：#120439 假日额度提前失效、#118940 限额错误不指明具体耗尽项
- **Codex**：#70408（单请求 10 分钟耗 30% 额度）、#68640（缓存未命中 95.6% 导致扣费）、#70736（模型回落疑云）
- **OpenCode**：#59387（524 条评论的免费层主帖）、#76259（周/日配额互锁）
- **Qwen Code**：#22149 本地 Usage 估算 PR
- **Copilot CLI**：BYOK reasoning 流缺失（成本可感知性变体）

**信号**：计量、告警、请求粒度明细是全行业未满足需求，且与信任度直接挂钩。

### 3.2 上下文压缩与长会话管理（4/7 工具）
- Claude Code #118185（结构化 compact）、Gemini CLI 三个压缩/rewind 修复 PR、Qwen Code #21805（分块压缩）、Codex #50771（任务中途丢失）

### 3.3 沙箱/权限治理（4/7 工具）
- Claude Code #44180（Linux Unix socket）、Codex #65305（仓库级治理 RFC）、Gemini CLI #19873/#22672、Copilot CLI #5849（Agent 强杀用户进程）

### 3.4 Windows/平台兼容（4/7 工具）
- Copilot CLI（5 条集中爆发）、Claude Code（Remote Control + stale 批量关闭）、OpenCode（CRLF 损坏修复）、Codex（Computer Use 短板）

### 3.5 MCP 生态深化（4/7 工具）
- Copilot CLI（独立 MCP token 已落地）、Qwen Code（Kling AI 主动接入）、Claude Code（Unix socket 阻碍本地 IPC MCP）、OpenCode（MCP 视图降级）

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | 远程/多端工作流、桌面端打磨、插件生态 | 重度专业开发者、移动办公人群 | TUI + Desktop + Remote Control，闭源集中式 |
| **Codex** | 模型能力迭代、agent 治理原语 | ChatGPT 订阅用户、自动化管线 | Rust 高频 alpha（日级发版），模型路由侧持续演进 |
| **Gemini CLI** | Subagent 编排、AST 工具、token 效率 | Agent 工程化实践者 | 开源、官方主导 workstream、TS 为主 |
| **Copilot CLI** | BYOK/第三方模型、企业网络、GitHub 深度集成 | 企业 Windows 用户、VS Code 生态 | 私有分支开发 + 快速小版本发布，闭源 |
| **OpenCode** | 免费层、成本控制、Rust/T 双实现 | 价格敏感用户、自托管倾向者 | 开源多 provider，V1→V2 迁移期 |
| **Qwen Code** | Web Shell/托管平台化、性能工程 | 多平台扩展用户、中文社区 | Bun AOT 分发、Node 瘦身、OpenTelemetry |
| **Kimi Code** | Claude 兼容模式 | 生态跟随者 | 静默期，贡献响应缓慢 |

**关键洞察**：Qwen Code 正从 CLI 转向托管平台形态（约半数 PR 围绕 Web Shell），是形态演进最激进的项目；Codex 沉迷于迭代节奏但付出稳定性代价；Gemini CLI 最聚焦“Agent 可信度”这一深层问题。

---

## 5. 社区热度与成熟度

- **最活跃**：OpenCode（524 条评论的常青 issue）、Claude Code（争议性话题驱动）、Codex（额度危机引发的爆发式反馈）
- **快速迭代**：Codex（2 alpha/日）、Copilot CLI（3 release/日）、Gemini CLI（圣诞日仍有新 PR + 当日闭环修复）
- **成熟稳定**：Claude Code（无发版，以存量 issue 讨论为主，进入细节打磨期）
- **转型期**：Qwen Code（工程化投入重——CI 治理、内存优化、多平台分发，但 CI 噪音淹没了产品信号）
- **休眠**：Kimi Code（完全静默）

**成熟度分层**：Claude Code/Gemini CLI 处于“打磨体验”阶段；Codex/OpenCode 处于“稳定性补课”阶段；Qwen Code 处于“架构扩张”阶段。

---

## 6. 值得关注的趋势信号

1. **供应侧信任危机是 2026 年末最大行业事件**：Codex 模型路由回落（#70736 系统性指纹验证）+ 全行业配额异常，提示开发者：**不要将额度承诺写入关键自动化管线的假设**，应加预算上限与降级路径（OpenCode #75868/#59674 的“无人值守防失控”需求即是回应）。

2. **Subagent 可靠性成为下一个竞争高地**：Gemini CLI 的“假成功”问题（#22323）揭示行业通病——**Agent 状态上报不可信**。自动化场景下应对子代理结果做独立校验。

3. **CLI 正在让位于平台形态**：Qwen Code 的 Web Shell/托管化、Claude Code 的桌面/远程控制、Codex 的 Dots UI，共同指向“CLI 作为入口、平台作为形态”的融合趋势。

4. **安全边界收紧成为合规刚需**：三个工具同日出现权限/沙箱/本地文件权限动态（Codex #70646、Copilot #5849、Gemini #22672）。**建议生产环境用户优先升级含安全修复的版本**（如 Codex alpha 用户关注 #70646）。

5. **社区自动化流程存在误伤风险**：Claude Code 和 OpenCode 均出现 stale 机器人批量关闭有效反馈/贡献的现象。**依赖 GitHub issue 追踪的上游问题时应自行留档复现场景**。

6. **CJK 本地化是被低估的差异化机会**：Qwen Code #22511（中日韩分词失效）提示中文用户评估工具时应将搜索/检索的 CJK 支持纳入测试项。

---

*免责声明：模型指纹、额度异常等数据为社区报告，尚待各厂商官方确认；Kimi Code 处于静默期，样本代表性有限。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
（数据来源：github.com/anthropics/skills，截止 2026-12-26）

---

## 一、热门 Skills 排行（按 PR 活跃度/影响力）

| # | Skill / PR | 功能与讨论热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复（MCP≥2 兼容）** [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 mcp≥2.0 的 `streamable_http_client` 重命名及自定义 header 新方式，修复 #1668。反映 MCP 生态 API 快速演进对 Skills 基础设施的冲击 | OPEN |
| 2 | **skill-creator 触发评测修复** [#1298](https://github.com/anthropics/skills/pull/1298) | 修复触发率评测中并行 worker 竞争、Windows `select()` 失败、运行错误被误判为“未触发”等问题。关联 Issues #556、#1352、#1383，是社区抱怨最集中的元工具 | OPEN |
| 3 | **Pyxel 复古游戏开发 Skill** [#525](https://github.com/anthropics/skills/pull/525) | 由 Pyxel 作者 kitao 本人提交，覆盖 2D 游戏构建、调试、试玩。存续 9 个月仍在更新，是最长寿的社区 Skill PR 之一 | OPEN |
| 4 | **Notion Spec → 实现 + 简历审计** [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术 Spec 转为带验收标准的 Notion 任务清单。体现“文档 → 可执行工作流”方向 | OPEN |
| 5 | **webapp-testing 安全加固** [#1980](https://github.com/anthropics/skills/pull/1980) | 消除 `shell=True` 导致的命令注入风险（CWE-78），反映社区对 Skill 脚本安全审计意识增强 | OPEN |
| 6 | **md2video-audio** [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown 直接编译为带拟真配音的 MP4 视频（Marp + TTS），内容创作自动化方向 | OPEN |
| 7 | **document-typography** [#514](https://github.com/anthropics/skills/pull/514) | 修复 AI 生成文档的排版问题（孤行、寡字、编号错位）——“用户不会主动要求但确实影响质量”的典型 Skill | OPEN |
| 8 | **AdityaxDeore 修复系列** [#2211](https://github.com/anthropics/skills/pull/2211) / [#2212](https://github.com/anthropics/skills/pull/2212) / [#2214](https://github.com/anthropics/skills/pull/2214) / [#2215](https://github.com/anthropics/skills/pull/2215) | 集中修复 mcp-builder、pdf 表单字段、web-artifacts-builder 依赖失锁、GIF 帧转换等多个长期 Issue（#2201/#1883/#1893/#1886），是近两月最高产贡献者 | OPEN |

---

## 二、社区需求趋势（Issues 提炼）

1. **安全与信任边界**（最热，48 条评论）：社区 Skill 冒用 `anthropic/` 命名空间，用户在不知情下授予高权限 → [#492](https://github.com/anthropics/skills/issues/492)
2. **组织级 Skill 分发/共享**：企业内共享 Skill 库、直接分享链接，而非手动传 `.skill` 文件 → [#228](https://github.com/anthropics/skills/issues/228)
3. **评测框架可靠性**：run_eval 触发率为 0%、多 worker 误报、Windows 兼容性 → [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383)
4. **上下文经济学**：`claude-api` Skill 单次注入 ~156k token 耗尽上下文 → [#1487](https://github.com/anthropics/skills/issues/1487)；compact-memory 压缩 agent 状态 → [#1329](https://github.com/anthropics/skills/issues/1329)
5. **质量治理类 Skill 提案**：推理质量三道关卡流水线、agent-governance 安全治理 → [#1385](https://github.com/anthropics/skills/issues/1385)、[#412](https://github.com/anthropics/skills/issues/412)
6. **跨平台（Windows）兼容与运维细节**：AF_UNIX 崩溃、LibreOffice 超时误报成功、插件重复安装 → [#1120](https://github.com/anthropics/skills/issues/1120)、[#189](https://github.com/anthropics/skills/issues/189)

---

## 三、高潜力待合并 Skills（活跃且未合并）

- **#1742 mcp-builder MCP≥2 适配**：明确关联 Issue #1668，是 MCP 升级路径上的关键补丁
- **#1298 skill-creator 评测隔离修复**：回应了 3+ 个高讨论量 Issue，合并动机强
- **#525 Pyxel skill**：9 个月持续维护，作者即上游库作者，质量背书充分
- **#2214 web-artifacts-builder 依赖锁定**：上游 v4 破坏性更新导致实际故障，属紧急修复
- **#1792 docx LibreOffice 超时误报修复**：正确性 bug（假成功），典型可快速合并项

---

## 四、生态洞察（一句话）

**社区当前最集中的诉求是“Skill 的可信度”——从命名空间安全边界、评测工具的可信度，到跨平台可靠性——即在使用 Skill 之前，先要能信任 Skill 本身。**

---

# Claude Code 社区动态日报 — 2026-12-26

## 1. 今日速览

昨夜无新版本发布，社区焦点集中在**假日免费额度提前失效争议**（#120439，26 条评论引爆讨论）以及多个长期功能需求持续升温。远程控制、桌面端和沙箱安全是本期高频关键词。另有多条 issue 因 stale 被批量关闭。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

| # | 标题 | 关注理由 |
|---|------|----------|
| [#120439](https://github.com/anthropics/claude-code/issues/120439) | 假日免费额度在 11:59pm PT 整分钟开始时即消失 | 26 条评论，用户质疑官方页面“到 11:59pm 可用”的表述存在误导，情绪激烈，涉及时区边界语义与计费透明度 |
| [#14027](https://github.com/anthropics/claude-code/issues/14027) | 单次 Ctrl+D 退出 CLI | 69 👍 / 22 评论，一年老需求，双击退出的时序问题持续困扰用户，是 TUI 交互最热门诉求 |
| [#104784](https://github.com/anthropics/claude-code/issues/104784) | 双向语音转代码（voice-to-code） | 19 👍，语音交互方向长期需求，仍有活跃讨论 |
| [#44180](https://github.com/anthropics/claude-code/issues/44180) | Linux bwrap 沙箱缺少 Unix socket 白名单配置 | 20 👍，macOS 有 `allowUnixSockets` 但 Linux seccomp 全量禁用，阻碍 MCP 类本地 IPC 工具 |
| [#77026](https://github.com/anthropics/claude-code/issues/77026) | Headless `--json-schema` 下模型将数组序列化进字符串属性 | 结构化输出可靠性 bug，可能静默接受占位符，对自动化管线风险高 |
| [#109909](https://github.com/anthropics/claude-code/issues/109909) | Remote Control 升级后不再创建设备密钥，bridge 403 | 11-13 起中断且无法自愈，影响 VS Code + 手机远程工作流 |
| [#113433](https://github.com/anthropics/claude-code/issues/113433) | Windows 上 Remote Control 文件夹对云端会话恒为 `not_available` | Windows 用户远程访问本地文件夹完全不可用 |
| [#116129](https://github.com/anthropics/claude-code/issues/116129) | 桌面端插件 Pane 滚动时 `ui.render` 每秒重绘数十次并重置滚动位置 | 暴露插件渲染架构性能缺陷，插件生态体验的直接痛点 |
| [#118185](https://github.com/anthropics/claude-code/issues/118185) | 为 `/compact` 内置结构化上下文存储 | 长会话多 agent 场景下纯文本摘要丢失决策细节，是 context 管理方向的高质量提案 |
| [#118940](https://github.com/anthropics/claude-code/issues/118940) | 限额错误不指明耗尽的具体限制，多 agent 会话中途全停 | 修正后的报告指出错误信息可观测性不足导致在途工作丢失 |

另注：一批 Windows/desktop 相关 issue（如 [#111670](https://github.com/anthropics/claude-code/issues/111670)、[#111678](https://github.com/anthropics/claude-code/issues/111678)、[#111684](https://github.com/anthropics/claude-code/issues/111684) 等）昨被 stale 机器人批量关闭，社区可见度下降。

## 4. 重要 PR 进展

过去 24 小时仅 1 条 PR 更新，且已关闭：

- [#54749](https://github.com/anthropics/claude-code/pull/54749)（CLOSED）**hookify 规则支持从 `~/.claude` 全局加载**：使 hookify 规则可跨项目复用，项目级同名规则可覆盖全局规则。此 PR 被关闭但需求本身（全局配置复用）仍具参考价值。

## 5. 功能需求趋势

- **Remote Control / 多端协作**：#109909、#113433、#95478、#112106——iOS 深链、Windows 文件夹访问、VS Code 设备信任等，移动远程工作流是最大需求聚集地
- **桌面端体验打磨**：#100738（Dock 未读角标）、#114068（窗口级缩放）、#109693（侧栏新建会话）——桌面 Code tab 进入细节完善阶段
- **会话与上下文管理**：#118185（结构化 compact）、#94093（搜索命中工具结果导致误匹配）
- **TUI 交互**：#14027（Ctrl+D 退出）、#111670（提示词钉顶，已有社区 mod 方案 pin-prompt）
- **沙箱与安全**：#44180（Linux Unix socket）、#111652（安全分类器误杀合法杀毒修复任务）
- **成本/额度可观测性**：#118940、#114270（tooltip 缺少 Fable 限额）、#120439

## 6. 开发者关注点

1. **额度/限额透明度**是当前最大痛点：免费额度失效时机争议、错误信息不指明耗尽的限额、面板显示不全，三线并发
2. **多 agent 会话的鲁棒性**：限额中断导致在途任务全损、并发会话共享 git clone 的冲突（#88862），自动化场景可靠性仍是短板
3. **Windows / Linux 平台体验差距**：Windows Remote Control、桌面窗口管理问题集中；Linux 沙箱能力落后 macOS
4. **插件生态仍早期**：渲染性能、`userConfig` 缺提示、上传体验均有反馈
5. **stale 批量关闭值得警惕**：多条含完整复现场景的有效报告被自动关闭，可能造成社区反馈流失

---
*数据来源：anthropics/claude-code GitHub | 统计窗口：过去 24 小时*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-26 | 数据来源：github.com/openai/codex**

---

## 1. 今日速览

Codex CLI 发布两个 alpha 版本（0.181.0-alpha.21 / alpha.22），持续高频迭代。社区焦点集中在 **用量配额异常消耗**（多个新 Issue 报告 5 小时额度被快速耗尽）和 **模型路由疑似异常**（用户指纹检测显示请求的 gpt-6.3-astra 等新模型实际回落到 gpt-5.6-luna）。此外，一个安全相关的 PR 被合并，收紧了 rollout 日志与 session 索引的文件权限。

---

## 2. 版本发布

- **rust-v0.181.0-alpha.22** / **rust-v0.181.0-alpha.21**（[Releases](https://github.com/openai/codex/releases)）
  均为 alpha 预发布，官方未附带详细 changelog，延续 Rust 端高频 alpha 迭代节奏。当前 CLI 稳定版仍为 0.180.x。

---

## 3. 社区热点 Issues

1. **[#68860](https://github.com/openai/codex/issues/68860) — Dots 中 gpt-6.3-astra 原生子代理启动被拒绝**（64 评论 / 42 👍）
   模型列表中可选但实际启动报"不支持"，UI 与后端能力不一致的典型案例，评论数今日最高。

2. **[#50771](https://github.com/openai/codex/issues/50771) — Codex 频繁中途停止、丢失任务**（36 评论 / 41 👍）
   长期存在的行为问题：模型口头承诺继续却提前结束回合，严重影响工作流连续性，社区共鸣度高。

3. **[#65305](https://github.com/openai/codex/issues/65305) — RFC：仓库级治理作为一等公民原语（超越 AGENTS.md）**（35 评论）
   高质量架构提案，主张将权限、沙箱策略等项目治理能力标准化进 agent 生命周期，引发深度讨论。

4. **[#67455](https://github.com/openai/codex/issues/67455) — Pro 账号遭遇 "model at capacity" + 300-380 秒 server_overloaded 退避**（26 评论）
   使用率仅 1% 却频繁过载，且指纹报告 gpt-6-luna，与 #70736 的模型回落问题相互印证。

5. **[#68640](https://github.com/openai/codex/issues/68640) — 恢复会话时 95.6% 输入未命中缓存，导致大量额度扣除**（17 评论）
   持久化缓存失效直接转化为配额消耗，与今日多条额度投诉形成链条。

6. **[#70408](https://github.com/openai/codex/issues/70408) — 单次请求 10 分钟耗尽 30% 五小时额度**（5 评论）
   12 月 23 日新报，用量回归问题最新的典型案例。

7. **[#70762](https://github.com/openai/codex/issues/70762) — GPT-6.2 Sol 16 秒消耗 6% 额度**（4 评论）
   简单本地文件搜索即产生异常扣费，数据记录较完整。

8. **[#67815](https://github.com/openai/codex/issues/67815) — gpt-6.3-astra 上 84% 回合报 "Request blocked"**（14 评论）
   Plus 用户在特定模型上的连通性严重受损。

9. **[#70736](https://github.com/openai/codex/issues/70736) — 多模型请求一致指纹为 gpt-5.6-luna（7 轮 21 次采样）**（2 评论）
   系统性验证了模型路由回落猜想，可能是用量异常的根因，值得官方优先排查。

10. **[#14482](https://github.com/openai/codex/issues/14482) — 请求 `codex --name` 启动时命名会话**（15 评论 / 27 👍）
    小而实用的 CLI 增强，长期高票，社区需求明确。

其他值得留意：[#70667](https://github.com/openai/codex/issues/70667)（对配额重置机制的吐槽帖，措辞犀利）、[#70763](https://github.com/openai/codex/issues/70763)（周额度刷新日期被推迟）。

---

## 4. 重要 PR 进展

过去 24 小时仅更新 1 条 PR：

- **[#70646](https://github.com/openai/codex/pull/70646) [已关闭] — 限制 rollout 日志与 session 索引仅所有者可读（Unix）**
  修复本地安全隐患：在 `umask 022` 下，同机其他用户可能读取 rollout 日志与会话名称。现按所有者权限创建 `session_index.json` 等文件。属于值得用户尽快升级获取的安全修复。

---

## 5. 功能需求趋势

- **用量透明与计费可控性**：今日新增 Issue 中 rate-limits 类占比显著，社区强烈要求按请求粒度的 token/额度消耗明细。
- **Agent 治理与权限模型**：#65305（仓库级治理）、#28437（PreToolUse `ask` 决策）、#64487（沙箱模式被项目配置覆盖）显示治理原语是讨论热点。
- **会话/线程管理**：#14482（`--name`）、#54991（外部唤醒空闲会话）、#40467（按任务隔离浏览器会话）。
- **Windows / Computer Use 体验**：#41323、#64104、#60161 等持续反映 Windows 桌面自动化与系统集成短板。
- **Skills 配置分层**：#24237 要求项目级配置可禁用全局 skills。

---

## 6. 开发者关注点

1. **配额异常消耗是当前最大痛点**：#70408、#70762、#69428、#69759 集中出现，"额度被快速掏空"已成高频投诉主题。
2. **模型路由疑似回落**：多个独立报告（#67455、#70736）指向请求的新模型实际执行为 luna 系列，可能与配额、行为异常相关，等待官方澄清。
3. **任务连续性**：模型提前终止回合（#50771）长期未解，影响长任务可靠性。
4. **多端体验不一致**：macOS 侧边栏丢失项目（#32810、#18640、#65845）、Windows 音频/Computer Use 问题持续累积。
5. **本地安全**：PR #70646 表明团队在收紧本地文件权限，建议关注后续 alpha 版本是否包含该修复。

---

*本日报基于 GitHub 公开数据自动汇总，模型指纹、用量异常等问题尚待 OpenAI 官方确认。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-26 | 数据来源：google-gemini/gemini-cli**

---

## 📌 今日速览

今日无新版本发布，社区活跃度集中在 Issue 讨论与 PR 提交上。圣诞当日仍有 6 个新 PR 提交（#31058-#31064），社区贡献热度不减；Agent/Subagent 生态仍是绝对焦点，围绕子代理可靠性、AST 感知工具和上下文压缩的修复持续涌现。

---

## 🚀 版本发布

过去 24 小时无新 Release。

---

## 🔥 社区热点 Issues（Top 10）

**1. [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — 子代理中断被误报为成功（P1）**
`codebase_investigator` 达到 MAX_TURNS 上限后仍上报 `status: success` / `GOAL`，掩盖了真实中断原因。14 条评论为本日最热，已标记 need-retesting。这直接影响用户对子代理执行结果的信任，是 Agent 可观测性的核心缺陷。

**2. [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — 零依赖 OS 沙箱 + 执行后意图路由（P2）**
大型增强提案：利用 Gemini 3 原生 bash 能力（grep/sed/awk 链式调用），在保障安全的前提下释放模型的 POSIX 工具偏好。9 条评论，effort/large，方向性重大。

**3. [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — browser_agent 会话接管与锁恢复（P3）**
`BrowserManager.ts` 遇到锁定 profile 时 fail-fast，建议支持自动会话接管。8 条评论，浏览器子代理在生产环境稳定性的关键需求。

**4. [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST 感知文件读取/搜索/映射评估（P2）**
Epic：评估 AST 工具能否减少错位读取、降低 token 噪音。7 条评论，涉及 tilth/glyph/ast-grep 等工具选型（关联 #22746、#22747），是 Agent 效率优化的核心赛道。

**5. [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini 不主动使用 skills 和子代理（P2）**
用户反馈模型基本不会自主调用自定义 skills/subagents，即使任务高度相关。7 条评论，need-retesting，反映编排决策层的质量问题。

**6. [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — browser 子代理在 Wayland 下失败（P1）**
Linux Wayland 环境下 browser subagent 无法工作。P1 优先级 + 客户反馈，桌面 Linux 用户被排除在浏览器代理功能之外。

**7. [#23571](https://github.com/google-gemni/gemini-cli/issues/23571) — 模型频繁在随机位置创建临时脚本（P2）**
限制 shell 执行后，模型在各目录生成编辑脚本，污染工作区、增加提交前清理成本。4 条评论，工作区卫生是高频用户痛点。

**8. [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Agent 应阻止破坏性操作（P2）**
模型偶发使用 `git reset --force` 等危险命令，需在 git/DB 等场景强化安全护栏。4 条评论，安全类需求的代表。

**9. [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 超过 128 个工具触发 400 错误（P2）**
工具过多时 API 报 400，期望 agent 更智能地按 scope 裁剪工具集。对重度扩展用户（MCP + skills + subagents）是硬阻塞。

**10. [#19561](https://github.com/google-gemini/gemini-cli/issues/19561) — Token 节约的“精准提取”读取策略（P3）**
当前基线约 36.6k tokens/turn，大文件读取曾致 +15k/turn 膨胀。提议建立 grep → 结构化读取的代码发现层级，与 AST 赛道互补。

---

## 🔧 重要 PR 进展（Top 10）

**1. [#31064](https://github.com/google-gemini/gemini-cli/pull/31064) — 修复单用户轮次工具循环下的压缩死锁**
`ChatCompressionService.compress()` 在单用户轮次自主工具循环中死锁（NOOP）并丢弃已截断历史。今日新提交，修复 #31063。

**2. [#31057](https://github.com/google-gemini/gemini-cli/pull/31057) — /rewind 跨压缩保留文件编辑记录**
压缩后 `/rewind` 无法列出/回退文件编辑。现保留持久 turn ID 并记录被摘要的消息，可恢复。压缩与回退交互的重要修复。

**3. [#31060](https://github.com/google-gemini/gemini-cli/pull/31060) — /rewind 跳过未成功的工具调用**
被拒绝/失败/执行中的编辑不再膨胀回退统计或污染未触碰的文件。

**4. [#31058](https://github.com/google-gemini/gemini-cli/pull/31058) — 修复 Eval 基线验证误报**
原流程在原地 checkout main，遗留的 gitignore bundle 导致失败 PR 被误判为 PRE-EXISTING。Eval 基础设施可信度修复。

**5. [#31061](https://github.com/google-gemini/gemini-cli/pull/31061) — 策略目录支持符号链接 .toml**
dotfile 管理的 `~/.gemini/policies/` 现可正常加载，同时保留 workspace 限制与安全校验。

**6. [#30993](https://github.com/google-gemini/gemini-cli/pull/30993) — ACP 进程级 auth 覆盖跨缓存过期/工作区切换保留**
`GEMINI_CLI_AUTH_OVERRIDE` 不再因 settingsCache TTL 过期或 cwd 变更而丢失，且不污染用户设置文件。企业多工作区场景关键。

**7. [#30910](https://github.com/google-gemini/gemini-cli/pull/30910) — MCP OAuth token 绑定签发服务器 URL**
修复存储的 MCP OAuth token 被错误用于其他服务器的问题（#30391）。MCP 安全相关。

**8. [#30590](https://github.com/google-gemni/gemini-cli/pull/30590) — 新增 tools.callTimeout 配置**
可配置单次工具调用超时（秒），超时触发 AbortSignal 并返回可恢复错误、保留部分输出。

**9. [#30587](https://github.com/google-gemini/gemini-cli/pull/30587) / [#30924](https://github.com/google-gemini/gemini-cli/pull/30924) — 修复超大单行后台日志读取**
`read_background_output` 在单行超 64KB 时静默返回空、边界处丢行或乱码。两个并行 PR 处理同一问题，待维护者裁决合并。

**10. [#30897](https://github.com/google-gemini/gemini-cli/pull/30897) — CI 迁移离 Node 20 运行时**
GitHub Actions 已移除 Node 20，将 32 个 pinned `actions/*` 升至 node24，保持 SHA pinning。CI 合规性刚需。

其他值得关注：[#31030](https://github.com/google-gemini/gemini-cli/pull/31030)（遥测 service.version 误报 Node 版本）、[#30875](https://github.com/google-gemini/gemini-cli/pull/30875)（音视频 base64 被截断致 400）。

---

## 📈 功能需求趋势

从今日 Issue 全景看，需求高度集中在 **Agent 工程化**：

1. **Subagent 可靠性与可观测性**（最热）：终止原因误报（#22323）、Wayland 失败（#21983）、轨迹分享（#22598）、Eval 策略（#22601）——子代理从“能用”走向“可信”。
2. **上下文效率**：AST 感知工具（#22745/#22746/#22747）、精准提取（#19561）、持久化任务追踪替代 WriteToDo（#18836、#21000）——降低 token 成本是持续主线。
3. **安全与沙箱**：零依赖 OS 沙箱（#19873）、破坏性命令防护（#22672）、per-workspace 策略（#18397）。
4. **浏览器代理健壮性**：会话锁恢复（#22232）。
5. **子代理并行与协作**：后台化 Ctrl+B（#22741）、共享内存协作（#18287）、review 并行循环（#22600）。

值得注意：几乎所有热门 Issue 均为 maintainer-only workstream rollup，说明 Agent 方向主要由官方团队主导规划。

---

## ⚠️ 开发者关注点（痛点汇总）

- **结果可信度**：子代理“假成功”掩盖中断（#22323），编排不透明让用户难以判断真实执行状态。
- **模型自主性不足**：不主动调用 skills/subagents（#21968），需要显式指令才触发。
- **工作区污染**：随机位置临时脚本（#23571）增加清理负担。
- **工具数量上限**：>128 工具即 400 错误（#24246），重度 MCP 用户受阻。
- **压缩/回退交互脆弱**：连续三个 PR（#31057/#31060/#31064）指向 /compress 与 /rewind 的边界缺陷。
- **环境兼容性**：Wayland（#21983）、Cloud Shell Lab 账号（#18062）等场景仍有硬阻塞。
- **CI/运行时漂移**：Node 20 已下线（#30897）、Node 版本误报为 CLI 版本（#31030），基础设施维护需求上升。

---
*本日报基于过去 24 小时 GitHub 数据自动汇总，链接均可直接跳转原帖。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-26）

## 一、今日速览

昨日 Copilot CLI 密集发布 **v1.0.130-9 至 v1.0.130-11 三个迭代版本**，聚焦 Windows 性能优化、GitHub MCP 独立认证及 AHP 会话恢复修复。社区方面，Windows 平台问题集中爆发：启动挂起（#5856）、工具输出持久化失败导致会话不可恢复（#5853）、WSL 远程会话状态卡死（#5854）等。BYOK 用户对 reasoning 流式输出缺失的反馈持续升温。

## 二、版本发布

- **[v1.0.130-11](https://github.com/github/copilot-cli/releases)** — **Improved**
  - Windows 上启动后首响应更快，大型会话恢复速度提升
  - **Fixed**：AHP 主机上会话被移除且运行时关闭时，`/restart` 正确启动替代 CLI
- **[v1.0.130-10](https://github.com/github/copilot-cli/releases)** — **Added**
  - 新增 `COPILOT_GITHUB_MCP_TOKEN` 环境变量，可为内置 GitHub MCP server 单独认证，与 Copilot 请求鉴权解耦
  - **Improved**：GPT-6.3 Astra 下附带带时长元数据的短 WAV/MP3 片段时，保留更多对话历史
- **[v1.0.130-9](https://github.com/github/copilot-cli/releases)** — 常规修复与变更

## 三、社区热点 Issues（共 9 条，全部入选）

1. **[#5856](https://github.com/github/copilot-cli/issues/5856)** [OPEN] **启动挂起**：trustedFolders 含不可达 UNC 路径（NAS 离线）时 Copilot 无响应，`COPILOT_OFFLINE=true` 也无法绕过。影响 Windows 用户可用性的严重问题，已有 2 条评论参与排查。
2. **[#5853](https://github.com/github/copilot-cli/issues/5853)** [OPEN] **会话不可恢复**：Windows 上间歇性出现 `copilot.toolOutputPersistenceFailed (os error 5)` 拒绝访问错误，导致 AHP 会话停止接受工作。属于数据持久化层核心缺陷。
3. **[#5849](https://github.com/github/copilot-cli/issues/5849)** [OPEN] **Agent 强杀用户进程**：代理通过 COM 自动化操作 PowerPoint 时直接 force-kill 所有 PowerPoint 进程，致用户丢失未保存工作。权限与安全边界的典型案例，已加 area:permissions 标签。
4. **[#5852](https://github.com/github/copilot-cli/issues/5852)** [OPEN] **BYOK reasoning 流缺失**：使用 `COPILOT_PROVIDER_WIRE_API=responses` 时收到 19 个 reasoning delta，但 CLI 不发射 `assistant.reasoning_delta`。BYOK 用户体验的关键缺口。
5. **[#5851](https://github.com/github/copilot-cli/issues/5851)** [OPEN] **DeepSeek thinking 请求失败**：稳定版 1.0.129 在 VS Code Agent Host BYOK 路径下仍发出无 reasoning 的合成 `read_powershell` 轮次，DeepSeek thinking 请求 HTTP 400。BYOK + 第三方模型兼容性问题。
6. **[#5854](https://github.com/github/copilot-cli/issues/5854)** [OPEN] **WSL 会话状态卡死**：Copilot app 中远程 WSL 会话在回合结束后仍显示 "Thinking"，"Background" 徽标不消失，需刷新窗口。
7. **[#5858](https://github.com/github/copilot-cli/issues/5858)** [OPEN] **MCP 启动失败**：报 "Shared writer storage I/O failed"，暂无详细复现信息，尚待 triage。
8. **[#5855](https://github.com/github/copilot-cli/issues/5855)** [OPEN] **功能请求：禁用/重映射 Ctrl+L**：误触清屏导致上下文丢失，请求增加配置项或确认机制。
9. **[#5230](https://github.com/github/copilot-cli/issues/5230)** [CLOSED] **web_fetch 代理环境 DNS 校验失败**：企业代理-only 环境下内置工具误判 URL 不可达，历经两个月后关闭。

## 四、重要 PR 进展

过去 24 小时内无 PR 更新。从 Release 节奏推测，修复工作主要通过私有分支合入（v1.0.130 系列三个版本连续发布，均无关联公开 PR）。

## 五、功能需求趋势

- **BYOK / 第三方模型深度支持**：#5852、#5851 反映 reasoning 流式输出与 DeepSeek 等 thinking 模型兼容是当前最强诉求
- **Windows / WSL 平台稳定性**：5 条 Windows 相关 issue，平台兼容性是痛点重灾区
- **企业网络环境适配**：代理、DNS、离线场景（#5230、#5856）持续受关注
- **权限与安全边界**：Agent 执行破坏性操作的防护机制（#5849）
- **交互可定制性**：快捷键重映射等细节体验（#5855）
- **MCP 生态**：独立 token 认证已落地，MCP 启动稳定性仍有待改进（#5858）

## 六、开发者关注点

1. **会话可靠性**：启动挂起、会话不可恢复、状态卡死——生命周期管理是信任度基石，建议受影响用户订阅 #5853、#5856 等待补丁。
2. **BYOK 用户情绪**：reasoning 输出不透明 + 模型兼容失败，可能影响高级用户留存；`COPILOT_GITHUB_MCP_TOKEN` 是官方在鉴权解耦上的积极信号。
3. **危险操作防护**：Agent 强杀进程事件（#5849）提示自动化场景下应显式限制 kill 范围，值得在权限策略层尽快回应。
4. **升级建议**：Windows 用户建议升级至 v1.0.130-11 以获得更快的启动/恢复与 AHP 重启修复。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

# Kimi Code CLI 社区动态日报

**日期：2026-12-26 | 数据来源：MoonshotAI/kimi-cli**

---

## 1. 今日速览

今日（12月25日）仓库唯一的动态是 PR #1295 被关闭——这是一个提交于 2026 年 3 月的功能提案，涉及 `--claude` 模式下的**多 API Key 轮换 + 插件预装**，历经 10 个月后最终被关闭。过去 24 小时内无新 Issue、无新 Release，社区整体处于年末静默期。建议关注该 PR 关闭后的后续动向（是否有替代方案或重新提交）。

---

## 2. 版本发布

过去 24 小时无新版本发布，省略。

---

## 3. 社区热点 Issues

过去 24 小时内无 Issue 更新，本期无热点 Issue 可推荐。

> 💡 提示：年末假期期间社区活跃度显著下降，如需了解近期累积的 Issue 动态，建议下期恢复后汇总。

---

## 4. 重要 PR 进展

过去 24 小时内仅有 1 条 PR 更新：

### [#1295] [CLOSED] feat: multi-key rotation + plugin pre-install for --claude mode

- **作者**：@thanakijwanavit | **创建**：2026-03-02 | **状态**：已关闭（长期未合并，最终关闭）
- **链接**：https://github.com/MoonshotAI/kimi-cli/pull/1295

**核心内容**：

1. **多 API Key 轮换机制**
   - Key 来源支持三种：`~/.kimi-accounts/*/config.toml` 目录、`KIMI_API_KEYS` 环境变量（冒号分隔）、`KIMI_API_KEY` 单 key。
   - 通过 `/v1/models` 端点校验 key 有效性；被限流的 key 进入 **5 分钟冷却期**；选取策略为 **LRU（最久未使用优先）**。

2. **插件预装（Plugin pre-install）**
   - 在 `--claude` 模式下自动合并并预装插件（摘要截断，完整内容见原文）。

**点评**：该 PR 对重度用户（多账号、高并发场景）价值较高，5 分钟限流冷却 + LRU 调度是常见且合理的生产级方案。虽然被关闭，但其设计思路（尤其是多 key 发现与轮换逻辑）值得社区后续贡献者参考或复用。建议关注是否以新 PR 形式重启。

---

## 5. 功能需求趋势

本期无新增 Issue，基于 PR #1295 的历史脉络可归纳出以下持续受到关注的方向：

- **多账号 / 多 Key 管理**：企业用户与重度个人用户对 Key 池化、自动轮换、限流恢复有明确需求。
- **`--claude` 模式生态兼容**：社区持续探索与 Claude Code 生态的互操作性（配置格式、插件机制复用）。
- **插件机制增强**：插件的自动安装与预配置是降低上手门槛的关键诉求。

---

## 6. 开发者关注点

- **API 限流（Rate Limit）痛点突出**：PR #1295 专门针对限流设计了冷却与轮换机制，说明限流是实际使用中的高频痛点，官方尚未提供原生多 Key 方案。
- **长尾 PR 处置问题**：#1295 挂起近 10 个月后关闭（👍 为 0，评论数缺失），反映维护者对社区贡献的响应周期较长，贡献者需做好长期跟进的心理预期。
- **配置碎片化**：key 分散在配置文件、多个环境变量中，社区期望有统一的多账号管理入口。

---

*本报告基于 GitHub 公开数据自动生成，数据窗口为过去 24 小时。*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-26

## 📌 今日速览

今日无新版本发布，社区活跃度集中在 Issue 提交上。**免费层（Free tier）配额问题持续发酵**，主 Issue #59387 评论已突破 524 条，多个新报告指向“每日配额重置后免费模型仍被封锁”。此外，Desktop 端和 provider 流式解析（Gemini 循环、OpenAI finish_reason 缺失）出现多个当日报告的高质量 Bug 报告，部分已当日修复关闭。

---

## 🔥 社区热点 Issues

**1. [OPEN] #59387 [zen] Free tier 主 Issue**
- 524 条评论、37 👍，是免费层所有报错（`Free usage exceeded`、重置永不发生等）的汇总入口，持续两个月仍是社区最痛的坑。
- https://github.com/anomalyco/opencode/issues/59387

**2. [OPEN] #76259 Go 订阅下免费模型被周配额锁死**
- 当日新报告：周付费配额耗尽后，即使日配额已重置，免费模型仍被拒绝访问。与 #76223（韩语报告同一问题）、#76250 构成一组关联反馈。
- https://github.com/anomalyco/opencode/issues/76259

**3. [OPEN] #76221 "Upstream response was not valid JSON" 导致会话失败**
- Windows v2 上 provider 返回非法 JSON 时直接 crash session，且日志缺失 HTTP 状态和响应体，排障困难。同类 #76218（流无 finish_reason 结束）一起暴露 provider 层错误处理薄弱。
- https://github.com/anomalyco/opencode/issues/76221

**4. [OPEN] #76242 Desktop diff 视图折叠后滚动触发 panic 崩溃**
- 当日报告并已复现（`status/repro-simulated`）：`ui.diffView` 中折叠文件再滚动到底会整应用崩溃，有 last-fault 堆栈。
- https://github.com/anomalyco/opencode/issues/76242

**5. [OPEN] #57985 添加 git remote 后项目 ID 变更，历史会话“消失”**
- 已复现、16 条评论：会话未删除但切换到新 project ID，无法在 `/sessions` 中找回，是项目识别机制的设计缺陷。
- https://github.com/anomalyco/opencode/issues/57985

**6. [OPEN] #74577 M1 Pro 上闲置 GPU 占用过高**
- 窗口超过 Rune 8 MiB 保留纹理上限，每帧全量重绘（连光标闪烁也如此）。社区给出了 `.retain_large_damage(true)` 的实测对比数据，是 Desktop 渲染性能的重要线索。
- https://github.com/anomalyco/opencode/issues/74577

**7. [OPEN] #65400 V1→V2 迁移静默丢失 prompt caching**
- OpenAI 兼容端点下 Claude 的 `cache_control` 断点在 V2 丢失，每轮全额计费且无警告——直接影响成本。
- https://github.com/anomalyco/opencode/issues/65400

**8. [OPEN] #76229 OpenAI Responses `error: null` 被 10 次重试并触发账号封禁**
- 安全拦截类流终止被归类为 `UnknownProvider` 后疯狂重试，可能导致账号封停，严重性高。
- https://github.com/anomalyco/opencode/issues/76229

**9. [OPEN] #76228 pty 终端重放后内存滞留（Linux/glibc）**
- 每次开终端分配 2-3 MB 块，关闭后不完全释放，长会话下守护进程内存持续增长。
- https://github.com/anomalyco/opencode/issues/76228

**10. [OPEN] #70356 推理流可无限输出并阻塞所有排队输入**
- 实测 17 分钟、11,525 个 reasoning 片段、0 次工具调用的失控案例，影响多 agent 协作场景，与自主运行的预算/看门狗需求（#75868、#59674）相关。
- https://github.com/anomalyco/opencode/issues/70356

---

## 🔀 重要 PR 进展

**1. #76264 / #76258（已关闭）修复 Gemini continuation 死循环**
- 同日开 Issue、提 PR、关闭，当日解决空 token / 重复 token 触发的无限续传循环（TS 与 Rust 双侧）。
- https://github.com/anomalyco/opencode/pull/76264 · https://github.com/anomalyco/opencode/pull/76258

**2. #76261（已关闭）修复 ai-rs WebSocket 连接池挂起、空闲超时与 fallback 竞态**
- 五个并发缺陷一次性修复，对齐 TS 实现。
- https://github.com/anomalyco/opencode/pull/76261

**3. #76256（已关闭）ai-rs Chat 工具调用 ID 保留 + freeform Lark 转义修复**
- 推进 Rust 实现与 `@opencode/ai` 的功能对齐。
- https://github.com/anomalyco/opencode/pull/76256

**4. #68799（OPEN）重构：释放陈旧 REPL / Claude 会话 / live step 条目**
- 修复三个进程级注册表的内存滞留，与 #76228 类内存问题呼应。
- https://github.com/anomalyco/opencode/pull/68799

**5. #68159（OPEN）MCP 工具目录变更在下步前完成刷新**
- 修复工具 announce 变更后下一步看到过期定义的时序问题。
- https://github.com/anomalyco/opencode/pull/68159

**6. #72689（OPEN）MCP App 视图对无资源服务器的降级处理**
- 修复 Console 集成服务器（如 `anomaly_github`）渲染失败卡片的问题。
- https://github.com/anomalyco/opencode/pull/72689

**7. #70691（OPEN）TUI 持久化工具展开默认设置**
- `session.tool_expansion: "always"` 让工具详情默认展开，响应长期 UX 反馈。
- https://github.com/anomalyco/opencode/pull/70691

**8. #66312（已关闭）快照还原时保留 CRLF 字节（core.autocrlf）**
- 修复 Undo 在 Windows 上的换行符损坏问题，对 Windows 用户是关键修复。
- https://github.com/anomalyco/opencode/pull/66312

**9. #66293（已关闭）关闭闲置 Session WebSocket**
- 内存滞留专项（#66280）的一部分，防止流结束后 socket 泄漏。
- https://github.com/anomalyco/opencode/pull/66293

**10. #66581（OPEN）新增加利西亚语（gl）完整翻译**
- 社区国际化持续贡献，前序 PR 被清理机器人误关后的重提。
- https://github.com/anomalyco/opencode/pull/66581

---

## 📈 功能需求趋势

1. **成本与预算控制**（热度最高）：会话级/目标级 token 与花费上限（#59674、#75868、#76233），核心诉求是“无人值守时防失控”。
2. **免费层可靠性**：配额重置失灵、订阅态与免费模型互锁（#59387 系列），涉及公平性与透明度。
3. **Provider 健壮性**：流解析容错（JSON 非法、finish_reason 缺失、continuation 循环）、错误分类与重试策略（#76229）。
4. **Desktop/TUI 性能与内存**：GPU 重绘策略、内存滞留、大日志预览的分配开销（#76224 已修）。
5. **自托管/隐私**：SearXNG 搜索 provider（#58406，已关闭）代表去第三方依赖的诉求；Linux AppImage 更新清单（#76263）。
6. **工作流精细化**：回退对话但保留文件改动（#76245）、ACP 并行 MCP 连接（#66790）。

---

## ⚠️ 开发者关注点

- **配额状态机混乱**：日/周/订阅三重配额交叉时判断逻辑出错，用户被锁在门外且无准确恢复时间——这是当前用户流失风险最大的领域。
- **V1→V2 迁移静默回归**：prompt caching 丢失（#65400）提示迁移工具需要兼容性审计而非仅语法转换。
- **内存/资源生命周期**是近期修复主线：WebSocket、pty、REPL 注册表、渲染纹理多点泄漏，说明全局状态管理需要系统性收紧。
- **错误可观测性不足**：多个 provider Bug 共同反馈“日志缺 HTTP 状态与响应体”，建议优先改进。
- **自动化流程误伤社区贡献**：多个 PR/翻译贡献被 stale-cleanup 机器人关闭后需重提（#66581、#66320 等），流程需要优化。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-26

## 1. 今日速览

Bun AOT 预览版发布 v0.31.1，新增 Linux arm64 与 macOS arm64（签名公证）平台支持，多平台扩展进入实质阶段。CI 健康仍是当前最大噪音源——多个 Managed Agent fault-gate 测试被标记为 flaky，社区正密集提交 deflake 修复。Web Shell 侧出现一波功能密集迭代：Usage 本地估算、模型 ID 原地编辑、Inbox 策略管理等 PR 同日更新。

## 2. 版本发布

- **[bun-aot-preview-v0.31.1](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.31.1)** — Opt-in Bun AOT 预编译预发布，覆盖 **Linux x64 (glibc)**、**Linux arm64 (glibc)**、**macOS arm64（Apple Developer ID Hardened Runtime 签名 + 公证）**。基于 commit `283d971` 构建，CLI 版本 0.31.1，Bun 1.5.0，以隔离 prerelease 渠道发布。对应 Stage 2 计划（#21902）的多平台扩张目标已落地推进。

## 3. 社区热点 Issues

1. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)** — E2E Tests CI 失败，评论 248 条，持续 10 天未关闭，是当前最活跃的 CI 长期追踪帖。
2. **[#22449](https://github.com/QwenLM/qwen-code/issues/22449)** — FG11f2 publisher-death 故障门在 MySQL 上失败，新暴露的 Managed Agent 可靠性问题，配套修复 PR #22515 已在推进。
3. **[#22357](https://github.com/QwenLM/qwen-code/issues/22357)** — 恢复被阻塞的 Turn 可能无限期保持 active 状态（11 分钟窗口内事件推送成功却无法推进 journal cursor），P2 级核心正确性问题。
4. **[#22500](https://github.com/QwenLM/qwen-code/issues/22500)** — CI Failure Patrol 自动标记 mcp-pool-session-orders 随机测试为 flaky 并触发重跑，展示了项目自动化的 deflake 流水线。
5. **[#21173](https://github.com/QwenLM/qwen-code/issues/21173)** — 认证死循环：桌面端每两分钟弹出新登录页，用户已等待多个版本未修复，情绪明显恶化，P2。
6. **[#22511](https://github.com/QwenLM/qwen-code/issues/22511)** — `tool_search` 仅按空格分词，中文/日文/韩文查询整句变成单一 term，导致检索几乎失效。对中文用户影响直接，P2。
7. **[#21529](https://github.com/QwenLM/qwen-code/issues/21529)** — 云原生 JSONL 会话导入（最高 1 GiB），支撑 WebShell 完整多轮历史与无损上下文恢复。
8. **[#21805](https://github.com/QwenLM/qwen-code/issues/21805)** — 分块压缩（chunked compaction）：当历史超出压缩模型上下文窗口时进行分段摘要，P2 级 token 管理核心需求。
9. **[#14616](https://github.com/QwenLM/qwen-code/issues/14616)** — 原生文档生成与导出（.docx/.xlsx/.pptx/.pdf），补齐 artifacts 面板“只能看不能造”的缺失一环。
10. **[#22476](https://github.com/QwenLM/qwen-code/issues/22476)** — Kling AI 官方提出将其 Streamable HTTP Remote MCP（国际/国内双端点）加入官方文档示例，是外部厂商主动接入的信号。

## 4. 重要 PR 进展

1. **[#22151](https://github.com/QwenLM/qwen-code/pull/22151)** — 增量覆盖率索引优化会话删除：解决 100 会话批量删除导致 4 GiB Node daemon OOM 与事件循环阻塞，附完整基准取证。
2. **[#22480](https://github.com/QwenLM/qwen-code/pull/22480)** — 新 CLI 单可执行文件 beta 发布流水线，macOS arm64 / Linux x64 / arm64 三平台，默认 dry-run。
3. **[#22299](https://github.com/QwenLM/qwen-code/pull/22299)** — Web Shell 中调用本地 Codex 并流式展示进度，跨 CLI 工具互操作的有趣方向。
4. **[#22495](https://github.com/QwenLM/qwen-code/pull/22495)** — 修复 Session 永久停止写入后阻塞 Turn 无法结束的问题，控制面重开 journal 获取新 writer。
5. **[#22020](https://github.com/QwenLM/qwen-code/pull/22020)** — Managed worker 去 Express 化（换原生 Node HTTP）、工具懒加载、V8 内存上限，启动瘦身第二波。
6. **[#21874](https://github.com/QwenLM/qwen-code/pull/21874)** — 统一 managed-local per-request 遥测到 OpenTelemetry，零改动 Java 服务端与数据库表。
7. **[#22473](https://github.com/QwenLM/qwen-code/pull/22473)** — Provider 配置支持模型 ID 原地编辑 + 原子引用迁移，避免改 ID 导致引用断裂。
8. **[#22149](https://github.com/QwenLM/qwen-code/pull/22149)** — Web Shell 本地 Usage 估算、成本/缓存节省计算与自定义场景 Generated UI。
9. **[#22492](https://github.com/QwenLM/qwen-code/pull/22492)** — 使用 Hooks 或 MCP 的 Hosted Session 解锁 `ask_user_question` 结构化提问能力。
10. **[#21372](https://github.com/QwenLM/qwen-code/pull/21372)** — 仓库无关的分支 CI guard + 自动 Draft 修复 PR 工作流，从根源缓解当前 CI 高频失败问题。

## 5. 功能需求趋势

- **Web Shell / Managed Agent 成为主线**：今日活跃 PR 中约半数围绕 serve/web-shell/sdk 展开——设置持久化、Inbox 学习与策略管理、定时任务 webhook、侧边栏子会话预览等，产品形态正从 CLI 向托管平台演进。
- **性能与内存治理**：AOT 单可执行分发、worker 去框架化、增量索引、内存上限等 PR 密集出现，启动速度与内存占用是明确投入方向。
- **上下文与 token 管理**：1 GiB JSONL 导入、分块压缩、输出截断处理等需求持续升温。
- **测试可靠性工程化**：fault-gate 体系（FG6–FG13 遗留）、CI Failure Patrol、deflake 自动化构成一条完整的 CI 健康治理链。
- **MCP 生态扩展**：外部厂商（Kling AI）主动寻求官方文档收录，协议接入需求活跃。

## 6. 开发者关注点

- **CI 稳定性是最大痛点**：过去 24 小时更新的 Issue 中近半数是 CI 失败报告，头部两条累计 550+ 评论，机器报告与人工追踪混杂，信号噪音比偏低。
- **认证循环 bug 用户情绪恶化**（#21173）：跨多个版本未修复，desktop 端体验受损严重，建议优先排期。
- **非英语用户搜索失效**（#22511）：CJK 分词缺失直接影响中文用户日常使用。
- **Headless 模式静默失败**（#15328 已关闭但同类问题仍在）：截断后 exit 0 无输出，自动化场景可靠性存疑。
- **Fork/子代理提示词不一致**（#21265、#21263）：受限 fork 仍被告知使用全部工具，skill 与 agent 的验证报告口径不统一，多代理工作流的规范一致性有待收紧。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*