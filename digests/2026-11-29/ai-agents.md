# OpenClaw 生态日报 2026-11-29

> Issues: 329 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-11-29 01:14 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目日报 — 2026-11-29

## 1. 今日速览

OpenClaw 今日继续保持高度活跃：过去 24 小时 Issue 更新 329 条（新开/活跃 202，关闭 127），PR 更新 500 条（待合并 315，已合并/关闭 185），并发布了新版本 **v2026.11.11**（134 commits / 100 PRs / 40 位贡献者）。社区讨论焦点集中在**更新/升级路径的可靠性**（Doctor、package-swap、Gateway 停机时间）与**资源占用**（ARM64 内存、SQLite 性能）。此外，今日出现了多个与 "2026-11-29 UTC 到期的 Doctor 迁移注册表" 相关的 CI 阻塞问题，维护者已快速响应提交修复 PR。整体看，项目吞吐量大、响应迅速，健康度良好，但升级链路的 P0/P1 问题持续积累，值得高度关注。

## 2. 版本发布

### v2026.11.11（[Release](https://docs.openclaw.ai/releases/20)）

- **规模**：134 commits · 100 pull requests · 40 contributors
- **发布说明**：Release notes 与 changelog 内容一致（docs-v1 格式）
- **关注点**：本版本的变更主体延续了近期对更新路径、Doctor 修复和 Gateway 稳定性的投入。结合 #204775（更新路径设计文档）判断，这是更新机制重构落地后的一个常规迭代版本。
- **迁移注意**：v2026.11.11 之后，**2026-11-29 UTC 起多项 Doctor 兼容迁移记录到期**（`removeAfter: 2026-11-29`），相关注册表状态需配套更新（见 PR #207854 / #207865 / #207863）。旧版本升级到最新版时若遇到 Doctor 相关报错，请先检查是否踩中已知的迁移/WAL 验证问题（见 #197083）。

## 3. 项目进展

今日已合并/关闭的代表性 PR（185 条合并/关闭总量中）：

- **#207756**（已关闭）[fix: let updates back up deeply nested databases](https://github.com/openclaw/openclaw/pull/207756)：修复深度嵌套状态目录导致更新备份 SQLite 打开失败的问题，更新恢复改用短文件名——直接改善升级路径可靠性。
- **一批 CI/测试治理 PR 进入"ready for maintainer look"状态**：#207854（unblock CI 不丢升级修复）、#207865（过期 Doctor 迁移标记为 removal-pending）、#207862（慢 runner 上 history-worker 测试失败）、#207847/#207859（跨时区/午夜边界测试稳定性）、#207861（queued-image 消息 ID 抖动）。
- **质量提升专项**：@vincentkoc 系列清理 PR（#207848、#207855、#207699、#207860、#207866）移除大量未使用的测试 fixture 默认值，覆盖约 250 个测试用例。
- **安全加固**：#207698 [test(auth): assert SecretRef plaintext is absent from storage](https://github.com/openclaw/openclaw/pull/207698) —— 验证 SecretRef 明文不落盘，配合 Issue #76493 的诉求。
- **待合并的重要功能**：#206321（Talk 挂断后保持 agent 任务继续执行，P1，compatibility 风险）、#207846（Memory Wiki 允许 agent 注册 Markdown 源）、#207849/#207266（Knowledge 学习 Google Calendar / Gmail，XL 级）。

**整体评估**：项目以每日约 185 个 PR 合并/关闭的速度推进，今日重心明显偏向 CI 稳定性与升级路径加固——这与当前社区最痛的问题方向一致，方向正确。

## 4. 社区热点

评论数最多的活跃 Issue：

