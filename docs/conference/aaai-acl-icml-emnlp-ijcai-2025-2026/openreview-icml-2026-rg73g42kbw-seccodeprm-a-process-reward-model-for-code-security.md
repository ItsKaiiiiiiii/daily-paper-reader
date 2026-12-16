---
title: "SecCodePRM: A Process Reward Model for Code Security"
title_zh: SecCodePRM：面向代码安全的过程奖励模型
authors: "Weichen Yu, Ravi Mangal, Yinyi Luo, Kai Hu, Jingxuan He, Corina S. Pasareanu, Matt Fredrikson"
date: 2026-04-30
pdf: "https://openreview.net/pdf/b4816ae3d2d492b3fac11a5365311468b8ee9bea.pdf"
tags: ["query:quality-eng"]
score: 6.0
evidence: 以过程奖励模型对代码进行步骤级安全评分
tldr: 现有代码漏洞检测方法依赖静态分析器或粗粒度程序级监督，需完整上下文且反馈稀疏，难以在交互式编码中实时评估。本文提出SecCodePRM，一种面向代码安全的过程奖励模型，沿代码生成轨迹给出上下文感知的步骤级安全评分，并构造步骤级监督标签训练模型。实验表明该方法能在前缀阶段提供细粒度安全判断。工作为代码质量与安全度量提供了可迁移的细粒度评估手段。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有漏洞检测依赖完整上下文与程序级粗监督，反馈稀疏，无法支撑流式编码中的实时评估。
method: 提出安全导向的过程奖励模型SecCodePRM，沿代码轨迹输出上下文感知的步骤级安全分数，并构造步骤级监督标签训练。
result: 实现了在前缀阶段即给出细粒度安全评估，缓解长代码下检测性能退化。
conclusion: 为代码安全与质量的细粒度动态度量提供了新的过程级方法。
---

## Abstract
Large Language Models are rapidly becoming core components of modern software development workflows, yet ensuring code security remains challenging. Existing vulnerability detection pipelines either rely on static analyzers or use LLM/GNN-based detectors trained with coarse program-level supervision. Both families often require complete context, provide sparse end-of-completion feedback, and can degrade as code length grows, making them ill-suited for real-time, prefix-level assessment during interactive coding and streaming generation. We propose \textbf{SecCodePRM}, a security-oriented process reward model that assigns a \textbf{context-aware}, \textbf{step-level} security score along a code trajectory. To train the model, we derive step-level supervision labels from static analyzers and expert annotations, allowing the model to attend more precisely to fine-grained regions associated with inter-procedural vulnerabilities. SecCodePRM has three applications: full-code vulnerability detection (VD), partial-code VD, and secure code generation (CG). For VD, SecCodePRM uses risk-sensitive aggregation that emphasizes high-risk steps; for CG, SecCodePRM supports inference-time scaling by ranking candidate continuations and favoring higher cumulative reward. This design yields dense, real-time feedback that scales to long-horizon generation. Empirically, SecCodePRM outperforms prior approaches in all three settings, while preserving code functional correctness, suggesting improved security without a safety–utility tradeoff.

---

## 论文详细总结（自动生成）

# SecCodePRM: A Process Reward Model for Code Security — 论文中文总结

> ⚠️ **重要说明（信息可得性）**：本次抓取到的 PDF 正文被 OpenReview 的人机验证（CAPTCHA）拦截，实际可获取的内容**仅有标题、作者列表、TL;DR、Abstract 与元数据**。因此本总结中涉及**数据集名称、基线方法清单、算力规模、实验组数、具体数值结果**的部分无法从原文核实，下文会明确标注为"摘要未披露/待核实"，不做臆测填补。

---

## 1. 核心问题与整体含义

- **背景**：LLM 已成为现代软件开发工作流的核心组件，但代码安全（vulnerability-free 生成）仍未解决。
- **现有两条技术路线的共同缺陷**：
  1. **静态分析器（static analyzers）**；
  2. **基于 LLM / GNN 的漏洞检测器，使用粗粒度的"程序级（program-level）"监督训练**。
