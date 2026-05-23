# Phase 0 — Research

**Goal:** Gather the information needed to make all design decisions before any spec or code is written. Phase 0 exits when all 6 open questions are resolved and two reference documents are written.

**User value:** Avoids design rework during engine build. Every spec written in Phase 1 will trace its decisions back to research findings from this phase.

---

## Scope

### In Scope
- Parse the Dominions 6 manual for fatigue, morale, and combat precision mechanics
- Web research on stat budgeting, automated combat balancing, skill design, and tournament formats
- Resolve all 6 open design questions using research findings
- Write two reference documents that Phase 1 specs will cite

### Out of Scope
- Writing any Phase 1 spec documents
- Writing any C# code
- Designing individual characters or skills
- UI, Unity, or visual design

---

## Files to Read Before Starting

| File | Why |
|---|---|
| `PRD.md` | Source of truth for all 6 open questions and Phase 0 task definitions |
| `.agent/references/Dom6manual.pdf` | Primary research material for fatigue/morale/combat mechanics |

---

## Output Files

| File | Description |
|---|---|
| `docs/references/dominions6_mechanics.md` | Extracted Dom6 mechanics relevant to ChmoxoGame |
| `docs/references/balancing_research.md` | Web research findings on stat budgets, automation balancing, skill design |
| `docs/open_questions_resolved.md` | Decision record: each open question with chosen answer and reasoning |

---

## Tasks

### Task 1 — Create docs directory structure

Create the output directories so all subsequent tasks have a target path.

```
docs/
└── references/
```

**Acceptance:** `docs/` and `docs/references/` directories exist. All three output files can be created at their specified paths without error.

---

### Task 2 — Parse Dom6 manual: fatigue system

Read `.agent/references/Dom6manual.pdf`. Extract everything about fatigue:
- How fatigue accumulates (per action, per round, flat, scaling)
- What penalties fatigue applies (attack, defense, damage, other)
- Whether fatigue has a cap or overflow behavior
- How fatigue resets (end of battle, end of round, never)
- Any stat that resists or reduces fatigue gain

Write findings to `docs/references/dominions6_mechanics.md` under section `## Fatigue`.

**Acceptance:** Section contains: accumulation rule, at least one penalty formula or table, reset rule, and any stat interaction. Mark any value that could not be confirmed from the manual.

---

### Task 3 — Parse Dom6 manual: morale system

From the same PDF, extract morale mechanics:
- What triggers morale loss (hits received, consecutive losses, low HP, etc.)
- Magnitude of each trigger
- What morale collapse means mechanically (rout, surrender, death)
- Whether morale recovers mid-battle and under what conditions
- Stat interactions with morale

Write findings to `docs/references/dominions6_mechanics.md` under section `## Morale`.

**Acceptance:** Section covers: triggers with magnitudes, collapse behavior, recovery rules (or explicit "no recovery"), stat interaction.

---

### Task 4 — Parse Dom6 manual: combat precision and attack resolution

From the same PDF, extract combat resolution mechanics:
- How attack rolls are calculated (base + modifiers)
- What "precision" stat controls (hit chance formula or table)
- How defense/evasion interacts with attack
- Damage calculation: base, modifiers, floor behavior
- Any critical hit, miss, or glancing blow rules

Write findings to `docs/references/dominions6_mechanics.md` under section `## Combat Resolution`.

**Acceptance:** Section contains: attack roll formula or description, precision/defense interaction, damage formula or range, any special roll outcomes.

---

### Task 5 — Parse Dom6 manual: stat ranges and budget

From the same PDF, extract:
- What stat values typical units have (low, average, high ranges)
- Whether the game uses a point-buy or fixed-budget approach for unit design
- How outlier stats are handled (diminishing returns, hard caps, etc.)

Write findings to `docs/references/dominions6_mechanics.md` under section `## Stat Ranges and Budget`.

**Acceptance:** Section includes concrete stat value examples from at least 3 unit types. Notes any budget or cap mechanic.

---

### Task 6 — Web research: stat budget methodology for turn-based games

Research how other turn-based games approach stat balancing for automated combat:
- Point-buy budget caps vs. free-form design
- How to prevent a single dominant stat from trivializing all outcomes
- Recommendations for total stat budget given 6 stats and a 1–20 range
- Published formulas or heuristics (e.g., combat rating, power score)

Sources to consider: game design blogs, GDC talks, tabletop RPG design articles, roguelike design wikis.

Write findings to `docs/references/balancing_research.md` under section `## Stat Budget Methodology`.

**Acceptance:** Section contains at least one concrete budget recommendation (e.g., "total ≤ N across all stats") with source attribution.

---

### Task 7 — Web research: balancing automated combat simulators

Research how games that run combat without player input handle balance:
- How to ensure stat-weighted outcomes without making results deterministic
- Dice variance vs. stat gap: what ratios keep upsets rare but possible
- Fatigue and morale as balancing knobs: what tuning levers are available
- Any published simulation test methodologies (e.g., run N matches, measure win-rate vs. stat delta)

