---
title: "AgentSelect: Benchmark for Narrative Query-to-Agent Recommendation"
title_zh: AgentSelect：叙事查询到智能体推荐的基准
authors: "Yunxiao Shi, Wujiang Xu, Tingwei Chen, Haoning Shang, Ling Yang, Yunfeng Wan, Zhuo Cao, Xing Zi, Dimitris N. Metaxas, Min Xu"
date: 2026-04-30
pdf: "https://openreview.net/pdf/49f7e7045be2ab9166fe5bba9ad9833e695c1ac7.pdf"
tags: ["query:quality-eng"]
score: 6.0
evidence: 整合碎片化智能体评测产物以支持面向查询的智能体选型
tldr: 现有LLM排行榜与工具/智能体基准多在孤立组件上评测，任务、指标与候选池彼此割裂，缺乏面向查询的端到端智能体配置选择监督。本文提出AgentSelect基准，将智能体选择重构为基于能力画像的叙事查询到智能体推荐问题，并把异构评测产物系统化转换为统一的交互数据。该基准包含十万级查询与可部署智能体，为查询条件下的智能体推荐提供了训练与评测基础。其意义在于把碎片化评测结果转化为可用于智能体质量比较与选型的统一资源。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有排行榜与智能体基准孤立评测组件，任务、指标与候选池割裂，缺少面向查询的端到端智能体配置选择监督。
method: 提出AgentSelect基准，把智能体选择重构为基于能力画像的叙事查询到智能体推荐任务，并将异构评测产物转换为统一的交互数据。
result: 基准汇集十万级查询与十万级可部署智能体，形成可用于推荐学习的正样本交互数据集。
conclusion: 把碎片化的评测结果整合为智能体选型与质量比较的统一资源。
---

