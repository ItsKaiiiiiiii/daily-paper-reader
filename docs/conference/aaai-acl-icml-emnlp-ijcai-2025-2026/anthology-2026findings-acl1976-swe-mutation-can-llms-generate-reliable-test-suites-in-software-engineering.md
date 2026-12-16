---
title: "SWE-Mutation: Can LLMs Generate Reliable Test Suites in Software Engineering?"
title_zh: SWE-Mutation：大模型能否生成可靠的软件工程测试套件？
authors: "Yuxuan Sun, Yuze Zhao, Yufeng Wang, Yao Du, Zhiyuan Ma, Jinbo Wang, Mengdi Zhang, Kai Zhang, Zhenya Huang"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.1976.pdf"
tags: ["query:quality-eng"]
score: 6.0
evidence: 评估大模型生成测试套件质量与判别力的基准
tldr: 高质量测试套件稀缺且人工标注成本高，大模型自动生成的测试往往流于表面、缺乏判别力，制约了软件工程能力评测与强化学习反馈信号的质量。本文提出SWE-Mutation基准，从变异检测与判别能力角度系统评估大模型生成测试套件的可靠性。评测结果显示模型生成的测试套件整体判别力不足，难以直接充当高质量测试。该工作为测试质量与交付物质量度量提供了新的评测基准，推动测试套件质量研究。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1976/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 805, \"height\": 424, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1976/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1341, \"height\": 759, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1976/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 810, \"height\": 415, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1976/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 745, \"height\": 551, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1976/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1656, \"height\": 580, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1649, \"height\": 403, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1653, \"height\": 478, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1654, \"height\": 476, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 770, \"height\": 326, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 837, \"height\": 478, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 800, \"height\": 232, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 587, \"height\": 305, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 838, \"height\": 262, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1651, \"height\": 462, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 748, \"height\": 199, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 838, \"height\": 413, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 810, \"height\": 341, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1976/table-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 1646, \"height\": 620, \"label\": \"Table\"}]"
motivation: 高质量测试套件稀缺且标注成本高，大模型自动生成的测试往往流于表面、缺乏判别力，限制了软件工程能力评测与训练信号质量。
method: 提出SWE-Mutation基准，从变异检测与判别能力等角度评估大模型生成测试套件的可靠性。
result: 实验表明现有模型生成的测试套件判别力普遍不足，难以直接作为高质量测试使用。
conclusion: 该工作为测试套件质量度量提供了基准，推动测试质量与交付物质量的系统化评测研究。
---

## Abstract
Evaluating software engineering capabilities has become a core component of modern large language models (LLMs); however, the key bottleneck hindering further scaling lies not in the scarcity of high-quality solutions, but in the lack of high-quality test suites. Test suites are indispensable both for synthesizing program repair trajectories and for providing precise feedback signals in reinforcement learning. Unfortunately, due to the high cost and difficulty of annotation, high-quality test suites have long been hard to obtain, while those automatically generated by LLMs tend to be superficial and lack sufficient discriminative power. As a first step toward constructing high-quality test suites, we introduce SWE-Mutation, a benchmark for evaluating LLM-generated test suites. The benchmark characterizes test suites by introducing systematically mutated solutions that attempt to “fool” the test suites and pass validation. We further propose an agentic, language-agnostic framework for automatically generating complex mutants. Our benchmark consists of 2,636 mutated variants derived from 800 original instances and includes a multilingual subset spanning nine programming languages. Experiments on seven LLMs reveal that even DeepSeek-V3.1 achieves only 10.20% verification and 36.15% detection rates, highlighting the inadequacy of current LLMs. Additionally, our agentic mutation strategy enhances realism, reducing average detection rates from 71.04% to 39.81% compared to conventional methods. These findings expose persistent deficiencies in the ability of current LLMs to generate reliable and discriminative test suites.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：在 LLM 软件工程能力评测中，核心瓶颈已经从缺少高质量解法，转为缺少高质量测试套件。测试套件既用于合成程序修复轨迹，也用于强化学习提供精确反馈信号。
- **关键矛盾**：高质量测试套件人工标注成本高、难度大；LLM 自动生成的测试往往只覆盖表面行为，缺乏判别力，难以发现细微缺陷，容易高估模型能力。
- **核心问题**：如何系统评估 LLM 生成测试套件的可靠性与判别力，并构建更贴近真实缺陷的评测基准。
- **整体含义**：论文提出 **SWE-Mutation**，通过“语义复杂变异体”检验测试套件能否杀死那些试图蒙混过关的错误实现，为测试生成/修复能力提供更严格的评测标准。

