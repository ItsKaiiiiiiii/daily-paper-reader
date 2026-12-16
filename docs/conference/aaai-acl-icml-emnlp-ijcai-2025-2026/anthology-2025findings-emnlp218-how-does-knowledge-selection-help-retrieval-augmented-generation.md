---
title: How Does Knowledge Selection Help Retrieval Augmented Generation?
title_zh: 知识选择如何助力检索增强生成？
authors: "Xiangci Li, Jessica Ouyang"
date: 2025-11-01
pdf: "https://aclanthology.org/2025.findings-emnlp.218.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 实证分析知识选择对RAG检索与生成质量的影响
tldr: 检索增强生成中，提升知识检索的重要性已被广泛证实，但重排过滤等知识选择环节对下游生成质量的作用仍不清晰。本文通过受控混合金标知识与干扰知识，模拟不同检索与选择条件，系统分析其对生成结果的影响。研究发现下游生成模型能力与任务复杂度会调节知识选择带来的收益。工作为RAG管线中检索与生成保真度的质量评估提供了实证依据。
source: EMNLP-2025-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 802, \"height\": 681, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1352, \"height\": 1514, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1367, \"height\": 1498, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1301, \"height\": 1429, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 681, \"height\": 563, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 698, \"height\": 566, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 781, \"height\": 620, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 659, \"height\": 523, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1517, \"height\": 561, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 660, \"height\": 526, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 1553, \"height\": 1754, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 710, \"height\": 542, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 703, \"height\": 562, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp218/fig-014.webp\", \"caption\": \"\", \"page\": 0, \"index\": 14, \"width\": 1552, \"height\": 1743, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp218/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 827, \"height\": 501, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp218/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 810, \"height\": 502, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp218/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 760, \"height\": 1288, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp218/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 759, \"height\": 564, \"label\": \"Table\"}]"
motivation: 知识选择（重排与过滤）在RAG中对生成质量的作用尚不明确，缺乏受控实证分析。
method: 通过混合金标知识与干扰知识模拟不同检索与选择条件，评估其对下游生成表现的影响。
result: 发现生成模型能力与任务复杂度会显著调节知识选择对生成质量的收益。
conclusion: 为RAG管线中检索与生成环节的质量评估与优化提供了实证指导。
---

## Abstract
Retrieval-augmented generation (RAG) is a powerful method for enhancing natural language generation by integrating external knowledge into a model’s output. While prior work has demonstrated the importance of improving knowledge retrieval for boosting generation quality, the role of knowledge selection, a.k.a. reranking or filtering, remains less clear. This paper empirically analyzes how knowledge selection influences downstream generation performance in RAG systems. By simulating different retrieval and selection conditions through a controlled mixture of gold and distractor knowledge, we assess the impact of these factors on generation outcomes. Our findings indicate that the downstream generator model’s capability, as well as the complexity of the task and dataset, significantly influence the impact of knowledge selection on the overall RAG system performance. In typical scenarios, improving the knowledge recall score is key to enhancing generation outcomes, with the knowledge selector providing limited benefit when a strong generator model is used on clear, well-defined tasks. For weaker generator models or more ambiguous tasks and datasets, the knowledge F1 score becomes a critical factor, and the knowledge selector plays a more prominent role in improving overall performance.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- 论文研究 **检索增强生成（RAG）中“知识选择”环节的作用**。知识选择又称重排（reranking）或过滤（filtering），即在检索得到候选知识后进一步筛选出更相关的知识。
- 背景：已有大量工作证明“改进知识检索”能提升生成质量，但知识选择是否、何时以及多大程度上能提升下游生成，仍缺乏系统认识。
- 作者观察到：知识选择常见于知识对话任务，但在基于 LLM 的 RAG 中相对少见；他们假设可能存在“发表偏差”——知识选择无效的实验未被报告，导致文献中只剩零散、个案化的正面结论。
- 整体含义：论文不是提出新的 selector，而是通过受控模拟，绘制“知识检索/选择质量—下游生成性能”的全局关系图，为 RAG 系统设计者判断“是否值得加知识选择器”提供实证依据。

