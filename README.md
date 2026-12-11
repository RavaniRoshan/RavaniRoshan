# Ravani Roshan

**AI systems engineer — agent runtimes, LLM serving, and the reliability layer underneath them.**

I build the engineering systems around models: the part that runs agents, constrains them,
traces them, and serves the model itself. Computer science undergraduate in Ahmedabad,
graduating August 2027; looking for AI systems and agent infrastructure internships in Bengaluru.

- Site: https://roshan-s-digital-twin.vercel.app
- Resume: https://roshan-s-digital-twin.vercel.app/resume.pdf
- Email: ravaniroshansingh@gmail.com

## What I am working on

- **[refweir](https://github.com/RavaniRoshan/refweir)** — Self-hosted Git forge for coding agents — HMAC-SHA256 capability leases that expire in an hour and cannot leave `refs/heads/agent/*`, smart-HTTP and SSH in one Go binary, 47 tests.
- **[niki-agent](https://github.com/RavaniRoshan/niki-agent)** — Rust terminal coding agent — eleven providers, an approval card in front of every mutation, sessions on disk, 1.8 ms cold start (Ryzen 7 4800H, mean of 20 runs after 5 warm-ups).
- **[openjck](https://github.com/RavaniRoshan/openjck)** — Agent observability runtime — step traces, cost per step, loop detection and replay, published as one package on PyPI and npm.
- **[backstop](https://github.com/RavaniRoshan/backstop)** — In-process reliability layer for AI SDKs — token budgets, circuit breakers, backpressure; 0.07 ms p50 on the control path against an offline mock transport.
- **[mini-llm-engine](https://github.com/RavaniRoshan/mini-llm-engine)** — Small-model inference engine — paged KV cache at 86.9% utilisation on a synthetic fragmentation workload, continuous batching, GGUF, OpenAI-compatible serving.
- **[divya](https://github.com/RavaniRoshan/divya)** — Typed-decision market intelligence — 378 tests, 43 of 43 red-team cases fixed 15 defects, and a simpler engine that beat the recurrent loop (0.558 vs 0.508 at 8.5× cost).
- **[policyctl](https://github.com/RavaniRoshan/policyctl)** — Provider-agnostic deterministic policy runtime for coding agents — one `.policyctl.yml` enforced inside Claude Code, Codex, Cursor, and CI; `@policyctl/cli` on npm, MIT, under 12 ms per call.
- **[undertow](https://github.com/RavaniRoshan/undertow)** — Command-scoped syscall evidence tracer for local Linux builds — ptrace the command you chose, store normalised evidence in SQLite, and get candidate causes, never proven ones. v0.1.0.
- **[aeris](https://github.com/RavaniRoshan/aeris)** — Independent web browser engine from scratch in Rust — parser, layout, JavaScript engine and sandboxed renderer, no Chromium/WebKit/Gecko/V8 inside; developer preview, loopback only until its online gate is met.

Every number above is measured and reproducible; each repository says how. Where a benchmark
does not exist, the repository says that too.

## GitHub activity

<div align="center">

<img src="https://raw.githubusercontent.com/RavaniRoshan/RavaniRoshan/main/assets/streak.svg" alt="GitHub streak card — current and longest streak" width="100%" />

</div>

## How I work

- **Runtime over wrapper.** An agent is a process with a tool loop, a policy, and a session —
  not a prompt with a chat box.
- **Reliability is a feature.** Budgets, breakers, and traces decide whether an agent is
  affordable to run, not whether it demos well.
- **Negative results stay published.** Divya's recurrent reasoning loop lost to the simpler
  engine at 8.5× the cost, so it stays opt-in.
- **One claim, one measurement.** If I cannot say what machine a number came from, it does not
  go on the page.

## Stack

Rust · Python · Go · TypeScript · SQLite · PostgreSQL · Docker · Linux · MCP · OpenAI / Anthropic
APIs · vLLM-style serving · GitHub Actions

## Elsewhere

- [GitHub](https://github.com/RavaniRoshan)
- [X](https://x.com/RoshanAIs)
- [LinkedIn](https://www.linkedin.com/in/roshan-ravani-3a79882a3/)
