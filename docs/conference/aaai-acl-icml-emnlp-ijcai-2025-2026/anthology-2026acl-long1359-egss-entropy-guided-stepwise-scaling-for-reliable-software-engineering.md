---
title: "EGSS: Entropy-guided Stepwise Scaling for Reliable Software Engineering"
title_zh: EGSS：面向可靠软件工程的熵引导逐步扩展
authors: "Chenhui Mao, Yuanting Lei, Zhixiang Wei, Ming Liang, Zhixiang Wang, Jingxuan Xu, Dajun Chen, Wei Jiang, Yong Li"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.acl-long.1359.pdf"
tags: ["query:quality-eng"]
score: 5.0
evidence: 面向智能体软件工程的可靠候选解选择与测试增强
tldr: 智能体测试时扩展在代码生成与缺陷修复上表现优异，但集成规模开销巨大且缺乏可靠的候选解选择机制，限制了实际收益。本文提出熵引导逐步扩展框架EGSS，通过熵引导的自适应搜索与稳健测试套件增强，动态平衡效率与效果。实验表明EGSS在多项软件工程任务上以更低计算开销取得优于大规模集成基线的可靠性能。该工作为智能体软件工程中的候选解质量控制提供了可复用机制。
source: ACL-2026-Long
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1359/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 786, \"height\": 464, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1359/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 788, \"height\": 483, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1359/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1620, \"height\": 942, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1359/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 802, \"height\": 453, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1359/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1644, \"height\": 648, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1359/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 795, \"height\": 264, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 801, \"height\": 237, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 798, \"height\": 573, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 742, \"height\": 731, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1462, \"height\": 398, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 213, \"height\": 297, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 806, \"height\": 350, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 807, \"height\": 250, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 753, \"height\": 247, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 752, \"height\": 236, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 752, \"height\": 237, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 754, \"height\": 239, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 753, \"height\": 241, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 753, \"height\": 247, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-014.webp\", \"caption\": \"\", \"page\": 0, \"index\": 14, \"width\": 755, \"height\": 237, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-015.webp\", \"caption\": \"\", \"page\": 0, \"index\": 15, \"width\": 752, \"height\": 241, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-016.webp\", \"caption\": \"\", \"page\": 0, \"index\": 16, \"width\": 752, \"height\": 241, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-017.webp\", \"caption\": \"\", \"page\": 0, \"index\": 17, \"width\": 753, \"height\": 233, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1359/table-018.webp\", \"caption\": \"\", \"page\": 0, \"index\": 18, \"width\": 752, \"height\": 168, \"label\": \"Table\"}]"
motivation: 智能体测试时扩展在代码生成与缺陷修复上效果显著，但集成规模开销大且缺乏可靠的候选解选择机制，制约实际收益。
method: 提出熵引导逐步扩展框架EGSS，通过熵引导的自适应搜索与测试套件增强，动态平衡计算效率与效果。
result: 实验显示EGSS在多项软件工程任务上以更低开销取得优于大规模集成基线的可靠性能。
conclusion: 该工作提升了智能体软件工程的可靠性与可负担性，为候选解质量控制提供可复用机制。
---

## Abstract
Agentic Test-Time Scaling (TTS) has delivered state-of-the-art (SOTA) performance on complex software engineering tasks such as code generation and bug fixing. However, its practical adoption remains limited due to significant computational overhead, primarily driven by two key challenges: (1) the high cost associated with deploying excessively large ensembles, and (2) the lack of a reliable mechanism for selecting the optimal candidate solution—ultimately constraining the performance gains that can be realized. To address these challenges, we propose Entropy-Guided Stepwise Scaling (EGSS), a novel TTS framework that dynamically balances efficiency and effectiveness through entropy-guided adaptive search and robust test-suite augmentation.Extensive experiments on SWE-Bench-Verified demonstrate that EGSS consistently boosts performance by 5–10% across all evaluated models. Specifically, it increases the resolved ratio of Kimi-K2-Intruct from 63.2% to 72.2%, and GLM-4.6 from 65.8% to 74.6%. Furthermore, when paired with GLM-4.6, EGSS achieves new state-of-the-art among open-source large language models. In addition to these accuracy improvements, EGSS reduces inference-time token usage by over 28% compared to existing TTS methods, achieving simultaneous gains in both effectiveness and computational efficiency.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究动机

