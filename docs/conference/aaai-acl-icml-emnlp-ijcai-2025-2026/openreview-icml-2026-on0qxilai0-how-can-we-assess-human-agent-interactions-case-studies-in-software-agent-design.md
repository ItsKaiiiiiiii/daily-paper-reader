---
title: How can we assess human-agent interactions? Case studies in software agent design
title_zh: 如何评估人机交互？软件智能体设计中的案例研究
authors: "Valerie Chen, Rohit Malhotra, Xingyao Wang, Juan Michelini, Xuhui Zhou, Aditya Bharat Soni, Hoang H. Tran, Calvin Smith, Ameet Talwalkar, Graham Neubig"
date: 2026-04-30
pdf: "https://openreview.net/pdf/172c8627df8845e33e6950b11e3676ecf76a350d.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 以用户满意度为核心的智能体设计人本评测框架
tldr: 现有智能体基准多假设完全自动化，忽视了真实场景中人与智能体协作的特性，难以评估智能体设计的实际质量。作者提出PULSE框架，通过收集用户反馈训练满意度预测模型，再结合人工评分与模型伪标签完成高效评估。并在软件工程领域基于开源智能体OpenHands搭建大规模平台开展实际部署验证。该工作为以人为中心的智能体设计与质量评估提供了可扩展的评测路径。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有智能体基准多假设完全自动化，忽视真实场景中的人机协作，难以评估智能体设计质量。
method: 提出PULSE框架，收集用户反馈训练满意度预测模型，并结合人工满意度评分与模型生成伪标签计算评估结果。
result: 在软件工程领域基于OpenHands搭建大规模平台完成部署，验证了该框架在评估人机交互质量上的有效性。
conclusion: 为以人为中心的智能体设计与质量评估提供了可扩展的方法与实证基础。
---

