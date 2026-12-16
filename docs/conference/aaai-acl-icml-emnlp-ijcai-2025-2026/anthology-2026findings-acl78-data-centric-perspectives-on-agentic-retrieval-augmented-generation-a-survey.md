---
title: "Data-Centric Perspectives on Agentic Retrieval-Augmented Generation: A Survey"
title_zh: 以数据为中心的智能体检索增强生成综述
authors: "Jingwen Deng, Jihao Huang, Zhen Hao Wong, Hao Liang, Quanqing Xu, Bin Cui, Wentao Zhang"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.78.pdf"
tags: ["query:quality-eng"]
score: 4.0
evidence: 以数据为中心的智能体RAG综述及其数据质量瓶颈
tldr: 传统检索增强生成固定采用先检索后生成流程，难以支撑多步推理与工具调用，而智能体RAG的发展又受制于数据稀缺。本文以数据为中心视角系统梳理智能体RAG的任务分解、探索式查询与迭代证据精化流程，并归纳数据构建与评测资源的现状。综述指出数据质量与评测体系缺失是当前主要瓶颈，并给出未来数据建设方向。该工作为RAG系统的数据与质量建设提供了参考路线图。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl78/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 823, \"height\": 681, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl78/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1535, \"height\": 512, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl78/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 791, \"height\": 417, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl78/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 791, \"height\": 223, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl78/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 776, \"height\": 479, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl78/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 787, \"height\": 565, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl78/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1616, \"height\": 793, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl78/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1604, \"height\": 1395, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl78/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 1601, \"height\": 2549, \"label\": \"Table\"}]"
motivation: 传统RAG固定先检索后生成，难以支撑多步推理与工具调用，而智能体RAG的发展又受制于数据稀缺与资源不足。
method: 以数据为中心系统梳理智能体RAG的任务分解、探索式查询与迭代证据精化流程，并总结数据构建与评测相关进展。
result: 综述归纳了智能体RAG的数据需求与现有资源缺口，指出数据质量与评测体系是主要瓶颈。
conclusion: 该综述为智能体RAG的数据与质量建设提供路线图，对RAG质量评测研究具有参考价值。
---

## Abstract
Large Language Models (LLMs) excel at natural language understanding and generation, yet their reliance on static pre-training corpora may lead to outdated knowledge, hallucinations, and limited adaptability. Retrieval-Augmented Generation (RAG) mitigates these issues by grounding model outputs with external retrieval, but conventional RAG remains constrained by a fixed retrieve-then-generate routine and struggles with multi-step reasoning and tool calls. **Agentic RAG** addresses these limitations by enabling LLM agents to actively decompose tasks, issue exploratory queries, and refine evidence through iterative retrieval. Despite growing interest, the development of Agentic RAG is impeded by *data scarcity*: unlike traditional RAG, it requires challenging tasks that require planning, retrieval, and multiple reasoning decisions, and corresponding rich, interactive agent trajectories. This survey presents the first data-centric overview of Agentic RAG, framing its data lifecycle—data collecting, data preprocessing and task formulation, task construction, data for evaluation, and data enhancement for training—and cataloging representative training datasets and benchmarks in different domains (e.g. question answering, web, software engineering). From data perspectives, we aim to guide the creation of scalable, high-quality datasets for the next generation of adaptive, knowledge-seeking LLM agents. The project page is at https://github.com/fatty-belly/Awesome-AgenticRAG-Data/.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：大语言模型依赖静态预训练语料，容易产生知识过时、幻觉和适应性问题；传统 RAG 通过外部检索增强生成，但仍受限于固定的“先检索、后生成”流程，难以支撑多步推理、迭代检索和工具调用。
- **核心问题**：Agentic RAG 让 LLM 智能体主动分解任务、发起探索式查询、评估证据并迭代精化结果，但其发展受制于**数据稀缺**：需要具有规划、检索和多步推理决策的困难任务，以及丰富的智能体—环境交互轨迹；这类数据标注成本高、难以扩展，自动合成又容易产生质量问题。
- **整体含义**：本文是首篇从**数据为中心**视角系统梳理 Agentic RAG 的综述，围绕数据生命周期组织现有工作，并编目不同领域的训练数据集与 benchmark，旨在为构建可扩展、高质量的下一代自适应知识寻求智能体数据提供路线图。
- **论文性质**：这是一篇综述论文，不是提出新模型或新算法的实证论文；其核心贡献是概念框架、数据生命周期分析、代表性资源编目和开放问题讨论。

