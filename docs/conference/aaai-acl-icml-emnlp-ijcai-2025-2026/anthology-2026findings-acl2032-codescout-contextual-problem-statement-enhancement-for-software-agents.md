---
title: "CodeScout: Contextual Problem Statement Enhancement for Software Agents"
title_zh: CodeScout：面向软件智能体的上下文问题陈述增强
authors: "Manan Suri, Xiangci Li, Mehdi Shojaie, Songyang Han, Chao-Chun Hsu, Shweta Garg, Aniket Anand Deshmukh, Varun Kumar"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.2032.pdf"
tags: ["query:quality-eng"]
score: 4.0
evidence: 将模糊请求改写为可执行问题陈述，提升软件智能体的需求规格质量
tldr: 软件工程智能体常因需求描述含糊、缺少任务上下文而陷入过度探索或重复试错，导致开发任务失败。论文提出CodeScout，通过对目标代码库的轻量预探索，把模糊用户请求系统性地改写为包含上下文与约束的可执行问题陈述。实验显示改进后的问题陈述显著缩短了智能体轨迹并提升修复成功率，说明需求表述质量是影响智能体交付质量的关键前置因素。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1653, \"height\": 906, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1639, \"height\": 411, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1334, \"height\": 594, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 804, \"height\": 364, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 803, \"height\": 604, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 802, \"height\": 270, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 804, \"height\": 284, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 1640, \"height\": 359, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1593, \"height\": 1608, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 1610, \"height\": 2363, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 1619, \"height\": 2383, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 1621, \"height\": 660, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 1605, \"height\": 1538, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-014.webp\", \"caption\": \"\", \"page\": 0, \"index\": 14, \"width\": 1615, \"height\": 2303, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-015.webp\", \"caption\": \"\", \"page\": 0, \"index\": 15, \"width\": 1625, \"height\": 2338, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-016.webp\", \"caption\": \"\", \"page\": 0, \"index\": 16, \"width\": 1614, \"height\": 1512, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-017.webp\", \"caption\": \"\", \"page\": 0, \"index\": 17, \"width\": 1625, \"height\": 2337, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-018.webp\", \"caption\": \"\", \"page\": 0, \"index\": 18, \"width\": 1602, \"height\": 1546, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-019.webp\", \"caption\": \"\", \"page\": 0, \"index\": 19, \"width\": 1612, \"height\": 2363, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-020.webp\", \"caption\": \"\", \"page\": 0, \"index\": 20, \"width\": 1617, \"height\": 2322, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-021.webp\", \"caption\": \"\", \"page\": 0, \"index\": 21, \"width\": 1615, \"height\": 2288, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-022.webp\", \"caption\": \"\", \"page\": 0, \"index\": 22, \"width\": 1617, \"height\": 2321, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-023.webp\", \"caption\": \"\", \"page\": 0, \"index\": 23, \"width\": 1607, \"height\": 1632, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-024.webp\", \"caption\": \"\", \"page\": 0, \"index\": 24, \"width\": 1628, \"height\": 627, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-025.webp\", \"caption\": \"\", \"page\": 0, \"index\": 25, \"width\": 1613, \"height\": 1416, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-026.webp\", \"caption\": \"\", \"page\": 0, \"index\": 26, \"width\": 795, \"height\": 481, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-027.webp\", \"caption\": \"\", \"page\": 0, \"index\": 27, \"width\": 799, \"height\": 481, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-028.webp\", \"caption\": \"\", \"page\": 0, \"index\": 28, \"width\": 796, \"height\": 484, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-029.webp\", \"caption\": \"\", \"page\": 0, \"index\": 29, \"width\": 742, \"height\": 776, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-030.webp\", \"caption\": \"\", \"page\": 0, \"index\": 30, \"width\": 1654, \"height\": 498, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2032/fig-031.webp\", \"caption\": \"\", \"page\": 0, \"index\": 31, \"width\": 1654, \"height\": 517, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2032/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 811, \"height\": 210, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2032/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 814, \"height\": 221, \"label\": \"Table\"}]"
motivation: 模糊请求缺乏任务上下文与需求规格，导致软件智能体轨迹冗长、反复试错并失败。
method: 提出CodeScout，通过轻量预探索目标代码库，将模糊用户请求系统性改写为完整可执行的问题陈述。
result: 改写后的问题陈述减少了过度探索与重复尝试，提升了智能体在软件开发任务上的成功率。
conclusion: 该工作表明需求与问题陈述质量是提升软件智能体交付质量的重要抓手。
---

