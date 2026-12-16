---
title: "From Laboratory to Real-World Applications: Benchmarking Agentic Code Reasoning at the Repository Level"
title_zh: 从实验室到真实应用：仓库级智能体代码推理基准评测
authors: "Jia Li, Yuxin Su, Michael R. Lyu"
date: 2026-07-01
pdf: "https://aclanthology.org/2026.acl-long.399.pdf"
tags: ["query:quality-eng"]
score: 7.0
evidence: 面向智能体代码推理的白盒诊断基准与细粒度评估指标
tldr: 现有代码推理评测多在孤立代码片段与黑盒打分之间摇摆，难以诊断智能体在真实仓库级任务中的能力缺陷。论文提出RepoReason白盒诊断基准，以溯因断言验证为核心，通过执行驱动的变异框架让环境充当语义预言机生成真值，并结合动态程序切片建立细粒度诊断体系。实验给出可归因的能力剖面，说明该基准能更可靠地度量智能体代码推理质量并定位失败来源。
source: ACL-2026-Long
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long399/fig-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1657, \"height\": 679, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long399/fig-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 1644, \"height\": 579, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long399/fig-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 762, \"height\": 509, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long399/fig-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 1645, \"height\": 546, \"label\": \"Figure\"}, {\"url\": \"assets/figures/acl-2026-long/anthology-2026acl-long399/fig-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 1675, \"height\": 337, \"label\": \"Figure\"}]"
tables_json: "[{\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-001.webp\", \"caption\": \"\", \"page\": 0, \"index\": 1, \"width\": 1641, \"height\": 499, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-002.webp\", \"caption\": \"\", \"page\": 0, \"index\": 2, \"width\": 823, \"height\": 341, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-003.webp\", \"caption\": \"\", \"page\": 0, \"index\": 3, \"width\": 812, \"height\": 319, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-004.webp\", \"caption\": \"\", \"page\": 0, \"index\": 4, \"width\": 820, \"height\": 336, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-005.webp\", \"caption\": \"\", \"page\": 0, \"index\": 5, \"width\": 820, \"height\": 889, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-006.webp\", \"caption\": \"\", \"page\": 0, \"index\": 6, \"width\": 817, \"height\": 248, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-007.webp\", \"caption\": \"\", \"page\": 0, \"index\": 7, \"width\": 827, \"height\": 494, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-008.webp\", \"caption\": \"\", \"page\": 0, \"index\": 8, \"width\": 818, \"height\": 248, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-009.webp\", \"caption\": \"\", \"page\": 0, \"index\": 9, \"width\": 803, \"height\": 578, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-010.webp\", \"caption\": \"\", \"page\": 0, \"index\": 10, \"width\": 797, \"height\": 414, \"label\": \"Table\"}, {\"url\": \"assets/tables/acl-2026-long/anthology-2026acl-long399/table-011.webp\", \"caption\": \"\", \"page\": 0, \"index\": 11, \"width\": 817, \"height\": 454, \"label\": \"Table\"}]"
motivation: 现有基准局限于孤立代码片段或黑盒打分，无法诊断智能体在真实仓库级推理中的能力缺陷。
method: 提出以溯因断言验证为核心的白盒基准，采用执行驱动变异生成真值并借助动态程序切片进行细粒度诊断。
result: 构建了可消除记忆化、保留真实逻辑深度的诊断体系，并量化了智能体在仓库级推理上的能力表现。
conclusion: 该基准为智能体代码推理提供了可归因、可复现的细粒度质量评估手段。
---

## Abstract
As large language models (LLMs) evolve into autonomous agents, evaluating repository-level reasoning, the ability to maintain logical consistency across massive, real-world, interdependent file systems, has become critical. Current benchmarks typically fluctuate between isolated code snippets and black-box evaluations. We present RepoReason, a white-box diagnostic benchmark centered on abductive assertion verification. To eliminate memorization while preserving authentic logical depth, we implement an execution-driven mutation framework that utilizes the environment as a semantic oracle to regenerate ground-truth states. Furthermore, we establish a fine-grained diagnostic system using dynamic program slicing, quantifying reasoning via three orthogonal metrics: ESV (reading load), MCL (simulation depth), and DFI (integration width). Comprehensive evaluations of frontier models (e.g., Claude-4.5-Sonnet, DeepSeek-v3.1-Terminus) reveal a prevalent aggregation deficit, where integration width serves as the primary cognitive bottleneck. Our findings provide granular white-box insights for optimizing the next generation of agentic software engineering.