- **背景**：智能体测试时扩展（Agentic Test-Time Scaling, TTS）在代码生成、缺陷修复等复杂软件工程任务上表现突出，但实际部署受限于两大瓶颈：
  - **集成规模开销大**：大规模重复采样/集成导致推理成本高、探索冗余。
  - **候选解选择不可靠**：现有方法多依赖终端阶段（post-hoc）排序或多数投票，容易陷入“共识错误”，忽视中间调试信号，难以识别看似合理但实际错误的补丁。
- **核心问题**：能否在自主软件工程（ASE）场景下，设计一种既高效又可靠的 TTS 方法，使计算预算分配到真正高不确定性的决策点，并利用跨轨迹调试证据提升补丁选择可靠性。
- **整体含义**：论文提出 **EGSS（Entropy-guided Stepwise Scaling）**，试图以“熵引导的自适应搜索 + 测试套件整合增强”替代盲目扩大集成规模，在提升解决率的同时降低 token 消耗，为智能体软件工程中的候选解质量控制提供可复用机制。

## 2. 方法论

### 2.1 核心思想

EGSS 是一个两阶段框架：

1. **动态逐步搜索（Dynamic Stepwise Search, DSS）**：利用工具选择熵识别高歧义决策点，仅在这些步骤调用辅助 Judge 进行分支评估和剪枝，避免在低熵常规操作上浪费计算。
2. **测试整合增强（Test Consolidation Augmentation, TCA）**：从多条轨迹中提取调试动作与测试意图，整合为统一可执行测试套件，对候选补丁进行交叉验证，再通过多模型偏好选择与多数投票确定最终补丁。

### 2.2 关键技术细节

- **工具熵定义**：
  - 对当前状态 \(s_t\) 下的动作/工具分布计算  
    \[
    H_{\text{tool}}(a_t|s_t)=-\sum_{a\in A}P(a|s_t)\log P(a|s_t)
    \]
  - 经验分析显示工具熵呈右偏分布，大多数步骤为低熵常规操作，少数长尾步骤对应高不确定性分支。
  - 阈值设为经验分布的 **75 分位数**（约 1.16），仅对高熵步骤触发 Judge 评估。

- **DSS 轨迹评分**：
  - 对部分轨迹 \(\tau_t\) 定义综合得分：
    \[
    S(\tau_t)=\frac{1}{|\tau_t|^\gamma}\sum_{i=0}^{t-1}\left(\log P(a_i|s_i)+\lambda\cdot \mathbf{1}\{i>0\}\cdot J(a_i|\tau_{i-1},s_i)\right)
    \]
  - 其中 \(\log P\) 为基座模型对数似然，\(J(\cdot)\) 为 Judge 评分，\(\lambda\in[0,1]\) 控制二者权重，\(\gamma\ge 0\) 为长度归一化参数。
  - 按得分排序并优先扩展高估计效用分支，保留 top-K 部分路径。

- **Judge 输入与输出**：
  - 输入包括任务描述、当前部分轨迹、评分 rubric、候选动作。
  - 输出结构化 JSON，包含 `critique` 和 `scalar` 分数；论文使用微调 Qwen3-8B 作为 Judge。

- **TCA 四阶段流程**：
  1. **调试动作提取**：从 DSS 生成的轨迹树中收集所有调用调试工具（测试生成/执行等）的节点，构成 \(A_{\text{debug}}\)。
  2. **统一测试套件生成**：由 Test Consolidation Agent 结合 \(A_{\text{debug}}\) 与代码库生成可执行测试套件 \(S\)，覆盖轨迹中的互补测试意图、回归测试与边界用例。
  3. **补丁评估与过滤**：由 Test Evaluation Agent 在隔离环境中执行 \(S\)，计算每个候选补丁的通过率，保留超过阈值 \(\tau\) 的候选。
  4. **偏好选择与投票**：多个 Preference Selector 基于代码库上下文独立选择补丁，最终多数投票得到最优补丁。

