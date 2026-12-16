---
title: "GitTaskBench: A Benchmark for Code Agents Solving Real-World Tasks Through Code Repository Leveraging"
title_zh: GitTaskBench：代码智能体利用代码仓库解决真实任务的基准
authors: "Ziyi Ni, Huacan Wang, Shuo Zhang, Shuo Lu, Ziyang He, WangYou, Zhenheng Tang, Sen Hu, Bo Li, Chen Hu, Binxing Jiao, Daxin Jiang, Yuntao Du, Pin Lyu"
date: 2026-03-17
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40533/44494"
tags: ["query:quality-eng"]
score: 6.0
evidence: 用于评估代码智能体任务质量与成本的基准及alpha-value指标
tldr: 现有代码智能体评测多局限于从零编写代码，难以反映利用大规模代码仓库完成真实工作流任务的能力。本文提出GitTaskBench，覆盖7种模态与7个领域的54个真实任务，每个任务配备相关仓库与人工整理的自动化评测装置。除执行与任务成功率外，作者还提出alpha-value指标，将成功率、token成本等因素整合为经济收益度量。该基准揭示了代码智能体在真实仓库场景下的能力边界，为智能体质量与经济性评估提供了统一尺度。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有代码智能体评测多局限于从零写代码，缺少对利用大规模代码仓库完成真实工作流任务的系统评估。
method: 提出GitTaskBench，包含54个真实任务与仓库级自动化评测装置，并设计alpha-value指标整合成功率与token成本。
result: 基准覆盖7种模态与7个领域，揭示了代码智能体在真实仓库场景中的能力与经济性表现。
conclusion: 为代码智能体的质量与经济收益评估提供了贴近真实开发流程的评测基础。
---

## Abstract
Beyond scratch coding, exploiting large-scale code repositories (e.g., GitHub) for practical tasks is vital in real-world software development, yet current benchmarks rarely evaluate code agents in such authentic, workflow-driven scenarios. 
To bridge this gap, we introduce GitTaskBench, a benchmark designed to systematically assess this capability via 54 realistic tasks across 7 modalities and 7 domains. 
Each task pairs a relevant repository with an automated, human-curated evaluation harness specifying practical success criteria. Beyond measuring execution and task success, we also propose the alpha-value metric to quantify the economic benefit of agent performance, which integrates task success rates, token cost, and average developer salaries. Experiments across three state-of-the-art agent frameworks with multiple advanced LLMs show that leveraging code repositories for complex task solving remains challenging: even the best-performing system, OpenHands+Claude 3.7, solves only 48.15% of tasks. Error analysis attributes over half of failures to seemingly mundane yet critical steps like environment setup and dependency resolution, highlighting the need for more robust workflow management and increased timeout preparedness.
By releasing GitTaskBench, we aim to drive progress and attention toward repository-aware code reasoning, execution, and deployment---moving agents closer to solving complex, end-to-end real-world tasks.

---

## 论文详细总结（自动生成）

# GitTaskBench 论文总结

> **说明**：提供的 PDF 提取文本实际为 AAAI 网站的反机器人验证页面（Anubis Proof-of-Work 拦截页），并非论文正文。因此以下总结主要基于元数据中的摘要（Abstract）与 TL;DR 信息，无法获取正文中的细节（如具体算力、详细实验表格等），相关部分会明确标注“未明确说明”。

---

## 1. 核心问题与整体含义（研究动机与背景）

- **研究动机**：当前代码智能体（code agents）评测多局限于“从零编写代码”（scratch coding）的设定，即给定函数签名或简短描述，让智能体写出代码。
- **现实缺口**：真实软件工程中，开发者大量工作是**复用、理解、适配已有的代码仓库**（如 GitHub 上的开源项目），完成依赖解析、环境配置、代码修改、测试运行等端到端工作流任务。
- **核心问题**：现有 benchmark 很少在**真实、工作流驱动**的场景下系统评估代码智能体利用大规模代码仓库完成任务的能力。
- **整体含义**：论文旨在填补这一空白，提出贴近真实开发流程的仓库级评测基准，并同时关注“质量”（任务成功率）与“经济性”（成本）两个维度，推动智能体从“会写代码”走向“能完成端到端真实任务”。

---

## 2. 方法论

### 核心思想
- 构建 **GitTaskBench**：一个面向“利用代码仓库解决真实任务”的系统性评测基准。
- 每个任务由三要素组成：
  1. **真实任务描述**（workflow 驱动的实际需求）；
  2. **配套的相关代码仓库**（供智能体检索、复用、修改）；
  3. **人工整理的自动化评测装置（evaluation harness）**，明确可量化的成功判据。

### 关键技术细节
- **任务覆盖**：54 个真实任务，横跨 **7 种模态**（modalities）与 **7 个领域**（domains），体现多模态、多领域的广度。
- **自动化评测**：通过人工设计的自动化 harness 对任务成功与否进行判定，避免纯人工评估的可扩展性问题。
- **alpha-value 指标**：
  - 将**任务成功率**、**token 成本**与**平均开发者薪资**整合为统一的**经济收益度量**。
  - 直观含义：衡量智能体完成任务所节省的（或等效的）人力成本与所消耗的推理 token 成本之间的经济权衡，使“智能体性能”与“经济性”可在同一尺度下比较。
- **错误分析框架**：对失败案例进行分类归因，识别关键失败环节（如环境配置、依赖解析等）。

> 注：因正文缺失，alpha-value 的具体数学公式、harness 的技术实现细节无法从给定文本中获取。

