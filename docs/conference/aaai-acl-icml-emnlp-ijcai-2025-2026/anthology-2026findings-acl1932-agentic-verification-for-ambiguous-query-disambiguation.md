---
title: Agentic Verification for Ambiguous Query Disambiguation
title_zh: 面向歧义查询消解的智能体验证方法
authors: "Youngwon Lee, Seung-Won Hwang, Ruofan Wu, Feng Yan, Danmei Xu, Moutasem Akkad, Zhewei Yao, Yuxiong He"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.1932.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 融合检索相关性与生成可回答性的RAG验证方法
tldr: "检索增强生成中的歧义查询消解通常采用先多样化再验证的流程，容易生成语料无法回答的无依据查询，并需要昂贵的后处理剪枝与验证。作者提出VerDICT方法，将检索器相关性反馈与生成器可回答性反馈早期融合，把多样化与验证统一起来。在ASQA上，多个大模型骨干下接地感知F1平均提升23%，同时减少级联错误并支持并行处理。该工作为提升RAG检索与生成保真度提供了有效的质量保障机制。"
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1932/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1532, \"height\": 840, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1932/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1636, \"height\": 448, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1932/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 800, \"height\": 393, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1932/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1413, \"height\": 994, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 733, \"height\": 226, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1405, \"height\": 834, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 778, \"height\": 338, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 778, \"height\": 165, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 801, \"height\": 248, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 488, \"height\": 164, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 808, \"height\": 119, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 778, \"height\": 211, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 702, \"height\": 553, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 807, \"height\": 150, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 646, \"height\": 207, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1932/table-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 764, \"height\": 116, \"label\": \"Table\"}]"
motivation: 现有先多样化再验证的RAG流程会产生语料无法回答的无依据查询，需要昂贵的后处理剪枝与验证。
method: 提出VerDICT，将检索器相关性反馈与生成器可回答性反馈早期融合，统一查询多样化与验证过程。
result: "在ASQA上多个大模型骨干下接地感知F1平均提升23%，同时减少级联错误并支持并行。"
conclusion: 为RAG管线的检索与生成保真度提供了统一的验证式质量保障思路。
---

## Abstract
We study ambiguous-query disambiguation in retrieval-augmented generation (RAG). Prior Diversify-then-Verify (DtV) pipelines first generate interpretations and then retrieve evidence, often introducing ungrounded queries that cannot be answered from the corpus and requiring costly post-hoc pruning and verification. We propose VerDICT, a novel approach that unifies diversification with verification by integrating retriever relevance and generator answerability feedback early. This not only reduces cascading errors but also enables parallelism. On ASQA, VerDICT improves grounding-aware F1 by an average of 23% over the strongest baselines across multiple LLM backbones.

---

## 论文详细总结（自动生成）

# 论文总结：Agentic Verification for Ambiguous Query Disambiguation（面向歧义查询消解的智能体验证方法）

> 说明：以下总结基于所提供的论文元数据、摘要（Abstract）与 TLDR 等材料。给定材料未包含正文全文、公式、实验表格的具体数值与附录，因此涉及具体超参数、基线名称、算力配置等内容，只能依据可见信息作有限推断，并会明确标注“材料未说明”。

---

## 1. 核心问题与研究背景

- **研究场景**：检索增强生成（RAG）中的**歧义查询消解（ambiguous-query disambiguation）**。当用户查询存在多种合理解释时，系统需要生成多样化的查询解释（interpretations），并为每种解释检索证据、生成答案。
- **现有范式的问题**：主流做法是 **Diversify-then-Verify（DtV，先多样化再验证）** 的级联流程——先生成多种查询解释，再检索证据，最后做后处理剪枝与验证。
  - **无依据查询（ungrounded queries）**：生成的解释可能无法从给定语料中找到可回答的证据，属于“语料不可回答”的查询。
  - **昂贵的后处理**：需要额外的剪枝与验证步骤，计算与延迟成本高。
  - **级联错误（cascading errors）**：上游生成/检索的错误会沿管线逐级放大，最终影响答案质量。
- **整体含义**：论文主张将“多样化”与“验证”从**串行后处理**改为**早期融合**，使验证信号在查询生成阶段就介入，从而在提升答案可验证性与保真度的同时改善效率。

---

## 2. 方法论（VerDICT）

- **核心思想**：提出 **VerDICT**，一种“智能体验证”式方法，**将检索器的相关性反馈（retriever relevance）与生成器的可回答性反馈（generator answerability）在早期融合**，把查询多样化与验证统一到同一过程中，而非分离为“先多样、后验证”的两阶段。
- **关键机制（据摘要与元数据）**：
  - **双源反馈**：
    1. **检索器相关性反馈**：判断候选解释能否检索到相关证据（是否 grounded）。
    2. **生成器可回答性反馈**：判断候选解释在当前检索证据下是否“可回答”，从而抑制无法从语料作答的无依据查询。
  - **早期融合（early integration）**：在候选解释的生成/筛选阶段即引入上述两类反馈，而非在生成后再做后处理剪枝。
  - **减少级联错误**：由于验证信号前置，上游不可回答的候选被尽早抑制，避免错误沿“解释生成 → 检索 → 生成”链条传播。
  - **支持并行（parallelism）**：统一流程后，多个候选解释/验证路径可并行处理，缓解 DtV 串行管线带来的延迟瓶颈。
