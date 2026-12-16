---
title: "ProRank: Prompt Warmup via Reinforcement Learning for Small Language Models Reranking"
title_zh: ProRank：通过强化学习提示预热的小语言模型重排序
authors: "Xianming Li, Aamir Shakir, Rui Huang, Julius Lipp, Benjamin Clavié, Jing Li"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.51.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 面向检索与RAG的小模型重排序质量提升
tldr: 文档重排序是信息检索和检索增强生成的关键环节，但现有方法多依赖大参数模型，计算成本高；小语言模型虽高效，却存在表示空间窄和提示理解不足的问题。本文提出 ProRank，一种两阶段训练方法，通过强化学习进行提示预热，提升小语言模型的文档重排序能力。该方法在保持计算效率的同时改进重排序质量，为检索增强生成中的检索质量优化提供了更经济的方案。整体上，它属于 RAG 流水线中检索模块的质量提升工作。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl51/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 800, \"height\": 456, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl51/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1620, \"height\": 915, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl51/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1470, \"height\": 790, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl51/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1626, \"height\": 904, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl51/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1641, \"height\": 551, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl51/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1663, \"height\": 951, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl51/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1329, \"height\": 629, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl51/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1625, \"height\": 211, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl51/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1653, \"height\": 457, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl51/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 691, \"height\": 276, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl51/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 753, \"height\": 248, \"label\": \"Table\"}]"
motivation: 大模型重排序成本高，小语言模型虽高效但表示空间窄且难以理解任务提示。
method: 提出两阶段训练方法 ProRank，利用强化学习进行提示预热，提升小语言模型文档重排序能力。
result: 在保持计算效率的同时改进小模型重排序质量，为检索与 RAG 提供更经济的选择。
conclusion: 为资源受限场景下的检索质量优化和 RAG 流水线提供了有效方法。
---

## Abstract
Reranking is fundamental to information retrieval and retrieval-augmented generation, with recent Large Language Models (LLMs) significantly advancing reranking quality. Most current works rely on large-scale LLMs (>7B parameters), presenting high computational costs. Small Language Models (SLMs) offer a promising alternative because of computational efficiency. However, our preliminary quantitative analysis reveals key limitations of SLMs: their representation space is narrow, leading to reduced expressiveness, and they struggle with understanding task prompts without fine-tuning. To address these issues, we introduce a novel two-stage training approach, ProRank , for SLM-based document reranking. We propose using reinforcement learning to improve the understanding of task prompts. Additionally, we introduce fine-grained score learning to enhance representation expressiveness and further improve document reranking quality. Extensive experiments suggest that ProRank consistently outperforms both the most advanced open-source and proprietary reranking models. Notably, our ProRank even surpasses powerful LLM reranking models on the BEIR benchmark, establishing that properly trained SLMs can achieve superior document reranking performance while maintaining computational efficiency.

---

## 论文详细总结（自动生成）

### 1. 核心问题与整体含义
- **研究背景**：文档重排序是信息检索与 RAG 的关键环节；近年 LLM 重排序效果强，但多依赖 >7B 大模型，计算成本高。
- **核心问题**：小语言模型（SLM）虽高效，但初步量化分析发现两个关键缺陷：
  - 表示空间狭窄，表达能力和区分度不足；
  - 未经微调时难以理解重排序任务提示，难以稳定生成正确的二值相关性 token。
- **整体含义**：论文提出 ProRank，试图证明“经过恰当训练的小模型”可以在保持计算效率的同时，取得甚至超过大模型/专有模型的重排序质量，使高质量重排序更适用于资源受限场景。

### 2. 方法论：核心思想与关键技术细节
- **总体框架**：两阶段训练方法，采用 Cross-Encoder 范式，以 Qwen 0.5B/1.5B 为骨干，使用 LoRA 高效微调。
- **第一阶段：强化学习提示预热（Prompt Warmup，仅训练阶段）**
  - 使用 GRPO 训练 SLM 理解任务提示并生成规范二值相关性 token（“0”/“1”）。
  - 设计双奖励：
    - 格式奖励 \(r_1\)：输出为合法二值 token 得 1，否则 0；
    - 相关性奖励 \(r_2\)：预测与真实相关性标签的准确率。
  - GRPO 通过组内相对优势、裁剪比率和 KL 正则优化策略，使模型同时学习输出格式与相关性判断。
- **第二阶段：细粒度分数学习**
  - 从模型最后一个 token 的 logits 中提取“1”和“0”对应 token 的 logit，计算相对分数：
    - \(\Delta = \text{TokenLogit}(1) - \text{TokenLogit}(0)\)；
    - 最后 token 可聚合完整输入语义，且无需新增参数或层。
  - 将细粒度预测分数与真实相关性标签做二元交叉熵（BCE）训练。
  - 作用：在粗粒度二值判断基础上区分同一类别文档的相关性差异，并增强 SLM 表示表达力。
- **训练配置**：LoRA \(r=32,\alpha=32,\text{dropout}=0.1\)；AdamW，两阶段初始学习率均为 \(1e-4\)。

### 3. 实验设计
- **训练数据**：使用 bge-m3 数据集，遵循 BAAI/bge-reranker-v2-m3 的设置。
- **评测数据集/场景**：
  - **BEIR 英文基准 14 个数据集**：SciFact、NFCorpus、TREC-COVID、ArguAna、FiQA2018、Quora、DBPedia、Touche2020、SciDOCS、Fever、Climate-Fever、HotpotQA、MSMARCO-dev、Natural Questions。
  - **补充英文数据**：news、robust04、signal。
  - **中文检索数据**：C-MTEB 的 Covid、DuReader。
  - **代码检索数据**：COIR 的 COSQA。
