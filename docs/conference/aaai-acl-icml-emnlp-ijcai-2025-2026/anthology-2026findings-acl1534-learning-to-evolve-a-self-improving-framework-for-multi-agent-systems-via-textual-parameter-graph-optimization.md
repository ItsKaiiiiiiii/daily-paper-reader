---
title: "Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization"
title_zh: 学会演化：基于文本参数图优化的多智能体系统自改进框架
authors: "Shan He, Runze Wang, Zhuoyun Du, Huiyu Bai, Zouying Cao, Yu Cheng, Bo Zheng"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.1534.pdf"
tags: ["query:quality-eng"]
score: 5.0
evidence: 面向智能体工程的多智能体系统结构化优化与调试
tldr: 多智能体系统的设计与优化是复杂且耗时的智能体工程问题，现有自动优化方法多停留在扁平提示调优，缺乏对交互结构的感知，也不会从经验中学习。本文提出文本参数图优化框架TPGO，将智能体、工具与工作流建模为可优化的模块化节点，并借助文本梯度指导系统自演化。实验表明该框架能更有效地优化多智能体协作表现。工作为智能体系统的结构化质量改进与自动调试提供了可复用方法。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1534/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 807, \"height\": 444, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1534/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1629, \"height\": 941, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1534/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 801, \"height\": 480, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1534/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1481, \"height\": 315, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1534/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 791, \"height\": 361, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1534/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1664, \"height\": 580, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1534/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 804, \"height\": 178, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1534/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 817, \"height\": 318, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1534/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1657, \"height\": 623, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1534/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 1657, \"height\": 714, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1534/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 1663, \"height\": 859, \"label\": \"Table\"}]"
motivation: 现有面向多智能体系统的自动优化方法只做扁平提示调优，缺乏结构感知且不会从经验中学习优化策略。
method: 将多智能体系统建模为文本参数图，把智能体、工具与工作流作为可优化节点，并用文本梯度驱动系统自演化。
result: 该框架能够更有效地优化多智能体协作流程并提升整体系统表现。
conclusion: 为智能体工程提供了结构化、可自我改进的系统优化途径。
---

## Abstract
Designing and optimizing multi-agent systems (MAS) is a complex, labor-intensive process of "Agent Engineering." Existing automatic optimization methods, primarily focused on flat prompt tuning, lack the structural awareness to debug the intricate web of interactions in MAS. More critically, these optimizers are static; they do not learn from experience to improve their own optimization strategies. To address these gaps, we introduce Textual Parameter Graph Optimization (TPGO), a framework that enables a multi-agent system to learn to evolve. TPGO first models the MAS as a Textual Parameter Graph (TPG), where agents, tools, and workflows are modular, optimizable nodes. To guide evolution, we derive "textual gradients," structured natural language feedback from execution traces, to pinpoint failures and suggest granular modifications. The core of our framework is Group Relative Agent Optimization (GRAO), a novel meta-learning strategy that learns from historical optimization experiences. By analyzing past successes and failures, GRAO becomes progressively better at proposing effective updates, allowing the system to learn how to optimize itself. Extensive experiments on complex benchmarks like GAIA and MCP-Universe show that TPGO significantly enhances the performance of state-of-the-art agent frameworks, achieving higher success rates through automated, self-improving optimization.

---

## 论文详细总结（自动生成）

# 论文总结：《Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization》

## 1. 核心问题与整体含义（研究动机与背景）

- **背景**：LLM 驱动的多智能体系统（MAS）已成为解决复杂多步任务的主流范式（如 MetaGPT、Generative Agents 等），但其效能高度依赖于“智能体工程（Agent Engineering）”——需要人工精心编写系统提示、工具描述、通信协议与整体工作流。这是一个高维、离散、非结构化的优化问题，人工调优成本高、难以扩展、几乎无法收敛到最优。
- **现有方法的两个根本缺陷**：
  1. **缺乏结构感知**：现有自动提示优化（APO，如 PromptAgent、EvoPrompt、TextGrad）只做“扁平”提示调优，无法定位跨智能体的交互性故障（工具定义缺陷、工作流逻辑断层、通信协议错位）。
  2. **优化器是静态的**：优化器不会从自身的历史优化经验中学习，无法“学会如何优化”。
- **核心动机**：为让 MAS 真正自主，**优化系统本身必须能够演化**——即同时精炼智能体系统与其优化策略。
- **问题形式化**：将 MAS 记为 $\mathcal{A}(\Theta)$，$\Theta$ 为文本参数集合（各 agent 的系统提示 $\{P_i\}$、工具描述 $\{D_j\}$、通信规则等），目标是求
  $\Theta^* = \arg\max_{\Theta \in S} \mathbb{E}_{(q,a)\sim\mathcal{T}}[R(\mathcal{A}(\Theta, q), a)]$，
  其中 $S$ 是庞大离散且非结构化的文本配置空间，直接搜索不可行。
