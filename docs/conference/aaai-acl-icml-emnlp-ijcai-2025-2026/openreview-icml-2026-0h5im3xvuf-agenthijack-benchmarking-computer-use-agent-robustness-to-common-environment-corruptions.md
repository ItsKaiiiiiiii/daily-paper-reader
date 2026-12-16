---
title: "AgentHijack: Benchmarking Computer Use Agent Robustness to Common Environment Corruptions"
title_zh: AgentHijack：评测计算机使用智能体对常见环境损坏的鲁棒性
authors: "Jingwei Sun, Jianing Zhu, Yuanyi Li, Tongliang Liu, Xia HU, Bo Han"
date: 2026-04-30
pdf: "https://openreview.net/pdf/f84044826146bada20f3a545c79c9b42e8939d59.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 评估自主计算机使用智能体鲁棒性的基准
tldr: 现有计算机使用智能体多在理想环境中被评测，但真实执行环境常出现弹窗、分辨率变化和竞争应用等干扰。作者提出AgentHijack基准，构造9种可配置的常见环境损坏，模拟无对抗意图的动态不确定性，并在多种桌面任务上评测多模态大模型智能体。实验揭示了智能体在感知与控制环节的脆弱性，为自主智能体的鲁棒性与可靠性评估提供了可复用的评测框架。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 真实执行环境存在弹窗、分辨率变化等干扰，现有评测缺乏对计算机使用智能体鲁棒性的系统度量。
method: 提出AgentHijack基准，引入9种可配置的常见环境损坏，在多种桌面任务上评测多模态大模型驱动的智能体。
result: 实验显示环境损坏会显著破坏智能体的感知与控制流程，暴露出自主智能体在真实场景中的脆弱性。
conclusion: 该基准为智能体鲁棒性提供了标准化评测手段，有助于推动更可靠的自主智能体系统设计。
---

