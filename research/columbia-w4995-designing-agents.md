# COMS W4995-015 — Designing LLM Agents (Columbia University, Fall 2026)

- **URL(s):** https://designing-agents.github.io/ ; https://designing-agents.github.io/syllabus.html ; site source read as raw HTML: https://raw.githubusercontent.com/designing-agents/designing-agents.github.io/main/index.html
- **Instructors:** Shreya Havaldar.
- **Level/prereqs:** Python proficiency; prior machine learning study is not assumed. The public pages identify COMS 4995-15 but do not specify an undergraduate/graduate restriction.
- **Format:** Weekly lecture with practical activities; three homeworks and a final agent project. Three blocks: interacting with LLMs, building an agent, and applications.
- **Public materials:** Nine linked PDF decks, HTML specifications for HW1–HW3 and the final project, and links to Python exercises and starter archives. Deck text and specifications were read; the web reader could not open the archives or Python downloads.
- **License:** Not stated in the course pages read; repository license could not be verified.

**Overview.** A practical introduction that develops the model foundations before the surrounding agent system: decoding, prompting, reasoning, memory, retrieval, control flow, tool use and MCP. The builds progress from a text-classification pipeline to a conversational agent and a scoped tool-using application. Safety and evaluation receive dedicated deck coverage.

## Lectures

