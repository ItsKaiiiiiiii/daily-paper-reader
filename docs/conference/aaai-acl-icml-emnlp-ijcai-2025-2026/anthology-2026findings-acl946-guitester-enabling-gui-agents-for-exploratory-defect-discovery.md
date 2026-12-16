---
title: "GUITester: Enabling GUI Agents for Exploratory Defect Discovery"
title_zh: GUITester：赋能GUI智能体进行探索式缺陷发现
authors: "Yifei Gao, Jiang Wu, Xiaoyi Chen, Yifan Yang, Zhe Cui, Tianyi Ma, Jiaming Zhang, Jitao Sang (桑基韬)"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.946.pdf"
tags: ["query:quality-eng"]
score: 6.0
evidence: 以智能体驱动的探索式GUI测试实现缺陷发现与软件质量保障
tldr: 探索式GUI测试对软件质量至关重要，但人工成本高，且多模态大模型智能体倾向完成任务而非报告异常、并把系统缺陷误判为自身错误。论文提出GUITestBench交互式缺陷发现基准，并设计GUITester多智能体框架，将导航与验证解耦，通过嵌入测试意图的规划执行模块主动探测缺陷。实验表明其缺陷发现能力优于基线，为自动化测试质量保障提供了可复用方法。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1636, \"height\": 613, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1625, \"height\": 438, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 779, \"height\": 435, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1626, \"height\": 877, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1593, \"height\": 519, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1497, \"height\": 715, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 1633, \"height\": 660, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 1632, \"height\": 659, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1629, \"height\": 592, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 1635, \"height\": 593, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 1586, \"height\": 566, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 1629, \"height\": 536, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 1599, \"height\": 596, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-014.webp\", \"caption\": \"\", \"page\": 0, \"index\": 14, \"width\": 1601, \"height\": 596, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-015.webp\", \"caption\": \"\", \"page\": 0, \"index\": 15, \"width\": 1588, \"height\": 593, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-016.webp\", \"caption\": \"\", \"page\": 0, \"index\": 16, \"width\": 1591, \"height\": 598, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-017.webp\", \"caption\": \"\", \"page\": 0, \"index\": 17, \"width\": 1587, \"height\": 596, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl946/fig-018.webp\", \"caption\": \"\", \"page\": 0, \"index\": 18, \"width\": 1589, \"height\": 601, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl946/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1650, \"height\": 864, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl946/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1354, \"height\": 558, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl946/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1603, \"height\": 1124, \"label\": \"Table\"}]"
motivation: 探索式GUI测试成本高，且智能体存在目标导向遮蔽与执行偏差归因，难以自主发现缺陷。
method: 构建GUITestBench基准，并提出将导航与验证解耦、通过嵌入测试意图主动探测缺陷的多智能体框架GUITester。
result: 在143个任务、26类缺陷的基准上，GUITester的缺陷发现效果优于对比基线。
conclusion: 该工作把智能体引入探索式测试，为软件质量保障提供了自动化缺陷发现方案。
---

## Abstract
Exploratory GUI testing is essential for software quality but suffers from high manual costs. While Multi-modal Large Language Model (MLLM) agents excel in navigation, they fail to autonomously discover defects due to two core challenges: Goal-Oriented Masking, where agents prioritize task completion over reporting anomalies, and Execution-Bias Attribution, where system defects are misidentified as agent errors. To address these, we first introduce GUITestBench, the first interactive benchmark for this task, featuring 143 tasks across 26 defects. We then propose GUITester, a multi-agent framework that decouples navigation from verification via two modules: (i) a Planning-Execution Module (PEM) that proactively probes for defects via embedded testing intents, and (ii) a Hierarchical Reflection Module (HRM) that resolves attribution ambiguity through interaction history analysis. GUITester achieves an F1-score of 48.90% (Pass@3) on GUITestBench, outperforming state-of-the-art baselines (33.35%). Our work demonstrates the feasibility of autonomous exploratory testing and provides a robust foundation for future GUI quality assurance.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：探索式 GUI 测试（exploratory GUI testing）是保障软件质量的重要手段，但高度依赖人工经验，难以在快速迭代中大规模持续执行。
- **核心问题**：多模态大语言模型（MLLM）驱动的 GUI 智能体在“导航完成任务”上表现较强，却难以自主发现缺陷。论文将其归因于两个挑战：
  - **Goal-Oriented Masking（目标导向遮蔽）**：智能体以完成任务为优先，遇到异常时倾向于绕路或继续前进，而不是报告缺陷。
  - **Execution-Bias Attribution（执行偏差归因）**：缺乏显式测试 oracle 时，智能体倾向把系统缺陷误判为自己的操作错误（如点击偏移），导致真实缺陷被忽略。
