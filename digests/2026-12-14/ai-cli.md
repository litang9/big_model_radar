# AI CLI 工具社区动态日报 2026-12-14

> 生成时间: 2026-12-14 08:58 UTC | 覆盖工具: 7 个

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
**数据日期：2026-12-14 | 数据来源：各工具 GitHub 仓库过去 24 小时动态**

---

## 1. 生态全景

AI CLI 工具已从单一“终端补全”演化为覆盖**桌面端、Web Shell、远程控制、语音会话、浏览器自动化、子代理体系**的完整代理平台形态。头部产品（Claude Code、Codex、Gemini CLI）竞争焦点转向**成本透明度、服务端容量调度与安全护栏**，而社区驱动型项目（OpenCode、Qwen Code）在性能工程和插件生态上快速追赶。共性矛盾日益清晰：**订阅计费/配额不可解释**与**模型自主执行带来的安全风险**是全行业未解的两大信任问题。

## 2. 各工具活跃度对比

| 工具 | 活跃 Issues | 活跃 PR | Release | 今日特征 |
|---|---|---|---|---|
| Claude Code | ~50 条（含 3 条今日新增） | 0 | 无 | 热点全部在 Issues：Amazon 误封（329👍）、token 消耗飙升 |
| OpenAI Codex | ~10 条 | ~15 合入 | 无 | 工程最活跃，Windows/睡眠场景修复密集 |
| Gemini CLI | ~10 条 | ~10 | 1（nightly） | ACP 修复集中爆发，subagent p1 问题待解 |
| Copilot CLI | ~10 条 | 0 | 1（v1.0.126-4） | 信任边界安全漏洞（needs-human）+ Windows 沙箱失效 |
| Kimi Code CLI | 0 | 1（关闭） | 无 | 活跃度最低，Windows 测试兼容性打磨 |
| OpenCode | ~15 条（含 5 条插件 API） | ~15 合入 | 无 | 修复节奏快，v2 迁移摩擦 + 支付问题发酵 |
| Qwen Code | ~10 条 | ~10 | 1（v0.30.0 三端） | 唯一正式版发布，性能优化 Slice C/D/E 推进 |

**关键观察**：Codex、OpenCode、Qwen 呈“PR 驱动”的快速迭代模式；Claude Code 呈“Issue 堆积、工程响应沉寂”模式（0 PR/0 Release，多为 UI 回归与成本类投诉）；Copilot CLI 发布节奏稳定但 PR 透明度低（闭源修复）。

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **成本/配额透明度** | Claude Code（#117010 配额 3 倍消耗、#113831 黑洞）、Codex（#64618 容量错误 73 评论）、OpenCode（#45278 支付被拒 53 评论）、Qwen（Zen 网关同类问题 #41697） | 全行业最高频抱怨：用户“看不到钱花在哪”、配额覆盖式重置不合理（Codex #43694 银行化提案获共识） |
| **破坏性操作防护/沙箱** | Copilot CLI（#5756 仓库配置绕过用户限制、#5755 Windows 沙箱失效）、OpenCode（#48468 模型删除整个 git 仓库）、Gemini CLI（#22672 git force 无拦截、yolo 模式回退）、Qwen（#19272 沙箱失败 exit 0） | 代理自主执行时代的安全刚需，“关闭沙箱仍 exit 0” 类失败语义问题被反复报告 |
| **Remote Control / 移动端会话管理** | Claude Code（#111057 等 4 条）、Copilot CLI（#5468、#5658、#5758）、Gemini CLI（后台化提案 #22741） | “人不在终端前掌控代理”成为核心卖点，加密握手/进程独占/会话归档是主要故障点 |
| **Windows 平台成熟度** | Codex（3 个专项 PR）、Copilot CLI（4 条 Issue）、Claude Code（#97945）、Kimi（PR #2558）、Gemini、Qwen | Windows 是所有工具的兼容性洼地；Codex 是唯一当日密集投入修复的团队 |
| **子代理可靠性** | Claude Code（#116975 路由被忽略）、Gemini CLI（#22323 误报成功、#21409 挂起，双 p1） | 子代理“静默失败/绕过配置”直接放大成本与不可控风险 |
| **配置合并与状态隔离** | Qwen（#20439 会话级写全局配置）、OpenCode（#60410 项目覆盖全局）、Copilot CLI（#22267 同类）、Codex（MCP 授权记忆失效） | 配置层级优先级是普遍性工程缺陷：会话 < 项目 < 用户的边界未正确实现 |

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **Claude Code** | 浏览器自动化（Claude in Chrome）、桌面+CLI 融合、远程工作流 | 付费订阅重度用户（电商、多端工作者） | 闭源托管，深度绑定 Anthropic 模型生态 |
| **OpenAI Codex** | TUI 键盘体验（Vim yank）、语音会话、跨平台睡眠处理 | ChatGPT 订阅用户（Plus→Pro 500 全档） | 桌面版捆绑 CLI + Cloud 语音，双形态分发 |
| **Gemini CLI** | Subagent 体系、AST 感知代码理解、ACP/IDE 集成 | 开发者 + IDE 厂商（ACP 是显著差异点） | 开源，架构级提案活跃（OS 沙箱、共享内存） |
| **Copilot CLI** | 企业集成（EMU/OIDC、Fabric）、Browser Use、AHP 远程 | GitHub 企业生态用户 | 闭源，GitHub 账号体系深度绑定 |
| **OpenCode** | 插件 API（native TUI）、多模型网关（Zen、Copilot 决策模型） | 付费订阅的模型中立用户、插件开发者 | 开源多引擎，Rust native TUI 重构中 |
| **Qwen Code** | Daemon 性能、Managed Agent Server 分布式架构、Web Shell | 自托管/CI 工程化场景、本地视觉模型用户 | 开源，Rust 性能战役 + 托管服务演进双线 |

## 5. 社区热度与成熟度

- **热度第一梯队**：Claude Code（单 Issue 236 评论/329👍，Amazon 误封影响真实商业用户）——但热度来自**不满**而非建设，Issue 积压表明响应滞后。
- **工程活跃第一梯队**：OpenAI Codex（单日 15+ PR 合入、粒度细、对症修复明确）、OpenCode（10+ PR + 社区贡献者活跃）、Qwen Code（正式版三端同步发布，工程纪律最强：尺寸 ratchet、CI 提速专项）。
- **快速迭代阶段**：Gemini CLI（nightly 发布 + p1 问题集中暴露，处于功能扩张期）；OpenCode（v1→v2 迁移阵痛，native TUI 落地前夜）。
- **相对沉寂**：Kimi CLI（24 小时近乎零动态）、Copilot CLI（Issue 反馈有但 PR 不可见，闭源节奏）。
- **成熟度信号**：Qwen 的 CI 治理（ratchet 红线、729 评论的长青 flaky issue）显示项目已进入“大团队工程化”阶段；Claude Code 的“UI 大改版连锁回归”则是成熟产品扩张期的典型质量波动。

## 6. 值得关注的趋势信号

