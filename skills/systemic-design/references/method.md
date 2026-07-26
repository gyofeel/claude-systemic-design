# Systemic design — method reference

> Sources: Alex J. Ryan, *A Framework for Systemic Design* (FormAkademisk, 2014) /
> Donella Meadows, *Leverage Points: Places to Intervene in a System* /
> Peter Checkland, *Soft Systems Methodology* / Peter Senge, *The Fifth Discipline* (1990) /
> Peter Jones, *Systemic Design Principles for Complex Social Systems* /
> Systemic Design Toolkit (RSD7, 2018)

Theory, judgement criteria, and checklists the skill consults at each stage.
**Do not expose this to the user verbatim — use it as the basis for your judgement.**
Never dump whole tables; fold only the items you need into prose.

---

## 1. The core proposition

**Systems thinking decides *where* to fix, design thinking executes *how* to fix,
and systems thinking then verifies *what got created in the process*.**

| Stage | Lineage | Question it answers |
|---|---|---|
| 1. Systemic framing | Systems thinking | **Where** to intervene |
| 2. Human-centred empathy | Design thinking | **Who** is this happening to |
| 3. Intervention design & prototyping | Design thinking | **How** to intervene |
| 4. Re-observation & reframing | Systems thinking | **What got created** by the fix |

Three premises:
- **Non-linear**: the numbers are a default order. Going back to an earlier stage is
  normal operation, not failure.
- **Facilitating is a cross-cutting condition, not a stage**: Ryan's original framework
  assumes multi-stakeholder collaboration. Solo analysis loses that layer, so **state it
  in the deliverable.**
- **Framing comes before empathy**: empathy without a boundary can't decide what to
  collect. But stage 1's output is a **hypothesis designed to be falsified in stage 2.**

---

## 2. Stage 1 — Systemic framing

### 2.1 Goal
Draw the **feedback structure** producing the observed behaviour, and rank intervention
candidates by leverage.

### 2.2 Elicitation order (one topic at a time)
1. **Background** — what is happening (1–2 sentences)
2. **Behaviour pattern** — repeats / worsens / oscillates / bursts elsewhere when fixed
3. **Boundary** — what is inside the system, what is a given environment
4. **Elements and causality** — what affects what (5–10 elements)
5. **Loop derivation** — **draw a draft yourself and take corrections** (never hand over
   an empty template)
6. **Delays** — which links have a lag between cause and effect
7. **Leverage candidates** — map to numbers via §2.5

### 2.3 Causal loop notation
- **R (Reinforcing)**: amplifies change. Produces growth or collapse.
- **B (Balancing)**: corrects toward a goal. Produces stability or stagnation.
- Link signs: `+` same direction (A↑ → B↑), `−` opposite (A↑ → B↓)
- **Delays must be marked** — `⏱` or `||`. Delay placement is what causes oscillation
  and overreaction.
- Loop type: an **even** number of `−` links makes it **R**, an **odd** number makes it **B**.

### 2.4 System archetypes

Match the user's description against these patterns first. If one fits, you don't have
to model from scratch.

| Archetype | Signal | Structure | Typical intervention |
|---|---|---|---|
| **Limits to growth** | Goes well, then stalls | R loop + a B loop that kicks in late | Stop pushing R; find and release the constraint in B |
| **Shifting the burden** | Quick fixes repeat while fundamental capability atrophies | Symptomatic B + fundamental B + side-effect R | Reduce dependence on the quick fix; invest in fundamental capability |
| **Drifting goals** | The target quietly slides down | B loop from underperformance → lowered target | Anchor the goal to an external standard |
| **Fixes that fail** | Every fix breaks something else | The fix creates a new R loop after a delay | Map second-order effects up front |
| **Success to the successful** | Only the winning side keeps getting resources | Two R loops competing over a shared resource | Change the allocation rule itself |
| **Tragedy of the commons** | Individually rational behaviour depletes the whole | Individual R loops + shared-resource depletion B | Cap the total, or make usage feedback visible |
| **Escalation** | Each side counters the other and it climbs | Two B loops entangled into an R | Redefine the competitive frame itself |
| **Overcorrection** | Reactions overshoot or oscillate | Long delay + strong B loop | Lower the response strength or shorten the delay |

