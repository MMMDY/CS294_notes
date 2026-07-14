# 第 11 讲：Abstraction and Discovery with Large Language Model Agents

> 日期：2025-04-21  
> 讲者：Swarat Chaudhuri（UT Austin）  
> 幻灯片：[PDF](../slides/11_abstraction_discovery.pdf)  
> 录像：[YouTube](https://www.youtube.com/live/IHc0TEMrEdY)
> 补充依据：Lecture 11 课堂录像 ASR；口述内容已按课件术语校正，不作逐字稿使用。  
> 阅读顺序：正文按讲授推进与课件页序组织；截图就近对应当前知识点。

前几讲主要让 agent 在既有目标与形式规则下求解；本讲再向前一步，关注它能否提出有用的中间概念、lemma 或科学规律。关键转变是把“流畅生成”嵌入可验证的发现循环，让抽象本身成为可评估、可迭代的对象。

## 0. 阅读前需要掌握的发现与抽象概念

- **Hypothesis（假设）**：对数据规律或机制的候选解释，需要由新数据、实验或反例检验。
- **Conjecture（猜想）**：尚未证明的数学命题；证明和反例分别支持或否定它。
- **Lemma（引理）**：为证明其他定理而建立的中间命题。一个引理即使正确，也可能过度特化而没有复用价值。
- **Abstraction / concept**：从多个具体对象中提取的共同结构。有效抽象应减少后续搜索成本、提高迁移表现或组织可复用工具。
- **Symbolic regression**：从数据中搜索显式数学表达式，同时优化拟合误差和表达式复杂度，而不是只训练一个黑盒预测器。
- **Evolutionary search**：维护候选种群，通过 mutation、crossover、选择和迁移产生新候选。
- **Pareto frontier**：在“拟合更准”和“公式更简单”等互相冲突的目标下，不存在另一个候选在所有指标上都更好的候选集合。
- **Held-out regime**：训练/搜索时未使用的变量范围、尺度或实验条件；它比从同一分布随机留出几个点更能检验公式是否外推。
- **Falsification（证伪）**：主动寻找能推翻候选规律的观测或实验。仅找到支持样本不能证明开放世界中的科学假设为真。
- **Critic / evaluator**：给候选打分的模块。若同一 critic 同时引导搜索和报告最终质量，搜索可能利用其偏差，因此需独立复核。

本讲中的“发现”至少要满足两步：生成以前没有显式给出的候选，以及用 proof assistant、数据或独立评价器筛选候选。只完成第一步属于提议，不足以称为经过验证的发现。

## 1. 发现任务的统一视角

数学发现循环包含 definitions、conjectures、proof/counterexample 和 modeling；科学发现循环包含 theory、hypothesis、experiment 和 data。讲者提出四个通用能力：

1. 系统搜索 hypothesis/conjecture/proof 空间；
2. 用先验知识优先探索方向；
3. 从成功与失败中学习如何搜索；
4. 发现抽象 concept/tool，让后续搜索和学习更快。

![LLM Agent 用搜索、先验、经验和抽象支持发现](../images/lecture_11/01_discovery_ideas.png)

*图 1：课件第 4 页。前两项解决“往哪里搜”，第三项让搜索策略从轨迹中学习，第四项把多个成功候选压缩成可复用概念；本讲系统同时具备四项。*

LLM 的作用不只是生成一句假设，而是把语言先验嵌入可执行、可反馈的搜索循环。

## 2. 数学发现：神经方法为何不够

数学模型在数据丰富、有数值答案的竞赛题上可用 SFT/RL 取得强结果，但研究数学面临 proof trace 稀缺和自然语言 proof 不可验证。形式表示提供另一条路径：neural autoformalizer 将问题转成 Lean/Coq，neural prover 与 proof assistant 交互，kernel 对最终 proof 给确定性反馈。

![形式表示将自然语言数学问题映射为可执行、可检查的 theorem](../images/lecture_11/slide_p009.png)

*图 2：第 9 页。formal statement 为搜索规定精确目标，proof assistant 为候选提供确定性反馈；代价是自动形式化必须保留原题语义。*

![神经定理证明器在 formal library、语言模型与 proof search 之间循环](../images/lecture_11/slide_p012.png)

*图 3：第 12 页。语言模型负责提出 tactic，库提供 premises，搜索维护多个 state；最终发现必须落到 kernel 接受的完整 proof。*

AlphaProof 进一步用成功和失败、自动形式问题及 test-time RL 学习。其启示是搜索与环境反馈可以补足数据，但训练和推理的计算都很高。

## 3. COPRA：In-Context Formal Theorem Proving Agent

### 3.1 基本闭环

COPRA 不把定理证明视为一次性文本生成，而是让模型在 proof state、动作执行和反馈之间反复循环。先掌握这个最小闭环，才能理解后续的分层与发现能力。

COPRA 不需先在当前 formal corpus 上训练专用模型，而是立即利用 frontier LLM：

1. 将 formal theorem、当前 proof state、可选 informal hint 和 lemma 信息组织为 prompt；
2. LLM 生成 tactic，parser 转成环境动作；
3. proof assistant 执行，返回新目标或 error；
4. 将反馈加入 prompt；若分支失败则回溯；
5. 必要时查询 lemma database，直到 QED 或预算结束。

![COPRA 在 Frontier LLM 与 Proof Assistant 之间闭环](../images/lecture_11/02_copra.png)

*图 4：课件第 15 页。LLM 读取 proof state 并输出 tactic，proof assistant 返回新 state、error 和 goal；自然语言推理与 formal feedback 在多轮交互中结合。*

它把 proof assistant 看成可交互环境。相比 GPT-4 一次性输出整段“看起来像证明”的代码，COPRA 能用类型错误和目标变化修正 hallucinated lemma。

![COPRA 的 in-context theorem proving loop](../images/lecture_11/slide_p016.png)

*图 5：第 16 页。prompt 保存当前 goal、已尝试 tactic、Lean 错误与可选 informal hint；模型提出动作，proof assistant 执行，失败信息进入下一轮。*

相比一次性生成 proof，交互使语法、类型和局部逻辑错误立即可见。COPRA 还要避免重复失败、管理回溯并压缩历史，否则 context 会被无效尝试占满。自然语言解法可指导分解，但只有 formal state 决定是否真正前进。

### 3.2 自然语言与形式推理的分层组合

纯形式状态精确却难以表达全局策略，纯自然语言规划灵活却无法直接验证。COPRA 因此让两种表示各承担自己擅长的层级，并通过反馈保持对齐。

课件用 IMO 1959 Problem 1 展示：先让 o3-mini 给 informal solution，再拆成 formal subgoals，COPRA 逐个证明；已证明 lemma 和 informal proof 被加入 system prompt。o3-mini 在直接 formal proof 时幻想了 `Nat.gcd_sub_right`，COPRA 利用 Lean 反馈找到替代路径。

一般流程是：

`informal plan → 可复用 subgoal → formal proof agent → 将已证 lemma 写回上下文`。

![自然语言解法先被拆成可独立验证的 formal subgoals](../images/lecture_11/slide_p020.png)

*图 6：第 20 页。informal solution 提供全局结构，formal subgoal 把结构切成可由 COPRA 逐个关闭的目标；二者通过已证明 lemma 对齐。*

![COPRA 逐个证明子问题，并把已证结果作为后续上下文](../images/lecture_11/slide_p023.png)

*图 7：第 23 页。agent 不在一个长 proof 中承担全部风险，而是把成功子证明固化为可复用 lemma，再推进主目标。*

这比要求一个模型同时承担高层规划、库检索和低层语法更容易诊断。

## 4. 形式验证案例：自动发明辅助 Lemma

讲座构造一个小编译器：

- source language 有常数及 Plus/Times 表达式和 `expDenote` 语义；
- target language 是 stack machine，指令为 push constant 或 binary operation，并有 `progDenote`；
- `compile` 将表达式递归编译为指令列表；
- 目标 `compile_correct` 要求编译后执行结果等于 source semantics。

COPRA 直接证明失败，因为主定理需要对“任意后续程序与任意初始栈”的组合性质做归纳。于是让 LLM 发明辅助 lemma：

```coq
Lemma compile_one_instr : forall e p s,
  progDenote (compile e ++ p) s =
  progDenote p (expDenote e :: s).
```

![编译器证明中由模型提出辅助 lemma](../images/lecture_11/slide_p035.png)

*图 8：第 35 页。目标 compile_correct 直接难证，模型先猜测更局部的 compile_one_instr；若该 lemma 可被 Coq 证明并能关闭主目标，它就成为可复用抽象。*

发现的价值不只是“生成新句子”，而是压缩后续证明搜索。好的辅助 lemma 至少满足三项：它能被 Coq/Lean 证明；能被主定理或多个后续目标调用；并且足够一般，不只为当前某一条证明硬编码。可用主目标证明长度、复用次数和去除该 lemma 后的搜索成本衡量，而不只靠 LLM 评价“是否优雅”。

![为编译器正确性自动提出更一般的辅助 Lemma](../images/lecture_11/03_auxiliary_lemma.png)

*图 9：课件第 37 页。主定理只讨论空栈，难以直接归纳；辅助 lemma 泛化到任意后续程序 `p` 和任意栈 `s`，形成可组合的归纳不变量。*

agent 自动证明该 lemma 后，主定理只需两次重写即可完成。这里的发现不是新数学，而是**发现正确抽象边界**：把过弱的最终定理推广为可归纳、可组合的中间不变量。

![辅助 lemma 被证明后可直接重写并关闭编译器正确性主目标](../images/lecture_11/slide_p038.png)

*图 10：第 38 页。候选抽象只有同时满足“自身可证”和“能简化主目标”才有价值；生成一句更一般的话并不算发现。*

这也是程序验证常见技巧：目标难证时，不是继续暴力搜索，而是寻找更一般的 induction hypothesis。

## 5. 数学 agent 的开放问题

从单个证明循环走向真正的数学发现，还会遇到数据、验证、搜索成本与人机协作等系统性瓶颈。以下问题为后半部分讨论“发现”而非“求解”设定边界。

- 高质量 proof 数据不足：可用 synthetic/multilingual/crowdsourcing；
- autoformalization 配对数据不足：可让 proof assistant 反馈驱动翻译；
- conjecturing 是开放式目标：可让 conjecturer 和 prover self-play，后者提供可证/可反例信号；
- 是否能把 proof-assistant 交互全部推到训练期，让模型内化 compositionality 和 type safety？若完全移除 teacher，仍需独立 kernel 验证最终结果。

课堂问答补了一条重要的证据边界：COPRA 在 miniF2F 实验中受 inference query 预算限制，但对于把预算扩到很大时成功率如何 scaling，讲者表示当时没有公开数据。因此不能从有限预算结果直接推出“增加模型调用就会稳定解决更难 theorem”；还需测分支多样性、上下文退化和单位新增证明的边际成本。

## 6. 科学发现与 Symbolic Regression

科学发现从数据中寻找既拟合又简洁、可解释的表达式。PySR 等 symbolic regression 使用 evolutionary search：维护多个 expression islands，做 mutation、crossover、常数优化和简化，按误差与复杂度选择。

![科学发现循环将理论、假设、实验与数据反复连接](../images/lecture_11/slide_p046.png)

*图 11：第 46 页。LLM 可以参与假设生成和解释，但 candidate 必须回到数据或实验评价；语言流畅度不是科学验证信号。*

纯符号 mutation 局部且无语义，不知道“这个数据看起来像指数衰减”这样的领域先验。LLM 可参与初始化、mutation 和 crossover，但单次 LLM 生成仍缺少系统探索和验证。

问答中，讲者更看好 physics、astronomy 等较早受益于这类 agent：它们常能把候选规律写成符号模型，并用数据快速评分。biology 并非不适合 AI，而是现象往往难压缩成当前 symbolic-regression 搜索空间中的简洁表达式；是否成功取决于表示和 verifier，不是某学科天然“更智能”。

更长期的自动实验室愿景是 agent 提出假设、设计实验，再由机器人采集数据，但讲者明确说离完整自治仍很远。近期更可信的目标是让 agent 在 guardrails 下自动化发现链中的局部阶段，并让人类批准实验、检查安全与解释结果。

![PySR 的多岛演化搜索](../images/lecture_11/slide_p055.png)

*图 12：第 55 页。多个 islands 并行演化表达式，在拟合误差与公式复杂度之间维护 Pareto frontier；迁移帮助跳出局部最优。*

拟合好不等于科学定律：单位不一致、变量混淆或只在窄区间成立的公式都可能得高分。应使用 held-out regimes、量纲约束、噪声稳健性与干预实验验证。

## 7. LaSR：概念引导的符号回归

### 7.1 两个共同进化的对象

LaSR 的关键不是只搜索一条拟合公式，而是同时演化描述数据的符号结构与组织这些结构的概念词表。下面先明确这两个对象为何要共同优化。

![LaSR 在符号回归搜索之上增加可学习的概念库](../images/lecture_11/slide_p056.png)

*图 13：第 56 页。基础 evolutionary search 仍负责可复算的拟合与复杂度评价，LLM concept library 负责改变下一轮候选的搜索先验。*

LaSR 同时维护：

- **Hypothesis populations**：候选公式；
- **Concept library**：用自然语言表示的有用抽象，例如“指数增长/衰减”“关于两个电荷对称”“服从 Boltzmann distribution”。

![Concept 必须既压缩共同符号结构，又能指导后续表达式生成](../images/lecture_11/slide_p059.png)

*图 14：第 59 页。概念不是最终公式的说明文字，而是连接高分 hypothesis 与下一轮 mutation/crossover 的可操作搜索状态。*

![LaSR 的 concept 与 hypothesis 双循环](../images/lecture_11/slide_p060.png)

*图 15：第 60 页。表达式搜索产生高分样本，LLM 从中抽象概念；概念反过来指导 mutation、crossover 和新表达式生成。*

![LaSR 中 Hypothesis 与 Concept 的共同进化](../images/lecture_11/04_lasr.png)

*图 16：课件第 68 页。公式种群在数据上演化，LLM 从优良公式抽象 concept；concept 再经过 crossover 反过来引导新 hypothesis，形成双层闭环。*

循环包含：

1. symbolic 或 LLM initialization；
2. symbolic/LLM mutation 与 crossover；
3. 在数据上评价，优化常数、简化树、替换较差个体；
4. LLM 从每个 island 的优秀公式抽象 concept；
5. concept 之间再 evolution/crossover；
6. 新 concept 引导 hypothesis 搜索到原来未覆盖的 islands。

![LaSR 的 hypothesis evolution 同时使用符号操作与语言模型操作](../images/lecture_11/slide_p061.png)

*图 17：第 61 页。symbolic mutation 保证局部、可执行的变化，LLM mutation 注入语义先验；数据上的评分与简化共同决定哪些候选保留。*

因此 concept 不是附在答案后的解释文本，而是会改变下一轮 mutation、crossover 或初始化分布的搜索算子。它把多个成功公式中的共同结构压缩成可复用偏置，并可迁移到下一批候选；若删除 concept 后搜索速度不变，它就没有证明自己提供了有效抽象。

![概念从各 expression island 的优良样本中抽象并跨岛引导探索](../images/lecture_11/slide_p067.png)

*图 18：第 67 页。每个 island 暴露局部高分结构，LLM 抽象共同 concept 后再把它写回种群；闭环的收益应由新区域发现速度验证。*

![概念逐阶段暴露原本未被局部符号变异触达的新搜索岛](../images/lecture_11/slide_p070.png)

*图 19：第 70 页。先识别线性、幂律、指数等结构，再用这些抽象提出跨岛候选；这是 concept guidance 相比纯局部 mutation 的核心作用。*

### 7.2 结果与案例

共同进化的价值需要通过发现质量、简洁性和可解释性共同检验，而不应只看训练误差。案例展示这些指标如何在实际规律发现中相互制约。

课件报告 concept guidance 加速发现，LaSR 即使用本地 Llama-3-7B 也超过 PySR；这里的“超过”指在给定符号回归任务、搜索预算和评价指标下，LaSR 找到目标结构的比例或公式质量优于该实验中的 PySR 配置，而不是证明它对任意科学数据都更好。用户提示能把“应考虑对称性、幂律”等领域先验写入 concept library，从而改变下一轮候选分布；它也可能把错误先验带入搜索，所以仍需无提示对照和独立数据验证。

在 Coulomb's law 数据上，正确结构应体现 inverse-square、与两电荷成正比、交换电荷对称。PySR 的式子需约 10 步化简才回到真值，并含较多常数；LaSR 结果约 4 步化简，更简单。concept library 逐步发现 power functions、symmetry 和乘除结构。

但自然语言 concept 不保证真实。LLM 的训练偏见可能制造看似科学的错误抽象，并误导搜索。因此所有 hypothesis 必须回到数据/实验评价，concept 也要有可证伪记录。

![LaSR 相对符号回归基线的结果](../images/lecture_11/slide_p073.png)

*图 20：第 73 页。概念指导提高发现率，人工 hints 还能加入先验；但同一个 evaluator 同时引导与评测会造成闭环偏差。*

concept 应是可复用的符号模式，而非某个答案的文字改写。消融需要比较无概念、静态概念、自动演化概念，以及将概念迁移到新数据集后的收益。

### 7.3 LLM scaling law 示例

把方法用于 LLM scaling law，是检验抽象是否能跨越玩具符号回归的一次机会。该例也说明发现出的概念如何帮助人类比较不同模型族和数据尺度。

传统 scaling law 通常先由研究者指定函数族，再拟合 loss 与参数量、数据量或计算量的系数。LaSR 在 BIG-Bench 204 个任务、55 个模型的观测数据上搜索简洁公式；课件展示的拟合关系表现为：低能力区域中增加 few-shot 示例与较差表现相关，而越过某个能力区间后，更多示例才与提升相关。该公式是对既有模型和任务数据的压缩描述，不能推出“增加示例导致性能变化”的因果结论；验证因果还需要控制模型族、提示格式等混杂因素并做干预实验。

录像继续展示了人机组合的一步：研究者把“shots 存在能力阈值效应”这一 LaSR 发现加入原有 Chinchilla-style scaling law，组合公式在该数据上优于旧 law 和 LaSR 单独发现的式子。这个案例的价值不只是机器给出最终方程，而是搜索结果提供一个人可理解、可再次建模的概念；不过它仍是单一受控数据集上的例子，不能当作新 scaling law 已跨模型族成立。

## 8. 视觉概念的自进化

零样本分类可先让 LLM 为类别生成 visual descriptors，再由 VLM 判断图像是否具有这些特征；descriptor 也能编译成调用检测/裁剪/存在性判断的程序。

![视觉概念描述符把类别名称展开为可由 VLM 检查的属性集合](../images/lecture_11/slide_p084.png)

*图 21：第 84 页。白头、大翼等 descriptor 比类别 token 提供更细监督，但也可能捕捉背景偏差，因此需要跨图像和相似类别对比。*

![视觉 descriptor 可以进一步编译为调用检测和裁剪工具的程序](../images/lecture_11/slide_p085.png)

*图 22：第 85 页。把概念转成可执行判别程序后，系统可以检查用了哪些证据；可解释性来自操作链可审计，而不是自然语言本身必然正确。*

Self-Evolving Visual Concept Library 用 VLM critic 计算图像—概念的对比得分，再通过进化精炼 concepts。目标是让概念既能区分类别，又能跨图像复用。它把 LaSR 的“假设—概念共同进化”推广到视觉输入。

![视觉概念描述符的进化 refinement](../images/lecture_11/slide_p086.png)

*图 23：第 86 页。VLM critic 评价概念描述与类别图像的匹配，系统对描述进行变异和筛选，再把概念用于零样本分类或生成判别代码。*

文字概念提高可解释性，但 critic 可能偏爱数据集背景、颜色等伪相关。应跨域换背景、做反事实编辑，并让概念在独立模型或人工标注上复核。发现系统必须把 hypothesis generation 与 hypothesis verification 分离。

![VLM Critic 用对比得分精炼视觉概念库](../images/lecture_11/05_visual_concepts.png)

*图 24：课件第 87 页。候选视觉描述在不同类别图像上比较；能突出本类且排除相似类别的 concept 获得更高分，并进入下一轮概念进化。*

## 9. 设计原则与复习题

将数学 lemma、科学规律和视觉概念并列后，可以提炼出一组共同标准：候选必须能被客观反馈筛选，抽象必须在新任务上复用。以下要点与问题用于回收这条主线。

- 把 LLM 生成放入有客观反馈的搜索，而非把 fluent output 当发现。
- 同时保存 hypothesis、证据、反例、concept 来源和搜索谱系。
- 用简洁度约束避免纯拟合；用 held-out regimes 检查外推。
- concept 应能改变搜索效率，并接受消融，而不只是事后解释。
- 科学发现下一步必须从 hypothesis generation 走向 experiment design。

课堂问答还提出一种非文本抽象路线：用 LLM latent representation 聚类“可由相似技巧解决”的 theorem，再让 cluster 引导 proof search。它可能比 COPRA 显式生成文本 subgoal 更灵活，但也更难说明一个 cluster 代表什么、是否真正导致成功，以及如何由 kernel 之外的独立实验验证；latent 相似度本身不能充当数学概念发现的证据。

复习时应能回答：COPRA 如何用 proof assistant 修正 hallucination？编译器案例为什么需要更强 auxiliary lemma？LaSR 中 concept library 怎样改变搜索空间？符号回归的拟合公式为何不等于科学定律？conjecturer-prover self-play 的奖励可能被怎样投机？

## 10. 补充阅读

下列材料分别对应形式证明 agent、概念引导符号回归与视觉概念发现，可用于比较不同领域怎样为“新抽象”提供验证器。

- [An In-Context Learning Agent for Formal Theorem Proving](https://arxiv.org/abs/2310.04353)
- [Symbolic Regression with a Learned Concept Library](https://arxiv.org/abs/2409.09359)