---

## 论文详细总结（自动生成）

## 1. 论文的核心问题与整体含义

- **研究背景**：随着 LLM 演化为自主软件智能体，核心能力要求已从“孤立代码片段内的局部执行推理”转向“在大型、跨文件、相互依赖的仓库中保持逻辑一致性”，即论文定义的 **Repository-Level Reasoning（仓库级推理）**。
- **现有评测的缺口**：
  - 函数级基准（如 CRUXEval、REval）偏“实验室环境”，缺少跨文件依赖与真实架构上下文。
  - SWE-bench 等仓库级基准偏“黑盒评测”，只判断问题是否解决，难以解释智能体为何失败。
- **论文整体含义**：提出 **RepoReason**，一个面向仓库级代码推理的**白盒诊断基准**。它不以代码生成为核心，而是要求模型回答“给定仓库的复杂执行历史，当前系统状态是什么”，从而把核心逻辑推理与格式、缩进、API 名称幻觉等表层语法噪声分离。
- **核心任务范式**：**Abductive Assertion Verification（溯因断言验证）**。将单元测试断言中的真值遮蔽，要求模型通过跨文件阅读、执行模拟和状态追踪，推断满足断言的唯一逻辑值。

## 2. 论文提出的方法论

- **核心思想**：以单元测试断言作为“语义锚点”，通过遮蔽断言真值构造填空式推理任务；利用真实代码执行生成真值，避免记忆化；再用动态程序切片量化推理难度与认知瓶颈。
- **五阶段构建流水线**：
  1. **仓库筛选与整理**：选择成熟、活跃维护、以纯 Python 为主的仓库；排除 NumPy、Pandas、PyTorch 等大量 C/C++/Cython 扩展库，以保证 `sys.settrace` 可做行级追踪。
  2. **基于执行轨迹的结构过滤**：用 `sys.settrace()` 收集函数调用、调用栈深度、跨文件依赖、执行行等轨迹；以加权复杂度分数筛选高逻辑深度测试。公式为：
     - `Score = (Nfiles/4×0.1) + (Nfuncs/15×0.2) + (Ncalls/30×0.5) + (D/4×0.2)`
     - 其中调用次数权重最高（50%），深度 20%，函数数 20%，文件数 10%；主要保留 `Score ≥ 0.30` 的测试，过滤约 13% 的琐碎测试。
  3. **执行驱动变异引擎（EDME）**：应对预训练记忆化。
     - 使用教师 LLM 同时做“视觉变异”（变量重命名、控制流重构、去注释）和“逻辑变异”（修改常量、输入数据、参数），但严格保留原 API 调用序列。
     - 将原断言替换为 `print(f"DEBUG_RESULT: {expr}")` 探针，实际执行变异后的测试，捕获运行时真值。
     - 再根据捕获值和原始断言风格重建断言，确保 `is` 与 `==`、`Rational(a,b)` 与浮点等风格一致。
     - 严格验证门：可执行性、断言有效性、API 调用序列保持；任一失败则丢弃或重试。
  4. **确定性值协议（DVP）**：过滤不确定答案。
     - **语义确定性漏斗**：排除对象地址、时间戳、UUID、随机性、外部状态、多解语义（如 `x > 10`）、近似浮点比较等。
     - **形态确定性漏斗**：答案优先级为字面量 > 全局常量 > 稳定属性访问 > 参数可解析构造器 > 符号库复杂表达式；拒绝纯变量引用、动态函数调用、`*args/**kwargs` 等。
     - 对变量引用可使用 LLM 变量解析器展开，但结果需重新通过两个漏斗。
  5. **白盒诊断评估**：基于动态程序切片计算三个正交认知指标。