- **整体含义**：论文试图把 GUI 智能体从“任务导航器”推进为“探索式测试员”，通过基准构建与多智能体框架，将导航、异常捕获、缺陷归因解耦，为自动化 GUI 质量保障提供可行路径。

## 2. 方法论

### 2.1 总体思想

- 提出 **GUITestBench**：首个面向探索式 GUI 缺陷发现的交互式基准。
- 提出 **GUITester**：多智能体框架，核心是**将导航与验证解耦**：
  - **Planning-Execution Module（PEM）**：主动探测缺陷，而不是被动等待遇到缺陷。
  - **Hierarchical Reflection Module（HRM）**：通过交互历史分析解决“系统缺陷 vs 智能体错误”的归因歧义。

### 2.2 GUITestBench 构建

- 从 GitHub 公开 issue 收集真实 GUI 缺陷，覆盖 12 个 Android 应用、5 个领域、26 个缺陷，扩展为 143 个导航任务。
- 缺陷分为：
  - **UI 功能缺陷**：组件实现错误，如点击无响应、错误导航。
  - **UX 缺陷**：交互逻辑或任务流设计问题，通常不能归因于单一组件。
- 故障模式包括：
  - **ONR**：Operation No Response，操作无响应；
  - **UTR**：Unexpected Task Result，任务结果异常；
  - **NLE**：Navigation Logic Error，导航逻辑错误。
- 任务合成采用两种引导级别：
  - **Defect-Oriented Task**：显式引导至缺陷触发路径，隔离评估“识别与报告”能力。
  - **Exploration-Oriented Task**：只给高层意图，完成任务必须经过缺陷位置，评估端到端探索发现能力。
- 评估方式：
  - 单动作缺陷：规则匹配“状态匹配 + 动作匹配”；
  - 多动作缺陷：LLM Judge 根据缺陷描述、参考截图、执行轨迹和最终截图判断是否复现。
- 指标：Recall、Precision、F1；每个任务对应一个缺陷，报告缺陷后计算精确率。

### 2.3 GUITester 流程

- **Planner Agent**：将导航目标 \(g\) 分解为子任务序列 \(\{s_1,\dots,s_n\}\)，其中既有导航子任务，也有嵌入的测试意图。
  - 测试意图模式包括：**Alternative Paths**（替代路径）、**Boundary Conditions**（边界条件）、**State Validation**（状态验证）。
- **Executor Agent**：根据当前子任务、观察 \(o_t\) 和动作历史生成 GUI 动作。
- **Monitor Agent**：在每步动作后观察环境响应，输出 \(c_t \in \{\text{DONE}, \text{FAIL}, \text{CONTINUE}\}\)。
  - 只捕获异常，不做归因；若异常则终止当前子任务并发出 FAIL，防止智能体绕开缺陷。
- **Reflector Agent**：接收 FAIL 后，基于执行轨迹 \(\tau\)、当前观察和子任务，判断异常是 **Agent Error** 还是 **GUI Defect**。
  - 通过将动作点可视化到截图上进行**视觉归因**，区分点击无效与真实无响应。
  - 对 Agent Error 生成纠正建议；对失败测试意图则避免影响后续规划，使探索继续。
- **算法流程**：Planner 规划 → Executor 执行 → Monitor 监控 → 若 FAIL 则 Reflector 归因 → 自纠正或重规划 → 继续执行；所有子任务完成或达到最大重试后终止。

