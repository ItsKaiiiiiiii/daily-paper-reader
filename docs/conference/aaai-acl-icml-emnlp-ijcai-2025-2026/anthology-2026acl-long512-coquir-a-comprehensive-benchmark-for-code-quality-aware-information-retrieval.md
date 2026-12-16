---
title: "CoQuIR: A Comprehensive Benchmark for Code Quality-Aware Information Retrieval"
title_zh: CoQuIR：面向代码质量感知信息检索的综合基准
authors: "Jiahui Geng, Fengyu Cai, Shaobo Cui, Qing Li, Liangwei Chen, Chenyang Lyu, Haonan Li, Derui Zhu, Alexander Pretschner, Heinz Koeppl, Fakhri Karray"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.acl-long.512.pdf"
tags: ["query:quality-eng"]
score: 8.0
evidence: 涵盖正确性、效率、安全与可维护性的代码质量感知检索基准
tldr: 现有代码检索基准主要强调功能相关性，忽视代码质量，导致检索结果可能混入有缺陷或不安全的代码。作者构建首个大规模多语言代码质量感知检索基准CoQuIR，从正确性、效率、安全性和可维护性四个维度对四万余查询与十三万余代码片段进行细粒度标注。对23个开源与闭源检索器的评测显示，即使最先进模型也难以将有缺陷或不安全代码与健壮代码区分开。该工作填补了代码检索质量评估的空白，为质量感知检索研究提供了基准与诊断依据。
source: ACL-2026-Long
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 732, \"height\": 739, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1595, \"height\": 158, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1580, \"height\": 210, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1640, \"height\": 544, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 810, \"height\": 356, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1658, \"height\": 351, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 808, \"height\": 500, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 1646, \"height\": 439, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1648, \"height\": 403, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 1640, \"height\": 504, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long512/fig-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 798, \"height\": 503, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long512/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1567, \"height\": 875, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long512/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1589, \"height\": 1272, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long512/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1596, \"height\": 1325, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long512/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1492, \"height\": 1171, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long512/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1660, \"height\": 411, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long512/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 801, \"height\": 1013, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long512/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 807, \"height\": 302, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long512/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 809, \"height\": 501, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long512/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1392, \"height\": 2067, \"label\": \"Table\"}]"
motivation: 现有代码检索基准偏重功能相关性而忽视代码质量，检索结果可能包含有缺陷或不安全的代码。
method: 构建首个大规模多语言代码质量感知检索基准CoQuIR，从正确性、效率、安全性与可维护性四维度进行细粒度标注。
result: 评测23个检索器发现，即使最先进模型也常无法区分有缺陷或不安全的代码与健壮代码。
conclusion: 揭示了代码检索中质量维度的系统性缺失，为质量感知检索研究提供基准与诊断依据。
---

## Abstract
Code retrieval is vital to modern software engineering as it boosts reuse and speeds up debugging. However, current benchmarks primarily emphasize functional relevance while neglecting code quality. To address this gap, we introduce CoQuIR, the first large-scale, multilingual benchmark specifically designed to evaluate quality-aware code retrieval across four critical dimensions: correctness, efficiency, security, and maintainability. CoQuIR includes fine-grained quality annotations over 42,725 queries and 134,907 code snippets in 11 programming languages. Evaluating 23 retrievers (both open-source and proprietary) shows that even state-of-the-art models often fail to separate buggy or insecure code from robust counterparts. We further investigate methods for explicitly training retrievers to recognize code quality, demonstrating that quality-aware metrics can be improved without loss of semantic relevance; downstream code generation benefits from these gains. CoQuIR underscores the importance of embedding quality signals into retrieval systems as a crucial component for more trustworthy developer tools.

---

## 论文详细总结（自动生成）

## 论文基本信息

- **题目**：CoQuIR: A Comprehensive Benchmark for Code Quality-Aware Information Retrieval
- **中文译名**：CoQuIR：面向代码质量感知信息检索的综合基准
- **发表**：ACL 2026 Long Papers
- **核心关键词**：代码检索、质量感知检索、基准评测、正确性、效率、安全性、可维护性

