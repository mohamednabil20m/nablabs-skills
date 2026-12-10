# Example run: `musk-five-step-algorithm`

> **Hypothetical scenario.** The company, numbers and people below are invented to show how the skill behaves. The structure of the answer is what the skill produces.

## The prompt

> I run ops at a 40-person B2B software company. Every Monday our sales ops analyst spends about 6 hours building the weekly sales report: she exports from the CRM, cleans the data in Excel, builds 14 charts into a 22-slide deck and emails it to 12 people. Then 8 of us review it in a 60-minute Monday meeting. I want to automate the whole thing with an AI agent. Can you design that?

## What Claude answered with the skill

*You asked to automate, which is step 5. I'm running steps 1 and 2 first, because automating this as it stands would lock in 6 hours of work that may not need to exist.*

### The thing & real outcome
**The thing:** export → clean → 14 charts → 22-slide deck → email to 12 → 60-min review with 8 people, weekly.
**Real outcome:** sales leadership spots pipeline risk early enough to act on it *this week*. Measured as: deals at risk flagged and given an owner within 48 hours.

### Step 1: Requirements questioned

| Requirement | Owner | Stated reason | Evidence it's needed | If removed, what breaks? | Class |
|---|---|---|---|---|---|
| Weekly cadence | Head of Sales (assumed) | "That's how we track" | None given | Unknown; could the pipeline review be live instead? | Assumed |
| 22-slide deck format | Nobody named | Inherited from the previous ops lead | None | Nothing obvious; nobody asked for slides | Assumed |
| 14 charts | Nobody named | "Different people want different views" | Not checked which charts are discussed | Probably nothing for most of them | Assumed |
| Excel cleaning step | Analyst | CRM data is messy | Real: duplicate deals, missing close dates | Report would be wrong | Validated (but the fix belongs in the CRM, see Step 3) |
| Emailed to 12 people | Nobody named | "Visibility" | No open/read data | Unknown | Assumed |
| 60-min Monday meeting, 8 people | Head of Sales | Alignment | Not checked whether it changes any deal's status | Unknown | Assumed |
| Data accuracy for board reporting | CFO | Quarterly board pack uses these numbers | Real obligation | Board numbers become unreliable | Hard |

**Pattern:** 5 of 7 requirements are Assumed: no evidence behind them, and 3 have no owner at all. The only hard requirement (board accuracy) is quarterly, not weekly.

### Step 2: Deleted

**Delete now**
- The 22-slide deck. Replace it with one page.
- The email to 12 people. Whoever needs it can open a link.

**Test-delete** (4 weeks)
- 10 of the 14 charts. *Test:* at the next 2 meetings, note which charts anyone actually refers to. *Add-back signal:* someone makes a decision from a chart that was cut.
- 4 of the 8 meeting attendees. *Test:* send them the one-pager instead. *Add-back signal:* they miss something that cost a deal.
- The meeting length: cut from 60 to 25 minutes, risks only. *Add-back signal:* risks are left without an owner at the end of the meeting.

**Add-back expectation:** 1–2 charts will probably come back. If none do, cut further.

### Step 3: Simplified (survivors only)
- One page: top 10 deals at risk, pipeline vs. target, and 4 charts at most.
- Fix the dirty data **at the source**: make close date and deal stage mandatory fields in the CRM, and run a duplicate check weekly. This removes most of the Excel cleaning instead of automating it.
- The meeting agenda becomes one rule: every at-risk deal leaves the room with an owner and a next step.

### Step 4: Cycle time
**Current loop:** problems in deals surface Monday, based on data that is up to 7 days old. **Target:** within 24 hours.
**How:** a live CRM dashboard view of the one-pager that's always current. The Monday meeting becomes a review of what changed, not a reveal.

### Step 5: Automate (or not yet)
**Automate after 4 stable weeks:** the one-page refresh from the CRM, plus an alert when a top-20 deal's close date slips.
**Keep manual for now:** the analyst's 3-line commentary on *why* deals are at risk. That's the only part leadership reads closely, and it isn't stable enough to template yet.
**Don't build:** the AI agent that generates the 22-slide deck. The deck shouldn't exist.

### Next 3 actions
1. This week: the analyst builds the one-pager by hand alongside the deck. Note which deck slides anyone opens.
2. Within 2 weeks: the Head of Sales names an owner for every remaining requirement, or it's deleted.
3. Within 4 weeks: CRM mandatory fields go live, then decide on automating the refresh.

**Kill switch:** if 2 or more at-risk deals slip without being flagged during the 4-week test, add back the views that would have caught them.

**Estimated effect (hypothetical numbers):** about 14 person-hours a week now (6 analyst + 8×1 meeting) → about 3 (1 analyst + 4×0.5 meeting), *before* any automation.

### Done check
- [x] Every part listed, owned (or marked "none") and classified
- [x] Every Assumed item deleted or test-deleted with a signal
- [x] Simplifications only on survivors
- [x] Cycle time: current (up to 7 days) and target (24 hours) as numbers
- [x] Automation limited to stable, repeated survivors
- [x] Kill switch defined

**Not done yet:** owners for the weekly cadence, the 14 charts and the email list are unconfirmed. The Head of Sales has to name them, or those items get deleted.

---

## What the skill changed

A plain answer would design the AI agent you asked for: CRM export, cleaning, chart generation, deck assembly, email. That automates 6 hours of work that mostly shouldn't exist. The skill wouldn't automate until every requirement had a named owner, deleted most of the process, and moved the cleaning fix into the CRM. What's left to automate is a one-page refresh.
