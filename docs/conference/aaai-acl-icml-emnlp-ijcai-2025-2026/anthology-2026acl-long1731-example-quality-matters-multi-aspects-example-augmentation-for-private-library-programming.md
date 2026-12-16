---
title: "Example Quality Matters: Multi-Aspects Example Augmentation for Private Library Programming"
title_zh: 样例质量至关重要：面向私有库编程的多面向样例增强
authors: "Yuhao Li, Haifeng Sun, Xuesong Zhang, Shu Yao, Haoyu Zheng, Yvchuan Wang, Huazheng Wang, Zirui Zhuang, Qi Qi, Jianxin Liao, Jingyu Wang"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.acl-long.1731.pdf"
tags: ["query:quality-eng"]
score: 8.0
evidence: 私有库代码生成RAG中检索样例的质量评估
tldr: 私有库代码生成依赖检索增强生成，但现有方法忽视检索样例本身的复杂度、可读性与正确性，导致效果不稳定。作者系统分析这三个质量维度对生成效果的影响，发现最优样例应具备中等复杂度与语义正确性，并据此提出多面向的样例增强方法。实验表明提升检索样例质量能显著改善私有库编程表现，为RAG流水线的检索与生成质量评估提供了可操作依据。
source: ACL-2026-Long
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1731/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 782, \"height\": 887, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1731/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1564, \"height\": 351, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1731/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1565, \"height\": 823, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long1731/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 728, \"height\": 1083, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1653, \"height\": 300, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 802, \"height\": 336, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 802, \"height\": 252, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 833, \"height\": 436, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1625, \"height\": 820, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 797, \"height\": 152, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 678, \"height\": 432, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 805, \"height\": 651, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1631, \"height\": 1213, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 831, \"height\": 407, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 830, \"height\": 235, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 835, \"height\": 215, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long1731/table-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 1655, \"height\": 812, \"label\": \"Table\"}]"
motivation: 私有库代码生成的RAG性能高度依赖检索样例，但现有方法忽视样例的复杂度、可读性与正确性等内在质量特征。
method: 系统分析复杂度、可读性与正确性三方面对样例有效性的影响，并据此提出多面向样例增强方法。
result: 研究发现最优样例应具有中等复杂度与语义正确性，样例质量增强可显著提升私有库代码生成效果。
conclusion: 该工作强调检索样例质量是RAG代码生成的关键因素，为检索质量与生成质量协同优化提供了实践指导。
---

