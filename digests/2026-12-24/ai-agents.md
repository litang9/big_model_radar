# OpenClaw 生态日报 2026-12-24

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-24 00:16 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-24

## 1. 今日速览

OpenClaw 今日保持高度活跃：过去 24 小时内 Issues 更新 500 条（新开/活跃 404、关闭 96），PR 更新 500 条（待合并 315、已合并/关闭 185），并发布了 2 个新版本（2026.12.19 稳定版及 2026.12.21-beta.2）。项目处于高频迭代期，主线工作集中在升级回滚安全性、消息投递可靠性和移动端体验。社区贡献者（如 @daniel-lxs、@Patrick-Erichsen、@roboclaw-bot 等）持续产出中大型修复 PR，维护者响应节奏基本跟得上，但仍有多个 P0/P1 级长期积压问题（如 WAL split-brain、Telegram 死信、onboarding 中断）等待处理。

## 2. 版本发布

### [v2026.12.21-beta.2](https://github.com/openclaw/openclaw/releases)
- **升级回滚安全**：升级失败回滚后，若已导入旧版聊天记录，用户仍可在旧版本上读取这些记录，并在重试升级时保留（关联 #230341，感谢 @daniel-lxs、@RomneyDa）
- 自动更新清理与 `openclaw update cleanup` 行为调整

### [v2026.12.19](https://github.com/openclaw/openclaw/releases)
- 升级回滚时 OpenClaw 会保留重试导入所需的聊天文件，而不是丢弃数据库中缺失的归档（#230494，关联 #230341）
- Gateway 重启后新聊天消息可正常保存（修复了消息持久化窗口问题）

**迁移注意**：两个版本都围绕“升级失败回滚后聊天数据不丢失”这一主题，说明近期升级路径存在数据风险，建议仍在旧版本的用户尽快升级到 2026.12.19+。

## 3. 项目进展

今日 PR 活动量极大（500 条更新），合并/关闭 185 条。代表性进展：

