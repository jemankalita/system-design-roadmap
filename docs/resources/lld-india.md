# 🇮🇳 LLD and machine coding for Indian interviews

[← Back to README](../../README.md)

> [!IMPORTANT]
> For freshers and SDE-1 candidates in India, **machine coding is the design round you are most likely to face.** A campus-drive interviewer on r/developersIndia ranked priorities as *"Core concepts and DSA > LLD at level of machine coding rounds > LLD in depth > HLD"*. All evidence here is anecdotal (Reddit, LeetCode Discuss, 2025–26).

## What the rounds look like (2025–26 reports)

| Company type | Format | Graded on | Typical prompts |
|---|---|---|---|
| **Flipkart / Cleartrip** | ~120 min (90 coding + 30 discussion), **Java**, in-memory only, often a screening round | Demoable working code, entity modeling, modularity, extensibility, edge cases | Billing and discounts, gym slot booking, wallet with history, BNPL, library with FIFO waitlist, job scheduler |
| **PhonePe / Razorpay** | 90 min–2 h, *"full working code end to end"* | Design plus optimized implementation. *"Requirements are insane at times"* | Fitness-class booking with tiers, waitlists and a cancellation cutoff |
| **CRED / mid-scale** | Pre-written interfaces and tests; all tests must pass | *"Business logic and correctness are more important than design"* | Domain features on a given skeleton |
| **Amazon / Microsoft / Uber** | 45–60 min face-to-face LLD, partial code | Separation of responsibilities, extensibility | Parking lot, snake and ladder, tic-tac-toe, ride sharing, LRU cache |

**Two 2026 trends:**
1. Prompts have shifted from parking lots toward **booking and ledger systems**: wallets, waitlists, discounts, BNPL.
2. **AI-tool policy varies by company**: *"In some u can, in others u can't. Ask HR beforehand."*

> [!WARNING]
> **Runnable code, not pseudocode.** Hello Interview's LLD guide says India expects "structured pseudocode", but Flipkart, PhonePe and Razorpay reports consistently say they **run your code**. Practice with a `main`/driver, in-memory storage, and no external libraries.

## Language: use Java (or your strongest OOP language)

Indian threads consistently advise Java for LLD even if you do DSA in C++: *"I still solve all my DSA in C++ too, but for LLD prep, I moved to Java."* Flipkart's round is reported as Java-only.

## The 7-pattern core

SOLID, plus: **Strategy · State · Factory · Observer · Builder · Decorator · Singleton** (and know when *not* to use Singleton).

Reference: [refactoring.guru/design-patterns](https://refactoring.guru/design-patterns) (free, illustrated).

## Resources the Indian community converges on

| Resource | Cost | Use for | Notes |
|---|:-:|---|---|
| [Hello Interview – LLD in a Hurry](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/introduction) | 🆓 | Framework, patterns, 9 problem walkthroughs | Best free structured guide |
| [ashishps1/awesome-low-level-design](https://github.com/ashishps1/awesome-low-level-design) | 🆓 | Patterns plus many solved problems in several languages | Frequently recommended "hidden gem" |
| [amanboss9/low-level-design](https://github.com/amanboss9/low-level-design) | 🆓 | Machine-coding problem bank | Curated from Indian product-company rounds |
| *Head First Design Patterns* (2nd ed., O'Reilly) | 💲 | Learning patterns intuitively | The book most often named in Indian threads |
| [Aryan Mittal (YouTube)](https://www.youtube.com/@ARYANMITTAL) | 🆓 | Gentle LLD start | Commenters say *"first watch Aryan Mittal LLD and then Shreyansh's"* |
| [Concept && Coding – Shrayansh Jain](https://www.youtube.com/@ConceptandCoding) | 🆓 / ~₹240/mo membership (unverified) | Full LLD playlist plus members-only content | **Split opinion**: "top notch" vs "too much ratta" (rote) |
| [CodeZym Flipkart list](https://codezym.com/lld/flipkart) | Freemium | Company-specific prompts | ⚠️ Vendor-run; its Reddit posts are promotional |
| [mySystemDesign question list](https://mysystemdesign.vercel.app/questions) | 🆓 | Indian prompts: FlipFit, IPL live auction, Swiggy agent heatmap, Razorpay-style gateway | Prompt source only (see [ranked list](../web-resources-ranked.md)) |

## Paid courses: what's worth it

Price tiers, with sentiment getting worse as price rises:

| Tier | Example | Price | Verdict |
|---|---|:-:|---|
| Cheap membership | Concept && Coding | ~₹200–300/mo (Reddit-reported) | Optional, if the free playlist clicks for you |
| Mid | [TUF+](https://takeuforward.org/pricing) LLD + OOPs pass | $45.5/yr (HLD not until 2027) | Optional |
| Mid | Educosys (Keerti Purswani) | LLD ₹4,999 · LLD+HLD ₹11,599 | Optional |
| High | [Arpit Bhayani – System Design Masterclass](https://arpitbhayani.me/masterclass) | **₹49,999** | ❌ For freshers. It targets SDE-2+; one 2026 review gave value for money 3/10, "buy if your company is paying" |
| — | Gaurav Sen paid courses/cohorts | ₹ high | ❌ Negative 2026 sentiment |

> [!CAUTION]
> Pirated copies of these courses are openly advertised on Telegram in Reddit threads, and many of those posts are scams. Avoid them.

## Drill plan (about 20–25 h, 90-minute timer each)

| # | Problem | Patterns | Why |
|:-:|---|---|---|
| 1 | Parking Lot | Strategy, Factory | Classic warm-up |
| 2 | LRU Cache | HashMap + doubly linked list | Asked at Amazon and Microsoft |
| 3 | Snake & Ladder | Clean modeling | Game-loop warm-up |
| 4 | **Splitwise** | Observer, balance simplification | *"Parking lot or splitwise-lite in under 90 mins without googling"* is the bar |
| 5 | **Wallet with transaction history** | Command/Strategy, ledgers | Fintech trend (Flipkart, PhonePe) |
| 6 | **Slot booking with waitlist + cancellation cutoff** | State, Observer | PhonePe, Flipkart gym booking |
| 7 | **Discount / billing engine** | Strategy, Decorator | Flipkart billing rounds |
| 8 | **BNPL or job scheduler** | State, priority queue | Flipkart 2025–26 prompts |
| 9 | Vending Machine | State | Classic State-pattern drill |
| 10 | Elevator | State, scheduling Strategy | Amazon and Uber favorite |

✅ **Bar to hit:** a working, demoable solution with a driver class in under 90 minutes, which absorbs a surprise new requirement without rewriting your classes.
