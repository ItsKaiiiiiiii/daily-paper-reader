---
title: "HiChunk: Evaluating and Enhancing Retrieval Augmented Generation with Hierarchical Chunking"
title_zh: HiChunk：用层次化切分评估并增强检索增强生成
authors: "Wensheng Lu, Keyu Chen, Zhifeng Shen, Ruizhi Qiao, Xing Sun"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.acl-long.1372.pdf"
tags: ["query:quality-eng"]
score: 8.0
evidence: 面向RAG管线文档切分质量评估的基准与指标
tldr: 文档切分是检索增强生成的重要环节，但现有RAG评测基准因证据稀疏而难以评估切分质量。本文提出HiCBench基准，包含人工标注的多级切分点、证据密集的问答对及对应证据来源，并提出基于微调大模型与自动合并检索的分层文档结构化框架HiChunk。实验表明该基准能更有效衡量切分质量，HiChunk也提升了检索与生成效果，为RAG管线的质量评估提供了可用工具。
source: ACL-2026-Long
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1372/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 822, \"height\": 374, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1372/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1571, \"height\": 497, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1372/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 816, \"height\": 429, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1372/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1484, \"height\": 683, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1372/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1487, \"height\": 385, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1372/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1320, \"height\": 451, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1372/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 1649, \"height\": 331, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 759, \"height\": 396, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 703, \"height\": 479, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1492, \"height\": 758, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 754, \"height\": 414, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 674, \"height\": 243, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 671, \"height\": 765, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 810, \"height\": 287, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 808, \"height\": 280, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 826, \"height\": 230, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1372/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 1640, \"height\": 526, \"label\": \"Table\"}]"
motivation: RAG系统中的文档切分缺少有效评测工具，现有基准因证据稀疏无法衡量切分质量。
method: 构建含人工标注多级切分点与证据密集问答对的HiCBench，并提出结合微调大模型与自动合并检索的层次化切分框架HiChunk。
result: HiCBench能更有效评估切分质量，HiChunk在检索与生成环节均带来提升。
conclusion: 为RAG管线中的切分质量评估与优化提供了基准和方法支撑。
---

## Abstract
Retrieval-Augmented Generation (RAG) enhances the response capabilities of language models by integrating external knowledge sources. However, document chunking as an important part of RAG system often lacks effective evaluation tools. This paper first analyzes why existing RAG evaluation benchmarks are inadequate for assessing document chunking quality, specifically due to evidence sparsity. Based on this conclusion, we propose HiCBench, which includes manually annotated multi-level document chunking points, synthesized evidence-dense question answer(QA) pairs, and their corresponding evidence sources. We also propose HiChunk, a hierarchical document structuring framework using fine-tuned LLMs and the Auto-Merge retrieval algorithm to enhance retrieval quality. Experiments demonstrate that HiCBench effectively evaluates the impact of different chunking methods across the entire RAG pipeline. Moreover, HiChunk achieves better chunking quality within reasonable time consumption, thereby enhancing the overall performance of RAG systems. Source code is available at https://github.com/TencentCloudADP/hichunk .

---

## 论文详细总结（自动生成）

# HiChunk 论文总结

## 1. 核心问题与整体含义

- **研究动机**：文档切分（document chunking）是 RAG 系统的关键环节，直接影响检索知识的质量与最终回答质量。切分不当会导致语义断裂（信息丢失）或无关信息混入（检索困难），且最优块大小因数据集而异（Bhat et al., 2025）。
- **核心问题**：现有 RAG 评估基准缺乏对切分方法的有效评估工具。作者分析了 Qasper、OHRBench、GutenQA 等数据集，发现它们普遍存在**证据稀疏（evidence sparsity）**问题——与查询相关的证据仅占文档中极少数句子（如 GutenQA 平均证据仅 1.7 句、39.3 词），导致不同切分方法产生几乎相同的答案，无法区分切分质量（如图 1 所示，好块与坏块给出相同回答）。
- **现实反差**：真实用户任务（如枚举、摘要）往往是**证据密集**的，要求切分方法准确、完整地切分语义连续片段。因此亟需能评估切分质量的基准。
- **另一问题**：现有切分方法仅考虑线性文档结构，无法在检索时自适应调整语义粒度；而用户问题可能涉及不同粒度片段。
- **整体贡献**：提出 **HiCBench**（切分质量评估基准）与 **HiChunk**（层次化文档结构化框架 + Auto-Merge 检索算法），从切分器、检索器、响应模型三个维度评估切分方法对 RAG 全管线的影响。

