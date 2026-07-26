# Deliverable templates

- **§0** Writing rules (all deliverables)
- **§1** New analysis report (Markdown) — after stages 1–3
- **§2** Re-observation report (Markdown) — after stage 4, **replaces a section** of §1
- **§3** Diagram rules and review checklist
- **§4** Interactive HTML guide
- **§5** File naming

---

## 0. Writing rules (mandatory)

The deliverable is a document **the user reads alone later and acts on.** It is not a paper.

**Do not write**
- Academic register: "it can be said that", "it is none other than", "shall be recorded as"
- Translationese: "this analysis", "the aforementioned", "with respect to", "in regard to"
- "Critical", "essential", "fundamental" attached without evidence
- Theory terms with no gloss — expand things like *exposure*, *framing*, *satisficing*
  in parentheses on first use

**Do write**
- Short sentences. One idea per sentence.
- Subheadings as **questions**: "What is happening?", "Why hasn't this been fixed?"
- Conclusion first, evidence after
- **Quote the user's actual words.** Don't flatten them into a summary.

**Length**: tables and diagrams carry the weight. Prose paragraphs stay under 3 lines.

---

## 1. New analysis report (Markdown)

File: `results/systemic-design/<topic-slug>.md`

````markdown
# <Topic> — systemic analysis

<!-- Summary card: this alone should be enough to act on -->

|  | |
|---|---|
| **What's the problem** | <one sentence> |
| **Where's the real cause** | <one sentence. Structure, not symptom> |
| **What to do** | ① <> ② <> ③ <> |
| **When to check again** | <YYYY-MM-DD> |
| **What counts as done** | <stop criterion> |

<sub><YYYY-MM-DD> · cycle 1 · <solo | collaborative> · next check <YYYY-MM-DD></sub>

> ⚠️ **Limits of this analysis** — *(keep only what applies; delete the section otherwise)*
> - **Solo analysis + other stakeholders exist**: their perspectives are **estimates**.
>   Verify before executing.
> - **Solo analysis + the user is the only actor**: no estimation problem. But
>   **observation depends on memory.**
> - **Why this differs from the source theory**: Ryan (2014) assumes several people
>   working together.

---

## 1. What's the problem

### 1.1 What happens

| | |
|---|---|
| Symptom | <the user's own words> |
| Frequency / severity | |
| Where it occurs | |

### 1.2 What's the pattern

| Pattern | Applies | Meaning |
|---|---|---|
| Repeats | | Same frequency, ongoing |
| Worsens | | Getting worse over time |
| Oscillates | | Better, then worse |
| Balloon effect | | Block one place, it bursts elsewhere |

### 1.3 What's been tried

| Attempt | Result | Leverage tier |
|---|---|---|
| | | |

<!-- If nothing was tried, state "no structural intervention" explicitly. That is itself
     important information -->

### 1.4 Scope

| Can change | Cannot change (constraints) |
|---|---|
| | |

---

## 2. How the analysis went

<!-- This section is what makes the conclusion trustworthy. Always keep the wrong
     hypotheses -->

| # | Initial thought | How it was checked | Result |
|---|---|---|---|
| 1 | | | ✅ held / ❌ rejected / 🔧 revised |
| 2 | | | |

**If no hypothesis was rejected, the analysis is thin.** A stage 1 diagram that survived
stage 2 untouched means the checking was formal.

---

## 3. Causal map

### 3.1 Element glossary

<!-- Know what the nodes mean before seeing the diagram -->

| Symbol | Element | Meaning |
|---|---|---|
| `G` | | |
| `H` | | |

### 3.2 Full structure

```mermaid
flowchart LR
    %% Follow §3 rules. 12 nodes max, colour-coded by loop intent
    classDef intended fill:#e8f4ea,stroke:#2f7d4f,color:#14532d
    classDef unintended fill:#fdecec,stroke:#c0392b,color:#7f1d1d
    classDef dead fill:#f1f1f4,stroke:#9aa0a6,color:#5f6368,stroke-dasharray:4 3

    A[Element A] -->|+| B[Element B]
    B -->|+| C[Element C]
    C -.->|+ ⏱| A

    class A,B intended
    class C unintended
```

**How to read**: `+` same direction (one rises, so does the other) · `−` opposite ·
dotted `⏱` there's a lag
**Colours**: 🟩 intended · 🟥 unintended · ⬜ not turning

### 3.3 Loops — intended and not

<!-- This split is the crux. People cannot see a loop they intended as "the problem" -->

#### 🟩 Intended loops — running on purpose

| ID | Path | For what | What it actually produces |
|---|---|---|---|
| R? | | | |

> This loop **rewards itself.** So it never stops, and it never becomes a suspected cause.
> The problem's real engine is often here.

#### 🟥 Unintended loops — byproducts

| ID | Path | Derived from | Symptom |
|---|---|---|---|
| R?/B? | | | |

#### ⬜ Paths that aren't turning

| ID | Path | Why it doesn't turn |
|---|---|---|
| B? | | |

