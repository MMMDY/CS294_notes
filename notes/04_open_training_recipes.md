# 第 4 讲：Open Training Recipes for Reasoning in Language Models

> 日期：2025-02-24  
> 讲者：Hanna Hajishirzi（University of Washington / Allen Institute for AI）  
> 幻灯片：[PDF](../slides/04_open_training_recipes.pdf)  
> 录像：[YouTube](https://www.youtube.com/live/cMiu3A7YBks)
> 补充依据：Lecture 4 课堂录像 ASR；口述内容已按课件术语校正，不作逐字稿使用。  
> 阅读顺序：正文按讲授推进与课件页序组织；截图就近对应当前知识点。

如果第 2 讲侧重“为什么评价信号能驱动自改进”，本讲则落到可复现实验的训练配方：数据从哪里来、目标怎样选、预算怎样分配。阅读时应把每个技巧都放回完整流水线，而不是把它当成可孤立套用的模型名称。

## 0. 阅读前需要掌握的训练流水线

训练配方中的阶段名称相似，但它们改变模型的方式并不相同：

- **Pre-training**：在海量无标注文本上预测下一个 token，形成通用语言与知识能力。这里的“无标注”指没有为每条文本另外写任务答案。
- **Mid-training**：仍使用 next-token 目标，但在预训练后期提高高质量、目标领域或长上下文数据的比例，使基座模型的分布向后续任务靠拢。
- **SFT**：在 `(指令, 标准回答)` 上训练，只对回答部分计算监督损失，建立指令格式和基本解题行为。
- **Preference tuning**：用 chosen/rejected 或 reward model 告诉模型多个可行回答中偏向哪一个，主要塑造相对偏好。
- **RLVR**：让当前 policy 生成答案，由答案检查器、单元测试或格式规则返回奖励，再用强化学习更新 policy。
- **Test-time scaling**：训练结束后增加生成长度、采样数或搜索量；它增加单次求解成本，但不更新通用 checkpoint。
- **Checkpoint**：某个训练时刻保存的模型权重及优化器状态。公开中间 checkpoint 才能比较能力究竟在哪个阶段出现。
- **Teacher / distillation**：teacher 是负责生成高质量训练轨迹的强模型；student 通过模仿这些轨迹学习。蒸馏复制的是 teacher 在采样数据中表现出的行为，也会复制其错误与风格偏置。

一条样本从进入训练到产生评测分数，至少经过“来源与许可证检查—清洗去重—生成/标注答案—验证—混合采样—训练—独立评测”。任何一环发生污染或标签错误，都可能被误判为算法收益。

## 1. 课程主旨：开放的不只是权重

这讲以 OLMo 与 Tülu 系列说明如何公开构建现代推理模型。真正可复现的开放生态需要同时公开：预训练/中训练数据与配方、后训练数据混合、模型权重、训练代码、评测和中间 checkpoint。只有开放权重而没有数据与配方，很难研究模型为何有效或失败。

完整训练管线可概括为：

`预训练 → mid-training → SFT → preference tuning → RLVR → test-time scaling`。

![现代语言模型把预训练、后训练与推理时扩展拆成不同阶段](../images/lecture_04/slide_p015.png)

*图 1：第 15 页。先区分 base-model 训练与 post-training；后续的 RLVR 和 test-time scaling 分别改变权重与单次求解计算，不能混作同一预算。*

每一步解决不同问题：预训练从大规模文本学习语言、知识与基本能力；mid-training 用较高比例的目标领域数据调整基座分布；SFT 用示例教模型按指令作答；偏好训练在多个可行回答间塑造风格与人类偏好；RLVR 用可执行验证器的奖励加强可验证推理；推理时扩展则在权重固定后以额外计算交换更高准确率。

![Tülu 的开放 instruction tuning 配方](../images/lecture_04/slide_p025.png)

*图 2：第 25 页。开放对象不只是最终权重，还包括数据来源与混合、训练代码、checkpoint 和评测，使“能力来自哪一步”可以被消融。*

现代配方包含 pre-training、mid-training、SFT、preference tuning、RLVR 与 test-time scaling。pre-training 和 mid-training 都可使用 next-token 目标，但数据分布不同；SFT 模仿标准回答；preference tuning 比较 chosen/rejected；RLVR 根据当前生成结果获得规则奖励；test-time scaling 在权重固定后增加生成或搜索。各阶段的监督对象不同，不能用一个笼统的“更多训练数据”解释。

![Tülu 3 的完整训练配方](../images/lecture_04/01_training_recipe.png)

*图 3：课件第 29 页。SFT、preference tuning 和 RLVR 不是互相替代的三选一，而是从同一 base model 出发、依次塑造能力与行为的后训练阶段。*

## 2. 开始训练前的四项准备

课件强调，成功适配先要准备：

1. **目标能力的有效评测**：否则无法知道数据和训练是否真正有用。
2. **代表性 prompts**：训练与评测都应覆盖真实使用分布。
3. **许可证检查**：数据可下载不等于可用于训练或再分发。
4. **去污染**：训练集与 benchmark 重叠会造成虚假提升。

这是一个重要顺序：先定义能力和测量方法，再收集数据。若先训练再挑指标，很容易只证明模型擅长自己见过的分布。

Tülu 3 的实际流程先为 chat、knowledge、math/reasoning、coding、safety/non-compliance、多语言和精确指令遵循建立开发评测，并保留一部分 hidden evaluation，直到配方确定后才查看。录像把这称为“老式但重要的机器学习做法”：若隐藏集也参与反复调 mix，最终分数就不再是独立证据。复杂推理题的去污染还不能只查完全相同字符串，改写、变量替换和共享解题模板都可能造成实质重合。

## 3. SFT：数据策展与混合

### 3.1 两条并行工作流

SFT 的首要问题不是立刻调参，而是并行建设覆盖任务分布的数据与可靠的处理管线。两条工作流分别解决“数据是否像真实问题”和“样本是否能安全进入训练”。

SFT 数据工作分为：

- **Data curation**：围绕某项能力收集、生成、清洗样本；
- **Data mixing**：平衡聊天、知识、推理、代码、多语言、安全、精确指令遵循等能力。

Tülu 1 混合了 SuperNI、CoT、FLAN V2、OpenAssistant、ShareGPT、Alpaca、Code-Alpaca 等人工与合成数据。Tülu 3 的经验是，真实用户与强模型的交互几乎对所有能力有帮助；安全数据与其他能力相对正交；persona 合成很适合补充特定能力。

字幕补充了两项数据决策。第一，ShareGPT 在早期 chat 评测中很有效，但团队后来因许可证与收集方式不理想而移除，说明“能下载、能涨分”不等于能纳入可再分发配方。第二，mixing 存在真实能力竞争：过多 poem-generation 数据可能伤害数学，过度上采样数学又可能损害创作；配比优化的目标是多能力折中，而非让某个最高分数据源主导批次。

![SFT 需要同时处理数据策展与跨能力数据混合](../images/lecture_04/slide_p037.png)

*图 4：第 37 页。curation 回答“每类能力从哪里获得可信样本”，mixing 回答“不同能力在训练批次中占多少”；二者不能由一个总样本数代替。*

### 3.2 为什么推理数据需要过程

有了样本来源后，还要决定监督只保留最终答案，还是连同中间过程一起保留。本节说明过程数据何时提供有效的学习信号，又会带来哪些伪推理风险。

只有最终答案的样本无法告诉模型如何分配中间计算。CoT 数据能展示分解和局部计算，也便于发现错误，但人工标注昂贵、依赖专家且风格不够多样。

![CoT 数据把复杂答案拆成可学习、可检查的中间步骤](../images/lecture_04/slide_p043.png)

*图 5：第 43 页。过程监督提供答案如何得到的示例，但不是天然可信的真实思维记录；它仍需做正确性、重复与格式检查。*

可选来源各有取舍：

| 来源 | 优势 | 局限 |
|---|---|---|
| 人工 CoT（如 GSM8K） | 高质量、自然 | 规模小、成本高 |
| PAL（Program-Aided Language）/ 程序执行轨迹 | 将中间计算交给解释器，可执行验证 | 只覆盖可编程问题，语言解释较弱 |
| LLM 自生成 CoT | 易扩展、多样 | 质量受 teacher 限制 |

### 3.3 Persona-driven 合成

当人工数据不足时，合成不是简单让模型自问自答；关键在于怎样刻画用户意图并维持任务多样性。Persona-driven 方法提供了一种可控的扩展接口。

![Hybrid data creation 将既有数据混合与 persona 合成结合起来](../images/lecture_04/slide_p045.png)

*图 6：第 45 页。已有资源带来稳定覆盖，persona-driven 生成补足目标能力和长尾场景；二者都需要后续质量过滤。*

Tülu 3 从约 25 万 persona 出发，定向合成约 15 万困难数学题、5 万小学数学题、3.5 万 Python 题和 3 万精确指令遵循样本，再由 GPT-4o/Claude 等生成逐步解答。persona 不是装饰性角色扮演，而是用于改变问题背景、专业领域和难度，增加长尾覆盖。

![Persona 池通过任务条件映射为不同能力的数据分布](../images/lecture_04/slide_p049.png)

*图 7：第 49 页。persona 先改变问题的角色、场景和约束，再由 teacher 生成题目与解答；多样性来自任务条件而非仅替换措辞。*

![Persona 驱动的多能力数据生成](../images/lecture_04/02_persona_data.png)

*图 8：课件第 50 页。同一 persona 池被映射到困难数学、小学数学、代码和精确指令遵循任务，再由强 teacher 生成解答；多样性来自任务条件，而不只是措辞变化。*

结果显示，增加 persona 数学数据持续改善 MATH；小学数学对 GSM8K 更直接。使用 self-consistency/voting 删除无多数答案的题后，只保留约 60% 数据，MATH 基本不降，GSM8K 反而提高。这支持一个实用结论：**经验证的小数据可胜过未经筛选的大数据**。

![投票过滤先比较多条推理轨迹的最终答案，再决定是否保留样本](../images/lecture_04/slide_p054.png)

*图 9：第 54 页。这里的 voting 是数据质量过滤器：没有一致答案的样本被移出训练集，而不是在部署时给用户投票。*

![筛选约 60% 数据仍达到相当或更好性能](../images/lecture_04/slide_p055.png)

*图 10：第 55 页。结论是有针对性的质量过滤可提高数据效率，而不是随机删除 40% 数据。去重、难度、多样性、答案可验证性都属于筛选变量。*

Persona generation 改变题目分布，self-consistency 过滤推理轨迹；两者一个扩展覆盖面，一个提高标签可靠性。混合还需覆盖对话、知识、推理、代码、多语和安全，因为平均分提升可能掩盖单项退化。

![能力驱动的数据混合避免让单一任务族主导 SFT](../images/lecture_04/slide_p057.png)

*图 11：第 57 页。data mix 应按聊天、知识、推理、代码、安全和多语等能力明确配比；只优化平均分会掩盖某类能力的退化。*

## 4. Preference Tuning：DPO 与 PPO

偏好数据为同一 prompt 提供 chosen/rejected 回答。它对聊天风格和 Arena 类评测影响很大，也能延续 SFT 能力，但通常增益小于首次 SFT。

### 4.1 两条优化路线

SFT 确立基本行为后，偏好信号决定模型在多个可行回答间偏向哪一个。PPO/RLHF 与 DPO 的差异，正来自它们对这一信号的建模和优化方式不同。

- **PPO/RLHF**：先训练 reward model，再在线采样并最大化奖励，同时用 KL 项约束 policy 不要偏离 reference model。
- **DPO**：将最优 policy 与 reward 的关系代入偏好似然，直接在离线偏好对上训练，不显式维护 reward model。
- **SimPO**：不使用 reference model。
- **Length-normalized DPO**：按回答长度归一化 log-likelihood，降低长答案天然占优的问题。

![RLHF 将偏好数据、奖励模型和在线 policy 更新串成闭环](../images/lecture_04/slide_p071.png)

*图 12：第 71 页。PPO 路线需要先由偏好数据训练 reward model，再把当前 policy 的生成送入它评分；这解释了它较高的工程复杂度。*

![DPO 与 PPO 的数据流差异](../images/lecture_04/03_dpo_ppo.png)

*图 13：课件第 78 页。DPO 直接让 policy 学偏好对；PPO 先训练 reward model，再对当前 policy 的在线 generations 给奖励，因此更复杂但反馈更贴近当前分布。*

Tülu 3 最终选择 length-normalized DPO。系统比较发现 PPO 通常比 DPO 高约 1 个百分点，但实现更复杂、显存占用更高、吞吐更低；DPO 因便宜而更适合快速开发。

课件的消融表明，高质量数据往往比优化算法名称更重要。on-policy prompts、judge 选择、SFT 起点和长度偏差都会改变结果；若这些未固定，“DPO vs. PPO”并不是纯算法对照。

### 4.2 真正重要的因素

算法名称常掩盖了更决定结果的工程变量。比较两条路线之后，本节把注意力转回偏好数据质量、长度偏置和评测设计这些更普遍的因素。

消融的优先级大致是：

1. 高质量、适配目标分布的偏好数据；
2. on-policy 或接近当前模型分布的回答；
3. 合适的 prompts 混合；
4. 最后才是 DPO/PPO 算法差异与 reward model 尺寸。

更大的 reward model 不保证更好的下游 policy。一个 RM 即使 pairwise accuracy 较高，也可能在 policy 优化进入分布外区域后被利用。

![优化 reward model 过久导致真实质量下降](../images/lecture_04/slide_p094.png)

*图 14：第 94 页。代理 reward 持续上升并不代表人类偏好同步上升；模型会利用长度、格式或措辞等评分盲点。*

RLVR（Reinforcement Learning with Verifiable Rewards）用精确答案、测试或格式约束返回可复算的奖励，从而减少语言风格投机；但规则只验证被编码的性质：final answer 正确不保证 CoT 忠实，测试通过不保证程序安全。因此应同时报告训练 reward、独立 benchmark、人工偏好与分布外结果。

## 5. RLVR：可验证奖励的强化学习

神经 reward model 会产生过度优化：policy 找到高分但无意义的格式或内容。对于数学和精确指令任务，可以用确定性 verifier：

\[
r(x,y)=\mathbf{1}[\mathrm{verify}(x,y)=\mathrm{true}].
\]

Tülu 3 从 SFT/DPO checkpoint 出发，分别使用 GSM8K、MATH、IFEval persona 和 BBH/FLAN prompts，配套答案或规则 verifier，再用 PPO 训练。训练只需要最终答案或可验证约束，不需要人工中间 CoT。

![规则奖励把答案检查函数直接接到 RL policy 的训练环中](../images/lecture_04/slide_p097.png)

*图 15：第 97 页。奖励可以是正确答案、单元测试或格式规则的 0/1 输出；它更难被语言风格投机，但只能验证编码进检查器的性质。*

![RLVR 的训练接口由任务、生成回答与验证函数构成](../images/lecture_04/slide_p103.png)

*图 16：第 103 页。中间 CoT 不必有人工标注，关键是 final answer 能稳定交给 verifier；若基础策略从不产生正确候选，稀疏奖励仍无法启动学习。*

![用规则验证器替代神经 Reward Model](../images/lecture_04/04_rlvr.png)

*图 17：课件第 99 页。Verifier 对 response 做确定性检查并返回 0/1；policy 的探索仍由 RL 完成，但 reward 不再依赖一个可被利用的神经评分器。*

课件观察到 GSM8K、MATH、IFEval、BBH 的任务得分随训练提高，且在该实验预算内没有出现“训练 reward 上升、独立质量下降”的典型神经 RM 过度优化现象。更大 base model 的增益更明显，可解释为它在训练初期更容易采样到少量正确轨迹，使二元 verifier 返回非零奖励；如果 policy 从不生成正确答案，只有 0/1 最终奖励就无法指出应该修改哪一步。因此 RLVR 不是新的 RL 范式，而是“已有推理先验的 policy + 可复算奖励”的组合。

风险仍包括：答案提取漏洞、等价答案未被识别、格式投机，以及 verifier 只验证结论而不验证推理。设计 verifier 时必须做 adversarial tests。

![RLVR 的实际训练曲线](../images/lecture_04/slide_p107.png)

*图 18：第 107 页。不同任务的提升速度和波动不同；强 base policy 更容易先探索到可获非零奖励的轨迹，解释了为何 RLVR 常随规模增强。*

## 6. s1：小数据与预算强制

s1 展示极简推理配方：`s1K 数据 + budget forcing`。

![顺序与并行 test-time scaling](../images/lecture_04/slide_p138.png)

*图 19：第 138 页。顺序扩展延长单条轨迹，并行扩展采样多条路径后聚合；公平比较必须固定总 token、模型调用和延迟。*

s1 从 59K 问题筛到 1K，再蒸馏长轨迹；budget forcing 在模型准备输出结束标记时插入 `Wait`，让模型继续生成推理，或在预设 token 上限处截断。它改变的是解码何时允许结束，而不是凭空增加推理能力；只有模型已学会利用草稿检查或修正时才有效。完整消融应覆盖无筛选数据、不同样本数、不同 token budget 与重复 `Wait` 次数。

![s1 的小数据训练与推理时预算强制](../images/lecture_04/05_s1.png)

*图 20：课件第 142 页。左侧用 1,000 条困难且多样的样本训练，右侧在推理时追加 “Wait” 强制继续思考；图中把 data efficiency 和 test-time scaling 放在同一配方里。*

### 6.1 数据筛选

s1 的“小而强”并不是随机缩小数据集，而是先找到最能诱发有效推理的样本。下面聚焦这种筛选如何把训练预算集中到高价值轨迹。

从 59K 问题依次按质量、难度和多样性筛到 52K、24K，最终只取 1K；用 Gemini 或 DeepSeek-R1 蒸馏推理轨迹和答案。目标是保留困难、覆盖广且 teacher 能正确解决的样本，而非扩大数量。

![s1K 通过质量、难度和多样性把 59K 问题筛到 1K](../images/lecture_04/slide_p128.png)

*图 21：第 128 页。筛选是分阶段收缩：先去掉低质量，再保留足够难且不重复的题；“小数据”不是随机子采样。*

### 6.2 Budget forcing

高质量轨迹还不保证模型会在困难题上用足计算；Budget forcing 直接把推理长度与结束行为纳入训练约束，补上这层控制。

达到初始停止点时追加 “Wait”，迫使模型继续检查和推导；到预算上限时截断。它是一种顺序 test-time scaling。课件报告 s1 在部分 MATH 设置上超过当时 o1，并比较了顺序扩展与 rejection sampling 等并行扩展。

![Budget forcing 通过插入 Wait 延后模型的停止行为](../images/lecture_04/slide_p134.png)

*图 22：第 134 页。它控制的是何时允许生成结束：到初始停止点继续思考，到硬预算再截断；额外 token 只有被用于检查或推导时才有价值。*

需要注意，强制更长并不保证更好。它依赖模型已经学会利用额外 token 纠错，否则会产生重复、漂移或改变正确答案。

## 7. 预训练与 Mid-training

OLMo 2 使用两阶段 base-model 训练：

- **Pre-training**：约 99% 预算、万亿 token，数据广泛且非结构化，学习率 warmup 后 cosine decay；
- **Mid-training**：约 1% 预算、约 50B token，学习率线性降到 0，显著上采样高质量领域数据、指令数据与合成数据。

mid-training 的经济学是：高质量数据太少，不适合在整个预训练中保持高占比，却适合在最后阶段集中使用，使 checkpoint 转向目标能力。

讲者将 pre-training、post-training 与 test-time inference 称为三条大体正交的改进方向：前两者改变权重，后一条改变单题计算。因而比较“训练配方”时应把 base checkpoint、后训练数据和推理预算分别报告；若最终系统同时改变三者，不能把全部收益归给 RLVR 或某一份 SFT mix。

![Mid-training 在短末期阶段提高高质量和领域数据的比例](../images/lecture_04/slide_p147.png)

*图 23：第 147 页。预训练承担规模化通用建模，mid-training 用较小预算重新配比数据和学习率；它不是 SFT 的同义词。*

## 8. 可复用训练清单

前面的方法可以组合成一条端到端流水线。以下清单按实际落地顺序排列，用于在开始大规模训练前逐项核对关键假设。

1. 冻结独立评测并做污染扫描。
2. 建立能力分类和数据来源/许可证台账。
3. SFT 前做格式、去重、答案验证和数据混合消融。
4. 偏好数据优先保证 judge 质量和 prompt 分布，再比较 DPO/PPO。
5. 可验证任务优先 RLVR，同时攻击 verifier。
6. 分别报告训练计算、推理计算、准确率、长度和失败类型。
7. 公开 seeds、配置、数据版本和 checkpoint，才能复现实验曲线。

## 9. 复习问题与阅读

复习时应能解释：为什么 preference-data 质量通常比 DPO/PPO 选择更重要？RLVR 为何在强 base model 上突然有效？persona 如何增加任务分布而不仅是语言风格？mid-training 与 SFT 的目标有何不同？budget forcing 应怎样与并行采样公平比较？

- [Tülu 3](https://arxiv.org/abs/2411.15124)
- [Unpacking DPO and PPO](https://arxiv.org/abs/2406.09279)
- [OpenScholar](https://arxiv.org/abs/2411.14199)