## 2. 方法论

### 2.1 HiCBench 构建
- **语料来源**：基于 OHRBench 文档库（覆盖学术、金融、法律、手册等领域），筛选 4,000 词以上、50 页以下文档（最终 130 篇文档，平均 8.5k 词）。
- **人工标注**：标注者阅读并理解文档语义结构，标注多级切分点位置；关键标准是"语义独立性"；每篇文档至少标注两次，仅保留切分点位置一致性 >80% 的标注。
- **任务定义**：
  - **T0（证据稀疏 QA）**：证据仅限 1–2 句；
  - **T1（单块证据密集 QA）**：证据构成单个完整语义块的大部分（块大小 512–4096 tokens）；
  - **T2（多块证据密集 QA）**：证据分布于多个完整语义块（块大小 256–2048 tokens）。
- **QA 生成流程**（基于 DeepSeek-R1-0528）：
  1. 依据层级标注为各章节生成摘要 $S \leftarrow LLM_s(D)$；
  2. 随机选 1–2 个块作上下文 $C$，生成候选 $(Q, A) \leftarrow LLM_{qa}(S, C)$；
  3. **保证证据完整性与密度**：LLM 提取证据 $E \leftarrow LLM_{er}(C, Q, A)$，重复 5 次，保留出现 ≥4 次的句子；证据占比 <10% 的样本剔除；
  4. **保证事实一致性**：使用 Fact-Cov 指标（重复 5 次取平均），仅保留平均 >80% 的样本。

### 2.2 HiChunk 框架
- **核心思想**：用微调 LLM 理解文档层级关系，将文档组织为层次结构，包含两个子任务——**切分点识别**与**层级判定**，均转化为文本生成任务。
- **训练数据**：Gov-report、Qasper、Wiki-727k（含显式文档结构的公开数据集），并通过随机打乱章节、删除内容进行数据增强。
- **基座模型与超参**：Qwen3-4B，学习率 1e-5，batch size 64，训练/推理最大长度 8192 / 16384 tokens，句子长度限制 100 字符。
- **迭代推理（Iterative Inference）**：
  - 文档切句为 $S=[s_1,\dots,s_N]$，每句有唯一 ID；
  - 对超长文档采用滑动窗口，每轮贪心选取不超过长度限制 $L$ 的最长片段，预测局部切分点并聚合为全局结构；
  - **残差文本行（residual lines）**：为解决迭代推理中的**层级漂移（hierarchical drift）**——模型可能把当前片段首个切分点误判为 level-1——将已预测文档结构压缩后带入后续推理，维持模型对全局结构的感知（图 3）。
- **Auto-Merge 检索算法**：
  - 对 HiChunk 结果再做固定大小切分得到 $C[1:M]$，按查询排序后遍历 $C_{sorted}[1:M]$；
  - 记录已用 token 预算 $T_{used}=\sum_{n\in N}len(n)$，并尝试将子节点向上合并到父节点 $p$，合并需同时满足三个条件：
    - **Cond 1 连贯性**：检索集中包含同一父节点的多个子节点（$|N \cap children(p)| \ge 2$）；
    - **Cond 2 实质性**：子节点总长度覆盖父节点显著比例，$\sum len(n) \ge \theta^* \cdot len(p)$，其中自适应阈值 $\theta^*(T_{used}, p) = \frac{1}{3} \times (1 + \frac{T_{used}}{T_{max}})$——预算越充足时阈值越高，鼓励高排名块更激进合并以优先保障结构完整性；
    - **Cond 3 可行性**：剩余 token 预算足以容纳完整父节点。
  - 目标：平衡检索上下文的**语义丰富性**与**完整性**，自适应调整检索粒度。

## 3. 实验设计

- **数据集**：
  - 切分准确度：Gov-report（仅保留 >5k 词文档）、Qasper、HiCBench；
  - 上下文检索：Qasper、GutenQA、OHRBench、HiCBench；
  - 全 RAG 管线：LongBench、Qasper、GutenQA、OHRBench、HiCBench。
