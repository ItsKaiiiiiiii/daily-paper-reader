---
title: "Taming System Complexity: Demystifying Software Engineering Agents in Diagnosing Linux Kernel Faults"
title_zh: 驾驭系统复杂度：解析软件工程智能体在Linux内核缺陷诊断中的表现
authors: "Zhenhao Zhou, Zhuochen Huang, Yike He, Chong Wang, Jiajun Wang, Yijian Wu, Xin Peng, Yiling Lou"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.acl-long.862.pdf"
tags: ["query:quality-eng"]
score: 6.0
evidence: 将缺陷定位作为软件质量保障活动的基准与实证研究
tldr: 缺陷定位是软件质量保障的关键活动，但现有大模型智能体的定位能力多在SWE-bench等基准上验证，在代码规模庞大、可观测性受限的Linux内核中表现未知。本文构建了基于真实内核缺陷的LinuxFLBench基准，并对多种软件工程智能体开展实证评估，分析了系统复杂度对定位效果的影响。结果揭示了当前方法在内核级缺陷定位中的能力边界。工作为软件质量保障实践与智能体评估提供了新的基准视角。
source: ACL-2026-Long
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long862/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 704, \"height\": 386, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long862/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 791, \"height\": 470, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long862/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 553, \"height\": 442, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long862/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1641, \"height\": 618, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long862/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 805, \"height\": 245, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long862/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 806, \"height\": 406, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long862/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 804, \"height\": 354, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long862/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 802, \"height\": 530, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long862/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 626, \"height\": 513, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1644, \"height\": 364, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 950, \"height\": 347, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 795, \"height\": 326, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 838, \"height\": 177, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1042, \"height\": 339, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 608, \"height\": 336, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 796, \"height\": 280, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 800, \"height\": 324, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 1646, \"height\": 203, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 795, \"height\": 164, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 960, \"height\": 601, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 800, \"height\": 560, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 796, \"height\": 210, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-014.webp\", \"caption\": \"\", \"page\": 0, \"index\": 14, \"width\": 1644, \"height\": 197, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long862/table-015.webp\", \"caption\": \"\", \"page\": 0, \"index\": 15, \"width\": 797, \"height\": 136, \"label\": \"Table\"}]"
motivation: 大模型智能体的缺陷定位能力尚未在代码库庞大、可观测性有限的Linux内核场景中得到验证。
method: 基于真实内核缺陷构建LinuxFLBench基准，并对多种软件工程智能体开展缺陷定位实证评估。
result: 刻画了现有智能体在内核级缺陷定位上的表现与受系统复杂度影响的能力边界。
conclusion: 为软件质量保障中的缺陷定位评测提供了更贴近真实复杂系统的基准。
---

## Abstract
The Linux kernel is a critical system, serving as the foundation for numerous systems. Bugs in the Linux kernel can cause serious consequences, affecting billions of users. Fault localization (FL), which aims at identifying the buggy code elements in software, plays an essential role in software quality assurance. While recent LLM agents have achieved promising accuracy in FL on recent benchmarks like SWE-bench, it remains unclear how well these methods perform in the Linux kernel, where FL is much more challenging due to the large-scale code base, limited observability, and diverse impact factors. In this paper, we introduce LinuxFLBench, a FL benchmark constructed from real-world Linux kernel bugs. We conduct an empirical study to assess the performance of state-of-the-art LLM agents on the Linux kernel. Our initial results reveal that existing agents struggle with this task, achieving a best top-1 accuracy of only 41.6% at file level. To address this challenge, we propose LinuxFL+, an enhancement framework designed to improve FL effectiveness of LLM agents for the Linux kernel. LinuxFL+ substantially improves the FL accuracy of all studied agents (e.g., 7.2% - 11.2% accuracy increase) with minimal costs.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：Linux 内核是大量操作系统、服务器和嵌入式系统的基础，其缺陷影响范围极大。缺陷定位（Fault Localization, FL）是软件质量保障和后续修复的前提。
- **核心问题**：现有 LLM 智能体在 SWE-bench 等通用软件基准上表现较好，但在 Linux 内核这类**超大规模代码库、可观测性受限、影响因素多样**的系统中，FL 效果尚不清楚。
- **整体含义**：论文首次系统评估 LLM 智能体在 Linux 内核缺陷定位中的能力边界，并构建专用基准 **LinuxFLBench**，进一步提出无需训练的增强框架 **LinuxFL+**，将“智能体 FL”研究从通用软件推进到复杂系统场景。

