# ChmoxoGame — Open Questions Resolved

All 6 open questions from `PRD.md § 15. Open Questions` are resolved below.
Each entry follows: **Decision → Reasoning → Impact on specs**.

---

## Q1 — Stat Budget Cap

> Should total stat budget be capped per character to enforce balance parity?

**Decision:** Yes. Total stat budget is capped at **60 points** across all six stats. Per-stat hard cap is **16** (stats run 1–20 but no character may start above 16 in any single stat).

**Reasoning:** The 60-point total is well-calibrated against published point-buy systems: D&D 5e implies a ~75-point total across six stats on a scale centred at 10, but ChmoxoGame stats feed directly into combat modifiers every round (not only skill checks), warranting a tighter budget. The per-stat cap of 16 prevents single-stat trivialisation — `docs/references/balancing_research.md § Stat Budget Methodology` recommends this combination explicitly, citing Pathfinder 2e's diminishing-returns design above stat 18. Without the cap, a character with Agility 20 and all others at floor gains a +5 modifier vs. a +0 baseline, shifting per-roll hit probability by ~25 percentage points and becoming the dominant archetype (`docs/references/balancing_research.md § Automated Combat Balance`).

**Impact on specs:** `docs/stat_system.md` — must define the 60-point budget rule, the 16-cap, and a power-score sanity check (sum of all six floor((stat-10)/2) modifiers must not exceed +6 for any character).

---

## Q2 — Skill Uniqueness

> Can two characters share the same skill, or are all 64 skills unique?

**Decision:** Skills **may be shared** between characters. A minimum of **40 distinct skills** is the design target for the 64-character roster.

**Reasoning:** Requiring 64 unique skills creates an unsustainable design and balance burden. The skill power-tier framework in `docs/references/balancing_research.md § Skill Design` classifies skills by empirical win-rate delta (S/A/B/C), which is more tractable over a catalogue of ~40 skills than over 64. Shared skills are acceptable when the two characters have meaningfully different stat distributions — the same skill fires in different matchup contexts, producing different outcomes and maintaining character identity without requiring a fully unique skill list. Character distinctiveness comes from the stat profile first; the skill amplifies it.

**Impact on specs:** `docs/skill_system.md` — must note the 40-skill minimum target and the constraint that shared skills should appear on characters with non-overlapping stat archetypes (to prevent duplicate gameplay patterns).

---

## Q3 — Group Stage Tiebreaker

> Rule when more than 8 characters in a group reach 3 wins.

**Decision:** Apply the following tiebreaker chain in order:
1. **Head-to-head result** — if the tied characters faced each other in the group stage, the winner advances.
2. **Buchholz Cut 1 (Median-Buchholz)** — sum of all opponents' final win totals, dropping the single lowest opponent score. Higher total wins the tiebreak.
3. **Total damage dealt** — cumulative damage output across all group stage matches. Higher total wins.

**Reasoning:** Head-to-head is the most legible tiebreaker and directly relevant to competitive outcome. Buchholz Cut 1 (rather than raw Buchholz) reduces distortion from uneven early-round pairings, as documented in `docs/references/balancing_research.md § Tournament Format`. Buchholz is the FIDE standard for Swiss tie-breaking and has the best robustness across field sizes. Total damage dealt is added as a game-specific third criterion that rewards aggressive play and fits the simulation context — it is always available and never produces a true tie. Sonneborn-Berger was considered but rejected as better suited for round-robins where all opponents are faced directly (`docs/references/balancing_research.md § Tournament Format`).

**Impact on specs:** `docs/tournament_rules.md` — must specify all three tiebreaker criteria and their evaluation order, plus how damage is accumulated across a match (sum of all rounds, not just the final blow).

---

## Q4 — Playoff Bracket Separation

> Should group winners be bracket-separated to prevent same-group rematches early in playoffs?

**Decision:** Yes. The top-32 playoff bracket is seeded so that players from the same group **cannot meet before the quarterfinals**.

