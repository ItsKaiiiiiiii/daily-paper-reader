---
title: "Skeleton-Guided-Translation: A Benchmarking Framework for Code Repository Translation with Fine-Grained Quality Evaluation"
title_zh: 骨架引导翻译：面向代码仓库翻译的细粒度质量评测基准框架
authors: "Xing Zhang, Jiaheng Wen, Fangkai Yang, Yu Kang, Pu Zhao, Junhao Wang, Maoquan Wang, Yufan Huang, Shengyu Fu, Elsie Nallipogu, Qingwei Lin, Yingnong Dang, Saravan Rajmohan, Dongmei Zhang"
date: 2025-11-01
pdf: "https://aclanthology.org/2025.findings-emnlp.986.pdf"
tags: ["query:quality-eng"]
score: 6.0
evidence: 仓库级代码翻译的细粒度质量评测与可维护性
tldr: "现有代码翻译基准多聚焦单个函数，忽视仓库级模块协同与依赖管理，且评测粒度粗、可维护性不足。本文提出骨架引导翻译框架，先翻译仓库骨架再据此精化整体翻译，并构建仓库级Java到C#翻译基准TRANSREPO-BENCH，支持细粒度质量评测。实验表明该框架能够揭示模块间一致性与依赖处理方面的质量问题。该工作为代码翻译产物的质量与可维护性度量提供了可复用基准，丰富了代码质量评测实践。"
source: EMNLP-2025-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp986/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 651, \"height\": 329, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp986/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1578, \"height\": 644, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp986/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1489, \"height\": 456, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp986/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 446, \"height\": 804, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp986/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 803, \"height\": 512, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp986/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 812, \"height\": 494, \"label\": \"Figure\"}, {\"url\": \"assets/figures/emnlp-2025-findings/anthology-2025findings-emnlp986/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 805, \"height\": 477, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp986/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 807, \"height\": 327, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp986/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1652, \"height\": 582, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp986/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 807, \"height\": 532, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp986/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 805, \"height\": 184, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp986/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 806, \"height\": 191, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp986/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 808, \"height\": 369, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp986/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 826, \"height\": 125, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp986/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 826, \"height\": 155, \"label\": \"Table\"}, {\"url\": \"assets/tables/emnlp-2025-findings/anthology-2025findings-emnlp986/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 820, \"height\": 183, \"label\": \"Table\"}]"
motivation: 现有代码翻译基准多针对单个函数，忽视仓库级模块协同与依赖管理，且评测粒度粗、可维护性不足。
method: "提出骨架引导翻译框架，先翻译仓库骨架再据此精化整体翻译，并构建仓库级Java到C#翻译基准TRANSREPO-BENCH。"
result: 该框架实现仓库级翻译的细粒度质量评测，能够揭示模块一致性与依赖处理方面的质量问题。
conclusion: 该工作为代码翻译产物的质量与可维护性度量提供可复用基准，丰富了代码质量评测实践。
---

## Abstract
Code translation benchmarks are essential for evaluating the accuracy and efficiency of LLM-based systems. Existing benchmarks mainly target individual functions, overlooking repository-level challenges like intermodule coherence and dependency management. Recent repository-level efforts exist, but suffer from poor maintainability and coarse evaluation granularity. We introduce Skeleton-Guided-Translation, a framework for benchmarking Java-to-C# translation at the repository level, featuring fine-grained quality evaluation. It follows a two-step process: first translating repository “skeletons”, then refining the entire repository guided by these skeletons. Based on this, we present TRANSREPO-BENCH , the first test-driven benchmark of high-quality Java repositories paired with C# skeletons, unit tests, and build configurations. Our adaptive unit tests support multiple and incremental translations without manual tuning, enhancing automation and scalability. We also propose fine-grained metrics that evaluate translation quality per test case, overcoming limitations of binary metrics in distinguishing build failures. Evaluations using TRANSREPO-BENCH reveal issues like broken cross-file references, showing that our structured approach reduces dependency errors and preserves interface consistency.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：LLM 已用于代码迁移与遗留系统现代化，但现有代码翻译基准多聚焦单个函数或竞赛题，忽视仓库级翻译中的模块协同、依赖管理、接口一致性和可维护性。
- **核心问题**：仓库级代码翻译缺乏系统化评测框架，具体表现为：
  - 缺少细粒度、可增量维护的翻译控制机制，局部修改可能迫使大范围重译；
  - 缺少仓库级并行语料，自动验证困难，代码相似度指标缺乏功能验证；
  - 现有指标偏粗，例如仅以“仓库是否构建成功”作为二值指标，无法区分部分正确与局部失败。
