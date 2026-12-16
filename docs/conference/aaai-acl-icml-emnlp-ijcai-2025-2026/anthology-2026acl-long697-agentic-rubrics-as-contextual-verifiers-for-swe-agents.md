---
title: Agentic Rubrics as Contextual Verifiers for SWE Agents
title_zh: 作为情境化验证器的智能体评分细则：用于软件工程智能体
authors: "Mohit Raghavendra, Anisha Gunjal, Bing Liu, Yunzhong He"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.acl-long.697.pdf"
tags: ["query:quality-eng"]
score: 8.0
evidence: 面向软件工程智能体的基于评分细则的验证与打分框架
tldr: 软件工程智能体的验证通常依赖代码执行，环境配置开销大而难以扩展，启发式或分类器方法又缺乏代码库上下文且不易解释。本文提出智能体评分细则方法，由专家智能体与代码库交互生成扎根上下文的核查清单，再据此对候选补丁打分而无需运行测试。在SWE-Bench Verified的并行测试时扩展评估中取得良好效果。工作为智能体产出质量评估提供了可扩展、可解释的验证框架。
source: ACL-2026-Long
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 742, \"height\": 859, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 749, \"height\": 417, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 740, \"height\": 460, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 800, \"height\": 405, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 806, \"height\": 812, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 743, \"height\": 280, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 780, \"height\": 302, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 816, \"height\": 1193, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 789, \"height\": 491, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 1670, \"height\": 1348, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 799, \"height\": 521, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 790, \"height\": 492, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long697/fig-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 1646, \"height\": 683, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long697/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 749, \"height\": 417, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long697/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 616, \"height\": 254, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long697/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1650, \"height\": 289, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long697/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 712, \"height\": 358, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long697/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 836, \"height\": 249, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long697/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1653, \"height\": 1411, \"label\": \"Table\"}]"
motivation: 软件工程智能体的验证依赖代码执行，扩展成本高，而启发式或补丁分类器缺乏上下文依据且难以解释。
method: 让专家智能体与代码库交互生成情境化评分细则清单，再据此对候选补丁打分而无需执行测试。
result: 在SWE-Bench Verified的并行测试时扩展评估中提升了验证效果与可扩展性。
conclusion: 为智能体输出质量评估提供了无需执行测试的可解释验证方案。
---

## Abstract
Verification is critical for improving agents: it provides the reward signal for Reinforcement Learning and enables inference-time gains through Test-Time Scaling (TTS). Despite its importance, verification in software engineering (SWE) agent settings often relies on code execution, which can be difficult to scale due to environment setup overhead. Scalable alternatives such as patch classifiers and heuristic methods exist, but they are less grounded in codebase context and harder to interpret. To this end, we explore Agentic Rubrics: an expert agent interacts with the repository to create a context-grounded rubric checklist, and candidate patches are then scored against it without requiring test execution. On SWE-Bench Verified under parallel TTS evaluation, Agentic Rubrics achieve a score of 54.2% on Qwen3-Coder-30B-A3B and 40.6% on Qwen3-32B, with at least a +3.5 percentage-point gain over the strongest baseline in our comparison set. We further analyze rubric behavior, showing that rubric scores are consistent with ground-truth tests while also flagging issues that tests do not capture. Our ablations show that agentic context gathering is essential for producing codebase-specific, unambiguous criteria. Together, these results suggest that Agentic Rubrics provide an efficient, scalable, and granular verification signal for SWE agents.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：软件工程（SWE）智能体的训练与推理都依赖可靠验证。验证信号既可用于强化学习奖励，也可用于测试时扩展（TTS）中的候选筛选。
- **核心瓶颈**：现有 SWE 验证多依赖代码执行/单元测试，环境初始化与沙箱配置成本高，且测试信号可能稀疏、脆弱；执行无关的补丁分类器、启发式相似度等方法虽然轻量，但缺乏代码库上下文、可解释性差、易受表面线索影响。
- **整体含义**：论文提出 **Agentic Rubrics**，让专家智能体先与代码库交互，生成扎根仓库上下文的结构化评分细则（rubric checklist），再在不执行测试的情况下对候选补丁打分。其目标是提供一种**可扩展、可解释、细粒度、执行无关**的 SWE 补丁验证信号。

