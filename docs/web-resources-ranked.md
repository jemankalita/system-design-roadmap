# 🌐 15 popular free system-design sites and repos, ranked

[← Back to README](../README.md)

Ranked for someone **starting from scratch who wants interview readiness eventually**. Each was inspected directly in December 2026. ➕ marks the two added later.

| Rank | Resource | Verdict | Format | Size / time | Why |
|:-:|---|:-:|---|:-:|---|
| 1 | [**learnsystem.design**](https://learnsystem.design/curriculum/) | ![](https://img.shields.io/badge/-Essential-2ea44f) | Interactive labs + simulator | 10 modules · 30 lessons · ~18.5 h listed | "Predict, then measure" labs, plus **336 interview questions** (117 junior / 122 mid / 97 senior). Free and complete |
| 2 | [**designed-to-scale**](https://designed-to-scale.vercel.app/) | ![](https://img.shields.io/badge/-Essential_·_start_here-2ea44f) | Animated stepped diagrams | 40 lessons · 9 modules · 482 min (~8 h) | The gentlest first introduction: 17 beginner, 20 intermediate and 3 advanced lessons |
| 3 | [**karanpratapsingh/system-design**](https://github.com/karanpratapsingh/system-design) | ![](https://img.shields.io/badge/-Essential-2ea44f) | Written textbook | ~45k words · 85 diagrams · 20–30 h | The best free linear read: IP/DNS up to 5 case studies. Still maintained (Idempotency chapter added Sep 2026) |
| 4 | [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | ![](https://img.shields.io/badge/-Use_later-0969da) | Summaries + solutions + Anki | 15–25 h | Use its **4-step interview method** and 8 worked solutions. Topic content is frozen around 2017–2020 |
| 5 | [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) | ![](https://img.shields.io/badge/-Reference-8250df) | ~400 one-image explainers | Browse | Great for 5-minute revision. Shallow, partly off-topic, no commits since Apr 2025 |
| 6 | [roadmap.sh/system-design](https://roadmap.sh/system-design) | ![](https://img.shields.io/badge/-Reference-8250df) | Clickable topic map | 147 nodes | A gap checklist, not a course. Ignore the Azure cloud-pattern nodes |
| 7 | [ResourceHive](https://resourcehive.dev/s/system-design) | ![](https://img.shields.io/badge/-Use_later-0969da) | Scored directory | 27 resources | Useful for picking deep dives. Some scores are AI-assessed |
| 8 | [InterviewReady/system-design-resources](https://github.com/InterviewReady/system-design-resources) | ![](https://img.shields.io/badge/-Use_later-0969da) | Link list | 144 links | Real engineering blogs and papers, but no commentary. Use it in Stage 5 |
| 9 | [System Design from First Principles](https://system-design-from-first-principles.vercel.app/) | ![](https://img.shields.io/badge/-Reference-8250df) | Text | ~92k words | Very uneven depth (APIs ~7,700 words vs CAP ~650). No walkthroughs |
| 10 | [Fanout](https://fanout.sh/system/overview) | ![](https://img.shields.io/badge/-Skip_(paid)-cf222e) | Text course | 18 modules · 200 lessons | Deep, but only about 13% is free ($39/mo or $256 lifetime). A few free lessons are good |
| 11 | [madd86/awesome-system-design](https://github.com/madd86/awesome-system-design) | ![](https://img.shields.io/badge/-Skip-cf222e) | Link list | — | Stale, and half of it is a vendor/tool catalog |
| 12 | ["Top 5 GitHub repos…" (dev.to, 2023)](https://dev.to/kumarkalyan/top-5-github-repositories-to-achieve-system-design-mastery-27n4) | ![](https://img.shields.io/badge/-Skip-cf222e) | Listicle | — | Embeds of the repos above with out-of-date star counts |
| 13 | [insideout.sh](https://insideout.sh/) | ![](https://img.shields.io/badge/-Skip-cf222e) | Paid courses | — | AI, quant and security only. **No system design content** |
| ➕ | [**systemdesign.io**](https://systemdesign.io/) | ![](https://img.shields.io/badge/-Use_later_(Stage_3)-0969da) | HLD question bank | 55 questions · ~60 company tags | Free. Unusual prompts ("6M burgers in one hour", Wire Transfer API) with "details you should know" checklists. Its own solutions are still placeholders; "Solutions available" means **external links**. Some difficulty labels are off. Operator anonymous |
| ➕ | [mySystemDesign](https://mysystemdesign.vercel.app/) | ![](https://img.shields.io/badge/-Reference_(LLD_prompts)-8250df) | Link aggregator + checklists | 6 phases · 40 topics · 88 interview Qs | No lessons of its own. Anonymous, with visible errors (wrong video links, "Redis" listed as a company). Worth one visit for its [88-question list](https://mysystemdesign.vercel.app/questions) of Indian machine-coding prompts. **Don't use it as your roadmap** |

## How they overlap

```mermaid
flowchart TB
    subgraph Learn["Teach you (pick these)"]
        DTS["designed-to-scale"]
        LSD["learnsystem.design"]
        KPS["karanpratapsingh"]
    end
    subgraph Practice["Interview method"]
        PRI["system-design-primer"]
    end
    subgraph Ref["Look things up"]
        BBG["ByteByteGo 101"]
        RM["roadmap.sh"]
        FP["First Principles"]
    end
    subgraph Dir["Directories → deep dives"]
        RH["ResourceHive"]
        IR["InterviewReady"]
        AW["madd86 awesome ✗"]
    end
    DTS -. "same 3 capstones" .- LSD
    KPS -. "covers primer topics + more" .- PRI
```

- designed-to-scale and learnsystem.design end on the **same three designs** (URL shortener, news feed, chat). Watch them once in designed-to-scale, then *practice* them in learnsystem.design M10.
- karanpratapsingh covers everything the primer's topic sections cover, plus gRPC, WebSockets/SSE, OAuth/OIDC and geohashing. Use the primer only for its interview method and solutions.

## learnsystem.design module map

| Module | Topic | Stage |
|:-:|---|:-:|
| M01 | Scaling a Service (load balancing, caching, consistent hashing) | 2 |
| M02 | Databases & Replication (replication lag, quorums, partitioning) | 2 |
| M03 | Queues & Streams | 2 |
| M04 | Rate Limiting & Backpressure | 2 |
| M05–M09 | Consensus (Raft) · Observability · Storage engines (B-tree/LSM) · Distributed transactions (2PC, sagas, outbox) · Edge/Networking | 5 |
| M10 | Design walkthroughs (URL shortener, news feed, chat) | 3 |

## designed-to-scale module map (listed minutes)

| # | Module | Lessons | Minutes |
|:-:|---|:-:|:-:|
| 01 | Foundations | 3 | 31 |
| 02 | Scaling | 5 | 57 |
| 03 | Data & Storage | 11 | 140 |
| 04 | Communication | 4 | 44 |
| 05 | Reliability | 4 | 44 |
| 06 | Architecture | 4 | 55 |
| 07 | Security | 3 | 39 |
| 08 | Shipping | 2 | 25 |
| 09 | Whole Systems | 4 | 50 |
| | **Total** | **40** | **482** |

> [!NOTE]
> No independent reviews were found for learnsystem.design, designed-to-scale or System Design from First Principles. learnsystem.design says its lessons were *"drafted with AI tools and reviewed by us"*, with lab numbers coming from simulation. Cross-check anything surprising against karanpratapsingh or DDIA.
