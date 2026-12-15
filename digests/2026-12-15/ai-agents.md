# OpenClaw 生态日报 2026-12-15

> Issues: 500 | PRs: 500 | 覆盖项目: 2 个 | 生成时间: 2026-12-15 14:57 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-15

## 1. 今日速览

OpenClaw 今日保持高度活跃：过去 24 小时内 Issues 更新 500 条（新开/活跃 299、关闭 201），PR 更新 500 条（待合并 332、合并/关闭 168），并发布了 2 个新版本（v2026.12.12 正式版与 v2026.12.15-beta.1）。项目吞吐量健康，Issue 关闭率约 40%，PR 清理速度较快，维护者和 clawsweeper 自动分诊体系运转良好。今日焦点集中在 Gateway 资源占用（内存、事件循环阻塞）和 2026.12.10/12.11 升级引入的回归问题，社区已有大量高质量复现报告，部分已对应到待评审修复 PR。

## 2. 版本发布

### v2026.12.15-beta.1
- **iPhone Side Chat**：从已保存的对话打开侧边聊天，可在不打断 agent 工作的情况下追问会话内容（#220405，关联 #220404，感谢 @vyctorbrzezowski）。
- **ACP 智能体中途修正**：向正在运行的 ACP agent 发送修正消息，agent 可在运行中响应该消息。
- 详情：https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.1

### v2026.12.12（正式版）
- 体量巨大：**2,017 commits · 1,278 PRs · 200 contributors**，说明 12 月上旬项目进入了高强度迭代期。
- 完整 Release notes 与 changelog 见官方文档：https://docs.openclaw.ai/releases
- 链接：https://github.com/openclaw/openclaw/releases/tag/v2026.12.12

⚠️ **迁移注意**：从 2026.9.x 升级到 2026.12.x 的用户报告了多处 schema/行为回归（见第 5 节，如 #211218、#219387、#222853），建议生产环境升级前先在测试环境验证，并关注 beta 通道修复。

## 3. 项目进展

今日 PR 流量 500 条（332 待合并 / 168 已合并关闭），主要推进方向：

