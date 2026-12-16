---
title: "CodeFlowBench: A Multi-turn, Iterative Benchmark for Complex Code Generation"
title_zh: CodeFlowBench：面向复杂代码生成的多轮迭代基准
authors: "Sizhe Wang, Zhengren Wang, Dongsheng Ma, Yongan Yu, Rui Ling, Zhiyu Li, Feiyu Xiong, Wentao Zhang"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.acl-long.201.pdf"
tags: ["query:quality-eng"]
score: 4.0
evidence: 面向可维护可测试代码生成的多轮迭代复用基准
tldr: 现代软件开发要求代码可维护、可测试并支持模块化复用，但现有代码生成评测多为单轮从零实现。论文形式化多轮迭代复用范式codeflow，并推出CodeFlowBench，包含竞赛题与GitHub仓库两部分共五千余道题目，用以评估模型跨轮复用已有函数的能力。实验揭示了模型在多轮复用与维护性导向生成上的明显短板，为代码质量相关的能力评估提供了新基准。
source: ACL-2026-Long
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 719, \"height\": 1455, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 717, \"height\": 1143, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1464, \"height\": 782, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 798, \"height\": 964, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1499, \"height\": 485, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 801, \"height\": 811, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 1120, \"height\": 948, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 1604, \"height\": 1386, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1538, \"height\": 1244, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 1281, \"height\": 2137, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 1586, \"height\": 464, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 1272, \"height\": 1551, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 861, \"height\": 723, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long201/fig-014.webp\", \"caption\": \"\", \"page\": 0, \"index\": 14, \"width\": 1377, \"height\": 988, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1666, \"height\": 1648, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1665, \"height\": 837, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 795, \"height\": 324, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 800, \"height\": 165, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 709, \"height\": 215, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 799, \"height\": 173, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 1550, \"height\": 435, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 1531, \"height\": 530, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1485, \"height\": 315, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 1635, \"height\": 584, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 1334, \"height\": 458, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 1202, \"height\": 436, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 1345, \"height\": 335, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long201/table-014.webp\", \"caption\": \"\", \"page\": 0, \"index\": 14, \"width\": 1082, \"height\": 505, \"label\": \"Table\"}]"
motivation: 现有代码生成评测多为单轮从零编写，忽视了可维护、可复用、模块化的真实开发需求。
method: 形式化多轮迭代复用范式codeflow，构建含竞赛题与真实仓库两部分的大规模基准及自动更新流程。
result: 评测显示当前模型在多轮函数复用与维护性导向的代码生成上表现明显不足。
conclusion: 该基准补充了代码复用与可维护性维度的评测，为代码质量研究提供支撑。
---

## Abstract
Modern software development demands code that is maintainable, testable, and scalable by organizing the implementation into modular components with iterative reuse of existing codes. We formalize this iterative, multi-turn paradigm as codeflow and introduce CodeFlowBench , the first benchmark designed to comprehensively evaluate LLMs’ ability to perform codeflow - implementing new functionality by reusing existing functions over multiple turns. CodeFlowBench comprises two complementary components: CodeFlowBench-Comp, a core collection of 5,000+ competitive programming problems from Codeforces updated via an automated pipeline and CodeFlowBench-Repo, which is sourced from GitHub repositories to better reflect real-world scenarios. Furthermore, a novel evaluation framework featured dual assessment protocol and structural metrics derived from dependency trees is introduced. Extensive experiments reveal significant performance degradation in multi-turn codeflow scenarios. Furthermore, our in-depth analysis illustrates that model performance inversely correlates with dependency complexity. These findings not only highlight the critical challenges for supporting real-world workflows, but also establish CodeFlowBench as an essential tool for advancing code generation research.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：现代软件开发强调代码的**可维护性、可测试性与可扩展性**，通常通过模块化拆分、函数复用和迭代式实现来完成。敏捷开发、持续集成等实践都要求开发者“边实现、边复用、边集成”。
- **现有基准的不足**：
  - HumanEval、MBPP 等以**单轮、独立函数生成**为主，复杂度和依赖环境有限。
  - BigCodeBench、SWE-Bench 等虽更贴近真实开发，但仍以**单轮代码生成/修改**或少量轮次为主，未系统评估多轮迭代能力。
  - 少数多轮基准（如 MTPB）偏重单函数编程，缺少单元测试和真实依赖结构。
  - 静态数据集存在**数据污染**风险，且更新机制不足。