Dates and session numbers follow the [course schedule](https://designing-agents.github.io/); substantive topics below come from the linked PDF text unless explicitly marked otherwise. “Not listed” means no separate reading is identified in the schedule; named references and activities are distinguished from assigned papers.

| # | Date | Title | Key topics (short) | Readings/papers | Materials | Tags |
|---|---|---|---|---|---|---|
| 1 | Sep 14, 2026 | What is an Agent? A brief history of language modeling | Rules, n-grams, neural language models; planning, memory, tools, perception; ReAct | Mentioned: Attention Is All You Need; no separate reading listed | [slides](https://designing-agents.github.io/assets/lecture_slides/week1.pdf) | FND, ARCH |
| 2 | Sep 21, 2026 | LLM architectures and training | Neural networks, loss, gradient descent, backpropagation; tokenization, embeddings, attention | Activity videos: [gradient descent](https://www.3blue1brown.com/lessons/gradient-descent/) and [backpropagation](https://www.3blue1brown.com/lessons/backpropagation/) | [slides](https://designing-agents.github.io/assets/lecture_slides/week2.pdf); [exercise](https://designing-agents.github.io/activities/gradient_descent.py) | FND, TRAIN |
| 3 | Sep 28, 2026 | How does an LLM generate text? | Masked/causal objectives; encoder/decoder models; temperature, greedy/beam/top-k/top-p decoding | Not listed | [slides](https://designing-agents.github.io/assets/lecture_slides/week3.pdf); [exercise](https://designing-agents.github.io/activities/beam_search.py) | FND, TRAIN |
| 4 | Oct 5, 2026 | Prompting, Reasoning, & Memory | Prompt specifications; CoT, self-consistency, thought search, PAL, reflection; buffers and summaries | Techniques named in deck; no separate reading listed | [slides](https://designing-agents.github.io/assets/lecture_slides/week4.pdf); [autoprompting exercise](https://designing-agents.github.io/activities/autoprompting.py); [Gemini example](https://designing-agents.github.io/activities/gemini.py) | RSN, MEM |
| 5 | Oct 12, 2026 | Post-training & Retrieval | SFT, RLHF, DPO, LoRA, compression; chunking, sparse/dense retrieval, reranking | Interactive activity: [RAG playground](https://ragplay.vercel.app/); no separate reading listed | [slides](https://designing-agents.github.io/assets/lecture_slides/week5.pdf); [exercise](https://designing-agents.github.io/activities/reward_model.py) | TRAIN, MEM |
| 6 | Oct 19, 2026 | The Agentic Harness | State versus context; chaining, routing, workflow graphs; adaptive and hierarchical planning | Deck reference: [METR task horizons](https://metr.org/time-horizons/) | [slides](https://designing-agents.github.io/assets/lecture_slides/week6.pdf); [exercise](https://designing-agents.github.io/activities/planning.py) | ARCH, RSN |
| 7 | Oct 26, 2026 | Tool Calling, Frameworks, & MCP | Model requests versus runtime execution; schemas, dependencies, tool evaluation; framework layers; MCP host/client/server | Not listed | [slides](https://designing-agents.github.io/assets/lecture_slides/week7.pdf); [exercise](https://designing-agents.github.io/activities/web_search.py) | TOOL, ARCH, EVAL |
| 8 | Nov 9, 2026 | AI safety | Prompt injection, memory poisoning, cascading failures; threat models, transition checks, exceptions, least privilege, sandboxing | Not listed | [slides](https://designing-agents.github.io/assets/lecture_slides/week9.pdf) | SAFE, DEPLOY |
| 9 | Nov 16, 2026 | In-class HW 3 Demos | Student demonstrations; no separate deck linked | n/a | [schedule](https://designing-agents.github.io/); [HW3 specification](https://designing-agents.github.io/HW3.html) | ORG |
| 10 | Nov 23, 2026 | Evals & Vibe Coding | Outcome/trajectory/tool/system metrics; graders; capability versus regression tests; benchmark limits; synthetic cases; coding-agent review | Exploration links in deck include [Arena](https://arena.ai/leaderboard), [Vending-Bench 2](https://andonlabs.com/evals/vending-bench-2), [Artificial Analysis](https://artificialanalysis.ai/); no separate paper assigned | [slides](https://designing-agents.github.io/assets/lecture_slides/week10.pdf) | EVAL, CODE |
| 11 | Nov 30, 2026 | Guest Lectures: LLM agents in industry | Industry applications; topics from the title; deck not read (none linked in schedule) | Not listed | [schedule](https://designing-agents.github.io/) | APP |
| 12 | Dec 7, 2026 | Final Project Presentations | Student presentations | n/a | [schedule](https://designing-agents.github.io/); [project specification](https://designing-agents.github.io/project.html) | ORG |
| 13 | Dec 14, 2026 | Final Project Presentations | Student presentations | n/a | [schedule](https://designing-agents.github.io/); [project specification](https://designing-agents.github.io/project.html) | ORG |

## Assignments / Projects

| Name | What you build | Skills | Starter code URL | Tags |
|---|---|---|---|---|
| HW1: Data Processing, Tokenization, and Training | Clean restaurant reviews, compare tokenizers, implement BPE, and train a small transformer classifier; compare held-out classification metrics | Corpus cleaning, PII handling, tokenization, attention-based classification, evaluation | [specification](https://designing-agents.github.io/HW1.html); [starter ZIP](https://designing-agents.github.io/assets/HW1.zip) (archive not read) | FND, TRAIN, EVAL |
| HW2: Decoding, Prompting, Retrieval, and Memory | Implement sampling; compare structured extraction prompts; build embedding and lexical retrieval with grounded answers and abstention; combine recent turns, a summary and retrieved durable facts | Decoding, schema validation, self-consistency, retrieval recall, conversation compaction | [specification](https://designing-agents.github.io/HW2.html); [starter ZIP](https://designing-agents.github.io/assets/HW2.zip) (archive not read) | RSN, MEM, EVAL |
| HW3: Build Your First Agent | A celebrity-style chat application with public-source memory, separate content planning and style modules, knowledge/scope refusals, persistent conversations and ending logic | Retrieval, modular harness design, persona prompting, guardrails, conversation state, web integration | [specification](https://designing-agents.github.io/HW3.html); [starter ZIP](https://designing-agents.github.io/assets/celebrity_agent.zip) (archive not read) | ARCH, MEM, SAFE, WEB, APP |
| Final project | A scoped agent with external data, memory/retrieval, at least three useful tools, explicit workflow and termination, a chat/progress interface, exception handling and evaluation. Document system flow and a threat model; test normal, difficult and adversarial cases | Problem scoping, tools, state, UI, threat modeling, system evaluation | [specification](https://designing-agents.github.io/project.html); [OpenRouter tool example](https://designing-agents.github.io/assets/openrouter_example.py) (example not read; not a full starter) | ARCH, TOOL, MEM, SAFE, EVAL, APP |

## Codebases & tools referenced

- [Course exercises](https://designing-agents.github.io/): gradient descent, beam search, autoprompting, reward modeling, planning and web search; the Python files were linked but could not be read.
- HW1/HW2 specifications name Python, PyTorch, Hugging Face Transformers/tokenizers, NumPy, FastEmbed and Google's Gemini SDK. Google Colab is the syllabus development environment.
- The tools deck names LangGraph, CrewAI and PydanticAI and introduces the official Python MCP SDK's FastMCP interface.
- HW3 offers React, Vue or Svelte and FastAPI or Flask as implementation options, not compulsory frameworks.
- The [project page](https://designing-agents.github.io/project.html) references Gemini Flash and [OpenRouter](https://openrouter.ai/).

## Notes

- **Authorship and use of AI tools.** J. A. Arroyo is the author. Codex (OpenAI) read the public course pages and drafted this table on 2026-12-22; Claude (Anthropic, via Claude Code) checked it; a separate Codex session reviewed it.
- **Last checked: 2026-12-22.** Read the homepage, syllabus, HW1–HW3 and final-project HTML pages and extracted text sections from all nine linked PDFs with the web reader. The raw site index was also read. GitHub access was API/raw only; nothing was cloned or installed, no repository code was executed, and no local files were changed.
- The schedule calls session 10 “Vibe coding”; its linked deck is headed “Evals & Vibe Coding,” which is used above. PDF filenames do not consistently match schedule session numbers: safety is session 8 but week9.pdf.
- Exercise source and solution links are not evidence that the Python files were inspected. Attempts to open the linked exercise files, HW starter ZIPs and OpenRouter example returned generic reader-access errors; raw-file retries for planning, web search and the OpenRouter example also failed. The GitHub contents API and candidate README/license URLs were inaccessible. These failures did not expose HTTP status codes, so they are not recorded as confirmed 401/403/404 responses. Starter contents and repository licensing remain unverified.
- No separate decks are linked for the demonstration, guest or presentation sessions. No guest presentation content is reconstructed from speaker affiliations.
- **Next recheck:** course ended (last scheduled presentation: Dec 14, 2026).