## 3. 实验设计

- **数据集 / 场景**：GUITestBench，143 个任务、26 个真实缺陷、12 个 Android 应用、5 个领域；包含 Defect-Oriented 与 Exploration-Oriented 两类任务，以及单动作/多动作缺陷。
- **Benchmark 评估**：
  - 单动作缺陷用规则评估；
  - 多动作缺陷用 LLM Judge 评估；
  - 指标为 Recall、Precision、F1，报告 Pass@1 与 Pass@3。
- **对比基线**：
  - MAI-UI-8B；
  - GUI-Owl-7B / 32B；
  - UI-TARS-7B / 72B / 1.5-7B；
  - Mobile-Agent-V3（基于 GUI-Owl-32B 的多智能体导航流程）。
- **GUITester 配置**：
  - Planner 与 Reflector：Qwen3-VL-Plus；
  - Monitor：GPT-4o；
  - Executor 分别使用 UI-TARS-72B、UI-TARS-1.5-7B、GUI-Owl-32B；
  - Judge：Claude-4-Sonnet。
- **实验设置**：所有模型在 143 个任务上独立运行 3 次；Android 模拟器分辨率 1080×2400。
- **案例研究**：在 ESPN、Fox News、Booking.com、Harbor Freight、Pinterest 等公开历史版本应用上验证缺陷发现与归因；另分析 Zillow、ESPN 的误报案例。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、数量、训练时长或推理成本。
- GUITester 本身是多智能体推理框架，文中未描述模型训练过程；实验依赖现成开源 GUI 模型及闭源/API 模型（Qwen3-VL-Plus、GPT-4o、Claude-4-Sonnet 等）。
- 仅说明在 Android 模拟器、1080×2400 分辨率下运行，未给出硬件配置、并行规模、时延或 token 消耗。

## 5. 实验数量与充分性

- **实验规模**：
  - 主表覆盖 7 个基线模型/框架 + 3 个 GUITester Executor 配置，在 Pass@1 与 Pass@3 下按 5 类缺陷（UI-ONR、UI-UTR、UI-NLE、UX-UTR、UX-NLE）报告 Recall/F1。
  - 表 2 按 Defect-Oriented / Exploration-Oriented、Single-Action / Multi-Action 四个维度比较。
  - 每个模型运行 3 次，报告 Pass@1 均值与 Pass@3。
  - 另有多个真实应用案例和失败/误报案例分析。
- **充分性评价**：
  - 覆盖了多种缺陷类型、任务类型和缺陷复杂度，具备一定系统性；
  - 但**缺少严格的组件消融实验**（如单独去掉 PEM 或 HRM、替换测试意图模式等），难以精确分离各模块贡献；
  - GUITester 使用了更强的多模型组合，而基线多为单模型加 prompt 包装，存在**模型能力与系统复杂度不对等**的公平性隐忧；
  - 基准规模较小（26 个缺陷、143 个任务），部分 UX 缺陷样本很少，统计显著性未报告；
  - LLM Judge 评估可能引入偏差，未报告与人工标注的一致性；
  - 未进行跨平台（iOS/Web）或更大规模应用验证。

## 6. 主要结论与发现

- 现有 GUI 智能体在探索式缺陷发现上表现很差：Pass@1 下最佳基线 UI-TARS-1.5-7B 的 F1 仅 22.95%，Recall 低于 20%；Pass@3 下最佳基线 F1 为 33.35%。
- UX 缺陷尤其困难，多数基线在 UX-UTR / UX-NLE 上接近 0；原因是智能体缺乏对交互序列的回顾性逻辑分析，且训练目标偏向动作预测而非状态验证。
- GUITester 显著提升缺陷发现：
  - Pass@3 下最佳配置（UI-TARS-1.5-7B Executor）F1 达 **48.90%**，优于最佳基线 **33.35%**；
  - Pass@1 下最佳 GUITester 配置 F1 为 **32.18%**，高于最佳基线 **22.95%**；
  - 使用 UI-TARS-72B 时，Pass@3 F1 从 19.55% 提升到 43.70%。
