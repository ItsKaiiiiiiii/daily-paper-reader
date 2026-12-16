---
title: Failure Localization in Multi-Agent Code Generation via Knowledge-Guided and Transferable Reasoning
title_zh: 面向多智能体代码生成的知识引导与可迁移推理失败定位
authors: "Mingyang Geng, Shanzhi Gu, Zhipeng Liu, Chuanfu Xu, Zhaoyang Qu, Haotian Wang"
date: 2026-03-17
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/36993/40955"
tags: ["query:quality-eng"]
score: 5.0
evidence: 多智能体代码生成的失败定位与质量诊断
tldr: 针对多智能体大模型代码生成中失败定位受智能体间依赖与解路径多样性干扰、现有提示方法对语义合法但非规范策略脆弱的问题，本文提出自监督框架FLKR，融合行为编码、知识-策略对齐与一致性评分，实现解路径无关的失败定位，并构建COFL评测基准。实验显示该方法对多种实现策略更稳健、定位更准确，为多智能体代码生成的质量诊断提供支撑。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 多智能体大模型协同生成代码时，智能体间依赖与解路径多样性使失败定位困难，现有方法对语义合法但非规范的实现策略脆弱。
method: 提出自监督框架FLKR，结合行为编码、知识-策略对齐与一致性评分实现解路径无关的失败定位，并构建COFL基准。
result: 在自建基准上的实验表明，该方法在多种合法但非规范策略下仍能保持稳健并准确定位失败环节。
conclusion: 该工作为多智能体代码生成的质量诊断与可靠性保障提供了可迁移的定位手段和评测基准。
---

## Abstract
Recent advances in multi-agent Large Language Model-based code generation enable collaborative software development through role-specialized agents. However, failure localization of code generation remains challenging due to inter-agent dependencies and solution-path multiplicity. Consequently, existing prompting-based localization methods exhibit vulnerability towards semantically valid but non-canonical strategies. To address this, we propose FLKR (Failure Localization via Knowledge-guided Reasoning), an self-supervised framework that combines behavior encoding, knowledge-strategy alignment, and consistency scoring for solution-path invariant localization. To evaluate, we also introduce COFL (Code Oriented Failure Localization), the first expert-annotated benchmark for fine-grained failure localization. Experiments show FLKR outperforms state-of-the-art prompting-based baselines by up to 14 points in Fault Localization Accuracy and 45 points in Top-1 accuracy, with strong performance in divergent, real-world, and refinement-critical cases. Such results demonstrate that our proposed FLKR generalizes well to real-world software development scenarios and opens up a new direction for failure-aware refinement recommendation by providing precise and interpretable responsibility signals.

---

## 论文详细总结（自动生成）

# 论文总结：面向多智能体代码生成的知识引导与可迁移推理失败定位（FLKR）

> **说明**：本次抓取到的 PDF 正文被站点反爬虫验证页（Proof-of-Work 页面）拦截，仅获得论文的标题、作者、摘要与元数据。因此，下文第 2–5 部分中的方法细节、数据规模与算力信息大多无法从原文核实，凡属推断均已明确标注。

---

## 1. 核心问题与整体含义

- **背景**：基于大语言模型（LLM）的多智能体代码生成已成为协作式软件开发的重要范式——不同智能体扮演角色专业化（role-specialized）的分工角色（如需求分析、编码、测试、审查），共同完成代码产出。
- **核心问题**：在此类系统中，一旦最终生成结果失败，**定位"究竟是哪一环/哪个智能体出错"** 极其困难，主要来自两类干扰：
  - **智能体间依赖（inter-agent dependencies）**：上下游智能体的输出相互耦合，错误会沿链条传播，责任归属模糊；
  - **解路径多样性（solution-path multiplicity）**：同一功能可由多种合法实现路径达成，导致"错误"与"风格差异"难以区分。
- **现有方法的脆弱性**：已有基于提示（prompting-based）的失败定位方法，对**语义合法但非规范（semantically valid but non-canonical）的实现策略**敏感，即当智能体采用"能跑但不常规"的写法时，方法容易误判。
- **整体含义**：论文主张把失败定位从"依赖提示的启发式判断"转向**自监督、解路径无关（solution-path invariant）** 的推理框架，并首次提供专家标注的细粒度评测基准，为"失败感知的自动修复推荐"提供精确、可解释的责任信号。这属于**质量工程 / 软件可靠性诊断**方向的工作。

---

## 2. 方法论

- **总体框架**：提出 **FLKR（Failure Localization via Knowledge-guided Reasoning，知识引导推理失败定位）**，是一个**自监督（self-supervised）** 框架，目标是实现**解路径无关的失败定位**——无论智能体采用何种合法实现策略，定位结果应保持一致。
- **三大核心组件**（依据摘要）：
  1. **行为编码（behavior encoding）**：将智能体在生成过程中的行为/执行表现编码为可比较的表征，作为定位依据；
  2. **知识–策略对齐（knowledge-strategy alignment）**：将"应当如何做"的知识与"实际采用了什么策略"进行对齐，从而识别语义合法但偏离规范的策略，而不是简单判为错误；
  3. **一致性评分（consistency scoring）**：通过一致性度量给出责任归属信号，用于最终判定失败环节。
- **关键性质**：
  - **自监督**：不依赖人工标注的失败标签来训练定位能力（标注数据仅用于评测基准构建），降低监督成本、提升可迁移性；
  - **解路径无关**：显式对抗"多解路径"带来的定位漂移，是该工作区别于 prompting 基线的最核心设计；
  - **可解释输出**：输出细粒度的责任信号，可直接服务于后续的修复/精化（refinement）推荐。
