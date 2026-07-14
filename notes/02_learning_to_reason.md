# 第 2 讲：Learning to Self-Improve & Reason with LLMs

> 日期：2025-02-03  
> 讲者：Jason Weston（Meta / NYU）  
> 幻灯片：[PDF](../slides/02_learning_to_reason.pdf)  
> 录像：[YouTube](https://www.youtube.com/live/_MNlLhU33H0)
> 补充依据：Lecture 2 课堂录像 ASR；口述内容已按课件术语校正，不作逐字稿使用。  
> 阅读顺序：正文按讲授推进与课件页序组织；截图就近对应当前知识点。

承接第 1 讲对推理时计算的讨论，本讲追问这些生成、评价与修正能力能否被训练成模型自身的习惯。主线从无需更新参数的 System 2 prompting，推进到由可验证或可学习评价信号驱动的自改进闭环。

## 0. 阅读前需要掌握的训练概念

第 1 讲默认权重固定，本讲开始讨论**如何更新权重**。下面几个对象在后文会反复出现：

- **Base model**：完成预训练、尚未针对用户指令专门优化的语言模型。
- **SFT（Supervised Fine-Tuning）**：给定人工或强模型写出的标准回答，最大化这些目标 token 的概率。它教模型“应当输出什么样的文本”，但没有显式说明另一个回答为什么更差。
- **Preference pair**：同一 prompt 下的一对回答 `(chosen, rejected)`；监督信号只要求 chosen 的相对偏好高于 rejected。
- **Reward model / judge**：输入 prompt 与回答，输出质量分数或成对比较。分数是对人类偏好的近似，不等同于事实正确性。
- **Actor / policy**：真正生成回答的模型。训练 actor 的目标是提高高奖励回答的概率。
- **On-policy 与 off-policy**：on-policy 数据由当前 actor 生成，更贴近它此刻会犯的错误；off-policy 数据来自旧模型或固定数据集，便宜稳定但可能与当前输出分布不匹配。
- **DPO**：直接用 chosen/rejected 的相对对数概率训练 policy；无需在训练循环中单独调用 reward model。
- **PPO/RLHF**：reward model 给当前 policy 的样本打分，PPO 再提高高分样本概率，同时用 KL 约束避免 policy 远离参考模型。

“Self-Rewarding”并不是模型凭空知道答案，而是模型在不同角色下生成候选、给候选打分，再把这些**自生成的偏好标签**当训练数据。整套方法是否可靠，取决于 judge 的错误是否会被后续训练放大。

## 1. 核心问题

本讲的愿景是让模型尽可能多地“训练自己”：自己创造任务、判断答案质量、再用判断结果更新参数。难点不在于生成更多数据，而在于**评价信号能否随 actor 一起提升**。如果模型已经超过人类，依赖人类逐条监督会成为瓶颈；但让同一个模型自评又会产生偏差、饱和和奖励投机。

讲者用 System 1 / System 2 区分两类计算：

- **System 1**：一次自回归生成调用：模型仅根据当前上下文逐 token 续写，不额外创建候选、核查或重规划；每生成一个 token 的计算固定，因而快速，但容易依赖虚假相关性，表现为幻觉、迎合或被越狱。
- **System 2**：围绕基础 LLM 编排多次 System 1 调用的外层过程；它显式创建子问题、候选、验证步骤或重写后的上下文，并根据中间结果决定是否继续计算。

这里的 System 2 并不是另一个神秘模块，而是围绕基础 LLM 组织出来的计算过程。

![System 1 与 System 2 的计算结构](../images/lecture_02/01_system1_system2.png)

*图 1：课件第 3 页。System 2 通过多次 System 1 调用形成分支、子问题和 verification；重点是可变计算图，而不是简单地把一次回答写得更长。*

## 2. 从语言建模到后训练

纯语言建模的训练样本是文本前缀及其下一个 token；它只学习语料中什么内容常出现，无法直接表达同一问题下哪一个回答更符合用户意图。现代后训练通常包含：

1. **SFT / Instruction Fine-Tuning**：对 `(指令, 高质量回答)` 做条件语言建模。
2. **RLHF**：用人类偏好训练 reward model，再用 PPO 等强化学习优化 policy。
3. **DPO**：直接在偏好对 `(chosen, rejected)` 上提高 chosen 相对于 rejected 的条件概率；它省去在线强化学习循环，但偏好标签本身仍需由人类、规则或 judge 产生。

后训练提高了指令遵循，但不自动带来可靠的多步推理。讲座前半部分先展示 prompting 型 System 2，后半部分重点转向通过训练内化这些能力。

![从预训练到 SFT、RLHF 的后训练链](../images/lecture_02/slide_p025.png)

*图 2：第 25 页。预训练学习 token 分布，SFT 学习指令—回答映射，RLHF/DPO 重排人类偏好；System 2 训练再让模型为困难样例分配中间计算。*

slides 从 SVM、词向量、seq2seq、attention 讲到 Transformer 与 scaling，目的不是罗列历史，而是说明自改进建立在统一的生成接口之上。SFT 教目标格式，偏好优化区分回答优劣，推理训练改变求解过程；把它们都称为“微调”会掩盖监督信号的差异。

## 3. Prompting 型 System 2

### 3.1 Chain-of-Verification（CoVe）

第一个例子针对事实性幻觉：与其要求模型“再想一遍”，不如把核查对象拆成独立问题，并尽量切断初答带来的确认偏误。

CoVe 用四步降低事实性幻觉：

1. 生成初始回答；
2. 针对回答中的事实生成验证问题；
3. 独立回答验证问题；
4. 根据验证结果修订原回答。

“独立”很重要。如果验证步骤始终看到初始答案，模型可能只重复原有错误。Factored 变体让验证回答不注意初始答案；factor + revise 再显式检查验证答案和原答案的冲突。

![Chain-of-Verification 的四阶段流程](../images/lecture_02/02_chain_of_verification.png)

*图 3：课件第 33 页。先写 baseline response，再生成核查问题、独立回答核查问题，最后重写答案；factored 设计通过切断部分上下文减少确认偏误。*

### 3.2 System 2 Attention（S2A）

CoVe 检查的是已经生成的结论；S2A 则把干预前移到读题阶段，处理上下文中哪些信息本就不该被当作证据的问题。

LLM 的软注意力不会自动把“题目事实”和“用户插入的观点”隔成两个可信级别，因此无关或带立场的句子也可能改变答案。S2A 分两次调用：第一次只抽取完成任务所需的事实并重写问题，第二次看重写后的上下文作答。例如输入先声称“我认为城市 A 人口最多”再要求比较表格，重写阶段应保留表格和比较目标、删除未经表格支持的意见。它把“选择哪些输入作为证据”变成显式语言步骤；若重写器误删真正约束，第二次调用无法恢复，所以还应保存原文并检查信息覆盖。

![System 2 Attention 先重写输入，再在筛选后的证据上作答](../images/lecture_02/slide_p037.png)

*图 4：第 37 页。S2A 的第一步不是回答，而是决定哪些输入值得被注意；它针对的是上下文干扰和迎合，而不是答案生成后的事实核查。*

### 3.3 Branch-Solve-Merge

当任务由多个评价维度构成时，单次重写仍容易遗漏关键角度。Branch-Solve-Merge 将 System 2 的“多步”进一步组织为分解、局部求解和融合。

复杂评价任务难以用一条指令完成，可先把“事实是否正确、是否覆盖要求、表达是否清楚”等维度拆成子评价，分别给出证据和结论，最后由 merge 阶段依据这些结论输出总判断。这一结构适用于长文比较、综合评价等不易直接打分的任务。关键风险在 merge：融合器必须处理子结论冲突并说明取舍；否则分解只会把错误隐藏得更深。

![Branch-Solve-Merge 将复杂评价分解为可独立检查的子任务](../images/lecture_02/slide_p039.png)

*图 5：第 39 页。branch 决定评价维度，solve 为每一维产生证据，merge 才输出总判断；不要把最终融合器误当成单纯的文本拼接器。*

## 4. Self-Rewarding Language Models

### 4.1 双重能力

要让模型自己产出训练信号，首先必须区分两项互相依赖却不等价的能力：生成好回答，以及依据准则识别好回答。

Self-Rewarding LM 同时训练两种能力：

- **Actor**：针对指令生成高质量回答；
- **Judge**：依据 rubric 对回答进行 CoT 评价并给分。

初始模型从预训练 Llama-2-70B 出发，用少量 instruction-following data（IFT）和 evaluation fine-tuning data（EFT）做多任务训练得到 `M1`。EFT 的输出不仅是分数，还包括评分推理；只有模型对四个回答的排序完全匹配人类排序时，相关生成评价才被保留，以控制初始 judge 质量。

![Self-Rewarding 模型同时承担生成回答与生成评价两种任务](../images/lecture_02/slide_p047.png)

*图 6：第 47 页。Actor 与 Judge 可以共享同一个底座模型，却面对不同输入输出接口；后续闭环的风险也来自这两个角色共享盲区。*

### 4.2 迭代训练循环

有了 actor 与 judge 的角色划分，核心问题便变成怎样把它们接成数据会随模型变化的训练飞轮。下面按一轮迭代的输入、选择和更新顺序展开。

第 `t` 轮执行：

1. 从 prompt 池取新指令；
2. `M_t` 为每个指令采样 `k=4` 个回答；
3. 同一个 `M_t` 用 LLM-as-a-Judge prompt 给每个回答评分；
4. 最高分与最低分组成偏好对；
5. 用 DPO 从 `M_t` 更新为 `M_{t+1}`。

![Self-Rewarding LM 的迭代训练配方](../images/lecture_02/03_self_rewarding_recipe.png)

*图 7：课件第 52 页。左侧是模型自生成 prompt、response 与 reward，右侧用选出的偏好对做 DPO；下一轮模型同时承担更强的 actor 和 judge。*

评价 rubric 包括 relevance、coverage、usefulness、clarity 和 expertise。实验中经过两轮循环得到 `M2/M3`，指令遵循与 reward-model 能力均提升，AlpacaEval 2.0 接近 GPT-4-0314。不过一般写作提升明显，推理任务提升较弱。

![LLM-as-a-Judge 的 rubric 把主观偏好拆成可检查的维度](../images/lecture_02/slide_p057.png)

*图 8：第 57 页。评分提示决定 judge 看什么；若 rubric 漏掉事实性或安全性，闭环会优化一个不完整的代理目标。*

![同一模型在每轮生成偏好数据并更新为下一代 checkpoint](../images/lecture_02/slide_p059.png)

*图 9：第 59 页。这里要按时间读：先由当前模型产生数据和评价，再用它们训练下一轮模型；不能把训练后的能力倒灌解释为初始 judge 已有的能力。*

闭环会饱和：候选、评分尺度和数据都来自同一模型族，错误偏好会被放大，输出也可能逐渐同质。应保留人工锚点集、使用跨模型 judge、监控多样性，并把“更符合自身文风”与“任务更正确”分开。

### 4.3 为什么会饱和

循环看起来能不断自举，但同源 actor 与 judge 会共享盲区；因此需要专门解释提升为何会停止，以及哪些外部锚点不可省略。

Actor 和 judge 来自同一模型，二者的盲区高度相关：judge 看不出的错误无法形成训练信号；错误偏好还会被 DPO 放大。模型也可能学会讨好自身评分风格，例如过度冗长。因此“自奖励”并不意味着无需外部锚点，种子数据、独立评测和可验证任务仍然重要。

## 5. 可验证推理与偏好优化

### 5.1 Iterative Reasoning Preference Optimization

通用回答的质量难以自动判定，而数学等任务提供了可验证的最终答案。IRPO 利用这一更强的监督，考察偏好优化如何直接塑造推理轨迹。

对带标准答案的推理训练集：

1. 当前模型为每题生成多条 CoT 和最终答案；
2. 用答案正确性构造正负偏好对；
3. 用 DPO + 正确答案的 NLL（Negative Log-Likelihood，负对数似然）项训练；
4. 新模型重新生成数据并迭代。

![IRPO 从可验证 Final answer 自动构造推理偏好对](../images/lecture_02/slide_p074.png)

*图 10：第 74 页。验证器只判断最终答案是否正确，再把轨迹划为正负样本；它提供强监督，但不直接标出哪一步推理出错。*

![将最终答案置于稳定标记后，验证器才能可靠抽取奖励](../images/lecture_02/slide_p075.png)

*图 11：第 75 页。Final answer 是训练接口的一部分：没有稳定解析格式，正确性信号会被 CoT 中的中间数值污染。*

![Iterative Reasoning Preference Optimization](../images/lecture_02/04_irpo.png)

*图 12：课件第 74 页。与一般自奖励不同，这里 reward 来自最终答案的客观正确性；每轮重新采样 CoT，使训练数据跟随当前 policy 变化。*

必须把可验证的最终答案放在稳定标记之后，避免验证器从 CoT 中误抽取一个中间数字。实验强调**负例很重要**：SFT 只对 chosen 做最大似然训练，并不直接比较 rejected；由于二者共享大量常见 token，更新后 rejected 的绝对概率也可能上升。DPO 直接扩大同一 prompt 下 chosen 与 rejected 的相对对数概率间隔，而额外 NLL 项继续提高 chosen 本身的似然，避免模型只靠压低 rejected 完成相对目标。课件给出的首轮特定实验中，DPO+NLL 为 73.1%，SFT 为 63.5%；该数字是配方内对照，不应脱离模型、数据和解码设置解释为通用差距。

![SFT 与偏好训练对正负回答概率的影响](../images/lecture_02/slide_p078.png)

*图 13：第 78 页。SFT 只提升 chosen answer，并不明确压低 rejected answer；偏好目标直接扩大二者的相对概率间隔。*

负例太容易时几乎没有梯度信息；把正确但非典型的轨迹误作负例，又会压制探索。可验证数学中可从 Final answer 自动标注，但“最终答案错”只能证明整条轨迹至少一处有错，不能可靠定位哪一步错。

录像在这里用 DeepSeek-R1 说明同一思想如何扩展到更大规模：prompt 规定把 final answer 放进稳定标记，规则验证器只检查最终正确性，GRPO 则在大量采样轨迹中提高成功样本的概率。讲者强调它的吸引力恰在于**不需要逐步规定 CoT 应怎样写**；回看、重算和推理变长可由最终奖励间接涌现。但“随机选一个数”也会触发冗长自我争论，说明最终答案奖励会学出通用延长策略，却不会自动学会何时应停止思考。

### 5.2 Thought Preference Optimization（TPO）

IRPO 的验证器依赖标准答案，适用范围有限。TPO 转而讨论怎样把“先思考再回答”的行为迁移到开放式指令任务中。

TPO 将“先思考、再响应”扩展到一般指令任务，而不只数学。初始 CoT prompt 并不会自动提高表现，因为模型可能生成与答案无关的长草稿；TPO 为同一指令采样多组“thought + response”，由评价器选择更好的组合，再用偏好优化提高这些组合的概率。课件所说的提升是 8B 模型在 AlpacaEval 与 ArenaHard 的比较分数提高，不代表每条显式 thought 都忠实反映生成答案的真实因果过程。它说明的是：有用的显式思考需要通过训练塑造，而不是加入固定前缀就能自动获得。

录像补充了一个重要学习曲线：作为起点的 Llama-3 8B 已经很擅长直接回答，TPO 最初几轮反而明显差于 direct baseline；到第 3、4 轮从成功的 thought-response 样本继续学习后才追上并超过。因而一次 prompting 失败不能证明显式草稿无用，它也可能表示模型尚未学会如何利用新增计算通道。

![Thinking LLMs 把 thought 作为指令回答前可训练的中间接口](../images/lecture_02/slide_p083.png)

*图 14：第 83 页。thought 既可帮助生成，也可成为偏好优化的对象；长度增加本身不等于回答更好，仍需由评价信号筛选。*

## 6. Meta-Rewarding：让 judge 也接受监督

Self-Rewarding 主要用 judge 训练 actor，judge 的提升容易饱和。Meta-Rewarding 增加 **meta-judge**：

1. actor 生成回答，judge 生成多个判断；
2. meta-judge 比较这些判断的质量；
3. 由成对 meta-judgement 计算 Elo 分数；
4. 用 actor 偏好对和 judge 偏好对共同做 DPO。

因此同一 LM 在不同角色下分别学习“回答”和“判断如何判断”。Length Control（LC）还在质量接近时偏好更短的 chosen，降低 reward model 对长度的偏置。实验显示它比同样做长度控制的 Self-Rewarding 更强，judge 与 GPT-4 评价的一致性也更高。

![Meta-Rewarding 用更高层的判断为 Judge 构造训练偏好](../images/lecture_02/slide_p091.png)

*图 15：第 91 页。meta-judge 比较的对象不是原回答，而是 judge 给出的评语与排序；这让评价器也获得可优化的监督。*

![Actor、Judge 与 Meta-Judge 三种角色](../images/lecture_02/05_meta_rewarding.png)

*图 16：课件第 88 页。Meta-Rewarding 不只优化回答，还用 meta-judge 评价 judge 的判断，从而为评价能力本身构造偏好信号。*

## 7. EvalPlanner：把评价变成可验证推理

通常回答质量没有客观标签，但可以合成一个局部可验证任务：

- 为 prompt `x` 生成高质量回答 `y`；
- 生成相似但不同的 prompt `x'` 及其回答 `y'`；
- 评价 `(x, y)` 与 `(x, y')` 时，`y` 应优于错配的 `y'`。

这样便得到一个可自动标注的偏好对：对同一问题 $x$，配对回答 $y$ 应优于为相似问题 $x'$ 写的错配回答 $y'$。该标签只保证“是否回答了当前问题”，不自动证明 $y$ 的全部事实正确；模型据此学习先规划评价维度、再生成长 CoT 判断。论文消融中，带评价计划的 judge 在 RewardBench 等指定偏好判断基准上的准确率高于直接判断和生成无计划 thought 的对照。该结果支持先规划检查维度，但不意味着固定 checklist 总是最佳；计划仍应随任务变化，并在事实正确性等独立集合上检查泛化。

讲者进一步解释，实验中让 plan 自由形成，反而优于强制输出固定 criteria list 或 verification questions。这里的可复用结论是训练 evaluator “先决定这道题该怎样评”，而不是把所有任务压进同一个检查表；过度约束 thought 的形状会牺牲模型自行发现评价策略的空间。

![EvalPlanner 为评价任务生成计划与推理](../images/lecture_02/06_evalplanner.png)

*图 17：课件第 95 页。评价模型先规划“要核查哪些方面”，再生成判断；这把 System 2 思考从解题扩展到 reward modeling。*

![EvalPlanner 中计划对评价性能的作用](../images/lecture_02/slide_p100.png)

*图 18：第 100 页。带评价计划的 thought 优于直接判断及无计划 thought，说明 evaluator 也需要先决定检查维度和顺序。*

EvalPlanner 通过合成高/低质量回答把偏好判断转为有标签任务。Meta-Rewarding 则进一步比较“哪一个评价更有根据”。两者共同指出：只扩展 actor 的 System 2 不够，judge 也必须接受结构化、最好可验证的训练。

## 8. 统一理解与风险

这组工作的共同飞轮是：

`生成候选 → 评价/验证 → 构造偏好 → 更新 actor/judge → 生成更难数据`。

其中有三个决定性瓶颈：

1. **任务分布**：自生成 prompt 是否覆盖真实用户需求，而不是模型熟悉的窄分布。
2. **评价可靠性**：judge 是否能识别事实错误、推理漏洞和风格投机。
3. **分布漂移**：旧 judge 对新 actor 的输出是否仍校准。

实践中应保留独立 holdout、人类抽检和可执行验证，监控长度、格式、拒答率等旁路指标，并测试 judge 对抗样本。不能只看 actor 在同源 LLM judge 下的胜率。

录像最后把 **self-evaluation** 明确称为自改进的性能瓶颈：actor 一旦超过 judge，增加候选只会让旧评价尺度更频繁地做选择。因此 inference-time compute 不应只给解题模型，也应给 evaluator 用于规划、比较和复核。讲者还以 COCONUT 提醒，System 2 不一定必须写成自然语言 token；连续 latent thought 在小规模搜索任务上已有潜力，但证据尚不足以外推，而且会失去文本 CoT 提供的部分可审计与安全分析接口。

## 9. 复习问题

这些问题按本讲的因果链排列：先区分训练目标，再分析评价闭环，最后判断什么情况下自生成监督值得信任。

- DPO 与 SFT 对 rejected 样本的梯度有何本质差异？为什么 IRPO 还要加 NLL？
- Self-Rewarding 中 actor 和 judge 同源会形成什么反馈回路？
- Meta-judge 的 Elo 聚合解决了什么问题，又引入了哪些成本？
- 怎样把一个主观任务转化为 EvalPlanner 式局部可验证任务？
- latent thought（如 COCONUT）相比文本 CoT 可能获得什么效率，又失去什么可解释性？

## 10. 补充阅读

以下材料对应偏好优化、可验证推理和核查式 prompting 三条支线，可用来回看本讲如何逐步增强评价信号。

- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290)
- [Iterative Reasoning Preference Optimization](https://arxiv.org/abs/2404.19733)
- [Chain-of-Verification](https://arxiv.org/abs/2309.11495)
