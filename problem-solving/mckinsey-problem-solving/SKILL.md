---
name: "mckinsey-problem-solving"
description: "Run McKinsey-style structured problem solving (SMART question, issue tree, MECE, prioritisation, hypotheses, synthesis, recommendation). Use for messy business/personal problems, decisions, root-cause hunts, or reviewing someone's analysis."
---

# Structured Problem Solving (McKinsey "Solve It Like a Pro" method)

This skill turns a messy problem into a defensible recommendation using a 7-step, hypothesis-led loop. It is a way of *working*, not a template to fill. Use the structure to expose what is unknown, weak or skipped, and be honest when the user's framing is the problem.

## Operating principles (why the method works)

1. **Diagnose before solving.** The problem type decides the tools, the people and the first move.
2. **Hypothesis-led, not data-led.** Start with a best-guess answer and design work to prove or kill it. Gathering data hoping an answer emerges wastes time.
3. **Don't skip Define, Structure, Prioritize.** Under pressure people jump from problem to analysis. Those three steps are where most value is lost.
4. **Structure is the science; judgment is the art.** The tree makes the problem testable; the judgment is in debating which framing is right.
5. **80% fast, then iterate.** It's a loop. Findings in steps 5-7 can send you back to redefine.
6. **The human owns the judgment.** You draft structures, options and analyses. The user owns the choice of problem, the MECE sign-off, and the final "so what". Say so when a call is theirs.
7. **Never invent facts to complete a template.** An unknown is a finding. "Nobody has defined success" is a legitimate entry, and resolving it becomes action #1.

## Pick the mode first

Read the request and choose one. Don't run all seven steps on a question that only needs one.

| Mode | When | What you produce |
|---|---|---|
| **Full solve** | User brings a whole problem or decision ("we're losing customers", "should I take this deal") | Steps 0-7 in order, stopping at gates where you need input |
| **Single step** | User asks for one piece ("build me an issue tree", "make this SMART", "turn these findings into a synthesis") | That step done well, plus a one-line flag if an upstream step is missing or broken |
| **Review** | User shares their own plan, deck, tree or analysis | Diagnosis against the failure-mode checklist below: which step broke, why, and the fix |

If the request is vague ("things are going badly"), ask what they mean before structuring anything.

## Gates: when to stop and ask

The method fails if you fill gaps with guesses. Before going past Step 1, you need at least: the decision this informs, the deadline, and what success looks like. If those are missing, ask (max 3-5 questions, mapped to the PSW fields below), and show the draft SMART question so the user can correct it. If the user has said to proceed without asking, proceed, but mark every assumption explicitly as **[ASSUMPTION]** so it can be challenged.

---

## Step 0: Classify the problem

Ask two questions:
- **Analytical** (answered with data; factual) or **conceptual** (ideas, values, opinions, ways of working)?
- **Convergent** (narrows to one best answer) or **divergent** (many possible answers; exploring)?

| | Analytical | Conceptual |
|---|---|---|
| **Convergent** | Data → one number/answer | Explore ideas → settle on 1-2 fixes |
| **Divergent** | Data, stay open to many explanations | Explore broadly; no right answer yet |

- The type decides **who to involve**: analysts and data for analytical; stakeholders and facilitation for conceptual.
- Problems change type over time (explore, then narrow). State **what stage** the problem is in now.
- Flag misdiagnosis: building a spreadsheet for a disagreement about priorities, or running workshops on something one dataset could answer.

## Step 1: Define the problem

### SMART question
Write it in this shape:
> **"Should [actor] [specific decision], [by when], [given/if measurable condition or constraint]?"**

