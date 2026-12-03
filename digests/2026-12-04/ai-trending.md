# AI 开源趋势日报 2026-12-04

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-03 20:31 UTC

---

# AI 开源趋势日报（2026-12-04）

---

## 1. 今日速览

今日 GitHub Trending 呈现明显的 **“Agent Skills 生态爆发”** 态势：Claude Code 技能包（BugHunter、superpowers、last30days-skill、stitch-skills 等）集体霸榜，Agent Skills 开放标准正在成为跨编码智能体的通用协议。与此同时，**Agent 基础设施层**持续走热——firecrawl、caveman（token 压缩）、headroom、claude-mem 等围绕“给 Agent 供给知识/上下文”的项目集中涌现。中文 AI 应用（autoclip、CowAgent、Ghost-Downloader）表现活跃，教育向项目 minimind（2 小时训 64M 模型）单日 +512 stars。**向量数据库/RAG 赛道**从搜索结果看已高度成熟，正在向“Agent 记忆与上下文基础设施”演进（OpenViking、cognee、claude-mem）。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架 / SDK / 推理引擎 / 开发工具 / CLI）

| 项目 | Stars | 今日动态 |
|---|---|---|
| [ollama/ollama](https://github.com/ollama/ollama) | 189,007 | 本地大模型运行事实标准，已支持 Inkling、Kimi、GLM 等新模型 |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | —（+588 today） | “让所有软件 Agent 原生化”的 CLI Hub，今日新上榜，代表 MCP 之外的另一条 Agent 接入路线 |
| [cursor/plugins](https://github.com/cursor/plugins) | —（+287 today） | Cursor 官方插件规范发布，编码 IDE 正式走向开放插件生态 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | —（+128 today） | Intel 推理优化工具包，端侧部署常青树 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 124,682 | Skill + 本地代理为编码 Agent 压缩 token，“省 token”成为新刚需 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | 9,375 | Rust LLM 应用框架，Rust 生态 Agent 化的代表 |

### 🤖 AI 智能体 / 工作流

| 项目 | Stars | 今日动态 |
|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | —（+906 today） | “能落地的” Agent 技能框架 + 软件开发方法论，今日热榜第二 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 315,830 | Agent Harness 性能优化体系（技能/本能/记忆/安全），覆盖 Claude Code、Codex、Cursor |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 268,050 | “与你共同成长的 Agent”，个人 Agent 长期演化路线代表 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 122,690 | 浏览器 Agent 基础设施，Web 操作自动化标准组件 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,460 | IDE 深度集成的编码 Agent，编码智能体竞争白热化 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | 41,211 | Rust 编写、跨终端/Web/桌面、支持多 Agent 舰队与 OS 沙箱 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | 39,121 | AG-UI 协议发起方，Agent 前端栈 |

### 📦 AI 应用（垂直场景产品）

| 项目 | Stars | 今日动态 |
|---|---|---|
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | —（**+1418 today，榜首**） | 85 项技能、681 个公开漏洞报告模式的安全红队技能包，今日最热 |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | —（+702 today） | 开源 OpusClip 替代品：本地优先 AI 视频剪辑 + MCP server，中文短视频工作流 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | —（+761 today） | 为各编码 Agent 设计的编辑级图表设计技能，反“Mermaid 垃圾图” |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | —（+687 today） | Agent 社交搜索技能，横跨 Reddit/X/TikTok 等 15+ 平台 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 86,344 | AI 求职 Agent：扫描岗位、CV 打分、定制简历，本地运行 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 82,192 | 文档→原生 PowerPoint 演示文稿生成 |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | —（+399 today） | 合规向技能包：128 个应用商店拒审模式 + EU AI Act 截止日跟踪 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | —（+366 today） | CI/CD 可靠性开源 Agent，DevOps 场景 Agent 化 |

### 🧠 大模型 / 训练

| 项目 | Stars | 今日动态 |
|---|---|---|
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | —（+512 today） | 2 小时从 0 训练 64M LLM，最佳教育向训练项目 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | 109,508 | PyTorch 逐步实现 LLM 的经典教材仓库 |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | 209 | MoE 推理前瞻预测 + 异步 DMA 预取，SSD I/O 优化的前沿探索 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | 5,835 | Apple Silicon 上构建 mini-vLLM，推理系统教学 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | 7,668 | 100+ 数据集的 LLM 评测平台，模型层刚需 |

### 🔍 RAG / 知识库

| 项目 | Stars | 今日动态 |
|---|---|---|
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 216,152（+969 today） | “Agent 知识基础设施”，今日双榜齐热，Web→Agent 数据供给核心 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,178 | 字节开源：自进化上下文数据库，统一 Agent 记忆/RAG/技能 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | 40,881 | 无向量、推理式 RAG 索引，对向量范式的直接挑战 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | 33,828 | 开源 Agent 记忆平台，小模型持久长期记忆 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 121,570 | 跨会话持久上下文，AI 压缩 + 注入，兼容全部主流编码 Agent |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,453 | 工具输出/日志/RAG 分块进入 LLM 前的压缩层，省 60-95% token |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 95,113 | RAG 引擎进化为“Agent 原生数据库/上下文基础设施” |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | 13,855 | MLSys 2026 最佳论文，97% 存储节省的端侧私有 RAG |

---

## 3. 趋势信号分析

**① Agent Skills 生态爆发式崛起。** 今日热榜前 16 名中至少 7 个是编码 Agent 的“技能包”（BugHunter、superpowers、diagram-design、last30days-skill、stitch-skills、app-store-compliance、graphify）。这标志着社区创新重心从“造 Agent 框架”转向“为 Agent 写技能”——skill 正在成为类似 npm 包的新分发单元，且明确跨平台兼容（Claude Code、Codex、Cursor、Gemini CLI）。Cursor 发布官方插件规范进一步印证 IDE 阵营的开放化转向。

**② 上下文工程成为独立赛道。** caveman、headroom、claude-mem、OpenViking、cognee 不约而同聚焦“进模型之前的 token”——压缩、记忆、持久化。这是长上下文成本压力下的必然产物。

**③ 安全/合规 Agent 化是新方向。** BugHunter（+1418）登顶、app-store-compliance（AI Act 截止日跟踪）、awesome-MLSecOps 同期上榜，AI 红队 + 监管合规是首次成规模出现的品类。

**④ 中文/亚太开源活跃度高**：HKUDS 一天三项目在榜（CLI-Anything、nanobot、Vibe-Trading），autoclip、minimind 均为中文社区项目，显示国内 Agent 应用层产出已与全球同步。

---

## 4. 社区关注热点

- **[Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)**：今日 +1418 霸榜，安全红队 + Agent Skills 两大热点的交汇，技能包商业模式样本
- **[CLI-Anything](https://github.com/HKUDS/CLI-Anything)**：“让所有软件 Agent 原生化”，可能定义下一轮 Agent-软件集成范式，值得跟踪其 CLI-Hub 生态扩张
- **[OpenViking](https://github.com/volcengine/OpenViking)**：字节将 Agent 记忆/RAG/技能统一为“自进化上下文数据库”，向量数据库赛道格局可能被重构
- **[PageIndex](https://github.com/VectifyAI/PageIndex) + [LEANN](https://github.com/StarTrail-org/LEANN)**：无向量 RAG 与端侧轻量 RAG 代表“反向量数据库”新路线，学术落地两开花
- **[Cursor Plugins 规范](https://github.com/cursor/plugins)**：IDE 龙头开放插件标准，编码工具链“技能标准化”竞赛的官方信号，插件/技能开发者应立即关注

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*