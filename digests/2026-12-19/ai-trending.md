# AI 开源趋势日报 2026-12-19

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-18 23:40 UTC

---

# AI 开源趋势日报 · 2026-12-19

## 一、筛选说明

Trending 榜单中剔除非 AI 项目：`php/php-src`（语言解释器）、`aquasecurity/trivy`（安全扫描）、`commaai/openpilot`（虽涉及 AI 但以机器人驾驶辅助系统为主，边缘相关，仅作提及）。主题搜索中剔除：`Developer-Y/cs-video-courses`（CS 课程列表）、`paperless-ngx/paperless-ngx`（文档管理，AI 相关性弱）、`meilisearch`（搜索引数据库，向量属性边缘）。其余项目均纳入分析。

---

## 二、今日速览

1. **“Agent Skills（智能体技能）”生态全面爆发**：今日 Trending 前五名中，mattpocock/skills、obra/superpowers、google-gemini/gemini-skills、openai/plugins 四个项目均围绕 Claude Code 风格的 agent skills 展开，OpenAI 与 Google 官方入场是关键信号。
2. **“上下文工程”成为 RAG 之后的下一个战场**：headroom（token 压缩）、claude-mem（持久记忆）、caveman（短回复代理）等围绕“给 agent 喂什么上下文”的基础设施项目星数惊人。
3. **Trending 当日新增星数与长期星数严重背离**：今日热榜以新项目/低总星项目为主（skills +1242、claude-code-best-practice +1179），而搜索榜单显示 Agent Harness、个人 Agent 产品动辄十万级星，市场进入“新赛道快速洗牌期”。
4. **本土硬件与国产模型生态持续深化**：vllm-ascend（华为昇腾）、QwenPaw、CowAgent、daily_stock_analysis 等中文项目活跃度高。

---

## 三、各维度热门项目

### 🔧 AI 基础工具（框架、SDK、CLI、开发工具）

