# AI 开源趋势日报 2026-12-22

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-22 02:07 UTC

---

# AI 开源趋势日报（2026-12-22）

## 一、AI 相关性筛选说明

Trending 榜单 16 个项目中，排除非 AI 项目 1 个：**HuskerMinion/techo5**（Echo Show 开源固件，Home Assistant 语音卫星虽涉及语音但核心是硬件固件项目）。其余 15 个均为 AI 相关，纳入分析。

---

## 1. 今日速览

今日热榜被**“Agent 技能/Harness 生态”** 全面占领——agentic-awesome-skills、ECC、jcode、MengTo/Skills 等多个项目围绕 Claude Code / Codex / Cursor 的可复用技能与代理性能优化展开，显示 AI 编程代理已进入“技能商品化”阶段。垂直应用爆发：本地 ElevenLabs 替代品 VoiceStudio（+1640）与代码驱动影片生成 cinetic（+1926）领涨。基础设施层面，HiveForensics 的 knolo-core 提出“可验证知识镜像”这一新范式，Google GNM 开源参数化人体感知模型，Agent 间知识共享与具身智能成为新叙事。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架/SDK/推理/CLI/安全）

| 项目 | Stars | 说明 |
|---|---|---|
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐190,981 | 本地 LLM 运行标准入口，已覆盖 Inkling、Kimi、GLM、DeepSeek 等新模型 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | ⭐128,079 | "few token do trick"——面向 coding agent 的 token 压缩代理，成本优化刚需 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | +793 today | 本地优先 Rust/GPUI 会议笔记 AI，Granola 的开源替代，隐私叙事 |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | +678 today | LLM 漏洞扫描器，随 Agent 权限扩大，LLM 安全审计需求升温 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | +442 today | Rust 编写的高性能 coding agent harness，主打多代理重负载工作流 |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | +1134 today | 开源渗透测试 Harness，Agent 能力向安全攻防场景延伸 |

### 🤖 AI 智能体/工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | +753 today | 3899+ 可复用 Agent 技能，覆盖 Claude Code/Codex/Cursor/Gemini CLI，技能生态聚合入口 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐326,346 (+616) | Agent Harness 性能优化系统（技能+本能+记忆+安全），总星数惊人 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | ⭐123,559 | "人手一个"的工作代理管理应用，Agent 管理层开始成型 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | ⭐124,070 | Stealth Bench V2 通过率 90.5% 第一，Agent 浏览器基础设施 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | ⭐39,361 | Agent 前端栈与 AG-UI 协议，生成式 UI 方向 |
| [scenario-labs/skills](https://github.com/scenario-labs/skills) | +115 today | 通过 MCP 驱动 Blender/Maya/Unreal/Unity 的创作专家团队，Agent 进入 3D 生产管线 |

### 📦 AI 应用（垂直场景）

| 项目 | Stars | 说明 |
|---|---|---|
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | +1926 today | 今日榜首，代码驱动的电影级影片/动效生成，"coding agent 当导演" |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | +1640 today | 全本地 ElevenLabs 替代品：语音克隆/配音/有声书，支持 646 种语言 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐89,918 | AI 求职代理：简历评分、ATS 简历定制、面试准备一条龙 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐86,072 | 生成原生 PPT（含形状/动画/图表），办公场景爆款 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | ⭐41,752 (+311) | HKUDS 出品个人交易 Agent，与 daily_stock_analysis 呼应，AI 炒股持续走热 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐78,191 (+137) | LLM 多市场股票分析，零成本定时运行，中文社区人气项目 |

### 🧠 大模型/训练/数据

| 项目 | Stars | 说明 |
|---|---|---|
| [google/GNM](https://github.com/google/GNM) | +1839 today | Google 开源参数化人体模型与感知栈（GNM Head），具身智能/人形机器人方向 |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | +396 today | 面向 AI 训练/推理的高性能分布式文件系统，训练底座 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐77,671 | “2 小时训出 64M 大模型”，教育与极简训练标杆 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐110,348 | 从零实现 ChatGPT 级 LLM 的经典教程 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | ⭐7,709 | LLM 评测平台，覆盖 100+ 数据集 |

### 🔍 RAG/知识库/记忆

| 项目 | Stars | 说明 |
|---|---|---|
| [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | +471 today | 新范式：可验证的“知识镜像”（Knowledge Image）+ digest 锚定 + MCP 挂载，Agent 间知识共享无需向量库 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐163,633 | 代码库→可查询知识图谱，确定性 AST 解析，“无向量库 RAG”路线代表 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | ⭐43,939 | 自进化上下文数据库，统一 Agent 记忆/RAG/技能 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐70,805 | Agent 记忆层标准件，生产级持久化上下文 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐82,434 | 工具输出/日志/RAG 分块压缩，JSON 省 60-95% token |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | ⭐41,412 | 无向量、推理式文档索引 RAG，与 graphify 同属“反向量”潮流 |

---

## 3. 趋势信号分析

**三个信号尤为突出：**

1. **Agent 技能生态商品化**：今日热榜近半数项目（agentic-awesome-skills、ECC、MengTo/Skills、scenario-labs/skills）都在做同一件事——把 coding agent 的“技能”打包为可复用、可发现、可安装的商品。这意味着 Claude Code / Codex 已成为事实上的“Agent 运行时”，围绕它的技能市场正在复制当年 VS Code 插件生态的路径。

2. **“无向量库”知识管理新范式**：graphify（知识图谱）、PageIndex（推理式索引）、knolo-core（可验证知识镜像）、caveman/headroom（token 压缩）共同指向对传统向量 RAG 的反思——确定性、可解释、可验证的检索方案正在聚合成一股反向潮流，knolo-core 的“Agent 间知识共享”是全新方向首次登榜。

3. **本地优先 + 多模态垂类爆发**：VoiceStudio（+1640）、cinetic（+1926）、anarlog（+793）都是本地运行、替代商业 SaaS 的路线，隐私与成本是核心驱动力；Google GNM 开源则呼应具身智能热潮，或与人形机器人产业进展相关。

---

## 4. 社区关注热点

- **[agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)**（+753）：技能聚合入口，观察 Agent 生态演进的最佳窗口，可对比 ECC、MengTo/Skills 判断技能格式是否走向标准化。
- **[knolo-core](https://github.com/HiveForensics-AI/knolo-core)**（+471）：新概念“Knowledge Image”+ MCP 挂载 + 可验证性，Agent 间知识共享值得早期跟踪。
- **[cinetic](https://github.com/Leonxlnx/cinetic)**（+1926）：今日榜首，coding agent 生成电影级内容，视频生成与代码工作流结合的代表案例。
- **[garak](https://github.com/NVIDIA/garak)**（+678）：LLM 漏洞扫描，随 Agent 权限和自主性扩大，安全审计将成为必选项。
- **“反向量 RAG”阵营**：[graphify](https://github.com/Graphify-Labs/graphify) + [PageIndex](https://github.com/VectifyAI/PageIndex)：确定性/推理式检索在个人设备场景的优势明显，开发者选型 RAG 方案时值得评估。

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*