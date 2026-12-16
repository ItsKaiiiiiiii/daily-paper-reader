---
title: Rethinking Code Complexity Through the Lens of Large Language Models
title_zh: 从大模型视角重新审视代码复杂度
authors: "Chen Xie, Xiaodong Gu, Yuling Shi, Beijun Shen"
date: 2026-04-30
pdf: "https://openreview.net/pdf/17de7fdb1b6c8a9eaac7e3c09c13c57c73476a2e.pdf"
tags: ["query:quality-eng"]
score: 8.0
evidence: 重新审视代码复杂度与可维护性度量并提出面向大模型的复杂度指标
tldr: 圈复杂度等经典代码复杂度指标长期被用于评估软件质量与可维护性，但它们是否能刻画大模型感知的编码难度仍不清楚。作者实证分析发现经典复杂度指标与大模型性能并无一致相关性，并提出基于语义非线性假设、面向大模型的代码复杂度指标LM-CC。实验表明该指标能更好反映模型感知的代码难度。这项工作为面向大模型时代的代码质量与可维护性度量提供了新的指标视角。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 传统复杂度指标长期用于评估软件质量与可维护性，但其是否反映大模型感知的编码难度尚不明确。
method: 实证检验经典复杂度指标与大模型性能的关系，并提出基于语义非线性假设、面向大模型的代码复杂度指标LM-CC。
result: 实验表明经典复杂度指标与大模型性能无一致相关性，而LM-CC能更好刻画模型感知的代码难度。
conclusion: 为面向大模型时代的代码质量与可维护性度量提供了新的指标思路。
---

## Abstract
Code complexity metrics such as cyclomatic complexity have long been used to assess software quality and maintainability. With the rapid advancement of large language models (LLMs) on coding tasks, an important yet underexplored question arises: do traditional complexity metrics meaningfully characterize the coding difficulty that LLMs perceive? 
In this work, we empirically demonstrate that classical complexity metrics exhibit no consistent correlation with LLM performance, revealing a fundamental mismatch with model-perceived difficulty.
To address this gap, we propose LM-CC, a novel code complexity metric tailored for LLMs, grounded in the hypothesis that model-perceived code difficulty is fundamentally driven by semantic nonlinearity.
LM-CC quantifies complexity through an entropy-guided semantic compositional hierarchy, capturing the cumulative uncertainty encountered by LLMs during code understanding.
Our experimental results demonstrate that LM-CC exhibits strong and consistent partial correlations with LLM performance, while semantics-preserving reductions in LM-CC consistently lead to improved downstream task performance.
The source code is available at: https://github.com/xchen121/lm-cc.

---

## 论文详细总结（自动生成）

# 论文结构化总结：Rethinking Code Complexity Through the Lens of Large Language Models

> ⚠️ **材料可得性说明**：本次抓取到的 PDF 文本实际为 OpenReview 的浏览器验证（CAPTCHA）页面，正文内容未能获取。因此以下总结严格基于**论文元数据与摘要（Abstract）**以及官方代码仓库链接所给出的信息；凡涉及数据集名称、具体实验组数、算力配置等细节，均**无法从现有材料中核实**，已在相应小节中明确标注，未做臆测性补全。

---

## 1. 核心问题与研究动机

- **背景**：圈复杂度（cyclomatic complexity）等经典代码复杂度指标长期被软件工程界用作衡量代码质量、可维护性与开发难度的标准工具，其有效性建立在对人类程序员的认知负荷假设之上。
- **新语境**：随着大语言模型（LLM）在代码生成、理解、修复等任务上的广泛应用，"代码由谁/什么来写"的主体从人类扩展到模型，但评价代码复杂度的指标体系尚未随之更新。
- **核心问题（研究空白）**：传统复杂度指标是否还能刻画 **LLM 所感知的编码难度**？这是一个"重要但尚未被充分探索"（important yet underexplored）的问题。
- **整体含义**：论文试图论证经典复杂度度量与模型感知难度之间存在**根本性错配（fundamental mismatch）**，并据此提出一套面向 LLM 的新复杂度度量体系，为"大模型时代的代码质量与可维护性度量"提供新视角。

---

## 2. 方法论：LM-CC 指标

### 核心思想
- 提出 **LM-CC（LLM-oriented Code Complexity）**，一个专为大模型设计的代码复杂度指标。
- 其理论基石是**语义非线性假设（semantic nonlinearity hypothesis）**：模型感知的代码难度并非由语法结构（如分支数、嵌套深度）主导，而是**本质上由语义的非线性组合程度驱动**。

### 关键技术路径（据摘要）
- **熵引导的语义组合层级（entropy-guided semantic compositional hierarchy）**：将代码按其语义构成的层级结构进行分解，并在每个层级上用**熵（entropy）**量化模型在理解该部分代码时所面临的不确定性。
- **累积不确定性视角**：LM-CC 把复杂度定义为 LLM 在**理解（understanding）代码的过程中累积遭遇的不确定性总量**，而非静态的图结构或语法计数。
- **可验证的因果性设计**：指标不仅追求相关性，还要求满足"**保语义化简（semantics-preserving reduction）**"性质——即在保持程序语义等价的前提下降低 LM-CC，应能**一致地带来下游任务性能提升**，从而为指标提供比"相关系数"更强的经验支撑。

