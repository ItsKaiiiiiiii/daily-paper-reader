---
title: "From Conversation to Evaluation: Benchmarking LLMs on Development Knowledge via SimpleDevQA"
title_zh: 从对话到评测：用SimpleDevQA评测大模型的开发知识能力
authors: "Jing Zhang, Lianghong Guo, Yanlin Wang, Terry Yue Zhuo, Yong Wang, Mingwei Liu, Jiachi Chen, Ensheng Shi, Yuchi Ma, Hongyu Zhang, Zibin Zheng"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.1877.pdf"
tags: ["query:quality-eng"]
score: 5.0
evidence: 评测大模型在软件开发知识问答中输出质量的基准
tldr: 现有开发知识问答基准覆盖面窄且多非来自真实用户提问，难以反映AI辅助软件开发中大模型回答的真实质量。作者分析WildChat中的真实人机对话，构建了基于真实查询的SimpleDevQA基准，用于评测大模型对开发知识问题的回答准确性与质量。实验揭示了当前模型在开发知识问答上的能力缺口，为软件工程场景下的大模型输出质量评估提供了更贴近实际的评测工具。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 793, \"height\": 473, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 790, \"height\": 390, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1620, \"height\": 309, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 804, \"height\": 520, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 759, \"height\": 624, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 694, \"height\": 546, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 706, \"height\": 560, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 790, \"height\": 158, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 787, \"height\": 844, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 798, \"height\": 362, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1877/fig-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 799, \"height\": 408, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1877/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1646, \"height\": 1146, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1877/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1600, \"height\": 422, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1877/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 805, \"height\": 319, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1877/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1119, \"height\": 604, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1877/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 352, \"height\": 209, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1877/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 302, \"height\": 155, \"label\": \"Table\"}]"
motivation: 现有开发知识问答基准知识范围有限且未基于真实用户查询，难以评估AI辅助软件开发中模型回答的真实质量。
method: 分析WildChat真实用户与大模型对话，构建基于真实开发知识查询的SimpleDevQA评测基准。
result: 基准分析表明开发知识问答在真实软件开发场景中作用显著，并暴露了现有大模型在该任务上的能力不足。
conclusion: 该工作为软件工程场景下评估大模型输出质量提供了更真实、覆盖面更广的评测基准。
---

## Abstract
The Development Knowledge Question Answering (Dev Knowledge QA) task aims to provide accurate natural language answers to knowledge-seeking questions during software development. To investigate the importance of Dev Knowledge QA in AI-assisted software development and the extent to which it has been explored, we conduct a preliminary analysis of real user–LLM dialogues from WildChat. Our findings indicate that Dev Knowledge QA plays a significant role in real-world software development scenarios, and these raw dialogues cannot be directly used to construct a Dev Knowledge QA benchmark. Existing Dev Knowledge QA benchmarks are limited in development knowledge scope and often not built from real user queries. To bridge this gap, we design a three-phase pipeline that transforms real-world dialogue into simple development knowledge-seeking QA pairs. Through this pipeline, we introduce SimpleDevQA, a multilingual Dev Knowledge QA benchmark inspired by real user dialogues. This dataset covers three languages (English, Chinese, and Russian), and focuses on questions with unique, short, and verifiable answers, making evaluation more accurate and simple. Extensive experiments with 18 mainstream LLMs show that closed-source models generally perform best on SimpleDevQA. We also find that RAG-based knowledge injection improves accuracy, and that Dev Knowledge QA performance correlates with both model confidence and code-generation capability. To facilitate the replication study, we have released our data and code at: https://github.com/DeepSoftwareAnalytics/SimpleDevQA.

---

## 论文详细总结（自动生成）

# 论文结构化总结

## 一、论文核心问题与整体含义（动机与背景）

- **任务定义**：Development Knowledge Question Answering（Dev Knowledge QA，开发知识问答）旨在针对软件开发过程中以知识获取为目的的问题，给出准确的自然语言答案，例如某个 API 的用法、某个设计原则的含义、数据库事务的处理方式等。
- **研究动机**：随着 LLM 被广泛引入开发者工作流，Dev Knowledge QA 成为评估模型能力的关键方向。作者先对 WildChat（含 100 万条真实用户–ChatGPT 对话）进行筛选与分层采样，得到 8,786 条开发相关对话（WildChat-Dev-Lite），并通过预分析得到三项发现：
  - Dev Knowledge QA 占真实开发任务交互的 **39.6%**，高于代码生成（32.3%），是占比最高的任务；
  - 真实开发知识问答中仅 **27.5%** 聚焦于代码片段理解，其余 72.5% 涉及系统设计、数据库、计算机体系结构等更广知识；
  - 仅有 **17.1%** 的真实对话可直接用于构建基准，因为很多答案错误，或者问题存在多个有效解。
