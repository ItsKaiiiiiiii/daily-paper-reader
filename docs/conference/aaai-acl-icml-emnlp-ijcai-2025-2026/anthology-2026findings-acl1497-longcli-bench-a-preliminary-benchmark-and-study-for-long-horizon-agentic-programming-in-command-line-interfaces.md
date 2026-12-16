---
title: "LongCLI-Bench: A Preliminary Benchmark and Study for Long-horizon Agentic Programming in Command-Line Interfaces"
title_zh: LongCLI-Bench：面向命令行界面长程智能体编程的初步基准与研究
authors: "Yukang Feng, Jianwen Sun, Zelai Yang, Jiaxin Ai, Chuanhao Li, Zizhen Li, Fanrui Zhang, Kang He, Rui Ma, Jifan Lin, Jie Sun, Yang Xiao, Sizhuo Zhou, Wenxiao Wu, Yiming Liu, Pengfei Liu, Shenglin Zhang, Kaipeng Zhang"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.1497.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 面向智能体编程能力的细粒度评测指标与基准
tldr: 现有编程智能体基准任务跨度短、存在GitHub数据污染且缺乏细粒度指标，难以评估真实软件工程所需的长程规划与执行能力。本文从千余份计算机作业与真实工作流中精选20个长程任务，构建命令行界面下的智能体编程基准LongCLI-Bench并提供细粒度评测指标。实验显示现有智能体在长程顺序工程任务上表现明显不足，暴露出规划与执行的系统性短板。该基准为智能体质量评测提供了更贴近实践的任务与度量方式。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1497/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1648, \"height\": 584, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1497/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 783, \"height\": 177, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1497/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 763, \"height\": 510, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1497/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1635, \"height\": 552, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl1497/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1627, \"height\": 330, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1497/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 767, \"height\": 314, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1497/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 797, \"height\": 154, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1497/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 1620, \"height\": 472, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1497/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 796, \"height\": 400, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl1497/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 794, \"height\": 430, \"label\": \"Table\"}]"
motivation: 现有智能体编程基准存在任务跨度短、GitHub数据污染和指标粒度粗的问题，无法评测真实软件工程的长程规划与执行能力。
method: 从千余份课程作业与真实工作流中筛选20个长程任务，构建命令行界面下的智能体编程基准并设计细粒度评测指标。
result: 评测显示当前智能体在长程顺序工程任务上整体表现不足，规划与执行环节存在明显弱点。
conclusion: 该基准填补了长程真实命令行工程任务评测的空白，为智能体质量度量提供更贴近实践的数据与指标。
---

## Abstract
Recent advances in AI-assisted programming have empowered agents to execute complex workflows via command-line interfaces, however, existing benchmarks are limited by short task horizons, data contamination from GitHub scraping, and a lack of fine-grained evaluation metrics, fail to rigorously evaluate the long-horizon planning and execution capabilities essential for realistic software engineering. To address these gaps, we introduce LongCLI-Bench , a comprehensive benchmark designed to evaluate agentic capabilities across long-horizon , realistic, sequential engineering tasks. We curated 20 high-quality, long-horizon tasks from over 1,000 computer science assignments and real-world workflows, covering four engineering categories: from scratch, feature addition, bug fixing, and refactoring. LongCLI-Bench employs a dual-set testing protocol, which measures requirement fulfillment (fail(→)pass) and regression avoidance (pass(→)pass) , and incorporates step-level scoring to pinpoint execution failures. Extensive experiments reveal that even state-of-the-art agents achieve pass rates below 20% in LongCLI-Bench. Step-level analysis further indicates that the majority of tasks stall at less than 30% completion, highlighting that critical failures often occur in the early stages. Although self-correction offers marginal gains, human-agent collaboration through plan injection and interactive guidance yields significantly higher improvements. These results highlight that future research must emphasize the development of synergistic human-agent workflows alongside advances in agents’ planning and execution capabilities to overcome key challenges in long-horizon task performance.

---

## 论文详细总结（自动生成）

# LongCLI-Bench 论文详细总结

## 1. 核心问题与整体含义（研究动机与背景）

- **背景转变**：AI 辅助编程正从"代码生成"转向"自主软件工程"。SWE-agent、OpenHands、Codex、Claude Code 等智能体已能规划架构、导航代码库、管理开发环境、通过命令行界面（CLI）执行多步工作流。
- **现有基准的三大缺陷**：
  1. **任务跨度短**：HumanEval/MBPP 只评估孤立代码片段；SWE-bench 局限于短小、单一类别任务；Terminal-Bench 任务简单、缺乏长程性。
  2. **数据污染**：多数基准从 GitHub 抓取，存在数据泄露风险。
  3. **评估粒度粗**：仅提供二元 pass/fail 反馈，无法定位执行链条的具体断裂点或诊断失败模式。
