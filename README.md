<div align="center">

# Pakka

### Protect the goal first, then grow.

A goal-first investing concept for first-time earners

[![Live Prototype](https://img.shields.io/badge/Live_Prototype-Open-00B386?style=for-the-badge)](https://pakka-goal-growth-planner.lovable.app/)

Team Aivelle | PMx 2027, Round 1 | Groww problem statement

**[Read the full case deck](docs/pakka-deck.pdf)**

</div>

---

## The problem

Young earners save for goals with a date, but investing apps usually start with a product. A bike that costs ₹1,20,000 today may cost ₹1,32,300 in two years, and most plans do not notice.

**Beachhead user:** salaried 21–25 year olds in Tier-2 and Tier-3 cities buying a first big item in 12–24 months.

## The solution

One loop, built around the goal date:

```mermaid
flowchart LR
    A[Set the goal] --> B[Fund it]
    B --> C[Protect it]
    C --> D[Finish on time]
    C -- gap found --> E[User approves a change]
    E --> B
```

When there is a gap, Pakka offers these in order:

1. Save a little more
2. Move the date
3. Change the item

It never adds equity to catch up.

## Sample case

Aarav, 23, Indore. ₹40,000 saved, currently adding ₹3,000 a month.

| Plan over 24 months (target ₹1,32,300) | Value at the end |
|---|---|
| ₹3,000 a month in savings (3%) | about ₹1,16,500 |
| ₹3,000 a month in debt (7%) | about ₹1,22,700 |
| **₹3,400 a month in debt (7%)** | **about ₹1,32,900** |

## How it responds to change (design)

| Scenario | Response |
|---|---|
| Equity falls 15% at month 18 | Hold: goal money is not in equity |
| Equity rises 25% by month 12 | Hold: the plan does not change |
| Price rises 10% in year 1 | Raise monthly amount to ₹3,860 |
| Repo rate cut by 0.5 points | Hold: the gap is too small to act on |
| Job lost for two months | Pause, then save more or add time |
| 20% raise | Offer to finish sooner or add a goal |

## Allocation engine (design)

Equity is allowed only when there is surplus above a protected floor.

`Equity limit = min(cushion / 40%, matrix cap) x risk factor`

- **Cushion:** current value minus the floor needed to reach the goal
- **Matrix cap:** depends on months left and funded ratio; zero in the last 6 months
- **Risk factor:** 0, 0.5 or 1

The thresholds are design assumptions and are not yet back-tested.

## Role of AI (proposed)

| AI | Fixed rules | User |
|---|---|---|
| Understands the goal and explains trade-offs | Calculate targets, mix and gaps | Approves or declines every change |

## Prototype

| Set the goal | See the plan | Track progress |
|:---:|:---:|:---:|
| ![Goal screen](screenshots/goal.png) | ![Plan screen](screenshots/plan.png) | ![Progress screen](screenshots/progress.png) |

It includes a simulator (market fall, price rise, rate cut, job loss), approval step, activity log with undo, and an English and Hindi toggle.

## MVP and success metrics

- **Must have:** goal setup, price-aware target, debt-only engine, gap alert and approval
- **North Star:** share of goals funded on time (proposed target: 70%)
- **Guardrails:** zero unapproved money moves, zero equity above the cap

## Product documentation

| Document | What it answers |
|---|---|
| [Problem and users](docs/01-problem-and-users.md) | Who is it for and why now? |
| [PRD](docs/02-prd.md) | What goes into the MVP? |
| [Allocation and AI](docs/03-allocation-and-ai.md) | How are decisions made? |
| [Metrics and validation](docs/04-metrics-and-validation.md) | How will we know it works? |
| [GTM and risks](docs/05-gtm-and-risks.md) | How does it grow, and what can go wrong? |
| [Case deck](docs/pakka-deck.pdf) | The full submission |

## Team Aivelle

- Ayusee Rabha
- Himashree Baro
- Kaberi Pegu
