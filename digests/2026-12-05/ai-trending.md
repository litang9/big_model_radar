# AI 开源趋势日报 2026-12-05

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-05 02:24 UTC

---

# AI 开源趋势日报 · 2026-12-05

## 一、今日速览

今日 GitHub Trending 被 **AI Agent 周边生态** 全面占据：Agent Skills 规范（mattpocock/skills）、Agent 安全（Infisical）、Agent 浏览器工具链（chrome-devtools-mcp）齐齐上榜，标志着社区焦点已从“Agent 本身”转向“Agent 的标准化与基础设施”。金融智能体方向出现双雄同榜——TauricResearch/TradingAgents 单日 +215 stars，叠加 LLM 股票分析、Vibe-Trading 等，Agentic Finance 正在成为垂直落地的最热赛道。此外，Anthropic 风格的 Skills 体系、Cursor 插件规范等“编码 Agent 插件化”信号密集出现，值得高度关注。

---

## 二、Trending 榜单过滤结果

| 仓库 | 是否 AI 相关 | 说明 |
|---|---|---|
| mattpocock/skills | ✅ | AI Agent Skills 规范 |
| thesysdev/openui | ✅ | 生成式 UI 开放标准（Agent 交互层） |
| andrewyng/openworker | ✅ | AI 数据标注/工作平台 |
| ravindu644/Droidspaces-OSS | ⚠️ 边缘 | 容器运行时，非 AI 核心，略去 |
| BitterSecurity/Decepticon | ✅ | 自主红队攻击 Agent |
| Infisical/infisical | ⚠️ 边缘 | 密钥管理 + AI Agent 安全，保留 |
| cursor/plugins | ✅ | Cursor（AI IDE）插件规范 |
| ChromeDevTools/chrome-devtools-mcp | ✅ | 面向编码 Agent 的 MCP 工具 |
| TauricResearch/TradingAgents | ✅ | 金融多智能体框架 |
| bitcoin/bitcoin | ❌ 略去 | 加密货币核心 |
| Universidade-Livre/ciencia-da-computacao | ❌ 略去 | 计算机科学教育 |

---

## 三、各维度热门项目

### 🔧 AI 基础工具（框架、SDK、开发工具、CLI）

