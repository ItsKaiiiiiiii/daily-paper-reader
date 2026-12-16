---
title: "Conjecture and Inquiry: Quantifying Software Performance Requirements via Interactive Retrieval-Augmented Preference Elicitation"
title_zh: 猜想与询问：通过交互式检索增强偏好诱导量化软件性能需求
authors: "Shihai Wang, Tao Chen"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.2042.pdf"
tags: ["query:quality-eng"]
score: 6.0
evidence: 将模糊软件性能需求量化为可验证数学形式
tldr: 软件性能需求通常以自然语言记录，表述模糊且受人类认知不确定性影响，难以自动量化为数学形式。本文形式化该问题并提出 IRAP，通过交互式检索增强偏好诱导，从问题特定知识中检索并推理偏好，将性能需求转化为数学函数。该方法以交互方式消解歧义，支撑需求的自动化量化与后续验证，为需求质量工程提供了可操作途径。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2042/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 788, \"height\": 302, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2042/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 782, \"height\": 333, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2042/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 702, \"height\": 997, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2042/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 810, \"height\": 353, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2042/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 813, \"height\": 331, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2042/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 787, \"height\": 551, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2042/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 773, \"height\": 340, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2042/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 804, \"height\": 322, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2042/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1670, \"height\": 539, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2042/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 793, \"height\": 201, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2042/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 795, \"height\": 249, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2042/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1660, \"height\": 784, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2042/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 808, \"height\": 733, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2042/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1650, \"height\": 508, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2042/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1595, \"height\": 744, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2042/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 1592, \"height\": 857, \"label\": \"Table\"}]"
motivation: 自然语言性能需求模糊且受人类认知不确定性影响，自动量化为数学形式仍很困难。
method: 提出 IRAP，利用问题特定知识检索并结合交互式偏好诱导，将性能需求逐步转化为数学函数。
result: 通过交互式检索与偏好推理缓解需求歧义，实现性能需求的自动化量化。
conclusion: 为需求质量提升和软件性能需求的可验证化提供了新路径。
---

## Abstract
Since software performance requirements are documented in natural language, quantifying them into mathematical forms is essential for software engineering. Yet, the vagueness in performance requirements and uncertainty of human cognition have caused highly uncertain ambiguity in the interpretations, rendering their automated quantification an unaddressed and challenging problem. In this paper, we formalize the problem and propose IRAP, an approach that quantifies performance requirements into mathematical functions via interactive retrieval-augmented preference elicitation. IRAP differs from the others in that it explicitly derives from problem-specific knowledge to retrieve and reason the preferences, which also guides the progressive interaction with stakeholders, while reducing the cognitive overhead. Experiment results against 10 state-of-the-art methods on four real-world datasets demonstrate the superiority of IRAP on all cases with up to 40x improvements under as few as five rounds of interactions.

---

## 论文详细总结（自动生成）

## 一、核心问题与整体含义

- **研究动机**：软件性能需求通常以自然语言记录，表述模糊、不精确，且利益相关者自身对人类认知中的偏好也常不确定。例如“系统应支持至少1000并发用户”只给出阈值，却未说明低于阈值时容忍多少、高于阈值是否同等可接受。
- **核心问题**：如何把这类自然语言性能需求自动量化为数学形式，并显式消解其中的“不确定歧义”。该问题对软件建模、配置调优、测试和自适配都重要，但现有规则方法、通用LLM、RAG和RL偏好对齐方法均难以充分处理主观、案例相关且逐步显现的偏好。
- **整体含义**：论文将性能需求量化为分段线性满意度函数 \(y=f(x)\)，其中 \(x\) 是性能指标，\(y\in[0,1]\) 是利益相关者满意度；并把量化过程形式化为从初始量化 \(f_{t,0}\) 经过一系列 ADD/REMOVE/CHANGE 操作到达真正偏好量化 \(f_t^*\) 的有限状态转移问题。论文提出 **IRAP**，通过“检索—推理—交互”的猜想与询问循环完成量化。

## 二、方法论

