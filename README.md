<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/fetch-narrow.svg">
  <img src="assets/fetch.svg" width="100%" alt="aditya@bangalore, next to a spinning ASCII wheel. Work: SDE II at Ivy Homes (YC S21). Uptime: since Feb 2023. Langs: Python, Go, SQL, Java, Swift. Web: FastAPI, Django, Fiber, Next.js. Data: Postgres, PostGIS, Redis, Pub/Sub. Infra: GCP, AWS, Docker, Kubernetes. Agents: LangGraph, Claude Code.">
</picture>
</p>

The wheel is Sudarshan, an agent I built at [Ivy Homes](https://ivy.homes/). Someone reports a bug in Slack, and about 30 minutes later there's a draft PR. Roughly:

```python
async def sudarshan(bug):
    plan = await agent.plan(bug)
    if not await human.approves(plan):
        return  # no yes, no code

    tree = git.worktree()
    await agent.code(plan, tree)
    await checks.run(tree)
    url = await staging.deploy(tree)
    shots = await playwright.snap(url)
    return github.draft_pr(tree, shots)
```

Other things I've made:

- [**tempo**](https://github.com/aditya14as/tempo): a Mac menu bar app in Swift that replaces four others, in 24 MB of RAM instead of 219 ([benchmark](https://github.com/aditya14as/tempo#benchmark)). `brew install aditya14as/tempo/tempo`
- [**ride-hailing**](https://github.com/aditya14as/ride-hailing): nearest-driver matching, surge pricing and live trip tracking in Go, Postgres and Redis. The [HLD](https://github.com/aditya14as/ride-hailing/blob/main/docs/HLD.md) and [LLD](https://github.com/aditya14as/ride-hailing/blob/main/docs/LLD.md) are in the repo.
- [**spyreup**](https://github.com/aditya14as/Spyreup-Technology): a Django site from college. The only software project in the top 5 at Techzibition, IIT Roorkee.

I sometimes write things down, like [loading a CSV into a database with concurrency in Go](https://medium.com/@likeadityakumar/migrating-contacts-from-csv-to-database-with-concurrency-in-go-9f0101e1e44c) and [exploring gold prices with TimescaleDB](https://medium.com/@likeadityakumar/exploring-historical-gold-prices-with-timescaledb-b1b36237e496).
