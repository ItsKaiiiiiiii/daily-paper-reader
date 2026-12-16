---
title: "AgentNoiseBench: Benchmarking Robustness of Tool-Using LLM Agents Under Noisy Condition"
title_zh: AgentNoiseBench：噪声条件下工具型LLM智能体的鲁棒性评测
authors: "Ruipeng Wang, Yuxin Chen, Yukai Wang, Chang Wu, Junfeng Fang, Xiaodong Cai, Qi GU, Hui Su, An Zhang, Xiang Wang, Xunliang Cai, Tat-Seng Chua"
date: 2026-04-30
pdf: "https://openreview.net/pdf/c87df9571599060b1db1fc5d593ae861442c71f8.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 噪声条件下工具型智能体质量的鲁棒性评测框架与指标
tldr: LLM智能体在基准测试中表现优异，但在真实部署的复杂与不完美环境中性能往往显著下降，因为现有训练与评测范式基于理想化假设，忽略了交互中的随机性与噪声。本文提出AgentNoiseBench，系统分析并分类真实场景中的偏差与不确定性，进而构建在噪声环境下评估智能体模型鲁棒性的框架。实验表明噪声会显著削弱工具调用型智能体的表现。该工作为智能体质量评估补充了噪声鲁棒性这一关键维度。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: LLM智能体在理想化基准上表现优异，但在含随机性与噪声的真实环境中性能明显下降。
method: 提出AgentNoiseBench，分析并分类真实场景中的偏差与不确定性，构建噪声条件下智能体鲁棒性评测框架。
result: 实验显示噪声会显著削弱工具调用型智能体的表现，揭示理想化评测与真实部署之间的差距。
conclusion: 为智能体质量评估补充了噪声鲁棒性这一关键维度。
---

## Abstract
Recent advances in large language models have enabled LLM-based agents to achieve strong performance on a variety of benchmarks.
However, their performance in real-world deployments often that observed on benchmark settings, especially in complex and imperfect environments. 
This discrepancy largely arises because prevailing training and evaluation paradigms are typically built on idealized assumptions, overlooking the inherent stochasticity and noise present in real-world interactions. 
To bridge this gap, we introduce AgentNoiseBench, a framework for systematically evaluating the robustness of agentic models under noisy environments. 
We first conduct an in-depth analysis of biases and uncertainties in real-world scenarios and categorize environmental noise into two primary types: user-noise and tool-noise. 
Building on this analysis, we develop an automated pipeline that injects controllable noise into existing agent-centric benchmarks while preserving task solvability. 
Leveraging this pipeline, we perform extensive evaluations across a wide range of models with diverse architectures and parameter scales. 
Our results reveal consistent performance variations under different noise conditions, highlighting the sensitivity of current agentic models to realistic environmental perturbations.

---

## 论文详细总结（自动生成）

# AgentNoiseBench 论文结构化总结

> **说明（重要）**：本次抓取到的"PDF 正文"实际上是 OpenReview 的人机验证（CAPTCHA）拦截页面，**论文正文、方法细节、实验表格与附录均未获取到**。以下总结仅依据元数据（标题、作者、TL;DR、motivation/method/result/conclusion 字段）与摘要（Abstract）撰写，凡涉及具体数据集名称、模型清单、算力配置、实验组数等细节，均无法核实，已在相应位置明确标注。请以原文为准。

---

## 1. 核心问题与整体含义（研究动机与背景）

- **核心问题**：现有 LLM 智能体（尤其是工具调用型 agent）在基准测试上成绩优异，但在真实部署中性能显著下滑，基准评测与真实表现之间存在系统性落差（"performance gap"）。
- **成因诊断**：作者认为这一落差主要源于当前训练与评测范式建立在**理想化假设**之上——即假定用户输入规范、工具返回稳定、交互过程无随机扰动，从而忽略了真实交互中固有的**随机性与噪声**。
- **整体含义**：论文主张把"噪声鲁棒性"作为智能体质量评估的一个**独立且关键的评价维度**补入现有体系，使评测更贴近真实部署条件；其定位是一个**评测框架/基准（benchmark）**，而非新的智能体模型或训练算法。
- **应用价值**：面向工具调用型 agent 的选型、压力测试与上线前风险评估，提供可控、可复现的噪声扰动评测手段。

## 2. 方法论：核心思想与关键技术细节

- **核心思想**：不新建任务，而是**在现有 agent-centric 基准之上注入可控噪声**，在保证任务仍然可解（preserving task solvability）的前提下，度量模型性能随噪声变化的衰减规律。
- **步骤一：噪声的来源分析**。作者先对真实场景中的偏差与不确定性做深入分析，据此把环境噪声划分为两大类：
  - **user-noise（用户侧噪声）**：来自用户输入侧的不确定性/偏差；
  - **tool-noise（工具侧噪声）**：来自工具调用与工具返回结果侧的不确定性/偏差。
- **步骤二：自动化注入流水线（automated pipeline）**。构建自动化管线，将上述两类噪声以**可控（controllable）**的方式注入现有基准任务，同时通过约束保证任务不被噪声破坏为不可解（即可区分"噪声干扰"与"任务失效"）。
- **关键设计取向**（据摘要推断，具体实现未知）：
  - 噪声类型学（taxonomy）驱动，而非随意加噪；
  - 可调强度/可调类型的噪声，支持**逐类型、逐强度**的鲁棒性曲线式分析；
  - 与既有基准解耦，具有可迁移性。
