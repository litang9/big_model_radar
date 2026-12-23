# AI 开源趋势日报 2026-12-23

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-23 00:27 UTC

---

# AI 开源趋势日报 · 2026-12-23

> 数据来源：GitHub Trending（今日新增 stars）+ GitHub Search API 主题搜索（7 天活跃）

---

## 1️⃣ 今日速览

- **Agent Skills 生态全面爆发**：今日热榜前 20 中约 1/3 与“Agent Skills”相关（google/skills、MengTo/Skills、ui-ux-pro-max-skill、transitions.dev 等），Skills 正在成为跨 Claude Code/Codex/Cursor 的通用“能力插件”标准。
- **NVIDIA 双项目强势登榜**：NOCA（计算机操作 Agent，+2518）与 garak（LLM 漏洞扫描，+1025）分列热榜前列，显示大厂正在从“模型”转向“Agent 基础设施 + 安全”两端布局。
- **Agentic 创意/交易工具吸金**：cinetic（Agent 生成电影级动效，+1949）与 Vibe-Trading（个人交易 Agent，+838）表明 AI Agent 正快速渗透创意生产与金融交易两个垂直场景。
- **RAG 基础设施持续头部化**：graphify（164k）以“知识图谱 + Skills”形态替代向量检索，headroom（82k）专攻 token 压缩，RAG 层正从“检索”向“上下文工程”演进。

---

## 2️⃣ 各维度热门项目

### 🔧 AI 基础工具（框架、SDK、CLI、开发工具）