- **核心问题**：真实软件工程任务本质上是**长程（long-horizon）且具有连续依赖关系**的，现有基准忽视了这种顺序依赖，无法评估智能体维持长期环境上下文、导航复杂互依工作流的能力。
- **论文目标**：提出 LongCLI-Bench——一个覆盖多类别、长程、真实 CLI 环境、具备细粒度评估的基准，以探测智能体在真实软件工程中的规划与执行能力边界。

## 2. 方法论

### 2.1 核心思想
- 从 **958 份计算机科学课程作业（108 门课程）+ 50 个真实工作流**中，经人工筛选与严格验证，最终精选 **20 个高质量长程任务**。
- 设计原则五项：**长程性、污染控制、需求清晰、可解性、环境隔离**。

### 2.2 任务构建流程
1. **数据源与初始代码库**：避免直接挖掘 GitHub；课程作业经人工改写需求（替换变量/函数/文件名与背景故事）以降低检索匹配风险；真实工作流任务全部人工构造，具有强顺序依赖。
2. **需求文档**：明确定义功能目标与入口点规范，避免因入口点模糊导致的假阴性。
3. **环境与解决方案仓库**：在 Docker 容器内并行构建，依赖固化进 Dockerfile，人工解题路径形成"黄金解"仓库验证可解性。
4. **测试套件与评分设计**：测试脚本**仅依据需求文档**编写（而非参考解决方案），防止"把实现烘焙进测试"。
5. **验证与质量控制**：闭环迭代流程——（a）环境搭建中即时修订文档歧义；（b）测试套件验证（F2P 在初始仓库失败、在解仓库通过；P2P 在两者均通过）；（c）专家终审。若三次迭代仍无法满足验证条件则丢弃任务。

### 2.3 双集测试协议与步骤级评分
- **Fail→Pass（F2P）**：验证新需求是否被正确实现。
- **Pass→Pass（P2P）**：验证修改是否破坏既有功能（回归检测）。
- **步骤级评分（Step Score）**：将需求拆分为子任务并编写对应评估脚本，度量完成百分比，精确区分"早期失败"与"接近成功"。
- **通过判定**：仅当某测试集步骤分达到 100% 才计为通过；总 Pass Rate = F2P 与 P2P 同时通过的任务比例。
- **环境状态验证优先**：如通过检查端口监听与日志内容确认服务部署，而非仅验证启动命令是否被写出。

### 2.4 分类体系
- **工程分类（4 类）**：From Scratch（0→1）、Feature Addition（N→N+1）、Bug Fix（No→Yes）、Refactor（A→A′）。
- **领域分类（6 类）**：系统编程、Web 开发、数据工程、机器学习、应用（游戏/仿真）、DevOps。

## 3. 实验设计

### 3.1 数据集 / 基准规模
- **LongCLI-Bench**：20 个任务，平均 **104.0 个文件/任务、15,000+ LoC/任务、专家耗时 1000+ 分钟/任务**；语言覆盖 C、Python、Java、JavaScript。
- **对比基准 Terminal-Bench@2**：89 任务，0.69 文件/任务、227.7 LoC/任务、206.7 分钟专家时间。对比显示 LongCLI-Bench 在文件数、代码量、时间维度上高出一个数量级以上。

### 3.2 对比方法与模型
- **商业 CLI 助手 + 专有模型**：
  - Codex + GPT-5.1-Codex-Max / GPT-5.2-Codex / GPT-5.3-Codex
  - Claude Code + Claude-Sonnet-4.5 / Claude-Opus-4.5 / Claude-Opus-4.6
- **开源框架 + 开源模型**：
  - OpenHands + DeepSeek-V3.1 / GLM-4.6 / Qwen3-235B-A22B
- 共 **9 组智能体-模型对**。

### 3.3 评估指标与协议
- 指标：Pass Rate、Pass@3、F2P Pass、F2P Step Score、P2P Pass、P2P Step Score、执行时间。
- 统一系统提示，**3 次独立运行取平均**。

### 3.4 额外实验设置
- **自校正（Self-Correction）**：多轮迭代（T1→T2→T3），利用前轮测试反馈改进。
- **人机协作**：静态计划注入（Plan）、动态交互引导（Interactive，最多 3 次干预，人类不给代码只给路线图）、以及 Plan & Interactive 组合。

## 4. 资源与算力

- **论文未明确报告**训练或推理所用的 GPU 型号、数量、时长等信息。文中仅记录各智能体-模型对在评测中的**单任务执行时间**（如 GPT-5.3-Codex 平均 8.8 分钟，Qwen3-235B-A22B 平均 30.2 分钟）。
- 任务创建阶段提及大量人工投入（**每个任务平均 40 小时**），但同样未涉及算力规模说明。

## 5. 实验数量与充分性

