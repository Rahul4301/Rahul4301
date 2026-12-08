# Hi, I'm Rahul Suthar

CS senior at Cal State East Bay (B.S., graduating Dec 2026, GPA 3.8). I build and evaluate LLM agents: tool-using coding agents, agent evals, and memory systems. Fremont, CA. Open to new-grad roles anywhere in the U.S. from January 2027.

## Experience

- **Undergraduate Researcher, LLM Memory Systems** (Cal State East Bay, advisor Prof. Hongmin Li, Oct 2026 to present). Built a multithreaded Python pipeline that benchmarks RAG, Mem0, and prompt-cached full-context systems on LoCoMo, LongMemEval-S, and MemoryAgentBench, with thread-safe per-request cost metering and retry on API errors. Modeling the cost break-even point where retrieval or a memory layer becomes cheaper than prompt caching: https://github.com/Rahul4301/Memstudy
- **Software Engineering Intern, BernieAI** (Lawrence Livermore National Laboratory, May to Aug 2026). Cut API costs about 40% with complexity-aware model routing and context engineering. Shipped an LLM cost dashboard to production for about 20 developers and managers (8 FastAPI endpoints; per-prompt tokens, energy, and peak usage logged with async DynamoDB and LiteLLM pricing metadata). Validated agent quality at 93% requirement satisfaction and 71% task solve rate on 160 cases with an Agent-as-a-Judge framework. Cut federal property query time 58% by benchmarking a Neo4j graph backend against Oracle SQL.
- **Software Engineer, The San Francisco Tooling Company** (remote, Apr to May 2026). Built an agentic coding harness with LSP code navigation, atomic multi-file patching, and Git worktrees. Cut mean MCP tool-call latency 62% by moving tool execution to AWS Lambda. Added human-in-the-loop safeguards for agent mutations: approval gates, undo, and enforced justification of risky requests.

## Projects

| Project | What it is |
| --- | --- |
| [Memstudy](https://github.com/Rahul4301/Memstudy) | Full-context vs RAG vs Mem0 long-term memory benchmark study |
| [perplx](https://github.com/Rahul4301/perplx) | Terminal coding agent that researches current docs via live web search; session sharing on Cloudflare Workers, Hono, and D1. HackHayward 2.0, Best Use of Perplexity |
| Chaos Tamagotchi | Autonomous macOS desktop pet with a hunger engine and LLM behaviors, integrating 5 macOS APIs. Showerhacks 2026 winner |
| [NLP-to-SQL](https://github.com/ttran569/CS-468-NLP-to-SQL-Final-Project) | Gemma 3 1B fine-tuned with 4-bit LoRA; execution accuracy 71.7% to 94.0% on 300 held-out examples |
| [NutriScan](https://github.com/Rahul4301/NutriScan) | Full-stack AI nutrition app (Next.js, Supabase, Gemini, Genkit) with 40 users |
| [Luna](https://github.com/Rahul4301/Luna) | Native macOS AI browser |

## Tools

TypeScript, Python, Swift. Claude Code, Codex, Cursor.
