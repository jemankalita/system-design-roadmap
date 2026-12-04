# 🛠️ Hands-on practice and estimation

[← Back to README](../../README.md)

| Resource | What | Cost | Est. time | Stage | Verdict |
|---|---|:-:|:-:|:-:|:-:|
| [sirupsen/napkin-math](#1-napkin-math) | Modern latency, throughput and cost numbers, plus estimation technique | 🆓 | ~1 h skim | 2–3 | ![](https://img.shields.io/badge/-Essential-2ea44f) |
| [Jeff Dean latency numbers](#2-latency-numbers-every-programmer-should-know) | The classic 2012-era table | 🆓 | 30 min | 2 | ![](https://img.shields.io/badge/-Reference_only-8250df) |
| [CodeCrafters](#3-codecrafters) | Build your own Redis, Kafka, DNS, HTTP server… | Freemium | 10–40 h per challenge | 5 | ![](https://img.shields.io/badge/-Optional_project-d29922) |
| [LLD / machine-coding drills](#4-lld--machine-coding-drills) | Timed OOP design problems | 🆓 | 1.5–2 h each | 4 | ![](https://img.shields.io/badge/-Essential_(India)-2ea44f) |

---

## 1. napkin-math

| | |
|---|---|
| **Link** | [github.com/sirupsen/napkin-math](https://github.com/sirupsen/napkin-math) |
| **Why** | Numbers **re-measured in October 2026** on current cloud hardware (GCP c4, AWS Graviton4) |
| **Est. time** | about 1 h to skim and internalize, then 5 min of estimation per design problem |

**Numbers worth memorizing (from the repo):**

| Operation | ≈ Latency |
|---|:-:|
| Memory random read | 100 ns |
| SSD random 8 KiB read | 100 µs |
| Network round trip, same zone | 100 µs |
| Simple DB query | ~500 µs |
| Blob storage GET | ~80 ms |

It also covers cloud cost tables, Fermi decomposition, working in powers of ten, and the rule of "no more than 6 assumptions". (Hello Interview's "Numbers to Know" page is premium, and napkin-math covers the same ground for free.)

> [!TIP]
> Interviewers on Reddit say candidates "get bogged down in math". Spend about **1 hour** here and keep estimates to one line each; don't make it a drill topic.

---

## 2. Latency numbers every programmer should know

| | |
|---|---|
| **Links** | [Original gist (jboner)](https://gist.github.com/jboner/2841832) · [Interactive version by year (Colin Scott)](https://colin-scott.github.io/personal_website/research/interactive_latency.html) |
| **Est. time** | 30 min |

**Verdict:** historically important. The **orders of magnitude** still hold (cache ≪ memory ≪ SSD ≪ network ≪ disk seek ≪ cross-continent), but the absolute values are from about 2012. Use napkin-math for numbers you quote in an interview.

---

## 3. CodeCrafters

| | |
|---|---|
| **Catalog** | [app.codecrafters.io/catalog](https://app.codecrafters.io/catalog) · [Pricing](https://codecrafters.io/pricing) |
| **Free tier** | Limited content, plus **one challenge free each month** (rotates) |
| **Paid** | 3-month, 1-year and lifetime plans (check the pricing page; regional discounts may apply) |
| **Languages** | Go, Rust, Python, Java, C++, TypeScript and more |

| Challenge | Stages | What you learn | Est. time (base stages) |
|---|:-:|---|:-:|
| [Build your own Redis](https://app.codecrafters.io/courses/redis/overview) | 115 (incl. extensions) | Event loop, RESP protocol, expiry, **replication**, persistence, streams | 15–25 h base |
| [Build your own Kafka](https://app.codecrafters.io/courses/kafka/overview) | 25 | Binary protocol, topics and partitions, log storage | 10–15 h |
| Build your own DNS server | 8 | UDP, DNS packet format, forwarding | 5–8 h |
| Build your own HTTP server | 14 | TCP, HTTP parsing, concurrency, compression | 5–8 h |

**Verdict:** the best way to turn theory into a **resume-worthy project**. Do one, Redis being the most relevant, after Stage 2. A free alternative is [MIT 6.5840 Lab 1](https://pdos.csail.mit.edu/6.5840/labs/lab-mr.html).

---

## 4. LLD / machine-coding drills

| | |
|---|---|
| **Problem bank** | [github.com/amanboss9/low-level-design](https://github.com/amanboss9/low-level-design) (curated from Indian product-company rounds such as Flipkart, Cleartrip, Navi and Udaan) |
| **Guide** | [Hello Interview LLD in a Hurry](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/introduction) |

**The format to simulate (Flipkart-style, about 120 min):** ~15 min clarifying, ~90 min coding with checkpoints, ~15 min demo and extension. Interviewers add requirements live to test extensibility.

**Drill set (do each under a 90-minute timer, with runnable code and tests):**

| # | Problem | Patterns exercised |
|:-:|---|---|
| 1 | Parking Lot | Strategy (pricing), Factory (vehicles) |
| 2 | Vending Machine | **State** |
| 3 | Snake & Ladder | Clean modeling, game loop |
| 4 | LRU Cache | HashMap + doubly linked list |
| 5 | BookMyShow (movie booking) | Concurrency / seat locking |
| 6 | Elevator | State, scheduling Strategy |
| 7 | Rate Limiter | Token bucket / sliding window, Strategy |
| 8 | Splitwise | Observer, balance simplification |

**Core patterns to know cold:** Strategy · State · Factory · Observer · Singleton (and why to avoid overusing it) · plus SOLID principles.

**Est. time:** 8 problems × ~2 h, plus 5–6 h of guides, is about **20–25 h**.

> [!IMPORTANT]
> For Indian rounds, write **runnable Java (or your OOP language) with a main/driver, in-memory**, not pseudocode. Indian prompts now lean toward **wallets, slot booking with waitlists, discounts and BNPL**. The full India-specific plan (formats by company, resources, paid-course tiers and a 10-problem drill set) is in [**LLD for Indian interviews →**](lld-india.md)
