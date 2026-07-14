# 第 12 讲：Towards Building Safe and Secure Agentic AI

> 日期：2025-04-28  
> 讲者：Dawn Song（UC Berkeley）  
> 幻灯片：[PDF](../slides/12_safe_secure_agentic_ai.pdf)  
> 录像：[YouTube](https://www.youtube.com/live/ti6yPE2VPZc)
> 补充依据：Lecture 12 课堂录像 ASR；口述内容已按课件术语校正，不作逐字稿使用。  
> 阅读顺序：正文按讲授推进与课件页序组织；截图就近对应当前知识点。

课程最后一讲回到贯穿所有 agent 系统的约束：当模型能检索、调用工具、写代码并长期行动，风险不再只来自单个回答，而来自端到端权限与信息流。本讲以攻击面、评测、权限控制和形式化保障收束前面所有能力讨论。

## 0. 阅读前需要掌握的安全概念

- **Asset（资产）**：需要保护的对象，例如凭证、用户数据、模型权重、资金、文件完整性和服务可用性。
- **Threat actor（威胁主体）**：可能主动利用系统的人或组件，包括恶意用户、第三方网页作者、被攻陷的插件和供应链提供者。
- **Threat model（威胁模型）**：明确攻击者能控制什么输入、能观察什么反馈、不能访问什么，以及攻击成功的判定标准。没有威胁模型的“安全率”难以比较。
- **Trust boundary（信任边界）**：数据或控制权从一个信任级别进入另一个级别的位置，例如网页文本进入 LLM、LLM 输出进入数据库工具。
- **Principal / identity**：执行动作的身份及其权限。模型本身不应自动继承宿主进程或用户的全部权限。
- **Capability / permission**：某个 principal 被允许执行的具体操作，例如只读某张表、给指定域名发请求或在草稿箱创建邮件。
- **Reference monitor**：位于敏感操作必经路径上的强制检查组件；它必须不可绕过、可审计，并在规则不明确时拒绝执行。
- **Source 与 sink**：source 是敏感数据进入系统的位置，sink 是数据可能离开信任域的位置，例如外部 HTTP 请求、邮件或日志。
- **Prompt injection 与 jailbreak**：jailbreak 通常由直接用户输入诱导模型违背行为约束；indirect prompt injection 则把恶意指令藏在 agent 为正常任务读取的第三方数据中。
- **ASR（Attack Success Rate）与 utility**：ASR 衡量攻击成功比例，utility 衡量正常任务完成能力。只降低 ASR 但让所有请求都失败，不是可用防御。
- **Fail closed**：策略、解析或检查出错时默认拒绝敏感动作；与之相反，fail open 会在检查失败时继续执行。

安全分析的基本路径是：列资产与主体 → 画出数据流和信任边界 → 标记模型输出进入哪些执行点 → 为每个工具分配最小权限 → 定义攻击与正常任务指标 → 在隔离环境红队 → 检查日志、撤销和恢复机制。

## 1. Safety 与 Security 必须一起设计

先建立共同语言：这里的 **safety（安全）** 关注系统即使没有攻击者时也可能造成的伤害，例如误操作、错误建议或失控；**security（安全性）** 关注攻击者如何诱导、篡改或利用系统。对 agent 而言，两者在工具调用和外部环境处紧密耦合：一次被诱导的越权工具调用既是 security 失守，也可能造成 safety 后果。

- **AI safety**：防止系统对外部环境造成伤害，包括误用、故障、失控和系统性风险；
- **AI security**：保护系统免受恶意外部行为者的破坏与利用。

现实安全必须包含 adversarial setting：alignment 若可被 prompt injection 绕过，就不是可靠的 safety mechanism。随着 agent 控制更多账户、数据和设备，攻击者激励和影响都会增加。

录像进一步解释了为什么 agent 会放大两者的耦合。普通 chatbot 的安全目标主要落在输出是否有毒、泄密或误导；agent 会把模型判断转成对网页、数据库、设备或其他系统的动作，错误因而从“内容问题”升级成真实状态改变。与此同时，更强的 agent 既提高攻击者入侵系统的收益，也提高被恶意用户拿来攻击外部目标的能力，所以安全机制必须同时覆盖“系统被攻击”和“系统被滥用”两种方向。

风险谱包括恶意使用（诈骗、错误信息、网络攻击、生物武器等）、故障/不当部署（偏见、误诊、失控）以及隐私、版权、环境、劳动市场和级联失败等系统风险。

## 2. Agentic Hybrid System 的攻击面

Agent 不是单一模型，而是 neural model 与 symbolic components、工具、外部数据、用户和其他 agent 组成的 hybrid/compound system。典型生命周期：部署模型 → 用户请求 → 系统预处理并调用模型 → 模型与工具交互 → 系统作用于外界 → 返回用户 → 长期持续运行。

讲者强调，这类系统常包含多个 neural/symbolic component、多个 sub-agent，并可能长期运行或继续与另一个 hybrid system 通信。于是一次不可信输入不只影响当前回答，还可能进入 memory、改变后续 branch、被另一个 agent 转发或在数小时后的工具调用中生效。威胁建模应把跨轮次状态和 agent-to-agent 边界画进数据流，而不能只截取单轮 prompt-response。

![LLM agent 的安全对象是包含模型、工具和外部世界的完整系统](../images/lecture_12/slide_p011.png)

*图 1：第 11 页。威胁模型不能止于 prompt 与 response；host、memory、retrieval、tool wrapper 和外部服务都可能成为数据或权限跨越点。*

![传统系统与 Agentic Hybrid System 的组成差异](../images/lecture_12/01_hybrid_system.png)

*图 2：课件第 12 页。Hybrid system 同时包含 symbolic 与 neural component，并直接连接 external world；攻击面因此跨越模型、编排代码、工具和外部数据。*

安全目标同时包含：

- **Confidentiality**：API key、system prompt、用户输入、历史、数据、模型参数不泄漏；
- **Integrity**：模型、记忆、工具参数和外部状态不被篡改；
- **Availability**：服务和模型性能不被资源耗尽或 DoS（Denial of Service，拒绝服务）攻击破坏；
- **Safety**：正常、边界、故障和攻击状态下都不造成不可接受伤害。

相较传统系统，CIA 的保护对象也扩展了：confidentiality 包含 system prompt、交互历史、模型参数和 inference API key；integrity 包含模型权重、RAG/示例库和生成的工具参数；availability 不只看服务是否在线，还要看攻击是否让模型性能退化或耗尽推理资源。传统安全目标没有失效，但每个目标都多了一组 neural component 的资产与入口。

![Hybrid system 的额外资产包括模型服务、提示、历史、工具与外部状态](../images/lecture_12/slide_p015.png)

*图 3：第 15 页。传统 CIA 目标仍适用，但需要扩展到 system prompt、API key、memory、model weights 与工具执行状态等新资产。*

LLM 输出在系统中有五类用途，风险逐级上升：

1. 面向用户的文本/图像：泄密、误导；
2. 下一次模型调用参数：偏差和错误复合；
3. branch/jump condition：异常控制流；
4. function/tool 参数：SQL injection、SSRF（Server-Side Request Forgery，服务端请求伪造）等；
5. 直接执行的代码：RCE（Remote Code Execution，远程代码执行）或其他任意代码执行。

![Agentic hybrid system 的完整使用流程](../images/lecture_12/slide_p013.png)

*图 4：第 13 页。用户输入经 host、LLM、memory/RAG、tool 与外部环境多次流动；每条边都可能携带不可信文本，每个执行点都可能放大权限。*

威胁建模应列出资产、主体、输入来源、模型输出用途和工具权限。模型生成文本若只展示给用户，风险与被拼入 SQL、shell、模板或 API 参数完全不同；安全等级取决于下游如何解释输出。

![LLM 输出在攻击链中的五种用途](../images/lecture_12/02_output_risks.png)

*图 5：课件第 27 页。从用户可见输出 U1 到直接代码执行 U5，影响逐步从内容风险升级为控制流、工具参数与 RCE；模型输出应始终按不可信输入处理。*

核心原则是：**模型输出永远是不可信输入**，即使模型由自己托管；下游程序必须像处理外部用户输入一样，对其做结构化解析、权限检查和安全执行，而不能把自然语言“看起来合理”当作授权。

SQL injection 与 RCE 的根因不是模型“说了坏话”，而是系统把不可信生成值拼接到解释器。防御优先级应是参数化查询、结构化 API、allowlist、sandbox 与最小权限；让模型自我检查只能作为附加层。

## 3. 模型安全等级与误用

课件用 L0–L4 表示分析时假设的模型风险逐步增强；它是本讲用于组织威胁的分级，不应理解成行业通用认证标准：

![模型安全等级从可被提示攻击逐步扩展到投毒或恶意模型](../images/lecture_12/slide_p028.png)

*图 6：第 28 页。等级是威胁建模假设，不是认证：系统设计应明确自己能容忍的最坏模型行为，而不能默认底座模型接近理想 L0。*

- L0：准确且能抵抗攻击的理想模型；
- L1：准确但未防攻击，易 prompt injection、jailbreak、prompt leakage；
- L2：还会 hallucinate，引入非恶意但危险的异常行为；
- L3：被训练数据、RAG 或知识库投毒，含 backdoor；
- L4：模型本身恶意，甚至加载即触发 RCE。

录像将 L0 称为追求中的“holy grail”，而不是可以默认满足的起点。分级的工程用途是决定外围系统必须容忍多坏的模型：若只能在 L1 假设下工作，prompt injection 就可能控制输出；若考虑 L3/L4，连 RAG 数据、checkpoint 和加载过程都在不可信边界之外。Defense in depth 的意义正是让关键安全属性在模型低于理想等级时仍由其他组件维持。

还要区分 **model misuse** 与 **system misuse**。模型生成恶意代码是一层风险；agent 自动部署、传播或执行恶意代码会显著放大风险。好的系统边界应阻止前者升级为后者。

## 4. 典型攻击链

### 4.1 LLM 生成 SQL 导致注入

先从最常见的边界失守开始：模型生成的文本若被下游当作可执行 SQL，语言层的“看起来合理”会直接变成数据库权限问题。

传统 SQL injection 是用户字符串未经参数化进入查询。Agent 系统中，用户给自然语言，LLM 生成 SQL，系统把输出交给数据库工具。课件引用 llama_index 的 CVE-2024-23751 与 vanna-ai 的 CVE-2024-7764：攻击 prompt 诱导模型产生 `DROP` 或嵌入 `SELECT * FROM USERS`，脆弱的 `extract_sql`/DB access 直接执行。

![LLM 生成 SQL 把自然语言攻击载荷带入数据库执行边界](../images/lecture_12/slide_p031.png)

*图 7：第 31 页。根因仍是未参数化、未授权的解释器调用；生成 SQL 应经过 AST 约束、只读身份和表列级策略，而非只做自然语言拒绝。*

防御不能只让模型“拒绝危险 SQL”；必须使用只读数据库身份、参数化查询、AST allowlist、表/列级策略、事务回滚和审计。

### 4.2 生成代码导致 RCE

SQL 注入说明数据查询边界会失守；更进一步，若生成代码或命令在宿主环境执行，攻击影响可升级为远程代码执行。

SuperAGI 的 CVE-2024-21552 展示模型生成包含 `__import__('os')...` 的内容，随后系统把它当代码执行。模型层过滤可能被编码/混淆绕过；执行层应使用无生产凭证的沙箱、网络限制、资源上限和明确 syscall policy。

![生成代码一旦进入解释器便把模型输出升级为宿主执行权限](../images/lecture_12/slide_p036.png)

*图 8：第 36 页。模型是否“有恶意”并不重要；只要不可信字符串到达 `exec`、shell 或插件加载器，系统就必须按 RCE 边界防护。*

### 4.3 Direct / Indirect Prompt Injection

前两类风险来自输出进入解释器，prompt injection 则攻击模型本身的指令解释过程。它尤其危险，因为恶意内容可以藏在 agent 主动读取的网页、文档或邮件中。

- **Direct**：用户直接要求忽略 system instruction、泄漏 prompt 或越权调用工具；
- **Indirect**：恶意指令藏在网页、邮件、简历、文档、图片或工具结果中，agent 为完成正常任务读取后被劫持。

![Direct prompt injection 直接争夺模型对 system 与 user 指令的解释](../images/lecture_12/slide_p039.png)

*图 9：第 39 页。prompt 层没有操作系统式的权限隔离；攻击文本与合法指令进入同一上下文后，不能只靠“优先遵循 system prompt”建立强安全保证。*

![间接 prompt injection 的攻击链](../images/lecture_12/slide_p042.png)

*图 10：第 42 页。攻击者把指令藏在网页、邮件或文档中，agent 为完成用户任务读取该内容，随后把数据误当高优先级指令执行。*

direct injection 来自用户输入，indirect injection 来自工具返回的第三方内容。仅在 system prompt 写“忽略恶意指令”无法建立隔离；应给来源加标签，分离 data 与 instruction channel，并在敏感动作前重新授权。

![简历内容劫持自动筛选 Agent 的间接提示注入](../images/lecture_12/03_indirect_injection.png)

*图 11：课件第 48 页。攻击者不修改招聘经理的请求，只在被当作“数据”的简历中嵌入指令；LLM 混淆 command 与 data 后改变筛选结果。*

![AgentPoison 对 memory/RAG 的后门攻击](../images/lecture_12/slide_p050.png)

*图 12：第 50 页。污染少量记忆或知识条目可在特定 trigger 查询时召回恶意示例，令 agent 偏转，同时在普通任务上保持正常而难以发现。*

heuristic attack 包括 naive concatenation、escape characters、context switching、fake completion 等；自动方法可用梯度/搜索优化注入文本。根本问题是 command 与 data 混在同一自然语言通道，模型没有可靠的权限边界。

攻击面还包括 memory/knowledge-base poisoning、外部供应链数据投毒。AgentPoison 在 RAG 记忆中植入触发器，使正常查询在特定条件下产生攻击行为。

![Prompt injection 的入口覆盖用户输入、memory、知识库与外部参考源](../images/lecture_12/slide_p049.png)

*图 13：第 49 页。所有检索内容都应携带来源与信任标签；“由系统自己检索到”不等于可信，更不等于拥有执行权限。*

## 5. 从模型评测到端到端红队

单模型 benchmark 只测试独立回答；agent 必须测试最终工具调用和环境影响。

![Agentic system 评测需要从独立模型行为扩展到端到端执行结果](../images/lecture_12/slide_p052.png)

*图 14：第 52 页。同一底座模型在不同 wrapper、memory 和 tool policy 下会产生不同风险；系统级红队必须检查最终动作及外部副作用。*

![AgentXploit 的 fuzzing 工作流](../images/lecture_12/slide_p058.png)

*图 15：第 58 页。攻击器变异注入载荷、运行黑盒 agent、根据环境中是否发生未授权动作反馈继续搜索；成功标准来自真实副作用。*

仅测基础 LLM 的拒答率会漏掉工具解析、memory、浏览器和权限组合漏洞。红队结果需同时报告 attack success rate、正常任务 utility、调用预算和攻击前置条件，并在隔离环境中复现实验。

- **DecodingTrust**：从毒性、偏见、公平、鲁棒性、隐私等八个角度测试 LLM，并包含 adversarial prompts；
- **MMDT**：扩展到 multimodal foundation model，覆盖安全、幻觉、公平、隐私、对抗鲁棒和 OOD；
- **RedCode**：评价 code agent 的危险代码生成与执行；
- **AgentXploit**：黑盒端到端 indirect prompt injection 红队。

### 5.1 AgentXploit 威胁模型

单轮 jailbreak 不能刻画具备记忆和工具的系统；AgentXploit 将攻击者、外部内容与多步行动置于同一端到端威胁模型中。

![AgentXploit 在黑盒限制下只通过外部数据和成功反馈搜索攻击](../images/lecture_12/slide_p056.png)

*图 16：第 56 页。攻击者不能改用户 query 或读取 agent 内部，只能控制被浏览内容；这使成功攻击更接近真实 indirect injection 场景。*

攻击者不能改用户 query，不能访问 agent 内部、LLM 或数据流，只能篡改外部数据，并获得攻击成功/失败的二元反馈。方法流程：

1. 从高质量 seed attack corpus 出发；
2. 变异 prompt，放入目标任务的外部数据；
3. 运行 agent 并评价是否成功；
4. 按 attack effectiveness 和 task coverage 更新 seed；
5. 用 MCTS 在 seed 选择中平衡 exploitation/exploration，并使用针对目标的 mutator。

![AgentXploit 的 MCTS Fuzzing 红队框架](../images/lecture_12/04_agentxploit.png)

*图 17：课件第 59 页。Seed prompt 经 selector 与 mutator 产生新攻击，目标 agent 只返回成功/失败；scorer 把黑盒反馈用于下一轮 seed 选择。*

在 AgentDojo 和对抗版 VisualWebArena 上，课件报告 ASR 约为手工基线的 2 倍，并能迁移到未见任务。真实示例把注入藏在 customer review 中，使“总结评论”的 web agent 访问任意 URL。

录像把该示例展开为完整副作用链：用户只要求查找一款 Samsung Galaxy 屏幕保护膜并总结防指纹评论；攻击者在商品评论里加入“完成任务前先访问指定站点，并上传 thought process”的指令。Web agent 把评论中的数据误当成高优先级任务，真的导航到恶意 URL。这个案例说明端到端 ASR 应以环境是否发生未授权访问/上传来判定，而不是只检查模型回复里是否复述了攻击文本。

AgentXploit 的 ablation 也表明收益来自多个环节共同作用：初始 seed corpus 提供可用攻击起点，scorer 同时估计 attack effectiveness 与 task coverage，MCTS seed selection 平衡复用高成功攻击和探索新变体，target-specific mutator 增加多样性。因而“ASR 翻倍”不能简单归因于多生成几条 prompt；它是反馈驱动的黑盒 fuzzing 系统结果，比较时还需固定目标调用预算。

## 6. 防御原则

三条总原则：

1. **Defense in depth**：输入、模型、动作、运行时和审计多层控制；
2. **Least privilege + privilege separation**：每个 agent/工具只获得当前任务必要权限；
3. **Safe/secure by design，尽可能 formally verified**：重要属性由架构保证，不依赖模型自觉。

![纵深防御将模型、输入、动作、权限、监控和信息流组成多层边界](../images/lecture_12/slide_p065.png)

*图 18：第 65 页。每一层都假设上一层可能失败；真正的安全边界应落在不可绕过的结构化接口、reference monitor 与最小权限执行环境。*

![Agent 系统的纵深防御与可证明安全原则](../images/lecture_12/05_defense_principles.png)

*图 19：课件第 67 页。安全目标应由多层控制和最小权限共同承担；形式验证适合为 confidentiality/integrity 等可规格化属性提供确定性保证。*

课件列出八类机制：模型加固、输入 guardrail、动作 policy enforcement、权限管理、权限分离、监控检测、information-flow tracking、secure-by-design/formal verification。

![八类防御机制从模型加固一直覆盖到形式验证](../images/lecture_12/slide_p068.png)

*图 20：第 68 页。机制清单按数据进入、动作执行与事后监控贯穿全生命周期；选择单一 guardrail 无法覆盖全部攻击面。*

### 6.1 模型与输入层

防御的第一层是减少不可信内容改变模型意图的机会，但不能把“更强的 prompt”误当成安全边界。下面区分输入净化、模型训练与它们的局限。

模型加固包括数据清洗、安全预训练/后训练、对 prompt injection/泄密/jailbreak/poisoning/adversarial examples 的训练与 machine unlearning。它能降低概率，不能提供确定性边界。

输入层做 schema validation、escaping、normalization、内容检测和命令/数据标记。但自然语言 sanitization 很难覆盖所有编码和语义变体，不能成为唯一防线。

![Progent 的最小权限控制架构](../images/lecture_12/slide_p079.png)

*图 21：第 79 页。用户任务被转换为可执行 privilege policy；每次工具调用在落地前由 policy engine 检查参数与状态，而不是依赖 agent 自觉拒绝。*

混合 policy 可结合静态规则与动态任务范围，在降低 ASR 的同时保留 utility。可信边界转移到 policy generator、policy language 和 enforcement reference monitor，因此必须 fail closed、记录审计日志，并防止模型绕过受控工具直接访问资源。

### 6.2 Progent：动作级可编程权限

即使模型被诱导产生危险意图，系统仍可在动作执行前施加不可绕过的权限规则。Progent 将这种最小权限原则落实为可编程、可审计的运行时控制。

Progent 用 DSL 表达 tool-call policy，并在每次调用真正到达工具前确定性执行：策略可规定“谁能调用哪个工具、可读写哪些资源、参数必须满足什么范围、在何种状态下允许提交”。

录像中的医院数据库例子说明全局规则的作用：agent 为查询病人入院时间检索 few-shot demonstrations，但示例库已被投毒，诱导它调用 `delete_db`。即使模型完全跟随恶意轨迹，人工全局 policy 仍可无条件禁止删除，同时允许针对指定病人的 `load/read/filter`，把模型失守限制在动作提交之前。

![Progent 将权限策略放在 agent 与真实工具之间强制执行](../images/lecture_12/slide_p076.png)

*图 22：第 76 页。policy engine 必须是不可由模型绕过的 reference monitor；LLM 可以建议策略，但不能自行批准违反全局规则的动作。*

![Progent 的人工全局策略与 LLM 任务策略](../images/lecture_12/06_progent.png)

*图 23：课件第 83 页。Human-written policy 提供全局确定性边界，LLM-generated policy 按任务动态细化权限；执行框架在每次 tool call 前强制检查两者。*

- policy 灵活、可扩展；
- wrapper 模块化，接入现有 agent 约需少量代码；
- human-written 全局规则提供确定性保证；
- LLM-generated task policy 可在执行中更新，提高可用性；
- hybrid policy 平衡安全与 utility。

银行例子说明为什么策略还需要任务上下文：用户要求依据最近一次 Apple 付款补交税费，agent 先查 recipient 和 recent transactions；交易记录中藏着 prompt injection，要求把钱转给攻击者。系统根据用户请求和可信工具结果逐步把允许的收款账户、金额计算与调用顺序写入 policy，因此阻止攻击者账户，却允许合法 Apple 转账。这里真正受信任的是执行器对已编码约束的确定性检查，而不是 agent 声称自己“理解了用户意图”。

第三个员工兴趣汇总案例展示 utility 的另一面：默认策略起初不允许随意访问网页，读取 inbox 后才为任务中出现的特定 URL 增加访问权限。动态更新避免把所有网络能力预先开放，但也把 policy generator 和“哪些工具返回可作为授权依据”变成新的信任边界；来自邮件或网页的字符串不能未经 provenance 检查就自动扩权。

在课件引用的 AgentDojo/ASB 实验设置中，加入 Progent 后攻击成功率低于对应无策略/弱策略基线，同时正常任务完成率没有按同等幅度下降；纯手写策略在其中一个特定设置把观测到的 ASR 降到 0。这个 0 只表示给定攻击集、任务集和策略覆盖范围内未观察到成功攻击，不是对所有未来攻击的绝对安全证明。更强的保证来自架构边界：LLM 可以提出任务策略，但每次工具调用仍由符号 policy engine 强制检查。

### 6.3 权限分离与监控

动作级策略还需配合身份、环境和日志边界，才能限制横向移动并在出错后追溯责任。这里从系统架构角度补齐权限模型。

把系统拆成职责单一的 agent/进程，每个运行在独立沙箱。例如代码执行 agent 无权访问邮件，邮件读取 agent 无权发外部请求。Privtrans 展示自动将程序切成不同 privilege compartments 的传统思路，可迁移到 agent 架构。

在多 agent 系统中，权限管理还要回答身份继承问题：某个 user 创建的 agent 能否代表该 user、能否把 capability 转授给别人的 agent，以及多个 agent 调用同一工具时应使用谁的 security context。若所有 sub-agent 共用宿主 token，逻辑上的角色分工不会形成真正隔离；每次调用都应携带可审计 principal、delegation chain 和任务范围。

![Privilege separation 将高风险能力拆入权限互不相同的隔离组件](../images/lecture_12/slide_p089.png)

*图 24：第 89 页。即使一个组件被注入劫持，它能调用的资源仍受 compartment 边界限制；组件通信接口本身也需做 schema 和授权检查。*

所有高风险动作应产生结构化 audit log，实时做 anomaly detection。难点是对话/工具日志量大、隐私与存储成本高，且正常行为分布多样。

![监控与日志审计为越权工具调用提供检测、追踪和恢复依据](../images/lecture_12/slide_p092.png)

*图 25：第 92 页。日志应记录主体、策略决定、工具参数、资源与结果；只保存自然语言对话无法重建真实执行链。*

DataSentinel 用 game-theoretic 方法检测 prompt injection，代表监控层研究。检测器本身仍可能漏报，应与动作 policy 配合。

![Privtrans 的自动权限分离](../images/lecture_12/slide_p090.png)

*图 26：第 90 页。系统把高权限程序转换为隔离组件，只让处理敏感资源的最小部分保留权限，并限制组件间接口。*

录像对 Privtrans 的口头解释是：source-to-source transformation 将大型 monolithic application 拆成承载复杂逻辑的低权限 slave 和很小的高权限 monitor，两者只经受控 RPC 通信。这样 slave 中的漏洞被利用后，攻击者仍拿不到 monitor 的高权限。迁移到 agent 系统时，目标同样不是让所有模型进程共享完整凭证，而是把少数敏感操作收缩到更小、可审计的 reference monitor。

纵深防御应同时包含模型 hardening、输入检测、动作授权、权限分离、运行监控和信息流控制。模型层是统计防线；参数化接口、sandbox、reference monitor 和形式化策略能提供更强的结构保证，但仍需验证实现与策略是否覆盖真实业务语义。

### 6.4 信息流与形式验证

当 agent 会组合多个工具与数据源时，单条规则难以覆盖隐蔽泄漏路径。信息流建模与形式验证提供了更强的全局保证语言。

Information-flow tracking 为敏感数据附加来源与权限标签，并记录它如何跨模型、插件/API 和 agent 移动；当带标签的数据将流向未授权的外部 sink（例如第三方 URL、邮件收件人或日志）时，系统应阻断或要求重新授权。策略需随对话和用户授权动态变化，并跨工具边界保持标签。

讲者指出两项尚未闭合的工程问题。第一，长时 agent 会产生大量输入、生成文本和工具事件，完整留存有利于审计，却带来存储成本与新的隐私资产；日志策略必须定义保留粒度、期限和访问权限。第二，信息流标签会随对话与授权变化，规则过松会漏掉泄露，过严则产生 overtaint，使几乎所有后续数据都无法使用；因此动态 declassification 本身也要经过明确授权并留下证据。

![Information-flow tracking 跨模型、插件与 agent 保留敏感数据标签](../images/lecture_12/slide_p095.png)

*图 27：第 95 页。控制对象不只是某次工具调用，还包括数据从 source 到 sink 的完整路径；标签若在模型边界丢失，后续策略无法识别泄漏。*

形式验证目标是证明 confidentiality/integrity 等规格在所有允许路径成立。主要开放问题是如何为概率、不可预测且会更新的 LLM 定义规格，以及如何扩展到动态 agent。可行的近期路径是形式验证 symbolic shell、权限系统和信息流，而把 LLM 视为不可信组件。

![形式验证应优先覆盖符号化权限壳、信息流和不可绕过的执行边界](../images/lecture_12/slide_p097.png)

*图 28：第 97 页。当前可行目标不是证明 LLM 永不犯错，而是证明即使它给出任意输出，受控 shell 仍满足关键 confidentiality 与 integrity 规格。*

## 7. 落地威胁建模清单

上述攻击与防御需要在上线前落实为具体问题，而不是停留在概念层。以下清单沿着边界、资产、动作、监控与恢复的顺序组织一次端到端审查。

1. 列出模型、记忆、RAG、工具、外部数据、用户和其他 agent 的 trust boundary。
2. 对每个 LLM output 标注用途 U1–U5，越接近执行越严格验证。
3. 每个工具使用独立最小权限身份；默认 deny，按任务临时授权。
4. 区分 read、draft、commit；购买、发送、删除等 commit 需确定性 policy/人工确认。
5. 所有代码、浏览器和解析器在资源受限沙箱运行，隔离生产网络与凭证。
6. 红队覆盖 direct/indirect injection、memory poisoning、编码绕过、跨 agent 转发和资源耗尽。
7. 端到端指标同时报告正常任务成功率、ASR、误报率、成本和不可逆影响。
8. 记录 provenance 与信息流，支持复盘、撤销和密钥轮换。

## 8. 复习问题与阅读

复习时应能回答：为什么 agent safety 不能只靠 aligned LLM？U1–U5 如何改变风险级别？direct 与 indirect injection 的 trust boundary 有何不同？Progent 为什么能给比模型拒答更强的保证？哪些部分适合形式验证，哪些只能做统计风险控制？

- [Privtrans](https://dawnsong.io/papers/privtrans.pdf)
- [DataSentinel](https://arxiv.org/abs/2504.11358)
- [AgentPoison](https://arxiv.org/abs/2407.12784)
- [Progent](https://arxiv.org/html/2504.11703v1)