## 2. 方法论

- **核心思想**：将补丁正确性分解为多条显式、原子化、可独立判定的评分细则；评分细则由智能体通过仓库探索生成，而非仅根据问题描述凭空撰写。
- **流程**：
  1. **Rubric 生成阶段**：给定代码库与 GitHub issue/PR 描述，专家智能体使用文件导航、搜索、查看、轻量 shell 等工具探索仓库，生成 `rubrics.yaml`。
  2. **Rubric 复用**：每个任务实例只生成一次 rubric，并复用于该实例的全部 K 个候选补丁，摊薄生成成本。
  3. **候选打分阶段**：LLM judge 针对每条 rubric 给出二值分数 \(s_i \in \{0,1\}\)，再按权重聚合：
     \[
     S = \frac{\sum_i w_i s_i}{\sum_i w_i}
     \]
     其中 \(w_i \in \{1,2,3\}\) 分别表示 nice-to-have / important / must-have。
  4. **候选重排**：按 \(S\) 对 K 个候选补丁排序，选择最高分补丁作为最终提交。
- **Rubric 四个维度**：
  - **File Change（4–8 条）**：修改是否最小、局部、充分，是否避免无关文件改动。
  - **Spec Alignment（3–6 条）**：是否满足 issue 描述中的功能要求。
  - **Integrity（3–6 条）**：是否避免“作弊”和不卫生修改，如削弱测试、大规模重构、重命名、依赖扰动等。
  - **Runtime（3–6 条）**：从文本证据推断预期运行时行为，覆盖回归安全、确定性、错误面清晰度、资源边界等。
- **关键设计**：
  - Rubric 要求原子化、自包含、具体绑定到路径/符号/令牌，避免泛化表述和重复计分。
  - 评分只使用问题描述、rubric 产物和最终补丁，不使用完整 rollout 轨迹或工具调用记录，以减少 verifier hacking。
  - 若 rubric 文件解析失败或未正确生成，则该候选记为 0 分。

## 3. 实验设计

- **数据集/Benchmark**：SWE-Bench Verified，共 500 个问题；使用隐藏的 Fail-to-Pass 与 Pass-to-Pass 测试判定补丁是否解决。
- **候选生成**：
  - 使用 SWE-Agent scaffold 在沙箱中生成补丁。
  - 两个生成模型：Qwen3-32B（最多 30 轮）与 Qwen3-Coder-30B-A3B（最多 50 轮），温度 1.0。
  - 每个问题采样 \(K=16\) 个独立 rollout。
- **评估协议**：Best@K。对全部 K 个候选打分并选最高分；K<16 时重复 100 次采样以稳定估计。报告 Oracle Pass@K 与 Random@K 作为上下界参考。
- **对比方法**：
  - **非智能体验证器**：Self-Consistency（基于 diff 相似度）、Patch Classifier（LLM 判断补丁正确性并给连续分）。
  - **智能体验证器**：Agentic Tests（生成 `test_issue.py` 并执行）、Agentic Patch Similarity（生成上下文代理参考补丁并按相似度打分）、Agentic Rubrics（本文方法）。
- **实现配置**：
  - 验证产物生成：Claude Sonnet-4.5，30 轮预算。
  - LLM judge：GPT-5 low reasoning。
  - 所有方法在 SWE-Bench Verified 沙箱中运行，仓库重置到 PR 前快照；不能访问隐藏测试、参考补丁或 git 历史。
- **分析实验**：
  - Rubric 分数与 GT 测试通过/失败的对齐分析，包括 ROC-AUC/PR-AUC、分维度分布、对人工 GT 补丁的评分。
  - 100 个实例的 rubric 效用人工分类式分析（由 GPT-5 medium 标注高/低效用及子类别）。
  - 消融：rubric 生成模型选择、仓库上下文 grounding、judge 模型能力、SFT 蒸馏、flakiness、成本、与 Agentic Tests 的混合验证器。

