# AI 开源趋势日报 2026-12-30

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-30 01:19 UTC

---

# AI 开源趋势日报 · 2026-12-30

## 一、数据筛选说明

对 Trending 榜单进行 AI 相关性过滤：

- **保留（10 个）**：agent-sprite-forge、Decepticon、Horizon、agent-wechat、raea、ragflow、Agent-Reach、skills、impeccable、hermes-agent
- **排除（1 个）**：[HeyPuter/everything](https://github.com/HeyPuter/everything) — 通用开源软件重建计划，与 AI 无直接关联

主题搜索 80 个项目均为 AI 相关，全部纳入分析。

---

## 二、今日速览

1. **Agent Skill 生态全面爆发**：今日 Trending 前列几乎被“Agent 技能/插件”类项目垄断，以 Claude Code 等 Agent Harness 为载体的 skill 仓库成为新的增长形态。
2. **Agent 感知基础设施升温**：Agent-Reach（让 Agent 读取全网平台）、firecrawl、crawl4ai 等数据接入工具热度居高不下，Agent 的“眼睛”成为刚需。
3. **上下文压缩/记忆赛道形成**：headroom、claude-mem、caveman、OpenViking 等围绕“给 Agent 减负”的项目集体崛起。
4. **攻击性 Agent 登榜**：Decepticon（自主红队攻击 Agent）单日 +2508 stars，安全攻防 Agent 化值得警惕。
5. **RAG 从检索演进为“上下文基础设施”**：RAGFlow 自我定位转型，向量库赛道与 reasoning-based RAG（PageIndex）并行分化。

---

## 三、各维度热门项目

### 🤖 AI 智能体/工作流（今日主战场）

| 项目 | Stars | 说明 |
|---|---|---|
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | +2508 today | 自主红队攻击 Agent，今日榜第一，Agent 能力向安全攻防外溢的标志性项目 |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | +2086 today | Agent Skills 将需求转化为 2D 游戏美术与可玩游戏，Agent 垂直创作 skill 的代表作 |
| [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | +1877 today | 开源微信桌面/CLI 客户端，为 AI Agent（OpenClaw）打通微信入口，Agent 接入社交软件的新方向 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 130,288（+1676 today） | 一个 CLI 让 Agent 读遍 Twitter/Reddit/B站/小红书，零 API 费用，Agent 感知层明星项目 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 331,756 | Agent Harness 性能优化系统，skills+记忆+安全一体化，全数据集中 star 数最高的 Agent 工具 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 149,924 | 100+ Agent/RAG 应用合集，Agent 开发的“配方库” |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,983 | 构建高可靠性 Agent 的事实标准编排框架 |

### 🔧 AI 基础工具

| 项目 | Stars | 说明 |
|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | +1134 today | 知名 TS 教育者 Matt Pocock 的个人 .agents 目录，skill 即代码的工程化范式样本 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | +561 today | 为编码 Agent 定义“设计词汇表”，审查并拦截 AI slop，Agent 质量控制新工具 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 129,454 | “少 token 办大事”：skill + 本地代理压缩 Agent 工具输出 |
| [ollama/ollama](https://github.com/ollama/ollama) | 191,873 | 本地模型运行入口，支持 Inkling/Kimi/GLM/DeepSeek 等 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,214 | IDE 深度集成的编码 Agent |
| [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | 569 | 统一 LLM 网关，多供应商转换+负载均衡 |

### 🔍 RAG/知识库/记忆

| 项目 | Stars | 说明 |
|---|---|---|
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 96,686（+280 today） | 定位从 RAG 引擎升级为“agent-native 上下文基础设施”，RAG 演进风向标 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,564 | 跨会话持久记忆，AI 压缩并回注上下文，兼容所有主流 Agent CLI |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,760 | 上下文压缩层：JSON 省 60-95% token，库/代理/MCP 三种形态 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 166,521 | 代码库→可查询知识图谱，无向量库的确定性 skill 方案 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | 41,444 | 无向量、推理式 RAG 文档索引，挑战传统 embedding 路线 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,262 | 自进化上下文数据库，统一 Agent 记忆/知识/技能 |

### 📦 AI 应用（垂直场景）

| 项目 | Stars | 说明 |
|---|---|---|
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | +1197 today | 个人 AI 新闻雷达，AI 信息过滤的个人化工具 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 84,771 | 把 Claude Code/Codex 等 Agent 装进手机、远程遥控电脑，移动端 Agent 客户端 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 87,668 | 文档→原生 PowerPoint，含动画/图表/旁白 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 91,595 | 本地运行的 AI 求职 Agent，CV 评分+简历定制 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 47,046 | macOS 语音+屏幕 Agent，“说话即操作” |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,954 | LLM 多市场股票分析+自动推送 |

### 🧠 大模型/训练

| 项目 | Stars | 说明 |
|---|---|---|
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 277,525（+390 today） | NousResearch 的“与你共同成长”的 Agent，开源社区的 Agent 旗舰 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | 200,438 | 经典深度学习框架，基础设施级存量 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | 170,501 | 模型定义框架事实标准，多模态训练+推理 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | 110,749 | 从零实现 ChatGPT 级 LLM，教育领域长青 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | 7,731 | LLM 评测平台，覆盖 100+ 数据集，模型评测基准枢纽 |

---

## 四、趋势信号分析

**Agent Skill 正在成为新的开源形态。** 今日 Trending 前 11 名中约 7 个与“以 skill 增强现有 Agent Harness”直接相关：skills、impeccable、agent-sprite-forge、ECC、caveman、last30days-skill 等均以 Claude Code/Codex/OpenClaw 为宿主。社区创新重心已从“造 Agent 框架”转向“为 Agent 造零件”，轻量、可组合、即装即用。

**Agent 的感知与减负两端同时爆发。** 一端是“让 Agent 看见更多”（Agent-Reach、firecrawl、crawl4ai、agent-wechat 接入微信），另一端是“让 Agent 消化更少”（headroom、caveman、claude-mem、Graphify），上下文经济成为核心矛盾，催生压缩/记忆/结构化三条路线。

**新方向首次集中登榜**：raea（自然语言驱动 GPU 渲染引擎）与 agent-sprite-forge（Agent 生成可玩游戏）指向“Agent 生成可视化/交互内容”；Decepticon 则是攻击性自主 Agent 的信号，安全社区与监管需要提前关注。

**与行业事件关联**：OpenClaw、Claude Code、Codex 等被高频引用为运行载体，说明头部 Agent CLI 已成为 skill 生态的“操作系统”，平台效应显著。

---

## 五、社区关注热点

- **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** — 零 API 费用读遍主流社交平台，是当前 Agent 数据感知层最实用的方案，今日 +1676 stars 印证需求强度。
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) / [caveman](https://github.com/JuliusBrussee/caveman)** — 上下文压缩赛道双雄，对任何做长会话 Agent 的开发者是降本刚需。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) + [PageIndex](https://github.com/VectifyAI/PageIndex)** — 无向量、确定性/推理式 RAG 的代表，可能重塑 RAG 技术选型。
- **[thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)** — Agent 接入微信生态的开路项目，中文场景独占价值。
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — 榜首攻击性 Agent，既是红队工具箱也是安全风险预演，建议安全团队跟踪研究。

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*