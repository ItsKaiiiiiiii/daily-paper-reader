---
title: "TestExplora: Benchmarking LLMs for Proactive Bug Discovery via Repository-Level Test Generation"
title_zh: TestExplora：通过仓库级测试生成评测LLM的主动缺陷发现能力
authors: "Steven Liu, Jane Luo, Xin Zhang, Aofan Liu, Hao Liu, Jie Wu, Ziyang Huang, Yangyu Huang, Yu Kang, Scarlett Li"
date: 2026-04-30
pdf: "https://openreview.net/pdf/295beb61dd3e489b3eba675b27f0bbc331d02591.pdf"
tags: ["query:quality-eng"]
score: 6.0
evidence: 面向主动缺陷发现的基准，评估测试质量与软件保障能力
tldr: 现有对LLM自动化软件开发的评测只覆盖回归预防与失败复现，系统性地忽略了主动缺陷发现这一目标，且常把既有代码当作正确基准或依赖事后问题报告。本文提出TestExplora基准，在完整的真实仓库环境中评测LLM作为主动测试者的能力，要求其生成能在缺陷显现前暴露问题的仓库级测试。该基准刻画了模型在主动测试与缺陷发现上的表现差距。它为软件质量保障中的测试质量评估与智能体化测试实践提供了系统化评测基础。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有LLM软件工程评测只关注回归预防与失败复现，忽略主动缺陷发现，且依赖既有代码或事后报告。
method: 提出TestExplora基准，在完整真实仓库环境中评测LLM作为主动测试者生成仓库级测试以提前暴露缺陷的能力。
result: 基准刻画了模型在主动测试与缺陷发现上的表现差距，暴露了当前评测体系的盲区。
conclusion: 为软件保障中的测试质量评估与智能体化测试提供了系统化评测基础。
---

## Abstract
Given that Large Language Models (LLMs) are increasingly applied to automate software development, comprehensive software assurance spans three distinct goals: regression prevention, reactive reproduction, and proactive discovery. Current evaluations systematically overlook the third goal. Specifically, they either constrain models to a compliance trap by treating existing code as the ground truth for regression prevention, or rely on post-failure artifacts (e.g., issue reports) for reactive bug reproduction, failing to expose defects before they manifest as failures. To bridge this gap, we present TestExplora, a benchmark designed to evaluate LLMs as proactive testers within full-scale, realistic repository environments. Comprising 2,389 tasks across 482 repositories, TestExplora conceals all defect-related information, forcing models to uncover bugs by identifying discrepancies between implementation and documentation-derived intent—utilizing documentation as the reference oracle. Furthermore, to ensure sustainable evaluation and mitigate risks of data leakage in static datasets, we propose a continuous, time-aware data collection framework. Our evaluation reveals a significant capability gap: state-of-the-art models achieve a maximum Fail-to-Pass ($F2P$) rate of only 16.06%. Further analysis indicates that navigating complex cross-module interactions and leveraging agentic exploration are critical to advancing LLMs toward autonomous software quality assurance. Consistent with this, SWEAgent instantiated with GPT-5-mini achieves an $F2P$ of 17.27% and an $F2P@5$ of 29.7%, highlighting the effectiveness and promise of agentic exploration in proactive bug discovery tasks.

---

## 论文详细总结（自动生成）

# TestExplora 论文结构化总结

> ⚠️ **说明**：本次抓取到的 PDF 正文被 OpenReview 的反爬验证页（CAPTCHA）拦截，可获取的信息仅限于**摘要（Abstract）与元数据**（标题、作者、标签、TLDR、motivation/method/result/conclusion 字段）。因此，下文对方法论细节、实验表格、消融实验、算力等的描述以摘要披露的内容为限，凡原文未提供的信息，均已明确标注为“未披露/无法确认”。

---

## 1. 核心问题与整体含义（研究动机与背景）

- **总体背景**：LLM 正被越来越多地用于自动化软件开发，而完整的软件质量保障（software assurance）应覆盖三类不同目标：
  1. **回归预防（regression prevention）**；
  2. **被动复现（reactive reproduction）**；
  3. **主动缺陷发现（proactive discovery）**。
- **核心问题（评测盲区）**：现有 LLM 软件工程评测**系统性忽略了第三个目标**，具体表现为以下两类问题：
  - **合规陷阱（compliance trap）**：把仓库中既有代码当作“正确答案”（ground truth）来做回归测试评测，等于默认现有实现没有缺陷，模型只需贴合既有行为即可得分；
  - **事后依赖（post-failure artifacts）**：依赖 issue 报告等失败之后的产物做缺陷复现，天然无法衡量模型在缺陷暴露之前主动发现问题的能力。