## 4. 资源与算力

- **明确提到的训练算力**：SFT 蒸馏 Qwen3-32B 时使用 **4 个节点、每节点 8 张 H100 GPU**（共 32 张 H100），AdamW，2 epochs，学习率 \(1.0\times10^{-5}\)，cosine 调度，batch size 32。
- **训练数据规模**：
  - Rubric generator SFT：2,000 条由 Sonnet-4.5 生成的 rubric 生成轨迹。
  - Patch classifier SFT：从 R2E-Gym 采样 2,000 个 prompt，收集 4,696 个带测试标签的样本，专家与 on-policy rollout 大致平衡。
- **推理/评估资源**：主要依赖 Claude Sonnet-4.5、GPT-5 API 以及 Modal 沙箱容器；文中给出 API 成本分析，但**未明确报告主实验的总 GPU 时长、总推理 token 数或完整算力预算**。
- **成本示例**：Best@16 每实例平均总成本约为 Patch Similarity \$0.736、Agentic Tests \$0.515、Agentic Rubrics \$0.293；Rubric 方法的产物生成与打分调用数也更少。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 主 TTS 实验：2 个生成模型 × 多种验证器（Oracle、Random、Self-Consistency、Patch Classifier、Agentic Tests、Agentic Patch Similarity、Agentic Rubrics），并报告 K 从 1 到 16 的 scaling 曲线。
  - 对齐分析：整体分数分布、四轴分布、GT 补丁评分、ROC-AUC/PR-AUC。
  - 效用分析：100 个 SWE-Bench Verified 实例，区分高/低对齐情形与高/低效用子类。
  - 消融：7 个左右 rubric 生成模型、4 档 judge 能力、非 agentic rubric、SFT 蒸馏、flakiness、成本、混合验证器。
- **充分性**：
  - 覆盖了主结果、scaling 曲线、对齐性、效用审计、模型/ judge/上下文消融、蒸馏可行性与成本，实验矩阵较完整。
  - 使用固定生成器、隐藏 GT 测试、统一 judge 与统一评分输入，减少轨迹泄漏，整体比较较公平。
- **需注意的公平性/客观性限制**：
  - 主要在单一 benchmark 上评估，未覆盖更多真实仓库或长尾任务。
  - Agentic Patch Similarity 因 30 轮限制过严而放宽到 50 步，其他方法为 30 轮，存在预算不完全对称。
  - 效用分析使用 GPT-5 medium 作为标注者，而非人类专家；可能存在 LLM 标注偏差。
  - 只评估并行 TTS 选择，未验证 RL 训练中的奖励信号效果。

## 6. 主要结论与发现

- **主结果**：在 Best@16 下，Agentic Rubrics 在两个生成器上均为最强验证器：
  - Qwen3-32B：40.6%，比最强非 agentic 基线 Patch Classifier 的 37.1% 高 3.5 个百分点，比最强 agentic 基线 Agentic Patch Similarity 的 35.0% 高 4.6 个百分点。
  - Qwen3-Coder-30B-A3B：54.2%，比最强非 agentic 基线 50.2% 高 4.0 个百分点，比最强 agentic 基线 49.6% 高 4.6 个百分点。
  - 随 K 增大，rubric 评分保持优势，说明收益不局限于单一工作点。
- **与 GT 测试对齐**：Rubric 分数能区分 GT 通过/失败补丁，ROC-AUC 0.886、PR-AUC 0.722；通过补丁多集中在 0.