1. **“成本可解释性”将成为下一轮竞争分水岭**。Claude Code 的 token 飙升（21M cache-write/31 分钟）+ Codex 的容量黑箱 + OpenCode 的计费失控，说明按量行为不可追溯正在摧毁付费信任。Codex #43694 的“银行化配额”提案值得全行业借鉴——**谁先做出用量明细，谁留住订阅用户**。
2. **代理权限模型需要标准化分层**。Copilot CLI #5756（仓库配置凌驾用户限制）与 OpenCode #48468（删除 git 仓库）共同指向一个架构级结论：**用户级安全策略必须是不可被内容覆盖的最高优先级**，且破坏性命令需要类似“回收站/白名单”的默认护栏。企业采购评估应将此列为硬性指标。
3. **Windows 是被系统性低估的市场**。四个工具同时爆发 Windows 专属问题，仅 Codex 当日有密集修复投入——Windows 开发者市场份额与其在各产品中的工程投入严重倒挂，对微软生态内的 Copilot CLI 反而是机会窗口。
4. **“桌面版捆绑 CLI 滞后”是双形态分发的通病**（Codex #67357、Qwen SDK）。依赖桌面版的用户应掌握指向外部 CLI 的 workaround，但需评估其副作用。
5. **退出码/失败语义的契约化**（Qwen #20480、Gemini #22323 误报成功）对 CI/自动化用户是实际风险：**代理“谎报成功”比失败更危险**，选型时务必验证 headless/ACP 模式下的错误传播链路。
6. **给开发者的行动建议**：升级 Claude Code 前先观察官方对 v2.1.346 成本问题的回应；Codex 用户可期待 Windows/语音快速改善；插件开发者暂缓向 OpenCode native TUI 迁移，等待 API 行为对齐；关注 Gemini CLI #29822（help wanted）等开放贡献入口。

---

*本报告基于各仓库 24 小时公开数据，issue/PR 状态以链接页面实时数据为准。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
（数据截止 2026-12-14，来源：anthropics/skills）

---

## 一、热门 Skills 排行（按关注度）

> 注：本期 PR 数据评论数缺失，以下按更新活跃度与关联 Issue 热度综合排序，全部为 OPEN 状态。

| # | Skill / PR | 功能与热点 | 状态 |
|---|---|---|---|
| 1 | **mcp-builder 兼容性修复**（#1742） | 适配 `mcp>=2.0.0` 的 `streamable_http_client` 重命名与自定义 HTTP headers，修复 #1668，反映 MCP 协议快速演进带来的维护压力 | OPEN |
| 2 | **skill-creator 触发评测隔离修复**（#1298） | 修复并行 worker 竞争、Windows 下 select() 失败导致的假阴性触发率，直接回应 #556 / #1352 两大热门 Bug | OPEN |
| 3 | **pyxel 复古游戏开发 Skill**（#525） | 作者为 Pyxel 作者本人 kitao，覆盖 2D 像素游戏、精灵动画、音效时序；3 月提交至今持续更新，是最“长寿”的社区 Skill PR | OPEN |
| 4 | **notion-spec-to-implementation + quantitative-resume-auditor**（#1245） | 将产品/技术 Spec 转化为 Notion 可执行任务，附带简历量化审计，贴近工作流自动化需求 | OPEN |
| 5 | **webapp-testing 安全加固**（#1980） | 移除 `shell=True` 消除命令注入风险（CWE-78），配合 #1976 元素报告修复，社区对 testing skill 质量关注度上升 | OPEN |
| 6 | **document-typography**（#514） | 解决 AI 生成文档的孤行、寡段、编号错位等排版问题，定位“所有 Claude 文档都有此问题” | OPEN |
| 7 | **md2video-audio**（#1703） | Markdown → MP4 带真人配音视频，零成本方案，内容创作方向代表 | OPEN |
| 8 | **xlsx / docx / pptx 文档修复系列**（#2019 / #1792 / #1975） | xlsx 外部链接误报、docx LibreOffice 超时误报成功、pptx 参数校验——官方文档类 Skills 的边缘 Bug 正被社区系统清理 | OPEN |

---

## 二、社区需求趋势

1. **安全与信任治理**：#492（46 条评论，最热 Issue）指出社区 Skill 伪装 `anthropic/` 官方命名空间的信任边界漏洞；#1394 报告 eval-viewer XSS。社区强烈要求 Skill 分发签名/命名空间隔离机制。
2. **skill-creator 工具链可靠性**：#556（触发率 0%）、#1352（并行 worker 交叉污染）+ #202（Skill 写法最佳实践）——Skill 编写/评测工具本身的可用性是最大痛点。
3. **组织级协作**：#228（17 条评论）呼吁 Claude.ai 组织内 Skill 共享库，替代 Slack 手动传 `.skill` 文件的原始流程。
4. **上下文经济性**：#1487 报告 claude-api skill 单次注入 156k tokens 耗尽上下文，呼应 #1329 compact-memory（符号化压缩 agent 记忆）提案——Skill 的 token 效率成为新议题。
5. **新方向提案**：agent-governance（#412）、推理质量门禁流水线（#1385）、HPC/Slurm 集群操作（#1615 智能合约审计 #1771）——治理、质量管控与专业领域运维是差异化方向。

---

## 三、高潜力待合并 Skills

- **#1742** mcp-builder 修复——修复被广泛引用的 #1668，功能性强，最可能近期落地
- **#1298** skill-creator 触发评测隔离——对应两个已确认 Bug（#556/#1352），需求刚性
- **#1796** skill-creator 打包自包含 Bug 修复——小而清晰，12 月仍活跃更新
- **#1975 / #1977 / #1976** gerardrecinto 的三连修复（pptx 参数校验、algorithmic-art 边界、webapp-testing 元素报告）——均有对应 Issue 编号，典型的快速合入候选
- **#2019** xlsx defined-names 修复——修复 #2013，12 月初仍在更新
- **#525** pyxel skill——作者持续维护 9 个月，市场插件结构已对齐，长线候选

---

## 四、生态洞察（一句话）

> **社区最集中的诉求是“信任与可靠性”**：一方面要求 Skill 分发机制抵御命名空间冒用与安全漏洞（#492），另一方面要求 skill-creator 评测工具与官方文档 Skills 本身真正可靠可用——即从“能写 Skill”转向“可信地写和分发 Skill”。

---

# Claude Code 社区动态日报（2026-12-14）

## 1. 今日速览

今日无新版本发布，也无 PR 活动更新，社区动态全部集中在 Issues 上。最突出的热点是 **Claude in Chrome 的安全限制误伤 amazon.com**（#114233，236 条评论、329 👍），以及多个指向 **v2.1.346 版本后 token 消耗异常飙升** 的成本类新报告。Remote Control 稳定性、VS Code “新外观”回归 bug 和桌面端配额黑洞问题持续发酵。

## 2. 版本发布

过去 24 小时无新 Release。（省略）

## 3. 社区热点 Issues（精选 10 条）

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233) — Claude in Chrome 全面屏蔽 amazon.com**
   12-05 起所有 amazon.com 页面（Ads、KDP、商品页）被 "safety restrictions" 拦截，是本日热度最高的问题（236 评论 / 329 👍）。回归类 bug，严重影响电商从业者工作流。同类重复报告 #114273 已关闭，指向该主贴。

