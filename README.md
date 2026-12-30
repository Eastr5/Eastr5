# 张世昌 · Shawn Zhang

中央财经大学产业经济学在读（2028 届，数字金融方向），本科电子商务（商务智能方向）推免。最近写了份算力贷款的报告，也测了几家金融 App 的 AI 客服，研究和笔记放在[主页](https://eastr5.github.io/blog/)上，欢迎留言。

平时把和 AI 讨论后留下的想法记在 [个人博客](https://eastr5.github.io/blog/)，也会顺手写几个零安装的 agent 小工具。底部可展开英文版。

## 做过的事

**行业研究**

- [**算力冷热不均：结构性过剩下，融资信用该锚在哪里**](https://eastr5.github.io/blog/reports/compute-credit/) — 研究算力贷款靠什么还。整理约 20 个国内算力贷与 Token 贷案例、18 笔海外 GPU 融资；同一借款人 CoreWeave 的两笔贷款利差相差 325 个基点，主要来自付款方信用和期限覆盖。建议按付款方信用和合同期限分层授信，设备残值打折后只作兜底。

**AVIA（AviaGames）· AI 中台，算法产品实习生（2026.04 – 07）**

- **VIP 人群标签**：把美、德市场 VIP 客服的召回需求拆成触达时段、活跃度下降、流失风险三类标签，写 PRD 并组织业务、算法、数据三方对齐；触达时段标签已交付，覆盖百万级用户记录。触达时段标签首版只覆盖 63% 的 VIP，查明缺口中 88.5% 是平均 440 天未登录的账号，推动重定覆盖人群；高低等级 VIP 平均沉默天数相差约 8.5 倍，改用个人历史基线替代统一阈值，定稿 VIP 未来 7 天流失预测方案。
- **一键创编 Agent**：从 Dify 原型起步，对比单次调用、ReAct 等方案，结合当时的模型稳定性把主流程留在后端、AI 缩成原子工具，定为多 Agent 工作流编排的「调度 Agent + 业务专家 Agent」架构并参与 FastAPI 迁移；梳理 28 个问题 ID 和 17 维素材标签，打通「读账户数据 → 诊断 → 9 项创编参数 → 广告创建预览」，自动下发停在 Payload 预览与 mock 阶段。
- 做过覆盖 9 款产品、40 周数据的回本模型归因（大预算产品基本达标，中小预算明显偏弱），整理了五层归因框架和参考 SQL 给数科同学。
- 拉着算法、产品和数据共建了 L1–L3 用户行为标签与互斥规则，用在海外用户的身份核验和风控场景里。

**几个从零搭的项目**

- [**金融客服 Agent 实测**](https://eastr5.github.io/blog/reports/fin-cs-agent-eval/) — 用 30 个真实问题实测度小满、抖音月付、支付宝三款线上客服，自助闭环率分别为 3.3%、10.0%、83.3%，差距来自架构而非话术；提出高危问题规则拦截、利息费用走计算工具、转人工带上原话与意图的改造方案，配套 8 项上线验收指标。
- [**Qwen4-Max 长上下文评测（qwen4max-context-evals）**](https://github.com/Eastr5/qwen4max-context-evals) — 上下文是预算，不是容器：自建 38 题选工具任务，控制历史长度（最长 90 万 token）、思考开关、冲突公告等四个变量，共 14 组实验、约 3 亿 token。长度不致失焦，准确率保持在 84%–95%；但一条与工具清单矛盾的 74 token 过时公告，就让准确率从约 90% 跌到 24%–37%，开启思考后再降 10–13 个点。报告通过千问官方评审。
- [**FinRoleRAG（金融长文档与多方权责 RAG 实践）**](https://github.com/Eastr5/FinRoleRAG) — 系统跑通“文档级元数据回填 → 双语 BM25+向量 RRF → BGE-Reranker → 多维确定性验收”全链路；在 400 份真实 A 股上市公司公告（`ChFinAnn`，1,198 条切块）上完成三步消融，通过入库级元数据回填与双通道主体/日期隔离重排，将目标公告 Doc Recall@1 从 65.3% 依次提升至 90.7%、99.3%（精准证据段 R@1 60.0%→93.3%，跨公告串台与拒答清零），并在 1,000 条中英混合合同压力库上复现同等检索增益。
- **ChatBI（Text2SQL）** — 没继续卷提示词，加了业务元数据字典、动态 Few-Shot 和 AST 校验三层兜底。
- **UGC 情感挖掘** — 把静态分类改成滑动时间窗口预警，自己定了 CPIV / VPV 指标去对齐运营动作。
- **销售预测与库存预警** — 换用 WRMSSE 替代常规误差指标，同时约束断货和滞销两类风险。

## 公开工具与技能仓库

- [**skill-router-v3**](https://github.com/Eastr5/skill-router-v3) — 跨 Trae / Claude / Cursor / VSCode 的零安装 MCP-Skill-Tool 路由器，带 38 条评测集
- [**academic-tikz**](https://github.com/Eastr5/academic-tikz) — 论文级 TikZ / PGFPlots 绘图技能包，187 个真实编译过的模板和六学科 recipes
- [**literature-access-skills**](https://github.com/Eastr5/literature-access-skills) — 文献多引擎检索、按 DOI 批量下全文到 Zotero 归档一条链
- [**research-topic-gate**](https://github.com/Eastr5/research-topic-gate) — 动手研究前对选题做可行性与创新性前置判决，输出一页《选题判决书》
- [**github-profile-blocks**](https://github.com/Eastr5/github-profile-blocks) — 把 GitHub 主页视觉渲染并走 Contents API 推送的工具

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/notebook-sketch-dark.png">
  <img src="assets/notebook-sketch-light.png" width="780" alt="手绘五维侧重与边界笔记：比较通用 PM 与 AI PM 在需求穿透、资源编排、系统底层、Harness、边界安全五个维度上的相对侧重（非能力打分）；右侧手写旁批说明把规则和校验留给代码、Prompt 当需求文档写并用测试集验收、把交付边界写清楚。">
</picture>

---

平时听 Hip-hop，从 2023 年 GPT-3.5 开始一直和各种模型保持对话。联系：`2026212853@email.cufe.edu.cn` · WeChat `eastr5` · [个人博客](https://eastr5.github.io/blog/)

<details>
<summary>English version</summary>

<br>

MSc candidate in Industrial Economics (Digital Finance track, class of 2028) at Central University of Finance and Economics; BSc in E-Commerce (Business Intelligence track, recommended admission). Lately I wrote a report on loans for computing power and tested the AI customer service of a few finance apps. Research and notes are on [my page](https://eastr5.github.io/blog/); comments are welcome.

I keep notes from working with AI on my [personal site](https://eastr5.github.io/blog/) and build small zero-install tools for coding agents on the side.

### Selected work

**Industry research**

- [**Uneven heat in computing power: what should credit rest on?**](https://eastr5.github.io/blog/reports/compute-credit/) — What actually repays a loan for computing power, drawing on about 20 domestic cases and 18 overseas GPU financings. Two CoreWeave loans differ by 325 basis points, mostly because of who pays and how far the contract covers the loan. Report in Chinese.

**AVIA (AviaGames) · AI platform team, algorithm product intern (Apr – Jul 2026)**

- **VIP user tags**: Broke VIP customer-service recall needs for the US and German markets into three tags (best contact time, declining activity, churn risk), wrote the PRD and aligned business, algorithm and data teams; the contact-time tag shipped across millions of user records. The first contact-time release covered only 63% of VIPs; 88.5% of the missing accounts had been inactive for 440 days on average, so the target population was redefined rather than patched. Quiet spells differ about 8.5x between high and low VIP tiers, so a uniform churn threshold was replaced with per-user activity baselines, and the 7-day VIP churn prediction design was finalized.
- **Creative Agent**: Starting from a Dify prototype and comparing single-call and ReAct designs, kept the main flow in the backend and reduced AI to atomic tools given model stability at the time, settling on a multi-agent workflow orchestration (dispatcher plus business expert agents) and joining the FastAPI migration. Defined 28 problem IDs and a 17-dimension creative tag system; the chain from account data to diagnosis, 9 creative parameters and ad-creation preview works end to end, while automated delivery stops at payload preview and mock stage.
- Ran a payback model attribution study across 9 products and 40 weeks (large-budget products largely on target, smaller ones clearly weaker), delivering a five-layer attribution framework and reference SQL to the data science team.
- Co-designed an L1–L3 user behavioral tagging hierarchy and mutual-exclusion rules with algorithm, product and data colleagues for identity verification and risk scenarios.

**Self-built projects**

- [**Financial customer-service agent evaluation**](https://eastr5.github.io/blog/reports/fin-cs-agent-eval/) — Put 30 real questions to three live financial customer-service agents (Du Xiaoman, Douyin Yuefu, Alipay). Self-service resolution was 3.3%, 10.0% and 83.3%, and the gap came from architecture rather than wording. Proposed rule-based interception for high-risk requests, deterministic tools for interest and fees, and hand-offs that carry the user's words and intent, with 8 release metrics. Report in Chinese.
- [**Qwen4-Max long-context evaluation (qwen4max-context-evals)**](https://github.com/Eastr5/qwen4max-context-evals) — Context is a budget, not a container. Built a 38-question tool-selection task and varied history length (up to 900K tokens), thinking mode and a conflicting announcement across 14 runs and about 300M tokens. Length alone did not hurt (84–95% accuracy), but one 74-token stale announcement that contradicted the tool list cut accuracy from about 90% to 24–37%, and turning thinking on cut another 10–13 points. The report passed Qwen's official review.
- [**FinRoleRAG (Financial Long-Document & Multi-Party RAG)**](https://github.com/Eastr5/FinRoleRAG) — Built an end-to-end RAG pipeline (document-level metadata propagation, bilingual BM25+Vector RRF, BGE-Reranker, and deterministic multi-metric evaluation). On 400 real Chinese A-share listed company disclosures (`ChFinAnn`, 1,198 chunks), a 3-way ablation lifted target-filing Doc Recall@1 from 65.3% to 90.7% (header propagation) and 99.3% (dual-channel entity & date scoping), boosting Evidence Recall@1 from 60.0% to 93.3% with 0% cross-filing intrusion and 0% refusal, corroborated on a 1,000-chunk bilingual contract stress test.
- **ChatBI (Text2SQL)** — Instead of tuning prompts endlessly, added a three-layer guard: business metadata dictionary, dynamic few-shot retrieval and AST validation.
- **UGC sentiment mining** — Turned static review classification into a sliding-window alert and designed CPIV / VPV metrics tied to operator actions.
- **Sales forecasting & stockout alert** — Replaced generic error metrics with WRMSSE so optimization tracks both stockout and overstock financial risk.

### Public agent skill repositories

- [**skill-router-v3**](https://github.com/Eastr5/skill-router-v3) — Zero-install MCP-Skill-Tool router across Trae, Claude, Cursor and VSCode, with a 38-case eval set
- [**academic-tikz**](https://github.com/Eastr5/academic-tikz) — Publication-grade TikZ / PGFPlots diagram skill with 187 compiled templates and six-discipline recipes
- [**literature-access-skills**](https://github.com/Eastr5/literature-access-skills) — End-to-end academic search, bulk DOI full-text retrieval and Zotero archiving chain
- [**research-topic-gate**](https://github.com/Eastr5/research-topic-gate) — Pre-research feasibility, novelty and discipline positioning gate producing a one-page topic verdict
- [**github-profile-blocks**](https://github.com/Eastr5/github-profile-blocks) — Rendering and GitHub Contents API publishing toolchain for profile README visuals

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/notebook-sketch-en-dark.png">
  <img src="assets/notebook-sketch-en-light.png" width="780" alt="Hand-drawn notebook sketch comparing relative emphasis of a general PM and an AI PM across five dimensions (true needs, resourcing, systems, harness, boundaries), with margin notes on keeping rules in code, treating prompts as specs with eval sets, and documenting delivery boundaries.">
</picture>

Off hours: hip-hop, and an ongoing conversation with frontier models since GPT-3.5 in 2023. Contact: `2026212853@email.cufe.edu.cn` · WeChat `eastr5` · [Personal site](https://eastr5.github.io/blog/)

</details>
