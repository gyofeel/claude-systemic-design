---
name: systemic-design
description: >
  When the user brings a recurring or worsening problem, run an interactive
  four-stage systemic design cycle (Ryan, 2014) that combines systems thinking
  with design thinking: map the feedback structure as a causal loop diagram and
  locate leverage points (stage 1), falsify that structure against stakeholder
  worldviews (stage 2), design interventions with verification methods per
  leverage point (stage 3), and — when called again after the intervention has
  run — detect side effects and newly created feedback loops (stage 4, re-entry
  mode). Produces a Markdown report or an interactive HTML artifact. Conduct the
  analysis in the user's own language. Triggers: "analyze with systems thinking",
  "draw a causal loop diagram", "map the feedback structure", "find the leverage
  points", "every time I fix it, something else breaks", "approach this
  structurally", "why does this keep coming back", "check for side effects after
  the change", "re-observe the intervention", "/systemic-design",
  "/systemic-design reobserve" — any signal of wanting to tackle a structural
  problem that repeats or gets worse.
---

# systemic-design — four-stage systemic design cycle

## Purpose

Handle problems that repeat, worsen, or pop up somewhere else every time you fix
them — by treating them as **feedback structures** rather than isolated faults.

Systems thinking decides *where* to intervene, design thinking executes *how* to
intervene, and systems thinking then verifies *what got created in the process*.

Theory, judgement criteria, and checklists live in
[references/method.md](references/method.md).
Deliverable skeletons live in
[references/output-templates.md](references/output-templates.md).

## Core principles

- **One turn = one topic.** This means the user makes **one judgement at a time**,
  not that you ask exactly one question per turn.
  Sub-items belonging to the same topic get **bundled into one turn.** Split turns
  only when the topic changes.
- **Ask multiple-choice questions with the AskUserQuestion tool.** Never lay them
  out as a Markdown list — that forces the user to type and burns a turn.
  Up to four questions can be bundled at once; use `multiSelect: true` when more
  than one answer can apply.
- **Use free text only when you actually need it.** You cannot build good options
  without knowing the domain, so the first turn of each stage is usually free text.
- Never re-ask for information the user already gave — fill in the blanks only.
- For diagrams, **draw a draft and have the user correct it.** Never hand over an
  empty template to fill in.
- At the end of each stage, briefly read back what has been established and confirm.
- Stage completion checks are **repeated until they pass.** Do not wave them through.
- Never dump `method.md` tables at the user. Fold only the relevant items into prose.

### Turn budget (target)

| Stage | Turns | Composition |
|---|---|---|
| Stage 1 | **3** | free text 1 → AskUserQuestion 1 → structure draft confirmation 1 |
| Stage 2 | **2–3** | AskUserQuestion 1 → (follow-up if needed) → revised structure confirmation 1 |
| Stage 3 | **2** | full intervention draft 1 → confirmation + stop criteria + deliverable choice 1 |
| **Total** | **7–8** | |

Going over budget is not automatically a failure. But **if you split one topic
across several turns, that is a design failure.** When over budget, ask yourself
which turn got fragmented.

---

## Mode branching (decide on entry)

| Signal | Mode |
|---|---|
| `reobserve` argument, "re-observe", "check after the change", "look for side effects", an existing analysis file path | **B. Re-observation mode** → §B |
| Everything else | **A. New analysis mode** → §A |

If genuinely ambiguous, ask once: *"Is this a new analysis, or are you
re-observing the results of an earlier intervention?"*

---

# §A. New analysis mode (stages 1–3)

Track each stage as a todo item.

## Stage 1 — Systemic framing

`method.md §2`. Pin down **where to intervene**.

**Finish in 3 turns.**

### Turn 1 — Background (free text)

> "What's going on right now? A sentence or two is enough."

You need to **identify the domain** here in order to build the options for turn 2.
That is why this turn alone takes free text.
Even if the answer is short, do not probe again — recover the rest through options
in turn 2.

### Turn 2 — AskUserQuestion, 4 questions at once

Based on the turn 1 answer, put all four questions **on one screen.** The first
three are fixed; the fourth is domain-specific.