## 2. 方法论

### 2.1 核心思想

- 以真实 GitHub 仓库、真实 issue、golden solution 和 golden test suite 为基础，自动生成 **复杂、语义级、近似真实错误的变异体**。
- 用这些变异体“欺骗”模型生成的测试套件：若测试套件无法检测变异体，说明其判别力不足。
- 强调仓库级环境、Agent 交互、多语言支持和语义变异，区别于传统规则变异或静态 few-shot 变异。

### 2.2 Agentic Mutation Framework

框架包含四个模块：

1. **Locate 模块**
   - 将可变异文件限制在 golden solution 修改过的文件范围内。
   - 使用 Tree-sitter 解析代码，并从 golden test suite 的 **Fail-to-Pass（F2P）测试**中提取执行轨迹。
   - 将执行轨迹映射到结构图，帮助模型理解调用关系、测试逻辑和缺陷触发路径。

2. **Mutation 模块**
   - 要求模型在限定范围内注入语义缺陷，并给出修改理由。
   - 归纳五类变异策略：
     - A：违反 API 规范与契约（如默认参数、参数顺序、异常类型、只读契约）。
     - B：边界与条件逻辑操纵（如 off-by-one、删除空值检查、反转布尔逻辑）。
     - C：类型与数据形态改变（如破坏隐式类型转换、降低数值精度、混淆文本/字节编码）。
     - D：有状态逻辑与调用序列破坏（如初始化/重置不完整、破坏幂等性、顺序依赖、递归状态泄漏、全局状态污染）。
     - E：测试期望对齐（如改变错误消息、将隐式行为显式化）。
   - 每次选择一类策略生成变异体。

3. **Judge 模块**
   - 三重约束验证：
     - 修改必须位于 golden solution 触及的文件；
     - 变异体必须成功应用并通过语法/编译检查；
     - 必须至少使一个 F2P 测试失败。
   - 不满足条件则返回 Mutation 模块在重试上限内修改。

4. **Self-Play 模块**
   - 为筛除“平凡变异体”，先采样多个候选变异体。
   - 让模型在原始任务设置下生成 10 个测试套件。
   - 评估候选变异体对这些测试套件的存活率。
   - 保留成功逃避超过 3 个测试套件的候选，并选取前 50%，以提升变异体难度和判别力。

### 2.3 任务定义

- **Test Generation**：仅给定测试文件路径，要求模型从零生成完整测试套件。
- **Test Repair**：给定不完整或存在缺陷的现有测试套件，要求通过新增或修改测试函数修复，使其能检测当前仓库中的 bug。
- 两个任务均要求：
  - 能检测原始 buggy 仓库中的问题；
  - 不误杀 golden solution；
  - 尽可能杀死更多变异体。

### 2.4 评估指标

- **Pass@1**：单次生成是否形成可应用、可执行、无编译错误的合法 git diff。
- **Verified Reproduction Rate（VRR）**：
  - 测试套件在原始 buggy 代码上失败；
  - 在修复后的 golden 代码上通过；
  - 衡量“有效复现问题”的比例。
- **Relative Detection Rate（RDR）**：
  - 关注原始测试套件未能杀死的变异体中，模型生成测试套件额外杀死的比例。
  - 公式为：
    \[
    RDR=\frac{\sum_{i=1}^{N}|M_{gen}^{(i)}\setminus M_{base}^{(i)}|}{\sum_{i=1}^{N}|M^{(i)}\setminus M_{base}^{(i)}|}
    \]
  - 采用微平均，使每个变异体等权。
  - 在 test repair 中衡量增量检测能力；在 test generation 中因 \(M_{base}=\varnothing\)，退化为绝对变异杀死率。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- **SWE-Mutation 主集**：
  - 基于 SWE-bench Verified；
  - 500 个 Python 实例，来自 11 个 GitHub 仓库；
  - 生成 1,664 个变异体；
  - 每个实例配备 3–5 个变异体。
- **SWE-Mutation-Multilingual 子集**：
  - 基于 SWE-bench-Multilingual；
  - 300 个实例，972 个变异体；
  - 覆盖 9 种非 Python 语言：C、C++、Java、TypeScript、JavaScript、Rust、Go、PHP、Ruby；
  - 与 Python 合计覆盖 10 种语言。
