### I build backends, and AI agents that ship code.

Software engineer (SDE II) at [Ivy Homes](https://ivy.homes/) (YC S21) in Bangalore. Mostly Python, FastAPI, Go and PostgreSQL, with Next.js when a service needs a screen on top.

## What I'm working on

**Sudarshan** is an AI agent that takes a bug reported in Slack and turns it into a tested draft PR in about 30 minutes. Nothing gets coded until a person approves the plan. I built the harness around it with Claude Code and LangGraph, and it has shipped 200+ changes so far.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agent-dark.svg">
  <img src="assets/agent-light.svg" width="100%" alt="Sudarshan's path from bug to pull request: bug report from Slack, plan, human approval, code in a git worktree, checks, staging deploy, Playwright screenshots, draft PR">
</picture>

## Projects

**[Tempo](https://github.com/aditya14as/tempo)** · Swift<br>
A native macOS menu bar app for work-day progress, window switching, clipboard history, keep-awake and a file shelf. It idles at 24 MB, against 219 MB for the four apps it replaces ([benchmark](https://github.com/aditya14as/tempo#benchmark)).

```sh
brew install aditya14as/tempo/tempo
```

**[Ride hailing](https://github.com/aditya14as/ride-hailing)** · Go, PostgreSQL, Redis<br>
A ride-hailing backend with geo-based driver matching, surge pricing, idempotent APIs and live trip tracking over SSE. Includes [high-level](https://github.com/aditya14as/ride-hailing/blob/main/docs/HLD.md) and [low-level](https://github.com/aditya14as/ride-hailing/blob/main/docs/LLD.md) design docs.

**[Low-level design in Java](https://github.com/aditya14as/Low-Level-System-Design-using-Java)** · Java<br>
Worked solutions for BookMyShow, a parking lot, an elevator, car rental and more, plus the design patterns behind them.

**[SpyreUp](https://github.com/aditya14as/Spyreup-Technology)** · Django, Docker, AWS<br>
A full agency site with accounts, orders, payments and a blog. It was the only software project in the top 5 at Techzibition, IIT Roorkee.

## Experience

**Ivy Homes**, Nov 2024 to now. Joined as SDE I, promoted to SDE II in 17 months.
- Built a pricing engine and workstation that cut pricing a home from 2 days to 15 minutes.
- Built the property records system on PostGIS, covering 1,000+ apartment complexes and re-checked nightly.
- Built a Pub/Sub and LLM pipeline that unified 1B+ property records.

**Nucash Money**, Feb 2023 to Oct 2024. Backend engineer at a neobanking startup.
- Led 4 engineers building a chat-based loan service that pays out in 30 minutes.
- Built a rewards service on AWS SNS/SQS and a digital gold trading service on TimescaleDB.

## Writing

- [Migrating contacts from CSV to database with concurrency in Go](https://medium.com/@likeadityakumar/migrating-contacts-from-csv-to-database-with-concurrency-in-go-9f0101e1e44c)
- [Exploring historical gold prices with TimescaleDB](https://medium.com/@likeadityakumar/exploring-historical-gold-prices-with-timescaledb-b1b36237e496)

## Tools I use

| | |
|---|---|
| **Languages** | Python, Go, Java, JavaScript, SQL, C++ |
| **AI** | LangGraph, LangChain, Claude Code, OpenAI and Anthropic APIs, RAG |
| **Backend** | FastAPI, Django, Fiber, Express, gRPC, Next.js, React |
| **Data** | PostgreSQL, PostGIS, Redis, TimescaleDB, GCP Pub/Sub, AWS SNS/SQS |
| **Infra** | GCP, AWS, Docker, Kubernetes, Helm, Nginx, n8n |

## Find me

[LinkedIn](https://www.linkedin.com/in/aditya-k-b219a5185/) · [Medium](https://medium.com/@likeadityakumar) · [LeetCode](https://leetcode.com/likeadityakumar/) · [GeeksforGeeks](https://www.geeksforgeeks.org/profile/aditya14as) · [X](https://x.com/itzAditya14)