- **三个认知指标**：
  - **ESV（Effective Sliced Volume，阅读负载）**：切片中相关函数/方法的唯一源码行数，衡量需要阅读的因果相关代码量。
  - **MCL（Mutation Chain Length，模拟深度）**：动态切片中因果相关语句按执行频率加权的状态更新步数，衡量状态追踪难度。
  - **DFI（Dependency Fan-in，集成宽度）**：切片中“被读取但未在切片内重新赋值”的独立上游变量数，衡量需要同时整合的信息源数量。
- **评测方式**：使用 OpenHands 0.60.0 的 **ReadOnlyAgent**，仅允许文件探索与代码阅读，不允许修改仓库；模型需通过 `finish` 工具输出唯一答案表达式。

## 3. 实验设计

- **Benchmark / 数据集**：
  - 从 7 个主流 Python 仓库构建：`cachetools`、`toolz`、`yarl`、`networkx`、`jinja2`、`attrs`、`sympy`。
  - 仓库规模约 **1.2k 至 775k+ LoC**；总样本 **N=2492**。
  - 难度划分：Easy `N=1009`、Medium `N=838`、Hard `N=645`；难度由独立 LLM（GPT-5.2）在生成阶段按结构化提示标注。
- **对比方法 / 模型**：
  - Claude 家族：`claude-sonnet-4.5`
  - GPT 家族：`gpt-5.2`
  - DeepSeek 家族：`deepseek-v3.1-terminus`
  - Kimi 家族：`Kimi-K2`
  - Qwen 家族：`qwen3-coder-480b-a35b`
- **推理配置**：温度设为 0，最大生成长度 `max_tokens=8192`；沙盒执行超时 1800 秒。
- **对比基准**：论文表 1 将 RepoReason 与 HumanEval、MBPP、ClassEval、CRUXEval、REval、CORE、SWE-bench 比较，强调其在仓库级规模、断言验证范式和全局白盒诊断深度上的差异。
- **分析维度**：
  - 总体与分难度准确率；
  - 分仓库准确率；
  - ESV、MCL、DFI 三个认知指标上的性能曲线；
  - Pearson 相关与偏相关分析；
  - 消融实验：EDME 与结构过滤；
  - 温度敏感性实验；
  - 调用深度限制影响分析；
  - 高 DFI 失败案例研究（Jinja2、NetworkX）。

## 4. 资源与算力

- 论文**未明确报告**训练或推理所使用的 GPU 型号、数量、训练时长或总计算成本。
- 可确认的计算相关设置包括：
  - 评测平台：OpenHands 0.60.0，ReadOnlyAgent；
  - 推理温度 0，`max_tokens=8192`；
  - 沙盒执行超时 1800 秒；
  - EDME 中单次变异请求最大 token 16384，单次执行超时 180 秒，最大重试 3 次；
  - 使用 GPT-5.2 作为教师模型进行变异生成和难度标注。
- 因此，若需复现或评估成本，论文提供的算力信息不足。

## 5. 实验数量与充分性

- **实验规模**：
  - 主实验覆盖 **5 个前沿模型 × 7 个仓库 × 3 个难度层级**，共 2492 个任务实例。
  - 进行了分仓库、分难度、分认知指标的性能分析。
  - 进行了相关性分析、偏相关分析。
  - 进行了 **2 组消融实验**：EDME 消融、结构过滤消融。
  - 进行了温度敏感性实验（Claude-Sonnet-4.5，T=0 与 T=1.0）。
  - 进行了 trace depth 限制影响分析（depth=3 vs. 无限制）。
  - 提供了两个高 DFI 失败案例研究。
- **充分性评价**：
  - **较充分之处**：多模型、多仓库、多难度、多指标分析较系统；消融实验验证了防记忆化和结构过滤的有效性；温度敏感性实验说明主要结论不是解码随机性造成的。
  - **仍需谨慎之处**：
    - 仅覆盖 Python 和 7 个仓库，仓库数量与语言范围有限。
    - 评测使用单一 agent 框架 ReadOnlyAgent，结论对其他 agent 架构的泛化性未验证。
    - 难度标注依赖 LLM，虽由独立模型完成，但仍可能引入标注偏差。
    - 任务来源于已有测试套件，逻辑深度受原测试质量限制。
    - 指标相关性分析中部分相关系数绝对值较小，DFI 偏相关为 `r=-0.127`，虽显著但效应量有限。
  - **公平性**：所有模型使用统一 OpenHands ReadOnlyAgent、温度 0、相同最大生成长度与超时设置，评测流程较一致；但不同模型版本、工具调用能力与上下文窗口差异仍可能影响结果。