- **设计动机中的关键观察**：
  - **工具熵异质性**：不确定性集中在少数长尾决策点，均匀扩展低效。
  - **自我欺骗式调试（Self-Deceptive Debugging）**：在 SWE-Bench-Verified 的 500 个任务中，88.0% 轨迹包含自验证，但其中 35.7% 仍失败，说明单轨迹自验证容易受确认偏差影响。
  - TCA 通过跨轨迹整合测试信号，将碎片化、可能冲突的调试证据转化为统一验证标准。

## 3. 实验设计

- **数据集/基准**：
  - 主要使用 **SWE-Bench-Verified**（500 个任务）。
  - 部分实验报告 **SWE-Bench-Lite**。
- **评价指标**：
  - **Resolved %**：成功生成正确补丁的实例比例。
  - **Oracle**：在生成的 \(N\) 个候选补丁中至少存在一个正确补丁的实例比例，用于衡量候选池上限。
  - **Token usage**：每实例平均 token 消耗，用于成本效率分析。
- **基线与对比方法**：
  - **Single Shot**。
  - **Repeat + Dei Aug**：重复采样 + 扩展的 Deibase/Agent-as-Judge 选择。
  - **Repeat + TCA**、**DSS + Dei Aug**、**DSS + TCA（EGSS）**。
  - 采样策略对比：Repeat vs. DSS。
  - 选择策略对比：Dei Aug、TCA、Test Consolidate Top1、Test Consolidate Top3、随机选择、Oracle 上界。
  - 集成规模：\(K=4,6,8\)。
- **基座模型**：
  - Kimi-K2-Instruct、GLM-4.6、GLM-4.5-Air。
  - 文中还列出 Claude-4-sonnet、Claude-4.5-sonnet 的单次结果作为参照。
- **实验配置**：
  - 生成温度设为 1，逐步 rollout 数为 4。
  - Judge 为微调 Qwen3-8B。
  - TCA 中 Test Consolidation Agent 与 Test Evaluation Agent 使用 Kimi-K2-Instruct。
  - 最终投票模型包括 Kimi-K2-Instruct、GLM-4.6、Qwen3-Coder-480B-A35B-Instruct。
  - 工具集为 MCP 工具，包括文件读写、grep、glob、bash 等。

## 4. 资源与算力

- 论文**未明确报告**所使用的 GPU 型号、数量、训练时长或总计算集群规模。
- 文中提到：
  - Judge 使用“微调 Qwen3-8B”，但未说明微调数据规模、训练算力与时长。
  - 多模型推理、测试执行和投票均涉及额外推理成本，但只报告了 token 消耗，未报告 wall-clock 时间、GPU 小时或环境执行成本。
- 因此，算力可复现性与总成本核算信息不足，需视为论文的一个报告局限。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 主结果：3 个基座模型 × 多种 TTS 方法，固定 \(K=4\)，并报告 SWE-Bench-Verified 与部分 Lite 结果。
  - 采样策略对比：Kimi-K2-Instruct、GLM-4.6、GLM-4.5-Air 在 \(K=4/6/8\) 下比较 Repeat 与 DSS 的 Oracle。
  - 选择策略与集成规模：2 个模型 × \(K=4/6/8\) × 4 种组合（Repeat/DSS × Dei Aug/TCA）。
  - Token 使用分析：图 4 覆盖不同模型、采样策略和集成规模。
  - TCA 消融：随机选择、TC Top1、TC Top3、TCA Full、Oracle 上界，覆盖 2 个模型 × \(K=4/6/8\)。
  - 熵分布统计与阈值分析：均值、中位数、q75、q95、最大值等。
  - 多个案例研究：Judge、Test Consolidation Agent、Preference Selector 的输入输出示例。