- **二者共有的三大痛点**：
  - **依赖完整上下文**：需要整段程序/函数才能给出判断，无法在代码只写了前缀（prefix）时评估；
  - **反馈稀疏**：只在生成结束时（end-of-completion）给出一个信号，缺乏中间过程监督；
  - **随代码变长而退化**：长代码场景下检测性能下降。
- **由此导致的应用缺口**：在**交互式编码（interactive coding）**与**流式生成（streaming generation）**中，无法做**实时、前缀级（prefix-level）**的安全评估与干预。
- **整体含义**：论文把代码安全从"事后整程序判别"重新表述为"**沿生成轨迹的过程级（process-level）安全度量**"，将过程奖励模型（PRM）的范式从数学推理迁移到代码安全，为细粒度、动态、可扩展的代码安全与质量评估提供了新思路。

---

## 2. 方法论

### 2.1 核心思想

- 提出 **SecCodePRM**：一个**面向安全的过程奖励模型**，沿一条代码生成轨迹（trajectory）逐步输出 **上下文感知（context-aware）、步骤级（step-level）** 的安全分数。
- 与"程序级二分类判别器"不同，模型在**每个生成步骤/片段**上打分，从而在**前缀阶段**即可给出细粒度安全判断。

### 2.2 关键技术细节（摘要所述层面）

- **步骤级监督标签构造**：
  - 监督信号来自**静态分析器（static analyzers）+ 专家标注（expert annotations）**的联合推导；
  - 目的是让模型能够更精准地关注与**跨过程/过程间漏洞（inter-procedural vulnerabilities）**相关的**细粒度代码区域**，而不是仅对整体做粗糙归类。
- **三大应用场景与相应的聚合/解码机制**：
  1. **全代码漏洞检测（Full-code VD）**：使用**风险敏感聚合（risk-sensitive aggregation）**，对高风险步骤赋予更高权重（而非简单平均），以突出关键风险点。
  2. **部分代码漏洞检测（Partial-code VD）**：直接利用步骤级分数对**不完整前缀**进行安全评估——这是传统方法难以覆盖的设定。
  3. **安全代码生成（Secure Code Generation, CG）**：将 SecCodePRM 用作**推理时扩展（inference-time scaling）**的验证器/奖励器，对多个候选续写（candidate continuations）排序，**偏好累计奖励（cumulative reward）更高的候选**。
- **流程概括（文字版算法流程）**：
  1. 采集代码生成轨迹（含中间步骤）→ 2. 用静态分析器与专家标注生成步骤级安全标签 → 3. 训练 SecCodePRM 对 (前缀, 步骤) 输出上下文感知安全分 → 4. 推理时按任务选择聚合方式：全代码/部分代码用风险敏感聚合得到整体风险分；生成任务用累计奖励对候选排序并做 best-of-N 式选择。

---

## 3. 实验设计（数据集 / Benchmark / 基线）

- **可确认的实验设置（来自摘要）**：至少覆盖三个任务设定——**Full-code VD、Partial-code VD、Secure Code Generation**。
- **摘要明确声明的评价维度**：
  - 三个设定上的安全检测/生成表现均优于此前方法；
  - 同时**保持代码功能正确性（functional correctness）**，即"无安全—效用权衡（no safety–utility tradeoff）"。
- **⚠️ 无法确认的部分**：
  - 具体**数据集名称**（例如是否使用 CVE 类真实漏洞集、合成漏洞集、安全代码生成 benchmark 等）——摘要未提及；
  - **benchmark 的具体定义与评测指标**（如 VD 用 Precision/Recall/F1？CG 用 pass@k 与漏洞率的组合？）——未披露；
  - **对比基线清单**（推测包含静态分析器类工具与 LLM/GNN 检测器，以及常规 PRM/ORM 变体，但**具体方法名无法核实**）。

---

## 4. 资源与算力

- **⚠️ 摘要与元数据中均未提及**任何算力信息：无 GPU 型号、数量、训练时长、参数规模、训练成本或数据规模的说明。
- 结论：**算力与资源开销无法从当前可得材料中评估**，需查阅原文的实验设置/附录章节确认。

---

## 5. 实验数量与充分性