---

## 1. 核心问题与整体含义

- **研究动机**：现代代码检索对软件复用、调试和 LLM 辅助开发至关重要，但现有代码检索基准主要继承自然语言检索的评价标准，强调**语义/功能相关性**，即检索代码是否“与查询意图相关”，却忽视代码本身的质量。
- **现实风险**：功能相关的代码仍可能包含 bug、低效实现、安全漏洞或已弃用 API。若这类低质量代码被检索并进入下游代码生成/RAG 流程，可能传播技术债务、引入漏洞或降低生成代码质量。
- **核心问题**：代码检索器能否在相关性之外嵌入**质量感知**，即优先排序高质量代码而非有缺陷、低效、不安全或过时实现？
- **整体含义**：论文提出 CoQuIR，首个大规模、多语言、细粒度代码质量感知检索基准，覆盖**正确性、效率、安全性、可维护性**四个维度，旨在将代码质量信号纳入检索评测与训练，推动更可信的开发者工具。

---

## 2. 方法论

### 2.1 基准构建思想

- CoQuIR 将每个自然语言查询与多个代码候选配对，形成**质量维度的对比样本**：正例为高质量代码，负例为同一功能意图下的低质量代码。
- 质量标签来自已有、有文档标注协议的真实数据集，**不依赖 LLM 启发式质量标注**；LLM 仅用于部分自然语言查询/功能摘要生成，并明确要求摘要保持“质量中性”，避免泄露 bug、漏洞、效率等质量线索。
- 覆盖 11 种编程语言，共 **42,725 个查询**和 **134,907 个代码片段**。

### 2.2 四个质量维度与数据来源

- **正确性 Correctness**：
  - CodeNet-B：从 CodeNet 中选取至少有一个正确和一个错误提交的题目，正例为 Accepted 且 CPU 时间较小，负例为编译错误、错误答案、运行时错误等。
  - Defects4J：配对 buggy 与 fixed Java 代码，用 GPT-4o-mini 生成 fixed 实现的功能摘要作为查询。
- **效率 Efficiency**：
  - CodeNet-E：同样来自 CodeNet，负例为功能正确但 CPU 时间最大的低效实现。
  - SQLR2：功能等价但执行效率不同的 SQL 查询。
- **安全性 Security**：
  - SafeCoder：功能等价的 secure–vulnerable 代码对，覆盖多类 CWE。
  - CVEFixes：真实开源项目漏洞修复补丁，fixed 代码生成功能摘要作为查询。
- **可维护性 Maintainability**：
  - DepreAPI：弃用 API 与推荐 API 的代码对，覆盖 NumPy、Pandas 等 Python 库；查询为不提及具体 API 的功能摘要。

### 2.3 质量感知评价指标

在传统相关性指标 **nDCG@10、MRR** 之外，提出两个质量感知指标：

- **Pairwise Preference Accuracy, PPA**：
  - 对每个查询的正例集合 \(P\) 和负例集合 \(N\)，统计正例得分高于负例的比例。
  - 随机水平为 0.5，1 表示完美偏好高质量代码。
- **Margin-based Ranking Score, MRS**：
  - 计算正负样本 reciprocal rank 差的平均值。
  - 理想接近 1；无质量感知时接近 0；负值表示更偏好低质量代码。

### 2.4 质量感知检索器训练

- 构建大规模四维质量对比训练语料：
  - 正确性/效率：从 CoQuIR 未使用的 CodeNet 题目采样正负例；
  - 安全性：用 GPT-4o-mini 和 Gemini-2.0-Flash 合成含/不含特定 CWE 的功能等价代码对；
  - 可维护性：基于 DepreAPI 生成弃用/现代 API 代码变体；
  - 仅保留两个模型判断一致的样本。
- 将质量对比数据与 MS MARCO 结合，按 Repllama 的对比检索策略微调 **Repllama-3B-quality** 和 **Repllama-8B-quality**。
- 训练使用 LoRA、DeepSpeed ZeRO-3、EOS pooling、bfloat16、梯度检查点等配置。

### 2.5 下游验证方法

