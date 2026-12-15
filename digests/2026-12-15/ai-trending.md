# AI 开源趋势日报 2026-12-15

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-15 14:57 UTC

---

# 《AI 开源趋势日报》2026-12-15

## 📌 第一步：AI 相关性筛选

**Trending 榜单过滤结果（11 → 9）**：
- ✅ 保留：Decepticon（AI 红队智能体）、hyperframes（AI 视频编辑）、hermes-agent、superpowers、context-mode、Kronos（金融基础模型）、mattpocock/skills、openai/plugins、NousResearch/hermes-agent
- ❌ 剔除：horizon（Minecraft Rust 重写，游戏）、Hentai-Park（内容聚合客户端，非 AI）、rusty-teams（Teams 客户端，非 AI）

**主题搜索结果（81 个）**：均为 AI 相关，剔除标注为 CS 课程列表但无 AI 内容的 Developer-Y/cs-video-courses，其余保留。

---

## 📰 今日速览

今日 GitHub 热榜几乎被「Coding Agent 生态工具」全面占领：context-mode、superpowers、mattpocock/skills 三款围绕 Claude Code / Codex 等 CLI Agent 的周边工具同时上榜，标志着 Agent Harness 配套基础设施已进入爆发期。openai/plugins 官方插件仓库低调现身 Trending，OpenAI 正式入场 Agent 插件生态。AI 安全方向出现新面孔——自主红队攻击智能体 Decepticon 单日 +1689 stars。RAG 赛道则从向量检索转向「Agent 记忆与上下文压缩」，claude-mem、mem0、headroom 等项目合计 stars 已超传统向量数据库。

---

## 🔧 AI 基础工具