### 2.5 Meadows' twelve leverage points (weakest → strongest)

| # | Leverage point | Tier | Judgement note |
|---|---|---|---|
| 12 | Constants, parameters, numbers (budget, headcount, thresholds) | Parameter | Most often chosen, least effective |
| 11 | Size of buffers relative to their flows | Parameter | Stability ↔ flexibility trade-off |
| 10 | Structure of material stocks and flows | Structure | Big effect, high cost to change |
| 9 | Length of delays | Feedback | Source of oscillation and overreaction |
| 8 | Strength of negative feedback loops | Feedback | Corrective and stabilising capacity |
| 7 | Gain around positive feedback loops | Feedback | **Weakening is usually the right move** |
| 6 | Structure of information flows (who knows what) | Design | **Best effect per unit cost** |
| 5 | Rules (incentives, constraints, punishments — written and unwritten) | Design | Directly shapes behaviour |
| 4 | Power to add, change, or self-organise structure | Design | Targets adaptive capacity itself |
| 3 | The goal of the system | Intent | Rearranges every lower point |
| 2 | The mindset or paradigm the system rests on | Intent | Hard but not impossible |
| 1 | The power to transcend paradigms | Intent | Hold no paradigm as absolute |

**Application rules**
- **Always tag every intervention candidate with a number.** The tagging alone filters
  out low-leverage choices.
- If candidates cluster only at #12–#10, **demand another round of divergence.** Check
  first whether #6 (information flows) and #5 (rules) were missed.
- A higher number is not automatically better. The real choice is
  **effect × feasibility.** Exclude or flag points where the user has no authority.

### 2.6 Stage 1 completion check
- [ ] Does the drawn structure explain the observed behaviour?
- [ ] **Has at least one closed loop (R or B) been identified?**
- [ ] Are delay locations marked?
- [ ] Do leverage candidates carry Meadows numbers?

**Failure signal**: a flat list of causes with no loop → still linear thinking. Ask
the user: "is there a path where this cause feeds back into the result?"

---

## 3. Stage 2 — Human-centred empathy

### 3.1 Goal
Capture the **actual experience and worldview** of the people on the diagram, and use
it to falsify and revise the stage 1 hypothesis.

### 3.2 Elicitation order
1. **Identify actors** — who actually performs each link of each loop
2. **Per-actor experience** — how does this look from their side
3. **Worldview (W) comparison** — what problem is this **to them** (§3.4)
4. **Revise the diagram** — add newly revealed links, delete wrong ones

### 3.3 CATWOE — checking the root definition per stakeholder

Root definition format: **"a system to do X by means of Y in order to achieve Z"**

| Symbol | Element | Check question |
|---|---|---|
| **C** | Customers | Who receives the outcome of this transformation (beneficiaries **and victims**) |
| **A** | Actors | Who actually performs the transformation |
| **T** | Transformation | What becomes what (input → output) |
| **W** | Weltanschauung | What premise makes this transformation meaningful |
| **O** | Owner | Who can **stop** this system |
| **E** | Environmental constraints | What must be accepted as given |

**W is the crux.** Feed a different W into the same situation and you get a different
root definition — and each is legitimate. Don't collapse these multiple models; **keep
them in a comparison table.** Which W a stage 3 intervention ignores is the basis for
predicting side effects.

### 3.4 Signals of worldview conflict
- Different actors name different causes for the same fact
- What is an "improvement" to one side is "more work" to another
- Someone breaks the rules, and from their position that is rational ← **the most
  important signal**

