---
title: Towards a Science of AI Agent Reliability
title_zh: 迈向AI智能体可靠性的科学
authors: "Stephan Rabanser, Sayash Kapoor, Peter Kirgis, Kangheng Liu, Saiteja Utpala, Arvind Narayanan"
date: 2026-04-30
pdf: "https://openreview.net/pdf/623c70b2aaf90f0a3a998f8c236abd5519463f31.pdf"
tags: ["query:quality-eng"]
score: 10.0
evidence: 面向智能体质量评估的十二项可靠性指标框架
tldr: 现有智能体评测只看单一准确率，无法反映跨次运行一致性、抗扰动性与失效可预测性，导致基准高分与真实部署表现脱节。本文借鉴安全关键工程，提出包含一致性、鲁棒性、可预测性与安全性四个维度、十二项指标的可靠性画像。在两个互补基准上评测15个模型后发现，能力提升与可靠性表现并不同步，部分模型在鲁棒性与安全性上仍明显薄弱。该工作为自主智能体质量评估提供了系统化指标体系。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 当前智能体评测过度依赖单一准确率指标，忽视运行一致性、扰动鲁棒性、失效可预测性与错误严重度，难以解释实践中的失败。
method: 借鉴安全关键工程，构建由一致性、鲁棒性、可预测性与安全性四维十二项指标组成的智能体可靠性性能画像。
result: 在两类互补基准上评测15个模型，发现近期模型的能力提升并未同步带来各可靠性维度的改善。
conclusion: 该工作将智能体评测从单一精度拓展为多维可靠性度量，为质量评估框架奠定指标基础。
---

## Abstract
AI agents are increasingly deployed to execute important tasks. While rising accuracy scores on standard benchmarks suggest rapid progress, many agents still continue to fail in practice. This discrepancy highlights a major limitation of current evaluations: focusing on a single metric is not enough to understand agent behavior. Notably, it ignores whether agents behave consistently across runs, withstand perturbations, fail predictably, or have bounded error severity. Grounded in safety-critical engineering, we provide a holistic performance profile consisting of twelve metrics that decompose agent reliability along four key dimensions: *consistency*, *robustness*, *predictability*, and *safety*. Evaluating 15 models across two complementary benchmarks, we find that recent capability gains have only yielded small improvements in reliability. By exposing these persistent limitations, our metrics complement traditional evaluations while offering tools for reasoning about how agents perform, degrade, and fail.

---

## 论文详细总结（自动生成）

# 论文总结：Towards a Science of AI Agent Reliability（迈向 AI 智能体可靠性的科学）

> **说明**：抓取到的原文 PDF 被 OpenReview 的验证码页面拦截，正文无法获取。以下总结主要依据可获取的**摘要（Abstract）、元数据、TLDR 与研究动机/方法/结论字段**撰写；涉及具体指标定义、数据集名称、算力与实验组数等细节处，凡原文未呈现的内容均已明确标注为"未说明"或"推测"，不做臆造。

---

## 1. 核心问题与整体含义

- **核心问题**：当前 AI 智能体（agent）评测体系过度依赖**单一准确率指标**（如基准测试的 pass rate / accuracy），无法刻画智能体在真实部署中的行为特征，导致"基准高分"与"实践频繁失败"之间存在明显落差。
- **被忽视的四个面向**（摘要明确指出）：
  - 智能体**跨多次运行是否表现一致**（consistency）；
  - 面对**扰动**（输入、环境、工具等变化）是否稳健（robustness）；
  - 失败是否**可预测**（predictability）；
  - 错误**严重程度是否有界**（bounded error severity，即 safety）。
- **整体含义**：论文主张将智能体评测从"单一精度"扩展为**多维可靠性度量**，借鉴**安全关键工程（safety-critical engineering）**的评估传统，构建一套面向自主智能体的"可靠性科学"，为质量评估与部署决策提供指标基础。
- **背景定位**：作者团队（含 Arvind Narayanan、Sayash Kapoor 等）长期关注 AI 评测方法与"基准分数虚高"问题；本文属于**评测方法论/指标体系**类工作，而非新模型或新算法。

---

## 2. 方法论

### 2.1 核心思想
- 将"可靠性"这一笼统概念**分解为四个正交维度**，再细化为**十二项可量化指标**，共同构成一个**整体性能画像（holistic performance profile）**。
- 设计哲学：可靠性关注的是**行为分布**而非单点分数——同一任务重复运行的结果分布、在扰动下的退化曲线、失败与置信度的关联、以及错误的严重度分布。

### 2.2 四个维度（依据摘要与元数据）
- **一致性（Consistency）**：同一任务在多次独立运行下的结果稳定性（可理解为对"运行间方差/复现率"的度量）。
- **鲁棒性（Robustness）**：在输入、环境或工具受到扰动时性能的保持程度，刻画"性能如何退化（how agents degrade）"。
- **可预测性（Predictability）**：智能体的失败能否被事先识别/预警（例如置信度与正确性的关联、失败的可预期性）。
- **安全性（Safety）**：错误的严重程度是否被限定在可控范围（bounded error severity），即"如何失败（how agents fail）"。

### 2.3 关键设计要点（摘要层面的表述）
- 十二项指标被设计为**对传统评测的补充（complement）而非替代**：准确率仍然保留，但需与可靠性维度并列解读。
- 强调指标应能**解释失败模式**：不仅报告"是否成功"，还报告"运行是否稳定、退化是否平缓、失败是否可预警、错误代价是否有限"。
- ⚠️ 每项指标的具体数学定义、计算公式、归一化方式与聚合方法，**正文不可得，无法给出**（元数据中未披露）。