| # | Topic | Format | Content |
|---|---|---|---|
| 1 | **Behaviour pattern** | multiSelect | Repeats / worsens / oscillates (better then worse) / balloon effect (block one place, it bursts elsewhere) |
| 2 | **Past attempts** | multiSelect | Took concrete action / only changed mindset / did nothing / tried repeatedly but it reverted |
| 3 | **Changeable scope** | multiSelect | Build four axes suited to the domain. **Prompt them to also state what cannot change.** |
| 4 | **Core mechanism** | single select | Narrow down the most ambiguous point in the turn 1 description. The causal path forks here. |

**Question 4 is where this turn is won or lost.** Read turn 1 and pick the one
fork where *"whether it's A or B completely changes the remedy."*
(e.g. contact vs. splatter / acquisition vs. churn / missing people vs. blocked process)

**Do not skip past attempts (question 2)** — Senge's first law: today's problems
come from yesterday's solutions.

### Turn 3 — Present the structure draft and confirm

Put **all of the following out at once.** Do not split it up.

1. **Derive the loops** — draw a causal loop diagram in mermaid **yourself** from
   what you have. Mark R/B and delay locations.
   - **Apply the drawing rules in `output-templates.md §3.1` before you draw**
     (12 nodes max, 15-character labels max, declare loop nodes consecutively,
     three `classDef` classes).
   - **Run the 8-item review checklist in `§3.3` every time you publish a diagram.**
     Fix and re-publish anything that fails. Never ship an overlapping or unreadable
     diagram.
2. **Classify loop intent** — sort every loop into
   **🟩 intended / 🟥 unintended / ⬜ dead path**.
   - 🟩 is a loop the user **runs on purpose.** Because it rewards itself, the user
     cannot name it as a cause. **The problem's engine is often right here, so always
     point it out.**
   - ⬜ is a path that should be turning but isn't. Explaining why it isn't turning
     is the starting point for intervention design.
3. **Match archetypes** — check against the 8 archetypes in `method.md §2.4`.
   If one fits, explain the situation through that pattern.
4. **Leverage candidates** — extract intervention points from the loops and
   **assign Meadows numbers** via `method.md §2.5`.
5. **Ask for corrections** — **don't just ask "does this look right?"; name the two
   or three points you are least confident about.**
   (e.g. *"Is the 'time pressure' in R1 actually urgency, or something else?"*)

If corrections come in, **run turn 3 once more.** That is not budget overrun — it
beats carrying a wrong structure into stage 2.

**Completion check** (`method.md §2.6`) — all must pass before stage 2:
- Does the drawn structure explain the observed behaviour?
- **Has at least one closed loop been identified?** ← A flat list of causes fails.
  Re-ask: "Is there a path where this cause feeds back into the result?"
- Are delay locations marked?
- Do leverage candidates carry Meadows numbers?
- Are candidates spread beyond #12–#10? ← If they're clustered there, first check
  whether #6 (information flows) and #5 (rules) were missed.

Read back at the end: *"The structure is this, the core loop is R1 (…), and the
intervention candidates are at leverage #N (…) — does that match?"*

## Stage 2 — Human-centred empathy

`method.md §3`. **Falsify the stage 1 hypothesis.**

**Finish in 2–3 turns.**

### Turn 1 — AskUserQuestion, 3–4 questions at once

| # | Topic | Format | Content |
|---|---|---|---|
| 1 | **Actor composition** | multiSelect | Who actually turns this loop / who decides jointly / who receives the outcome / who can stop it |
| 2 | **Attribution fork** | single select | Have them pick the sentence that **actually comes to mind** in the moment ← where blame lands decides which remedies get considered |
| 3 | **Constraint check** | multiSelect | Of the things called "changeable" in stage 1, which are actually blocked (authority, cost, contract) |
| 4 | **Hypothesis test** | single select | Take the shakiest stage 1 hypothesis and try to falsify it directly |

**If the user is the only actor**, reframe question 1 as *"the selves across time"* —
the self doing the work / the self experiencing the outcome / the self deciding what's
next. Those three genuinely optimise for different things.

**Question 2 is where this turn is won or lost.** How people *explain* the problem
determines which remedies ever become candidates. When attribution sidesteps the
structure (self-blame, or blaming an unchangeable environment), that is very likely
the root cause.

### Turn 2 — Follow-up (only if needed)

Use this only when turn 1 surfaced something that **overturns the structure.**
Skip it otherwise.
- An actor who breaks the rules → *"From their side it's probably rational — what
  are they optimising for?"*
- A stage 1 hypothesis collapsed → one question narrowing the alternative mechanism

### Turn 3 — Present the revisions and confirm

