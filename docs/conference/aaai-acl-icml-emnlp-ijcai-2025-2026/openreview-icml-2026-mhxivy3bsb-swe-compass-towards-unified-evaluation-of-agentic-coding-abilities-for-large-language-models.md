---
title: "SWE-Compass: Towards Unified Evaluation of Agentic Coding Abilities for Large Language Models"
title_zh: SWE-Compass：面向大模型智能体编码能力的统一评测
authors: "Jingxuan Xu, Ken Deng, Weihao Li, Songwei Yu, Haoyang Huang, Xinping Lei, Yifan Yao, Huaixi Tang, Zhiyi Lai, Kepeng Lei, Zizheng Zhan, Yanan Wu, Chenchen Zhang, Wenqiang Zhu, Wen Xiang, Zongxian Feng, Han Li, Junqi Xiong, Dailin Li, Zuchen Gao, Kun Wu, Yuanxing Zhang, Wuxuan Gong, Ziyuan Gao, Guanxiang Wang, Yirong Xue, Mengfei Xie, Xiaojiang Zhang, Jinghui Wang, Wenhao Zhuang, Zheng Lin, Huiming Wang, Zhaoxiang Zhang, Yuqun Zhang, Haotian Zhang, Ming Sun, Chen Bin, Jiaheng Liu"
date: 2026-04-30
pdf: "https://openreview.net/pdf/28d65e09d693997a88bfa1c5732b002e0a6f9487.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 面向大模型智能体编码能力的统一生产对齐评测框架
tldr: 现有面向软件工程的大模型评测任务覆盖窄、语言偏倚且与真实开发流程脱节，难以全面衡量智能体编码能力。论文提出SWE-Compass统一评测框架，覆盖八类任务、八种编程场景与十种语言，并从真实GitHub拉取请求中筛选校验出两千条高质量实例。评测显示不同模型在跨场景跨语言维度上差异显著，该框架为智能体软件工程质量的系统化度量提供了生产对齐的基准。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有软件工程评测任务覆盖狭窄、语言偏倚且与真实开发者工作流对齐不足。
method: 构建涵盖多任务类型、多场景与多语言的统一基准，并从真实GitHub拉取请求中筛选校验高质量实例。
result: 在两千条生产对齐实例上系统评测了模型编码能力，揭示跨场景与跨语言的显著能力差异。
conclusion: 该基准为智能体编码能力的统一、生产对齐质量评估提供了结构化框架。
---

## Abstract
Evaluating large language models (LLMs) for software engineering has been limited by narrow task coverage, language bias, and insufficient alignment with real-world developer workflows. Existing benchmarks often focus on algorithmic problems or Python-centric bug fixing, leaving critical dimensions of software engineering underexplored. To address these gaps, we introduce SWE-Compass, a comprehensive benchmark that unifies heterogeneous code-related evaluations into a structured and production-aligned framework. SWE-Compass spans 8 task types, 8 programming scenarios, and 10 programming languages, with 2000 high-quality instances curated from authentic GitHub pull requests and refined through systematic filtering and validation. We benchmark ten state-of-the-art LLMs under two agentic frameworks, SWE-Agent and Claude Code, revealing a clear hierarchy of difficulty across task types, languages, and scenarios. Moreover, by aligning evaluation with real-world developer practices, we hope SWE-Compass can provide a rigorous and reproducible foundation for diagnosing and advancing agentic coding capabilities in large language models.

---

## 论文详细总结（自动生成）

# SWE-Compass 论文中文结构化总结

> **说明**：本次抓取到的 PDF 正文为 OpenReview 的验证码拦截页（"Complete the check below to continue"），因此**实际可获取的论文内容仅为标题、元数据、TL;DR 与 Abstract**。下文严格基于这些可见信息撰写；凡涉及具体任务清单、筛选流程细节、算力与实验组数等，均**明确标注为"摘要未披露/需查阅原文"**，不作臆测性补充。

---

## 1. 核心问题与整体含义（研究动机与背景）

- **核心问题**：现有面向软件工程（SWE）的大模型评测存在三大系统性缺陷：
  - **任务覆盖狭窄**：多集中于算法竞赛题（如 HumanEval、MBPP 类）或单一"修 bug"任务，缺乏对真实开发生命周期中多样化任务的覆盖。
  - **语言偏倚**：以 Python 为中心，对工业界主流语言（Java、C/C++、Go、JS/TS、Rust 等）覆盖不足。
  - **与真实开发者工作流脱节**：算法题形式与生产环境中的仓库级、上下文依赖、工具交互式开发存在结构性差距。