| 项目 | Stars | 说明 |
|---|---|---|
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | +2518 today | NVIDIA 开源计算机操作 Agent 与 CLI，覆盖桌面/浏览器/终端工作流，今日热榜第一，Agent 基础设施级发布。 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | +802 today | 本地优先、BYOK 的 Rust/GPUI AI 会议笔记工具，Granola 的开源替代，隐私 + 本地化路线代表。 |
| [earendil-works/pi](https://github.com/earendil-works/pi) | +321 today | 统一 LLM API + Agent Loop + TUI 的轻量 agent 工具包，代表“单二进制全能 CLI”方向。 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | +338 today | Rust 高性能编码 Agent harness，面向重度多 Agent 开发工作流。 |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | +324 today | 自动逆向网站为类型化 API 客户端，适配 Claude Code/Codex/Cursor，Agent 数据接口自动化的新形态。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 326.9k | Agent harness 性能优化系统（skills/记忆/安全），Claude Code 生态头部配置项目。 |
| [ollama/ollama](https://github.com/ollama/ollama) | 191.1k | 本地模型运行事实标准，持续支持 Kimi/GLM/DeepSeek/gpt-oss 等最新模型。 |

### 🤖 AI 智能体/工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [google/GNM](https://github.com/google/GNM) | +2312 today | Google 参数化人体模型与感知栈开源生态（GNM Head 起步），具身智能/感知方向的重磅发布。 |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | +1089 today | 自称 #1 开源渗透测试 harness，安全自动化 Agent 化的标志性项目。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | +838 today / 42.4k | 港大 HKUDS 出品个人交易 Agent，学术团队 + 垂直场景的持续产出能力值得关注。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 124.1k | Agent 隐身浏览器基础设施，以 Stealth Bench V2 跑分（90.5% 过反爬）建立技术叙事。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 275.5k | “随你成长的 Agent”，开源个人 Agent 长期记忆/自我进化的代表项目。 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 40.2k | 语音 + 屏幕操作 Agent（macOS、任意模型），对标 OpenAI Skydive 的开源方案。 |

### 📦 AI 应用（垂直场景产品）

| 项目 | Stars | 说明 |
|---|---|---|
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | +1949 today | 用编码 Agent 直接生成电影级产品发布片与动效，创意生产 Agent 化今日最大黑马。 |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | +417 today | 单图实时换脸/一键深伪，长尾流量型 AI 应用，伦理争议与热度并存。 |
| [MengTo/Skills](https://github.com/MengTo/Skills) | +920 today | 面向设计师/开发者的 Agent Skills 集合（Codex/Claude/Cursor 通用），Skills 商业化内容生态的先行者。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 127.1k | Agentic 金融研究的学术标杆项目，与今日 Vibe-Trading 热度形成“量化 Agent”共振。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 86.3k | 文档/主题 → 原生 PPT（原生图形/动画/图表/旁白），办公文档 Agent 化爆款。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78.5k | LLM 多市场股票分析 + 决策看板 + 自动推送，零成本定时运行的本土化应用代表。 |

### 🧠 大模型/训练

| 项目 | Stars | 说明 |
|---|---|---|
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | +568 today | 面向 AI 训练/推理负载的高性能分布式文件系统，模型层之下的“数据层”开源。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 77.7k | 2 小时从零训出 64M LLM，教育向训练框架持续霸榜。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | 110.4k | PyTorch 从零实现 LLM 的经典教程项目，长青不衰。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | 170.2k | 模型定义框架的事实标准，多模态训练/推理全覆盖。 |
| [google-research/harness2](https://github.com/google-research/google-research/harness2) | +510 today | Google Research 新上榜，模型评测/研究 harness 方向，建议关注其后续文档。 |

### 🔍 RAG/知识库

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 164.0k | 代码库/文档/SQL/PDF → 可查询知识图谱，**无向量库、AST 确定性解析**，RAG 范式转向的代表。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82.5k | 进入 LLM 前压缩工具输出/日志/JSON，token 成本工程化的新赛道（JSON 降 60-95%）。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | 34.1k | Agent 长期记忆 SDK，与 LEANN 一起代表“记忆即基础设施”方向。 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | 41.4k | Vectorless、基于推理的文档索引 RAG，与 graphify 共同印证“去向量库”趋势。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44.0k | 字节系自进化上下文数据库，统一 Agent 记忆/知识 RAG/技能。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123.9k | 跨 Agent 持久化会话记忆，已支持全部主流编码 Agent CLI。 |

> 已过滤非 AI 项目：twbs/bootstrap、vitejs/vite（通用前端框架）；Jakubantalik/transitions.dev 归入 Skills 生态观察（AI 相关的动效 Agent skill）。

---

## 3️⃣ 趋势信号分析

**① Agent Skills 成为本轮最强爆发点。** 今日热榜 20 席中，Skills 相关项目至少 5 个（google/skills +117、MengTo/Skills +920、ui-ux-pro-max-skill +432、transitions.dev +127、graphify 的 /graphify skill 形态）。这意味着 Skills 已从 Claude Code 的私有机制演化为**跨 Agent（Codex/Cursor/OpenCode）的事实标准内容格式**，正在复制当年 Prompt 生态、再早的 VS Code 插件生态的“平台化内容红利”路径。

**② “去向量库 RAG”首次成建制登榜。** graphify（确定性 AST + 知识图谱）与 PageIndex（推理式文档索引）均以“vectorless”为卖点，配合 LEANN（MLsys2026 Best Paper）和 caveman/headroom 的 token 压缩方向，共同指向一个判断：**RAG 正从“向量检索”范式转向“结构化知识 + 上下文成本工程”范式**。

**③ 安全双线升温。** garak（LLM 漏洞扫描）与 OpenHack（开源渗透 harness）同日高热，加上 awesome-MLSecOps 等主题项目活跃，Agent 大规模落地后的安全审计需求开始兑现。

**④ 大厂卡位 Agent 基建。** NVIDIA（NOCA + garak）、Google（GNM + skills）、DeepSeek（3FS）、Alibaba（open-code-review + zvec）同日多项目上榜——模型层竞争趋缓后，**Agent 操作层、数据层与工具层成为大厂新的开源卡位战场**。

---

## 4️⃣ 社区关注热点

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** — 今日 +2518 的热榜第一，计算机操作 Agent 的开源标杆实现，与 Google GNM 一起预示“Agent 与物理/桌面世界交互”是 2027 年主线之一。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 164k stars 的新头部，“无向量库 RAG + Skills 形态”双重押注，是理解 RAG 范式迁移的最佳样本。
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** — 60-95% token 节省 + 代理/MCP 多形态接入，上下文成本工程是 coding agent 规模化的刚需。
- **Skills 生态方向（[google/skills](https://github.com/google/skills) / [MengTo/Skills](https://github.com/MengTo/Skills)）** — 大厂入场制定规范 + 个人开发者商业化变现，写作、发布、跨 Agent 分发 Skills 的窗口期正在打开。
- **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** — +1949 的黑马，Agent 直接产出电影级成片的信号意义大于产品本身：**创意交付物正从“代码”扩展到“视频/动效”**。

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*