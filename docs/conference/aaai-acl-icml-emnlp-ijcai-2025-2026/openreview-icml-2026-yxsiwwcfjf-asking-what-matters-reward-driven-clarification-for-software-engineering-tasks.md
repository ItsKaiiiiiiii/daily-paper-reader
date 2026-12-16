---
title: "Asking What Matters: Reward-Driven Clarification for Software Engineering Tasks"
title_zh: 问其所要：面向软件工程任务的奖励驱动澄清
authors: "Sanidhya Vijayvargiya, Vijay Viswanathan, Graham Neubig"
date: 2026-04-30
pdf: "https://openreview.net/pdf/80d74f4422da59712c5e5c807ef0d6cfce5d7a45.pdf"
tags: ["query:quality-eng"]
score: 4.0
evidence: 面向软件工程任务的需求信息价值量化与澄清
tldr: 用户对软件工程任务的描述常常不完整，助手需要判断何时以及如何提出澄清问题，但并非所有缺失信息都同等重要。本文利用Shapley归因与分布比较，量化各类信息对任务成功的影响以及模拟用户的可回答性，并据此识别出任务相关性与可回答性两项有效澄清的关键性质。实验基于真实软件工程任务刻画了高价值信息类型，为澄清策略设计提供依据。该工作将需求澄清转化为可量化的信息价值问题，有助于提升需求质量与交付成功率。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 用户对软件工程任务的描述常常不完整，而不同缺失信息的价值差异很大，澄清问题还需针对用户能现实回答的内容。
method: 利用Shapley归因与分布比较，量化缺失信息对任务成功的影响以及模拟用户的可回答性，并据此设计澄清策略。
result: 实验识别出对任务成功最关键且用户可现实回答的信息类型，并验证了任务相关性与可回答性两项性质。
conclusion: 该工作把需求澄清转化为可量化的信息价值问题，有助于提升需求质量与软件工程任务交付成功率。
---

## Abstract
Humans often specify tasks incompletely, so assistants must know when and how to ask clarifying questions. However, effective clarification remains challenging in software engineering tasks as not all missing information is equally valuable, and questions must target information users can realistically provide. We study clarification in real software engineering tasks by quantifying which types of information most affect task success and which questions elicit useful responses from simulated users. Using Shapley attribution and distributional comparisons, we identify two key properties of effective clarification: task relevance (which information predicts success) and user answerability (what users can realistically provide). We operationalize these properties as multi-stage reinforcement learning rewards to train CLARITI, an 8B-parameter clarification module, that matches GPT-5’s resolution rate on underspecified issues while generating 41% fewer questions. Our results suggest that grounding reward design in empirical analysis of information impact and user answerability improves clarification efficiency.

---

## 论文详细总结（自动生成）

# 论文总结：Asking What Matters: Reward-Driven Clarification for Software Engineering Tasks

> **说明**：本次抓取仅获得论文的标题、作者、摘要与元数据（正文 PDF 被 OpenReview 验证码拦截，未能获取）。因此，下文中方法细节、数据集名称、算力配置、实验组数等信息**无法从原文核实**；凡属推测之处均已明确标注，请以原文为准。

---

## 1. 核心问题与整体含义（研究动机与背景）

- **背景**：在真实的软件工程（SE）任务（如 issue 报告、缺陷修复请求）中，用户的需求描述往往是**不完整、欠规范（underspecified）**的。一个合格的编码助手不仅要能写代码，还必须判断**何时**提问、**如何**提问，才能把模糊需求补齐到可执行的程度。
- **核心矛盾**：
  - 并非所有"缺失信息"都同等重要——有些信息对任务能否成功几乎没有影响，追问它们只会浪费交互轮次；
  - 即使某类信息很关键，用户也可能**没有能力或没有动机**提供（例如仓库内部的隐含约定、用户本人也不清楚的实现偏好）。因此问题必须指向"用户现实中能答得上来的内容"。
- **研究定位**：本文将"需求澄清"从一种直觉式的 prompt 技巧，重新表述为一个**可量化的信息价值（information value）问题**——用经验分析去度量"哪类信息真正预测任务成功"以及"哪类问题真的能换来有用回答"，再把这些性质写进奖励函数，用于训练澄清策略。
- **意义**：若能显著减少澄清轮次而不降低任务解决率，就能直接降低人类在 AI 编码流程中的交互负担，提升需求质量与软件交付成功率。