### 5.1 实验组数
- **主实验**：9 组智能体-模型对 × 20 任务 × 3 次运行（表 2）。
- **步骤级分布分析**：9 组 × 5 个分数区间（表 3）。
- **自校正实验**：多轮迭代曲线（图 4）。
- **人机协作实验**：2 组智能体-模型对（Codex+GPT-5.3-Codex、Claude Code+Claude-Opus-4.6）× 5 种模式（Base、Self-Correction、Plan、Interactive、Plan & Interactive）（表 4）。
- **错误分析**：人工检查 50 条失败轨迹。

### 5.2 充分性与公平性评估
- **优点**：统一系统提示、3 次运行平均、Pass@3 稳定性报告、公开验证流程，实验设计总体客观、可复现。
- **不足**：任务总数仅 20 个，统计效力有限；自校正与人机协作仅覆盖 2 组模型；错误分析样本量（50 条轨迹）相对主实验规模较小；缺乏与其他基准（如 Terminal-Bench）在同一模型上的直接交叉对比实验。

## 6. 主要结论与发现

1. **长程 CLI 编程远未解决**：所有智能体通过率 **<20%**，最高为 Claude-Opus-4.6 的 16.7%（Pass@3 为 25.0%）。
2. **失败集中在早期**：F2P 步骤分分布显示大多数结果落在 **[0, 30%)** 区间（商业模型约 38–52%，OpenHands 约 58–65%），表明关键失败常发生在任务起始阶段；[80, 100) 区间样本极少，体现长程任务的顺序依赖效应。
3. **回归风险突出**：P2P 步骤分普遍 >98%，但 P2P 通过率仅 70.0%–88.3%，说明智能体做非平凡修改时会在约 12%–30% 的任务中破坏既有功能。
4. **自校正收益递减**：T1→T2 提升显著，T2→T3 收益收窄；后期自校正可能扩大变更范围，带来新的回归风险（如 GPT-5.1-Codex-Max P2P 从 T2 的 85% 降至 T3 的 80%）。
5. **人机协作显著优于自校正**：计划注入在通过率与效率上均优于自校正（Claude Code：58.3% vs 55.0%）；交互引导进一步提升（F2P 分数 65.4→67.4）；Plan & Interactive 组合最佳（Claude Code 达 61.7% 通过率），且预注入计划可减少人工干预次数（2.4→2.1）。
6. **三大失败原因**（错误分析）：
   - 弱战略适应导致的重复循环（打补丁→重跑→同样报错→循环至步数耗尽）；
   - 环境接地与验证缺口（将环境问题误判为代码逻辑问题）；
   - 长期不一致与回归（长运行中上下文漂移，遗忘早期约束）。

## 7. 优点

- **污染控制扎实**：避开 GitHub 直接挖掘，采用 CS 课程作业 + 真实工作流双来源，并人工改写需求文档以阻断检索匹配。
- **双集测试 + 步骤级评分**：同时评估需求实现与回归避免，步骤级指标可精确定位执行链条断裂点，优于二元 pass/fail。
- **任务复杂度高**：15,000+ LoC、104 文件、1000+ 分钟专家时间，远超 Terminal-Bench@2，真实探测长程规划与上下文维持能力。
- **四类工程 × 六类领域**的分类体系覆盖软件开发生命周期。
- **严格质量控制**：迭代闭环验证 + 专家终审，三次迭代不通过即丢弃。
- **测试仅依据需求文档编写**，避免实现细节污染测试。
- **人机协作实验设计巧妙**：区分静态计划注入与动态交互引导，并限制干预次数、禁止直接给代码，量化了"规划能力"与"执行能力"两类瓶颈。
- **错误分析具体**：给出可操作的三类失败模式诊断。

## 8. 不足与局限

- **任务规模小**：仅 20 个任务，源于每个任务平均 40 小时的人工构建成本，统计显著性与覆盖面受限。
- **评估指标不完整**：步骤分无法充分衡量代码质量、效率等维度（作者在 Limitations 中自述）。
- **算力信息缺失**：未报告 GPU 型号、数量与运行时长，影响可复现性与成本评估。
- **部分实验覆盖有限**：自校正与人机协作仅覆盖 2 组模型；错误分析仅 50 条轨迹。
- **任务来源偏差风险**：课程作业与真实工作流经人工改写，可能与真实工业任务的分布存在差异；20 个任务的类别/领域分布不均可能引入评估偏差。
- **人机协作实验的人工参与成本未量化**：未报告人类规划者/引导者的技能水平与时间投入，可能影响可迁移性结论。
- **未与 Terminal-Bench 等基准做同模型交叉对比**，仅做统计特征对比（文件数、LoC、时间）。
- **应用限制**：基准面向 CLI 场景，对非 CLI 的 IDE 集成或纯代码生成场景的适用性未讨论。

（完）
