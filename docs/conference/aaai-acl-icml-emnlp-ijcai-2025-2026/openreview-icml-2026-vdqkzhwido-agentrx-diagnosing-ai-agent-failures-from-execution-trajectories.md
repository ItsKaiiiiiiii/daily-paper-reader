---
title: "AgentRx: Diagnosing AI Agent Failures from Execution Trajectories"
title_zh: AgentRx：从执行轨迹诊断AI智能体失败
authors: "Shraddha Barke, Arnav Goyal, Alind Khare, Avaljot Singh, Suman Nath, Chetan Bansal"
date: 2026-01-23
pdf: "https://openreview.net/pdf/faa32b4b0c13f3f9b9ae12632edeb8a7eb9c8b6e.pdf"
tags: ["query:quality-eng"]
score: 8.0
evidence: 面向AI智能体失败诊断的自动化框架与失败分类基准
tldr: AI智能体的执行具有概率性、长程性和工具噪声，失败难以定位，制约了智能体质量评估与改进。作者人工标注115条失败轨迹，建立跨领域失败分类体系，并提出领域无关的自动诊断框架AgentRx，通过合成约束并逐步检验来定位关键失败步骤。实验表明该方法能有效复现人工标注的失败定位，降低了失败归因成本，为智能体系统的质量诊断与评测提供了可复用基准。
source: ICML-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 智能体执行具有概率性、长程与多工具噪声特点，失败难以定位，缺乏系统化的失败归因与质量诊断手段。
method: 标注115条失败轨迹并建立跨领域失败分类体系，提出自动诊断框架AgentRx，合成约束并逐步检验以定位关键失败步骤。
result: AgentRx能自动定位失败轨迹中的关键失败步骤，效果接近人工标注并显著降低失败归因成本。
conclusion: 该工作提供了失败分类基准与自动化诊断框架，支撑智能体质量评估、调试与持续改进。
---

## Abstract
AI agents often fail in ways that are difficult to localize because executions are probabilistic, long-horizon, multi-agent, and mediated by noisy tool outputs. We address this gap by manually annotating failed agent runs and release a novel benchmark of 115 failed trajectories spanning structured API workflows, incident management, and open-ended web/file tasks. Each trajectory is annotated with a critical failure step and a category from a grounded-theory derived, cross-domain failure taxonomy. To mitigate the human cost of failure attribution, we present AgentRx, an \emph{automated domain-agnostic} diagnostic framework that pinpoints the critical failure step in a failed agent trajectory. It synthesizes constraints, evaluates them step-by-step, and produces an auditable validation log of constraint violations with associated evidence; an LLM-based judge uses this log to localize the critical step and category. Our framework improves step localization and failure attribution over existing baselines across three domains.

---

## 论文详细总结（自动生成）

# AgentRx：从执行轨迹诊断 AI 智能体失败 —— 论文总结

> **说明**：本次抓取到的 PDF 链接指向 OpenReview 的人机验证（CAPTCHA）页面，**正文未能获取**。以下总结仅基于论文标题、作者信息、摘要（Abstract）及元数据（tldr、tags、score 等）整理；凡涉及具体数字、基线名称、算力配置等细节，均在文中明确标注为“摘要未说明 / 待原文确认”，不做推测性补充。

---

## 1. 核心问题与整体含义（研究动机与背景）

- **问题定位**：AI 智能体（agent）的执行具有**概率性、长程性（long-horizon）、多智能体协同、以及由带噪声的工具输出（noisy tool outputs）中介**等特点，导致失败往往**难以定位到具体步骤**，即无法判断“到底是哪一步出的错”。
- **现实后果**：失败归因困难直接制约了智能体系统的**质量评估、调试与持续改进**；当前缺乏系统化的失败归因手段与可复用的评测基准。
- **整体含义**：论文同时贡献了**数据基准**（人工标注的失败轨迹集 + 跨领域失败分类体系）与**自动化诊断方法**（AgentRx 框架），目标是**以自动化手段降低人工失败归因的成本**，为智能体工程质量诊断提供基础设施。
- **元信息**：来源标注为 ICML-2026（Rejected-Public），综合评分 8.0，标签为 `query:quality-eng`（质量工程方向）。

---

## 2. 方法论

### 2.1 核心思想
- 将“失败定位”从**人工逐条回溯**转化为**可审计的约束验证问题**：先由轨迹**合成约束（synthesize constraints）**，再**逐步检验（step-by-step evaluation）**，通过约束违反情况定位关键失败步骤。
- 强调**领域无关（domain-agnostic）**：同一套诊断流程适用于结构化 API 工作流、事故管理（incident management）、开放式 Web/文件任务等差异较大的场景。

### 2.2 关键技术细节（据摘要可还原的流程）
1. **约束合成**：针对失败轨迹生成一组可检验的约束（具体约束形式、由 LLM 还是规则/程序生成，摘要未展开，需查原文）。
2. **逐步检验**：对轨迹中的每一步评估约束是否被违反。
3. **可审计验证日志（auditable validation log）**：输出约束违反记录及其**关联证据（associated evidence）**，使诊断结论可追溯、可复核，而非黑盒判断。
4. **LLM 裁判（LLM-based judge）**：基于上述验证日志完成**关键失败步骤的定位**与**失败类别判定**。
5. **输出**：关键失败步骤（critical failure step）+ 失败类别（taxonomy 中的 category）。

### 2.3 与基准共建的分类体系
- 分类体系基于**扎根理论（grounded theory）**自底向上归纳而来，具备**跨领域**适用性。
- 每条失败轨迹同时标注：**一个关键失败步骤** + **一个失败类别**。