---

## 3. 实验设计

- **数据集 / 场景**：GitTaskBench 本身即为论文提出的 benchmark，包含 **54 个真实任务**，覆盖 **7 种模态、7 个领域**；每个任务配有相关代码仓库与自动化评测装置。
- **对比方法**：
  - **3 个最先进的智能体框架**（state-of-the-art agent frameworks）；
  - 每个框架搭配**多个先进 LLM** 进行实验。
  - 摘要中明确点名的最佳组合为 **OpenHands + Claude 3.7**（其余框架与模型名称因正文缺失未列出）。
- **评价指标**：执行成功率、任务成功率，以及作者提出的 **alpha-value** 经济收益指标。
- **错误分析**：对失败案例进行归因分析，统计各类失败原因占比。

---

## 4. 资源与算力

- 给定文本中**未明确说明**训练或评测所使用的 GPU 型号、数量、训练时长等算力信息。
- 从任务性质推断，本工作属于**评测型 benchmark 论文**（非模型训练），主要算力消耗应为智能体推理调用 LLM API 的 token 成本；但具体调用规模、预算与硬件环境需查阅论文正文确认。

---

## 5. 实验数量与充分性

- **实验规模（基于可得信息）**：
  - 3 个智能体框架 × 多个 LLM 的组合评测；
  - 54 个任务 × 7 模态 × 7 领域的覆盖；
  - 1 组错误归因分析；
  - 摘要中未提及消融实验、跨任务难度分层分析或人工基线对比等细节。
- **充分性评估**：
  - **优点**：任务数量（54）与领域/模态覆盖具有一定广度，且采用自动化 harness 保证评测可复现；多框架 × 多模型交叉验证增强了结论的稳健性。
  - **局限**：仅从摘要无法确认是否包含**人类开发者基线**、**任务难度分级**、**统计显著性检验**或**alpha-value 的敏感性分析**；任务数量相对较小（54），在细粒度领域统计上可能存在方差；不同 LLM 的 token 成本受 API 定价波动影响，经济性比较的公平性需要正文进一步论证。
- **客观性与公平性**：自动化、人工整理的评测装置有助于减少主观偏差；但仓库选择、任务设计由作者团队人工完成，可能存在**选择偏差**（如偏向某些仓库类型或任务模式）。

---

## 6. 主要结论与发现

- **核心发现 1**：即使是最佳系统 **OpenHands + Claude 3.7**，也仅解决 **48.15%** 的任务，说明“利用代码仓库完成真实任务”对当前代码智能体仍是显著挑战。
- **核心发现 2**：错误分析显示，**超过一半的失败**源于看似平凡但关键的步骤——**环境配置（environment setup）** 与 **依赖解析（dependency resolution）**。
- **核心发现 3**：当前智能体在**工作流管理**（workflow management）与**超时鲁棒性**（timeout preparedness）方面存在明显短板。
- **方法论贡献**：提出 **alpha-value** 指标，将成功率与 token 成本、开发者薪资结合，为智能体的**质量—经济性**联合评估提供统一尺度。
- **总体结论**：GitTaskBench 为仓库感知的代码推理、执行与部署提供了贴近真实开发流程的评测基础，呼吁社区更多关注端到端真实任务能力。

---

## 7. 优点

- **问题定位精准**：直击现有 benchmark 与真实软件工程工作流之间的鸿沟，将评测重心从“从零写代码”转向“仓库复用与工作流完成”。
- **多模态、多领域覆盖**：54 个任务覆盖 7 模态与 7 领域，比单一代码生成任务更具代表性与挑战性。
- **自动化评测装置**：人工整理 + 自动化 harness 的设计兼顾了任务真实性与评测可扩展性、可复现性。
- **经济性视角创新**：alpha-value 指标将 token 成本与人力薪资纳入统一框架，超越单纯的准确率评估，具有实践意义。
- **错误分析有洞察**：明确指出失败集中在环境配置与依赖解析等“平凡但关键”的环节，对后续智能体设计（如更强的环境管理、超时机制）具有直接指导价值。
- **公开基准**：承诺发布 GitTaskBench，有利于社区复现与持续迭代。

---

## 8. 不足与局限

- **信息可得性限制**：本次提取文本为反机器人页面，正文缺失，导致算力细节、公式定义、完整实验表格、基线设置等无法核实。
- **任务规模有限**：54 个任务对于细分领域（7 领域 × 7 模态）而言，平均每领域任务数较少，统计结论的稳健性可能受限。
- **选择偏差风险**：任务与仓库由作者人工挑选与整理，可能偏向特定类型的仓库或任务模式，未必能完全代表 GitHub 上真实任务的分布。
- **经济性指标的假设依赖**：alpha-value 依赖“平均开发者薪资”与 token 定价等外部参数，这些参数随地区、时间变化，指标的可比性与稳定性需谨慎解读。
- **评测范围**：仅评测了 3 个框架 × 多个 LLM 的组合，未涵盖更多新兴框架或专门针对仓库理解的智能体；且未提及人类开发者基线，难以判断 48.15% 成功率的相对水平。
- **应用限制**：基准聚焦代码仓库利用任务，结论向非代码类智能体任务的外推需谨慎；自动化 harness 对任务成功判据的定义可能无法覆盖所有“实用成功”的边界情形。
- **超时与成本设定**：摘要提到“超时准备不足”是失败原因之一，但超时阈值等评测设定本身可能影响成功率，存在评测参数敏感性风险。

---

（完）
