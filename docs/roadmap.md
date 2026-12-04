# 🗺️ The roadmap, stage by stage

[← Back to README](../README.md)

> [!NOTE]
> **Pace assumption:** about 3 h/week alongside DSA prep. Double the pace and halve the weeks if system design is your main focus. Hours are estimates (listed lesson minutes ×~2 for notes and labs).

```mermaid
timeline
    title ~27 weeks at ~3 h/week
    Weeks 1–3   : Stage 0 · Prerequisites
    Weeks 4–7   : Stage 1 · Intro (designed-to-scale)
    Weeks 8–17  : Stage 2 · Core (learnsystem.design M01–M04 + Karan)
    Weeks 18–23 : Stage 4 · LLD / machine coding
    Weeks 24–27 : Stage 3 · HLD practice (right before HLD loops)
    Later       : Stage 5 · Deep dives
```

> Stages 3 and 4 are ordered by **which interview you face first**. For Indian new-grad / SDE-1 loops, LLD usually comes first, so do Stage 4 before Stage 3. For loops with a "design a URL shortener" round, swap them.

---

## Stage 0 · Prerequisites (6–10 h · ~3 weeks)

**Goal:** explain what happens when you type a URL and press Enter, down to DNS, TCP, TLS and HTTP.

| Do | Resource | Est. |
|---|---|:-:|
| Read Chapter I: IP, OSI model, TCP/UDP, DNS, load balancing, clustering, caching, CDN, proxy | [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) | 3–4 h |
| Read Chapter II (first half): SQL databases, NoSQL, SQL vs NoSQL, indexes, normalization, ACID/BASE, transactions | same | 3–4 h |
| Fill gaps: DNS, CDN, TLS explainers | [Cloudflare Learning Center](https://www.cloudflare.com/learning/) | 1–2 h |

✅ **Done when:** you can whiteboard a request's path from browser → DNS → load balancer → app → cache → DB and back, naming the protocol at each hop.

---

## Stage 1 · Intro (10–12 h · ~4 weeks)

**Goal:** see every building block in motion once.

| Do | Resource | Est. |
|---|---|:-:|
| All 9 modules, in order. Step through each diagram; don't rush | [designed-to-scale](https://designed-to-scale.vercel.app/) | 8 h listed → 10–12 h |
| Optional 5-min refreshers for anything fuzzy | [ByteByteGo system-design-101](https://github.com/ByteByteGoHq/system-design-101) | — |

✅ **Done when:** you can explain, without notes, why you'd add a cache, a replica, a shard, a queue and a CDN, and what each one costs you.

---

## Stage 2 · Core concepts (25–35 h · ~10 weeks)

**Goal:** understand trade-offs, not just definitions.

| Week | Do | Resource |
|:-:|---|---|
| 1–3 | **M01 Scaling a Service**: load balancing, caching, consistent hashing. Commit to a prediction before every simulation | [learnsystem.design](https://learnsystem.design/curriculum/) |
| 3–5 | **M02 Databases & Replication**: replication lag, quorums, partitioning. Read alongside Karan Ch. II (Replication, CAP, PACELC, Sharding, Consistent Hashing) | learnsystem.design + [Karan](https://github.com/karanpratapsingh/system-design) |
| 6–7 | **M03 Queues & Streams**. Read alongside Karan Ch. III (Message Queues, Pub-Sub, REST/GraphQL/gRPC, long-polling/WebSockets/SSE) | same |
| 8–9 | **M04 Rate Limiting & Backpressure** | learnsystem.design |
| 10 | Estimation: read napkin-math, then estimate QPS and storage for 3 apps you use | [napkin-math](https://github.com/sirupsen/napkin-math) |

✅ **Done when:** given "1M DAU, read-heavy", you can estimate QPS and storage on a napkin, and say where you'd put caching and replication and why.

📍 **Checkpoint:** open [roadmap.sh/system-design](https://roadmap.sh/system-design) and tick off what you know. Ignore the Azure cloud-pattern nodes.

---

## Stage 3 · HLD interview practice (15–20 h · ~4 weeks)

**Goal:** produce a reasonable design in 45 minutes, out loud.

| Do | Resource | Est. |
|---|---|:-:|
| Learn the framework: Introduction, How to Prepare, Delivery, Core Concepts, Key Technologies, Patterns | [Hello Interview – in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction) | 6 h |
| Read the primer's "How to approach a system design interview" plus 3 solutions: Pastebin/Bit.ly, Twitter timeline, scaling on AWS | [system-design-primer](https://github.com/donnemartin/system-design-primer) | 3 h |
| **Attempt first, then compare:** Bitly → Ticketmaster → News Feed → WhatsApp → Rate Limiter | [Hello Interview breakdowns](resources/platforms.md#1-hello-interview) | 8–10 h |
| Redo the 3 capstones as timed practice | learnsystem.design **M10** | 3 h |
| Answer the **117 junior-tagged questions** out loud (spot-check) | learnsystem.design question bank | ongoing |
| Optional: 2–3 free peer mocks | [Exponent / Aced](https://www.tryexponent.com/) | 3 h |

✅ **Done when:** you can do Bitly and News Feed in 45 minutes each, covering requirements → estimates → API → data model → high-level design → one deep dive, without looking anything up.

---

## Stage 4 · LLD / machine coding (20–30 h · ~6 weeks)

**Goal:** working, extensible OOP code in 90 minutes.

| Do | Resource | Est. |
|---|---|:-:|
| Learn the framework: Intro, Delivery, OOP Concepts, Design Principles, Patterns | [Hello Interview – LLD in a Hurry](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/introduction) | 5–6 h |
| 8 timed drills: Parking Lot, Vending Machine, Snake & Ladder, LRU Cache, BookMyShow, Elevator, Rate Limiter, Splitwise | [amanboss9/low-level-design](https://github.com/amanboss9/low-level-design) + [drill set](resources/hands-on.md#4-lld--machine-coding-drills) | 16–20 h |

✅ **Done when:** you can build Parking Lot with tests in under 90 minutes, and absorb a surprise new requirement without rewriting your classes.

---

## Stage 5 · Deep dives (open-ended)

Pick by interest; none of this is required for new-grad interviews.

| Track | Resources | Est. |
|---|---|:-:|
| Distributed-systems theory | [Kleppmann lectures](resources/university-courses.md#1-martin-kleppmann--cambridge-distributed-systems) → [Understanding Distributed Systems](resources/books.md#2-understanding-distributed-systems-2nd-edition) → [DDIA 2e](resources/books.md#1-designing-data-intensive-applications-2nd-edition) | 70–80 h |
| Advanced modules | learnsystem.design **M05–M09** (consensus, observability, storage engines, distributed transactions, edge) | 10–15 h |
| Papers | [MapReduce → GFS → Bigtable → Dynamo → Raft → Spanner](resources/papers.md) | 16–21 h |
| Build something | [CodeCrafters Redis](resources/hands-on.md#3-codecrafters) or [MIT 6.5840 Labs 1–2](resources/university-courses.md#2-mit-65840-formerly-6824-distributed-systems) | 15–30 h |
| Databases | [CMU 15-445 subset](resources/university-courses.md#3-cmu-15-445645-database-systems) → [Database Internals](resources/books.md#5-database-internals) | 40–50 h |
| Real-world architecture | [InterviewReady links](https://github.com/InterviewReady/system-design-resources) · [Hello Interview "in the wild"](https://www.hellointerview.com/learn/system-design/in-the-wild) · [Arpit Bhayani](https://www.youtube.com/@AsliEngineering) | ongoing |
