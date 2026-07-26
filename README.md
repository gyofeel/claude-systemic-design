# systemic-design

An interview-driven skill for problems that keep coming back — the ones where every fix breaks something else.

You describe what's going on, and the skill maps it as a **feedback structure** instead of a list of causes. It draws the causal loops, ranks where intervening actually pays off, checks that map against how people really see the situation, and designs interventions that name the exact link they change. Then — and this is the part most methods skip — you call it back weeks later and it looks for what your fix quietly created.

> Language-agnostic: the skill's own prompts are written in English, but it analyzes and reports in whatever language you use.

## Why

- **Loops, not lists** — it refuses to pass stage 1 on a flat list of causes. If nothing feeds back, you're still thinking linearly, and it keeps asking until a closed path appears.
- **Leverage, ranked** — every intervention gets tagged with a Meadows number (#12 parameters → #1 paradigms). Tagging alone exposes the usual reflex of tweaking numbers when the rules were the problem.
- **The loop you meant to run** — it separates loops you drive **on purpose** from ones that showed up as byproducts. The intentional ones reward themselves, so you never suspect them. That's usually where the engine is.
- **Falsification is a required step** — stage 2 fails if the diagram didn't change. Empathy that only confirms your hypothesis was performed, not done.
- **The cycle actually closes** — a re-entry mode reads your earlier report and hunts for delayed side effects, new feedback loops, and whether the symptom dropped only because you did less of the activity.

## Pipeline

1. **Systemic framing** — behaviour pattern, past attempts, boundary → a causal loop diagram with delays marked, matched against eight system archetypes, leverage candidates numbered.
2. **Human-centred empathy** — who turns each link, what problem this is *to them*, where blame lands. CATWOE root definition. The stage 1 map gets rewritten.
3. **Intervention design** — two or more options per leverage point, spread across tiers, each carrying its second-order effects, the worldview it ignores, a verification method, and an expected delay.
4. **Re-observation** *(separate entry, weeks later)* — what improved, what got worse instead, which new loops appeared, and a verdict: close the cycle or go back to stage 3, 2, or 1.

Deliverable: a Markdown report or an interactive HTML artifact. Re-observation updates the same file, so the cycle history accumulates in one place.

## Install

In Claude Code:

```
/plugin marketplace add gyofeel/claude-systemic-design
/plugin install systemic-design@claude-systemic-design
```

## Usage

```
/systemic-design
```

Then, after you've actually run the intervention:

```
/systemic-design reobserve
```

...and give it the path to the report from last time.

## What's inside

```
skills/systemic-design/
├── SKILL.md
└── references/
    ├── method.md            # Meadows' 12 leverage points, CATWOE, 8 archetypes,
    │                        # Senge's laws, stage completion checks, failure modes
    └── output-templates.md  # Report skeletons + diagram rules and review checklist
```

## Background

Built on Alex J. Ryan's *A Framework for Systemic Design* (FormAkademisk, 2014), which formalises the merger of two lineages: systems thinking (Forrester → Senge → Checkland's Soft Systems Methodology → Meadows) and design thinking (Simon → Brown → Buchanan's wicked problems). The four-stage cycle is a practical compression of Ryan's six activities, cross-checked against the Systemic Design Toolkit (Jones, Van Ael, Ryan et al., RSD7, 2018).

The skill also carries the criticism: design thinking's tendency to preserve the status quo (Iskander, HBR 2018) and systems thinking's slide into buzzword modelling are both encoded as explicit failure checks. If no proposed intervention is unfavourable to whoever can stop the system, the skill says so.

## License

MIT — see [LICENSE](LICENSE).