- **整体含义**：论文主张评测应从"代码生成能力"转向"**智能体编码能力（agentic coding abilities）**"——即在真实仓库、真实 PR 语境下，由 Agent 框架驱动模型完成端到端工程任务的能力。
- **目标**：构建一个**统一（unified）、结构化（structured）、生产对齐（production-aligned）**的评测框架，将原本异质的代码评测任务纳入同一基准，为诊断与推进 LLM 的智能体编码能力提供严格、可复现的基础。

---

## 2. 方法论

### 2.1 核心思想
- 提出 **SWE-Compass** 统一基准：将异质代码相关评测任务**归并到一个结构化框架中**，用"任务类型 × 编程场景 × 编程语言"的**三维正交设计**来刻画智能体编码能力，而不是单一分数。
- 数据来源**对齐生产实践**：实例全部从**真实 GitHub Pull Request** 中挖掘，而非人工构造或竞赛题库。

### 2.2 关键技术细节（可见部分）
- **三维覆盖设计**：
  - **8 类任务类型（task types）**：摘要未逐一列出具体任务名（通常此类工作涵盖 bug fixing、feature 实现、重构、测试生成、代码审查、文档/注释、依赖升级、性能优化等，但**需查阅原文确认**）。
  - **8 种编程场景（programming scenarios）**：对应真实开发中的不同上下文情境（如仓库级、函数级、跨文件、多轮交互等，**具体定义未披露**）。
  - **10 种编程语言**：具体语言清单未在摘要中给出。
- **数据规模**：**2,000 条高质量实例**。
- **数据构建流程**：从真实 GitHub PR 出发，经**系统化筛选（systematic filtering）与校验（validation）** 提纯，以剔除噪声、不可验证或过于简单/不可解的样本（具体过滤规则、验证器、人工审核比例**未披露**）。
- **评测执行方式**：模型在**智能体框架**下评测，而非裸提示单轮生成；使用了 **SWE-Agent** 与 **Claude Code** 两种 Agent 框架作为统一执行外壳（harness）。
- 摘要中**未出现任何数学公式或算法伪代码**；该工作属"基准与评测"类研究，方法贡献体现为**任务分类体系 + 数据构建与验证流程 + 评测协议**，而非新模型或新优化算法。

---

## 3. 实验设计

- **基准（benchmark）**：自建的 SWE-Compass，共 **2,000 条**生产对齐实例，覆盖 **8 任务类型 × 8 场景 × 10 语言**。
- **评测数据来源 / 场景**：真实 GitHub Pull Request 及对应仓库上下文，属于**真实软件开发场景**（非合成、非竞赛题）。
- **被评测对象**：**10 个当前最先进（state-of-the-art）LLM**（摘要未给出具体模型名单）。
- **评测框架（对比维度）**：**SWE-Agent** 与 **Claude Code** 两种 agentic frameworks——即同一模型在两种 Agent 脚手架下的表现差异也构成一组对比维度。
- **对比方式**：跨**任务类型、编程语言、编程场景**三个维度做横向对比，用于呈现"难度层级（hierarchy of difficulty）"。
- **基线 / 参照**：摘要未提及人工基线、pass@k 之外的专门基线，或与传统代码生成基准（如 HumanEval、SWE-bench）的交叉对比结果（**需查原文**）。

---

## 4. 资源与算力

- **摘要与元数据中未提及任何算力信息**：无 GPU 型号、数量、训练时长、推理 token 预算或 API 调用成本说明。
- 从研究性质推断：该工作为**评测基准类研究，不涉及模型训练**，算力开销主要来自**对 10 个模型 × 2 种 Agent 框架 × 2,000 实例的推理评测**；此类开销（尤其 Claude Code 等商业模型 API 调用）在原文中是否给出成本/预算报告，**当前可见内容无法确认**。
- **建议**：如需用于复现或成本估算，必须查阅原文的 Implementation Details / Reproducibility 章节。

---

## 5. 实验数量与充分性