---

## 2. 方法论

### 2.1 核心思想
把"该问什么"拆成两个可独立度量的性质，然后用它们构造强化学习奖励：

1. **任务相关性（Task Relevance）**：某类信息是否**预测任务成功**——即把该信息补充进去后，任务被成功解决的概率提升多少。
2. **用户可回答性（User Answerability）**：该类信息是否能被用户**现实地提供**——通过比较模拟用户在不同问题类型下的回答分布来度量（问题类型与实际回答的信息分布是否"对得上"）。

### 2.2 关键技术细节（据摘要可确认的部分）
- **Shapley 归因**：用于量化"各类信息对任务成功的边际贡献"。直观做法是把信息类别视为特征、把任务是否成功视为效用函数，通过特征子集上的边际贡献平均（Shapley value）得到每一类信息的贡献度，从而避免"单因素对比"带来的混淆与顺序依赖。
- **分布比较（distributional comparisons）**：用模拟用户（simulated users）来模拟"被追问后的回答"，比较不同问题所诱发的回答分布，判断该问题是否落在用户可现实提供的支持范围内——即度量**可回答性**。
- **多阶段强化学习奖励（multi-stage RL rewards）**：把上述两个性质转化为 RL 训练信号，分阶段地引导澄清模块——既奖励"问的是高价值信息"，也奖励"问的是用户答得出来的问题"，同时隐含对提问数量的惩罚（以效率为导向）。
- **训练产物：CLARITI**，一个 **8B 参数**的澄清模块（clarification module），作为可插拔组件与下游任务求解器配合使用。

### 2.3 流程（文字化描述）
> 经验分析（Shapley 归因 → 信息价值排序；分布比较 → 可回答性评估） → 归纳出两类有效澄清性质 → 将其编码为多阶段 RL 奖励 → 训练 8B 澄清策略 CLARITI → 在欠规范 SE 任务上评测（解决率 + 提问数量）

*（注：具体的奖励函数公式、阶段划分方式、下游求解器型号等，摘要未给出，无法核实。）*

---

## 3. 实验设计

**摘要可确认的部分：**
- **任务场景**：真实的软件工程任务，重点是**欠规范（underspecified）的 issue**。
- **评价指标**：两个维度联合考察——
  - **解决率（resolution rate）**：任务最终是否被成功解决；
  - **提问数量（number of questions）**：澄清效率（越少越好）。
- **核心对比对象**：**GPT-5**（作为强基线/参考上界）。

**无法从摘要确认的部分（需查原文）：**
- 具体数据集/benchmark 名称（从任务形态推断，可能基于 SWE-bench 系列或类似真实仓库 issue 数据集，但**未在摘要中出现，属推测**）；
- 除 GPT-5 之外的其他基线（如无澄清的零样本求解、固定启发式提问、其他规模的开源模型等）；
- 模拟用户（simulated user）的具体构造方式与保真度验证；
- 评测指标的具体定义（例如"解决"是否依赖测试通过）与人类评估设置。

---

## 4. 资源与算力

- **摘要与元数据中未提及**任何 GPU 型号、数量、训练时长、token 预算或总 FLOPs。
- 唯一可确认的规模信息是：**CLARITI 为 8B 参数模型**（说明采用了中等规模的开源基座模型进行 RL 训练，而非从零训练）。
- 结论：**算力开销无法从现有材料评估**，需查阅正文的实验设置或附录。

---

## 5. 实验数量与充分性

- 从摘要可辨认的实验要素约有三块：
  1. **信息价值分析实验**（Shapley 归因，刻画哪些信息类型最影响任务成功）；
  2. **可回答性分析实验**（分布比较，基于模拟用户）；
  3. **澄清策略评测**（CLARITI vs GPT-5，报告解决率与提问数量）。
