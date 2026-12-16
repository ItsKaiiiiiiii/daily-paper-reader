---
title: "STABLEVAL: Disagreement-Aware and Stable Evaluation of AI Systems"
title_zh: STABLEVAL：分歧感知且稳定的AI系统评测
authors: "Akash Bonagiri, Gerard Janno Anderias, Saee Patil, Angelina Lai, Devang Borkar, Gezheng Kang, Ishant Gandhi, Setareh Rafatirad, Houman Homayoun"
date: 2026-04-30
pdf: "https://openreview.net/pdf/aa7b6e2c81bfc44cb0e6322c0ebc32ff5fd895d0.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 分歧感知的评测框架，输出校准后的智能体级质量分数
tldr: 人工评测仍是评估现代AI系统的主要标准，但标注者分歧、偏差与波动使多数投票聚合下的系统排名极不稳定。本文提出STABLEVAL，一个分歧感知的评测框架，通过建模条目潜在正确性与标注者特有的混淆模式，给出后验期望条目得分与校准后的智能体级分数。与Dawid-Skene等标签去噪方法不同，该方法显式面向稳定且带不确定性的系统评测，并形式化了排名稳定性指标。实验表明其能在标注噪声下产出更可靠的系统比较，为LLM输出质量评估提供更稳健的度量。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 人工评测中的标注者分歧与波动使多数投票聚合下的系统排名不稳定，且丢弃了标注者可靠性信息。
method: 提出STABLEVAL框架，建模条目潜在正确性与标注者混淆模式，输出后验期望条目得分与校准后的智能体级分数。
result: 该框架形式化了排名稳定性指标，并在标注噪声下给出更稳定、带不确定性刻画的系统比较。
conclusion: 为AI系统与智能体输出的质量评估提供了分歧感知、可量化的评测范式。
---

## Abstract
Human evaluation remains the primary standard for assessing modern AI systems, yet annotator disagreement, bias, and variability make system rankings fragile under standard majority vote aggregation. Majority vote discards annotator reliability and item-level ambiguity, often yielding unstable comparisons across annotator subsets. We introduce STABLEVAL, a disagreement-aware evaluation framework that models latent item correctness and annotator-specific confusion patterns to produce posterior expected item credit and calibrated agent-level scores. Unlike label-denoising approaches such as Dawid--Skene, STABLEVAL is explicitly designed for stable and uncertainty-aware system evaluation rather than hard label recovery. We formalize ranking stability as a first-class evaluation objective and analyze how aggregation methods preserve or distort underlying annotator behavior. Across controlled synthetic experiments and multiple real-world human-annotated benchmarks, majority vote exhibits increasing score error and ranking instability under annotator heterogeneity and adversarial noise, while STABLEVAL yields more stable and statistically grounded system rankings. These results demonstrate that modeling disagreement is essential for robust and reproducible AI evaluation.

---

## 论文详细总结（自动生成）

# STABLEVAL：分歧感知且稳定的 AI 系统评测 —— 论文结构化总结

> **说明**：本次提供的 PDF 提取文本实际为 OpenReview 的浏览器验证（CAPTCHA）页面，未包含论文正文。以下总结主要依据论文的标题、摘要（Abstract）、TL;DR 与元数据（ICML-2026 Accepted）撰写；凡正文才有的细节（具体数据集名称、算力、实验组数等）均标注为"提取文本未提供"，必要时给出基于摘要的合理推断并明确标明。

---

## 1. 核心问题与整体含义（研究动机与背景）

- **背景**：人工评测（human evaluation）仍是评估现代 AI 系统（尤其是 LLM 输出质量）的主要标准，通常由多名标注者对模型输出打分或判断对错，再用多数投票（majority vote）聚合为系统级分数。
- **核心痛点**：
  - **标注者分歧与异质性**：不同标注者的可靠性、严格程度、混淆模式差异很大，多数投票把这些信息全部丢弃。
  - **条目级歧义**：部分评测条目本身答案模糊、存在多种合理理解，硬性投票会人为制造"确定性"。
  - **排名不稳定（ranking fragility）**：在标注者子集变化、噪声或对抗性噪声下，系统排名容易翻转，导致评测结果不可复现。
  - 标注者偏差与波动使多数投票聚合下的系统比较"脆弱"，而现有标签去噪方法（如 Dawid–Skene）目标在于恢复硬标签（hard label recovery），并非面向"稳定的系统级评测"。