- **核心思想**：IRAP 不把偏好推理完全交给通用LLM，而是显式利用问题特定知识——性能需求的三种线性模式、锚短语、历史量化样例和树形问答——来检索、推理并渐进式诱导偏好，同时降低利益相关者的认知负担。
- **理论建模**：
  - 三种模式：P1 为“越高越好，达到阈值 \(T\) 最优，低于 \(T\) 有一定容忍”；P2 为“越低越好，降到 \(T\) 最优，高于 \(T\) 有一定容忍”；P3 为“精确值 \(T\) 最优/最不优，两侧有容忍”。
  - 点表示：P1 为 \([(T-\Delta,y_i),(T,y_j)]\)，P2 为 \([(T,y_i),(T+\Delta,y_j)]\)，P3 为 \([(T-\Delta,y_i),(T,y_j),(T+\Delta,y_i)]\)。
  - 偏好两个维度：**精度**（模式/阈值数量，决定分段复杂度）和**难度**（\(T\)、\(\Delta\)、满意度 \(y\) 的取值）。
- **阶段一：检索生成量化**
  - 将需求分解为单模式片段，做“模式分类 + 阈值抽取”双任务。
  - 模式分类：为每种模式准备10个锚短语，用 RoBERTa 编码需求和锚短语，并以扩展 InfoNCE 对比损失微调，使需求与匹配模式锚点相似、与非匹配模式远离；预测时取余弦相似度最高的锚点模式。
  - 阈值抽取：全参数微调轻量 GPT-2（774M），从需求文本中抽取数值阈值 \(T\)；\(\Delta\) 默认取 \(10\%\times T\)，后续交互调整。