- **安全性下游**：构建包含安全与不安全实现的检索库，使用 top-5 检索结果增强 CodeGen、Incoder、Santa 的代码生成，并用 CodeQL 检测漏洞。
- **可维护性下游**：使用 DepreAPI 查询与合成语料，评估生成代码是否采用现代 API、减少弃用 API。

---

## 3. 实验设计

### 3.1 数据集与评测场景

- 共 **7 个数据集**：
  - 正确性：CodeNet-B、Defects4J
  - 效率：CodeNet-E、SQLR2
  - 安全性：SafeCoder、CVEFixes
  - 可维护性：DepreAPI
- 覆盖 11 种编程语言；CodeNet-B/E 为多语言较均衡，CVEFixes 以 C 为主，SafeCoder 以 Python/C 为主，DepreAPI 为 Python。
- 评测指标：
  - 相关性：nDCG@10、MRR；
  - 质量感知：PPA、MRS。

### 3.2 对比方法

评测 **23 个检索器**，覆盖六类范式：

- 无监督：BM25、Contriever
- 监督：GTE-base、GTR-large、E5-large
- 代码专用：CodeSage-small/base、CodeRankEmbed
- LLM 检索器：GTE-Qwen2-1.5B、E5-Mistral-7B、Repllama-3B/8B
- 指令跟随：Instructor 系列、Promptriever 系列
- 闭源 API：OpenAI Embedding-3-small/large、Voyage-code-2/3

### 3.3 额外分析

- 相关性指标与质量指标的相关性分析；
- 跨编程语言表现分析；
- 指令敏感性实验：正质量提示、无指令、负质量提示；
- LLM 生成代码摘要的人工评估：400 个样本，三人独立评分，Fleiss κ=0.72；
- 下游安全与可维护性 RAG 实验。

---

## 4. 资源与算力

- 文中明确提到：质量感知 Repllama 微调使用 **2 张 A100 40GB GPU**，训练约 **10 小时**。
- 训练配置包括 LoRA rank 64/256、DeepSpeed ZeRO-3、bfloat16、梯度检查点、每设备 batch size 8、梯度累积 4 步、学习率 1e-4、1 个 epoch。
- 其余 23 个模型的评测、API 模型调用、LLM 数据合成与下游实验的完整算力未在正文中明确给出。
- 论文使用 GPT-4o-mini、Gemini-2.0-Flash 等闭源模型进行部分查询/代码合成，但未报告具体调用成本或 GPU 资源。

---

## 5. 实验数量与充分性

- **实验规模较大**：
  - 7 个数据集、4 个质量维度、11 种语言；
  - 23 个检索器、6 类范式；
  - 同时报告相关性指标与质量感知指标；
  - 质量微调对比原始 Repllama；
  - 跨语言雷达图分析；
  - 指令敏感性三条件实验；
  - 相关性-质量指标 Pearson 相关分析；
  - 400 个 LLM 摘要人工评估；
  - 下游安全实验覆盖 3 个代码生成模型、575 个输出、CodeQL 检测；
  - 可维护性实验覆盖 20 个测试用例/API 映射。
- **充分性判断**：
  - 对“现有检索器是否具备质量感知”这一核心问题，覆盖较全面，包含开源/闭源、不同规模、不同训练范式，结论有较强支撑。
  - 质量微调实验验证了训练信号的有效性，并补充下游 RAG 验证，形成“评测—诊断—改进—应用”的闭环。
  - 但实验仍非完全均衡：不同数据集语言分布差异大；闭源模型无法复现训练；下游安全只使用较小代码模型；可维护性测试规模有限；未系统比较静态过滤、单元测试等正交质量过滤方法。
- **公平性**：
  - 统一使用相同查询、语料和指标，评测流程较规范；
  - 但模型规模、训练数据、是否闭源差异较大，横向比较需谨慎；
  - 部分查询由 LLM 生成，虽然人工评估质量较高，但仍存在少量误差风险。

---

## 6. 主要结论与发现

- **现有检索器普遍缺乏质量感知**：
  - 除 Voyage-code-3 外，多数模型至少在一个数据集上低于随机基线；
  - 即使 SOTA 模型也常无法区分 buggy/不安全代码与健壮代码。