- **现有基准的两大缺口**：
  - **P1 开发知识范围有限**：CodeQA、CS1QA、RepoQA、CoReQA、InfiBench 等大多只围绕代码理解，难以覆盖真实开发全过程所需知识；
  - **P2 未基于真实用户查询**：部分基准（如 RepoQA）来自代码仓库或教材，不能反映开发者的真实需求，且由合成方式构造的 QA 缺少证据支撑，容易产生多解，导致自动评测不可靠。
- **整体含义**：论文将“真实人机对话”转化为“可自动判分的事实性问答基准”，为软件工程领域提供一个更真实、覆盖更广、可长期复现的 LLM 评测工具，填补事实性基准（SimpleQA 等）在专业领域中的空白。

## 二、方法论

- **核心思想**：设计三阶段流水线（Reference Collection → QA-pair Generation → QA-pair Filtering），把真实对话改写为“唯一、简短、可验证答案”的开发知识问答对，并为每条 QA 附上网页参考证据，使 LLM-as-judge 评测可靠。
- **Phase I 参考收集**：
  - 从 WildChat-Dev 随机采样 3,000 条真实对话作为种子；
  - 用 GPT-4o-mini 提取对话的软件工程主题并生成检索查询；
  - 通过 Google Search API 每条对话检索 10 个候选网页，用 Goose3 清洗正文；
  - 最终获得 30,000 篇参考文档。
- **Phase II QA 对生成**：
  - 对过长或冗余的参考文档抽取主要内容，并将同一对话关联的多篇文档合并为统一参考文本；
  - 将“原始对话 + 统一参考文本”输入 GPT-4o，每次为一条对话生成 3 个 QA 对，并提供 10 个示例（prompt 要求：与软件工程相关、语言与原对话一致、答案唯一且无争议、答案不随时间变化、尽量简洁、具有一定教育难度）；
  - 共生成 9,000 个候选 QA 对。
- **Phase III 过滤（三段式）**：
  - **质量验证**：按三条标准（唯一无争议答案、足够复杂度、2024-12-31 前可由公开信息验证）用 LLM 过滤；再用 RAG 系统（LlamaIndex + Google Search）核查答案事实正确性，对错误答案人工修正；保留约 6,020 对（67%），丢弃 33%。
  - **难度过滤（模型中心式）**：若 GPT-4o、Llama-3-70B-Instruct、Qwen2.5-72B-Instruct、GLM-4-Plus 四个强模型全部答对，则判为 easy；得到 3,231 个 difficult 与 2,789 个 easy。
  - **人工验证**：每条 QA 由两名标注者独立审核，任一人否决则剔除；标注者检索权威来源，并为答案提供至少 2 个 URL 引用；出现分歧时由第三人仲裁，只有完全一致的样本保留。
  - **最终规模**：5,529 条高质量 QA（2,740 difficult + 2,789 easy）。
- **基准特性**：来自真实用户查询、知识域广、多语言（英/中/俄）、静态可复现（答案不随时间变化且有参考证据）、易于自动评测（答案唯一）。

## 三、实验设计

- **评测基准**：SimpleDevQA 的 **difficult 子集（2,740 条）** 为主评测集；另设语言子集（中/英/俄）、easy 子集（用于难度划分）。
- **被测模型**：正文称共 **21 个主流 LLM**（摘要写 18 个，存在不一致）：
  - 闭源：Claude-3.5-Haiku、o3-mini、GPT-3.5-Turbo、DeepSeek-V3.2、DeepSeek-V3、GPT-4o、DeepSeek-R1；
  - 开源通用：Qwen3-30B-A3B-Instruct、Qwen2.5（7B/14B/32B）、InternLM2.5（7B/20B）、Llama-3.1（8B/70B）；
  - 开源代码专用：CodeLlama-7B-Instruct、DeepSeek-Coder-6.7B-Instruct、DeepSeek-Coder-V2-Lite-Instruct、Qwen3-Coder-30B-A3B-Instruct、Qwen2.5-Coder（7B/32B）。
