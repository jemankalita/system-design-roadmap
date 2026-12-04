# 🎓 University courses (all free)

[← Back to README](../../README.md)

| Course | Format | Full time | Recommended subset | Stage | Verdict |
|---|---|:-:|:-:|:-:|:-:|
| [Kleppmann – Cambridge Distributed Systems](#1-martin-kleppmann--cambridge-distributed-systems) | 8 lectures (~7 h) + 87-page notes | 10–12 h | All of it | 5 (or late 2) | ![](https://img.shields.io/badge/-Use_later-0969da) |
| [MIT 6.5840 Distributed Systems](#2-mit-65840-formerly-6824-distributed-systems) | Lectures + papers + Go labs | ~200 h | 25–40 h | 5 | ![](https://img.shields.io/badge/-Deep_dive-6e7781) |
| [CMU 15-445/645 Database Systems](#3-cmu-15-445645-database-systems) | Lectures + C++ projects | 100–150 h | 15–20 h | 5 | ![](https://img.shields.io/badge/-Deep_dive-6e7781) |

---

## 1. Martin Kleppmann – Cambridge Distributed Systems

| | |
|---|---|
| **Video** | [YouTube playlist: Distributed Systems lecture series](https://www.youtube.com/playlist?list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB) |
| **Notes** | [Lecture notes PDF (87 pages)](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf) |
| **Course page** | [cl.cam.ac.uk](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/) |
| **Length** | 8 lectures, about 7 h of video (recorded 2020; the theory is not dated) |
| **Est. time** | **10–12 h** with notes |

**Topics:** RPC · system models and faults · two generals / Byzantine generals · physical and logical time (Lamport and vector clocks) · broadcast · replication and quorums · state-machine replication · consensus / Raft · two-phase commit · linearizability · eventual consistency and CAP · CRDTs · Google Spanner and TrueTime.

**Why it matters:** this is the cheapest way to go from "boxes and arrows" to actually reasoning about distributed systems. It is the free companion to DDIA, by the same author.

---

## 2. MIT 6.5840 (formerly 6.824) Distributed Systems

| | |
|---|---|
| **Course site** | [pdos.csail.mit.edu/6.5840](https://pdos.csail.mit.edu/6.5840/) · [Schedule with notes, papers and FAQs](https://pdos.csail.mit.edu/6.5840/schedule.html) |
| **Video** | [MIT 6.824 Spring 2020 lectures (Robert Morris)](https://www.youtube.com/playlist?list=PLrw6a1wE39_tb2fErI4-WkMbsvGQk9_UB) |
| **Language** | Go |
| **Full self-study** | **~200 h** (csdiy.wiki estimate) |

**Labs (the real value):**

| Lab | Builds | Est. time (self-study) |
|---|---|:-:|
| [Lab 1 – MapReduce](https://pdos.csail.mit.edu/6.5840/labs/lab-mr.html) | A distributed MapReduce coordinator and workers | 10–15 h |
| Lab 2 – Key/Value server | A linearizable KV server with at-most-once RPCs | 6–10 h |
| Lab 3 – Raft (3A–3D) | Leader election, log replication, persistence, snapshots | 40–60 h |
| Lab 4 – KV Raft | A fault-tolerant KV store on top of your Raft | 20–30 h |
| Lab 5 – Sharded KV | Sharding with config changes | 30–40 h |

**Lectures that map to classic papers (Spring 2026 schedule):**

| Lecture | Topic | Paper |
|---|---|---|
| LEC 1 | Introduction | MapReduce |
| LEC 3 | GFS | [GFS](papers.md#2-the-google-file-system-gfs) |
| LEC 6–7 | Fault tolerance: Raft | [Raft](papers.md#5-raft) |
| LEC 8 | Consistency & linearizability | — |
| LEC 9 | ZooKeeper | ZooKeeper |
| LEC 11 | Distributed transactions | — |
| LEC 12 | Spanner | [Spanner](papers.md#6-spanner) |
| LEC 16 | Cache consistency: Memcached at Facebook | Memcache at FB |
| LEC 17 | AWS Lambda (guest: Marc Brooker) | — |

**Recommended subset (25–40 h):** LEC 1, 3, 6–7, 8, 12, 16 (about 10 h of video), the matching papers and FAQs, and **Lab 1 + Lab 2**. Go further into Raft only if you are on a systems track.

> [!CAUTION]
> Public lab solutions exist on GitHub. If you are enrolled anywhere that uses these labs, don't copy them. For self-study, you also lose most of the value by peeking.

---

## 3. CMU 15-445/645 Database Systems

| | |
|---|---|
| **Course site** | [15445.courses.cs.cmu.edu/fall2026](https://15445.courses.cs.cmu.edu/fall2026/) (Fall 2026, taught by Jignesh Patel) |
| **Video** | [CMU Database Group on YouTube](https://www.youtube.com/@CMUDatabaseGroup) (past semesters' full lecture series) |
| **Projects** | BusTub, in C++ (buffer pool, B+tree index, query execution, concurrency control) |
| **Full time** | ~35 h of lectures + 60–100 h of projects |

**Topics:** data models · storage (heap files, log-structured) · indexes (B+trees, hash tables, vector indexes) · transactions and concurrency control · recovery · query processing · distributed architectures.

**Recommended subset (15–20 h):** the lectures on **storage, B+tree indexes, concurrency control and recovery**. These are exactly the "why is the database slow / how do indexes work" parts that system design interviews probe.

> Fall 2026 policy note: projects P1–P2 prohibit coding agents; P3–P4 permit them with a written reflection.