> 注：摘要未给出约束的具体表示形式、合成与检验的提示/算法细节、判定规则或任何公式；如需复现，须查阅原文的算法框图与提示模板。

---

## 3. 实验设计

### 3.1 数据集 / 场景（Benchmark）
- **自建基准**：**115 条失败轨迹**，由作者**人工标注**，每条含关键失败步骤 + 失败类别。
- **覆盖三个领域**：
  1. 结构化 API 工作流（structured API workflows）；
  2. 事故管理（incident management）；
  3. 开放式 Web / 文件操作任务（open-ended web/file tasks）。
- 该基准本身是论文的一项发布物（“release a novel benchmark”），可作为后续研究的可复用评测资源。

### 3.2 对比方法
- 摘要仅说明与“**现有基线（existing baselines）**”在**三个领域**上比较了**步骤定位（step localization）**与**失败归因（failure attribution）**表现。
- **基线具体构成**（如直接使用 LLM 判定、其他归因方法等）在摘要中未列出，需查原文。

### 3.3 评价维度
- 关键失败步骤定位的准确性（step localization）；
- 失败类别归因的准确性（failure attribution）。

---

## 4. 资源与算力

- **摘要与元数据中未提及任何算力信息**：无 GPU 型号/数量、无训练或推理时长、无 token 消耗或 API 成本。
- 从方法形态看，AgentRx 属于**基于 LLM 的推理/验证框架**（约束合成 + 逐步检验 + LLM 裁判），可能涉及大量 LLM 调用，但**推理开销、成本与延迟数据在本材料中不可得**。
- 结论：**算力与成本信息缺失**，属于需向作者/原文补充的关键可复现性信息。

---

## 5. 实验数量与充分性

- **可确认的实验规模**：至少覆盖**3 个领域**的评测；在步骤定位与失败归因两个任务维度上进行了对比。
- **无法确认的部分**：消融实验（如去掉约束检验、去掉验证日志、更换裁判模型）、不同约束合成策略的比较、标注一致性（inter-annotator agreement）、样本量与统计显著性检验、以及提示敏感性分析等，**摘要均未涉及**，因此**无法判断实验组数与充分性**。
- **公平性评估（基于可见信息）**：
  - 潜在优势：使用**人工标注**作为金标准，且与基线在同一批 115 条轨迹上比较，具备可比性基础。
  - 潜在风险：若基线为作者自行实现的 LLM 提示方法，提示设计与调用预算的差异可能影响公平性；需原文说明基线配置与调用次数是否对齐。
- **总体判断**：**信息不足，暂不能认定实验充分**；考虑到 115 条轨迹的基准规模，统计结论的稳健性有待原文的方差/置信区间等证据支持。

---

## 6. 主要结论与发现

- AgentRx 能够**自动定位失败轨迹中的关键失败步骤**，在**三个领域**上的步骤定位与失败归因表现均**优于现有基线**。
- 该方法可**接近人工标注水平**，并**显著降低失败归因的人力成本**（此为元数据 tldr 的表述；摘要原文仅强调“改进”与“缓解人力成本”，具体提升幅度未给出）。
- 提供了**可审计的验证日志**，使诊断结论具有证据支撑，有助于工程落地中的信任建立。
- 论文整体贡献在于：**失败分类基准 + 自动化诊断框架**，支撑智能体的质量评估、调试与持续改进。

---

## 7. 优点

- **问题选择有价值且尚未被充分研究**：智能体失败归因是智能体工程化落地的真实瓶颈，兼具学术与工业价值（标签为质量工程方向）。
- **数据与方法并重**：同时发布**115 条人工标注失败轨迹**与**扎根理论驱动的跨领域失败分类体系**，为社区提供可复用基准，缓解该方向长期缺少标准评测集的问题。
- **领域无关的设计取向**：一套流程横跨 API 工作流、事故管理、开放式 Web/文件任务三类差异明显的场景，提升方法的普适性说服力。
- **可审计性（auditability）**：不止输出结论，还输出**约束违反日志 + 证据**，把诊断从“LLM 直接下判断”升级为“可复核的验证链条”，这在工程调试场景中尤为关键。
- **诊断粒度细**：定位到**具体关键步骤**而非仅判定“整条轨迹失败”，对根因分析与后续修复更具指导性。

---

## 8. 不足与局限

- **基准规模有限**：115 条轨迹分布在 3 个领域，平均每领域样本量偏小，可能限制统计显著性与细分类别的覆盖（各类别样本可能不均衡）。
- **标注主观性风险**：失败类别源自扎根理论归纳，关键失败步骤的判定在多因失败、错误传播（cascading failure）场景下可能存在标注歧义；摘要未报告标注者一致性与复核流程。
- **方法依赖 LLM**：约束合成与裁判均可能依赖 LLM，存在**成本、延迟与模型版本敏感性**问题；不同模型能力差异可能影响结论稳定性（摘要未给出跨模型鲁棒性结果）。
- **约束质量瓶颈**：若合成约束不完整或过于宽松/严格，可能漏检或误判，导致定位偏移；该失效模式的分析在可见材料中缺失。
- **评估维度偏窄**：摘要仅报告定位与归因，未见对**修复建议、端到端任务成功率提升、成本-收益权衡**的评估。
- **泛化性证据不足**：虽称 domain-agnostic，但仅在 3 个领域验证，是否适用于多智能体协作、超长程任务、真实生产流量尚待检验。
- **信息可得性问题（本次分析层面）**：正文因 CAPTCHA 未能获取，导致算力、基线细节、消融实验、具体数值提升等信息**无法核实**；同时该论文标注为 ICML-2026 公开投稿（Rejected-Public），结论的同行评议验证程度有限。

---

（完）
