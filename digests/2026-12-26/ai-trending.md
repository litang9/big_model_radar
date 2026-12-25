# AI 开源趋势日报 2026-12-26

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-25 23:57 UTC

---

# AI 开源趋势日报 · 2026-12-26

---

## 一、数据筛选说明

**Trending 榜单（15 个）筛选结果**：
- ✅ AI 相关（13 个）：Horizon、dsh-Go、demolab、open-code-review、mlflow、ui-ux-pro-max-skill、reverse-api-engineer、echo-dot-assist（边缘案例：本地语音卫星，含 ASR/语音链路，保留）、dsh-TUI、monty、openui、litellm、agent-sprite-forge、t3code
- ❌ 剔除：arman-vpn-client（VPN 客户端，无 AI 相关性）

**主题搜索（80 个）**：均为 AI 相关，其中 tensorflow、pytorch、tesseract、face_recognition 等归入传统 ML 基础设施，ML-For-Beginners 等教育资源仅作背景参考。

---

## 二、今日速览

1. **Agent “口袋化”成为最大爆点**：dsh-Go 以 +2386 今日新增登顶，将 Claude Code / Codex / DeepSeek Harness 等 Agent 装进手机端运行并遥控电脑，官方 TUI 插件 dsh-TUI 同步上榜，形成生态矩阵。
2. **Agent Skills 生态全面爆发**：ui-ux-pro-max-skill（+1963）、agent-sprite-forge、reverse-api-engineer、graphify 等大量项目以 "skill" 形态服务 Coding Agent，“技能包”正在成为新的分发单元。
3. **安全沙箱与工程化拐点**：pydantic/monty（Rust 编写、专为 AI 生成代码设计的安全沙箱）上榜，标志社区开始系统性正视 Agent 执行安全问题。
4. **AI 工程化基座持续吸金**：LiteLLM（网关）、MLflow（评估监控）、open-code-review（LLM Code Review）等生产级工具稳居热榜。
5. **长期主题中 Agent Harness 优化、上下文压缩、Agent 记忆**类项目 stars 极高，暗示开发者注意力正从“模型能力”转向“Token 经济学与工程效率”。

---

## 三、各维度热门项目

### 🔧 AI 基础工具（框架 / SDK / 推理 / CLI / 网关）

