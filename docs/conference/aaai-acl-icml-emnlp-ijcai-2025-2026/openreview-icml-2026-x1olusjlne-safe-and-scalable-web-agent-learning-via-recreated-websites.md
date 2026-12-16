---
title: Safe and Scalable Web Agent Learning via Recreated Websites
title_zh: 通过重建网站实现安全可扩展的网页智能体学习
authors: "Hyungjoo Chae, Jungsoo Park, Alan Ritter"
date: 2026-04-30
pdf: "https://openreview.net/pdf/c2afd1ace56b4878c7b02ffb5a7e124fa1ae83a3.pdf"
tags: ["query:quality-eng"]
score: 4.0
evidence: 为网页智能体提供安全可验证的合成环境与程序化奖励
tldr: 真实网站环境不安全、难以重置且缺少可验证反馈，限制了网页智能体的训练与可靠性评估。论文提出VeriEnv框架，让语言模型充当环境创建者，将真实网站克隆为完全可执行、可验证的合成环境，并通过Python接口暴露受控内部访问以生成确定性程序化奖励。实验显示该方法可替代启发式或模型裁判，在保障安全的同时支持可扩展的自进化训练。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 真实网站环境不安全、难重置且缺少可验证反馈，制约网页智能体训练与可靠性保障。
method: 提出VeriEnv，用语言模型将真实网站克隆为可执行可验证的合成环境，并通过Python接口提供确定性程序化奖励。
result: 在网页智能体基准上验证了该环境可支撑安全、可扩展的自生成任务与自进化训练。
conclusion: 该工作以可验证合成环境替代不可控真实交互，为智能体安全训练提供基础设施。
---

## Abstract
Training autonomous web agents is fundamentally limited by the environments they learn from: real-world websites are unsafe to explore, hard to reset, and rarely provide verifiable feedback.
We propose VeriEnv, a framework that treats language models as environment creators, automatically cloning real-world websites into fully executable, verifiable synthetic environments.
By exposing controlled internal access via a Python SDK, VeriEnv enables agents to self-generate tasks with deterministic, programmatically verifiable rewards, eliminating reliance on heuristic or LLM-based judges.
This design decouples agent learning from unsafe real-world interaction while enabling scalable self-evolution through environment expansion.
Through experiments on web agent benchmarks, we show that agents trained with VeriEnv generalize to unseen websites, achieve site-specific mastery through self-evolving training, and benefit from scaling the number of training environments.

---

## 论文详细总结（自动生成）

# 论文总结：Safe and Scalable Web Agent Learning via Recreated Websites

> **说明**：本次抓取到的 PDF 正文被 OpenReview 的验证码页面拦截，仅成功获取到论文元数据与摘要（Abstract/TLDR）。因此以下总结中，第 1、2、6 部分可基于摘要给出较完整信息；第 3、4、5 部分（数据集、基线、算力、实验组数）无法从正文核实，已明确标注为“原文未获取/待核实”，不作臆测。

---

## 1. 核心问题与整体含义

- **研究背景**：训练自主网页智能体（web agents）的根本瓶颈在于训练环境本身。真实网站存在三重缺陷：
  - **不安全**：探索过程会触发真实副作用（下单、发送消息、修改账户状态等），无法承受试错成本；
  - **难以重置**：真实网站状态不可回滚，难以支撑大规模重复采样；
  - **缺少可验证反馈**：几乎没有确定性的成功判定信号，只能依赖启发式规则或 LLM-as-a-judge 来打分。
- **整体含义**：论文把“环境”而非“策略”当作可规模化扩展的对象——认为智能体能力的上限受制于环境供给，因此提出把环境构建本身交给语言模型，从而将“与不可控的真实世界交互”替换为“在可控、可验证的合成环境中学习”。这是一项面向智能体安全训练与可扩展自我进化（self-evolution）的**基础设施型**工作。

---

## 2. 方法论：VeriEnv 框架

### 核心思想
- **把语言模型当作“环境创建者”（environment creator）**：自动将真实网站克隆（clone）为**完全可执行、可验证的合成环境**，而非仅做静态轨迹录制或页面快照。
- **用确定性程序化奖励替代主观评判**：通过暴露受控的内部状态访问，让奖励可以由程序精确计算，从而摆脱启发式奖励与 LLM 裁判。

### 关键技术细节（基于摘要与 TLDR）
- **网站克隆/重建**：将真实网站重建为可运行的本地副本，保留其功能语义（表单、状态变更、导航等），使智能体能在其中真实执行动作。
- **Python SDK 暴露受控内部访问**：为智能体/评测器提供对环境中内部状态（如数据库、页面状态）的受控读写接口，这是实现可验证性的关键机制。
- **任务自生成（self-generated tasks）**：智能体或环境可在重建站点上自行构造任务实例，无需人工标注任务与轨迹。
- **确定性程序化奖励（deterministic programmatic rewards）**：奖励由 SDK 查询的环境真实状态直接判定，消除奖励噪声与裁判偏差。
- **环境扩展驱动的自进化**：新增/扩展重建网站即可扩大训练环境池，使“环境规模”成为可增长的训练信号，支持站点特定（site-specific）能力的自我提升。

### 算法流程（文字描述）
1. 选取目标真实网站 → 2. LLM 将其重建为可执行合成环境 → 3. 通过 Python SDK 注册可访问的内部状态与判定接口 → 4. 环境自生成任务并执行 → 5. 依据程序化奖励完成验证与打分 → 6. 智能体更新策略，并可通过增加环境数量持续扩展训练分布。