- 在 Exploration-Oriented 任务上，GUITester 性能相对稳定，说明嵌入测试意图能主动增加缺陷暴露；单动作缺陷提升明显，多动作缺陷提升较小。
- 案例表明 GUITester 能区分“智能体操作错误”和“真实 GUI 缺陷”，例如在 ESPN 中正确识别“Learn More”按钮无响应，同时将点击弹窗

点击弹窗、关闭弹窗等操作偏差归因为 **Agent Error**，从而避免把智能体误操作当作真实缺陷；在 Fox News、Booking.com、Harbor Freight、Pinterest 等应用的历史版本中，GUITester 也能复现并报告真实缺陷。误报案例（Zillow、ESPN）则表明，当缺陷描述与界面状态存在歧义、或 LLM Judge 对“复现”判定过宽时，系统仍可能产生假阳性。

## 7. 局限性与改进方向

- **基准规模与覆盖范围有限**：仅覆盖 12 个 Android 应用、26 个缺陷、143 个任务，UX 类缺陷样本尤其少；跨平台（iOS、Web、桌面端）、多语言与更大规模应用上的泛化能力尚未验证。
- **评估自动化带来的偏差风险**：多动作缺陷依赖 LLM Judge，论文未报告与人工标注的一致性；误报案例说明判定标准可能偏宽，未来需引入人工复核、双盲标注或更细粒度的可复现性证据。
- **系统复杂度与推理成本较高**：GUITester 组合了 Planner、Executor、Monitor、Reflector 多个模型，使用闭源 API 与多种开源 GUI 模型；论文未报告 token 消耗、时延、并行规模和硬件成本，实际部署的经济性仍不明确。
- **模块贡献缺少严格消融**：虽然整体提升显著，但未系统拆分 PEM、HRM、测试意图模式、视觉归因等组件的独立贡献；与基线之间存在模型能力与系统复杂度的不对等，公平性需进一步控制。
- **测试意图与探索策略仍有局限**：Planner 生成的测试意图主要围绕替代路径、边界条件和状态验证，可能遗漏非预期缺陷；Monitor 只捕获异常并终止子任务，对“无异常但行为可疑”的缺陷敏感度有限。
- **误报与重复报告处理不足**：案例中已出现假阳性，但论文未给出重复缺陷合并、置信度校准或人工回退机制；在长探索轨迹中，如何保持报告精度仍是实用化关键。
- **统计显著性与可复现性**：每个任务运行 3 次并报告 Pass@1/Pass@3，但未给出置信区间或显著性检验；基准构建、任务合成与 Judge 提示词的细节仍需更完整公开。

## 8. 总体评价与启示

- **核心贡献**：论文将 GUI 智能体的目标从“完成任务”转向“发现缺陷”，通过 GUITestBench 提供首个探索式 GUI 缺陷发现基准，并通过 GUITester 将导航、异常捕获与缺陷归因解耦，针对 Goal-Oriented Masking 与 Execution-Bias Attribution 给出了可操作的系统设计。
- **方法启示**：Monitor 只负责“捕获异常”而不做归因、Reflector 再基于轨迹与视觉证据区分 Agent Error 与 GUI Defect，这一分工有效缓解了智能体“绕路”和“自证错误”的问题；将测试意图嵌入子任务，也使探索从被动遇到缺陷转为主动探测缺陷。
- **实验结论**：GUITester 在 Pass@3 下将最佳 F1 从 33.35% 提升至 48.90%，在 Pass@1 下从 22.95% 提升至 32.18%，说明框架对现有 GUI 智能体具有稳定增益；但绝对 F1 仍低于 50%，UX 缺陷与多动作缺陷仍是难点，距离大规模无人化测试尚有差距。
- **实践意义**：该工作为“MLLM 智能体 + 探索式测试”提供了基准、指标与框架范式，未来可与程序分析、测试 oracle、缺陷去重和人工复核结合，在成本可控的前提下提升自动化 GUI 质量保障的精度与可信度。

（完）
