# Example run: `mckinsey-problem-solving`

> **Hypothetical scenario.** The store, numbers and people below are invented to show how the skill behaves. The structure of the answer is what the skill produces.

## The prompt

> We run an online skincare store in the Gulf, about $2M revenue a year. Our repeat purchase rate dropped from 38% to 27% over the last two quarters. Marketing says it's because we cut the loyalty discount from 15% to 10% in the spring. The founder wants to bring the 15% back. We have to lock next year's marketing budget in 5 weeks. Should we restore the discount?

## What Claude answered with the skill

### 0. Problem type & stage
**Analytical + convergent:** the data can answer this, and it comes down to one decision. **Stage:** it's being treated as settled ("it's the discount") when it hasn't been diagnosed yet. That's the main risk.

### 1. Definition

**SMART question:**
> Should we restore the 15% loyalty discount in next year's budget, decided within 5 weeks, given that it must bring repeat rate back above 33% without lowering contribution margin per repeat customer?

| Field | Content |
|---|---|
| Problem question | As above |
| Context & constraints | Repeat rate down from 38% to 27% over 2 quarters. Discount cut from 15% to 10% in spring. Budget lock in 5 weeks. |
| Criteria for success | Worked if repeat rate recovers above 33% *and* margin per repeat customer holds. Failed if repeat rate recovers but only by giving away margin. |
| Stakeholders | Decides: founder. Owns the hypothesis: marketing. Must agree: finance (margin). Executes: CRM/retention team. |
| Scope & sources | In scope: repeat behaviour of customers in the last 4 quarters. Sources: order data, cohort data, customer service logs, delivery data. Out of scope: pricing of the full range. |

**Biases spotted**
- **Anchoring/confirmation:** the discount cut is the first explanation offered, and the timing fits. But "something changed in spring" isn't proof that *this* change caused the drop.
- **Challenger view:** if the discount were the cause, customers who never used the loyalty discount should have held their repeat rate. If their rate dropped too, the cause is somewhere else.

### 2. Issue tree

```
Why did repeat purchase rate fall from 38% to 27%?
├─ Did the customer mix change? (who we acquire)
│   ├─ Shift to discount-driven acquisition channels?
│   └─ More first-time buyers from one-off promotions?
├─ Did the experience get worse? (why they don't come back)
│   ├─ Stock-outs on hero products?
│   ├─ Slower delivery or more delivery issues?
│   └─ Product/formula complaints?
├─ Did the reasons to return weaken? (what pulls them back)
│   ├─ Loyalty discount cut 15% → 10%?
│   └─ Replenishment emails/reminders changed or stopped?
└─ Did competitors pull them away?
    └─ New competitor or competitor promotion in the same period?
```

**MECE check:** level 1 covers *who* buys, *what they experience*, *what pulls them back* and *who else pulls them away*. I can't find a cause that fits none of these. "Delivery" and "stock-outs" could overlap if late delivery is caused by stock-outs, so check them together. **This framing is your call to confirm.**

### 3. Priorities

| | Lower feasibility | Higher feasibility |
|---|---|---|
| **Higher impact** | Competitor analysis | **Customer mix shift · Stock-outs/delivery · Discount effect** |
| **Lower impact** | Product formula complaints | Replenishment emails |

All three "do first" branches can be tested with data you already have, within 2 weeks.

### 4. Work plan

| Issue | Hypothesis | End product | Analyses | Sources | Owner & date |
|---|---|---|---|---|---|
| Did the customer mix change? | The drop is concentrated in customers acquired via spring promotions | Repeat rate by acquisition channel, by quarter | Cohort split by first-order channel | Order data + UTM data | [OWNER NEEDED], week 2 |
| Did the experience get worse? | Stock-outs on top 5 products in Q2–Q3 drove lapsed customers away | Lapse rate of customers who hit a stock-out vs. those who didn't | Join stock-out log to customer orders | Inventory + order data | [OWNER NEEDED], week 2 |
| Is the discount the cause? | Customers who used the loyalty discount lapsed more than those who never used it | Repeat rate: discount users vs. non-users, before/after spring | Two-group comparison | Order data | Marketing, week 2 |

### 5. Hypotheses to test

Size that matters, set before looking: a cause only counts if it explains at least 5 of the 11 points of drop.

| Hypothesis | Evidence that would disprove it | Status |
|---|---|---|
| The discount cut caused the drop | Non-discount users' repeat rate fell just as much | Open (no data yet) |
| A shift in customer mix caused the drop | Repeat rate fell equally across all acquisition channels | Open (no data yet) |
| Stock-outs/delivery caused the drop | Customers who never hit a stock-out or late delivery lapsed at the same rate | Open (no data yet) |

The timing of the discount cut is not evidence on its own, so the discount hypothesis stays Open like the others.

### 6. Synthesis
**Not yet:** the analyses above haven't been run, so any conclusion now would be a guess. Run them first.

### 7. Recommendation
**Don't restore 15% across the board yet.** Run two things in parallel so both finish before the deadline:
- **Weeks 1–2:** the three analyses above, with owners named by the founder.
- **Weeks 1–3:** restore 15% for a random half of lapsed customers only, owned by the CRM team. The other half stays at 10% as the control group.
- **Week 4:** read both. Go/no-go on the discount in week 5, before budget lock.

**Kill switch:** if the test group's repeat rate isn't at least 4 points above the control group's after 3 weeks, keep 10% and put the budget into the cause the analyses point to.

### Open questions for you
1. Who owns the two analyses marked [OWNER NEEDED]?
2. What contribution margin per repeat customer can finance accept at 15%?
3. Do you have stock-out logs by date, or only current stock levels?

### Done check
- [ ] SMART question confirmed by you
- [x] Tree MECE-checked (result stated: possible delivery/stock-out overlap, checked together)
- [x] Every priority hypothesis has a status (all Open)
- [x] Synthesis uses only Supported evidence ("not yet")
- [x] Recommendation has owner, date, gate and kill switch

**Not done yet:** your confirmation of the SMART question, two analysis owners, and the data to move the hypotheses from Open to Supported or Killed.

---

## What the skill changed

A plain answer would weigh the pros and cons of restoring the discount, taking the team's explanation as given. The skill treated that explanation as one hypothesis among four branches. It named the bias, defined the single result that would disprove each hypothesis, and turned a budget bet into a 3-week test with a go/no-go before the deadline.