- **整体含义**：论文提出 **Skeleton-Guided-Translation** 框架与 **TRANSREPO-BENCH** 基准，将“仓库骨架”作为接口契约，以单元测试驱动仓库级 Java-to-C# 翻译评测，并提供按测试用例细分的质量度量。其目标是让仓库级翻译评测更可维护、可测试、可定位错误，并能支持增量翻译。

## 2. 方法论：核心思想与关键技术细节

- **核心思想**：先翻译仓库“骨架”，再在骨架约束下填充和精化完整仓库。骨架保留文件结构、类继承、方法签名、字段、命名空间和导入等接口信息，但将方法体替换为可编译的默认实现（如 `return null`、`return 0`、空构造函数等）。
- **两阶段流程**：
  1. **骨架翻译**：从源仓库提取结构骨架，并翻译为目标语言骨架，作为接口“合同”；
  2. **骨架引导的完整翻译**：LLM 在目标骨架中填充方法实现，依据骨架保持跨文件依赖和接口一致性。
- **骨架提取流程**：
  - 使用 Tree-sitter 解析源文件生成 AST；
  - 遍历 AST 提取类、方法、字段、继承与依赖关系；
  - 将方法体替换为类型匹配的默认返回；
  - 保留包/命名空间、`import/using`、静态成员和必要字段初始化，确保骨架可编译。
- **测试驱动评测**：
  - 将源仓库单元测试翻译为 C#/NUnit 测试，并在 Java 骨架与 C# 骨架上分别执行，验证测试语义一致性；
  - 对测试相关代码进行函数级插桩，追踪被调用代码并结构映射到 C#；
  - 将翻译后的函数插入可编译骨架中，使用 `dotnet build` 与 `dotnet test` 执行，避免无关编译错误阻断全部测试。
- **细粒度指标**：
  - **Build Success Rate**：可编译的单元测试/测试相关代码比例；
  - **Unit Test Success Rate**：在可编译测试中通过的比例；
  - 按仓库和测试用例评分并平均，避免二值“构建成功/失败”掩盖部分成功。
- **框架角色**：骨架既是评测时的统一接口基线，也可用于新基准构建；在真实翻译场景中为可选组件，但有助于结构保持、增量翻译和系统化单测。

## 3. 实验设计：数据集、Benchmark 与对比方法

- **Benchmark**：**TRANSREPO-BENCH**，包含 13 个 Java 仓库翻译任务，每个任务由 `<源仓库, 目标 C# 骨架, 目标单元测试, 测试环境>` 构成。
- **源仓库来源**：从 `java-design-patterns` 中选取开源 Java 项目，要求 100+ stars、有测试工作流、本地测试通过；覆盖多种设计模式，仓库规模从较小到较大不等。
- **目标环境**：C# 骨架、NUnit 单元测试、Docker 测试环境、YAML 构建配置及 Maven/Gradle 到 NuGet 的依赖映射。
- **测试覆盖**：Java 测试覆盖率约 **96.14%**（JaCoCo），C# 行覆盖率约 **94.8%**（Coverlet）。
- **对比模型**：GPT-4o、GPT-4o-mini、GPT-4-turbo、GPT-o1-mini、DeepSeek-v3、DeepSeek-r1、Claude-3.5-sonnet、Qwen-plus，共 8 个模型。
- **主要实验组**：
  - 8 个模型在 13 个仓库上进行 3 轮迭代翻译，报告构建率与单元测试通过率；
  - 与 **RepoTransBench** 的粗粒度评测方式对比；
  - 有骨架 vs 无骨架消融；
  - 粗粒度反馈 vs 细粒度反馈对比；
  - 增量翻译实验：在 `bytecode` 仓库上进行 10 次增量任务、5 次试验，比较有/无骨架引导；
  - 编译与运行时错误分布及三轮迭代变化分析。
