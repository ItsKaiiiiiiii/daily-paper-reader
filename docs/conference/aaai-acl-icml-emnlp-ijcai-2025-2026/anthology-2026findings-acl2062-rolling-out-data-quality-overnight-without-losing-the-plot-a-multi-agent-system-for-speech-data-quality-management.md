---
title: "Rolling Out Data Quality Overnight, without losing the plot: A Multi-Agent System for Speech Data Quality Management"
title_zh: 一夜之间落地数据质量：面向语音数据质量管理的多智能体系统
authors: "Rishabh Kumar, Abhinav Painuli, Chriss Philip Saji, Devesh Soni, Amrith Krishna, Ganesh Ramakrishnan"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.findings-acl.2062.pdf"
tags: ["query:quality-eng"]
score: 5.0
evidence: 将需求编译为校验工作流的智能体化质量管理流水线
tldr: 构建大规模语音数据集时的质量管理至关重要，但现有验证流水线脆弱、领域性强且高度依赖专家。本文提出SpeechQM-Agent，一个自然语言驱动的智能体框架，将用户需求编译为依赖感知的DAG工作流，覆盖音频、转写与元数据校验，并由中心规划LLM强制前置条件、支持运行时重规划。实验显示该框架降低了人工流水线工程成本，并提升了在异构供应商格式与多语言场景下的鲁棒性。作者同时发布了SpeechQM-Dataset，为以智能体实现数据质量保障流程提供了实践路径。
source: ACL-2026-Findings
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2062/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1539, \"height\": 881, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2062/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1609, \"height\": 389, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2062/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 750, \"height\": 448, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2062/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 766, \"height\": 349, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2062/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1589, \"height\": 967, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2062/fig-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 1571, \"height\": 492, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2062/fig-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 789, \"height\": 528, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2062/fig-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 540, \"height\": 211, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-findings/anthology-2026findings-acl2062/fig-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 766, \"height\": 416, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1609, \"height\": 865, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 787, \"height\": 292, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 799, \"height\": 264, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 676, \"height\": 237, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 685, \"height\": 241, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 802, \"height\": 210, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 803, \"height\": 445, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 500, \"height\": 326, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 795, \"height\": 1661, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 801, \"height\": 579, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 1620, \"height\": 451, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-012.webp\", \"caption\": \"\", \"page\": 0, \"index\": 12, \"width\": 1086, \"height\": 282, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-013.webp\", \"caption\": \"\", \"page\": 0, \"index\": 13, \"width\": 1627, \"height\": 692, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-014.webp\", \"caption\": \"\", \"page\": 0, \"index\": 14, \"width\": 596, \"height\": 245, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-findings/anthology-2026findings-acl2062/table-015.webp\", \"caption\": \"\", \"page\": 0, \"index\": 15, \"width\": 1613, \"height\": 359, \"label\": \"Table\"}]"
motivation: 大规模语音数据集的质量管理至关重要，但现有验证流水线脆弱、领域性强且高度依赖专家经验。
method: 提出SpeechQM-Agent，将自然语言需求编译为依赖感知的DAG工作流，调用模块化工具校验音频、转写与元数据，并由规划LLM支持运行时重规划。
result: 框架降低了人工流水线工程成本，并在异构供应商格式与多语言场景下提升了鲁棒性。
conclusion: 展示了以多智能体方式实现数据质量保障流程的可行性与可扩展性。
---