- **核心问题**：现有评测无法回答“LLM 能否在真实开发工作流中，通过多轮迭代、复用已有函数来完成复杂代码实现”。
- **论文含义**：作者将这种“**通过多轮迭代复用已有函数来实现新功能**”的范式形式化为 **codeflow**，并提出 **CodeFlowBench**，这是首个面向多轮、迭代式复杂代码生成的综合基准。其目标是同时覆盖**算法推理深度**与**真实软件工程广度**，并揭示当前模型在依赖管理与跨轮一致性上的关键短板。

## 2. 方法论

### 2.1 核心思想

- 将原本“单块式”的完整解决方案，按照**函数依赖树**自底向上拆解为多个子问题。
- 每一轮只要求模型实现一个目标函数，并允许其复用此前已实现的前序函数；最终轮完成顶层函数。
- 该范式对应真实开发中的模块化、单一职责与关注点分离原则。

### 2.2 数据构建管线

论文设计了一个自动化、轻量化的两阶段管线：

- **数据准备阶段（主要面向 CodeFlowBench-Comp）**
  - 从 Codeforces 抓取题目描述、输入输出、测试样例、难度评级、标签等元数据。
  - 抓取官方题解/社论内容，处理不同博客格式，定位各子题对应段落。
  - 使用 DeepSeek-R1 将题解整理为**模块化、可解析的 Python 解决方案**。
  - 通过 Codeforces 官方提交系统自动验证，仅保留能通过全部官方测试的代码。

- **子问题生成阶段（通用框架）**
  - 对验证后的解决方案进行 **AST 解析**，提取函数调用依赖并进行拓扑排序。
  - 将每个函数视为一个独立子问题，使用 DeepSeek-V3 将其逻辑反译为自然语言描述。
  - 执行完整程序并对函数调用进行插桩，捕获输入—输出对，作为各子问题的**单元测试**；顶层函数使用官方测试用例。
  - 对测试用例去重并限制数量，保证覆盖性与简洁性。
  - 自动标注整体轮数、依赖深度、依赖结构复杂度等结构标签。

### 2.3 评估框架

- **任务定义**：
  - 多轮设置：第 \(t\) 轮模型接收目标函数签名 \(F_t\)、子问题描述 \(S_t\)、整体背景 \(B\) 以及前序已实现函数 \(\{C_1,\dots,C_{t-1}\}\)，生成当前函数 \(C_t\)。
  - 单轮基线：模型在一次性响应中生成所有子问题函数，作为对照。
- **评价指标**：
  - **Pass@k**：最终整体成功率。
  - **Pass Turn（PT）**：模型首次失败的轮次，用于定位失败阶段。
  - **Pass Depth（PD = D − d）**：自底向上编程中已通过的工作深度。
  - **APT / APD**：按轮次或深度分组的平均通过轮次/深度；并定义 APT@k、APD@k。
  - **Dependency Structure Complexity（DSC）**：
    \[
    \text{DSC} = \frac{\text{Overall-Turns}}{\text{Overall-Depth}}
    \]
    用于衡量依赖结构的复杂程度，值越高表示结构越复杂。
- **双评估协议**：同时比较多轮迭代生成与单轮整体生成，直接量化多轮范式带来的性能变化。
- **误差分类**：将多轮失败归为：
  - **Incomplete Reasoning（IR）**：推理不完整，边界情况或算法选择失败。
  - **Insufficient Globalization（IG）**：全局上下文管理不足，如漏写 import、共享状态处理错误。
  - **Instruction Misinterpretation（IM）**：误解子问题与整体目标的关系，错误复用或集成函数。

## 3. 实验设计

- **数据集/场景**：
  - **CodeFlowBench-Comp**：5,258 道 Codeforces 竞赛题，强调算法推理深度；实验选取最近 1,000 题作为测试子集，以降低污染与评测开销。题目依赖深度集中在 2 左右，交互轮次可达 7 轮以上。
  - **CodeFlowBench-Repo**：基于 DomainEval 从高质量 GitHub 仓库构造，覆盖 Basic、Cryptography、Network、System、Visualization 五个领域。最终包含约 70 道高质量多轮题，并补充每领域 12 道单轮题以平衡评测；多轮题最高 9 轮、依赖深度可达 4。
