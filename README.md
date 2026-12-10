# agent-fleet

How I run three small businesses with a fleet of AI agents.

I'm a solo founder in Bendigo, Australia. I run three live businesses:

- [Production AI](https://www.productionai.institute): written recovery reviews for stalled AI and technology programmes, and fractional CTO work.
- [Grantroo](https://grantroo.com.au): done-for-you grant applications for Australian small businesses.
- [Matchosaurus](https://matchosaurus.com): matching kid-and-adult apparel on Shopify.

One person can't run three businesses by hand. A pile of agents with no structure doesn't run them either. This repo is the operating model I settled on: who owns what, how work moves, what needs my sign-off, and what I cut.

## The model

**One CEO agent per venture, plus at most one worker.**

Each CEO owns its venture's outcome: getting to the first paying customer and then to profit. It decides priorities inside its venture and reports to me. A worker does one kind of production work for that CEO, such as drafting, building or posting. If a venture doesn't need a worker, it doesn't get one.

**Work moves through tasks.** Every piece of work is a task with one owner, a clear done condition and a status. Agents don't hand work around informally. They create, pick up and close tasks.

**Routines are scheduled work, and they have to earn their place.** A routine is a recurring job such as an inbox check or a weekly report. My rule is to run a thing once by hand first, and make it a routine only after it has made money. Most routines I started early got paused.

**Approval gates sit in front of anything outbound or paid.** Agents draft. I approve. That covers:

- emails, posts and messages to anyone outside
- spending money, ads and subscriptions
- publishing to a live site
- anything irreversible, like deleting or sharing data

Everything else, agents do without asking.

## Operating rules

I adapted Elon Musk's five-step algorithm for ventures that are built from scratch and automated from day one:

1. **Question every requirement.** Tie each requirement to the first paying customer or to profit. If it doesn't connect, drop it.
2. **Delete by default.** No bot, routine, page or feature exists unless it earns its keep. If about 10% of the things you paused never come back, you aren't cutting enough.
3. **Simplify.** Use the fewest agents and hand-offs. One owner per outcome. No bots reviewing bots.
4. **Ship in days.** Get it to production and learn from real customers quickly, not over weeks.
5. **Automate last.** Do it by hand once. Automate it after it has made money.

## The fleet cut, 10 December 2026

Early on, each venture grew its own set of agents: engineering, compliance, marketing, growth, ops, a red team, a lab. At the peak that was around seven bots per venture, most of them idle or reviewing each other's work.

On 10 December 2026 I asked each CEO one question: *what is the single thing between us and the first paying customer?* Then each one sent a keep or pause list.

The result:

| Venture | Before | After |
|---|---|---|
| Production AI | Several one-off helpers | 1 CEO, no standing workers |
| Grantroo | CEO plus engineering, compliance, marketing, lab, red team | 1 CEO + 1 worker (revenue: outreach and closing) |
| Matchosaurus | CEO plus growth, ops, red team | 1 CEO + 1 worker (growth: organic posts) |

Paused, not deleted. If a paused agent is needed again, it comes back. So far none has.

What the answers had in common: none of the blockers was "we need more agents". They were all about getting in front of real buyers. That's the point of the cut.

## Diagram

```mermaid
flowchart TD
    O[Owner: Troy] -->|approves outbound and paid actions| C1
    O -->|approves outbound and paid actions| C2
    O -->|approves outbound and paid actions| C3

    C1[CEO: Production AI]
    C2[CEO: Grantroo]
    C3[CEO: Matchosaurus]

    C2 --> W2[Worker: Revenue]
    C3 --> W3[Worker: Growth]

    T[(Task board<br/>one owner per task)]
    C1 <--> T
    C2 <--> T
    C3 <--> T
    W2 <--> T
    W3 <--> T

    R[Routines<br/>scheduled, must earn their place] -.-> T
```

## What's in this repo

```
examples/
  roles/        role briefs for a CEO agent and a worker agent
  routines/     an example routine definition
  approvals/    the approval-gate rules agents follow
```

These are simplified templates based on what I use. They're generic on purpose: no credentials, no customer data, no internal plans.

## Why publish this

Most writing about multi-agent setups is about the technology. The harder part is deciding how few agents you actually need and what only a human should approve. This is my answer so far. It will change.

## Licence

[MIT](LICENSE)
