# AI CLI 工具社区动态日报 2026-12-23

> 生成时间: 2026-12-23 00:27 UTC | 覆盖工具: 7 个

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
**数据日期：2026-12-23**

---

## 1. 生态全景

AI CLI 工具已从“命令行补全助手”演进为“驻留式 agent 平台”，各家均在向子代理调度、持久化会话、多端（Desktop/移动/Web Shell）扩展。头部厂商（Anthropic、OpenAI、Google、GitHub）的竞争焦点正从功能堆叠转向**可靠性、安全护栏与计费透明度**——这三者恰恰是当前社区负面反馈最集中的领域。同时，数据丢失类事故（auto 模式误删、`git clean` 未跟踪文件）在多个工具中同时出现，agent 破坏性操作防护已成为行业级课题。开源挑战者（OpenCode、Qwen Code）则以托管服务、企业级能力和高迭代速度寻求差异化突破。

---

## 2. 各工具活跃度对比

| 工具 | 热点 Issues（今日提及） | PR 活动 | Release | 迭代节奏 |
|---|---|---|---|---|
| **Claude Code** | 10（含 3 起数据丢失事故、2 起计费争议） | 12 个 PR 全部 CLOSED（社区贡献为主） | v2.1.355 / v2.1.356（连发两版） | 高频补丁，chelog 不透明 |
| **OpenAI Codex** | 10（配额回归、Windows sandbox、审批问题） | 约 20 个修复性 PR 合入 | 10 个 alpha（0.180/0.181 系列） | 极快（同日 3 个 alpha） |
| **Gemini CLI** | 10（子代理误报 GOAL、沙箱、128 工具上限） | 20+ 个 PR（含多个安全加固） | 无 | 稳定主线 + 密集修复 |
| **Copilot CLI** | 10（会话恢复性能回归、Intel 崩溃、MCP） | 仅 1 个社区 PR（OPEN） | v1.0.130-3/4/5（三连发） | 官方高频修复，社区贡献弱 |
| **OpenCode** | 10（免费层 506 评论汇总贴为全生态最高热度） | 10 个 PR（多数已合并） | v2.6.7 + native Rust 客户端 preview | 功能扩展 + 架构新方向 |
| **Qwen Code** | 10（CI 稳定性、Managed Agent 并发） | 10+ 个密集堆叠 PR | v0.31.0 正式版 + nightly + SDK + AOT | 极高密度（单一开发者驱动） |
| **Kimi Code CLI** | 0 | 0 | 0 | 静默（近 24h 无活动） |

**注**：表中数字为日报覆盖的代表性条目数，非全量统计。

---

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **会话持久化与恢复** | 全部 6 个活跃工具 | Copilot `--resume-all` 已落地但性能回归（#5836）；Claude Code resume 重新计费质疑（#119743）；OpenCode 权限等待需跨重启持久化（#36347） |
| **子代理体系与可观测性** | Claude Code、Gemini CLI、OpenCode、Qwen Code | Gemini 的“MAX_TURNS 误报 GOAL 成功”（#22323）；Claude 的子代理 `pkill` 事故（#117576）；用户核心诉求是**真实终止原因 + 细粒度行为开关** |
| **权限模型精度与安全护栏** | 全部 6 个 | Claude Code 三起数据丢失；Codex 只读操作误弹审批；OpenCode 权限提示诱导“始终允许”；Gemini 要求破坏性命令防护（#22672）——**这是跨生态第一共识痛点** |
| **计费/配额透明度** | Claude Code、Codex、Copilot、OpenCode | Claude $200 额度异常（#116550）+ 促销承诺未兑现；Codex Plus 配额回归 + 推理 token 静默降至 3%；Copilot 压缩一次 $10（#5775） |
| **移动端 / 多端扩展** | Claude Code、Codex、Qwen、OpenCode | iOS Remote Control、Dots 推送失效、Web Shell 移动布局等，多端体验补齐是共性路线图 |
| **MCP / 插件生态健壮性** | 全部 6 个 | Codex extensions 字段被拒、MCP 参数截断；Copilot 企业策略与插件 MCP 冲突；Claude 插件 hook 空格路径失效 |
| **空格路径 / 特殊字符处理** | Claude Code、Gemini CLI | Claude `rm -rf` word-splitting 删库 + 插件 hook 未加引号；Gemini 沙箱路径解析遇空格/非 ASCII 截断并请求过宽权限——系统性工程隐患 |

---

## 4. 差异化定位分析

| 工具 | 技术路线 | 目标用户 | 当前侧重点 |
|---|---|---|---|
| **Claude Code** | 封闭生态，模型+工具深度绑定 | 重度付费专业开发者 | Desktop/移动端补齐、auto 模式激进但护栏不足；短板是发布透明度与长尾 bug 响应（#42449 九个月未修） |
| **Codex** | 服务端回归影响大，客户端修复密集 | OpenAI 生态付费用户 | Windows sandbox 链路、Dots 无人值守信任机制；安全加固主动（hook 输出标不可信、遥测 consent 锁定） |
| **Gemini CLI** | 开源、社区贡献最活跃 | 开发者 + 定制化重度用户 | 子代理架构工程化、AST 感知上下文效率、零依赖 OS 沙箱的长期技术愿景 |
| **Copilot CLI** | 企业管控基因 | GitHub 企业/组织用户 | 企业策略、Entra 认证、托管 MCP；社区 PR 近乎停滞，依赖官方闭源迭代 |
| **OpenCode** | 多协议开放（openai-compatible 网关） | 价格敏感 + 自托管倾向用户 | 免费层运营、Rust 原生客户端新架构方向；权限 UX 设计伦理引发社区讨论 |
| **Qwen Code** | 托管服务 + 多租户企业架构 | 中文生态 / 企业级部署 | Managed Agent Server、MySQL 后端、Inbox Agent“驻留决策代理”范式——**唯一深入多租户调度与公平性的工具** |

---

## 5. 社区热度与成熟度

- **最活跃**：OpenCode（免费层汇总贴 506 评论）、Gemini CLI（多人并行修复同一沙箱问题）、Qwen Code（堆叠 PR 链密集但 CI 反噬）
- **成熟度最高**：Claude Code、Copilot CLI——功能面广但社区贡献通道弱（Copilot 24h 仅 1 个社区 PR；Claude 今日 12 个 PR 全部为关闭清理）
- **快速迭代期**：Codex（同日 3 alpha）、Qwen Code（单一核心开发者高频驱动，架构重构中）、OpenCode（Rust 客户端 preview 开启新方向）
- **CI/工程治理短板**：Qwen Code 是唯一 CI 稳定性成为社区第一话题的工具（Top 5 issue 评论全为 CI 失败报告，累计 400+ 评论），反映高速迭代的工程债

---

## 6. 值得关注的趋势信号

