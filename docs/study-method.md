# 🧠 Study method

[← Back to README](../README.md)

## The attempt-first loop

```mermaid
flowchart LR
    A["1 · Pick a problem"] --> B["2 · Attempt it yourself<br/>30–45 min timer<br/>paper / Excalidraw"]
    B --> C["3 · Explain it out loud<br/>(record yourself)"]
    C --> D["4 · Compare with a reference"]
    D --> E["5 · Write down 3 gaps"]
    E --> F["6 · Revisit in 1–2 weeks"]
    F --> B
```

Experienced interviewers and every Reddit community we sampled agree on one method: **attempt before you read the solution.** The most-upvoted version is *"read the problem, close the book, try it on paper for 20 mins, then see what he did. You remember the stuff you got wrong."* Explaining a design out loud under time pressure is a different skill from reading about it. Interviewers who have run hundreds of loops report that candidates often improved more from a handful of mock interviews than from weeks of extra study.

## A 45-minute HLD template

| Minutes | Step | Output |
|:-:|---|---|
| 0–5 | **Requirements** | 3–5 functional requirements, plus non-functional ones (scale, latency, consistency) |
| 5–10 | **Estimates** | QPS, storage, bandwidth (use [napkin-math](https://github.com/sirupsen/napkin-math)) |
| 10–15 | **API + data model** | Endpoints, entities, which DB and **why** |
| 15–30 | **High-level design** | Boxes and arrows that satisfy each requirement |
| 30–45 | **Deep dive** | 1–2 bottlenecks: caching, sharding, hot keys, failure modes |

## ✅ Do

- **Commit to a prediction** before running a learnsystem.design simulation.
- **Make decisions and say why.** There is no single "best" design; reasoning about trade-offs is what's graded.
- **Estimate with real numbers** (2026 hardware, not 2012).
- For LLD: use a **90-minute timer**, write **runnable code with a driver class**, and have a friend add a surprise requirement halfway through.

## 🆓 Free mock interviews

- Peers or classmates: swap interviewer and candidate roles weekly.
- [Exponent/Aced](https://www.tryexponent.com/): 5 free peer mocks a month.
- Volunteer mock slots on the Rands Leadership Slack (a Reddit suggestion).
- **An LLM as the interviewer:** ask it to play a strict interviewer, withhold answers, push back on your choices, and grade you at the end.

Start mocks **2–4 weeks before** real loops. Several people say a handful of mocks helped more than weeks of reading.

## ❌ Don't

- **Memorize reference architectures.** A well-known engineering writer describes failing an interview after doing exactly that with a popular book.
- **Name-drop technologies** (Kafka, Cassandra) without a reason. Interviewers notice.
- **Jump ahead** to sharding, consensus or multi-region before you can explain a cache-aside read path.
- **Cover every topic shallowly**, or **hoard repos** that repeat each other.
- At junior level, **don't fight the interviewer's steering.** They expect to drive the conversation.
