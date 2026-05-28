# Combat Mechanics Specification

**Version:** 1.0  
**Phase:** 1 — Design Finalization  
**Source decisions:** `docs/open_questions_resolved.md` Q1, Q6  
**Depends on:** `docs/stat_system.md`, PRD.md §6–§10

---

## 1. Match Structure

A **match** is a contest between two characters. A match consists of **rounds**. Each **round** consists of two **exchanges** (each character attacks once, in initiative order — first the higher-initiative character attacks, then roles reverse). A match ends when any end condition is met.

**End conditions (checked at the end of each exchange, then at end of each round, in this order):**

1. **HP elimination:** A character's `current_hp` reaches 0 → that character is eliminated; the other wins. Outcome: `hp_eliminated`.
2. **Morale collapse:** A character's `current_morale` reaches 0 → that character automatically concedes without a morale roll. Outcome: `morale_collapse`.
3. **Morale check failure:** A morale check fails → the conceding character loses. Outcome: `morale_check_failed`.
4. **Simultaneous HP 0:** Both characters reach `current_hp` ≤ 0 in the same round → draw. Both receive a match loss in tournament standing; neither advances. Outcome: `draw`.
5. **Simultaneous morale failure:** Both characters fail their morale check in the same round → draw, both receive a match loss. Outcome: `draw`.
6. **Round cap:** Match reaches **round 30** without a winner → sudden death resolution:
   - Character with higher `current_hp` wins. Outcome: `round_cap_hp`.
   - On exact HP tie: character with higher `current_morale` wins. Outcome: `round_cap_morale`.
   - On both ties: resolve with d2 (1 = Character A, 2 = Character B). Outcome: `round_cap_flip`.

The round 30 cap is mandatory — it prevents infinite match loops in the simulation. Matches that approach this cap are a signal that balance review is needed for the participating characters.

---

## 2. Initiative

At the **start of each round**, determine which character acts first in that round.

```
initiative_modifier = floor((agility - 10) / 2)

acting_first = character with the higher initiative_modifier
```

**Ties:** When both characters have the same `initiative_modifier`, resolve with a d2 (1 = Character A, 2 = Character B). Re-roll each tied round — the result is not carried forward to subsequent rounds.

**Dynamic initiative:** Initiative is recalculated at the start of every round. If a skill or status effect temporarily modifies `agility` during a round, it affects initiative in the next round it applies (it does not retroactively change the acting order within the round it was applied).

---

## 3. Clash Resolution

The acting character (attacker) launches one attack against the other character (defender).

### Step 1 — Roll attack power and stability

```
attack_power = d6 + strength_modifier(attacker) − fatigue_penalty(attacker)
stability    = d6 + balance_modifier(defender)
margin       = attack_power − stability
```

Where:
```
strength_modifier = floor((strength - 10) / 2)
balance_modifier  = floor((balance - 10) / 2)
fatigue_penalty   = floor(accumulated_fatigue / 10)
```

Fatigue penalty: −1 per 10 accumulated fatigue, rounded down. Derived from Dom6 mechanics adapted to d6 scale (see `docs/references/dominions6_mechanics.md § Fatigue § Penalties`). Fatigue penalises **attack power only** — it does not affect stability (defence) rolls.

**Minimum attack power:** The die roll (`d6`, minimum 1) always contributes. Modifiers and penalties can reduce the bonus to any negative value, but the die result stands. `attack_power` can be 0 or negative when modifiers and penalties outweigh the roll; the margin calculation is unaffected — a low attack_power simply makes absorbed outcomes more likely.

### Step 2 — Determine outcome by margin

| Margin | Outcome | Effect |
|--------|---------|--------|
| ≥ 4 | **Clean hit** | Full damage roll; defender `current_morale` − 1 |
| 1–3 | **Glancing hit** | Half damage roll (round down, minimum 1); no morale change |
| ≤ 0 | **Absorbed** | No damage roll; attacker gains +5 fatigue immediately; defender takes exactly 1 damage |

**Minimum damage:** No outcome deals 0 damage. Absorbed clashes deal a fixed 1 damage. Clean and glancing hits apply `max(1, damage)` (see §4).

---

## 4. Damage Roll

On a **clean hit** or **glancing hit**:

```
damage_roll  = d6 + strength_modifier(attacker)
damage_roll  = max(1, damage_roll)
```

**Clean hit — apply full:**
```
final_damage = damage_roll
```

**Glancing hit — apply halved:**
```
final_damage = max(1, floor(damage_roll / 2))
```

**Absorbed clash — fixed:**
```
final_damage = 1    (no roll; no modifier; no halving)
```

**Apply to defender:**
```
defender.current_hp = defender.current_hp − final_damage
```

`current_hp` can reach 0 or go negative (if damage exceeds remaining HP). Check HP elimination condition (§1) immediately after applying damage.

---

## 5. Fatigue

### Accumulation

Fatigue accumulates within a match and never decreases passively.

**Per-round accumulation (applied at the END of each round, during step 7 of the exchange sequence):**
```
effective_fatigue_gain = max(0, fatigue_rate − floor(balance / 5))
accumulated_fatigue   += effective_fatigue_gain
```