### 3.4 Core loop, zoomed in

<!-- When the full diagram is busy, draw the heart of the problem separately -->

```mermaid
flowchart LR
```

**One-line summary**: <what this loop does>

### 3.5 Diagram review

| Item | Result |
|---|---|
| 12 nodes or fewer | ✅/❌ |
| Labels 15 characters or fewer | ✅/❌ |
| No duplicated concepts | ✅/❌ |
| No unconnected nodes | ✅/❌ |
| Edge crossings minimised (loop nodes declared consecutively) | ✅/❌ |
| Colour classes applied per loop | ✅/❌ |
| Delay links shown dotted with `⏱` | ✅/❌ |
| Loops traceable from the §3.3 tables alone | ✅/❌ |

---

## 4. Why it got this way

### 4.1 Match against known patterns

| Pattern | Applies | Evidence | What this pattern prescribes |
|---|---|---|---|
| Shifting the burden | | | Reduce quick-fix dependence, invest in fundamental capability |
| Limits to growth | | | Stop pushing growth — **release the constraint** |
| Fixes that fail | | | Map second-order effects up front |
| Drifting goals | | | Anchor the goal to an external standard |

### 4.2 How people see this situation

<!-- For a solo problem, use "selves across time". They genuinely optimise for different things -->

| Who | What problem is this to them | What they're optimising | Links they own |
|---|---|---|---|
| | | | |

**Where they don't line up**: <which perspective can't see which>

### 4.3 Definition of this system (CATWOE)

> **One-line definition**: a system to do <X> by means of <Y> in order to achieve <Z>

| | | |
|---|---|---|
| **C** | Who receives the outcome | <beneficiary / **victim**> |
| **A** | Who actually does it | |
| **T** | What becomes what | <input> → <output> **+ <byproduct>** |
| **W** | The premise that makes it make sense | ← this is what holds the system up |
| **O** | Who can stop it | |
| **E** | What can't be changed | |

### 4.4 Where to intervene

<!-- Lower number = weaker effect. Clustering at 12–10 needs review -->

| Candidate | Leverage # | Tier | Link targeted | Authority |
|---|---|---|---|---|
| | | parameter/feedback/design/intent | | yes/partial/no |

**Tier spread**: parameter <N> · feedback <N> · design <N> · intent <N>
<!-- If clustered at the bottom (12–10), re-check whether #6 (information flows) and
     #5 (rules) were missed -->

---

## 5. What to do

### 5.1 Actions

<!-- Repeat per intervention. The user should be able to act from this card alone -->

#### ① <Title>

**In one line**: <what changes, and how>

| | |
|---|---|
| Leverage | #<N> <name> · <tier> |
| What it changes structurally | `<link>` — <how> |
| Why it works | |
| How long to watch | <N> weeks |
| What to judge by | <metric> |
| How to verify | |

⚠️ **Expected side effects**: <>
🙅 **Whose perspective it ignores**: <who> — <how they'll react>

### 5.2 Why this combination

| Check | Result |
|---|---|
| Two or more leverage tiers | ✅/❌ |
| Burden not concentrated on one party | ✅/❌ |
| **At least one intervention unfavourable to the decision-maker** | ✅/❌ ← if none, this analysis justifies the status quo |

### 5.3 Order

| Rank | Intervention | Effect | Feasibility | Reason |
|---|---|---|---|---|
| 1 | | high/med/low | high/med/low | |

**Keep this one even if everything else collapses**: <the cheapest, most reversible one>

### 5.4 Side effects, collected

| Intervention | What could get worse | How you'd notice |
|---|---|---|
| | | |

---

## 6. Next check

### 6.1 When and what to look at

- **Observation starts**: <YYYY-MM-DD>
- **Check again on**: <YYYY-MM-DD> ← after the expected lag of <N> weeks
- **How to resume**: `/systemic-design reobserve` + this file path

**Must check then**

| Item | Why |
|---|---|
| | |

<!-- Always include: "did the symptom drop because the activity itself dropped?" -->

### 6.2 What counts as done

| Criterion | Content |
|---|---|
| Satisficing | <good enough to stop. "Perfect" cannot be a criterion> |
| Resource | at most <N> cycles / <duration> |
| Stability | stop when two consecutive checks surface no new loops |

> Closing means **"we've done what we can with what we now understand,"** not "solved."
````

---

## 2. Re-observation report (Markdown)

**Do not create a new file.** Replace the `## 6. Next check` section of §1 with the
following, and update the summary card and cycle number.

````markdown
## 6. Checked again (cycle <N> · <YYYY-MM-DD>)

|  | |
|---|---|
| **What improved** | |
| **What got worse instead** | |
| **What's new** | |
| **Verdict** | <complete / redesign intervention / recheck perspectives / start over> |

### 6.1 Was the window long enough

<N> weeks elapsed / expected lag <N> weeks → **sufficient / insufficient**
<!-- If insufficient, mark the verdict as provisional -->

### 6.2 What was actually done