- **两类优化设定**：探索式优化（无“金标准”答案，依赖执行反馈自我纠错，对应 MCP-Universe）与模仿式优化（有专家示范/正确结果可对齐，对应 GAIA）。

## 2. 方法论：TPGO 框架

### 2.1 整体架构（闭环三阶段）
TPGO 将 MAS 优化重新定义为**图演化问题**，循环包含：
1. **图构建（Graph Construction）**：把不透明提示拆解为模块化文本参数图；
2. **梯度驱动演化（Gradient-Driven Evolution）**：从执行轨迹生成语义反馈指导图更新；
3. **GRAO 元优化**：使优化器自身从经验中学习。三者协同，使“系统”与“优化过程”共同演化。

### 2.2 文本参数图（TPG）
- 用有向图 $G=(V,E)$ 表示文本配置 $\Theta$，整体配置为 $\Theta = \bigcup_{v_i \in V}\text{Content}(v_i)$。
- **节点类型**（由专用 Parser LLM 分层分解生成，支持嵌套子图）：
  - Role 节点：角色人格、高层目标、战略指令；
  - Logic 节点：推理协议、操作约束、思维链；
  - Tool 节点：工具功能描述、API 规范、使用示例。
- **边**：$e_{ij}$ 表示 $v_i$ 为 $v_j$ 提供信息/约束/上下文，覆盖智能体内流程、工具集成、跨智能体通信三类关系。
- **两类优化操作**：节点内容精修（类似参数微调）与结构修改（增删节点/边以动态改变能力，如剪枝工具访问、引入新技能）。

### 2.3 文本梯度（Textual Gradients）三阶段
- **Step 1 轨迹诊断与梯度生成**：对一批任务收集轨迹 $\{\tau_1,\dots,\tau_N\}$，诊断模型对比参考答案/理想行为，生成 $\nabla_{\text{text}} = \text{Generate}(\tau_k) \to \{\delta^+, \delta^-\}$；正梯度提炼成功推理模式，负梯度定位幻觉、工具误用并给出纠正建议。
- **Step 2 聚类聚合**：对负梯度集合做语义嵌入聚类（DBSCAN，无需预设簇数），把零散故障归纳为**系统性错误模式**，针对根因而非孤立错误。
- **Step 3 生成并应用优化提案**：Optimizer LLM 针对每个错误簇输出可机器执行的图编辑操作：
  `REWRITE_NODE(v, new_content)`、`PRUNE_EDGE(u,v)`、`ADD_NODE(v_new, content)`、`ADD_EDGE(u,v)`，最终 $G' \leftarrow G \oplus \Delta G$。