- **信息缺口**：摘要未给出三组件的具体数学定义、损失函数、评分公式、算法伪代码与超参数设置，需查阅原文正文（本快照不可得）。

---

## 3. 实验设计

- **评测基准（本文自建）**：**COFL（Code Oriented Failure Localization）**，论文称其为**首个面向细粒度失败定位的专家标注（expert-annotated）基准**。
- **测试场景 / 数据构成**：摘要点明重点考察三类情形：
  - **divergent cases**（实现路径分歧情形）；
  - **real-world cases**（真实软件开发场景）；
  - **refinement-critical cases**（对后续修复至关重要的关键失败环节）。
- **对比方法**：与**当前最优的基于提示的定位基线（state-of-the-art prompting-based baselines）** 对比。
- **评价指标**：
  - **Fault Localization Accuracy（故障定位准确率）**；
  - **Top-1 accuracy（首选定位命中率）**。
- **信息缺口**：COFL 的样本量、标注粒度（智能体级 / 轮次级 / 行级）、数据来源项目、基线方法的名称与数量、LLM 底座型号等均未在摘要中说明。

---

## 4. 资源与算力

- **未明确说明**。所获摘要与元数据中**没有** GPU 型号、数量、训练/推理时长、参数量或 API 调用预算等任何算力信息。
- 由于 FLKR 被描述为自监督框架且基线为 prompting 方法，推测其主要开销来自 LLM 推理而非大规模训练，但**此点无法从现有文本证实**，应以原文"实验设置"章节为准。

---

## 5. 实验数量与充分性

- **可确认的实验组数（据摘要推断）**：至少包含
  - 主实验：在 COFL 上与多个 prompting 基线对比（两项指标）；
  - 分场景实验：divergent / real-world / refinement-critical 三类情形的细分表现。
- **无法确认的部分**：消融实验（三大组件各自贡献）、与不同 LLM 底座的兼容性实验、跨项目/跨语言泛化实验、标注一致性（inter-annotator agreement）验证、误差分析等是否开展，摘要未提及。
- **客观性与公平性的初步判断**：
  - 积极面：使用**专家标注**基准、报告 Top-1 这类严格指标、强调"语义合法但非规范策略"这一公认难点场景，评测设计有针对性；
  - 需警惕点：COFL 由**作者自建**，若基线方法在其上未经同等调优（例如提示模板未针对新基准优化），可能存在对基线不利的比较偏差；且自建基准上"首个"的定位也意味着缺少第三方交叉验证。
- **结论**：现有信息不足以判定实验是否充分，**建议以正文的消融与鲁棒性实验为准**。

---

## 6. 主要结论与发现

- FLKR 在 **Fault Localization Accuracy 上最高领先 SOTA prompting 基线 14 个百分点**，在 **Top-1 accuracy 上最高领先 45 个百分点**——Top-1 的巨大差距说明基线在"直接给出正确首要定位"上非常不稳定，而 FLKR 显著改善了这一能力。
- 在**分歧（divergent）、真实场景（real-world）、精化关键（refinement-critical）** 三类困难情形下均表现稳健。
- 结论性主张：FLKR **对真实软件开发场景具有良好泛化性**，并为"失败感知的修复推荐（failure-aware refinement recommendation）"开辟新方向，提供**精确且可解释的责任信号**。

---

## 7. 优点（亮点）

- **问题选择精准**：抓住多智能体代码生成中"依赖耦合 + 解路径多样"这一对定位的真正障碍，而非泛泛讨论代码正确性。
- **解路径无关（solution-path invariant）的设计取向**：把"语义合法但非规范"从噪声提升为一等公民，切中 prompting 方法的结构性弱点，这是性能大幅提升的合理解释。
- **自监督**：不依赖失败标注即可定位，工程落地成本低、跨项目可迁移性强。
- **贡献闭环完整**：同时提供**方法（FLKR）+ 基准（COFL）+ 下游应用指向（修复推荐）**，对该细分方向有基础设施层面的推动作用。
- **可解释性与可用性**：输出细粒度责任信号，可直接接入自动修复/精化流水线，具备实际系统价值。
- **指标选择严格**：采用 Top-1 accuracy 而非宽松的 Top-k，更能反映真实诊断可用性。

---

## 8. 不足与局限

- **信息层面（本次可核查性）**：PDF 正文未能获取，方法的公式细节、数据集规模、算力与消融结果均无法核验，上述总结的完整性受限。
- **基准自建带来的偏差风险**：COFL 为作者首建，缺乏独立第三方复现与交叉验证；"首个基准"往往伴随标注体系尚未被社区共识化的问题。
- **基线比较的公平性存疑**：prompting 基线的性能对提示模板、底座模型、采样策略高度敏感，若未充分调优，14/45 个百分点的领先幅度可能被高估；反之 Top-1 差距达 45 点也提示基线可能存在配置不足。
- **场景覆盖未知**：摘要仅点出三类情形，未说明是否覆盖多语言、多项目规模、多智能体拓扑结构（串行/并行/辩论式）以及不同底座 LLM 的迁移实验。
- **自监督的可解释边界**：自监督信号本身缺乏"真实失败原因"的监督约束，可能在错误传播链较长时产生系统性误归因；论文未（在可见文本中）讨论此类失效模式。
- **应用限制**：失败定位依赖于可获取的中间行为/执行信息，对于黑盒 API 调用、无法访问智能体中间产物的商业系统，方法适用性可能受限。
- **伦理与数据风险**：基准由真实开发场景构建，涉及代码与专家标注，其数据来源许可、隐私与污染（训练数据泄漏）问题在可见文本中未涉及。

---

（完）
