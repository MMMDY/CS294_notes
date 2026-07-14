# 第 7 讲：Multimodal Agents - From Perception to Action

> 日期：2025-03-17  
> 讲者：Caiming Xiong（Salesforce AI Research）  
> 幻灯片：[PDF](../slides/07_multimodal_perception_action.pdf)  
> 录像：[YouTube](https://www.youtube.com/live/n__Tim8K2IY)
> 补充依据：Lecture 7 课堂录像 ASR；口述内容已按课件术语校正，不作逐字稿使用。  
> 阅读顺序：正文按讲授推进与课件页序组织；截图就近对应当前知识点。

第 6 讲讨论如何让多模态 agent 在网页与现实环境中自主探索；本讲进一步拆开“看见”和“做对”之间的链路。它依次考察真实 GUI 基准、可扩展轨迹、视觉行动训练与长视频记忆，最终汇成从感知到行动的完整接口。

## 0. 阅读前需要掌握的感知—行动概念

- **GUI agent**：通过鼠标、键盘、触控或结构化 API 操作图形界面的 agent；任务状态位于应用和操作系统中，不只存在于对话文本里。
- **Visual grounding**：给定截图和语言目标，输出目标控件的位置或坐标。它回答“点哪里”，尚未回答“为什么现在要点”。
- **Trajectory（轨迹）**：从初始状态到结束的一系列 `(观察, 思考/状态摘要, 动作, 环境反馈)`。只有动作序列而没有对应观察，无法判断动作在当时是否合理。
- **Demonstration**：人类或已有 agent 成功完成任务的轨迹，用于模仿学习/SFT。它提供正例，但通常不包含失败动作为什么错误。
- **Inner monologue / thought**：模型在动作前生成的文本计划或状态总结；它能帮助分解任务，但最终动作是否正确仍需环境检验。
- **Online evaluation**：模型真的进入可交互环境执行动作；**offline evaluation** 只在已记录页面/轨迹上预测下一步，不能完整测量错误恢复。
- **Online memory**：数据流到来时不断更新的压缩状态；适合直播视频或持续交互，但早期丢失的细节难以恢复。
- **Offline retrieval memory**：先保存并索引完整数据，问题到来后再检索原始片段；存储和预处理成本更高，但可重新访问细节。
- **Temporal grounding**：把问题或事件定位到视频中的具体帧/时间段，而非只给整段视频一个描述。

第 6 讲重点是“如何搜索动作”，本讲还追问 policy 从哪里获得可执行轨迹、如何跨 GUI 统一动作表示，以及长时视觉证据怎样进入当前决策。

## 1. 多模态 Agent 的三层问题

本讲将 coding、web、mobile、desktop 和 physical agent 统一为三层：

1. **Environment / Benchmark**：环境必须可重置、可扩展，并能按执行结果评价；
2. **Data**：需要覆盖多应用、多平台、多模态的长轨迹；
3. **Model / System**：统一视觉—语言—推理—行动，并能处理长上下文和长期记忆。

仅提升 VLM 的图像问答分数不等于 agent 能力。agent 必须先把“目标元素是什么、在哪里”的感知结论 grounding 到当前界面的可执行坐标或控件，再在动作改变界面后更新任务状态；答对一张静态图片并不检验这条闭环。

![多模态 agent 将环境、数据与模型系统三个层次共同纳入设计](../images/lecture_07/slide_p012.png)

*图 1：第 12 页。环境决定任务是否可执行和重置，数据决定是否覆盖真实轨迹，模型决定如何感知、推理和行动；三层缺一不可。*

## 2. OSWorld：真实计算机环境

### 2.1 旧 benchmark 的缺口

要评价视觉 agent，不能只把现有文本网页任务换成截图。先检查旧基准遗漏了哪些真实交互因素，才能理解 OSWorld 的设计取舍。

Mind2Web 主要提供离线 demonstration，不能执行或交互学习；WebArena 有环境，但局限在少数网站和简化动作空间。真实办公任务会跨浏览器、文件系统、终端、电子表格等多个应用。

OSWorld 用虚拟机提供完整 OS、任意桌面/Web 应用和真实界面。每个任务由四部分组成：

- 自然语言 instruction；
- 初始状态配置，例如下载文件、打开 spreadsheet；
- agent 观察与动作循环；
- 针对最终 VM 状态的 execution-based evaluator。

![OSWorld 的虚拟机交互与执行式评测](../images/lecture_07/01_osworld.png)

*图 2：课件第 11 页。任务配置先重建初始状态，agent 读取 screenshot/a11y tree 并执行鼠标键盘动作，最终由 VM 状态而不是回答文本判分。*

### 2.2 可重配置任务

真实桌面环境会随版本、账号和初始状态变化，静态任务集很快会失效。OSWorld 因此把“任务能否重新搭建”纳入 benchmark 本身。

例如“将最近几天收据写入 bookkeeping spreadsheet”：配置文件先把 `.xlsx` 和收据图片下载到桌面，打开 LibreOffice；结束后导出结果文件，并用 fuzzy sheet rules 比较指定单元格范围。这样评测的是环境状态，不是 agent 的口头声明。

观察可包含 instruction、screenshot、accessibility tree、SoM 和终端输出；动作可通过 PyAutoGUI 执行鼠标与键盘。循环直到 agent 输出终止动作。

![OSWorld 把虚拟机中的多应用任务作为统一的 agent 环境](../images/lecture_07/slide_p020.png)

*图 3：第 20 页。真实工作流可跨浏览器、文件和桌面应用；最终评测读取 VM 状态，而不是由模型描述自己是否完成。*

### 2.3 数据与基线结论

环境设计是否有价值，最终仍要由任务分布和基线差距验证。本节用数据规模、评测协议与模型表现来定位当时视觉 agent 的真实短板。

OSWorld 包含 369 个真实任务，覆盖 Web、桌面应用、OS 文件 I/O 和跨应用工作流。每条都有人类任务描述、初始化配置和自定义 evaluator。

录像补充说，任务集中还专门加入了一小组 **infeasible tasks**，用于检查 agent 能否识别目标在当前环境不可完成并拒绝盲目操作。这个维度很重要：若 benchmark 只给可完成任务，持续尝试通常不会受罚，模型便学不到“何时应该说不”。执行评测除最终成功外，还应单列错误承诺、无谓状态修改和合理拒绝。

基线比较 Mixtral、CogAgent、GPT-4、Gemini Pro、Claude 3 等，并测试 a11y tree、截图、二者组合和 SoM。主要观察：

- 当时 LLM/VLM 与人类差距很大，模型在任务类型间波动，人类更稳定；
- 更高截图分辨率通常更好；
- 更长的文本历史有益，但 screenshot-only 历史不一定有益且成本高；
- 同一 VLM 在不同 OS 的表现高度相关，说明瓶颈有一部分来自模型本身；
- 模型对 UI layout 和视觉噪声不鲁棒。

截图-only 是更统一的长期方向，但当前阶段 a11y/tree/API 仍可提供关键结构。工程上可以渐进融合，而非为了“纯视觉”提前放弃可靠信号。

![OSWorld 的执行式任务评价](../images/lecture_07/slide_p018.png)

*图 4：第 18 页。配置同时规定 VM 初始状态、观察/动作接口和读取最终状态的 evaluator；这使真实桌面任务可复现，而非靠 LLM judge 看截图打分。*

![OSWorld 基线中的分辨率与轨迹上下文](../images/lecture_07/slide_p025.png)

*图 5：第 25 页。更高截图分辨率通常改善视觉定位；文本轨迹保留更长历史有益，而堆叠截图容易迅速耗尽上下文。*

这组结果说明记忆表示必须因模态而异：动作与关键状态可压缩成文本，原始像素宜按需保留。跨 OS 的性能相关性表明共性瓶颈存在，但不能据此忽略快捷键、窗口管理和控件语义差异。

## 3. AgentTrek：从教程合成轨迹

### 3.1 数据来源

真实 GUI 轨迹昂贵且难以覆盖长尾操作，AgentTrek 的核心贡献就在于重新利用人类已写好的操作教程。下面说明如何从自然语言教程得到监督信号。

没有一个可直接爬取的大规模 GUI trajectory 语料；人工演示又昂贵。互联网却有大量“如何在某软件完成某任务”的教程，隐含任务、前置条件、步骤和预期结果。

AgentTrek 流程为：

1. 自动抓取并分类 GUI 教程；
2. 标注/改写平台、软件版本、任务、依赖、逐步说明和预期结果；
3. agent 在真实环境中按教程做 **guided replay**（教程提供步骤骨架，agent 仍需根据当前界面定位并执行动作）；
4. 保存真实观察、动作、推理和反思轨迹。

![AgentTrek 从互联网教程收集、标注并复放 GUI 操作步骤](../images/lecture_07/slide_p037.png)

*图 6：第 37 页。教程文本需要先识别平台、前提和目标，再成为可执行提示；直接把网页文字当动作标签会忽略当前 GUI 状态。*

![AgentTrek 通过 Guided Replay 合成可重放轨迹](../images/lecture_07/02_agenttrek.png)

*图 7：课件第 40 页。Tutorial 提供任务骨架，agent 在真实 GUI 中逐步执行；成功/失败检查、反思和最终 HTML record 一起构成可训练轨迹。*

它比模型凭空生成动作更 grounded，也比人工逐步操作便宜。数据覆盖多个网站和领域，在 WebArena 上带来提升。

教程提供长尾任务知识，guided replay 降低纯生成轨迹的幻觉。但网页改版、地区/登录状态和教程中的省略步骤仍会导致失败，因此应保存时间戳、环境快照与每步 grounding 证据。

### 3.2 局限与下一步

教程带来规模，却不天然保证轨迹可执行、界面不过时或目标足够多样。了解这些噪声来源，才能把 AgentTrek 放在后续合成数据方法的正确位置。

教程可能过时、跳步或假定隐含状态；guided replay 也可能复制低效操作。SFT 只能模仿成功轨迹，无法充分利用失败与环境奖励。课件建议与 OSWorld 结合，从 SFT 进一步转向环境中的 RL。

![Guided replay 在真实界面中将教程步骤落到具体观察和动作](../images/lecture_07/slide_p039.png)

*图 8：第 39 页。教程给出语义骨架，agent 仍要在当前截图中定位控件、执行动作并根据环境反馈处理与教程不一致的情况。*

## 4. TACO：让 MLLM 学会 CoT + Action

开放 MLLM 在细粒度 OCR（Optical Character Recognition，光学字符识别）、视觉定位/计数、多步识别、外部知识等复杂题上仍弱。TACO 构造 **Chains-of-Thought-and-Action（CoTA）**：模型在推理中调用 OCR、检测、定位、深度估计、crop/zoom、跨模态相似度、语言模型、知识库、计算器和方程求解等工具。

![TACO 将视觉推理所需的工具调用显式纳入中间轨迹](../images/lecture_07/slide_p047.png)

*图 9：第 47 页。TACO 的问题不是“能否回答图片”，而是困难问题是否需要 OCR、定位、计算或外部知识等中间 action 才能可靠解决。*

![TACO 的模型生成与程序化 CoTA 数据管线](../images/lecture_07/03_taco.png)

*图 10：课件第 54 页。上半部分由 MLLM 生成 CoTA/CoT/Direct 并验证，下半部分用对象标注和模板程序化生成可执行轨迹；最终统一解析后进入训练集。*

核心不是把工具列表放进 prompt，而是用合成 CoTA 做 finetuning：每条轨迹把思考、工具调用、工具返回和后续推理交错记录，使模型学习何时调用何种工具，以及如何把返回结果用于下一步，而非只会输出工具语法。

![Synthetic CoTA pipeline 交错生成问题、工具调用、返回结果与答案](../images/lecture_07/slide_p053.png)

*图 11：第 53 页。训练样本必须让 action 的返回结果影响后续 reasoning；若删除 action 仍可作答，这类轨迹会鼓励无意义的工具格式。*

课件结论（百分比均指对应论文在指定 benchmark 与训练配方下的比较，不应外推为所有多模态任务的通用增益）：

- 在论文所用 8 个 benchmark 与相同模型规模下，CoTA finetuning 的平均分高于只在 prompt 中提供少量 CoTA 示例的 few-shot 对照，说明动作模式需要写入参数才能稳定调用；
- 最佳配方在 8 个 benchmark 上平均超过 instruction-tuned baseline 1–4%，MMVet 最多约 15%；
- 经过动作必要性和正确性筛选的较小 CoTA 集，在论文平均指标上高于混入更多 CoT/direct 样本的训练集；这里比较的是数据构成，不是证明样本越少越好；
- 去掉 action-useless 数据会提升表现；
- 程序化数据能改善个别 benchmark，但未提高平均值。

因此应验证动作是否真正提供了中间信息，而不是把带工具格式的数据都视为优质 agent 数据。

![TACO 的 CoTA 数据质量消融](../images/lecture_07/slide_p058.png)

*图 12：第 58 页。较小但经过筛选的数据优于更大的混合集；移除不需要工具的样本反而提升，说明模型要学“何时调用”，不只是动作语法。*

CoTA 把 reasoning token 与 OCR、检测、定位、深度估计等 action 交错。程序化样本能覆盖组合，但若答案无需 action，模型可能学会伪调用。评测应检查 action necessity、调用结果是否被后续推理真正使用，以及错误工具返回时能否恢复。

## 5. AGUVIS：统一纯视觉 GUI Agent

### 5.1 问题

有了网页和桌面轨迹后，仍会出现表示割裂：不同 GUI 平台、动作格式和数据源各自训练一个模型。AGUVIS 从这一碎片化问题出发，追求统一的纯视觉接口。

Web 用 HTML，desktop 用 AXTree，mobile 用 XML；即使同平台，不同 benchmark 的 click/hover/type/select API 也不同。文本表示和动作接口碎片化导致迁移困难。纯 reactive 低层动作还缺少高层规划。

![不同平台的 HTML、AXTree 与 XML 表示导致 GUI agent 接口碎片化](../images/lecture_07/slide_p064.png)

*图 13：第 64 页。相同视觉控件会在不同平台暴露完全不同的文本树和动作 API；AGUVIS 用截图和坐标试图把这些接口统一起来。*

AGUVIS 的三个设计对应三个缺口：

- 用截图统一 perception 和坐标动作空间；
- 专门训练 visual action grounding；
- 为多步任务加入显式 inner monologue。

![AGUVIS 以截图作为跨 Web、桌面与移动端的统一输入输出接口](../images/lecture_07/slide_p069.png)

*图 14：第 69 页。纯视觉路线统一了观察和坐标动作空间，却把 UI 元素识别、分辨率适配与点击确认都压到视觉 grounding 上。*

纯视觉接口避免 HTML/a11y tree 在不同平台上的表示不一致，却更依赖分辨率和视觉稳健性。inner monologue 对难任务更有帮助，说明高层推理不应与坐标预测混成一个无结构步骤。

### 5.2 两阶段训练

统一接口不意味着跳过基础能力；模型要先学会“元素在哪儿”，再学会“为完成任务怎样操作”。两阶段训练正对应 grounding 与端到端决策这两个层次。

1. **Stage 1**：超过 100 万 GUI grounding 样本，学习元素识别与坐标映射；
2. **Stage 2**：约 3.5 万带 inner monologue 的多步轨迹，学习规划、状态跟踪和动作生成。

Stage 1 还使用 **grounding packing**：把同一截图上的多个指称—坐标对组织成一个多轮样本，避免为每个元素重复编码整张图，并让模型比较同一视觉布局中的多个目标。Stage 2 的 monologue 由强模型根据截图、任务目标和已知动作轨迹补写，因而是用于训练的解释性中间变量，不应被当作人类操作员的真实思维记录。

![AGUVIS 的数据收集把元素 grounding 与多步 agent 轨迹分开建设](../images/lecture_07/slide_p073.png)

*图 15：第 73 页。第一阶段需要大量局部 UI 对齐样本，第二阶段需要较少但完整的任务轨迹；二者监督目标不同，不能简单混成一个数据池。*

![AGUVIS 的 Grounding 与 Planning 两阶段训练](../images/lecture_07/04_aguvis.png)

*图 16：课件第 72 页。第一阶段把图像观察映射到动作位置，第二阶段加入任务、历史和 inner monologue；两阶段分别解决“点得准”和“知道为何点”。*

离线在 Mind2Web、AndroidControl，在线在 Mind2Web-live、AndroidWorld 评价。两阶段都有贡献；inner monologue 对高层推理和低层 grounding 都重要，尤其改善难题。虽然只在 Web 和 mobile 轨迹训练，模型能迁移到 desktop，支持统一视觉接口的价值。

录像中的组合实验把较小 AGUVIS grounder 接到 GPT-4o planner 后仍获得很强表现，说明一些端到端失败的瓶颈是“知道该做什么，却点不准位置”。同时，第二阶段规划训练还会反过来修正部分 grounding error：上下文中的子目标能消除单看截图时的指称歧义。工程上因此要分别报告 planner decision accuracy、element grounding accuracy 与最终 task success，不能只靠更大 planner 掩盖坐标错误。

需要注意，坐标动作对分辨率、缩放、窗口位置很敏感。实际系统仍要做 coordinate normalization、目标可见性检查和点击后状态确认。

纯视觉统一了 Web、desktop 和 mobile 的观察接口，但也主动放弃了 DOM/AXTree/XML 中已经结构化的角色、标签与层级。录像将跨平台迁移视为其主要优势，而不是证明结构化观察已经无用；在可访问性树质量较高的应用中，视觉与树融合仍可能比 pixel-only 更可靠。

## 6. 长视频：在线与离线记忆

### 6.1 BLIP-3-Video / xGen-MM-Vid

GUI 轨迹关注离散界面状态，长视频则要求模型在连续时间里保留事件线索。先看在线处理路线，它们试图在输入流到来时逐步压缩和更新上下文。

标准 VideoLM 对每帧独立编码后拼接，长视频很快达到数十万 token。BLIP-3-Video 用 sequential temporal encoder 和 grouped memory，把整段视频压缩到约 32–128 个视觉 token；对比方法可能需要 4,608 个。

![长视频的关键瓶颈是帧数累积带来的视觉 token 爆炸](../images/lecture_07/slide_p084.png)

*图 17：第 84 页。逐帧独立编码后直接拼接会把时长线性映射为上下文长度；在线记忆的目标是在读取过程中压缩而不丢失关键事件。*

![Temporal encoder 通过分组记忆顺序处理视频帧](../images/lecture_07/slide_p087.png)

*图 18：第 87 页。模型不是先收齐所有帧再一次性注意，而是逐步读取、更新 memory 并输出少量 token；这是它能处理长流的核心结构。*

![BLIP-3-Video 用 Temporal Encoder 压缩视频](../images/lecture_07/05_blip3_video.png)

*图 19：课件第 88 页。多帧先经过共享 image encoder，再由 temporal encoder 汇总为少量 token 输入语言模型；时间信息在压缩阶段被整合。*

编码器逐步读帧、从 memory 读取并写回，用时间戳 embedding 保留顺序。它可视为**在线记忆**：视频到来时持续压缩。消融显示更多帧/适量 token 能提升表现，但压缩过强会丢失细节。

### 6.2 GenS：离线检索记忆

在线记忆受上下文预算制约，而允许预处理的视频可以构建更丰富的索引。GenS 代表另一条路线：先离线整理，再在问答时检索真正相关的片段。

仅用 CLIP 相似度选帧难以理解时间关系、复杂语言和多跳问题。GenS 把选帧建模为生成任务，输出相关帧或时间段及置信度。

![CLIP 相似度检索容易漏掉依赖时间关系和语言条件的关键帧](../images/lecture_07/slide_p100.png)

*图 20：第 100 页。单帧余弦相似度无法表达“先发生什么、后发生什么”及复杂指令条件；GenS 因此预测连续 frame spans 而非只挑孤立帧。*

![视频帧数与 token 数的扩展消融](../images/lecture_07/slide_p096.png)

*图 21：第 96 页。更多帧只有在 temporal encoder 与 token budget 能承载时才有益；均匀采样会遗漏短暂关键事件。*

![GenS 生成相关帧区间及置信度](../images/lecture_07/06_gens.png)

*图 22：课件第 102 页。GenS 不只计算单帧相似度，而是让长上下文 VideoLLM 生成 frame span；下方曲线显示增加可用帧数时的问答收益。*

GenS-Video-150K 含 15 万视频，平均 647.5 秒，平均约 20% 帧被标为相关并有细粒度置信度。模型基于 Aria MoE（Mixture of Experts，混合专家模型；每次前向只激活部分专家，约 3.9B 参数），训练目标是输出 JSON 格式的离散帧编号或连续时间 span；推理时先以 1 FPS 取帧，再在每个 256-frame 窗口中滑动预测。这里“提升长视频 QA”指：先由 GenS 选择证据帧，再交给问答模型后，论文报告的指定长视频问答和 temporal-grounding 指标优于其比较基线；它并不表示检索到的每个 span 都是完整因果证据。

二者关系：BLIP-3-Video 在读取过程中形成紧凑状态，适合在线流；GenS 从已存视频中按问题检索证据，适合离线 RAG。复杂 agent 可以先用离线检索找片段，再用在线编码器精读。

![GenS 的训练与推理流程](../images/lecture_07/slide_p103.png)

*图 23：第 103 页。GenS 根据用户问题生成相关帧选择，弥补 CLIP 仅凭静态语义相似检索、难以表达事件顺序的缺陷。*

在线 memory 适合随视频流到来维护压缩状态，离线 GenS 适合问题到来后回访已存原视频。组合系统可先用在线摘要粗定位时间段，再让生成式 sampler 从原始帧中精选证据，最后保留时间戳，使回答能追溯到具体画面而非只依赖压缩摘要。

## 7. 总结框架

不同论文分别优化数据、感知表示、动作接口或记忆，但系统能力取决于它们是否对齐。下表按组件汇总每项工作解决的瓶颈与仍未闭合的接口。

| 组件 | 本讲系统 | 主要问题 |
|---|---|---|
| Environment | OSWorld | 可重置、跨应用、执行评测 |
| Data | AgentTrek、TACO | 轨迹合成、工具使用过程 |
| Grounding + Reasoning | AGUVIS | 纯视觉跨平台行动 |
| Online memory | BLIP-3-Video | 长序列压缩 |
| Offline memory | GenS | 按任务检索相关帧 |

复习时应能解释：为什么 execution-based evaluator 仍可能不完整？AgentTrek 的 guided replay 怎样降低幻觉？为什么 CoTA finetuning 优于 few-shot 工具提示？AGUVIS 两阶段分别学什么？在线压缩与离线检索应如何组合？

## 8. 补充阅读

以下论文可按“真实环境—轨迹扩展—统一视觉行动—长视频记忆”的顺序延伸阅读，并与本讲的端到端框架交叉对照。

- [OSWorld](https://arxiv.org/pdf/2404.07972)
- [AGUVIS](https://arxiv.org/pdf/2412.04454)
