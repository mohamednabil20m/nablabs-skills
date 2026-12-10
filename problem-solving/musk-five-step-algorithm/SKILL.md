---
name: musk-five-step-algorithm
description: Apply Musk's 5-step algorithm (question requirements, delete, simplify, accelerate, automate — in that order) to any process, plan, product, or problem. Use whenever the user wants to fix, streamline, scale, speed up, cut cost, or automate something.
---

# Musk's Five-Step Algorithm

A sequencing discipline for any process, product, plan, team workflow, or personal system:

1. **Question every requirement**
2. **Delete any part or process you can**
3. **Simplify and optimize**
4. **Accelerate cycle time**
5. **Automate**

The steps are not the insight — the **order** is. Most people start at 3, 4 or 5 because optimizing and automating feel productive. That polishes things that should not exist. As Musk puts it, the most common error of a smart engineer is to optimize a thing that should not exist. Your job is to enforce the order, even (especially) when the user asks to jump ahead.

## When the user jumps ahead

If the request is "automate X", "build a system for X", "speed up X", or "optimize X": do not start there. Say in one line that you're running steps 1–2 first, then do it. Only skip steps 1–2 if the user has clearly already done them — and then ask for the evidence (what was questioned, what was deleted, what broke).

## Step 0 — Frame (keep it short)

- **The thing**: what process/plan/product is under examination? List its parts or steps concretely. If the user hasn't given enough detail to list them, ask for it — the algorithm can't run on a vague description.
- **The real outcome**: what result does this thing exist to produce? State it as a measurable outcome, not an activity ("20 qualified leads/month", not "do content marketing"). Every requirement is judged against this.

## Step 1 — Question every requirement

Build a requirements table. Every component, step, rule, approval, feature, meeting, report, tool, or constraint is a requirement.

| Requirement | Owner (named person) | Stated reason | Evidence it's needed | If removed, what breaks? | Class |

Rules:
- **A requirement needs a named person, not a department.** "Legal requires it", "the client wants it", "best practice" are not owners. Departments and conventions don't defend requirements; people do. Unowned requirements are deletion candidates.
- **Question smart people's requirements hardest.** They get questioned least because everyone assumes they thought it through.
- **Requirements decay.** Ask whether the original reason still applies. Many exist because they've always existed.
- **Classify each:**
  - `Hard` — laws of physics, actual law/regulation (cite it), or a verified contractual obligation
  - `Validated` — a named owner gave a reason that still holds and there's evidence
  - `Assumed` — inherited, "everyone knows", no owner, or reason no longer applies
- Include the user's own self-imposed requirements ("I need a website before I launch", "I need to hire first"). These are the most common and least questioned.

## Step 2 — Delete

Delete every `Assumed` requirement and challenge every `Validated` one. Be aggressive.

- **The 10% rule:** if you end up adding back fewer than ~10% of what you deleted, you didn't delete enough. Deletion should be uncomfortable.
- **Test, don't debate.** For each deletion, name the cheapest reversible test: stop doing it for 2 weeks, remove it from one batch, skip it for one client, turn it off in one region. See what actually breaks.
- **Guardrail:** for anything touching safety, legal compliance, security, or money handling, deletion means *verify with the named owner or the actual rule first*, then delete. Don't recommend removing these on assumption alone.
- Output two lists: **Delete now** and **Test-delete** (with the test and the signal that would justify adding it back).

## Step 3 — Simplify and optimize

Only on what survived Step 2. Merge steps, cut handoffs, reduce approvals, combine functions, shorten the path. If you catch yourself optimizing something that wasn't explicitly kept in Step 2, stop and send it back to Step 1.

## Step 4 — Accelerate cycle time

Find the feedback loop: from action → result → learning. How long does one loop take now? What's the target? Shorten it (smaller batches, faster tests, shipping earlier, more frequent reviews). Speed is a multiplier — applied to the wrong process it gets you to the wrong place faster, which is why this is step 4, not 1.

## Step 5 — Automate

Last, and only for what is (a) kept, (b) simplified, (c) stable, and (d) repeated often enough to pay back. Automation locks a process in and makes it invisible, so automating too early cements mistakes (Tesla's over-automated Model 3 line had to be partly ripped out). Name what should stay manual for now and why.

## Definition of done

A run can look rigorous and still be unfinished. These rules say when each step is finished, what counts as proof, and when to stop, so the user can judge the output instead of trusting how it looks.

**Each step is done when:**
- **Step 1:** every part of the thing is listed (no "etc.", no "other steps"), and each has an owner (or "none"), a stated reason, and a class. Don't add requirements the user didn't describe to make the table look complete.
- **Step 2:** every `Assumed` item is in *Delete now* or *Test-delete*. Every Test-delete has a test, a time window, and a specific add-back signal (an event someone could observe, not "if it turns out to matter").
- **Step 3:** each simplification applies to an item that survived Step 2, and you can say what it removes (a step, a handoff, an approval).
- **Step 4:** there is a current loop time and a target loop time, both as numbers (estimates are fine if marked as estimates).
- **Step 5:** each item to automate meets all four conditions (kept, simplified, stable, repeated), or it's in *Keep manual*.

**What counts as proof that a requirement is needed:**
- It's `Hard` (cite the law, contract or physical limit), **or**
- During a test-deletion, its add-back signal actually happened.
- A person saying "it's important" is not proof. Neither is "we've always done it" or "other companies do it". Those make it `Assumed`.

**When to stop:**
- Stop when every requirement has a class and every deletion has a test. Don't keep generating ideas, options or extra requirements after that: more items make the output look thorough but make it harder to act on.
- If the user's description is too thin to finish Step 1, stop there. List the missing information and ask. Don't continue to Steps 2–5 on guesses.

**End every run with a done check,** so the user can see at a glance what's finished and what isn't:

```
## Done check
- [x/ ] Every part listed, owned (or marked "none") and classified
- [x/ ] Every Assumed item deleted or test-deleted with a signal
- [x/ ] Simplifications only on survivors
- [x/ ] Cycle time: current and target as numbers
- [x/ ] Automation limited to stable, repeated survivors
- [x/ ] Kill switch defined
Not done yet: [what's missing and who can supply it, or "nothing"]
```

## Output format

```
## The thing & real outcome
[1–3 lines]

## Step 1 — Requirements questioned
[table]

## Step 2 — Deleted
Delete now: …
Test-delete: … (test → add-back signal)
Add-back expectation: ~X items

## Step 3 — Simplified (survivors only)
…

## Step 4 — Cycle time
Current loop: … → Target: … → How: …

## Step 5 — Automate (or not yet)
Automate: … | Keep manual for now: … (why)

## Next 3 actions
1. … (by when)
2. …
3. …
Kill switch: [evidence that would show this isn't working]

## Done check
[checklist from "Definition of done"]
```

Keep it tight. Steps 1–2 should carry most of the weight; steps 3–5 are often short. If steps 3–5 come out longer than 1–2, you've probably skipped the hard part.

## When the problem isn't a process

For a decision, a strategy, a new venture, or a personal plan, treat the *plan* as the process: its assumptions, planned steps, planned hires/tools/features, and self-imposed prerequisites are the requirements. The algorithm still applies — most early-stage plans are full of systems built before the core thing has been proven to work.

## Failure modes to watch for

- Accepting "it's required" without a named owner
- Deleting timidly (nothing ever added back = not enough deleted)
- Optimizing or automating items that never passed Step 2
- Recommending deletion of safety/legal items without verification
- Running the steps as a checklist on a vague description instead of the real parts list