## 6. 论文的主要结论与发现

- **总体性能**：
  - Claude-Sonnet-4.5 总体准确率最高：**66.98%**；Easy 80.27%、Medium 66.79%、Hard 47.39%。
  - DeepSeek-v3.1-Terminus 次之：**60.96%**。
  - GPT-5.2：56.86%；Kimi-K2：54.74%；Qwen3-Coder-480B：50.56%。
  - 所有模型从 Easy 到 Hard 均明显下降。
- **仓库差异**：
  - `cachetools`、`toolz` 等显式算法模式表现较好，平均约 78%–82%。
  - `attrs`、`jinja2` 等隐式元编程逻辑存在明显模型分化。
  - `sympy`、`networkx` 是主要推理上限；SymPy 的符号推理尤其困难。
- **认知瓶颈**：
  - 准确率随 ESV、MCL、DFI 增大而系统性下降。
  - **DFI 是主要认知瓶颈**：当独立上游信息源超过 20 个时，多数模型准确率低于 40%。
  - ESV 存在“**悬崖效应**”：因果相关代码超过约 **600 LoC** 后性能急剧下降。
  - MCL 超过约 **100 个执行步骤**后，逻辑一致性显著退化。
  - 偏相关分析显示，在控制 ESV 和 MCL 后，DFI 仍与准确率显著负相关（`r=-0.127, p<10^-9`），而 ESV、MCL 的偏相关不再显著。
- **模型认知画像**：
  - DeepSeek-v3.1 对高 DFI 最稳健（DFI 相关 `-0.157`），整体较均衡。
  - Claude-4.5 在模拟深度上较强，但多源集成较脆弱（DFI 相关 `-0.225`）。
  - Qwen3-Coder 对上下文体积较稳健（ESV 相关 `-0.148`），但状态追踪一致性落后。
  - GPT-5.2 在三个维度上整体最脆弱。
- **失败机制**：
  - 高 DFI 案例显示“**部分集成后断裂**”：智能体先处理前几层信息，随后随着独立信息源增多而遗漏最终约束。
  - 例如 Jinja2 的 `groupby` 默认值案例中，模型理解了默认参数但遗漏排序合并逻辑；NetworkX 案例中模型构建了图并枚举路径，却遗漏 `cutoff=2` 约束。
- **消融结论**：
  - 不使用 EDME 时 DeepSeek 准确率为 73.15%，启用后降至 60.96%，成对记忆率约 10.71%，说明变异有效削弱记忆化。
  - 结构过滤后平均 ESV 从 327.6 升至 393.6（+20.1%），MCL 从 85.3 升至 93.9（+10.1%），DFI 从 6.0 升至 8.3（+38.3%），说明过滤确实提升了任务认知复杂度。

## 7. 优点

- **任务范式有创新性**：从“代码生成/输出预测”转向“溯因断言验证”，将核心逻辑推理与表层语法噪声解耦，失败更能反映真实推理缺陷。
- **防记忆化设计较扎实**：执行驱动变异 + 语义预言机 + 运行时真值重建，避免直接使用可能已被预训练记忆的公开测试答案。
- **白盒诊断能力强**：不仅给总分，还通过动态程序切片给出 ESV、MCL、DFI 三个可解释指标，能定位“阅读过载、状态追踪不足、信息聚合缺陷”等不同瓶颈。
- **基准构建流程严谨**：包含仓库筛选、结构过滤、确定性值协议、严格验证门、API 调用序列保持等多层防护。
- **实验分析较全面**：覆盖多模型、多仓库、分难度、相关性、偏相关、消融、温度敏感性和案例研究，结论有统计与机制证据支撑。
- **可复现性意识较强**：附录详细给出变异超参数、验证标准、指标计算流程、提示模板和案例。

