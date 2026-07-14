# 第 10 讲：Advanced Topics in Theorem Proving

> 日期：2025-04-14  
> 讲者：Sean Welleck（Carnegie Mellon University）  
> 幻灯片：[PDF](../slides/10_advanced_theorem_proving.pdf)  
> 录像：[YouTube](https://www.youtube.com/live/Gy5Nm17l9oo)
> 补充依据：Lecture 10 课堂录像 ASR；口述内容已按课件术语校正，不作逐字稿使用。  
> 阅读顺序：正文按讲授推进与课件页序组织；截图就近对应当前知识点。

第 9 讲建立了 autoformalization、检索与形式证明的基本组件；本讲进一步追问这些组件怎样覆盖更长、更开放、甚至研究级的数学工作。主线从交替推理与证明，到低层自动化和真实文献环境，强调系统分层而非单一模型万能。

## 0. 阅读前需要掌握的分层证明概念

- **Informal proof / draft**：用自然语言说明总体思路，允许省略常规步骤；它适合人类阅读，但不能直接交给 kernel。
- **Formal proof**：每个定义、类型和推导步骤都符合 proof assistant 规则的证明代码。
- **Thought–tactic pair**：模型先生成一段不可验证的自然语言计划，再生成一条可由 Lean 执行的 tactic。两者作用不同，不能把 thought 当作证明证据。
- **Sketch / hole**：formal sketch 已经写出证明骨架，但保留若干待填目标（hole）。低层自动 prover 的任务是逐个关闭这些目标。
- **ATP（Automated Theorem Prover）**：在给定逻辑和 premises 中自动搜索证明的程序；它与使用自然语言生成的 LLM 不同。
- **Hammer**：连接交互式 proof assistant 与 ATP 的工具链，负责选择 premises、翻译逻辑、调用 ATP，并把结果重建回原证明系统。
- **Proof reconstruction**：把外部 ATP 的证明重新构造成 Lean kernel 可检查的 proof term。外部 prover 声称成功但重建失败，不能记为 Lean 证明成功。
- **In-file / cross-file context**：目标所需定义位于当前文件前文或其他项目文件。研究项目中的新符号通常不在模型预训练知识中，必须从项目上下文读取或检索。
- **Expert iteration**：当前模型先通过搜索产生成功轨迹，再以这些经验证轨迹重新训练模型，重复迭代。它与固定数据集上的一次 SFT 不同。

本讲的共同设计原则是把不同粒度交给不同模块：自然语言 planner 决定证明结构，retriever 找项目知识，LLM 生成 tactic，hammer 填机械步骤，Lean kernel 只承担最终可信检查。

## 1. 主题：连接 informal 与 formal 数学

自然语言数学灵活、资料丰富、适合表达直觉，但难以自动检查；形式数学像源代码，statement 和 proof 可编译检查，却要求每一步完全明确并熟悉 proof assistant。二者之间的 **informal-formal gap** 是 AI 辅助数学落地的主要障碍。

![形式数学把规格与证明写成可检查的源代码式对象](../images/lecture_10/slide_p005.png)

*图 1：第 5 页。形式系统要求先写 specification，再写能通过 kernel 的 proof；其严格性带来自动验证，也使自然语言直觉不能直接作为可执行证明。*

![Informal 思路与 Formal Proof 之间的表达鸿沟](../images/lecture_10/01_informal_formal_gap.png)

*图 2：课件第 22 页（展示页编号 13）。人类直觉和草图不能直接编译；formal proof 要显式写出每个推理步骤，并依赖对形式系统和库的深入理解。*

本讲介绍三条桥梁：

1. 让 formal prover 在每个 tactic 前生成 informal thought：Lean-STaR；
2. 让高层 informal proof 指导低层自动证明：Draft-Sketch-Prove 与 LeanHammer；
3. 让模型处理真实研究项目中的长上下文：miniCTX 与 LLMLean。

![本讲用 informal thought、自动 prover 与研究上下文三条路径连接两侧](../images/lecture_10/slide_p053.png)

*图 3：第 53 页。三条路径分别处理高层计划、形式 proof hole 和项目知识定位；它们是互补组件，而不是三个互斥的端到端模型。*

形式化的价值不仅是防幻觉。Mathlib 已超过百万行、数百名贡献者；自动检查使大项目能够拆分协作、即时反馈并信任合并结果。

形式系统为 AI 提供 verifier，AI 则可能降低形式化劳动。真正难点不是语法翻译，而是把“显然”“类似可得”等压缩表达展开，并找到当前项目中已有定义与 lemma。

![形式数学为 AI 提供可验证反馈，也用高难 theorem 测量推理](../images/lecture_10/slide_p015.png)

*图 4：第 15 页。proof checker 能过滤错误并产生学习信号；同时从简单等式到研究定理的跨度，使形式数学成为可分级的推理环境。*

## 2. Lean-STaR：交替思考与证明

### 2.1 传统神经 theorem prover

要看清 Lean-STaR 的改进，先回顾传统神经证明器通常怎样直接从当前 goal 预测 tactic。这个基线暴露了语言层计划与形式层执行彼此脱节的问题。

从现有 formal proof 抽取 `(proof state, next tactic)`，训练：

\[
p_\theta(y\mid x),
\]

其中 `x` 是 local context + goal，`y` 是 tactic。推理时做 best-first search，候选 tactic 经 Lean 执行后产生新 state。

![传统神经 theorem prover 从 proof state 直接预测下一 tactic](../images/lecture_10/slide_p032.png)

*图 5：第 32 页。训练数据来自已有 proof 的 state-tactic 对，推理时由 best-first search 组合候选；Lean-STaR 正是在这个基线上增加 thought。*

只训练 formal code 可能学不到产生代码所需的高层数学意图。Lean-STaR 改为：

\[
p_\theta(\text{thought},\text{tactic}\mid\text{state}).
\]

thought 是模型先写出的自然语言计划，例如说明当前应调用哪条 lemma、为何该变换会减少子目标；它为候选生成提供额外计算 token，但不具有证明效力。随后的 tactic 才会被 Lean 执行并精确验证。

### 2.2 初始化与 Expert Iteration

交替机制需要一个能产生初始成功轨迹的起点，并需要把搜索所得经验稳定地写回模型。这里说明数据初始化与 Expert Iteration 如何共同启动这一闭环。

流程分两阶段：

1. **Initialization**：构造初始 thought-tactic 数据，让模型学会交替格式；
2. **Reinforcement / expert iteration**：用模型采样证明，只收集成功 proof 中的 `(state, thought, tactic)`，重新训练，再生成更强证明，循环迭代。

搜索中一个难点是 `(thought, tactic)` 组合不容易用传统 tactic log-prob 评分。Lean-STaR 使用新的采样策略获得完整候选，再以 Lean 成功作为训练过滤信号。

![Lean-STaR 的 best-first search 评分问题](../images/lecture_10/slide_p040.png)

*图 6：第 40 页。候选由 informal thought 和 formal tactic 组成；只按 tactic token likelihood 排序，无法判断计划是否让 proof state 更接近可解。*

初始化阶段从形式证明生成/蒸馏对应 thought；随后搜索成功的 thought–tactic 轨迹被加入训练集，反复 expert iteration。thought 帮助计划 lemma、解释 state 和选择策略，Lean 则过滤无效 tactic。随着搜索预算增加，带 thought 的模型收益更明显，说明它提高了候选排序或分支多样性，而不只是输出更长。

![Lean-STaR 从成功证明中迭代学习 Thought 与 Tactic](../images/lecture_10/02_lean_star.png)

*图 7：课件 PDF 第 42 页。模型收集成功 proof 中的 `(state, thought, tactic)`，重新训练后继续生成证明；形式验证负责筛选，informal thought 负责扩展搜索。*

### 2.3 结果与解释

性能变化只有与对照设置一起看才有解释力：增益究竟来自更多采样、自然语言草稿，还是迭代学习？下面用结果和消融回答这一问题。

miniF2F 是把中学竞赛数学题形式化为 Lean/Metamath/Isabelle 等语言的证明基准；每题给定 formal statement，指标通常是预算内是否找到 kernel 接受的证明。在该论文的 miniF2F 实验中，加入 thought 后的 7B 模型比同实验中的起始 checkpoint 解出更多定理，继续做 expert iteration 后 proof success 再提高。更有解释力的消融是：增加候选/搜索预算时，thought–tactic 模型的成功率曲线上升幅度大于只生成 tactic 的对照。该结果支持“thought 改变了候选分布或分支多样性”，但不能单独证明自然语言 thought 忠实描述了模型内部推理；还需控制输出 token 数和总计算量，排除仅仅生成更久的影响。

课件同时提醒：formal code 的可验证性并不自动教会模型“为什么做这步”。后来的 DeepSeek-Prover、Kimina Prover 广泛采用 informal thought，延续了这一方向。

![Lean-STaR 在固定 benchmark 上比较直接 tactic、agent 与 thought-tactic 训练](../images/lecture_10/slide_p045.png)

*图 8：第 45 页。结果页用于确认交替 thought-tactic 加 expert iteration 的增益；比较时仍要固定候选数、token 和搜索预算。*

## 3. Draft-Sketch-Prove（DSP）

高层证明可以快速指出结构，低层 prover 擅长填机械细节。DSP 将两者组合：

1. **Draft**：给 informal theorem `x_I`，人或 LLM 生成 informal proof `y_I`；
2. **Sketch**：结合 formal theorem `x_F` 与 draft，LLM 生成含空洞的 formal sketch `z_F`；
3. **Prove**：Sledgehammer 一类自动 prover 填空，得到完整 formal proof `y_F`。

形式上：

\[
y_I\sim p(\cdot\mid x_I),\quad
z_F\sim p(\cdot\mid x_F,x_I,y_I),\quad
y_F=f(x_F,z_F).
\]

![Draft-Sketch-Prove 三阶段](../images/lecture_10/slide_p061.png)

*图 9：第 61 页。先产生自然语言 draft，再翻成包含若干待填洞的 formal sketch，最后调用低层 prover 分别关闭局部目标。*

完整 formal proof 的搜索空间过大，纯 informal proof 又不可验证。sketch 是含有显式空洞的 Lean 证明骨架：它固定高层分解和中间 lemma，把一个大搜索拆成多个由自动 prover 填充的小目标。失败时还能定位是 draft 思路错误、翻译错误，还是低层自动化不足。

![Draft-Sketch-Prove 的三阶段桥接](../images/lecture_10/03_dsp.png)

*图 10：课件 PDF 第 65 页。LLM 先把 informal draft 翻成带空洞的 formal sketch，Sledgehammer 再补齐低层 proof；高层结构和机械搜索由不同模块承担。*

这种分工把巨大 proof search 切成由 sketch 限定的多个局部搜索。可以采样多个 draft/sketch 进行 inference-time scaling。风险是 draft 中的错误结构可能让低层 prover 无法补全；因此空洞位置和 sketch 粒度是关键设计参数。

![DSP 通过采样多个 draft 与 sketch 扩展推理时证明搜索](../images/lecture_10/slide_p067.png)

*图 11：第 67 页。扩展预算既可用于更多 informal plans，也可用于同一计划的多个 formal sketches；低层 prover 再分别尝试填洞。*

## 4. LeanHammer：为 Lean 构建低层自动 prover

### 4.1 Hammer 的作用

高层语言模型擅长提出方向，但许多形式目标本质上是可由成熟自动化工具快速解决的低层子问题。Hammer 正是连接这两类能力的传统接口。

Hammer 将交互式 proof assistant（Lean/Isabelle/Coq）与自动定理证明器（ATP/SMT）连接。标准管线包括：premise selection → 翻译到 ATP 逻辑 → 自动证明 → 在原系统重构证明。

Lean 侧已有 LeanAuto 翻译、Zipperposition ATP 和 Duper 重构。最大挑战是从 Mathlib 约 25 万 premises 中选出少量相关项；把全部 premises 交给 ATP 会使搜索爆炸。

![LeanHammer 管线中的 Premise Selection 缺口](../images/lecture_10/04_leanhammer.png)

*图 12：课件 PDF 第 79 页。目标和最终 proof 之间的标准 hammer 管线已有多个组件，红色的 premise selector 决定 ATP 能否在可控空间内找到证明。*

![LeanHammer 的神经 premise selection](../images/lecture_10/slide_p080.png)

*图 13：第 80 页。retriever 根据当前 goal 给库中定理排序，只把少量 premise 交给 ATP；候选过多会使自动证明搜索爆炸。*

标准 hammer 流程包括 premise selection、翻译到 ATP 逻辑、调用 prover、再把证明重建回 Lean。LeanHammer 把 selector 与 ATP 放入 tree search，可在不同 premise 子集和证明器调用之间探索。最终 kernel check 仍是可信边界，外部 ATP 成功但重建失败不能算 Lean proof。

### 4.2 神经 premise selection

Hammer 的搜索效率受可用前提数量限制；若把整个库都交给后端，组合爆炸会吞没自动化收益。因此需要学习式检索先缩小证明上下文。

LeanHammer 把 premise selection 作为 retrieval：Transformer encoder 分别嵌入 proof state 和候选 premise，用 `(state, positive premises, negative premises)` 的对比损失训练。样本收集和格式很重要：显式出现在 human proof 的 premise 不一定是唯一可用项，负例也可能其实可证明目标。

### 4.3 超越标准 hammer

有了更好的前提选择后，仍要处理不同 ATP、重建证明和 Lean 语义之间的不匹配。本节讨论怎样把 hammer 从一次性调用扩展为可与 agent 协作的组件。

系统把 retriever 与 Aesop tree search 结合。每个节点既可：

- 用检索 premises 调 ATP；
- 也可用这些 premises 执行 `apply`、`simp_all` 等 Lean tactic。

用户在任意 proof state 输入 `hammer`，系统会先检索少量 premises，再调用 ATP 或 Lean tactic 尝试关闭当前目标。Held-out Mathlib 实验比较无检索、ReProver、MePO、LeanHammer retriever、检索结果并集和 ground-truth premises；课件中的“显著改善 proof rate”具体指在该留出集合和相同证明流程下，换用 LeanHammer 检索后被完整关闭的目标比例更高。retriever 小于 100M 参数，这一结果说明在该设置中，专门训练的小型知识定位模型也能成为主要增益来源，不必把检索任务全部交给超大生成模型。

## 5. 研究级数学与 miniCTX

### 5.1 竞赛题 benchmark 的盲区

竞赛题提供了干净的独立样例，却未必反映研究数学中长文上下文、定义堆叠和协作式证明的难度。下面先界定这种评测迁移的缺口。

真实形式化项目的 theorem：

- 依赖项目中新定义和辅助 lemma；
- 依赖跨文件代码；
- context 很长且不在预训练语料；
- 任务不是自包含的竞赛题。

两个方法在 miniF2F 上相近，到了真实项目可能差异巨大。另有 accessibility gap：AlphaProof/MCTS 等方法可能不开源或运行昂贵，无法直接嵌入数学家的日常工具。

录像把可行的人机分工定位在 blueprint 中的局部 `sorry`：人类先确定研究论文的定义、lemma 依赖和全局论证，只把其中一个明确、可独立检查的辅助 lemma 交给模型。Lean 接受该局部 proof 后，形式化者可以信任这个缺口已闭合；但这不代表模型读懂了整篇论文，也不验证 blueprint 对非形式论文的解释是否正确。

### 5.2 miniCTX 设计

要填补上述缺口，benchmark 不能只增加题目难度，还要保留论文片段中的局部语境与依赖结构。miniCTX 因而把“读懂上下文”纳入任务定义。

miniCTX 评价 `(context, theorem) → proof`，数据包括：

![研究级形式化的 blueprint 工作流](../images/lecture_10/slide_p096.png)

*图 14：第 96 页。研究项目用 blueprint 管理定义、lemma 依赖与尚未形式化的洞；AI 更现实的入口是填局部 sorry，而非一次生成整篇论文证明。*

![miniCTX 的 In-File 与 Cross-File 上下文](../images/lecture_10/05_minictx.png)

*图 15：课件 PDF 第 110 页。In-file theorem 依赖当前文件前文，cross-file theorem 还依赖其他文件；模型必须定位项目新定义，而不能只依靠预训练时记住的 Mathlib。*

- 时间 cutoff 后加入的 “future Mathlib”；
- PFR、PrimeNumberTheorem 等近期项目；
- in-file 和 cross-file 两类依赖；
- 定期加入新项目，尽量领先模型训练截止时间。

![miniCTX 的项目代码、当前 proof state 与下一 tactic 共同构成训练样本](../images/lecture_10/slide_p110.png)

*图 16：第 110 页。file tuning 不是把整库塞进上下文，而是让模型读目标前的实际项目代码并定位与当前 goal 相关的局部定义。*

“File tuning” 以 `(目标前的项目代码, 当前 proof state, 下一条 tactic)` 为训练样本，让模型学习新定义和局部 lemma 的来源。实验显示：不给这段前置代码会显著损失性能；而目标依赖其他文件时，premise selection 对定位跨文件定义尤其重要。

讲者特别对照了 miniF2F 与 miniCTX：自包含竞赛题几乎不因加入文件上下文而改善，因为可用对象多是 Mathlib 标准结果；真实项目中，新定义、新 notation、自然语言注释和刚证明的辅助 lemma 都只存在于仓库上下文，加入 preceding file code 后才出现明显差距。若依赖跨文件，仅塞当前文件仍不够，必须再做 repository-level premise selection。

![miniCTX 中 preceding context 的作用](../images/lecture_10/slide_p111.png)

*图 17：第 111 页。给模型目标前的真实代码上下文显著重要，因为项目会刚刚定义新符号和局部 lemma，它们不在全局预训练知识里。*

miniCTX 包含 cross-file dependency 与长上下文，揭示两个在 miniF2F 上相近的方法，到研究项目可能差异很大。评价需防止未来文件或目标证明泄漏，并分别报告同文件、跨文件、检索增强和 context truncation 的结果。

### 5.3 实际工具

研究级设置最终需要落到工作流：检索什么、怎样浏览、何时调用 checker，以及如何让人类接管。这里将 benchmark 的要求转译为工具层能力。

LLMLean 将 file-tuned model 部署到 Lean 环境，可在 Polynomial Freiman-Ruzsa 等项目中填局部 proof。miniCTX、模型、数据抽取和 evaluation 均开放，便于把 benchmark 结果转成真实工作流。

现场演示中，LLMLean 既可请求下一 tactic，也可尝试一步或端到端证明，还能按自然语言要求缩短已有 proof；每个候选先交给 Lean 执行，只向用户区分“已关闭目标”“合法但未完成”和“报错”。后端既可连接本地运行的模型，也可接 API。真正的安全接口由 Lean checker 提供，而不是因为模型在本地或闭源就更可信。

![LLMLean 在 Polynomial Freiman-Ruzsa 项目中调用模型补全局部 proof](../images/lecture_10/slide_p103.png)

*图 18：第 103 页。研究工具的目标是读取真实项目上下文、提出可执行 tactic 并立即交给 Lean 验证，而不是脱离 IDE 生成一篇静态证明。*

## 6. 三层组合方式

一个实用研究证明系统可分层：

1. **Informal planner**：生成整体思路和中间命题；
2. **Context retriever**：在当前项目和 Mathlib 中定位定义/lemma；
3. **Formal tactic generator**：生成 thought + tactic；
4. **Hammer/ATP**：填充局部机械步骤；
5. **Lean kernel**：最终验证；
6. 失败信息回到 planner，决定改 sketch、补 lemma 或扩大检索。

不同层应有独立诊断。若 hammer 在 oracle premises 下成功，优先修检索；若 sketch 的某个空洞不可证，应回到高层计划，而不是无限增加 tactic 采样。

## 7. 复习问题与阅读

复习时应能回答：Lean-STaR 的 thought 为何能改善 search scaling？expert iteration 与纯 SFT 有何差别？DSP 中 sketch 的作用是什么？premise selection 为什么是 hammer 的核心？miniCTX 如何用时间和项目上下文降低数据泄漏并贴近真实研究？

- [Draft, Sketch, and Prove](https://arxiv.org/abs/2210.12283)
- [miniCTX](https://www.arxiv.org/pdf/2408.03350)
- [Lean-STaR](https://arxiv.org/abs/2407.10040)
- [ImProver](https://arxiv.org/abs/2410.04753)
