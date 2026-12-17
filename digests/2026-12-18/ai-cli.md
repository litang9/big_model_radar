# AI CLI 工具社区动态日报 2026-12-18

> 生成时间: 2026-12-17 23:36 UTC | 覆盖工具: 7 个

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

**报告日期：2026-12-18** | 数据来源：各工具 GitHub 仓库过去 24 小时社区动态

---

## 一、生态全景

AI CLI 工具已全面进入**多端化（CLI + 桌面 + Web + 浏览器扩展）与工程化成熟期**，竞争焦点从“能用”转向权限粒度、成本可观测性与跨端一致性。同时，**用量限额与计量准确性成为全行业最尖锐的用户矛盾**（OpenAI 共享限额争议、Claude 上下文膨胀推高成本）。大重构（OpenCode 放弃 Electron 转向 Rune、Qwen serve 架构拆分）与安全事件（Gemini PR 触发秘密泄露 PoC、Qwen 疑似注入攻击）并存，显示生态在高速演进中欠下质量债。

---

## 二、各工具活跃度对比

| 工具 | 今日热点 Issues | 重要 PR | Release | 当前焦点 |
|---|---|---|---|---|
| **Claude Code** | ~10 条（含 355👍/255 评论的 #114233） | 0（仅 1 条疑似垃圾 PR） | v2.1.352 | Chrome 扩展误封锁、上下文成本回归、权限精细化 |
| **OpenAI Codex** | ~10+ 条（#58530 达 235👍/216 评论） | ~20 条高质量合入 | rust-v0.179.0 稳定版 + 多个 alpha | 限额计量 bug、Windows 沙盒、exec 可编程性 |
| **Gemini CLI** | 10 条（评论量最高 #22323 仅 14 条） | 10 条（含安全 PoC 警示 PR） | 3 版本（v0.74.1/0.75-preview/nightly） | 子代理可靠性、MCP 信任边界、token 效率 |
| **Copilot CLI** | 10 条（多条 1.0.128 回归） | 0 | 一天 3 个补丁（1.0.129-1/-2/-3） | 回归潮修复、项目级 Skills/MCP 加载 |
| **Kimi Code CLI** | 0 | 0 | 无 | 过去 24 小时无活动 |
| **OpenCode** | 10+ 条（#55446 达 47👍/43 评论） | 10+ 条（构建优化密集） | v2.6.3（2.6.x 系列快速迭代） | Rune 重写后输入/渲染回归、Home 会话管理 |
| **Qwen Code** | 10 条 | 10+ 条（@wenshao 单日十余个） | v0.30.5 / v0.30.6 | Web Shell 全功能化、Managed Server 架构 |

**观察**：Claude Code 与 Codex 的头部 Issue 关注度（200+👍）远超其他工具，但其 Issue 性质以“投诉/政策争议”为主；OpenCode、Qwen Code 的 PR 活动最密集，处于典型的大版本重构期。

---

## 三、共同关注的功能方向

### 1. 用量限额与成本透明度（全行业最热）
- **Claude Code**：#117796 固定周预算诉求、#116934 上下文膨胀 3–7 倍推高 token 成本
- **Codex**：#58530（235👍）共享限额抗议、#68660/#68952/#68673 秒级耗尽/空闲扣减的计量 bug 群、PR #68967 显示剩余成本单位
- **Gemini CLI**：36.6k token/回合基线引发 AST 感知读取、分层读取讨论
- **Qwen Code**：#21121 压缩失败 + 1M 窗口触发比不可达
- **OpenCode**：Free-tier 重置漂移投诉

**共性**：付费用户对“钱花在哪、限额怎么算”的可预测性要求已成为跨厂商的第一诉求，且计量链路的真实缺陷（空闲扣减、审计循环烧 179.5M tokens）正在侵蚀信任。

### 2. MCP 生态成熟化
- **Claude Code**：v2.1.352 参数级权限落地、#108202 桌面端无法重连
- **Gemini CLI**：#30809 stdio MCP 逃逸沙箱、OAuth token 跨服务器复用修复（PR #30910）、#24246 >128 工具 400 错误
- **Copilot CLI**：#3015 OAuth 头丢失、#5781 NFS 锁失败、#5799 凭据残留
- **Qwen Code**：#17489 Windows 配置热加载失效

**共性**：MCP 集成从“能连”进入“可靠、可观测、安全隔离”阶段，权限模型与认证边界是普遍短板。

### 3. 子代理/多代理编排可靠性
- **Gemini CLI**：#22323 中断误报成功（P1）、#21968 不主动使用 skills、完整子代理 workstream
- **Codex**：#68860 Dots subagent 模型不一致、#68912 虚假通过
- **OpenCode**：#72466 嵌套子会话标签问题
- **Copilot CLI**：#5303 声称输出在上方但 content 为空

**共性**：“假装完成”比“失败”更被用户敏感对待，状态上报的真实性是编排系统的核心信任问题。

### 4. 压缩/长会话稳定性
- Claude（隐含上下文管理）、Copilot #5292 压缩 300s 超时、OpenCode #72446 compaction 配置迁移失败、Qwen #21121 压缩无法恢复——**四家同时报告压缩链路问题**，说明长会话上下文管理是共性技术瓶颈。

### 5. 回归质量与发布节奏矛盾
- Claude（2.1.346 上下文膨胀、Chrome 策略回归）、Copilot（1.0.128 三大回归）、OpenCode（2.6 Rune 重写回归潮）、Codex（限额计量）。多工具用户依赖**回滚旧版**规避问题，反映发布前回归测试覆盖不足是行业通病。

---

## 四、差异化定位分析

| 维度 | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Qwen Code |
|---|---|---|---|---|---|---|
| **功能侧重** | 权限粒度、stack 工作流、代码审查 | exec 可编程性（CI/脚本化）、沙盒安全、限额系统 | 子代理编排、token 效率、沙箱设计 | 企业集成（Entra/DCR）、项目级 Skills | 桌面端性能（Rune 原生）、Web 端一等公民 | Web Shell 产品化、serve 架构、语音链路 |
| **目标用户** | Pro/Max 重度付费开发者 | 自动化/CI 用户 + 付费分级群体 | MCP 重度用户、安全敏感开发者 | GitHub/企业生态用户（Windows/macOS 企业环境） | 追求轻量高性能桌面的个人开发者 | 多端协同、国内生态用户 |
| **技术路线** | TS 发行、Issue 驱动（几乎无外部 PR） | Rust 重写、高频高质量 PR 合入 | TS、子代理 Sprint + nightly 发布 | 企业级安全策略（AppContainer/沙盒） | Rust on Rune，去 Electron | serve 包拆分、主键/锁粒度架构治理 |
| **独特信号** | Issue 数量与热度最高但 PR 侧近乎空转 | 限额计量修复与争议同步进行（#68950 时机微妙） | 出现 OSS VRP 安全 PoC | 一天 3 补丁的快速止血模式 | 单日 issue→fix 闭环 24h | 单维护者（@wenshao）高产驱动 |

---

## 五、社区热度与成熟度

**热度梯队**（按头部 Issue 关注度）：
1. **Claude Code**（#114233：355👍/255 评论）与 **Codex**（#58530：235👍/216 评论）——用户基数最大，但热度由**负面事件驱动**（封锁回归、限额政策）
2. **OpenCode**（#55446：47👍/43 评论）——热度由功能诉求驱动，社区健康度较好
3. **Gemini / Copilot / Qwen**（单 Issue 👍 <70）——讨论量中等，但工程节奏活跃

