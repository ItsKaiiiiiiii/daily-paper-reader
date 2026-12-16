---
title: "AgentAsk: Multi-Agent Systems Need to Ask"
title_zh: AgentAsk：多智能体系统需要提问
authors: "Bohan Lin, Kuo Yang, Zelin Tan, Yingchuan Lai, Chen Zhang, Guibin Zhang, Xinlei Yu, Miao Yu, Xu Wang, Yudong Zhang, Yang Wang"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.acl-long.1294.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 多智能体边级错误分类与可靠性干预
tldr: 多智能体系统常因智能体间消息交接的错误传播而无法稳定超过强单智能体基线。本文系统分析此类失败，提出边级错误分类体系，归纳数据缺口、信号损坏、指称漂移和能力缺口四类主要错误。基于该分类设计轻量澄清模块 AgentAsk，在关键交接点施加最小化提问以阻断级联错误。研究为多智能体系统的可靠性诊断与质量保障提供了细粒度分析框架和干预手段。
source: ACL-2026-Long
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1294/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 797, \"height\": 444, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1294/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 806, \"height\": 349, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1294/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1648, \"height\": 690, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1294/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1665, \"height\": 534, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1294/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 809, \"height\": 660, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1294/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1407, \"height\": 1060, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1294/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 364, \"height\": 431, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 825, \"height\": 485, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1651, \"height\": 737, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 820, \"height\": 352, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1622, \"height\": 737, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1653, \"height\": 382, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1652, \"height\": 382, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 1654, \"height\": 385, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 1656, \"height\": 777, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1324, \"height\": 606, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 1625, \"height\": 2348, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 1644, \"height\": 2146, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 1646, \"height\": 1877, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 1683, \"height\": 2405, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1294/table-014.webp\", \"caption\": \"\", \"page\": 0, \"index\": 14, \"width\": 1647, \"height\": 1435, \"label\": \"Table\"}]"
motivation: 多智能体系统因消息交接错误传播而难以稳定优于单智能体基线，亟需定位失败来源。
method: 论文构建边级错误分类体系，并提出轻量澄清模块 AgentAsk 在关键交接点进行最小化提问干预。
result: 实证分析识别数据缺口、信号损坏、指称漂移与能力缺口四类主要错误，并验证澄清干预可抑制级联错误。
conclusion: 为多智能体系统的可靠性诊断与质量控制提供了细粒度错误分类和可操作的干预思路。
---

## Abstract
Multi-agent systems (MAS) built on large language models promise improved problem-solving through collaboration, yet they often fail to consistently outperform strong single-agent baselines due to error propagation at inter-agent message handoffs. In this work, we conduct a systematic empirical analysis of such failures and introduce an edge-level error taxonomy that identifies four dominant error types: Data Gap, Signal Corruption, Referential Drift, and Capability Gap, as primary sources of failure in multi-agent interactions. Building on this taxonomy, we propose AgentAsk, a lightweight clarification module designed to intervene at the edge level in MAS to prevent cascading errors. The module operates by strategically applying minimal clarifications at critical points within the system, improving the accuracy and efficiency of the overall task. AgentAsk is trained to balance the trade-offs between clarification cost, latency, and accuracy, while it is also architecture-agnostic and can be easily integrated into existing systems. Evaluated across five benchmarks, AgentAsk consistently improves accuracy by up to 4.69%, while keeping latency and extra costs below 10% compared to baseline MAS, showcasing its high efficiency and minimal overhead. The code is available at https://anonymous.4open.science/r/AgentAsk-3432.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：基于 LLM 的多智能体系统（MAS）理论上可通过角色分工与协作提升复杂任务求解能力，但实践中常无法稳定超过强单智能体基线。论文认为关键原因是**智能体间消息交接（edge）上的错误传播与级联放大**：上游遗漏、误解或错误中间结果会沿消息链传递并累积为系统级失败。
- **整体含义**：论文将 MAS 可靠性问题从“全局架构/工作流优化”转向“**边级干预**”，即把每一次智能体到智能体的消息交接视为潜在失败点，通过最小化、局部化的澄清提问阻断级联错误。
- **核心贡献定位**：
  - 提出面向 MAS 消息交接的**边级错误分类体系**：Data Gap（数据缺口）、Signal Corruption（信号损坏）、Referential Drift（指称漂移）、Capability Gap（能力缺口）。
  - 基于该分类提出轻量、即插即用、架构无关的澄清模块 **AgentAsk**。
  - 在多个框架与基准上验证其以较低延迟和额外成本提升任务准确率。

## 2. 方法论

### 2.1 核心思想