- **总量**：800 个原始实例、2,636 个变异体。
- 任务覆盖：test generation 和 test repair；多语言子集主要评估 test repair。

### 3.2 模型与 Agent 框架

- 评估 7 个主流模型：
  - Claude Sonnet 4.5、Claude Sonnet 3.7；
  - DeepSeek-V3.1；
  - Qwen3-Coder-480B-A35B-Instruct；
  - Kimi K2-0905；
  - GPT-oss-120B；
  - GLM-4.6。
- 使用两种 Agent 框架：
  - **Mini-Swe-Agent**：轻量、约 100 行 Python，仅通过 bash 命令交互；
  - **Claude Code**：面向 Claude 的 CLI Agent，使用专用 Edit 等工具。
- 变异体生成默认使用 Claude Sonnet 4 作为 Agent 基础模型。

### 3.3 对比方法与消融

- **变异策略对比**：
  - 规则变异：cosmic-ray 变异算子；
  - few-shot LLM 变异：Claude-4 + 示例提示；
  - 本文 Agentic 语义变异。
- **Locate 模块消融**：
  - 有/无文件范围约束与结构图；
  - 比较 Validity Rate 和 F2P Trigger Rate。
- **生成器家族偏差分析**：
  - 将变异生成 backbone 从 Claude-4 替换为 DeepSeek-V3.1、Qwen3-Coder；
  - 在 500 个实例上重新生成变异体并重评 7 个模型；
  - 报告 bootstrap 95% CI、RDR 变化及 Spearman 排名相关性。
- **统计可靠性分析**：
  - 实例级 bootstrap 10,000 次重采样；
  - 对最优模型与其他模型做 Wilcoxon signed-rank 检验。
- **其他分析**：
  - 变异体质量指标：Compilability、Realistic Rate、Coupling Rate；
  - 跨语言失败模式定性分析；
  - 3 个案例研究：副作用、内存安全、解析器状态；
  - 黄金测试对 SWE-bench Verified 解决率的增益对比。

## 4. 资源与算力

- 论文**未明确报告**训练或评测所使用的 GPU 型号、数量、显存、总推理时长或 API 调用成本。
- 本文主要是 benchmark 构建与推理评测，未涉及模型训练；但 Agent 交互、变异生成、Self-Play 及多模型评测的计算开销未量化说明。
- 因此，算力与成本可复现性信息不足。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 7 个模型 × 2 个 Agent 框架 × 2 个任务（test repair / test generation），形成主结果表；
  - 多语言子集：5 个模型 × 9 种语言；
  - 3 种变异策略对比；
  - Locate 模块消融；
  - 2 种非 Claude 变异 backbone 的鲁棒性实验；
  - bootstrap 置信区间与 Wilcoxon 显著性检验；
  - 变异体质量的三指标对比；
  - 3 个失败案例的定性分析；
  - 跨 9 种语言的失败模式归纳；
  - 黄金测试对 SWE-bench Verified 解决率的影响实验。
- **充分性评价**：
  - 主实验覆盖模型、框架、任务和语言维度，较全面；
  - 对 Claude 同家族偏差做了较系统的控制实验，并报告统计显著性；
  - 但多语言部分仅评估 test repair，且只使用 Mini-Swe-Agent 和 5 个模型，未覆盖 test generation；
  - 变异策略对比和变异体特征分析基于 100 个变异体/25 个实例的子集，规模相对有限；
  - 跨语言失败分析为定性总结，未给出严格定量统计；
  - 缺少人类专家对生成测试质量或变异体真实性的独立评估。
- **公平性评价**：
  - 使用统一任务提示、统一 Agent 框架和统一指标；
  - 对生成器家族偏差进行了控制，RDR 变化均在 1.5 个百分点内，95% CI 覆盖 0，Spearman 排名相关性为 0.96 和 0.93；
  - 但 Claude Code 为专有框架，对不同模型的可获得性和适配性可能不完全对等；
  - 变异体由模型自动生成并自动筛选，仍可能隐含对特定模型弱点的偏向。

## 6. 主要结论与发现