- **Benchmark 指标**：Pass@1、APD@1、APT@1，并按依赖深度、轮次、DSC 区间分组分析。
- **对比方法/模型**：共评估约 19–20 个闭源与开源模型，包括：
  - 闭源：GPT-5、GPT-5-mini、o3-mini、o1-mini、GPT-4.1-mini、GPT-4o-mini、Gemini-2.5-flash-thinking、Gemini-3-flash-thinking、Claude-4-Sonnet、Claude-4.5-Sonnet。
  - 开源：Llama-3.1-8B、Qwen2.5-Coder-7B、Qwen3-8B、Qwen2.5-Coder-32B、Qwen3-Coder-30B-A3B、Llama-3.3-70B、Qwen2.5-72B、DeepSeek-V3、DeepSeek-R1。
- **实验类型**：
  - 多轮 vs 单轮主实验。
  - 按依赖深度、轮次、DSC 的分层分析。
  - APT@1 与 APD@1 一致性验证。
  - 误差类型人工抽样统计。
  - 消融实验：LLM 使用对子问题描述/结构的影响、软件质量指标、数据污染检查、fail-stop vs non-stop、拓扑排序敏感性。
  - 统计显著性：使用 1,000 次 bootstrap 重采样给出置信区间；分层采样用卡方检验验证代表性。

## 4. 资源与算力

- 论文**未明确报告 GPU 型号、数量或训练时长**；该工作主要是基准构建与推理评估，**不涉及模型训练**。
- 文中给出的资源信息主要是数据构建阶段的 LLM API 成本估算：
  - 生成解决方案代码：约每題 3K 输入、5K 输出 token，5K+ 题总成本约 **450 元人民币**。
  - 生成子问题描述：约每題 3K 输入、1K 输出 token，总成本约 **70 元人民币**。
- 推理评估超参数：API 与本地均设 temperature=0.6、top-p=1.0、frequency penalty=0.0；最大生成长度 API 为 5,000 token，本地为 10,000 token。
- CodeFlowBench-Repo 使用 Docker 容器封装依赖环境，以保证可复现性。

## 5. 实验数量与充分性

- **实验规模**：
  - 主实验覆盖约 20 个模型 × 2 个数据集 × 多轮/单轮 × Pass@1/APD@1/APT@1。
  - CodeFlowBench-Comp 使用 1,000 题测试子集；CodeFlowBench-Repo 规模较小，约 130 题。
  - 进行了多组消融与专项分析：LLM 生成鲁棒性、代码质量指标、污染检查、fail-stop 对比、拓扑排序稳定性、误差类型统计、DSC 热图、轮次性能曲线等。
- **充分性**：
  - 模型覆盖闭源与开源、不同参数规模与推理增强模型，比较维度较全面。
  - 同时报告单轮与多轮结果，并引入 APD/APT/DSC 等结构指标，能定位“在哪一轮、哪一深度失败”。
  - 使用 bootstrap 置信区间和卡方检验，统计严谨性较好。
  - 消融实验覆盖了数据构建、评估协议和排序敏感性等关键质疑点。
- **客观性与公平性**：
  - 多轮与单轮使用不同提示模板，但目标问题相同；单轮基线将全部子问题描述合并，属于合理对照。
  - fail-stop 协议可能放大早期错误，但作者用 non-stop 实验说明增益有限，支持结论稳健。
  - CodeFlowBench-Repo 样本量较小，导致置信区间较宽；误差类型为作者人工抽样标注，样本量未详细展开。
  - 整体实验设计较充分，但对 Repo 子集的统计功效和人工标注规模仍需谨慎看待。

## 6. 主要结论与发现

- **多轮性能显著下降**：多数模型多轮 Pass@1 低于 30%；推理增强模型（如 DeepSeek-R1、o3-mini）单轮成绩较强，但多轮下降可超过 50%。GPT-5 相对更稳定。
- **依赖复杂度与性能负相关**：随着轮次、依赖深度和 DSC 增加，模型性能明显下降；多数模型仅能较好解决 DSC=1 的线性依赖问题，DSC 稍高即显著失败。轮次超过 6 后，顶尖模型也几乎无法解决。
- **深度依赖呈“容量筛选”效应**：浅层依赖更依赖推理能力，深层依赖更依赖参数容量；Qwen2.5-72B 在 Repo 上明显优于 7B/32B 版本。
- **SOTA 模型表现全谱优势**：Gemini-3-flash-thinking 在 Comp 上最强，GPT-5 在 Repo 上更强；二者在浅层推理与深层集成上均较均衡。
- **错误类型分化**：Comp 主要受 IR 限制，Repo 更突出 IG 与 IM；不同模型瓶颈不同，DeepSeek-V3/o1-mini 更受 IM 限制，Gemini-3-Flash 的瓶颈回到 IR。
- **多轮生成代码质量更高**：多轮设置下函数数量更多、注释密度更高、单函数 SLOC 与圈复杂度更低，说明迭代分解有助于抑制单块式复杂代码。
- **污染与稳健性检查**：按时间切片未发现新题显著退化；fail-stop 与 non-stop 差异较小；拓扑排序变化对 APD/APT 影响很小。