**Reasoning:** `docs/references/balancing_research.md § Tournament Format` confirms this is standard practice: "seed the #1 finisher from each group into different quadrants of the bracket." For ChmoxoGame, there are 4 groups × 8 advancers = 32 players, with the bracket split into 4 quadrants of 8. Each quadrant is filled by finishers from one group (ranked 1st–8th within that group by Swiss standing + tiebreakers). This means two players from the same group can only meet in the quarterfinals or later — exactly matching the competitive expectation that group stage outcomes are not simply replayed in round 1 of playoffs.

**Impact on specs:** `docs/tournament_rules.md` — must define the seeding algorithm: group rank → bracket quadrant assignment. Quadrant 1 = group A finishers, Quadrant 2 = group B, etc., ordered by Swiss standing within each quadrant.

---

## Q5 — Initial Group Seeding

> Random or designed seeding into the 4 groups?

**Decision:** **Constrained random seeding.** Groups are seeded randomly with one constraint: no more than 2 characters sharing the same archetype label may be placed in the same group.

**Reasoning:** Fully random seeding is defensible and keeps the process automated (no manual intervention as the roster evolves), but without any constraint it risks placing all high-Strength "Striker" archetypes in one group and all defensive "Ironwall" archetypes in another — distorting group difficulty and reducing narrative variety. The archetype constraint is lightweight: it can be enforced during the seeding shuffle without requiring stat analysis. `docs/references/balancing_research.md § Automated Combat Balance` recommends testing across archetype archetypes (glass cannon, tank, marathon fighter) — the group constraint ensures each group has this variety as a baseline. Fully designed seeding was rejected because it requires ongoing human maintenance as the 64-character roster is balanced and revised.

**Impact on specs:** `docs/tournament_rules.md` — must specify the seeding algorithm: random shuffle with retry if any group exceeds 2 characters of the same archetype label. The archetype label field on each character is the only input needed.

---

## Q6 — Stat Value Range and Budget Baseline

> Confirm 1–20 per stat; lock the total budget baseline.

**Decision:** Stats run **1–20 per stat**. Total budget is locked at **60 points**. Per-stat cap is **16**. These three numbers are the canonical baseline.

**Reasoning:** The 1–20 scale maps cleanly to D&D's modifier formula `floor((stat-10)/2)`, producing modifiers from −4 (stat 1) to +5 (stat 20). At the 60-point budget with six stats the average is exactly 10, giving +0 modifier at baseline — a natural anchor. `docs/references/balancing_research.md § Stat Budget Methodology` confirms 60 is well-grounded relative to D&D/Pathfinder calibration. The per-stat cap of 16 (modifier +3) keeps the maximum raw modifier contribution of any single stat at +3, so a maximum-budget character with one stat at 16 and the rest distributed has no runaway modifier. `docs/references/dominions6_mechanics.md § Stat Ranges and Budget` shows that in Dom6 most combat-relevant stats (Att, Def, Str) cluster in the 8–15 range across all unit tiers, confirming the 1–20 scale with a practical ceiling around 15–16 is consistent with the reference system's balance.

**Impact on specs:** `docs/stat_system.md` — the stat range, budget cap, per-stat cap, modifier formula, and power-score check all come from this decision. This is the foundational decision all other Phase 1 specs depend on.

---

## Summary Table

| # | Question | Decision | Key Source |
|---|----------|----------|------------|
| 1 | Stat budget cap? | Yes — 60 total, 16 per stat | `balancing_research.md § Stat Budget Methodology` |
| 2 | Skills unique? | Shared allowed — target 40 distinct | `balancing_research.md § Skill Design` |
| 3 | Group tiebreaker | Head-to-head → Buchholz Cut 1 → Damage dealt | `balancing_research.md § Tournament Format` |
| 4 | Bracket separation? | Yes — same-group players in separate quadrants | `balancing_research.md § Tournament Format` |
| 5 | Group seeding? | Constrained random (≤2 same archetype per group) | `balancing_research.md § Automated Combat Balance` |
| 6 | Stat range? | 1–20 per stat; budget 60; cap 16 | `balancing_research.md § Stat Budget Methodology` + `dominions6_mechanics.md § Stat Ranges and Budget` |