- **可确认的**：至少 **3 组主实验**（对应三个任务设定），另有围绕"功能正确性是否受损"的效用评估。
- **合理推断（未核实）**：步骤级标签构造方式、风险敏感聚合策略、PRM 与 ORM 的对比等通常需要消融实验支撑，但**摘要未列出消融数量与内容**。
- **充分性与公平性评价**：
  - **优点**：三任务覆盖了"判别—部分判别—生成"的连续谱，且同时报告安全性与功能正确性，避免只报单一指标的片面性，属于较为负责任的设计取向。
  - **待核实**：是否与最强基线在同一基座模型、同一解码预算（如相同 best-of-N 预算）下比较；是否控制了生成任务中的推理开销差异（PRM 重排序本身带来额外采样成本）；是否报告了多次运行的方差/显著性。**在这些细节确认前，实验的客观性与公平性只能给"未知"评级**。

---

## 6. 主要结论与发现

- SecCodePRM 在**全代码 VD、部分代码 VD、安全代码生成**三个设定上**均超越既有方法**。
- 该方法能够**在前缀阶段就给出细粒度安全判断**，缓解了长代码场景下的检测性能退化问题。
- 安全提升**不以牺牲功能正确性为代价**，即不存在明显的 safety–utility 权衡。
- 总体：步骤级、上下文感知的过程奖励为代码安全提供了**稠密（dense）、实时、可扩展到长时程生成**的反馈信号。

---

## 7. 优点

- **问题定位准确且有价值**：指出现有方法"需完整上下文 + 反馈稀疏 + 随长度退化"的三重局限，切中交互式编码与流式生成的真实需求。
- **范式迁移有创新性**：把 PRM（过程奖励模型）从数学/推理领域迁移到**代码安全**这一新域，并给出步骤级安全监督的构造路径。
- **一模型三用的统一性**：同一 PRM 通过不同的聚合/排序策略同时服务全代码检测、部分代码检测与安全生成，架构复用度高、工程意义强。
- **监督信号来源务实**：用**静态分析器 + 专家标注**混合派生步骤级标签，兼顾自动化规模与专家精度，并针对 inter-procedural 漏洞做细粒度定位。
- **风险敏感聚合**：相比平均池化更契合"一个高风险步骤即可致命"的安全语义，设计动机合理。
- **同时报告安全性与功能正确性**：直接回应了安全对齐中"过度保守导致代码不可用"的常见质疑。
- **前缀级评估能力**：这是传统程序级监督方法的结构性短板，论文的设定本身即构成贡献。

---

## 8. 不足与局限

- **信息层面的局限（本次总结特有）**：由于 PDF 被验证页拦截，本文的**数据集、基线、算力、消融数量、数值结果**均无法核实，以上第 3–5 点存在明显信息缺口。
- **方法层面的潜在局限（基于摘要的推断，需原文验证）**：
  - **标签噪声传导**：步骤级标签源自静态分析器与专家标注，静态分析器本身存在误报/漏报，专家标注成本高、规模受限，标签质量上界可能成为模型性能瓶颈。
  - **对静态分析器覆盖面的依赖**：难以覆盖静态工具不擅长的漏洞类型（如逻辑漏洞、业务语义漏洞、依赖/供应链类问题）。
  - **步骤划分（segmentation）的敏感性**：PRM 的"step"如何定义（行/语句/块/子函数）直接影响粒度与效果，摘要未说明其鲁棒性。
  - **推理开销**：用于代码生成时的 best-of-N 重排序会显著增加采样与打分成本，实时性在"流式 + 多候选"场景下可能被削弱。
  - **安全—效用权衡的验证深度**：仅称"preserving functional correctness"不足以排除在特定语言、特定任务或更严格功能测试下出现的效用损失。
  - **对抗鲁棒性未知**：未涉及模型是否会被"表面安全但实际脆弱"的代码欺骗（reward hacking 风险对 PRM 尤为关键）。
  - **泛化性未知**：跨编程语言、跨代码库、跨漏洞类别的泛化能力，以及长上下文下的实际退化曲线，需原文数据支撑。
- **应用限制**：依赖静态分析器与专家标注的构建流水线，迁移到新语言/新漏洞类型时需要重新构建监督数据，冷启动成本较高。

---

（完）