## Abstract
Autonomous computer use agents that powered by multimodal large language models (MLLMs) are emerging as capable assistants for completing complex digital workflows. However, real-world execution environments are far from ideal: pop-ups, resolution changes, and competing applications frequently interfere with agent perception and control. We introduce AgentHijack, a benchmark designed to evaluate the robustness of computer-use agents under common corruptions, where the uncertainties in dynamic environment disrupt the execution flow without direct adversarial intent. Specifically, AgentHijack introduces 9 configurable common corruptions to replicate realistic imperfect scenarios. We evaluate a variety of desktop tasks that utilize MLLM-based agents and discover that even minor instances of corruption can result in substantial performance degradation, which emphasizes the fragility of agents and underscores the necessity of robustness evaluation. Afterward, we propose AgentHijack-Agent, a framework that integrates an action generator with enhanced grounding capabilities and an onlooker responsible for behavior summarization and environment checking. Extensive experiments validate its effectiveness. Our code, environment, baseline models and data are publicly available at: \url{https://AgentHijack.github.io}.

---

## 论文详细总结（自动生成）

# AgentHijack 论文总结

> **说明**：本次提取到的 PDF 正文受 OpenReview 人机验证（CAPTCHA）拦截，仅获得标题、作者、摘要与结构化元数据。因此，下文关于方法细节、实验规模与算力的描述以摘要和元数据为主要依据；无法核实之处会明确标注为“文中未提供”或“需查阅原文”。

---

## 1. 核心问题与整体含义（研究动机与背景）

- **背景**：由多模态大语言模型（MLLM）驱动的“计算机使用智能体”（Computer-Use Agent）正在成为完成复杂数字工作流的实用助手，能够读取屏幕、定位界面元素并执行点击、输入等操作。
- **核心问题**：现有评测几乎都在“理想环境”中进行，但真实执行环境远非理想，常见干扰包括弹窗、分辨率变化、竞争性应用抢占焦点等；这些干扰没有直接的对抗意图，只是动态环境中的自然不确定性。
- **研究含义**：这类不确定性会打断智能体的感知与控制流程。作者指出，即使是轻微的损坏实例，也会导致性能大幅下降，凸显了现有智能体的**脆弱性**，并说明有必要建立系统化的鲁棒性评测基准。
- **定位**：这项工作主要针对“非对抗性、环境自然扰动”下的鲁棒性度量（区别于传统对抗攻击），为自主智能体的可靠性与安全性评估提供标准化手段。

---

## 2. 方法论

### 2.1 AgentHijack 基准（核心贡献一）

- **核心思想**：构建一个可配置的“环境损坏”注入框架，在桌面任务执行过程中模拟真实世界的不完美场景，从而度量智能体在受扰环境下的任务成功率衰减。
- **关键技术细节**：
  - 引入 **9 种可配置的常见环境损坏（configurable common corruptions）**，覆盖感知层（如分辨率、界面显示变化）与控制层（如弹窗、竞争应用干扰）两类来源。
  - 损坏是**可配置**的，即可以控制类型、强度与触发方式，便于做细粒度的敏感性分析与消融。
  - 设计理念强调**无对抗意图**（without direct adversarial intent）：扰动不针对特定模型进行优化，而是复现真实使用中自然发生的环境噪声。
- **评测对象**：在多种桌面任务上评测由 MLLM 驱动的智能体，覆盖“感知—定位—动作”的完整闭环。

### 2.2 AgentHijack-Agent（核心贡献二）

- **核心思想**：针对上述脆弱性，提出一个增强鲁棒性的智能体框架，通过“执行 + 监督”的双通道设计缓解环境损坏带来的执行流中断。
- **关键组件**（摘要中明确提到两大部分）：
  1. **动作生成器（action generator）**：并引入**增强的 grounding（定位）能力**，提升在界面变化、分辨率扰动下对目标元素的识别与定位精度。
  2. **观察者（onlooker）**：负责**行为摘要（behavior summarization）**与**环境检查（environment checking）**，即持续复核当前环境状态与已执行动作，检测并纠正因干扰导致的偏离。
- **算法流程（文字化描述）**：
  - 循环执行：环境观测 → 观察者进行状态检查与历史行为摘要 → 动作生成器在增强 grounding 支持下产出下一步动作 → 执行 → 观察者复核是否出现异常（如弹窗遮挡、焦点被抢占）并触发修正。
- **公式/伪代码**：摘要与元数据中**未给出具体公式或算法伪代码**，需查阅原文获取形式化定义。

---

## 3. 实验设计

- **数据集 / 场景**：
  - 使用**多种桌面任务（a variety of desktop tasks）**，任务形式为需要多步交互的数字工作流。
  - 具体任务集合、任务数量、底层环境（如具体操作系统/虚拟机配置）在摘要中**未列明**。
- **Benchmark 构成**：
  - 基准本体 = 9 种可配置环境损坏 × 桌面任务集合；
  - 提供**公开的代码、环境、基线模型与数据**（https://AgentHijack.github.io），具备可复现性。
- **对比方法**：
  - 评测了“a variety of MLLM-based agents”，即多种由不同多模态大模型驱动的智能体作为基线；
  - 将 **AgentHijack-Agent** 与这些基线在相同损坏条件下对比；
  - 具体的基线模型名称、参数量、提示/框架差异**摘要未提供**。

---

## 4. 资源与算力

- **摘要与元数据中未提及**任何算力信息（GPU 型号、数量、训练时长、推理开销等）。
- 需注意：本文属于**评测基准类工作**，主要开销通常来自大规模推理/环境交互（而非模型训练），但原文是否给出具体推理预算与硬件配置，需查阅正文的 “Experiments / Setup” 章节确认。
- **结论**：本次可获取的信息中，算力与成本细节缺失，无法核实。

---

## 5. 实验数量与充分性

- **可确认的实验维度**（基于摘要推断）：
  - 主实验：多种桌面任务 × 9 种损坏 × 多个 MLLM 智能体基线；
  - 方法验证：AgentHijack-Agent 在相同基准上的有效性实验；
  - 可能包含按损坏类型/强度分组的细粒度分析（因损坏“可配置”，天然支持此类分析）。
- **实验组数的具体数字无法确认**（原文未在摘要中给出）。
- **充分性评估（基于元数据）**：
  - *优点*：多任务 × 多损坏 × 多基线的交叉设计覆盖面较广；代码、环境与数据公开，便于第三方复核，符合客观与公平的基本要求。
  - *需谨慎之处*：摘要未说明是否报告方差/多次重复的置信区间、是否控制随机性、损坏强度是否做系统扫描。若缺少这些，鲁棒性结论的稳健性可能被质疑。
  - **建议**：以正文的消融实验章节（损坏类型逐一移除、组件逐一移除、强度梯度扫描）为准来判断充分性；本次无法核实。

---

## 6. 主要结论与发现

- **核心发现**：即便**轻微的损坏实例**也会造成**显著的性能下降**，说明现有计算机使用智能体在“感知—定位—控制”链条上存在系统性脆弱点。
- **脆弱性来源**：环境不确定性会打断执行流，导致动作序列偏离目标（即标题所暗示的 “hijack” 现象——执行流被环境噪声劫持）。
- **方法有效性**：AgentHijack-Agent 通过“增强 grounding + 观察者复核”的组合，在受扰环境下取得有效性验证（具体提升幅度需查原文表格）。
- **更广泛意义**：鲁棒性评测应成为自主智能体部署前的标准环节；该基准提供了可复用的评测框架，有助于推动更可靠的系统设计。

---

## 7. 优点

- **问题选择有价值**：针对的是“非对抗、自然发生”的环境不确定性，比对抗攻击更贴近真实部署场景，填补了评测空白。
- **基准可配置性强**：9 种损坏可配置，支持强度/类型级别的细粒度归因分析，而非仅给出一个总体分数。
- **评测维度闭环**：同时覆盖感知（分辨率、显示变化）与控制（弹窗、竞争应用）两个层面，符合智能体“看—想—做”的实际失效模式。
- **兼顾“诊断 + 缓解”**：不仅暴露问题，还提出 AgentHijack-Agent 作为参考解法，提升工作的完整度。
- **可复现性好**：代码、环境、基线模型与数据全部公开。
- **元数据/评审认可**：ICML-2026 接收，评分 7.0，说明基准设计的贡献得到同行肯定。

---

## 8. 不足与局限

- **信息缺口（本次可获取性局限）**：正文未能读取，因此无法核实算力规模、实验组数、统计显著性、基线实现细节等关键信息。
- **环境覆盖的局限风险**：桌面任务通常依赖特定操作系统与 GUI 栈，损坏定义可能绑定具体平台（如仅覆盖某类桌面环境）；对移动端、Web-only、命令行等场景的外推性存疑。
- **“非对抗”设定的边界**：不含对抗意图的扰动虽然更真实，但可能低估了在真实部署中同时存在**对抗性**干扰（如恶意弹窗、钓鱼界面）时的风险，评测覆盖范围需与安全威胁模型区分开。
- **配置化带来的主观性**：损坏的“类型清单”和“强度档位”由作者设计，可能无法穷尽真实世界的长尾噪声，存在设计者偏差（designer bias）。
- **成功率指标单一性风险**：若主要依赖任务成功率作为指标，可能掩盖“部分完成”“缓慢恢复”等中间行为差异；建议结合步骤级指标与恢复能力度量（需查原文是否已如此设计）。
- **AgentHijack-Agent 的代价**：引入 onlooker 的检查与摘要环节通常会带来额外的推理调用与延迟开销，摘要未说明其效率成本与失败案例分析，实际部署时可能面临性能—鲁棒性权衡。
- **应用限制**：基准结论主要适用于当前一代 MLLM 智能体，随着模型与 grounding 能力提升，损坏难度需持续校准，否则可能出现“基准饱和”。

（完）