- **公式与算法流程**：给定材料未提供具体公式、伪代码或超参数（如反馈融合的加权方式、阈值、迭代轮数等），无法复述其数学形式；只能确定其流程本质为“候选解释生成—双反馈验证—融合筛选/重排—并行执行”的统一框架。

---

## 3. 实验设计

- **数据集 / 场景**：
  - 摘要明确指出在 **ASQA**（Ambiguous Question Answering）上开展实验，这是歧义问答与长形式答案生成的常用基准。
  - 材料未说明是否还使用了 ASQA 之外的额外数据集（元数据显示共有 12 个表格与 4 张图，提示实验与消融数量较多，但具体内容不可见）。
- **评价指标**：使用 **grounding-aware F1（接地感知 F1）**，即同时考虑答案正确性与答案是否基于检索证据的 F1 变体。
- **对比方法**：与 **最强的 DtV 类基线**（strongest baselines）进行比较；材料未列出各基线的具体名称与实现细节。
- **模型骨干**：在**多个 LLM backbone（多个大模型骨干）** 上验证方法的有效性，体现跨模型的稳健性；具体骨干型号未在给定材料中列出。

---

## 4. 资源与算力

- 给定材料（元数据、摘要、TLDR）中**未提及** GPU 型号、数量、训练/推理时长、token 消耗或成本预算等信息。
- 因此无法评估其计算开销的绝对值；仅能从方法设计上推断其**相对效率优势**（早期融合减少后处理剪枝/验证开销，且支持并行），但**缺乏量化对比数据**支撑该推断。

---

## 5. 实验数量与充分性

- **实验规模（可见线索）**：
  - 元数据显示论文包含 **12 个表格、4 张图**，表明实验体量较为可观，通常对应主结果、多骨干对比、消融实验、效率分析等。
  - 明确可见的实验维度至少包括：**ASQA 基准**、**多个 LLM 骨干**、**与强基线的对比**、**grounding-aware F1 指标**。
- **充分性与公平性评估（基于有限信息）**：
  - **优点**：跨多个 LLM 骨干报告结果，有助于说明方法的通用性而非依赖特定模型；使用“接地感知”指标，兼顾正确性与证据保真度，评价维度较为贴合 RAG 实际需求。
  - **不确定之处**：由于看不到表格细节，无法核实：①基线是否为同等条件复现；②是否做了统计显著性检验与方差/多次运行报告；③是否包含人工评价；④消融是否覆盖每个反馈组件的独立贡献；⑤是否报告推理延迟与成本以支撑“并行/高效”主张。
  - 综合来看，**在可见层面实验设计方向合理**，但**客观性与公平性无法从给定材料充分验证**。

---

## 6. 主要结论与发现

- **性能提升**：在 ASQA 上，相对最强基线，**grounding-aware F1 平均提升约 23%**，且该提升在**多个 LLM 骨干下均成立**。
- **机制层面的结论**：
  - 早期融合检索相关性与生成可回答性反馈，可**有效抑制语料不可回答的无依据查询**。
  - 统一的多样化—验证流程能**减少级联错误**。
  - 方法**支持并行处理**，缓解传统 DtV 串行管线的效率瓶颈。
- **总体主张**：为 RAG 管线的检索与生成保真度提供了一种**统一的、验证式质量保障思路**，把“事后验证”转为“过程内验证”。

---

## 7. 优点与亮点

- **范式层面的创新**：将 DtV 的“先多样后验证”重构为“多样化与验证统一”，属于对既有 RAG 管线结构的实质性改动，而非局部调参。
- **双信号融合设计合理**：同时利用**检索器相关性**与**生成器可回答性**两类互补信号，前者保证 grounded，后者保证 answerable，直击“无依据查询”这一关键失效模式。
- **工程可行性**：明确强调**并行化**与**去除后处理剪枝/验证**，对实际部署的延迟与成本具有直接意义。
- **跨模型稳健性**：在多个 LLM 骨干上验证，结论不易被解读为某一模型的偶然收益。
- **评价指标贴合任务**：采用 grounding-aware F1，而非仅看答案字符串匹配，更契合 RAG 场景对“证据支撑”的要求。

---

## 8. 不足与局限

- **数据集覆盖有限（可见信息）**：明确提及的评测仅为 ASQA，其任务形态（歧义事实型问答、长答案）较特定；是否适用于开放域多跳问答、对话式检索、多语言、专业领域等场景，材料未提供证据。
- **基线信息不透明**：仅称对比“最强基线”，未在可见材料中列出基线清单与复现设置，削弱了结论的可复核性。
- **效率主张缺乏量化**：论文主张“支持并行、降低后处理成本”，但给定材料中无延迟、吞吐、token 或成本数据支撑，属于**定性优势**。
- **反馈依赖 LLM 判断**：方法依赖检索器与生成器反馈信号，若反馈本身存在噪声或偏差，可能引入新的错误来源；对反馈质量的敏感性分析在可见材料中未见。
- **算力与可复现性**：未报告算力配置与实现细节，影响可复现性评估。
- **潜在偏差风险**：ASQA 类基准的答案与证据分布可能带有数据集构建偏差；grounding-aware F1 的“接地”判定方式若依赖模型自动判断，可能引入评估侧偏差（材料未说明判定方式）。
- **应用限制**：方法面向“可枚举多种解释”的歧义查询；对解释空间极大或需要与用户交互澄清的场景，其“生成候选再验证”的开销可能仍不低。

---

（完）
