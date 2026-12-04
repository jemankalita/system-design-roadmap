# 🎯 Interview platforms

[← Back to README](../../README.md)

| Platform | Free tier | Paid price | Stage | Verdict |
|---|---|---|:-:|:-:|
| [Hello Interview](#1-hello-interview) | ✅ ~60% free (46 of 76 SD pages; 16 of 32 breakdowns) + free LLD guide | $47/mo · $89/yr · $299 lifetime (official) | 3–4 | ![](https://img.shields.io/badge/-Essential_(free)-2ea44f) |
| [ByteByteGo](#2-bytebytego) | Preview chapters only | ~$189/yr · ~$499 lifetime · ₹8,299/yr · ₹21,849 lifetime (third-party) | 3 | ![](https://img.shields.io/badge/-Skip_paid-cf222e) |
| [Grokking the System Design Interview](#3-grokking-the-system-design-interview-designgurus) | Intro + fundamentals | Per-course lifetime or annual (regional/UPI pricing) | 3 | ![](https://img.shields.io/badge/-Skip-cf222e) |
| [Exponent (now "Aced")](#4-exponent--aced) | ✅ 5 peer mocks / month | Pro $79/mo (third-party) | 3–4 | ![](https://img.shields.io/badge/-Optional_(free_mocks)-d29922) |

---

## 1. Hello Interview

Built by Evan King (former Meta staff engineer) and Stefan Mai (ex-Meta, Amazon). It is the **most-recommended system design resource on Reddit in 2025–26**, with about 73 mentions across 21 threads we sampled. Treat that number with care: several viral "guides" praising it were called out by commenters as AI-written ads or purchased accounts (see [community insights](../community-insights.md)). The free content holds up on its own: spot-checks of the Bitly, CAP and Key Technologies pages found them accurate, and many pages were updated in 2026.

### 🆓 vs 🔒 System Design: exactly what's free (checked page by page, Dec 2026)

**46 of 76 pages are free (~60%).** The newest problem breakdowns are all premium.

| Section | 🆓 Free | 🔒 Premium |
|---|---|---|
| **In a Hurry** (7) | All 7: [Introduction](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction) · [How to Prepare](https://www.hellointerview.com/learn/system-design/in-a-hurry/how-to-prepare) · [Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) · [Core Concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts) · [Key Technologies](https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies) · [Common Patterns (overview)](https://www.hellointerview.com/learn/system-design/in-a-hurry/patterns) · [Breakdowns index](https://www.hellointerview.com/learn/system-design/in-a-hurry/problem-breakdowns) | — |
| **Core concepts** (9) | [Networking Essentials](https://www.hellointerview.com/learn/system-design/core-concepts/networking-essentials) · [API Design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) · [Data Modeling](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling) · [Caching](https://www.hellointerview.com/learn/system-design/core-concepts/caching) · [Sharding](https://www.hellointerview.com/learn/system-design/core-concepts/sharding) · [Consistent Hashing](https://www.hellointerview.com/learn/system-design/core-concepts/consistent-hashing) · [CAP Theorem](https://www.hellointerview.com/learn/system-design/core-concepts/cap-theorem) | Database Indexing · Numbers to Know |
| **Patterns** (7) | — (only the free overview above) | All 7: Real-time Updates · Dealing with Contention · Multi-step Processes · Scaling Reads · Scaling Writes · Large Blobs · Long-running Tasks |
| **Deep dives** (15) | [Redis](https://www.hellointerview.com/learn/system-design/deep-dives/redis) · [Kafka](https://www.hellointerview.com/learn/system-design/deep-dives/kafka) · [Cassandra](https://www.hellointerview.com/learn/system-design/deep-dives/cassandra) · [DynamoDB](https://www.hellointerview.com/learn/system-design/deep-dives/dynamodb) · [Elasticsearch](https://www.hellointerview.com/learn/system-design/deep-dives/elasticsearch) · [API Gateway](https://www.hellointerview.com/learn/system-design/deep-dives/api-gateway) · [Temporal](https://www.hellointerview.com/learn/system-design/deep-dives/temporal) · [Proximity Search](https://www.hellointerview.com/learn/system-design/deep-dives/proximity-search) · [Vector DBs](https://www.hellointerview.com/learn/system-design/deep-dives/vector-databases) · [Time-series DBs](https://www.hellointerview.com/learn/system-design/deep-dives/time-series-databases) | PostgreSQL · Flink · ZooKeeper · Data Structures for Big Data · Change Data Capture |
| **Problem breakdowns** (32) | 16 (see below) | Yelp · Instagram · Strava · Distributed Cache · Online Auction · Job Scheduler · News Aggregator · Price Tracker · Notification System · Robinhood · Google Docs · Payment System · Metrics Monitoring · Online Chess · ChatGPT · Flash Sale |
| **[In the wild](https://www.hellointerview.com/learn/system-design/in-the-wild)** (6) | All 6 (Shopify, Discord, Slack, Figma, Spotify, Meta engineering write-ups) | — |

**Free replacements for the locked pages:** for *Numbers to Know*, use [napkin-math](https://github.com/sirupsen/napkin-math). For *Database Indexing*, use [Karan Ch. II "Indexes"](https://github.com/karanpratapsingh/system-design). For the *pattern pages*, use the free Common Patterns overview plus [learnsystem.design](https://learnsystem.design/curriculum/) M01–M04.

**Recommended free breakdowns** (attempt closed-book for 35–45 min first, then read; ~1.5–2 h each):

| Order | Problem | Why this one |
|:-:|---|---|
| 1 | [Bitly (URL shortener)](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly) | The canonical first problem: hashing, read-heavy caching |
| 2 | [Rate Limiter](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-rate-limiter) | Algorithms plus distributed counters |
| 3 | [Ticketmaster](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) | Booking and contention, the same domain as Indian machine-coding rounds |
| 4 | [Facebook News Feed](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-news-feed) | Fan-out on write vs read |
| 5 | [WhatsApp](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) | Real-time delivery, WebSockets |
| 6 | [Local Delivery (Gopuff)](https://www.hellointerview.com/learn/system-design/problem-breakdowns/gopuff) | The quick-commerce pattern (Swiggy, Zepto, Blinkit) |
| 7 | [Dropbox](https://www.hellointerview.com/learn/system-design/problem-breakdowns/dropbox) | Large blobs, sync |
| 8 | [Web Crawler](https://www.hellointerview.com/learn/system-design/problem-breakdowns/web-crawler) | Queues, politeness, dedup |

Other free breakdowns: [Uber](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber) · [YouTube](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube) · [Top K](https://www.hellointerview.com/learn/system-design/problem-breakdowns/top-k) · [Tinder](https://www.hellointerview.com/learn/system-design/problem-breakdowns/tinder) · [LeetCode](https://www.hellointerview.com/learn/system-design/problem-breakdowns/leetcode) · [FB Live Comments](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-live-comments) · [Ad Click Aggregator](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ad-click-aggregator) · [FB Post Search](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-post-search)

**Est. time (free tier):**

| Block | Reading | With practice |
|---|:-:|:-:|
| 7 "in a Hurry" pages | ~1.25 h | ~2 h |
| 7 free core concepts (Networking Essentials alone is ~11k words) | 2–2.5 h | 3 h |
| 8 recommended breakdowns | ~4 h | 12–16 h |
| 10 free deep dives | ~3.5 h | optional |

**Known criticisms:** some find the solutions "mid at best", and say the framework turns into a rote ritual if you follow it mechanically. One Reddit user said it throws distributed-systems terms around as if you already know them, which is a good reason to finish Stages 0–2 first. Every page also carries a premium upsell.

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
> The intro says *"for interviews in India or Asia, the expectation is closer to structured pseudocode"*. **Reddit reports from Flipkart, PhonePe and Razorpay (2025–26) disagree: they run your code.** Practice to the stricter standard: runnable, in-memory code with a main/driver. See [LLD for Indian interviews](lld-india.md).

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