- **[mattpocock/skills](https://github.com/mattpocock/skills)** ⭐新增 +694（今日榜第一）
  Matt Pocock 发布的 Agent Skills 实战规范，"Real Engineers" 的一线 Skills 集合，直指 Skills 生态标准化痛点。
- **[cursor/plugins](https://github.com/cursor/plugins)** +279 today
  Cursor 官方插件规范与插件集，AI IDE 插件体系的官方定调之作。
- **[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** +158 today
  谷歌官方出手，把 Chrome DevTools 变成编码 Agent 的眼睛——MCP 工具生态的重磅补齐。
- **[thesysdev/openui](https://github.com/thesysdev/openui)** +231 today
  生成式 UI 开放标准，Agent 产出界面而非文本的下一代交互协议。
- **[ollama/ollama](https://github.com/ollama/ollama)** ⭐189,136
  本地模型运行事实标准，已支持 Kimi、GLM、DeepSeek、gpt-oss 等开源模型。
- **[huggingface/transformers](https://github.com/huggingface/transformers)** ⭐169,628
  模型定义框架基座，text/vision/audio/multimodal 全覆盖。

### 🤖 AI 智能体/工作流（Agent 框架、自动化、多智能体）

- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** ⭐316,622（搜索榜最高星）
  Agent Harness 性能优化系统：Skills + instincts + 记忆 + 安全，覆盖 Claude Code/Codex/Cursor 全家桶。
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** ⭐268,382
  "与你一起成长的 Agent"，个人智能体赛道头部项目。
- **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** ⭐117,213
  给 Agent 装上“全网眼睛”：一条 CLI 读取 Twitter/Reddit/YouTube/小红书，零 API 费用。
- **[Codewhale](https://github.com/codewhale-hq/Codewhale)** ⭐41,211
  Rust 终端编码 Agent，多 Agent 舰队 + OS 级沙箱 + 会话回执。
- **[browser-use/browser-use](https://github.com/browser-use/browser-use)** ⭐122,763
  开源浏览器 Agent 基础设施，与今日上榜的 chrome-devtools-mcp 形成生态呼应。
- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** ⭐121,767
  跨会话持久记忆方案，AI 压缩 + 上下文注入，适配所有主流编码 CLI。

### 📦 AI 应用（垂直场景解决方案）

- **[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)** ⭐125,156，+215 today
  多智能体金融研究框架，今日双榜同现，Agentic Finance 风口实证。
- **[ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** ⭐75,991
  LLM 驱动多市场股票分析 + 决策看板 + 零成本定时运行。
- **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** ⭐86,518
  AI 求职 Agent：简历打分、ATS 适配、面试准备一条龙。
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** +28 today
  自主红队攻击 Agent——AI 安全攻防从防御走向进攻性应用。
- **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)** ⭐82,411
  文档/主题 → 原生 PPT（含图表、动画、语音旁白），办公场景爆款。
- **[open-webui/open-webui](https://github.com/open-webui/open-webui)** ⭐160,250
  本地 AI 界面事实标准，支持 Ollama/OpenAI 全协议。

### 🧠 大模型/训练（模型、训练、评测）

- **[tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)** ⭐201,369
  经典 ML 框架基座，全量数据中星数第一。
- **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** ⭐109,562
  PyTorch 从零实现 ChatGPT 级 LLM，教育类长青项目。
- **[open-compass/opencompass](https://github.com/open-compass/opencompass)** ⭐7,675
  100+ 数据集 LLM 评测平台，覆盖知识/推理/编码/安全。
- **[FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos)** ⭐209
  零停顿 MoE 推理：前瞻预测 + 异步 DMA 预取，推理系统前沿探索。
- **[skyzh/tiny-llm](https://github.com/skyzh/tiny-llm)** ⭐5,835
  在 Apple Silicon 上手写 mini-vLLM + Qwen，LLM 推理系统教学佳作。

### 🔍 RAG/知识库（向量库、检索增强、记忆）

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** ⭐157,126
  把代码库/文档/PDF 变成可查询知识图谱，**“无向量库”** 的确定性 RAG 新范式。
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** ⭐216,893
  Agent 知识基础设施 + Alexandria 知识库，Web 数据 → Agent 认知的管线。
- **[infiniflow/ragflow](https://github.com/infiniflow/ragflow)** ⭐95,176
  Agent 原生数据库：RAG 引擎进化为上下文基础设施。
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** ⭐70,065
  Agent 记忆层标准件，与 claude-mem 一起印证“记忆”是今日最热基础设施。
- **[volcengine/OpenViking](https://github.com/volcengine/OpenViking)** ⭐43,212
  字节跳动自进化上下文数据库：统一记忆 + 知识 RAG + Skills。
- **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** ⭐40,883
  无向量、推理式 RAG 的文档索引——与 graphify 同属“去向量库”新流派。

---

## 四、趋势信号分析

**1. Skills 生态正在爆发。** 今日榜首 mattpocock/skills（+694）与 31.6 万星的 ECC 均以 Skills 为核心卖点，Cursor 插件规范同日上榜——编码 Agent 的“可插拔能力”标准化已成为社区最强共识，类似当年 Docker 镜像生态的早期形态。

**2. “Agent 基础设施”取代“Agent 框架”成为主战场。** 今日 Trending 上没有一个是通用 Agent 框架，上榜的是：Skills（能力）、Infisical（安全/密钥）、chrome-devtools-mcp（工具接口）、openworker（数据/劳动力）、openui（输出层）——全产业链分工正在固化。

**3. 去向量库的 RAG 新范式成型。** graphify（15.7 万星）与 PageIndex 明确打出“no vector store / vectorless”旗号，用 AST 解析、知识图谱、推理式检索替代 embeddings，与 LEANN（97% 存储节省）共同构成对传统向量库的挑战。

**4. Agentic Finance 双榜共振。** TradingAgents（+215）与 daily_stock_analysis（7.6 万星）、Vibe-Trading（3.9 万星）、qlib 集中活跃，金融是当前 Agent 垂直落地验证最充分的场景，与近期各家券商/对冲基金拥抱 LLM 的行业事件直接相关。

---

## 五、社区关注热点

- **[mattpocock/skills](https://github.com/mattpocock/skills)** — 今日星数第一，Skills 是当前编码 Agent 生态最有增量红利的位置，写好一套 Skills 既能复用又可传播。
- **[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — 谷歌官方下场做 MCP，Agent 操控真实浏览器进行调试/自动化的大门正式打开。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 15.7 万星的“无向量库”知识图谱方案，为 RAG 精度与可解释性提供了新路线，值得关注其 `/graphify` skill 分发模式。
- **[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)** — 金融多智能体研究的开源标杆，与 LangGraph 生态联动，适合作为多 Agent 协作模式的参考实现。
- **方向：Agent 记忆与上下文压缩** — claude-mem（12.2 万星）、mem0、OpenViking、headroom（token 压缩 60-95%）、caveman 同期密集活跃，"Context Engineering" 正在接棒 Prompt Engineering 成为新显学。

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*