## 2. 方法论：核心思想与关键技术细节

- **核心思想**：以数据生命周期为组织框架，将 Agentic RAG 的数据问题拆解为五个阶段：**数据收集、数据预处理与任务形式化、任务构建、评测数据、训练数据增强**。
- **数据收集**：
  - **静态数据**：Wikipedia、ArXiv、PubMed、GitHub 仓库、Kaggle 竞赛等形成的固定语料或基准，如 NQ、HotpotQA、2WikiMultiHopQA、SWE-bench、MLE-bench。
  - **交互式数据**：通过 API 检索、网页导航、多源/多模态证据收集、SQL/代码执行等动态获得的数据，具有异构、演化、不完整等特点。
- **预处理与任务形式化**：
  - 过滤无效、重复或过难样本；将文档分块或组织为图结构、关系模式、时间结构；构建领域知识库。
  - 任务从传统封闭式 QA 转向需要分解、推理、工具使用和真实工作流的复杂任务，如软件 issue 修复、Kaggle 建模、综述写作、研究助理等。
- **任务构建：生成—验证—过滤/精炼管道**：
  - **生成**：人工标注、众包、改造现有任务，或使用 LLM 合成，结合 self-instruct、上下文学习、模板等方法。
  - **难度增强**：针对经典数据集易饱和问题，从三方面提升难度：
    - **复杂度**：单跳扩多跳、单轮扩多轮、多网页整合、单文件扩仓库级代码任务、多工具任务。
    - **不确定性**：混淆关键信息、反向问题、隐式推理、加入干扰文档、不可回答问题。
    - **专业性**：引入专家知识任务，如 GPQA、SuperGPQA、SciCode、Humanity’s Last Exam。
  - **验证**：人工互标、LLM 验证器、Chain-of-Verification、分步验证；强调答案唯一且时间不变、代码环境可复现且参考代码可通过测试。
  - **过滤/精炼**：从**质量**（语言自然性、鲁棒性、防泄漏/防捷径、来源可信度）和**难度**（规则信号或 LLM 评分/智能体成功率）两个轴进行筛选。
- **评测数据**：
  - 强调**去污染**，包括过滤与训练集部分相关的任务；讨论静态 benchmark 与动态 benchmark 的权衡。
  - 评测指标从单一正确性扩展到**正确性、效率、安全性**；开放任务可用 LLM-as-a-judge 或程序化验证器。
- **训练数据增强**：
  - **SFT**：构造 ReAct 风格的 thought–action 轨迹；通过人工、模板、自举、轨迹蒸馏生成；用拒绝采样验证最终答案；再从质量和简洁性过滤，缓解过度思考。
  - **RL**：强调奖励信号设计，包括结果奖励、检索奖励、偏好对数据、过程奖励模型（PRM）等；当前多数工作仍以结果奖励为主。
- **领域组织**：按 QA、Web、软件工程、研究、医疗、法律六个领域总结检索数据源、工具、训练数据集和 benchmark，并用表格汇总任务定义、数据规模和评价指标。

## 3. 实验设计

- **本文没有传统意义上的实证实验**：没有训练新模型、没有消融实验、没有基线方法对比，也没有统一复现实验。
- **其“实验性内容”主要是文献梳理与资源编目**：
  - 对比传统 RAG 与 Agentic RAG 在数据收集、任务构建、评测指标、训练数据上的差异（表 1）。
  - 汇总不同领域的代表性训练数据集和 benchmark（表 5、表 6、表 7）。
  - 引用 GPQA、SuperGPQA、SciCode、HLE 等专业性 benchmark 的当前 SOTA 准确率，说明专家任务仍未完全解决（表 3）。
- **涉及的 benchmark/数据集示例**：
  - **QA**：NQ、TriviaQA、SimpleQA、HotpotQA、2WikiMultiHopQA、MuSiQue、Bamboogle、TaskCraft。
  - **Web**：WebArena、AgentBench、GAIA、BrowseComp、WebWalkerQA、Amazon-Bench。
  - **软件工程**：SWE-bench、RepoBench、DevEval。
  - **机器学习/研究**：MLAgentBench、MLE-bench。
  - **医疗**：MedQA、MedMCQA、Quilt-VQA、PathVQA、PMC-VQA、PathMMU。
  - **法律**：LegalBench、LegalBench-RAG。