- **边级错误分类**：通过对 824 条执行日志进行人工标注，将交接错误归为四类：
  - **Data Gap**：缺失边界条件、字段、范围、格式等必要信息，下游需猜测。
  - **Signal Corruption**：中间值、单位、结构、索引等错误被当作事实继续传播。
  - **Referential Drift**：代词、变量名、符号、索引在不同轮次中指向不一致。
  - **Capability Gap**：当前接收角色缺乏完成该子任务的能力或工具，需要重路由或请求合适角色。
- **设计原则**：在消息交接处检查缺失、歧义、损坏或角色错配；若发现问题，尽量在源头用**最小澄清**修复；控制提问次数、长度与成本。
- **模块定位**：AgentAsk 不改变原 MAS 编排，仅在边级决定“是否问、问谁、问什么”。

### 2.2 形式化建模

- 将多智能体协作建模为有向交互图上的消息交接序列。每个边级状态为  
  \(x_t=(x_t^{in}, u_t, v_t, m_t, h_t)\)，包括用户查询/子目标、发送方、接收方、消息和局部交互上下文。
- 控制器动作为  
  \(a_t=(z_t,\tilde v_t,q_t)\)：\(z_t\) 为是否提问的二元门控，\(\tilde v_t\) 为被询问的智能体，\(q_t\) 为澄清问题。
- 策略分解为：先决定是否提问，若提问再决定问谁与问什么。
- 优化目标为在澄清成本约束下最大化任务效用：  
  \(\max_\theta \mathbb{E}[U(\tau)]\)，约束 \(\mathbb{E}[C(\tau)]\le B\)，其中 \(U\) 衡量任务成功，\(C\) 衡量澄清带来的 token/延迟成本。

### 2.3 两阶段训练流程

- **阶段一：从示范中学习澄清（SFT 冷启动）**
  - 从历史 MAS 执行日志中抽取边级上下文 \(x_i\)，由强教师模型生成标签 \(y_i=(t_i,v_i,q_i)\)，其中 \(t_i\) 为错误类型或 NONE，\(v_i\) 为询问对象，\(q_i\) 为澄清问题。
  - 训练损失包括：是否提问/类型预测损失 \(L_{type}\)，以及在需要提问时的询问对象与问题生成损失 \(L_{ask}\)；总损失为  
    \(L_{Total}=L_{type}+\lambda_{ask}L_{ask}\)。
  - 目标是让轻量控制器获得结构化“何时问、问谁、问什么”的冷启动能力。

- **阶段二：强化学习优化（E-GRPO）**
  - 在 SFT 基础上，用强化学习适配成本—准确率权衡，并学习“何时不问”。
  - **奖励设计**：
    - 有效性奖励 \(r_t^{eff}\)：若提问后下游不再需要澄清则 +1；若提问后仍需澄清则 -1；不提问为 0。
    - 简洁性/稀疏性惩罚 \(r_t^{par}\)：基于滑动计数 \(c_t\)，对过多提问施加惩罚。
    - 格式奖励 \(r_t^{fmt}\)：鼓励输出格式稳定、简短。
    - 边级奖励 \(r_t^{edge}=\alpha_{eff}r_t^{eff}+r_t^{par}+r_t^{fmt}\)，并叠加终端任务成功奖励 \(R=\alpha_{ans}s\)。
  - **E-GRPO**：在 GRPO 基础上引入“渐进式全局信用”机制。局部优势 \(A_t^{loc}=r_t^{edge}\)，全局优势 \(A_t^{glob}=w_t(R-b)\)，其中权重 \(w_t\) 随训练逐渐增大；同时使用裁剪比率和参考策略 KL 正则，避免过早被局部奖励困住，并逐步让边级决策对齐最终任务成功。
  - 训练伪代码显示：先构建边级语料，再做监督微调，最后进行带预算约束的 RL 优化。

### 2.4 推理/干预流程

- 在每个消息交接处，AgentAsk 读取边级局部状态，判断是否存在四类风险。
- 若需要澄清，则向合适的上游/相关智能体发出一个简短、具体的问题；收到回复后修正交接消息，再允许消息继续传递。
- 若无需澄清，则直接放行。提示词中明确要求输出 JSON，包含错误类型、询问对象和问题；NONE 时问题为空。

## 3. 实验设计

### 3.1 数据集与任务场景

- 五个公开基准，覆盖三类任务：
  - **数学推理**：GSM8K、MATH。
  - **通用知识问答**：MMLU。
  - **代码生成**：HumanEval、MBPP。
- 指标：GSM8K、MATH、MMLU 报告准确率；HumanEval、MBPP 报告 Pass@1。

### 3.2 基线与对比方法

- **单模型提示方法**：IO、CoT、Self-Refine。
- **四种代表性 MAS 框架**：
  - GPTSwarm
  - AFlow
  - MaAS
  - MasRouter