- **指标**：切分点 F1（$F1_{L1}$、$F1_{L2}$、$F1_{Lall}$，不考虑层级的 F1）、证据召回率（ERec）、Fact-Cov、Rouge、F1、LongBench Score。
- **对比方法**：
  - **FC200**：固定大小切分（200）；
  - **SC**：Semantic Chunker（嵌入相似度切分，bge-large-en-v1.5）；
  - **LC**：LumberChunker（LLM 预测切分位置，DeepSeek-R1-0528，温度 0.1）；
  - **HC200**：HiChunk 后固定 200 大小切分；
  - **HC200+AM**：HC200 基础上加入 Auto-Merge 检索。
- **统一设置**：嵌入模型 Bge-m3；响应模型 Llama3.1-8B、Qwen3-8B、Qwen3-32B；检索上下文最大长度 4096 tokens（按 token 数而非块数限制，保证公平）。
- **补充实验**：与 Late-Chunking 结合（jina-embeddings-v3）、θ* 阈值敏感性分析、不同检索 token 预算（2k–4k）、不同最大层级（L1–L4/LA）、few-shot vs 微调对比、切分时间成本分析。

## 4. 资源与算力

- 论文**未明确说明** GPU 型号、数量、训练时长等具体算力信息。
- 仅给出训练超参：基座模型 Qwen3-4B，学习率 1e-5，batch size 64，训练最大长度 8192、推理 16384 tokens。
- 训练数据为公开数据集（Gov-report、Qasper、Wiki-727k）。
- 评测阶段使用 DeepSeek-R1-0528 作为 QA 生成与 LC 基线模型，Bge-m3 作为嵌入模型。
- 附录 A.5 给出切分时间成本（如 HiCBench 上 HC 平均 5.75s/篇，LC 为 13.44s/篇，SC 为 1.02s/篇），但未涉及训练耗时。

## 5. 实验数量与充分性

- **实验规模**：共约 10 组主要实验：
  1. 切分准确度（表 2，3 数据集 × 3 方法）；
  2. RAG 管线主评估（表 3，3 响应模型 × 5 数据集 × 5 方法，覆盖切分/检索/响应三维度）；
  3. 检索 token 预算影响（图 4、图 A2，5 个预算 × 5 方法 × 3 模型）；
  4. 最大层级影响（图 5，L1–L4/LA × 3 模型）；
  5. Auto-Merge 条件消融（表 4，3 种条件组合 × 4 数据集）；
  6. 扁平 vs 层次化切分的 AM 消融（表 5，4 方法）；
  7. Few-shot vs 微调对比（表 6，1-shot/3-shot/微调）；
  8. 与 Late-Chunking 结合（表 A2）；
  9. θ* 敏感性分析（图 A1，θ 从 0.0 到 1.0）；
  10. 切分时间成本（表 A3）。
- **充分性评价**：实验覆盖多个维度，包含消融、敏感性分析、跨模型（8B/32B）、跨数据集（域内+域外）验证，设计较为充分。
- **公平性**：按 token 预算而非块数限制检索上下文，避免块大小差异带来的偏差；所有方法使用相同嵌入模型与响应模型；切分准确度在域内（Qasper、Gov-report）与域外（HiCBench）分别验证。
- **客观性**：证据提取采用 5 次重复取多数（≥4 次）以缓解 LLM 幻觉；Fact-Cov 重复 5 次取平均；HiCBench 标注采用双人标注+80% 一致性阈值。

## 6. 主要结论与发现

- **基准有效性**：现有基准因证据稀疏，不同切分方法在 GutenQA、OHRBench 上 ERec/Rouge 差异极小（如 Qwen3-32B

（续）

上，GutenQA/OHRBench 上各切分方法 ERec、Rouge 差异极小），而 HiCBench 上不同方法差异显著（如切分准确度 F1 与 RAG 端到端指标均能明显区分方法优劣），证明其作为切分评估基准的**判别力（discriminative power）**更强。

- **切分准确度**：HiChunk 在域内（Gov-report、Qasper）与域外（HiCBench）均取得最高切分点 F1。在 HiCBench 上，HC 的 $F1_{L1}$、$F1_{L2}$、$F1_{Lall}$ 均领先 SC、LC、FC200，且对层次结构的还原能力显著优于无层级方法；LC 虽为 LLM 方法，但受限于逐块判断的局部视角，在长文档上表现不如 HiChunk。

