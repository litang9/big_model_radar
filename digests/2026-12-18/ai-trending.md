# AI 开源趋势日报 2026-12-18

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-17 23:36 UTC

---

# 📊 AI 开源趋势日报 · 2026-12-18

## 一、今日速览

今日 Trending 榜单几乎被「Agent Skills 生态」全面占领：OpenAI Plugins、mattpocock/skills、obra/superpowers、gemini-skills 等技能框架/技能集合集体爆发，标志着智能体技能（Skills）正在成为继 MCP 之后的下一个标准化接口。同时，自主红队攻击智能体 Decepticon 单日 +1432 stars 登顶，AI Security 赛道热度空前。主题搜索侧则显示 RAG 基础设施（graphify、ragflow、mem0）与 Agent 记忆/上下文压缩（claude-mem、headroom、caveman）持续吸金，开源生态正从「建 Agent」转向「让 Agent 更省 token、更持久、更可审计」。

---

## 二、Trending 榜单筛选结果

**AI 相关（保留，9/11）**：openai/plugins、mattpocock/skills、claude-code-best-practice、gemini-skills、commaai/openpilot、Zaneris/passenger（AI 编程代理集成）、BitterSecurity/Decepticon、obra/superpowers、rusty-teams（弱相关，略去亦可）

**排除（2/11）**：gofiber/fiber（Go Web 框架）、aquasecurity/trivy（安全扫描工具）——均为通用工具，与 AI 无关。rusty-teams 为 Teams 客户端，无 AI 特性，亦排除。

---

## 三、各维度热门项目

### 🔧 AI 基础工具（框架、SDK、CLI、开发工具）

| 项目 | Stars | 说明 |
|---|---|---|
| [openai/plugins](https://github.com/openai/plugins) | +1238 today | OpenAI 官方 Plugins 仓库，或定义下一代 Agent 插件标准，今日首发即爆发 |
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐190.5k | 本地推理引擎事实标准，已支持 Kimi、GLM、MiniMax、DeepSeek 等国产开源模型 |
| [openai/openai-python 等] — [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | ⭐41.3k | IDE 深度集成的终端编程 Agent，代表 Coding Agent 新形态 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | ⭐41.3k | Rust 编写的开源编程 Agent，支持多 Agent 舰队、OS 级沙箱与 MCP 插件 |
| [Zaneris/passenger](https://github.com/Zaneris/passenger) | +388 today | 开源 C#/.NET IDE，亮点是内建 AI 编程 Agent 工具接口，AI 原生 IDE 趋势信号 |

### 🤖 AI 智能体/工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | +576 today | Agentic 技能框架 + 软件开发方法论，Skills 标准的重要玩家 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | +1341 today | TypeScript 教学名人 Matt Pocock 的个人 Agent 技能集，今日榜首级热度 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | +1432 today | 自主红队攻击 Agent，安全攻防智能化代表，但需警惕滥用风险 |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | +242 today | Google 官方 Gemini API/Agent 技能库，大厂下场 Skills 生态 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | +1270 today | 从 vibe coding 到 agentic engineering 的 Claude Code 实践指南 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐273.9k | “与你共同成长”的个人 Agent，总量已超 transformers 级别 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | ⭐39.3k | Agent 前端栈与 AG-UI 协议发起者，Agent UI 标准化代表 |

### 📦 AI 应用

| 项目 | Stars | 说明 |
|---|---|---|
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐161.4k | 最流行的自托管 AI 聊天界面，本地 AI 入口级产品 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐77.5k | LLM 多市场股票分析系统，零成本定时运行，量化+Agent 落地代表 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐149.6k | 一键生成短视频的 AI 工作流，内容创作自动化长青项目 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐85.3k | 文档/主题转原生 PowerPoint，办公垂直场景标杆 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐121.7k | 让 Agent 读取 Twitter/Reddit/YouTube 等全网的 CLI，零 API 费 |
| [commaai/openpilot](https://github.com/commaai/openpilot) | +264 today | 300+ 车型辅助驾驶系统，具身/机器人操作系统常青树 |

### 🧠 大模型/训练

| 项目 | Stars | 说明 |
|---|---|---|
| [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐170k | 模型定义框架基石，多模态训练/推理统一入口 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐77.3k | 2 小时从零训练 64M LLM，教育型训练项目代表 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐110.1k | PyTorch 手写 ChatGPT 级 LLM 教程，学习侧顶流 |
| [datamllab/OpenEBFM](https://github.com/datamllab/OpenEBFM) | ⭐652 | 能量基座模型开源训练代码，前沿方向值得关注 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | ⭐7.7k | 覆盖 100+ 数据集的 LLM 评测平台，评测基建刚需 |

### 🔍 RAG/知识库/记忆

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐162.1k | 代码库转可查询知识图谱，无向量库的确定性 RAG，DAG 化检索新范式 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐123.3k | 跨会话持久 Agent 记忆，覆盖 Claude Code/Codex/Gemini 等所有主流 CLI |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐82.2k | 工具输出/日志的 token 压缩层（JSON 省 60-95%），省钱刚需 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐70.6k | Agent 记忆层基础设施，生产级 drop-in 方案 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | ⭐43.8k | 字节开源的自进化上下文数据库，统一记忆/RAG/技能 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | ⭐41.4k | 无向量、基于推理的文档索引 RAG，与 Graphify 同属"去向量库"路线 |

---

## 四、趋势信号分析

**1. Skills 生态成为今日最强信号。** Trending 前 11 中 5 个项目（openai/plugins、mattpocock/skills、superpowers、gemini-skills、best-practice）全部围绕 Agent Skills/OpenAI Plugins 展开，OpenAI 与 Google 官方同日入场，暗示 Skills 正在从 Claude Code 的私有约定演变为跨厂商开放标准——这可能是继 MCP（工具调用）之后的第二层标准化：**能力封装**。

**2. 上下文经济与记忆基建双线爆发。** headroom（token 压缩）、caveman（“少即是多”回答压缩）、claude-mem、mem0、OpenViking 集中涌现，说明在长上下文模型时代，社区反而更关注**降低上下文成本**与**持久化记忆**，"Context Engineering" 已成为独立技术栈。

**3. 无向量 RAG 兴起。** Graphify（AST 知识图谱）与 PageIndex（推理式索引）代表“确定性、可解释检索”路线，直接挑战传统 embedding+向量库范式。

**4. AI 安全攻防升温。** Decepticon（自主红队 Agent）单日 +1432 stars 居首，与 Agent 能力普及带来的攻击面扩大直接相关。

---

## 五、社区关注热点

- **[openai/plugins](https://github.com/openai/plugins) + [gemini-skills](https://github.com/google-gemini/gemini-skills)**：两大厂商官方仓库，Skills 标准之争的起点，建议尽早跟进格式规范
- **[obra/superpowers](https://github.com/obra/superpowers)**：Skills + 方法论结合的范本，工程化落地参考价值最高
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)**：代码库知识图谱 + 主流 Agent CLI 一键集成，去向量库 RAG 值得技术评估
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)**：作为库/代理/MCP 三形态的 token 压缩层，任何重度 Agent 用户可直接降本
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)**：红队自动化风向标，安全从业者必看；同时提示防御侧（prompt 注入防护）将是 2027 刚需

*数据来源：GitHub Trending（今日）与 Search API topic 检索（7 天活跃）。Trending 榜单中 fiber、trivy、rusty-teams 已按非 AI 项目过滤。*

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*