- **⚠️ 未获取信息**：噪声的具体扰动算子、强度分级方式、"任务可解性保持"的具体判定准则、是否使用 LLM 自动生成噪声，以及任何公式或算法伪代码，均因正文缺失而无法给出。

## 3. 实验设计

- **基准来源**：摘要表述为"向现有的 agent-centric benchmarks 注入噪声"，即评测建立在既有工具型智能体基准之上；**具体采用了哪些基准（数据集/环境名称）文中应有列出，但本次未获取到**。
- **对比对象**：作者称评测覆盖"a wide range of models with diverse architectures and parameter scales"，即**跨架构、跨参数规模的多模型横向对比**；**具体模型清单、基线与是否包含闭源模型未知**。
- **对比维度**：核心对比轴是**噪声类型（user-noise / tool-noise）× 噪声条件（不同强度或条件组合）**下的性能变化，以及相对无噪（理想化）设定下的性能差距。
- **评价指标**：应为任务成功率/完成质量类指标，但**具体指标定义与数值结果未获取到**。

## 4. 资源与算力

- **未明确说明（无法核实）**。摘要与元数据中**没有任何关于 GPU 型号、数量、训练时长或推理开销的描述**。
- 从任务性质推断：该工作为**评测型研究**，主要算力开销应来自对多个模型执行大量噪声化任务的**推理调用**（含工具调用与可能的噪声生成），通常不涉及大规模模型训练；但这属于合理推测，非文中陈述。

## 5. 实验数量与充分性

- **实验组数无法核实**。可确认的规模信息仅有两项：模型覆盖面为"多架构、多参数规模"，噪声维度为"两类噪声 × 多种噪声条件"。
- **充分性（基于可获取信息的评价）**：
  - *正向*：跨模型规模/架构的横向扫描 + 多噪声条件的组合，在评测类工作中属于较为完整的设计；"性能随噪声条件一致性变化"这一结论的表述，暗示作者做了跨模型的一致性验证。
  - *无法确认的方面*：是否存在**消融实验**（如单独 user-noise vs. tool-noise 的分解贡献）、**噪声强度扫描的粒度**、**任务可解性保持的有效性验证**、**多次运行的方差/显著性检验**、以及人工核验（human validation）噪声注入质量。这些是此类加噪基准最易受质疑的环节，需回原文核对。
  - *公平性*：评测型论文的公平性关键在于——是否对所有模型使用同一套噪声实例（配对比较）、是否控制提示模板与工具接口一致。文中是否做到，本次无法验证。

## 6. 主要结论与发现

- 在**不同噪声条件下模型性能呈现一致性的变化**（consistent performance variations），说明当前 agentic 模型对贴近真实的环境扰动**普遍敏感**，且这种敏感性在不同模型间具有一定普遍性。
- 噪声会**显著削弱**工具调用型智能体的表现，从而定量化地揭示了"理想化评测 vs. 真实部署"之间的差距。
- 因此，仅以理想化基准上的分数衡量智能体质量是不充分的，**噪声鲁棒性应作为补充维度纳入评估体系**。
- **⚠️**：具体数值结论（如某模型在 tool-noise 下的性能下降百分比、模型规模与鲁棒性是否正相关等）未获取到。

## 7. 优点（亮点）

- **问题定位精准且被普遍忽视**：把"评测环境的不完美性"作为一等公民提出，切中当前 agent 评测"刷分好看、落地打折"的痛点。
- **噪声分类学清晰**：user-noise / tool-noise 的二分简洁、正交性好，便于归因与分别加固（对应可指导"用户输入解析增强"与"工具返回容错/校验"两类工程改进）。
- **扰动设计有原则**：强调"可控"与"保持任务可解"，避免把噪声做成"让任务变成不可解"的退化测试，这是加噪类基准区别于简单破坏式测试的关键。
- **自动化管线**：可规模化、可复现，并声明可嫁接到既有基准上，具备较好的复用与推广潜力。
- **跨架构/跨规模的系统性扫描**：使结论不局限于单一模型族，增强结论的普适性说服力。
- **社区接受度**：ICML-2026 接收，评审得分 7.0，说明问题价值与方法合理性得到一定同行认可。

## 8. 不足与局限

- **本次信息层面的局限**：抓取内容为验证码页面，**正文缺失**，上述多处细节为空白，读者应以原文补充核验。
- **方法层面的潜在局限（基于框架性质的推断，需原文证实）**：
  - **合成噪声 vs. 真实噪声的差距**：自动化注入的噪声是对真实扰动的**近似**，其分布可能与真实部署中的噪声（如 API 版本漂移、网络超时、用户方言/错别字、工具返回格式变异）存在偏差，存在"评了但不代表真实"的风险。
  - **任务可解性判定依赖实现**：若可解性判定过严/过松，会分别导致噪声不足或噪声破坏任务，影响基准效度；且可能引入判定器自身的模型偏差。
  - **噪声类型覆盖有限**：user/tool 二分未显式涵盖系统级/环境级噪声（延迟、限流、部分失败、并发冲突）与多轮累积误差等，覆盖面可能不足。
  - **作为 benchmark 的生态风险**：静态基准存在被过拟合/刷榜的可能，缺少动态或私有测试集时会削弱长期有效性。
  - **成本与可扩展性**：噪声化后需对多模型多条件重复推理，评测成本较高。
- **应用限制**：该工作提供的是**诊断性评估**，不直接给出提升鲁棒性的训练/防御方法；其结论用于选型与风险识别，落地时仍需结合具体业务噪声画像。

---

（完）