- **评测指标**：Correct（CO）、Incorrect（IN）、Not Attempted（NA）、Correct Given Attempted（CGA）、F-score（CO 与 CGA 的调和平均）、Average Tokens（成本代理）。
- **判分方式**：GPT-4o-mini 作为 judge，对预测与参考答案比较，输出三分类标签；推理温度 0.7 / top-p 0.95，judge 温度 0.5 / top-p 1；每组实验运行 3 次取平均。
- **实验组设置（约 5 类）**：
  1. 主性能对比：21 个模型 × difficult 子集（表 1）；
  2. 多语言对比：6 个模型（o3-mini、DeepSeek-V3、DeepSeek-Coder-V2-Lite、Llama-3.1-70B、Qwen2.5-32B、Qwen2.5-Coder-32B）× 中/英/俄（图 4）；
  3. RAG 知识注入：6 个模型（Qwen2.5-7B、Llama-3.1-8B、DeepSeek-V3、GPT-3.5-Turbo、DeepSeek-Coder-V2-Lite、DeepSeek-Coder-6.7B）基线 vs. RAG（LlamaIndex + Google Search API）（图 5）；
  4. 置信度校准：6 个模型通过 prompt 输出 0–100 自报置信度，绘制准确率–置信度曲线（图 6）；
  5. 能力相关性：14 个模型在 HumanEval pass@1 与 SimpleDevQA F-score 上的散点与排序一致性分析（图 7）。
- **人工一致性验证**：LLM judge 与人工评价的 Cohen's Kappa = 0.83，总体一致率 0.91，用于佐证自动判分可靠性。

## 四、资源与算力

- 论文**未明确说明**所使用 GPU 型号、数量、训练时长或推理总时长；这是一项纯评测与数据构建工作，**不涉及模型训练**。
- 可间接反映成本的信息：报告了各模型在 SimpleDevQA 上的 **Average Tokens**（如 GPT-3.5-Turbo 117.05、DeepSeek-R1 918.02、Claude-3.5-Haiku 321.62、DeepSeek-V3 527.57 等），作为调用成本的替代指标；作者也说明种子对话仅取 3,000 条是因为“LLM 推理成本高 + 人工验证劳动密集”。
- 数据构建依赖商业 API：GPT-4o-mini（主题抽取）、GPT-4o（QA 生成）、Google Search API（检索）、LlamaIndex（RAG）。

## 五、实验数量与充分性

- **实验规模**：约 5 组核心实验，覆盖 21 个模型 × 2,740 条难样本的主评测（单组约 5.75 万次判分，重复 3 次），加上多语言、RAG、校准、跨任务相关性分析，总体覆盖较全面。
- **充分性评价**：
  - 充分之处：同时比较闭源/开源、通用/代码专用、不同参数规模；三类语言子集；RAG 消融；置信度校准与跨基准相关性分析，可验证基准的多用途价值；3 次重复 + 人工一致性校验（Kappa 0.83）提升可信度。
  - 不足之处：主评测表仅报告 difficult 子集，未在 easy 子集上给出同样完整的结果；**未做 prompt 敏感性、few-shot/微调、不同 judge 模型的鲁棒性消融**；RAG 实验仅 6 个模型且使用单一检索栈；缺少 agentic search / deep research 等强 baseline（作者自认）。
- **客观性与公平性**：
  - 公平性较好的方面：统一解码参数、统一 judge 模型与指标定义、重复 3 次取平均。
  - 风险点：judge 温度 0.5 仍含随机性；LLM 生成 + LLM 判分可能带来风格与评判偏差；难度过滤依赖特定 4 个模型，难度标签具有“模型中心”时效性。

## 六、主要结论与发现

1. **模型表现差异显著**：o3-mini（F = 0.719）与 DeepSeek-R1（F = 0.700）最优；闭源模型整体优于开源模型（如 Llama-3.1-70B 0.541 vs. Claude-3.5-Haiku 0.576 F）；同规模下代码专用模型明显优于通用模型（Qwen2.5-32B 0.547 vs. Qwen2.5-Coder-32B 0.578）；多数模型系列随规模增大而提升。
2. **谨慎性差异**：Claude-3.5-Haiku 的 Not Attempted 比例最高（0.14），倾向在不确定时拒答而非给错答案。
3. **多语言差异**：o3-mini 在三语均最强；多数中国系模型（Qwen、DeepSeek）在本国语（中文）上表现最佳。
4. **RAG 有效**：注入检索知识后所有被测模型平均提升 **11.3%**，并显著缩小模型间差距（Qwen2.5-7B 与 GPT-3.5-Turbo 的 F 差距由 23.2% 降至 3.7%）。
5. **置信度与准确率正相关但普遍过度自信**：准确率