## Abstract
Quality management when creating large-scale speech datasets is essential for building reliable downstream models, yet verification pipelines are often brittle, domain-specific, and expertise-intensive. We introduce SpeechQM-Agent , a natural language-driven agentic framework that compiles user requirements into dependency-aware DAG workflows over modular tools for audio, transcript, and metadata verification. A central planner LLM enforces prerequisites and supports execution-time replanning (e.g., re-running failed steps or swapping tools), reducing manual pipeline engineering and improving robustness across heterogeneous vendor formats and multilingual settings. We also release SpeechQM-Dataset , a multilingual benchmark with controlled, vendor-inspired quality artifacts spanning 24 verification tasks. Across experiments, SpeechQM-Agent attains 80-90% agreement with expert verification while requiring <20% of the cost and time of manual QC, and we further validate transfer to real vendor-supplied corpora. Planner LLM comparisons highlight fidelity-efficiency trade-offs.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：大规模语音数据集的质量管理（DQM）是下游 ASR/TTS 模型可靠性的关键，但现有验证流水线通常**脆弱、领域特定、依赖专家经验**，且难以应对异构供应商格式、多语言/低资源场景和系统性流水线伪影。
- **核心问题**：用户往往用自然语言提出质量需求（如“检查音频是否能正常播放、是否清晰、内容属于什么领域”），但这类需求隐含多步任务与前置依赖（采样率检查、损坏检测、VAD 静音分析、转写、领域分类等），非专家难以配置，专家也耗时。
- **整体含义**：论文提出 **SpeechQM-Agent**，将自然语言需求编译为**依赖感知的 DAG 工作流**，在模块化音频/转写/元数据验证工具上执行，并由中心规划 LLM 强制前置条件、支持运行时重规划；同时发布 **SpeechQM-Dataset**，一个带受控、供应商启发式质量伪影的多语言基准，覆盖 24 项验证任务。目标是让语音数据质量管理从手工流水线工程转向**可执行、可审计、可扩展的智能体验证系统**。

## 2. 方法论

- **核心思想**：LLM 负责语义理解与定性判断，外围编排框架负责工作流纪律：动作生成、依赖解析、工具路由、执行监控、重试和结构化报告。系统不是单一预测器，而是可执行、可审计的验证系统。
- **任务解析与动作生成**：
  - 输入自然语言请求 \(q\)，中心规划 LLM 将其分解为结构化动作列表 \(A=\{a_i\}_{i=1}^n\)，每个动作对应原子质量检查，如 `CheckSampleRate`、`DetectAudioCorruption`、`ValidateTranscript`。
  - 形式化表示为 \(A \leftarrow \text{PlannerLLM}_\theta(q)\)。
  - 结合词汇映射（如“VAD”→静音检查）与语义提示推断隐含动作；轻量规则验证器检查硬约束，例如请求提到 silence/VAD 但动作列表缺失时自动补全。
- **节点生成与依赖图构建**：
  - 动作列表进一步转为可执行节点 \(V=\{v_1,\dots,v_n\}\)，每个节点是离散验证子任务。
  - 节点间依赖构成有向无环图 \(G=(V,E)\)，边表示依赖与执行顺序；采用拓扑排序保证前置任务先执行，并支持依赖感知并行。
  - 流程可概括为 \(C(V)\Rightarrow \text{TopologicalSort}\Rightarrow G\)。
  - 论文强调以代码/图结构表达工作流关系，以支持并行、顺序和条件逻辑；实际执行按拓扑序与依赖并行调度。
- **工具合成与检索**：
  - 每个节点关联可执行工具 \(T_i\)。
  - 工具集 \(T=T_{\text{gen}}\cup T_{\text{lib}}\)：\(T_{\text{gen}}\) 为按需由 LLM 动态合成的工具/函数；\(T_{\text{lib}}\) 为预定义工具库（论文称用 GPT-4o 预生成），在合成失败或低置信时使用。
  - 工具失败或验证不通过时可替换工具或重跑。
- **执行与监控**：
  - 监控代理用独立 LLM 跟踪各节点执行状态；若输出为空或异常，重试 \(T_i\) 最多 \(r\) 次。
  - 完整性约束可写为：\(\forall v_i\in V,\ \exists \hat{y}_i\neq\emptyset \ \lor\ \text{fail}(v_i)\)。
  - 失败节点自动重试或升级人工检查。
