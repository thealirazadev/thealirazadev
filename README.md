<img src="banner.png" alt="Ali Raza - Senior AI Engineer" width="100%" />

<p align="center">
  <b>
  <a href="https://ali-raza-ten.vercel.app">PORTFOLIO</a> &nbsp;&#8226;&nbsp;
  <a href="https://linkedin.com/in/thealirazadev">LINKEDIN</a> &nbsp;&#8226;&nbsp;
  <a href="mailto:thealirazadev@gmail.com">EMAIL</a> &nbsp;&#8226;&nbsp;
  <a href="https://github.com/thealirazadev?tab=repositories">REPOSITORIES</a>
  </b>
</p>

## About

I am a Senior AI Engineer with 6+ years in production software. I build LLM systems for production: voice agents that answer real phone calls (LiveKit, Gemini Live, Twilio SIP), multi-agent pipelines, RAG with cited answers, multi-provider LLM APIs, and workflows with human review of model output. I treat the model as one part of a reliable system, with schema-validated LLM output, cost tracking, and eval suites in CI.

- Multi-agent systems: [support-desk](https://github.com/thealirazadev/support-desk), [lead-research](https://github.com/thealirazadev/lead-research), [job-apply](https://github.com/thealirazadev/job-apply), [dev-team](https://github.com/thealirazadev/dev-team) and [data-analyst](https://github.com/thealirazadev/data-analyst), five agent teams where models propose and code decides, with approval gates bound to the exact payload, hard retry caps, tracing, and offline evals in CI.
- Newest AI open source: [agent-runtime](https://github.com/thealirazadev/agent-runtime) (crash-safe tool-calling agent loop with approvals and budgets), [extractly](https://github.com/thealirazadev/extractly) (LLM extraction where every value is checked against its source quote), [injection-bench](https://github.com/thealirazadev/injection-bench) (measures prompt injection through tool output and what each defense costs), [llm-batch](https://github.com/thealirazadev/llm-batch) (resumable OpenAI and Anthropic batch jobs at half price), [llm-gateway](https://github.com/thealirazadev/llm-gateway) (multi-provider failover, race-safe budgets, cost tracking).
- More AI open source: [shopwright](https://github.com/thealirazadev/shopwright) (Claude support agent for Shopify stores), [mcp-store-tools](https://github.com/thealirazadev/mcp-store-tools) (MCP server for Shopify), [rag-eval-bench](https://github.com/thealirazadev/rag-eval-bench) (retrieval benchmarking), [agent-trace-viewer](https://github.com/thealirazadev/agent-trace-viewer) (agent trace reports), [evalkit](https://github.com/thealirazadev/evalkit) (prompt and agent regression testing), [ticket-triage](https://github.com/thealirazadev/ticket-triage) (LLM triage with an eval harness), [askdocs](https://github.com/thealirazadev/askdocs) (RAG with citations), [stakelens](https://github.com/thealirazadev/stakelens) (Claude tool-use assistant over indexed on-chain data).
- Stack: Python, FastAPI, LangGraph, LiveKit Agents, Claude, OpenAI, Gemini, MCP, PostgreSQL, pgvector, ChromaDB, Redis, Docker.
- Background: 4+ years of backend and full-stack work (Laravel, WordPress, Shopify) for clients in the US, UK and EU.
- Author and maintainer of open source projects across AI, Laravel, WordPress, Shopify, and Next.js.
- Based in Lahore, Pakistan and open to remote work.

## Tech Stack

<img src="stack.png" alt="Tech stack. LLM and agents: Claude, OpenAI, Gemini, LangGraph, MCP, LiveKit Agents. RAG and evals: pgvector, ChromaDB, hybrid retrieval, LLM-as-judge, evals in CI. Backend and infra: Python, FastAPI, PostgreSQL, Redis, Docker, GitHub Actions. Also ships: TypeScript, Next.js, React, Laravel, Shopify, WordPress." width="100%" />

## Featured Projects

### Multi-agent systems

Five agent teams on one small typed core. Each agent returns a validated object, and plain code
checks it against what was really retrieved or computed before anything happens. Every side effect
waits for a person to approve that exact payload, once.

**[support-desk](https://github.com/thealirazadev/support-desk)** &nbsp;&#183;&nbsp; *Python, FastAPI*  
Triage routes each ticket to a help-center answer that must cite what retrieval returned, a
read-only order lookup scoped to the customer, or a person. Refunds and disputes always escalate.

**[lead-research](https://github.com/thealirazadev/lead-research)** &nbsp;&#183;&nbsp; *Python*  
Finds companies that fit a client profile on public pages (robots.txt honoured), keeps only
evidence quoted word for word from the page, scores leads in code, and sends approved outreach only.

**[job-apply](https://github.com/thealirazadev/job-apply)** &nbsp;&#183;&nbsp; *Python*  
Scores roles, tailors a CV and cover letter where every line cites a profile fact, blocks invented
skills and numbers, gets one recruiter-style revision, and submits once per job after approval.

**[dev-team](https://github.com/thealirazadev/dev-team)** &nbsp;&#183;&nbsp; *Python, Docker*  
Architect, backend and frontend builders, QA, and a fixer with three tries that cannot edit tests.
Tests run in a locked-down container, and deploys ship only the files a person reviewed.

**[data-analyst](https://github.com/thealirazadev/data-analyst)** &nbsp;&#183;&nbsp; *Python, SQL*  
Plain-language questions to read-only SQL (enforced three ways), statistics computed in code, a
critic that measures join fan-out and flags invented numbers, and Vega-Lite charts.

### AI engineering

**[agent-runtime](https://github.com/thealirazadev/agent-runtime)** &nbsp;&#183;&nbsp; *Python*  
Tool-calling agent loop that survives crashes, waits for a person before risky calls, and stops
when it runs over budget. Every model reply and tool call is an event in a log, so any run resumes
exactly where it stopped and side-effecting tools never run twice.

**[extractly](https://github.com/thealirazadev/extractly)** &nbsp;&#183;&nbsp; *Python*  
Structured extraction from documents where every value comes with the quote it was read from and
every quote is checked against the document, with field-by-field evals on labelled examples.

**[injection-bench](https://github.com/thealirazadev/injection-bench)** &nbsp;&#183;&nbsp; *Python*  
Measures how often a prompt injection hidden in tool output hijacks a tool-calling agent, and what
each defense costs in tasks the agent still finishes, with a confidence interval on each attack rate.

**[llm-batch](https://github.com/thealirazadev/llm-batch)** &nbsp;&#183;&nbsp; *Python*  
Runs a JSONL file of requests through the OpenAI or Anthropic batch API at half the price of live
calls. Resumable from one SQLite file, retries only what is worth retrying, and never pays twice.

**[llm-gateway](https://github.com/thealirazadev/llm-gateway)** &nbsp;&#183;&nbsp; *Python, FastAPI*  
OpenAI-compatible gateway in front of OpenAI, Anthropic, and Gemini, with priority failover that
never double-bills and per-key budgets that hold under concurrent traffic.

**[shopwright](https://github.com/thealirazadev/shopwright)** &nbsp;&#183;&nbsp; *Python, FastAPI, Claude, pgvector*  
AI support agent for Shopify stores: hybrid RAG with citations, tool use with customer verification,
refunds and cancellations only as proposals a merchant approves, Postgres row-level security per
store, an eval suite in CI, an embeddable widget, and a merchant dashboard.

**[stakelens](https://github.com/thealirazadev/stakelens)** &nbsp;&#183;&nbsp; *Python, FastAPI, Solidity*  
Reorg-safe staking indexer with a Claude assistant that answers only through five read-only tools,
so every figure it quotes comes from SQL, not the model.

**[mcp-store-tools](https://github.com/thealirazadev/mcp-store-tools)** &nbsp;&#183;&nbsp; *Python, MCP*  
MCP server that lets Claude answer from a Shopify store's live catalog and policies. Read-only by
credential, with store text treated as untrusted input.

**[rag-eval-bench](https://github.com/thealirazadev/rag-eval-bench)** &nbsp;&#183;&nbsp; *Python*  
Measures retrieval before you tune prompts: chunking strategies and BM25, dense, and hybrid
retrievers compared on recall@k, MRR, and nDCG.

**[agent-trace-viewer](https://github.com/thealirazadev/agent-trace-viewer)** &nbsp;&#183;&nbsp; *Python*  
Turns agent traces into a per-run summary and a self-contained HTML waterfall of every model and
tool call, with latency, tokens, cost, and failures.

**[evalkit](https://github.com/thealirazadev/evalkit)** &nbsp;&#183;&nbsp; *Python*  
CLI for prompt and agent regression testing: deterministic assertions, tool-call assertions, and
LLM as judge scoring.

**[ticket-triage](https://github.com/thealirazadev/ticket-triage)** &nbsp;&#183;&nbsp; *Python, FastAPI*  
Triages support tickets with an LLM, with rule based routing, a labeled evaluation harness, and CI
accuracy gating.

### Backend and full-stack

**[hook-relay](https://github.com/thealirazadev/hook-relay)** &nbsp;&#183;&nbsp; *Laravel*  
Inbound webhook gateway with per-provider signature verification, at least once delivery, a dead
letter queue, and replay.

**[bookline](https://github.com/thealirazadev/bookline)** &nbsp;&#183;&nbsp; *Next.js, TypeScript*  
Appointment booking with timezone and DST correct slots, and database level double booking
prevention.

**[pulse-analytics](https://github.com/thealirazadev/pulse-analytics)** &nbsp;&#183;&nbsp; *Next.js, TypeScript*  
Privacy first, cookieless web analytics with rollup aggregation, goals, and a dashboard.

Each of these has real tests and passing CI.

## Get in touch

I am open to senior AI engineering roles (voice agents, multi-agent systems, RAG, and evals), remote, contract or full time.

- Portfolio: https://ali-raza-ten.vercel.app
- LinkedIn: https://linkedin.com/in/thealirazadev
- Email: thealirazadev@gmail.com
