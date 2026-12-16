---
title: Rethinking Retrieval-Augmented Generation as a Cooperative Decision-Making Problem
title_zh: 将检索增强生成重构为协作决策问题
authors: "Lichang Song, Ting Long, Yi Chang"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.2157.pdf"
tags: ["query:quality-eng"]
score: 5.0
evidence: 联合优化重排器与生成器以提升RAG生成质量
tldr: 现有检索增强生成系统多采用以排序为中心的非对称依赖范式，生成质量高度受制于重排器的排序结果。本文提出协作式检索增强生成框架CoRAG，将重排器与生成器视为平等的决策者，围绕共享任务目标联合优化二者行为，从而鼓励检索与生成相互协作。实验表明这种协作式优化能提升知识密集型任务上的整体效果。该工作为RAG流水线中检索与生成质量的联合保障提供了新范式。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2157/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 804, \"height\": 405, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2157/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 752, \"height\": 485, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2157/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 801, \"height\": 342, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2157/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 826, \"height\": 538, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2157/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 620, \"height\": 256, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2157/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1601, \"height\": 1194, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2157/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 809, \"height\": 283, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2157/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 779, \"height\": 360, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2157/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 781, \"height\": 287, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2157/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 829, \"height\": 272, \"label\": \"Table\"}]"
motivation: 现有RAG采用以排序为中心的非对称依赖范式，生成质量过度依赖重排器结果。
method: 提出CoRAG，把重排器与生成器视为平等的决策者，围绕共享任务目标联合优化二者行为以促进协作。
result: 联合优化使检索与生成相互配合，在知识密集型任务上提升整体效果。
conclusion: 为RAG流水线中检索与生成质量的协同保障提供了新范式。
---

## Abstract
Retrieval-Augmented Generation (RAG) has demonstrated strong effectiveness in knowledge-intensive tasks by grounding language generation in external evidence. Despite its success, many existing RAG systems are built based on a ranking-centric, asymmetric dependency paradigm, where the generation quality of the generator is highly dependent on reranking results of the reranker.To overcome this limitation, we propose Cooperative Retrieval-Augmented Generation (CoRAG), a framework that treats the reranker and the generator as peer decision-makers rather than being connected through an asymmetric dependency pipeline. By jointly optimizing their behaviors toward a shared task objective, the reranker and generator are encouraged to cooperate, ensuring that document reranking and generation work in concert to improve the final response.Experimental results demonstrate good generalization and improved generation stability of CoRAG, even when the model is trained on only around 10K PopQA samples. Our model released in https://github.com/CoderrrSong/CoRAG

---

## 论文详细总结（自动生成）

# 论文结构化总结

**论文**：Rethinking Retrieval-Augmented Generation as a Cooperative Decision-Making Problem（ACL 2026 Findings）
**作者**：Lichang Song, Ting Long, Yi Chang（吉林大学）

---

## 1. 核心问题与研究动机

- **背景**：RAG 已成为提升大模型事实性与知识覆盖的主流范式，典型系统由 retriever + reranker + generator 组成；reranker 的排序结果直接决定 generator 接收到的文档上下文。
- **现有范式的缺陷**：主流 RAG 采用“以排序为中心的非对称依赖（ranking-centric, asymmetric dependency）”流水线——reranker 输出固定的文档全序，generator 严格依赖 top-ranked 文档生成。这造成两个层面的失配：
  - **生成侧**：generator 对细粒度排序结果高度敏感；一旦 reranker 将次相关文档误排到首位，即使最优文档仍在 top-N 集合内，generator 也可能给出错误答案（Figure 1(a) 的动机示意）。
  - **优化侧**：学习多个高度相关文档的**精确全序**，远比学习一个“宽松的、只要排进前几名即可”的排序困难；二者难度不对称。
- **核心主张**：将 reranker 与 generator 视为**平等的协作决策者（peer decision-makers）**，围绕**共享的任务导向奖励**联合优化，使重排与生成协同服务于最终回答质量，并缓解 generator 对重排结果的非对称依赖。
- **技术挑战**：直接用标准多智能体强化学习（MARL）优化重排存在结构性不匹配——MARL 的 MDP 假设会让不同“位置”的 agent 独立选中同一文档，产生重复/退化排序，破坏下游生成。

---

## 2. 方法论（CoRAG）

### 2.1 问题形式化
- 给定 query $q$ 与候选文档集 $\mathcal{D}$，reranker $S_\theta$ 重排并选出子集 $\tilde{D}$，generator $G_\phi$ 基于 $(q,\tilde{D})$ 生成 $\hat{a}$。
- 联合优化目标：$\max_{\theta,\phi}\ \mathbb{E}_{\tilde{D}\sim S_\theta(\cdot|q,\mathcal{D}),\ \hat{a}\sim G_\phi(\cdot|q,\tilde{D})}\,[R(a^*,\hat{a})]$。
- 关键点：reranker 不再以排序准确率为目标，而以“对下游生成质量的贡献”为目标。

