# AI 开源趋势日报 2026-11-30

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-30 01:55 UTC

---

# 《AI 开源趋势日报》2026-11-30

## 一、今日速览

今日热榜几乎被「**Agent Skills 生态**」全面占领——面向 Claude Code、Cursor、Codex 等编码智能体的技能包/插件库项目占据 Trending 前列（BugHunter、superpowers、stitch-skills 等），Agent Skills 正在成为新的开放标准。与此同时，HKUDS 的「CLI-Anything」提出「让所有软件 Agent 原生化」，进一步确认了 Agent 与 CLI 融合的基础设施趋势。知识基础设施（firecrawl +655）与上下文压缩（headroom、caveman）持续升温，token 成本优化已成独立赛道。中国市场方面，minimind、AutoClip、Vibe-Trading 等本地化 AI 项目表现强劲。

---

## 二、AI 相关性过滤结果

**排除的非 AI 项目（Trending）**：nginx/nginx（Web 服务器）、AFFiNE（知识库应用，AI 属性弱）、Ghost-Downloader-3（下载器）。其余 13 个 Trending 项目及主题搜索结果均判定为 AI 相关。

---

## 三、各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理引擎、开发工具、CLI）

- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** ⭐0（+622 today）
  「让所有软件 Agent 原生化」——将任意软件包装为 Agent 可调用的 CLI 接口，配 CLI-Hub 生态，今日爆发性登榜。
