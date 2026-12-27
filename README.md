<div align="center">
  <img src="./assets/header.svg" alt="Reginvolver — Distributed Backends, Risk & Reliability Engines, Multi-Agent Tooling" width="100%" />
</div>

<br/>

```text
$ whoami --verbose
handle      : reginvolver
focus       : distributed systems · reliability engineering · AI agent infrastructure
languages   : Go · Java · TypeScript
ethos       : fail-closed boundaries, deterministic state machines, evidence before assertions
```

---

### Selected Open Source & Engineering Work

| Project | Stack | Focus |
| :--- | :---: | :--- |
| [**deepcoldy/botmux**](https://github.com/deepcoldy/botmux) *(Contributor)* | `TypeScript` · `Bun` | Hardening multi-agent CLI orchestration, IM gateways (Lark / WeCom), sandboxing, SQLite indexing, and dashboard performance across 50+ PRs. |
| [**antispam**](https://github.com/reginvolver/antispam) | `Java` · `Spring Boot` | High-throughput real-time risk control engine built on a parallel **DAG** execution graph with dynamic Aviator rule evaluation and flexible policy routing. |
| [**rc_reginvolver**](https://github.com/reginvolver/rc_reginvolver) | `Go` · `PostgreSQL` | Reliable enterprise webhook/API notification & retry gateway using `SKIP LOCKED` durable queues, per-domain token-bucket rate limiting, and exponential backoff. |
| [**recruit-backend**](https://github.com/reginvolver/recruit-backend) | `Java` · `Spring` | Modular recruitment platform backend (`14★`) with clean domain layering and production-ready service APIs. |

---

### Core Stack

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Bun-14151A?style=flat-square&logo=bun&logoColor=white" alt="Bun" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

---

### Engineering Principles

- **Correctness under failure** — atomic writes, durable `fsync` ordering, idempotent delivery keys, and single-flight recovery locks over happy-path assumptions.
- **Fail-closed security** — strict origin/path normalization, explicit environment scrubbing, and boundary-verified sandboxing.
- **Measurable performance** — eliminate N+1 queries, redundant scans, and bundle bloat with reproducible benchmarks and mutation-tested invariants.

<div align="right">
  <sub><i>"Rise above. Focus on science."</i></sub>
</div>