Write findings to `docs/references/balancing_research.md` under section `## Automated Combat Balance`.

**Acceptance:** Section includes at least one dice/stat ratio recommendation and one testing methodology recommendation.

---

### Task 8 — Web research: passive and active skill design

Research skill system design for competitive automated games:
- How to scope passive skills to avoid dominant strategies
- Trigger condition design for active skills: time-based, threshold-based, counter-based
- Whether max-uses constraints are standard practice
- How to categorize skill power so roster balance is auditable

Write findings to `docs/references/balancing_research.md` under section `## Skill Design`.

**Acceptance:** Section includes: passive scoping guidance, active trigger categories, power-tier classification approach.

---

### Task 9 — Web research: Swiss tournament format edge cases

Research Swiss pairing algorithm specifics:
- Standard tiebreaker methods (Buchholz, Sonnewick, head-to-head, damage dealt)
- How many rounds a 16-player Swiss needs to produce clear 3W/3L cutoffs
- Standard practice for handling odd numbers of players (bye rules)
- Whether bracket seeding from Swiss finish typically separates same-group players

Write findings to `docs/references/balancing_research.md` under section `## Tournament Format`.

**Acceptance:** Section names at least two tiebreaker methods with trade-offs, confirms round count math for 16 players, addresses same-group separation question.

---

### Task 10 — Resolve open questions

Using research from Tasks 2–9, write `docs/open_questions_resolved.md`. Address each question with:
- **Decision:** the chosen answer
- **Reasoning:** 1–3 sentences citing specific research findings
- **Impact on specs:** which Phase 1 document this decision affects

The 6 questions to resolve:

1. **Stat budget cap:** Should total stat budget be capped per character?
2. **Skill uniqueness:** Can two characters share the same skill, or are all 64 unique?
3. **Group stage tiebreaker:** Rule when >8 characters reach 3 wins in one group.
4. **Bracket separation:** Should group winners be separated in the playoff bracket?
5. **Initial group seeding:** Random or designed seeding?
6. **Stat value range:** Confirm 1–20 per stat; lock the total budget baseline.

**Acceptance:** All 6 questions have a `Decision` entry. No question left as "TBD" — if research is inconclusive, make a reasoned call and flag it as provisional.

---

## Validation — Phase 0 Complete Checklist

**Output files exist:**
- [ ] `docs/references/dominions6_mechanics.md` exists with sections: Fatigue, Morale, Combat Resolution, Stat Ranges and Budget
- [ ] `docs/references/balancing_research.md` exists with sections: Stat Budget Methodology, Automated Combat Balance, Skill Design, Tournament Format
- [ ] `docs/open_questions_resolved.md` exists with all 6 questions answered

**Content quality — Dom6 mechanics (Tasks 2–5):**
- [ ] Fatigue section: accumulation rule present, at least one penalty formula or table, reset rule, stat interaction noted
- [ ] Morale section: triggers with magnitudes, collapse behavior, recovery rules (or explicit "no recovery"), stat interaction
- [ ] Combat Resolution section: attack roll formula or description, precision/defense interaction, damage formula or range, special roll outcomes
- [ ] Stat Ranges section: concrete stat examples from at least 3 unit types, any budget or cap mechanic noted

**Content quality — balancing research (Tasks 6–9):**
- [ ] Stat Budget Methodology: at least one concrete budget recommendation with source attribution
- [ ] Automated Combat Balance: at least one dice/stat ratio recommendation and one testing methodology
- [ ] Skill Design: passive scoping guidance, active trigger categories, power-tier classification approach
- [ ] Tournament Format: at least two tiebreaker methods with trade-offs, round count math for 16 players, same-group separation addressed

**Open questions (Task 10):**
- [ ] All 6 questions have a `Decision` entry
- [ ] No question is left as TBD
- [ ] Every decision cites a specific section from one of the two reference docs (format: `docs/references/<file>.md § <Section>`)

---

## Risks and Assumptions

| Risk | Mitigation |
|---|---|
| Dom6 manual does not contain exact formulas — only descriptive text | Extract closest approximation; mark as "estimated from description"; flag for designer review |
| Dom6 combat system is too different from ChmoxoGame's D&D-style to be directly applicable | Extract principles (knobs and philosophy) rather than numbers; use research as inspiration not prescription |
| Web research returns conflicting recommendations | Document the conflict; pick the recommendation that best fits ChmoxoGame's design principles (stats matter more than luck) |
| More than one valid answer exists for a tiebreaker or seeding question | Pick the simplest implementable option; record alternatives in the decision doc |

---

## Dependencies

- Dom6 manual must be readable at `.agent/references/Dom6manual.pdf` — confirmed present.
- No code dependencies. All tasks produce Markdown documents only.
- Tasks 2–5 can run in parallel (all read the same PDF, write to different sections).
- Tasks 6–9 can run in parallel (independent web research topics).
- Task 10 depends on Tasks 2–9 completing.
