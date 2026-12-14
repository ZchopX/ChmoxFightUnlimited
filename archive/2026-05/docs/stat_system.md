# Stat System Specification

**Version:** 1.0  
**Phase:** 1 — Design Finalization  
**Source decisions:** `docs/open_questions_resolved.md` Q1, Q6  
**Depends on:** PRD.md §4, §5

---

## 1. Stat Definitions

All six stats for every character:

| Stat | Type | Role in combat |
|------|------|----------------|
| `hp` | flat pool | Eliminated at 0; does not use the modifier formula |
| `strength` | modifier stat | Attack power and damage roll bonus |
| `agility` | modifier stat | Initiative — determines who acts first each round |
| `balance` | modifier stat | Stability (clash defence roll), fatigue gain reduction |
| `morale` | flat pool | Surrender resistance pool; degrades during combat; character auto-concedes at 0 |
| `fatigue_rate` | direct integer | Base fatigue points gained per round before balance reduction |

**Type distinctions:**
- `hp` and `morale` are **flat pools** — they function as raw integer values, not inputs to the modifier formula. Their budget points have direct mechanical meaning (1 point = 1 HP or 1 morale point).
- `strength`, `agility`, and `balance` are **modifier stats** — their raw values feed into the modifier formula to produce combat roll bonuses.
- `fatigue_rate` is a **direct integer** — it is not a modifier stat. Its value is used directly in the effective fatigue gain calculation without applying the modifier formula.

---

## 2. Stat Ranges and Budget

```
Stat range (each stat):   1–20
Total budget:             60 points across all six stats
Per-stat hard cap:        16 (at character creation)
```

**Budget anchor:** With 6 stats and a 60-point total, the average stat value is exactly 10. A character with all six stats at 10 has +0 modifier on all three modifier stats — the natural baseline. Every point moved above 10 on a modifier stat costs the same as moving another stat below 10, keeping the baseline modifier sum near zero.

**Per-stat cap rationale:** The cap of 16 limits any single modifier stat to a maximum modifier of +3. This prevents any single-stat configuration from dominating: a character with `strength` 16 gains +3 on attack rolls — meaningful but not overwhelming — while remaining within the 60-point total alongside other stats.

**Over-cap note:** Stats may temporarily exceed 16 during a match if a skill effect temporarily raises a stat. The modifier formula applies normally at any value; the 16 cap is a character-creation constraint only.

---

## 3. Modifier Formula

```
modifier = floor((stat - 10) / 2)
```

Full modifier table:

| Stat value | Modifier |
|------------|----------|
| 1          | −5       |
| 2–3        | −4       |
| 4–5        | −3       |
| 6–7        | −2       |
| 8–9        | −1       |
| 10–11      | 0        |
| 12–13      | +1       |
| 14–15      | +2       |
| 16         | +3       |
| 17–18      | +3       |
| 19         | +4       |
| 20         | +5       |

Values 17–20 are forbidden by the per-stat cap at character creation but are shown for completeness. A skill that temporarily adds +2 to `strength` on a character with `strength` 16 produces `modifier = floor((18-10)/2) = +4`. The formula applies without restriction during play.

---

## 4. Derived Stats

All game formulas derive their inputs from the six base stats using these expressions:

```
strength_modifier      = floor((strength - 10) / 2)
agility_modifier       = floor((agility - 10) / 2)
balance_modifier       = floor((balance - 10) / 2)

initiative_modifier    = agility_modifier
                         (compared each round to determine acting order)

fatigue_reduction      = floor(balance / 5)
                         (points by which balance reduces per-round fatigue gain)

effective_fatigue_gain = max(0, fatigue_rate − floor(balance / 5))
                         (net fatigue gained at the start of each round; minimum 0)
```

**Zero net fatigue:** `effective_fatigue_gain` reaches 0 when `floor(balance / 5) ≥ fatigue_rate`. This is a valid, non-negative outcome — a high-balance character may generate zero net fatigue per round. Fatigue from absorbed clashes (+5 per absorbed clash) still applies on top of the round gain, regardless of `effective_fatigue_gain`.

---

## 5. HP Range Guidance

HP is part of the 60-point budget but does not use the modifier formula. It is a flat pool: 1 budget point = 1 HP.

**Recommended designer range for the 64-character roster: 20–50 HP.**

- Below 20 HP: characters become vulnerable to single-round elimination, producing degenerate match lengths.
- Above 50 HP: matches extend significantly; adjust fatigue values accordingly for long-match archetypes.

This range is designer guidance, not a hard engine constraint. The engine accepts any positive integer HP value within the 60-point budget.

---

## 6. Power-Score Sanity Check

```
power_score = floor((strength - 10) / 2)
            + floor((agility - 10) / 2)
            + floor((balance - 10) / 2)
```

**Flag threshold:** Any character with `power_score > +6` should be submitted for balance review before inclusion in the tournament roster.

**Why three modifier stats only:** Applying the modifier formula to pool stats (`hp`, `morale`, `fatigue_rate`) would produce a figure that largely cancels itself out under a fixed budget. Under a 60-point total with six stats, every point moved into a modifier stat necessarily comes from another stat. Pool stat modifiers trend toward zero across the budget. The three-modifier-stat sum is the meaningful combat signal: it measures the combined bonus advantage on attack rolls, initiative, and defence rolls directly.

**Maximum achievable power score:** A character with `strength` 16, `agility` 16, `balance` 16 (48 of 60 points) and the remaining 12 points across `hp`, `morale`, and `fatigue_rate` achieves a power score of `+3 + +3 + +3 = +9`. The +6 flag catches these high-ceiling configurations without blocking balanced trade-off builds (e.g., `strength` 14 / `agility` 14 / `balance` 12 = power score +2+2+1 = +5, which is within threshold).

---

## References

- `docs/open_questions_resolved.md` Q1 (stat budget cap), Q6 (stat range, budget, cap)
- `docs/references/balancing_research.md § Stat Budget Methodology`
- `docs/references/dominions6_mechanics.md § Stat Ranges and Budget`
- PRD.md §4 (Character Schema), §5 (Stat System)