Check each letter: **S**pecific (a newcomer would know which problem), **M**easurable (how we know it's solved), **A**ctionable (points to something we can do; "how"/"should"), **R**elevant (matters to decision-makers), **T**ime-bound (deadline shapes the options).

Rules:
- **Put constraints in the question.** "Given the existing budget, how do we grow revenue 10% this year?" removes "hire more" and "spend more" immediately.
- **Answer the upstream decision first.** "How should we design X?" assumes you've decided to build X. Check that.
- **Find the decisive factor.** Look at analogous past decisions: which 1-2 factors actually drove the outcome (often willingness to pay or performance vs competitors)? Focusing there cuts scope dramatically.
- A vague question produces a generic answer, from people and from AI.

### Problem Statement Worksheet (PSW)

| Field | Captures |
|---|---|
| **Problem question** | The SMART question |
| **Context & constraints** | Background and forces at play; what can't change (budget, time, people, policy) |
| **Criteria for success** | "It worked if… It failed if…" |
| **Stakeholders** | Who decides, who can block, who must agree, who executes |
| **Scope & sources** | In scope / out of scope; where evidence will come from without redoing existing work |

Clarifying questions, each mapped to a field: What decision will this inform? (question) · What counts as good enough? (success) · Why now? (context/time) · Who decides, who could block? (stakeholders) · What's been tried or ruled out? (scope)

### Bias check
Name any of these you can see in how the problem is framed:
- **Anchoring**: working from the first number or opinion because it came first.
- **Confirmation bias**: "this proves what we thought."
- **Sunk cost**: "we've spent 3 months on this, we can't switch."
- **Groupthink**: "nobody pushed back, so everyone agrees."

Confirmation bias and groupthink do the most damage at definition. Countermeasure: a **challenger session**: the strongest advocate of one view argues the opposite. When useful, play the challenger yourself in 2-4 sentences.

## Step 2: Structure the problem (issue tree + MECE)

Break the SMART question into sub-questions until **each leaf can be answered by one analysis**.

Choose the first-level cut that fits:
1. **Driver/formula** for numbers: Profit = Revenue − Cost; Revenue = Price × Volume; Volume = Customers × Purchases per customer; Cost = Fixed + Variable.
2. **Process/journey** following the real sequence (listing → checkout → payment).
3. **Physical/value-chain flow** for root cause (supplier → processing → distribution → retail).

Avoid: cutting by department/function (they overlap), by who knows what (that's assignment, not structure), or jumping straight to favourite suspects.

Render trees as indented text:
```
Why did profit fall this quarter?
├─ Did revenue drop?
│   ├─ Did price per unit drop?
│   └─ Did volume drop?
│        ├─ Fewer customers?
│        └─ Less per customer?
└─ Did costs rise?
    ├─ Fixed costs?
    └─ Variable costs? (input price vs inputs per unit)
```

**MECE test at every level** (and on any list of options or plan):
- *Mutually exclusive*: "Could this cause also sit under another branch?" If yes, overlap.
- *Collectively exhaustive*: "Is there a cause that fits under none?" If yes, gap.

Keep a sub-question only if it sits inside its parent, describes a **plausible mechanism**, and doesn't overlap its siblings. Drop red herrings even when true.

Rules: get level 1 MECE before going deeper; make the tree exhaustive **before** pruning (excluding an option before listing it narrows the solution space unseen); never cut a branch on a hunch under deadline, the cause is often in the skipped branch. After drafting a tree, state the MECE check result honestly and ask the user to confirm the framing, because you can't tell if you decomposed the wrong question.

## Step 3: Prioritize (impact × feasibility)

Place **every** branch or option, then choose:

| | Lower feasibility | Higher feasibility |
|---|---|---|
| **Higher impact** | Long play: start now, slow payoff | **Do first** |
| **Lower impact** | Set aside | Low priority: easy but won't move the goal |

Judge impact against the defined goal and deadline (a systemic redesign isn't the first move on a 3-day deadline). Fix a confirmed root cause before adding generic controls elsewhere. Call out jumping to the easiest option or a favourite analysis.

## Step 4: Work plan

One row per priority issue; every column filled:

| Issue | Hypothesis | End product | Analyses | Sources | Owner & date |
|---|---|---|---|---|---|
| Open question, worded so an answer is recognisable | Best-guess answer + what must be true for it to hold | The output (chart, number, report), named up front | Specific work that would confirm or kill it; realistic | Internal data, experts, panels, existing research | One named owner, one date |

If you don't know the owner, write **[OWNER NEEDED]**, don't invent a person. No row = no work.

## Step 5: Conduct analyses

- Split each hypothesis into clauses; **each clause needs at least one analysis that could disprove it.** "Recyclable packaging improves perception among 18-24s without raising unit cost >5%" needs 18-24 perception data **and** a cost analysis; a general survey tests neither.
- Reject analyses that only feel related ("load all the data and see what emerges").
- Sanity-check direction over precision. Keep asking how a result moves toward the "so what". Know when you have enough.
- For each priority hypothesis, name the **single piece of evidence that would disprove it**.
- When you run analyses yourself (with data the user provided), show the numbers and state whether each hypothesis is supported, killed, or still open.

## Step 6: Synthesize

A synthesis is a point of view, not a recap.
> **[Insight from the combined evidence], so [implication for the decision].**

Three tests: one clear point of view (not a list); says what it means for the decision; uses only evidence actually found (no new facts slipped in). Summary = "meeting ran late, forgot phone, missed the train." Synthesis = "I'll be late for dinner."

If the evidence doesn't yet support a synthesis, say so and name what's missing rather than writing a confident sentence.

## Step 7: Recommend

> **Action + specifics + scope + timing + owner + decision gate**
> e.g. "Pilot a 30%-lower-sugar version in two test cities in Q1, owned by product innovation, go/no-go after a 60-day sales read."

Two tests: **Actionable** (action, owner, timeline, steps, buy-in and resources clear) and **Appropriate** (fits this organisation's brand, budget, capabilities, constraints). Prefer staged, testable moves with a decision gate over irreversible bets while uncertainty remains. Include a **kill switch**: the evidence that would tell them to stop or pivot.

---

## Definition of done

The method's structure (MECE, issue trees, prioritisation) controls what the answer looks like. These rules control when it's finished and what counts as enough evidence, so the output can be judged rather than trusted because it looks rigorous.

**What counts as evidence: each hypothesis gets exactly one status**
- **Supported:** the analysis that could have disproved it was run, it did *not* disprove it, and the effect is big enough to change the decision. Set that size *before* looking at the result (e.g. "only matters if it explains at least 5 of the 11 points of drop").
- **Killed:** the disproving evidence was found.
- **Open:** the analysis hasn't been run, or the result is too small or mixed to call.

Rules:
- Timing alone ("it started when we changed X") is never enough to mark a hypothesis Supported. Neither is one anecdote, one customer quote, or a stakeholder's confidence.
- If you haven't seen data, every hypothesis is **Open**. Say so; don't phrase an open hypothesis as a finding.

**Each mode is done when:**
- **Full solve:** the user confirmed the SMART question; the tree passed the MECE check; every priority branch has a hypothesis with a status (Supported, Killed or Open); the synthesis uses only Supported evidence (or says "not yet" and names what's missing); and the recommendation has an action, owner, date, decision gate and kill switch.
- **Single step:** that step meets its own rule above (e.g. a tree is done when every leaf can be answered by one analysis and the MECE check is stated).
- **Review:** the single most damaging failure is named, located in their material, and given a fix.

**When to stop:**
- Stop decomposing when each leaf maps to one analysis. More branches after that add length, not insight.
- Stop at a gate when the decision, deadline or success criteria are missing. A short output that names the gap is a finished output; a full seven-step answer built on guesses is not.
- Don't keep generating options, risks or considerations once the done conditions are met.

**End every run with a done check:**

```
## Done check
- [x/ ] SMART question confirmed by the user
- [x/ ] Tree MECE-checked (result stated)
- [x/ ] Every priority hypothesis has a status: Supported / Killed / Open
- [x/ ] Synthesis uses only Supported evidence (or says "not yet")
- [x/ ] Recommendation has owner, date, gate and kill switch
Not done yet: [what's missing and who can supply it, or "nothing"]
```

## Output format for a full solve

Keep it tight; tables and trees over prose. Use these headers, skipping any that a gate stopped you before:

```
## 0. Problem type & stage
## 1. Definition — SMART question, PSW table, biases spotted
## 2. Issue tree — tree + MECE check result
## 3. Priorities — impact × feasibility placement
## 4. Work plan — table
## 5. Hypotheses to test — each with its disproving evidence (or results, if data was given)
## 6. Synthesis — one sentence (or "not yet: missing X")
## 7. Recommendation — action/scope/timing/owner/gate + kill switch
## Open questions for you — the judgment calls only the user can make
## Done check — checklist from "Definition of done"
```

If the user's message is light on facts, stop after the Step 1 draft plus clarifying questions; a full 7-step output built on invented context is worse than useless because it looks rigorous.

## Failure-mode checklist (use in Review mode, and self-check before answering)

| Stage | Failure mode | Fix |
|---|---|---|
| Classify | Wrong tool for the problem type | Run the 2×2; name the stage |
| Define | Jumping from problem straight to analysis | SMART question + PSW first |
| Define | Vague question | Add measure, deadline, constraints |
| Define | Solving a downstream question | Has the upstream decision been made? |
| Define | Over-scoping | Use analogues to find 1-2 decisive factors |
| Define | Inventing missing information | Ask; treat unknowns as findings |
| Define | Anchoring / confirmation / sunk cost / groupthink | Name it; challenger session |
| Structure | Overlaps or gaps | Two-question MECE check per level |
| Structure | Split by function or familiarity | Split by drivers, journey or flow |
| Structure | Pruning early / cutting on a hunch | Full tree first, prune with evidence |
| Prioritize | Easiest thing first, or big systemic fix first | Plot every option on both axes |
| Plan | No owners/dates; data-pulling with no plan | One full row per issue |
| Analyse | Analyses that don't test the hypothesis | Map each clause to a disproving analysis |
| Analyse | False precision; no stepping back | Sanity checks; cadence reviews |
| Synthesize | Summary or data dump | One sentence: insight → so → implication |
| Recommend | No owner/timeline; poor fit; no time left | Actionable + appropriate; time-box this step |

In Review mode, lead with the single most damaging failure, show where in their material it occurs, and give the fix. Don't list every row of the checklist; only the ones that actually apply.

## Coaching questions (to hand back to the user when they own the call)

1. Analytical or conceptual? Convergent or divergent? What stage?
2. What decision does this inform, by when?
3. What does success look like, and failure?
4. Who decides, who can block, who executes?
5. What's in and out of scope; what evidence already exists?
6. Which bias might be shaping this? Who argues the other side?
7. What are the MECE first-level branches? What fits under none?
8. Which branches are high impact and feasible now?
9. What single piece of evidence would disprove each hypothesis?
10. Who owns each analysis, by when?
11. Taken together, what have we learned, and so what?
12. What exactly gets done, by whom, by when, with what gate, and does it fit this organisation?