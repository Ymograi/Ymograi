<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Yash Mograi, beside the payoff diagram of a short straddle">
</picture>

### Hi, I'm Yash, an engineering lead in Delhi NCR, India.

I build backend systems, distributed data pipelines and web platforms, and I care most about making complex systems easier to operate, debug and evolve. I also build automated trading systems for Indian markets: mostly options, mostly Python.

[Email](mailto:ymograi@gmail.com) · [LinkedIn](https://linkedin.com/in/yashmograi)

#### What I work on

- **Distributed backends:** event-driven services, async workers, APIs, caching and fault-tolerant workflows
- **Production reliability:** event instrumentation, observability, monitoring and incident analysis
- **AI-powered QA:** scheduled browser checks, visual, interactive and code-level, with Claude Code and Playwright
- **Technical leadership:** system design, mentoring, code reviews, delivery planning and releases

#### Personal project: algorithmic trading platform

A long-running Python platform that takes live market ticks, turns them into candles, runs options strategies on them and places the orders. It's four Flask services and a scheduler on PostgreSQL, RabbitMQ and Docker. The code is private.

<details>
<summary><b>More about the platform</b></summary>
<br>

- **Broker APIs:** one interface over four brokerages, including Zerodha Kite Connect, Dhan and Noren
- **Market data:** event-driven OHLCV aggregation across seven timeframes with NumPy
- **Strategies:** stateful execution, indicator signals with pandas and TA-Lib, restart recovery, order management and risk controls
- **Research:** historical backtesting and options-data ETL
- **Dashboards:** Vue front ends

</details>

<details>
<summary><b>Technology stack</b></summary>
<br>

- **Languages:** Python, Go, TypeScript, JavaScript, SQL
- **Backend:** FastAPI, Flask, Celery, NestJS
- **Data and messaging:** PostgreSQL, Redis, RabbitMQ, Snowflake, NumPy, pandas, TA-Lib
- **Frontend:** Vue.js, Vite, server-side rendering
- **Cloud and delivery:** AWS, GCP, Docker, Kubernetes, GitHub Actions
- **Automation and quality:** Playwright, Claude Code

</details>

**Working on something similar?** [Send me an email](mailto:ymograi@gmail.com).
