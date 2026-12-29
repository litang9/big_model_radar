# AI 开源趋势日报 2026-12-29

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-29 02:55 UTC

---

# 📰 AI 开源趋势日报 · 2026-12-29

---

## 一、今日速览

今日 Trending 榜被 **Agent 生态工具全面占领**——11 个上榜项目中 10 个与 AI 相关，且几乎全部服务于“让 Agent 落地”这一主线。**Agent-Reach**（+2232 今日新增）以“零 API 费用让 Agent 读取全网内容”登顶热榜，反映出社区对 **低成本数据接入层** 的强烈需求。同时，**Agent Skills（技能包）** 成为爆发性新品类：游戏美术生成、LinkedIn 内容运营等垂直技能包密集上榜。安全侧的 **自主红队攻击 Agent（Decepticon）** 与 **反检测浏览器（Moltskin-Browser）** 同日登榜，AI 安全攻防两端同步升温。

---

## 二、各维度热门项目

### 🔧 AI 基础工具（框架、SDK、开发工具、CLI）

| 项目 | Stars | 说明 |
|---|---|---|
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐191,761 | 本地模型运行时事实标准，已全面兼容 DeepSeek、GLM、MiniMax、Kimi 等国产/开源模型。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐162,383 | 最流行自托管 AI 前端界面，Ollama 最佳搭档。 |
| [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | ⭐0（+841 today）| Rust 编写的开源微信客户端，为桌面/CLI/API 及 AI Agent 提供微信接入通道，今日新上榜。 |
| [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) | ⭐0（+532 today）| 基于 Chromium 补丁的反检测指纹浏览器，为 Claude/GPT/Codex 等 Agent 提供隔离浏览器运行时。 |
| [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | ⭐569 | 通用 LLM 网关：单一 API 多供应商翻译 + 智能负载均衡。 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | ⭐129,260 | 面向编码 Agent 的本地 token 压缩代理，“少 token 办大事”。 |

### 🤖 AI 智能体/工作流（Agent 框架、自动化、多智能体）

| 项目 | Stars | 说明 |
|---|---|---|
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐128,809（+2232 today）| 今日榜首：一个 CLI 让 Agent 读取/搜索 Twitter、Reddit、YouTube、B站、小红书，零 API 费用。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐331,128 | Agent Harness 性能优化系统（技能、本能、记忆、安全），生态总星数第一。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐277,002 | “与你共同成长的 Agent”，NousResearch 出品的个人 Agent 基座。 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | ⭐0（+1546 today）| 面向红队的自主黑客 Agent，今日新增 stars 高居第二，安全方向爆发信号。 |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | ⭐0（+1492 today）| Agent Skills 新范式：将自然语言请求转为 2D 游戏美术乃至可玩游戏。 |
| [langgenius/dify](https://github.com/langgenius/dify) | ⭐163,885 | Agentic 工作流 + RAG 一体化协作平台，持续保持头部地位。 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | ⭐46,929 | 构建可靠 Agent 的图编排框架，工程化首选。 |
| [lusor-ai/lusor](https://github.com/lusor-ai/lusor) | ⭐0（+920 today）| 将 Agent 部署到云端真实 iOS/Android 设备的移动端 Agent 基础设施，今日新上榜。 |

### 📦 AI 应用（垂直场景解决方案）

| 项目 | Stars | 说明 |
|---|---|---|
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | ⭐0（+1853 today）| 用 AI 构建个人新闻雷达，热榜第二，中文开发者作品。 |
| [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | ⭐0（+910 today）| 12 个 Claude Code/Codex 技能包：自动撰写 LinkedIn 帖子与评论，内容工程化。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | ⭐127,700 | Agentic 金融研究多智能体系统，量化领域标杆。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐78,919 | LLM 驱动的多市场股票分析，零成本定时运行。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐151,184 | 主题一键生成高清短视频的自动化 AI 工作流。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐87,488 | 文档/主题转原生 PowerPoint 演示文稿，含动画、图表与语音旁白。 |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | ⭐0（+1071 today）| 复杂文档转 LLM-ready Markdown/JSON，Agentic 工作流的数据前处理刚需。 |

### 🧠 大模型/训练（模型、训练框架、评估）

| 项目 | Stars | 说明 |
|---|---|---|
| [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐170,474 | 模型定义框架基石，文本/视觉/音频/多模态全覆盖。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | ⭐106,532 | 深度学习训练框架底座。 |
| [NVIDIA/warp](https://github.com/NVIDIA/warp) | ⭐0（+680 today）| NVIDIA 官方 Python GPU 加速仿真/机器人/ML 框架，今日上榜。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐110,684 | PyTorch 从零实现 LLM，教育类标杆。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | ⭐7,728 | LLM 评测平台，支持 100+ 数据集，评测侧基础设施。 |

### 🔍 RAG/知识库（向量数据库、检索增强、知识管理）

| 项目 | Stars | 说明 |
|---|---|---|
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | ⭐225,076 | Agent 知识基础设施，连接 Agent 与全网。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐96,292 | Agent 原生数据库，RAG 引擎演化为上下文基础设施。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | ⭐89,540 | 开源爬虫 + 云端 AI 抓取 API，RAG 数据获取层主力。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | ⭐44,214 | 字节跳动出品的自进化上下文数据库，统一 Agent 记忆、RAG 与技能。 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | ⭐41,441 | 无向量、基于推理的文档索引 RAG，技术路线新颖。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | ⭐46,965 | 高性能云原生向量数据库。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐166,049 | 代码库转可查询知识图谱的 Claude Code 技能，本地 AST 解析、无需向量库。 |

> 过滤说明：Trending 榜中 [google/or-tools](https://github.com/google/or-tools)（运筹学求解器）与 AI 无直接关联，已排除；主题搜索中的 tesseract、cs-video-courses 等传统 ML/教育项目保留于 🧠 类但不作为重点。

---

## 三、趋势信号分析

**1. Agent Skills（技能包）成为爆发性新品类。** 今日热榜上 agent-sprite-forge（+1492）、linkedin-skills（+910）均为面向 Claude Code / Codex 的垂直技能包，配合主题搜索中 ECC（Agent Harness）、caveman（token 压缩）、claude-mem（会话记忆）等，表明生态重心已从“造 Agent 框架”转向“给 Agent 装备技能与优化运行时”。

**2. 低成本数据接入是最大痛点。** Agent-Reach（+2232，今日第一）主打“零 API 费用”读取 Twitter/Reddit/小红书，与 Firecrawl、crawl4ai 的持续高热互相印证：Agent 的“眼睛”正在成为独立基础设施层。

**3. AI 安全攻防同日爆发。** Decepticon（自主红队攻击 Agent，+1546）与 Moltskin-Browser（Agent 反检测指纹浏览器，+532）同日登榜，预示“Agent 对抗 Agent”的安全赛道正在成型。

**4. 端侧与移动 Agent 落地。** lusor（云端真实手机部署）、dsh-Go（手机本机运行 Claude Code/Codex）、freefall（macOS 语音+屏幕 Agent）集中出现，Agent 正从终端 CLI 走向跨设备场景。

---

## 四、社区关注热点

- **[Agent-Reach](https://github.com/Panniantong/Agent-Reach)** — 今日新增 stars 第一（+2232），免 API 费读取全网社交平台，做 Agent 数据层的开发者必看。
- **[Decepticon](https://github.com/BitterSecurity/Decepticon)** — 自主红队攻击 Agent，+1546 今日新增，AI 安全是 2026 年确定性增长方向。
- **[agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) + [linkedin-skills](https://github.com/sergebulaev/linkedin-skills)** — Agent Skills 商业化范本：一个技能包即一个产品，值得内容/工具开发者借鉴。
- **[OpenViking](https://github.com/volcengine/OpenViking)** — 字节出品的 Agent 统一上下文库（记忆+RAG+技能），44k stars，国内大厂 Agent 基建风向标。
- **[MinerU](https://github.com/opendatalab/MinerU) / [Graphify](https://github.com/Graphify-Labs/graphify)** — 文档→Markdown 与代码库→知识图谱两条数据前处理路线，均为 Agentic 工作流的刚需入口。

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*