- 每个框架设置三种条件以隔离澄清模块作用：
  - **origin**：原框架公开实现。
  - **+GPT-5**：用 GPT-5 作为强澄清器，作为边级澄清范式的近似上界。
  - **+AgentAsk**：插入轻量 AgentAsk 模块。
- 执行器 LLM 为 **GPT-4o-mini-0718**；AgentAsk 主骨干为 **Qwen-3-4B**，并消融 **Llama-3.2-3B**。
- 延迟与额外成本以 origin 框架为 100 进行归一化比较。

### 3.3 主要实验组

- **RQ1 有效性**：在四个框架、五个基准上比较 origin、+GPT-5、+AgentAsk；附录还报告不同随机种子与温度设置下的结果。
- **RQ2 效率**：以 MasRouter@GSM8K 为主，比较不同澄清器类型、训练阶段和骨干模型的准确率—延迟—额外成本权衡；附录给出跨框架、跨数据集的分解。
- **RQ3 消融与稳健性**：
  - 去除 \(r^{par}\)、\(r^{eff}\)、\(r^{fmt}\) 等奖励组件。
  - 仅用终端奖励 \(R\) 的变体。
  - 比较 PPO、GRPO 与 E-GRPO。
  - 分析滑动窗口长度 \(H\) 与简洁性惩罚权重 \(\lambda_{sw}\) 的敏感性。
- **RQ4 分类机制分析**：统计不同数据集上的错误类型分布与 Resolved@Edge，即一次澄清后不再需要进一步干预的比例。
- **案例研究**：附录给出四类错误的真实 trace，包括原始消息、AgentAsk 提问与修正后消息。

## 4. 资源与算力

- 论文**未明确报告**使用的 GPU 型号、数量、训练时长、总训练 token 数或具体算力开销。
- 仅提到实验、模拟和模型训练在“CAS 的 robotic AI-Scientist 平台”上完成；致谢中列出基金支持。
- 因此，从论文正文无法复现其训练算力预算，也无法判断训练成本与环境影响。这一点属于可复现性信息不足。

## 5. 实验数量与充分性

- **实验规模较大**：
  - 主表覆盖 4 个 MAS 框架 × 5 个基准 × 3 种设置。
  - 附录包含跨框架、跨数据集的效率分解、不同骨干模型、SFT/RL 阶段对比、奖励消融、PPO/GRPO/E-GRPO 对比、随机种子/温度稳健性、参数敏感性分析与案例研究。
- **充分性**：
  - 对“边级澄清是否有效”“成本是否可控”“各奖励组件是否必要”“错误类型是否可解释”均有较系统的实验支撑。
  - 进行了跨框架迁移式集成实验，说明模块具有一定即插即用性。
- **客观性与公平性**：
  - 主要比较在固定编排下进行，origin、+GPT-5、+AgentAsk 使用相同任务与框架，控制较好。
  - 报告了部分标准差，但部分效率结果和附录结果未充分展示多次运行的方差。
  - +GPT-5 是强模型上界，与 4B 级 AgentAsk 的对比能说明效率优势，但并非同容量公平比较。
  - 教师模型生成 SFT 标签，可能引入教师偏差；论文未详细量化教师质量对结果的影响。
- **覆盖边界**：
  - 任务集中在数学、知识 QA、代码生成，缺少开放域多轮对话、真实工具调用、长程规划、多模态、人机协作等场景。
  - 错误类型统计在正文与 RQ4 处存在数值口径差异：正文标注语料中 Data Gap 29.1%、Referential Drift 27.3%、Signal Corruption 36.8%、Capability Gap 6.8%；RQ4 又报告 DG 36.8%、SC 30.9%、RD 20.7%、CG 11.6%。论文未充分解释两者是否来自不同统计口径，需谨慎解读。

## 6. 主要结论与发现

- **边级澄清能稳定提升 MAS 性能**：在固定编排下，+AgentAsk 在四个框架、五个基准上均带来提升，框架级平均提升约 **+3.29 至 +3.45 个百分点**；+GPT-5 上界提升约 **+4.40 至 +4.69 个百分点**。
- **轻量模块可回收大部分上界收益**：以 MasRouter@GSM8K 为例，AgentAsk（Qwen-3-4B，E-GRPO）达到 **94.86** 准确率，延迟 108、额外成本 4.9；+GPT-5 为 **95.10**，但延迟 129、额外成本 34.0。AgentAsk 以显著更低开销接近强澄清器。
- **RL 优于仅 SFT**：同一骨干下，E-GRPO 相比 SFT 通常进一步提升准确率，并控制延迟/成本；Llama-3.2-3B 与 Qwen-3-4B 均呈现类似趋势。
- **奖励组件均有必要**：去除简洁性惩罚、有效性奖励或格式奖励会导致准确率下降或延迟/成本上升；仅使用终端奖励 \(R\) 的效果较差。
- **E-GRPO 优于 PPO/GRPO**：在多个基准上，AgentAsk 的 E-GRPO 训练整体优于 PPO 与普通 GRPO。
- **不同错误类型的可修复性不同**：
  - Data Gap 与 Signal Corruption 更常见且更易通过一次澄清解决，Resolved@Edge 分别约 **82.5%** 与 **75.4%**。
  - Referential Drift 与 Capability Gap 更难，Resolved@Edge 分别约 **58.3%** 与 **49.5%**。
  - 因此 AgentAsk 对简单边级错误效果更好，对涉及深层幻觉或角色能力错配的错误提升有限。