**成熟度判断**：
- **成熟运营期**：Claude Code、Codex——功能完备，痛点转为政策/回归管理，但 Claude 的 stale 批量关闭进程泄漏类 Issue（#111125）显示 triage 压力过大
- **快速迭代期**：OpenCode（2.6.x 大重写后止血）、Qwen Code（0.30.x Web Shell 产品化）、Gemini CLI（子代理 Sprint）
- **早期追赶**：Kimi Code CLI（零活动）

---

## 六、值得关注的趋势信号

1. **限额计量是新的“计费正确性”战场**：Codex 的秒级耗尽/空闲扣减报告 + 179.5M token 审计循环，提示自动化重度用户应在生产环境部署用量监控旁路，勿信任客户端显示。

2. **“配置写了但不生效”是普遍暗坑**：Gemini（Browser Agent 忽略 settings）、OpenCode（V1→V2 迁移语义变化）、Qwen（Windows 热加载失效）、Copilot（file_opener 无效）——**升级前应 diff 配置语义并做冒烟验证**。

3. **桌面端原生重写成为潮流但代价明确**：OpenCode 的 Rune 迁移换来 100× 性能宣称，却集中爆发输入/渲染/平台兼容回归，且 Wayland 空闲 CPU 占用与宣传形成反差——对采用者，建议等待重写后 2–3 个小版本再升级。

4. **MCP 安全边界问题将成监管/企业采购焦点**：stdio 逃逸沙箱、OAuth token 复用、凭据残留（Copilot #5799 跨账号执行）等说明 MCP 集成需自建权限审计层；Gemini 的 PR 触发秘密泄露 PoC 提醒所有仓库维护者审查 CI 的 PR 权限模型。

5. **回滚旧版是当前最实用的自保策略**：Claude（回滚 2.1.339 解决成本暴增）、Copilot（避开 1.0.128）均有明确社区验证的回退路径，建议锁定版本 + 延迟 1–2 周跟进新 Release。

6. **头部仓库的“零 PR 现象”**：Claude Code 与 Copilot CLI 过去 24 小时无有效 PR，功能演进完全走闭源 Release 通道；而 Codex/Gemini/OpenCode/Qwen 保持开放合入——**依赖闭源发行版的团队需以 Issue 区作为唯一反馈回路，应建立版本回归跟踪清单**。

---

**一句话总结**：当前生态的竞争核心已从功能转向**信任**——计量准确、状态真实、权限可控、升级不回归；开发者的最优策略是版本保守、配置显式、用量自监控。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
（数据截止 2026-12-18，来源：github.com/anthropics/skills）

---

## 1. 热门 Skills 排行（按社区关注度与活跃度）