| 项目 | Stars | 说明 |
|---|---|---|
| [openai/plugins](https://github.com/openai/plugins) | +62 today | OpenAI 官方插件仓库首次现身 Trending，意味着 OpenAI 正式布局 Agent 插件生态，值得关注其对 MCP 等开放标准的回应。 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | +970 today | 本地沙箱 + SQLite FTS5 过滤工具输出，将 Agent 上下文体积压缩 99%，兼容 Claude Code、Codex 等 10+ CLI Agent，零遥测。 |
| [ollama/ollama](https://github.com/ollama/ollama) | 190,237 | 本地大模型推理首选，已支持 Inkling、Kimi、GLM、MiniMax、DeepSeek 等新一代开源模型。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,129 | 最流行的自托管 AI 界面，本地模型使用的事实标准前端。 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | 41,262 | Rust 编写的终端/Web/桌面三端开源 Coding Agent，支持任意模型与多 Agent 编队。 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,188 | IDE 深度集成的 Coding Agent，主打开发环境原生体验。 |

## 🤖 AI 智能体/工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | +1689 today | 今日最抢眼的 AI 安全项目：自主红队攻击智能体，反映了社区对 Agentic 安全攻防的高度兴趣。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 272,722（+671 today） | NousResearch 的个人智能体，「与你一起成长」，双榜齐上，总 star 已冲至 Top 级别。 |
| [obra/superpowers](https://github.com/obra/superpowers) | +589 today | Agentic 技能框架 + 软件开发方法论，将「技能（Skills）」作为 Agent 能力的一等公民。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | +904 today | TypeScript 知名教育者 Matt Pocock 发布的实战 Agent Skills 合集，质量与作者影响力兼具。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,821 | 老牌 Agent 工程平台，定位已演进为「agent engineering platform」。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 123,567 | 反爬对抗型浏览器自动化基础设施，Stealth Bench V2 榜首。 |

## 📦 AI 应用

| 项目 | Stars | 说明 |
|---|---|---|
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | +3188 today | 今日 Trending 第一：HeyGen 开源的 AI 视频编辑器，写 HTML 即可渲染 MP4，支持 Claude Code / Codex 驱动创作，是「生成式视频 + Agent」的标志性产品。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 126,400 | 多智能体金融研究框架，金融 AI 持续高热。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | 149,261 | AI 一键生成短视频，国内明星项目。 |
| [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | 54,449 | 桌面端 AI 工作台，模型、智能体、生产力一体。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 88,686 | AI 求职智能体：扫描职位、CV 匹配打分、定制简历，本地运行。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 84,831 | 文档/主题生成原生 PPT，办公场景 AI 应用典范。 |

## 🧠 大模型/训练

| 项目 | Stars | 说明 |
|---|---|---|
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | +321 today | 金融市场基础模型（Foundation Model for Financial Markets），今日登榜，金融时序建模方向复苏。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | 200,141 | ML 框架基石，仍是 star 总量第一。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | 169,857 | 模型定义事实标准，生态核心。 |
| [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics) | 64,276 | YOLO27 已发布，视觉任务全家桶持续迭代。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 77,061 | 「两小时从 0 训 64M 模型」，模型训练科普化代表。 |
| [datamllab/OpenEBFM](https://github.com/datamllab/OpenEBFM) | 632 | 能量基础模型（EBFM）开源训练代码，值得追踪的前沿方向。 |

## 🔍 RAG/知识库

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 161,229 | 将代码库/文档转为可查询知识图谱，主打确定性 AST 解析、无向量库，RAG 图谱化的代表。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 122,993 | 跨会话持久记忆：AI 压缩历史会话并注入未来上下文，兼容主流所有 Agent。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | 70,521 | Agent 记忆层基础设施，生产级设计。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,685 | 字节开源的「自进化上下文数据库」，统一记忆、知识与技能。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,107 | 工具输出与 RAG chunk 进 LLM 前的压缩层，JSON 场景省 60-95% token。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 120,527 | 一个 CLI 让 Agent 读取全互联网（Twitter/Reddit/YouTube 等），零 API 费用。 |

---

## 📈 趋势信号分析

**1. Coding Agent 周边「技能 + 上下文 + 记忆」三层栈成型。** 今日热榜上 context-mode（上下文压缩）、superpowers 与 mattpocock/skills（技能框架）、openai/plugins（插件）同日上榜，说明社区创新重心已从 Agent 本体转向配套基础设施。所有工具的共性是「跨 Agent 通用」（同时兼容 Claude Code、Codex、Gemini CLI 等），Agent Harness 互操作性正在成为新的竞争位面。

**2. 上下文经济学成为新战场。** headroom（token 压缩）、context-mode（99% 上下文瘦身）、claude-mem（会话记忆复用）、OpenViking（上下文数据库）——围绕「上下文窗口稀缺性」的优化已形成独立赛道，与 RAG/向量库的边界正在融合。

**3. AI 安全攻防首次高调登榜。** Decepticon 单日 +1689 stars，自主红队 Agent 与 browser-use 的反检测升级相呼应，预示 2027 年「Agentic 安全」将成为热点。

**4. 金融 AI 双线升温。** Kronos（市场基础模型）今日登榜，与 TradingAgents、qlib、daily_stock_analysis 等长期活跃项目共振，领域基础模型（Domain Foundation Model）叙事回归。

---

## 🔥 社区关注热点

- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** — 今日 +3188 stars 的现象级项目，商业公司开源 AI 视频编辑器的标杆动作，HTML→MP4 的范式值得所有 AI 内容工具借鉴。
- **[openai/plugins](https://github.com/openai/plugins)** — OpenAI 官方入场插件生态，其与 MCP / Agent Skills 标准的竞合关系将影响整个 Agent 工具链走向，建议 watch。
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — 自主红队 Agent，安全从业者和 Agent 开发者都应关注攻防两端的攻速差。
- **「Agent Skills」方向整体**（[superpowers](https://github.com/obra/superpowers)、[mattpocock/skills](https://github.com/mattpocock/skills)、[graphify](https://github.com/Graphify-Labs/graphify)）— 技能即资产的生态正在快速标准化，是当前投入产出比最高的学习方向。
- **上下文压缩/记忆层**（[claude-mem](https://github.com/thedotmack/claude-mem)、[headroom](https://github.com/headroomlabs-ai/headroom)、[context-mode](https://github.com/mksglu/context-mode)）— 直接降低 Agent 运行成本，工程价值立竿见影，适合立即集成试用。

---
*数据来源：GitHub Trending（2026-12-15）及 GitHub Search API 主题检索；今日新增 stars 仅对 Trending 上榜项目可信。*

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*