随置信度分箱升高总体上升，但校准曲线明显偏离理想对角线：模型在低/中置信度区间仍给出大量错误答案，高置信度区间也并非完全可靠，整体呈系统性过度自信。这表明自报置信度具有一定排序信息，但不足以单独支撑可靠的拒答或路由策略。
6. **代码生成能力与开发知识问答能力并非同一维度**：HumanEval pass@1 与 SimpleDevQA F-score 的散点及排序一致性分析显示，两者相关性有限，部分代码生成强模型在开发知识问答上并不占优，反之亦然。这说明仅用代码生成基准无法完整刻画模型在真实开发知识任务上的能力。
7. **基准具备多用途诊断价值**：SimpleDevQA 不仅可用于主性能排名，还可用于多语言能力比较、RAG 知识注入消融、置信度校准分析以及跨任务能力相关性分析，说明其作为“事实性专业问答基准”具有较好的可扩展评测价值。
8. **自动判分具备一定可靠性**：LLM judge 与人工评价的 Cohen's Kappa 为 0.83、总体一致率 0.91，结合参考答案唯一性与网页证据约束，说明该基准在规模化自动评测上是可行的；但该结论仍受 judge 模型选择与提示设计影响。

## 七、局限性与风险（含作者自述与批判性补充）

- **数据来源偏差**：种子对话来自 WildChat 的 3,000 条开发相关对话，用户群体、语言分布和提问风格可能偏向特定平台与人群；虽然覆盖英/中/俄，但整体仍以英文为主，不能完全代表全球开发者。
- **规模与采样限制**：受 LLM 推理成本和人工验证成本约束，仅从 3,000 条对话构建最终 5,529 条 QA，规模相对有限；且每条对话生成 3 个 QA，可能引入生成模板化或问题分布偏移。
- **“唯一答案”过滤的取舍**：为保证自动判分，基准排除了多解、设计权衡、时效性强或存在争议的问题。这提升了可验证性，但也可能系统性低估开发知识中开放性、经验性和上下文依赖的部分。
- **静态性带来的时效风险**：要求答案在 2024-12-31 前可由公开信息验证且不随时间变化，使基准可复现，但会排除快速演化的 API、框架版本和最佳实践；未来需定期更新或增设时效性子集。
- **难度标签的模型中心性**：easy/difficult 划分依赖 GPT-4o、Llama-3-70B-Instruct、Qwen2.5-72B-Instruct、GLM-4-Plus 四个特定模型，难度标签具有时效性和模型依赖性，随模型迭代可能失效。
- **评测公平性与 judge 风险**：虽然统一解码参数、重复 3 次取平均，但 judge 温度 0.5 仍含随机性；LLM 生成 QA + LLM 判分可能带来风格偏差、答案表述偏差和“自偏好”风险；未系统报告不同 judge 模型、不同 prompt 的鲁棒性消融。
- **实验覆盖不足**：主表主要报告 difficult 子集，easy 子集结果不完整；RAG 实验仅覆盖 6 个模型且使用单一检索栈（LlamaIndex + Google Search）；缺少 agentic search / deep research、few-shot、微调、prompt 敏感性等强 baseline 或消融。
- **资源与复现信息不足**：未报告 GPU 型号、数量、推理总时长或 API 调用成本，仅以 Average Tokens 作为成本代理；数据构建依赖商业 API，完全复现受 API 版本与检索结果变化影响。
- **文中数字不一致**：摘要称 18 个模型、正文称 21 个模型，需在正式引用时注意核对；此外部分表格/图的结果解读依赖作者报告，独立复现仍需公开数据与脚本。

## 八、总体评价与启示

- **主要贡献**：论文将真实人机开发对话转化为“唯一答案 + 网页证据 + 人工复核”的事实性 QA 基准，较好填补了 SimpleQA 类事实性评测在软件工程专业领域的空白；其“真实查询驱动 + 证据支撑 + 可自动判分 + 多语言 + 静态可复现”的设计，对专业领域基准构建具有方法论参考价值。
- **对模型评测的启示**：开发知识问答与代码生成是不同能力维度，模型选型不应只看 HumanEval 等代码生成指标；闭源模型整体领先但开源模型在 RAG 注入后差距显著缩小，说明检索增强是提升开发知识问答的重要方向；置信度校准普遍不足，实际部署需谨慎设计拒答与人工复核机制。
- **对后续工作的建议**：可扩展更大规模、更多语言和更多真实对话来源；增设时效性、多解性和设计权衡类子集；引入动态更新机制；系统研究 judge 鲁棒性、prompt 敏感性和 agentic search 基线；公开完整数据、脚本与人工标注流程，以提升可复现性和长期跟踪价值。

（完）