---

## 3. 实验设计

- **数据集 / 场景**：摘要仅表述为“在网页智能体基准（web agent benchmarks）上实验”，**具体基准名称、网站集合、任务规模在可获取文本中未出现**。
- **对比方法**：未获取。仅能从摘要推断其对比维度包括：
  - 与依赖**启发式奖励**或**LLM-as-a-judge** 的奖励方式对比；
  - 训练后**向未见网站（unseen websites）的泛化**表现；
  - **自进化训练**带来的站点特定能力提升；
  - **训练环境数量扩展**（scaling number of training environments）带来的收益。
- 结论：实验设计的三条主线（泛化性 / 自进化 / 环境规模扩展）在摘要中清晰可见，但基线构成、指标定义与具体数值需查阅正文。

---

## 4. 资源与算力

- **可获取文本中未提及任何算力信息**：没有 GPU 型号/数量、训练时长、环境重建成本（每站点所需的 LLM 调用量）、并行环境数等描述。
- 需特别指出：对于此类“用 LLM 批量克隆网站”的工作，**环境构建成本（token 消耗、重建成功率、单站点耗时）本身是关键可行性指标**，正文是否报告该项无法核实，建议读者重点关注。
- 因此本项**无法总结**，标注为“原文未说明（正文未获取）”。

---

## 5. 实验数量与充分性

- **可统计的实验组数无法确定**：由于正文缺失，无法清点数据集数量、消融实验数量、基线数量与随机种子重复次数。
- 从摘要可确认的**实验维度**至少有：
  - 主实验：VeriEnv 训练的智能体在网页智能体基准上的表现；
  - 泛化实验：迁移至未见网站；
  - 自进化实验：站点特定能力随训练迭代提升；
  - 规模实验：训练环境数量的 scaling 曲线。
- **充分性评估（基于可获取信息）**：
  - *覆盖面上*，四条实验主线覆盖了“安全性/泛化性/可扩展性”三大主张，逻辑闭环较完整；
  - *潜在客观性风险*：论文的核心主张是“程序化奖励优于 LLM 裁判”，但**最终评测若仍依赖真实网站或 LLM 裁判**，则评测端与训练端的奖励一致性、以及是否存在“对自身奖励函数的过拟合”需要专门验证；此外，克隆环境与真实网站之间的**保真度（fidelity）**若缺乏独立度量，则“泛化到真实网站”的结论强度会受限。
  - 以上均为待核实的关注点，**不构成对论文的否定判断**。

---

## 6. 主要结论与发现

1. **可行替代**：以可验证的合成环境替代不可控的真实网站交互，在网页智能体任务上是可行的，且无需依赖启发式或 LLM 裁判。
2. **可泛化**：用 VeriEnv 训练的智能体能够**泛化到未见过的网站**，说明重建环境并非只记住特定站点。
3. **可自进化**：通过自生成任务与程序化奖励的循环，智能体可获得**站点特定的精通（site-specific mastery）**，即自我进化训练有效。
4. **可规模化**：**增加训练环境数量能带来性能收益**，验证了“环境扩展”作为能力增长路径的有效性。
5. **安全性**：整个训练过程与不安全的真实世界交互解耦，为智能体安全训练提供了基础设施层面的保障。

---

## 7. 优点

- **问题定位精准**：把瓶颈归因于“环境供给”而非模型规模，切中网页智能体研究长期被忽视的基础设施痛点（不可重置、不可验证、不安全）。
- **奖励可验证性设计**：用 Python SDK 暴露受控内部状态、以确定性程序判定奖励，从根本上消除 LLM 裁判的成本、噪声与偏差问题，提升实验可复现性。
- **自生成任务闭环**：无需人工标注任务与轨迹，具备自我扩张的数据飞轮潜力，符合可扩展自我进化的趋势。
- **环境即资源**：环境数量成为可调的增长维度，给出了一条清晰的能力 scaling 路径。
- **安全与能力对齐**：在提升性能的同时规避真实世界副作用风险，兼具研究价值与落地合规性。
- **基础设施属性**：框架（framework）定位清晰，若开源/可复用，对社区有工具性贡献。

---

## 8. 不足与局限

- **真实世界保真度**：克隆网站与真实网站在动态内容、异步状态、登录/支付等复杂机制上的差异，可能造成 sim-to-real 差距；“泛化到未见网站”是否等同于“泛化到真实网站”，需要明确区分与证据支撑。
- **环境构建成本与覆盖率**：LLM 自动重建站点的成功率、单站点成本、对复杂站点（需后端逻辑、多页面状态机）的可扩展性在摘要中未体现，可能限制框架的实际适用范围。
- **奖励设计的安全性依赖**：程序化奖励的可验证性建立在“环境内部状态可被正确建模”的假设上；若重建环境本身存在实现偏差，则奖励会系统性地错误，且这种错误难以被察觉。
- **评测端的独立性问题**：若最终评估仍依赖 LLM 裁判或真实网站，可能与“消除 LLM 裁判”的动机形成张力，需关注评测协议的中立性。
- **安全边界未完全封闭**：训练虽与真实世界解耦，但重建站点通常来自真实网站抓取，涉及数据来源合规、网站条款与隐私内容（如用户数据）等法律/伦理风险，摘要未涉及。
- **信息可核实性不足（本次抓取限制）**：由于 PDF 正文被验证码拦截，本文的**算力开销、数据集细节、基线对比、消融实验完整度**均无法核实，上述评估仅基于摘要与元数据，建议获取正文后补充。

---

（完）