- **检索与评测设置**：BM25 作为第一阶段检索器，取 top-100 候选；所有重排序模型在同一候选集上比较；主要指标为 NDCG@10；主结果取五次运行平均。
- **对比基线**：
  - 开源 BERT 类：mxbai-rerank-large-v1（0.4B）、bge-reranker-v2-m3（0.6B）；
  - 开源 SLM/LLM 类：bge-reranker-v2-gemma（2.5B）、MonoT5（3B）、RankLlama（7B/13B）；
  - 专有商业模型：Cohere rerank-3.5、Voyage rerank-2；
  - 额外对比 Gemini-2.5-flash、GPT5.1 在 SciFact 上的效果与耗时。
- **实验类型**：主结果、跨语言/领域结果、细粒度 vs 粗粒度消融、GRPO vs SFT、表示空间与任务理解可视化、top-k 检索数量分析、案例研究、效率/延迟对比。

### 4. 资源与算力
- 论文**未明确报告**训练所用 GPU 型号、数量、训练总时长、能耗或具体算力预算。
- 仅报告了推理效率信息：ProRank-0.5B 平均延迟约 27.2ms、ProRank-1.5B 约 32.7ms，低于 bge-v2-gemma、RankLlama 等；并给出 SciFact 上与 Gemini/GPT 的推理耗时对比。
- 因此，无法从论文中评估完整训练成本与碳足迹，这是复现和成本判断上的信息缺口。

### 5. 实验数量与充分性
- **实验数量较多**：
  - BEIR 14 个数据集上的多模型主实验；
  - 6 个补充英文/中文/代码数据集实验；
  - 粗粒度 vs 细粒度、GRPO vs SFT、是否使用 RL 预热等消融；
  - 表示空间、格式成功率、top-k、案例、效率、与前沿 LLM 对比等分析。
- **充分性与公平性**：
  - 覆盖多语言、多领域、多参数规模和多类基线，主实验使用统一 BM25 top-100 候选和 NDCG@10，整体较系统。
  - 主结果报告五次运行平均，并对平均提升给出 \(p<1\%\) 的显著性说明。
  - 但部分基线结果引用自其他论文（表中†），并非全部在同一环境重跑；专有模型不可复现；未报告各数据集方差/置信区间。
  - 消融主要围绕 0.5B 模型，SFT vs GRPO 也仅在 0.5B 上比较；top-k 分析仅覆盖 SciFact 和 FiQA；缺少正式人类评估和端到端 RAG 评测。

### 6. 主要结论与发现
- ProRank 在 BEIR 上取得领先平均成绩：细粒度 0.5B 平均 NDCG@10 为 55.57，1.5B 为 57.49，超过 bge-gemma、Cohere、Voyage 等强基线；0.5B 版本即可超过部分强 LLM/专有重排序模型。
- 在补充英文、中文和代码检索数据上，ProRank 几乎全面领先；细粒度 0.5B/1.5B 相对 bge-gemma 平均提升约 1.93%/2.51%。
- **细粒度分数学习 consistently 优于粗粒度二值分数**：BEIR 上 0.5B 提升 1.02%，1.5B 提升 1.76%；跨领域数据上提升更明显。
- **RL 提示预热有效**：0.5B 模型加入 RL 预热后提升约 2.04%；GRPO 优于 SFT。
- 表示分析显示：0.5B 模型表示空间随训练逐步变宽；1.5B 模型更多体现为分数校准和相关性点上移。
- top-k 从 10 增至 100 带来显著收益，继续增大收益边际递减，且 top-k=5000 时噪声问题明显。
- 效率上，ProRank 推理延迟显著低于较大 LLM 重排序器；在 SciFact 上效果优于 Gemini/GPT 且耗时从小时级降至分钟级。

### 7. 优点
- **问题定位清晰**：先用量化分析指出 SLM 的“表示空间窄”和“提示理解差”两个具体缺陷，再针对性设计两阶段方法。
- **方法简洁高效**：RL 预热解决任务理解与输出格式；logit 差分实现细粒度打分，不增加额外层或参数。
- **可解释性与连续性兼顾**：保留二值相关性 token 的可解释性，同时通过 \(\Delta\) 提供可排序的细粒度分数。
- **实验覆盖较广**：英文、中文、代码检索多场景，多参数规模、多类基线和多种分析。
- **效率优势突出**：0.5B/1.5B 模型在延迟和推理成本上明显优于大模型方案，实用性强。
- **消融较有说服力**：验证了细粒度打分、RL 预热和 GRPO 相对 SFT 的贡献。

### 8. 不足与局限
- **大 top-k 噪声敏感**：论文承认在 top-k=5000 等大规模候选下，噪声会稀释相关文档影响，ProRank 也表现一定敏感性。
- **训练算力信息缺失**：未报告 GPU 型号、数量、训练时长和成本，难以评估训练开销与可复现性。
- **骨干与范围有限**：实验主要基于 Qwen 0.5B/1.5B，未验证其他 SLM 架构；中文和代码数据集数量较少。
- **评测设置限制**：主要使用 BM25 top-100 候选，未充分覆盖 dense retriever、混合检索或端到端 RAG 场景；缺少正式人类评估。
- **基线公平性风险**：部分基线结果来自其他论文，专有模型不可复现；未报告方差和置信区间。
- **方法依赖 logits 校准**：细粒度分数依赖“1/0”token 的 logit 差分，可能受 tokenization、模型校准和提示格式影响；RL 奖励设计与训练稳定性也需进一步验证。
- **应用限制**：适合资源受限场景，但在极大候选池、强噪声环境和跨领域分布偏移下仍需自适应 top-k 或更鲁棒的重排序机制。

（完）
