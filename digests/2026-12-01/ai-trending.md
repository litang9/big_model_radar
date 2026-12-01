# AI 开源趋势日报 2026-12-01

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-01 09:22 UTC

---

# AI 开源趋势日报（2026-12-01）

## 一、筛选说明

**Trending 榜单剔除的非 AI 项目（3 个）**：
- nginx/nginx（通用 Web 服务器）
- toeverything/AFFiNE（泛知识管理工具，AI 相关性弱）
- XiaoYouChR/Ghost-Downloader-3（普通下载器）

**剔除的弱相关项**：Developer-Y/cs-video-courses（课程列表）、JuliaLang/julia（通用语言）等归入非 AI 类略去。其余 13 个 Trending 项目与主题搜索的 79 个 AI 项目进入分类。

---

## 二、今日速览

今日热榜几乎被「Agent Skills 生态」统治——围绕 Claude Code、Cursor、Codex 等编码智能体的技能包/框架项目占据 Trending 前列（Claude-BugHunter、superpowers、stitch-skills 等），「Agent Skills 开放标准」正成为新的社区公约。工具侧，CLI-Anything 提出「让所有软件 Agent-Native 化」，Firecrawl 持续领跑智能体数据基础设施。教育侧 minimind（2 小时训 64M 模型）热度回升，反映开发者从「用模型」转向「懂模型」。上下文压缩与 Agent 记忆（claude-mem、headroom、caveman）成为新的基础设施赛道，值得高度关注。

---

## 三、各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理、CLI、开发工具）

| 项目 | Stars | 说明 |
|---|---|---|
| [cursor/plugins](https://github.com/cursor/plugins) | +247 today | Cursor 官方插件规范与插件库，编码智能体生态平台化的标志性动作 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 214k（+794 today） | Agent 知识基础设施，今日同时上热榜与 LLM 主题榜，热度持续 |
| [ollama/ollama](https://github.com/ollama/ollama) | 188k | 本地模型运行事实标准，支持 DeepSeek、GLM、Kimi 等国产开源模型 |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | +723 today | 「让所有软件 Agent-Native」，为智能体提供统一 CLI 访问层，新概念项目爆发式登榜 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | +143 today | 老牌推理优化部署工具包，稳定回归热榜 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 159k | 最流行的本地 AI 前端界面 |

### 🤖 AI 智能体/工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | +1516 today（榜首） | Claude Code 安全技能包：85 技能 + 681 披露报告模式，红队工程化 |
| [obra/superpowers](https://github.com/obra/superpowers) | +911 today | Agent 技能框架 + 软件开发方法论，「技能即方法论」的代表 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 267k | 「与你一起成长的智能体」，超高 stars 的个人 Agent 基座 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 313k | Agent Harness 性能优化系统：技能、本能、记忆一体化 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 124k | Token 压缩代理：更短回答、更小工具输出，可还原原文 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48k | 开源个人助理 Agent Harness，一行安装、自我进化 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 122k | 浏览器智能体基础设施，Agent 操作 Web 的标准件 |

### 📦 AI 应用（垂直场景）

| 项目 | Stars | 说明 |
|---|---|---|
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | +741 today | 开源 OpusClip 替代品：本地优先 AI 剪辑 + MCP，一键长转短 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | +763 today | 跨 Reddit/X/YouTube/HN 聚合研究并生成有据摘要的 Agent 技能 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlactory/diagram-design) | +683 today | 为各家编码 Agent 提供的 52 类专业图表设计资源 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 81k | 文档/主题 → 原生 PPT（含图表、动画、旁白） |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 85k | AI 求职智能体：扫岗位、打分、定制简历、跟踪投递 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | +320 today | CI/CD 可靠性 Agent，SRE 场景 Agent 化 |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | +538 today | 应用商店合规守则（128 拒审模式 + EU AI Act 等 117 项节点），含 Agent 技能 |

### 🧠 大模型/训练

| 项目 | Stars | 说明 |
|---|---|---|
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 74k（+681 today） | 2 小时从零训 64M LLM，中文教育向训练项目标杆，今日双榜在列 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | 109k | PyTorch 从零实现类 ChatGPT 模型，经典教材级项目 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | 169k | 模型定义框架事实标准 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | 5.8k | Apple Silicon 上手写迷你 vLLM，推理系统学习佳作 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | 7.6k | LLM 评测平台，覆盖 100+ 数据集与主流模型 |

### 🔍 RAG/知识库/记忆

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 155k | 代码库→可查询知识图谱的技能，无向量库的确定性方案 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 121k | 跨会话持久上下文，支持所有主流编码 Agent |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43k | 字节跳动自进化上下文数据库：统一记忆、RAG、技能 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81k | 工具输出/RAG 块的 LLM 前置压缩，最高省 95% token |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 95k | Agent 原生 RAG 引擎/上下文基础设施 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | 40k | 无向量、推理式 RAG 文档索引，范式转换尝试 |

---

## 四、趋势信号分析

**（1）Agent Skills 成为爆发性品类。** 今日 Trending 前 10 中至少 5 个项目是「技能包 / skills 框架」（BugHunter、superpowers、stitch-skills、last30days-skill、diagram-design），且多项目明确标注兼容「Agent Skills 开放标准」。这说明编码智能体生态正从「模型竞争」转向「能力资产竞争」——技能包成为可分发、可复用的生产资料，Cursor 官方 plugins 规范上线进一步确认平台化趋势。

**（2）新兴技术栈方向**：①「上下文经济」——caveman、headroom 等压缩类项目与 claude-mem、OpenViking 等记忆类项目共同构成 Token 成本/上下文窗口约束下的新基础设施层；②「Agent-Native 软件改造」——CLI-Anything 首次登榜即 +723，代表社区开始系统性为存量软件补齐 Agent 接口。

**（3）与大模型行业事件关联**：Ollama 描述中 Kimi、GLM、MiniMax、DeepSeek 等国产开源模型并列主流，印证国产模型全球渗透；Google（stitch-skills）、Cursor、字节（OpenViking）、阿里（zvec）大厂密集布局 Agent 基础设施，行业共识已收敛到「Agent + 记忆 + 知识」三层架构。教育侧 minimind 回暖暗示模型底座普及后，开发者开始补底层训练认知。

---

## 五、社区关注热点

- **[Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)**（+1516，今日榜首）：安全红队工程化的最佳范本，也预示「安全技能包」将成为企业采购 Agent 的刚需配套。
- **Agent Skills 开放标准生态**（[superpowers](https://github.com/obra/superpowers)、[stitch-skills](https://github.com/google-labs-code/stitch-skills)）：一次编写、多 Agent 兼容，技能包开发者红利窗口期。
- **[CLI-Anything](https://github.com/HKUDS/CLI-Anything)**：新概念首榜，若「软件 Agent 化改造」成立，将是 MCP 之后又一接口层机会。
- **上下文压缩三件套**（[headroom](https://github.com/headroomlabs-ai/headroom)、[caveman](https://github.com/JuliusBrussee/caveman)、[claude-mem](https://github.com/thedotmack/claude-mem)）：token 成本与上下文窗口是 Agent 规模化瓶颈，压缩/记忆是确定性赛道。
- **[minimind](https://github.com/jingyaogong/minimind)**（+681）：想真正理解 LLM 底层的最低成本入口，中文社区教育项目标杆。

---
*数据来源：GitHub Trending（2026-12-01）+ GitHub Search API 主题搜索；stars 总量以主题搜索为准，Trending 榜单仅提供今日增量。*

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*