- **阶段二：检索类比偏好推理**
  - 用 BERT 检索语义最相似且初始点数相同的历史需求样例 \(s_k=\{f_{k,0},f_k^*\}\)。
  - 提出 **PAOE（路径感知操作提取）**：把初始点集和最终点集作为二分图顶点，边权为负欧氏距离，用 KM 最大权匹配对齐点；识别 ADD/REMOVE/CHANGE 操作，并将 ADD/REMOVE 排在 CHANGE 前，再把操作序列迁移到当前初始量化，得到更接近偏好的 \(f'_{t,0}\)。
  - 文中称 PAOE 处理40+历史样例耗时 <0.2秒（2.8GHz、8GB RAM 机器）。
- **阶段三：交互式偏好调优**
  - 使用树形多选问答，共5层、7个备选问题；每轮从根到叶完成一次操作，涉及调整精度（ADD/REMOVE）或调整难度（CHANGE \(T,\Delta,y\)）。
  - 交互轮数上限为超参数 \(N\)，默认 \(N=5\)，以在效果和认知开销间折中。

## 三、实验设计

- **数据集/场景**：四个真实性能需求数据集——PROMISE（15项目/45需求）、PURE（79项目/23需求）、SRS、FQ；另用 GPT-4 基于34个软件工程领域生成2560条带标签合成需求，用于微调和检索知识库。真实数据集规模较小，SRS/FQ在提取文本中的项目/需求数字有粘连。
- **Benchmark/Ground Truth**：没有现成统一 benchmark；作者及合作者中的资深软件工程师人工标注“最偏好量化”作为 ground truth，标注流程包括确定断点数量和值，迭代至 Cohen’s \(\kappa>0.7\)。
- **对比方法**：共10个 SOTA，分四类：
  - 领域规则方法：LQPR；
  - 通用LLM：DeepSeek-V3、Qwen3-Coder、gpt-5-mini、llama-4；
  - RAG方法：Naive RAG、Hybrid RAG、ASTUTE RAG（均以 Qwen3-Coder 480B 为骨干）；
  - RL偏好优化：DPO、WPO（Qwen-7B + LoRA）。
- **评价指标**：P2P（点对点结构距离）、Chebyshev（最大垂直偏差）、RMSE（平均函数偏差）、IAD（积分面积差），均越小越好。
- **交互设置**：每数据集5名有经验的人类软件工程师参与交互；所有方法重复5次；支持交互的基线使用相同最大轮数 \(N=5\)。

## 四、资源与算力

- 论文**未明确报告** GPU 型号、数量、训练时长、总能耗等算力信息。
- 文中提到的模型规模包括：RoBERTa 微调、GPT-2 774M 全参数微调、Qwen-7B LoRA、Qwen3-Coder 480B、DeepSeek-V3 671B 等，但未给出训练/推理硬件配置。
- 仅报告 PAOE 效率：在2.8GHz、8GB RAM 机器上处理40+历史样例耗时 <0.2秒。

## 五、实验数量与充分性

- **主实验**：4个数据集 × 10个对比方法 × 4个指标 × 5次重复，规模较大，覆盖规则、LLM、RAG、RL四类方法。
- **消融实验**：去除检索类比推理（w/o-A）、去除交互调优（w/o-T）、两者都去除（w/o-AT），与完整 IRAP 在4个数据集上比较。
- **认知开销实验**：与4个支持交互的LLM基线比较达到相同最佳指标所需交互次数比例。
- **敏感性分析**：交互轮数 \(N\in[1,9]\)；默认步长 \(\Delta\) 从5%到15%扫描。
- **定性案例**：包含有效案例、失败案例和不同基线输出对比。
- **充分性评价**：
  - 优点：实验维度较全，主实验、消融、认知开销、超参敏感性、定性分析均有覆盖；多指标和多类基线增强了说服力。
  - 局限：真实数据集规模偏小（如 PURE 仅23条），合成数据占训练/检索知识较大比例；人工 ground truth 和交互参与者为作者/合作者，主观性风险存在；每数据集仅5名工程师，交互实验样本有限；对比方法多采用默认超参，未保证对所有基线最优调优；LLM基线受提示设计影响较大。

## 六、主要结论与发现

- IRAP 在四个数据集、四个指标上均排名第一，论文称最高有约 **40×** 改进，且仅需最多5轮交互。
- 规则方法 LQPR 只能输出静态模式，缺乏偏好推理；通用LLM和RL偏好优化方法难以捕捉细粒度、模糊的性能偏好；RAG方法在基线中较好，但未显式建模问题特定模式，仍逊于 IRAP。
- 消融表明：检索类比偏好推理和交互偏好调优各自有贡献，二者组合是 IRAP 成功的关键。
- 认知开销方面，IRAP 所需交互次数可低至对比方法的约20%，显著降低利益相关者负担。
- 超参分析显示默认 \(N=5\) 在效果与认知开销间较平衡；默认 \(\Delta=10\%\times T\) 总体合理。
- 定性案例显示 IRAP 能通过树形问答逐步调整精度和难度；但复杂多模式需求、语义相似但偏好相反的历史样例、冷启动阶段仍可能导致效果下降。

## 七、优点

- **问题形式化清晰**：将性能需求量化定义为有限状态转移，并区分精度与难度，为后续方法提供可操作框架。
- **问题特定知识驱动**：显式利用三种性能模式、锚短语和历史量化样例，而非完全依赖通用LLM的隐式推理。
- **检索与生成结合**：模式分类采用语义锚点对比学习，阈值抽取采用轻量GPT-2，兼顾语义区分和效率。
- **类比推理有算法设计**：PAOE 用 KM 最大权匹配提取 ADD/REMOVE/CHANGE 操作，路径感知、可解释，且效率较高。
- **交互设计降低认知负担**：树形多选问答比开放式提问更直观，配合历史类比得到的初始量化，减少轮数和认知开销。
- **实验较全面**：多数据集、多类基线、多指标、消融、认知开销和超参敏感性均有覆盖，并开放

了定性案例与失败案例分析，便于理解 IRAP 在何种条件下有效、在哪些情形下会退化。

## 八、局限与风险

- **真实数据规模与代表性不足**：PROMISE、PURE、SRS、FQ 四个数据集合计需求数量有限，部分数据集仅几十条；合成数据在微调和检索知识库中占比较高，可能使方法更适配“类 GPT-4 生成”的需求表达，而非真实工业文档中的口语化、跨段落、隐含冲突的性能需求。
- **Ground Truth 的主观性**：所谓“最偏好量化”由作者及合作者中的资深工程师标注，尽管通过 Cohen’s \(\kappa>0.7\) 控制一致性，但仍不能完全排除标注者与 IRAP 设计者共享先验所带来的乐观偏差；不同组织、不同角色对同一性能需求的满意度函数可能显著不同。
- **交互实验样本有限**：每个数据集仅 5 名有经验的软件工程师参与，且未报告参与者背景多样性、交互过程录像或学习效应控制；认知开销以“达到相同最佳指标所需交互次数比例”衡量，可能低估开放式问答中的理解成本与决策疲劳。
- **对历史样例的依赖与冷启动问题**：PAOE 的类比推理依赖语义相似且初始点数相同的历史需求样例；当新需求模式组合复杂、历史样例语义相似但偏好方向相反，或知识库覆盖不足时，迁移操作可能引入负迁移。论文的失败案例也提示冷启动阶段仍可能效果下降。
- **模式假设的覆盖边界**：方法围绕 P1/P2/P3 三种分段线性模式展开，默认偏好可由少量断点表示；对于非单调、多峰、上下文依赖或存在硬约束与软偏好混合的性能需求，分段线性满意度函数可能只是近似，ADD/REMOVE/CHANGE 的操作空间也未必能表达更复杂的效用形态。
- **基线公平性风险**：通用 LLM、RAG 和 RL 偏好优化基线多采用默认超参或统一提示，未保证针对每个基线做充分调优；LLM 基线对提示模板、解码策略和上下文长度敏感，因此“40×”改进应理解为在该实验设置下的相对结果，而非跨所有部署条件的普适倍数。
- **算力与训练细节缺失**：论文未报告 GPU 型号、数量、训练时长和能耗，难以评估微调 RoBERTa、GPT-2 774M、Qwen-7B LoRA 以及调用 Qwen3-Coder 480B/DeepSeek-V3 等大模型的实际成本；这会影响方法在资源受限团队中的可复现性与经济性判断。
- **评估指标的结构性偏差**：P2P、Chebyshev、RMSE、IAD 均衡量函数曲线差异，能反映量化结构，但不直接等价于下游软件工程收益（如配置调优效果、测试用例发现率、自适配成功率）；缺少端到端任务验证，方法价值仍需在真实开发流程中检验。

## 九、对领域的意义与启示

- **把“偏好 elicitation”显式纳入需求工程**：论文的价值不只在于提出 IRAP，更在于指出性能需求中的模糊性并非单纯语言解析问题，而是利益相关者偏好本身需要被逐步诱导和确认。这为需求工程、软件配置和自适配系统提供了一个可操作的形式化视角。
- **问题特定知识仍不可替代**：在通用 LLM 能力快速增强的背景下，论文表明仅靠大规模模型或 RAG 仍难以稳定处理主观、案例相关且逐步显现的偏好；将领域模式、锚短语、历史量化样例和结构化问答显式注入流程，能显著提升可控性与可解释性。
- **“检索—推理—交互”三段式范式可迁移**：IRAP 的流程可抽象为“先验检索生成初始解—类比历史修正—人机交互精调”，这一范式可迁移到其他模糊非功能需求（安全性、可用性、隐私容忍度）以及推荐系统、智能配置等需要偏好建模的场景。
- **降低认知负担是可用性的关键**：树形多选问答与类比初始化相结合，说明偏好获取方法若要在工业中落地，必须控制交互轮数和问题复杂度；未来研究可将交互成本直接纳入优化目标，而非仅作为事后指标。
- **评测基准建设值得关注**：论文暴露了该方向缺少统一 benchmark 的问题。后续工作可推动建立跨组织、多角色、带冲突偏好的性能需求量化基准，并引入下游任务指标，以增强结果的可比性和外部效度。

## 十、可复现性与工程落地

- **可复现性**：论文给出了模式定义、锚短语数量、PAOE 匹配思路、交互树层数与备选问题数、默认 \(N=5\)、\(\Delta=10\%\times T\) 等关键配置，方法流程较清晰；但未报告随机种子、训练超参细节、提示模板全文、硬件配置和代码/数据开放状态，完整复现仍存在障碍。
- **工程落地条件**：方法需要维护历史需求量化知识库、训练或部署模式分类器与阈值抽取模型，并调用较大规模 LLM 或轻量模型完成交互问答；对数据治理、隐私脱敏和模型成本控制有要求。PAOE 本身效率较高，适合在线使用，但整体系统的冷启动和知识库维护成本不可忽视。
- **适用场景**：较适合性能需求相对结构化、可分解为单模式片段、且组织内有历史量化样例可复用的团队；对于需求表达高度口语化、跨团队偏好冲突强烈或需要严格安全认证的场景，仍需人工审核与领域专家介入。

## 十一、总体评价

论文针对自然语言性能需求量化中的“不确定歧义”提出了清晰的形式化框架和一套完整方法 IRAP，核心贡献在于将问题特定知识、类比操作迁移与低负担交互结合起来，而非单纯依赖通用 LLM 的隐式推理。实验覆盖多类基线和多指标，消融与敏感性分析较完整，结论在该实验设置下具有说服力。其主要不足在于真实数据规模有限、ground truth 与交互参与者主观性较强、基线调优公平性存疑、算力信息缺失，以及缺少下游任务验证。总体而言，这是一项方法设计有巧思、问题定位准确且工程可解释性较好的研究，但“40×”改进应谨慎解读，方法的跨组织泛化能力和长期维护成本仍需更多独立研究检验。

（完）