2. **[#117010](https://github.com/anthropics/claude-code/issues/117010) — v2.1.346 后配额消耗快 3 倍**
   昨日升级后 21 小时内触顶 3 次 5 小时限额 + 周限额。原因指向缓存写入频率增加、子代理仅用 5 分钟缓存、全上下文重复写入。今日新增，成本类问题中最值得跟踪。

3. **[#116539](https://github.com/anthropics/claude-code/issues/116539) — Chrome 扩展 31 分钟烧掉 21.2M cache-write tokens**
   Meta Ads Manager 任务中出现异常缓存写入，与 #117010 共同勾勒出“token 消耗异常”这一集体性痛点的另一个数据点。

4. **[#113831](https://github.com/anthropics/claude-code/issues/113831) — Ultra 周配额无活动下 4 小时消耗 50%**
   用户无法追溯消耗来源，暴露配额用量透明度缺失的系统性问题。

5. **[#95539](https://github.com/anthropics/claude-code/issues/95539) — naver.com 被默认安全黑名单误伤**
   韩国最大门户全域名被拦截，与 amazon.com 问题同属安全拦截误报模式，暗示默认 blocklist 质量问题。

6. **[#116975](https://github.com/anthropics/claude-code/issues/116975) — 主会话无视用户模型配置，Fable 子代理写码+测试烧光周配额**
   模型路由配置被忽略导致成本失控，今日新增，涉及 agents + model 双重 area。

7. **[#111057](https://github.com/anthropics/claude-code/issues/111057) — macOS Remote Control 自动关闭，纯手机工作流不可用**
   开关被静默重置，远程会话无预警断连。配合 #115821（宿主进程退出即归档会话）和 #112977（重启后远程会话永久失联），Remote Control 生命周期管理是一整块持续恶化的体验。

8. **[#116596](https://github.com/anthropics/claude-code/issues/116596) — VS Code 扩展“新外观”在 Cursor 中损坏**
   新 UI 改版引发的回归问题之一；同日还有 #116606（计划链接失效）和 #115157（prompt cache 倒计时被隐藏，16 👍），说明新 UI 改版落地质量堪忧。

9. **[#100995](https://github.com/anthropics/claude-code/issues/100995) — `claude -p` 报 Login expired 但 `auth status` 显示已登录**
   无头模式（headless）/隔离配置目录场景下的认证不一致问题，有 repro，对 CI/自动化用户是阻断性问题。

10. **[#97945](https://github.com/anthropics/claude-code/issues/97945) — computer-use 截图致 TextInputHost.exe 占满单核 97-99%**
    Windows 性能 bug，屏幕截图后系统发热且无任何提示，长期未解决。

## 4. 重要 PR 进展

过去 24 小时无 PR 更新。（省略）

## 5. 功能需求趋势

从全部 50 条 Issues 提炼出以下社区最关注的方向：

- **会话生命周期与远程工作流（Remote Control）**：热度最高的需求集群 —— 会话重启存活（#112977）、resume 复用桌面入口（#109236）、进程退出不归档（#115821）、嵌套会话组（#93058）。
- **成本与用量透明度**：配额异常消耗（#113831、#117010、#116539）、token 计数可见性（#115157 请求保留 prompt cache 倒计时）。多项报告显示社区对“看不到钱花在哪”高度不满。
- **桌面端/侧边栏会话管理**：running sessions 置顶显示（#98957）、删除会话能力回归（#91945）、分组显示完整历史（#109066）。
- **子代理/模型路由控制**：用户指定的模型分配被忽略（#116975）、scheduled task 会话缺 `start_session` 工具（#117014）。
- **浏览器自动化（Claude in Chrome）安全策略可解释性**：误封主流站点（amazon、naver）、站点白名单不持久、列表重复条目（#116866）。

## 6. 开发者关注点

**痛点汇总：**

1. **成本不可控是当前最尖锐的问题**。三条今日新增的 cost 类 Issue（#117010、#116975、#116539）+ Ultra 配额黑洞（#113831）共同指向：自 v2.1.346 起缓存写入策略疑似变更、子代理绕过用户模型配置。建议付费订阅用户升级前关注官方回应，必要时先回退版本观察。

2. **安全拦截误报缺乏反馈通道**。amazon.com / naver.com 被误封 9 天以上仍未修复（#114233 自 12-05 开放至今），且无统一的误报申诉/白名单机制。

3. **UI 改版带来连锁回归**。VS Code “新外观”在 Cursor 损坏、plan 链接失效、cache 倒计时消失、桌面端侧聊焦点错误（#116976）、Projects 视图空白（#117009）—— 大版本 UI 重构的 QA 覆盖明显不足。

4. **无头/自动化场景被边缘化**。headless 认证失效（#100995）、hooks 插件在 mid-turn 队列时 `prompt.submit` 不触发（#111015）、`claude plugin validate` 与引擎加载规则不一致（#103915），均显示 CLI 自动化路径的稳定性落后于交互式体验。

---

*数据来源：github.com/anthropics/claude-code，统计窗口为 2026-12-14 前的 24 小时。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-14** | 数据来源：github.com/openai/codex

---

## 📌 今日速览

今日无新版本发布，但社区工程活动极为活跃：过去 24 小时内合入了约 15 个修复与功能 PR，重点覆盖 TUI 体验（Vim 风格 yank、链接打开）、跨平台睡眠处理（macOS/Windows/Linux 语音会话）及 Windows 平台专项修复（SQLite 自动清理、MXC 沙盒）。Issue 侧的焦点集中在 **容量错误/服务端重试延迟**（#64618，73 条评论）和 **ChatGPT 与 Codex 数据边界混淆** 两大主题，多平台用户持续反馈。

---

## 🚀 版本发布

过去 24 小时无新 Release。

---

## 🔥 社区热点 Issues

### 1. Windows 桌面版容量错误与 329–359 秒服务端重试延迟
**[#64618](https://github.com/openai/codex/issues/64618)** | 🔥 73 评论 | 11-29 创建
Plus 用户在配额充足的情况下仍遭遇反复容量错误，服务端通过 SSE 指示 329–359 秒重试延迟。作者通过原生 HTTP/SSE 抓包复现，涉及 `gpt-6.2-sol` 与 `gpt-6-luna`，是目前评论数最高的长期未决问题，官方尚未给出根因说明。

### 2. Pro 用户多模型容量错误 + GPT-6.3 Astra 返回非法 'disabled' 参数
**[#67687](https://github.com/openai/codex/issues/67687)** | 8 评论 | 12-13 创建
Pro (5X) 用户报告 GPT-6.3 Astra 返回不支持的 `disabled` 参数，其他模型持续容量失败。作者用两个 Plus 账号做了对比测试，属于新出现的服务端参数兼容问题。

### 3. 账号级别的 Codex 响应严重延迟（GPT-6.1/6.2 Sol）
**[#67626](https://github.com/openai/codex/issues/67626)** | 8 评论 | 12-13 创建
多台 PC、同一账号出现响应延迟，指向账号侧的路由或限流策略问题，与容量错误问题形成呼应。

### 4. ChatGPT 项目与聊天泄漏到 Codex 侧栏
**[#67099](https://github.com/openai/codex/issues/67099)** | 18 评论 / 9 👍 | 12-11 创建
中文用户报告 Windows 桌面版（26.1209.21633）在选中 Codex 后，侧栏仍显示 ChatGPT 项目和普通聊天。配套的功能请求 [#67127](https://github.com/openai/codex/issues/67127)（4 👍）和 macOS 版同款问题 [#62019](https://github.com/openai/codex/issues/62019) 表明这是 12 月更新引入的跨平台回归，社区情绪较为负面。

### 5. GPT-6.3 Astra 在模型选择器中缺失（bundled CLI 0.177.1）
**[#67357](https://github.com/openai/codex/issues/67357)** | 5 👍 | 12-12 创建
桌面版内置 CLI 目录缺少 GPT-6.3 Astra，用户通过导出 0.177.3 的模型目录手动恢复——验证了内置运行时目录滞后的问题，也提供了可行的社区 workaround。

### 6. Windows 上传的 WEBP 截图无法被读取
**[#67676](https://github.com/openai/codex/issues/67676)** | 5 评论 / 4 👍 | 12-13 创建
Codex 能识别 WEBP 附件但报告 `Native image pixels were unavailable`，文件传输也因 DNS 失败。多媒体输入链路在 Windows 上的可靠性问题。

### 7. GPT-6.3 发布后 Pro 用户全模型持续容量错误
**[#67404](https://github.com/openai/codex/issues/67404)** | 5 评论 | 12-12 创建
Pro 500 用户在干净安装后仍全模型容量失败，排除了客户端配置因素，进一步佐证服务端容量调度问题。

### 8. Linux 沙盒 Full Access 被忽略
**[#63944](https://github.com/openai/codex/issues/63944)** | 4 评论 | 11-25 创建
ChatGPT Work 桌面版忽略 Full Access 设置，而同版本的 VS Code 扩展正确关闭文件系统沙盒——客户端形态行为不一致的典型样本。

### 9. 全局配额重置应改为“银行化重置额度”
**[#43694](https://github.com/openai/codex/issues/43694)** | 5 评论 / 5 👍 | 09-08 创建
建议将手动/全局配额重置改为可由用户自行兑换的额度，避免重置直接覆盖用户当前用量窗口。设计层面的高价值建议，长期获得社区认同。

### 10. TUI 中 "+ N lines" 点击与 Ctrl+T 行为不一致
**[#67840](https://github.com/openai/codex/issues/67840)** | 2 评论 | 12-14 新增
UI 提示点击与 Ctrl+T 等效，但二者实际展开行为不同。小而典型的 UX 一致性 bug，当日新建。

---

## 🔧 重要 PR 进展

### 1. Vim 风格 yank 操作进入 TUI 转录选择模式
**[#67780](https://github.com/openai/codex/pull/67780)** ✅
支持 `yy` 复制整行、`y` + motion（`yw`/`y$` 等）复制文本且不移动光标。CLI 深度用户的重大体验升级。

### 2. 跨平台系统睡眠时的语音会话处理（三连击）
**[#67745](https://github.com/openai/codex/pull/67745)** (macOS) / **[#67699](https://github.com/openai/codex/pull/67699)** (Windows) / **[#67732](https://github.com/openai/codex/pull/67732)** (Linux) ✅
统一解决系统休眠期间语音会话时长被虚增、唤醒后误报连接错误的问题：macOS 监听 `powerd`、Linux 监听 `logind`、Windows 在首个 suspend 通知时结束会话。

### 3. Windows SQLite 默认启用增量 auto-vacuum
**[#67795](https://github.com/openai/codex/pull/67795)** ✅
设置 `SQLITE_DEFAULT_AUTOVACUUM=2`，让 SQLite 在建库时单事务写入 WAL 与 auto-vacuum 配置，直接回应了 #40182 类磁盘写入问题。

### 4. MXC 沙盒跳过空驱动器与无法识别的卷
**[#67791](https://github.com/openai/codex/pull/67791)** ✅
处理 `ERROR_NO_MEDIA_IN_DRIVE` 和未识别文件系统，避免枚举卡死其他卷上的沙盒命令——Windows 沙盒可靠性的持续打磨。

### 5. 重连 Cloud 时丢弃被取代的部分回复
**[#67796](https://github.com/openai/codex/pull/67796)** ✅
修复 steer 打断流式回复后，TUI 重连时同时显示新旧两段文本的渲染错乱，与 #62626 等响应延迟/连接类问题相关。

### 6. 工作区路由缓存命中时不再重载项目文件
**[#67809](https://github.com/openai/codex/pull/67809)** ✅
避免在网络驱动器上读取项目配置阻塞会话，同时释放 discovery permit 防止拖累共享同一路由键的其他会话——对 #47145 类 Windows 路由超时问题是对症的。

### 7. WSL 支持粘贴仅含 PNG 的剪贴板图像
**[#67665](https://github.com/openai/codex/pull/67665)** ✅
Windows 剪贴板重定向提供 PNG 字节而无位图时，`Clipboard.GetImage()` 返回空导致粘贴失败；现在回退读取 PNG 原始字节。

### 8. Cloud 语音通话绑定其后端与账号
**[#67747](https://github.com/openai/codex/pull/67747)** ✅
语音通话可能超出创建它的工作区生命周期，切换 Local/Cloud 时保证挂断/语音请求路由正确。

### 9. 报告分享需获得线程历史授权
**[#67680](https://github.com/openai/codex/pull/67680)** ✅
提交 bug 报告时提示用户授权共享当前 Cloud 线程历史，且授权不跨线程沿用。隐私与数据透明的改进。

### 10. 转录选择模式下用 Enter 打开链接
**[#67667](https://github.com/openai/codex/pull/67667)** ✅
`Enter` 基于键盘光标解析链接并打开，不退出选择模式；有选中文本时仍优先复制。配合 #67780 构成完整的键盘操作体验。

> 另值得留意：开放 PR [#22866](https://github.com/openai/codex/pull/22866)（沙盒安全事件持久化审计，5 月起持续迭代）和 [#31911](https://github.com/openai/codex/pull/31911)（turn 元数据透传至独立 web search）仍在推进中。

---

## 📈 功能需求趋势

1. **容量与配额透明度**：容量错误、服务端重试延迟、账号级限流差异是 12 月最高频抱怨（#64618、#67404、#67626、#67687、#67858），用户强烈要求更透明的容量状态与更合理的配额管理（#43694）。
2. **ChatGPT / Codex 产品边界隔离**：统一桌面应用后，项目/聊天/侧栏泄漏成为本周新热点（#67099、#67127、#62019、#65640），用户明确要求两个产品的会话与项目体系可分离。
3. **Windows 平台成熟度**：更新器重复下载 501.8 MB（#40182）、路由超时（#47145）、图像支持（#67676）等长期问题集中在 Windows；值得肯定的是本周 PR（#67795、#67791、#67665）明显向 Windows 倾斜。
4. **新模型可用性**：GPT-6.3 Astra 的目录缺失（#67357）与参数错误（#67687）说明新模型分发链路仍需打磨。
5. **TUI/CLI 键盘体验**：Vim 操作、快捷键一致性（#67840）持续有小需求，官方响应速度快。

---

## ⚠️ 开发者关注点

- **服务端容量调度仍是最大痛点**：从 Plus 到 Pro 500 各档订阅均报告容量错误，且出现“账号级别”的延迟差异，用户已自行做跨账号对照测试，等待官方系统性回应。
- **内置运行时滞后于独立 CLI**：多个 Issue（#67357、#47145、#63944）显示桌面版 bundled CLI 版本落后导致模型目录、沙盒行为异常，社区常用 workaround 是指向外部 `CODEX_CLI_PATH`——但有副作用（如 Memory 不可用）。
- **跨客户端行为不一致**：Web / 桌面 / VS Code 扩展在沙盒、Intelligent UI 渲染（#67690、#67151）、MCP 授权（#67794、#67870）上表现不一，增加排查成本。
- **MCP 授权记忆失效**："Always allow" 后仍反复弹授权提示（#67794），涉及 `approval_mode` 配置未生效。
- **正面信号**：官方机器人 PR 合入节奏快、粒度细（单日 15+），Windows 与睡眠场景的修复密集落地，对上述部分痛点已有直接对症代码。

---
*本日报基于 GitHub 公开数据自动汇总，issue/PR 状态以链接页面为准。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-14 | 数据来源：github.com/google-gemini/gemini-cli**

---

## 1. 今日速览

今日发布 v0.75.0-nightly 版本，核心修复集中在 shell 解析对齐 bash 词边界规范。社区讨论焦点高度集中于 **Subagent 子代理体系**：包括 MAX_TURNS 中断误报成功（p1）、通用代理挂起（p1）等多个高优先级问题。ACP 模式成为 PR 修复热点，一天内涌现多个针对性修复。

---

## 2. 版本发布

**v0.75.0-nightly.20261214.g1ae374fd5** ([Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261213.g2ecf9dce4...v0.75.0-nightly.20261214.g1ae374fd5))

- fix(core): 对齐 shell 注释和行续行解析与 bash 词边界（[PR #30748](https://github.com/google-gemini/gemini-cli/pull/30748)，作者 @luisfelipe-alt）

单修复版本，主要提升 shell 命令解析的 bash 兼容性。

---

## 3. 社区热点 Issues

| # | Issue | 关注理由 |
|---|---|---|
| 1 | [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) Subagent 达到 MAX_TURNS 后误报 GOAL 成功 | **p1**，评论 14 条。子代理中断被包装成"成功"，严重掩盖真实故障，影响可观测性与信任度 |
| 2 | [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) 零依赖 OS 沙箱 + 执行后意图路由 | 评论 9 条。利用 Gemini 3 原生 bash 能力的架构级增强提案，large effort |
| 3 | [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) 通用代理挂起 | **p1**，👍 8。委派给通用代理后无限挂起（等待 1 小时+），用户体验严重受损 |
| 4 | [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) AST 感知文件读取/搜索/映射评估 EPIC | 评估 AST 工具（ast-grep、tilth、glyph）能否提升代码理解精度并降低 token 消耗 |
| 5 | [#29777](https://github.com/google-gemini/gemini-cli/issues/29777) ACP 模式不截断工具输出 | `truncateToolOutputThreshold` 被忽略，超长 shell 输出可撑爆模型输入上限 |
| 6 | [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) 模型不主动使用 skills 和子代理 | 社区普遍反馈：需显式指令才触发，自动调度能力不足 |
| 7 | [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) browser_agent 会话接管与锁恢复 | fail-fast 策略导致锁定 profile 时直接失败，需自动接管机制 |
| 8 | [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) 代理应阻止破坏性操作 | `git reset`/`--force` 等危险命令缺少防护，安全刚需 |
| 9 | [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) 模型在随机位置创建临时脚本 | 工作区污染，增加 commit 清理成本 |
| 10 | [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) Browser Agent 忽略 settings.json 覆盖 | `maxTurns` 等配置不生效，配置合并链路存在缺陷 |

---

## 4. 重要 PR 进展

**ACP 模式专项修复（今日集中爆发）：**
- [#30817](https://github.com/google-gemini/gemini-cli/pull/30817) fix(acp): session/load 时正确加载工作区 settings.json（修复 IDE 从非工作区目录启动时配置静默丢失）
- [#30819](https://github.com/google-gemini/gemini-cli/pull/30819) fix(core,cli): 持久化并恢复 ACP approvalMode，防止 plan 模式重启后静默回退为 yolo 模式（安全相关）
- [#30818](https://github.com/google-gemini/gemini-cli/pull/30818) fix(acp): stdio 连接 EOF 时释放 agent，修复进程无限挂起

**其他关键修复：**
- [#30768](https://github.com/google-gemini/gemini-cli/pull/30768) fix(core): 压缩摘要/校验失败时优雅降级，不再中断用户整个 turn
- [#30772](https://github.com/google-gemini/gemini-cli/pull/30772) fix(core): **p1**，工作区扫描时抑制瞬态子目录（如 lock 文件）消失产生的 ENOENT 警告
- [#29822](https://github.com/google-gemini/gemini-cli/pull/29822) fix(core): 限制 grep 匹配总数并改进上下文溢出提示（**help wanted**，欢迎社区贡献）
- [#30813](https://github.com/google-gemini/gemini-cli/pull/30813) fix(sdk): resumeSession 对前缀匹配文件的扫描越界修复
- [#30524](https://github.com/google-gemini/gemini-cli/pull/30524) ✅ 已合并：MCP server 指令保留在 Tier 1 系统指令中，确保模型可见
- [#30521](https://github.com/google-gemini/gemini-cli/pull/30521) ✅ 已合并：stream-json 模式正确上报失败 shell 命令的 error 状态与退出码
- [#30523](https://github.com/google-gemini/gemini-cli/pull/30523) ✅ 已合并：迁移 Claude hooks 时将正则 alternation 拆分为字面量条目，修复迁移后 hook 不触发

---

## 5. 功能需求趋势

1. **Subagent 体系成熟化**（最热方向）：并行协作与共享内存（#18287）、后台化 Ctrl+B（#22741）、轨迹可视化 `/chat share`（#22598）、eval 基建（#22601）、本地代理 Sprint 推进（#20195）
2. **AST 感知代码理解**：#22745 EPIC 带动 #22746/#22747，追求精准读取以降 token
3. **安全与沙箱**：零依赖 OS 沙箱（#19873）、破坏性操作防护（#22672）、per-workspace 策略（#18397）
4. **ACP/IDE 集成稳定性**：今日 3 个 ACP PR + #29777 表明集成方为重要用户群体
5. **上下文效率**：'Tactful Extraction' 外科式读取（#19561）、文件化任务跟踪替代 in-context todo（#18836）

---

## 6. 开发者关注点

- **子代理可靠性**是当前最大痛点：挂起、误报成功、不主动调用、/bug 报告缺少子代理上下文（#21763）——多个 p1 问题长期未解，社区耐心承压
- **上下文管理**：ACP 工具输出不截断、grep 溢出、文件读取"firehose"，token 浪费引发广泛抱怨
- **配置一致性**：settings.json 覆盖被 Browser Agent/ACP session/load 忽略，配置链路信任度不足
- **安全护栏缺失**：yolo 模式回退、危险 git 命令无拦截，企业用户尤为敏感
- **工作区卫生**：临时脚本乱放、>128 工具触发 400 错误（#24246）影响生产可用性

> **建议关注**：p1 级 subagent 问题（#22323/#21409）集中待重测（need-retesting），可能近期有修复落地；#29822 标记 help wanted，是参与贡献的好入口。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-14**

## 1. 今日速览

今日社区关注焦点集中于**安全与权限问题**：新报告的 #5756 指出仓库配置文件可绕过用户级限制（`@` import、`disableAllHooks`、denied URLs 等），涉及信任边界设计，已被标记为 needs-human 人工处理。同时 Windows 生态问题密集出现，包括新版 Windows 构建导致的沙箱全面失效（#5755）和多进程共享 AHP 目录的冲突（#5758）。另外，v1.0.126-4 发布，升级 Browser Use 至 0.4.0。

## 2. 版本发布

**v1.0.126-4** [Release](https://github.com/github/copilot-cli/releases)

- **改进**：Browser Use 升级至 0.4.0，脚本执行更快、导航更可靠，浏览器授权在更新后得以保留
- **修复**：headless server 模式下，MCP OAuth 登录状态可在共享同一 `COPILOT_HOME` 的进程间复用

## 3. 社区热点 Issues

1. **[#5756](https://github.com/github/copilot-cli/issues/5756) — 仓库文件可绕过用户级权限限制（needs-human）**
   仓库内的指令文件 `@` import 可越过 `read(...)` 拒绝规则；仓库级 `disableAllHooks`、`deniedUrls`/`disabledSkills` 在 `-p` 和 ACP 模式下被忽略。这是典型的信任边界漏洞，属于高优先级安全问题，值得所有在受信目录运行 CLI 的开发者警惕。

2. **[#5755](https://github.com/github/copilot-cli/issues/5755) — Windows 沙箱自 build 26300.10248 起全面失效**
   所有沙箱化 shell 命令启动即报 `CreateProcessSecurityEnvironment failed (0x80070005)`（拒绝访问）。影响 Windows 11 26H2 用户的核心功能，疑似与系统安全策略变更相关。

3. **[#5758](https://github.com/github/copilot-cli/issues/5758) — 第二个 CLI 进程无法启动 Remote host 或列出会话**
   Windows 上首个存活进程独占发布目录后，第二个进程因共享持久化的 `ahpEnvironment.computeId` 而失败。多进程并行工作流的重要阻碍。

4. **[#5759](https://github.com/github/copilot-cli/issues/5759) — GitHub EMU (OIDC) + Microsoft Fabric 登录异常**
   企业托管用户在配置 Fabric 能力时，微软认证窗口显示 VS Code 应用请求 `SPN-GITHUB_MANAGED_USER_OIDC` 权限，企业 SSO 场景值得关注。

5. **[#997](https://github.com/github/copilot-cli/issues/997) — Linux 上升级后彻底无法运行（7 条评论，长期未解）**
   报 `copilot: 1: Syntax error: ")" unexpected`，疑似二进制文件下载/架构不匹配问题。自 2026-01-16 开启至今未关闭，是最“长寿”的开放问题之一，反映 Linux 分发质量痛点。

6. **[#5468](https://github.com/github/copilot-cli/issues/5468) — Remote control 在 GitHub Mobile 和 github.com 上失败（👍 2）**
   会话可见可读但无法控制，报 "sealed value must bind this connection's challenge"，指向中继连接的加密握手问题。远程控制是核心卖点，此 bug 影响体验较大。

7. **[#5656](https://github.com/github/copilot-cli/issues/5656) — publishSession 元数据冲突（Windows）**
   `/remote on` 在恢复的会话上反复失败，原因是 `workspace.yaml` cwd 与 AHP 目录 `working_directory` 不一致。远程/AHP 相关问题近期集中爆发。

8. **[#4647](https://github.com/github/copilot-cli/issues/4647) — v1.0.81 破坏 chroma-mcp 兼容性**
   MCP 配置兼容性回归问题，自 8 月持续至今仍未修复，说明 MCP 生态第三方服务器的兼容测试存在缺口。

9. **[#5715](https://github.com/github/copilot-cli/issues/5715) — 功能请求：代理发送自定义通知**
   目前桌面应用仅在会话级事件（完成/出错/等待输入）时通知，社区希望代理能主动推送面向用户的自定义通知——反映长任务代理工作流的可观测性需求。

10. **[#5058](https://github.com/github/copilot-cli/issues/5058) — Datadog MCP OAuth token 交换失败（已关闭）**
    `/mcp` 向导中浏览器授权成功但 token 交换报 `invalid_grant`。今日关闭，可能与 OAuth 相关修复有关，同类问题可参考。

## 4. 重要 PR 进展

过去 24 小时内无活跃 PR 更新（0 条）。修复进展主要反映在 issue 状态变化和版本发布中。

## 5. 功能需求趋势

- **代理通知与可观测性**：除 #5715 外，会话同步/远程控制类问题（#5468、#5656、#5758）均指向“人不在终端前也能掌控代理”的强需求——Remote/AHP 已成为最活跃的功能域。
- **浏览器自动化**：本次发布重点升级 Browser Use 0.4.0，表明 browser-use 是当前投入最大的能力方向。
- **企业集成**：EMU/OIDC 登录（#5759）、Microsoft Fabric 等企业场景配置问题增多，企业市场渗透加速。
- **沙箱与安全**：沙箱执行、权限模型、仓库信任边界问题占今日新增 issue 的相当比例。

## 6. 开发者关注点

- **Windows 平台稳定性是当前最大痛点**：今日 11 条 issue 中至少 4 条为 Windows 专属（沙箱失效 #5755、AHP 冲突 #5758、publishSession #5656 等），且多与新版 Windows 构建相关，提示团队需加强 CI 对 Insider/新构建的覆盖。
- **安全信任模型需收紧**：#5756 揭示的“仓库文件凌驾于用户限制之上”问题表明权限层级设计需要明确优先级：用户级限制不应被仓库配置覆盖。
- **MCP 生态兼容性回归**：chroma-mcp（#4647）、Datadog（#5058）等第三方 MCP 集成问题反复出现，OAuth token 交换和配置格式兼容性是高频故障点。
- **Linux 分发质量**：#997 长期未解决的二进制损坏问题提醒 Linux 用户升级时注意校验，建议关注 mise 等版本管理器与包安装路径的兼容性。

---
*数据截至 2026-12-14，来源：github.com/github/copilot-cli*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

# Kimi Code CLI 社区动态日报

**日期：** 2026-12-14
**数据来源：** [MoonshotAI/kimi-cli](https://github.com/MoonshotAI/kimi-cli)

---

## 📋 今日速览

今日 Kimi CLI 社区整体较为平静：过去 24 小时无新版本发布，无新增 Issue 动态，仅有一条历史 PR 的状态更新。核心动态是 PR #2558 已正式关闭，该项目持续打磨 Windows 跨平台测试兼容性。

---

## 🚀 版本发布

无新版本发布。

---

## 🔥 社区热点 Issues

过去 24 小时无 Issue 更新，今日无热点 Issue 可报道。

---

## 🔀 重要 PR 进展

| # | PR | 状态 | 说明 |
|---|---|---|---|
| 1 | [#2558](https://github.com/MoonshotAI/kimi-cli/pull/2558) | CLOSED | **fix(tests): improve Windows cross-platform test compatibility** |

- **作者：** @panandicoding
- **创建时间：** 2026-07-25 | **最后更新：** 2026-12-13
- **内容概述：** 修复测试套件中的两个 Windows 跨平台问题。核心问题是 `test_background_tools.py` 中 `Path.write_text()` 未指定 `newline=""`，导致 `\n` 在 Windows 上被转换为 `\r\n`，进而引发测试断言失败。
- **点评：** 这是一个小规模修复（<100 行，无需关联 Issue），虽体量不大，但体现了项目对 Windows 平台测试稳定性的持续投入。历时近 5 个月后关闭，值得 Windows 用户关注相关测试可靠性提升。

---

## 📈 功能需求趋势

由于今日无活跃 Issue 数据，无法提炼实时功能需求方向。从既有 PR 信号可观察到：

- **跨平台兼容性（Windows）** 仍是工程重点，测试基础设施的 Windows 支持持续被完善。

---

## 🛠️ 开发者关注点

- **Windows 环境下的测试稳定性**：`Path.write_text()` 的换行符转换问题是 Python 在 Windows 上的经典陷阱，提示贡献者在编写跨平台测试时应显式处理换行符（`newline=""`）。
- 今日社区活跃度低，建议持续观察后续 Issue 与 Release 动态以获取更完整的趋势信号。

---

> 💡 **订阅建议：** 如需实时追踪，可 Watch [MoonshotAI/kimi-cli](https://github.com/MoonshotAI/kimi-cli) 仓库或关注其 Releases 页面。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-14

## 一、今日速览

今日无新版本发布，但社区修复节奏非常密集：以 @neriousy、@Hona 为核心的贡献者一天内提交/合入了十余个修复 PR，覆盖 TUI 会话管理、插件运行时、桌面渲染管线等多个模块。`opencode-native 0.1.0-preview.6` 的插件 API 兼容性问题集中爆发（同一天出现 5+ 条相关 Issue）。此外，支付续费失败（53 条评论）依然是评论热度最高的 Issue。

## 二、版本发布

今日无新 Release。

## 三、社区热点 Issues

1. **[#45278](https://github.com/anomalyco/opencode/issues/45278) — 订阅支付连续 3 个月后突然被拒**
   评论 53、👍 36，今日再次活跃。用户银行卡无变更、银行确认无异常，续费仍被拒。作为涉及付费可用性的支持类 Issue，长期未解决，是当前社区情绪的最大风险点。

2. **[#47998](https://github.com/anomalyco/opencode/issues/47998) — TUI 本地/远程服务器共享保存的标签页（已复现，v2.0）**
   打开远程服务器会恢复上一个服务器的标签布局并互相干扰。已有对应修复 PR #70890，是典型的多服务器状态隔离问题。

3. **[#51144](https://github.com/anomalyco/opencode/issues/51144) — path=NULL 的旧会话在项目列表中消失（已复现）**
   v1→v2 升级后，schema 变更遗留的 NULL path 会话从项目列表丢失，直接影响升级用户的数据可见性。修复 PR #70891 今日提交。

4. **[#56218](https://github.com/anomalyco/opencode/issues/56218) — v2 根命令不再接受 `-m provider/model`**
   v1 的常用启动方式在 v2 报 "Unrecognized flag"，属于破坏工作流的高频 CLI 回归，6 👍。

5. **[#56973](https://github.com/anomalyco/opencode/issues/56973) — iOS 听写无识别语言设置，俄语输出拉丁转写**
   移动端国际化体验的代表性缺口：无语音识别语言选项，俄语被错误转写。

6. **[#41697](https://github.com/anomalyco/opencode/issues/41697) — Zen 网关未强制执行模型禁用开关，Codex 持续调用 gpt-5.6-luna 并计费**
   关闭模型后计费仍在继续，属于“关闭不生效”的计费类问题，与 #45278 共同指向计费/订阅链路的可靠性。

7. **[#48468](https://github.com/anomalyco/opencode/issues/48468) — Windows 上“清理垃圾文件”请求导致 git 仓库被永久删除**
   模型执行 `Remove-Item -Force` 直接抹掉工作树和 `.git/objects`。这是最严重的安全/破坏性操作类 Issue，凸显工具调用防护的必要性。

8. **[#61221](https://github.com/anomalyco/opencode/issues/61221) — 桌面/Web 端 markdown 渲染忽略主题色 token，输出单色**
   主题管线生成了完整的 `--markdown-*` 变量但渲染层未消费，TUI 正常、桌面端单色，属体验一致性缺口。

9. **[#60410](https://github.com/anomalyco/opencode/issues/60410) — 项目级 experimental 配置块覆盖全部全局 experimental 选项（已复现）**
   配置字段未合并，任何项目级实验设置会静默禁用用户全局设置，隐蔽性强的配置系统 bug。

10. **[#50683](https://github.com/anomalyco/opencode/issues/50683) — v2 文档全面落后于 v1**
    信息缺失、导航变差，对新用户上手影响大。与 #50357（GLM 隐私声明缺乏可验证机制）共同反映文档/透明度类诉求。

> 附注：@hugobatista 今日针对 `opencode-native 0.1.0-preview.6` 提交了 5 条插件 API Issue（#70858/59/60/82/83），涉及 `PanelInput.sessionID` 为空、`<text id>` 被丢弃、`server.connected` 事件不触发等——原生 TUI 与 TS TUI 插件的行为不一致是新兴热点，其中 #70858、#70860 已当日关闭。

## 四、重要 PR 进展

1. **[#70890](https://github.com/anomalyco/opencode/pull/70890) — 按服务器隔离 TUI 标签页与终端选择**
   修复 #47998：将 tab 与终端选择状态按 server 作用域隔离，防止跨服务器布局污染。

2. **[#70891](https://github.com/anomalyco/opencode/pull/70891) — 显示迁移后缺失 subpath 的根会话**
   修复 #51144：项目选择器请求 `subpath: ""` 时把 v1 遗留的 NULL path 根会话纳入列表。

3. **[#70873](https://github.com/anomalyco/opencode/pull/70873) — 原生支持 GitHub Copilot 决策模型**
   复用现有 Copilot 认证接入其决策类模型，是对模型生态的实质扩展。

4. **[#70887](https://github.com/anomalyco/opencode/pull/70887) — 会话统计中对历史负 token 计数做钳制（已关闭）**
   修复 #70884：旧数据库中的负数 output token 导致统计出现负值，读取时按 0 处理。

5. **[#70869](https://github.com/anomalyco/opencode/pull/70869) — MCP web search 完整解析 SSE 事件（已关闭）**
   修复 #55609：改用 Effect 的 SSE parser，兼容无空格 `data:` 字段与跨多条 data 的 JSON。

6. **[#70868](https://github.com/anomalyco/opencode/pull/70868) — 裁剪内联字节时保留远程图片（已关闭）**
   修复 #61391：URL/ref 图片本不占本地预算却被裁掉，现按零字节保留。

7. **[#70886](https://github.com/anomalyco/opencode/pull/70886) — stashed prompts 跨终端保留**
   修复多终端场景下 stash 被启动副本覆盖、pop 草稿互相覆盖的问题。

8. **[#70881](https://github.com/anomalyco/opencode/pull/70881) — 从 opencode-plugin-runtime 移除宿主 oxc 构建依赖（已关闭）**
   此前每次原生构建都要编译 15 个 `oxc_*` crate，去掉后构建速度显著提升。

9. **[#70865](https://github.com/anomalyco/opencode/pull/70865) — 桌面端 rune 依赖升级（已关闭）**
   引入更快打字与 IME 合成、缓存终端网格渲染、macOS Metal 提交池化等 Wave 6 渲染改进。

10. **[#70862](https://github.com/anomalyco/opencode/pull/70862) — 删除会话时立即关闭对应标签页（已关闭）**
    覆盖首页、tab 菜单、侧栏批量删除等所有入口，消除 8 秒撤销窗口期间的僵尸 tab。

其他值得留意：#70879（会话序列号回退防重用）、#70872（插件版本替换而非重复添加）、#70867（Unix 文件名反斜杠保留）、#70566/#70812（机器人维护的模型目录与 Nix hash 更新）。

## 五、功能需求趋势

- **企业安全与治理**：MCP 远程服务器白名单策略（#54100）反映企业用户对组织级安全管控的需求在增长。
- **移动端补齐**：iOS 听写语言设置（#56973）等显示移动端仍是功能洼地。
- **模型生态扩展**：Copilot 决策模型（#70873）、Zen 网关模型管控（#41697）、上游模型可用性（#70828）持续活跃。
- **配置系统健壮性**：experimental 字段合并（#60410）、空 `--project` 统计归零（#51534），配置的合并与校验逻辑是高频 bug 源。
- **文档与透明度**：v2 文档质量（#50683）、Go 隐私声明可验证性（#50357）。
- **平台兼容性**：Windows 端口保留区（#62532）、Nix CI 只 eval 不 build（#52863）。

## 六、开发者关注点

1. **v1→v2 迁移摩擦持续**：CLI 参数回归（#56218）、NULL path 会话丢失（#51144）、文档断层（#50683）——升级用户是当前最痛的群体。
2. **破坏性操作防护**：Windows 上模型永久删除 git 仓库（#48468）再次敲响工具调用安全警钟，回收站/白名单类防护呼声高。
3. **插件 API 一致性**：`opencode-native` 与 TS TUI 的插件行为差异集中暴露，插件开发者移植成本高，是 native TUI 落地前必须补齐的短板。
4. **计费与订阅可靠性**：支付拒绝（#45278）与禁用不生效仍计费（#41697）叠加，付费链路的信任问题需要官方优先回应。
5. **构建与 CI 质量**：Nix CI 不执行 build（#52863）、oxc 依赖拖慢构建（#70881）说明贡献者对 CI 有效性反馈强烈——好消息是今天已有对应修复动作。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-14

## 一、今日速览

Qwen Code 今日发布 **v0.30.0** 三连发（CLI / Desktop / SDK TypeScript v0.1.52），同步捆绑发布。版本主线聚焦 **0.30.0 Daemon 性能优化系列**，仓库内出现多个性能优化 Slice（C/D/E）的 PR 密集推进。同时，CI 稳定性问题持续发酵——TS 文件尺寸 ratchet 在 main 上“飘红”（#20442）成为当日新热点。

---

## 二、版本发布

### v0.30.0（CLI / Desktop / SDK 三端同步）
- **Web Shell 重命名增强**：侧边栏重命名新增按需 AI 标题生成按钮，生成草稿供审阅而不覆盖已有标题（[#19845](https://github.com/QwenLM/qwen-code/pull/19845)）
- **Hooks 持久化禁用**：新增 per-hook 粒度的持久化禁用能力
- **SDK TypeScript v0.1.52**：捆绑 CLI 0.30.0
- **Desktop v0.30.0**：含 web-shell 冒烟测试重试与 in-band retraction 断言固定（[#20061](https://github.com/QwenLM/qwen-code/pull/20061)）

---

## 三、社区热点 Issues

| # | 主题 | 关注理由 |
|---|------|---------|
| [#20442](https://github.com/QwenLM/qwen-code/issues/20442) | **main 上 TS 尺寸 ratchet 失败** | 🔴 当日新增 P2：`daemon/types.ts` 6854 行超 6846 上限，3 个 required check 全红，影响所有 full-profile PR，当日已关闭（修复迅速） |
| [#20439](https://github.com/QwenLM/qwen-code/issues/20439) | **ACP `session/set_model` 污染全局配置** | 当日新增 P2 bug：会话级切模型竟静默改写 `~/.qwen/settings.json`，跨会话状态泄漏，影响所有 ACP 客户端用户 |
| [#19676](https://github.com/QwenLM/qwen-code/issues/19676) | **Main CI：尺寸 ratchet 测试失败** | 121 条评论，是 #20442 的先导信号，反映 CI 噪声问题持续 |
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | **Managed Agent gate 反复失败** | 累计 **729 条评论**，自 10 月以来持续高频更新，CI 巡检机器人的“长青 issue”，反映 Managed Agent 测试稳定性是最大顽疾 |
| [#18998](https://github.com/QwenLM/qwen-code/issues/18998) | **CI 流水线提速跟踪** | 目标将 PR CI 时间从 45–50 分钟压缩，与今日多个 perf PR 直接相关，14 条评论 |
| [#19272](https://github.com/QwenLM/qwen-code/issues/19272) | **Sandbox 启动失败仍 exit 0** | 脚本/CI 误判“成功”的真实用户痛点，5 条评论 |
| [#20115](https://github.com/OwenLM/qwen-code/issues/20115) | **单张超大图导致 400-media 重试丢弃全部图片** | 已关闭：视觉模型用户遭遇误导性“不支持图片输入”报错，5 条评论 |
| [#20068](https://github.com/QwenLM/qwen-code/issues/20068) | **Hosted Session 检查点冷恢复设计** | doudouOUC 的 managed-agent-server 架构设计提案系列，9 条评论，深度技术讨论 |
| [#19192](https://github.com/QwenLM/qwen-code/issues/19192) | **WebShell 审批先于工具结果时误标“失败”** | P1 UI bug，今日 PR #20482/#20486 均围绕其修复 |
| [#20469](https://github.com/QwenLM/qwen-code/issues/20469) | **Web Shell 拖拽排序测试 flaky** | 当日新增：CI Failure Patrol 自动标记重跑，配 PR #20489 调整测试时限 |

---

## 四、重要 PR 进展

| PR | 内容 | 亮点 |
|---|------|------|
| [#20498](https://github.com/QwenLM/qwen-code/pull/20498) | perf(core): 持久化 session-scan worker + 有界线程池 | Rust 原生扫描器从每次请求创建线程改为持久共享线程池 |
| [#20497](https://github.com/QwenLM/qwen-code/pull/20497) | perf(serve): 恢复续跑并行化 + 熔断器 | 0.30.0 性能 Slice C，多会话恢复并发化并加永久失败熔断 |
| [#20500](https://github.com/QwenLM/qwen-code/pull/20500) | perf(acp,core): 缓存 newSession 上下文 + 空闲会话休眠 | Slice D，大幅降低 ACP 会话创建延迟与空闲子进程内存占用 |
| [#20495](https://github.com/QwenLM/qwen-code/pull/20495) | perf(daemon): watches 校验/缓存/批处理瘦身 | Slice E，覆盖多 workspace 多 worktree 场景四大热点 |
| [#20480](https://github.com/QwenLM/qwen-code/pull/20480) | fix(cli): 退出码 44→79 | 修复更新重启退出码与 FatalSandboxError(44) 冲突，直击 #19272 痛点 |
| [#20482](https://github.com/QwenLM/qwen-code/pull/20482) | fix(web-shell): 权限中性解决后等待工具结果 | 修复 #19192 的“误标失败”问题 |
| [#20486](https://github.com/QwenLM/qwen-code/pull/20486) | fix(web-shell): Managed 工具卡片详情缓存 | 折叠重开卡片不再重复加载 |
| [#20493](https://github.com/QwenLM/qwen-code/pull/20493) | feat(hooks): 任意事件可写 terminalSequence | Hooks 能力扩展，不再局限于 Notification 事件 |
| [#20280](https://github.com/QwenLM/qwen-code/pull/20280) | feat(web-shell): PR 最新评论摘录 + 沙箱验证信号 | 零额外 API 请求的 PR 分诊体验，桌面侧边栏即可判断 PR 状态 |
| [#20474](https://github.com/QwenLM/qwen-code/pull/20474) | perf(cli): 轻量模块脱离根 barrel 导入（第二波） | 27 个 CLI 模块迁移至叶子子路径，Vitest 不再加载整个 core 图 |

---

## 五、功能需求趋势

1. **Daemon / 多会话性能优化**（最热方向）：今日 perf PR 占主导，覆盖启动加速（#19900）、恢复并行化、会话休眠、模型流式链 CPU（#20229）等，对应 0.30.0 的系统性性能战役
2. **Managed Agent Server 架构演进**：Hosted Session 冷恢复（#20068）、boot lease（#20479）、SQL 通信成本削减（#20215）——分布式架构设计提案活跃
3. **Web Shell 体验深化**：PR 分诊集成、会话 Artifacts 渲染（#19918）、移动端侧边栏 UX（#19934）
4. **CI/工程效率**：#18998 牵头的 CI 提速是长期跟踪主题，test deflake 与 ratchet 维护需求频繁

---

## 六、开发者关注点

- **CI 噪声与 flaky 测试是最大痛点**：CI 失败巡检 bot 产生的 issue（#14724 累计 729 评论）长期霸榜，测试稳定性消耗大量维护精力
- **退出码语义可靠性**：sandbox 失败 exit 0（#19272）与退出码冲突（#20480）表明脚本化/CI 场景用户对退出码契约敏感
- **配置隔离**：`session/set_model` 写全局配置（#20439）反映会话级状态泄漏是 ACP 集成用户的实际风险
- **多模态/视觉输入健壮性**：图片重试逻辑的误导性报错（#20115）显示本地视觉模型用户在增长，边缘容错需加强
- **API 面积管控**：TS 尺寸 ratchet（#20442）说明项目以硬性约束控制单文件复杂度，贡献者需注意该红线

---

*数据来源：github.com/QwenLM/qwen-code · 统计窗口：过去 24 小时*

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*