# AI 开源趋势日报 2026-12-03

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-02 16:04 UTC

---

# AI 开源趋势日报 · 2026-12-03

## 一、今日速览

今日 GitHub Trending 的最大主题是 **"Agent Skills 生态的爆发”**——Claude-BugHunter、superpowers、diagram-design、last30days-skill、stitch-skills 等一批面向编码智能体的“技能包/方法论”项目集体登榜，表明社区关注点正从“造 Agent”转向“给 Agent 喂技能”。HKUDS 连放两个新项目（CLI-Anything、nanobot），加上 minimind 持续霸榜，学术系团队商业化/影响力输出活跃。中文 AI 应用侧，AutoClip（开源 OpusClip 替代品）以 +793 今日新增表现亮眼。RAG/向量库赛道则呈现“去向量、重记忆与上下文”的技术路线分化。

## 二、各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理引擎、CLI）

- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** ⭐0（+578 today）
  HKUDS 新作，宣称“让所有软件 Agent 原生化”，CLI 是 Agent 操控软件的核心通道，方向契合当下 Agent 生态，首日即冲榜。
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** ⭐215,061（+842 today）
  Web 爬取 + 知识基础设施，为 Agent 提供实时外部数据，“Alexandria”库概念瞄准 Agent 知识底座，今日大涨。
- **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** ⭐0（+157 today）
  Intel 老牌推理优化工具包，本地推理部署持续有稳定热度。
- **[ollama/ollama](https://github.com/ollama/ollama)** ⭐188,857
  本地模型运行的事实标准入口，支持 Inkling、Kimi、GLM、DeepSeek 等新模型上架。
- **[can1357/oh-my-pi](https://github.com/can1357/oh-my-pi)** ⭐40,371
  “IDE 内建的编码 Agent”，代表编码 Agent 与 IDE 深度融合的新形态。

### 🤖 AI 智能体/工作流

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** ⭐0（+1593 today，今日榜首）
  85 项技能 + 681 个已披露漏洞报告模式的 Claude Code 红队技能包，AI 安全 + Skills 双热点叠加，今日最强。
- **[obra/superpowers](https://github.com/obra/superpowers)** ⭐0（+975 today）
  被广泛引用的 Agent 技能框架与开发方法论，"skills as methodology"范式代表。
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** ⭐267,716
  NousResearch 出品的个人 Agent，"grows with you"定位（自进化能力）是 Agent 记忆/成长方向标杆。
- **[zhayujie/CowAgent](https://github.com/zhayujie/CowAgent)** ⭐48,177
  一行安装的个人 Agent Harness，多智能体、多模型、多通道，自进化 + 技能体系。
- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** ⭐315,064
  跨 Claude Code/Codex/Cursor 的 Agent Harness 性能优化体系（技能、本能、记忆、安全），skills 榜单里的头部项目。

### 📦 AI 应用

- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** ⭐0（+793 today）
  本地优先的开源 OpusClip 替代品，长视频自动剪辑 + MCP server，AI 视频赛道 + 本地化双热点。
- **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** ⭐0（+807 today）
  为编码 Agent 打造的 54 类编辑级图表设计技能，“反 Mermaid 粗糙图”卖点精准。
- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** ⭐74,706（+557 today）
  两小时训出 64M 小模型，教育与 AI 双属性使其长期霸榜（详见大模型类）。
- **[ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** ⭐75,710
  LLM 驱动的多市场股票分析，零成本定时运行，垂直场景 Agent 应用代表。
- **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)** ⭐81,964
  文档/主题 → 原生 PowerPoint（含动画、图表、旁白），办公场景爆款。

### 🧠 大模型/训练

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** ⭐74,706（+557 today）
  “2 小时训 LLM”的教育型训练项目，中文社区现象级，训练教学价值极高。
- **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** ⭐109,454
  PyTorch 从零实现 ChatGPT 级 LLM 的经典教材仓库，长青。
- **[skyzh/tiny-llm](https://github.com/skyzh/tiny-llm)** ⭐5,830
  在 Apple Silicon 上手写 mini-vLLM + Qwen 推理系统，LLM 推理系统工程学习最佳入口。
- **[open-compass/opencompass](https://github.com/open-compass/opencompass)** ⭐7,664
  支持 100+ 数据集的 LLM 评测平台，评测基础设施地位稳固。
- **[FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos)** ⭐209
  零停顿 MoE 推理（前瞻预测 + 异步 DMA 预取），前沿推理系统研究值得关注。

### 🔍 RAG/知识库

- **[volcengine/OpenViking](https://github.com/volcengine/OpenViking)** ⭐43,143
  火山引擎“自进化上下文数据库”，统一 Agent 记忆、知识 RAG 与技能，话题性极强。
- **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** ⭐40,870
  "Vectorless RAG"——用推理替代向量检索，代表 RAG 去向量化的新路线。
- **[topoteretes/cognee](https://github.com/topoteretes/cognee)** ⭐33,801
  开源 AI 记忆平台，用小模型给 Agent 长期记忆。
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** ⭐69,935
  Agent 记忆层基础设施事实标准，生产级落地代表。
- **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** ⭐13,850
  MLSys2026 最佳论文，存储节省 97% 的本地化 RAG。
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** ⭐81,352
  压缩工具输出/RAG 分块再进 LLM（20%~95% token 节省），上下文成本优化新赛道。

## 三、趋势信号分析

今日最强的爆发性信号是 **Agent Skills 生态成型**：热榜前 5 中有 4 个是技能包或技能框架（BugHunter、superpowers、diagram-design、last30days-skill），加上 cursor/plugins、google-labs-code/stitch-skills、app-store-compliance，说明"Agent Skills 开放标准”已跨厂商落地（Claude Code、Codex、Cursor、Gemini CLI、Antigravity 通吃），技能分发正在成为新的开源内容形态——相当于 Agent 时代的“包管理/插件市场”，且安全红队、合规、设计等垂直技能价值被验证。其次是**Agent 上下文经济学**：headroom（token 压缩）、caveman（短答案代理）、claude-mem（跨会话记忆）集体高 stars，反映长上下文成本焦虑。技术路线上，OpenViking 与 PageIndex 代表“记忆/上下文数据库”与“去向量 RAG”两条对传统向量库的颠覆路线，值得警惕 Milvus/Qdrant 类生态的演进压力。此外 HKUDS（港大）多项目齐发（CLI-Anything、nanobot、Vibe-Trading、DeepTutor），与大模型厂商密集上新（Ollama 描述中 Inkling、Kimi、GLM 等模型）共同推高了本地化与 Agent 原生改造的热度。

## 四、社区关注热点

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** — 今日 +1593 榜首；681 个真实漏洞报告模式驱动的红队技能库，是研究“高质量 Skills 该长什么样”的最佳样本。
- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** — "Agent 原生化所有软件”切入 CLI-Hub 生态卡位，观察 Agent-软件交互标准之争的关键项目。
- **[volcengine/OpenViking](https://github.com/volcengine/OpenViking)** — 记忆 + RAG + 技能统一为“上下文数据库”，可能是下一代 Agent 基础设施的雏形。
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** — token 成本优化的库/代理/MCP 三形态方案，Agent 工程降本刚需。
- **Agent Skills 开放标准生态（[cursor/plugins](https://github.com/cursor/plugins)、[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)）** — 多厂商兼容的技能规范正在形成，现在是技能开发者抢占早期红利的窗口期。

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*