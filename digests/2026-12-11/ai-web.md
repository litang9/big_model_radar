# AI 官方内容追踪报告 2026-12-11

> 今日更新 | 新增内容: 139 篇 | 生成时间: 2026-12-11 10:12 UTC

数据来源:
- Anthropic: [anthropic.com](https://www.anthropic.com) — 新增 5 篇（sitemap 共 521 条）
- OpenAI: [openai.com](https://openai.com) — 新增 134 篇（sitemap 共 1164 条）

---

# AI 官方内容追踪报告
**日期：2026-12-11（增量更新）**
**来源：anthropic.com / claude.com，openai.com**

---

## 一、今日速览

1. **Anthropic 发布重大风险报告更新**：将内部代号"Model 7"的新一代模型纳入评估，对齐风险评级从“极低/低（预防性）”上调至“低”，并坦言主观判断成分上升——这是对能力飞跃带来的评估不确定性的直接承认。
2. **Anthropic 同日密集发布四篇经济学论文**，核心结论极具冲击力：AI 目前可能已使 Anthropic 自身能力进展速度翻倍；在无干预情况下，AECI 能力指数（现为 186）在 69% 的情景中将于 2028 年底前突破 300——相当于再走完一个"GPT-2 到今天"的距离。
3. **OpenAI 官网出现大规模内容重索引**（134 条“新增”多为历史归档页面的重复抓取），其中混入多条关键产品与公司信号：GPT-6 系列多型号发布（Sol/Luna、Astra、Cyber、Astra Law 6.2）、ChatGPT 广告测试、保密 S-1 上市申请提交。
4. **两家同步加码安全叙事**：OpenAI 出现 Model Misalignment Reporting Framework、Safety Alignment for Long-Horizon Models 等页面，与 Anthropic 的风险报告更新形成同频竞争——安全透明度正在成为前沿模型的**竞争维度本身**。
5. **科学能力军备竞赛升温**：OpenAI 发布数学十大进展（含 Navier-Stokes 解）、分子结构重建、MedChemBench、湿实验室评测；Anthropic 则以经济学/社会学量化研究回应，路线分化明显。

---

## 二、Anthropic / Claude 内容精选

### News（公告）

**1. Updating the alignment and AI R&D risk assessments from our August Risk Report**
- 发布：2026-12-10 | [链接](https://www.anthropic.com/news/risk-report-updates)
- 对 8 月《风险报告》进行两项更新：对齐（misalignment）灾难性风险从“极低（预防性评低）”上调为“低”；AI R&D 自动化风险同步更新。关键细节：**此次上调并非基于任何内部事故或具体失对齐行为观察**，而是因为代号"Model 7"的新模型能力大幅超越 8 月评估覆盖范围，评估置信度天然下降。报告罕见承认"评估部分依赖主观判断"。
- 战略意义：这是 Anthropic 在“能力越强、评估越不确定”这一根本困境上的坦诚表态，可视为在为下一步更激进的模型发布预设公众预期（“pacing the frontier”政策的一部分）。与 10 月 23 日对英国 AISI 网络测试事件的对齐评估形成连续叙事。

### Research（研究）

**2. Understanding the acceleration in AI capabilities（工作论文解读博客）**
- 发布：2026-12-10 | [链接](https://www.anthropic.com/research/acceleration-in-ai-capabilities)
- 由 Charles I. Jones、Korinek 等顶尖宏观经济学家撰写的政策研究。核心引用：Dario Amodei 警告能力改进速率"可能变得快得惊人"，Demis Hassabis 称人类处于“奇点的山脚”。论文给出重磅实证判断：**最新估计显示 AI 可能已使 Anthropic 整体能力进展速度翻倍**——即 RSI（递归自我改进）已部分成为现实，而非纯粹的未来情景。
- 引入 Anthropic 版 Epoch 能力指数（AECI）作为量化框架，是 Anthropic 首次系统性将自身能力进展对外做经济学建模。

**3. Recursive Self-Improvement and the Pace of AI Progress（The Anthropic Institute Working Paper No. 2026-04）**
- 发布：2026-12-10 | [链接](https://www.anthropic.com/research/working-papers/2026-04)
- 正式工作论文版本。模型机制：研究投入增长 + AI 自动化研究的正反馈 > “点子越来越难找”的拖累 → 能力加速。量化结论：**AECI 当前约 186，69% 情景下 2028 年底超 300**——作参照，今天的边界相对 GPT-2 的距离也不过如此量级。
- 注意机构署名变化：论文来自"The Anthropic Institute"（新设研究实体，作者观点不代表 Anthropic 公司），暗示 Anthropic 正在构建类似学术机构的中立研究品牌，用于政策影响力输出。

**4. Economic Scenarios for Transformative AI（Working Paper No. 2026-02）**
- 发布：2026-09-09（本次重新浮出/更新于 12-10）| [链接](https://www.anthropic.com/research/working-papers/2026-02)
- 三情景框架（modest/substantial/extreme）：极端情景下，到 2030 年 AI 承担近半数认知工作，**GDP 增速升至每年 15%，劳动收入份额从 60% 降至 45%，近五分之一认知劳动者失业**。附美国成年人预期调查：中位数受访者的预期与“substantial”情景吻合（GDP +8%，认知就业 -4%）。
- 战略意义：这是 Anthropic 向宏观政策界（央行、财政部、IMF 圈层）输出的核心弹药，也为其“AI 需要被节奏化管理（pace the frontier）”立场提供经济论证。

**5. Coding agents in the social sciences（Working Paper No. 2026-03）**
- 发布：2026-12-07 | [链接](https://www.anthropic.com/research/working-papers/2026-03)
- 少见的**审慎结论**论文：向 400 名未采用者随机发放 Claude Code 账号，6 个月后处理组使用量翻倍、启动更多实证项目，但**完成论文数与 LLM 评分质量均与对照组无差异**；早期采用者的收益可能来自选择效应而非 AI 本身。使用集中于编码与数据管理，未扩散到非编码任务。
- 意义：与论文 2/3 的激进结论形成内部对冲——Anthropic 同时呈现"AI 加速已在发生"和“AI 加速集中于早期采用者且未必自动扩散”两种证据，体现研究诚信，也为"扩散速度被高估"的政策讨论留出空间。

---

## 三、OpenAI 内容精选

⚠️ 说明：本次 OpenAI 抓取共 134 条，但全部为“无法提取文本内容”，且大量为**同一页面重复条目及历史归档（Triton、CLIP、GPT-4 内容审核等 2019-2023 年内容）被重新索引**。以下按标题和日期推断，可信度需后续验证。

### Release / 产品（12-10 前后）

| 内容 | 推断要点 |
|---|---|
| [Introducing GPT-6 Sol and Luna](https://openai.com/index/introducing-gpt-6-sol-and-luna/) | GPT-6 旗舰双型号发布（或为“快速/深度”双档），OpenAI 12 月产品节点核心 |
| [GPT-6 Astra](https://openai.com/index/gpt-6-astra/) / [Astra Law 6.2](https://openai.com/index/astra-law-6-2/) | Astra 定位企业工作场景（"next generation work"），垂直化已渗透法律行业 |
| [Introducing GPT-6 Cyber](https://openai.com/index/introducing-gpt-6-cyber/) | 网络安全专用版本——与 Anthropic 对 UK AISI cybertesting 事件的关注形成呼应 |
| [GPT-6 For Everyone](https://openai.com/index/gpt-6-for-everyone/) | GPT-6 向免费层开放，走"最大化分发"路线 |
| [GPT 5 6](https://openai.com/index/gpt-5-6/) | GPT-5 系列的 5.6 版本，暗示 5.x 与 6.x 并行维护 |
| [Introducing ChatGPT Images 2.0 / Images 2 6](https://openai.com/index/introducing-chatgpt-images-2-0/) | 图像生成产品线重大升级 |
| [Introducing ChatGPT Wallet](https://openai.com/index/introducing-chatgpt-wallet/) | 钱包功能——商业化基础设施重大一步，Agent 交易闭环前奏 |
| [Testing Ads In ChatGpt](https://openai.com/index/testing-ads-in-chatgpt/) | **ChatGPT 内测广告**，广告驱动的消费级商业模式首次落地 |
| [Introducing Dots](https://openai.com/index/introducing-dots/) / [Bringing Dots To More People](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) | 新交互形态产品，且已在快速扩量分发 |
| [Introducing GPT Live](https://openai.com/index/introducing-gpt-live/) | 实时/直播式交互能力 |
| [ChatGPT Enterprise AWS Marketplace](https://openai.com/index/chatgpt-enterprise-aws-marketplace/) / [Stateful Runtime Environment For Agents In Amazon Bedrock](https://openai.com/index/introducing-the-stateful-runtime-environment-for-agents-in-amazon-bedrock/) | **与 AWS 深度集成**（有状态 Agent 运行时进入 Bedrock），企业渠道打法激进 |

### Science / Research

- [Ten Advances In Mathematics](https://openai.com/index/ten-advances-in-mathematics/) / [Sharing AI Progress In Mathematics](https://openai.com/index/sharing-ai-progress-in-mathematics/) / [Navier Stokes Solution](https://openai.com/index/navier-stokes-solution/)：数学成果打包发布，**Navier-Stokes 相关成果尤其重磅**（若涉及著名千禧年难题进展）。
- [GPT-6 Models Demonstrate Intrinsic Protein Design Capabilities](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/) / [Reconstructing Molecular Structures With AI](https://openai.com/index/reconstructing-molecular-structures-with-ai/) / [Introducing MedChemBench](https://openai.com/index/introducing-medchembench/)：GPT-6 展示**内源性蛋白质设计能力** + 发布药物化学基准——直接对标 DeepMind/Isomorphic 的科学叙事。
- [Measuring How AI Agents Handle Wet Lab Science](https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/)：湿实验室 Agent 评测，指向实验室自动化。
- [How Two Settings Tripled Our ARC AGI 3 Scores](https://openai.com/index/how-two-settings-tripled-our-arc-agi-3-scores/)：暗示推理性能可通过推理配置（非重训）大幅释放。

### Safety / 治理

- [Model Misalignment Reporting Framework](https://openai.com/index/model-misalignment-reporting-framework/)、[Safety Alignment / Safety Alignment Long Horizon Models](https://openai.com/index/safety-alignment-long-horizon-models/)、[Managing Frontier AI Risk](https://openai.com/index/managing-frontier-ai-risk/)：**长时程模型的安全对齐**成为专门议题——与 Anthropic 的 AI R&D 自动化风险关切同构。
- [Paul Christiano Joins OpenAI Foundation Board](https://openai.com/index/paul-christiano-joins-openai-foundation-board/)：对齐领域最具影响力的研究者之一（前 OpenAI、前 Anthropic 顾问）进入基金会董事会，治理层信号极强。
- [A Thousand Fewer Paths To Root](https://openai.com/index/a-thousand-fewer-paths-to-root/)：标题暗示大规模漏洞消减工程（安全工程/供应链）。
- 合规线：[EU Text Provenance](https://openai.com/index/eu-text-provenance/)（欧盟文本溯源/C2PA）、[Offering Zero Data Retention](https://openai.com/index/offering-zero-data-retention-for-frontier-models/)、儿童安全与青少年福利系列。

### Company / 商业

- [OpenAI Submits Confidential S-1](https://openai.com/index/openai-submits-confidential-s-1/)：**提交保密 S-1，IPO 进程正式启动**——本次增量中最重大的公司层面事件，将重塑整个行业的资本与竞争格局。
- [Our Decision On Cursor Following Its Acquisition By SpaceX](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)：Cursor 被 SpaceX 收购后 OpenAI 的处置决定——开发者生态与地缘资本博弈的罕见公开案例。
- 伙伴矩阵持续扩张：[Salesforce](https://openai.com/index/expanding-our-salesforce-partnership/)、[Millennium](https://openai.com/index/millennium-expands-openai-access/)（对冲基金）、[LVMH 媒体](https://openai.com/index/lvmh-media-division-partnership/)、[Figaro](https://openai.com/index/le-groupe-figaro-and-openai-announce-partnership/)。
- [Devday 2026 Recap](https://openai.com/index/devday-2026-recap/)、[Gartner 2026 Agentic Coding Leader](https://openai.com/business/learn/gartner-2026-agentic-coding-leader/)：开发者生态 + 分析师认可双线宣传。

---

## 四、战略信号解读

### 1. 技术优先级对比

**Anthropic：安全叙事 + 宏观政策叙事双轮驱动。** 今日发布高度聚焦“风险量化 + 经济后果”：主动披露 Model 7 带来的评估不确定性、量化 RSI 已使内部进展翻倍、给出 2028 年 AECI>300 的 69% 概率。这是一套完整的**“能力很惊人、因此需要治理节奏（pace the frontier）”**的论证链——既是安全承诺，也是为其相对保守的发布节奏争取社会正当性。成立 The Anthropic Institute 发布带免责声明的工作论文，是在模仿学术智库的公信力构建方式。

**OpenAI：能力分发 + 商业基础设施全速推进。** 信号密度集中在：GPT-6 全矩阵（通用/企业 Astra/安全 Cyber/法律）、ChatGPT Wallet、广告测试、AWS 深度集成、S-1 递交。科学成果（数学、蛋白设计、湿实验室）是叙事弹药，商业闭环（钱包→广告→企业市场）才是主线。**IPO 前夜的典型发布组合：高声量的能力故事 + 可货币化的分发管道。**

### 2. 竞争态势：谁在引领议题？

- **“AI 风险与节奏”议题由 Anthropic 引领**：Amodei 的"staggeringly fast"警告 + RSI 量化论文，把“加速本身”变成了公开辩论对象。OpenAI 通过 Christiano 入董事会、失对齐报告框架、长时程对齐研究**跟进**这一议题框架，试图在安全透明度上不落下风。
- **“科学突破”议题由 OpenAI 引领**：Navier-Stokes、蛋白质设计、MedChemBench 构成对 DeepMind 科学王座的正面进攻；Anthropic 以经济学/社会科学的严谨因果研究（含不利于自身的随机实验结果）差异化应对。
- **对齐评估正在成为竞争维度**：双方同周发布失对齐框架/风险更新，安全报告从合规成本变成了**能力与诚意的展示窗口**。

### 3. 对开发者与企业用户的影响

- **OpenAI 方向**：AWS Bedrock 有状态 Agent 运行时 + ChatGPT Enterprise Marketplace 表明 OpenAI 放弃独占渠道策略，转向多云嵌入式分发——企业采购摩擦显著下降，但对 Anthropic（AWS 上的关键合作方）构成渠道挤压。开发者需关注 Codex 生态（"Unlocking the Codex Harness"、"Inside the Codex Sandbox"）的开放节奏。
- **Anthropic 方向**：若采纳“pacing the frontier”，其 API 发布节奏可能继续落后于 OpenAI，但企业客户可获得更强的合规与风险披露确定性——对金融、医疗等受监管行业，Anthropic 的风险报告本身就是销售资产。
- **Cursor/SpaceX 事件**预示：工具链层将出现阵营化选边，开发者应预设多供应商兼容架构。

---

## 五、值得关注的细节

1. **"Model 7" 代号首次公开**：Anthropic 未披露名称即用内部序号评估，暗示下一代旗舰尚未定名/未发布——风险报告更新先行，是典型的发布前铺垫（参照历史：RSP 更新往往先于大模型数周）。
2. **“AI 可能已使 Anthropic 能力进展翻倍”是极高规格的自我披露**：这是前沿实验室首次用自家数据为 RSI 提供量化证据，等于公开确认部分递归自我改进已在发生。结合 Hassabis“山脚”言论，主流 CEO 叙事已统一转向“临近奇点”。
3. **AECI 指数 + Anthropic Institute = 政策基础设施**：自建能力指数、自建研究实体、聘 Jones/Korinek 级别经济学家——Anthropic 在为美国/国际 AI 政策辩论提供“官方数据源”，话语权布局长线。
4. **OpenAI 抓取异常本身是信号**：134 条中大量重复与历史页重索引，可能因 openai.com 站点近期大规模重构（S-1 前的 IR 友好化改造是常见动因），建议下次抓取核对 sitemap 结构。
5. **OpenAI 安全主题的密集涌现**：失对齐报告框架、长时程模型对齐、前沿风险管理的同批出现，配合 Christiano 入董事会，构成一套完整的安全叙事补丁——上市进程中对监管与投资者风险披露的铺垫意图明显。
6. **商业化措辞信号**："Testing Ads"用"testing"而非"introducing"，保持可撤回性（舆论风险对冲）；"ChatGPT Wallet"若与 Agent 结合，指向 OpenAI 想成为 AI 交易清算层。
7. **主题节奏预示产品节点**：OpenAI 本批出现 5 篇医疗/生命科学内容（MedChemBench、分子结构、蛋白设计、湿实验室、医疗计算机操作），密度远超以往——**下一个 DevDay 级发布很可能在生物/科学 Agent 领域**。
8. **Anthropic 内部张力**：论文 3（加速不可避免）与论文 5（AI 研究加速集中于早期采用者、效果可能被高估）在同批发布，构成刻意的事实平衡——跟踪后续政策文件采信哪一方，可判断 Anthropic 真实的 pacing 立场强度。

---

*报告基于官网公开内容生成；OpenAI 部分条目因正文无法提取，结论由标题与发布日期推断，建议二次核实原文。*

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*