1. **Agent 安全是下一个竞争主战场**：三起数据丢失事故 + 权限诱导设计争议 + 只读误审批，表明“自动化效率 vs 破坏性风险”的平衡尚未有成熟方案。对开发者的直接建议：**关键项目降级为 ask 模式、hook 白名单、不在 worktree 内保存未跟踪产出**。
2. **计费透明度成为付费用户信任的分水岭**：四家工具同时出现配额/计费质疑，无一家有官方正式说明。“静默降级”（推理 token 降至 3% 但配额照扣）若被证实，将引发用户流失。
3. **“驻留代理 + 人审决策”范式正在成形**：Qwen Code 的 Inbox Agent、OpenCode 的 Persistent 模式、Codex 的 Dots，均指向 agent 长驻后台 + 人工审批收件箱的交互范式，替代单轮会话。
4. **工程基础质量（空格路径、CI、并发锁、清理机制）决定长期口碑**：多家工具的高热度 issue 均是基础工程缺陷（625 GB 临时文件泄漏、Intel 崩溃、凭据管理器污染）而非功能缺失。
5. **Rust 原生化与多协议网关是值得跟踪的技术方向**：OpenCode 的 cli-rs 预览、Qwen 的 Bun AOT，指向性能与分发优化的下一轮竞争。
6. **实操建议**：升级需谨慎（OpenCode v2.6.7 有 404 回归、Codex alpha 通道波动大）；重度定制用户需注意 Gemini 128 工具 API 硬上限；中文用户可关注 Qwen 的 CJK 修复但注意其 CI 风险。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
（数据截止 2026-12-23，来源：github.com/anthropics/skills）

> 说明：本期热门 PR 均为 OPEN 状态且评论数数据缺失（显示 undefined），以下排序综合了 PR 更新活跃度、关联 Issue 讨论热度与影响范围。

## 一、热门 Skills / PR 排行

| # | PR / Skill | 内容 | 状态 | 热点 |
|---|---|---|---|---|
| 1 | **mcp-builder**（#1742） | 适配 `mcp>=2.0` 的 `streamable_http_client` 重命名及自定义 Header 配置 | OPEN | 修复 #1668，MCP 生态升级兼容是社区持续关注点 |
| 2 | **skill-creator 触发评估修复**（#1298） | 隔离 trigger evals 并处理 Windows / 运行时故障 | OPEN | 关联多个高热 Issue（#556、#1352、#1383），触发率评测系统性失真是当前最集中的痛点 |
| 3 | **pyxel 复古游戏开发 Skill**（#525） | Pyxel 2D 游戏 / 像素画 / 精灵 / 音效的构建与调试 | OPEN | 维护时间跨度最长（2026-03 至今仍在更新），创意类 Skill 代表 |
| 4 | **webapp-testing 安全修复**（#1980） | 移除 `shell=True`，修复命令注入风险（CWE-78） | OPEN | 呼应 #492 的安全信任边界问题，安全修复受重视 |
| 5 | **md2video-audio**（#1703） | Markdown → Marp 幻灯 → 带真人语音的 MP4 视频，零成本 | OPEN | 多媒体生成方向的新颖尝试 |
| 6 | **notion-spec-to-implementation + quantitative-resume-auditor**（#1245） | 将产品/技术 Spec 转为 Notion 实施任务；简历量化审计 | OPEN | 工作流自动化 + 职业文书两类需求叠加 |
| 7 | **proofcore-contract-auditor**（#1771） | Solidity/Rust 智能合约静态分析，审计证明锚定 TON 区块链 | OPEN | Web3 方向，但带有明显产品推广性质，需警惕命名空间滥用 |
| 8 | **pdf / docx / xlsx 文档三件套修复**（#2212、#1792、#2019） | PDF 表单字段提取、LibreOffice 超时处理、外部链接误报修复 | OPEN | 文档 Skills 是使用量最大的官方 Skill，修 bug PR 密集 |

## 二、社区需求趋势（源自 Issues）

1. **Skill 触发评测可信度**：#556（`claude -p` 触发率 0%）、#1352（并行 worker UUID 串扰假阴性）、#1383（六项可复现缺陷）——skill-creator 评测链路是最大槽点。
2. **组织级 Skill 共享**：#228 请求 Claude.ai 内的 org 共享技能库，替代当前“下载 .skill 文件走 Slack”的手工流程。
3. **安全与信任边界**：#492（47 条评论，最高热）指出社区 Skill 冒用 `anthropic/` 命名空间的信任滥用风险。
4. **上下文效率**：#1487 报告 claude-api Skill 单次注入 ~156k tokens 耗尽上下文窗口；#202 批评 skill-creator 文档化风格浪费 token。
5. **平台可用性 / 同步问题**：#189（document-skills 与 example-skills 内容重复）、#62（技能消失）、#1143（账号邮箱无法修改）、#2064（描述缺“何时使用”）。
6. **新方向提案**：#1329 compact-memory（紧凑符号化 agent 状态）、#1385 三段式推理质量门控管线、#412 agent-governance 治理模式。

## 三、高潜力待合并 Skills

