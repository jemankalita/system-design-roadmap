# 💬 What Reddit and HN actually say (2024–26)

[← Back to README](../README.md)

> [!NOTE]
> **Method:** keyword counts across 34 global Reddit threads (mostly 2025–26, via the Arctic Shift archive), about 25 India-focused threads (r/developersIndia, r/LeetcodeDesi, r/leetcode), and Hacker News (via Algolia). Counts are **mentions, not endorsements**, and include promotional posts.

## Most mentioned

```mermaid
xychart-beta horizontal
    title "Mentions across 34 global Reddit threads (2025–26)"
    x-axis ["Hello Interview", "DDIA", "Mock interviews", "Alex Xu books"]
    y-axis "Comment mentions" 0 --> 80
    bar [73, 58, 29, 29]
```

ByteByteGo, Grokking, the System Design Primer and Jordan Has No Life trail well behind.

**The default 2025–26 stack:** Hello Interview for interview format → DDIA (replication, partitioning and transactions chapters) for depth → timed mock interviews. In 2022, HN's default answer was the Primer plus Alex Xu.

## ⚠️ The astroturfing problem

The most-recommended resource is also the most suspected of paid promotion. A 185-point "Senior offer at Meta" guide praising Hello Interview drew *"AI generated ad"* (92 upvotes) and *"Year+ old account purchased for advertising Hello Interview"* (31). Commenters also flagged accounts plugging AI practice tools (Leetsys, systemsloth, rubduck and others) as affiliated.

**What this means for you:** Hello Interview's **free** content passes independent spot-checks, so use it. Don't buy premium on Reddit hype alone. Treat any single-product "complete guide" post as an ad until shown otherwise.

## Called overrated (and what that really means)

| Resource | Criticism | Context |
|---|---|---|
| Alex Xu books | *"full of slop"* (19), *"really high level"* | For **senior** loops. Still called *"very much top-down and accessible for beginners"* (46) |
| DDIA | *"If you are in a rush, skip it - it will overwhelm you"* (from a 236-point comment by a Google/ex-Meta EM) | Great for depth, wrong for cramming. Read it on demand, not cover to cover |
| Memorized templates | Interviewers see candidates *"regurgitate a system design template, but then completely fall apart"* | Practice reasoning, not recall |
| Back-of-envelope maths | Interviewers *"don't need to see"* long calculations | A 1-hour skim of napkin-math is enough |
| LLM-written sites and "atlases" | *"Generated spam is worthless"* (HN) | Check for a named author |
| Monis Yousuf (YouTube) | Praised, then called *"super shallow… reeks of sponsored comment"* (35) | Disputed |

## 💎 Hidden gems (free unless noted, links checked)

| Resource | Why people like it | Stage |
|---|---|:-:|
| [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) | Top comment (53) in a beginner thread | 2–5 |
| [shubhag/systemdesign](https://github.com/shubhag/systemdesign) | Praised in two separate 2026 threads | 2–3 |
| [freeCodeCamp: System Design for Beginners](https://www.youtube.com/watch?v=m8Icp_Cid5o) | *"Start here"* (19) | 1 |
| [System Design Interview channel (Mikhail Smarshchok)](https://www.youtube.com/@SystemDesignInterview) | *"develops thinking from ground up and not just spoonfeeding"* | 2–3 |
| [The Architecture of Open Source Applications](https://aosabook.org/en/) | Real systems explained by their builders (20) | 5 |
| [A Philosophy of Software Design](https://web.stanford.edu/~ouster/cgi-bin/book.php) (💲 book) | Design thinking that applies to LLD (16) | 4–5 |
| [Google SRE books](https://sre.google/books/) | Free; the operations and reliability side | 5 |
| [ashishps1/awesome-low-level-design](https://github.com/ashishps1/awesome-low-level-design) | Most-cited free LLD repo in Indian threads | 4 |
| *Designing Machine Learning Systems* (Chip Huyen, 💲) | For AI-lab interviews specifically | 5 |

## Methods people report actually worked

1. **Closed-book first:** *"read the problem, close the book, try it on paper for 20 mins, then see what he did. you remember the stuff you got wrong"* (20).
2. **Out loud and timed:** explain a classic *"out loud in 35 mins without notes"*. It is *"a communication test way more than a knowledge test."*
3. **LLD bar:** *"parking lot or splitwise-lite… in under 90 mins without googling."*
4. **DDIA on demand:** read 10-page chunks, or *"backwards"* starting from event-based architecture (93). A cover-to-cover read in one go is easy to forget.
5. **Free mocks:** peers, volunteer slots on the Rands Leadership Slack, or an LLM prompted to act as the interviewer.

## New grads and freshers

- **Globally:** light design rounds appear in some new-grad and intern loops (*"pretty normal now"*, but *"less ambiguous"*). A safe answer is *"a URL shortener or a rate limiter… explaining one or two trade-offs clearly."*
- **India:** commenters split time about **70% DSA / 30% design**, with **LLD before HLD**. Full HLD rounds for freshers are uncommon but real: **HashedIn by Deloitte's 8.1 LPA campus drive (Feb 2026)** asked FR/NFR, API gateway, load balancer, DB schema, 5–6 SQL queries and scaling, and 2 of 12 advanced.
- **Safety net:** prepare one full **requirements → API → DB schema (with SQL) → scaling** walkthrough.

➡️ See [LLD for Indian interviews](resources/lld-india.md) and [interview expectations](interview-expectations.md).