## Abstract
Recent advances in large language models (LLMs) have significantly improved code-generation capabilities, particularly through retrieval-augmented generation (RAG) for private libraries. While RAG leverages API documentation to address the scarcity of private code corpora, its performance critically depends on the quality of retrieved examples. Existing approaches often overlook the intrinsic characteristics of these examples, particularly how factors such as complexity, readability, and correctness impact their effectiveness. In this study, we systematically investigate these three critical aspects—complexity, readability, and correctness—and find that optimal examples should exhibit moderate complexity, semantic correctness, and step-by-step execution patterns. Based on these findings, we propose ComboPrompt, a novel example enhancement method that strategically combines existing API examples to improve complexity, refines code structure for readability, and incorporates automated validation ensuring correctness. Extensive evaluations across five private library benchmarks and different LLMs demonstrate that ComboPrompt achieves up to 22% accuracy improvement over baseline approaches. Code is available at [Anonymous Github](https://github.com/FireAndWin/ComboPrompt_ExampleQualityMatters).

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：私有库代码因安全与商业原因无法公开，LLM 难以通过公开代码语料学习其 API。RAG 利用 API 文档和文档中的使用样例，是私有库代码生成的重要途径。
- **核心问题**：现有 RAG 研究主要关注“如何检索样例”，却较少分析“什么样的样例更有效”。论文聚焦样例的内在质量特征——**复杂度、可读性、正确性**——并系统研究它们对私有库代码生成的影响。
- **整体含义**：样例质量是 RAG 代码生成的关键瓶颈。有效样例应具备**中等复杂度、语义正确、逐步执行、可读性好**等特征；通过自动增强文档样例，可以在不训练模型的情况下显著提升私有库编程效果。

## 2. 方法论：ComboPrompt

- **核心思想**：提出一种**训练-free、离线式**的样例增强框架 ComboPrompt，在 RAG 之前对现有 API 文档样例进行增强，使其更复杂、更正确、更可读。
- **总体流程**：
  1. **API 组合搜索**：通过功能分组和跨功能采样，利用 LLM 将不同功能组的已有样例拼接成更复杂的多 API 样例。
  2. **质量验证**：通过执行检查和复杂度阈值过滤不合格候选。
  3. **代码风格精炼**：通过 LLM 改写提升可读性。
- **关键技术细节**：
  - **功能分组**：解析文档索引页，将 API 按功能类别分组，例如数据加载、筛选、统计、类型转换等。
  - **跨功能采样**：每次随机选择两个不同功能组，从每组各选两个已有 API 样例作为组合材料，以降低无效组合概率。
  - **LLM 组合**：提示 LLM 根据功能上下文和拼接示例，将候选样例整合为连贯的多 API 代码，要求不得虚构 API。
  - **执行验证**：运行生成样例，丢弃运行时错误或语义不准确的样例，保证功能正确性。
  - **复杂度阈值**：计算样例的 API 调用数 NOA，仅保留 NOA ≥ 3 的样例，避免过于简单。
  - **风格精炼**：插入解释性中间步骤、增加逐行注释、进行语义化变量重命名。
- **相关公式/指标**：
  - API 检索使用查询与 API 文档嵌入的余弦相似度：  
    \[
    \text{sim}(q,d_i)=\frac{\text{Emb}(q)\cdot \text{Emb}(d_i)}{\|\text{Emb}(q)\|\|\text{Emb}(d_i)\|}
    \]
  - 复杂度指标包括 LOC（可执行代码行数）、Halstead Volume（VOL，结构复杂度）和 NOA（API 调用数）。
  - 评估采用无偏 Pass@k 指标，生成 \(n=15\) 个程序计算 Pass@1 和 Pass@10。

## 3. 实验设计

- **数据集/场景**：
  - **MonkeyEval**：由 PandasEval 通过 API 别名化构造，模拟私有库。
  - **BeatNumEval**：由 NumpyEval 别名化构造。
  - **TorchData**：TorchData 私有库风格基准。
  - **Ring、Pony**：长尾编程语言基准，公开数据较少。
- **Benchmark 特点**：通过 API 重命名模拟“模型未见过的私有库”，迫使模型依赖检索文档和样例学习 API 用法。
- **对比方法**：
  - **Vanilla**：直接由 LLM 生成代码，不检索外部知识。
  - **DocPrompting/DocPrompt**：检索 API 文档后生成代码。
  - **Evor-code/EvoR**：基于文档生成并执行短脚本，利用代码与错误信息。
  - **Human**：人工高质量样例池，作为上界，但主要在 MonkeyEval/BeatNumEval 上报告。
  - **ComboPrompt**：论文方法。
- **评估模型**：ChatGPT（gpt-3.5-turbo-1106）、CodeGeex-4、DeepSeek-R1、GPT-4o。
- **指标**：Pass@1、Pass@10；分析实验还包括 NOA、LOC、单步/多步任务准确率、API 选择 F1/Recall/Precision、错误类型分布等。
- **控制设置**：API 检索采用 Oracle 配置，保证 top-4 检索 API 包含真实目标 API；温度设为 0.2；生成 \(n=15\) 个样本计算 Pass@k。

## 4. 资源与算力

- 论文明确提到实验在配备 **A100 和 A800 GPU** 的 Ubuntu 服务器上进行。
- **未明确说明** GPU 数量、训练时长或总推理时长；方法本身是训练-free 的，主要开销来自 LLM API 调用和离线样例增强。
- 论文提供了成本分析：以 MonkeyEval 和 gpt-3.5-turbo-1106 为例，API 组合搜索约 342,884 tokens、$0.34；风格精炼约 47,306 tokens、$0.06；平均每创建一个增强样例约 6,293 tokens、$0.0065；RAG 每查询约 1,330 tokens、$0.0016。

## 5. 实验数量与充分性

- **实验规模**：
  - 主实验覆盖 **5 个基准 × 4 个模型 × 多种方法**，约数十至上百组配置。
  - 样例特征分析包括复杂度（NOA、LOC、VOL）、可读性（注释、代码风格）、正确性（四类错误）等多组控制实验。
  - 还包含消融实验、成本分析、增强前后样例质量对比、输出错误分布分析等。
- **充分性**：
  - 覆盖多数据集、多模型、多语言，且包含消融和成本分析，整体较充分。
  - 对复杂度、可读性、正确性分别做了较细粒度的控制变量实验。
- **客观性与公平性**：
  - 使用 Oracle API 检索减少检索误差干扰，Pass@k 计算遵循标准做法，温度固定，具有一定公平性。
  - 但 Human 上界仅在部分数据集报告；部分表格存在结果缺失。
  - 未报告多次随机运行的方差或统计显著性检验，随机采样组合可能带来波动。
  - 增强与评估均使用 LLM，存在同家族模型偏差风险；合成别名基准与真实企业私有库仍有差距。

## 6. 主要结论与发现

- **复杂度**：样例复杂度与效果呈非线性关系，**中等复杂度最优**。NOA ≥ 3 的样例比单 API 样例 Pass@10 提升约 7.3%–14.7%；但 NOA 过高（如 > 6）会出现性能下降。
- **可读性**：
  - 注释对简单样例更重要；复杂样例本身上下文丰富，注释缺失影响较小。
  - 一致的代码风格、逐行格式、中间步骤和清晰命名能提升样例有效性。
- **正确性**：语义错误危害远大于语法错误。错误影响排序为：**参数误用 > 不存在的方法 > 命名不一致 > 语法错误**；语义错误可造成约 18%–20% 性能下降，语法错误约 3%–5%。
- **ComboPrompt 效果**：
  - 在五个私有库基准上总体优于 Vanilla、DocPrompt 和 Evor-code，摘要报告最高约 **22% 准确率提升**。
  - 对 DeepSeek-R1 等长上下文推理模型、Ring/Pony 等长尾语言提升明显。
  - 增强后样例质量显著提高：平均 NOA 从 1.65 增至 5.44，LOC 从 2.42 增至 7.98，注释覆盖率从 40.5% 增至 100%，执行成功率从 66.3% 增至 100%。
  - 输出分析显示多步任务准确率提升，API 幻觉和参数误用减少。

## 7. 优点

- **问题视角新颖**：从“样例选择/检索”转向“样例内在质量”，系统分析复杂度、可读性和正确性。
- **方法简单且训练-free**：无需微调模型，离线增强一次后可复用，推理阶段额外成本低。
- **组合搜索有结构引导**：利用文档功能分组和跨功能采样，比随机拼接更可能生成有效多 API 样例。
- **质量闭环**：执行验证保证正确性，复杂度阈值保证信息量，风格精炼保证可读性。
- **实验较全面**：多模型、多基准、多语言、消融、成本和质量分析较完整。
- **实践价值强**：对私有库、长尾语言和文档样例不足场景具有可操作性。

## 8. 不足与局限

- **质量维度有限**：仅分析复杂度、可读性、正确性，未覆盖模块化设计、错误处理、数据多样性、上下文依赖等因素。
- **API 组合搜索较启发式**：功能分组后随机采样，可能产生无效组合并增加计算开销；未充分利用调用频率、依赖图等信号。
- **执行验证依赖环境**：需要可运行环境和测试/执行能力，对复杂依赖或非 Python 语言可能受限。
- **基准真实性有限**：MonkeyEval/BeatNumEval 为别名化合成基准，Ring/Pony 规模较小，不能完全代表真实企业私有库。
- **公平性与偏差风险**：Human 上界未覆盖所有数据集；未报告方差/显著性；增强和评估均依赖 LLM，可能存在模型偏差；部分结果缺失。
- **应用限制**：方法主要面向代码生成样例增强，复杂度阈值和风格改写可能不适用于所有 API 文档；未讨论隐私、安全及增强样例的版权/许可证问题。

（完）
