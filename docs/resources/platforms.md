# 🎯 Interview platforms

[← Back to README](../../README.md)

| Platform | Free tier | Paid price | Stage | Verdict |
|---|---|---|:-:|:-:|
| [Hello Interview](#1-hello-interview) | ✅ Strong ("in a Hurry" guides for HLD and LLD, many breakdowns) | $47/mo · $89/yr · $299 lifetime (official) | 3–4 | ![](https://img.shields.io/badge/-Essential_(free)-2ea44f) |
| [ByteByteGo](#2-bytebytego) | Preview chapters only | ~$189/yr · ~$499 lifetime · ₹8,299/yr · ₹21,849 lifetime (third-party) | 3 | ![](https://img.shields.io/badge/-Skip_paid-cf222e) |
| [Grokking the System Design Interview](#3-grokking-the-system-design-interview-designgurus) | Intro + fundamentals | Per-course lifetime or annual (regional/UPI pricing) | 3 | ![](https://img.shields.io/badge/-Skip-cf222e) |
| [Exponent (now "Aced")](#4-exponent--aced) | ✅ 5 peer mocks / month | Pro $79/mo (third-party) | 3–4 | ![](https://img.shields.io/badge/-Optional_(free_mocks)-d29922) |

---

## 1. Hello Interview

Written by ex-Meta and ex-Amazon interviewers. Community sentiment is unusually consistent: *"Hello interview is the goat prep"* (r/leetcode), and *"Follow HelloInterview religiously for system design interviews, they are more than enough"* (r/developersIndia).

### 🆓 System Design in a Hurry (free account; premium items show a 🔒)

| Section | Link | Est. time |
|---|---|:-:|
| Introduction | [/in-a-hurry/introduction](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction) | 20 min |
| How to Prepare | [/in-a-hurry/how-to-prepare](https://www.hellointerview.com/learn/system-design/in-a-hurry/how-to-prepare) | 20 min |
| Delivery Framework | [/in-a-hurry/delivery](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) | 45 min |
| Core Concepts | [/in-a-hurry/core-concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts) | 1.5 h |
| Key Technologies | [/in-a-hurry/key-technologies](https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies) | 1.5 h |
| Common Patterns | [/in-a-hurry/patterns](https://www.hellointerview.com/learn/system-design/in-a-hurry/patterns) | 1 h |
| Problem Breakdowns (index) | [/in-a-hurry/problem-breakdowns](https://www.hellointerview.com/learn/system-design/in-a-hurry/problem-breakdowns) | 10 min |

**Core-concept deep pages (~30–45 min each):**
[Networking Essentials](https://www.hellointerview.com/learn/system-design/core-concepts/networking-essentials) ·
[API Design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) ·
[Data Modeling](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling) ·
[DB Indexing](https://www.hellointerview.com/learn/system-design/core-concepts/db-indexing) ·
[Caching](https://www.hellointerview.com/learn/system-design/core-concepts/caching) ·
[Sharding](https://www.hellointerview.com/learn/system-design/core-concepts/sharding) ·
[Consistent Hashing](https://www.hellointerview.com/learn/system-design/core-concepts/consistent-hashing) ·
[CAP Theorem](https://www.hellointerview.com/learn/system-design/core-concepts/cap-theorem) ·
[**Numbers to Know**](https://www.hellointerview.com/learn/system-design/core-concepts/numbers-to-know)

**Pattern pages (~30–45 min each):**
[Real-time Updates](https://www.hellointerview.com/learn/system-design/patterns/realtime-updates) ·
[Dealing with Contention](https://www.hellointerview.com/learn/system-design/patterns/dealing-with-contention) ·
[Multi-step Processes](https://www.hellointerview.com/learn/system-design/patterns/multi-step-processes) ·
[Scaling Reads](https://www.hellointerview.com/learn/system-design/patterns/scaling-reads) ·
[Scaling Writes](https://www.hellointerview.com/learn/system-design/patterns/scaling-writes) ·
[Large Blobs](https://www.hellointerview.com/learn/system-design/patterns/large-blobs) ·
[Long-running Tasks](https://www.hellointerview.com/learn/system-design/patterns/long-running-tasks)

**Starter problem breakdowns** (attempt for 45 min first, then read; ~1.5–2 h each):

| Order | Problem | Why this one |
|:-:|---|---|
| 1 | [Bitly (URL shortener)](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly) | The canonical first problem: hashing, read-heavy caching |
| 2 | [Ticketmaster](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) | Contention and consistency |
| 3 | [Facebook News Feed](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-news-feed) | Fan-out on write vs read |
| 4 | [WhatsApp](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) | Real-time delivery, WebSockets |
| 5 | [Distributed Rate Limiter](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-rate-limiter) | Algorithms plus distributed counters |
| 6 | [Dropbox](https://www.hellointerview.com/learn/system-design/problem-breakdowns/dropbox) | Large blobs, sync |
| 7 | [Uber](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber) | Geospatial indexing |
| 8 | [YouTube](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube) | Video pipeline, CDN |

> Some breakdowns are premium-only and marked with a lock, and which ones are free changes over time.

**Est. total (free tier):** about **6 h** for "in a Hurry", **6–8 h** for the core-concept and pattern pages, and **12–16 h** for 8 attempt-first breakdowns.

### 🆓 Low-Level Design in a Hurry

| Section | Link |
|---|---|
| Introduction (includes India/Asia expectations) | [/lld/in-a-hurry/introduction](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/introduction) |
| Delivery Framework | [/lld/in-a-hurry/delivery](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/delivery) |
| OOP Concepts | [/lld/in-a-hurry/oop-concepts](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/oop-concepts) |
| Design Principles | [/lld/in-a-hurry/design-principles](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/design-principles) |
| Design Patterns | [/lld/in-a-hurry/patterns](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/patterns) |
| Concurrency | [intro](https://www.hellointerview.com/learn/low-level-design/concurrency/intro) · [correctness](https://www.hellointerview.com/learn/low-level-design/concurrency/correctness) · [coordination](https://www.hellointerview.com/learn/low-level-design/concurrency/coordination) · [scarcity](https://www.hellointerview.com/learn/low-level-design/concurrency/scarcity) |

**LLD problems:** [Parking Lot](https://www.hellointerview.com/learn/low-level-design/problem-breakdowns/parking-lot) · [Elevator](https://www.hellointerview.com/learn/low-level-design/problem-breakdowns/elevator) · [BookMyShow](https://www.hellointerview.com/learn/low-level-design/problem-breakdowns/bookmyshow) · [Connect Four](https://www.hellointerview.com/learn/low-level-design/problem-breakdowns/connect-four) · [File System](https://www.hellointerview.com/learn/low-level-design/problem-breakdowns/file-system) · [Amazon Locker](https://www.hellointerview.com/learn/low-level-design/problem-breakdowns/amazon-locker) · [Inventory Management](https://www.hellointerview.com/learn/low-level-design/problem-breakdowns/inventory-management) · [Logging Service](https://www.hellointerview.com/learn/low-level-design/problem-breakdowns/logging-service) · [Rate Limiter](https://www.hellointerview.com/learn/low-level-design/problem-breakdowns/rate-limiter)

> [!IMPORTANT]
> The intro states that *"for interviews in India or Asia, the expectation is closer to structured pseudocode"*, and that smaller and mid-size companies there ask about design patterns more directly, with vaguer requirements.

**Est. time:** guides about 5–6 h, plus about 1.5–2 h per problem.

### 💲 Premium (official [pricing page](https://www.hellointerview.com/pricing), Dec 2026)

| Plan | Price | Notes |
|---|---|---|
| 1 month | **$47** (list $59) | One-time payment, no auto-renew |
| 1 year | **$89** (list $119) | |
| Lifetime | **$299** (list $399) | |

Includes 43 videos, SD/LLD/coding/behavioral courses, 66 guided-practice problems, 5,000+ reported questions, and 1, 2 or 10 AI mock interviews depending on plan. **Verdict:** the only paid product that community sentiment repeatedly calls worth it. It is still **unnecessary for most new-grad targets**; the free tier is enough.

---

## 2. ByteByteGo

| | |
|---|---|
| **By** | Alex Xu and team (includes both *System Design Interview* books plus OOD, ML system design, mobile system design and GenAI courses) |
| **Links** | [Courses](https://bytebytego.com/courses/system-design-interview) · [Pricing](https://bytebytego.com/pricing) · [Free newsletter](https://blog.bytebytego.com/) |
| **Price** | Not rendered on the official page at check time. Third-party checks: **~$189/yr or ~$499 lifetime**, **₹8,299/yr · ₹21,849 lifetime** in India. **No refunds**; preview chapters are free |

**Verdict:** ![](https://img.shields.io/badge/-Skip_paid-cf222e) The visual style is excellent, but the free [system-design-101](https://github.com/ByteByteGoHq/system-design-101) repo and newsletter already give you most of it. Paying is not justified at the new-grad stage.

---

## 3. Grokking the System Design Interview (DesignGurus)

| | |
|---|---|
| **Link** | [designgurus.io](https://www.designgurus.io/course/grokking-the-system-design-interview) |
| **Size** | 82 lessons · 23 videos · ~20 h · 237 assessments |
| **Free** | Intro and fundamentals lessons |
| **Note** | Educative's "Grokking *Modern* System Design" is a **different** course. PDFs circulating on GitHub or Scribd are old, unofficial copies |

**Verdict:** ![](https://img.shields.io/badge/-Skip-cf222e) Community opinion is sharply split, and the content overlaps with the free primers plus Hello Interview.

---

## 4. Exponent / Aced

| | |
|---|---|
| **Link** | [tryexponent.com](https://www.tryexponent.com/) (rebranded "Aced") |
| **Free** | **5 peer mock interviews per month**, sample lessons, limited question bank |
| **Paid** | Pro ~$79/month (third-party; annual figures reported inconsistently) |

**Verdict:** ![](https://img.shields.io/badge/-Optional-d29922) Use the **free peer mocks** in the 2–4 weeks before a real loop (about 1 h each). Feedback quality depends entirely on your peer.
