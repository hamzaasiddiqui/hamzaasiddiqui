<a href="https://hamzasiddiqui.vercel.app/"><img src="./banner.svg" width="100%" alt="Hamza Siddiqui, software engineer. I build AI automations and data pipelines that remove manual work." /></a>

<p align="center">
  <a href="https://hamzasiddiqui.vercel.app/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/-hamza-siddiqui/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:hamza.eins@gmail.com"><b>Email</b></a>
</p>

Hey, I'm Hamza. I'm a full-stack engineer at [TreeTraction](https://treetraction.com/), based in Islamabad, with a Computer Engineering degree from GIKI. I like finding the slow, repetitive part of someone's job and making it disappear.

### What I've shipped

- **70% faster campaign setup** at TreeTraction, by automating a manual process for the operations team
- **80%+ less time reviewing campaign data**, with AI summaries built on the OpenAI API
- **Stripe payments and the ledger behind them**, tracking thousands of transactions
- **A web and native mobile product for a US client**, leading a team of 4 engineers at Devsinc

### The problem I had the most fun with

Google's streaming speech API hangs up on you after about five minutes. **[STT Studio](https://github.com/hamzaasiddiqui/speech-to-text-web)** is built so the person talking never has to know.

```mermaid
flowchart LR
  A[Mic] --> B[AudioWorklet<br/>16 kHz PCM] --> C[WebSocket<br/>bridge]
  C --> D[Stream 1]
  C -. "rotates before the cutoff,<br/>replays unfinished audio" .-> E[Stream 2]
  D --> F[One clean transcript]
  E --> F
```

The obvious choice was recording WebM/Opus. It doesn't work, because you can't splice into the middle of a container format. Raw PCM can be cut at any sample, so that's what it streams. The tests simulate a three-stream session and check that the transcript comes out exact.

### Also worth a look

**[My portfolio](https://github.com/hamzaasiddiqui/portfolio)**: Next.js and Supabase, with row-level security on every table, custom shaders, and a guy with a monitor for a head. [Go meet him.](https://hamzasiddiqui.vercel.app/)

### What I reach for

**Frontend** &nbsp; TypeScript, React, Next.js, React Native<br/>
**Backend** &nbsp; Node.js, NestJS, Python, FastAPI<br/>
**Data** &nbsp; PostgreSQL, Supabase, MongoDB<br/>
**AI and infrastructure** &nbsp; OpenAI, LangChain, AWS, Docker, Terraform

---

Got a messy workflow or a stubborn technical problem? [Tell me about it.](mailto:hamza.eins@gmail.com)