- **充分性评价**：
  - 实验覆盖了采样、选择、集成规模、token 成本和组件消融，主实验与消融较系统。
  - 但主要集中在 SWE-Bench-Verified/Lite，任务类型和代码库多样性有限。
  - 未报告多次随机种子、置信区间或显著性检验，结果稳定性证据不足。
  - 摘要与正文数字存在差异：摘要称 Kimi-K2-Instruct 从 63.2% 提升到 72.2%、GLM-4.6 从 65.8% 到 74.6%，并称 token 减少“超过 28%”；正文表 4 中 72.2% 和 74.6% 对应 \(K=8\)，表 6 中 \(K=4\) 相对基线 \(K=8\) 的 token 节省为 38%–42%。这些数字口径不完全一致，需谨慎解读。
- **公平性评价**：
  - 对比方法有一定适配：Deibase 扩展为 Agent-as-Judge，Augment 扩展为多选择器投票。
  - 但 EGSS 额外引入 Judge、Test Consolidation Agent、Test Evaluation Agent 和多模型 Preference Selector，系统复杂度与调用成本高于轻量基线；虽然论文用 token 总量论证净节省，但未充分计入 wall-clock、测试执行和模型调用异构成本。
  - \(K=4\) 与基线 \(K=8\) 的比较是“不同集成预算下的成本—性能权衡”，论文用 token 消耗补充说明，但仍需注意预算口径。

## 6. 主要结论与发现

- EGSS 在 SWE-Bench-Verified 上对多个基座模型均带来约 **5%–10%** 的相对提升。
- 在 \(K=4\) 时，EGSS 达到：
  - Kimi-K2-Instruct：70.6%（SWE-Bench-Verified），61%（Lite）。
  - GLM-4.6：73.8%（Verified），64%（Lite）。
  - GLM-4.5-Air：62.6%。
- 在 \(K=8\) 时，EGSS 达到：
  - Kimi-K2-Instruct：72.2%。
  - GLM-4.6：74.6%，论文称其在开源大模型中达到新的 SOTA。
- **成本效率**：EGSS 在 \(K=4\) 时可优于基线 \(K=8\)；相对基线 \(K=8\)，总 token 消耗降低约 **38%–42%**（GLM-4.6 约 42%，Kimi 约 38%）。
- **DSS 的作用**：相比 Repeat，DSS 提高 Oracle 上限并改善 token 效率。
- **TCA 的作用**：TCA 是主要性能驱动因素；Test Consolidate Top1 显著优于随机选择，TC Top3 接近 Oracle 上界，说明统一测试套件能有效区分正确补丁与“看似合理但错误”的补丁。
- **集成规模稳定性**：TCA 在 \(K\) 增大时表现更稳定，能够利用更大候选池，而部分基线会因噪声增加出现非单调性能。
- **核心启示**：在复杂软件工程任务中，结构化架构复杂度（Judge、测试整合、评估、投票）不是单纯开销，而是实现成本可负担且可靠自主性的必要投资。

## 7. 优点

- **问题定位准确**：同时针对 TTS 的“计算冗余”和“补丁选择不可靠”两大实际瓶颈，动机清晰。
- **熵引导的自适应计算分配**：用工具熵识别高不确定性步骤，仅在高熵点调用 Judge，避免对所有步骤均匀扩展，具有较好的可解释性和工程可操作性。
- **跨轨迹测试整合机制新颖**：TCA 将多条轨迹中的调试信号整合为统一可执行测试套件，而非简单多数投票或终端 LLM-as-Judge，能缓解自我欺骗式调试和共识错误。
- **实验分析较系统**：包含 Oracle 上界、token 消耗、集成规模、采样策略、选择策略和 TCA 组件消融，能够较好拆解性能来源。
- **成本—性能权衡有说服力**：通过减少所需集成规模 \(K\) 来摊销 TCA 固定开销，展示了优于盲目扩大集成的 Pareto 前沿。
- **工程细节充分**：附录给出系统提示、工具列表、Judge rubric、TCA 各 Agent 的输入输出与案例，复现信息较丰富。
- **开源贡献**：提供代码链接，有利于社区复现和后续研究。