- **传统相关性指标不能准确反映代码质量**：
  - 某些模型 nDCG/MRR 较高，但 PPA/MRS 很低，尤其在 SafeCoder、DepreAPI 上；
  - 相关性指标与质量指标在部分数据集上相关性弱。
- **Voyage-code-3 表现最强但为闭源**：
  - 在多数质量指标上领先，MRS 常显著高于其他模型；
  - 说明闭源模型可能已隐含质量信号，但也凸显开放研究不足。
- **跨语言表现差异明显**：
  - 低资源或语法差异大的语言如 Rust、Swift 上波动较大；
  - 高相关性不一定带来高质量检索。
- **现有指令跟随检索器对质量指令不敏感**：
  - 正/负质量提示下 PPA、MRS 差异很小；
  - 说明其指令跟随主要停留在文本对齐，未真正学习代码质量偏好。
- **质量感知微调有效**：
  - Repllama-quality 在 PPA/MRS 上提升约 20–30%，MRS 提升超过 10%，SafeCoder 上超过 20%；
  - 对 nDCG@10、MRR 影响很小，说明可在不损失语义相关性的前提下增强质量偏好。
- **下游收益**：
  - 质量感知检索降低生成代码漏洞率；
  - 促进现代 API 使用，减少弃用 API 依赖。

---

## 7. 优点

- **首个系统性的代码质量感知检索基准**：将正确性、效率、安全性、可维护性统一纳入检索评测，填补“相关性之外”的空白。
- **大规模、多语言、真实数据驱动**：42,725 查询、134,907 代码片段、11 种语言，质量标签来自有协议的数据集，减少纯 LLM 标注偏差。
- **评价指标设计清晰**：PPA 与 MRS 分别刻画成对偏好和排序边际，能诊断“是否偏好高质量代码”及偏好强度。
- **评测覆盖广泛**：23 个模型、6 类范式，兼顾开源与闭源、传统与 LLM 检索器。
- **形成闭环验证**：不仅评测，还构造质量对比训练语料、微调检索器，并在安全/可维护性下游任务中验证实际价值。
- **细节控制较好**：LLM 摘要要求质量中性，并进行人工评估；指令敏感性实验设计有针对性。
- **可复现资源**：公开 Hugging Face 基准，训练配置描述较详细。

---

## 8. 不足与局限

- **部分查询依赖 LLM 生成**：Defects4J、CVEFixes、DepreAPI 等功能摘要由 GPT-4o-mini 生成，虽人工评估较高，但仍可能有少量不准确或不一致。
- **质量标签维度有限**：仅覆盖四个维度，未涵盖可读性、可测试性、复杂度、许可证合规等软件质量属性。
- **数据分布不均衡**：CVEFixes 以 C 为主，SafeCoder 以 Python/C 为主，DepreAPI 仅 Python；低资源语言样本较少，跨语言结论需谨慎。
- **未系统比较正交质量过滤方法**：如静态分析、单元测试、规则过滤等；作者承认这些方法与本文方法正交，但未做充分实验对比。
- **合成训练数据依赖 LLM 一致性筛选**：安全与弃用 API 合成数据依赖 GPT-4o-mini/Gemini 判断一致，仍可能引入模型偏差。
- **闭源模型不可复现**：Voyage-code-3 表现最佳但无法公开训练细节，影响公平比较与开放研究。
- **下游实验规模有限**：安全实验仅三个较小代码模型、575 个输出；可维护性每个 API 映射仅 20 个测试用例，统计覆盖有限。
- **潜在数据泄漏/记忆风险**：论文指出 CVEFixes 跨语言 nDCG 异常一致，可能存在数据泄漏或记忆，质量指标仍差。
- **应用限制**：基准主要面向英文自然语言查询与代码检索；实际开发者查询可能更短、更模糊、含上下文，需进一步验证。
- **未深入分析质量与相关性的权衡边界**：质量感知训练可能在某些场景下过度偏好“安全但功能不完全匹配”的代码，需更多鲁棒性研究。

（完）
