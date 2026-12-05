# OpenClaw 生态日报 2026-12-05

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-05 02:24 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-05

## 1. 今日速览

OpenClaw 今日保持高活跃度：过去 24 小时 Issues 更新 500 条（新开/活跃 275，关闭 225），PR 更新 500 条（待合并 164，已合并/关闭 336），无新版本发布。Issue 净开约 50 条，讨论热度集中在 2026.11/2026.12 稳定版的更新链路稳定性（升级失败、回滚、启动阻塞）以及 SQLite 状态库相关的会话一致性问题。PR 侧由社区与 roboclaw-bot 高速产出，多个“ready for maintainer look”的修复等待维护者审阅，整体处于“修复吞吐 > 新问题流入”的健康状态，但 P0 级 issue 仍有存量。

## 2. 版本发布

今日无新 Release。注意社区已在追踪 [release/2026.12.1 分支遗漏关键启动修复的问题（#207930）](https://github.com/openclaw/openclaw/issues/207930)，下次发版前需要维护者核对。

## 3. 项目进展

今日关闭/合并共 336 个 PR，代表性进展：

- **[#212706](https://github.com/openclaw/openclaw/pull/212706)（已关闭）**：Code Mode 下 Usage 统计正确计入工具调用，不再只计 `exec`。
- **[#212602](https://github.com/openclaw/openclaw/pull/212602)（已关闭）**：WebChat 显示插件改写后的失败消息，改善错误透出。
- **[#212786](https://github.com/openclaw/openclaw/pull/212786)（已关闭）**：`voice_call` 工具的会话来源从可被模型注入的工具参数改为受信任的调用上下文，属安全修复。
- **[#212759](https://github.com/openclaw/openclaw/pull/212759)（已关闭）**：修复 Talk 设置测试竞态。
- 待合并重点（详见第 6 节）：[#212785](https://github.com/openclaw/openclaw/pull/212785)（修复 2026.9.9 升级时更新器持有 SQLite WAL 导致的死锁，`impact:data-loss`）、[#212396](https://github.com/openclaw/openclaw/pull/212396)（超长 chat note 写入 PostgreSQL 丢失）、[#212788](https://github.com/openclaw/openclaw/pull/212788)（大规模 roster 下 transcript recall 提速）。

整体看，项目在更新可靠性、会话状态一致性、安全边界（sandbox、voice_call、backup SQL 注入面）三个方向同时推进。

## 4. 社区热点

- **[#207162](https://github.com/openclaw/openclaw/issues/207162)（23 评论，P0）**：ext4 上 SQLite WAL sidecar inode 被替换导致 B-tree 损坏与 Gateway 被 SIGKILL，数据丢失级现场事故报告，`no-new-fix-pr` 标注，尚无修复 PR。
- **[#205007](https://github.com/openclaw/openclaw/issues/205007)（20 评论）**：用户声称“设备被完全接管”，内容混杂 Go 标准库/BSD 许可证的误解，已被标记 needs-security-review / needs-info，疑似误报但需澄清安抚。
- **[#200224](https://github.com/openclaw/openclaw/issues/200224)（19 评论，P0）**：已弃用的 `agents.defaults.heartbeat` 配置在 beta 拒绝升级、在 stable 删除又重新启用心跳——升级路径进退两难，是 2026.11.5 beta 的 ux-release-blocker。
- **[#205456](https://github.com/openclaw/openclaw/issues/205456)（18 评论）**：memory provenance 机制将 MEMORY.md/USER.md 标记为不可信后，用户缺少重新建立信任的路径，反映“安全默认值 vs 用户可控性”的产品决策诉求。
- **[#140010](https://github.com/openclaw/openclaw/issues/140010)（18 评论，P1）**：Windows 睡眠唤醒后 WebSocket 重连失败 30–60 秒+，长期存在的平台顽疾。

## 5. Bug 与稳定性（按严重程度）

**P0：**
- [#207162](https://github.com/openclaw/openclaw/issues/207162) SQLite WAL inode 替换 → 数据损坏 + 崩溃循环（无 fix PR）
- [#210913](https://github.com/openclaw/openclaw/issues/210913) Google AI Ultra OAuth 被 403 access_denied（app 未验证/Testing mode）阻塞登录，ux-release-blocker
- [#211931](https://github.com/openclaw/openclaw/issues/211931) npm 安装下 Control UI 发起的更新报 no-target 失败（CLI 路径正常）——与近期多条升级失败 issue 同族
- [#203134](https://github.com/openclaw/openclaw/issues/203134) 会话卡死在 "SQLite session entry changed before lifecycle upsert"，仅重启可解
- [#140085](https://github.com/openclaw/openclaw/issues/140085) `ask_user` 工具在 Telegram 不送达且会话永久挂起

**P1：**
- [#207930](https://github.com/openclaw/openclaw/issues/207930) release/2026.12.1 缺失启动修复 #207500/#207502，main 落后已发布版本——发版流程问题
- [#196820](https://github.com/openclaw/openclaw/issues/196820) Control UI 在 `Element.getAnimations()` 中 100% CPU 死循环（macOS/Edge，回归）
- [#193028](https://github.com/openclaw/openclaw/issues/193028) 慢会话读取后网关 OOM（~5.5 GiB RSS）
- [#203121](https://github.com/openclaw/openclaw/issues/203121) 启动 schema 升级在监听端口前复制 ~33GB provider rollout 树，期间服务不可用
- [#206032](https://github.com/openclaw/openclaw/issues/206032) 无效的背景结果放置标记阻塞会话回复
- [#210520](https://github.com/openclaw/openclaw/issues/210520) / [#212040](https://github.com/openclaw/openclaw/issues/212040) 新的升级失败报告（2026.12.1 / 2026.11.3）

多数高严重度 issue 仍带 `clawsweeper:no-new-fix-pr`，但相关族系已有 PR 覆盖（如 [#212785](https://github.com/openclaw/openclaw/pull/212785) 覆盖更新期 WAL 持有问题，[#211434](https://github.com/openclaw/openclaw/pull/211434) 覆盖 automation 运行时迁移）。

## 6. 功能请求与路线图信号

可能进入下个版本的需求（已有实现/PR）：

- **本地模型拉取（UI 内）**：[#212713](https://github.com/openclaw/openclaw/pull/212713) 在 Settings > Models 中直接 `ollama pull`/`llmman pull`，对远程 Gateway 用户价值明确。
- **自动化降级为脚本执行**：[#212538](https://github.com/openclaw/openclaw/pull/212538) 将“读一个数字比阈值”的周期自动化转为脚本运行，显著省 token（作者测算每次 ~15,800 token）。
- **会话可见性分级**：[#163267](https://github.com/openclaw/openclaw/pull/163267) 同频道线程可见性 opt-in，长期在审。
- **Knowledge agent 工具精简**：[#212647](https://github.com/openclaw/openclaw/pull/212647) 将日常对话中的 41 个工具大幅缩减，等作者更新。
- 纯需求无 PR（长期路线图）：[#138990](https://github.com/openclaw/openclaw/issues/138990)（WebChat 前台运行的强制 checkpoint 与 yield）、[#189815](https://github.com/openclaw/openclaw/issues/189815)（WhatsApp 进度草稿/编辑自己消息）、[#140213](https://github.com/openclaw/openclaw/issues/140213)（多策略别名解析到同一模型）。

## 7. 用户反馈摘要

- **升级链路是最集中的痛点**：连续多日出现升级失败/回滚报告（#210520、#212040、#204816、#211931），用户对“验证通过后激活失败回滚”的模式尤其挫败。
- **长会话/大数据库用户**（重度 operator）反复遭遇 OOM、启动慢、搜索不可达冷存档（[#204970](https://github.com/openclaw/openclaw/issues/204970)），提示核心用户群在向生产级重度使用演进。
- **本地模型用户**：token 估算虚高 2 倍+（[#203594](https://github.com/openclaw/openclaw/issues/203594)）、session observer 给本地模型发裸 JSON 导致失败（[#211199](https://github.com/openclaw/openclaw/issues/211199)）。
- **多语言/多地区用户**：德语用户深召回永不触发（[#151766](https://github.com/openclaw/openclaw/issues/151766)，2 👍）、CJK 短词搜索已有 PR（[#212529](https://github.com/openclaw/openclaw/pull/212529)）。
- 正面信号：issue 报告质量普遍很高（可复现步骤、日志、环境完备），roboclaw-bot 驱动的 PR 描述规范统一，社区工程素养好。

## 8. 待处理积压

- **[#140085](https://github.com/openclaw/openclaw/issues/140085)（P0，9 月开）**：`ask_user` 在 Telegram 不送达且会话挂死，长期无修复，建议优先排期。
- **[#207162](https://github.com/openclaw/openclaw/issues/207162)（P0）**：SQLite 损坏事故，需 maintainer review + 修复方案。
- **[#142116](https://github.com/openclaw/openclaw/issues/142116)（P1，9 月开）**：Telegram lane 重启恢复卡死 300 秒，needs-info 状态 3 个月。
- **[#140161](https://github.com/openclaw/openclaw/issues/140161)（P1，9 月开）**：Windows 计划任务模式冷启动挂 5–7 分钟或静默退出。
- **[#163267](https://github.com/openclaw/openclaw/pull/163267)（XL PR，10 月开）**：waiting-on-author 状态两月+，建议跟进或关闭重开。
- **[#151178](https://github.com/openclaw/openclaw/issues/151178) / [#146311](https://github.com/openclaw/openclaw/issues/146311)**：linked-pr-open 但 stale，PR 与 issue 的连接需要维护者核对是否脱节。

**健康度小结**：吞吐健康（PR 处理 336 vs 待合并 164），但 P0 存量、发版流程偏差（#207930）与升级链路可靠性是当前三大风险点，建议下个 release 前集中收敛。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比报告 — 2026-12-05

## 1. 生态全景

个人 AI 助手/自主智能体开源生态整体处于**产品化攻坚期**：从“能用”向“可靠运行”演进，核心矛盾从功能创新转向更新链路稳定性、会话/记忆状态一致性与安全边界。生态呈“少数巨头 + 活跃挑战者”格局——OpenClaw 以巨大的 issue/PR 吞吐量主导社区注意力，Hermes Agent 等追赶者则聚焦桌面端产品化与架构演进（MCP 委托运行时、记忆压缩治理）。用户群体正从尝鲜者转向生产级重度 operator（长会话、大数据库、多消息平台接入），对可靠性、token 成本与本地模型支持提出更高要求。

## 2. 各项目活跃度对比

| 项目 | Issue 24h 更新 | Issue 关闭 | PR 24h 更新 | PR 待合并 | PR 合并/关闭 | Release | 健康度评估 |
|---|---|---|---|---|---|---|---|
| OpenClaw | 500（275 新/活跃） | 225 | 500 | 164 | 336 | 无（2026.12.1 分支有遗漏修复风险 #207930） | **整体健康但承压**：关闭/合并 > 流入，修复吞吐强；但 P0 存量（#207162 数据损坏）、升级链路失败同族问题集中 |
| Hermes Agent | 500（485 新/活跃） | 15 | 500 | 344 | 156 | canary v0.23.6（12-04，macOS ARM） | **高活跃低收敛**：PR 流质量高，但 issue 关闭率仅 3%，6-7 月 P2 积压持续膨胀 |

**关键对比**：OpenClaw 的 issue 关闭率约 45%（225/500），Hermes 仅 3%（15/500）——OpenClaw 处于“质量巩固期”，Hermes 处于“快速迭代 + 积欠债期”。两者共同点是升级/更新链路均为用户抱怨最集中的方向。

## 3. OpenClaw 在生态中的定位

- **社区规模优势明显**：issue/PR 编号已进入 21 万级（Hermes 为 16 万级），且单个热点 issue 评论量（19-23 条）与社区工程素养（可复现步骤完备、roboclaw-bot 规范化 PR 描述）均体现出更大、更成熟的贡献者基数。
- **维护资源优势**：336 PR/日的合并吞吐说明维护者审阅带宽充足，多数高严重度 issue 虽带 `no-new-fix-pr` 标记，但族系已有 PR 覆盖——形成“问题发现快、修复跟进慢半拍但不脱节”的模式。
- **技术路线差异**：OpenClaw 同时押注更新可靠性、SQLite 会话状态一致性、安全边界（sandbox、voice_call 会话来源信任化、backup SQL 注入面）三条线，是典型的“生产可靠性优先”路线；Hermes 则押注 MCP 委托运行时（turn lease + UDS 桥）与上下文压缩架构 RFC，偏“架构创新优先”。
- **短板**：升级链路（npm 安装 no-target、验证通过后回滚）、发版流程偏差（main 落后已发布版本）、平台顽疾（Windows 睡眠重连、Telegram ask_user 长期 P0）是 OpenClaw 相对生态的独特风险敞口。

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **更新/升级链路可靠性** | 两者 | OpenClaw：升级失败/回滚/死锁（#212785、#210520、#211931）；Hermes：`hermes update` 误判 gateway 状态（#164332）、systemd unit PATH 失配（#46276） |
| **长会话/上下文内存与性能** | 两者 | OpenClaw：网关 OOM 5.5GiB、33GB rollout 复制阻塞启动；Hermes：chatloop 卡死（247 skills/2.8MB 上下文 #45983）、上下文截断丢代码（#20849） |
| **本地模型支持** | 两者 | OpenClaw：UI 内 `ollama pull`（#212713）、token 估算虚高、本地模型发裸 JSON；Hermes：Qwen4-35B-A3B 目录扩展、换基座模型阻断 cron（#67490） |
| **token 成本优化** | 两者 | OpenClaw：自动化降级脚本执行省 ~15,800 token/次（#212538）；Hermes：2KB 工具输出预览降 87% 体积（#164354） |
| **安全边界与数据持久化** | 两者 | OpenClaw：SQLite WAL 损坏、memory provenance 信任路径；Hermes：MCP turn lease 委托授权、原子文件保存、DOC-CHAIN 持久化溯源 RFC |
| **消息平台适配碎片化** | 两者 | Telegram/WhatsApp/Signal/微信/Google Chat 等适配套件的版本漂移与兼容性问题集中 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 多平台个人助理运行时（WebChat/Telegram/WhatsApp）、自动化、Knowledge agent、语音 | Desktop 产品化（macOS 原生构建）、MCP 生态、skill 体系、压缩/记忆子系统 |
| 目标用户 | 远程 Gateway 重度 operator、生产级用户（大数据库、长会话） | 桌面端个人用户、本地模型玩家、多平台接入的 homelab 重度用户 |
| 技术架构 | SQLite 会话状态 + Gateway + Control UI；安全修复活跃（voice_call 信任上下文） | 委托式 MCP 运行时 + 类型化 store 重构（模块 23→16）；架构 RFC 驱动 |
| 成熟度阶段 | 稳定版/beta 双轨发版，质量巩固 | canary 渠道快速迭代，v0.24 特性开发中 |
| 突出风险 | P0 存量、发版流程、升级链路 | issue 关闭率 3%、patch 工具误编辑等安全级 P2 长期无修复 |

## 6. 社区热度与成熟度

- **快速迭代阶段**：Hermes Agent——485 条活跃 issue 更新、128 评论的架构级 RFC、桌面端/本地模型 PR 密集产出，但债务在积累（6-7 月 P2 存量未清、网关 run.py 858KB 神文件刚拆分）。
- **质量巩固阶段**：OpenClaw——关闭/合并 336 vs 待合并 164 的正向吞吐，社区正集中追踪稳定版更新链路与数据损坏问题，呈“收敛期”特征。
- **分层信号**：Hermes 的深度 RFC 讨论（记忆压缩治理）表明其社区智力密度高但决策未收敛；OpenClaw 的 issue 报告质量与 bot 驱动规范化则体现运营成熟度。

## 7. 值得关注的趋势信号

1. **“更新可靠性”正成为个人 AI 助手的头号工程问题**——两个项目不约而同遭遇升级回滚/死锁/误报，提示智能体运行时的“自更新”设计（数据迁移 + 状态库锁定 + 原子激活）是被低估的难点，值得独立抽象为框架层能力。
2. **上下文/记忆是用户痛感与架构投入的双热点**——OpenClaw 的 memory provenance、Hermes 的压缩后记忆可用性 RFC 均引发高密度讨论；上下文治理将成为下一阶段的差异化护城河。
3. **本地模型 + token 成本是刚需拐点**——UI 内模型拉取、自动化降级脚本、输出预览瘦身等 PR 均是成本敏感信号，面向本地模型的兼容性打磨（裸 JSON、token 估算）是空白机会。
4. **安全边界从“沙箱”走向“信任链”**——voice_call 会话来源信任化、MCP turn lease、memory provenance 均指向同一方向：区分模型可控输入与运行时可信上下文。
5. **用户群体向生产级演进**——OOM、大 roster、冷存档搜索、多语言召回（德语/CJK）类 issue 的涌现，说明工具选型时应重点评估长会话内存管理与国际化和多地区适配。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-05

---

## 1. 今日速览

Hermes Agent 今日保持高度活跃：过去 24 小时内 Issues 更新 500 条（新开/活跃 485，关闭仅 15），PR 更新 500 条（待合并 344，已合并/关闭 156）。项目昨日发布 canary 版本 **v0.23.6**（含 Desktop macOS Apple Silicon 构建产物），今日的 PR 流主要围绕 Desktop 端体验优化（会话性能、插件重启提示、文件保存安全）、Gateway 稳定性修复及 MCP 委托运行时架构演进。Issue 关闭率（15/500）明显偏低，老牌 P2/P3 Bug 积压持续存在，是当前项目健康度的主要隐忧。

---

## 2. 版本发布

**canary.20261204T064749Z-v0.23.6**（2026-12-04）
- 发布产物：Hermes Desktop macOS Apple Silicon（M 系列）DMG 等（详见 release 页）
- 属 canary 渠道版本，无明确破坏性变更声明；桌面端用户可通过 canary 通道自动获取
- 今日合并的多项 Desktop 修复（见下节）预计将在下一个 canary/tag 中落地

---

## 3. 项目进展

今日 PR 合并/关闭共 156 条，代表性方向如下：

**桌面端体验与性能**
- [#164354](https://github.com/NousResearch/hermes-agent/pull/164354)（OPEN）：会话初始页仅发送 2KB 工具输出预览、按需展开，长日志体积下降 87% —— 显著的性能改进方向
- [#164363](https://github.com/NousResearch/hermes-agent/pull/164363)（OPEN）：Desktop 文件保存改为「暂存后原子替换」，磁盘满/中途崩溃不再导致文件被清空
- [#164356](https://github.com/NousResearch/hermes-agent/pull/164356)（OPEN）：启用插件后正确提示「需要重启」

**Gateway / 更新机制**
- [#164332](https://github.com/NousResearch/hermes-agent/pull/164332)（OPEN）：`hermes update` 不再把 on-demand gateway 当成常驻服务或误报宕机
- [#164329](https://github.com/NousResearch/hermes-agent/pull/164329)（OPEN）：设备离线时侧边栏保留其会话列表而非误报 "No chats yet"
- [#151453](https://github.com/NousResearch/hermes-agent/pull/151453)（OPEN，Windows）：正确识别主机重启而非误判为 gateway 被杀

**架构演进**
- [#163848](https://github.com/NousResearch/hermes-agent/pull/163848)（OPEN）：委托式 MCP 引入 turn lease、授权会话适配器与 Linux UDS stdio 桥 —— MCP 安全架构的重要一步
- [#163952](https://github.com/NousResearch/hermes-agent/pull/163952)（CLOSED）：MCP 客户端 20 个全局变量替换为类型化 `MCPRuntimeStore`，模块从 23 精简到 16 —— 大幅代码清理

**本地模型生态**
- [#164330](https://github.com/NousResearch/hermes-agent/pull/164330)（OPEN）：本地模型目录新增 Qwen4 35B-A3B（含视觉与 MTP spec decode 支持）

整体看，项目正同时推进 Desktop 产品化打磨、Gateway 可靠性和 MCP 委托架构三条主线，节奏健康。

---

## 4. 社区热点

- [#143379](https://github.com/NousResearch/hermes-agent/issues/143379)（128 评论）：RFC「DOC-CHAIN SUBSTRATE'S NETWORK」—— 关于持久化记录、溯源与压缩治理的架构级讨论，是当前社区讨论密度最高的话题，涉及记忆/压缩子系统（comp/agent, tool/memory, area/compression）的长期设计。128 条评论远超其他 Issue，说明社区对「上下文压缩后记忆可用性」高度关注。
- [#45983](https://github.com/NousResearch/hermes-agent/issues/45983)（14 评论）：skill 重量级 profile 下 bg-review 与内置 Compressor 冲突导致 chatloop（约 19 轮后卡死）。
- [#54572](https://github.com/NousResearch/hermes-agent/issues/54572)（12 评论）：`patch` 工具 replace 模式下九级模糊匹配链可能在非精确匹配时编辑错误区域 —— 直接影响代码安全，用户诉求强烈。
- 信号适配器系列（[#69310](https://github.com/NousResearch/hermes-agent/issues/69310)、[#71636](https://github.com/NousResearch/hermes-agent/issues/71636)、[#32337](https://github.com/NousResearch/hermes-agent/issues/32337)）持续有反馈：health check 与 SSE 端点与上游 signal-cli-rest-api 0.100 不兼容，消息收不到。

---

## 5. Bug 与稳定性（按严重度）

**P2 / 高**
- [#54572](https://github.com/NousResearch/hermes-agent/issues/54572) patch 工具误编辑区域（文件/代码安全）— 未见专门 fix PR
- [#66255](https://github.com/NousResearch/hermes-agent/issues/66255) Gateway DB 会话恢复绕过 reset 策略，重启后会话「永生」— 未见 fix PR
- [#66429](https://github.com/NousResearch/hermes-agent/issues/66429) / [#63200](https://github.com/NousResearch/hermes-agent/issues/63200) 空 assistant 消息循环填充，导致 DeepSeek HTTP 400
- [#60388](https://github.com/NousResearch/hermes-agent/issues/60388) `max_tokens` 配置被静默丢弃，输出不受控
- [#47719](https://github.com/NousResearch/hermes-agent/issues/47719) DeepSeek 自定义 provider `api_mode` 被丢弃，缓存效率损失约 48%
- [#46276](https://github.com/NousResearch/hermes-agent/issues/46276) systemd 用户级 gateway unit 更新后 PATH 不匹配持续报过时
- [#40979](https://github.com/NousResearch/hermes-agent/issues/40979) `/model` 切换后 `context_length` 覆盖未重读 → 压缩异常
- [#67490](https://github.com/NousResearch/hermes-agent/issues/67490) 更换本地基座模型导致 cron 拒跑，本地模型用户近乎不可用

**P3 / 崩溃类**
- [#37632](https://github.com/NousResearch/hermes-agent/issues/37632) one-shot 模式退出时 SIGABRT（Honcho 内存守护线程阻塞）
- [#68682](https://github.com/NousResearch/hermes-agent/issues/68682) Holographic memory 维度不匹配导致检索管线整体崩溃
- [#34385](https://github.com/NousResearch/hermes-agent/issues/34385) Kanban DB WAL 并发索引损坏

多数长尾 P2 Bug 暂无对应 fix PR；今日活跃 PR 更多投向新功能与桌面端体验。

---

## 6. 功能请求与路线图信号

- **MCP 委托运行时**：[#163848](https://github.com/NousResearch/hermes-agent/pull/163848)（turn lease + 授权适配器 + UDS 桥）已进入 review，加上 [#163952](https://github.com/NousResearch/hermes-agent/pull/163952) 的运行时重构落地，MCP 安全委托很可能是 v0.24 的主线特性。
- **本地模型目录扩展**：[#164330](https://github.com/NousResearch/hermes-agent/pull/164330) Qwen4-35B-A3B 已提交，本地模型支持（#67490 的诉求）被持续投入。
- **文档与国际化**：[#60535](https://github.com/NousResearch/hermes-agent/issues/60535)（法语 README）、[#63339](https://github.com/NousResearch/hermes-agent/issues/63339)（补充 `transform_tool_result` hook 文档）为低成本可纳入项。
- **架构 RFC**：[#143379](https://github.com/NousResearch/hermes-agent/issues/143379) 若达成共识，将影响记忆/压缩子系统的下阶段设计。

---

## 7. 用户反馈摘要

- **痛感最强**：上下文/记忆可靠性 —— 复杂编码工作流中「灾难性代码丢失、上下文截断覆盖」（[#20849](https://github.com/NousResearch/hermes-agent/issues/20849)）是老用户反复提及的核心不满。
- **本地模型用户**（#67490）：频繁换基座模型的工作流被打断，抱怨配置耦合过重。
- **平台网关用户**：Signal（上游 API 版本漂移）、WhatsApp（设备后缀匹配）、Google Chat（bot_user_id 不解析）、微信/企业微信（open-policy 误报）—— 消息平台适配套件的碎片化兼容性问题集中。
- **重度 profile 用户**：247 skills / 2.8MB 上下文的 homelab 用户遇到 chatloop（#45983），显示规模上限场景仍待打磨。
- **正面信号**：社区参与度极高（今日 485 条活跃 Issue 更新），RFC 类深度讨论活跃，贡献者 PR 质量与文档规范（infographic、ELI5 说明）明显上乘。

---

## 8. 待处理积压（提醒维护者关注）

长期 OPEN 且持续活跃、尚无明确修复路径的高价值 Issue：

| Issue | 优先级 | 状态信号 | 说明 |
|---|---|---|---|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | 架构 RFC | 128 评论 | 急需维护方表态收敛方向 |
| [#54572](https://github.com/NousResearch/hermes-agent/issues/54572) | P2 | 12 评论，6 月至今 | patch 工具误编辑，涉及安全 |
| [#66255](https://github.com/NousResearch/hermes-agent/issues/66255) | P2 | sweeper 标记 | 会话「永生」问题 |
| [#60388](https://github.com/NousResearch/hermes-agent/issues/60388) | P2 | 7 评论 | max_tokens 静默丢弃 |
| [#67490](https://github.com/NousResearch/hermes-agent/issues/67490) | P2 | 7 评论 | 本地模型 + cron 阻断 |
| [#46276](https://github.com/NousResearch/hermes-agent/issues/46276) | P2 | wontfix 风险 | systemd PATH 更新机制 |
| [#62553](https://github.com/NousResearch/hermes-agent/issues/62553) | P2 | needs-decision | weixin/iLink open-policy 误报，决策悬置 |
| [#55138](https://github.com/NousResearch/hermes-agent/issues/55138) | 重构 | 已关闭 ✅ | gateway/run.py 神文件拆分——但 858KB 现状值得跟进 |

**建议**：今日关闭率仅 3%（15/500），建议维护团队在 canary 后安排一轮面向 6-7 月存量 P2 Bug（尤其 patch 工具、max_tokens、session 状态类）的集中清理，否则积压将随 v0.24 特性开发继续膨胀。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*