# 第 8 讲：AlphaProof - When Reinforcement Learning Meets Formal Mathematics

> 日期：2025-03-31  
> 讲者：Thomas Hubert（Google DeepMind）  
> 幻灯片：[PDF](../slides/08_alphaproof.pdf)  
> 录像：[YouTube](https://www.youtube.com/live/3gaEMscOMAU)
> 补充依据：Lecture 8 课堂录像 ASR；口述内容已按课件术语校正，不作逐字稿使用。  
> 阅读顺序：正文按讲授推进与课件页序组织；截图就近对应当前知识点。

经过对 agent 推理与多模态行动的讨论，本讲进入一个反馈极其严格的领域：形式数学。AlphaProof 展示了如何把语言模型的生成先验、定理证明器的机械验证和 AlphaZero 式搜索合成一个可以自我改进的系统。

## 0. 阅读前需要掌握的形式证明概念

形式证明把“证明正确”转成程序可以检查的对象。读 AlphaProof 前，需要区分以下层次：

- **Natural-language theorem**：人写的题目，可能包含省略、图形直觉和歧义。
- **Formal statement**：用 Lean 的类型与逻辑精确写出的命题，只规定要证明什么，不包含证明过程。
- **Proof term**：形式系统中的证明对象；其类型正是目标命题。Lean kernel 检查 proof term 是否类型正确。
- **Proof state**：尚未完成证明时的局部变量、已有假设和当前目标。若一个 tactic 产生多个子目标，所有子目标都关闭后证明才完成。
- **Tactic**：把一个 proof state 变换成新 proof state 的命令，例如应用 lemma、化简或引入变量。语法合法的 tactic 仍可能不适用于当前目标。
- **Lemma / theorem library**：已经由 kernel 验证、可被新证明引用的定义和定理集合。Mathlib 是 Lean 的主要数学库。
- **Kernel**：体积较小的可信检查核心。外围 LLM、搜索器或自动 prover 都可以出错，只要最终 proof term 必须通过 kernel，逻辑错误就不会被当成合法证明。
- **Policy 与 search**：policy 给当前 proof state 下的候选 tactic 排序；search 执行多个候选并维护证明树。Policy 预测不是证明，只有 Lean 执行成功才产生有效边。
- **Reward**：完整证明通过 kernel 时可得到确定性成功信号；未完成证明通常只得到稀疏失败信号，所以还需要搜索、课程学习或 value 估计。

最重要的边界是：kernel 能证明“某个 proof 对某个 formal statement 成立”，却不知道该 statement 是否忠实翻译了人类题目。这就是后文反复区分 statement correctness 与 proof correctness 的原因。

## 1. 为什么数学是智能的试验场

数学同时要求知识、抽象、泛化、规划、创造和近乎无限的复杂度。自然语言证明便于人类交流，却含省略和歧义；形式数学把定义、定理和证明写成可由 kernel 检查的代码。

Lean 同时是编程语言、定理证明器和交互式 proof assistant。Mathlib 由社区维护，覆盖约 80% 本科课程并包含大量更高阶数学，但学科覆盖仍不均匀。形式化的直接收益是：

- proof checking 可完全交给计算机，巨大证明也能由小 kernel 信任；
- 每一步有即时反馈；
- 可使用版本控制、模块化和自动化等软件工程工具；
- 多人可并行提交子证明，组合后仍有确定性正确性。

![Lean 将形式化数学写成可由 kernel 检查的程序](../images/lecture_08/slide_p010.png)

*图 1：第 10 页。定理、证明和库定义进入同一可执行环境；形式化的价值来自 proof checker 可复算地接受或拒绝具体 proof term。*

障碍是学习曲线、形式化耗时、工具/库缺口以及研究者短期收益不明显，目前采用比例仍低。

![形式数学带来的验证与软件栈协同](../images/lecture_08/slide_p012.png)

*图 2：第 12 页。kernel 给出确定的 proof checking，tactic、Mathlib、IDE 和编译工具构成可自动交互的软件栈；这两点共同使大规模 trial-and-error 可行。*

“完美验证”只表示给定 formal statement 下 proof term 是否被 kernel 接受，不保证 statement 忠实表达原题，也不保证库定义与人类意图一致。0.1%–1% 数学家采用率与 Mathlib 缺口说明形式化成本仍是主要数据瓶颈。

## 2. 为什么将 AlphaZero 配方迁移到数学

AlphaGo Zero、AlphaZero、MuZero、AlphaTensor 等系统的共同要素是：

1. 大规模 trial-and-error；
2. grounded feedback；
3. search；
4. curriculum。

“Zero philosophy”强调：若系统从较少人工策略出发，通过环境反馈自行发现知识，就更可能获得超越人类既有启发式的解。形式数学恰好提供两个关键条件：Lean 环境可完全在计算机中运行，proof checker 给出完美的二元正确性反馈。

![强化学习把动作、环境反馈与奖励组成试错闭环](../images/lecture_08/slide_p023.png)

*图 3：第 23 页。在 AlphaProof 中 action 是 tactic，observation 是 Lean proof state，reward 来自 proof 是否关闭目标；这是将证明接入 RL 的接口基础。*

AlphaProof 的 foundational bet 是：长期看，**可完美验证**比当前形式语料较少更重要。难题转化为两个工程前提：能否生成足够多且足够好的形式问题；RL 是否能在巨大 tactic 空间中工作。

![AlphaZero 系统的共同配方包括试错、可靠反馈、搜索与课程](../images/lecture_08/slide_p030.png)

*图 4：第 30 页。四项缺一不可：没有搜索很难发现长证明，没有课程稀疏奖励难以启动，没有 grounded feedback 则无法可靠训练。*

![Zero 系列系统的共同演进](../images/lecture_08/slide_p027.png)

*图 5：第 27 页。从 AlphaGo Zero 到 AlphaTensor，共同点是把领域变成能大量试错、由规则自动判定并从成功经验更新策略的环境。*

形式证明不是双人棋局：动作空间是开放的 tactic/token，目标分布由人类 theorem 与库决定，稀疏成功奖励也更难探索。因此 AlphaProof 仍需监督初始化、autoformalized 问题和 curriculum，“tabula rasa”不能按字面理解。

![AlphaProof 将 Lean 的验证环境与 RL 结合](../images/lecture_08/01_master_plan.png)

*图 6：课件第 36 页。Lean 同时提供完全在计算机内运行的环境和完美 proof feedback；剩余条件是高质量问题供给与可扩展 RL。*

![AlphaProof 的 foundational bet](../images/lecture_08/slide_p041.png)

*图 7：第 41 页。核心押注是可验证反馈长期比廉价的非形式数据更重要；它换来可靠 reward，却把 statement formalization 推到系统入口。*

## 3. Informal 与 Formal 的交换

自然语言数学数据量巨大但不可精确验证；Lean 数据量小但可验证。AlphaProof 使用 formalizer 把人类问题转为 Lean statement，并生成大量变体扩充课程。即使部分 autoformalization 与原题语义不完全一致，只要形成自洽、可验证的问题，也能为 prover 提供训练经验；但它们不能直接计入原题解答能力。

![自然语言数学与形式数学在数据规模和可验证性上交换优势](../images/lecture_08/slide_p040.png)

*图 8：第 40 页。informal 侧有海量数据但缺少精确检查，formal 侧能验证却数据少；formalizer 与 prover 分别连接两侧，因此必须分开评价翻译忠实度和证明正确性。*

这里要区分：

- **statement correctness**：形式定理是否忠实表达自然语言问题；
- **proof correctness**：给定形式 statement 后，Lean 是否接受证明。

Lean 只能保证第二项，不能自动保证翻译忠实。

## 4. IMO 2024 的系统协议

### 4.1 为什么 IMO 合适

在解释系统细节前，先明确为何选择 IMO 作为公开展示的场景。它既有足够高的数学难度，也提供明确、可复核且可与人类能力对照的任务边界。

![IMO 的选拔阶梯说明其题目分布远高于常见数学 benchmark](../images/lecture_08/slide_p054.png)

*图 9：第 54 页。AMC、AIME、USAMO 到 IMO 的层层筛选说明难度与样本分布不断收窄；这也是只用普通竞赛数据训练后难以直接外推 IMO 能力的原因。*

IMO（International Mathematical Olympiad，国际数学奥林匹克）每年使用当届未公开的新题，题目以证明为主，专家也常需数小时。每题 7 分、共 42 分，评分规则和奖牌阈值明确，因此适合比较系统究竟解出哪些题。AlphaProof 展示采用的是正式比赛公布题目后再启动形式化与求解的协议，但允许的计算时间和工具条件与人类正式竞赛并不相同。

![IMO 输入采用人工形式化 statement](../images/lecture_08/slide_p059.png)

*图 10：第 59 页。团队最终选择把题目人工翻译成 Lean 后交给系统，避免把 formalizer 误差与 prover 能力混在一次竞赛评测里。*

正式收题后有数日计算；几何题由 AlphaGeometry 处理，P1/P2/P6 由 AlphaProof 解决。这个结果证明系统在固定形式化目标和大计算预算下的搜索能力，不等价于端到端读懂原题、即时作答。尤其 P6 只有 5/609 选手解决，说明成果强，但也更需要报告计算协议。

### 4.2 关键决策

比赛目标并不会自动决定系统方案；题目覆盖、时间预算和已有工具能力都会改变最优分工。以下决策展示 AlphaProof 如何在有限赛时内配置资源。

- Mathlib 的欧氏几何覆盖不足，因此 P4 交给已很强的 AlphaGeometry；AlphaProof 负责代数、数论、组合。
- 对“求所有满足条件的值”，选择 hard mode：系统先让 Gemini 生成若干候选答案，再由 AlphaProof 为候选构造证明，或寻找能否推翻候选的反证；它不从答案 oracle 接收正确值，因此同时考验候选生成与形式验证，而不只是已知答案后的证明搜索。
- 为隔离“数学推理”能力，Lean 专家把官方题目**手工形式化**后输入系统；所以成绩不包含自动理解自然语言题目的能力。

正式流程：收到题目 → 人工形式化 → Gemini 生成约百个答案候选 → 快速排除易反证候选 → 对目标题做 test-time RL。

![AlphaProof 参加 IMO 2024 的实际协议](../images/lecture_08/02_imo_protocol.png)

*图 11：课件第 61 页。图中特别写明“Lean experts manually formalize problems”，因此该实验测量的是 formal problem solving，而不是端到端自然语言理解。*

### 4.3 结果与解读

分数本身只是终点，还需要区分哪些题由哪条系统路径解决、成功是否依赖大量计算，以及比较口径是否公平。下面据此解读 IMO 结果。

AlphaProof 完整解决 P1、P2、P6，AlphaGeometry 解决 P4，总分达到银牌标准，距金牌一分。P6 是近十年很难的题之一，609 名选手仅 5 人完整解出。

![IMO 2024 最终得分与奖牌阈值](../images/lecture_08/03_imo_results.png)

*图 12：课件第 74 页。P1/P2/P6 由 AlphaProof 完成，P4 由 AlphaGeometry 完成；得分落在银牌区间，金牌阈值高一分。*

但必须同时记录限制：

- P5 当天难以形式化，P3/P5 的组合问题没有足够进展；
- 系统使用比人类选手多许多数量级的计算和更长 wall-clock；
- 输入是人工 formalized statement；
- Mathlib 缺口直接决定可处理领域。

因此这是形式证明搜索与 RL 的重大里程碑，不等于端到端“读题并像人类一样参赛”。

## 5. AlphaProof 方法

### 5.1 Formalizer

完整证明闭环的第一步是把人类题意转成 proof assistant 可以检查的定理。Formalizer 的质量决定了后续搜索究竟在解决原问题还是一个被改写的近似问题。

Formalizer 的输入是自然语言问题或定理，输出为可被 Lean 解析的 statement（尚不包含证明）。系统以人类问题及其自动生成的形式化版本构造远大于原始 Mathlib 的训练问题池；因此 formalizer 的质量决定 curriculum 中究竟覆盖原题语义、近似变体还是翻译错误。

录像给出的量级直觉是：从约百万自然语言问题出发，每题可采样许多候选翻译，于是得到远大于原始形式库的问题集合。这个扩增目标是为 RL 制造“有明确真假语义的练习题”，不是声称每个候选都与原题等价；只要把自动生成题的可证明率误当成原题解决率，就会混淆数据扩增与 autoformalization fidelity。

![Formalizer 将人类语言的问题转换成 Lean 可解析的 statement](../images/lecture_08/slide_p078.png)

*图 13：第 78 页。formalizer 的输出只是待证明命题，不是 proof；即使 Lean 后续验证证明，仍需单独检查该命题是否忠实表达原题。*

### 5.2 Prover policy 与 AlphaZero search

形式化目标确定后，证明器要在巨大的 tactic 空间中推进。这里将语言模型视为 policy：对当前 proof state 产生并排序候选 tactic；搜索器执行这些 tactic，并根据执行结果、访问次数和 value 分数决定下一个展开节点，从而把有限预算集中到预计成功率更高的证明状态。

给定 Lean proof state（局部变量、假设、目标），prover model 采样候选 tactic。执行 tactic 后 Lean 返回新 state 或错误。搜索树的边是 tactic，节点是 proof state；policy prior 用于优先探索高概率动作，value 估计可解性，并平衡探索低访问分支。

![Prover model 在当前 Lean state 上采样 tactic，并由执行结果产生新 state](../images/lecture_08/slide_p079.png)

*图 14：第 79 页。语言模型不直接输出一篇静态证明，而是在 proof state 上反复提出 action；Lean 的执行结果提供下一步状态或立即报错。*

![Prover Model 与 AlphaZero Search](../images/lecture_08/04_alphazero_search.png)

*图 15：课件第 80 页。每次 tactic 都由 Lean 计算新 state；policy prior 与 value 共同控制搜索，在高价值路径上 exploitation，也保留低访问分支的 exploration。*

初始监督来自 Mathlib，课件列出约 10 万 definitions、20 万 theorems、30 万行 proofs。训练样本为 `(state → human tactic)`，让模型获得可用动作先验。

讲者指出，这个监督 prover 直接转到 IMO 形式题时成功率仍接近零：Mathlib 主要包含研究数学库中的已有定义与证明风格，并不提供大量 IMO 解题轨迹。它的作用是让 policy 学会 Lean 语言和基本动作，使后续 RL 有机会先解出最容易的生成题，而不是靠 SFT 本身完成竞赛数学。

![AlphaProof 的 test-time RL](../images/lecture_08/slide_p085.png)

*图 16：第 85 页。普通 test-time search 固定参数寻找 proof；test-time RL 则围绕特定难题及其生成的相关任务继续更新 policy，再重新搜索。*

训练时 autoformalization 扩充题目，Mathlib SFT 建立基本 tactic 能力，AlphaZero-style RL 从大量验证轨迹改进策略。测试时 RL 是面向单题的适应，成本高且有过拟合当前 formal statement 的风险；比较时要分开报告参数更新与纯采样预算。

### 5.3 AlphaZero-style RL

搜索能找到当前 policy 低概率的成功轨迹，但若不学习，它们无法改善下一次求解。AlphaZero 式强化学习把搜索发现蒸馏回 policy，形成数据与能力共同增长的闭环。

对大规模形式问题运行搜索：

1. 生成 proof/disproof 经验；
2. Lean 验证每个成功轨迹；
3. 用成功经验强化 prover；
4. 新 prover 再搜索更难问题。

![AlphaProof 的离线训练依次经过自动形式化、Mathlib 监督、RL 与题目级适应](../images/lecture_08/slide_p081.png)

*图 17：第 81 页。四个阶段解决不同数据瓶颈：formalizer 扩问题池，SFT 给 tactic 先验，RL 用验证轨迹改进，test-time RL 对特定难题进行局部适应。*

![AlphaZero RL 从搜索到的证明或反证轨迹中构造可验证经验](../images/lecture_08/slide_p084.png)

*图 18：第 84 页。每个 formal problem 上都先搜索生成经验，再由 Lean 判断成功与否；这一循环的可靠性来自环境验证，而不是模型自评。*

proof checker 消除了“完整证明是否被形式系统接受”的奖励歧义，但奖励仍然稀疏：一条长轨迹只要最后没关闭全部目标，通常就没有成功奖励，也不能直接知道关键错误发生在哪一步。搜索通过并行尝试多个 tactic 增加发现成功轨迹的概率；curriculum 则提供比目标题更容易、但共享结构的问题，使当前 policy 能先获得非零成功样本。

录像把这个过程形容为逐级爬“难度阶梯”：当前 policy 先证明它够得着的题，只从 Lean 接受的完整轨迹学习，再用更新后的 policy 扩大下一轮可解集合。关键不是 verifier 给了细粒度指导，而是题目分布中持续存在位于能力边界附近、能产生非零奖励的样本。

### 5.4 Test-time RL

即使离线训练完成，特定难题仍可能值得投入额外的在线优化。Test-time RL 讨论如何利用目标附近的反馈，在不重新训练整个系统时继续适应。

对单个极难目标，先围绕它生成许多共享结构但难度较低的变体。通用 checkpoint 先解出其中一部分；再只用这些经 Lean 验证的成功轨迹更新为该题附近的 specialist checkpoint。这样，模型可解的变体集合会逐步向目标题靠近，随后再重复“生成变体—搜索—验证—更新”。

![Test-Time RL 用问题变体把能力边界推向难题](../images/lecture_08/05_test_time_rl.png)

*图 19：课件第 89 页。黑点是目标题，浅色点是相关变体；specialist checkpoint 从已会解的蓝色区域出发，通过变体训练逐步覆盖目标附近。*

它与普通 test-time search 不同：不仅扩大同一固定 policy 的搜索，还在测试题及变体上更新 policy 参数。优点是强定制；代价是计算高、每题需重新训练，也必须防止变体泄露目标证明。

讲者明确说 IMO 的 P1、P2 和 P6 都使用了 test-time RL 才完成。因而这些结果不能与人类两天内、固定知识状态下的作答直接等同，也不能只用“采样更多证明”概括；系统为每道题生成邻域课程并更新了专属 checkpoint，参数适应本身就是测试预算的一部分。

## 6. 关键概念与局限

现在可以把 formalization、搜索和 RL 放在同一因果链上，同时也要检验其代价：证明覆盖、计算规模与自然语言题意的保真度并未因形式验证而自动解决。

- **Search** 找到当前 policy 低概率但可行的证明；**RL** 把搜索发现内化，使下一轮更易找到。
- **Curriculum** 不只是按题目难度排序，而是持续生成靠近能力边界的变体。
- **Formal verification** 保证 proof 对 statement 正确，不保证 statement 有意义、重要或忠实于自然语言。
- 创造新对象、提出有趣理论、判断数学美感仍很难形式化为奖励。
- 形式库覆盖决定可达空间；没有几何定义和 lemma，更多搜索计算也无法弥补接口缺失。

## 7. 复习问题与阅读

复习时应能回答：AlphaProof 的“完美反馈”具体完美在哪里、不保证什么？为什么 search、RL 和 curriculum 缺一不可？test-time RL 与普通采样有什么区别？IMO 结果为何必须注明人工形式化和计算预算？如何评估 formalizer 的语义忠实度？

- [AI solves IMO problems at silver-medal level](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/)
- [AlphaZero](https://arxiv.org/pdf/1712.01815)
- [The Future of Mathematics?](https://www.youtube.com/watch?v=Dp-mQ3HxgDE)
- [Building the Mathematical Library of the Future](https://www.quantamagazine.org/building-the-mathematical-library-of-the-future-20201001/)