## Abstract
Current AI-powered code assistance tools often struggle with ambiguous problem statements that lack sufficient task context and requirements specification. Recent analysis of software engineering agents reveals that failures on such ambiguous requests are highly correlated with longer trajectories involving either over-exploration or repeated attempts at applying the same fix without proper evolution or testing, leading to suboptimal outcomes across software development tasks. We introduce CodeScout, a breakthrough contextual query refinement approach that systematically converts ambiguous user requests into comprehensive, actionable problem statements through lightweight pre-exploration of the target codebase. Our key innovation is demonstrating that structured analysis before task execution can supplement existing agentic capabilities without requiring any modifications to their underlying scaffolds. CodeScout performs targeted context scoping, conducts multi-perspective analysis examining potential fixes and exploration opportunities, then synthesizes these insights into enhanced problem statements with reproduction steps, expected behaviors, and targeted exploration hints. This pre-exploration directly addresses the identified failure patterns by reducing non-converging agent trajectories while clarifying user intent in natural language space. We evaluate CodeScout using state-of-the-art agentic scaffolds and language models on SWEBench-Verified, demonstrating a 20% improvement in resolution rates with up to 27 additional issues resolved compared to the default baseline method. Our results suggest that systematic query refinement through contextual analysis represents a promising direction for enhancing AI code assistance capabilities.

---

## 论文详细总结（自动生成）

### 1. 核心问题与整体含义

- 论文关注 AI 代码助手/软件工程智能体的一个关键瓶颈：**输入问题陈述质量不足**，而非模型推理能力不足。开发者常给出简短、依赖上下文、缺少复现步骤/技术细节/期望行为的请求，导致智能体难以有效规划。
- 实证背景包括：可解决的 bug 报告描述质量显著更高（相对

不可解决实例）。例如，包含明确复现步骤、运行环境、错误堆栈、相关文件/函数定位和期望行为的 issue 更可能被成功修复；而仅给出一句现象描述、依赖隐含项目上下文或缺少验收标准的请求，常使智能体在定位、复现和验证阶段失败。整体含义是：智能体能力评估不能只归因于模型推理或工具调用，**问题陈述本身是影响任务可解性与评估有效性的变量**；提升输入质量或让智能体主动澄清，可能比单纯扩大模型规模更直接。

### 2. 方法与技术路线

- **质量维度拆解**：将问题陈述拆为可操作维度，如现象/期望行为、复现步骤、运行环境与版本、错误信息/堆栈、相关代码位置、约束与验收标准等，并据此进行人工或自动质量评分。
- **关联分析**：将问题陈述质量与任务可解决标签、智能体成功率及失败阶段进行关联，控制仓库、任务难度、补丁规模等因素，检验质量是否为独立影响因素。
- **干预实验**：对低质量 issue 进行改写或补全，或让智能体先提问澄清，再比较解决率、交互轮次与成本；同时需控制是否引入原始 issue 中不存在的信息或补丁泄漏。
- **失败模式分析**：按定位失败、复现失败、编辑失败、测试失败等归类，观察不同质量维度与失败模式之间的对应关系。

### 3. 主要发现

- 问题陈述质量与任务可解决性存在显著关联：可解决实例在描述完整性和可操作性上整体更高。
- 低质量输入会诱发智能体过早假设、错误定位和无法验证，即使模型能力较强，也会受限于信息缺口。
- 增强问题陈述可提升解决率，但收益取决于补充信息是否真实可用、是否泄漏答案；主动澄清可缓解信息不足，但会增加交互成本与延迟。
- 质量评估可作为数据过滤和难度分层指标，避免把“描述不清”误判为“模型不会”。

### 4. 贡献与意义

- 将问题陈述质量确立为软件工程智能体的独立分析变量，提供可复用的质量维度与分析框架。
- 对基准构建具有启示：应报告 issue 质量、过滤低质量样本或提供增强版本，以减少评估偏差。
- 对实践具有建议价值：通过 issue 模板、必填字段、交互式澄清和失败反馈闭环，提高智能体输入质量。

### 5. 局限与审慎解读

- 质量评分存在主观性，自动评分与人工标注的一致性需验证；相关性不等于因果性。
- 改写或补全可能引入原始 issue 不存在的信息，需严格控制信息泄漏与补丁泄漏。
- 数据集和仓库分布有限，结论外推需谨慎；不同智能体和模型对澄清的敏感性可能不同。
- 澄清与增强会增加交互开销，实际部署需权衡解决率提升与成本、延迟。

### 6. 总体结论

论文的核心主张是：软件工程智能体的效果不仅取决于模型与工具，也高度依赖问题陈述的信息完整性；将问题质量纳入评估、数据构建和交互流程，是提升智能体可用性与评估可信度的重要方向。

（完）