- **全 RAG 管线**：在 HiCBench 等证据密集任务上，HiChunk + Auto-Merge（HC200+AM）在三种响应模型（Llama3.1-8B、Qwen3-8B、Qwen3-32B）下整体优于 FC200、SC、LC 与 HC200，说明**语义完整的层次化切分 + 自适应粒度合并**能同时提升检索证据完整性与最终回答质量；在证据稀疏的 GutenQA/OHRBench 上各方法差距较小，与"基准稀疏性掩盖切分差异"的分析一致。

- **Auto-Merge 的有效性**：消融实验（表 4）表明，同时启用连贯性、实质性、可行性三个条件时效果最佳；去掉任一条件均导致性能下降，其中"实质性"条件（自适应阈值 $\theta^*$）对避免过度合并、控制上下文噪声尤为关键。表 5 显示，将 AM 应用于扁平切分（如 FC200、SC）收益有限甚至有害，说明 AM 依赖 HiChunk 提供的**层次结构先验**才能发挥作用。

- **检索预算与层级深度**：随检索 token 预算从 2k 增至 4k，HC200+AM 的优势保持稳定（图 4、图 A2），说明方法不依赖特定预算；最大层级实验（图 5）显示 L2–L3 层级在效果与成本间取得较好平衡，过深层级（L4/LA）收益递减。

- **微调优于 few-shot**：表 6 显示，微调后的 Qwen3-4B 在切分任务上显著优于 1-shot/3-shot 提示，说明切分点识别与层级判定需要模型内化文档结构知识，而非依赖上下文示例。

- **与 Late-Chunking 结合**：表 A2 表明 HiChunk 可与 Late-Chunking（jina-embeddings-v3）正交结合并带来额外增益，说明其作为"文档结构化前端"具有通用性。

- **θ* 敏感性与成本**：θ 在较宽范围内（约 0.2–0.6）性能稳定（图 A1），说明自适应阈值设计鲁棒；时间成本上 HC 约 5.75s/篇，低于 LC 的 13.44s/篇（表 A3），在 LLM 类方法中效率更优。

## 7. 局限性

- **算力与可复现性信息不足**：未报告 GPU 型号/数量、训练时长、随机种子等，微调细节（如数据配比、epoch 数）披露有限，影响完全复现。
- **基座模型规模有限**：HiChunk 仅基于 Qwen3-4B 微调，未验证更大模型或跨模型族（如 Llama 系）的迁移性。
- **依赖 LLM 生成基准**：HiCBench 的 QA 与证据标注依赖 DeepSeek-R1-0528，虽用重复采样与 Fact-Cov 缓解幻觉，但仍可能残留生成偏差；人工标注一致性阈值 80% 也意味着存在一定标注噪声。
- **领域覆盖**：语料源自 OHRBench（学术、金融、法律、手册等），对代码、对话、表格密集型文档等结构特殊文本的适用性未验证。
- **层次深度假设**：方法假设文档具有可识别的层级结构，对结构松散或非层级化文本（如纯叙述性长文）可能收益有限。
- **检索集成范围**：仅验证了与固定大小切分 + 向量检索的组合，未与 BM25/混合检索、重排序（rerank）等组件联合评估。

## 8. 启示与价值

- **基准层面**：指出"证据稀疏"是现有 RAG 切分基准失效的根因，提出以"证据密度 + 证据完整性"为核心的基准构建范式，为后续切分评估研究提供了可复用的任务设计（T0/T1/T2）与质量控制流程（多次证据提取、Fact-Cov 过滤）。
- **方法层面**：将文档切分从"局部边界预测"提升为"全局层次结构建模"，并通过 Auto-Merge 在检索阶段实现**查询自适应的语义粒度调节**，弥合了"切分粒度固定"与"用户需求粒度多样"之间的矛盾。
- **工程层面**：按 token 预算而非块数限制上下文、自适应合并阈值 $\theta^*$ 等设计具有良好的可迁移性，可直接用于现有 RAG 管线的上下文组装模块。
- **实践建议**：对证据密集任务（枚举、摘要、多跳推理）应优先采用层次化切分 + 自适应合并；对证据稀疏的简单 QA，切分方法选择影响较小，可优先考虑成本。

（完）