- **[ollama/ollama](https://github.com/ollama/ollama)** ⭐188.5K
  本地模型运行事实标准，已支持 Inkling、Kimi、GLM、MiniMax 等国产开源模型，是本地推理的默认入口。
- **[open-webui/open-webui](https://github.com/open-webui/open-webui)** ⭐159.8K
  用户友好的自托管 AI 前端，兼容 Ollama/OpenAI API，本地 AI 技术栈核心组件。
- **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** ⭐0（+101 today）
  Intel 推理优化与部署工具链，今日重新登榜，或与端侧推理需求回升相关。
- **[CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio)** ⭐53.9K
  桌面级 AI 工作台，聚合多模型、多 Agent，中文社区活跃度极高。

### 🤖 AI 智能体/工作流

- **[obra/superpowers](https://github.com/obra/superpowers)** ⭐0（+826 today）
  「真正可用的」Agent 技能框架与软件开发方法论，今日热榜第二，Agent Skills 方法论标杆。
- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** ⭐0（+1221 today）
  今日榜首（+1221）。85 项技能 + 681 个公开漏洞报告模式的红队/漏洞挖掘技能包，安全方向 Agent Skills 集大成。
- **[cursor/plugins](https://github.com/cursor/plugins)** ⭐0（+175 today）
  Cursor 官方插件规范与插件库，编码 Agent 平台生态正式化。
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** ⭐0（+332 today）
  Google 官方出手，遵循 Agent Skills 开放标准的技能库，兼容 Antigravity、Gemini CLI、Claude Code、Cursor。
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** ⭐267K
  「与你共同成长的 Agent」，个人智能体赛道的头部开源项目。
- **[browser-use/browser-use](https://github.com/browser-use/browser-use)** ⭐122K
  浏览器 Agent 基础设施，Web 自动化 Agent 事实标准。
- **[Codewhale/codewhale-hq](https://github.com/codewhale-hq/Codewhale)** ⭐41.2K
  Rust 编写的多端编码 Agent，支持多 Agent 舰队与 OS 级沙箱，工程化亮点突出。

### 📦 AI 应用

- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** ⭐0（+557 today）
  开源 OpusClip 替代品：本地优先的 AI 视频切片工具 + MCP server，一键长视频转短视频，今日中文社区爆款。
- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** ⭐0（+552 today）
  跨 Reddit/X/YouTube/HN 的主题调研 Agent 技能，输出有据可依的综述，研究型技能包代表。
- **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** ⭐0（+530 today）
  为各类编码 Agent 提供的 52 种编辑级图表设计技能，自包含 HTML+SVG，直击「Mermaid 丑图」痛点。
- **[mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance)** ⭐0（+715 today）
  应用商店合规 playbook：128 个拒审模式 + 117 个合规截止日（含 EU AI Act），合规即技能。
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** ⭐213K（+655 today）
  Agent 知识基础设施，单一 API 接入 550+ 数据源，搜索/抓取/检索一体化。
- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** ⭐73K（+353 today）
  两小时从零训练 64M 小模型，AI 教育类长青项目，今日重回热榜。

### 🧠 大模型/训练

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)**（同上，跨训练与应用教育双属性）
- **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** ⭐109.3K
  PyTorch 从零实现类 ChatGPT 模型的经典教程，LLM 教育领域标杆。
- **[huggingface/transformers](https://github.com/huggingface/transformers)** ⭐169.4K
  模型定义框架的事实标准，文本/视觉/音频/多模态全栈支持。
- **[open-compass/opencompass](https://github.com/open-compass/opencompass)** ⭐7.7K
  LLM 评测平台，覆盖 100+ 数据集，与国产模型评测生态深度绑定。
- **[skyzh/tiny-llm](https://github.com/skyzh/tiny-llm)** ⭐5.8K
  在 Apple Silicon 上构建迷你 vLLM，面向系统工程师的推理系统学习项目。

### 🔍 RAG/知识库（向量数据库、检索增强、记忆）

- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** ⭐81.2K
  LLM 前置上下文压缩器：编码 Agent 省 20%、JSON 省 60-95% token，token 经济学代表项目。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** ⭐155K
  将代码库/文档/SQL 转为可查询知识图谱，走「无向量存储、确定性 AST」的差异化路线。
- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** ⭐120.7K
  跨会话持久记忆：捕获-压缩-回注上下文，兼容所有主流编码 Agent。
- **[volcengine/OpenViking](https://github.com/volcengine/OpenViking)** ⭐43K
  字节跳动出品：自进化上下文数据库，统一 Agent 记忆、RAG 知识与技能。
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** ⭐69.6K
  Agent 记忆层基础设施，生产级持久上下文方案。
- **[PageIndex](https://github.com/VectifyAI/PageIndex)** ⭐40.8K
  「无向量、基于推理」的文档索引，代表 RAG 去向量化的技术反思。
- **[zilliztech/claude-context](https://github.com/zilliztech/claude-context)** ⭐12.7K
  让整个代码库成为编码 Agent 上下文的 MCP 搜索工具，Zilliz 向量库生态延伸。

---

## 四、趋势信号分析

**Agent Skills 已从概念爆发为生态**。今日热榜前 16 中有 6 个项目是面向编码 Agent 的技能/插件包（BugHunter、superpowers、diagram-design、last30days-skill、stitch-skills、app-store-compliance），且 Google Labs 官方入场发布遵循开放标准的技能库，Cursor 同步推出插件规范——「技能包」正在复制当年 MCP 的标准化路径，成为 2026 年底最确定的新赛道。技能内容呈现**专业化分工**：安全红队、合规法务、设计、调研各占一隅，说明市场从「通用 Agent」转向「垂直技能资产」。

第二个信号是**token 经济学**：caveman（少 token 回答）、headroom（上下文压缩）、claude-mem（记忆压缩）三项目共获极高关注，上下文成本已成为 Agent 规模化的第一瓶颈。第三，**去向量化的 RAG 反思**（graphify、PageIndex）与向量数据库阵营（milvus、qdrant）并行发展，「推理式检索 vs 嵌入式检索」的路线之争值得关注。此外，CLI-Anything 的登榜与 ollama 已集成多家国产模型，均指向「Agent 接管一切软件入口」与国产模型全球化双主线。

---

## 五、社区关注热点

- **Agent Skills 开放标准**：Google（stitch-skills）与 Cursor（plugins）今日同日入场，技能包兼容多 Agent 的「写一次、到处用」模式即将成型——建议开发者尽早评估将自己的领域知识封装为 skill 的机会。
- **[Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)**（+1221 today）：榜首项目，681 个公开漏洞模式库本身就是高价值数据资产，安全研究者必看。
- **[headroom](https://github.com/headroomlabs-ai/headroom) / [caveman](https://github.com/JuliusBrussee/caveman)**：上下文压缩赛道双雄，60-95% 的 JSON token 节省数据极具说服力，Agent 工程化降本刚需。
- **[CLI-Anything](https://github.com/HKUDS/CLI-Anything)**：「软件 Agent 原生化」理念 + CLI-Hub 分发模式，可能是 MCP 之后的下一个 Agent-软件接口标准候选。
- **[AutoClip](https://github.com/zhouxiaoka/autoclip)**：本地优先 + MCP server 的 AI 视频剪辑工具，OpusClip 开源替代 + 中文内容平台适配，内容创作者变现工具的典型样板。

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*