## 2. 方法论

- **核心思想**：用“金标知识 + 干扰知识”的可控混合，模拟不同检索与选择结果，从而系统观察知识精度、召回率等指标变化对生成性能的影响。
- **任务流程**：RAG 分为三步：
  1. 检索器根据查询 \(q\) 检索候选知识集合 \(K\)；
  2. 可选的知识选择器对 \(K\) 重排/过滤，得到 \(K' \subseteq K\)；
  3. 生成器基于 \(q\) 和 \(K'\) 生成回答或回复。
- **模拟方法**：
  - 对每个查询，从带有金标相关性标注的知识池中，按采样率 \(p_{\text{gold}}\) 和 \(p_{\text{noise}}\) 分别采样金标知识与干扰知识，得到模拟的 \(K'\)。
  - 每个采样参数组合在整个测试集上运行一次完整实验，作为一个数据点。
  - 通过网格搜索覆盖知识 precision-recall 空间：\(p_{\text{gold}}\) 在线性空间搜索，\(p_{\text{noise}}\) 在线性与指数空间搜索。
  - 保持知识句子原始顺序；采样在句子级别进行。
- **评价指标**：
  - 知识侧：Knowledge Precision、Knowledge Recall、Knowledge F1。
  - 生成侧：WoW 使用 ROUGE-L 与 response F1；HotpotQA 使用 EM 与 answer F1。
- **关键可视化逻辑**：知识选择器只能提高 precision，但可能降低 recall；检索器负责提高 recall。因此，在 precision-recall 平面上，selector 的作用表现为“向右移动但可能向下移动”。

## 3. 实验设计

- **数据集/场景**：
  - **Wizard of Wikipedia（WoW）**：开放域知识对话生成。使用最后两轮对话作为查询，wizard 从 Wikipedia 知识中选择一句生成回复；标注噪声相对较大，回复解空间较宽。
  - **HotpotQA**：多跳问答。答案短且明确，金标知识与干扰知识区分更清晰，便于自动 F1/EM 评估。
- **生成器模型**：
  - GPT-4o-mini、LLaMA 3.1 8B、Mistral 7B-Instruct。
  - 均为 API 轻量模型，零样本提示、temperature=0，无微调、无超参调优。
- **Benchmark / 对照设置**：
  - **No knowledge**：不提供外部知识，作为弱基线。
  - **Full knowledge**：使用数据集提供的完整候选知识集，相当于“完美召回但无知识选择”，作为强基线。
  - **Gold knowledge**：仅使用金标知识，相当于“完美知识选择”，作为上界。
  - 另通过不同 \(p_{\text{gold}}\)、\(p_{\text{noise}}\) 模拟不同检索/选择质量，并比较知识 precision、recall、F1 与生成性能的关系。
- **补充实验**：
  - 对 HotpotQA 人工注入知识标注噪声，验证非单调现象。
  - 限制知识句数为 \(k=3\)，考察长度约束影响。
  - 逐句输入候选知识，比较 WoW 与 HotpotQA 的知识噪声程度。
  - 附录给出全部模型和数据集下的 precision/recall/F1 散点图。

## 4. 资源与算力

- 论文未报告 GPU 型号、数量或训练时长；实验不需要训练，主要使用 API 进行推理。
- 使用 OpenAI GPT-4o-mini、Together AI 的 LLaMA 3.1 8B 和 Mistral 7B-Instruct。
- 文中说明实验成本约 **50 美元 OpenAI + 50 美元 Together.ai**。
- 数据规模为 HotpotQA 训练集前 500 个样例、WoW “test seen” 前 100 段对话（452 条 wizard 发言），属于受成本限制的子集实验。

## 5. 实验数量与充分性

- 每个 meta-experiment 包含**数百个完整实验配置**；每个数据点对应在整个采样测试集上的一次完整生成实验。
- 主文图 2–4 覆盖 3 个生成器 × 2 个数据集 × 多种知识质量条件；附录图 10–12 进一步给出所有模型/数据集下的 precision、recall、F1 关系；另有噪声 HotpotQA、长度约束、单句知识分布等补充实验。
- 总体实验数量较多，覆盖 precision-recall 空间较广，且包含 no/full/gold 三类关键基线，标准误较小，趋势较稳定。
- 充分性评价：
  - **优点**：控制变量清晰，模拟范围广，多模型、多数据集、多指标交叉验证。
  - **限制**：受 API 成本限制，仅使用数据子集和 3 个模型；未与真实 retriever/selector 模型逐一对比；知识采样为均匀随机采样，可能不完全符合真实 selector 偏好。因此外部效度仍需更多数据集和真实管线验证。

## 6. 主要结论与发现

- **RAG 总体有益**：无外部知识时性能明显较差，即使模型可能预训练过 Wikipedia 相关内容。
- **Full knowledge 是很强的基线**：在强生成器上，完整知识集与金标知识差距较小，说明知识选择器的提升空间有限。
- **知识 precision 与 recall 共同决定生成性能**，但重要性随生成器能力变化：
  - 强生成器（GPT-4o-mini、LLaMA 3.1 8B）对噪声更鲁棒，**知识 recall 是最关键指标**；提高检索召回比加 selector 更重要。
  - 弱生成器（Mistral 7B-Instruct）更难处理干扰知识，**知识 F1 与生成性能相关性更强**，知识选择器作用更明显。
- **任务/数据集影响显著**：HotpotQA 中干扰知识可能严重伤害性能，甚至低于 no knowledge；WoW 中“干扰”知识可能仍部分相关，性能趋势更平滑但也更噪声。
- **非单调现象**：在 WoW 上，固定 recall 提高 precision 时生成性能可能非单调；人工向 HotpotQA 注入标注噪声后可复现，说明标注噪声会导致该现象。
- **长度约束不改变总体关系**：限制 top-k 知识句数可降低计算成本，但 precision-recall 与生成性能的整体趋势不变。
- **实践建议**：先测 no knowledge、full knowledge、gold knowledge；优先提升 retriever 的 recall；只有 recall 较高时，selector 才可能通过提高 precision 带来收益；若 recall 过低，中等性能 selector 甚至可能有害。

## 7. 优点

- **问题定位清晰**：直面 RAG 中“知识选择是否总有用”的模糊问题，并指出潜在发表偏差。
- **受控模拟设计**：通过金标/干扰知识混合，系统覆盖大量 precision-recall 组合，比少量消融实验更具全局性。
- **基线与上界完整**：no knowledge、full knowledge、gold knowledge 分别对应弱基线、强基线和理论上界，便于判断 selector 的真实提升空间。
- **多模型、多数据集、多指标**：同时考察生成器能力、任务类型、知识指标和答案指标，结论层次较丰富。
- **实践导向强**：给出可操作的 RAG 调优建议，并指出强 LLM 时代 selector 收益有限的条件。
- **可复现性较好**：提供开源代码链接，使用公开模型和公开数据集。

## 8. 不足与局限

- **模型与数据覆盖有限**：仅 3 个轻量 LLM、2 个数据集，且使用子集；可能遗漏更大模型或更多任务中的细微现象。
- **模拟而非真实 selector**：知识选择通过随机采样模拟，未训练或评估具体 reranker；均匀采样假设可能偏离真实 selector 的偏好和错误模式。
- **标注噪声问题**：WoW 金标知识仅允许选择一句，其他“干扰”知识可能仍相关；作者也指出无法在不重新标注的情况下完全验证解空间假设。
- **自动指标局限**：WoW 回复评价使用 ROUGE-L/F1，难以完全衡量对话质量；HotpotQA 短答案虽明确，但任务范围较窄。
- **外部效度限制**：真实 RAG 中检索器、选择器、生成器耦合更复杂，且测试时知识 recall/precision 不可知；论文结论更适用于受控模拟场景。
- **算力与成本限制**：未报告 GPU 训练资源，仅 API 推理；受成本约束未进行更大规模实验，图 4 等高线不够平滑。

（完）
