## Hi, I'm Ryan Phan

CS student at UC Berkeley (graduating May 2027), Regents' and Chancellor's Scholar. I build backend, data, and AI systems, and I'm looking for new-grad software, data, and AI engineering roles starting June 2027 (Bay Area preferred).

### What I've built

- **GoFundMe, Data Platform intern (summer 2026):** built Snowflake Portal end to end, a Python/FastAPI access-governance service that answers "who has access to what" across 3 production Snowflake accounts through 18 REST endpoints and 13 MCP tools for LLM assistants. Cut permission resolution from hours to seconds with one recursive SQL CTE. (Company code, not public.)
- **[Maneframe](https://github.com/ryanphan07/maneframe):** a local-first app that turns lion dance video into time-synced spoken AI commentary, using OpenCV, a local multimodal LLM served with llama.cpp, FastAPI, React, and ffmpeg. Portable Windows release, and every pull request is tested in a real browser.
- **[GC Wrapped](https://github.com/ryanphan07/GC-Wrapped):** a privacy-first data and AI platform over my own group chats, running locally at $0 API spend: an Airflow + dbt ELT pipeline into PostgreSQL (10,796 messages), consent enforced in the database, and local RAG Q&A with citations (pgvector, llama.cpp; recall@5 0.707 on 41 hand-written questions).
- **[Zugzwang](https://github.com/ryanphan07/zugzwang)** ([live site](https://d24gjcttqudwez.cloudfront.net)): chess research on AWS that asks whether players get worse after losing. A Go parser and PySpark on ECS Fargate process about 95 million Lichess games a month, with the rules fixed in advance and a second month held back as a check. Both effects fell below my preset threshold, so I report them as not confirmed. A later simulation showed that my method can hide an effect of that size. A separate Kafka consumer in Go saves results and offsets in one PostgreSQL transaction, so a crash neither loses a game nor counts it twice (tested on my laptop with synthetic games). In a load test in CI, with synthetic games on 2 CPUs, it held 12,000 messages per second while the site served 1,200 pages per second. Its Prometheus alarm rules and a database restore are tested in CI too. The site runs on AWS (EC2 behind CloudFront), deployed with Terraform through GitHub Actions after my approval, with a scheduled uptime check from outside AWS.
- **[Resume Agent](https://github.com/ryanphan07/resume-agent):** the AI agent I use for my own job search (Python, Claude Code, LaTeX). It tailors resumes from a fact bank, blocks any resume that fails its one-page, ATS, and fact-traceability checks, and fills applications up to Submit for me to review. A local web app puts applying and tracking on one page. Its form filler is tested in a real browser, on invented application pages, on every pull request. Public and MIT-licensed.

### Tools I use most

Python · Go · SQL · FastAPI · Snowflake · PostgreSQL · pgvector · dbt · Airflow · Docker · Kubernetes · Terraform · AWS · React · llama.cpp · MCP

### How I work

I design the system, use AI coding agents (Claude Code) for much of the implementation, and review every change. I like tests that prove behavior and software that fails honestly instead of guessing.

Outside of code, I lead the Cal VSA Lion Dance Team as Head Coordinator.

[LinkedIn](https://www.linkedin.com/in/ryanrpphan) · ryanrpphan@gmail.com