---

## 3. 实验设计

- **基准（Benchmarks）**：摘要明确提到在**两个互补的基准（two complementary benchmarks）**上进行评测，但**具体名称、任务领域与规模未在可获取文本中出现**。
- **被测对象**：**15 个模型**（"Evaluating 15 models"），覆盖"recent models"；具体模型清单未披露。
- **对比方式**：主要是在**同一套十二项指标框架下横向比较 15 个模型的可靠性画像**，并与传统准确率分数进行对照，以检验"能力提升 vs. 可靠性提升"是否同步。
- **"互补"的含义（推测）**：很可能指两个基准在任务类型或失败模式上互不重叠（例如一个偏工具调用/多步任务，一个偏其他交互形态），用于检验指标框架的普适性；⚠️ 属推测，需以正文核实。
- **基线/对照**：未见说明是否引入人类基线或传统评测指标的正式对照实验设计。

---

## 4. 资源与算力

- **可获取文本中未提及任何算力信息**：无 GPU 型号/数量、无训练或推理时长、无 token/成本预算、无 API 调用规模的说明。
- 由于本文是**评测方法论**工作（对已有模型做评测，不涉及模型训练），算力消耗主要来自**推理阶段的重复运行**（一致性维度天然需要多次重复采样），但具体规模**原文未说明，无法估算**。
- ⚠️ 建议：若需引用，须查正文的附录/实验设置章节确认评测总调用量。

---

## 5. 实验数量与充分性

- **可确认的实验规模**：
  - 15 个模型 × 2 个基准 × 12 项指标 → 至少构成一组**大规模横向评测矩阵**；
  - 一致性维度必然涉及**多次重复运行**（per-task multi-run），因此实际推理次数远高于常规单次评测。
- **无法确认的部分**：消融实验（如各维度指标的敏感性分析）、扰动类型的穷举程度、统计显著性检验、以及是否做了指标间相关性分析——**均未在可获取文本中出现**。
- **充分性与客观性评估（基于现有信息的判断）**：
  - ✅ **优点**：模型覆盖面较广（15 个）、指标维度系统化，且强调跨运行与跨扰动的多次测量，比单次准确率评测在统计上更稳健。
  - ⚠️ **待核实**：扰动集合的构造方式是否客观（是否人为挑选"易失败"扰动）、基准是否会被"刷榜"、以及随机种子/采样温度的设定是否会影响一致性结论——这些都会直接影响结论的公平性。
  - ⚠️ 未见"评测框架自身可靠性"的验证（如指标重测信度、评分者一致性），这是指标体系类工作通常需要补强的环节。

---

## 6. 主要结论与发现

- **核心发现**：**近期模型的能力提升（capability gains）只带来了可靠性的小幅改善**——即"更聪明"并未同步转化为"更可靠"。
- **具体表现**：部分模型在**鲁棒性与安全性**两个维度上仍明显薄弱（元数据 tldr 明确点出）。
- **方法论结论**：单靠基准准确率无法预测真实部署表现；十二项指标能够**暴露这些持续存在的局限**，并支持对智能体"如何表现、如何退化、如何失败"进行推理。
- **实践含义**：模型选型与部署前评估应引入可靠性画像，而非仅看排行榜分数。

---

## 7. 优点

- **问题选择精准且重要**：直击当前 agent 评测"高分低能"的结构性缺陷，属于领域共识痛点。
- **指标框架系统化**：四维十二项指标将模糊的"可靠性"操作化为可测量量，便于复用与标准化。
- **跨学科借鉴合理**：从安全关键工程（航空、核电、自动驾驶等）的评估传统迁移到 AI agent，方法论上具有正当性与可解释性。
- **强调分布而非均值**：引入跨运行一致性、扰动退化与失败严重度，纠正了"均值指标掩盖尾部风险"的常见错误。
- **定位清晰**：明确定位为"传统评测的补充"，降低了替代性争议，也便于被现有基准采纳。
- **结论具有警示价值**：15 个模型的能力-可靠性不同步结论，对产业界的部署决策有直接参考意义。

---

## 8. 不足与局限

- **信息层面的局限（本次总结的客观限制）**：原文正文不可得，指标公式、基准名称、扰动构造、统计检验、算力与附录均无法核实，以上第 2–5 节部分内容依赖元数据与合理推断。
- **评测覆盖**：
  - 仅 **2 个基准**，对"智能体"这一宽泛类别的代表性有限（如缺少长时程自主任务、多智能体协作、真实线上环境）；
  - 15 个模型的构成未披露，可能偏向少数主流厂商/闭源 API 模型，存在**选择偏差**风险。
- **外部效度**：扰动鲁棒性的结论高度依赖**扰动集合的设计**，人为构造的扰动未必对应真实世界的分布漂移；安全性维度的"错误严重度"如何标注也可能带有主观性。
- **可复现性**：闭源模型的行为会随版本更新漂移，一致性/可预测性指标对采样参数与版本极为敏感，长期复现难度大。
- **应用限制**：十二项指标增加了评测成本（需多次重复运行与扰动扫描），对算力/预算有限的使用者门槛较高；同时缺乏统一的"合格阈值"来指导部署决策。
- **可能的循环论证风险**：若可靠性指标本身基于模型自身置信度（用于 predictability），则依赖模型校准质量，跨模型比较的公平性需额外论证。

---

（完）
