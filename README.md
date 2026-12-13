<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Rodrigo Boratto. Software engineer and ex-CTO. Go, Flutter and applied AI. Co-founder and CTO of Hubbly, AI consulting at YodSoft, open to remote roles." src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/rodrigorwrz"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-rodrigorwrz-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://yodsoft.com"><img alt="YodSoft" src="https://img.shields.io/badge/YodSoft-yodsoft.com-1f2328?style=flat-square"></a>
  <a href="https://meuhubbly.com.br"><img alt="Hubbly" src="https://img.shields.io/badge/Hubbly-meuhubbly.com.br-1a7f37?style=flat-square"></a>
  <a href="https://gitlab.com/rodrigo.rwrz"><img alt="GitLab" src="https://img.shields.io/badge/GitLab-rodrigo.rwrz-FC6D26?style=flat-square&logo=gitlab&logoColor=white"></a>
</p>

I've been shipping production software since 2006. For seven years I was the CTO of
**RealLife English** (~100k monthly active users), where I owned the architecture end to end
and wrote much of the code. Today I'm the co-founder and CTO of **Hubbly**, I do AI consulting
through **YodSoft**, and I ship every day through coding agents: I write the specs and the
contracts, and I own the quality, the tests and what happens in production.

**Open to remote senior, staff and engineering-leadership roles** in Go, applied AI and platform
work. [Let's talk on LinkedIn](https://www.linkedin.com/in/rodrigorwrz).

## Hubbly: AI that answers every review the way the owner would

*Co-founder & CTO · live since July 2026 · [meuhubbly.com.br](https://meuhubbly.com.br)*

Hubbly reads every Google review a business gets, all the way through, replies in the brand's own
voice and flags the ones that need a person. The owner approves each reply or lets Hubbly publish it.

<table>
  <tr>
    <td align="center" width="50%"><h3>18 min</h3>typical time from review to reply</td>
    <td align="center" width="50%"><h3>41% → 99%</h3>of reviews answered at a single-location client,<br>before and after Hubbly</td>
  </tr>
</table>
<p><sub>Hubbly customers in Santa Catarina, Brazil, Q3 2026.</sub></p>

**Under the hood**

- **Go backend on Connect RPC and Protobuf**, a Flutter front end, Postgres and Redis. Ingestion and
  replies run as **idempotent Pub/Sub workers with dead-letter queues**.
- **Every AI call goes through [ai-cost-proxy](https://github.com/rwrz/ai-cost-proxy)**, so each reply
  has a measured cost per customer, read from the provider's own usage numbers.
- **An MCP server** lets Claude and ChatGPT users work their reviews from the chat, behind OAuth with
  PKCE and per-company permissions for each assistant.
- **Billing through a bank API over mTLS.**
- 3,700+ commits since March 2026, most of them out of the factory below.

## How I ship: an agentic software factory

I write the spec and review the contracts; agents do the typing. What makes it safe is the path
every change has to walk before it reaches me, and the rule that every slip that gets through
becomes a test, a rule or a skill update, so the same mistake doesn't ship twice.

```mermaid
flowchart LR
  S["Spec and contracts<br/><i>written by me</i>"] --> A["Architect agent<br/><i>architecture guide</i>"]
  A --> W["Author agent<br/><i>isolated sandbox</i>"]
  W --> G["Automated gates<br/><i>tests that fail first,<br/>mutation, e2e, duplication</i>"]
  G --> R["Independent reviewer<br/><i>never sees the<br/>author's reasoning</i>"]
  R --> P["Real screens with demo data<br/><i>published for my approval</i>"]
  P --> D(["Production"])
  P -. "money, customer-facing text,<br/>login, migrations" .-> Y{{"My explicit yes"}}
  Y --> D
```

## YodSoft: AI consulting and software development

*My software studio, building since 2009 · [yodsoft.com](https://yodsoft.com)*

I help small and mid-size businesses put AI to work without burning money: an honest assessment of
where AI pays off and where it doesn't, agents that work alongside the team (WhatsApp support, review
replies, lead triage) and hand over to a person when the case calls for it, and apps and backends from
prototype to production. Besides Hubbly, the studio ships its own products, like
[Blokfall](https://blokfall.com/), a real-time 1v1 puzzle duel that runs in the browser.

## Open source

| Project | What it is |
| --- | --- |
| [**ai-cost-proxy**](https://github.com/rwrz/ai-cost-proxy) | Self-hosted Go relay that meters every LLM, speech and image call (HTTP, SSE and real-time WebSocket audio) per tenant, user and feature, straight from the providers' own usage numbers. Runs in production. |
| [**calculadora-rtc-go**](https://github.com/rwrz/calculadora-rtc-go) | Go port of Brazil's official CBS/IBS tax calculators (the 2026 consumption-tax reform). A pure library, and every release is checked against the Receita Federal's own Java implementation. |
| [**zed-http-grpc**](https://github.com/rwrz/zed-http-grpc) | JetBrains-style `.http` files in Zed, with first-class gRPC, WebSocket and GraphQL requests. |
| [**zed-flutter**](https://github.com/rwrz/zed-flutter) | JetBrains-style pubspec actions and hot-reload launching for Flutter and Dart in Zed. |

### Upstream contributions

40 merged pull requests across 34 open-source projects since 2012. Some of them:

| Project | Contribution |
| --- | --- |
| [99designs/gqlgen](https://github.com/99designs/gqlgen) ![stars](https://img.shields.io/github/stars/99designs/gqlgen?style=flat-square&label=%E2%98%85&color=555) | [ISO 8601 `Duration` scalar](https://github.com/99designs/gqlgen/pull/2800) |
| [ServiceWeaver/weaver](https://github.com/ServiceWeaver/weaver) ![stars](https://img.shields.io/github/stars/ServiceWeaver/weaver?style=flat-square&label=%E2%98%85&color=555) | [Tracing sampler configurable through the standard OpenTelemetry variables](https://github.com/ServiceWeaver/weaver/pull/758); [custom base images in weaver-kube](https://github.com/ServiceWeaver/weaver-kube/pull/102) |
| [flutter-webrtc/flutter-webrtc](https://github.com/flutter-webrtc/flutter-webrtc) ![stars](https://img.shields.io/github/stars/flutter-webrtc/flutter-webrtc?style=flat-square&label=%E2%98%85&color=555) | [Fix a `ConcurrentModificationException` in the Android audio callback](https://github.com/flutter-webrtc/flutter-webrtc/pull/1985) |
| [eko/gocache](https://github.com/eko/gocache) ![stars](https://img.shields.io/github/stars/eko/gocache?style=flat-square&label=%E2%98%85&color=555) | [Fix the Rueidis store](https://github.com/eko/gocache/pull/185) |
| [nats-io/k8s](https://github.com/nats-io/k8s) ![stars](https://img.shields.io/github/stars/nats-io/k8s?style=flat-square&label=%E2%98%85&color=555) | [Expose nats-server profiling in the Helm chart](https://github.com/nats-io/k8s/pull/291) |
| [go-gorm/postgres](https://github.com/go-gorm/postgres) ![stars](https://img.shields.io/github/stars/go-gorm/postgres?style=flat-square&label=%E2%98%85&color=555) | CockroachDB fixes for [composite index names](https://github.com/go-gorm/postgres/pull/122) and [column defaults and types](https://github.com/go-gorm/postgres/pull/143) |
| [TKasperczyk/thunderbird-mcp](https://github.com/TKasperczyk/thunderbird-mcp) ![stars](https://img.shields.io/github/stars/TKasperczyk/thunderbird-mcp?style=flat-square&label=%E2%98%85&color=555) | [Folder flags, faster `searchMessages` and an `unreadOnly` filter](https://github.com/TKasperczyk/thunderbird-mcp/pull/13) |
| [zendframework/zendframework](https://github.com/zendframework/zendframework) ![stars](https://img.shields.io/github/stars/zendframework/zendframework?style=flat-square&label=%E2%98%85&color=555) | [Fix sessions that never expired](https://github.com/zendframework/zendframework/pull/2194), my first one, in 2012 |

In review: [compile mutants once behind run-time switches](https://github.com/unclebob/mutate4go/pull/2)
in Uncle Bob's mutate4go.

## Before: CTO at RealLife English (2019–2026)

- **Architected the platform**: a 60+ module Go monorepo of CQRS microservices (DDD, Clean
  Architecture, gRPC and Protobuf contracts) on CockroachDB, Redis and NATS JetStream, running on GKE.
- **Built the AI Coach**, a real-time voice tutor on LiveKit with STT, LLM and TTS fallback chains:
  ~7.6k users and ~520 sessions a day within weeks. Choosing each model on quality and cost took it
  from ~$0.05 to ~$0.01 per session.
- **Built a support agent** in Go on Google ADK that acts on the platform through gRPC tools with the
  support person's own permissions, so requests that used to become dev tickets are solved by support.
- **Moved ~15k paying subscribers** to the Daily Missions redesign with a 0.35% rollback, and Day-1
  retention went up ~12% in an A/B test.

## Stack

<p>
  <img alt="Go, Flutter, Dart, TypeScript, Node.js, React, PostgreSQL, Redis, Kubernetes, Google Cloud, AWS, Docker, Grafana, Prometheus, GitHub Actions" src="https://skillicons.dev/icons?i=go,flutter,dart,ts,nodejs,react,postgres,redis,kubernetes,gcp,aws,docker,grafana,prometheus,githubactions&perline=15">
</p>

gRPC and Protobuf · Connect · NATS JetStream · CockroachDB · LiveKit · MCP · Google ADK · Claude Code

<sub>Florianópolis, Brazil · UTC-3 · Portuguese (native), English (fluent)</sub>