## 8. 不足与局限

- **语言与仓库覆盖有限**：仅 Python，且只有 7 个仓库；对 Java、C++、Rust 等语言和更多真实项目泛化性未知。
- **任务深度受原始测试限制**：推理深度部分取决于原仓库测试套件复杂度；论文也承认可通过对抗性测试生成扩充测试池。
- **仅评测只读推理**：ReadOnlyAgent 隔离了代码编辑与规划能力，适合诊断推理，但不能直接代表端到端软件工程智能体能力。
- **单一 agent 框架**：所有模型统一使用 OpenHands ReadOnlyAgent，未验证不同工具调用策略、上下文管理策略下的结论稳定性。
- **LLM 参与数据构造**：变异生成、变量解析和难度标注均使用 LLM；尽管真值来自实际执行，仍可能引入模型偏差或风格偏差。
- **指标效应量有限**：DFI 偏相关系数为 `-0.127`，虽统计显著，但解释力有限；三个指标在真实代码中仍存在数值相关性。
- **调用深度限制**：轨迹提取使用 `max_call_depth=3`，虽然论文论证其提升信噪比，但仍可能遗漏深层调用链中的部分语义依赖。
- **计算成本与资源信息缺失**：未报告 GPU 型号、数量、训练/推理总时长，不利于复现成本评估。
- **应用限制**：RepoReason 是诊断型基准，不等同于完整 SWE 任务评测

，也不直接衡量代码修复、测试生成、多轮规划与工具协作能力；其结论更适合理解为“仓库级逻辑推理能力画像”，而非端到端软件工程能力排名。
- **评测污染风险未被完全消除**：EDME 变异能削弱记忆化，但仓库本身、API 语义和部分测试模式仍可能被预训练覆盖；约 10.71% 的成对记忆率是间接证据，不能证明零污染。
- **难度标签与认知指标可能非正交**：LLM 难度标注与 ESV、MCL、DFI 可能存在共线性；论文用偏相关缓解，但因果解释仍需谨慎。
- **统计报告有限**：部分分析未报告置信区间、效应量或多次运行方差；温度设为 0 也不能完全消除服务端非确定性。
- **可扩展性受限**：动态追踪依赖 `sys.settrace`，对 C 扩展、异步/多线程、插件化框架和大型 monorepo 的可扩展性有限；基准维护与更新成本较高。
- **诊断到改进之间仍有距离**：白盒指标能定位高 DFI、高 ESV 等瓶颈，但论文未给出针对性的干预策略、训练方法或 agent 设计改进方案。

## 9. 综合定位与适用场景

- **基准定位**：RepoReason 是“仓库级逻辑推理的白盒诊断基准”，与 SWE-bench 类端到端修复基准互补，而非替代。
- **适用场景**：
  - 评估 LLM/agent 的跨文件代码理解、执行模拟与状态追踪能力；
  - 分析模型失败究竟来自阅读过载、状态追踪不足还是多源信息整合缺陷；
  - 模型选型、agent 上下文管理策略研究、工具调用策略消融。
- **不适用场景**：
  - 直接替代端到端软件工程任务评测；
  - 跨语言工程能力评估；
  - 生产环境代码正确性或安全性保证。
- **主要贡献**：将“仓库级推理”从黑盒解决率拆解为可度量、可解释的认知维度，为后续 agent 设计与训练提供诊断信号。

## 10. 可复现性与开放问题

- **可复现性**：论文对变异超参数、验证门、指标计算、提示模板和案例给出较详细说明，具备较强复现基础；但需固定仓库快照、OpenHands 版本、教师模型版本及执行环境。
- **开放问题**：
  - 扩展到 Java、C++、Rust 等多语言仓库；
  - 覆盖异步、多线程、动态依赖与 C 扩展场景；
  - 验证不同 agent 框架、上下文窗口和工具策略下的结论稳定性；
  - 引入对抗性测试生成以突破原始测试套件的逻辑深度上限；
  - 将 ESV、MCL、DFI 等诊断指标转化为训练信号或 agent 干预策略；
  - 进一步验证指标与真实软件工程任务表现之间的因果联系。

（完）