## Abstract
LLM agents are rapidly becoming a practical interface for task automation, yet selecting suitable deployable configurations remains underexplored. Existing LLM leaderboards and tool/agent benchmarks evaluate components in isolation and are fragmented across tasks, metrics, and candidate pools, leaving a critical research gap: there is little query-conditioned supervision for learning to recommend end-to-end compositional agent configurations. 
We introduce AgentSelect, a benchmark that reframes agent selection as narrative query-to-agent recommendation over capability profiles. AgentSelect systematically converts heterogeneous evaluation artifacts into unified positive-only interaction data, comprising 111,179 queries, 107,721 deployable agents, and 251,103 interaction records from 40+ sources across LLM-only, toolkit-only, and compositional agents.
Our analyses reveal a shift from dense head reuse to long-tail, near one-off supervision, where ID-based interaction methods become fragile and reliable recommendation increasingly requires content-aware intent-to-capability matching. We validate the synthesized supervision through counterfactual, ablation, and show practical transferability on the MuleRun agent marketplace and a small-scale end to end Agno deployment study.
Overall, AgentSelect provides the first unified data and evaluation infrastructure for agent recommendation, which establishes a reproducible foundation to study and accelerate the emerging agent ecosystem. The resources are available at \footnote{\url{https://github.com/Ancientshi/AgentSelect}}.

---

## 论文详细总结（自动生成）

# AgentSelect 论文结构化总结

> 说明：本次可获取的正文内容仅包含论文标题、元数据与摘要（PDF 正文页面被 OpenReview 的验证/CAPTCHA 拦截，未能提取到完整方法章节、实验表格与附录）。因此下文中涉及具体实验设置、算力、对比基线与实验组数的部分，只能基于摘要信息推断，并明确标注为“摘要未披露”。

## 一、核心问题与研究背景

- **背景**：LLM 智能体（agent）正快速成为任务自动化的实际接口，但如何为特定需求**挑选合适的可部署智能体配置**，这一环节仍缺乏研究。
- **现状问题**：
  - 现有 LLM 排行榜（leaderboard）与工具/智能体基准（benchmark）都是在**孤立评测单个组件**（只测模型、只测工具、只测单一 agent）。
  - 评测产物高度**碎片化**：任务集不同、指标体系不同、候选池不同，彼此不可比、不可复用。
- **关键空白**：缺少**以查询为条件（query-conditioned）的监督信号**，难以学习“为某个具体需求推荐端到端组合式智能体配置”的能力。
- **整体含义**：论文把“智能体选型”重构为一个**推荐问题**——给定一段叙事式（narrative）自然语言需求查询，推荐具备相应能力画像的智能体配置，从而把散落的评测结果转化为可用于学习与比较的统一资源。

## 二、方法论

- **核心思想**：提出 **AgentSelect** 基准，将 agent selection 重新表述为 **narrative query → agent recommendation（叙事查询到智能体推荐）** 的任务，推荐依据是智能体的**能力画像（capability profile）**。
- **数据构建流程（依据摘要）**：
  1. **异构评测产物系统化转换**：把来自 40+ 个来源的评测结果（LLM-only、toolkit-only、compositional agent 三类）统一规范化；
  2. **生成统一的正样本交互数据**：摘要明确称为 *positive-only interaction data*，即只保留“查询–智能体”匹配成功的正样本对；
  3. **构建能力画像与查询文本**：以叙事化查询描述需求意图，与智能体能力画像做内容级匹配。
- **基准规模**：
  - 111,179 条查询（queries）
  - 107,721 个可部署智能体（deployable agents）
  - 251,103 条交互记录（interaction records）
  - 覆盖 40+ 数据来源，跨越 LLM-only / toolkit-only / compositional 三类智能体。
- **关键方法学论断**：该基准的监督分布呈现“从头部密集复用转向**长尾、近乎一次性（near one-off）**的监督”特征，因此基于 ID 嵌入的协同过滤式交互方法会变得脆弱，可靠推荐更依赖**内容感知的意图–能力匹配（content-aware intent-to-capability matching）**。
- **公式与算法细节**：摘要与元数据未给出具体损失函数、编码器结构、匹配打分公式或训练流程，需查阅正文。

## 三、实验设计

- **基准（benchmark）**：AgentSelect 本身即所提出的评测基准，任务形式为给定叙事查询从候选池中推荐智能体。
- **数据/场景**：
  - 主数据：上述 111,179 查询 / 107,721 智能体 / 251,103 交互记录，40+ 来源。
  - **迁移性验证场景**：在 **MuleRun 智能体市场**（真实 agent marketplace）上验证实际可迁移性。
  - **端到端部署研究**：一个小规模的 **Agno** 框架端到端部署实验（small-scale end-to-end Agno deployment study）。
- **对比方法**：摘要未列出具体基线名称，但从其分析逻辑可推断至少对比了 **ID-based interaction methods**（基于 ID 的交互/协同过滤类方法）与 **content-aware intent-to-capability matching**（基于内容的匹配类方法）两类范式。
- **验证性实验类型**（摘要提及）：
  - **反事实实验（counterfactual）**：检验合成监督是否具有因果/语义合理性，而非仅统计相关性；
  - **消融实验（ablation）**：检验各数据构建环节的贡献；
  - 迁移性实验（MuleRun）与端到端部署实验（Agno）。

## 四、资源与算力

- **摘要与元数据中未明确说明**所用 GPU 型号、数量、训练时长或总计算量。
- 仅可间接推断：论文包含“小规模端到端 Agno 部署研究”，说明有一定量的实际部署/推理开销，但规模被描述为 *small-scale*。
- 若需引用算力数据，需查阅论文正文的实验设置章节或附录。

## 五、实验数量与充分性

- **可确认的实验组数（基于摘要，粗略）**：
  1. 主基准上的推荐方法对比实验（多方法、多设定）；
  2. 反事实（counterfactual）验证实验；
  3. 消融（ablation）实验；
  4. MuleRun 智能体市场的迁移性实验；
  5. Agno 小规模端到端部署实验。
  即约 **5 大类实验**，具体子实验数量与数据集切分方式摘要未披露。
- **充分性评估**：
  - **较充分之处**：论文不仅给出静态基准，还做了反事实检验（验证数据合成的合理性）、消融（验证模块必要性）与真实市场迁移 + 端到端部署（验证实用性），形成“数据合理性—模型有效性—现实可用性”的验证链条，层次较完整。
  - **需注意之处**：
    - 数据是**自动合成/转换**而来，标注噪声与构建偏差的风险依赖反事实与消融来间接支撑，缺少人工标注的一致性检验说明（摘要未见）；
    - 仅有**正样本**（positive-only），负样本采样策略与评价指标（如是否使用排序指标、是否存在假负例问题）未在摘要中交代，可能影响公平性；
    - 端到端部署实验被描述为 *small-scale*，外部效度有限；
    - 对比基线数量、是否包含强 LLM 检索/重排基线等关键公平性信息缺失，无法从摘要判断客观性。

## 六、主要结论与发现

- **监督分布的结构性发现**：交互数据从“头部智能体被密集复用”转向“**长尾、近似一次性监督**”，导致基于 ID 的交互建模方法失效/脆弱；推荐性能的关键转向**内容感知的意图–能力语义匹配**。
- **数据有效性**：通过反事实与消融实验验证了合成监督的合理性（即查询–智能体配对在语义上成立，而非统计假象）。
- **实际可用性**：在 MuleRun 智能体市场展示了可迁移性，并在 Agno 上完成小规模端到端部署验证。
- **总体贡献定位**：AgentSelect 提供了**首个**面向智能体推荐的统一数据与评测基础设施，为研究并加速新兴智能体生态建立可复现的基础。

## 七、优点

- **问题定义新颖且切中痛点**：把“agent 选型”从零散组件评测提升为端到端的“查询到智能体”推荐任务，填补了 query-conditioned 监督的空白。
- **资源整合价值高**：将 40+ 异构来源、三类智能体（LLM-only / toolkit-only / compositional）统一为可比、可复用的交互数据，规模达十万级查询与十万级智能体，具备基础设施意义。
- **洞察具有指导性**：明确提出“长尾/近一次性监督”导致 ID 类方法脆弱、需转向内容感知匹配，这一发现对后续方法设计有直接启示。
- **验证层次完整**：反事实 + 消融 + 真实市场迁移 + 端到端部署，覆盖数据合理性、方法有效性与工程可用性。
- **可复现性**：公开 GitHub 资源（github.com/Ancientshi/AgentSelect）。

## 八、不足与局限

- **仅正样本监督**：positive-only 数据缺乏显式负例，训练/评测中的负采样与假负例处理若不严谨，可能高估或低估模型区分能力（摘要未交代）。
- **数据合成偏差风险**：从既有评测产物“系统化转换”而来，继承源基准的任务覆盖偏差与指标偏差；合成查询与能力画像的语义质量高度依赖生成流程，摘要未提供人工校验或一致性统计。
- **长尾与稀疏性挑战未完全解决**：论文指出现有 ID 类方法在近一次性监督下失效，但对“冷启动/新智能体”场景的推荐可行性仍需更强证据。
- **端到端验证规模小**：Agno 部署研究为 small-scale，实际生产环境（成本、延迟、多轮失败恢复）中的收益尚未充分证明。
- **对比公平性与覆盖面信息缺失**：摘要未列出具体基线、评价指标（Recall/NDCG/Hit@k 等）与统计显著性检验，客观性与公平性无法从现有信息完整判断。
- **可部署性判定的主观性**：“deployable agents”的筛选标准、智能体配置的组合空间定义（尤其 compositional agent）在摘要中未细化，可能影响结论的可推广性。
- **算力与训练细节未披露**：不利于复现与成本评估。

（完）