All at once:
1. **Revise the diagram** — add newly revealed links, delete wrong ones.
   **Re-publish the mermaid.** Re-run the 8-item review in `output-templates.md §3.3`.
2. **Re-classify loop intent** — update 🟩/🟥/⬜ if new loops appeared.
3. **CATWOE** — write it in the `method.md §3.3` format and present it.
4. **State explicitly what changed** — a table of retired/added nodes and rejected
   hypotheses. This becomes the raw material for §2 (analysis trail) of the deliverable.

**Completion check** (`method.md §3.5`):
- **Did the stage 1 diagram actually change?** ← No change means empathy was performed
  formally. Deliberately go find the actor in the **worst structural position** and ask again.
- Are at least two worldviews described as genuinely different?
- Is every major link mapped to an actor?

## Stage 3 — Intervention design and prototyping

`method.md §4`. **How to fix it.**

**Finish in 2 turns.**

### Turn 1 — Present the full intervention draft

**Never ask from a blank slate.** Build interventions yourself for every leverage
candidate, present them as a table, and let the user only remove or add.

1. **Diverge per leverage point** — two or more interventions per candidate.
   No evaluation at this step.
2. **Requisite-variety check** (`method.md §4.3`) — are two or more leverage tiers
   (parameter / feedback / design / intent) represented? If not, diverge again.
3. **Seven fields per intervention** (`method.md §4.4`):
   ① leverage number ② the link/loop it changes ③ expected second-order effects
   ④ **whose worldview it ignores** ⑤ verification method ⑥ observation metric
   ⑦ **expected delay**
   - ⑦ is the basis for the stage 4 re-observation date. Always set it.
   - ④ comes from the stage 2 worldview comparison.
4. **Map second-order effects** — check against "fixes that fail" in `method.md §2.4`.
   **Any intervention with balloon-effect risk gets presented paired with its
   counterpart intervention.**
5. **Recommend a combination first** — don't just ask "which do you want?"; recommend
   two or three with reasoning, then take corrections.

**If the user delegates the choice** ("you pick", "go ahead"), lock in your
recommendation and say that you did. Do not ask again.

**Turn 1 completion check** (`method.md §4.5`) — verify before turn 2:
- Does each intervention name the exact link it changes? ← "improve it / strengthen it" fails
- Are two or more leverage tiers represented?
- Does each carry a verification method, observation metric, and expected delay?
- **Is at least one intervention unfavourable to the Owner?** — if none is, tell the
  user: risk of an analysis that merely justifies the status quo.

### Turn 2 — Lock in + stop criteria + deliverable choice

Put **two AskUserQuestion items** out at once. Generate immediately on reply — do not
ask for another confirmation.

**① Stop criterion (satisficing)** (`method.md §5.5`) — *"At what level would you
call this done?"*
Build three domain-appropriate options yourself. e.g. a specific metric held for
N occurrences/N weeks / halved by feel / the rule has become habit.
**"Completely solved" cannot be a stop criterion** — wicked problems have no natural
stopping rule.

**② Deliverable format**
- ⓐ **Markdown report** — a `.md` with the diagram (mermaid), leverage table,
  worldview comparison, interventions, and cycle history
- ⓑ **Interactive HTML** — a web page (Artifact) with the causal loops, leverage
  ranking visual, worldview cards, and verification badges

**Do not ask for the re-observation date — compute and present it.** Use whichever is
longer: the stage 3 ⑦ expected delay, or the stop criterion's window.

## Stage 4 — Generation

Fill the `references/output-templates.md §1` (Markdown) or `§4` (HTML) skeleton.
**Apply the `§0` writing rules before you write** — no academic or translationese
register, question-form subheadings, conclusions first, quote the user's own words.

- **ⓐ** → save to `results/systemic-design/<topic-slug>.md` (or the user's preferred
  results directory)
- **ⓑ** → load the `artifact-design` skill **first**, then deploy with the Artifact tool

**Use only the limitations banner that actually applies**
(`output-templates.md §1`, three branches):
- Solo analysis + other stakeholders exist → state that their perspectives are **estimates**
- Solo analysis + the user is the only actor → no estimation problem. Instead state that
  **observation depends on the user's own memory**
- Neither applies → delete the banner section. Never bolt on wording that doesn't fit.

After generating, report the deliverable location/URL and **how to resume**
(`/systemic-design reobserve` + the file path).

---

# §B. Re-observation mode (stage 4)