- **评价方式**：以构建成功率、单元测试通过率、增量构建成功率和错误类型变化为主要指标；未与 AlphaTrans 等系统进行直接端到端系统对比。

## 4. 资源与算力

- 论文**未明确报告 GPU 型号、数量、训练时长或推理算力消耗**。
- 实验主要是对现有 LLM 的推理评估，未涉及模型训练；使用 GPT-4o 辅助骨架和单元测试翻译，并使用 Docker、`.NET` 构建与测试环境执行评测。
- 文中明确提到的人工资源成本包括：基准构建约 **340 人时**；骨架结构/功能等价性人工验证约 **72 人时**；骨架修复平均约 **105 分钟/仓库**。

## 5. 实验数量与充分性

- **实验规模**：核心评估约为 **8 个模型 × 13 个仓库 × 3 轮迭代**，另有有无骨架、粗细反馈、增量翻译、与 RepoTransBench 对比及错误分析等多组实验。
- **充分性**：
  - 覆盖了多种经典与 SOTA LLM，包含构建率、单测通过率和错误类型分析，消融实验较有针对性；
  - 增量翻译实验验证了骨架对维护性的作用；
  - 但仓库数量仅 13 个，且均来自 `java-design-patterns` 这一相对同质的开源设计模式库，域覆盖有限；
  - 仅验证 Java-to-C#，跨语言泛化主要是方法论证，缺少其他语言对的实证；
  - 未报告随机种子、置信区间或统计显著性，模型 API 的非确定性可能影响结果稳定性；
  - 骨架与测试仍需人工修复，可能引入主观性和复现差异；
  - 论文中个别数字表述存在不一致（如 DeepSeek-r1 构建率一处写 73.77%，表 2 为 73.32%），阅读和复现时需核对。
- **公平性**：统一骨架和统一单测为不同模型提供了较一致的接口基线，评测思路较公平；但人工修复质量、模型版本/调用参数、测试覆盖差异和未报告方差会削弱严格可比性。

## 6. 主要结论与发现

- 仓库级代码翻译仍然困难：即使 SOTA 模型，表 2 汇总的最高单元测试通过率仅 **26.65%**（DeepSeek-r1），最高构建率约 **73.32%**。
- 构建成功率高但功能测试通过率低，说明“能编译”远不等于“语义正确”。
- 骨架显著提升可构建性和可测试性：GPT-4o 无骨架时构建率/单测通过率约为 **3.3%/3.3%**，有骨架时约为 **58.17%/17.97%**（第 1 轮）。
- 细粒度反馈优于粗粒度反馈：细粒度反馈在构建率和单测成功率上总体更好，能提供更可操作的错误定位。
- 骨架支持增量维护：在 `bytecode` 仓库的增量实验中，骨架引导

在 `bytecode` 仓库的增量实验中，骨架引导相较无骨架方式取得了更高的增量构建成功率，并减少了因接口或依赖不一致引发的连锁修改，说明骨架可作为维护阶段的结构约束，使局部变更的影响范围更可控。三轮迭代中，编译错误与运行时错误总体呈下降趋势，但测试断言失败仍占较高比例，表明语义级正确性仍是仓库级翻译的主要瓶颈。总体来看，骨架提升了“可构建、可测试、可增量维护”的能力，但距离高功能正确率仍有明显差距；TRANSREPO-BENCH 则提供了可定位、可细分、可复用的仓库级翻译评测基线。

## 7. 实践启示与后续方向

- **对工程实践**：在仓库级迁移中，可先稳定接口骨架与依赖关系，再逐步填充实现；骨架可作为团队协作、增量提交和回归测试的共同契约，降低大范围重译成本。
- **对评测方法**：以单元测试通过率替代单一“构建成功”二值指标，有助于区分部分正确、局部失败与完全失败；按测试用例细分评分更利于定位错误和比较模型。
- **对模型使用**：细粒度反馈比粗粒度反馈更有价值，说明评测框架应尽量提供可操作的错误定位信息，而不仅是整体成败信号。
- **后续研究**：可扩展至更多仓库类型、更多语言对和更大规模项目；报告随机种子、置信区间与统计显著性；减少人工修复对基准构建的影响；结合静态分析、测试生成与增量依赖分析，进一步提升仓库级翻译的语义正确性和可维护性。

（完）
