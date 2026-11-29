# AI 开源趋势日报 2026-11-29

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-29 01:14 UTC

---

# AI 开源趋势日报（2026-11-29）

## 第一步：过滤说明

从今日 Trending 榜单（16 个）中排除非 AI 项目 3 个：
- ❌ [nginx/nginx](https://github.com/nginx/nginx) — 通用反向代理服务器
- ❌ [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) — 通用知识库/白板工具
- ❌ [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) — 通用下载器

其余 13 个均为 AI 相关项目。主题搜索 80 个项目基本均为 AI 相关，全量纳入分类。

---

## 1. 今日速览

今天 GitHub Trending 被 **"Agent Skills 生态”全面占领**：Claude BugHunter（+1367）、superpowers、app-store-compliance、last30days-skill 等 7 个项目都是面向编程智能体的技能/方法论仓库，标志着 coding agent 的竞争焦点从“模型能力”转向“可复用技能资产”。数据层出现明显信号：context 工程成为新热点，claude-mem、headroom（token 压缩）、caveman（短回复代理）、graphify（代码知识图谱）集中爆发。教育类项目（minimind 两日上榜、LLMs-from-scratch）与中国高校 HKUDS 系列持续高产。Agent Skills 已成为事实标准，Google、Cursor、Zilliz 等厂商均在围绕其构建兼容生态。

---

## 2. 各维度热门项目

### 🤖 AI 智能体 / 工作流（今日最热赛道）

| 项目 | Stars | 说明 |
|---|---|---|
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | +1367 today | Claude Code 安全技能包：85 个技能、681 个已披露漏洞报告模式，覆盖 24 类核心漏洞。今日榜首，安全红队 x Agent Skills 的标志性项目 |
| [obra/superpowers](https://github.com/obra/superpowers) | +819 today | Agent 技能框架 + 软件开发方法论，口号"that works"，技能工程的标杆项目 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐312,509 | Agent harness 性能优化系统：技能、直觉、记忆、安全一体化，支持 Claude Code/Codex/Cursor 等 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐266,784 | "The agent that grows with you"，主打可成长的个人智能体 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | ⭐123,540 | "why use many token when few token do trick"——为 coding agent 缩短回复、压缩工具输出的本地代理，token 经济学的极客方案 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | +272 today | 开源 CI/CD 可靠性智能体，DevOps + Agent 结合的新方向 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | ⭐50,422 | 港大 HKUDS 出品的轻量个人智能体 |

### 🔧 AI 基础工具（框架、CLI、上下文工程）

| 项目 | Stars | 说明 |
|---|---|---|
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | +561 today | "Making ALL Software Agent-Native"，把所有软件 CLI 化以供智能体调用，agent-native 软件层的关键尝试 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐154,633 | 将代码库/文档/SQL 转为可查询知识图谱的 Claude Code 技能，AST 确定性解析、去向量库路线 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐81,088 | LLM 前置 token 压缩：coding agent 省 20%、JSON 省 60-95%，库+代理+MCP 三形态 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐120,439 | 跨会话持久记忆层，AI 压缩会话历史并注入后续上下文，兼容所有主流 coding agent |
| [cursor/plugins](https://github.com/cursor/plugins) | +215 today | Cursor 官方插件规范发布，编辑器厂商正式拥抱开放插件生态 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | +293 today | Google Labs 的 Agent Skills 库，遵循 Agent Skills 开放标准 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | ⭐212,333（+717 today） | 智能体知识基础设施，550+ 数据源统一 API |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐115,676 | 一个 CLI 让 agent 读遍 Twitter/Reddit/YouTube/B站/小红书，零 API 费用 |

### 📦 AI 应用（垂直场景产品）

| 项目 | Stars | 说明 |
|---|---|---|
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | +513 today | 开源版 OpusClip：本地优先 AI 长视频自动切片工具，含 MCP server，对标订阅制产品 |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | +908 today | 应用商店合规手册：128 种被拒模式 + 117 个合规截止日（含 EU AI Act），并带 agent skill |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | +495 today | 为各编程智能体设计的 52 类编辑级图表（HTML+SVG），"反 Mermaid sloop"美学宣言引发共鸣 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | +513 today | Agent 技能：跨 Reddit/X/YouTube/HN/Polymarket 研究任一主题并生成有据综述 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐80,977 | 文档/主题 → 原生 PowerPoint（含动画、图表、旁白） |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐85,391 | 开源 AI 求职 agent：扫描职位、按简历打分、生成 ATS 友好材料 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐75,176 | LLM 驱动多市场股票分析 + 自动推送，零成本定时运行 |

### 🧠 大模型 / 训练

| 项目 | Stars | 说明 |
|---|---|---|
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐72,578（+395 today） | 两小时从 0 训出 64M LLM，教育价值极高，持续霸榜 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | ⭐5,818 | Apple Silicon 上手写 tiny vLLM + Qwen，面向系统工程师的推理教学 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | ⭐7,653 | LLM 评测平台，覆盖 100+ 数据集 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐109,211 | PyTorch 从零实现 ChatGPT 级 LLM 的经典教程 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | ⭐—（+113 today） | Intel 推理优化工具包，端侧部署老将今日回榜 |

### 🔍 RAG / 知识库（含向量数据库、记忆层）

| 项目 | Stars | 说明 |
|---|---|---|
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐159,751 | 最流行的本地 AI 界面（Ollama/OpenAI API） |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐94,873 | Agent 原生数据库：RAG 引擎进化为上下文基础设施 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | ⭐42,984 | 火山引擎“自进化上下文数据库”，统一记忆/RAG/技能 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐69,595 | Agent 记忆层的事实标准 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | ⭐40,833 | 无向量、基于推理的文档索引 RAG，反向量库路线代表 |
| [zilliztech/claude-context](https://github.com/zilliztech/claude-context) | ⭐12,743 | Zilliz 官方的 Claude Code 代码搜索 MCP |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | ⭐33,695 | 开源 agent 长期记忆平台，小模型本地运行 |

---

## 3. 趋势信号分析

**① Agent Skills 成为今日绝对主线。** 热榜 13 个 AI 项目中约 7 个是技能包或围绕技能生态（BugHunter、superpowers、stitch-skills、diagram-design、app-store-compliance、last30days-skill、graphify）。技能已从 Claude Code 专属扩展为开放标准——Google Labs、Cursor（插件规范今日发布）、Zilliz 等跨厂商均在跟进，“技能即资产”正在形成平台级竞争。

**② Context 工程热度陡升。** claude-mem（持久记忆）、headroom（token 压缩）、caveman（回复精简）、OpenViking（上下文数据库）、ragflow 自述“context infrastructure”——上下文管理正从 RAG 的子课题独立成一级赛道，且普遍以“省 token = 省 dollars"为卖点。

**③ 反向量库路线崛起。** PageIndex（推理式 RAG）、graphify（AST 确定性图谱）、LEANN（省 97% 存储）与 Milvus/Qdrant 等 vector-db 阵营同榜并存，检索范式之争进入公开对抗阶段。

**④ 与行业事件关联：** Ollama 简介 "Get up and running with Kimi, GLM, MiniMax, DeepSeek" 位列首位，反映国产开源模型在本地推理侧的默认地位；EU AI Act 相关合规工具（app-store-compliance）上榜，预示 AI 合规工具需求随监管截止日临近而放量。教育类（minimind、tiny-llm）与"from scratch"系列持续走强，说明开发者在 agent 热潮中仍渴求底层原理认知。

---

## 4. 社区关注热点

- **[Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** — 今日 +1367 领跑；安全红队 x 技能包的组合验证了"垂直领域技能资产化”的商业逻辑，值得安全从业者和技能开发者研究其结构
- **[CLI-Anything](https://github.com/HKUDS/CLI-Anything)** — "Agent-Native 软件”若成立，将是继 MCP 之后智能体-软件交互的又一范式，早期窗口期项目
- **[headroom](https://github.com/headroomlabs-ai/headroom) + [caveman](https://github.com/JuliusBrussee/caveman)** — token 成本优化双雄，任何重度使用 coding agent 的团队都应评估其 MCP/代理形态
- **[cursor/plugins](https://github.com/cursor/plugins)** — Cursor 开放插件规范，编辑器 agent 战争的生态分水岭事件，插件开发者应第一时间跟进
- **[PageIndex / graphify / OpenViking](https://github.com/VectifyAI/PageIndex)** — 三条不同的“去向量库”技术路线同时上榜，RAG 底层架构可能正在换血，构建 RAG 系统前值得对比评估

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*