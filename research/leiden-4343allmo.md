# 4343ALLMO — Agentic Large Language Models (Leiden University, Fall 2026)

- **URL(s):** https://agenticllms.liacs.nl/ ; https://agenticllms.liacs.nl/syllabus/ ; https://agenticllms.liacs.nl/schedule/ ; https://agenticllms.liacs.nl/resources/ ; https://agenticllms.liacs.nl/about/ ; [LIACS 2026–2027 listing](https://edu.liacs.nl/overview/2026-2027?format=table) ; [public textbook](https://arxiv.org/abs/2610.13455).
- **Instructors:** Max van Duijn, Michiel van der Meer, Aske Plaat, Niki van Stein.
- **Level/prereqs:** Master's course, level 500 in the LIACS listing. Python/PyTorch, classical ML, deep learning, reinforcement learning and NLP foundations.
- **Format:** Lectures and four programming case studies. The site says Tuesday/Friday meetings, but its public topic schedule gives one dated entry per week.
- **Public materials:** Topic schedule, syllabus, linked foundational papers, public textbook with case-study instructions, and a public Case Study 4 repository with an exercise guide. No slide-deck URLs were located on the course pages read.
- **License:** Course site: Not stated. The [textbook's arXiv record](https://arxiv.org/abs/2610.13455) links [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Case Study 4 repository license was not verified; upstream nanochat and BALROG are MIT.

**Overview.** The course combines model foundations with reasoning, action and interaction. A harness supplies the state, memory and tool loop around an LLM. Four case studies connect these themes to training, game-playing agents, diagnostic coordination and social simulation. The published course description also covers risks and societal implications.

## Lectures

These are the [public schedule's weekly topic entries](https://agenticllms.liacs.nl/schedule/), not a reconstructed list of every Tuesday/Friday meeting. Topics come from schedule descriptions, not title-only guesses; decks were not read because no deck links were found. “Textbook” means Agentic Large Language Models; chapter pointers below are editorial topic matches to its contents, not a separately published per-session reading assignment.

| # | Date | Title | Key topics (short) | Readings/papers | Materials | Tags |
|---|---|---|---|---|---|---|
| 1 | Sep 1, 2026 | Introduction | Reason/act/interact; harness | Textbook introduction | [schedule](https://agenticllms.liacs.nl/schedule/) | FND, ARCH |
| 2 | Sep 8, 2026 | Language Modeling I | Tokens, embeddings, attention, transformers | Textbook ch. 2 | [schedule](https://agenticllms.liacs.nl/schedule/); [syllabus](https://agenticllms.liacs.nl/syllabus/) | FND |
| 3 | Sep 15, 2026 | Language Modeling II | Data, pretraining, adaptation, inference, benchmarks | Textbook ch. 3 | [schedule](https://agenticllms.liacs.nl/schedule/); [syllabus](https://agenticllms.liacs.nl/syllabus/) | TRAIN, EVAL |
| 4 | Sep 22, 2026 | Language Modeling III | Scaling, efficient models, sustainability | Textbook ch. 4 | [schedule](https://agenticllms.liacs.nl/schedule/); [syllabus](https://agenticllms.liacs.nl/syllabus/) | FND, TRAIN |
| 5 | Sep 29, 2026 | Reasoning & Agents I | CoT, reflection, verifiable rewards | Textbook ch. 6; Parts II/III block | [schedule](https://agenticllms.liacs.nl/schedule/) | RSN, TRAIN |
| 6 | Oct 6, 2026 | Reasoning & Agents II | World/action models; agent interaction styles | Textbook chs. 7, 9; Parts II/III block | [schedule](https://agenticllms.liacs.nl/schedule/) | RSN, ARCH |
| 7 | Oct 13, 2026 | Reasoning & Agents III | Metalearning; agent memory | Textbook chs. 8, 9; Parts II/III block | [schedule](https://agenticllms.liacs.nl/schedule/) | RSN, MEM |
| 8 | Oct 20, 2026 | Tools & Assistants I | Toolchains, ReAct, MCP | Textbook ch. 11 (syllabus lists 12) | [schedule](https://agenticllms.liacs.nl/schedule/); [textbook](https://arxiv.org/html/2610.13455v1) | TOOL, ARCH |
| 9 | Oct 27, 2026 | Tools & Assistants II | RAG, Self-RAG, evaluation | Textbook ch. 12 (syllabus lists 11) | [schedule](https://agenticllms.liacs.nl/schedule/); [textbook](https://arxiv.org/html/2610.13455v1) | MEM, EVAL |
| 10 | Nov 3, 2026 | Tools & Assistants III | Shopping, medical, financial, scientific, coding assistants | Textbook ch. 13 | [schedule](https://agenticllms.liacs.nl/schedule/) | APP |
| 11 | Nov 10, 2026 | Behavior & Cognition I | Machine behavior, social abilities, Theory of Mind | Textbook ch. 15 | [schedule](https://agenticllms.liacs.nl/schedule/) | FND, MULTI |
| 12 | Nov 17, 2026 | Behavior & Cognition II | Roles, collaboration, coordination | Textbook ch. 16 | [schedule](https://agenticllms.liacs.nl/schedule/) | MULTI, ARCH |
| 13 | Nov 24, 2026 | Behavior & Cognition III | Cooperation, norms, collective intelligence | Textbook ch. 17 | [schedule](https://agenticllms.liacs.nl/schedule/) | MULTI |
| 14 | Dec 1, 2026 | Evaluation & Outlook | Wrap-up; future directions | Textbook conclusion | [schedule](https://agenticllms.liacs.nl/schedule/) | EVAL, ORG |

The [resources page](https://agenticllms.liacs.nl/resources/) lists readings by course part, without assigning them to individual dates:

- Language modeling: [Attention Is All You Need](https://arxiv.org/abs/1706.03762).
- Reasoning: [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903), [ReAct](https://arxiv.org/abs/2210.03629), [DeepSeekMath](https://arxiv.org/abs/2402.03300), [DeepSeek-R1](https://arxiv.org/abs/2501.12948), [OpenVLA](https://arxiv.org/abs/2406.09246), and [π₀](https://arxiv.org/abs/2410.24164).
- Tools/retrieval: [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401); Self-RAG and Self-Ask are named without individual links.
- Behavior/cognition: [Generative Agents](https://arxiv.org/abs/2304.03442).
- Optional advanced material: [Progress Measures for Grokking via Mechanistic Interpretability](https://arxiv.org/abs/2301.05217).

## Assignments / Projects

| Name | What you build | Skills | Starter code URL | Tags |
|---|---|---|---|---|
| Case Study 1: Building LLMs from Scratch | Adapt nanochat through tokenizer training, pretraining, separate reasoning mid-training and conversational SFT, evaluation and a chat interface | Tokenization, training stages, checkpoint comparison, inference | [nanochat](https://github.com/karpathy/nanochat); [instructions: textbook ch. 5](https://arxiv.org/html/2610.13455v1) | FND, TRAIN, EVAL, DEPLOY |
| Case Study 2: BALROG for LLM Reasoning and Reflection | Extend a game-playing agent's planning/history and reflection; compare models, tasks and repeated-run performance | Stateful prompting, custom agents, reasoning, evaluation | [BALROG](https://github.com/balrog-ai/BALROG); [agent tutorial read as raw text](https://raw.githubusercontent.com/balrog-ai/BALROG/main/docs/agents.md); [instructions: textbook ch. 10](https://arxiv.org/html/2610.13455v1) | ARCH, RSN, MEM, EVAL |
| Case Study 3: Building a Multi-Agent Diagnosis Framework | Replace rule-based planners with LLM routing to classifier tools through shared state; assess routing separately from executor predictions. Educational simulation | Coordination, tool routing, structured outputs, component evaluation | Separate starter repository not located; [instructions: textbook ch. 14](https://arxiv.org/html/2610.13455v1), naming 0_train_models.py, 1_basic_mcp.py and 2_llm_mcp.py | MULTI, TOOL, EVAL, SAFE, APP |
| Case Study 4: Simulating Societies with LLM Agents | Modify café-agent personas, compare two models, contrast baseline and negativity-sensitive memory, and revise planning prompts; analyze logs, valence plots and effect sizes | Prompt sensitivity, memory experiments, controlled comparisons, behavioral analysis | [exercise repo](https://github.com/DorotaMoravcikova/agentic-llm-course-excercises); [full public exercise guide](https://raw.githubusercontent.com/DorotaMoravcikova/agentic-llm-course-excercises/main/course/COURSE_GUIDE.md); [textbook ch. 18](https://arxiv.org/html/2610.13455v1) | MULTI, MEM, RSN, EVAL, APP |

## Codebases & tools referenced

- [nanochat](https://github.com/karpathy/nanochat): Case Study 1 training harness; its [README](https://raw.githubusercontent.com/karpathy/nanochat/master/README.md) and [MIT license](https://raw.githubusercontent.com/karpathy/nanochat/master/LICENSE) were read.
- [BALROG](https://github.com/balrog-ai/BALROG): Case Study 2 environments and custom-agent interface; [README](https://raw.githubusercontent.com/balrog-ai/BALROG/main/README.md) and [agent documentation](https://raw.githubusercontent.com/balrog-ai/BALROG/main/docs/agents.md) were read. The README states MIT.
- [Case Study 4 repository README](https://raw.githubusercontent.com/DorotaMoravcikova/agentic-llm-course-excercises/main/README.md): a Go simulation server, Python analysis, persona files and prompt templates. It links its upstream simulation at https://github.com/fvdveen/generative_agents ; that upstream was not inspected.
- [ReAct reference README](https://raw.githubusercontent.com/ysymyth/ReAct/master/README.md), linked by course resources; Reflexion is named there as another reference approach.
- The course resources name Python, PyTorch, Hugging Face, Jupyter/Colab, LangChain, MCP, CAMEL, AutoGen and CrewAI. These are course references, not a requirement to use all of them.
- Case Study 4 uses separate text-generation and embedding endpoints. Its README describes OpenAI Responses API access and OpenAI-compatible Chat Completions access; the exercises modify text and Python, while the server is Go.

## Notes

- **Authorship and use of AI tools.** J. A. Arroyo is the author. Codex (OpenAI) read the public course pages and drafted this table on 2026-12-22; Claude (Anthropic, via Claude Code) checked it; a separate Codex session reviewed it.
- **Last checked: 2026-12-22.** Read the course home, syllabus, schedule, resources and about pages; the LIACS 2026–2027 course listing; the arXiv textbook record, contents and relevant sections of chapters 5, 10, 14 and 18; and the raw repository documents linked above. No claim is made to have read the whole textbook or paper full texts.
- The LIACS listing verifies code 4343ALLMO and the four instructors; the course-site syllabus still says its code is TBD. The listing's course link redirects to https://studiegids.universiteitleiden.nl/modules?text=4343ALLMO , which exposed no readable module details in this reader.
- The syllabus gives retrieval as chapter 11 and tools as chapter 12; the public textbook contents put tools in chapter 11 and retrieval in chapter 12. Table pointers follow the textbook. The schedule itself warns that the weeks 5–7 topic split may shift; these rows record the published outline, not proof of delivery.
- The diagnosis exercise uses an MCP-inspired shared-context simulation. It does not establish use of a conformant MCP server, and its instructions explicitly describe the exercise as non-clinical. Availability of its named starter scripts was not verified.
- The Case Study 4 repository and guide provide the concrete implementation details; the site's blanket “Python” description does not describe its Go server.
- No lecture slides or recordings were located on the course pages read. The Case Study 4 LICENSE request and the linked grokking-paper abstract (https://arxiv.org/abs/2301.05217) returned generic reader-access errors, not identified HTTP 401/403/404 responses. Source repositories were read through raw files only; nothing was cloned or installed, no repository code was executed, and no local files were changed.
- **Next recheck:** course ended (public schedule ends Dec 8, 2026).