## Abstract
While benchmarks measure the accuracy of LLM-powered agents, they mostly assume full automation, failing to represent the collaborative nature of real-world use cases. In this paper, we make two major steps towards the rigorous assessment of human-agent interactions. First, we propose PULSE, a framework for more efficient human-centric evaluation of agent designs, which comprises collecting user feedback, training an ML model to predict user satisfaction, and computing results by combining human satisfaction ratings with model-generated pseudo-labels. Second, we deploy PULSE n software engineering---one of the highest-impact, real-world domains for LLM agents---via a large-scale web platform built around the open-source agent OpenHands. Across 15k users, we evaluate how three agent design decisions impact developer satisfaction rates. We also show how PULSE  can lead to more robust conclusions about agent design, reducing confidence intervals by 40% compared to a standard A/B test. Finally, we find substantial discrepancies between in-the-wild results with benchmark performance (e.g., the anti-correlation between claude-sonnet-4 and gpt-5, underscoring the limitations of benchmark-driven evaluation. Our framework PULSE provides guidance for future evaluations, and our findings identify opportunities for better software agent designs.

---

## 论文详细总结（自动生成）

# 论文结构化总结

> **说明**：本次 PDF 提取返回的是 OpenReview 的浏览器验证（CAPTCHA）页面，**未获取到正文内容**。以下总结基于可获得的元数据与摘要（Abstract / TLDR）以及作者、发表信息等元数据撰写；凡正文中可能包含但当前不可见的细节（如公式、数据集构成、算力配置、消融实验数量等），均明确标注为“所提供材料未说明”，不做推测性补充。

---

## 1. 核心问题与研究背景

- **背景**：当前 LLM 智能体（agent）的评测主要依赖基准测试（benchmark），而这类基准普遍假设**完全自动化**（full automation），即由智能体独立完成任务，再以任务成功率或准确率打分。
- **核心问题**：真实使用场景本质上是**人机协作**的：用户会给出指令、纠偏、验收，并在与智能体互动过程中形成体验判断。完全自动化的基准无法刻画这种协作特性，因此**难以评估智能体设计（agent design）在真实场景中的质量**。
- **整体含义**：论文希望把智能体评测从“任务准确率导向”转向“**以人为中心（human-centric）的满意度导向**”，并回答两个问题：(i) 如何以可扩展、可负担的方式度量真实用户满意度；(ii) 真实部署中的人机交互结论是否与基准结论一致。
- **研究定位**：这是“评测方法学”层面的工作，兼具方法框架与大规模实证部署（in-the-wild deployment）两部分贡献。

---

## 2. 方法论：PULSE 框架

### 核心思想
用**少量真实人工满意度评分 + 大量模型生成的伪标签**，以半监督/预测式推断的方式估计不同智能体设计下的用户满意度，从而在保持估计可靠性的同时显著降低评测成本、缩小置信区间。

### 关键流程（据摘要归纳为三步）
1. **收集用户反馈**：在与真实用户交互的过程中采集反馈信号（如满意度评分）以及相应的交互记录或上下文特征。
2. **训练满意度预测模型**：以收集到的用户反馈为监督信号，训练一个机器学习模型，从交互特征预测用户满意度（即“模型化的人类评判者”）。
3. **组合估计与结果计算**：将**人工满意度评分**与**模型生成的伪标签**结合，计算各智能体设计配置下的满意度估计值及其统计不确定性。

### 相对标准 A/B 测试的优势机制
- 标准 A/B 测试只用真实用户评分，样本效率低、方差大、置信区间宽。
- PULSE 通过预测模型把有限的标注扩展到更大规模的交互样本上（伪标签），等价于**增大了有效样本量**，从而在相同用户规模下得到更窄的置信区间（摘要报告**置信区间缩小约 40%**），并使结论更稳健。

### 所提供材料未说明的部分
- 满意度预测模型的具体形式（特征工程、模型族、训练目标/损失函数）、伪标签生成与偏差校正的具体公式、置信区间的计算方式（是否采用预测驱动推断/交叉拟合等），均需查正文。

---

## 3. 实验设计

- **应用领域**：软件工程（Software Engineering），作者称其为 LLM 智能体影响最大、最贴近真实应用的方向之一。
- **实验平台**：围绕开源智能体 **OpenHands** 搭建的大规模 Web 平台，进行**真实用户在线部署**（in-the-wild）。
- **用户规模**：约 **15k 用户**。
- **被考察的变量**：**三项智能体设计决策**（three agent design decisions）对开发者满意度的影响（摘要未列出三项决策的具体内容，例如可能涉及模型选择、交互/确认机制、工具或提示配置等，但正文才有确切说明）。
- **对照与比较**：
  - 与**标准 A/B 测试**的统计效率对比（以置信区间宽度衡量，PULSE 缩小约 40%）。
  - 与**基准测试表现**的对比：比较“真实部署结果”与“benchmark 排名或分数”之间的一致性。
- **数据集或 Benchmark**：所提供材料未说明具体使用了哪些软件工程 benchmark 作为对照基准（推测涉及常见的 SWE 类基准，但摘要未点名），无法确认。

---

## 4. 资源与算力

- **所提供材料未提及任何算力信息**：没有 GPU 型号、数量、训练时长、推理成本或平台运行开销的说明。
- 需要说明的是：论文主体是**用户研究 + 在线平台部署 + 满意度预测模型训练**，其资源消耗可能以“平台运行与用户招募”为主，而非大规模模型训练；但这一点需要正文确认。
- 如果评审关注可复现性，**建议在正文中明确标注**：满意度预测模型的训练成本、平台部署时长与并发规模、参与用户的地域或背景构成等。

---

## 5. 实验数量与充分性

- **已知的实验规模**：
  - 1 个大规模真实部署（SE 领域，OpenHands 平台，约 15k 用户）。
  - 3 项智能体设计决策的效应评估。
  - 至少 1 组与标准 A/B 测试的统计效率对比。
  - 至少 1 组“真实部署结果与 benchmark 表现”的一致性分析（含 claude-sonnet-4 与 gpt-5 的反相关观察）。
- **充分性评估（基于可见信息）**：
  - **优点**：15k 用户量级的真实部署在人机交互评测类工作中属于较有分量的实证规模，外部效度明显优于纯人工小样本用户研究。
  - **待确认之处**：所提供材料未说明是否有消融实验（如伪标签比例、预测模型精度对最终估计的影响）、是否有多领域或多平台复制、是否报告了用户分层（新手 vs 专家）分析。**实验数量是否充分无法仅凭摘要判定**。
  - **客观性/公平性**：平台用户属于**自选择样本**（愿意试用 OpenHands Web 平台的开发者），可能不代表全体开发者；满意度为主观自报指标，存在测量偏差风险。作者通过与 A/B 测试对比、与 benchmark 交叉验证，一定程度上提升了结论的可信度，但**公平性论证的细节仍需正文支撑**。

---

## 6. 主要结论与发现

1. **PULSE 可行且高效**：在真实 SE 场景中成功落地，能够在 15k 用户规模上评估智能体设计决策对开发者满意度的影响。
2. **统计效率显著提升**：相比标准 A/B 测试，PULSE 将置信区间缩小约 **40%**，使关于智能体设计的结论更稳健。
3. **基准与现实脱节**：真实部署中的满意度结果与 benchmark 表现存在**实质性差异**；作者特别指出 **claude-sonnet-4 与 gpt-5 之间出现反相关（anti-correlation）**——即在基准上表现更好的模型，在真实用户满意度上未必更好，这直接质疑了“以 benchmark 驱动智能体选型与设计”的做法。
4. **设计启示**：三类设计决策对满意度有可测量的影响，为后续软件智能体设计提供改进方向。
5. **方法论启示**：以人为中心的评测应作为基准评测的补充甚至替代，论文为未来人机交互评测提供了可操作指南。

---

## 7. 优点

- **问题定位准确**：指出现有智能体 benchmark 的“全自动化假设”与真实协作使用之间的根本错配，切中评测体系的结构性缺陷。
- **方法学创新**：把“用户研究”与“机器学习代理评判者”结合，用伪标签放大有限的标注，兼顾成本与统计功效，使大规模、持续性的满意度评测成为可能。
- **真实部署（in-the-wild）**：并非实验室小样本用户研究，而是在公开平台上以 15k 用户规模进行在线实证，生态效度高。
- **统计严谨性意识**：明确提出以置信区间宽度衡量评测效率，并与标准 A/B 测试做定量对比（40% 缩减），使“更高效”的说法可以检验。
- **具有警示意义的负面发现**：揭示 benchmark 与真实满意度之间的反相关，对社区具有直接的实践影响（提醒不要仅凭榜单选模型或设计智能体）。
- **可复用基础设施**：基于开源 OpenHands 搭建平台，便于他人复现与扩展。

---

## 8. 不足与局限

- **领域覆盖有限**：仅覆盖软件工程单一领域，结论向其他领域（如医疗、法律、教育等协作型任务）的外推需谨慎；所提供材料未见多领域验证。
- **样本自选择偏差**：平台用户为主动试用 OpenHands 的开发者，可能存在技术背景、动机与容忍度的系统性偏差，影响满意度分布的代表性。
- **指标主观性**：满意度是主观自报量，受期望、使用情境与问卷设计影响；与客观任务完成质量（是否真正修好 bug、代码是否可用）之间的关系需要额外论证。
- **伪标签带来的偏差风险**：用预测模型生成的伪标签替代人工评分，若模型在分布外或少数群体上系统性失准，可能引入偏差，并使置信区间被**低估**（过度自信）；是否做了偏差校正、校准或敏感性分析，需正文确认。
- **“置信区间缩小 40%”的解释需谨慎**：区间更窄并不自动等于结论更正确，需确认其覆盖率（coverage）是否被验证，否则可能只是方差被压缩而非估计更准确。
- **缺少算力与成本报告**（据所提供材料）：平台部署、用户激励、模型训练的成本信息缺失，影响对“可扩展性”主张的独立评估。
- **三项设计决策的选择依据与覆盖度**：仅考察三项设计决策，可能遗漏交互协议、记忆、工具集、失败恢复策略等更关键的设计维度；其选取是否具有代表性需正文说明。
- **元信息层面的提示**：本次提取未能获取正文，以上“不足”部分若干条目属于**基于摘要的合理质疑**，具体是否已被作者在正文中讨论或缓解，需要查阅全文后核实。

---

（完）