- **当前 LLM 生成测试套件的可靠性仍不足**：
  - 即使 DeepSeek-V3.1 在 test generation 下也仅达到 10.20% VRR、36.15% RDR；
  - Pass@1 普遍较高，但 VRR 明显更低，说明“语法正确”远不等于“逻辑有效”。
- **Claude Sonnet 4.5 综合表现最佳**：
  - 在 Claude Code 的 test repair 任务中达到 59.20% VRR、81.15% RDR；
  - 在 Mini-Swe-Agent 的 test generation 中为 29.80% VRR、63.70% RDR。
- **Test generation 明显难于 test repair**：
  - 从零构造完整测试套件比修复已有测试更具挑战性。
- **Agent 框架影响基础能力，但不必然提升深层判别力**：
  - Claude Code 相比 Mini-Swe-Agent 普遍提升 Pass@1 和 VRR；
  - RDR 无显著同步上升，说明检测复杂语义变异体更依赖模型自身对仓库语义的理解。
- **多语言性能显著下降**：
  - Claude Sonnet 4.5 在 Python test repair 上 VRR 42.60%、RDR 79.30%；
  - 多语言平均降至 VRR 33.33%、RDR 58.33%；
  - Java、PHP、Rust 表现相对较好，C/C++、JS/TS 较差，主要受内存管理、事件驱动/异步机制等影响。
- **Agentic 语义变异显著更难被杀死**：
  - 平均 RDR 从规则/传统方法的 71.04% 降至 39.81%；
  - 规则变异易被检测，模型分数集中，区分度低；语义变异能拉开模型差距。
- **变异体质量更接近真实缺陷**：
  - Agentic 方法 Realistic Rate 100%、Coupling Rate 70%、Compilability 93%；
  - 规则方法 Compilability 100%，但 Realistic Rate 仅 38%、Coupling Rate 39%。
- **Locate 模块至关重要**：
  - 去除后 F2P Trigger Rate 从 69% 降至 15%，说明范围约束和执行轨迹对生成有效变异体很关键。
- **失败原因集中在**：
  - 缺乏全局仓库理解；
  - 跨文件交互与长上下文不稳定；
  - 环境依赖、包版本、导入路径和构建系统理解不足；
  - 问题语义误解；
  - 语言特有机制处理不足。

## 7. 优点

- **问题定位准确**：抓住软件工程评测中“测试套件质量”这一关键瓶颈，而非仅关注代码生成或 issue 解决率。
- **基准设计有针对性**：用复杂语义变异体检验测试套件的判别力，比单纯 pass rate 或代码覆盖率更严格。
- **Agentic 变异框架完整**：Locate–Mutation–Judge–Self-Play 形成闭环，兼顾定位、语义真实性、可执行性和难度筛选。
- **仓库级与多语言覆盖**：基于真实 GitHub 仓库和完整执行环境，覆盖 10 种语言，较多数单语言、函数级 benchmark 更贴近真实场景。
- **指标体系较合理**：Pass@1、VRR、RDR 分别刻画格式可应用性、问题复现有效性和增量变异检测能力。
- **统计与偏差控制较扎实**：提供 bootstrap CI、Wilcoxon 检验、生成器家族鲁棒性分析及 Spearman 排名相关性。
- **失败分析有解释力**：结合跨语言模式和具体案例，揭示模型在副作用、内存安全、解析器状态等语义层面的缺陷。
- **对同家族偏差有主动回应**：通过替换非 Claude 生成 backbone 验证结论稳定性，增强可信度。

## 8. 不足与局限

- **Ground truth 依赖**：假设 golden solution 和 golden test suite 完全正确，但真实仓库仍可能存在 oracle problem，ground truth 瑕疵会引入评测偏差。
- **变异体真实性仍有限**：尽管 Realistic Rate 和 Coupling Rate 较高，模型生成的语义变异体是否真正代表真实世界缺陷仍有讨论空间；Self-Play 筛选也可能使变异体偏向模型常见弱点。
- **多语言评估不完整**：多语言子集只覆盖 test repair，且仅用 Mini-Swe-Agent 和 5 个模型，未评估多

未评估多语言环境下的 test generation，也缺少 Claude Code 等更复杂 Agent 框架的对比；此外，9 种语言的实例量与仓库分布并不均衡，部分语言样本较少，跨语言结论的统计稳健性仍有限。