- [#1298](https://github.com/anthropics/skills/pull/1298) — skill-creator 触发评估修复（对应 #556/#1352/#1383 多个高热 Issue，合并价值最高）
- [#1742](https://github.com/anthropics/skills/pull/1742) — mcp-builder 适配 MCP 2.x
- [#2211](https://github.com/anthropics/skills/pull/2211) — mcp-builder 评测中断崩溃修复
- [#2019](https://github.com/anthropics/skills/pull/2019) — xlsx 外部链接误报修复（Fixes #2013）
- [#2108](https://github.com/anthropics/skills/pull/2108) — 文档 Skills 快照状态澄清（纯文档，合并阻力最小）
- [#525](https://github.com/anthropics/skills/pull/525) — pyxel（长期维护、作者即上游库作者）

## 四、生态洞察

**社区当前最集中的诉求是：官方 Skills 的工程可靠性——可信的触发评测、上下文效率、安全边界与 Windows 兼容性——而非更多新 Skill；同时期待组织级共享与命名空间治理等平台级能力落地。**

---

# Claude Code 社区动态日报
**日期：2026-12-23** | 数据来源：github.com/anthropics/claude-code

---

## 1. 今日速览

过去 24 小时 Claude Code 连续发布 v2.1.355 / v2.1.356 两个补丁版本，均为 bug 修复与可靠性提升。社区讨论焦点集中在 **auto 模式权限类导致的数据丢失事故**（`rm -rf` 误删兄弟目录、`pkill` 关掉整个桌面会话）以及 **$200 订阅额度消耗异常**的调查请求。多账号管理需求（#18435，1253 👍）持续发酵，已成为仓库内呼声最高的功能请求。

---

## 2. 版本发布

- **v2.1.356**（最新）：Bug fixes and reliability improvements
- **v2.1.355**：Bug fixes and reliability improvements

> 连发两个小版本但未附具体 changelog，与社区反馈的 auto 模式 / 权限决策问题是否相关值得关注。

---

## 3. 社区热点 Issues

### 🔥 高热度

**1. [FEATURE] Claude Desktop 多账号管理与快速切换**
[#18435](https://github.com/anthropics/claude-code/issues/18435) | 👍 1253 | 评论 285
呼声第一的功能请求，2026-01 提出至今仍是社区最大诉求，多工作/个人账号用户长期期盼，官方尚未回应。

**2. [BUG] $200 订阅额度异常快速消耗**
[#116550](https://github.com/anthropics/claude-code/issues/116550) | 评论 38
跨 Windows/macOS 的计费类 bug，多名用户报告额度消耗远超预期，直接影响付费用户信任，需要官方调查。

### ⚠️ 数据丢失 / 安全类（重点警惕）

**3. auto 模式批准未加引号的 `rm -rf $VAR`，删掉整个兄弟仓库**
[#118331](https://github.com/anthropics/claude-code/issues/118331) | 标签 data-loss
路径含空格时 `rm -rf` 发生 word-splitting，误删同级目录。**建议在含空格路径项目中的 auto 模式用户立即检查权限策略。**

**4. 子代理执行 `pkill -P` 杀掉 systemd --user，关闭整个桌面会话**
[#117576](https://github.com/anthropics/claude-code/issues/117576)
pkill 防护未拦截子代理杀掉自身父进程链上的关键系统进程，auto 模式的命令防护再次被证明存在盲区。

**5. git worktree remove 删除被 gitignore 的训练产出**
[#117682](https://github.com/anthropics/claude-code/issues/117682) | 标签 data-loss
3.2 小时 GPU 训练的 checkpoint 被 Claude Code 清理 worktree 时连带删除，提醒大家在 worktree 内保存未跟踪产出的风险。

### 🐛 平台与体验类

**6. Windows: %TEMP% scratchpad 未清理（2 天 390 万文件 / 625 GB），登录卡 20 分钟**
[#113268](https://github.com/anthropics/claude-code/issues/113268) | has repro
严重磁盘泄漏，Windows 用户应主动检查 `%TEMP%\claude`。

**7. auto 模式不可用错误持续存在**
[#42449](https://github.com/anthropics/claude-code/issues/42449) | 评论 20
4 月至今未修，会话内切换模式也无效，与新报的 [#119751](https://github.com/anthropics/claude-code/issues/119751)（Ghostty 1.4.0 下 shift+tab 失效）疑似同源。

**8. Opus 5.5 对话中途漂移回英文**
[#119744](https://github.com/anthropics/claude-code/issues/119744)
12-22 突发，非英语会话用户工作流受影响，或为最新服务端/模型变更引起。

**9. 超时 60 分钟后 resume 是否全量重新计费？**
[#119743](https://github.com/anthropics/claude-code/issues/119743)
用户实测 21 次唤醒均疑似按未缓存输入重新计费，成本敏感用户长会话场景值得参考。

**10. 节日促销下 Ultra 周额度仍按正常速率填充**
[#119769](https://github.com/anthropics/claude-code/issues/119769)
活动承诺“减半消耗”未生效，与 #116550 共同构成近期计费类问题的信号。

---

## 4. 重要 PR 进展

> 今日更新的 12 个 PR 全部为 **CLOSED**，多为社区贡献的插件/文档质量修复，今日集中批量关闭。

| PR | 内容 | 价值 |
|---|---|---|
| [#54094](https://github.com/anthropics/claude-code/pull/54094) | 插件 hook 命令中 `$CLAUDE_PLUGIN_ROOT` 未加引号，路径含空格即失败 | 与今日 #118331 空格路径问题同根，空格路径处理是系统性弱点 |
| [#79148](https://github.com/anthropics/claude-code/pull/79148) | hookify 示例规则文件缺少强制 `hookify.` 前缀，按文档复制后静默失效 | 新手易踩的隐性坑 |
| [#54429](https://github.com/anthropics/claude-code/pull/54429) | hookify 导入前缀修复，使 hook 在版本化缓存中正确解析 | 插件可维护性 |
| [#79140](https://github.com/anthropics/claude-code/pull/79140) | 用 `disable-model-invocation` 阻止模型自我调用 `/ralph-loop`（防无限循环） | 权限/安全加固 |
| [#79131](https://github.com/anthropics/claude-code/pull/79131) | `validate-settings.sh` 无匹配时静默 exit 1，无诊断信息 | 调试体验 |
| [#54103](https://github.com/anthropics/claude-code/pull/54103) | `/commit-push-pr` 严格权限下中途中断，补全 allowed-tools 覆盖 | 工作流可用性 |
| [#79150](https://github.com/anthropics/claude-code/pull/79150) | code-review README 描述与实际实现不符（含不存在的配置项） | 文档准确性 |
| [#79149](https://github.com/anthropics/claude-code/pull/79149) | commit-push-pr README 夸大能力（“分析全部分支历史”实际未做） | 文档准确性 |
| [#42886](https://github.com/anthropics/claude-code/pull/42886) | hookify 新增 `/doctor` 命令：校验规则文件、replay 测试 | 插件功能增强 |
| [#41780](https://github.com/anthropics/claude-code/pull/41780) | README 语法修正 + 引导使用新安装方式替代废弃的 npm 全局安装 | 入门体验 |

---

## 5. 功能需求趋势

1. **多账号 / 多身份支持**（#18435, #119387 家庭共享上下文）— 呼声最强且长期悬置
2. **Desktop / 移动端体验补齐**（#108689 移动端按项目分组、#119665 iOS Remote Control、#119044 统一工作看板）— 生态多端化诉求明显
3. **auto 模式的可控性**（#118552 子代理消息转发 opt-out、#115085 模式切换后子代理回传失败）— 用户要求更细粒度的 agent 行为开关
4. **UI 噪音控制**（#72067 tmux 提示抑制、#117680 隐藏 "Edited N files" 卡片）— 界面信息密度优化
5. **语音会话稳定性**（#119066 队列 60s 延迟、#116854 语音消息堆积）— 语音功能进入实用磨合期

---

## 6. 开发者关注点

- **auto 模式是最大风险点**：三起数据丢失/会话级事故（#118331、#117576、#117682）均与 auto 模式命令审批相关，分类器对路径空格、进程树、gitignore 产出的判断不可靠。**建议关键项目改用 ask 模式或在 hooks 中加白名单**。
- **计费透明度缺失**：#116550、#119743、#119769 集中出现，社区急需官方对额度计算逻辑和缓存计费行为的正式说明。
- **资源清理机制不可靠**：Windows 625 GB 临时文件泄漏（#113268）表明长期运行场景下缺乏自我清理机制。
- **空格路径是系统性隐患**：Issue #118331 与 PR #54094 相互印证，从核心 bash 执行到插件 hook 均存在 word-splitting 问题。
- **长尾小 bug 响应慢**：auto 模式不可用（#42449）9 个月未修，而连发两个“可靠性提升”版本却无详细 changelog，发布透明度有改进空间。

---
*本报告基于过去 24 小时 GitHub 数据自动生成，链接均为对应 Issue/PR 原文。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-23** | 数据来源：github.com/openai/codex

---

## 1. 今日速览

过去24小时 Codex 团队密集合入了约 20 个修复性 PR，重点覆盖 Windows sandbox（SSH 会话下的 runner 启动与桌面权限）、TUI 配置加载延迟优化和 MCP 数据处理等方向，同时发布了 0.181.0-alpha 系列 alpha 版本。社区侧焦点集中在两类问题上：12 月 19 日后 Plus 用户 5 小时配额消耗异常加快，以及 12 月 22 日 Dots 突然对只读操作反复弹审批，多个 issue 疑似指向服务端回归。

---

## 2. 版本发布

过去 24 小时共发布 10 个 alpha 版本，节奏极快（同日三个 0.181.0-alpha）：

- **rust-v0.181.0-alpha.3 / alpha.2 / alpha.1** — 0.181.0 主线开发进入 alpha 迭代
- **rust-v0.180.0-alpha.5.1 / alpha.29 ~ alpha.24** — 0.180.0 分支持续高频修补

> Alpha 密集发布表明团队在 0.180 收尾阶段大量并入修复（与今日合入的 PR 数量吻合），未附带详细 changelog。

---

## 3. 社区热点 Issues（Top 10）

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#69369](https://github.com/openai/codex/issues/69369) Windows 11 sandbox 注册 `windows.uiAccess` 失败 (0x80070005) | 30 条评论、创建仅 4 天，Windows sandbox 全面不可用是阻断级问题；今日 PR #70174/#70189 直接针对 Windows 桌面/SSH 权限修复，关联度高 |
| 2 | [#69458](https://github.com/openai/codex/issues/69458) 12 月 19 日起 Plus 5 小时配额消耗异常加快 | 时间点明确的回归报告，多家用户复现，直接影响付费用户可用性 |
| 3 | [#69605](https://github.com/openai/codex/issues/69605) GPT-6.3 Astra High 推理 token 静默降至 ~3% | “静默降级”指控 + 配额照扣，与 #69458 形成配额类问题群 |
| 4 | [#70070](https://github.com/openai/codex/issues/70070) 12 月 22 日 Dots 对只读操作反复弹审批 | 当日新增回归，破坏无人值守运维场景，与 #70047 审批阻塞问题相互印证 |
| 5 | [#67815](https://github.com/openai/codex/issues/67815) gpt-6.3-astra 84% 请求被 "Request blocked" | 模型可用性/连通性核心痛点，持续更新中 |
| 6 | [#60537](https://github.com/openai/codex/issues/60537) Linux 听写 ducking 永久压低播放增益 | 43 条评论（今日最多），Linux 音频生命周期缺陷，长尾未修 |
| 7 | [#65773](https://github.com/openai/codex/issues/65773) Codex Cloud 对 SHA-256 Git 仓库 `permission_denied` | 9 👍；SHA-256 对象格式是 Git 新默认方向，Cloud 不支持影响面将持续扩大 |
| 8 | [#53658](https://github.com/openai/codex/issues/53658) 插件 mcp.json `extensions.com.openai.auth` 被拒 | 插件生态互操作问题，MCP 服务器直接被丢弃，Business 用户受阻 |
| 9 | [#68686](https://github.com/openai/codex/issues/68686) 音频转写 "incomplete batch" 中断整轮对话 | 多媒体格式均触发，Pro 用户核心工作流受阻 |
| 10 | [#49918](https://github.com/openai/codex/issues/49918) Dots iOS 重建后推送通知失效 | 重装 App 仍复现，说明是服务端通知绑定问题，影响 Dots 移动端体验 |

**已关闭值得留意：** [#38517](https://github.com/openai/codex/issues/38517)（worktree `refs/heads/HEAD` bug）与 [#54640](https://github.com/openai/codex/issues/54640)（SSH MCP 代理禁用 ControlMaster）已修复关闭。

---

## 4. 重要 PR 进展（Top 10）

1. **[#70189](https://github.com/openai/codex/pull/70189)** 修复 SSH 会话下 Windows 提权 sandbox runner 启动 — 为 headless runner 授予继承 window station/desktop 权限，直接回应 #69369 类问题
2. **[#70174](https://github.com/openai/codex/pull/70174)** Windows sandbox 桌面改用进程自身 window station — 解决 SSH 服务 station 下子进程无法附加 `WinSta0` 的问题
3. **[#70175](https://github.com/openai/codex/pull/70175)** Skill 发现阶段为目录遍历/文件读取加 60 秒超时 — 防止单个卡死的文件系统操作阻塞全部 skill 加载
4. **[#70179](https://github.com/openai/codex/pull/70179)** gRPC code mode 下 tool call ID 上限扩至 16 KiB — 避免长 ID 截断导致不同调用不可区分
5. **[#70163](https://github.com/openai/codex/pull/70163)** TUI 分析遥测 consent 在启动时锁定，忽略项目级设置 — 防止受信项目配置反向改变用户同意状态（安全合规修复）
6. **[#70142](https://github.com/openai/codex/pull/70142)** Hook 输出在 Guardian 转录中标为不可信工具输出 — 防止 hook 伪造开发者审批文本，属于安全加固
7. **[#70158](https://github.com/openai/codex/pull/70158)** 允许关闭分页历史中 MCP 参数截断 — 修复超 256 KiB 参数被存为 `null` 不可恢复的问题
8. **[#70165](https://github.com/openai/codex/pull/70165)** MCP 搜索/HTTP 客户端改用本地 TUI 设置 — 显式启用敏感 header 保护，统一网络策略
9. **[#70172](https://github.com/openai/codex/pull/70172)** MCP 资源链接用返回它的账号读取 — 解决多账号同 URI 的归属歧义
10. **[#70171](https://github.com/openai/codex/pull/70171)** app-server 客户端重连时刷新本地模型目录 — 长驻 daemon 不再提供过期 `model/list`，关联 #67375 模型缺失类问题

**其他值得一提：** #70168/#70166（延迟初始化以支持远程/daemon 连接）、#70157（marketplace 跨文件系统 rename 修复）、#70149（反向上下文扫描跳过仅显示用的 MCP 大数据）。

---

## 5. 功能需求趋势

- **Windows sandbox 可用性**：本日 PR 最密集的修复方向（SSH、提权、window station、UIAccess），Windows 侧 sandbox 是当前最大痛点集群
- **配额与模型透明度**：#69458 / #69605 / #68990 / #67815 集中出现，用户强烈要求配额消耗明细和模型行为降级的明确披露
- **Dots 无人值守与信任机制**：#70070 / #49918 / #70152 显示 Dots 的审批策略、通知、机器绑定稳定性被高度关注
- **MCP/插件生态健壮性**：extensions 字段兼容、资源链接账号归属、参数截断、审批回归，MCP 互操作性是长期主线
- **TUI/CLI 细节体验**：#62999（隐藏 subagent 活动）、#70140（working tips 独立行）等表明 CLI 交互细节需求活跃

---

## 6. 开发者关注点（痛点总结）

1. **配额消耗回归 + 静默降级** — 12 月中旬后集中爆发，付费用户信任受损，缺乏官方回应是最大不满来源
2. **Windows sandbox 链路** — 提权、SSH、UIAccess 注册层层失败，Windows 用户基本处于“能用即庆幸”状态（好消息：今日 PR 已针对性修复）
3. **审批机制过度触发** — 只读操作反复要求人工确认、安全检查误报拦截（#68502），破坏 agent 自动化价值
4. **Codex Cloud 对新 Git 标准（SHA-256）与仓库级 skill 发现的支持滞后** — 文档承诺与实际行为不一致
5. **模型可用性碎片化** — 新模型（GPT-6.2/6.3 Astra）在 picker 缺失、被拒、请求被 block，各平台表现不一致

---

*本日报基于 GitHub 公开数据自动汇总，由技术分析师审校。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-23

## 1. 今日速览

今日无新版本发布，但社区活动非常活跃：子代理（Subagent）体系成为绝对焦点——P1 级 Bug「子代理达到 MAX_TURNS 后仍报 GOAL 成功」的修复 PR #30994 已提交，且大量 workstream-rollup 议题集中更新。此外，针对 Gemini API 128 工具上限导致 400 错误的修复 PR #30934 持续推进，Sandbox 相关修复密集涌现。

## 2. 版本发布

今日无新 Release。

## 3. 社区热点 Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** · P1 · Subagent 达到 MAX_TURNS 后被误报为 GOAL 成功，中断被隐藏。这是子代理可观测性的核心 Bug——用户以为任务成功实则未执行任何分析。14 条评论，热度第一，对应修复 PR #30994 已在路上。

2. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** · P2 · 启用工具超过 128 个时触发 API 400 错误。Gemini API 有硬性 function_declarations 上限，CLI 需更智能地裁剪工具范围。对应修复 PR #30934。

3. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** · P1 · browser subagent 在 Wayland 下失败。Linux 桌面用户（尤其 Wayland 会话）浏览器自动化受阻，且同样出现「Termination Reason: GOAL」的误报。

4. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)** · P1 · get-shit-done 输出 hook 在打印用户摘要时导致 CLI 崩溃。影响任务收尾阶段稳定性。

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** · P2 · Gemini 几乎不主动使用自定义 skills 和 sub-agents，仅在显式指示时才调用。反映模型自主调度能力的真实痛点，社区共鸣较强（7 条评论）。

6. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** · P2 · 评估 AST 感知的文件读取/搜索/代码库映射。目标是单次工具调用精确读取方法边界，减少 token 噪声与回合浪费，是性能方向的重要 Epic。

7. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** · P2 · 利用 Gemini 3 原生 bash 亲和性：零依赖 OS 沙箱 + 执行后意图路由。方向性大议题（effort/large），涉及安全与 UX 权衡。

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** · P2 · Agent 应阻止/劝阻破坏性操作（如 `git reset --force`、DB 修改）。安全行为规范化的呼声。

9. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** · P2 · 模型频繁在随机位置创建临时脚本，污染工作区、增加提交清理成本。

10. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** · P3 · browser_agent 遇锁定 profile 时 fail-fast，期望支持自动会话接管与锁恢复。

## 4. 重要 PR 进展

1. **[#30994](https://github.com/google-gemini/gemini-cli/pull/30994)** · P1 · 修复子代理恢复后 terminate_reason 被覆盖为 GOAL 的问题，真实中断原因（MAX_TURNS/TIMEOUT/ERROR）得以保留，且零回合执行时跳过恢复回合。直接对应 Issue #22323。

2. **[#30934](https://github.com/google-gemini/gemini-cli/pull/30934)** · P2 · 将 function declarations 限制在 128 以内，防止工具过多时的 API 400 崩溃。对应 Issue #24246。

3. **[#30996](https://github.com/google-gemini/gemini-cli/pull/30996)** · P1 · 修复沙箱拒绝启发式中 `exitCode !== undefined` 与 `!== null` 的类型混淆，避免误判仍在运行的后台命令。安全相关，优先级最高。

4. **[#30691](https://github.com/google-gemini/gemini-cli/pull/30691)（已关闭）** · 修复 `AgentRegistry.applyOverrides()` 静默丢弃自定义 agent 的 `mcp_servers` 配置——包括 `/agents enable` 写入的覆盖项。

5. **[#30995](https://github.com/google-gemini/gemini-cli/pull/30995)（已关闭）** · 加固链式 E2E 工作流：上下文校验、权限收紧、外部 fork 经 `eval-gate` 门控。CI 安全治理动作。

6. **[#31007](https://github.com/google-gemini/gemini-cli/pull/31007)** · 改进 WSL2/Linux 剪贴板图片粘贴：`XDG_SESSION_TYPE` 缺失时回退检测 Wayland/X11，支持 BMP 转换。

7. **[#30908/#31008/#30990 系列](https://github.com/google-gemini/gemini-cli/pull/31008)** · 修复沙箱拒绝路径解析遇到空格/非 ASCII 字符被截断，导致误请求更宽（甚至家目录）权限的问题。多个贡献者并行修复，热度可见。

8. **[#30920](https://github.com/google-gemini/gemini-cli/pull/30920)** · 修复会话清理忽略 `minRetention` 下限，`maxCount` 分支会删除任何年龄的新会话，违反文档承诺。

9. **[#30980–#30982 系列](https://github.com/google-gemini/gemini-cli/pull/30980)** · @ahmedessouaied 一次性提交三个核心修复：快照恢复后 `git clean` 误删复活文件；参数模式以 NUL 字节锚定使 always-allow 规则生效；`hardenHistory` 停止原地修改调用方的持久历史。

10. **[#31002](https://github.com/google-gemini/gemini-cli/pull/31002)（已关闭）** · 修复 `/clear` 后 SessionStart hook 的 `additionalContext` 无法进入下一模型请求的问题。

另有多笔依赖批量升级（[#31011](https://github.com/google-gemini/gemini-cli/pull/31011)：66 个 npm 依赖；[#31013](https://github.com/google-gemini/gemini-cli/pull/31013)：es-toolkit 升至 1.54.0）。

## 5. 功能需求趋势

- **子代理体系成熟化**（绝对主线）：自主调度、后台化运行（Ctrl+B, #22741）、并行协作与共享内存（#18287）、轨迹可视化分享（#22598）、评测策略（#22601）、以 settings.json 发现子代理（#18285）。
- **上下文效率与 token 成本**：AST 感知读取/搜索（#22745/#22746/#22747）、"Tactful Extraction"外科手术式读取（#19561）、基于文件的持久任务追踪替代 in-context todo（#18836）。
- **安全与沙箱演进**：零依赖 OS 沙箱、破坏性命令防护（#22672）、workspace 级策略而非全局策略（#18397）。
- **Agent 自我认知与可观测性**：准确报告自身 CLI 旗标/热键（#21432）、真实的终止原因报告。
- **浏览器自动化韧性**：会话接管、锁恢复、Wayland 支持。

## 6. 开发者关注点

- **错误状态被静默美化**：多个 Issue 指出失败/中断被报告为 "GOAL success"（#22323、#21983），用户对子代理结果的信任受损——这是当前最高优先级痛点。
- **模型自主性不足**：skills 和 subagents 不会在相关任务中被自动调用（#21968），需显式指示，削弱了子代理架构的实际价值。
- **工作区卫生**：临时脚本乱放（#23571）、破坏性 git 操作（#22672），增加清理与安全成本。
- **Linux/Wayland 支持滞后**：browser subagent 失败、剪贴板粘贴不可靠，桌面环境兼容性是高频反馈。
- **规模化上限**：128 工具 API 限制使重度定制（多 MCP server + 多子代理）配置直接崩溃，重度用户首先撞墙。
- **长会话稳定性**：output hook 崩溃、会话误删、`/clear` 后上下文丢失等核心可靠性问题持续被报告。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-23 | 数据来源：github.com/github/copilot-cli**

---

## 一、今日速览

过去 24 小时 Copilot CLI 连发三个 patch 版本（v1.0.130-3/4/5），重点修复 PowerShell 路径权限误判、恢复会话体验与短终端下的权限提示布局。社区侧新增多条待分流 issue，其中大版本会话恢复性能回归（#5836）、macOS Intel 崩溃（#5827）与远程环境策略阻断（#5283）关注度最高。

---

## 二、版本发布

**v1.0.130-5** — 修复
- PowerShell 中对路径分隔符的 TrimEnd/StartsWith/Join-Path 操作不再请求磁盘根目录访问权限；`Set-Location (Join-Path ...)` 后的路径不再被误判为工作区外路径。

**v1.0.130-4** — 新增与改进
- 新增 `copilot --resume-all`：重新打开上次退出时该目录下加载的所有本地会话。
- 短终端下，权限提示与可滚动工具输出分离，无需翻页即可操作。

**v1.0.130-3** — 常规修复。

---

## 三、社区热点 Issues

1. **[#5283](https://github.com/github/copilot-cli/issues/5283)** Copilot Free 个人账号远程环境被 remote-control 策略阻断（👍 13，评论 7）。长期高热度，`/remote` 相关诉求持续累积，已标记 needs-human 分流。

2. **[#5836](https://github.com/github/copilot-cli/issues/5836)** 自 v1.0.114 起超大单会话恢复导致终端近乎无响应，一次按键延迟约一分钟。属严重性能回归，影响重度用户核心工作流。

3. **[#5827](https://github.com/github/copilot-cli/issues/5827)** macOS Intel x64 下 v1.0.129/1.0.130-1 原生二进制 SIGSEGV 崩溃，v1.0.126 正常。影响整个旧架构平台可用性。

4. **[#5591](https://github.com/github/copilot-cli/issues/5591)** Windows 凭据管理器被 `copilot-mcp-oauth` / `copilot-keychain-chunk` 条目灌满，导致 CredWrite 错误 8，殃及 `az` 等其他应用写入凭据。MCP OAuth 清理机制缺失的典型案例。

5. **[#5838](https://github.com/github/copilot-cli/issues/5838)** 多会话共享 `COPILOT_HOME` 时后台 agent 因 config.json 5 秒锁超时而死亡（`rt_storage::global_state::load_fresh`）。并发状态管理在 Windows 上的可靠性问题。

6. **[#5834](https://github.com/github/copilot-cli/issues/5834)** 企业策略 `allowManagedMcpServersOnly` 与托管强制启用插件冲突，导致会话内跳过插件自带 MCP server。企业管控与插件体系的设计矛盾，影响企业落地。

7. **[#5799](https://github.com/github/copilot-cli/issues/5799)** 重新认证（切换 Entra 账号）后恢复的会话仍携带旧 MCP 身份执行读取——涉及安全/合规风险，恢复会话的身份状态未刷新。

8. **[#5775](https://github.com/github/copilot-cli/issues/5775)** 单次上下文压缩花费 1000 credits（$10），用户要求压缩/摘要可配置为廉价模型。直击成本痛点，预计是高需求方向。

9. **[#5817](https://github.com/github/copilot-cli/issues/5817)** 新进程 `--session-id` 恢复会话时首请求只命中少量 prompt cache，疑似整个对话被重写入缓存。对长会话用户意味着恢复成本高企。

10. **[#3328](https://github.com/github/copilot-cli/issues/3328)** 启动时自动更新静默阻止自定义 agents 加载，无任何提示。升级可用性的“暗坑”，排障成本高。

---

## 四、重要 PR 进展

过去 24 小时仅 1 条 PR 更新，社区 PR 活跃度低：

- **[#5548](https://github.com/github/copilot-cli/pull/5548)**（@mohitmishra786）install 脚本排序修复：Git 将 `v1.0.114` 排在 `v1.0.114-0` 之前，导致 `VERSION=prerelease` 在稳定版发布后错误回退安装旧预发布版。通过 `versionsort.suffix` 配置让预发布排在稳定版之后。修复 #5547，仍处 OPEN 状态。

---

## 五、功能需求趋势

- **会话持久化与恢复**：`--resume-all` 已落地；社区持续反馈恢复性能（#5836）、缓存命中（#5817）、恢复后参数丢失（#5829）、旧身份残留（#5799）等问题，是当前最高密度方向。
- **成本可控性**：压缩模型可配置（#5775）、ACP 事件暴露实际路由模型 ID（#5791）——用户要求 token 花费透明与可优化。
- **远程/多设备协作**：远程环境 host（#5283、#5833、#5840）问题集中爆发，策略与认证链路仍不成熟。
- **企业管控与 MCP 生态**：托管策略 vs 插件 MCP（#5834）、MCP Skills 权限模型不一致（#5830）、Tasks augmentation 未实现（#5540），MCP 集成是最大的问题聚合区。
- **平台兼容性**：Git Bash 支持（#508，长青需求）、macOS Intel 崩溃（#5827）、Windows 凭据管理器污染（#5591）。

---

## 六、开发者关注点

1. **权限提示误判仍然高发**：路径分隔符操作（v1.0.130-5 已修）、测试 tree-node filter 被误判为工作区外路径（#5828）、`--deny-tool` 无法选择性拒绝（#2722）。权限系统精确度是持续性痛点。
2. **上下文窗口显示不准**（#4638）：`max_prompt + max_output` 相加超出真实 context window，误导用户。
3. **静默故障缺乏可观测性**：自动更新导致 agents 加载失败无提示（#3328）、autopilot 续跑上限不透明（#5835）、`/add-dir --save` 的 skills 不加载（#5837）。
4. **署名/隐私默认值争议**（#5839）：git co-author 署名历史永久记录，用户呼吁默认关闭。
5. **并发与状态管理**：共享 `COPILOT_HOME` 的锁竞争（#5838）表明多会话/后台 agent 并发尚未在生产级可靠。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-23

## 1. 今日速览

OpenCode 发布 v2.6.7，为更多 Responses API 模型带来 Persistent 模式并支持导出 Markdown 会话；同时推出全新 Rust 编写的原生终端客户端 `opencode-native`（0.1.0-preview.8）。社区方面，免费层（Free tier）问题持续发酵，主 Issue 评论已突破 500 条；v2.6.7 升级后部分 Go 推理模型出现 404 回归问题，值得升级用户注意。

---

## 2. 版本发布

### v2.6.7
- **Persistent 模式扩展**：`Persistent` 变体现在可用于支持该模式的 Responses API 模型，让 agent 持续工作直至任务验证通过（[#74258](https://github.com/anomalyco/opencode/pull/74258)）
- **会话导出为 Markdown**（摘要截断，功能以导出会话为主）

### cli-rs v0.1.0-preview.8（opencode-native）
- 全新 Rust 编写的原生终端客户端，外观与操作方式与现有 `opencode` TUI 一致，复用同一服务端（内置于下载中）
- 目前为预览版，官方仅在 Linux x64 上测试过，macOS/Windows/ARM64 构建方式相同但未充分验证

---

## 3. 社区热点 Issues

| # | Issue | 关注理由 |
|---|-------|---------|
| 1 | [#59387](https://github.com/anomalyco/opencode/issues/59387) 免费层问题汇总贴 | **评论 506 条、36 👍**，集中了"Free usage exceeded"、"限额重置永不发生"等所有免费层问题，是当前社区最大痛点 |
| 2 | [#58934](https://github.com/anomalyco/opencode/issues/58934) SchemaError 致命杀死会话 | 高严重度：OpenAI Responses 请求编译时抛出 JSON 序列化错误，直接导致会话死亡，18 条评论持续跟进 |
| 3 | [#72109](https://github.com/anomalyco/opencode/issues/72109) Desktop 权限提示诱导"始终允许" | 21 👍，设计伦理问题："Allow once" 被折叠进下拉菜单，主按钮引导用户授予永久权限，引发安全讨论 |
| 4 | [#36347](https://github.com/anomalyco/opencode/issues/36347) 权限等待需跨服务器重启持久化 | 核心架构问题：V2 的权限请求是进程本地的，重启即丢失，需要持久化模型 |
| 5 | [#75283](https://github.com/anomalyco/opencode/issues/75283) v2.6.7 回归：qwen3.8-flash 404 | **升级用户注意**：新版客户端改用 `/openai/v1/messages` 路由，网关不服务该路由，2.6.6 正常 |
| 6 | [#52958](https://github.com/anomalyco/opencode/issues/52958) 意大利用户无法订阅 Go | EU 支付问题：所有支付方式（实体卡/Apple Pay/虚拟卡）均被拒，已关闭但反映支付覆盖问题 |
| 7 | [#75430](https://github.com/anomalyco/opencode/issues/75430) Agent 未经可视化验证执行破坏性重构 | 免费层 agent 用 `git clean -fd` 删除了未跟踪文件，凸显 agent 安全护栏缺失 |
| 8 | [#73594](https://github.com/anomalyco/opencode/issues/73594) BlobStore.remove 可能丢失 blob 数据 | 高严重度数据安全：SQLite 提交失败时回滚删除但文件已被 unlink，字节永久丢失 |
| 9 | [#75277](https://github.com/anomalyco/opencode/issues/75277) 位置作用域 handler 被无关启动阻塞 | 服务端性能：无关 location 启动最长阻塞 196 秒，影响响应性 |
| 10 | [#75458](https://github.com/anomalyco/opencode/issues/75458) GIF 图片卡死会话 | 附带 GIF 后媒体恢复未覆盖 `Invalid input_image`，后续纯文本提示也全部失败 |

其他值得留意：终端选择错位（[#75468](https://github.com/anomalyco/opencode/issues/75468)）、Android 键盘间隙（[#75324](https://github.com/anomalyco/opencode/issues/75324)）、macOS Ctrl+Tab 失效（[#74484](https://github.com/anomalyco/opencode/issues/74484)）。

---

## 4. 重要 PR 进展

| # | PR | 内容 |
|---|-----|------|
| 1 | [#74471](https://github.com/anomalyco/opencode/pull/74471)（已合并） | 修复 macOS 侧边栏标签拖拽到其他窗口时的闪烁及全屏下误开新 Space |
| 2 | [#75448](https://github.com/anomalyco/opencode/pull/75448)（已合并） | 修复 Desktop 冷启动竞态：插件等待 sidecar 就绪并更新 Server.Connected |
| 3 | [#75200](https://github.com/anomalyco/opencode/pull/75200) + [#75357](https://github.com/anomalyco/opencode/pull/75357)（已合并） | 双 PR 修复 catalog 未知模型 ID 崩溃（"headers is not a function"），按类型推断默认 package |
| 4 | [#75467](https://github.com/anomalyco/opencode/pull/75467)（已合并） | `compaction_jobs` 功能正式默认开启，压缩检查点始终可用 |
| 5 | [#74845](https://github.com/anomalyco/opencode/pull/74845)（已合并） | 流结束时丢弃未闭合的 tool calls，防止 anthropic/cohere/google 协议伪造结果 |
| 6 | [#68660](https://github.com/anomalyco/opencode/pull/68660)（已合并） | 会话搜索归一化性能重构：ASCII 快速路径 + 批量解码 |
| 7 | [#75473](https://github.com/anomalyco/opencode/pull/75473) | 修复终端拖选误触发自动滚动（对应 #75468），指针越过文本边缘才触发 |
| 8 | [#75447](https://github.com/anomalyco/opencode/pull/75447) | 推迟 tool-call 释放至下一 block 或安全停止原因，处理 refusal/content_filtered 等中断场景 |
| 9 | [#75454](https://github.com/anomalyco/opencode/pull/75454) | 保留移动端长按选择文本能力，不再误开消息菜单（对应 #74785） |
| 10 | [#67583](https://github.com/anomalyco/opencode/pull/67583) | Desktop 新增自动压缩阈值设置项，无需改配置文件（Settings > Server） |

---

## 5. 功能需求趋势

- **移动端/Web 体验打磨**：Android 键盘间隙、文字模糊、iOS 长按选择、RTL/BiDi 渲染——移动端是当前 bug 密集区
- **Agent 安全与护栏**：破坏性命令防护、权限授予 UX（"Always allow" vs "Allow once"）、可视化验证要求
- **会话持久化与可靠性**：权限请求跨重启存活、损坏文件（PNG/GIF）不应卡死会话、Blob 数据丢失
- **后台长任务管理**：`/goal` 对 30 分钟以上后台任务的检查方式（[#70494](https://github.com/anomalyco/opencode/issues/70494)）
- **本地/自托管运行时集成**：请求内置 llmman provider（[#75307](https://github.com/anomalyco/opencode/issues/75307)）、继续支持 openai-compatible 网关
- **TUI/CLI 自动化**：按 ID 关闭 TUI 会话标签的 CLI 命令（[#75313](https://github.com/anomalyco/opencode/issues/75313)）

---

## 6. 开发者关注点

1. **免费层稳定性是头号痛点**：506 条评论的汇总贴仍在更新，限额重置失败直接影响大量用户
2. **v2.6.7 升级需谨慎**：Go 推理模型路由变更导致 404 回归，2.6.6 用户建议观望
3. **OpenAI-compatible 生态兼容性**：`tool_choice` 缺失（#69875）、未知模型 ID 崩溃、网关路由差异，第三方网关用户问题集中
4. **会话健壮性**：媒体文件、Schema 错误、流中断等多种情况都能"卡死会话"，是可靠性投入的重点方向
5. **Rust 原生客户端开启新方向**：`opencode-native` 预览版值得关注，但官方明确仅 Linux x64 经过验证

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-23）

## 1. 今日速览

Qwen Code 今日发布 **v0.31.0 正式版**，最大亮点是 `qwen serve --managed` 支持可选的 MySQL 8+ 数据库后端（`--managed-db-url`），嵌入式 H2 仍为默认。核心开发者 @wenshao 持续高强度推进 **Inbox Agent（驻留决策代理）** 与 **Web Shell 事件收件箱 UX** 两大功能栈，相关堆叠 PR 密集更新。同时 Main CI 失败相关 issue 评论量居高不下，CI 稳定性仍是社区最热议的话题。

## 2. 版本发布

- **v0.31.0**（正式版）：Managed Agent 支持 MySQL 8+ 外部数据库；`qwen channel managed` 相关增强（[Release v0.31.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.31.0)，#21277）
- **v0.31.0-nightly.20261222**：含 managed-agent 预热 worker 池补给的原子性加固、失败可观测性提升与 standby pins 修复（by @wenshao）
- **sdk-typescript v0.1.60**：SDK 捆绑 CLI 0.31.0 版本
- **bun-aot-preview v0.30.8**：Linux x64 glibc Bun AOT 预览构建（Bun 1.5.0，独立 prerelease tag，不影响 npm 主渠道）

## 3. 社区热点 Issues

1. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)（186 评论，已关闭）** — Main CI "no test identified" 失败。评论量全站第一，CI 报告机器人 issue 的误报/重复问题长期困扰社区，最终关闭。
2. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)（104 评论，OPEN）** — E2E Tests CI 失败，同属 CI 报告链路问题，仍在处理中。
3. **[#21246](https://github.com/QwenLM/qwen-code/issues/21246)（82 评论，OPEN）** — Managed Agent gate 失败，涉及 409 重试并发正确性测试（`concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch`），直指 managed-agent 核心并发协议。
4. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962)（45 评论，OPEN）** — @doudouOUC 提出 Managed Agent Server per-Turn Session 锁的“先测量后优化”方案，是托管服务性能主线的高质量提案。
5. **[#21166](https://github.com/QwenLM/qwen-code/issues/21166)（23 评论，OPEN）** — Workspace 准入策略测试失败，涉及 private policy 与 public replay 隔离，安全相关。
6. **[#21906](https://github.com/QwenLM/qwen-code/issues/21906)（7 评论，OPEN，昨日新建）** — 批量突发时跨租户公平调度 Hosted Turns 提案，多租户隔离的关键设计。
7. **[#21907](https://github.com/QwenLM/qwen-code/issues/21907)（3 评论，OPEN，P0）** — 降低 Hosted Turn 的 journal 事务与流式传输开销，短回复暴露固定成本、长流暴露带宽成本。
8. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476)（13 评论，OPEN，P1）** — `qwen serve` 迁移至独立包 `packages/serve`，涉及 197 个模块依赖，是大规模架构重构追踪 issue。
9. **[#21931](https://github.com/QwenLM/qwen-code/issues/21931)（3 评论，已关闭）** — 结构化记忆召回对 CJK 文本无法打分的 bug，中文用户直接相关，已快速修复关闭。
10. **[#16927](https://github.com/QwenLM/qwen-code/issues/16927)（8 评论，OPEN，P1）** — CI built-tree 下载超时导致 58 个 job 无测试即红，是 CI 效率的核心痛点。

## 4. 重要 PR 进展

1. **[#21961](https://github.com/QwenLM/qwen-code/pull/21961)** — 将受限原生线程运行时接入生产 daemon，Wave 2 Track B 收官层，Inbox Agent 主线。
2. **[#21941](https://github.com/QwenLM/qwen-code/pull/21941)** — Inbox Agent Phase 1 接入驻留 daemon，含受限准入与 PR 证据机制。
3. **[#21975](https://github.com/QwenLM/qwen-code/pull/21975)** — 新增 `diagnose_pr_readonly` playbook 与只读派发，增强 PR 诊断安全性。
4. **[#21962](https://github.com/QwenLM/qwen-code/pull/21962)** — Web Shell 中 Local Managed Agent 一键更新（桌面+移动端均有 Before/After 验证）。
5. **[#22018](https://github.com/QwenLM/qwen-code/pull/22018)** — 移除历史投影中重复的事件校验，降低每次模型调用前的重建开销（@doudouOUC，与 #21907 呼应）。
6. **[#21917](https://github.com/QwenLM/qwen-code/pull/21917)** — daemon 重启自动续接 + 崩溃环路熔断器，运维韧性重要改进。
7. **[#21766](https://github.com/QwenLM/qwen-code/pull/21766)** — SSH_LOCAL 存储上支持隔离的 per-session Git worktrees，远程开发场景增强。
8. **[#21783](https://github.com/QwenLM/qwen-code/pull/21783)** — 持久化 session-list overlay + 客户端 fetch 去重，Web Shell 性能优化。
9. **[#21860](https://github.com/QwenLM/qwen-code/pull/21860)** — Session Overview PR blocker 子过滤器与批量 PR 派发。
10. **[#21919](https://github.com/QwenLM/qwen-code/pull/21919)** — 子 session 级联删除与树形多选，完善 Web Shell 会话管理。

## 5. 功能需求趋势

- **Managed Agent Server 性能与多租户**：@doudouOUC 密集提交 P0-P2 提案（#20962 锁粒度、#21906 公平调度、#21907 journal 成本），托管服务性能是当前最活跃的方向。
- **Inbox Agent / 自动化工作流**：@wenshao 的 Event Inbox 决策工作台、PR 流水线批量派发等系列 PR 占据大半更新量，指向“驻留代理 + 人审决策”范式。
- **Web Shell / Desktop UX 打磨**：移动端布局修复（#21995）、Artifacts 卡片（#21987）、CSP 安全加固（#21915）。
- **企业级能力**：MySQL 外部数据库（v0.31.0）、SSH 远程 worktree、离线安装 gate（#21746）。
- **新工具扩展**：内置视频生成（#21691）、沙箱内 web_search/web_fetch（#19255）、Microsoft Teams 频道集成（#15618）。

## 6. 开发者关注点

- **CI 稳定性是最大痛点**：评论量 Top 5 几乎全是 CI 失败报告 issue（累计 400+ 评论），另有 main-push 失败漏报 issue（#15470）、built-tree 下载超时（#16927）等问题，CI 基础设施可靠性亟待系统性治理。
- **包拆分的连锁影响**：`qwen serve` 迁移到 `packages/serve` 后，AutoFix 不再运行依赖 daemon 代码的 CLI 测试（#21948），反映大规模架构调整的隐性成本。
- **架构碎片化对 CI 的放大效应**：堆叠 PR 链（如 `#21939 ← ... ← PR 9`）因 CI 只对 `main` 目标 PR 运行而长期 pending，拉长了验证周期。
- **中文/CJK 用户生态**：CJK 记忆召回缺陷（#21931）虽已修复，但提示国际化文本处理仍需专门测试覆盖。
- **第三方模型兼容性**：kimi-k3 经 OpenAI 兼容代理时反复出现 malformed tool call（#10689，P1），长期未决，对异构模型接入用户影响较大。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*