## 2. 方法论

### 2.1 核心思想

- 先通过实证研究发现：现有智能体通常能定位到大致模块/目录，但难以在相关文件间精确区分，且对潜在根因探索不足。
- LinuxFL+ 不重新训练模型，而是在已有智能体预测结果基础上，利用**仓库结构信息**和**内核历史知识**扩展候选文件，再统一重排。

### 2.2 关键技术流程

1. **目录感知扩展（Directory-Aware Expansion）**
   - 将初始预测文件所在目录中的所有文件纳入候选。
   - 让 LLM 根据 bug 报告重新选择最可能需修改的文件，保留 top-10。
   - 目的：缓解“相关文件混淆”，在模块内部扩大搜索范围。

2. **潜在原因扩展（Potential Cause Expansion）**
   - **直接假设（Direct Hypothesis）**：提示 LLM 生成多种可能根因、对应修复方案及涉及文件，并按可能性排序。
   - **邮件增强假设（Mail-Augmented Hypothesis）**：从 Linux 内核邮件列表（LKML）构建外部知识库，采用 RAG：
     - 收集含 patch 的邮件，过滤非原子大 patch、外部 URL 和 “bugzilla” 关键词；
     - 分层检索：先限制到与智能体预测文件相关的邮件，再将 bug 报告重写为“行为、潜在原因、期望行为、可能方案”四个维度；
     - 用 BM25 检索 top-10 邮件，并限制邮件时间早于 bug 报告以防数据泄漏；
     - 用检索邮件辅助 LLM 生成更丰富的根因与候选文件。

3. **候选集成与重排（Candidate Integration）**
   - 对每个候选文件 \(f\)，收集其在三种扩展策略中的排名 \(R_{dir}(f)\)、\(R_{direct}(f)\)、\(R_{mail}(f)\)，缺失时排名设为 \(\infty\)。
   - 聚合分数：
     \[
     score(f)=\frac{1}{R_{dir}(f)}+\frac{1}{R_{direct}(f)}+\frac{1}{R_{mail}(f)}
     \]
   - 按分数排序后，再由 LLM 根据文件路径与 bug 报告的语义对应关系进行最终重排。

### 2.3 方法级扩展

- 在文件级定位后，使用仅保留函数签名和注释的“文件骨架”提示 LLM 识别缺陷函数、结构体或其他代码块。

## 3. 实验设计

- **数据集/基准**：LinuxFLBench，包含 250 个真实 Linux 内核 FL 任务。
  - 来源：Kernel.org Bugzilla，截至 2024-12-31；
  - 筛选条件：CLOSED、CODE_FIX、附 patch、仅单文件修改、人工三标注审核；
  - 覆盖 120 个内核版本、16 个产品、66 个组件；
  - 平均代码库约 28,808 个文件、11,492K 行，显著大于 SWE-bench。
- **评估指标**：Recall@1、Recall@5、Recall@10、MRR。
- **对比方法**：
  - LLM 智能体：SWE-Agent、AutoCodeRover、Agentless，主要使用 GPT-4o；
  - IR 基线：BM25、BugLocator、BLUiR、Sentence-BERT；
  - 增强实验：LinuxFL+ 结合 GPT-4o、Qwen3-32B，并在附录中使用 Qwen3-8B/14B、GPT-5 做泛化。