| Planned | Actually done | Difference |
|---|---|---|

### 6.3 Effects and side effects

| Type | Target | Change |
|---|---|---|
| Intended effect | | |
| **What got worse instead** | | |
| Unanticipated change | | |

### 6.4 Did new loops appear

| Check question | Result |
|---|---|
| Did a path back into the original cause appear | |
| Did anyone change their behaviour because of it | |
| Did the improvement borrow from somewhere else | |
| Did the problem move to a different tier | |
| **Did the symptom drop because the activity itself dropped** | |

**Newly confirmed loops**

| ID | Intent | Path | Where it came from |
|---|---|---|---|
| | 🟥 unintended | | <byproduct of intervention N> |

### 6.5 Updated diagram

```mermaid
flowchart LR
    %% Existing + new. Mark new nodes/links with the unintended class
```

**Review**: §3.5 checklist re-run — <pass/fail>

### 6.6 Verdict and next action

| | |
|---|---|
| Verdict | |
| Reasoning | |
| Next action | |
| Next check | <YYYY-MM-DD or none> |

<!-- On completion -->
> **Closed.** Not "solved" — we've done what we can with what we now understand.
> Satisficing criterion <> met / no new loops across <N> consecutive checks.
````

---

## 3. Diagram rules and review

### 3.1 Drawing rules

| Item | Rule | Why |
|---|---|---|
| **Node count** | **12 max.** Above that, split into a full view plus a zoomed core loop | Past 13, people cannot trace a loop |
| **Labels** | **15 characters max.** Break longer ones with `<br/>` | Big node boxes make arrows overlap |
| **Direction** | `LR` for 8 nodes or fewer, `TD` above that | Wide diagrams force horizontal scrolling |
| **Edge labels** | `+` and `−` only. Explanations go in tables | Long labels make lines collide |
| **Delays** | dotted + `⏱` (`-.->|+ ⏱|`) | Lag causes oscillation, so it must be visible |
| **Declaration order** | **Declare the nodes of one loop consecutively** | Mermaid lays out in declaration order. Scattered nodes create crossings |
| **Colour** | Three `classDef` classes, mandatory (below) | The intended/unintended split is the core of this method |

### 3.2 Colour definitions (copy verbatim)

```
classDef intended fill:#e8f4ea,stroke:#2f7d4f,color:#14532d
classDef unintended fill:#fdecec,stroke:#c0392b,color:#7f1d1d
classDef dead fill:#f1f1f4,stroke:#9aa0a6,color:#5f6368,stroke-dasharray:4 3
```

| Class | Use for |
|---|---|
| `intended` 🟩 | Nodes of loops the user runs on purpose |
| `unintended` 🟥 | Nodes of loops that arose as byproducts (the symptom lives here) |
| `dead` ⬜ | Paths that should be turning but aren't |

### 3.3 Review checklist (run every time you publish a diagram)

```
[ ] 12 nodes or fewer            → split into a zoomed view if over
[ ] Labels 15 characters or fewer → break with <br/> or shorten
[ ] No concept declared as two separate nodes
[ ] No node without a single connection
[ ] Loop nodes declared consecutively → reorder if not (prevents crossings)
[ ] All three classDef classes applied
[ ] Delay links dotted with ⏱
[ ] Loops traceable from the §3.3 tables alone, without the diagram
```

**Fix and re-publish anything that fails.** Record the result in the §3.5 table.

---

## 4. Interactive HTML guide

Load the `artifact-design` skill **first**, then deploy with the Artifact tool.

**Required composition**
1. **Summary card** — the §1 top table as the hero. This alone should be actionable
2. **Causal diagram** — `<pre class="mermaid">`. All §3 rules applied
3. **Loop toggles** — let the viewer show/hide 🟩 intended / 🟥 unintended / ⬜ dead paths.
   Viewing one at a time removes the overlap problem
4. **Leverage ranking visual** — vertical axis 12 (bottom) → 1 (top), coloured by tier.
   Candidates clustered at the bottom become instantly visible
5. **Perspective cards** — per actor. "What problem is this to them" + "what they're optimising"
6. **Intervention cards** — leverage badge + ⚠️ side effects + 🙅 ignored perspective +
   observation window
7. **Verification badges** — the three checks from §5.2
8. **Timeline** — by cycle. Completed ones show the verdict, upcoming ones just the date

**On re-observation**: call Artifact again with the same file path → same URL updated.
Overlay new loops in the `unintended` colour, add the cycle to the timeline, and
**keep the favicon unchanged.**

**Constraints**: no external CDN, fonts, or images (blocked by CSP). Inline all CSS/JS.
Support both light and dark themes.

---

## 5. File naming

| Deliverable | Path |
|---|---|
| Markdown | `results/systemic-design/<topic-slug>.md` |
| HTML source | Write to a scratch directory, then deploy. **Keep the path fixed** (re-observation updates the same path) |

Use kebab-case for `<topic-slug>`. **Never rename on re-observation** — the cycle history
has to accumulate in one file.
