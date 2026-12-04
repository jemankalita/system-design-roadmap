# 📕 Books

[← Back to README](../../README.md)

> [!NOTE]
> **Time estimates** assume about 15–20 pages per hour for dense technical prose, including notes. "Interview subset" is the part worth reading if your goal is interviews rather than mastery.

| # | Book | Pages | Cost | Stage | Full read | Interview subset | Verdict |
|:-:|---|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | [Designing Data-Intensive Applications, 2e](#1-designing-data-intensive-applications-2nd-edition) | 670 | 💲 Paid | 5 | 40–50 h | 15–20 h | ![](https://img.shields.io/badge/-Deep_dive-6e7781) |
| 2 | [Understanding Distributed Systems, 2e](#2-understanding-distributed-systems-2nd-edition) | 328 | 💲 $35 (2 ch. free) | 2→5 | 18–22 h | 8–10 h | ![](https://img.shields.io/badge/-Use_later-0969da) |
| 3 | [System Design Interview Vol 1 (Alex Xu)](#3-system-design-interview--an-insiders-guide-vol-1--vol-2-alex-xu) | 320 | 💲 Paid | 3 | 16–20 h | 8 h | ![](https://img.shields.io/badge/-Optional-d29922) |
| 4 | [System Design Interview Vol 2 (Xu & Lam)](#3-system-design-interview--an-insiders-guide-vol-1--vol-2-alex-xu) | 434 | 💲 Paid | 3→5 | 22–28 h | 6–8 h | ![](https://img.shields.io/badge/-Optional-d29922) |
| 5 | [Acing the System Design Interview](#4-acing-the-system-design-interview) | 472 | 💲 ~$33–55 | 3 | 25–30 h | n/a | ![](https://img.shields.io/badge/-Skip-cf222e) |
| 6 | [Database Internals](#5-database-internals) | ~370 | 💲 Paid | 5 | 22–28 h | n/a | ![](https://img.shields.io/badge/-Deep_dive-6e7781) |

---

## 1. Designing Data-Intensive Applications (2nd Edition)

| | |
|---|---|
| **Authors** | Martin Kleppmann & Chris Riccomini |
| **Publisher / date** | O'Reilly, **March 2026** (1st ed. was 2017) |
| **Length** | 670 pages · audiobook 27 h 13 m (July 2026) |
| **ISBN** | Paperback **978-1098119065** · e-book 978-1098119027. The **1st edition is 978-1449373320**, so check before you buy |
| **Links** | [Author's announcement](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html) · [O'Reilly](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781098119058/) · [Book site](https://dataintensive.net/) · [Shroff Indian edition (cheaper)](https://shroffpublishers.com/books/9789368089049) · [Audible](https://www.audible.com/pd/Designing-Data-Intensive-Applications-2nd-Edition-Audiobook/B0GS3QJY63) |
| **Level** | Intermediate → advanced |
| **Est. time** | **40–50 h** cover to cover (6–10 weeks at 5 h/week) · **15–20 h** interview subset |

**What it is:** the definitive book on *why* data systems behave the way they do: storage engines, replication, sharding, transactions, consistency and consensus, batch and stream processing. The 2nd edition adds cloud-native architectures and newer technologies.

**Interview subset:** read the chapters on **storage and retrieval** (B-trees vs LSM-trees), **replication**, **sharding/partitioning**, **transactions**, and **consistency and consensus**. Skim the rest.

**Verdict:** the best book in the field, but widely described as *overkill for junior and mid-level interviews*. Hello Interview recommends it at senior level. Read it **after** Stages 0–3, or for its own sake. Buy the 2nd edition; the 1st is superseded.

---

## 2. Understanding Distributed Systems (2nd Edition)

| | |
|---|---|
| **Author** | Roberto Vitillo (Principal Engineer in AWS's DynamoDB org) |
| **Length** | 328 pages · 33 chapters |
| **Cost** | **$35** e-book (PDF/EPUB, lifetime updates, 30-day refund). Paperback about $35 on Amazon. **First 2 chapters free** |
| **Link** | [understandingdistributed.systems](https://understandingdistributed.systems/) |
| **Level** | Beginner → intermediate |
| **Est. time** | **18–22 h** full read · **8–10 h** for Parts II–III |

**Structure (5 parts):**
1. **Communication:** TCP, TLS, DNS, APIs
2. **Coordination:** failure detection, time, leader election, replication, CAP/PACELC, transactions, sagas
3. **Scalability:** HTTP caching, CDN, partitioning, load balancing, data storage, caching, microservices, control/data planes, messaging
4. **Resiliency**
5. **Maintainability**

**Verdict:** the best *bridge* between beginner primers and DDIA: practical, breadth-first and short. Read the 2 free chapters first. If you like the style, it is the one paid book worth buying before DDIA.

---

## 3. System Design Interview – An Insider's Guide, Vol 1 & Vol 2 (Alex Xu)

| | Vol 1 | Vol 2 |
|---|---|---|
| **Authors** | Alex Xu | Alex Xu & Sahn Lam |
| **Length** | 320 pages | 434 pages |
| **Links** | [Amazon (ISBN 979-8664653403)](https://www.amazon.com/dp/B08CMF2CQF) | [Amazon (ISBN 978-1736049112)](https://www.amazon.com/dp/1736049119) |
| **Also in** | [ByteByteGo platform](https://bytebytego.com/courses/system-design-interview) (paid subscription) | same |
| **Est. time** | 16–20 h | 22–28 h |

<details>
<summary><b>Vol 1 chapters (16)</b></summary>

1. Scale from Zero to Millions of Users
2. Back-of-the-Envelope Estimation
3. A Framework for System Design Interviews
4. Design a Rate Limiter
5. Design Consistent Hashing
6. Design a Key-Value Store
7. Design a Unique ID Generator in Distributed Systems
8. Design a URL Shortener
9. Design a Web Crawler
10. Design a Notification System
11. Design a News Feed System
12. Design a Chat System
13. Design a Search Autocomplete System
14. Design YouTube
15. Design Google Drive
16. The Learning Continues

**Interview subset (about 8 h):** Ch. 1–3, then 4, 8, 11, 12.
</details>

<details>
<summary><b>Vol 2 chapters (13)</b></summary>

Proximity Service · Nearby Friends · Google Maps · Distributed Message Queue · Metrics Monitoring & Alerting · Ad Click Event Aggregation · Hotel Reservation · Distributed Email Service · S3-like Object Storage · Real-time Gaming Leaderboard · Payment System · Digital Wallet · Stock Exchange

**Interview subset (6–8 h):** Proximity Service, Distributed Message Queue, Hotel Reservation, Payment System.
</details>

**Verdict:** popular and well illustrated, but some readers find Vol 1 "quite sparse", and an experienced interviewer has written about failing an interview after *memorizing* its approaches. Hello Interview's **free** guides and the free [karanpratapsingh](https://github.com/karanpratapsingh/system-design) case studies cover the same core problems. **Optional single purchase:** if you want *one* case-study book, Vol 1 is still Reddit's most-cited beginner pick (*"very much top-down and accessible for beginners"*). Use it **closed-book**: attempt each chapter's problem before reading it. Borrow it if you can, and don't buy ByteByteGo just for it.

---

## 4. Acing the System Design Interview

| | |
|---|---|
| **Author** | Zhiyong Tan |
| **Publisher / date** | Manning, January 2024 · 472 pages |
| **Cost** | e-book $54.99 (often on sale for ~$32.99) · print + e-book $59.99 · included in Manning Pro ($24.99/mo) |
| **Link** | [manning.com](https://www.manning.com/books/acing-the-system-design-interview) |
| **Est. time** | 25–30 h |

**Covers:** scaling, distributed transactions, API gateway and service mesh, REST/RPC/GraphQL, caching, logging and monitoring, and communication.

**Verdict:** ![](https://img.shields.io/badge/-Skip-cf222e) It is solid, but it overlaps almost entirely with free material plus Hello Interview. Not worth the money or the hours at the new-grad level.

---

## 5. Database Internals

| | |
|---|---|
| **Author** | Alex Petrov |
| **Publisher / date** | O'Reilly, 2019 (1st edition; no 2nd edition confirmed as of Dec 2026) · ~370 pages |
| **Links** | [Book site (databass.dev)](https://www.databass.dev/) · [O'Reilly](https://www.oreilly.com/library/view/database-internals/9781492040330/) |
| **Est. time** | 22–28 h |

**Structure:** **Part I – Storage Engines** (B-trees, file formats, transaction processing and recovery, LSM-trees) and **Part II – Distributed Systems** (failure detection, leader election, replication and consistency, anti-entropy, distributed transactions, consensus).

**Verdict:** ![](https://img.shields.io/badge/-Deep_dive-6e7781) Excellent if you want to know *how a database actually works*, for example alongside [CMU 15-445](university-courses.md#3-cmu-15-445645-database-systems). Not needed for interviews. Read it only after DDIA's storage chapters make you curious.

---

## More books the community rates (hidden gems)

| Book | Cost | Stage | Why |
|---|:-:|:-:|---|
| *Head First Design Patterns* (2nd ed., O'Reilly) | 💲 | 4 | The book most often named in Indian LLD threads. Learn patterns intuitively |
| [*A Philosophy of Software Design*](https://web.stanford.edu/~ouster/cgi-bin/book.php) (John Ousterhout) | 💲 | 4–5 | Module design and complexity; sharpens LLD judgment |
| [*The Architecture of Open Source Applications*](https://aosabook.org/en/) | 🆓 online | 5 | Real systems explained by the people who built them |
| [Google SRE books](https://sre.google/books/) | 🆓 online | 5 | Reliability, SLOs, incident response: the operations side |
| *Designing Machine Learning Systems* (Chip Huyen) | 💲 | 5 | Only if you're targeting ML or AI-lab roles |

---

### Suggested reading order

```mermaid
flowchart LR
    A["UDS free chapters<br/>(~2 h)"] --> B["UDS full<br/>(18–22 h)"]
    B --> C["DDIA 2e<br/>(40–50 h)"]
    C --> D["Database Internals<br/>(22–28 h)"]
    X["Alex Xu Vol 1<br/>(optional, Stage 3)"] -.-> C
```
