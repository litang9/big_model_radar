# AI 官方内容追踪报告 2026-12-03

> 今日更新 | 新增内容: 255 篇 | 生成时间: 2026-12-02 16:04 UTC

数据来源:
- Anthropic: [anthropic.com](https://www.anthropic.com) — 新增 40 篇（sitemap 共 505 条）
- OpenAI: [openai.com](https://openai.com) — 新增 215 篇（sitemap 共 1155 条）

---

# AI 官方内容追踪报告（2026-12-03 抓取 · 增量更新）

## 一、今日速览

本次抓取为**全站回填式增量更新**：Anthropic 侧新增 40 篇，实际为官网新闻与研究页面的全量归档入库（时间跨度 2025 年 2 月至 2026 年 11 月），其中**真正具有“今日信号”价值的是近期节点**——Anthropic 已于 2026 年 11 月完成 IPO（Nasdaq: "ANT"，定价 $70–78），并将 2026 年的战略重心清晰落在**网络安全（Mythos/Fable 双轨模型体系 + Cyber Mission + CVP 分级访问）**与**科学发现（Life Sciences / AI for Science / guest investigator 计划）**两条主线上。OpenAI 侧 215 篇条目因反爬导致正文全部缺失，仅能从标题矩阵做结构性推断，但标题本身已透露重大动向：**GPT-6 家族（Astra / Sol / Luna / Cyber）、ChatGPT 广告体系全面铺开、Rosalind 生物防御计划、Lockdown Mode 安全产品**等。

---

## 二、Anthropic / Claude 内容精选

### 2.1 Models（模型发布主线，按时间梳理）

- **[Claude Haiku 4.5](https://www.anthropic.com/news/claude-haiku-4-5)（2025-10-15）**：小模型达到近前沿水平，编码性能接近 Sonnet 4，成本仅 1/3、速度 2 倍以上；首次把“Sonnet→Haiku 能力下放”的节奏压缩到 5 个月，体现模型商品化速度。
- **[Claude Opus 4.5](https://www.anthropic.com/news/claude-opus-4-5)（2025-11-24）**：定位“世界最佳编码/Agent/计算机使用模型”，定价降至 $5/$25 per Mtok——Opus 级能力价格腰斩是重要信号；同步推出长时 Agent 工具与 Excel/Chrome/桌面集成。
- **[Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6)（2026-02-05）**：Opus 系首次支持 1M token 上下文（beta）；Terminal-Bench 2.0、Humanity's Last Exam、GDPval-AA 全面领先；配合 Cowork 自主多任务。
- **[Claude Sonnet 4.6](https://www.anthropic.com/news/claude-sonnet-4-6)（2026-02-17）**：早期用户偏好甚至超过 2025 年 11 月的 Opus 4.5，Sonnet 默认化+同价策略。
- **[Claude Opus 4.7 / 4.8](https://www.anthropic.com/news/claude-opus-4-7)（2026-04-16 / [4.8](https://www.anthropic.com/news/claude-opus-4-8) 2026-05-28）**：4.7 首次披露 **Mythos Preview** 这一更强“受限模型”的存在；4.8 引入**effort 可控设置**与 fast mode 降价 3 倍——计费颗粒度从 token 转向“努力程度”。
- **[Claude Fable 5 & Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5)（2026-06-09）**：**本年度最重要发布**。Mythos 级能力模型首次“安全化后公开发布”（Fable 5），Mythos 5 则走 trusted access 通道——确立**双轨发布架构**（能力同源、访问分层）。
- **[Redeploying Claude Fable 5](https://www.anthropic.com/news/redeploying-fable-5)（2026-06-30 发布 / 抓取日 2026-12-02）**：美国政府 6 月 12 日对两款模型实施**出口管制**，Anthropic 因无法实时验证国籍而全球停服，6 月底解除后恢复。这是 AI 出口管制首次直接冲击前沿模型运营的标志性事件。
- **[Claude Sonnet 5](https://www.anthropic.com/news/claude-sonnet-5)（2026-06-30）**：最 agentic 的 Sonnet，性能逼近 Opus 4.8；安全评估显示不良行为率下降。
- **[Claude Opus 5](https://www.anthropic.com/news/claude-opus-5)（2026-07-24）**：“接近 Fable 5 前沿智能、价格减半”，Frontier-Bench / GDPval-AA 新 SOTA；成为 Max 默认模型——**前沿能力半年内从受限渠道下沉到消费级订阅**。

### 2.2 Safeguards / Security（2026 年战略重心）

- **[Fable 5 网络安全防护与越狱严重度框架](https://www.anthropic.com/news/fable-safeguards-jailbreak-framework)（2026-07-02）**：首次系统性披露**安全分类器**的能力边界清单，并联合 Glasswing 合作方提出行业首个 **AI 越狱严重度分级框架**草案——试图主导安全度量标准。
- **[Enterprise Frontier Safeguards (EFS)](https://www.anthropic.com/news/enterprise-frontier-safeguards)（2026-09-01）**：与 100+ 客户共同开发，把 ZDR 隐私与滥用检测结合，数据存客户控制的云基础设施——解决“前沿模型企业落地 vs 安全监控”的矛盾。全文提及与“**Department of War**”的交涉，措辞信号强烈。
- **[Anthropic Cyber Mission](https://www.anthropic.com/news/anthropic-cyber-mission)（2026-10-08）**：长期承诺计划，含关键基础设施防御计划（CIDP，工程师驻场）与免费 **OSS Scanner**（用最强模型为开源项目做安全扫描）。
- **[Cyber Verification Program 扩展](https://www.anthropic.com/news/cyber-verification-program)（2026-10-06）**：三档分级访问，向合格安全专业人员开放**降低拦截的分类器**（含 Mythos 5.1）——商业化“受管控的攻击性能力”。
- **[Frontier Red Team 团队页](https://www.anthropic.com/research/team/frontier-red-team)**：研究条目显示 2026-10 发现“小模型可在商用 IoT 设备上自复制”的预警，以及用 Claude 对 100+ 开源库做形式化验证——攻防两端均处于研究前沿。

### 2.3 Research（研究团队全景首次入库）

- **[Alignment](https://www.anthropic.com/research/team/alignment)**：10 月研究“AI agent 如何左右专家判断”（50 名分析师实验，多数跟随 agent 立而事后不自觉）——对 agent 时代人类监督的实证警示。
- **[Interpretability](https://www.anthropic.com/research/team/interpretability)**：**Natural Language Autoencoders**（把 Claude 内部“数值思维”翻译为可读文本）与“全局工作空间”发现，标志着可解释性从机制图谱走向实用审计。
- **[Economics](https://www.anthropic.com/research/team/economics)**：Economic Index 持续运营，2026-11 发布“58 家公司访谈：少裁员、减招聘、重组岗位”的实证结论。
- **[Societal Impacts](https://www.anthropic.com/research/team/societal-impacts)**：81,000 人参与的史上最大规模多语言定性研究；以及 [Public Record](https://www.anthropic.com/research/anthropic-public-record)（52,000 美国人调查：64% 恐惧 AI 导致失业，70%+ 支持政府监管，两党一致）。

### 2.4 Product / 行业垂直

- **[Claude for Life Sciences](https://www.anthropic.com/news/claude-for-life-sciences)（2025-10-20）→ [Healthcare](https://www.anthropic.com/news/healthcare-life-sciences)（2026-01-11）→ [guest investigators 公开招募](https://www.anthropic.com/news/open-call-guest-investigators-life-sciences)（2026-10-22）**：从连接器/技能包，到 HIPAA-ready 产品，再到直接与 PI 共研——生命科学纵深三级跳，且明确数据权归研究者。
- **[Financial Services 系列](https://www.anthropic.com/news/finance-agents)（2025-10 → 2026-05）**：Excel 插件 → M365 全家桶（Excel/PPT/Word/Outlook 上下文自动流转）→ 10 个即用 Agent 模板（pitchbook、KYC、月末结账）——金融业打法从“能力”转向“开箱即用工作流”。
- **[Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs)（2026-04-17）**：Anthropic Labs 首个产品，视觉创作进入消费级。
- **[Claude for Small Business](https://www.anthropic.com/news/claude-for-small-business)（2026-05-13）** / **[Nonprofits](https://www.anthropic.com/news/claude-for-nonprofits)（2025-12-02）** / **[Claude Corps（$150m 国家奖学金计划）](https://www.anthropic.com/news/claude-corps)（2026-06-11）**：公共福利叙事密集加码，与美国政策环境深度绑定。

### 2.5 Company / Funding

- **[IPO roadshow 启动](https://www.anthropic.com/news/roadshow-launch)（2026-11-10）**：8.25 亿股 A 类普通股，定价 $70–78，高盛+摩根士丹利联席，Nasdaq 代码 "ANT"。后续关联文章显示 **11 月 20 日已完成定价及超额配售全额行使**——上市公司身份将系统性改变其披露节奏与安全叙事。

---

## 三、OpenAI 内容精选（正文抓取失败，仅标题层分析）

⚠️ 本次 215 篇 OpenAI 条目正文全部为“无法提取文本内容”，以下为基于标题矩阵的结构性判读，置信度中等，建议下次抓取修复后复核。

### 3.1 模型与发布（release 推断）

- **GPT-6 家族矩阵**：`GPT-6 for Everyone`、`GPT-6 Astra`（含 Safety Overview 与 Path to Astra 叙事）、`GPT-6 Sol and Luna`（疑似高低配双模型）、`GPT-6 Cyber`（网络安全特化）、`Astra for Law / Astra Law 6.2`——**按行业与任务切分模型 SKU**，与 Anthropic 的 Fable/Mythos/Sol 分层逻辑趋同。
- **GPT-5.6**（`Advancing the Price Performance Frontier with GPT-5-6`、`Previewing GPT-5.6 Sol`）：价格性能前沿成为主打叙事。
- **多模态线**：`Sora 2`、`Images 2.6`、`GPT Live`（`GPT Live 1 in the API`）、`Next Generation Audio Models`、`GPT Realtime`、`Prism`、`Ultrafast`（预览）——实时/超低延迟是明确方向。
- **开发者线**：`Agents API`、`Agents SDK 下一代`、`Codex 系列持续升级（5.2 / 5.3 Codex / Codex Max）`、`Workspace Agents in Chatgpt`、`Better Prompt Caching for GPT-6`、`Decisions API`、`Beyond Rate Limits`、`Scaling Git at OpenAI`——**Agent 基础设施+工程深度内容双线推进**。

### 3.2 商业化与生态（company 推断）

- **`ChatGPT Ads` 全家桶**：`Testing Ads → Our Approach to Advertising → New Ads Format and Measurement → Expanding Access with ChatGPT Ads → 26 国扩展`、`Powering Product Discovery in Chatgpt`——广告已从测试走向规模化国际扩张，配合 `ChatGPT Wallet`、`Personal Finance`，**消费端货币化路径明显多元化**。
- **企业/垂直**：`ChatGPT Financial Services`、`OpenAI for Healthcare`（多篇，含 `Computer Use for Healthcare Teams`）、`Businesses ChatGPT`、`Premium Seats`、`Company Knowledge`、`OpenAI Partner Network`——与 Anthropic 的行业模板策略正面竞争。
- **云与主权**：`OpenAI on AWS`（`Frontier Models and Codex on AWS`、`AWS re:Invent 2026`、`AWS GovCloud "Daybreak Red"`）、`Data Residency in Europe/Asia`、`ChatGPT Enterprise AWS Marketplace`——**多云+数据主权布局与 Anthropic（AWS/GCP/Microsoft Foundry）对称**。
- **`OpenAI Submits Confidential S-1`**：IPO 进程与 Anthropic 几乎同步，两家 2026 双双上市，行业资本结构重置。
- **`Our Decision on Cursor Following Its Acquisition by SpaceX`**：Cursor 被 SpaceX 收购后 OpenAI 发布官方立场——**开发工具链的地缘/资本竞争已白热化**，值得全文复核。

### 3.3 Safety / Research（推断）

- **`Rosalind` 系**：`GPT Rosalind 新能力`、`Rosalind Academic Plan`、`Rosalind Biodefense`、`MedChemBench`、`LifeVal`、`Bio Bug Bounty`——**生物安全/生物防御成为独立产品与研究品牌**，与 Anthropic 的 Cyber Mission 形成“生物 vs 网络”的战略分工。
- **`Lockdown Mode and Elevated Risk Labels in Chatgpt`**、`Community Safety Report and New Protections for Teens`、`Parental Controls`、`Memory and New Controls`、`GPT-OSS Safeguard`——面向消费者与开源侧的安全产品化。
- **`How We Detect Frontier Model Misalignment`、`Managing Frontier AI Risk`、`Coordinated Disclosure of Critical Vulnerabilities`**——与 Anthropic 的 Frontier Red Team / CVD 政策直接对标。
- **人才信号**：`Jill Hazelbaker（前 Google 企业事务负责人）任 Chief Corporate Affairs Officer`、`Dan Driscoll 加入`（军政背景）、`OpenAI and APA（美国心理学会）合作`——政府关系与心理健康合规投入加码。

---

## 四、战略信号解读

**1. 技术优先级分野**
- **Anthropic**：2026 年的主轴是**“能力—安全—准入”三位一体**。Mythos（受限最强）/ Fable（安全化公开发布）/ Opus（性价比主力）的双轨模型架构、Cyber Verification Program 分级、EFS 企业安全方案，显示其在回答“如何既释放前沿能力又不失控”这一问题上的系统性投入。科学发现（Life Sciences、AI for Science、guest investigator）是其差异化品牌资产。
- **OpenAI**：主轴是**“分发与货币化”**。GPT-6 按 Sol/Luna/Astra/Cyber/Law 切 SKU、ChatGPT 广告 26 国扩张、Wallet/Personal Finance/AWS 多云+主权数据驻留、Partner Network——上市前的收入多元化痕迹极重。

**2. 竞争态势：议题主导权**
- **网络安全议题由 Anthropic 主导**：Mythos 出口管制事件、越狱严重度框架（试图立行业标准）、Cyber Mission、OSS Scanner、CVD 政策更新——OpenAI 的 GPT-6 Cyber 与 `Coordinated Disclosure` 属跟进姿态。
- **生物安全议题由 OpenAI 主导**：Rosalind Biodefense、MedChemBench、Bio Bug Bounty、LifeVal 构成完整品牌矩阵，Anthropic 在此领域仅 Life Sciences 研究向布局。
- **双方对称动作**：双双 IPO（ANT vs S-1）、双双上 AWS、双双推行业模板/Partner Network、双双做青少年安全与家长控制——**红海化的对称竞争**。

**3. 对开发者与企业用户的影响**
- 开发者：Agent SDK / Agents API / Claude Agent SDK + MCP 成为事实标准之争；Prompt caching、effort-based 计费（Anthropic Opus 4.8）、rate limit 体系升级（OpenAI `Beyond Rate Limits`）均在降低长时 Agent 的成本门槛。
- 企业：金融（双方均有垂直套件）、医疗（HIPAA vs OpenAI for Healthcare）、法律（Astra for Law）三个战场已开打；EFS/ZDR 式“客户控制数据+厂商监控滥用”的混合架构可能成为受监管行业标配。

---

## 五、值得关注的细节

1. **“Department of War”措辞**：Anthropic EFS 文章中关联文章引用 Dario Amodei 与“战争部”的交涉声明——官方叙事中出现非传统国防部命名，暗示与政府的深度绑定已超出常规合规关系。
2. **出口管制成为运营变量**：Fable 5 因无法实时验证国籍而全球停服 18 天，暴露**国籍验证基础设施的缺失**将成为未来模型运营的硬约束；后续 Anthropic 可能会建设身份验证层。
3. **“Mythos”与“Rosalind”这两个新品牌词汇**：分别代表“受控释放的超前沿模型”与“生物防御研究品牌”——预计 2027 年将演化为完整产品线。同理 Anthropic 的 "Fable"（安全化 Mythos）命名学暗示一个可持续的“降级发布”流水线。
4. **安全标准的规则制定权之争**：Anthropic 的“越狱严重度框架”与 OpenAI 的 `Priorities Principles Third-Party Assessments`、`Embedded Assessments` 几乎同期出现——双方都在抢占“安全评估标准”的话语权，第三方评估制度化是下一阶段焦点。
5. **密集发布预示的节点**：OpenAI 广告相关 5+ 篇 + `DevDay 2026 Recap` 表明 DevDay 是年度产品集中引爆点；Anthropic 10 月安全相关内容（Cyber Mission、CVP、guest investigator、CVD 时间线更新）高度密集，预示 Q4 是其安全产品商业化窗口。
6. **劳动市场叙事主动化**：`Claude Corps ($150m)`、`Working with AI`（58 公司访谈）、OpenAI 的 `Ai Effect on Freelance Work`、`Australian Universities Ai-Native Graduates`——两家都在 IPO 前用真金白银和数据研究回应“AI 抢工作”这一 64% 美国人的首要恐惧，**明显是为监管环境和投资者关系管理预期**。
7. **Cursor/SpaceX 事件**：OpenAI 专门发文表态一个开发工具的收购归属，说明 coding agent 工具链已被视为战略资产而非普通 ISV 生态。

---

*数据质量提示：本次 OpenAI 215 篇正文全部抓取失败，建议排查其站点的 JS 渲染/反爬机制；本报告中 OpenAI 部分结论基于标题推断，置信度标注为中等，待正文补抓后可出修订版。*

---
*本日报由 [Big Model Radar](https://github.com/litang9/big_model_radar) 自动生成。*