| Issue | 评论 | 主题 |
|---|---|---|
| [#204775](https://github.com/openclaw/openclaw/issues/204775) | 71 | 更新路径设计文档（状态、所有权与计划）——**今日最热**，维护者 @obviyus 牵头的 main 分支更新机制总设计 |
| [#197083](https://github.com/openclaw/openclaw/issues/197083) | 41 | P0：11.3 升级后 Doctor WAL 验证失败，更新半途而废，无法回滚 |
| [#178359](https://github.com/openclaw/openclaw/issues/178359) | 33 | P1：`doctor --fix --non-interactive` 空转 15+ 分钟无输出（macOS） |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 30 | ARM64 1 GiB 内存限制下 Gateway 启动后 OOM |
| [#200756](https://github.com/openclaw/openclaw/issues/200756)（已关闭） | 22 | Windows beta.2→beta.4 更新 package-swap 失败（main 上不复现） |
| [#50093](https://github.com/openclaw/openclaw/issues/50093) | 21 | P1：WhatsApp 重连后丢失窗口期消息（长期 open，🐚 platinum hermit） |

**分析**：讨论热度几乎全部聚集在**"更新/升级是否可靠"**这一主题上——#204775 的 71 条评论说明社区对升级设计透明化有强烈诉求，而 #197083/#200756/#203442 等一连串具体故障案例为该设计提供了输入。这是典型的"设计讨论 + 高压修复"并行状态。

## 5. Bug 与稳定性（按严重程度）

**P0 — 发布阻塞级：**
- [#197083](https://github.com/openclaw/openclaw/issues/197083) 升级后 Doctor WAL 验证失败、状态迁移后拒绝回滚、外部插件半激活。**无新 fix PR**（clawsweeper:needs-maintainer-review）。
- [#190563](https://github.com/openclaw/openclaw/issues/190563) 回归：无法恢复暂停的 Codex 会话（provider review 与原生线程不匹配）。**无 fix PR**，已提请安全审查。
- [#201468](https://github.com/openclaw/openclaw/issues/201468) macOS 启动告警给出泛化的凭证恢复指引（bundled CLI 拒绝旧 Gateway 的 schema 迁移）。有 linked PR。
- [#201472](https://github.com/openclaw/openclaw/issues/201472) 无 processNamespace 的死锁文件阻塞 Doctor 维护并回滚 2026.11.5 更新。等待产品决策。

**P1 — 高影响：**
- [#178359](https://github.com/openclaw/openclaw/issues/178359) Doctor 修复准备阶段空转 15+ 分钟（crash-loop 影响）。
- [#181432](https://github.com/openclaw/openclaw/issues/181432) 2026.10.5 基线内存暴涨至 ~1.9 GB + SQLite 事务超时（ARM64）。
- [#181662](https://github.com/openclaw/openclaw/issues/181662) npm 更新期间 Gateway 停机 ~19 分钟，且每个版本都在变长。
- [#203442](https://github.com/openclaw/openclaw/issues/203442) 升级激活时 Doctor 报 "Plugin deepseek Doctor source must be prepared"。

**P2 — 值得关注：**
- [#192547](https://github.com/openclaw/openclaw/issues/192547) ARM64 1 GiB 限制下 OOM 崩溃循环。
- [#200781](https://github.com/openclaw/openclaw/issues/200781) Control UI 侧栏只渲染 agent 分组、无 session 行。
- [#181084](https://github.com/openclaw/openclaw/issues/181084) 35k 事件/228 MB 超大会话导致秒级 SQLite 快照读取，`sessions compact` 失败。

**汇总判断**：升级链路 Bug 数量多且多数尚无 fix PR，是当前项目最大的稳定性风险面。

## 6. 功能请求与路线图信号

结合已有 PR 联动，以下需求有落地信号：

- **#76493**（mcp.servers[].env 支持 SecretRef，👍 6）：PR [#207698](https://github.com/openclaw/openclaw/pull/207698) 已在加固 SecretRef 存储测试，且标签含 linked-pr-open——**大概率近期落地**。
- **#207266 / #207849**（Knowledge 从 Gmail / Google Calendar 学习）：两个 XL 级 PR 已提交（作者 @jalehman），Knowledge 数据源扩展是明确的路线图方向。
- **#138990**（WebChat 前台运行的强制检查点与让步）：与 #206321（Talk 结束后保持任务运行）在"长任务生命周期控制"主题上呼应，属同一产品方向。
- **#170997**（memory FTS 的 CJK bigram 分词器，中文用户刚需）：已 linked-pr-open，对中文社区是重要改进。
- **#130247**（cron 任务支持 --until/--max-runs）：PR [#201283](https://github.com/openclaw/openclaw/pull/201283) 正在 UI 中展示可选运行限制，**纳入下一版本可能性高**。
- **#92473**（模型回退提示泄漏到用户渠道）：等待产品决策，无 PR。

## 7. 用户反馈摘要

- **最大痛点：升级即冒险**。多位用户报告从 11.x 升级到 beta/正式版触发不同失败（WAL 验证、package-swap、插件 Doctor 源未准备），失败后状态不一致、回滚被拒（`state-migrated-no-rollback`），显著削弱升级信心。
- **资源受限设备体验差**：ARM64/小内存主机用户反复遭遇内存暴涨与 OOM（#181432、#192547、#163107 HEIC 每次失败泄漏 250–400 MB）。
- **长会话与消息可靠性**：超长会话性能劣化（#181084）、WhatsApp 掉线消息永久丢失（#50093）、webchat 重复回复（#177210、#179003）是自托管重度用户的共性抱怨。
- **正面信号**：问题分类/评级体系（clawsweeper 标签、issue-rating）运转成熟，机器人辅助提交的 Issue 质量高、附测量数据；多位贡献者（@vincentkoc、@vyctorbrzezowski、@obviyus）在持续小步高频推进；#200756 关闭时标注"main 上不复现"，说明修复已生效。
- **开发者体验**：今日多个 CI 抖动在数小时内即有修复 PR 提出，维护者响应速度是项目亮点。

## 8. 待处理积压

提醒维护者关注的长期未决事项：

- [#50093](https://github.com/openclaw/openclaw/issues/50093)（P1，3 月开）：WhatsApp 掉线消息回填——8 个月未修，message-loss 级别影响。
- [#65624](https://github.com/openclaw/openclaw/issues/65624)（P1，4 月开）：Mattermost slash command 明文回调 URL 暴露可复用令牌（CVSS 8.6/10 High）——**安全类积压，建议优先**。
- [#76493](https://github.com/openclaw/openclaw/issues/76493)（5 月开，👍 6）：SecretRef schema 支持，已有安全审查与 PR 信号，宜尽快收口。
- [#178359](https://github.com/openclaw/openclaw/issues/178359) / [#178373](https://github.com/openclaw/openclaw/issues/178373)：Doctor 空转与 agent 循环无预算问题，均带 needs-maintainer-review 超过一个月。
- **stale 集群风险**：热门榜中约 1/3 的 Issue 已标 stale（如 #138990、#130247、#181084），其中多个仍有真实用户痛点，建议在批量关闭前人工复核。
- **CI 基础设施**：Doctor 依赖注册表到期类问题（#207865）建议建立提前告警，避免再出现"到期日当天全量 PR 变红"的情况。

---

*数据来源：GitHub Issues/PRs 过去 24 小时更新记录。链接均指向 openclaw/openclaw 仓库。*

---

## 横向生态对比

# 个人 AI 助手开源生态横向对比分析 — 2026-11-29

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正处于**高速迭代与规模化落地并行**的阶段：两个头部项目日均合计处理 Issue 更新 745 条、PR 更新 1000 条，且均保持 35%+ 的 Issue 关闭率，说明真实生产用户（自托管、多 profile、always-on 部署）已成主流。技术重心正从“功能堆叠”转向**运行时基础设施的可靠性**——升级链路、会话状态、资源占用是当前最痛的三大主题。同时，**插件化/目录化架构**（Hermes 插件目录、OpenClaw 平台组件外迁）和**记忆/知识子系统**（Memory Wiki、Doc-Chain RFC、FTS 分词）成为明确的下一阶段竞争焦点。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 329（新开/活跃 202，关闭 127） | 416（新开/活跃 265，关闭 151） |
| PR 更新（24h） | 500（待合并 315，合并/关闭 185） | 500（待合并 263，合并/关闭 237） |
| 最新 Release | v2026.11.11（134 commits / 100 PRs / 40 贡献者） | v0.23.5 稳定版（打包 ~338 PR，次日 canary） |
| Issue 关闭率 | ~39% | ~36% |
| 健康度评估 | 高吞吐、响应快（CI 抖动数小时内修复）；**升级链路 P0/P1 持续积累** | 高合并率、发布节奏稳定；**统一网关收尾质量 + Windows 数据安全 P0 风险** |
| 质量治理特色 | clawsweeper 分类/评级标签体系运转成熟 | canary 渠道 + 插件目录版本上限校验 |

两项目吞吐量级相当，均为日合并 ~200 PR 级别的头部项目。

## 3. OpenClaw 在生态中的定位

**优势**：
- 质量治理成熟度突出：问题评级（P0/P1/P2）、issue-rating、机器人辅助提交（Issue 附测量数据）形成体系化闭环；
- 维护者响应速度是亮点：Doctor 迁移注册表到期当天即有 CI 解锁 PR（#207854/#207865）；
- 升级路径重构有总设计文档牵引（#204775，71 条评论），架构决策透明化程度高于同行。

**技术路线差异**：
- OpenClaw 采用 **Doctor 机制 + Gateway + SQLite 状态目录**的自愈式更新架构，代价是升级链路复杂、故障面大；
- Hermes 采用**统一网关单进程 + 插件目录生态**路线，代价是合并后长尾 Bug 多（#143547 90 条评论）但生态扩展速度快（Cron Control、uniichat-recall 等插件持续上架）。

**社区规模**：两项目 Issue/PR 编号量级相近（OpenClaw 已达 20 万+，Hermes 16 万+），均为超大社区；OpenClaw 单版本 40 位贡献者、维护者-贡献者分工清晰；Hermes 企业级重度用户（80+ profile、Kanban 并发）信号更强。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 共同诉求 |
|---|---|---|---|
| **升级/更新可靠性** | #204775 总设计、#197083 WAL 验证失败、#181662 Gateway 停机 19 分钟 | #147938 state.db 误判覆盖数据、#122402 原生构建失败、用户呼吁 `hermes update` 可退出 | 自托管场景下“升级即冒险”是两社区最大共识痛点，且均出现数据丢失级案例 |
| **记忆/知识子系统** | Memory Wiki（#207846）、Google Calendar/Gmail 学习（XL PR）、CJK bigram 分词 | Doc-Chain RFC（83 评论，压缩后可持久化溯源）、记忆限额（#5320）、uniichat-recall 插件 | 记忆持久化 + 多数据源接入是双方下一阶段路线图核心 |
| **长任务生命周期** | Talk 挂断后任务继续（#206321）、WebChat 检查点（#138990）、cron --until（#130247） | Kanban/cron 调度可靠性（#145022、#119070、#160953） | “agent 后台自主跑长任务”的调度与容错需求旺盛 |
| **资源/小内存设备** | ARM64 1 GiB OOM（#192547）、内存暴涨至 1.9 GB（#181432） | 内存压力阈值配置化（#90713）、Windows bytecode 开销（#161266 已修） | always-on 部署下的资源占用是自托管刚需 |
| **Windows 支持** | #200756 package-swap 失败 | ACL 破坏（#138974）、state.db（#147938）、Defender 瓶颈 | 两项目 Windows 用户均受苦明显，Windows 是共同的第二优先平台 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 自愈式更新（Doctor）、安全加固（SecretRef 不落盘）、消息通道可靠性（WhatsApp） | 多后端统一网关、Kanban/cron 自动化编排、插件目录生态 |
| 目标用户 | 自托管技术型用户、资源受限设备（ARM64）、中文用户（CJK FTS） | 重度生产/企业用户（多 profile、Keycloak OIDC、反代 dashboard）、Windows Desktop 用户 |
| 架构 | Gateway + SQLite 状态目录 + Doctor 迁移注册表 | 单一网关进程 + profile 路由 + 插件运行时 |
| 分发 | 待确认细节 | 多渠道：CLI/MS Store/Docker/Hermes Cloud + canary |
| 生态策略 | 平台能力内聚，安全优先 | 内置组件外迁插件化（v0.23.6 移除 Feishu/DingTalk），生态开放度高 |

## 6. 社区热度与成熟度

两项目均已过“功能扩张期”，处于**快速迭代 + 质量巩固并行**阶段，但侧重点不同：

- **OpenClaw**：偏向**质量巩固期**——今日工作重心（CI 稳定性、升级加固、250 个测试 fixture 清理、SecretRef 安全测试）显示投入向可靠性倾斜；同时 P0/P1 升级 Bug 多数无 fix PR，风险敞口仍在累积。
- **Hermes Agent**：偏向**快速迭代期**——日合并 237 条、插件目录高频扩充、v0.24.0 整理中；但统一网关合并的后遗症（会话状态类 Bug 集中爆发）表明处于“重构收尾”阶段，P0 #147938 近一个月无分派是治理短板。

**热度分层**：最热议题均为架构级长帖（OpenClaw #204775 71 评论 vs Hermes #143547 90 评论、#143379 83 评论），显示两社区均已进入“架构讨论 + 高压修复”的成熟期形态，而非早期需求发散。

## 7. 值得关注的趋势信号

1. **“升级可靠性”将成为个人 AI 助手的差异化护城河**：两社区数据丢失级案例（OpenClaw `state-migrated-no-rollback`、Hermes 快照覆盖健康数据）说明状态迁移是最危险路径。对开发者启示：升级链路应被视为 P0 功能而非运维细节，原子化 + 可回滚 + 事前校验应内建。
2. **记忆/溯源架构是下一个竞争高地**：Doc-Chain RFC（83 评论）与 Memory Wiki/多源学习几乎同期涌现，行业共识正从“上下文压缩”转向“压缩后可持久化、可溯源的记忆层”。
3. **插件化拆分是明确行业方向**：Hermes 移除内置 Feishu/DingTalk、OpenClaw 插件 Doctor 源问题，均指向“核心瘦身 + 生态目录”架构；插件开发者需关注版本上限、兼容迁移等治理机制。
4. **后台自主执行（Kanban/cron/长任务）黏性最高**：Hermes 用户“踩坑后仍坚持使用”，OpenClaw 的 Talk 挂断继续执行属 P1——agent 的后台化、任务生命周期控制（检查点、运行限额、让步）是真实留存功能。
5. **Windows 与资源受限设备是被低估的市场**：双方 Windows/ARM64 问题扎堆且用户活跃，率先做好这两个平台的项目可获取显著增量。
6. **机器人辅助 Issue 治理（评级标签、附测量数据）显著提升社区质量**，值得中大型开源项目借鉴；同时 stale 集群批量关闭前的人工复核（OpenClaw 约 1/3 热门 Issue 已标 stale）需建立流程，避免误伤真实痛点。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-11-29

## 1. 今日速览

Hermes Agent 今日保持高度活跃：过去 24 小时共处理 **416 条 Issue 更新**（新开/活跃 265，关闭 151，关闭率约 36%）和 **500 条 PR 更新**（待合并 263，合并/关闭 237），合并吞吐量非常可观。昨日连续发布 **v0.23.5 稳定版**及对应 canary 构建，将 v0.23.4 以来约 **338 个 PR** 打包为稳定发布。当前工作重心集中在统一网关架构的收尾修复、插件目录生态扩充（多个新插件上架），以及 Windows 安装/更新链路的性能优化。整体健康度：高活跃、高合并率，但统一网关合并后遗留的会话状态类 Bug（P1 级）仍在持续暴露，需重点关注。

## 2. 版本发布

### v0.23.5（2026-11-27 稳定版）
- **性质**：Patch 发布，将 v0.23.4 以来 **~338 个已合并 PR** 汇总为稳定版本。
- **分发渠道**：GitHub Release（CLI 与安装器）、Microsoft Store 应用、Docker、Hermes Cloud。
- **破坏性变更信号**：注意 [#161300](https://github.com/NousResearch/hermes-agent/pull/161300) —— 下一版本 **v0.23.6 将移除核心内置的 Feishu/DingTalk 平台支持**，插件目录已开始加版本上限（`<0.23.6`）。依赖 hermes-tag 或内置 Feishu/DingTalk 的用户应在升级 0.23.6 前确认插件迁移状态。
- 完整 curated 变更说明将随 **v0.24.0** 发布。

### canary.20261128T064458Z-v0.23.5（2026-11-28 金丝雀版）
- 持续交付渠道，附带各平台 Desktop 下载（macOS Apple Silicon DMG 等）。

## 3. 项目进展

今日合入/关闭的代表性 PR（总合并/关闭 237 条）：

**性能与安装体验**
- [#161310](https://github.com/NousResearch/hermes-agent/pull/161310)：默认插件安装改为单 PM worker per pass，**80 个 profile 的安装时间从 11.6 分钟降至 3.6 分钟**（3.2 倍提速）。
- [#161266](https://github.com/NousResearch/hermes-agent/pull/161266)（已合并）：Windows 上跳过 `uv sync --compile-bytecode`，消除 30–100 秒 Defender 瓶颈和 ~225 MiB 冗余 `.pyc`。
- [#161297](https://github.com/NousResearch/hermes-agent/pull/161297)（已合并）：修复插件目录 CI 的版本上限校验逻辑。

**插件生态扩充**
- [#161312](https://github.com/NousResearch/hermes-agent/pull/161312)：新增 **Cron Control v0.3.0**（Windows Desktop cron 管理面板）。
- [#161309](https://github.com/NousResearch/hermes-agent/pull/161309)：新增社区记忆提供者插件 **uniichat-recall**。
- [#161311](https://github.com/NousResearch/hermes-agent/pull/161311)（已关闭）：WeCom 插件重新固定到链接回退修复。

**功能修复**
- [#161030](https://github.com/NousResearch/hermes-agent/pull/161030)：kanban worker 遭遇授权拒绝时记为 `needs_input` 而非崩溃。
- [#160953](https://github.com/NousResearch/hermes-agent/pull/160953)：修复 cron 梯度重跑重复消耗 repeat 槽位。
- [#160185](https://github.com/NousResearch/hermes-agent/pull/160185)：kanban worker 终端中 `$HERMES_KANBAN_TASK` 以普通 shell 变量展开。

**评估**：项目以约 338 PR/两周的节奏推进，今日合入内容覆盖性能、稳定性与生态三条线，v0.24.0 的整理工作正在顺利进行。

## 4. 社区热点

| Issue | 评论数 | 核心诉求 |
|---|---|---|
| [#143547](https://github.com/NousResearch/hermes-agent/issues/143547) 统一网关合并后问题汇总 | 90 | 10 月 #106742 将所有本地会话统一到单一网关进程，是当前社区最大痛点汇聚地，波及 CLI/TUI/Desktop/API/cron/Kanban 全线 |
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) Doc-Chain 底层 RFC | 83 | 社区对“压缩后可持久化溯源的记忆/文档底层”的架构讨论热度极高 |
| [#18715](https://github.com/NousResearch/hermes-agent/issues/18715) 远程 Agent + 本地工具执行 | 34 / 👍54 | **点赞最多的功能请求**：远程跑 Agent、本地执行工具的分离部署模式 |
| [#145022](https://github.com/NousResearch/hermes-agent/issues/145022) Kanban worker 网关卡顿时崩溃 | 33 | 多 worker 并发时任务进度丢失，企业用户实测中反复复现 |
| [#119070](https://github.com/NousResearch/hermes-agent/issues/119070) kanban 卡片被永久卡在 `blocker_auth` | 29 | rate-limit 后成功重试的卡片永远不会派发 reviewer，dispatcher 死循环 |
| [#155595](https://github.com/NousResearch/hermes-agent/issues/155595) profile 生命周期追踪 | 23 | profile 创建/凭证/克隆安全/Honcho 清理的整体战役追踪帖 |

**诉求分析**：热点高度集中在统一网关重构的后续阵痛和 Kanban/cron 自动化编排的可靠性上；功能侧呼声最高的是远程部署模式与记忆持久化架构。

## 5. Bug 与稳定性（按严重程度）

**P0**
- [#147938](https://github.com/NousResearch/hermes-agent/issues/147938)：Windows 更新后 state.db 校验将“活跃锁”误判为损坏，**用数月前的快照覆盖健康数据**且误报失败。⚠️ 数据丢失级风险，暂未见对应 fix PR。

**P1**
- [#145022](https://github.com/NousResearch/hermes-agent/issues/145022)：Kanban 多 worker 崩溃，工作进度丢失。暂无直接 fix PR。
- [#119070](https://github.com/NousResearch/hermes-agent/issues/119070)：kanban 卡片 `blocker_auth` 死锁（needs-decision 标记，待决策）。
- [#145215](https://github.com/NousResearch/hermes-agent/issues/145215)：会话 resume 快照超 1 MiB 时 owner 转发静默丢弃用户消息（websocket `max_size` 默认值）。
- [#144413](https://github.com/NousResearch/hermes-agent/issues/144413)：工具结果含孤立代理字符时网关 settlement 崩溃（UnicodeEncodeError），会话卡死不可恢复。
- [#131765](https://github.com/NousResearch/hermes-agent/issues/131765)：Desktop/SSH 健康连接被误退役并循环 ~26 分钟。
- [#122402](https://github.com/NousResearch/hermes-agent/issues/122402)：Ubuntu 更新因 python-olm 原生构建失败而整体中断。

**P2**
- [#123926](https://github.com/NousResearch/hermes-agent/issues/123926)：启动时随机插件被静默丢弃（`sys.modules` 迭代中字典变更）。
- [#129993](https://github.com/NousResearch/hermes-agent/issues/129993)（已关闭）：Desktop 回复双重渲染——已有修复进展 ✅
- [#138915](https://github.com/NousResearch/hermes-agent/issues/138915)：网关持有 state.db 时 dashboard 批量操作全部 409。
- [#134092](https://github.com/NousResearch/hermes-agent/issues/134092)：cron 投递完成后状态永远停在 `delivery_queued`。
- [#138974](https://github.com/NousResearch/hermes-agent/issues/138974)：升级破坏 Windows ACL 导致 desktop 后端无法启动。

**修复进展对照**：今日多个 kanban/cron 崩溃路径已有修复 PR 在途（#161030、#160953、#160185），但 P0 #147938 和 P1 网关会话状态类问题（#145215、#144413）尚无明确 fix PR，是当前最大风险敞口。

## 6. 功能请求与路线图信号

可能进入下一版本的功能（结合在途 PR）：
- **远程 Agent + 本地工具执行**（[#18715](https://github.com/NousResearch/hermes-agent/issues/18715)，👍54）：[#139353](https://github.com/NousResearch/hermes-agent/pull/139353)（Azure CLI 凭证）、[#145833](https://github.com/NousResearch/hermes-agent/pull/145833)（profile 路由委派）显示 profile 凭证/远程化基础设施正在铺路，方向吻合。
- **Dashboard 企业认证**：[#161084](https://github.com/NousResearch/hermes-agent/pull/161084)（Keycloak OIDC + per-request MCP 凭证路由）正在推进，回应反代访问需求 [#34390](https://github.com/NousResearch/hermes-agent/issues/34390)。
- **记忆限额调整**（[#5320](https://github.com/NousResearch/hermes-agent/issues/5320)）：与 Doc-Chain RFC（#143379）和 uniichat-recall 插件共同指向记忆子系统是下一阶段重点。
- **配置化内存压力阈值**（[#90713](https://github.com/NousResearch/hermes-agent/issues/90713)）：影响 kanban 调度和 dashboard 告警，需求明确。
- **平台内置组件外迁**：v0.23.6 将移除内置 Feishu/DingTalk（#161300 信号），插件化迁移是明确路线。

## 7. 用户反馈摘要

- **高频痛点**：统一网关重构后，长会话、多后端、Kanban 并发场景下会话状态丢失/卡死问题集中爆发（#143547 下 90 条评论为最大证据）。
- **真实使用场景**：用户在 80+ profile 的大规模安装（#161310）、always-on 仪表盘部署（#138915）、Windows 长期运行环境（#147938）中运行 Hermes，说明已有重度生产用户。
- **Windows 用户受苦明显**：ACL 失效（#138974）、state.db 误恢复（#147938）、bytecode 编译开销（#161266，已修）扎堆出现。
- **满意点**：技能自主改进被用户点名为“最好的功能之一”（#136931 前提即如此），cron/kanban 自动化黏性高——用户在踩坑后仍坚持使用并深挖根因，社区质量与参与度很高。
- **安装/更新链路脆弱感**：matrix 加密依赖的原生构建失败（#122402、#132820）让用户对 `hermes update` 缺乏信心，呼吁可选择性退出。

## 8. 待处理积压

建议维护者优先关注：
1. **[#147938](https://github.com/NousResearch/hermes-agent/issues/147938)（P0）**：数据丢失级 Bug，11-02 开立至今近一个月，需尽快分派 fix。
2. **[#145215](https://github.com/NousResearch/hermes-agent/issues/145215) / [#144413](https://github.com/NousResearch/hermes-agent/issues/144413)（P1）**：均为网关会话不可恢复问题，无在途 fix。
3. **[#119070](https://github.com/NousResearch/hermes-agent/issues/119070)（P1, needs-decision）**：9-22 开立两个月，卡在架构决策。
4. **[#18715](https://github.com/NousResearch/hermes-agent/issues/18715)**：54 👍 的顶级功能请求，5 月开立半年未决，建议公开路线图表态。
5. **[#86421](https://github.com/NousResearch/hermes-agent/issues/86421) / [#5320](https://github.com/NousResearch/hermes-agent/issues/5320)**：长期记忆/压缩相关，与社区 RFC 热度（#143379）形成呼应，宜统一规划。
6. **[#122349](https://github.com/NousResearch/hermes-agent/issues/122349)**：插件运行时状态导致的无限重建循环，P3 但持续影响插件开发者体验。

---
**健康度小结**：合并吞吐（237/24h）与 Issue 关闭率（36%）均处于高位，v0.23.5→v0.24.0 发布节奏稳定；主要风险在统一网关收尾质量与 Windows 数据安全（P0 #147938），建议在 v0.24.0 curated notes 中明确网关遗留问题的收敛计划。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*