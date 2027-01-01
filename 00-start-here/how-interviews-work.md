# How system design interviews work

## Four different things share one name

| Type | Example | Usual time | Code? |
|---|---|---|---|
| **Concept and scenario** | "Your database is slow. What do you do?" | 5-10 min each | No |
| **HLD** (high-level design) | "Design YouTube" | 45-60 min | No. Boxes, arrows and talking |
| **LLD** (low-level design) | "Design a parking lot" | 35-60 min | Classes, and often pseudocode |
| **Machine coding** | "Build Splitwise" | About 90 min + review | Yes, usually expected to run |

Nobody builds YouTube in 45 minutes. In HLD you draw and explain. Working code belongs to the machine coding round, which gets more time and a much smaller problem.

If it isn't clear, ask: **"Would you like running code, or are classes and pseudocode enough?"**

## HLD: the 5 steps

| Step | Time | What you write on the board |
|---|---|---|
| 1. Requirements | 5 min | Top 3 features, then scale and speed needs |
| 2. Entities | 2 min | The main nouns: User, Video |
| 3. API | 5 min | `POST /videos`, `GET /videos/{id}` |
| 4. High-level design | 10-15 min | Boxes and arrows that make each feature work |
| 5. Deep dives | 10+ min | The hard parts: what breaks, and how you fix it |

When the mind goes blank, go to step 1 and ask: **"Who uses this, and what are the top 3 things they do?"**

## LLD: the 5 steps

| Step | Time | What you write |
|---|---|---|
| 1. Requirements | 5 min | Rules, and what is out of scope |
| 2. Entities | 3 min | ParkingLot, Spot, Ticket |
| 3. Class design | 10-15 min | Data and methods of each class |
| 4. Implementation | 10 min | The key methods, then trace one example |
| 5. Extensions | 5 min | "What if we add electric cars?" |

## Machine coding

One published PhonePe SDE-2 report: 90 minutes to build the backend of a product search system, then a 15-minute review. Clean, easy-to-extend code and test cases counted for more than clever algorithms.

Get the basic version working first. Add extras after.

## What a real one looks like

interviewing.io has a transcript of a "Design YouTube" mock. The interviewer was a senior engineer who had worked at Google. The candidate had about 10 years of experience.

1. Short introductions, then the question: upload, watch and search videos.
2. The candidate asked about scale, video size and speed.
3. They drew boxes: servers, databases, video storage, a queue.
4. The interviewer kept interrupting: "How does upload work?", "What about a very popular video?"
5. No code was written.

**Result: not passed.** Why:
- Spent too long on side topics such as capacity planning and rate limiting
- Left the API, data model and database choice unfinished
- Did not bring up CDN, which is central to video

**Lesson:** knowing a lot is not enough. Cover every main part first, then go deep.

## What the interviewer checks

1. Did you work out the right problem?
2. Does the design actually work?
3. Do you know why you picked each part, and what it costs you?
4. Can they follow you, and do you take hints?

Interruptions are normal. They are usually hints, not attacks.

## Which companies ask what

General pattern only. It varies by team, so always ask the recruiter for the exact rounds.

| Company | Often expect |
|---|---|
| Big tech | HLD, sometimes LLD. More weight as the level goes up |
| Indian product companies (Flipkart, PhonePe, Swiggy, Meesho) | Machine coding or LLD, plus HLD for SDE-2 and above |
| MNCs and service companies | Concepts, scenarios, and questions about your past work |
| Startups | Practical problems and your own work |

**Recent change:** AI questions such as "design a chatbot" or "question answering over documents" are being reported in normal software rounds, not only ML ones. The basics still come first.

## Remember
1. HLD is a **conversation with a drawing**, not coding.
2. Blank? **Users, top 3 features, go.**
3. **Cover everything first, then go deep.**

## Sources
- [Design YouTube mock, interviewing.io](https://interviewing.io/mocks/google-system-design-design-youtube)
- [HLD steps, Hello Interview](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [LLD steps, Hello Interview](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/delivery)
- [PhonePe SDE-2 experience](https://roundz.substack.com/p/interview-experience-130-phonepe-sde2)
- [What changed in 2026, Exponent](https://www.tryexponent.com/blog/system-design-interview-guide?src=footer)