### 2.4 GRAO（Group Relative Agent Optimization）
- **原理**：为静态优化器建立“验证—记忆—自适应上下文学习”的反馈闭环，使其从“朴素推理者”进化为“经验专家”。
- **优化验证与效能打分**：无需全量重评，只在触发该错误簇的**问题子集**上运行 $A(G')$，与先前失败对比得到效能分 $E(\Delta G)\in[0,1]$。
- **优化经验记忆库**：每条记录为三元组 (Problem Context $C$, Solution Proposal $\Delta G$, Outcome $E$)，持续积累“问题—方案—结果”数据集。
- **自适应提案生成**：新错误簇 $C_{\text{new}}$ 到来时，先按语义相似度检索历史上下文形成“group”，再按效能分 $E_k$ 做“group relative”排序，取高分样本作为 few-shot 示例拼接进优化器上下文，从而生成更高质量的 $\Delta G_{\text{new}}$。
- **回滚机制**：每轮迭代监控验证性能，若更新导致性能下降则回滚到上一版图（失败更新仍保留在记忆库中）。

## 3. 实验设计

- **基准（Benchmark）与场景**：
  - **MCP-Universe**（探索式优化）：146 个任务，覆盖 Repository Management、3D Designing、Browser Automation、Web Searching 四大领域，需与真实服务器交互、使用大规模工具空间；无金标准路径，成功由任务完成度判定。
  - **GAIA**（模仿式优化）：公开验证集 165 题过滤为 142 个纯文本任务（Level 1: 49，Level 2: 71，Level 3: 22），含可验证的唯一正确答案；反射提示被约束只产出泛化行为反馈以降低答案泄漏。
- **对比系统/基线**：
  - ReAct + GPT-4.1（MCP-Universe）
  - ReAct + DeepSeek-V3.2（MCP-Universe）
  - MiroFlow + GPT-5（GAIA，SOTA 开源智能体框架）
  - 以上各基线分别与 TPGO（1 / 3 / 5 轮迭代）对比。
- **指标**：Success Rate（pass@1）与 Average Time（秒）。
- **关键实现细节**：解析、梯度生成、提案生成全部由 Gemini-2.5-Pro 完成（temperature 0.7, top-p 0.95）；ReAct 执行骨干 temperature=1.0, top-p=1.0；MiroFlow 主 agent GPT-5（reasoning effort=high），子 agent（medium）；嵌入使用 all-MiniLM-L6-v2，DBSCAN 参数 ε=0.3, min_samples=2；最多 5 轮优化迭代。
- **分析类实验**：组件消融（MCP-Universe Browser Automation 子集）、优化稳定性分析（有无 GRAO 的 5 轮曲线）、跨域泛化（仅在 Browser 域优化，评测三个未见域）、成本-收益分析（GAIA）。

## 4. 资源与算力

- **文中未报告 GPU 型号、数量或本地训练时长**：本工作属推理式（inference-only）优化框架，无需模型训练，主要成本为 LLM API 调用（通过 OpenAI 兼容接口）。
- **唯一量化的资源消耗**：在 GAIA 上，单轮完整优化迭代消耗 **19.9M tokens**、**1380 秒墙钟时间**（8 路并发），摊薄到每条轨迹为 **73.7K tokens / 5.6 秒**；相比之下基线智能体单任务平均执行 4014 秒，属于一次性离线开销。
- 元优化模块（Parser / Reflector / Optimizer）统一使用 Gemini-2.5-Pro，每个 API 调用最多重试 3 次（指数退避）。**未给出总实验调用成本与迭代总 token 预算**。

## 5. 实验数量与充分性

- **实验组数概览**：
  1. 主结果 MCP-Universe：2 个模型 × 4 个域 × 4 个迭代档位（baseline / 1 / 3 / 5 轮）≈ 32 个配置点；
  2. 主结果 GAIA：MiroFlow × 4 个迭代档位，含 3 个难度层级与平均耗时；
  3. 消融：4 个变体（去 TPG、去结构编辑、去聚类、随机聚类）对比完整版；
  4. 稳定性：有/无 GRAO 的 5 轮迭代曲线；
  5. 跨域泛化：1 个优化域 → 4 个评测域；
  6. 成本-收益分析；
  7. 案例研究（约束验证失败的轨迹诊断→图编辑→提示修改，表 6–8）。
- **充分性与公平性评估**：
  - **优点**：覆盖了两类核心优化场景（无金标准 / 有金标准）、两个框架（ReAct / MiroFlow）、三个不同骨干模型（GPT-4.1、DeepSeek-V3.2、GPT-5），消融覆盖了三大设计支柱，并有稳定性与泛化验证，整体较系统、较客观；基线起点一致（同一 baseline 图），消融在同一子集上进行，对照明确。
  - **不足**：GAIA 仅用 142 题纯文本子集，规模偏小；**未与其他自动提示优化方法（如 PromptAgent、EvoPrompt、TextGrad、OPRO 类方法）做直接基线对比**，因此无法量化相对现有 APO 的增量优势，是较明显的公平性缺口；消融仅在单个域（Browser Automation）上进行；迭代轮数上限仅 5 轮，未探索更长周期；未报告多次运行的方差/置信区间或显著性检验。

## 6. 主要结论与发现

- **探索式优化（MCP-Universe）**：
  - ReAct(GPT-4.1) 整体成功率 30.96% → 38.82%（相对 +25.4%），Web Searching 提升最大（5.45% → 14.55%）。
  - ReAct(DeepSeek-V3.2) 整体 34.77% → 41.86%（+7.16 点），Web Searching +14.37 点。
  - 提升随迭代轮数递增（1→3→5 轮），说明演化确实在持续累积收益。
- **模仿式优化（GAIA）**：
  - MiroFlow(GPT-5) 整体 pass@1 73.8% → 81.6%（相对 +10.6%），Level 3 从 44.4% → 63.6%（+43.2%），Level 1 从 78.8% → 90.6%。
  - 平均耗时从 4014s 降至 1765s（**减少 56%**）——优化同时剪枝了低效推理路径。
- **消融结论**：三个组件均不可替代——去 TPG 掉 2.90 点，去结构编辑掉 3.13 点，去聚类掉 1.51 点，**随机聚类灾难性下降到 19.97**（说明错误聚合的语义一致性至关重要，噪声分组甚至有害）。
- **GRAO 稳定性**：无 GRAO 时性能在第 2 轮达峰 30.03% 后于第 4 轮崩塌至 14.55%（低于初始 26.41%），呈现“灾难性遗忘”；有 GRAO 则单调上升至 33.74% 后稳定。说明历史经验检索能抑制对近期失败的过拟合。
- **跨域泛化**：仅在 Browser Automation 域优化，可迁移至 Web Searching(+1.82)、Repo Management(+2.73)、3D Designing(+3.13)，表明学到的是通用工具使用与行为改进，而非域内记忆补丁。
- **成本-收益**：一次性离线开销相对于持续部署可被摊薄，且换来成功率提升与执行时间减半，具备实用性。
- **案例洞察**：TPGO 擅长诊断**程序性错误**（如“找到可行候选即提前终止、未验证全部约束”），并生成任务无关的通用推理协议（“约束验证协议”），而非注入任务特定事实。

## 7. 优点

- **问题刻画新颖**：首次将 MAS 优化明确形式化为**图演化问题**，把“提示工程”提升为可结构感知的图优化，能修工具定义、工作流与通信协议级故障，突破了扁平 APO 的天花板。
- **TPG 表示设计合理**：Role/Logic/Tool 三类节点 + 有向边 + 嵌套子图，兼具**可解释性、可定位性与可自动化**，同时支持内容精修与拓扑改造两种粒度。
- **GRAO 的“组相对”检索排序**：以效能分为信号做检索增强的上下文学习，属于轻量级元学习，无需训练、无需梯度，直接缓解灾难性遗忘，并提供了可回滚的安全网。
- **文本梯度设计精细**：正/负梯度分离、对负梯度做语义聚类以定位根因、并对“环境导致的外部失败”与“答案泄漏”设置了显式规避指令，工程细节成熟。
- **实验视角全面**：除主结果外还覆盖消融、稳定性曲线、跨域迁移、成本-收益与案例研究，实证链条较完整。
- **效率副产品显著**：不仅提分，还使 GAIA 任务耗时减半，体现为“推理路径精简”这一有意义的系统级收益。

## 8. 不足与局限

- **无理论保证**：作者自陈“文本梯度”是启发式自然语言反馈而非解析梯度，缺乏收敛性/最优性保证。
- **优化成本与可扩展性**：每个提案都需在任务子集上验证，在更大规模基准或更复杂智能体系统上可能难以扩展；文中也未见多轮优化的完整 token 预算报告。
- **强依赖底层 LLM 能力**：解析、诊断、提案均由 LLM 完成，弱模型会产生噪声反馈或无效更新；实验中使用的是 Gemini-2.5-Pro 这类强模型，结论向弱模型外推的风险未评估。
- **动作空间受限**：仅支持预定义的文本参数与四种图编辑操作，未纳入骨干模型选择、数值超参数，也缺少节点合并、子图生成等更丰富结构操作。
- **对比基线缺失（关键）**：未与 PromptAgent、EvoPrompt、TextGrad 等现有 APO 方法做直接对照，难以证明相对“扁平优化”的实际增量，主要论证依赖“有无 TPGO”的自比较。
- **实验覆盖偏差风险**：
  - GAIA 仅 142 题纯文本子集，结果方差可能较大，且未报告多随机种子重复或置信区间；
  - 消融、稳定性与跨域实验均在单一域（Browser Automation，仅 76 题量级）上完成，代表性有限；
  - 部分表格出现“非单调”结果（如 1 轮迭代在某些域略有下降，MiroFlow 1 轮 GAIA 反而下降至 70.59），文中未做深入解释；
  - 表 1 中 GPT-4.1 的 3D Designing 数值（55.26 → 52.63）在 1 轮出现下降，类似波动缺乏统计显著性说明。
- **评测主观性**：优化过程中的“有效性评分”来自 LLM 生成反馈与子集验证，可能与真实泛化能力存在偏差（虽已用跨域实验部分缓解）。
- **安全与部署限制**：LLM 生成的反馈与提案可能携带模型偏差；优化后的系统不具备形式化安全保证，实际部署需人工监督与场景特定防护。作者明确将其定位为受控实验的研究框架。
- **复现细节**：虽提供了 Prompt 模板（Parser/Reflector/Optimizer）与超参，但未开放代码或数据链接，且优化过程含较多随机性（temperature=1.0 执行、DBSCAN 聚类），复现一致性存疑。

（完）
