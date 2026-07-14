# CS294/194-280 Advanced Large Language Model Agents（Spring 2025）

本目录整理 UC Berkeley 2025 春季课程 **CS294/194-280: Advanced Large Language Model Agents** 的公开幻灯片与中文学习笔记。

- 课程主页：<https://rdi.berkeley.edu/adv-llm-agents/sp25>
- 抓取/整理日期：2026-07-13
- 实际授课：12 讲（Presidents' Day 与 Spring Recess 不计）
- 原始课件：13 份 PDF，共 1,254 页；第 1 讲包含课程导论和正课两份 PDF
- 图文资产：从原始课件导出的 248 张不重复页面截图，按讲次就近嵌入笔记；每篇含 18–28 张图，重点覆盖方法流程、输入输出、训练/搜索闭环、系统架构与安全边界，实验页仅保留解释关键结论或局限所需内容
- 笔记依据：课程主页、原始幻灯片、主页列出的补充阅读，以及 `video_asr/` 中 Lecture 2–12 的课堂录像识别字幕；笔记是经课件术语与上下文校正的结构化学习总结，不是录像逐字稿

## 课程索引

| 讲次 | 日期 | 主题与讲者 | 中文笔记 | 本地幻灯片 | 页数 | 录像 |
|---:|---|---|---|---|---:|---|
| 1 | 01-27 | Inference-Time Techniques for LLM Reasoning — Xinyun Chen | [笔记](notes/01_inference_time_techniques.md) | [导论](slides/00_course_intro.pdf) / [正课](slides/01_inference_time_techniques.pdf) | 16 + 74 | [YouTube](https://www.youtube.com/live/g0Dwtf3BH-0) |
| 2 | 02-03 | Learning to Self-Improve & Reason with LLMs — Jason Weston | [笔记](notes/02_learning_to_reason.md) | [PDF](slides/02_learning_to_reason.pdf) | 106 | [YouTube](https://www.youtube.com/live/_MNlLhU33H0) |
| 3 | 02-10 | On Memory, Reasoning, and Planning of Language Agents — Yu Su | [笔记](notes/03_reasoning_memory_planning.md) | [PDF](slides/03_reasoning_memory_planning.pdf) | 80 | [YouTube](https://www.youtube.com/live/zvI4UN2_i-w) |
| 4 | 02-24 | Open Training Recipes for Reasoning — Hanna Hajishirzi | [笔记](notes/04_open_training_recipes.md) | [PDF](slides/04_open_training_recipes.pdf) | 155 | [YouTube](https://www.youtube.com/live/cMiu3A7YBks) |
| 5 | 03-03 | Coding Agents and AI for Vulnerability Detection — Charles Sutton | [笔记](notes/05_coding_agents_vulnerability.md) | [PDF](slides/05_coding_agents_vulnerability.pdf) | 55 | [YouTube](https://www.youtube.com/live/JCk6qJtaCSU) |
| 6 | 03-10 | Multimodal Autonomous AI Agents — Ruslan Salakhutdinov | [笔记](notes/06_multimodal_autonomous_agents.md) | [PDF](slides/06_multimodal_autonomous_agents.pdf) | 126 | [YouTube](https://www.youtube.com/live/RPINOYM12RU) |
| 7 | 03-17 | Multimodal Agents: From Perception to Action — Caiming Xiong | [笔记](notes/07_multimodal_perception_action.md) | [PDF](slides/07_multimodal_perception_action.pdf) | 106 | [YouTube](https://www.youtube.com/live/n__Tim8K2IY) |
| 8 | 03-31 | AlphaProof: When RL Meets Formal Mathematics — Thomas Hubert | [笔记](notes/08_alphaproof.md) | [PDF](slides/08_alphaproof.pdf) | 112 | [YouTube](https://www.youtube.com/live/3gaEMscOMAU) |
| 9 | 04-07 | Autoformalization and Theorem Proving — Kaiyu Yang | [笔记](notes/09_autoformalization_theorem_proving.md) | [PDF](slides/09_autoformalization_theorem_proving.pdf) | 114 | [YouTube](https://www.youtube.com/live/cLhWEyMQ4mQ) |
| 10 | 04-14 | Advanced Topics in Theorem Proving — Sean Welleck | [笔记](notes/10_advanced_theorem_proving.md) | [PDF](slides/10_advanced_theorem_proving.pdf) | 118 | [YouTube](https://www.youtube.com/live/Gy5Nm17l9oo) |
| 11 | 04-21 | Abstraction and Discovery with LLM Agents — Swarat Chaudhuri | [笔记](notes/11_abstraction_discovery.md) | [PDF](slides/11_abstraction_discovery.pdf) | 93 | [YouTube](https://www.youtube.com/live/IHc0TEMrEdY) |
| 12 | 04-28 | Towards Building Safe and Secure Agentic AI — Dawn Song | [笔记](notes/12_safe_secure_agentic_ai.md) | [PDF](slides/12_safe_secure_agentic_ai.pdf) | 99 | [YouTube](https://www.youtube.com/live/ti6yPE2VPZc) |

## 目录结构

```text
CS294/
├── README.md
├── images/             # 按讲次保存的 PPT 页面截图（1600px 宽 PNG）
├── notes/              # 每讲一篇中文 Markdown 学习笔记
├── slides/             # 课程主页公开的原始 PDF
├── video_asr/          # Lecture 2–12 课堂录像 ASR 字幕
└── extracted_text/     # 使用 pdftotext -layout 生成的可检索文本
```

`video_asr/` 主要用于补足讲者的口头解释、演示、失败案例和课堂问答。自动识别文本会丢失标点，也可能误写人名、论文名、模型名与数字；笔记只吸收能由 slides、讲座上下文或正式术语相互印证的内容。

`extracted_text/` 用于全文检索。例如：

```bash
rg -n "test-time RL|RLVR|prompt injection" /home/Learn/CS294/extracted_text
```

## 笔记结构

每篇笔记按讲课推进和 slide 页序组织。概念、方法、实验与局限在首次出现时就近展开，相关课件截图紧跟对应文字，不再把重点页面抽离成文末的独立导读。选图以方法介绍页为主：独立方法至少配一张流程、架构或关键示例页，复杂系统再补输入输出与核心机制；实验页只在帮助理解结论边界时保留。每篇尽量覆盖：

- 本讲要解决的问题和知识主线；
- 与文字段落对应的 PPT 截图、图注和看图要点；
- 方法流程、关键公式和系统组件；
- 幻灯片中的实验结果或案例；
- 容易略过但影响理解的重要 slides，以及就地给出的逐图阅读要点；
- 方法成立的条件、局限与常见误读；
- 可落地的工程检查项；
- 复习问题与课程指定补充阅读。

为了避免把系统结果过度外推，笔记会特别区分：模型输出与环境验证、形式 proof 与 statement 忠实度、benchmark 成功与真实世界安全性、同源 LLM judge 与独立评价。

## 建议学习路线

1. 第 1–4 讲建立推理时扩展、self-improvement、记忆/规划和后训练基础。
2. 第 5–7 讲看 agent 如何进入代码、网页、GUI、视频与机器人环境。
3. 第 8–10 讲集中学习 Lean、搜索、RL、autoformalization 和研究级 theorem proving。
4. 第 11 讲把 agent 扩展到数学/科学发现与抽象概念学习。
5. 第 12 讲回到系统层，建立攻击面、端到端红队与纵深防御框架。

## 版权与引用

PDF 及从 PDF 导出的页面截图版权归原作者、讲者及课程方所有，本目录仅保存课程主页公开提供的材料。引用具体方法、数字或图表时，应回到对应 PDF 和论文原文核对，并遵循原始材料的许可与引用要求。