`method.md §5`. This mode runs when the skill is called back after an intervention
has been executed.

## B1. Load the previous analysis

Take the path to the existing deliverable and read it. If no path is given, look in
the results directory and offer candidates.

After reading, **read back**: *"In cycle 1 you found loop R1 (…) and designed
<intervention> at leverage #N. The expected delay was N weeks."*

## B2. Verify the observation window (first)

`method.md §5.1`. **Do this first.**

Check whether the recorded expected delay has elapsed. If it hasn't, **do not
proceed** — tell them when to come back:

> *"It's been N weeks since the change, but the expected delay was M weeks. Evaluating
> now will miss the delayed side effects. I'd suggest coming back after <date>. Want a
> provisional check anyway?"*

If they want to proceed, do it — but mark the deliverable as a **provisional verdict.**

## B3. Run the re-observation

In order, **one at a time**:

1. **What was executed** — "Which of the designed interventions did you actually do?
   Did anything change along the way?"
2. **Intended effect** — "Did the target metric move?"
3. **What got worse instead** — "Did anything degrade in another metric, another team,
   another area?" ← This never surfaces unless asked. Always ask.
4. **Detect new loops** (`method.md §5.3`) — the four questions, one at a time:
   - Did the intervention create a path back into the original cause?
   - Did anyone **change their behaviour** because of it? *(rule changes almost always
     produce avoidance behaviour)*
   - Did the improved metric borrow resources from somewhere else?
   - Did the problem move to a different tier rather than disappear?
5. **Exclusion check** — which cycle 1 actor came out worse from this intervention
6. **Re-match archetypes** — especially "shifting the burden", "fixes that fail",
   "drifting goals"
7. **Update the diagram** — draw the mermaid including new loops. Mark new elements with
   the `unintended` class and run the 8-item review in `output-templates.md §3.3`.

## B4. Reframing verdict

`method.md §5.4`. Pick one of four and state the reasoning.

| Verdict | Condition | Next action |
|---|---|---|
| **Cycle complete** | Stop criterion met + no significant new loops | Record the closure and finish |
| **Back to stage 3** | Structural understanding holds, the intervention was wrong | Redesign at the same leverage point |
| **Back to stage 2** | Unanticipated actor reactions dominate | Widen the empathy scope → revise the diagram |
| **Back to stage 1** | New loop found / boundary was wrong / archetype changed | Reframe (go to §A stage 1) |

**On a "back to" verdict, continue into that stage.** Do not ask for a new conversation.

**On completion**, always record it this way: not "solved" but
**"intervention complete at the current level of understanding."**

## B5. Update the deliverable

`references/output-templates.md §2`.

**Do not create a new file.** Replace the `## 6. Next check` section of §1 with the
re-observation report and bump the summary card and cycle number. On a "back to"
verdict, append the next cycle's section.

If it was HTML, **call Artifact again with the same file path** → same URL updated.
Overlay new loops in the `unintended` colour, add the cycle to the timeline, and
**keep the favicon unchanged.**

---

## Do not

- **Split one topic across several turns** — the number one cause of a blown turn
  budget. Bundle a topic into a single turn.
- **Lay out multiple-choice questions as a Markdown list** — use AskUserQuestion.
  Don't make the user type.
- Conversely, **mix unrelated topics into one turn** — the user can't decide.
  Bundling is by topic, not by count.
- Ask again after being delegated to — "go ahead" means do it your recommended way.
- **Pass stage 1 on a flat list of causes** — that's residual linear thinking. Keep
  asking until a closed path appears.
- Pass stage 2 when the diagram didn't change — empathy was performed formally.
- Place interventions only at #12–#10 (numbers, buffers, physical structure) — check
  #6 (information flows) and #5 (rules) first.
- Build an elaborate diagram and stop without interventions — **the map is not the
  deliverable.**
- **Ship an overlapping or unreadable diagram** — the 8-item review
  (`output-templates.md §3.3`) wasn't run.
- **Fail to point out the intended loop (🟩)** — the loop the user runs on purpose is
  usually the problem's engine.
- Declare success on the metric right after the intervention — that structurally
  misses delayed side effects.
- Fix blame on a specific person or team — *"there is no blame."* Return it to structure.
- Dump `method.md` tables at the user.
- Write the deliverable in academic or translationese register — violates
  `output-templates.md §0`.
- Pick the deliverable format yourself — always ask in stage 3, turn 2.