- **研究含义**：需要一种评测范式，把 LLM 视作**主动测试者（proactive tester）**，在**完整、真实的仓库环境**中自主生成仓库级测试，并能在缺陷转化为线上失败之前将其暴露。该基准旨在为“测试质量评估”和“智能体化测试（agentic testing）”建立系统化的评测基础。

---

## 2. 方法论

### 2.1 核心思想
- **以文档作为参考标准（documentation as reference oracle）**：TestExplora 隐藏所有与缺陷相关的信息（如已知 bug 列表、修复提交、issue 等），只提供**仓库源码与文档**，迫使模型通过对比“实现行为”与“由文档推导出的预期意图”之间的**差异**来发现缺陷。
- **仓库级测试生成**：任务不是生成函数级单元测试，而是要求模型在真实、大规模仓库上下文中生成**可执行的仓库级测试**；这些测试在原始（含缺陷）代码上应当失败，而在修复后应当通过，即 **Fail-to-Pass（F2P）** 语义。

### 2.2 关键技术细节（基于摘要可确认的部分）
- **缺陷信息隐藏机制**：数据集构建时剥离全部与缺陷相关的线索，避免模型通过“读补丁/读 issue”作弊，从机制上保证任务的“主动性”。
- **以文档为参考标准（oracle）的判定方式**：判定信号来自文档所隐含的意图，而不是来自既有代码行为，从而绕开“把既有代码当作标准答案”的合规陷阱。
- **可持续、时间感知的数据收集框架（continuous, time-aware data collection framework）**：
  - 面向**持续更新**的评测，而不是静态一次性数据集；
  - **时间感知**设计用于缓解静态基准上的**数据泄漏（data leakage）与训练集污染**风险（模型可能在预训练中见过未来仓库状态或修复提交）。
- **评价指标**：
  - **F2P（Fail-to-Pass）率**：生成的测试在缺陷代码上失败、在修复后通过的比例；
  - **F2P@5**：每个任务允许多次尝试（5 次采样）时的通过率，用于衡量 agentic 搜索/探索带来的增益。
- **算法/公式**：论文正文中的具体公式、提示模板、测试执行与筛选流程（如编译通过率过滤、去 flaky 机制等）**在摘要中未披露，无法确认**。

---

## 3. 实验设计

- **基准规模与场景**：
  - **2,389 个任务**，覆盖 **482 个真实仓库**；
  - 任务环境为**完整规模、真实（full-scale, realistic）的仓库环境**，而不是裁剪后的玩具式代码片段。
- **任务设定**：模型在缺陷信息完全隐藏的条件下，基于源码和文档生成仓库级测试，目标是“在缺陷显现前将其暴露”；评测使用 F2P 与 F2P@5。
- **对比方法（摘要可确认的部分）**：
  - **state-of-the-art 模型**（作为直接生成/被动式基线）：最高 F2P 仅 **16.06%**；
  - **SWEAgent + GPT-5-mini**（智能体化探索）：F2P **17.27%**，F2P@5 **29.7%**。
  - 具体的基线清单（涉及哪些模型系列、是否包含开源/闭源模型、是否包含不同提示策略或工具配置）**未在可见文本中列出**。
- **分析性实验**：摘要提到进一步分析指出，**跨模块交互（cross-module interactions）**的导航能力和**智能体探索（agentic exploration）**是提升主动缺陷发现能力的关键，表明论文包含针对任务难度来源和 agent 策略的分解分析（消融分析）。

---

## 4. 资源与算力

- **未披露**：可见文本（摘要与元数据）中**没有提及** GPU 型号、数量、训练或推理时长、采样预算（如每任务尝试次数、token 预算）等算力信息。
- 需要注意的是，该基准主要涉及**推理时评测**（生成测试并执行），模型训练成本可能不是论文重点；但具体推理算力开销、测试执行所需的环境/容器规模等信息仍需查阅正文确认。

---

## 5. 实验数量与充分性

- **可确认的实验规模**：
  - 主评测覆盖 **2,389 个任务 / 482 个仓库**，任务量和仓库多样性在同类基准中属于较大规模；
  - 至少包含 **直接生成基线**与 **agentic 基线（SWEAgent）**的对比，以及针对“跨模块交互”和“agentic 探索”的分析性实验。