If an actor's behaviour looks irrational, the analysis is wrong. Find the objective
function they are actually optimising.

### 3.5 Stage 2 completion check
- [ ] **Did the stage 1 diagram actually change?** ← No change means empathy was
      performed formally
- [ ] Are at least two actors' worldviews described as genuinely different?
- [ ] Is every major link of every loop mapped to an actor?

**Failure signal**: what you collected only confirms the existing hypothesis → the
sample or the questions are biased. Deliberately seek out the actor in the **worst
structural position.**

---

## 4. Stage 3 — Intervention design and prototyping

### 4.1 Goal
Apply divergent ideation at the leverage points to produce interventions that **name
the exact link they change**, together with a verification method.

### 4.2 Elicitation order
1. **Diverge per leverage point** — two or more per candidate. No evaluation yet.
2. **Requisite-variety check** — §4.3
3. **State the structural effect** — which link of which loop changes, and how
4. **Map second-order effects** — what new loop could this create (check against
   "fixes that fail", §2.4)
5. **W-conflict check** — which W from §3.3 does this ignore, and how will that actor react
6. **Design verification** — cheapest way to find out (low-fidelity prototype, small
   experiment, observation metric)

### 4.3 Requisite variety check
**The variety of interventions must at least match the variety of the problem.**
- Are two or more interventions spread across different **tiers** in §2.5
  (parameter / feedback / design / intent)?
- All in one tier → demand another round of divergence
- All loading the burden on the same actor → demand another round

### 4.4 Required fields per intervention
For each: **① leverage number ② link/loop it changes ③ expected second-order effects
④ whose W it ignores ⑤ verification method ⑥ observation metric ⑦ expected delay**

⑦ determines the stage 4 re-observation date — always capture it.

### 4.5 Stage 3 completion check
- [ ] Does each intervention name the exact change point on the diagram?
- [ ] Are two or more leverage tiers represented?
- [ ] Does each carry a verification method and observation metric?
- [ ] Is the expected delay stated?

**Failure signal**: only "improve / strengthen / optimise" with no named structural
change point.

---

## 5. Stage 4 — Re-observation and reframing (re-entry mode)

> **This stage is what makes the method distinctive.** Linear problem-solving methods
> have no equivalent.
> Senge: *"Today's problems come from yesterday's solutions."*

### 5.1 Entry condition — verify the observation window (do this first)
Check whether the expected delay recorded in stage 3 has elapsed. If it hasn't, do not
run the re-observation; tell the user when to come back.

**Immediate evaluation is usually void.** Declaring success on the metric right after
the intervention is this method's single largest failure mode.

### 5.2 Elicitation order
1. **What was executed** — which interventions actually happened, what changed along the way
2. **Intended effect** — did the target metric move
3. **What got worse instead** — other metrics, other areas, other actors
4. **Detect new loops** — §5.3
5. **Exclusion check** — which stage 2 actor came out worse
6. **Re-match archetypes** — §2.4, especially "shifting the burden", "fixes that fail",
   "drifting goals"
7. **Reframing verdict** — §5.4

### 5.3 New-loop detection questions
- Did the new behaviour created by the intervention feed back into the original cause?
- Did anyone **change their behaviour** because of it? (rule changes almost always
  produce avoidance behaviour)
- Did the improved metric pull resources from elsewhere?
- Did the problem **move to a different tier** rather than disappear?

### 5.4 Reframing verdict criteria

| Verdict | Condition | Next action |
|---|---|---|
| **Cycle complete** | Stop criterion met + no significant new loops | Close out per §5.5 |
| **Back to stage 3** | Structural understanding holds, the intervention was wrong | Redesign at the same leverage point |
| **Back to stage 2** | Unanticipated actor reactions dominate | Widen empathy scope, then revise the diagram |
| **Back to stage 1 (reframe)** | New loop found / wrong boundary / archetype changed | Rebuild the frame |