- 摘要未说明是否存在**消融实验**（例如：只用任务相关性奖励、只用可回答性奖励、去掉 RL 只做 prompt、改变奖励权重/阶段数），也未说明跨数据集泛化测试。
- **充分性与客观性评估（基于现有信息）**：
  - **潜在优势**：把"解决率"和"提问数"同时报告，避免了"只比提问少而不比效果"的常见评价偏差；奖励设计有经验分析支撑，而非拍脑袋设计。
  - **潜在风险**：
    - 核心结论"匹配 GPT-5 解决率 + 减少 41% 提问"是一个**双指标权衡点**，缺乏完整的 Pareto 曲线/不同提问预算下的对比，读者难以判断该结论在不同效率要求下是否稳健；
    - "用户回答"来自**模拟用户**，其分布与真实开发者可能存在系统偏差，而"可回答性"这一性质恰恰高度依赖用户行为建模，因此是可信度上最关键、也最需要人工验证的一环；
    - 缺少正文无法判断数据集数量与统计显著性检验是否充分。

---

## 6. 主要结论与发现

- **识别出有效澄清的两项关键性质**：*任务相关性*（哪些信息能预测成功）与*用户可回答性*（用户能现实提供什么）。二者缺一不可——只追求"重要"会问出用户答不了的问题，只追求"好答"会问出无关紧要的问题。
- **经验性地刻画了高价值信息类型**：在真实 SE 任务上，各类缺失信息对任务成功的影响存在明显差异，并非等价。
- **策略层面结论**：以这两项性质构造的多阶段 RL 奖励训练出的 8B 模型 CLARITI，在欠规范 issue 上**达到与 GPT-5 相当的解决率，同时提问数减少 41%**。
- **方法学结论**：将奖励设计**建立在"信息影响 + 用户可回答性"的经验分析之上**，能有效提升澄清效率；即"奖励从数据中来"优于"奖励凭直觉设定"。

---

## 7. 优点与亮点

- **问题定义清晰且有价值**：把"何时问、问什么"从工程技巧提升为可度量的信息价值问题，提供了一个可复用的分析框架。
- **奖励设计与分析对齐**：先做归因分析、再写奖励函数，奖励的每一部分都有实证依据（Shapley 归因 → 相关性；分布比较 → 可回答性），可解释性强，易于迁移到其他领域。
- **显式建模"用户能力"这一常被忽视的约束**：多数澄清工作只关心"信息是否关键"，本文把"用户能否提供"作为一等公民，更贴近真实交互。
- **效率导向的评测设定**：同时报告解决率与提问数量，并给出具体的 41% 降幅，结论可直接转化为用户体验收益。
- **模型规模务实**：8B 模块可部署、易集成，与 GPT-5 级系统的效率对比具有实际意义（小模型 + 好奖励 ≈ 大模型的效果，但交互成本更低）。
- **方法论通用性**：Shapley 归因 + 分布比较 + RL 奖励的组合不局限于 SE，理论上可移植到其他需要主动信息获取的任务。

---

## 8. 不足与局限

- **信息完整性受限（本次抓取层面）**：正文未能获取，数据集、基线、公式、算力等细节无法核实，本总结仅基于摘要。
- **对模拟用户的依赖**：可回答性完全由模拟用户度量，若模拟用户的行为分布与真实开发者不一致，"可回答性奖励"可能学到的是"模拟器偏好"而非"人类偏好"。摘要中未见人工评估佐证。
- **仅与单一强基线对比**：摘要只提到与 GPT-5 的比较，缺少与其他澄清方法（启发式提问、prompt-based 澄清、其他 RL 澄清工作）的系统对比，难以判断增益来源是奖励设计还是训练本身。
- **双指标结论缺少完整权衡曲线**：41% 的提问减少是相对某一工作点而言，缺少不同提问预算下的完整 Pareto 分析。
- **场景覆盖可能偏窄**：聚焦"欠规范 issue"这一类 SE 任务，对多轮交互、用户主动提供新信息、或需求本身存在冲突的场景覆盖未知。
- **风险与偏差**：
  - 优化"解决率"若依赖自动测试，可能偏向"易于被测试判定"的任务类型；
  - Shapley 归因的效用函数与特征划分方式对结论影响较大，若信息类别定义粗糙，可能掩盖细粒度差异；
  - RL 奖励若权重失衡，可能诱发"少问但问得空泛"的退化行为——摘要未说明是否做了此类失败模式的检查。
- **应用限制**：需要下游求解器与模拟用户/历史交互数据作为奖励来源；在缺乏真实用户交互记录的组织环境中，可回答性奖励的构造成本可能较高。

---

（完）
