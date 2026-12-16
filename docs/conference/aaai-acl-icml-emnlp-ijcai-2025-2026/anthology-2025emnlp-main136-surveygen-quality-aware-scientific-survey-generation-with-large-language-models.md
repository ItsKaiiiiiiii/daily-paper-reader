---
title: "SurveyGen: Quality-Aware Scientific Survey Generation with Large Language Models"
title_zh: SurveyGen：面向大模型的质量感知科学综述生成
authors: "Tong Bao, Mir Tafseer Nayeem, Davood Rafiei, Chengzhi Zhang"
date: 2025-11-01
pdf: "https://aclanthology.org/2025.emnlp-main.136.pdf"
tags: ["query:quality-eng"]
score: 6.0
evidence: 带质量元数据与标准化评测的质量感知RAG生成框架
tldr: 自动综述生成缺乏标准化评测数据，难以严格衡量大模型生成文本相对人工综述的质量。论文构建SurveyGen数据集，收录四千余篇人工综述与二十余万条引用及质量元数据，并提出QUAL-SG质量感知框架，在标准检索增强生成流程中引入质量控制机制。实验表明该框架在生成忠实度与质量维度上优于基线，为RAG管线的质量评估与质量感知生成提供了可复用资源。
source: EMNLP-2025-Main
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main136/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 809, \"height\": 509, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main136/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1659, \"height\": 384, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main136/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1657, \"height\": 369, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main136/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1625, \"height\": 333, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main136/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 784, \"height\": 492, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/emnlp-2025-main/anthology-2025emnlp-main136/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1644, \"height\": 386, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-main/anthology-2025emnlp-main136/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1596, \"height\": 493, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-main/anthology-2025emnlp-main136/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1597, \"height\": 277, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-main/anthology-2025emnlp-main136/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 727, \"height\": 418, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-main/anthology-2025emnlp-main136/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 796, \"height\": 236, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-main/anthology-2025emnlp-main136/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1518, \"height\": 378, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-main/anthology-2025emnlp-main136/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 1238, \"height\": 340, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-main/anthology-2025emnlp-main136/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 1665, \"height\": 879, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-main/anthology-2025emnlp-main136/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1656, \"height\": 2342, \"label\": \"Table\"}]"
motivation: 自动综述生成缺少标准化评测数据集，无法严格评估大模型输出与人工综述的质量差距。
method: 构建带引用与质量元数据的综述数据集，并提出在检索增强生成流程中融入质量信息的QUAL-SG框架。
result: QUAL-SG在综述生成质量与引用忠实度上优于标准RAG基线，数据集支持可复现的质量评测。
conclusion: 该工作为RAG管线的质量感知生成与标准化质量评估提供了数据集与方法基础。
---

## Abstract
Automatic survey generation has emerged as a key task in scientific document processing. While large language models (LLMs) have shown promise in generating survey texts, the lack of standardized evaluation datasets critically hampers rigorous assessment of their performance against human-written surveys. In this work, we present SurveyGen, a large-scale dataset comprising over 4,200 human-written surveys across diverse scientific domains, along with 242,143 cited references and extensive quality-related metadata for both the surveys and the cited papers. Leveraging this resource, we build QUAL-SG, a novel quality-aware framework for survey generation that enhances the standard Retrieval-Augmented Generation (RAG) pipeline by incorporating quality-aware indicators into literature retrieval to assess and select higher-quality source papers. Using this dataset and framework, we systematically evaluate state-of-the-art LLMs under varying levels of human involvement—from fully automatic generation to human-guided writing. Experimental results and human evaluations show that while semi-automatic pipelines can achieve partially competitive outcomes, fully automatic survey generation still suffers from low citation quality and limited critical analysis.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：科学综述需要总结大量文献并突出领域内的开创性工作与主要进展，但人工撰写成本高、难以跟上论文增长速度。LLM 与 RAG 为自动综述生成提供了可能。
- **核心问题**：现有自动综述生成存在两个关键短板：
  1. **文献检索质量不足**：多数 RAG 方法仅依据主题与摘要的语义/句法相似度检索，未评估论文的影响力、作者影响力和发表 venue 声誉，容易纳入低影响或边缘研究。
  2. **缺乏标准化评测基准**：缺少大规模、带引用与质量元数据的人工综述数据集，难以严格比较 LLM 生成综述与人工综述在引用质量、内容质量和结构一致性上的差距。
- **整体含义**：论文提出 **SurveyGen** 数据集与 **QUAL-SG** 质量感知综述生成框架，试图把“文献质量”引入 RAG 检索阶段，并在统一基准上系统评估不同人类参与程度下的 LLM 综述生成能力。

## 2. 方法论

### 2.1 SurveyGen 数据集构建