- **实验场景**：
  - 文件级 FL；
  - 方法级 FL；
  - 不同 bug 症状与难度分析；
  - 消融实验：目录扩展、直接假设、邮件增强假设、重排策略；
  - 邮件检索有效性分析；
  - 统计显著性检验。

## 4. 资源与算力

- 文中**未明确报告 GPU 型号、数量、训练时长或总算力**。
- 方法本身不涉及模型训练，主要是调用 GPT-4o、Qwen3 系列、GPT-5 等模型进行推理。
- 报告了推理成本：LinuxFL+ 每任务约 11.8K–15.3K tokens，GPT-4o 下约 **$0.04/任务**；相较智能体基线约低一个数量级。

## 5. 实验数量与充分性

- 实验组数较多，涵盖：
  - 主文件级对比；
  - SWE-bench 与 LinuxFLBench 性能对比；
  - 智能体正确案例交集分析；
  - Easy/Hard 难度分析；
  - LinuxFL+ 主提升实验；
  - 成本分析；
  - 方法级 FL；
  - 症状与难度分析；
  - 多组件消融；
  - 邮件检索分析；
  - 重排策略消融；
  - 多开源 backbone 与 GPT-5 泛化；
  - 统计显著性检验。
- **充分性**：整体较充分，覆盖多智能体、多指标、多模型、消融和统计检验；结论较稳健。
- **公平性注意点**：
  - 主要实验统一使用 GPT-4o，温度设为 0，便于比较；
  - 但 AutoCodeRover 需替换解析器以支持 C，Agentless 需按文件夹分批输入，适配方式可能影响公平性；
  - SWE-bench 对比数据部分引用已有工作，并非全部重跑；
  - 其他 backbone 的泛化实验仅随机抽取 50 个任务，规模有限。

## 6. 主要结论与发现

- 现有 LLM 智能体在 Linux 内核 FL 上表现明显低于通用软件：
  - 最佳 SWE-Agent 文件级 Recall@1 仅 **0.416**，MRR **0.476**；
  - 相比 SWE-bench 出现显著下降，正文称 recall 下降超过 0.15。
- IR 方法整体弱于智能体，最佳 BLUiR MRR 仅 0.321。
- 失败主因：
  - **相关文件混淆**：能定位大致模块，但难区分目录内相关文件；
  - **潜在原因探索不足**：过早聚焦少数显眼原因，遗漏真实根因。
- 性能问题、启动失败等语义模糊症状上表现尤其差；缺少显式文件线索时 MRR 约下降 50%。
- LinuxFL+ 对所有智能体均有提升：
  - GPT-4o 下 top-1 提升约 **7.2–11.2 个百分点**；
  - Recall@10 提升约 **18.4–24.8 个百分点**；
  - Qwen3-32B 下 top-1 提升约 **5.2–6.4 个百分点**；
  - 方法级 FL 也有一致提升，但绝对水平仍较低。
- 消融显示三种扩展策略互补；邮件增强优于纯直接假设；LLM 重排优于 BM25 重排。
- 在 GPT-5 等更强模型上，LinuxFL+ 仍能带来提升，说明其具有互补性而非仅补偿弱模型。

## 7. 优点

- **基准价值高**：LinuxFLBench 面向真实内核缺陷，覆盖多版本、多产品、多组件，规模与复杂度显著高于 SWE-bench。
- **实证深入**：不仅报告指标，还分析症状、难度、失败模式和智能体互补性。
- **方法通用且低成本**：LinuxFL+ 是后处理增强框架，可叠加到不同智能体，无需训练，推理成本低。
- **多策略互补**：目录结构、模型内在知识、LKML 外部知识三者结合，消融和 Venn 分析支持其互补性。
- **评估较全面**：包含文件级、方法级、多 backbone、消融、重排、邮件检索和统计显著性检验。
- **防泄漏意识**