- **可推断的实验规模**：主实验至少为 **10 个模型 × 2 种 Agent 框架**的组合，在 2,000 条实例、三维切分（8×8×10）上评测，因此**按维度展开的结果表/分析图数量应相当可观**。
- **消融与补充实验**：摘要**未提及**任何消融实验（如数据过滤策略的消融、场景划分的敏感性分析、Agent 框架超参影响、语言子集分析、难度分布分析等），无法确认是否开展。
- **充分性与公平性评估（基于可见信息）**：
  - **优点**：统一在两种 Agent 框架下评测，有助于区分"模型能力"与"脚手架能力"；多语言、多场景、多任务的正交设计有助于暴露能力不均衡，评测维度较传统基准充分。
  - **待验证点**：
    - 是否统一了**推理预算（token/步数/时间上限）** 与**重试策略**，否则跨模型比较存在公平性风险；
    - 是否报告**多次运行的方差/置信区间**（Agent 任务随机性高）；
    - 是否公开**数据污染检测**（GitHub 公开仓库数据可能已进入模型预训练语料）；
    - 是否给出**难度分布与人类/专家基线**，否则"难度层级"的结论缺乏绝对参照。

---

## 6. 主要结论与发现

- **核心结论**：SWE-Compass 为智能体编码能力提供了**统一、生产对齐、可复现**的结构化评测框架。
- **实证发现**：
  - 在 **任务类型、编程语言、编程场景** 三个维度上，各模型表现出**显著的难度层级差异（clear hierarchy of difficulty）**，即模型能力并非均匀分布，而是随维度剧烈波动。
  - 结合元数据 TL;DR：不同模型在**跨场景、跨语言**维度上**差异显著**——意味着单一总分或单一语言（如 Python）评测会**系统性地掩盖**模型的真实能力短板。
- **方法学启示**：将评测对齐真实开发者实践（真实 PR、真实仓库上下文、Agent 框架执行）能够揭示传统基准无法暴露的能力缺口。

---

## 7. 优点与亮点

- **统一性（Unified）**：将原本分散、异构的代码评测任务整合进**单一结构化框架**，支持在统一协议下做多维度对照分析，而非罗列多个孤立 benchmark。
- **生产对齐（Production-aligned）**：数据源自**真实 GitHub PR** 而非合成题或竞赛题，任务形式贴近真实开发者工作流，评测结论对工程实践更具外推价值。
- **三维正交设计**：任务类型 × 场景 × 语言（8×8×10）的切分方式，天然支持**细粒度能力画像（capability profiling）** 与短板诊断，而不只是给出排行榜分数。
- **Agent 化评测**：明确在 **SWE-Agent / Claude Code** 两种智能体框架下评测，将"模型 + 脚手架"解耦，回应了"agentic coding"这一新兴评测范式的实际需求。
- **数据质量治理**：强调"系统化筛选 + 校验"的双重提纯流程，并保持 2,000 条规模，在**质量与规模之间取得折中**（相比上万条噪声数据更可控）。
- **可复现性导向**：摘要明确强调提供"rigorous and reproducible foundation"，符合基准类工作的核心规范。

---

## 8. 不足与局限

- **信息可得性限制（本次分析的直接局限）**：PDF 正文被验证码拦截，任务类型清单、语言清单、场景定义、过滤规则、评测超参、成本与算力报告等均**无法核验**，上述评价受此约束。
- **数据来源偏差风险**：
  - 仅依赖 **GitHub Pull Request**，可能偏向**开源、英语语境、活跃度高的项目**，对**闭源工业代码、遗留系统、专有语言/框架**的覆盖有限，存在"开源生态偏倚"。
  - 尽管覆盖 10 种语言，但 GitHub 上语言分布本身极度不均衡，**低资源语言子集的实例数量可能偏少**，导致跨语言比较的统计效力不足。
- **数据污染（contamination）风险**：实例来自**公开仓库与公开 PR**，极可能已出现在模型预训练/指令微调语料中；若未做时间切分或污染检测，评测结果可能被**记忆效应高估**。
- **Agent 框架耦合**：结论依赖于 SWE-Agent 与 Claude Code 两个特定脚手架；换用其他框架（或框架版本更新）可能导致排名变化，**框架实现细节的敏感性**未被摘要体现。同时 Claude Code 可能对特定模型家族存在"主场优势"，带来**公平性隐忧**。
- **随机性与可复现性**：Agent 多轮交互评测方差大，若未报告多次采样与置信区间，"难度层级"结论的稳健性存疑。
- **静态基准的时效性**：基准一旦公开即面临饱和与过时问题，摘要未提及**动态更新机制**或防污染的分片（private split）设计。
- **评测成本与可及性**：2,000 条实例 × 10 模型 × 2 框架的 Agent 级评测开销高昂（尤其商业 API），可能**限制学术界复现与后续跟进**；若未提供轻量子集，实用性受限。
- **缺少绝对能力锚点**：摘要仅强调模型间相对难度层级，**未见人类专家基线或"可解性上限"报告**，因此难以判断模型与真实工程可用性之间的绝对差距。

---

（完）