- **[#231473](https://github.com/openclaw/openclaw/pull/231473)**（已关闭）：插件无论以何种方式安装都成为其工具的默认提供方——新用户让 agent “装个插件然后搜网页”失败的根因修复，是 onboarding 体验链路的关键一环
- **[#211479](https://github.com/openclaw/openclaw/pull/211479)**（已关闭/stale）：MiniMax 官方团队提交的 MiniMax-M4 支持（1M 上下文、五档自适应思考），模型目录持续扩展
- **[#231070](https://github.com/openclaw/openclaw/pull/231070)**：切换到 Knowledge 时导入历史对话记忆（XL 级，memory-core 大功能）
- **[#230936](https://github.com/openclaw/openclaw/pull/230936)**（P1）：阻止被 session reset 取消的消息在 Gateway 重启后被发送——修复消息丢失/幽灵回复类问题
- **[#231615](https://github.com/openclaw/openclaw/pull/231615)**：修复 `openclaw doctor --fix` 在更新后把 Gateway 拖住数分钟的问题
- **[#231613](https://github.com/openclaw/openclaw/pull/231613)**（P1）：一个外部磁盘/网络盘挂起不再拖垮整个 Gateway

整体判断：项目在“可靠性硬化”（消息投递、重启恢复、资源隔离）和“新用户引导”两条主线上明显提速，为下一个稳定版做准备。

## 4. 社区热点

| Issue | 评论数 | 主题 |
|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 39 | P1：大 session 上下文读取需全量扫描 transcript 后才应用模型上下文限制，23 万事件的 Telegram session 每次快照读取耗时 19–25 秒 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 36 | P2：1 GiB 内存限制的 ARM64 主机上 Gateway 就绪后仍在首次模型响应前 OOM |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | 29 | 持久 session 以五种方式重写 prompt 前缀，实测 21.3M cache-write token，成本敏感用户的痛点 |
| [#157989](https://github.com/openclaw/openclaw/issues/157989) | 26 | P1：插件源捕获每次 CLI 命令重写 1.1–1.4 GB、每次 Gateway 启动 6.5 GB，SSD 磨损严重 |
| [#125764](https://github.com/openclaw/openclaw/issues/125764) | 17 | P1：Telegram 出站消息单次失败即永久死信，无重试、无告警，高价值消息静默丢失 |

**诉求分析**：热度最高的议题集中在三类——**长会话性能/成本**（上下文扫描、prefix cache 失效）、**低资源环境可用性**（ARM64/小内存）、**消息投递可靠性**（死信、静默丢失）。这些都是“重度自托管用户”的核心关切，说明项目用户群已从尝鲜转向生产部署。

## 5. Bug 与稳定性（按严重程度）

**P0**
- [#214616](https://github.com/openclaw/openclaw/issues/214616)：WAL sidecar 在活动连接下被替换后，Gateway 自身 SIGKILL（split-brain tripwire），checkpoint 清零三个页面 → 数据丢失风险，暂无 fix PR
- [#167072](https://github.com/openclaw/openclaw/issues/167072)：Tailscale 节点登出（NeedsLogin）导致 `tailscale serve` 失败、Gateway 启动中止并重启循环，暂无 fix PR
- [#229458](https://github.com/openclaw/openclaw/issues/229458)：Onboarding 中途取消留下残缺配置，重跑安装器永远不再提供引导（**已有修复 PR [#231468](https://github.com/openclaw/openclaw/pull/231468)**）

**P1**
- [#185578](https://github.com/openclaw/openclaw/issues/185578)（已关闭）：Gateway 堆内存只涨不降（~25 MiB/h 至 V8 上限崩溃）
- [#228360](https://github.com/openclaw/openclaw/issues/228360)：Claude CLI 在 2026.12.15/16 新会话中返回第三方使用 HTTP 400 回归，暂无 fix PR
- [#157989](https://github.com/openclaw/openclaw/issues/157989)：插件 SSD 磨损问题（见上）
- [#203897](https://github.com/openclaw/openclaw/issues/203897)：Gateway 运行中执行 `npm i -g openclaw@latest` 重启到半写入的包树（ERR_MODULE_NOT_FOUND ×5）
- [#194285](https://github.com/openclaw/openclaw/issues/194285)：Control UI 会话列表 4–10 秒（materialize 全部含归档行，limit 10000）

**P2 及其他值得关注**
- [#231110](https://github.com/openclaw/openclaw/issues/231110)：Android 端 Gateway 短暂重启后 Tailscale Serve 入口断连数小时，仅飞行模式切换可恢复
- [#225869](https://github.com/openclaw/openclaw/issues/225869)：移动端 WebChat 长回复被字面 `...(truncated)...` 截断
- [#210995](https://github.com/openclaw/openclaw/issues/210995)：Postgres 状态库下配置热重载失败（"PostgreSQL connections must run in a worker"）
- [#225171](https://github.com/openclaw/openclaw/issues/225171)：Gateway 在 cron stream 上下文就绪前重启导致该流永久停止

## 6. 功能请求与路线图信号

- **插件安装体验收紧**（[#231503](https://github.com/openclaw/openclaw/pull/231503) + 已关闭的 #231473）：展示安装卡片而非让 agent 自行安装插件/技能，带有安全边界考量，明显是维护者主导的方向，很可能进入下一版本
- **A2A 请求/回复闭环**（[#216628](https://github.com/openclaw/openclaw/issues/216628)）：跨 Gateway agent 间消息工具只返回 task id，回复永远回不到发送方 session——多 agent 协作的核心缺口，标记 needs-product-decision
- **浏览器接管与恢复**（[#202488](https://github.com/openclaw/openclaw/issues/202488)）：登录/CAPTCHA/2FA 时 agent 在聊天中求助、用户释放控制后继续，是已有浏览器共享功能的自然延伸
- **审批解析者身份**（[#171201](https://github.com/openclaw/openclaw/pull/171201)）：`onResolution` 回调传递解析者身份，安全审计场景刚需
- **msteams SharePoint 目录可配置**（[#223814](https://github.com/openclaw/openclaw/issues/223814)）：此前 issue 关闭为 stale 但只落地了一半，社区在要求收尾
- **memory/Knowledge 方向投入明显**：#231070（历史导入）、#231127（事实修正）、#231006（精确词匹配）、#225967（Scribe 分页），可视为记忆子系统的系统性补强

## 7. 用户反馈摘要

**满意点**
- 新版 beta 对升级回滚后聊天数据保留的处理获得社区感谢（多个 issue 中点名致谢贡献者）
- 官方模型厂商（MiniMax）主动提交适配 PR，说明生态吸引力和接口规范成熟度

**痛点（按出现频率）**
1. **消息静默丢失**是最高频的信任杀手：Telegram 死信（#125764）、subagent 完成通知未送达（#173650）、完成后数秒报“无法完成请求”（#199411）、Antigravity 拒绝后不查备份模型（#229150）
2. **成本与性能**：prefix cache 反复失效烧 token（#143017）、大 session 读取秒级卡顿（#185111）、Control UI 列表秒开变 4–10 秒（#194285）
3. **小内存/嵌入式部署被边缘化**：ARM64 1 GiB OOM（#192547）、CLI 硬编码内存阈值忽略 swap（#208245）
4. **移动端体验欠账**：WebChat 截断（#225869）、Android 重连（#231110）、PWA 通知降级（#219491）
5. **升级路径脆弱**：npm 半写入树（#203897）、onboarding 中断不可恢复（#229458）——好消息是这两个方向本周期均有 PR 在推进

## 8. 待处理积压（建议维护者关注）

- **[#95506](https://github.com/openclaw/openclaw/issues/95506)**（P1，自 2026-06-21，7 评论）：MCP runtime 按 session 重复创建 stdio 进程，多 session 工作负载资源翻倍——积压 6 个月，标记 maintainer + needs-product-decision
- **[#157989](https://github.com/openclaw/openclaw/issues/157989)**（P1，9 月起）：插件源捕获 SSD 磨损，needs-maintainer-review，无 fix PR
- **[#125764](https://github.com/openclaw/openclaw/issues/125764)**（P1，8 月起）：Telegram 单次失败即死信，needs-product-decision
- **[#214616](https://github.com/openclaw/openclaw/issues/214616)**（P0，12 月初）：WAL split-brain 自杀 + 数据清零，crash-loop 标签，无 fix PR
- **[#141156](https://github.com/openclaw/openclaw/issues/141156)**：Workboard 过期 claim 阻塞所有非 owner 变更，needs-security-review，无 fix PR
- **大量 stale P2**：#173650、#196248、#197354、#215528、#216473 等涉及会话状态与首 token 延迟，均为“开着但无人在推进”状态，建议做一轮批量 triage 或关闭决策，避免吞噬信噪比

---

**健康度小结**：贡献流水活跃、发版节奏稳定、回归修复响应快，整体健康；风险集中在长期未动的 P0/P1 稳定性问题与消息投递可靠性，这些是生产用户留存的关键变量。

---

## 横向生态对比

# 个人 AI 助手/智能体开源生态横向对比分析报告
**数据周期：2026-12-24 | 对比对象：OpenClaw、Hermes Agent**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**生产化冲刺阶段**：头部项目日均 Issue/PR 更新量均达 400–500 条级别，贡献者规模从数百人到 850+ 不等，显示资本与开发者注意力高度集中。两大参照项目不约而同地把工作重心从“功能扩张”转向**可靠性硬化**（消息投递、升级回滚、资源隔离）与**终端体验补课**（移动端/桌面端），这是生态从尝鲜期迈入部署期的典型信号。同时，**记忆/上下文持久化**成为架构级讨论焦点（OpenClaw 的 Knowledge 子系统、Hermes 的 Doc-Chain RFC），**成本可观测性**（token 预算、cache 计量）从边缘诉求上升为核心痛点。

---

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开/活跃 404，关闭 96） | 416（新开/活跃 363，关闭 53） |
| PR 更新（24h） | 500（待合并 315，合并/关闭 185） | 500（待合并 355，合并/关闭 145） |
| PR 处理率 | 185/500 ≈ 37% | 145/500 ≈ 29% |
| Release | 2（稳定版 + beta） | 2（v1.1.0 正式版 + canary） |
| 贡献者规模 | 数百名活跃贡献者 + 官方 bot | 850+（v1.1.0 单版本） |
| 当前阶段 | 高频迭代 + 稳定版筹备 | 大版本发布后收尾冲刺 |
| 主要风险 | P0 级稳定性积压（WAL split-brain 等无 fix PR） | 移动端新上线问题簇 + 决策积压 |
| 健康度 | 良好，回归响应快 | ⭐⭐⭐⭐½，吞吐顶级 |

两者活跃度同属第一梯队；OpenClaw 的 PR 消化率略高，Hermes 的绝对合并体量（v1.1.0 含 2,250 PR、810 issue 关闭）更惊人。

---

## 3. OpenClaw 在生态中的定位

**优势**
- **自托管/嵌入式友好度领先**：对 ARM64、小内存主机、Tailscale 远程访问的深度适配（即便仍有 OOM 等问题，问题本身说明用户群就在那里），Hermes 反而在这方面有硬限制（64K 上下文下限挡住 Ollama 轻量部署）
- **多渠道消息网关架构成熟**：Telegram、msteams 等渠道集成深，吸引了 MiniMax 等模型厂商主动提交适配 PR，接口规范性获生态认可
- **升级/回滚安全专注度罕见**：连续两个版本围绕“回滚后聊天数据不丢”，对生产用户是强信任信号

**技术路线差异**
- OpenClaw 走**常驻 Gateway + 多渠道投递**路线，核心复杂度在消息可靠性、WAL 持久化、session 生命周期
- Hermes 走**全端 App（Desktop/iOS/Android）+ provider 生态 + 插件目录**路线，核心复杂度在客户端一致性与模型接入广度

**社区规模**：Hermes 以 850+ 贡献者体量占优；OpenClaw 社区更聚焦重度自托管用户，讨论深度高（单 issue 39 条评论的成本/性能分析）。

---

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent |
|---|---|---|
| **记忆/上下文持久化与压缩** | Knowledge 切换时导入历史（#231070）、事实修正、Scribe 分页 | Doc-Chain RFC（#143379，154 评论）——压缩后保留出处 |
| **成本可观测性** | prefix cache 反复重写烧 21.3M token（#143017） | 18.7M token 事故（#91713）、cache token 不计量（#99554） |
| **长会话性能** | 23 万事件 session 读取 19–25 秒（#185111） | session 锁下 I/O 优化（#168012）、cron 会话膨胀（#14821） |
| **移动端体验** | WebChat 截断、Android 重连、PWA 通知降级 | iOS handoff 失败、Android STT 缺失、推送重复 |
| **敏感操作安全边界** | 插件安装卡片化 + 审批解析者身份（#171201） | 参数绑定确认 + Docker confinement（#164908） |
| **本地/低资源部署** | 1 GiB ARM64 OOM、swap 被忽略 | Ollama 低上下文支持（#53347） |

结论：**“记忆架构、成本护栏、长会话性能”是两个项目社区呼声最一致的三条主线**，可视为下一代个人助手的关键竞争维度。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 核心形态 | 自托管消息网关（CLI/Server），渠道接入广 | 全端应用（Desktop/移动 App），客户端体验优先 |
| 目标用户 | 重度自托管生产用户、极客、消息渠道重度依赖者 | 普通消费者 + 开发者混合，App Store 分发 |
| 架构重心 | Gateway 可靠性、WAL、多渠道投递 | Provider 层、插件生态、端侧 UI |
| 生态策略 | 模型厂商主动适配、插件安全收紧（维护者主导） | 官方插件目录扩容（recruiter、social-reader 等） |
| 弱项 | 移动端欠账、低资源边缘化风险 | 移动端新上线阵痛、远程/自托管用户“二等公民”感 |

---

## 6. 社区热度与成熟度

- **快速迭代阶段**：两者均处高位，但性质不同——OpenClaw 是**稳定版发布前的功能冲刺 + 可靠性硬化**（升级回滚、消息投递）；Hermes 是**大版本发布后的收尾与移动端扑火**。
- **质量巩固信号**：OpenClaw 的 P0/P1 长期积压（WAL split-brain、Telegram 死信积压 4–6 个月）和 Hermes 的 needs-decision 类积压（Doc-Chain、Mistral 46 👍 7 个月未决）说明两社区都面临“吞吐强、决策慢”的通病。
- 共同教训：**stale issue 信噪比**（OpenClaw 大量开着无人推进的 P2；Hermes 最老积压 8 个月+），批量 triage 是维护者共同待办。

---

## 7. 值得关注的趋势信号

1. **消息投递可靠性 = 信任底线**：OpenClaw 的 Telegram 死信、幽灵回复与 Hermes 的推送重复、handoff 失败，都说明“消息静默丢失/失真”是用户流失第一杀手——agent 框架的下一轮竞争在投递层，不在模型层。
2. **成本护栏成为标配需求**：18.7M token 事故与 21.3M cache-write 浪费表明，session 级 token 预算、cache 友好的 prompt 结构（避免前缀重写）应进入框架默认设计。
3. **记忆子系统架构化**：Doc-Chain RFC 154 条评论的热度证明“压缩后可追溯、agent 可重读”是社区共识方向；简单 RAG 已不满足需求。
4. **本地/低资源部署被系统性忽视**：两个项目都有轻量部署用户被硬限制或 OOM 边缘化的抱怨，是尚未饱和的差异化机会。
5. **移动端是新增摩擦面**：12 月两款 App 集中上线后问题簇爆发，说明“桌面优先”架构向移动延伸时，重连 reconcile、STT、通知去重这些基建问题会集中显现。
6. **安全边界从可选到必选**：插件安装卡片化、参数绑定审批、confinement 策略，两项目同步收紧，预示 agent 权限治理将成为框架竞争力指标。

**对开发者的建议**：若做生产自托管集成，OpenClaw 的渠道网关与回滚安全更成熟，但需规避 P0 积压场景（WAL、死信）；若面向终端用户产品，Hermes 的端侧生态领先，但 v1.1.0 超大规模升级需谨慎备份。通用方向上，投递可靠性 + 成本护栏 + 记忆架构是未来 6–12 个月的胜负手。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-24 | 数据周期：过去 24 小时 | 来源：NousResearch/hermes-agent**

---

## 1. 今日速览

项目正处于 **v1.1.0（The Marquee Release）发布后的高活跃期**：过去 24 小时 Issue 更新 416 条（新开/活跃 363，关闭 53），PR 更新 500 条（待合并 355，已合并/关闭 145），另有 2 个新版本（含正式版 v1.1.0 与 canary 构建）。v1.1.0 自 v1.0.0 以来累计约 9,880 commits、2,250 合并 PR、850+ 贡献者，体量惊人，显示这是一个超大规模、高度活跃的开源智能体项目。当前工作重心集中在 Desktop/移动端体验打磨、Windows/SSH/Docker 兼容性修复和插件生态扩充上。

---

## 2. 版本发布

### 🎉 v1.1.0 — The Marquee Release（2026-12-23）
- **链接**：https://github.com/NousResearch/hermes-agent/releases
- **规模**：~9,880 commits · ~2,250 merged PRs · ~12,850 files changed · ~993,000 insertions / ~435,000 deletions · **~810 issues closed** · 850+ 贡献者
- 官方定调为 "The Marquee Release"，即 v1.0 "登上 Olympus" 之后的旗舰级大版本
- ⚠️ 12,850 个文件变更属超大规模升级，**强烈建议用户升级前备份 profile/session 数据**，并关注从 v1.0.x 升级后的行为差异（今日多个 Issue 反映 1.0 → 1.1 过渡期问题，见第 5 节）

### canary.20261223T203905Z-v1.1.0（2026-12-23）
- 提供 Hermes Desktop 多平台构建（macOS Apple Silicon DMG 等），适合希望快速尝鲜的用户；正式升级建议走稳定版通道

---

## 3. 项目进展

今日 145 条 PR 被合并/关闭，重点包括：

- **会话存储性能优化里程碑**：[#168012](https://github.com/NousResearch/hermes-agent/pull/168012)（已关闭）将最后 9 处生产环境 `SessionStore._lock` 下的存储 I/O 移出锁外，allowlist 清零并配 ratchet 测试防回退——#164660 计划的重要一步
- **桌面端体验修复**：[#175504](https://github.com/NousResearch/hermes-agent/pull/175504)（已关闭）修复 Tab 键补全 composer 幽灵建议（HADESK-520）
- **SSH 远程执行修复**：[#175503](https://github.com/NousResearch/hermes-agent/pull/175503)（已关闭）将 remote marker gate 改经 stdin 传递，解决 macOS 下 argv 大小限制，随后以 [#175505](https://github.com/NousResearch/hermes-agent/pull/175505)（开放）迭代
- **Docker 安全加固**：[#164908](https://github.com/NousResearch/hermes-agent/pull/164908)（已关闭）在 cgroup 网络下强制执行 network/pull/confinement 策略
- **插件目录持续扩容**（均已合并）：
  - [hermes-recruiter 0.1.7](https://github.com/NousResearch/hermes-agent/pull/174802)
  - [holographic 0.57.0](https://github.com/NousResearch/hermes-agent/pull/174155)（新增 `compact_tools`，工具描述从 9.1KB 压到 2.4KB）
  - [hermes-dreaming 3.16.1](https://github.com/NousResearch/hermes-agent/pull/174719)
  - [hermes-social-reader](https://github.com/NousResearch/hermes-agent/pull/172691)（免账号读取 X/Reddit/HN/Bluesky 等，社区反响值得关注的生态补充）

**评估**：合并节奏（145/500 ≈ 29% 处理率）配合 810 个 issue 在 v1.1.0 中关闭，项目消化速度健康，处于发布后的收尾冲刺期。

---

## 4. 社区热点

| Issue | 评论 | 👍 | 核心诉求 |
|---|---|---|---|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) RFC: Doc-Chain Substrate 网络（读取/治理/压缩） | **154** | — | 重量级 RFC：要求持久记录在压缩后保留出处、agent 重读而非让用户复述。触及记忆/压缩子系统架构，社区激烈讨论中 |
| [#10421](https://github.com/NousResearch/hermes-agent/issues/10421) Turn 级实时时间上下文 | 30 | 10 | Agent 缺少稳定的"now/today"感知，需工具调用才知当前时间——基础体验缺口 |
| [#38519](https://github.com/NousResearch/hermes-agent/issues/38519) Windows Desktop 仅装前端 | 30 | **52** | 远程部署场景：agent 在另一台机器，希望 Windows 支持纯前端安装 |
| [#20859](https://github.com/NousResearch/hermes-agent/issues/20859) 支持 Mistral 作为 LLM 提供商 | 21 | **46** | 社区对 Mistral 原生集成的强烈呼声，voice 模型已集成但 LLM 未接入 |
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) iOS GPT-Live 无 agent handoff | 26 | 12 | iOS 官方 App 音频可听但任务从未到达 Hermes 会话——新发布移动端的高优先级 bug |

**解读**：Doc-Chain RFC（154 条评论）是社区对**记忆与上下文持久化**的核心关切；移动端（iOS/Android）自 12/16 App 上架后集中爆发问题，是当前最大的用户摩擦面。

---

## 5. Bug 与稳定性（按严重度）

**P1**
- [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) iOS GPT-Live：音频正常但 agent handoff 失败（无效 session 值）｜暂无关联 fix PR
- [#171171](https://github.com/NousResearch/hermes-agent/issues/171171) App Store 版覆盖 TestFlight 后**推送通知重复投递**｜暂无 fix PR

**P2**
- [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) Android 语音消息以纯文件附件送达，**从不走 STT**｜暂无 fix PR
- [#160581](https://github.com/NousResearch/hermes-agent/issues/160581) 移动端已完成的会话仍显示"运行中"计时器不停（截图达 9:08:52）——客户端缺重连 reconcile
- [#174125](https://github.com/NousResearch/hermes-agent/issues/174125) 无 AVX 的 x86-64 CPU 上 `hermes update` 桌面构建 SIGILL——Electron extract-zip 依赖问题，标注 cause/upstream（上游 Electron 问题）
- [#30708](https://github.com/NousResearch/hermes-agent/issues/30708) BlueBubbles 适配器无入站去重 → 单条 iMessage 处理两次 + 双会话
- [#99554](https://github.com/NousResearch/hermes-agent/issues/99554) `/v1/runs` usage 报告含缓存 token 的 input_tokens，cached token 从不报告（计费准确性）

**已有修复进行中（fix PR 开放）**：
- Windows 文件/搜索可移植性 + Git Bash 延迟初始化：[#175406](https://github.com/NousResearch/hermes-agent/pull/175406)
- WezTerm Ctrl+Backspace 删词：[#175456](https://github.com/NousResearch/hermes-agent/pull/175456)
- Linux 打包版 Ozone hint 失效：[#175281](https://github.com/NousResearch/hermes-agent/pull/175281)
- macOS cron 不可解码 context_from 文件：[#135979](https://github.com/NousResearch/hermes-agent/pull/135979)

**已关闭**：[#133421](https://github.com/NousResearch/hermes-agent/issues/133421)（桌面浏览器前台 guard 误拒聚焦会话）

---

## 6. 功能请求与路线图信号

- **敏感操作审批增强**（[#173053](https://github.com/NousResearch/hermes-agent/issues/173053)）：一次性、参数绑定的确认 + 完整操作预览——安全方向的高价值需求，与已有 Docker confinement PR 趋势一致
- **Ollama 低上下文支持**（[#53347](https://github.com/NousResearch/hermes-agent/issues/53347)）：允许 context_length < 64K（改为警告而非硬失败），利好轻量本地部署
- **会话级累计 token 预算**（[#91713](https://github.com/NousResearch/hermes-agent/issues/91713)）：源于真实事故（5 小时烧 18.7M token），与 [#99554](https://github.com/NousResearch/hermes-agent/issues/99554) 计量 bug 一同指向**成本可观测性**是下版本热点
- **Cron 命名/可恢复会话**（[#14821](https://github.com/NousResearch/hermes-agent/issues/14821)）：高频定时任务造成会话膨胀（20 分钟一跑 = 72 会话/天）；相关修复 [#135979](https://github.com/NousResearch/hermes-agent/pull/135979) 已在路上，落地概率较高
- **Mistral 提供商**（[#20859](https://github.com/NousResearch/hermes-agent/issues/20859)，46 👍）：呼声大、实现门槛低，是候选热点；注意 [#171914](https://github.com/NousResearch/hermes-agent/pull/171914)（作者 teknium1，核心维护者）正在修 fallback provider，说明 provider 层在活跃重构中
- **`before_final` 通用钩子**（[#101910](https://github.com/NousResearch/hermes-agent/issues/101910)）：为记忆/策略插件提供流式响应前的确定性拦截点，插件生态的核心基建

---

## 7. 用户反馈摘要

**满意点**
- 插件生态活跃（social-reader、holographic compact_tools 等），"免账号读社媒"这类免费能力受欢迎
- App Store 版保留 TestFlight 的服务器配置与登录，迁移体验好
- 项目对 issue 报告响应快，多个 bug 在报告数日内即出现 fix PR

**痛点**
- **移动端是当前最大不满来源**：iOS/Android 五个独立 bug（handoff、STT、推送重复、会话状态失真、UI 不一致 [#171199](https://github.com/NousResearch/hermes-agent/issues/171199)）
- **自托管 + 远程网关用户**感到二等公民待遇：仅装前端（[#38519](https://github.com/NousResearch/hermes-agent/issues/38519)）、隐藏本机网关（[#96532](https://github.com/NousResearch/hermes-agent/issues/96532)）均未满足
- **成本失控焦虑**：18.7M token 事故（#91713）、cache token 不计量（#99554）让重度用户要求预算护栏
- **本地/轻量部署被硬性限制**：64K 上下文下限挡住 16GB MacBook + Ollama 用户
- **Skills 不自动触发**（[#4589](https://github.com/NousResearch/hermes-agent/issues/4585)）：用户必须显式 `/skill-name`，违反直觉

---

## 8. 待处理积压

以下高互动 Issue 长期开放（部分超 6 个月），建议维护者关注：

- [#143379](https://github.com/NousResearch/hermes-agent/issues/143379)（10/23 创建，154 评论）：Doc-Chain RFC，架构级讨论需正式决策（needs-decision）
- [#10421](https://github.com/NousResearch/hermes-agent/issues/10421)（4/15 创建）：turn 级时间上下文，8 个月未决
- [#38519](https://github.com/NousResearch/hermes-agent/issues/38519)（6/03 创建，52 👍）：Windows 纯前端安装
- [#20859](https://github.com/NousResearch/hermes-agent/issues/20859)（5/06 创建，46 👍）：Mistral 提供商
- [#30708](https://github.com/NousResearch/hermes-agent/issues/30708)（5/23 创建）：BlueBubbles 去重缺失，双会话属数据完整性风险
- [#8512](https://github.com/NousResearch/hermes-agent/issues/8512)（4/12 创建）：macOS IPv6 localhost 静默失败——**最老积压**，8 个月+
- [#4589](https://github.com/NousResearch/hermes-agent/issues/4589)（4/02 创建）：Skills 不自动触发
- 长期 PR：[#162135](https://github.com/NousResearch/hermes-agent/pull/162135)（12/01）Bedrock 定价修复（salvage 自旧 PR），[#141870](https://github.com/NousResearch/hermes-agent/pull/141870)（10/20）secondary profile 状态显示

---

**健康度小结**：⭐⭐⭐⭐½ —— 850+ 贡献者、日处理 145 PR 的吞吐量属顶级水准；短板集中在移动端质量（新上线阵痛）和 needs-decision 类决策积压。v1.1.0 后若能集中扑灭 iOS/Android 问题簇并推进 provider/计费改进，项目将进入新一轮上升通道。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*