Round-gain fatigue is applied after both exchanges complete. It therefore takes effect from the **next round** onward — characters begin round 1 with 0 accumulated fatigue regardless of their `fatigue_rate`.

**Absorbed clash penalty (applied immediately when the attacker's clash is absorbed, mid-exchange):**
```
accumulated_fatigue(attacker) += 5
```

This +5 fires at the moment of the absorbed outcome during step 2. Because it is immediate, it affects the `fatigue_penalty` for any subsequent clash in the same round (e.g., if character A's clash is absorbed in exchange 1, character A's `fatigue_penalty` is already +5 higher when they next attack).

### Design decision — fatigue never drains passively

The PRD describes a two-step model: (1) gain `fatigue_rate` per round, then (2) recover `floor(balance/5)` per round. This spec collapses those two steps into a single `effective_fatigue_gain`. The two models are equivalent only when `fatigue_rate ≥ floor(balance/5)`.

When `floor(balance/5) > fatigue_rate` (a very high-balance character), the PRD's two-step model would allow accumulated fatigue — including fatigue from absorbed clashes — to drain passively each round. **This spec intentionally rejects that behavior.** Accumulated fatigue never decreases passively within a match. Fatigue gained from absorbed clashes is permanent until the match ends. Only the `fatigue_reduce` skill effect can lower accumulated fatigue mid-match.

This is a deliberate design choice to prevent high-balance builds from negating the absorbed-clash penalty over multiple rounds.

### Fatigue penalty to attack rolls

```
fatigue_penalty = floor(accumulated_fatigue / 10)
```

Applied in the clash resolution formula (§3). Fatigue does not penalise stability (defence) rolls.

### Fatigue cap

No hard cap is imposed. At very high fatigue levels, the `fatigue_penalty` may exceed the character's `strength_modifier`, making their effective attack bonus negative. The d6 roll still applies — attack_power is never capped at 0; the die result always contributes.

### Reset

Fatigue resets to 0 between matches. Fatigue does not reset between rounds within a match.

---

## 6. Morale

Morale is a flat pool. It starts at the character's base `morale` stat value and can only decrease within a match (or increase via `morale_restore` skill effect).

### Morale degradation

**From clash outcomes (applied at end of attacker's exchange):**
- Clean hit dealt to a character → that character loses 1 morale point.
- Glancing hit → no morale change.
- Absorbed clash → no morale change.

**Low-HP morale penalty (applied once per round, after both exchanges):**
If a character's `current_hp < floor(base_hp × 0.30)`:
```
low_hp_threshold = floor(base_hp × 0.30)
if current_hp < low_hp_threshold → current_morale -= 1
```

### Within-exchange resolution order

Apply this sequence for each exchange:

1. **Roll initiative** (round start only) — determine acting order for the round.
2. **Attacker clashes** — apply `final_damage` to defender's `current_hp`; apply morale degradation (−1 morale on clean hit).
3. **Evaluate active skill triggers** — check all active skill trigger conditions for both characters against current game state. Apply any triggered effects immediately.
4. **Check morale collapse** — if defender's `current_morale ≤ 0`, auto-concede; match ends.
5. **Morale check for defender** — roll `morale_roll` vs `difficulty` (see formula below). If defender concedes, match ends.
6. If match continues: swap attacker/defender roles and repeat steps 2–4 for the second exchange. Do **not** run step 5 (morale check) at the end of exchange 2 — the second-exchange defender's morale check is deferred to step 7 below, after the low-HP penalty is applied.
7. **After both exchanges:** Apply low-HP morale penalty to any character below threshold. Then run one morale check for the character who defended in exchange 2 (i.e., the original exchange-1 attacker). Update accumulated fatigue for both characters: add each character's `effective_fatigue_gain` to their `accumulated_fatigue`.

**Skill evaluation timing (step 3 before step 4–5):** Active skill triggers fire *before* the morale check in the same exchange. A `morale_restore` skill triggered by a `morale_below` condition can fire in the exchange that caused the morale threshold to be crossed, applying its effect before the morale check rolls. This is intentional — skills should be able to respond to damage within the exchange that caused the threshold.

### Morale check formula

```
morale_roll = current_morale + d6
difficulty  = 3 + d6

if difficulty > morale_roll → character concedes (match loss)
```

**Approximate failure probability reference:**

| Current morale | Approximate fail chance per check |
|---|---|
| ≥ 8 | ≤ 3% |
| 6 | ~17% |
| 4 | ~42% |
| 2 | ~72% |
| 0 | auto-concede (no roll needed) |

### Morale collapse (pre-check)

If `current_morale ≤ 0`, the character automatically concedes before the morale roll. This is checked at step 4 of the exchange sequence, before the morale check at step 5.

### Reset

Morale resets to the character's base `morale` stat between matches. Morale does not reset between rounds within a match.

---

## 7. Edge Cases

| Case | Resolution |
|------|-----------|
| Both characters reach HP 0 in the same round | Draw — both receive a match loss; outcome: `draw` |
| Both characters fail their morale check in the same round | Draw — both receive a match loss; outcome: `draw` |
| Match reaches round 30 with no winner | Sudden death: higher HP wins; exact HP tie → higher morale wins; both tied → d2 flip |
| Negative `strength_modifier` + high `fatigue_penalty` makes `attack_power` negative | The formula result stands; margin may still be ≥ 4 if defender also rolls poorly on stability |
| Skill temporarily raises a stat above the per-stat cap of 16 | Modifier formula applies normally at any stat value; the cap constrains character creation only |
| Both characters have equal `agility_modifier` | d2 flip each round; outcome is independent across rounds |
| `effective_fatigue_gain` = 0 | Valid — a high-balance character may gain zero round fatigue per round; absorbed-clash +5 still applies |
| Damage roll after modifiers is 0 or negative | Apply `max(1, damage_roll)` — minimum 1 on all damage outcomes |

---

## 8. Round Log Format

Every round must produce a structured log entry. All values must be explicit — no aggregated summaries.

```
Round N | Initiative: [Name] (AGI X) acts first
  [Attacker] clashes [Defender]
    Attack: {d6} + {str_mod} (STR) − {fat_pen} (FAT) = {attack_power}
    Stability: {d6} + {bal_mod} (BAL) = {stability}
    Margin: {margin} → {CLEAN HIT | GLANCING HIT | ABSORBED}
  Damage: {d6} + {str_mod} (STR) = {damage_roll} → applied: {final_damage}
  [Defender] HP: {before} → {after} | Morale: {before} → {after}
  [Attacker] Fatigue: {accumulated}
  [Skill trigger if any]: {skill_name} fired → {effect summary}
  Morale check — [Defender]: {current_morale} + {d6_roll} = {morale_roll} vs 3 + {d6_roll} = {difficulty} → {HOLDS | CONCEDES}
--- (repeat for second exchange with roles reversed) ---
  [Low-HP morale penalty if applicable: [Name] HP below threshold → morale −1]
  End of Round {N} | [A] HP: {x}/{base} FAT: {y} MOR: {z} | [B] HP: {x}/{base} FAT: {y} MOR: {z}
```

**Notes:**
- Damage line is omitted for absorbed clashes (damage is fixed at 1; log it as `Damage: 1 (absorbed)`).
- Skill trigger line appears only if a skill fired that exchange.
- Low-HP morale penalty line appears only if applicable.
- The end-of-round summary appears after both exchanges.

---

## Implementation Notes

### Skill effect type — calculation step mapping

The following maps every skill effect type defined in `docs/skill_system.md §3` to its calculation step in this spec. Phase 2 must implement each effect at the indicated step.

| Effect ID | Calculation step in this spec | How it integrates |
|-----------|-------------------------------|-------------------|
| `attack_roll_bonus` | §3 — Clash Resolution, Step 1 | Added to `attack_power` before margin calculation |
| `damage_bonus` | §4 — Damage Roll | Added to `damage_roll` before halving (glancing) or application (clean) |
| `morale_restore` | §6 — Morale, step 3 of exchange order | Adds to `current_morale` immediately; capped at base morale stat value |
| `hp_restore` | §4 / §1 — Damage Roll / Match Structure | Adds to `current_hp` immediately; capped at base HP stat value. Checked against HP elimination condition after application. |
| `fatigue_reduce` | §5 — Fatigue | Subtracts from `accumulated_fatigue` immediately (minimum 0); takes effect on the next fatigue penalty calculation |
| `fatigue_rate_multiplier` | §5 — Fatigue, per-round accumulation | Passive effect only. Scales the character's base `fatigue_rate` before the `effective_fatigue_gain` formula runs: `adjusted_fatigue_rate = floor(base_fatigue_rate × multiplier)`. The formula then becomes `max(0, adjusted_fatigue_rate − floor(balance / 5))`. The `base_fatigue_rate` is the character's stat value; `adjusted_fatigue_rate` is the modified input used each round. |
| `stat_modifier_bonus` | §3 / §2 — Clash Resolution / Initiative | Temporarily adds to a stat's raw value for N rounds. The modifier formula `floor((stat + bonus − 10) / 2)` applies. Effect begins on the round after it fires; tracked as a timed status on the character. |
| `extra_exchange` | §1 — Match Structure | Grants one additional exchange after the two standard exchanges of the round. The extra exchange follows standard clash resolution; the character who triggered the skill acts as attacker. At most one `extra_exchange` fires per round (the engine should not allow stacking). |
| `morale_damage` | §6 — Morale | Immediately reduces opponent's `current_morale` by the specified amount. If `current_morale` reaches ≤ 0, auto-concede fires before the next morale check. Treated as a morale degradation event — does not trigger a morale check on its own; the morale check at step 4–5 handles collapse. |

---

## References

- `docs/stat_system.md` — stat definitions and derived formulas
- `docs/open_questions_resolved.md` Q1, Q6
- `docs/references/dominions6_mechanics.md § Fatigue, § Morale, § Combat Resolution`
- `docs/references/balancing_research.md § Automated Combat Balance`
- PRD.md §6 (Combat System), §7 (Fatigue), §8 (Morale), §9 (Match Flow), §10 (Edge Cases)