- **整体含义**：论文主张**把"分歧"本身作为一等公民来建模**，将评测目标从"得到每条目的真实标签"转变为"得到稳定、带不确定性刻画的系统排名"，为 AI 系统与智能体（agent）输出质量评估提供更稳健、可量化、可复现的评测范式。

---

## 2. 方法论：STABLEVAL 框架

### 2.1 核心思想

- 构建一个**生成式/概率式标注模型**：同时建模
  1. **条目的潜在正确性**（latent item correctness，即每个条目上"正确答案"是什么，含条目级歧义）；
  2. **标注者特有的混淆模式**（annotator-specific confusion patterns，即每个标注者的可靠性与错误结构）。
- 基于后验分布，输出两类量：
  - **后验期望条目得分（posterior expected item credit）**：不强制二值化硬标签，而是给出期望得分（软性 credit）；
  - **校准后的智能体/系统级分数（calibrated agent-level scores）**：附带不确定性刻画（后验分布/置信区间意义上的校准）。
- 与 Dawid–Skene 等标签去噪方法的关键区别：**目标函数不同**——STABLEVAL 优化的是"稳定且不确定性感知的系统评测"，而不是"尽可能准确地恢复每条目的真标签"。

### 2.2 关键技术要点（依摘要可确认的部分）

- **概率建模**：条目潜在正确性 + 标注者混淆矩阵的联合建模，形成层级式（item × annotator）后验推断框架。
- **后验聚合**：用后验期望替代多数投票的硬计数，得到条目级 credit，再聚合为系统级分数。
- **排名稳定性形式化**：将"ranking stability"定义为首要评测目标（first-class objective），并提出相应的**排名稳定性指标**。
- **聚合方法的行为分析**：论文分析了不同聚合方式（多数投票 vs. STABLEVAL 式后验聚合）如何**保留或扭曲**底层标注者行为（preserve or distort underlying annotator behavior）。

### 2.3 算法流程（文字描述）

1. 输入：多标注者对多条目的判定矩阵（标注者 × 条目）。
2. 推断：估计每个条目的潜在正确性分布与每个标注者的混淆模式（可靠性/偏差参数）。
3. 输出：对每个条目计算后验期望 credit（保留歧义信息，不做硬判决）。
4. 聚合：将条目级 credit 汇总为系统/智能体级分数，并给出校准后的不确定性。
5. 评估：用形式化的排名稳定性指标衡量不同聚合方法在标注者子集扰动、标注噪声下的排名保持能力。

> 注：摘要未给出具体参数化形式（如混淆矩阵维度、先验设定、推断算法是 EM / 变分推断 / MCMC 等）、损失函数或伪代码，故此处不作臆测。

---

## 3. 实验设计

- **场景与数据（摘要级信息）**：
  - **受控合成实验（controlled synthetic experiments）**：可控地调节标注者异质性（heterogeneity）与对抗性噪声（adversarial noise）强度，用于检验方法的机制性行为。
  - **多个真实世界人工标注基准（multiple real-world human-annotated benchmarks）**：用于验证在真实标注分歧下的系统比较表现。
  - 具体数据集/benchmark 名称、规模、条目数、标注者数量：**提取文本未提供**。
- **对比方法**：
  - **多数投票（majority vote）**——核心基线，论文的主对照；
  - **Dawid–Skene 类标签去噪方法**——作为"目标不匹配"的对照被明确讨论；
  - 其他聚合方式（摘要提到"analyze how aggregation methods preserve or distort..."，暗示对比了多种聚合策略，具体清单**未提供**）。
- **评价指标**：
  - 系统分数误差（score error）；
  - **排名稳定性指标**（本文形式化提出）；
  - 在标注者子集/噪声扰动下的排名一致性。

---

## 4. 资源与算力

- **提取文本未提供**任何算力信息：无 GPU 型号、数量、训练/推理时长、参数量等描述。
- 从摘要看，该方法属于**统计推断/评测方法论**（非大规模深度学习训练），主要计算开销应为对标注矩阵的后验推断与多次重采样/扰动实验；但**这是基于方法性质的推断，而非文中明示**。
- 建议：若需引用算力细节，需查阅论文正文的实验设置或附录。

---

## 5. 实验数量与充分性