- **充分性评估（基于可得信息的谨慎判断）**：
  - ✅ **优点**：任务量较大、仓库数量多、跨仓库泛化考察面广；引入 F2P@5 以考察多次采样下的能力上限，比单一 pass@1 更全面；采用时间感知采集框架，有助于降低污染导致的虚高。
  - ⚠️ **不确定性**：无法确认是否做了**系统消融**（如隐藏文档 vs 提供文档、是否提供 issue、是否提供测试文件、不同上下文长度、不同检索或探索策略），也无法确认**基线数量**与**统计显著性检验**；这些需正文核实。
  - ⚠️ **公平性**：以文档为参考标准（oracle）虽能规避“既有代码即真理”，但会引入文档质量差异带来的噪声；不同仓库文档完备度不同，可能导致任务难度分布不均，是否做归一化或分层统计未在摘要中说明。

---

## 6. 主要结论与发现

1. **能力缺口显著**：当前最强模型在主动缺陷发现上 F2P 最高仅 **16.06%**，说明“主动测试”仍是一个远未解决的能力维度，现有评测体系掩盖了这一短板。
2. **智能体化探索有效**：SWEAgent + GPT-5-mini 达到 **F2P 17.27%**、**F2P@5 29.7%**，表明通过多步探索、工具调用与迭代验证可以显著提升缺陷发现率；但 5 次尝试后仍不足 30%，说明提升空间仍大。
3. **关键能力瓶颈**：在真实仓库中处理**跨模块交互**以及进行**主动探索式导航**，是推进 LLM 走向自主软件质量保障的核心挑战。
4. **方法论贡献**：提出以文档为参考标准（oracle）、以缺陷信息隐藏和 F2P 语义为机制的评测范式，并配套**持续、时间感知**的数据采集框架，为长期、抗污染的可复现评测提供路径。

---

## 7. 优点（方法/实验亮点）

- **填补明确的评测空白**：首次（或系统性地）将“主动缺陷发现”从回归预防与失败复现中区分出来，定义清晰、动机扎实。
- **反作弊的任务设计**：隐藏全部缺陷相关信息、使用文档而非既有代码作为参考标准，从机制上规避了“合规陷阱”与“读补丁作弊”，使评测更贴近真实测试者的信息条件。
- **真实仓库级规模**：482 个仓库、2,389 个任务，强调 full-scale、realistic 环境，考察跨模块、跨文件的真实工程复杂度，而非合成小样例。
- **指标设计有区分度**：同时报告 F2P 与 F2P@5，可区分“单次生成能力”与“探索与验证带来的增益”，对 agentic 方法更友好。
- **可持续与抗污染**：时间感知的持续数据采集框架，直面静态基准的泄漏与饱和问题，有利于长期基准维护。
- **结论有实践指导意义**：明确指出 agentic exploration 与跨模块推理是提升方向，为后续方法研究提供可操作的方向。

---

## 8. 不足与局限

- **文档质量依赖**：以文档为参考标准（oracle）的前提是文档正确且充分；现实中大量仓库文档缺失或过时，可能造成**参考标准噪声**（把“文档不准”误判为“代码缺陷”），存在假阳性风险。
- **任务构成与难度分布**：不同仓库的文档与测试基础设施质量差异很大，可能带来难度与评分的不均衡；是否按仓库/语言/项目规模分层评估，可见文本未说明。
- **评测范围可能偏窄**：F2P 语义要求“缺陷代码上失败、修复后通过”，倾向于可被文档直接描述的**功能性缺陷**，对性能、并发、安全、资源泄漏等非功能性缺陷的覆盖能力存疑。
- **能力上限的可解释性**：16% 左右的低分既可能反映模型能力不足，也可能反映任务对文档解析、环境搭建、依赖安装等工程摩擦的敏感性；需要排除“环境问题导致的失败”对结论的干扰（正文是否有失败归因分析待核实）。
- **信息缺失（本次抓取限制）**：算力开销、基线完整列表、消融实验细节、数据采集的时间跨度与更新频率、许可与伦理审查等均**未在可见文本中出现**，无法评估其可复现性与计算成本。
- **数据泄漏残余风险**：尽管设计了时间感知采集，但若仓库为公开项目，模型预训练语料仍可能包含相关代码与文档，泄漏风险只能**缓解**而非完全消除。
- **应用限制**：评测面向具备完整仓库、依赖可安装、测试可运行的环境，迁移到闭源、私有或构建复杂的企业仓库时，可落地性仍需验证。

---

（完）
