# Maciej Chacinski — Warsaw

The data lied more than the code did, so I built the instruments to catch it.

**Shipped, not sketched:**

- **[beatvids.app](https://beatvids.app)** — live browser video editor for music
  producers. ~760k tracked lines, ~302k of them automated tests, all hand-written.
  An earlier Shopify version was paid for by 40+ users.
- **Producer outreach platform** — Electron + React + Flask + PostgreSQL + Redis + AWS.
  100K+ emails sent.
- **[job-search-swarm](https://github.com/yippietheproducer/job-search-swarm)** — a
  128-worker host-partitioned job-search engine with per-host semaphores, plus
  funding-news → ATS arbitrage and 12 months of founder-posted ads. It found the
  blind spots in its own data: 10 API filters silently ignored across 6 sources, a
  category that made a real market look empty, 4 unit traps. **242 tests.**

**How I work** — three rules, each one bought:

- **Fetch once, filter many times.** Re-running a filter should never re-hit someone
  else's server. Burst-sweeping one host at 12 workers put my IP in a shared
  rate-limit penalty box — 429 on 434/434 probes, 30+ minutes. Now: 128 workers
  wide, 4 per host, semaphore keyed by hostname.
- **A missing lane, a ragged row, an errored request, and a genuinely empty result
  are four different things.** Collapsing them into one is how you ship a lie.
- **Verify every claim against the payload, not a summary of it.** An API that
  ignores your filter looks exactly like an API that matched nothing.

MSc Computer Science, SGGW Warsaw (2025–). Open to **remote part-time or contract
(~20 h/week)** in TypeScript/React/Node, Python, or LLM/agent systems.

**[chacinskimaciej@gmail.com](mailto:chacinskimaciej@gmail.com)**