**稳定性与启动性能**
- [#223266](https://github.com/openclaw/openclaw/pull/223266) Gateway 启动时不再提前导入 setup wizard RPC handlers，降低启动开销（关联 #192547，状态：ready for maintainer look）。
- [#223280](https://github.com/openclaw/openclaw/pull/223280) 修复 Gateway 启动为解析 web search key 而加载 Codex 的问题——一个 Windows 升级案例中此项贡献了约 40 秒停机，整体停机近 6 分钟。
- [#223232](https://github.com/openclaw/openclaw/pull/223232) 转录索引期间不再长期持有 agent 数据库写锁，缓解 Btrfs 上其他会话写入被拖延的问题。

**功能与体验**
- [#223291](https://github.com/openclaw/openclaw/pull/223291) openclaw-id v2 证明同时校验两种浏览器设备签名，为后量子 ML-DSA 铺路。
- [#216199](https://github.com/openclaw/openclaw/pull/216199) 本地模型空闲卸载策略可配置（区分插电/电池），支持 llama.cpp 扩展。
- [#200938](https://github.com/openclaw/openclaw/pull/200938) 长对话中按 ↑ 可按需召回更早的 prompt，无需加载历史记录（ready for maintainer look）。
- [#222918](https://github.com/openclaw/openclaw/pull/222918) Ultrafast 不可用时自动降级到 Fast/Standard 并通知用户。
- [#223218](https://github.com/openclaw/openclaw/pull/223218) Control UI effort picker 只显示模型实际支持的推理强度档位。

**修复**
- [#216592](https://github.com/openclaw/openclaw/pull/216592) 修复插件注册 `before_agent_run` hook 时 Claude CLI 回复被丢弃的问题（P1，proof: sufficient）。
- [#223273](https://github.com/openclaw/openclaw/pull/223273) 兼容旧版 Git 2.47.3 的 missing-object 诊断，恢复可修复的仓库准备工作。
- [#223293](https://github.com/openclaw/openclaw/pull/223293) 修复 main CI 生产依赖检查失败（移除 test-only 导出）。

**工程效率**
- [#223295](https://github.com/openclaw/openclaw/pull/223295) CI 避免每个 job 重复构建 QA smoke runtime（一个案例中节省 763 runner-seconds）。

总体看，项目正在围绕“启动速度、资源占用、升级兼容性”三条主线持续收敛，同时 ID/安全基础设施在为后量子签名做准备。

## 4. 社区热点

**热度最高 Issues（按评论数）**

1. [#192547](https://github.com/openclaw/openclaw/issues/192547)（32 评论）——**ARM64 低内存主机上 Gateway 启动内存问题**：1 GiB 限制下 Gateway 虽能 ready 但首次模型响应前 OOM。已有相关 PR #223266 在降低启动导入开销。诉求：资源受限设备（树莓派/家庭服务器）自部署用户希望 Gateway 更轻。
2. [#185111](https://github.com/openclaw/openclaw/issues/185111)（28 评论）——**大 session 上下文读取扫全量转录**：23 万事件的 Telegram session 每次快照读取耗时 19–25 秒。诉求：重度长期用户需要上下文读取先应用模型上下文限制。
3. [#161158](https://github.com/openclaw/openclaw/issues/161158)（17 评论）——`gateway restart` 在实际成功的重启上误报失败并 exit 0，60 秒 readiness 预算硬编码。
4. [#152275](https://github.com/openclaw/openclaw/issues/152275)（14 评论）——P0：插件激活失败后模型目录与回复分发不可用，直到手动重启。
5. [#91676](https://github.com/openclaw/openclaw/issues/91676)（12 评论）——功能请求：`skills.workshop.allowSandboxedAgents` opt-in 配置，让沙箱 agent 使用 skill_workshop 工具（涉及安全评审）。

**热点背后的共性诉求**：自托管（尤其单 CPU/ARM64/Windows）用户对 Gateway 的内存、启动时间、事件循环阻塞高度敏感；多 agent、长 session 的重度用户关注数据库锁与上下文读取效率。这两类群体构成当前社区反馈主力。

## 5. Bug 与稳定性

按严重程度排列（★ = 已有 fix PR / 状态）：

| 严重度 | Issue | 问题 | 状态 |
|---|---|---|---|
| **P0** | [#152275](https://github.com/openclaw/openclaw/issues/152275) | 插件激活失败导致模型目录与回复分发不可用，需重启恢复（maintainer 已介入） | 待修复 |
| **P1** | [#222853](https://github.com/openclaw/openclaw/issues/222853) | **2026.12.10/12.11 回归**：69-agent 安装启动即崩，"SQLite worker store capacity reached"，升级回滚 | 今日新报，待修复 |
| **P1** | [#219387](https://github.com/openclaw/openclaw/issues/219387) | **2026.12.10 lean profile 回归**：后台 usage-refresh 失败连带替换共享 worker host，导致无关 turn 失败 | 待修复 |
| **P1** | [#217697](https://github.com/openclaw/openclaw/issues/217697) | 多 agent Gateway 50 分钟内事件循环共停滞 1,048 秒（models.list RPC 与 session 行投影阻塞主线程） | 待修复 |
| **P1** | [#176067](https://github.com/openclaw/openclaw/issues/176067) / [#152846](https://github.com/openclaw/openclaw/issues/152846) | Windows 事件循环停滞 60–163 秒，主线程卡在同步 FS syscall | 待修复 |
| **P1** | [#159373](https://github.com/openclaw/openclaw/issues/159373) | 主线程堆每小时增长 ~0.35 GiB，12–15 小时需重启 | 待修复 |
| **P1** | [#212504](https://github.com/openclaw/openclaw/issues/212504) | channel-bound session 中 `system event` turn 失去发送权限；被拒发送仍可能投递（重复消息）——之前标记已修但 stable 仍复现 | 需 reopen 评估 |
| **P1** | [#223144](https://github.com/openclaw/openclaw/issues/223144) | **今日新报**：turn 运行中插件 install/reload 导致该 turn 及所有 fallback 失败 | fix-shape-clear，可排队修复 |
| **P1** | [#213522](https://github.com/openclaw/openclaw/issues/213522) | WhatsApp 通道每精确 600/1200/1800 秒断连一次（status=500） | needs-info |
| **P2** | [#211218](https://github.com/openclaw/openclaw/issues/211218) | 2026.12.1 升级后 GitHub 发布失败：SQLite 缺 `verified_email_json` 列（**升级迁移遗漏**） | 待修复 |
| **P2** | [#193736](https://github.com/openclaw/openclaw/issues/193736)（已关闭） | unmanaged 模式下启动时大量 "File descriptor closed but not opened" 警告 | ✅ 已关闭 |
| **P2** | [#221322 → #223218](https://github.com/openclaw/openclaw/pull/223218) | effort picker 显示模型不支持的推理档位 | ★ fix PR 待评审 |

**信号解读**：今日新增的 #222853 和 #219387 均指向 2026.12.10 的启动/usage-refresh 路径，说明该版本的启动期资源调度可能引入了系统性回归，建议维护者优先排查。同时大量 `clawsweeper:needs-maintainer-review` / `needs-product-decision` 标签积压表明修复排期是当前瓶颈。

## 6. 功能请求与路线图信号

可能进入下一版本的功能（已有对应 PR 或明确维护者关注）：

- **本地模型空闲卸载策略**（#216198 → PR [#216199](https://github.com/openclaw/openclaw/pull/216199)）：分插电/电池配置 llama.cpp 模型驻留时长，XL 规模、proof: sufficient，进入 12 月下旬版本概率较高。
- **沙箱 agent 使用 Skill Workshop**（[#91676](https://github.com/openclaw/openclaw/issues/91676)）：opt-in 安全配置，需 security-review，是社区长期诉求（👍 2）。
- **后量子设备签名**（#223290 → PR [#223291](https://github.com/openclaw/openclaw/pull/223291)）：openclaw-id v2 双签名校验，安全路线图的明确信号。
- **Gateway 重启保持监听 socket**（[#222195](https://github.com/openclaw/openclaw/issues/222195)）：将更新期 6–7 秒的请求拒绝转为短等待，与 #223280 等 PR 的启动优化方向一致，可能成套推进。
- **"Uncle Jim mode" 家庭隔离 agent**（[#77567](https://github.com/openclaw/openclaw/issues/77567)）：面向非技术家庭成员的运营模式，已关闭但反映产品向家庭场景延伸的方向。
- **Standing intents 支持 CLI/gateway turn 创建**（[#124987](https://github.com/openclaw/openclaw/issues/124987)，maintainer 参与）：需要 owner-principal scoping 设计决策。

## 7. 用户反馈摘要

**满意点**
- 社区报告质量极高：多份 issue 附带外部探针、perf、原生栈证据（#152846）、精确的资源计量（#169797 的 706 MB → 1,815 MB 内存对比），用户群体技术能力强、投入度高。
- Beta 通道（Side Chat、ACP 中途修正）功能被迅速采纳并反馈。
- 多 agent（30+ 持久 agent、69-agent 安装）与 24/7 自托管是真实的高强度使用场景，说明产品在“个人 AI 基础设施”定位上获得重度用户。

**痛点**
- **资源与稳定性是第一大痛点**：ARM64 低内存崩溃（#192547）、内存翻倍回归（#169797）、周期性重启需求（#159373）。
- **升级路径不平稳**：多个版本升级引发 schema 遗漏（#211218）、启动即崩（#222853）、profile 行为回归（#219387），用户对大版本跨越升级缺乏信心。
- **消息可靠性**：回复丢失/重复（#216397、#212504、#135704）对作为日常通讯助手的用户影响直接。
- **macOS 无人值守场景**：断电/重启后必须人工登录 Gateway 才能自启（#51860），家庭服务器用户视为关键缺失。
- **多端身份一致性**：Telegram 与 WebUI 同账号被渲染为不同人（#197730），影响日常使用体验。

## 8. 待处理积压

以下高影响 Issue 长期处于 `needs-maintainer-review` / `needs-product-decision` 状态，建议维护者优先响应：

| Issue | 优先级 | 积压情况 | 影响 |
|---|---|---|---|
| [#152275](https://github.com/openclaw/openclaw/issues/152275) | P0 | 9/18 报告至今 | 插件激活失败导致服务不可用 |
| [#169797](https://github.com/openclaw/openclaw/issues/169797) | P1 | 10/12 报告 | 内存 2.5× 回归，已标注 no-new-fix-pr |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) | P2 | 9/29 报告，已标 stale | restart 误报 + 硬编码 60s 预算 |
| [#212504](https://github.com/openclaw/openclaw/issues/212504) | P1 | 12/4 报告 | 声称已修但 stable 复现，需 reopen |
| [#91676](https://github.com/openclaw/openclaw/issues/91676) | P2 | 6/9 报告，半年+ | 沙箱 skill_workshop，需产品+安全双重决策 |
| [#51860](https://github.com/openclaw/openclaw/issues/51860) | P2 | 3/21 报告，已 stale | macOS 无人值守自启，家庭服务器关键 |
| [#130251](https://github.com/openclaw/openclaw/issues/130251) | P2 | 8/26 报告 | allow-always 授权粒度设计缺陷 |
| [#124987](https://github.com/openclaw/openclaw/issues/124987) | P2 | 8/17 报告 | Standing intents 创建路径，需产品决策 |

**PR 积压**：PR [#163801](https://github.com/openclaw/openclaw/pull/163801)（gateway schema lookup 支持 plugin settings）自 10/02 开启至今未合并，处于 waiting-on-author；多个 P1 修复 PR（#216592、#200938、#223266）已 ready for maintainer look，评审是当前流水线的咽喉。

**健康度总评**：✅ 活跃度优秀（500+ issue/PR 更新、双版本发布、200 贡献者的 12.12 大版本）；⚠️ 风险点在于 2026.12.10+ 的启动回归、大量高影响 bug 卡在产品/维护者决策环节，以及长周期积压（3 个月以上）的高价值 issue 开始打上 stale 标签。

---

## 横向生态对比

# 个人 AI 助手开源生态横向对比分析报告
**（数据日期：2026-12-15 · 覆盖项目：OpenClaw、Hermes Agent）**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入**“基础设施化”竞争阶段**：头部项目日均 Issue/PR 活动量均达数百条、双周级发版节奏，表明社区已从“能跑起来”转向“能长期可靠运行”的工程化竞争。两大项目不约而同地将资源投入 Gateway 稳定性、启动性能、升级兼容性——说明“自托管个人 AI 基础设施”已成为真实且重度使用的产品形态（69-agent 安装、24/7 家庭服务器、多客户端并行等场景真实存在）。同时，插件目录生态与本地轻量部署是社区贡献与用户增长最活跃的两个方向，安全治理（后量子签名、分级信任插件）开始进入路线图。**共性瓶颈是维护者评审带宽**：大量 ready-for-review 的高质量修复 PR 长期悬置，成为所有项目的流水线咽喉。

## 2. 各项目活跃度对比

| 指标 | OpenClaw | Hermes Agent |
|---|---|---|
| Issue 更新（24h） | 500（新开/活跃 299，关闭 201） | 382（新开/活跃 357，关闭 25） |
| Issue 关闭率 | **~40%（201/500）** | **~7%（25/382）** ⚠️ |
| PR 更新（24h） | 500（待合并 332，关闭 168） | 500（待合并 325，关闭 175） |
| PR 吞吐 | 168 合并/关闭 | 175 合并/关闭 |
| Release | 2（v2026.12.12 正式版 + beta.1） | 3（v1.0.4 稳定版 + 2 canary） |
| 大版本体量 | 12.12 版：2,017 commits / 1,278 PRs / 200 贡献者 | v1.0.4 汇总约 146 PRs |
| 健康度 | ✅ 活跃度优秀；⚠️ 12.10+ 启动回归、决策积压 | ✅ 贡献旺盛、插件生态活跃；⚠️ Issue 关闭严重滞后，Desktop 重设计回归簇 |

**关键差异**：OpenClaw 的 Issue 关闭率（40%）显著优于 Hermes（7%），分诊体系（clawsweeper 自动标签）运转成熟；Hermes 新开 Issue 速率几乎追平更新总量，Desktop 重设计回归是主要增量来源。

## 3. OpenClaw 在生态中的定位

- **规模优势明确**：单版本 200 贡献者、1,278 PR 的体量在本对比集中处于第一梯队；社区报告质量极高（外部探针、原生栈、精确资源计量），用户技术纵深强。
- **技术路线差异**：OpenClaw 重 **Gateway 单体性能与安全基础设施**（启动开销、事件循环、数据库锁、openclaw-id 后量子 ML-DSA 双签名）；Hermes 重 **多端形态与插件市场**（Desktop/Webapp/CLI/Microsoft Store/Docker/Cloud 全渠道 + catalog 治理规则）。OpenClaw 更像“服务器基础设施”，Hermes 更像“消费级产品 + 插件平台”。
- **成熟度信号**：OpenClaw 已有正式版 + beta + 维护者/自动分诊的分层发布与治理体系；Hermes 仍处于 patch + 每日 canary 的高频试错模式，Desktop 端质量承压。

## 4. 共同关注的技术方向

| 方向 | OpenClaw | Hermes Agent | 具体诉求 |
|---|---|---|---|
| **Gateway 启动性能/事件循环阻塞** | #223266、#223280（40 秒/6 分钟停机案例）、#217697（50 分钟停滞 1,048s） | #130797（插件加载阻塞 CLI 启动） | 自托管低配（ARM64/Windows）用户对启动时间极度敏感 |
| **升级/迁移可靠性** | #211218（schema 迁移遗漏）、#222853（升级即崩）、#219387 | #170149（pending 重启挂起迁移）、#152673（跨平台迁移不可恢复） | 大版本跨越升级是两项目共同的信任风险点 |
| **多客户端/多进程会话一致性** | #197730（多端身份不一致）、#212504 | #152798（多客户端 pin 冲突）、#139959（state.db 写锁饿死租约） | 桌面 + 浏览器 + 消息通道并行使用成为主流场景 |
| **本地/轻量部署** | #216199（本地模型空闲卸载，插电/电池区分） | #53347（context_length < 64K 警告化，👍10）、local-memory 插件 | Ollama + 小内存硬件用户要求完全本地可控 |
| **插件生命周期安全** | #91676（沙箱 agent skill_workshop，需安全评审） | catalog 规则 11、credence 插件（回应路由泄露事件）、#223144（turn 中插件 reload 致失败） | 插件热加载可靠性与权限粒度是共同痛点 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| 功能侧重 | 会话可靠性、消息通道（WhatsApp/Telegram）、长 session 数据库效率、安全 ID 体系 | Desktop UX、媒体生成（FAL/多模态输入）、Kanban、插件目录生态 |
| 目标用户 | 自托管运维者（树莓派/家庭服务器/多 agent 重度用户）、技术能力强 | 消费级桌面用户 + 本地优先用户 + 插件开发者，入口更低 |
| 架构重心 | Gateway 单体优化（锁、内存、启动导入裁剪） | Electron Desktop + 多通道（Discord/Telegram/Store/Cloud）分发 |
| 增长引擎 | 性能/稳定性修复驱动信任 | 插件目录治理吸引第三方贡献（本日多条 catalog PR） |
| 当前最大风险 | 12.10+ 系统性启动回归、决策积压（P0 #152275 悬置 3 个月） | Issue 关闭率 7%、Desktop 重设计回归追踪器 #163051 |

## 6. 社区热度与成熟度

- **快速迭代阶段**：**Hermes Agent**——每日 canary、146 PR/patch 的紧凑节奏、插件贡献旺盛，但质量还债压力大（关闭率 7%、回归簇集中）。
- **质量巩固阶段**：**OpenClaw**——12.12 大版本后进入回归收敛期，围绕“启动速度、资源占用、升级兼容”三条主线修债；分诊与评审流程成熟但带宽不足（多个 ready-for-review P1 PR 排队，#163801 悬置 2 个多月）。
- **共同警示**：两项目均出现 3–6 个月长周期积压 issue 开始打 stale/needs-decision 标签的现象，说明“高影响但需产品决策”的问题正在系统性滞留。

## 7. 值得关注的趋势信号

1. **“个人 AI 基础设施”成为真实品类**：24/7 自托管、30–69 个持久 agent、多客户端并行是真实生产场景，Gateway 内存/启动/锁竞争等“运维级”问题将长期是竞争焦点——**对开发者**：性能 profiling 与并发安全能力是此类项目的核心竞争力。
2. **升级路径是信任分水岭**：两个项目同期出现升级即崩/schema 遗漏类 bug。**对开发者**：迁移自动化测试、升级演练环境的投入优先级应高于新功能。
3. **插件生态 + 治理成为增长飞轮**：Hermes 的 catalog 规则、pin SHA、owner submission 显示社区对治理规则的积极配合；OpenClaw 的沙箱/安全评审需求呼应同一方向。**对开发者**：插件权限分级、热加载可靠性是下一个必争的架构能力。
4. **安全升级到密码学层**：OpenClaw 的 openclaw-id v2 后量子 ML-DSA 双签名 + Hermes 的分级信任插件（credence，回应 11 月路由泄露）共同表明：**供应链与身份信任是行业下一阶段议题**。
5. **本地优先用户是确定性增量**：低配硬件 + Ollama + 本地 memory 的诉求在两个社区都有高👍信号。轻量化（可配置卸载、低上下文门槛、AGENTS.md token 节制）应进入默认设计约束而非 opt-in。

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-15

## 1. 今日速览

Hermes Agent 今日保持高活跃度：过去 24 小时 Issue 更新 382 条（新开/活跃 357，关闭 25），PR 更新 500 条（待合并 325，合并/关闭 175），并发布 3 个版本。v1.0.4 稳定版（12-13）汇总了自 v1.0.3 以来的约 146 个 PR，此后每日 canary 持续跟进。社区讨论焦点集中在 **Desktop 重设计（#152168 合入后）引发的回归问题追踪**、多进程会话状态竞争类 Bug，以及蓬勃发展的插件目录生态（本日多条 catalog PR 处于待审状态）。整体看，项目处于发布节奏紧凑、社区贡献旺盛但 Desktop 端稳定性承压的阶段。

## 2. 版本发布

- **v1.0.4（稳定版，2026-12-13）**：Patch 发布，将自 v1.0.3 以来合并的约 **146 个 PR** 汇入全渠道稳定版本——Desktop（macOS .dmg/.zip、Windows 安装器、Linux AppImage）、Microsoft Store、CLI、Docker 与 Hermes Cloud。作为 patch 版本，无公告的破坏性变更，但 Desktop 重设计（#152168）在此前合入，行为差异较大（见第 5 节）。
- **canary.20261215T065603Z-v1.0.4（今日）** / **canary.20261214T150348Z-v1.0.4（昨日）**：每日 canary 渠道构建，面向早期测试者，含最新修复。

## 3. 项目进展

今日 PR 侧共 500 条更新、175 条合并/关闭，从可见的重要 PR 判断，推进主要在：

- **媒体生成链路**：[#170496](https://github.com/NousResearch/hermes-agent/pull/170496) 让本地图片/视频/音频通过统一的受控上传通道进入 FAL，解决了此前 4.5 MB 限制下图像被压缩、音视频完全无法输入的问题；配套的 [#170494](https://github.com/NousResearch/hermes-agent/pull/170494) 让远程 HTML 仪表盘在 Desktop/Webapp 中真正可交互（修复 #157260）。
- **更新器可靠性**：[#170149](https://github.com/NousResearch/hermes-agent/pull/170149) 修复更新迁移在有 pending gateway 重启时停止挂起工作的问题（#155532 遗留 P1）；[#170497](https://github.com/NousResearch/hermes-agent/pull/170497) 重构安装端到端验证器的 config 备份删除判定。
- **Desktop 修复流水**：[#170498](https://github.com/NousResearch/hermes-agent/pull/170498) 修复显式 pin 的一次性聊天在刷新后从侧边栏消失的问题；长期 PR [#66240](https://github.com/NousResearch/hermes-agent/pull/66240) 要求本地恢复的队列提示必须手动发送，仍在推进。
- **插件目录生态**：本日多条 catalog PR 活跃更新（local-memory、credence、agentpass、Brain Local Memory、openrouter-router、Hermes Quality Router 等），社区插件贡献是当前项目外部活力的主要来源。

## 4. 社区热点

| Issue | 主题 | 热度 | 诉求分析 |
|---|---|---|---|
| [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) | Google Workspace 插件凭据的合规路径（catalog rule 11） | 28 评论 | 社区强烈需要清晰的插件密钥接入文档路线，属架构治理类诉求 |
| [#152798](https://github.com/NousResearch/hermes-agent/pull/152798) | 未 pin 会话被其他客户端重新 pin | 16 评论 / 👍4 | 多客户端（浏览器 ×3）会话状态同步一致性问题 |
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | **Desktop 重设计回归追踪器** | 15 评论 / 👍4 | 官方核心成员开设的 tracker，集中收集 #152168 后的 UX 回归，是当前最关键的质量战场 |
| [#53347](https://github.com/NousResearch/hermes-agent/issues/53347) | 允许 context_length 低于 64K（警告而非硬失败） | 15 评论 / 👍10 | 本地轻量部署（16GB Mac + Ollama）用户的强需求，+10 👍 说明呼声广泛 |
| [#52554](https://github.com/NousResearch/hermes-agent/issues/52554) | 选中文本浮动 "Quote" 按钮 | 14 评论 / 👍6 | 键盘工作流对普通用户门槛高，桌面易用性诉求 |
| [#140222](https://github.com/NousResearch/hermes-agent/issues/140222) | cron monitor 每 tick 产生空 session 行 | 14 评论 | 数据库膨胀风险，canonical admission 回归 |

## 5. Bug 与稳定性（按严重度）

**P1（高）**
- [#167160](https://github.com/NousResearch/hermes-agent/issues/167160)：macOS Desktop `computer_use` 失败——捆绑的 cua-driver 被 Nous 签名允许列表拒绝。已 9 评论、更新至 12-14，尚无可见 fix PR。
- [#164405](https://github.com/NousResearch/hermes-agent/issues/164405)：Gateway 中途重启后在 Discord/Telegram 等平台无限暂停会话（unknown_execution fence），修复方向明确（fence 代价高于收益）但暂无 fix PR。

**P2（显著）**
- [#139959](https://github.com/NousResearch/hermes-agent/issues/139959)：多进程共享 state.db 时 SessionDB 写锁饿死 turn-lease 续期，硬中断健康长轮次（`session_turn_lease_lost`）。核心并发问题。
- [#141919](https://github.com/NousResearch/hermes-agent/issues/141919)：ACP 在 `transform_llm_output` 钩子下重复输出完整回复（流式 message id 复用）。
- [#152673](https://github.com/NousResearch/hermes-agent/issues/152673)：跨平台迁移的无 receipt 会话不可恢复（`storage_unavailable`）。
- [#151348](https://github.com/NousResearch/hermes-agent/issues/151348)：Windows 上会话切换阻塞 Electron 主进程约 2s/次（no-console-git shim）。
- [#130797](https://github.com/NousResearch/hermesResearch/hermes-agent/issues/130797)：多 profile 主机上 CLI 与 multiplex gateway 启动缓慢（事件循环被插件加载阻塞）。
- [#166435](https://github.com/NousResearch/hermes-agent/issues/166435)：后台进程完成通知 mid-turn 重入导致进行中回复折叠。
- Desktop 重设计回归簇：[#162911](https://github.com/NoussResearch/hermes-agent/issues/162911)（侧边栏丢失分组/排序、每 agent 3 个聊天上限）、[#166424](https://github.com/NousResearch/hermes-agent/issues/166424)（New chat 替换 main tab）、[#148318](https://github.com/NoussResearch/hermes-agent/issues/148318)、[#148846](https://github.com/NoussResearch/hermes-agent/issues/148846)（队列提示丢失 Edit/Steer）、[#139189](https://github.com/NousResearch/hermes-agent/issues/139189)（clarify 卡片消失）。集中追踪于 [#163051](https://github.com/NousResearch/hermes-agent/issues/163051)。

**有 fix PR 的**：#170498 修 oneshot pin 丢失；#137509/#137827 处理压缩退避/守卫（长期待审）；#71349（dashboard 重连卡死）已关闭。

## 6. 功能请求与路线图信号

- **本地/轻量部署**：[#53347](https://github.com/NoussResearch/hermes-agent/issues/53347)（context_length < 64K 警告化，👍10、needs-decision）呼声最高，若实现将解锁大量低配本地用户。
- **插件目录**：多社区 catalog PR 待审——[local-memory](https://github.com/NousssResearch/hermes-agent/pull/165497)（本地 SQLite 记忆）、[credence](https://github.com/NoussResearch/hermes-agent/pull/158668)（按人分级信任，回应 11 月路由泄露事件）、[agentpass](https://github.com/NoussResearch/hermes-agent/pull/152304)、[Brain Local Memory](https://github.com/NoussResearch/hermes-agent/pull/164568)、[openrouter-router](https://github.com/NoussResearch/hermes-agent/pull/168138)。插件生态是路线图上的明确增长方向。
- **媒体工具增强**：[#166317](https://github.com/NoussResearch/hermes-agent/pull/166317)（Nano Banana 3 进 FAL 目录）与 #170496 若合并，image/video/audio 生成体验将显著升级。
- **Kanban 增强**：[#70547](https://github.com/NoussResearch/hermes-agent/issues/70547)（外部 CLI worker 可配置 spawn）、[#152998](https://github.com/NoussResearch/hermes-agent/issues/152998)（依赖边渲染，已有 #163687→#164348→#164349 三连 PR 待合，可能进入下一版本）。

## 7. 用户反馈摘要

- **痛点集中在 Desktop**：重设计后的侧边栏、tab 管理、pin/归档状态同步是抱怨最密集的领域；多客户端（浏览器 + 桌面）并行使用的状态不一致反复出现。
- **高级运维用户受困于并发/性能**：多 profile 主机、多进程共享 state.db 场景下的锁竞争、启动耗时、会话租约丢失（#139959、#168049、#130797）说明有一批把 Hermes 当生产基础设施的重度用户。
- **本地优先用户**：Ollama + 小内存硬件、本地 memory 插件、AGENTS.md token 开销（#110868）诉求清晰——希望 Hermes 成为完全本地可控的个人助手。
- **满意面**：插件目录治理流程（规则 11、owner submission、pin SHA）获得社区积极配合，大量高质量第三方插件持续提交，说明架构与治理被信任。

## 8. 待处理积压

- [#137924](https://github.com/NoussResearch/hermes-agent/issues/137924)：10 月开启、28 评论的凭据路径文档需求，长期未落地，建议维护者优先给出决策。
- [#53347](https://github.com/NoussResearch/hermes-agent/issues/53347)：6 月提出、👍10，仍在 needs-decision，是本地用户最大期待。
- [#130797](https://github.com/NoussResearch/hermes-agent/issues/130797)：10 月报告的 CLI 启动性能回归，12-14 仍在更新但无 fix PR。
- [#137509](https://github.com/NoussResearch/hermes-agent/pull/137509) / [#137827](https://github.com/NoussResearch/hermes-agent/pull/137827)：10 月的压缩修复 PR 悬置两个月以上，而 #126305（DeepSeek 压缩截断）等相关 bug 仍开着。
- [#70547](https://github.com/NoussResearch/hermes-agent/issues/70547)：7 月的外部 worker spawn 需求，needs-decision。
- [#66240](https://github.com/NoussResearch/hermes-agent/pull/66240)：7 月开 PR，横跨 5 个风险标签的队列恢复安全修复，长期未合并。

**健康度小结**：Issue 关闭速率（25/382）明显跟不上新开速率，Desktop 重设计回归与并发类 P2 bug 积压是当前主要风险；插件生态和媒体工具链是明显增长点。

</details>

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*