- **防泄漏意识**：邮件检索严格限定邮件时间早于 bug 报告提交时间；过滤含外部 URL、非原子大 patch 及 “bugzilla” 关键词的邮件，降低修复信息与标签泄漏风险；数据构建经人工三重审核，并明确说明温度设为 0 等复现设置。

## 8. 局限与不足

- **基准来源与筛选偏窄**：250 个任务全部来自 Kernel.org Bugzilla，且仅保留 CLOSED、附 patch、**单文件修改**的报告。多文件缺陷、跨子系统缺陷、syzkaller 自动报告、邮件列表直接报告的缺陷未覆盖，可能导致难度分布与真实内核缺陷生态存在偏差。
- **语言与文件类型单一**：仅面向 C 源码文件，未覆盖 Kconfig、设备树、构建脚本、头文件宏展开等内核中同样常见的缺陷载体。
- **方法级定位绝对水平仍低**：方法级 FL 虽有一致提升，但绝对 Recall/MRR 仍不理想；且依赖“文件骨架”（仅保留签名与注释）的提示构造，函数粒度界定、内联函数、宏定义等会影响识别效果。
- **流水线较长、工程复杂度上升**：LinuxFL+ 需多轮 LLM 调用（目录筛选、直接假设、邮件增强假设、最终重排、方法级识别）。尽管单任务 token 成本低，但延迟、调用次数与系统集成成本高于单次智能体调用。
- **泛化验证规模有限**：其他 backbone（Qwen3-8B/14B、GPT-5）仅随机抽取 50 个任务；未验证方法向其他大型 C 项目（如 BSD 内核、大型驱动框架）的可迁移性。
- **基线适配的公平性隐忧**：AutoCodeRover 需替换解析器以支持 C，Agentless 需按文件夹分批输入，这些工程适配可能影响与原始报告的严格可比性；部分 SWE-bench 对比数据引用已有工作而非全部重跑。
- **检索器能力受限**：邮件检索仍采用 BM25，语义匹配能力有限；且依赖 LKML 历史数据，对较新缺陷或未进入邮件列表的问题可能失效。
- **统计与复现细节**：未报告硬件/算力环境；温度设为 0 仍无法完全消除 LLM 非确定性，多次运行的方差与置信区间在正文中呈现较简略。

## 9. 可改进方向

- **扩展基准维度**：纳入多文件修复、syzkaller/CVE 报告、邮件列表来源缺陷，增加非 C 文件与跨子系统任务，构建难度分层更细的评测集。
- **升级检索与知识源**：以稠密检索或混合检索替代 BM25；引入 commit 历史、代码调用图、维护者信息、子系统 MAINTAINERS 映射等结构化知识。
- **深化定位粒度**：从文件级、方法级进一步推进到语句级/块级，结合静态分析、污点分析、内核日志与动态执行轨迹。
- **压缩流水线成本**：合并多阶段提示、用小模型蒸馏重排器，或缓存目录/邮件检索结果以降低延迟。
- **探索可训练方案**：在 LinuxFLBench 上微调小模型或训练专用重排器，与免训练框架形成互补。
- **更严谨的评测协议**：统一智能体适配方式、报告多次运行方差与置信区间、公开完整提示与检索配置。

## 10. 对研究与实践的启示

- **对研究者**：通用软件基准（如 SWE-bench）上的智能体 FL 结论不能直接外推到超大规模系统代码库；领域感知的基准构建与后处理增强是必要环节。
- **对实践者**：LinuxFL+ 可作为“即插即用”的后处理插件叠加到现有智能体上，无需训练、成本低，适合在真实内核缺陷排查中快速提升候选文件召回。
- **对基准建设**：防泄漏设计（时间约束、关键词过滤）、人工多重审核、以及症状/难度/组件多维分析，是构建可信系统级 FL 基准的关键实践。
- **对智能体设计**：单纯扩大上下文或增加推理步数不足以解决“相关文件混淆”与“根因探索不足”，需要显式引入仓库结构与历史知识等外部信号。

（完）