- **对比方法**：没有方法层面的实验对比；主要是概念对比和资源分类汇总。表 3 的模型准确率是对既有 benchmark 结果的引用，而非本文实验。

## 4. 资源与算力

- 论文**未明确说明**使用了多少 GPU、GPU 型号、训练时长或算力资源。
- 由于本文是综述，不涉及模型训练和实验运行，因此算力信息**不适用**；文中也没有提供数据构建或标注成本的具体量化。

## 5. 实验数量与充分性

- **实验数量**：没有开展实证实验，实验组数可视为 0；没有消融实验、跨数据集训练实验或方法对比实验。
- **充分性评价**：
  - 作为综述，文献覆盖较广，覆盖 QA、Web、软件工程、研究、医疗、法律等领域，并给出数据生命周期框架和代表性资源表。
  - 但**不是定量实证研究**：没有统一评测、没有复现实验、没有统计显著性分析，因此不能据此判断各方法或数据集的真实优劣。
  - 表格具有选择性：正文表 6 因篇幅只列部分 benchmark，完整表放在附录；分类和代表性选择带有作者主观性。
  - 客观性主要依赖文献归纳和概念框架，缺少对数据质量、难度增强效果的系统性量化验证。

## 6. 主要结论与发现

- Agentic RAG 的核心瓶颈是**数据**：需要困难任务和丰富交互轨迹，而现有数据在规模、质量、难度和评测体系上均不足。
- 数据生命周期应覆盖收集、预处理与任务形式化、任务构建、评测和训练增强；其中**生成—验证—过滤/精炼**是任务与轨迹构建的统一分析管道。
- 经典 QA 数据集快速饱和，需通过**复杂度、不确定性、专业性**三类难度增强推动模型超越浅层检索和记忆。
- 评测不能只看正确性，还应关注**效率与安全性**；去污染和防捷径是 benchmark 有效性的关键。
- 训练数据质量存在三类根因：**幻觉、中间推理错误但最终答案正确、过度思考**；SFT 轨迹的步骤级正确性仍未解决，RL 中更丰富的检索奖励和过程奖励是潜在方向。
- 未来方向包括：数据质量检测、易评分与复杂环境之间的平衡、评测鲁棒性、LLM-as-judge 偏差，以及从无状态检索走向**持久 AI 记忆**。

## 7. 优点

- **首个数据中心视角**：系统梳理 Agentic RAG 的数据生命周期，而非仅讨论模型架构或推理流程。
- **框架清晰**：用“收集—预处理/任务形式化—任务构建—评测—训练增强”组织全文，便于定位数据瓶颈。
- **统一分析管道**：将任务构建和轨迹构建统一到 generate–verify–filter/refine 管道，归纳难度增强、验证和过滤方法。
- **领域编目实用**：按 QA、Web、软件工程、研究、医疗、法律汇总数据集、工具、规模和指标，便于研究者选型。
- **问题意识强**：明确指出数据质量根因、benchmark 捷径、去污染、LLM-as-judge 偏差和动态评测等关键问题。
- **开放问题有前瞻性**：提出从 Agentic RAG 向 AI 记忆演进的长期方向。

## 8. 不足与局限

- **非实证研究**：没有新方法、新数据集或新实验，结论主要来自文献归纳，缺少定量验证。
- **多模态覆盖不足**：作者明确承认主要聚焦文本数据，未系统覆盖学术图表等多模态数据管线。
- **缺少统一评测**：没有大规模定量 benchmark 或跨数据集统一评价，难以比较不同数据构建策略的实际效果。
- **领域覆盖不均衡**：QA、Web、软件工程较多，医疗、法律等领域的 Agentic RAG 数据和 benchmark 仍相对有限。
- **表格与分类有选择性**：代表性数据集的选择和领域归类带有主观性，正文表格因篇幅不完整。
- **动态评测与记忆机制讨论偏概念**：对动态 benchmark、长期记忆和持续学习的数据构建缺少具体方案。
- **质量验证仍不充分**：对合成数据的步骤级正确性、验证器可靠性、成本与可扩展性讨论较多但未给出系统性解决方案。

（完）
