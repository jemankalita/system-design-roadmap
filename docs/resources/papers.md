# 📄 Classic papers

[← Back to README](../../README.md)

> [!TIP]
> Read papers **after** Stage 2, not before. Read each one in three passes: (1) abstract, intro and figures, 20 min; (2) the full design section, 1–2 h; (3) evaluation and related work, skimmed. Then explain it in 5 sentences. Pair each paper with its MIT 6.5840 lecture and FAQ ([schedule](https://pdos.csail.mit.edu/6.5840/schedule.html)).

## Reading order

```mermaid
flowchart LR
    MR["MapReduce<br/>2004 · 13 pp"] --> GFS["GFS<br/>2003 · 15 pp"]
    GFS --> BT["Bigtable<br/>2006 · 14 pp"]
    BT --> DY["Dynamo<br/>2007 · ~16 pp"]
    DY --> RA["Raft<br/>2014 · 18 pp"]
    RA --> SP["Spanner<br/>2012 · 14 pp"]
```

| # | Paper | Venue | Pages | Est. time | Interview concept it teaches | MIT 6.5840 |
|:-:|---|:-:|:-:|:-:|---|:-:|
| 1 | [MapReduce](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf) | OSDI 2004 | 13 | 2–3 h | Batch processing, fault tolerance by re-execution | LEC 1 + Lab 1 |
| 2 | [The Google File System](https://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf) | SOSP 2003 | 15 | 2–3 h | Single-master metadata, chunking, replication, relaxed consistency | LEC 3 |
| 3 | [Bigtable](https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf) | OSDI 2006 | 14 | 2–3 h | Wide-column stores, LSM-style storage (SSTables, memtables), tablets | — |
| 4 | [Dynamo](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) | SOSP 2007 | ~16 | 3–4 h | **Consistent hashing**, quorums (N/R/W), vector clocks, hinted handoff, gossip | — |
| 5 | [Raft](https://raft.github.io/raft.pdf) | USENIX ATC 2014 | 18 | 3–4 h | Leader election, log replication, **consensus** | LEC 6–7 + Lab 3 |
| 6 | [Spanner](https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf) | OSDI 2012 | 14 | 3–4 h | Globally distributed transactions, **TrueTime**, external consistency | LEC 12 |

**Total:** about **16–21 h** for all six with notes.

---

### 1. MapReduce

*Dean & Ghemawat, Google.* A programming model where you write `map` and `reduce`, and the framework handles partitioning, scheduling, and re-running failed tasks. **Why read it:** it is the simplest example of "design for failure at scale", and the foundation of Hadoop and Spark.

### 2. The Google File System (GFS)

*Ghemawat, Gobioff & Leung, Google.* One master holds the metadata, chunkservers store 64 MB chunks replicated 3×, and clients talk to chunkservers directly. **Why read it:** the classic trade-off of a *simple single master* against availability, and a deliberately relaxed consistency model.

### 3. Bigtable

*Chang et al., Google.* A sparse, distributed, sorted map built on GFS, with tablets, memtables and SSTables. **Why read it:** the ancestor of HBase and Cassandra's storage model, and the clearest introduction to LSM-tree-style writes.

### 4. Dynamo

*DeCandia et al., Amazon.* An always-writable key-value store: consistent hashing with virtual nodes, sloppy quorums, vector clocks, Merkle-tree anti-entropy, gossip membership. **Why read it:** **the single most interview-relevant paper.** Nearly every "design a key-value store" answer draws on it. (DynamoDB the product differs from this paper.)

### 5. Raft

*Ongaro & Ousterhout, Stanford.* A consensus algorithm designed to be understandable: leader election, log replication, safety. **Read with:** [raft.github.io](https://raft.github.io/) and the animated [The Secret Lives of Data: Raft](https://thesecretlivesofdata.com/raft/) (15 min, watch this first).

### 6. Spanner

*Corbett et al., Google.* Globally distributed, externally consistent transactions using GPS and atomic-clock-backed **TrueTime**. **Why read it:** it shows how far you can push strong consistency at global scale, and what it costs. Read it last; it builds on Paxos/Raft, 2PC and timestamps.

---

## Going further

- [Papers We Love](https://github.com/papers-we-love/papers-we-love): a community-curated paper archive by topic
- [MIT 6.5840 schedule](https://pdos.csail.mit.edu/6.5840/schedule.html): the best free curated reading list, with a lecture FAQ for each paper (ZooKeeper, Chain Replication, Memcache at Facebook, and more)
- [InterviewReady/system-design-resources](https://github.com/InterviewReady/system-design-resources): 144 links to engineering blogs and papers, by topic