- 与 GT 测试对齐（续）：通过补丁多集中在 0.8 以上的高分段，失败补丁分布更分散且明显偏低；分维度看，Spec Alignment 与 Integrity 对区分正确补丁贡献较大，File Change 与 Runtime 提供补充约束。对人工编写的 GT 补丁评分整体较高，说明 rubric 并非仅对模型生成补丁“过拟合”。
- **效用审计**：在 100 个实例中，大部分 rubric 被标注为高效用；高效用子类主要包括定位到具体文件/符号的检查、覆盖边界条件与错误路径、识别削弱测试或无关改动等。低效用情形多与 rubric 过于泛化、与 issue 描述重复、或 judge 难以从补丁静态证据判定运行时行为有关。
- **消融结论**：
  - **生成模型**：更强的 rubric 生成模型带来更高 Best@K，但中等能力模型配合仓库 grounding 仍可取得有竞争力的结果，说明方法不完全依赖超大模型。
  - **仓库上下文 grounding**：去掉仓库探索、仅凭 issue 生成 rubric 会显著降低验证效果，验证了“agentic 探索”是核心增益来源。
  - **Judge 能力**：judge 模型能力从低到高时分数单调改善，但即使较弱 judge 也能从结构化 rubric 中获益；rubric 的原子化设计降低了对 judge 推理能力的依赖。
  - **SFT 蒸馏**：将 Sonnet-4.5 的 rubric 生成能力蒸馏到 Qwen3-32B 后，开源模型可接近闭源生成器的验证表现，说明该能力可迁移、可低成本复用。
  - **Flakiness**：rubric 评分在重复运行中较稳定，二值化条目与加权聚合降低了单次 judge 噪声的影响。
  - **成本**：Best@16 下 Agentic Rubrics 的每实例总成本低于 Agentic Tests 与 Agentic Patch Similarity，主要因为 rubric 每实例只生成一次并可复用于全部候选。
  - **混合验证器**：将 rubric 与 Agentic Tests 结合可进一步提升选择效果，说明执行无关信号与执行信号具有互补性；在测试执行昂贵或不稳定时，rubric 可作为独立或前置验证器。
- **总体判断**：论文表明，结构化、仓库扎根的评分细则是一种有效的执行无关 SWE 验证信号，在 Best@K 选择、可解释性、成本与可迁移性上均具优势；但其证据仍主要来自 SWE-Bench Verified 的并行候选选择场景，尚未证明其在 RL 奖励、在线训练或更广泛真实仓库中的稳健性。

## 7. 局限与潜在问题

- **基准覆盖有限**：仅在 SWE-Bench Verified 上评估，任务类型、仓库规模与语言分布相对集中，泛化到其他 benchmark 或真实工业仓库仍需验证。
- **依赖 LLM judge**：最终打分仍由 LLM judge 完成，可能受提示设计、模型版本与评分偏差影响；虽然 rubric 原子化降低了主观性，但 Runtime 等维度只能从静态文本推断，存在误判空间。
- **Rubric 质量上限**：若生成阶段遗漏关键需求或产生泛化条目，后续打分难以补救；解析失败直接记 0 分的策略也可能在工程上引入噪声。
- **实验对称性细节**：Agentic Patch Similarity 的轮数预算被放宽，与其他方法不完全一致；效用分析由 LLM 标注而非人类专家，存在标注偏差风险。
- **未验证训练闭环**：论文聚焦测试时扩展中的候选选择，未直接验证 rubric 作为 RL 奖励或训练信号时的效果与稳定性。
- **成本仍不可忽略**：虽然低于部分 agentic 基线，但每实例仍需 rubric 生成与多次 judge 调用，大规模部署时 API 成本与延迟需进一步优化。

## 8. 启发与可借鉴点

- **“先探索、后评分”的验证范式**：让验证器先与仓库交互再生成判定标准，比直接让 LLM 判断补丁更可解释、更接地气，可迁移到代码审查、缺陷修复验证、补丁筛选等任务。
- **原子化 rubric + 加权聚合**：将复杂正确性拆成可独立判定的二值条目，并按 must-have/important/nice-to-have 加权，是一种兼顾细粒度与鲁棒性的评分设计。
- **一次生成、多次复用**：每个任务实例只生成一次 rubric 并复用于 K 个候选，显著摊薄成本，适合 TTS 与大规模候选筛选场景。
- **执行无关与执行信号的互补**：rubric 可作为测试执行的前置过滤或混合验证组件，在沙箱成本高、测试不稳定或测试稀疏时提供额外信号。
- **可蒸馏的验证能力**：将强模型的 rubric 生成轨迹蒸馏到开源模型，为低成本、可私有化部署的 SWE 验证器提供了可行路径。

（完）