## 7. 优点

- **首个系统化 codeflow 基准**：明确形式化“多轮迭代复用已有函数”的开发范式，填补单轮生成与真实迭代开发之间的评测空白。
- **自动化依赖感知管线**：基于 AST 的函数依赖分解、拓扑排序、自然语言反译和插桩测试生成，流程可扩展、可验证。
- **双重数据来源**：Comp 提供高难度算法题与持续更新能力，Repo 提供真实仓库与多领域软件工程场景，互补性强。
- **评估指标有针对性**：APD/APT/DSC 能刻画失败轮次与依赖深度，比单一 Pass@k 更能诊断多轮能力。
- **验证严格**：Codeforces 官方判题验证、单元测试、Docker 环境、bootstrap 置信区间、污染检查与多项消融，整体可信度较高。
- **分析深入**：不仅报告分数，还给出误差类型、代码质量、拓扑排序稳定性、fail-stop 影响等细粒度分析。

## 8. 不足与局限

- **Repo 子集规模偏小**：最终多轮题仅约 70 道，领域分布不均衡，统计置信区间较宽，可能影响结论稳定性。
- **语言与来源受限**：

- 主要覆盖 Python，未涵盖多语言项目、跨语言调用、构建/配置系统与运行时环境差异；Comp 来自竞赛题，Repo 来自特定高质量 GitHub 仓库，虽互补但不等同真实企业代码库，外部效度仍有限。
  - 子问题自然语言描述由 LLM 反译生成，可能改变原始意图、遗漏隐含约束或引入风格偏差；这会同时影响任务难度与模型理解方式，需谨慎区分“编程能力”与“理解生成描述的能力”。
  - 依赖提取主要依赖 AST 与静态分析，对动态调用、反射、高阶函数、条件导入、猴子补丁等支持有限，可能低估或错判依赖结构；拓扑排序敏感性实验只覆盖有限扰动，不能完全排除排序策略对结果的影响。
  - 插桩生成的单元测试来自完整程序执行轨迹，可能只覆盖已触发路径，边界条件、异常路径和随机性场景覆盖不足；顶层官方测试与子问题测试的分布差异也可能影响公平性。
  - 多轮协议采用固定自底向上顺序与 fail-stop 设置，真实开发允许回溯、重构、跨文件协作和需求变更；non-stop 实验虽缓解早期错误放大问题，但未完全模拟真实迭代工作流。
  - 评估以 Pass@1 为主，未充分报告多次采样方差或 Pass@k 的完整曲线；闭源 API 模型存在版本漂移，temperature 等超参与提示模板也可能影响可复现性。
  - 未涉及模型训练/微调，也未评估工具使用、检索增强、IDE 集成、人类反馈等更真实开发环节；成本估算仅覆盖 API token，不含人工构建、维护与长期更新成本。
  - 数据污染检查基于时间切片，不能完全排除训练数据泄露；Repo 数据的许可证、隐私与合规问题未充分展开。
  - 误差分类依赖人工抽样，类别边界可能主观，标注者一致性与样本规模未详细报告，相关结论宜视为探索性发现。

## 9. 对后续工作的启示

- **评测范式**：应从“单函数正确性”转向“依赖感知的多轮集成能力”，将失败定位到具体轮次与依赖深度，而不仅报告最终通过率。
- **模型改进方向**：需要增强跨轮上下文管理、函数复用一致性、全局依赖追踪与错误恢复能力；仅提升单轮算法推理未必能转化为多轮工程能力。
- **基准扩展**：未来可引入多语言仓库、动态依赖、跨文件修改、工具调用与交互式回溯，并建立持续更新与防污染机制。
- **评估严谨性**：应扩大 Repo 子集规模，报告多次采样方差与标注者一致性，并补充人类开发者对照，以更好衡量基准的现实意义。

（完）