## 8. 不足与局限

- **任务覆盖有限**：仅在 SWE-Bench-Verified/Lite 上验证，主要面向缺陷修复；作者也承认未测试特征实现、API 设计等更开放、成功标准更模糊的软件工程任务。
- **算力报告不足**：未说明 GPU 型号、数量、训练时长、总推理成本；Judge 微调细节缺失，难以评估实际部署成本。
- **成本核算不完全**：token 节省是主要效率证据，但未充分报告 wall-clock 延迟、测试执行时间、环境隔离成本和多模型调用的异构成本。
- **实验稳健性证据不足**：未报告多次运行方差、置信区间或显著性检验；部分结果对超参数（熵阈值、\(\lambda\)、\(\gamma\)、通过率阈值 \(\tau\)）的敏感性分析不充分。
- **数字口径不一致**：摘要中的

- **数字口径不一致**：摘要中的提升幅度（如 63.2%→72.2%、65.8%→74.6%）与正文表格中 \(K=8\) 的结果对应，但正文同时强调 \(K=4\) 已具成本优势；token 节省在摘要中表述为“超过 28%”，而表 6 中 \(K=4\) 相对基线 \(K=8\) 的节省为 38%–42%。不同比较基准（同 \(K\) 还是不同 \(K\)、相对哪个基线）未在摘要中充分交代，读者容易误读为同一预算下的直接提升，需结合正文表格谨慎解读。
- **公平比较仍有可商榷之处**：EGSS 引入了微调 Judge、Test Consolidation Agent、Test Evaluation Agent 以及多模型 Preference Selector，系统复杂度和异构调用成本明显高于 Single Shot、Repeat 等轻量基线。论文主要以 token 总量论证净节省，但对模型调用次数、测试执行开销、隔离环境成本和延迟的核算不够完整；此外，用 \(K=4\) 的 EGSS 对比 \(K=8\) 的基线属于不同集成预算下的成本—性能权衡，虽具工程意义，但并非严格的同预算算法比较。
- **对 Judge 与测试整合质量的依赖较强**：DSS 的剪枝效果取决于工具熵阈值和 Judge 评分可靠性；TCA 的效果取决于 Test Consolidation Agent 能否从碎片化调试动作中生成高质量、可执行且不过拟合的测试套件。若 Judge 存在偏差、测试生成遗漏关键边界条件或引入错误断言，可能同时影响搜索方向和最终选择。论文虽给出案例和消融，但对 Judge 错误传播、测试套件误判率及失败模式的分析仍有限。
- **超参数与敏感性分析不足**：熵阈值采用经验 75 分位数，\(\lambda\)、\(\gamma\)、通过率阈值 \(\tau\)、逐步 rollout 数等关键超参数缺少系统敏感性分析；不同代码库、任务难度和模型家族下这些参数是否稳定，尚不清楚。
- **泛化性验证有限**：实验集中在 SWE-Bench-Verified/Lite，任务以缺陷修复为主，且代码库和问题类型相对集中。对于特征实现、重构、API 设计、跨仓库迁移或需求模糊任务，熵分布、调试信号形态和测试整合策略可能不同，结论能否外推仍需验证。
- **统计稳健性与可复现性不足**：未报告多次随机种子运行、方差、置信区间或显著性检验；微调 Judge 的数据构造、训练细节和算力未披露；部分 Agent 提示与配置虽在附录给出，但完整复现仍依赖外部模型版本和工具环境。总体而言，论文在方法设计和实验拆解上较充分，但在成本核算、统计稳健性和跨任务泛化方面仍留有明显空间。

（完）