| 项目 | Stars | 说明 |
|---|---|---|
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐190,653 | 本地大模型运行事实标准，已覆盖 Kimi、GLM、DeepSeek、gpt-oss、Qwen 等全家桶，是国产模型本地化落地的第一入口。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | +1242 today | TypeScript 界知名教育者出品的 "Real Engineer" agent skills 集合，今日热榜第一，代表个人开发者 skills 分发模式的成型。 |
| [openai/plugins](https://github.com/openai/plugins) | +1117 today | OpenAI 官方插件仓库，与 Claude skills 格式直接竞争，官方入场标志“agent 插件协议”标准化之争开始。 |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | +711 today | Google 官方为 Gemini API/SDK 提供的 skills 库，三大厂商同日竞逐 skills 生态。 |
| [obra/superpowers](https://github.com/obra/superpowers) | +715 today | Agent skills 框架 + 软件开发方法论，将 skills 从“提示词合集”提升为工程体系。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) — 归入应用 | — | — |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐82,284 | 编码 agent 省 20% token、JSON 省 60-95% 的压缩层（库/代理/MCP），上下文工程赛道头部项目。 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | ⭐41,419 | 将 IDE 原生接入编码 agent 的终端工具，代表“agent 深度嵌入 IDE”方向。 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | ⭐41,276 | Rust 编写、全平台、OS 级沙箱、session receipts 的开源编码 agent，安全性卖点突出。 |

### 🤖 AI 智能体/工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐324,710 | Agent harness 性能优化系统（skills/记忆/安全/研究式开发），全榜星数第一，跨 Claude Code/Codex/Cursor 通用。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐274,261 | “与你一起成长的 agent”，NousResearch 出品，开源个人 agent 顶流。 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | ⭐127,504 | “少 token 办大事”——本地代理压缩编码 agent 输出，幽默定位但直击 token 成本痛点。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | ⭐221,719 | Agent 的网络知识基础设施，已从爬虫扩展到 "Alexandria" 全网知识库。 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | +1179 today | “从 vibe coding 到 agentic engineering” 的最佳实践集，今日 +1179，反映社区对 agent 工程化的饥渴。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | ⭐188,613 | 老牌自主 agent 转型为“AI 专家团队”平台，持续演进。 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | ⭐48,407 | 中文生态个人 agent harness，自进化记忆 + 多渠道部署，一行安装。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐121,949 | 一个 CLI 让 agent 读取 Twitter/Reddit/小红书/B站，零 API 费，数据获取层爆款。 |

### 📦 AI 应用（垂直场景）

| 项目 | Stars | 说明 |
|---|---|---|
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | ⭐148,508 | 100+ agent/RAG 应用模板合集，是应用层“标准件库”。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐161,456 | 支持多后端的本地 AI 界面事实标准，自托管 UI 第一选择。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐149,703 | 一键生成高清短视频，AIGC 内容生产标杆。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐77,553 | LLM 多市场股票分析 + 零成本定时运行，中文金融 agent 应用头部。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | ⭐126,693 | 学术背景的 agentic 金融研究框架，多 agent 协作做投研。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐89,372 | AI 求职 agent：简历评分、ATS 简历定制、面试准备，本地跑在 Claude Code 等 CLI 上。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | +768 today | 由编码 agent “导演”的代码生成电影级动态设计，今日 +768，AIGC 视频新玩法。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐85,505 | 文档转原生 PPT（含动画、图表、配音），办公场景爆款。 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | +16 today | 本地优先的 AI 会议笔记（Granola 开源替代），Rust/GPUI 技术栈值得关注。 |

### 🧠 大模型/训练/推理

| 项目 | Stars | 说明 |
|---|---|---|
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐77,433 | “2 小时从 0 训 64M 大模型”，LLM 教育训练赛道中文第一。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐110,178 | PyTorch 手写 ChatGPT 式 LLM，全球 LLM 教育第一教材。 |
| [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) | +30 today | vLLM 的华为昇腾硬件插件，国产算力 + 开源推理栈对接的关键工程。 |
| [datamllab/OpenEBFM](https://github.com/datamllab/OpenEBFM) | ⭐661 | 能量基模型（EBM）基础模型的训练与扩展，非常规架构的前沿探索。 |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | ⭐208 | MoE 推理零停顿：前瞻预测 + 异步 DMA 预取，SSD I/O 优化 + MLA 混合注意力，推理 infra 新锐。 |
| [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) | +37 today | NVIDIA 物理 AI 模型框架，训练/部署一体化，具身与科学计算方向。 |

### 🔍 RAG/知识库/记忆

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐162,466 | 将代码库/文档/SQL/PDF 转为可查询知识图谱，**无向量库**的确定性 AST 解析——RAG 话题下星数第一，标志性转向。 |
| [Graphify-Labs/graphify 之外补充：] [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐95,677 | 从 RAG 引擎演化为 “agent-native 数据库” / 上下文基础设施。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐70,690 | Agent 记忆层事实标准，生产级持久上下文。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐123,351 | 跨会话持久 agent 记忆，AI 压缩 + 上下文注入，兼容所有主流 agent CLI。 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | ⭐41,392 | “Vectorless、推理式 RAG” 的文档索引——与 graphify 共同印证去向量化的 RAG 范式争论。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | ⭐43,844 | 字节跳动出品的自进化上下文数据库，统一记忆/RAG/技能三层。 |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | ⭐68,160 | 港大开源终身个性化辅导系统，教育 RAG 落地。 |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | ⭐13,877 | MLSys 2026 最佳论文：省 97% 存储、端侧私密的 RAG on Everything。 |

---

## 四、趋势信号分析

**1. “Skills 生态”是今日最强信号，且已进入厂商标准战。** mattpocock/skills、obra/superpowers（个人/社区）、openai/plugins、google-gemini/gemini-skills（官方）同日霸榜，说明 Claude 的 AGENTS.md/skills 格式已被市场验证，OpenAI 与 Google 正式跟进。可预见 2027 年上半年将出现事实标准之争，skills 格式的互操作性（一份 skill 跑所有 agent）是开发者最大机会点。

**2. 上下文工程接棒 Prompt 工程。** headroom、caveman、claude-mem、mem0、OpenViking 等项目的共同主题是“在 token 预算内喂对上下文”——压缩、记忆持久化、去冗余。这直接关联近期长上下文模型成本仍高、agent 多轮调用 token 爆炸的现实痛点。

**3. “Vectorless RAG”浮出水面。** graphify（16 万星）与 PageIndex（“推理式 RAG”）均明确打出“无向量库”旗号，用确定性解析/推理替代嵌入检索，是对传统向量 RAG 的范式挑战，与近期推理模型能力跃升直接相关。

**4. 硬件多元化持续。** vllm-ascend 登榜反映国产算力 + 开源推理栈的组合正在成为刚需工程，而非政治表态。

---

## 五、社区关注热点

- **[mattpocock/skills](https://github.com/mattpocock/skills)**（+1242/日）：skills 分发的“个人 KOL 模式”样本，值得研究其目录结构与技能组织方式，学习成本极低。
- **[openai/plugins](https://github.com/openai/plugins) vs [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)**：两大官方 skills 仓库同日上榜，跟踪其格式差异与收敛趋势，早做兼容层就是早占赛道。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)**（⭐162k）：无向量库的代码库知识图谱，Claude Code/Cursor 即插即用，是当前 RAG 范式之争中立场最鲜明的项目。
- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)**（⭐127k）：极简定位但精准解决编码 agent token 成本，可与 headroom 组合构建完整的 token 节省链路。
- **[fastrepl/anarlog](https://github.com/fastrepl/anarlog)**：Rust/GPUI 本地优先的 AI 会议笔记，BYOK + SQLite，代表“隐私优先 + 原生性能”的新一代 AI 端应用技术栈。

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*