### 公式/算法流程
- 摘要未给出具体公式或伪代码；仅可确认流程大致为：语义分解 → 层级化不确定性（熵）估计 → 累积聚合为单一复杂度分数。**具体计算细节需查阅正文及开源实现**（<https://github.com/xchen121/lm-cc>）。

---

## 3. 实验设计

- **研究场景**：LLM 编码任务（coding tasks）上的性能评估，以及"保语义代码化简 → 下游任务性能"的因果性验证。
- **数据集 / Benchmark**：摘要与元数据中**未披露**所用基准名称（如常见的代码生成/代码理解 benchmark），无法确认覆盖的编程语言、任务类型（生成 / 理解 / 修复 / 翻译）与样本规模。
- **对比方法**：
  - 基线为**经典复杂度指标**（如圈复杂度等传统度量）；
  - 新方法 LM-CC；
  - 关联性分析采用**偏相关（partial correlation）**作为主要统计量，以控制混淆变量（如代码长度等）。
- **评测维度**：① 复杂度指标与 LLM 性能之间的相关性是否一致；② 保语义化简后 LM-CC 下降是否伴随性能上升。

---

## 4. 资源与算力

- **现有材料中未提及**任何算力信息：无 GPU 型号、数量、训练/推理时长、token 消耗或模型规模（参数量）的说明。
- 由于本工作以**实证分析与度量构造**为主（而非训练新模型），算力消耗可能主要来自对多个 LLM 的推理调用，但**具体配置无法核实**，需查正文的实验设置章节。

---

## 5. 实验数量与充分性

- **可确认的实验组数**：现有材料**未给出**。据摘要可推断至少包含两大类实验：
  1. 经典复杂度指标 vs. LLM 性能的相关性实证（多指标 × 多模型 / 多任务）；
  2. LM-CC 的相关性验证 + 保语义化简的干预性（intervention）实验。
- **是否充分的判断（基于有限信息）**：
  - *可能充分之处*：采用**偏相关**而非朴素相关，并引入"保语义化简"的干预验证，思路比单纯的相关系数研究更严谨，具备一定的因果推断意味。
  - *无法评估之处*：数据集数量、模型数量、消融实验（如熵估计方式、层级粒度、聚合方式的消融）是否完整，均不可知；**存在过拟合到特定模型家族或特定任务类型的风险**。

---

## 6. 主要结论与发现

1. **经典复杂度指标失效**：圈复杂度等传统指标与 LLM 性能之间**不存在一致的相关性**，说明它们无法刻画模型感知的编码难度。
2. **语义非线性是关键变量**：模型感知的代码难度主要由语义的非线性组合程度决定，而非表层语法复杂度。
3. **LM-CC 更优**：LM-CC 与 LLM 性能呈现**强且一致的偏相关**。
4. **具备干预有效性**：在保持语义等价的前提下降低 LM-CC，能**一致地提升**下游任务表现——这为"LM-CC 捕捉到了真实难度来源"提供了超出相关性的证据。
5. **实践意义**：为面向 LLM 时代的代码质量与可维护性度量提供了新的指标方向，也暗示"代码重构/简化"的收益应改以大模型视角重新衡量。

---

## 7. 优点与亮点

- **问题意识新颖**：把软件工程中沿用数十年的经典度量放到 LLM 语境下重新检验，视角具有跨领域价值（SE × LLM）。
- **理论假设明确**：以"语义非线性"作为可证伪的机制假设来构造指标，而非直接数据驱动拟合，方法具有可解释性。
- **指标体系设计优于"纯相关性"研究**：引入熵/不确定性视角，将复杂度定义为"理解过程中的累积不确定性"，与 LLM 的自回归生成机制在概念上较为契合。
- **验证链条较强**：同时报告**偏相关**（相关性证据）与**保语义化简**（干预性证据），后者显著提升了结论可信度。
- **开源可复现**：提供公开代码仓库，利于社区检验与后续扩展。

---

## 8. 不足与局限

- **材料层面的局限（本次评审视角）**：抓取到的 PDF 为验证页面，正文缺失，本总结的细节完备性受限。
- **指标适用边界**：LM-CC 依赖"模型感知"这一相对概念，其数值可能**随所用 LLM 的规模、家族、训练数据而变化**，是否具备模型无关的普适性存疑；若需为不同模型分别标定，将削弱其实用性。
- **熵估计的实现依赖**：熵引导的层级分解需要借助某个模型来估计不确定性，可能引入**循环依赖或模型偏置**（用模型 A 估计的复杂度去预测模型 B 的性能）。
- **外部效度风险**：未披露基准与语言覆盖范围，若集中于少数流行语言/任务（如 Python 代码生成），结论向多语言、多任务、真实大型仓库代码库的外推能力有限。
- **与既有指标的增量贡献待厘清**：需要说明 LM-CC 在控制代码长度、token 数、AST 规模等混杂因素后，是否仍显著优于简单基线（如代码 token 长度本身）；偏相关虽部分缓解该问题，但不足以完全排除。
- **应用成本**：指标计算需要调用 LLM 做多次前向推断以估计熵，相比圈复杂度这类 O(1)/静态分析即可得的指标，**在线评估成本显著更高**，在工业界 CI/CD 流水线中的落地可行性需要额外论证。
- **因果性仍为弱因果**：保语义化简实验提供的是干预证据，但"化简"操作本身可能同时改变其他未控变量，严格的因果结论仍需更系统的对照设计。

---

（完）