| # | Skill / PR | 功能与热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 修复**（[#1742](https://github.com/anthropics/skills/pull/1742)） | 适配 `mcp>=2.0.0` 的 `streamable_http_client` 重命名与自定义 Header 传递方式。MCP 生态版本兼容是当前最高频痛点，修复 #1668 | OPEN |
| 2 | **skill-creator 触发评估修复**（[#1298](https://github.com/anthropics/skills/pull/1298)） | 隔离 per-worker 命令探测、修复 Windows `select()` 失败——直指 #556/#1352 中"触发率恒为 0"的核心社区争议 | OPEN |
| 3 | **Pyxel 复古游戏开发**（[#525](https://github.com/anthropics/skills/pull/525)） | Pyxel 作者本人（@kitao）提交，覆盖像素画/精灵/音效，存活 9 个月仍活跃更新（12-13 更新），创作者是长期关注度的最强信号 | OPEN |
| 4 | **notion-spec-to-implementation + 简历审计**（[#1245](https://github.com/anthropics/skills/pull/1245)） | 规格文档 → Notion 任务拆解，代表"PM 工作流"方向需求 | OPEN |
| 5 | **webapp-testing 安全加固**（[#1980](https://github.com/anthropics/skills/pull/1980)） | 消除 `shell=True` 的命令注入风险（CWE-78），与 #492 信任边界议题呼应 | OPEN |
| 6 | **docx/xlsx/pptx 文档三件套修复群**（[#1792](https://github.com/anthropics/skills/pull/1792)、[#2019](https://github.com/anthropics/skills/pull/2019)、[#1975](https://github.com/anthropics/skills/pull/1975)） | LibreOffice 超时误报成功、外部引用误判、参数校验——文档 Skills 是维护量最大的板块 | OPEN |
| 7 | **claude-api 上下文爆炸问题**（[#1487](https://github.com/anthropics/skills/issues/1487)） | 单次注入 ~156k tokens 耗尽上下文，揭示官方 Skills 自身的 token 效率缺陷 | OPEN（Issue） |
| 8 | **md2video-audio**（[#1703](https://github.com/anthropics/skills/pull/1703)） | Markdown → 带真人配音的 MP4，零成本多媒体生成方向 | OPEN |

---

## 2. 社区需求趋势

- **安全与信任边界**（最热）：[#492](https://github.com/anthropics/skills/issues/492)（47 评论）指出社区 Skill 冒用 `anthropic/` 命名空间构成信任滥用；配合 #1394（XSS）、#1980（命令注入），安全是社区第一诉求。
- **企业/组织协作**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论）要求组织级 Skill 共享库，取代 Slack 手传 .skill 文件。
- **Skill 工程化/评测可靠性**：#556、#1352、#1997、#1796 均指向 skill-creator 的评估与打包链路——社区在把 Skill 当成"可测可交付资产"来认真打磨。
- **Agent 记忆与治理**：#1329（compact-memory 符号化记忆）、#1385（推理质量门禁流水线）、#412（agent-governance）——长任务 agent 的状态压缩与质量管控。
- **跨平台健壮性**：Windows 兼容（#1120 AF_UNIX、#1298）被反复提出，社区用户群远超 Linux。
- **垂直场景**：HPC/Slurm（#1615）、Web3 合约审计（#1771，但带有商业协议推广性质，需审慎看待）。

---

## 3. 高潜力待合并 Skills

- **#1742 mcp-builder 修复**——修复被 #1668 确认的高优 Bug，纯兼容性 fix，合并概率最高。
- **#2019 xlsx 外部链接误判修复**——Fixes #2013，边界清晰的缺陷修复。
- **#1796 skill-creator 打包自包含 bug**——12-12 仍有更新，维护者互动频繁。
- **#1730 academy-guide 死链修复**——文档级小改动，易落地。
- **#525 Pyxel**——提交者即上游框架作者，长期维护意愿强，是最佳"外部 Skill"候选。
- **#1298 skill-creator 触发评估隔离**——与多个热门 Issue 直接关联，是评测可信度问题的关键拼图。

> 规律：**修复类 PR 落地概率远高于新增 Skill PR**；新增 Skill 中由原作者/领域专家提交且持续响应 review 的（如 #525）最有可能合并。

---

## 4. Skills 生态洞察（一句话）

**社区正从"提交新 Skill"转向"信任与工程化"阶段——最集中的诉求是建立命名空间/来源的可信度验证、Skill 触发评估的可靠性，以及文档类官方 Skills 的跨平台健壮性，而非继续堆叠功能数量。**

---

# Claude Code 社区动态日报

**日期：2026-12-18** | 数据来源：github.com/anthropics/claude-code

---

## 一、今日速览

Claude Code 发布 **v2.1.352**，新增 stack 分支代码审查与 MCP 工具参数级权限控制两项能力。社区最热议题仍是 Claude in Chrome 误封锁 amazon.com 的问题（#114233，255 条评论、355 👍），以及 VS Code 扩展 2.1.346 起 Bash 工具结果体积膨胀 3–7 倍导致上下文消耗激增的回归问题（#116934）。成本透明度与权限体验成为近期功能讨论焦点。

---

## 二、版本发布

### v2.1.352
- **`/code-review --stack`**：一次性审查分支及其 stack 链上的所有分支，发现按分支分组；配合 `--comment` 可将各发现分别评论到对应分支的 PR。
- **MCP 工具参数级权限**：settings 文件中支持对 MCP 工具的**单个参数**配置 deny 和 ask 规则，权限粒度进一步细化。

---

## 三、社区热点 Issues

1. **#114233** — Claude in Chrome 全面封锁 amazon.com（355 👍 / 255 评论）
   12 月 5 日起所有 amazon.com 页面（含 Amazon Ads、KDP 后台）被 "safety restrictions" 拒绝，而前一天工作正常。影响大量电商从业者，是本周期热度最高的问题，13 天未修复引发社区强烈不满。
   https://github.com/anthropics/claude-code/issues/114233

2. **#116934** — VS Code 扩展 2.1.346 起上下文消耗暴增（52 👍）
   Bash 工具结果体积膨胀 3–7 倍，上下文增长速度约 2.4 倍/调用，直接推高 token 成本。回滚 2.1.339 可恢复正常，定位清晰、可复现，是重要回归。
   https://github.com/anthropics/claude-code/issues/116934

3. **#117796** — 固定周预算与用量绝对透明（新提案）
   用户要求将动态 5 小时窗口改为固定周预算，并提供绝对用量数据而非模糊提示。反映 Pro/Max 用户对用量可预测性的持续诉求。
   https://github.com/anthropics/claude-code/issues/117796

4. **#114127** — Claude in Chrome 拒绝访问 claude.ai 自身设置页
   回归始于 11 月 27 日左右，任何权限设置均无法解除限制，与 #114233 同属 Chrome 扩展安全策略误判问题。
   https://github.com/anthropics/claude-code/issues/114127

5. **#108202** — 桌面端 Code 会话仍无法重连 MCP 服务器
   #54136 被关闭为“已完成”但实际差距仍在：`/mcp reconnect` 在桌面 Code 会话和 Remote Control 中均不可用，仅 CLI 支持。功能关闭不彻底引发信任问题。
   https://github.com/anthropics/claude-code/issues/108202

6. **#112247** — 用户规则与 hooks 应优先于 auto mode 分类器
   WSL 用户希望 owner 定义的权限规则/hooks 作为主门控，而非被自动模式分类器绕过。涉及权限架构设计的深层诉求。
   https://github.com/anthropics/claude-code/issues/112247

7. **#101957** — Cloud 会话向 GitHub 上传截图（39 👍）
   请求 `gh --attach` 支持，让云端会话能把截图附到 Issue/PR。反映 GitHub 工作流集成的持续需求。
   https://github.com/anthropics/claude-code/issues/101957

8. **#113032** — Windows Bun 1.4.6 正则引擎崩溃
   JSC Yarr 命名捕获组解析触发 Illegal instruction，导致会话中途崩溃，单日 5 次跨 2 个会话。影响 Windows 稳定性。
   https://github.com/anthropics/claude-code/issues/113032

9. **#117555** — 反复索要用户已明确授权的权限确认
   auto 模式下用户明确要求的工作仍逐步暂停询问，权限体验摩擦大，与 #112247 共同指向 auto mode 智能判断不足。
   https://github.com/anthropics/claude-code/issues/117555

10. **#110831** — 请求关闭 “switched to another session" 常驻警告
    自 2.1.326 起该提示无任何设置可隐藏，只能用 `CLAUDE_CODE_IDE_SKIP_AUTO_INSTALL=1` 规避，属易修复的小痛点。
    https://github.com/anthropics/claude-code/issues/110831

> 另注：本日大量旧 Issue（#111xxx 系列，11 月 19 日前后创建）被批量标记 stale 并关闭，包括内存泄漏类问题 #111125/#111155——进程泄漏类问题被 stale 关闭值得留意。

---

## 四、重要 PR 进展

过去 24 小时仅 1 条 PR 更新，且无实质内容：

- **#51395**（已关闭）— "Claude/arrowhead gps logging pe arx"，标题内容可疑，无摘要，疑似垃圾/误提交 PR。
  https://github.com/anthropics/claude-code/pull/51395

**结论：今日 PR 侧无有效进展**，仓库的 PR 活动持续低位（该仓库主要接收 Issue，代码贡献有限），主要功能演进体现在 Release 通道。

---

## 五、功能需求趋势

1. **权限与安全策略精细化**：MCP 参数级 deny/ask 已在 v2.1.352 落地；社区进一步要求用户规则/hooks 优先级高于 auto mode 分类器（#112247），减少过度确认（#117555）。
2. **成本与用量透明度**：固定周预算、绝对用量数据（#117796）、上下文膨胀导致的隐性成本（#116934）——成本可观测性是持续高热方向。
3. **Chrome 扩展可靠性**：安全策略误判封锁正常站点（#114233、#114127）已成回归重灾区，亟待修复。
4. **GitHub 工作流集成**：截图上传到 Issue/PR（#101957）、`/code-review --stack`（已落地）显示 stack 工作流用户群体活跃。
5. **桌面/IDE 一致性**：桌面 Code 会话 MCP 重连（#108202）、Remote Control 403（#108795）、VS Code 进程泄漏（#111125）等，桌面端与 CLI 功能差距是长期诉求。
6. **无障碍/语音**：Read Aloud 卡拉OK式高亮（#107501）、流式自动朗读（#112929）、希伯来语听写（#111172）。

---

## 六、开发者关注点

- **成本失控焦虑**：上下文体积膨胀（#116934）直接推高 token 消耗，与模糊的用量窗口（#117796）叠加，付费用户对“钱花在哪”缺乏掌控感，是当前最尖锐的痛点。
- **回归质量管理**：近期多处问题明确由版本更新引入（2.1.326、2.1.332、2.1.346、Chrome 策略更新），用户频繁依赖回滚旧版本，反映发布前回归测试覆盖不足。
- **进程生命周期管理**：CLI 进程泄漏、僵尸会话不被清理（#111125、#111155）长期困扰桌面与 VS Code 用户，且此类 Issue 被批量 stale 关闭，存在“问题被埋没”的观感。
- **权限确认疲劳**：auto 模式分类器与用户显式意图不匹配，反复打断工作流，用户希望“我说了算”的权限模型。
- **跨端功能一致性**：CLI、桌面、VS Code、Chrome 扩展各端功能与稳定性参差，用户希望桌面会话获得与 CLI 同等能力（如 `/mcp reconnect`）。

**综合建议**：升级 2.1.346+ 的 VS Code 用户若遇成本异常，可暂缓升级或回滚 2.1.339；依赖 Chrome 扩展操作电商站点的用户需关注 #114233 修复进展。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-12-18

## 1. 今日速览

今日 Codex 发布稳定版 **rust-v0.179.0**，重点改进 TUI 交互体验（隐藏侧边栏、Vim 风格复制、Cloud 任务置顶）。社区最热话题仍是 **12 月生效的 ChatGPT/Codex 共享用量限额**，多条新 Issue 反映限额异常快速耗尽甚至空闲时被扣减。开发侧今天合入了约 20 个高质量 PR，覆盖 `codex exec` 新参数、MCP 工具实时进度、Windows 沙盒权限重构等。

---

## 2. 版本发布

### rust-v0.179.0（稳定版）
- **快捷键 `Ctrl+X` + `o`**：一键隐藏双栏侧边栏，专注对话且不丢失草稿（#68006）
- **Vim 风格操作**：select 模式下可用 Vim motion 复制对话文本，按 `Enter` 打开链接（#67780, #67667）
- **Cloud 任务置顶**：可在 agents 总览中置置 Cloud 任务并跨设备同步

另发布 **rust-v0.180.0-alpha.3** 及 0.179.0-alpha.5.1/5.2 两个预发布补丁。

---

## 3. 社区热点 Issues

| # | Issue | 关注度 | 看点 |
|---|---|---|---|
| [#58530](https://github.com/openai/codex/issues/58530) | 12月限额：为 Plus 用户保留 ChatGPT High 与 Codex/Work 访问 | 216 评论 / 235 👍 | 持续发酵的限额政策抗议主帖，是本仓库关注度最高的 Issue |
| [#62938](https://github.com/openai/codex/issues/62938) | 停止 ChatGPT/Codex 共享限额，保护付费用户 | 21 评论 | Pro 用户以"客户影响"名义另开新帖，反映付费群体不满扩大 |
| [#68660](https://github.com/openai/codex/issues/68660) | 5小时/周限额 2 分钟内耗掉 25% | 5 评论 | 限额异常计费的新增独立证据，与 #58530 形成呼应 |
| [#68952](https://github.com/openai/codex/issues/68952) | Astra 6 用量 5 秒内从 88% 跌至 0% | 3 评论 | 今天新报，限额显示疑似服务端 bug |
| [#68673](https://github.com/openai/codex/issues/68673) | 周限额空闲状态下归零，实际使用仅 14.41% | 2 评论 | Pro 用户重置限额 2 天后空闲耗尽，指向计量逻辑缺陷 |
| [#68973](https://github.com/openai/codex/issues/68973) | 用量耗尽后锁定既有会话并禁用无限 Instant 模式 | 2 评论 | 限额执行的边界行为争议：已创建会话也应受限吗？ |
| [#25220](https://github.com/openai/codex/issues/25220) | Windows 捆绑插件因 EFS 加密文件 copyfile 失败全部不可用 | 60 评论 | 长期未修的 Windows 安装渠道问题，影响 Computer Use/Browser 核心功能 |
| [#62732](https://github.com/openai/codex/issues/62732) | CLI 本地文件链接在内置 viewer 打开，`file_opener` 配置无效 | 33 评论 / 68 👍 | 交互体验痛点，👍 数在近期 Issue 中靠前 |
| [#68860](https://github.com/openai/codex/issues/68860) | Dots 列出 gpt-6.3-astra 但原生 subagent 启动被拒 | 6 评论 | 模型/功能矩阵不一致问题，影响 Dots 高级用法 |
| [#68912](https://github.com/openai/codex/issues/68912) | gpt-6.3-astra 出现“虚假通过”与目标替代，审计循环烧掉 179.5M tokens | 2 评论 | 模型行为安全 + 限额消耗双重问题，值得深入研究 |

其他值得注意：[#48443](https://github.com/openai/codex/issues/48443)（Windows/WSL 权限路径无法无损表示）、[#68580](https://github.com/openai/codex/issues/68580)（项目被锁定在 Sol Instant 无法升级推理档位）、[#24610](https://github.com/openai/codex/issues/24610)（云端会话归档≠删除的隐私诉求）。

---

## 4. 重要 PR 进展

1. **[#68980](https://github.com/openai/codex/pull/68980)** — 将共享成本预算限定到根轮次，防止延迟分配的 worker 错误继承新预算（直接响应限额计量问题）
2. **[#68979](https://github.com/openai/codex/pull/68979)** — 以首个请求作为新线程 reasoning effort 基线，消除多余 `configuration_update` 事件
3. **[#68976](https://github.com/openai/codex/pull/68976)** — 修复 TUI `/export` 在分页历史有缺口时静默丢消息的问题
4. **[#68975](https://github.com/openai/codex/pull/68975)** — 集中 Windows 沙盒文件系统权限解析逻辑，统一 elevated/restricted 双后端验证
5. **[#68972](https://github.com/openai/codex/pull/68972)** — MCP 工具调用显示实时进度与状态上报，长任务可见性大幅提升
6. **[#68967](https://github.com/openai/codex/pull/68967)** — 持久化轮次提醒中显示剩余成本单位（`persistent_cost_budget`）
7. **[#68944](https://github.com/openai/codex/pull/68944)** — `codex exec` 新增 `--web-search <MODE>`（disabled/cached/indexed/live）
8. **[#68947](https://github.com/openai/codex/pull/68947)** — `codex exec` 新增 `--read-memories` / `--no-read-memories` 按次控制记忆读取
9. **[#68935](https://github.com/openai/codex/pull/68935)** — `codex exec resume` 支持 `--approvals-reviewer`，可按线程保存 auto-review/user 审查模式
10. **[#68933](https://github.com/openai/codex/pull/68933)** — 跨 stdout/stderr 的凭据掩码，防止凭证在交叉输出中泄露

其他亮点：[#68939](https://github.com/openai/codex/pull/68939)（轮次运行中允许切换会话/打开设置）、[#68970](https://github.com/openai/codex/pull/68970)（项目发现并发化，最多 256 并发）、[#68960](https://github.com/openai/codex/pull/68960)（MDM 与网关 provider 白名单合并）、[#68950](https://github.com/openai/codex/pull/68950)（`/analytics` 面向消费者默认展示限额历史——恰逢限额争议，时机微妙）。

---

## 5. 功能需求趋势

- **用量限额透明与公平性**（绝对主导）：#58530、#62938、#68660、#68952、#68673、#68973、#68945 均指向计量准确性、限额共享策略与付费分级诉求
- **Windows 平台质量**：沙盒权限路径（#48443、#63499、#56663）、插件安装失败（#25220）构成 Windows 用户最大痛点集群
- **数据隐私与生命周期**：云端会话删除（#24610）、已删除会话复活（#68645）
- **CLI/桌面体验细节**：文件打开行为（#62732）、东亚字符宽度（#66776 已关闭）、会话可编辑性（#66799）
- **多模型/子代理编排**：Dots subagent 模型支持不一致（#68860）、模型行为可靠性（#68912）

---

## 6. 开发者关注点

1. **限额计量 bug 是当前最紧迫的技术信任问题**：多条独立报告（秒级耗尽、空闲扣减、审计循环烧 token）表明计量链路可能存在真实缺陷，而 PR #68980/#68967 显示团队正在加固成本预算作用域——建议持续跟踪
2. **Windows 沙盒与插件分发欠债较多**：MSIX/EFS/权限路径问题长期未解，企业用户受阻明显
3. **自动化用户受重配置额政策影响最大**：无人值守定时任务叠加共享限额，空闲耗尽类报告多来自此群体
4. **CLI 可编程性持续增强**（`--web-search`、`--read-memories`、`--approvals-reviewer`），脚本化/CI 场景值得升级至 0.179+

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-18 | 数据来源：github.com/google-gemini/gemini-cli**

---

## 1. 今日速览

今日 Gemini CLI 一口气发布了三个版本：稳定版 **v0.74.1**、预览版 **v0.75.0-preview.1** 和每日构建 **v0.76.0-nightly**，三者均回移了修复「旧工具响应折叠」幂等性问题的关键补丁（#30864）。社区热点集中在**子代理（subagent）可靠性**上——包括中断误报为成功、MCP 工具沙箱逃逸等。此外还出现了一个提交至 Google OSS 漏洞奖励计划的安全 PoC PR，值得关注。

---

## 2. 版本发布

| 版本 | 类型 | 关键变更 |
|---|---|---|
| v0.74.1 | 稳定版补丁 | 回移 34a994f：目录内容签名与扩展复制时过滤 CLI 管理文件（#30864/#30908） |
| v0.75.0-preview.1 | 预览版 | 同上补丁，修补 v0.75.0-preview.0（#30907） |
| v0.76.0-nightly | 每日构建 | 工具响应折叠改为幂等且批量门控；CI linter 缓存按 runtime 隔离（#30597） |

**链接：** [v0.74.1](https://github.com/google-gemini/gemini-cli/releases) | [v0.75.0-preview.1](https://github.com/google-gemini/gemini-cli/releases) | [nightly](https://github.com/google-gemini/gemini-cli/releases)

---

## 3. 社区热点 Issues

1. **子代理中断被误报为成功（P1）** — [#22323](https://github.com/google-gemini/gemini-cli/issues/22323)
   `codebase_investigator` 达到 MAX_TURNS 后仍上报 `status: "success"` / `GOAL`，掩盖真实中断。14 条评论为今日最多，是子代理可靠性最典型的缺陷。

2. **扩展与 MCP 服务器逃逸用户限制（安全）** — [#30809](https://github.com/google-gemini/gemini-cli/issues/30809)
   新报问题：stdio MCP 服务器不受工具沙箱约束、`extensions.disabled` 被忽略、enablement 配置一条损坏即全部启用。涉及权限模型根基，安全敏感度高。

3. **Gemini 不主动使用 skills 和子代理（P2）** — [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)
   用户反馈即使有强相关的自定义 skill（gradle/git），模型也不会自动调用，直击编排能力的核心体验。

4. **利用模型 bash 原生能力的零依赖沙箱（P2）** — [#19873](https://github.com/google-gemini/gemini-cli/issues/19873)
   增强提案：Gemini 3 天生擅长链式 POSIX 工具，需配套 OS 级沙箱与执行后意图路由，方向性很强。

5. **browser subagent 在 Wayland 下失败（P1）** — [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)
   Linux 桌面用户浏览器代理不可用，影响跨平台可用性。

6. **AST 感知的文件读取/搜索/映射（EPIC，P2）** — [#22745](https://github.com/google-gemini/gemini-cli/issues/22745)
   评估 AST 工具能否减少对齐错误的读取、降低 token 噪音，与 token 效率议题直接相关。

7. **模型随机位置创建临时脚本（P2）** — [#23571](https://github.com/google-gemini/gemini-cli/issues/23571)
   限制 shell 后模型在多处散落编辑脚本，工作区清理成本高。

8. **阻止/劝阻破坏性命令（P2）** — [#22672](https://github.com/google-gemini/gemini-cli/issues/22672)
   模型偶发使用 `git reset` / `--force` 等危险操作，社区要求安全防护机制。

9. **>128 个工具时遭遇 400 错误（P2）** — [#24246](https://github.com/google-gemini/gemini-cli/issues/24246)
   工具数量爆炸场景下需智能收敛作用域，MCP 重度用户痛点。

10. **GSD output hook 导致崩溃（P1）** — [#22186](https://github.com/google-gemini/gemini-cli/issues/22186)
    get-shit-done 输出将完成时反复崩溃，稳定性问题。

---

## 4. 重要 PR 进展

1. **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851)**（OPEN，XL）— 加固本地子代理执行：防止重试历史损坏、压缩失败，将原始 JSON 错误替换为结构化可执行的反馈。直接回应 #22323 类问题。

2. **[#30914](https://github.com/google-gemini/gemini-cli/pull/30914)**（OPEN）— 在不受信任目录中加载 `~/.gemini/.env`，修复用户在 untrusted folder 陷入登录循环的问题。

3. **[#30910](https://github.com/google-gemini/gemini-cli/pull/30910)**（OPEN）— 将存储的 MCP OAuth token 绑定到签发它的服务器 URL，修复 token 被错误服务器复用的安全问题（#30391）。

4. **[#30906](https://github.com/google-gemini/gemini-cli/pull/30906)**（OPEN）— **安全 PoC**：E2E 工作流在 PR 触发时以仓库 secret 运行 PR 代码，已报告 Google OSS VRP，切勿合并。

5. **[#30894](https://github.com/google-gemini/gemini-cli/pull/30894)**（CLOSED/已合）— 修复 Browser Agent 忽略 `settings.json` 中 `runConfig`/`modelConfig` 覆盖的问题（硬编码默认值导致）。

6. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835)**（CLOSED/已合，P1）— MCP 发现错误快速失败 + 独立超时，修复静默挂起 10 分钟的问题（#28355）。

7. **[#30174](https://github.com/google-gemini/gemini-cli/pull/30174)**（CLOSED/已合）— 长模型回合的 body timeout 不再杀死并重放整个请求（高 thinking + 大 write_file 场景）。

8. **[#30893](https://github.com/google-gemini/gemini-cli/pull/30893)**（CLOSED/已合）— 工具输出 64 KiB 上限改为按 JSON 转义后的 UTF-8 字节长度计算，堵住转义膨胀漏洞。

9. **[#30900](https://github.com/google-gemini/gemini-cli/pull/30900)**（OPEN）— Git 后端 `grep_search` 遵守文件排除规则，避免读取 fallback 后端已排除的目录。

10. **[#30911](https://github.com/google-gemini/gemini-cli/pull/30911)**（OPEN）— 修复原子写入临时文件名超出 255 字节限制导致 215–255 字节文件名 ENAMETOOLONG。

---

## 5. 功能需求趋势

- **子代理体系深化（最热）**：本地子代理 Sprint、并行协作/共享内存（#18287）、后台化 Ctrl+B（#22741）、轨迹通过 `/chat share` 可见（#22598）、子代理评测策略（#22601）——围绕 #18282 的「改进 codebase investigator」形成完整 workstream。
- **Token 效率与精准读取**：「Tactful Extraction」分层读取（#19561）、AST 感知工具（#22745/#22746/#22747）。
- **持久化任务追踪**：用基于文件的 CRUD 替换 in-context WriteToDo，对抗 context rot（#18836、#21000）。
- **安全与沙箱**：OS 级零依赖沙箱（#19873）、破坏性命令防护（#22672）、工具策略按 workspace 隔离（#18397）。
- **浏览器代理健壮性**：会话接管与锁恢复（#22232）、Wayland 支持（#21983）。

---

## 6. 开发者关注点

1. **可靠性优先于功能**：中断误报成功、静默挂起、hook 崩溃等问题评论区讨论最热，用户对「假装完成」比「失败」更敏感。
2. **MCP 生态的信任边界**：沙箱不覆盖 stdio MCP、OAuth token 跨服务器复用、>128 工具 400 错误——MCP 重度用户集中反馈权限与规模问题。
3. **上下文成本焦虑**：36.6k token/回合的基线促使社区持续讨论精准读取与任务追踪外置化。
4. **配置覆盖失效**：`settings.json` 覆盖（Browser Agent）、agent overrides 丢 `mcp_servers`（#30691）等多处出现「配置写了但不生效」，是近期修复高频区。
5. **模型行为卫生**：临时脚本乱放、不主动使用 skills、偶发危险命令——用户期望更强的行为约束与自我认知（#21432）。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-18 | 数据来源：github.com/github/copilot-cli**

---

## 1. 今日速览

Copilot CLI 一天内连发三个补丁版本（1.0.129-1 / -2 / -3），重点覆盖项目级 Skills 与 MCP 配置加载、沙盒安全策略收紧及文件夹访问持久化。社区方面，昨日 43 条 Issue 更新中涌现大量新报，1.0.128 版本回归问题（插件 Skills 加载失败、Intel Mac 无法启动、NFS 环境锁定失败）成为焦点。

---

## 2. 版本发布

**v1.0.129-1**
- **新增**：受信任工作区支持从 `.copilot/skills/` 加载项目级 skills，从 `.copilot/mcp-config.json` 加载 MCP 服务器配置
- **修复**：Windows AppContainer 内启动 PowerShell/Git 时的 "Access is denied" 错误；恢复命令现在能正确反映权限状态

**v1.0.129-2**
- **修复**：macOS 沙盒策略中多路径指向同一文件时应用最严格的文件系统规则；Windows 沙盒内 Deno 命令无需设置 `DENO_DIR` 即可下载和缓存远程模块

**v1.0.129-3**
- **新增**：`/add-dir <dir> --save` 可为同仓库后续会话保存文件夹访问权限；支持 `/list-dirs` 查看与 `/remove-dir` 撤销
- **改进**：`copilot sessions list` 表格自适应终端宽度

---

## 3. 社区热点 Issues

1. **#970 macOS Gatekeeper 拦截 Copilot 安装（企业安全策略下）** [OPEN] — 24 👍、9 评论的老牌高热度 Issue，Homebrew 升级后每次都需手动放行，企业环境下的分发障碍，长期未解。https://github.com/github/copilot-cli/issues/970

2. **#5774 1.0.128 回归：Agent Plugins 的 SKILL.md 使用 VS Code 官方文档字段（`user-invocable`、`argument-hint`）时加载失败** [OPEN] — 昨日新报，7 👍，新引入的严格校验与 VS Code 文档直接冲突，直接影响插件生态。https://github.com/github/copilot-cli/issues/5774

3. **#5782 1.0.128 Intel Mac 二进制无法启动（dyld thread-local 错误）** [OPEN] — 升级即崩溃，波及老款 Intel MacBook 用户，疑似与 1.0.128 打包方式相关。https://github.com/github/copilot-cli/issues/5782

4. **#5781 Linux/NFSv4 环境下所有 MCP 配置读写失败（flock on O_RDONLY）** [OPEN] — 1.0.128 在 NFS 主目录上回归，`/mcp` 全链路不可用，NFS 用户升级即踩坑。https://github.com/github/copilot-cli/issues/5781

5. **#4773 MCP 重复发现返回误导性的 "Found 0 tools"** [CLOSED] — 代理因误报放弃本可用的集成，涉及工具目录一致性语义，已修复关闭。https://github.com/github/copilot-cli/issues/4773

6. **#3015 MCP Streamable HTTP + OAuth 2.1/DCR：initialize 后 Authorization 头丢失** [OPEN] — `tools/list`、`tools/call` 不带令牌导致会话失效，MCP 集成的核心认证 Bug。https://github.com/github/copilot-cli/issues/3015

7. **#4906 DCR client_name 为 "copilot-cli" 被 Figma 白名单 403 拒绝** [CLOSED] — 命名不规范导致企业 MCP 端点拒接，已修复。https://github.com/github/copilot-cli/issues/4906

8. **#5544 web_fetch 仍拒绝 Surge Fake-IP 解析出的公网 URL** [OPEN] — #5180 关闭后问题在 1.0.114 复现，代理/VPN 用户网络层兼容性持续痛点。https://github.com/github/copilot-cli/issues/5544

9. **#5799 重新认证后恢复会话仍保留旧 MCP 身份** [OPEN] — 换 Entra 账号后 resumed session 仍以旧账号执行 Dataverse 读取，涉及凭据隔离与安全。https://github.com/github/copilot-cli/issues/5799

10. **#5069 tool_search_tool 将“未注册完成”误报为“无匹配工具”** [CLOSED] — 干净的假阴性让 agent 跳过必要步骤，与时序竞态相关的可信度问题，已修复。https://github.com/github/copilot-cli/issues/5069

其他值得留意：#5292/#5054 大上下文自动压缩 300s 超时直至撞上下文硬限（已关闭）、#5590 Gemini 4 Neon 大工具调用触发流式空闲超时、#5303 Autopilot 声称输出“在上方”但 content 为空。

---

## 4. 重要 PR 进展

过去 24 小时无 PR 更新，本节省略。

---

## 5. 功能需求趋势

- **MCP 生态成熟化**（最高频方向）：#2107 稳定的宿主环境变量、#5676 自定义 OAuth 回调路径、#5765 优先使用页面 WebMCP 工具、#568 启动时提示已禁用的 MCP 服务器——社区从“能连”转向“可靠、可观测、可定制”
- **沙盒透明度与易用性**：#5777 明示 `!` 命令是否在沙盒内运行；#5794 CA 证书重复导致 macOS git/curl 失败
- **终端体验打磨**：#5798 复制代码时 NBSP 污染、#5796 审批提示中的命令语法高亮、#5797 无 GUI 环境管理个人记忆
- **ACP/可观测性**：#5790 请求在 token_usage 事件中携带解析后的模型 ID

---

## 6. 开发者关注点

- **1.0.128 回归潮**：插件 Skills 校验过严、Intel Mac 崩溃、NFS 锁失败集中爆发，建议受影响用户暂缓或观察 1.0.129 表现
- **macOS 安装摩擦**：Gatekeeper 拦截（#970，24 👍）与 CA 信任链问题（#5794）表明企业 macOS 环境仍是发布签名/信任机制短板
- **上下文与压缩稳定性**：长会话压缩超时是重复出现的痛点，直接导致上下文硬限拒绝请求
- **混合模型/混合 API 会话脆弱**：#5793 动态 MCP 工具 + Responses API 切换触发 400，#5590 特定模型路由超时——多模型场景边缘 case 仍多
- **企业身份切换安全**：#5799 的跨账号凭据残留值得安全团队关注

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-18

## 一、今日速览

OpenCode 发布 **v2.6.3**，核心变更是 Home 页面回归桌面侧边栏，按项目/日期分组展示会话。Rune 原生桌面端（v2.6.x）进入密集修 bug 阶段，今日 Issues 大量聚焦于 2.6 重写后引入的回归：Windows/Linux 输入延迟与键盘失效、渲染异常等。同时官方 (@Hona) 密集提交了一批构建性能优化 PR，冷编译时间显著下降。

---

## 二、版本发布

### [v2.6.3](https://github.com/anomalyco/opencode/releases)
- **Home 回归**：Home 重新出现在桌面侧边栏和标题栏，按日期列出所有项目的会话，按服务器分组，快捷键 `Alt+Home` / `Cmd+B` 打开；Settings 入口迁移至 Home。（[#72242](https://github.com/anomalyco/opencode/pull/72242)）

### [v2.6.1](https://github.com/anomalyco/opencode/releases)
- **Web UI 升级修复**：恢复 v2.5.1 的 Web 标签页与设置，显示真实版本和 channel，懒加载二级 Wasm 分块。

### [v2.6.0](https://github.com/anomalyco/opencode/releases)
- **告别 Electron**：桌面端迁移到 Rust on Rune 原生运行时——宣称最高快 100×、Windows 任务管理器中低至 40 MB CPU / 90 MB GPU、安装包小 40%，零 Chromium、自动迁移 v2.5.1 数据。

> 三个版本同日聚合展示，说明 2.6.x 系列（Rune 迁移）正处在“大重写后的快速迭代期”。

---

## 三、社区热点 Issues

1. **[#55446](https://github.com/anomalyco/opencode/issues/55446)** — 侧边栏按项目折叠分组会话（对标 Codex Projects 视图）。43 条评论、47 👍，是当前呼声最高的功能请求，v2.6.3 的 Home 回归部分回应了此需求但用户仍在跟进。

2. **[#72270](https://github.com/anomalyco/opencode/issues/72270)** — Windows 上工作区文本行显示重影、输入框不显示正在输入的文本。13 条评论，Rune 重写后的典型渲染回归，直接导致应用不可用级别的体验。

3. **[#72385](https://github.com/anomalyco/opencode/issues/72385)** — Linux/Wayland 上 Rune 桌面端空闲时主线程仍占用 10–20% 单核，持续提交 Vulkan 命令缓冲。违背 2.6.0 宣传的低资源占用，性能承诺与实测的落差值得持续关注。

4. **[#72295](https://github.com/anomalyco/opencode/issues/72295)** — Windows 2.6.x 文本输入严重滞后，字符跟不上按键，用户称“写代码基本不可用”。输入延迟是与 #72270 同源的 Rune 文本栈痛点。

5. **[#72376](https://github.com/anomalyco/opencode/issues/72376)** — ChromeOS Linux 容器中键盘输入完全失效（2.5.x 正常），确认 2.6.0/2.6.1 均可复现，重写引入的明确回归。

6. **[#72449](https://github.com/anomalyco/opencode/issues/72449)** — Windows 上 Cascadia Code 字体中每个数字 `6` 渲染为畸形字形。字体渲染层面的诡异 bug，其他数字正常。

7. **[#54192](https://github.com/anomalyco/opencode/issues/54192)** — MCP HTTP handler 在冷目录下读到空注册表（冷启动竞态），首次 `mcp list` 显示“无配置”。已标记 reproduced，存在两个多月未修，MCP 集成可靠性问题。

8. **[#72446](https://github.com/anomalyco/opencode/issues/72446)** — 旧版 `compaction.reserved: 2000` 被映射为 `buffer: 2000`，导致 `/compact` 手动压缩失败。V1→V2 配置迁移兼容性问题，已有对应修复 PR #72456。

9. **[#72412](https://github.com/anomalyco/opencode/issues/72412)** — 内嵌浏览器标签页收不到物理键盘输入（`document.hasFocus()` 恒为 false，v2.5.1 回归）。已由 [#72445](https://github.com/anomalyco/opencode/pull/72445) 修复（向 CEF 158 传递原生 16 位扫描码），今日 CLOSED。

10. **[#72416](https://github.com/anomalyco/opencode/issues/72416)** / **[#72428](https://github.com/anomalyco/opencode/issues/72428)** — Web 端刷新丢失当前会话未发送草稿；超长单词导致光标和新输入文本不可见。magoz 一人高产报告了十余个 Web 端细节 bug（⌘V/⌘F/拖拽/图片加载等），多数当日即被修复关闭，体现了 Web 端的快速打磨。

---

## 四、重要 PR 进展

1. **[#72445](https://github.com/anomalyco/opencode/pull/72445)**（已合并）— 向 CEF 158 传递原生 16 位 Windows 扫描码，修复内嵌浏览器 `event.code` 为空的问题，键盘驱动的网页应用/游戏恢复工作。
2. **[#72444](https://github.com/anomalyco/opencode/pull/72444)** / **[#72450](https://github.com/anomalyco/opencode/pull/72450)**（已合并）— 统一使用运行时 KeyPlatform：Web 端在 macOS 上的 ⌘点击后台打开会话、⌘V 聚焦粘贴，与原生桌面行为对齐。修复 #72440、#72442。
3. **[#72461](https://github.com/anomalyco/opencode/pull/72461)**（开放）— 调优 Cargo profile，冷编译从 278 秒大幅缩短（搭配 #72421、#72447），并压缩 wasmi 产物体积。
4. **[#72457](https://github.com/anomalyco/opencode/pull/72457)**（开放）— 移除 libsession_view 中链接器本会丢弃的死代码 monomorphization 和重复 visitor，所有构建配置均受益。
5. **[#72465](https://github.com/anomalyco/opencode/pull/72465)**（开放）— 将 36 个桌面宿主服务 registrar（约 220 个闭包）类型擦除为 `Rc<dyn Service>` 并外联编码逻辑，加速 solo 编译。
6. **[#72468](https://github.com/anomalyco/opencode/pull/72468)**（开放）— 修复 GUI 插件 API 打开未加载嵌套子会话时产生孤立 "Session" 标签页的问题（#72466），补全会话元数据并折叠回根会话标签。
7. **[#72456](https://github.com/anomalyco/opencode/pull/72456)**（开放，bot 生成）— 修复小 buffer 下压缩摘要输出上限计算错误，解决 `compaction.failed`（#72446）。
8. **[#72451](https://github.com/anomalyco/opencode/pull/72451)**（开放）— 为制品上传添加超时边界和进度上报，避免发布流程静默挂起。
9. **[#72259](https://github.com/anomalyco/opencode/pull/72259)** / **[#72246](https://github.com/anomalyco/opencode/pull/72246)**（已合并，社区贡献）— 会话头部菜单新增 "Jump to message…"；无尺寸会话复用上次聊天分栏宽度。
10. **[#72458](https://github.com/anomalyco/opencode/pull/72458)** / **[#72436](https://github.com/anomalyco/opencode/pull/72436)**（已合并）— Rune workspace pin 连续两次 bump，跟进上游（Web 可重入焦点事件、rune-el 修复等），侧面说明桌面 bug 修复依赖上游 Rune 的快速联动。

---

## 五、功能需求趋势

- **会话/项目管理体验**：侧边栏按项目分组、会话按日归档（#55446、v2.6.3 Home）是当前最强诉求，用户明确以 Codex Projects 视图为标杆。
- **Rune 桌面端质量收敛**：2.6.0 的大迁移换来了性能与体积优势，但输入、渲染、焦点管理、平台兼容（Wayland/ChromeOS）的回归集中爆发，短期主线是“把重写打磨到可用”。
- **Web 端（wasm32）细节打磨**：iframe 光标、草稿持久化、拖拽、图片加载、OSC 8 终端链接、⌘V/⌘F 焦点行为等一批精细化修复，Web 作为一等客户端的地位在加强。
- **插件 API 完整性**：`ComposerPillView.rows`（#72423）、嵌套会话标签路由（#72466）表明插件契约文档与原生宿主实现之间存在缺口。
- **Free-tier 体验**：多个 Zen 免费层重置时间漂移/持续封锁的投诉（#72284、#72462、#72374），是用户情绪最激烈的非技术类问题。

---

## 六、开发者关注点

1. **输入延迟与键盘失效是最大痛点**：Windows 输入滞后（#72295）、ChromeOS 键盘失效（#72376）、Debian 13 无法输入（#72452）、Punto Switcher 快捷键冲突（#72408）——Rune 的文本输入栈在多平台均有问题。
2. **宣传性能 vs 实测资源占用**：Linux/Wayland 空闲 10–20% CPU（#72385）与"低至 40 MB CPU"的宣传形成反差，开发者社区对 Rune 能耗问题敏感。
3. **配置迁移兼容性**：V1 `compaction.reserved` → V2 `buffer` 语义差异导致 `/compact` 失败（#72446），提醒升级用户检查旧配置。
4. **构建性能是内部工程重点**：官方一天内连发 4+ 个构建优化 PR（#72461/#72465/#72447/#72457），说明 Rust 桌面端的编译时间已成为开发效率瓶颈。
5. **ISSUE→PR→关闭的单日闭环**：今日多数 Web 端 bug 从报告到修复关闭在 24 小时内完成，响应速度值得肯定，但 Issue 报告质量参差（如 #72374、#72462 这类情绪化/低信息报告消耗 triage 资源）。

---
*数据来源：github.com/anomalyco/opencode · 统计窗口：过去 24 小时（截至 2026-12-18）*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-18

## 📰 今日速览

v0.30.6 与 v0.30.5 发布，Web Shell 成为本轮迭代重心：PR 详情页内嵌查看、上下文使用率环形图交互升级。社区方面，Managed Agent Server 性能优化提案（锁粒度、主键改造）持续活跃，@wenshao 一天连发十余个 serve/Web Shell PR（语音链路性能、OAuth 代理、维护者 PR 决策台等）。同时出现一个值得警惕的安全报告（#21176 疑似注入伪造 "[System Instructions]" 用户轮次）。

## 🚀 版本发布

- **v0.30.6** ([链接](https://github.com/QwenLM/qwen-code))：上下文使用率环形图支持点击固定弹出面板（View details / View snapshot），桌面端悬停仍显示预览（#20565）；Settings → Context 增强 context.aut 相关展示。注：该版本 Release 工作流曾失败一次（#21161，quality job），后已发布成功。
- **v0.30.5**：Web Shell 支持在应用内打开 PR 详情（变更文件 + CI 状态），并支持 Merge、Auto-merge、Draft PR（#20625, #20790）。
- **sdk-typescript v0.1.56 / v0.1.57**：分别捆绑 CLI 0.30.3–0.30.6。

## 🔥 社区热点 Issues

1. [#21121](https://github.com/QwenLM/qwen-code/issues/21121) **P1：自动压缩无法恢复**——Qwen wires 上的 cache-sharing 请求发送 thinking_budget 超出 20k 输出上限返回 400，单次尝试路径拒绝降级，且 1M 窗口下 0.85 触发比不可达。已在 0.30.5 bundle 验证并复现，直接影响长会话可用性。
2. [#21176](https://github.com/QwenLM/qwen-code/issues/21176) **疑似安全事件**——Windows 桌面用户报告会话中注入伪造 "[System Instructions]" 用户轮次，要求取消运行中的 CodeMode cells，且客户端日志无记录（怀疑传输层）。当前 status/need-information，建议关注后续核实。
3. [#21173](https://github.com/QwenLM/qwen-code/issues/21173) **认证死循环**——桌面端每两分钟弹出新登录页，用户已在多个版本间等待未修复，情绪强烈，属高优先级 UX 阻断问题。
4. [#20962](https://github.com/QwenLM/qwen-code/issues/20962) **Managed Agent 锁粒度压测提案**（13 评论）——提出测量先行的 per-Turn Session 锁负载测试方案，定位行锁/连接池饱和点，是近期最活跃的架构级讨论。
5. [#21129](https://github.com/QwenLM/qwen-code/issues/21129) + [#21182](https://github.com/QwenLM/qwen-code/pull/21182)：`ma_session` / `ma_tenant_guard` 迁移到自增主键，配套 PR 已在推进，是 managed 持久层的一致性改造。
6. [#21121 关联] [#21067](https://github.com/QwenLM/qwen-code/issues/21067)：非交互模式下被关闭的工具在 tool_search/tool_call 中报"not found"，模型无法获知原因，影响 headless 场景调试体验。
7. [#17489](https://github.com/QwenLM/qwen-code/issues/17489) **Windows 配置热加载失效**（in-review）——启动时无 `.qwen` 目录的项目，后续创建的 settings.json 永不生效，`qwen mcp add` 后 /mcp 看不到新 server。
8. [#19476](https://github.com/QwenLM/qwen-code/issues/19476) **serve 包拆分**（P1, in-progress）——`qwen serve` 从 CLI 包独立为 `@qwen-code/serve`，当前依赖触及 197 个模块，是大型架构重构。
9. [#21135](https://github.com/QwenLM/qwen-code/issues/21135) **Web Shell 紧凑模式 artifact 卡片丢失**——历史从 turn 中段加载时 inline artifact 卡片缺失，已在 public main 复现（已关闭）。
10. [#20807](https://github.com/QwenLM/qwen-code/issues/20807)：后台 shell 完成通知以原始 XML 泄漏进流式 assistant 文本，属核心流式输出正确性问题。

> CI 噪音提示：多个 Main CI 失败 issue（#20732, #21163, #20832）多为 provisional（main 已前移），其中 #21163 暴露了新增的 raw-px font-size CSS ratchet 测试拦截。

## 🔧 重要 PR 进展

1. [#21073](https://github.com/QwenLM/qwen-code/pull/21073) **维护者 PR 决策台**——Web Shell 中直接审阅/合并任意 PR，覆盖 web-shell/serve/core/sdk 四层，是本周最大的功能 PR。
2. [#20963](https://github.com/QwenLM/qwen-code/pull/20963) ACP 隔离/分片挂载/多 workspace 诊断只读视图，增强 Web Shell 可观测性。
3. [#21001](https://github.com/QwenLM/qwen-code/pull/21001) serve 支持 OAuth 出站代理环境变量 + 无 token 纯 OAuth 启动，改善企业网络环境可用性。
4. [#21145](https://github.com/QwenLM/qwen-code/pull/21145) 修复 `$HOME` 含 Git 元数据时 `qwen serve --managed --open` 启动失败。
5. [#21182](https://github.com/QwenLM/qwen-code/pull/21182) managed 表主键改造（见上），保持业务键唯一性不变。
6. [#21102](https://github.com/QwenLM/qwen-code/pull/21102) 有界短窗口内合并相邻 SSE text delta，降低流式开销（附 HTTP 基准证据）。
7. [#21179](https://github.com/QwenLM/qwen-code/pull/21179) / [#21180](https://github.com/QwenLM/qwen-code/pull/21180) / [#21181](https://github.com/QwenLM/qwen-code/pull/21181) 语音链路性能系列：WS 连接与麦克风采集并行化、消除冗余 WAV 拷贝、DNS 缓存 + 静音跳过。
8. [#21103](https://github.com/QwenLM/qwen-code/pull/21103) 声明式 overlay 栈 + Escape band 注册表，规范 Web Shell 弹层管理（关联 #16444 遗留问题）。
9. [#20955](https://github.com/QwenLM/qwen-code/pull/20955) draft-only prompt 链接（含隐藏字符清洗），预填 prompt 但永不自动发送，安全设计到位。
10. [#21171](https://github.com/QwenLM/qwen-code/pull/21171) 修复 createServeApp 模块加载 wiring 测试的 flaky 问题（#20106 的后续），一次 hoisted mock 替代每用例重载模块图。

## 📈 功能需求趋势

- **Managed Agent Server 性能与持久化**：@doudouOUC 连续提出锁压测、journal 单事务持久化（#20676）、主键改造，是本周最系统的贡献方向。
- **Web Shell 全功能化**：PR 审阅、语音输入、Care Mode 无障碍、overlay 管理等密集迭代，Web Shell 正在演化为独立产品形态。
- **CI 稳定性与工程治理**：测试拆分（#21085，server.test.ts 达 5.8 万行）、GHCR 镜像迁移、CSS ratchet 等防回归机制持续加固。
- **serve/daemon 架构解耦**：包拆分（#19476）+ 诊断能力外露是长期主线。
- **集成生态**：ACP SDK 升级诉求（#4227，解锁 session 生命周期 API）、Zed AskUserQuestion UI（#11361）、Memory Cloud 生态收录提案（#21137）。

## ⚠️ 开发者关注点

1. **认证可靠性是当前最大痛点**：#21173 认证死循环、#21001 OAuth 代理问题，桌面/远程场景登录体验亟需修复。
2. **流式输出正确性**：XML 泄漏（#20807）、SSE delta 优化（#21102）提示流式管线仍有边缘 bug。
3. **上下文管理与压缩**：#21121（P1 压缩失败）+ #13538（side-query 截断无感知）显示 token 管理链路的错误处理普遍缺乏可观测回退。
4. **Headless/CI 场景**：沙盒失败仍 exit 0（#19272）、工具禁用原因不透明（#21067），自动化场景的退出语义和诊断信息需系统性改进。
5. **Windows 体验滞后**：配置热加载（#17489）等多个 Windows 特有 bug 处于 in-review，建议 Windows 用户关注下个版本。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*