- 基于 **S2ORC**（约 8110 万篇英文论文）构建。
- 先按标题关键词筛选（如 “a survey”“survey of”“a review”“literature review”“overview”等），并要求有全文、发表于 2010 年后，得到 8,676 篇候选。
- 再用三个 LLM 作为分类器，根据标题与摘要判断是否为综述型文章，多数投票后保留 6,851 篇。
- 获取全文、章节结构与引用位置，过滤掉参考文献少于 30 篇或顶级章节少于 3 个的论文，最终得到 **4,205 篇人工综述**。
- 数据规模：**115,376 个章节、242,143 条直接引用、5,062,596 条二级引用**。
- 质量元数据补充：
  - 通过 DOI 从 **OpenAlex** 获取引用表现（citation count、influential citation count）、作者影响力（h-index、发文量、总引用）、venue 声誉（h-index、i10-index、CORE 状态）。
  - 补充二级引用元数据，用于引用网络分析与发现“语义相似度低但领域影响力高”的基础性工作。

### 2.2 QUAL-SG 质量感知检索框架

- 核心思想：在标准 RAG 的语义检索基础上，引入**共被引扩展**与**多维质量重排序**，使最终参考文献更接近人类综述作者的选择。
- 流程：
  1. **语义检索**：以综述主题为 query，用摘要嵌入计算余弦相似度，检索 top-n 候选（实现中先取 300 篇，并限制在综述发表时间之前）。
  2. **共被引扩展**：将候选集中被至少两篇候选论文共同引用的论文加入候选池；实现中还加入共被引频率最高的 50 篇论文，以召回语义不相似但领域基础性强的论文。
  3. **质量指标补充**：为扩展候选集补充引用表现、作者影响力、venue 声誉等元数据。
  4. **三维重排序**：
     - **主题相关性** \(S_t\)：用 LLM-as-judge 对候选论文与综述主题的相关性打 1–5 分。
     - **学术影响** \(S_a\)：综合引用表现 \(C\)、作者影响 \(A\)、venue 声誉 \(V\)，按百分位分为四档后加权求和。实现中权重为引用表现 0.5、venue 0.3、作者影响 0.2（原文变量标注略有出入）。
     - **内容多样性** \(S_d\)：计算候选论文与候选集合中其他论文摘要的平均语义距离，避免选入过于同质化的文献。
  5. **最终排序**：按 \(S_t\)、\(S_a\)、\(S_d\) 的平均排名重排，选取 top-K 篇文献；K 与对应人工综述的参考文献数量一致，以保证公平比较。

### 2.3 三类任务设计

- **Task 1：Fully LLM-based**：仅给定综述主题，LLM 生成大纲、正文与参考文献，无外部文献。
- **Task 2：RAG-based**：先检索文献，再让 LLM 生成大纲与各节内容；比较 Naive-RAG 与 QUAL-SG。
- **Task 3：Human-guided**：提供人工综述的黄金大纲与人工选定参考文献，模拟人类已选好文献和大纲后的 LLM 辅助写作。

## 3. 实验设计

- **数据集/场景**：
  - 使用 SurveyGen 中 **120 篇高被引综述**进行实验，覆盖 **Biology、Medicine、Psychology、Computer Science** 四个领域，每领域 30 篇。
  - 以人工撰写综述作为 gold standard。
- **评测指标**：
  - **引用质量**：引用准确率 Acc、Precision、Recall、F1；引用匹配采用文本相似度阈值 0.95。
  - **内容质量**：语义相似度 Sim、ROUGE-L、Key Point Recall（KPR）。
  - **结构一致性**：结构重叠 Overlap（章节语义相似度阈值 0.8）与 LLM 打分的 Relevance LLM（5 分制）。
  - **人工评价**：主题相关性、信息覆盖、批判性分析、总体评分。
- **对比方法**：
  - Task 1：六个 LLM，包括开源 GLM-4-Flash、LLaMA-3.1-70B、DeepSeek-V3，闭源 GPT-4.1、Gemini-2.0-Flash、Claude-3.7-Sonnet。
  - Task 2：Fully-LLMGen、Naive-RAG、QUAL-SG；统一以 Claude-3.7-Sonnet 为生成 backbone。
  - 排序模型对比：UPR、RankGPT、QUAL-SG。
  - 消融：去除共被引扩展、主题相关性排序、学术影响排序、内容多样性排序。
  - 其他分析：参考文献分布 KS 检验、跨学科 ANOVA、案例研究。

## 4. 资源与算力

- 论文**未明确报告**使用的 GPU 型号、数量、训练时长或总计算量。
- 致谢中提到获得 **Digital Research Alliance of Canada（CCDB）** 的 GPU 资源支持。
- 方法主要基于现有 LLM API 与嵌入模型 **bge-large-en-v1.5**，未进行模型训练或微调；实验选择 120 篇综述以控制成本。
- 因此，算力可复现性信息不足，只能确认使用了 GPU 资源和 LLM 推理。