| 项目 | Stars | 说明 |
|---|---|---|
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | +267 today | Rust 内核的 AI 网关，统一 100+ LLM API，含成本追踪与护栏，今日持续上榜 |
| [mlflow/mlflow](https://github.com/mlflow/mlflow) | +95 today | Agent/LLM 全生命周期工程平台，调试评估监控一体化 |
| [pydantic/monty](https://github.com/pydantic/monty) | +281 today | **新登榜**：Rust 编写的 Python 安全沙箱，专为 AI 生成代码执行设计，Agent 安全基础设施的标志性项目 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | +1283 today | 从任何电脑/手机远程控制 Claude Code、Codex 等编程 Agent，跨设备 Agent 遥控方向 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | +455 today | 阿里巴巴规模验证的混合架构 Code Review：确定性规则管道 + LLM Agent，行级精准评论 |
| [ollama/ollama](https://github.com/ollama/ollama) | 191k | 本地推理入口，已支持 Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen 全家桶 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | 170k | 模型定义框架常青树 |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | +1522 today | 逆向任意网站为类型化 API Client 的 Agent 技能，兼容 Claude Code / Codex / Cursor |

### 🤖 AI 智能体 / 工作流（Agent 框架 / Harness / 多智能体）

| 项目 | Stars | 说明 |
|---|---|---|
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 77.5k，+2386 today | 今日榜首：将 DeepSeek Harness / Claude Code / Codex / Antigravity 等 Agent 装进手机本机运行并可遥控电脑，Dart 实现 |
| [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) | +55 today | dsh-Go 官方首推 TUI 插件，高性能低占用，与主体项目形成“一主多生态”打法 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 276k | “与你一起成长的 Agent”，ai-agent 主题下 stars 总量第一 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 328k | Agent Harness 性能优化系统：Skills + 本能 + 记忆 + 安全，横跨 Claude Code / Codex / Cursor |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48.5k | 个人 AI 助理与 Agent Harness，带记忆自进化、多 Agent 多模型多通道，一行安装 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42k | IDE 深度集成的 Coding Agent（Stencil Labs 出品） |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 128k | "why use many token when few token do trick"——为 Coding Agent 省 Token 的本地代理 + Skill |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46.8k | 构建鲁棒 Agent 的图编排框架 |

### 📦 AI 应用（垂直场景产品）

| 项目 | Stars | 说明 |
|---|---|---|
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | +1026 today | 个人 AI 新闻雷达，每日中英文简报自动生成，信息消费型 Agent 应用 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | +1963 today | 为 AI 提供专业 UI/UX 设计智能的技能包，"设计感”补丁，今日爆发性新增 |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | +127 today | 文本转 2D 游戏美术（角色/动作/地图/可玩小游戏），Agent 创意生成应用 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 90.6k | AI 求职 Agent：简历匹配打分 + ATS 简历定制 + 面试准备，本地跑在 Claude Code 等 CLI 中 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78.7k | LLM 驱动多市场股票分析系统，零成本定时运行 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 86.9k | 文档/主题转原生 PowerPoint（原生形状、动画、图表），办公场景标杆 |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | +882 today | Google Gemini 官方 Demo 仓库：构建/复现 Gemini 模型演示的 Skills、prompts 与脚本 |

### 🧠 大模型 / 训练（模型权重 / 训练框架 / 评估）

| 项目 | Stars | 说明 |
|---|---|---|
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | 7.7k | LLM 评测平台，覆盖 OpenAI/Anthropic/Qwen/GLM/DeepSeek 100+ 数据集 |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | 416 | 极简可扩展的基础模型/世界模型预训练库 |
| [Li-Jinsong/DAEDAL](https://github.com/Li-Jinsong/DAEDAL) | 175 | ICLR 2026：Diffusion LLM 免训练变长去噪 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) / [pytorch/pytorch](https://github.com/pytorch/pytorch) | 200k / 106k | 传统 ML 训练基座常青 |
| [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics) | 64.5k | YOLO27/26/11 系列，CV 训练与部署持续迭代 |

### 🔍 RAG / 知识库（向量库 / 检索 / 记忆 / 上下文管理）

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 165k | 代码库+文档+SQL+PDF 转可查询知识图谱的 Claude Code/Cursor Skill，本地 AST 解析、无需向量库，近期爆发 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82.6k | LLM 输入压缩器：JSON 省 60–95% Token，答案不变，代理/MCP/库三形态 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124k | 跨会话持久上下文：自动记录→AI 压缩→按需注入，兼容主流 Coding Agent |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44.1k | 字节跳动开源的自进化上下文数据库，统一 Agent 记忆、知识 RAG 与技能 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 95.9k | Agent 原生 RAG 引擎，演进为上下文基础设施 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | 41.4k | 无向量的推理式 RAG 文档索引，"Vectorless"方向代表 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | 34.2k | Agent 记忆引擎 |
| [alibaba/zvec](https://github.com/alibaba/zvec) | 16.4k | 阿里开源轻量级进程内向量库，C++ 实现，主打极速 |

---

## 四、趋势信号分析

**① Coding Agent 的“随身化/遥控化”是今日最强信号。** dsh-Go（+2386）、t3code（+1283）、dsh-TUI 集中上榜并非偶然——当 Claude Code、Codex 已成为事实上的 Agent 运行时，社区的新战场转向“在哪运行、怎么控制”：手机端本机运行、跨设备遥控、TUI 插件生态。Agent Harness 正在复制编辑器/IDE 的平台化路径。

**② Agent Skills 成为标准分发单元。** ui-ux-pro-max-skill（+1963）、reverse-api-engineer（+1522）、agent-sprite-forge 登榜，配合主题搜索中 graphify、last30days-skill、caveman 等高星 Skill 项目，“给 Agent 装技能”已形成独立品类，且普遍跨 Claude Code / Codex / Cursor 兼容——**Agent 技能的可移植性正成为项目卖点**。

**③ 安全与 Token 经济学浮出水面。** pydantic/monty（AI 代码执行沙箱）与 headroom、caveman、claude-mem 等上下文压缩/记忆项目共同指向 Agent 大规模落地后的两大硬需求：**执行安全**与**上下文成本**。

**④ 模型层关联。** Gemini 官方 demolab 上榜与 Gemini 新 Demo 活动相关；ollama 描述中新增 Kimi、GLM、MiniMax 等国产/开源模型全家桶，反映开源模型在本地推理入口的占比持续上升。

---

## 五、社区关注热点

- **[dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** — Agent 移动端化范式首发项目，+2386/天，观察 Coding Agent 从桌面走向手机的第一样本
- **[pydantic/monty](https://github.com/pydantic/monty)** — pydantic 出品的 AI 代码沙箱，Rust 实现，Agent 执行安全的稀缺基础设施，早期窗口值得关注
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** — 混合架构（规则+LLM）Code Review，阿里规模化验证，企业落地参考模板
- **[headroom](https://github.com/headroomlabs-ai/headroom) + [claude-mem](https://github.com/thedotmack/claude-mem)** — 上下文压缩与持久记忆组合，解决长会话 Agent 的 Token 成本与连续性两大痛点
- **Agent Skills 生态（[graphify](https://github.com/Graphify-Labs/graphify)、[ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)）** — “无向量库”的确定性知识图谱 Skill 与设计智能 Skill 代表了技能包的两个高价值方向：可信检索与专业审美

---

*数据口径：Trending 为 2026-12-26 当日实时数据；主题搜索为 7 天内活跃项目。Stars 总量与今日新增均为抓取时点数据，仅供参考。*

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*