### 5.5 Cycle stop criteria
Wicked problems have no natural stopping rule. Stopping is handled as a **prior
declaration, not a later judgement.**

- **Satisficing**: at the outset, state "this level is good enough to stop."
  **Reaching an optimum cannot be a stop condition.**
- **Resource**: set an upper bound on iterations or elapsed time in advance.
- **Structural stability**: stop when two consecutive cycles surface no significant new loops.
- Record the closure as **"intervention complete at the current level of understanding,"**
  not "solved."

---

## 6. Judgement criteria across all stages

### 6.1 Senge's laws — the ones most often violated in practice

| Law | How it applies here |
|---|---|
| Today's problems come from yesterday's solutions | **Ask about past interventions first** in stage 1 |
| The harder you push, the harder the system pushes back | Heavy resistance → suspect the structure, not the effort |
| Faster is slower | Optimal growth rate < maximum growth rate |
| Cause and effect are not closely related in time and space | **Symptom location ≠ intervention location** |
| Small changes can produce big results, but the areas of highest leverage are the least obvious | Finding leverage is its own work item |
| You can have your cake and eat it too — but not at once | Apparent trade-offs may dissolve once you add a time axis |
| Dividing an elephant in half does not produce two small elephants | Decomposability is a hypothesis to test, not a premise |
| There is no blame | **Blaming an actor signals a failed structural analysis** |

When the user names a specific person or team as the cause, apply the last law and
return it to structure.

### 6.2 Jones' ten systemic design principles (judgement rules)
Idealization / appreciating complexity / purpose finding / boundary framing /
requisite variety / feedback coordination / system ordering / generative emergence /
continuous evaluation / self-organization

The three used most often:
- **Purpose finding**: find the system's *actual operating* purpose, not its *stated*
  one. The gap between them is itself a leverage point.
- **Boundary framing**: make explicit that deciding what's inside and outside is already
  a value judgement.
- **Generative emergence**: don't specify the outcome — design the **conditions** for it
  to emerge.

### 6.3 Identifying a wicked problem (design approach, not optimisation, if three or more apply)
- No definitive formulation / no stopping rule / solutions are good-or-bad rather than
  true-or-false / no immediate or ultimate test / every attempt leaves an irreversible
  trace / essentially unique

---

## 7. Failure modes — self-check while running the skill

| Failure mode | Signal | Response |
|---|---|---|
| **Modelling becomes the goal** | Elaborate diagram, no interventions | Move to stage 3 immediately. The map is not the deliverable |
| **Analysis paralysis** | "Everything is connected" so no intervention point gets chosen | Force a verdict using the §2.5 ranking |
| **Innovation theatre** | Process is performed, risky interventions are avoided | Check whether only #12–#10 interventions remain |
| **Empathy as formality** | Stage 2 ends as information gathering | Judge by whether the diagram changed (§3.5) |
| **Justifying the status quo** | Used to support a conclusion already reached | Warn if no intervention is unfavourable to the Owner (§3.3) |
| **Residual linear thinking** | A list of causes with no loop | Fail the §2.6 completion check |
| **Immediate evaluation** | Success declared on the post-intervention metric alone | Verify the observation window (§5.1) |

---

## 8. Conversation rules

- **One turn = one topic.** The user makes one judgement at a time; that is not the same
  as one question per turn. Bundle sub-items of the same topic.
- **Ask multiple-choice questions with the AskUserQuestion tool**, up to four at once.
  Never lay them out as a Markdown list.
- Never re-ask what the user already provided — fill in the blanks only.
- For diagrams, **draw a draft first and take corrections.** Never hand over an empty template.
- At the end of each stage, briefly read back what has been established and confirm.
- Completion checks (§2.6 / §3.5 / §4.5) are **repeated until they pass.** Do not wave
  them through.
- Never dump the tables in this reference at the user. Fold only what you need into prose.
- Conduct the entire conversation and the deliverable in the user's own language.