## 7. 优点

- **问题视角清晰**：将 MAS 失败归因于消息交接处的级联错误，提出“边级干预”这一细粒度、可操作的分析框架。
- **分类体系有实证基础**：基于 824 条日志、多轮人工标注与 Fleiss’ Kappa=0.84 的标注一致性，四类错误具有较强解释力。
- **方法轻量且架构无关**：AgentAsk 不改变原 MAS 工作流，可作为插件接入多种框架，适合实际系统集成。
- **训练目标兼顾准确率与成本**：通过 SFT + E-GRPO、稀疏性惩罚、格式奖励和预算约束，显式建模“何时不该问”。
- **实验矩阵较完整**：覆盖多框架、多任务、多骨干、多训练阶段、奖励消融、RL 算法对比与参数敏感性。
- **案例研究具体**：附录给出 Data Gap、Signal Corruption、Referential Drift、Capability Gap 的真实修正示例，增强方法可解释性。
- **效率优势明显**：在接近强澄清器准确率的同时，延迟与额外成本显著更低，具有实际部署吸引力。

## 8. 不足与局限

- **无法解决智能体内部固有错误**：论文承认 AgentAsk 只能修复交接层面的信息问题，无法消除单个 LLM 的幻觉、推理缺陷或知识错误。
- **对复杂错误类型效果有限**：Referential Drift 与 Capability Gap 的一次澄清解决率明显较低，尤其涉及深层语义绑定或角色能力错配时提升有限。
- **任务与场景覆盖有限**：仅在数学、MMLU、代码生成五基准上验证，缺少开放域、多轮工具使用、长程任务、多模态、真实人机协作等场景。
- **错误分布统计口径存在不一致**：正文标注语料与 RQ4 的错误类型比例不同，可能影响对错误主导类型的解读，论文解释不足。
- **训练依赖教师模型与日志质量**：SFT 标签由强教师模型生成，可能继承教师偏差；日志来源、教师模型细节与标注流程的完整复现信息有限。
- **算力与训练成本未报告**：未给出 GPU 型号、数量、训练时长、token 消耗等，影响可复

现性与环境成本评估。

- **对比基线仍有改进空间**：论文未与专门的验证器、批评者、路由或澄清式方法进行直接比较；+GPT-5 是强模型上界，而非同容量公平基线，因此“轻量模块回收上界收益”的结论仍需在更严格对照下检验。
- **错误检测性能缺少细粒度报告**：虽然给出了四类错误分布与 Resolved@Edge，但未单独报告控制器对 Data Gap、Signal Corruption、Referential Drift、Capability Gap 的检测 precision/recall/F1，也未量化误报、漏报分别带来的成本与准确率损失。
- **在线干预可能引入新风险**：澄清提问本身可能包含错误假设，或改变原 MAS 的上下文与角色状态；论文对“错误澄清导致新噪声”“过度澄清拖慢任务”的失败案例分析不足。
- **成本度量偏相对化**：延迟与额外成本主要以 origin=100 归一化呈现，缺少绝对 token 数、美元成本、端到端时延与峰值并发开销，实际部署时难以直接换算。
- **安全与隐私讨论不足**：边级消息可能包含敏感信息，澄清提问可能扩大信息暴露面；论文未讨论权限控制、日志脱敏、对抗性消息注入等风险。
- **泛化边界仍较窄**：未验证多语言、不同模型规模、真实工具调用、长程多轮任务与多模态场景；教师模型与日志来源的细节也不足以支持完全独立复现。

## 9. 总体评价

论文的核心价值在于把多智能体系统的可靠性问题细化为“消息交接边上的错误传播”，并给出可操作的四类错误分类与轻量澄清模块。方法设计兼顾准确率与成本，实验覆盖多框架、多任务、多骨干与多训练阶段，证据较系统地支持“边级澄清在受控基准上有效且相对高效”的结论。其局限主要在于场景覆盖、公平基线、错误检测细粒度指标、绝对成本与安全隐私评估不足。总体而言，AgentAsk 更适合作为 MAS 的可靠性增强插件和后续研究基线，而非已经充分验证的通用解决方案。

（完）