### 2.2 组件实现
- **Reranker**：BGE-reranker-v2-m3，计算 $s_i = S_\theta(q,d_i)$，取 top-K 组成 $\tilde{D}$。
- **Generator**：Llama-3-Instruct 8B，自回归生成 $\hat{a}=G_\phi(q,\tilde{D})$。
- **共享奖励**：$r = R(a^*,\hat{a})$，实现为“生成答案包含标准答案则 1，否则 0”的二值任务奖励。

### 2.3 Reranker 的 GRPO 风格优化（核心创新）
- **难点**：缺乏文档级监督，只有延迟到达的、任务级的标量奖励。
- **步骤一：随机偏好信号构造**
  - 为 top-K 中每个文档分配二元成功信号 $l^{(t)}(q,d_i)\in\{0,1\}$（该文档被包含时任务是否成功）；
  - 跨 $T$ 次历史迭代估计期望成功率 $\bar{l}(q,d_i)=\frac{1}{T}\sum_{t=1}^{T} l^{(t)}(q,d_i)$；
  - 平滑为 Bernoulli 参数 $p(q,d_i)=\alpha+(1-2\alpha)\bar{l}(q,d_i)$，$\alpha\in(0,0.5)$；
  - 采样偏好标签 $p_i\sim \text{Bernoulli}(p(q,d_i))$。
- **步骤二：GRPO 目标**
  - 将 reranker 建模为确定性打分函数诱导的分布 $\pi_\theta(d_i|q,\mathcal{D})\propto \exp(S_\theta(q,d_i))$；
  - 由偏好标签导出组相对优势 $\hat{A}(q,d_i)$，目标为 $\mathcal{L}^{\text{GRPO}}_r = -\mathbb{E}_{d_i\sim\pi_\theta}[\hat{A}(q,d_i)\log \pi_\theta(d_i|q,\mathcal{D})]$。
- **步骤三：降方差归约**
  - 作者指出直接优化上述随机目标在噪声信用估计下方差过高，因此将组相对优势**重新解释为文档间成对偏好**（成功率高的文档应排更前），把 GRPO 归约为确定性的 learning-to-rank 问题：
    $$\mathcal{L}_{\text{rank}}=\sum_{d_i^+\in D^+}\sum_{d_j^-\in D^-}\max\big(0,\ s_\theta(q,d_j^-)-s_\theta(q,d_i^+ )+\gamma\big)$$
  - 作者明确说明该归约**不是严格等价**，但在期望意义上保留了随机标注与 GRPO 目标所诱导的组相对偏好。

### 2.4 Generator 优化
- 标准 GRPO 条件文本生成：$\mathcal{L}_{\text{gen}}=-\mathbb{E}_{\hat{a}\sim\pi_\phi}[\hat{A}(\hat{a})\log \pi_\phi(\hat{a}|q,\tilde{D})]$，优势由同批次响应相对比较的基线计算。

### 2.5 训练流程与细节
- Algorithm 1：逐迭代 → 对每个 query 打分选 top-K → 生成 → 计算奖励 → 估计文档成功率并采样偏好标签 → 更新 reranker（$\mathcal{L}_{\text{rank}}$）与 generator（$\mathcal{L}_{\text{gen}}$）。
- 训练时用 Llama-3-Instruct 8B 对训练集正/负文档做**粗标注**，缓解早期随机偏好标签稀疏问题。
- 学习率：reranker 5e-5、generator 1e-5；二者均采用 **LoRA** 微调；$\gamma=1$。
- 训练时 $K=1$（精确归因单文档贡献）；推理时 $K=3$（PopQA/TriviaQA/NQ/ASQA）、$K=7$（2WikiMultiHopQA）；生成温度 0.7。

---

## 3. 实验设计

### 3.1 数据集与评测
- 5 个知识密集型 QA benchmark：**PopQA、TriviaQA、NaturalQuestions、ASQA、2WikiMultiHopQA**（Wikipedia 跨文档多跳）。
- 数据规模：PopQA 12,868/1,399；TriviaQA 78,785/11,313；NQ 79,168/3,610；ASQA 4,353/948；2Wiki 167,454/12,576（训练/测试）。
- 指标：ASQA 报告 correctness / citation precision / citation recall；其余用 accuracy（标准答案是否出现在生成中）。
- **关键设定**：模型**仅在 PopQA（约 10K 量级
