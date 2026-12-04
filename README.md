<div align="center">

<img src="assets/banner.svg" alt="System Design Roadmap — from one server to millions of users" width="100%"/>

<br/>

[![Stages](https://img.shields.io/badge/stages-6-7c9cff?style=for-the-badge)](#%EF%B8%8F-the-roadmap)
[![Time](https://img.shields.io/badge/time-75--105_h-5eead4?style=for-the-badge)](#%EF%B8%8F-time-budget)
[![Cost](https://img.shields.io/badge/core_path-100%25_free-2ea44f?style=for-the-badge)](#%EF%B8%8F-the-roadmap)
[![Links](https://img.shields.io/badge/links-checked_Dec_2026-c4a8ff?style=for-the-badge)](#-how-this-was-built)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-lightgrey?style=for-the-badge)](LICENSE)

**A staged, time-boxed path for learning system design from scratch: what to use at each stage, how long it takes, and what to skip.**

[Roadmap](docs/roadmap.md) · [Resource library](#-resource-library) · [Ranked web resources](docs/web-resources-ranked.md) · [Skip list](docs/skip-list.md) · [Progress tracker](TRACKER.md)

</div>

---

## ⚡ Start here in 60 seconds

> [!TIP]
> **You do not need more content. You need an order.** Three free resources do most of the teaching. Everything else is either reference material, a later deep dive, or something to close.

| Step | Do this | Time |
|:---:|---|:---:|
| **1** | Click through [**designed-to-scale**](https://designed-to-scale.vercel.app/), a 40-lesson animated intro | ~8–12 h |
| **2** | Work modules 1–4 of [**learnsystem.design**](https://learnsystem.design/curriculum/). Predict the answer, then run the simulation | ~15–20 h |
| **3** | Read alongside it from [**karanpratapsingh/system-design**](https://github.com/karanpratapsingh/system-design), the best free written textbook | ~20–30 h |
| **4** | Practice with [**Hello Interview: System Design in a Hurry**](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction). Attempt each design before reading the answer | ~15–20 h |
| **5** | For new-grad or SDE-1 loops in India, also do [**Low-Level Design in a Hurry**](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/introduction) with 90-minute machine-coding drills | ~20–30 h |

---

## 🗺️ The roadmap

```mermaid
flowchart LR
    S0["<b>Stage 0</b><br/>Prerequisites<br/><i>6–10 h</i>"]:::s0 --> S1["<b>Stage 1</b><br/>Intro<br/><i>10–12 h</i>"]:::s1
    S1 --> S2["<b>Stage 2</b><br/>Core concepts<br/><i>25–35 h</i>"]:::s2
    S2 --> S3["<b>Stage 3</b><br/>HLD interview practice<br/><i>15–20 h</i>"]:::s3
    S2 --> S4["<b>Stage 4</b><br/>LLD / machine coding<br/><i>20–30 h</i>"]:::s4
    S3 --> S5["<b>Stage 5</b><br/>Deep dives<br/><i>open-ended</i>"]:::s5
    S4 --> S5

    classDef s0 fill:#e8ecff,stroke:#7c9cff,color:#111
    classDef s1 fill:#dcfce7,stroke:#22c55e,color:#111
    classDef s2 fill:#ccfbf1,stroke:#14b8a6,color:#111
    classDef s3 fill:#fef3c7,stroke:#f59e0b,color:#111
    classDef s4 fill:#ffe4e6,stroke:#f43f5e,color:#111
    classDef s5 fill:#ede9fe,stroke:#8b5cf6,color:#111
```

| Stage | Goal | Primary resources | Est. time |
|---|---|---|:---:|
| **0 · Prerequisites** | Know how one request travels: IP, TCP, DNS, HTTP, SQL basics | [Karan](https://github.com/karanpratapsingh/system-design) **Ch. I** (IP → Proxy) and **Ch. II** (SQL → Transactions), plus your CN/DBMS notes | 6–10 h |
| **1 · Intro** | Build a mental picture of every building block | [designed-to-scale](https://designed-to-scale.vercel.app/), all 9 modules (482 listed minutes) | 10–12 h |
| **2 · Core** | Understand trade-offs: replication, sharding, caching, queues, limits | [learnsystem.design](https://learnsystem.design/curriculum/) **M01–M04**, Karan **Ch. II–III**, [napkin-math](https://github.com/sirupsen/napkin-math) | 25–35 h |
| **3 · HLD practice** | Design under time pressure using a repeatable framework | [Hello Interview "in a Hurry"](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction), [Primer](https://github.com/donnemartin/system-design-primer) method and solutions, learnsystem.design **M10** | 15–20 h |
| **4 · LLD** | Write extensible, working OOP code in 90 minutes | [Hello Interview LLD](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/introduction), [amanboss9/low-level-design](https://github.com/amanboss9/low-level-design) | 20–30 h |
| **5 · Deep dives** | Real distributed-systems understanding | [DDIA 2e](docs/resources/books.md), [Kleppmann lectures](docs/resources/university-courses.md), [MIT 6.5840](docs/resources/university-courses.md), [papers](docs/resources/papers.md) | 50–200+ h |

📖 **Stage-by-stage detail, checkpoints, and "done when" criteria:** [`docs/roadmap.md`](docs/roadmap.md)

---

## ⏱️ Time budget

```mermaid
pie showData
    title Hours to interview-ready (midpoint estimates, Stages 0–4)
    "Stage 0 · Prerequisites" : 8
    "Stage 1 · Intro" : 11
    "Stage 2 · Core" : 30
    "Stage 3 · HLD practice" : 17
    "Stage 4 · LLD" : 25
```

```mermaid
gantt
    title Suggested pace at ~3 h/week alongside DSA (27 weeks)
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Foundations
    Stage 0 Prerequisites        :s0, 2027-01-04, 3w
    Stage 1 Intro                :s1, after s0, 4w
    section Core
    Stage 2 Core concepts        :s2, after s1, 10w
    section Interview
    Stage 4 LLD / machine coding :s4, after s2, 6w
    Stage 3 HLD practice         :s3, after s4, 4w
```

> [!NOTE]
> Hour figures are **estimates**: listed lesson minutes, roughly doubled for notes and labs, plus reading speeds of about 15–20 technical pages per hour. No source publishes a validated total. If you are **DSA-first** (internships or new-grad), keep system design to about 10–25% of your prep time. See [interview expectations](docs/interview-expectations.md).

---

## 📚 Resource library

Every resource has a dedicated page with **direct links, cost, level, exact chapters or modules, time estimate, and a verdict.**

<table>
<tr>
<td width="50%" valign="top">

### 🌐 [Web courses and repos](docs/web-resources-ranked.md)
13 popular free sites and GitHub repos, **ranked** with verdicts.<br/>
designed-to-scale · learnsystem.design · karanpratapsingh · system-design-primer · ByteByteGo 101 · roadmap.sh · …

</td>
<td width="50%" valign="top">

### 📕 [Books](docs/resources/books.md)
DDIA 2e · Understanding Distributed Systems · Alex Xu Vol 1 & 2 · Acing the SD Interview · Database Internals

</td>
</tr>
<tr>
<td valign="top">

### 🎯 [Interview platforms](docs/resources/platforms.md)
Hello Interview (free and premium) · ByteByteGo · Grokking · Exponent / Aced, with prices

</td>
<td valign="top">

### 🎓 [University courses](docs/resources/university-courses.md)
Kleppmann's Cambridge lectures · MIT 6.5840 · CMU 15-445, with lecture-by-lecture subsets

</td>
</tr>
<tr>
<td valign="top">

### 📺 [YouTube channels](docs/resources/youtube.md)
Hello Interview · ByteByteGo · Jordan Has No Life · Gaurav Sen · Arpit Bhayani · Hussein Nasser

</td>
<td valign="top">

### 🛠️ [Hands-on and estimation](docs/resources/hands-on.md)
CodeCrafters (Redis, Kafka, DNS, HTTP) · napkin-math · latency numbers · LLD drills

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 📄 [Classic papers](docs/resources/papers.md)
MapReduce → GFS → Bigtable → Dynamo → Raft → Spanner, with reading order, page counts, the interview concept each one teaches, and the matching MIT lecture

</td>
</tr>
</table>

---

## 🏆 At a glance: what to use vs. skip

| Verdict | Resources |
|---|---|
| ![Essential](https://img.shields.io/badge/-Essential-2ea44f) | designed-to-scale · learnsystem.design · karanpratapsingh/system-design · Hello Interview (free) · napkin-math |
| ![Use later](https://img.shields.io/badge/-Use_later-0969da) | system-design-primer (method and solutions) · Kleppmann lectures · Understanding Distributed Systems · InterviewReady links · ResourceHive |
| ![Reference only](https://img.shields.io/badge/-Reference_only-8250df) | ByteByteGo system-design-101 · roadmap.sh · System Design from First Principles · Jeff Dean latency numbers |
| ![Deep dive](https://img.shields.io/badge/-Deep_dive_(later)-6e7781) | DDIA 2e · MIT 6.5840 · CMU 15-445 · Database Internals · classic papers · Jordan Has No Life |
| ![Skip](https://img.shields.io/badge/-Skip-cf222e) | Paid ByteByteGo · Grokking · Acing the SD Interview · Fanout paid tier · insideout.sh · madd86/awesome-system-design · "Top 5 repos" listicles |

➡️ Full reasoning in [`docs/skip-list.md`](docs/skip-list.md).

---

## 🧠 How to study (the part most people skip)

```mermaid
flowchart LR
    A["Pick a problem"] --> B["Attempt it yourself<br/>30–45 min on paper / Excalidraw"]
    B --> C["Compare with reference"]
    C --> D["Write down 3 gaps"]
    D --> E["Revisit in 1–2 weeks"]
    E --> B
```

- ✅ **Attempt first, read second.** Explaining a design out loud under time pressure is a different skill from reading about it.
- ✅ **Make decisions and justify them.** No design is "best". The trade-offs are what interviewers grade.
- ❌ **Don't memorize reference diagrams** or name-drop Kafka or Cassandra without a reason.
- ❌ **Don't hoard repos.** Most system design repos cover the same 30 topics.

📖 More in [`docs/study-method.md`](docs/study-method.md).

---

## 📂 Repository layout

```text
.
├── README.md                     ← you are here
├── TRACKER.md                    ← copy-and-tick progress checklist
├── docs/
│   ├── roadmap.md                ← stage-by-stage plan with checkpoints
│   ├── web-resources-ranked.md   ← 13 free sites and repos, ranked
│   ├── interview-expectations.md ← what each level is actually asked
│   ├── study-method.md
│   ├── skip-list.md
│   └── resources/
│       ├── books.md
│       ├── platforms.md
│       ├── university-courses.md
│       ├── youtube.md
│       ├── hands-on.md
│       └── papers.md
└── assets/banner.svg
```

---

## 🔍 How this was built

- Each web course and repo was inspected directly: lesson counts, listed minutes, GitHub metadata through `gh api`, and paywall checks.
- Prices come from **official pricing pages where possible**. Third-party figures are labeled as such.
- Community sentiment comes from Reddit (r/cscareerquestions, r/csMajors, r/developersIndia, r/leetcode), Hacker News and interviewer blogs. It is anecdotal and labeled that way.
- **All links were checked in December 2026.** A few publishers (O'Reilly, Shroff, Cloudflare) block automated checks but work in a browser.

> [!WARNING]
> Prices and course contents change often. If something here is out of date, please [open an issue or PR](CONTRIBUTING.md).

<div align="center">

**If this saved you time, a ⭐ helps others find it.**

</div>