## 5. 实验数量与充分性

- 实验组数大致包括：
  - 三类任务；
  - 六个 LLM 在 Task 1 与 Task 3 上的比较；
  - Task 2 中 Fully-LLMGen、Naive-RAG、QUAL-SG 的比较；
  - 四个模块的消融实验；
  - UPR、RankGPT 与 QUAL-SG 的排序对比；
  - 四学科跨领域 ANOVA 分析；
  - 参考文献分布的 KS 检验；
  - 人工评价：每任务 5 篇 CS 综述、3 名博士生标注；
  - 两个案例研究。
- **充分性评价**：
  - 优点：覆盖引用、内容、结构、人工评价、消融、跨学科和排序基线，评测维度较全面；Task 2 统一 backbone，并采用 GPT-4o 作为 judge 以降低自评偏差。
  - 局限：主实验仅 120 篇且偏短综述；人工评价仅 15 篇、集中在 CS；部分结论依赖 LLM-as-judge；数据污染未显式控制。因此实验设计较系统，但外部有效性和统计覆盖仍有限。

## 6. 主要结论与发现

- **Fully-LLMGen 引用可靠性差**：Task 1 中最佳引用准确率仅 35.84%，说明仅靠 LLM 生成参考文献存在严重幻觉风险。
- **Naive-RAG 检索质量不足**：虽然能检索真实文献，但引用质量低于 QUAL-SG，说明纯语义相似度无法识别人类偏好的高质量文献。
- **QUAL-SG 显著优于基线**：Task 2 中引用 F1 达 **16.73%**，优于 Naive-RAG 的 5.93% 和 Fully-LLMGen 的 7.76%；内容相似度、ROUGE-L、KPR 与结构一致性也均有提升。
- **人类参与仍有价值**：Task 3 提供人工大纲与参考文献后，内容质量提升；Claude-3.7-Sonnet 取得最高 KPR（54.67%），LLaMA-3.1-70B 取得最高内容相似度与 ROUGE-L。
- **自动综述尚未达到人类水平**：人工评价显示生成综述主题相关性尚可，但在信息覆盖和批判性分析上仍明显不足；总体评分多数不及人工综述。
- **质量指标与共被引扩展有效**：消融显示去除学术影响排序和共被引扩展导致最大性能下降，说明二者是 QUAL-SG 的关键组件。
- **跨学科差异**：ROUGE-L 与结构一致性在不同学科间存在显著差异，CS 与 Psychology 通常高于 Medicine 与 Biology；不同模型的内容相似度跨学科差异不显著。

## 7. 优点

- **数据集贡献扎实**：SurveyGen 规模较大、跨领域，并提供章节结构、直接引用、二级引用和质量元数据，适合引用可靠性、内容与结构的多维评测。
- **质量感知 RAG 设计合理**：将主题相关性、学术影响和内容多样性结合，且用共被引扩展弥补纯语义检索对基础性文献的漏召回。
- **任务分层清晰**：Fully LLM、RAG、Human-guided 三类任务对应不同人类参与程度，便于定位 LLM 的能力边界。
- **评测较全面**：同时报告引用 precision/recall/F1、内容质量、结构一致性、人工评价、消融和跨学科分析；引用评测中引入 precision，避免仅看 recall 高估性能。
- **工程可扩展性较好**：检索、共被引扩展、重排序模块化，可替换 S2ORC、OpenAlex、嵌入模型与 LLM。

## 8. 不足与局限

- **输入信息受限**：受版权限制，仅使用摘要与书目元数据，未使用全文，可能限制细粒度内容生成与深度分析。
- **未做后处理与多模态生成**：未进行语言润色、引用格式整理、结构微调、PDF/LaTeX 导出，也不生成图表等视觉元素。
- **评测样本有限**：主实验仅 120 篇较短综述；人工评价仅 15 篇且集中于计算机科学，结论泛化性有限。
- **数据污染风险**：部分综述与参考文献为开放获取，可能进入 LLM 训练数据；作者认为基线共享污染，但未显式控制。
- **权重与指标启发式**：质量重排序权重基于作者直觉与初步分析；引用匹配阈值、结构相似度阈值等依赖预实验，可能影响结果稳定性。
- **LLM-as-judge 偏差**：主题相关性、结构一致性和 KPR 等依赖 LLM 评估，存在评估模型偏差风险；虽使用 GPT-4o 降低自评偏差，但未完全消除。
- **应用限制**：生成综述仍可能存在事实不一致，作者明确建议仅作参考，不能替代同行评审论文或专家判断。
- **质量指标的潜在偏差**：引用量、h-index、venue 声誉等可能偏向成熟论文和高声誉机构，对新兴、小众或跨学科工作不够友好。

（完）
