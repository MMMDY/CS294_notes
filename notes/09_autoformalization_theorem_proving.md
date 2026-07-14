# 第 9 讲：Language Models for Autoformalization and Theorem Proving

> 日期：2025-04-07  
> 讲者：Kaiyu Yang（Meta FAIR）  
> 幻灯片：[PDF](../slides/09_autoformalization_theorem_proving.pdf)  
> 录像：[YouTube](https://www.youtube.com/live/cLhWEyMQ4mQ)
> 补充依据：Lecture 9 课堂录像 ASR；口述内容已按课件术语校正，不作逐字稿使用。  
> 阅读顺序：正文按讲授推进与课件页序组织；截图就近对应当前知识点。

AlphaProof 证明了搜索与 RL 能在形式系统中工作；本讲把焦点前移到更基础也更普遍的接口问题：怎样把人类数学可靠地接入 Lean，并在庞大库和无限动作空间中完成证明。它为下一讲的研究级 theorem proving 奠定系统组件。

## 0. 阅读前需要掌握的接口概念

第 8 讲强调搜索和强化学习，本讲更关注数据与工具怎样接入证明器。除上一讲的 statement、proof state、tactic 和 kernel 外，还需要以下术语：

- **Autoformalization**：把自然语言数学转换成形式语言。它至少包含“命题翻译”和“证明翻译”两个不同任务。
- **Premise**：当前证明允许引用的已有定义、lemma 或 theorem。Premise selection 决定把库中的哪些内容交给 tactic generator 或自动 prover。
- **Retriever**：根据当前 proof state 给候选 premise 排序的模型。它只负责找资料，不保证检索到的 lemma 一定能关闭目标。
- **Generator / prover model**：读取 state 与检索结果，生成下一 tactic 或完整 proof。
- **Frontier**：搜索中已经发现但尚未展开的 proof state 集合。选择哪个 frontier 节点会直接决定计算预算花在哪里。
- **CAS**：计算机代数系统，擅长恒等变形、因式分解等确定性符号运算。
- **SMT solver**：判断特定逻辑理论中的公式是否可满足或可推出的求解器，适合处理规则化后的算术与几何约束。
- **Type checking 与 theorem proving**：type checking 只检查一个给定表达式是否合法；theorem proving 还要搜索出那个表达式。Lean 接受 statement 的类型，不代表系统已经找到 proof。
- **Semantic equivalence**：两个形式 statement 在相同背景假设下表达同一命题。字符串不同可能语义相同，字符串相近也可能因量词或条件差异而语义不同。

典型端到端数据流是：自然语言题目 → formal statement 候选 → 语义保真检查 → 根据 proof state 检索 premises → 生成并执行 tactic → kernel 验证完整 proof。每一步都有不同失败类型，不能用最终 proof rate 代替全部诊断。

## 1. 从可验证答案到可验证证明

数学和代码任务中的**部分结果**相对容易自动评价：数值题可比较最终答案，程序可运行测试；但自然语言证明的每个逻辑步骤并没有同样直接的自动判定。当前面向数值竞赛题的数学模型常由“强预训练模型 + SFT + RL + 大量工程”构成：

- SFT 使用题目、逐步解答和 tool-integrated 解答；公开数学数据集可到约 90 万样本；
- RL/GRPO（Group Relative Policy Optimization）为同一道题采样一组解答，用组内奖励的相对高低更新 policy；在这里奖励主要来自最终答案是否匹配 ground truth。

这个配方在 AIME/IMO 等中学竞赛题很强，但有两个缺口：

1. 从 pre-college 题迁移到数据稀缺的高等/研究数学；
2. 从猜数值答案迁移到写完整、有效的证明。

![数学 LLM 的常见训练配方由 SFT、可验证奖励与工程系统组成](../images/lecture_09/slide_p023.png)

*图 1：第 23 页。数值题的最终答案可提供强 reward，但高等数学中的完整 proof 不能由同一个短答案接口评价，因此需要形式系统。*

![仅靠 LLM 数据与最终答案验证的两类缺口](../images/lecture_09/01_llm_gap.png)

*图 2：课件第 29 页。左侧是 data scarcity，右侧是缺乏 proof-level verifiability；二者共同限制模型从数值竞赛题进入研究数学。*

多数高等数学问题没有短数值答案，纯 final-answer verifier 不适用；自然语言证明又可能“看起来合理”但含隐藏漏洞。

## 2. Formal Mathematical Reasoning

形式推理把数学置于一阶/高阶逻辑、依赖类型论或程序规格中。proof assistant 能：

- 对每一步做确定性 type checking；
- 给搜索和 RL 自动反馈；
- 严格评价推理，降低对大规模人工 proof data 的依赖。

![Formal reasoning 把数学对象、规则与验证器放入统一形式系统](../images/lecture_09/slide_p030.png)

*图 3：第 30 页。关键不是让模型写出更像证明的文字，而是让 theorem、proof 和每一步变换具有机器可执行的语义与检查接口。*

在 Lean 中，proof state 由 local context 和 goal 构成；tactic 把一个 state 变为零个或多个子目标。证明就是从根 state 到所有目标关闭的路径。模型可以生成下一 tactic，也可以生成整段 proof；前者便于环境反馈和搜索，后者速度快但错误定位困难。

![Lean 中 theorem、proof tree 与 project context](../images/lecture_09/slide_p034.png)

*图 4：第 34 页。Lean 文件既含目标 theorem，也含定义、imports 和局部上下文；每个 tactic 把 proof state 变成若干新子目标，直到所有目标关闭。*

proof assistant 的 kernel 只接受类型正确的 proof term，因此能自动过滤语法正确但逻辑无效的文本。搜索仍然困难：同一目标可有多条证明，tactic 参数与可引用 premise 构成近乎无限动作空间，库上下文还会随项目变化。

![Lean 文件、proof tree 与项目上下文共同定义当前可证明的状态](../images/lecture_09/slide_p032.png)

*图 5：第 32 页。一个 tactic 是否可用不仅取决于目标文字，还依赖 imports、局部变量、已有 lemma 和项目定义；这也是 theorem prover 需要环境状态而非单轮提示的原因。*

## 3. LeanDojo 与 ReProver

LeanDojo 将过去私有的 theorem-proving 管线开放化，提供：

- 从 Lean/Mathlib 抽取训练数据的工具；
- 可交互执行 tactic 的环境；
- benchmark 和模型 checkpoint。

课件数据规模为 98,641 个 theorem/proof、217,639 个 tactic、129,162 个 premise。

![LeanDojo 从 Lean 项目中抽取数据、训练模型并提供可交互证明环境](../images/lecture_09/slide_p046.png)

*图 6：第 46 页。LeanDojo 的价值是把数据抽取、benchmark 与 tactic 执行环境打通，使模型训练和最终 proof success 使用同一形式化接口。*

### 3.1 为什么需要 premise retrieval

形式证明并非从零推导；大型数学库中已有的 lemma 往往决定一条证明能否短而稳。于是检索不再是外围工具，而成为 policy 在每一步选择动作的必要上下文。

Mathlib 中可用 lemma（已证明、可被当前文件引用的定理/定义）数量巨大，全部放入 prompt 不现实。ReProver 对当前 state 从所有可访问 premises 中检索 top-k，将 premise 文本与 state 拼接，再生成 tactic。典型神经 prover 是：

1. 从 frontier 选 proof state；
2. 检索相关 premise；
3. LM 生成多个 tactic；
4. Lean 执行并返回新 state/错误；
5. 搜索算法更新 frontier，直至 QED 或预算耗尽。

![ReProver 在每个 proof state 重新从可访问 premise 中检索上下文](../images/lecture_09/slide_p047.png)

*图 7：第 47 页。检索集合随项目可访问库确定，生成器只看到 top-k；因此 premise recall 与 tactic generation 是可独立诊断的两个瓶颈。*

![ReProver 的检索增强证明循环](../images/lecture_09/slide_p050.png)

*图 8：第 50 页。给定当前 state，retriever 从所有可访问定义/定理中取相关 premise，generator 再结合这些 premise 产生 tactic；Lean 反馈决定是否继续扩展。*

检索不是一次性 RAG：不同 proof state 需要不同 lemma。应分别测 premise recall、tactic success、完整 theorem success 和搜索预算。随机按 theorem 划分可能泄漏同文件近邻，时间或 repository split 更接近新项目。

![典型神经定理证明器的检索、生成与搜索](../images/lecture_09/02_neural_prover.png)

*图 9：课件第 55 页。Proof search 维护多个 state，formal library 为当前目标提供 premise，language model 生成 tactic；每一步都回到 Lean 环境执行。*

检索错误和 tactic 错误应分开评测：oracle premise 下能证明而检索版失败，说明瓶颈在知识定位，而非推理动作本身。

## 4. 无限动作空间与 LIPS

通用 theorem proving 的动作空间近似无限：tactic 类型、lemma、参数和代数变换都可组合。人类数据无法均匀覆盖，RL 也难以探索。

![不等式证明的无限动作空间使自由生成难以系统搜索](../images/lecture_09/slide_p058.png)

*图 10：第 58 页。即便目标公式短，可能的代换、引理、改写和参数组合仍呈爆炸增长；LIPS 的核心是先按领域结构缩小这套动作空间。*

LIPS 针对奥赛不等式注入领域结构：它不让模型任意生成下一段证明，而是把可执行变换限制为两类、并为每类指定不同的生成与验证模块：

- **Scaling**：用 Cauchy-Schwarz、AM-GM 等已知 lemma 替换/放缩；
- **Rewriting**：把表达式变为等价形式。

系统让符号工具枚举并剪枝 scaling 的模式匹配，让 LLM 生成 rewriting；随后符号过滤、goal ranking 和 proof search 协同。符号模块负责精确合法性，LLM 提供启发式与表达式创造力。

![LIPS 将 tactic 分为可符号枚举的 scaling 与 LLM 提议的 rewriting](../images/lecture_09/slide_p061.png)

*图 11：第 61 页。domain structure 决定谁负责哪类动作：可判定、模式化的步骤由符号模块覆盖，开放的表达式改写由语言模型探索后再过滤。*

![LIPS 中 LLM 与符号推理的分工](../images/lecture_09/03_lips.png)

*图 12：课件第 63 页。Scaling 由符号枚举和剪枝保证合法，rewriting 由 LLM 提出，再经过 symbolic filtering 与 ranking；绿色/蓝色模块体现两类推理的协作。*

课件的 20 道奥赛级不等式中：o1-preview 0/20、o3-mini 3/20、DeepSeek-R1 4/20、IMO 金牌选手 15/20、LIPS 16/20；并展示一个人类专家认为单用 AM-GM 无望、系统却找到 AM-GM 路径的案例。

这组 20 题结果不能推出“系统全面超过数学家”：样本小、领域只是不等式、系统还使用了专门的 scaling/rewriting 结构。它支持的较窄结论是：在该不等式集合与计算配置下，把动作限制为可由符号模块检查的领域操作，比让通用模型自由生成证明获得了更高解题数。开放问题是怎样为其他数学领域设计同样可枚举、可验证的动作分解。

不等式证明可分为“创造性步骤”和“确定性步骤”。前者如选择辅助量或变换，适合语言模型；后者如多项式恒等、非负性检查，适合 CAS/solver。novel proof path 表明搜索超越模板，但必须由形式 checker 确认证明，而不能以专家觉得新颖代替有效性。

## 5. Autoformalization 的两个任务

从自然语言走到可验证数学其实包含两个互相依赖的子任务：先固定命题语义，再填补证明过程。以下区分能避免把“Lean 通过”误当成完整成功。

- **Theorem autoformalization**：自然语言 theorem → formal statement；
- **Proof autoformalization**：自然语言 theorem/proof + formal statement → formal proof。

![Autoformalization 先对齐 theorem 语义，再补全可验证 proof](../images/lecture_09/slide_p068.png)

*图 13：第 68 页。statement 与 proof 是两个串联接口：后者可以由 kernel 判分，前者即使类型正确也需要额外的语义保真检查。*

![自然语言 theorem 到 formal statement 的映射不具有唯一表面形式](../images/lecture_09/slide_p069.png)

*图 14：第 69 页。候选 Lean 语句可能因量词、前提或定义选择不同而语义改变；所以文本相似或能编译都不足以作为 theorem translation 的成功标准。*

二者难点不同。

![Autoformalized theorem 的评价困难](../images/lecture_09/slide_p072.png)

*图 15：第 72 页。一个 Lean statement 可以语法正确、可证明，却遗漏条件、交换量词或把结论弱化；kernel 无法知道它是否对应原自然语言。*

proof formalization 的**自动判分接口更直接**：当 formal statement 已固定，候选 proof 要么被 kernel 接受，要么留下明确的语法、类型或未关闭目标错误。这不表示生成 proof 很容易，只表示“判定候选是否有效”容易自动化。statement formalization 没有唯一表面形式，可用双向蕴含、反例搜索、数值实例、人工语义检查组合评价，但这些方法分别受逻辑片段、搜索覆盖和人工成本限制。

![Autoformalization 的两项核心挑战](../images/lecture_09/04_autoformalization.png)

*图 16：课件第 79 页。Theorem 翻译缺少可靠自动评价，proof 翻译则必须补全自然语言中的推理空洞；课件的策略是先在特定领域把一般难题变得可处理。*

### 5.1 Statement 的评价困难

自然语言定理转换后，即使 Lean 能通过类型检查，也只能说明形式语句自洽，不能说明它表达了原命题。这里专门讨论 statement 语义保真为何需要独立评测。

Lean 接受一个 statement 只代表它类型正确，不代表忠实翻译。可靠自动评价很难：

- 一般情况下证明两个 theorem 逻辑等价不可行；
- 人工评价昂贵且要求形式化专家；
- BLEU 等字符串指标无法识别语义等价，也可能给错误 statement 高分。

### 5.2 Informal proof 的 reasoning gaps

命题对齐只是第一关；人类证明通常省略显然步骤、依赖图形直觉或隐含前提。下面分析这些 reasoning gap 如何在形式化时显性化。

自然语言证明会显式说“留给读者”，也会隐式依赖图形直觉或常识。formal proof 必须补全每个类型、存在性、退化情况和 lemma 前提。因此 autoformalization 不是逐句翻译，而是受约束的 proof completion。

录像用 Euclid 命题 1 说明这种 gap 甚至存在于最经典的严谨文本中：构造等边三角形时，证明直接“取两圆交点”，却没有先从已给公理推出交点存在。人看到标准图形会自动补全，Lean 则既看不到图，也不会接受“显然”；所以系统需要把 diagrammatic obviousness 定义为一组额外规则可推出的结论，而不是让 LLM 凭视觉印象填空。

![自然语言证明中的省略在 formal proof 中会变成必须关闭的 reasoning gaps](../images/lecture_09/slide_p077.png)

*图 17：第 77 页。形式化需要把“显然”“由图可知”等压缩步骤展开为可检查目标；这些缺口通常比语言表面的翻译更决定 proof 能否完成。*

## 6. LeanEuclid：让一般难题在领域内可解

LeanEuclid 选择欧氏几何这个结构清晰的领域，包含 Euclid's Elements 的 48 个命题和 UniGeo 的 125 个题，并提供自然语言 theorem、proof、diagram 与 Lean theorem/proof；课件称其首次忠实形式化 Elements 中的证明。

![LeanEuclid 为欧氏几何提供自然语言、图示与 Lean 对齐的领域基准](../images/lecture_09/slide_p081.png)

*图 18：第 81 页。领域化数据同时保留题面、图和形式目标，才可能分别评估 statement 对齐、diagram reasoning 与 proof search。*

该领域展示两类解决手段：

### 6.1 Theorem equivalence checking

领域化的形式化仍会产生多个表面不同的候选 statement，因此需要判断它们是否等价，而不能只做字符串或类型层面的比对。

在受限几何语言中，可分别检查“候选 statement 是否蕴含参考 statement”及反向蕴含，并把这两个检查交给 SMT/符号引擎；不必解决一般高阶逻辑中的等价判定。因此领域限制把一般不可判定或不可行的问题变成可处理问题。

### 6.2 Diagrammatic reasoning

几何题的语义常由图形关系承载，文本与符号都可能不足。LeanEuclid 因此把图示信息纳入领域表示与求解流程，补足纯语言形式化的缺口。

Euclid 的证明常默认点、交点或图中关系存在。例如“以两点构造等边三角形”不仅要证明边相等，还要证明两个圆的交点存在。LeanEuclid 实现 Avigad 等人的 Formal System E：将图形推理表达为 diagrammatic rules，并在 Lean 中用 SMT 自动完成这些逻辑后果。

形式化还暴露了依赖特定画法的隐含 case split。讲者展示一处角度证明：在课本图的位置关系下，某角确实包含另一个角；把点移动到同样满足题设的另一种合法位置后，这个包含关系失效，原论证必须换成覆盖两种构型的代数不等式。这类问题不是 Lean “太挑剔”，而是自然语言证明把一个未说明的图形排列当成了通用前提。

LLM 负责语言/高层 proof 映射，符号系统负责等价检查和图形缺口，Lean kernel 最终验证。这个分层比要求一个 LLM 同时猜出所有细节更可靠。

课堂中的 few-shot 实验也给出难度基线：GPT-4 在增加 demonstrations 后仍只有约两成 statement 能通过该领域的严格等价检查，GPT-4V 看到 diagram 后略有改善。这里的瓶颈不是 Lean 语法是否可编译，而是候选命题是否与参考命题双向蕴含；图像提供了额外关系线索，却没有消除量词、退化条件和构造语义的错误。

![两个形式 theorem 的双向蕴含检查](../images/lecture_09/slide_p098.png)

*图 19：第 98 页。若候选 statement 与参考 statement 能在共同背景中互相推出，才有较强等价证据；单向推出可能只是候选更强或更弱。*

![LeanEuclid 的端到端组合](../images/lecture_09/slide_p106.png)

*图 20：第 106 页。自然语言几何题先形式化，再补充 diagrammatic rules 导出的共线、内外关系等事实，最后由 theorem prover 搜索证明。*

欧氏文本常省略“从图上显然”的关系。Formal System E 将这类图示推理显式规则化，避免 LLM 靠像素猜；但规则库覆盖范围本身成为新边界。最终评测应分别报告 statement 等价、补全事实正确率和 proof success。

![LeanEuclid 的非形式输入到 Lean 验证流程](../images/lecture_09/05_leaneuclid.png)

*图 21：课件第 111 页。自然语言 theorem、proof 和 diagram 经 LLM 转成 Lean 候选，CV/SMT 模块处理图形关系与等价检查，最终由 Lean 接受或拒绝。*

## 7. 系统设计原则

前述案例说明，可靠系统需要把检索、statement 对齐、证明搜索和领域知识拆开评估、再组合优化。以下原则将这些教训收束为可执行的设计检查点。

1. 把 **informal semantics、formal statement、formal proof** 三项分别评价。
2. 用 retrieval 缩小 premise 空间，用领域规则缩小 tactic/参数空间。
3. LLM 负责难以枚举的启发式生成，symbolic tool 负责可枚举的合法性和等价性。
4. 搜索失败时记录是 retrieval miss、syntax/type error、错误变换、预算耗尽还是库缺失。
5. 不把“Lean 编译通过”误写为“原始自然语言命题已被正确解决”。

## 8. 复习问题与阅读

复习时应能回答：为何 final-answer RL 不足以训练研究数学？ReProver 中检索和生成如何交互？LIPS 怎样把无限动作空间结构化？autoformalized theorem 为何比 proof 更难自动评价？Formal System E 补的是哪一类图形推理缺口？

- [LeanDojo](https://arxiv.org/abs/2306.15626)
- [Autoformalization with Large Language Models](https://arxiv.org/abs/2205.12615)
- [Autoformalizing Euclidean Geometry](https://arxiv.org/abs/2405.17216)