- **输出聚合**：所有节点输出聚合为结构化报告与可视化 Dashboard，支持检查质量指标、错误分布和执行日志，便于人工审核与下游筛选。
- **数据创建管线**：SpeechQM-Dataset 采用五阶段 QC-aware 合成流程：
  1. 提示驱动对话生成；
  2. 跨语言翻译（面向低资源/Indic 语言）；
  3. 元数据提取与概率扰动（标签插入、token 交换、稀有词注入，阈值参数 \(\alpha\)）；
  4. 说话人归因与 TTS 合成（控制口音、性别、韵律等）；
  5. 后验验证与结构化导出（`.json/.xml` + 音频）。
  - 多阶段使用 LLM-as-a-Judge 做过滤与一致性检查。
- **验证任务体系**：24 项任务分为 **QC1 音频与元数据验证（11 项）** 和 **QC2 转写与内容验证（13 项）**，覆盖文件格式、损坏、采样率、静音、上采样、说话人数量/时长/复用、语言识别、音文对齐、时间戳分割、脚本一致性、语码混合、MoE WER/CER、CTC、LLM 评分、转写归一化、音译一致性、字素/词汇覆盖、领域分类、内容重复等。

## 3. 实验设计

- **基准数据集**：
  - **SpeechQM-Dataset**：QC-aware 合成语音-文本基准，主要从英语多轮对话生成后翻译为印地语（Devanagari），包含 11 个领域、55 个场景、110 名说话人、15.51 小时印地语语音、19 种母语背景；说话人人口统计参考 LAHAJA，但内容替换为合成数据以避免泄漏。
  - 数据按错误复杂度分层：**QC1/2-1**（单一变换）、**QC1/2-2**（随机成对变换）、**QC1/2-3**（三个及以上变换）。
  - 子集设计包括 Vendor A（音频 QC1 变换）、Vendor B（转写 QC2 变换）、Vendor C（混合缺陷）、Vendor D（LLM+TTS 合成数据）。
- **真实场景数据**：
  - 12,000 小时多供应商语音语料，覆盖印地语、阿萨姆语、马拉地语等 8 种 Indic 语言；其中 6,000 小时完成详细验证。
  - 下游 ASR 实验使用 **Bhashini** 随机子集、SpeechQM-Agent 策展子集，以及 **Shrutilipi** 半自动人工参与策展数据。
  - 领域分类泛化实验使用 **IndicVoice** 验证子集 500 条话语，做 zero-shot 与 7-shot 评估。
- **对比方法/基线**：
  - **Human Annotation baseline**：5 名标注者随机 10% 采样模拟人工验证。
  - **Single-Agent**：解析查询后顺序执行全部验证任务，无显式分解/依赖建模。
  - **Multi-Agent without central LLM**：并行处理子任务，但无中心规划器和依赖图。
  - **Full SpeechQM-Agent**：含中心 LLM 规划与依赖感知编排。
  - **Planner LLM 变体**：GPT-4o/GPT-4o-mini、GPT-4.1/GPT-4.1-mini、DeepSeek-R1-distill、LLaMA-3.3-70B、LLaMA-3.1-8B 等（正文与表格命名略有差异）。
- **评估指标**：执行准确率、幻觉率、运行时间、成本效率、与专家验证一致性、WER/CER、CTC、LLM-as-a-Judge 分数、领域分类准确率等。
- **实验组大致包括**：
  - QC1/QC2 各子任务上的多模型验证；
  - Planner LLM 在 QC1/QC2 指令上的准确率与时间对比；
  - QC2-1/2/3 不同错误复杂度下的准确率与幻觉率；
  - Agentic 系统 vs 静态流水线 vs 人工验证的准确率-时间对比；
  - 下游 ASR WER 对比；
  - 真实 12,000 小时多供应商审计；
  - IndicVoice zero-shot/7-shot 领域分类；
  - 案例研究与指标覆盖分析。

## 4. 资源与算力

-