- **缺少测试套件质量的非判别力维度评估**：论文主要关注 VRR、RDR 等“能否杀死变异体”的指标，但对生成测试的可读性、可维护性、冗余度、运行时间、flake 风险、断言粒度等工程属性缺少系统评估。实际落地中，高判别力但难维护或高波动的测试套件未必可接受。
- **算力与成本信息缺失**：未报告 Agent 交互轮数、token 消耗、API 成本、Self-Play 采样开销及多模型评测总时长，导致方法的经济性和可扩展性难以判断，也影响复现成本估算。
- **基准污染与时间漂移风险**：SWE-bench Verified 及多语言子集来自公开 GitHub 仓库，相关 issue、PR、测试和修复代码可能已进入模型预训练语料；虽然论文通过变异体降低了直接记忆答案的可能性，但无法完全排除仓库级记忆或测试模式记忆对结果的抬升。
- **任务与仓库覆盖仍有限**：评测聚焦于“给定仓库和 issue 后生成/修复测试”，未覆盖更广泛的测试工程任务，如性能测试、模糊测试、并发/竞态测试、安全测试、端到端 UI 测试等；仓库类型也以开源项目为主，缺少私有代码库、遗留系统和强领域约束场景。
- **指标解释存在边界**：RDR 采用微平均，使每个变异体等权，但不同实例的变异体数量、难度和可检测性差异较大；VRR 与 RDR 之间也可能出现“复现问题但判别力弱”或“杀死变异体但未稳定复现原 bug”的分离，论文虽报告两者，但对指标间权衡与联合判据的讨论仍可更充分。
- **模型与框架覆盖的对称性不足**：Claude Code 是面向 Claude 的专有 CLI Agent，其他模型在该框架下的工具可用性、提示适配和交互体验未必完全对等；Mini-Swe-Agent 虽统一，但仅通过 bash 交互，可能低估或高估某些模型在更丰富工具环境中的能力。
- **Self-Play 筛选可能引入选择偏差**：以“逃避多个模型生成测试”为标准保留变异体，有助于提高难度，但也可能使变异体分布偏向当前模型家族的共同盲区，而非真实缺陷分布；不同生成器 backbone 的鲁棒性实验缓解了这一点，但未完全消除。
- **工程复现细节不足**：论文未充分披露变异体生成提示、重试上限、Self-Play 采样数量与筛选阈值的敏感性分析，也未给出变异体人工抽查协议或标注者一致性，影响独立复现与偏差审计。
- **缺少端到端闭环验证**：论文评估的是测试套件对变异体的检测能力，但未进一步验证这些测试套件用于程序修复轨迹合成或强化学习反馈时，是否真正提升下游修复模型性能；因此其作为训练信号的实际收益仍需后续工作确认。

## 9. 总体评价与启示

- **总体定位**：SWE-Mutation 是一项面向“测试套件判别力”的基准与框架工作，核心贡献不在于提出新的测试生成模型，而在于构建了更严格、更接近真实语义缺陷的评测方式。它把评估重点从“测试能否通过/能否复现”推进到“测试能否识别细微错误实现”，对当前 LLM 软件工程评测具有较强针对性和补充价值。
- **方法启示**：Agentic 语义变异、执行轨迹引导的定位、Self-Play 难度筛选三者结合，说明高质量评测数据不必完全依赖人工标注，但需要严格的约束验证和难度校准；其中 Locate 模块的消融结果尤其表明，仓库级上下文和缺陷触发路径对生成有效变异体至关重要。
- **实证启示**：实验较一致地表明，LLM 生成测试的“格式合法性”与“语义判别力”之间存在明显鸿沟；test generation 仍显著难于 test repair；Agent 框架能改善基础可执行性和复现率，但未必同步提升深层缺陷检测能力；多语言场景下，语言特有机制会进一步放大模型缺陷。
- **适用边界**：该基准更适合评估仓库级、语义级测试生成与修复能力，不宜直接外推为对所有测试类型或所有软件工程任务的通用评价；其结论也应结合模型版本、Agent 框架、仓库分布和变异体生成器背景理解。
- **后续方向**：可补充人类专家对变异体真实性和测试质量的独立评估，报告成本与可复现性细节，扩展多语言 test generation 与更多测试类型，并验证这些测试套件作为修复训练信号或 RL 反馈时的下游收益；同时可探索变异体难度分层、跨生成器一致性筛选和污染检测机制，以进一步提升基准的稳健性与公信力。

（完）