- **可确认的规模**：至少包含两大类实验——① 受控合成实验（多组噪声/异质性设定，通常为参数扫描）；② 多个真实基准上的验证。具体组数、消融实验清单**提取文本未提供**。
- **是否充分**：
  - **较为充分之处**：合成 + 真实双轨设计，既有机制性可控验证，又有真实数据支撑；核心对照（majority vote、Dawid–Skene）直接命中动机中的痛点；并引入形式化稳定性指标，使"稳定性"可量化而非仅定性描述。
  - **需谨慎之处（在缺少正文情况下）**：
    - 合成实验的结论可能依赖所设定的混淆模式族与噪声模型，外推性需真实基准佐证；
    - 排名稳定性指标的构造方式与敏感性分析是否充分（如不同子集采样次数、方差估计）需正文确认；
    - 是否报告了标注者数量/条目数量变化下的敏感性分析，未知。
- **公平性**：从摘要看，对比设置以同数据、同聚合目标下比较为原则，且明确区分"标签去噪"与"系统评测"两种目标，避免了目标错配的不公平比较；但具体实现细节（是否对基线做了调参）无法验证。

---

## 6. 主要结论与发现

- 在标注者异质性与对抗性噪声增强时，**多数投票的系统分数误差持续增大，排名不稳定性显著上升**（"increasing score error and ranking instability"）。
- **STABLEVAL 产出更稳定、更具统计依据（statistically grounded）的系统排名**，并能为系统比较提供不确定性刻画。
- 多数投票不仅"精度不足"，更系统性地**丢弃了标注者可靠性信息与条目级歧义**，这在高分歧场景下会扭曲系统比较结论。
- 总体结论：**对分歧建模是稳健、可复现 AI 评测的必要条件**（"modeling disagreement is essential for robust and reproducible AI evaluation"）。

---

## 7. 优点

- **问题定位精准且重要**：直指当前 LLM/智能体评测中"排名脆弱、难以复现"的实践痛点，具有较强的方法论价值与工程指导意义。
- **目标函数重新定义**：明确将"系统级稳定评测"与"标签去噪"区分开，纠正了把 Dawid–Skene 类方法直接套用于评测场景的目标错配问题。
- **保留不确定性**：输出后验期望得分与校准后的系统级分数，而非硬标签，更符合评测中"存在合理分歧"的现实。
- **评价体系贡献**：将**排名稳定性形式化为可量化的评测目标**并提出指标，为后续评测方法比较提供了公共度量。
- **分析性视角**：不只提出方法，还分析聚合方法如何"保留或扭曲"标注者行为，具有可解释性。
- **实验设计兼顾可控与真实**：合成实验定位机制、真实基准验证有效性，形成较完整的证据链。

---

## 8. 不足与局限

- **信息层面的限制（本次分析）**：提取文本仅为 CAPTCHA 页面，正文缺失，因此数据集细节、算力、消融实验、参数敏感性等无法核实，上述部分判断为基于摘要的推断。
- **方法层面（潜在局限，需正文确认）**：
  - 依赖标注者混淆模式的参数化假设（如标注者间条件独立、混淆矩阵结构假设），当标注者存在相关性、系统性共谋偏差或条目难度与标注者可靠性耦合时，模型可能失配。
  - 后验推断的计算成本与可扩展性：当标注者数量、条目数量大幅增长时，推断复杂度和收敛性需评估。
  - 条目级 credit 为连续期望值，与下游"通过/不通过"式硬阈值使用场景的衔接需额外说明。
- **应用限制**：
  - 面向**人工标注评测**流程，需要同一批条目上存在多名标注者；对单标注者或纯自动评测场景（如 LLM-as-judge 无重复采样）适用性有限。
  - 系统排名稳定 ≠ 评测效度（validity）：若标注者群体本身存在系统性偏差（如文化/领域偏差），建模分歧无法消除该偏差。
- **实验覆盖风险**：
  - 真实基准数量与领域覆盖是否足够多样（多任务、多语言、多模态）未知；
  - 对抗性噪声的实验可能偏理想化，与真实标注噪声分布存在差距；
  - 排名稳定性指标本身的选择是否会影响结论（指标敏感性）需进一步检验。
- **结论表述**：摘要中的"更稳定、更具统计依据"为方法主张，其效应量与显著性需以正文定量结果为准。

---

（完）
