### I build backends, and AI agents that ship code.

Backend and AI engineer with about 4 years at product startups. I'm an SDE II at [Ivy Homes](https://ivy.homes/) (YC S21) in Bangalore. I work mostly in Python, FastAPI, Go and PostgreSQL, with Next.js when a service needs a screen on top.

## What I'm working on

**Sudarshan, an AI agent that answers questions and fixes bugs.** It works from Slack and Ivy Hub. Ask it a business question and it finds the answer. Report a bug, and about 30 minutes later there's a tested draft PR, but it writes no code until a person approves its plan. I built the harness it runs on. It handles about 100 queries a day and has shipped 200+ changes so far.

<p>
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="assets/sudarshan-narrow-dark.svg">
  <source media="(max-width: 640px)" srcset="assets/sudarshan-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/sudarshan-dark.svg">
  <img src="assets/sudarshan-light.svg" width="100%" alt="How Sudarshan works. A request comes in from Slack or Ivy Hub and goes through a role check. Read-only users can ask business questions, answered with RAG, text-to-SQL or a CSV export. Developers can also change code: the agent writes a plan, a person approves it, then it codes in a git worktree, runs checks, deploys to staging, takes Playwright screenshots and opens a draft PR. The harness is built on Claude Code and LangGraph, with state checkpointed in SQLite.">
</picture>
</p>

## Experience

**Ivy Homes, SDE II**<br>
Nov 2024 to now. A startup that buys and sells apartments. I joined as SDE I and was promoted in 17 months.

- **Pricing engine:** works out what to pay for an apartment. Pricing a home went from 2 days to 15 minutes.
- **Property records:** one trusted record of each apartment complex, built on PostGIS. It covers 1,000+ complexes and is re-checked every night.
- **Data pipeline:** uses Pub/Sub and LLMs to unify 1B+ property records.
- **API performance:** cut latency by 98% with Redis caching.

**Nucash Money, Backend Engineer**<br>
Feb 2023 to Oct 2024. A neobanking startup.

- **Loans over chat:** led 4 engineers building a service that works across several lenders and pays out in 30 minutes.
- **Digital gold and rewards:** built the gold trading service on TimescaleDB and the rewards service on AWS SNS/SQS.
- **Cloud costs:** cut the AWS bill by 24% with no downtime.

## Projects

**[Tempo](https://github.com/aditya14as/tempo)**, in Swift<br>
A Mac menu bar app that shows how far you are through your work day. It also handles window switching, clipboard history, keep-awake and a file shelf, so it replaces four apps. It uses 24 MB of memory where they use 219 MB ([benchmark](https://github.com/aditya14as/tempo#benchmark)).

```sh
brew install aditya14as/tempo/tempo
```

**[Ride hailing](https://github.com/aditya14as/ride-hailing)**, in Go, PostgreSQL and Redis<br>
A backend that matches riders to the nearest drivers, with surge pricing, idempotent APIs and live trip tracking. The [high-level](https://github.com/aditya14as/ride-hailing/blob/main/docs/HLD.md) and [low-level](https://github.com/aditya14as/ride-hailing/blob/main/docs/LLD.md) designs are written up in the repo.

**[SpyreUp](https://github.com/aditya14as/Spyreup-Technology)**, in Django<br>
An agency website with accounts, orders, payments and a blog. It was the only software project in the top 5 at Techzibition, IIT Roorkee.

## Tools I use

**Languages:** Python, Go, Java, JavaScript, SQL, C++<br>
**AI:** LangGraph, LangChain, Claude Code, OpenAI and Anthropic APIs, RAG<br>
**Backend:** FastAPI, Django, Fiber, Express, gRPC, Next.js, React<br>
**Data:** PostgreSQL, PostGIS, Redis, TimescaleDB, GCP Pub/Sub, AWS SNS/SQS<br>
**Infra:** GCP, AWS, Docker, Kubernetes, Helm, Nginx, n8n

## Writing

- [Migrating contacts from CSV to database with concurrency in Go](https://medium.com/@likeadityakumar/migrating-contacts-from-csv-to-database-with-concurrency-in-go-9f0101e1e44c)
- [Exploring historical gold prices with TimescaleDB](https://medium.com/@likeadityakumar/exploring-historical-gold-prices-with-timescaledb-b1b36237e496)
