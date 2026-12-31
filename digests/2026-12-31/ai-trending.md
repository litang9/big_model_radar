# AI 开源趋势日报 2026-12-31

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-31 01:00 UTC

---

# 📰 AI 开源趋势日报（2026-12-31）

---

## 一、今日速览

1. **“Agent Skills（智能体技能）”生态全面爆发**：今日 Trending 前列大量出现为 Claude Code / Codex 等 CLI Agent 服务的 skills 仓库（cursor/plugins、mattpocock/skills、agent-sprite-forge 等），表明 Agent 技能层已成为新的流量入口。
2. **Cursor 开放插件规范**（+2574 today），IDE 厂商正式下场定义 Agent 插件标准，值得关注平台化竞争格局。
3. **安全攻防双面受热**：红队自主黑客 Agent（Decepticon）与越狱合集（jailbreaks）同时登榜，反映社区对 Agent 安全边界的高度兴趣。
4. **非 AI 项目过滤**：nv-uefi-unlocker（GPU 固件解锁）、jailbreaks（纯越狱 prompt 列表，无技术组件）判为非 AI 基建类，略去或降权处理。

---

## 二、各维度热门项目

### 🔧 AI 基础工具（框架/SDK/推理/CLI）

| 项目 | Stars | 说明 |
|---|---|---|
| [cursor/plugins](https://github.com/cursor/plugins) | +2574 today | Cursor 插件规范与官方插件，今日第一，IDE 巨头定义 Agent 插件标准 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | +1065 today | 面向编码 Agent 的“设计词汇表”，防 AI slop 代码，Agent 质量治理新物种 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 129,616 | 本地代理压缩编码 Agent 的工具输出 token，省 token 赛道代表 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,826 | 上下文压缩库+MCP server，JSON 场景省 60-95% token |
| [ollama/ollama](https://github.com/ollama/ollama) | 191,979 | 本地模型推理事实标准，已支持 Kimi/GLM/DeepSeek 等国产模型 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | 39,474 | Agent 前端全栈框架 + AG-UI 协议，生成式 UI 方向 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,261 | IDE 深度集成的编码 Agent，新兴竞品 |

### 🤖 AI 智能体/工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 278,231 / +776 today | “与你一起成长的 Agent”，双榜在列，Agent 赛道绝对头部 |
| [obra/superpowers](https://github.com/obra/superpowers) | +541 today | Agent 技能框架 + 软件开发方法论，Skills 热潮核心项目 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | +1689 today | TypeScript 圈名人 Matt Pocock 的 .agents 技能目录，名人效应拉动 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 332,266 | Agent harness 性能优化体系（技能/直觉/记忆/安全） |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | +313 today | 面向营销场景的 Claude Code 技能包，Skills 垂直化信号 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,620 | 个人 AI 助手 + Agent harness，国内系多渠道自进化 Agent |
| [CopilotKit 等框架之外，] [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 47,040 | 构建鲁棒 Agent 的图式工作流引擎 |

### 📦 AI 应用

| 项目 | Stars | 说明 |
|---|---|---|
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | +2326 today | 一句话生成可玩的 2D 游戏美术与完整游戏，Agent 创作类黑马 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | +2052 today | 红队自主黑客 Agent，攻防安全场景 Agent 化 |
| [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | +1024 today | Agent 接入微信（已暂停维护，热度仍高） |
| [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) | +520 today | 为 AI Agent 修补 Chromium 的反指纹浏览器，Agent 浏览器基建 |
| [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | +495 today | 无 tokenizer 的多语言 TTS/声音克隆，开源语音前沿 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 131,250 | 一个 CLI 让 Agent 读取全网社交平台，零 API 费用 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 79,110 | LLM 多市场股票分析，中文量化 Agent 头部应用 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 87,802 | 文档转原生 PPT，办公场景 Agent 应用标杆 |

### 🧠 大模型/训练

| 项目 | Stars | 说明 |
|---|---|---|
| [huggingface/transformers](https://github.com/huggingface/transformers) | 170,535 | 模型定义框架事实标准 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | 110,799 | 从零实现 LLM 的最佳教程，持续长青 |
| [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics) | 64,651 | YOLO27 系列持续迭代，CV 检测标准 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | 7,734 | LLM 评测平台，覆盖国产模型全景 |
| [datamllab/OpenEBFM](https://github.com/datamllab/OpenEBFM) | 811 | 能量基座模型开源训练代码，前沿方向 |

### 🔍 RAG/知识库

| 项目 | Stars | 说明 |
|---|---|---|
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 226,398 / +515 today | Agent 知识基建 + Alexandria 知识库，双榜在列 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 97,221 / +635 today | Agent 原生 RAG 数据库，双榜在列 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | 89,608 | 面向 Agent 的爬取/抽取/搜索，RAG 数据入口 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,682 | 跨 Agent 会话持久记忆，上下文注入 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,309 | 字节系自进化上下文数据库：记忆+RAG+技能统一 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | 41,446 | 无向量、推理式 RAG 的新范式 |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | +403 today | PDF/Office 转 LLM-ready 格式，Agentic 文档前处理 |

---

## 三、趋势信号分析

**1）Agent Skills 成为最大爆发点。** 今日 16 个 Trending 项目中约 6 个与 “skills / 插件 / harness” 相关，且多为高新增（+2326、+1689）。这标志着社区重心从“造 Agent 框架”转向“为现有 Agent CLI（Claude Code、Codex、Cursor）填技能”，技能层成为低成本高流量的切入点。

**2）上下文经济（token 成本）催生新品类。** caveman（129k stars）、headroom（82k）均在压缩 Agent 上下文，与 claude-mem、mem0 等记忆系统共同构成“上下文管理”赛道，预计 2027 年进一步整合进主流 harness。

**3）平台方下场标准化。** Cursor 开放插件规范是今日最重磅信号，与 AG-UI 协议（CopilotKit）、MCP 生态并行，预示 Agent 插件/接口协议的“三国杀”格局。

**4）安全攻防 Agent 化。** Decepticon（自主黑客 Agent）与反指纹 Agent 浏览器同日登榜，Agent 既是攻击面也是武器，安全类项目或成下年黑马赛道。

**5）非向量 RAG 兴起。** PageIndex（推理式 RAG）与 LEANN（MLsys2026 最佳论文）表明社区在质疑 embedding 检索的必要性，知识检索范式正在分化。

---

## 四、社区关注热点

- **[cursor/plugins](https://github.com/cursor/plugins)**：平台级插件规范首发，早期接入窗口期，插件生态先发优势明显。
- **[0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)**：+2326 今日新增的生成式游戏黑马，验证“Agent 创作可玩内容”的产品形态。
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**：27.8 万 stars 的 Agent 顶流，技能生态兼容性风向标。
- **[volcengine/OpenViking](https://github.com/volcengine/OpenViking)**：字节开源“记忆+知识+技能”统一上下文库，大厂基建入局 RAG/记忆赛道。
- **方向建议**：关注 **Agent Skills 垂直包**（营销、安全、设计）与**上下文压缩/记忆**两条主线——当前获 stars 效率最高的两个细分赛道。

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*