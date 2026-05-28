# Phase 1 — Design Finalization

**Goal:** Produce four decision-complete spec documents that an engineer can code against directly in Phase 2 — no design decisions left open, every formula and edge case covered.

**User value:** Phase 2 engine development starts immediately after this phase with no spec ambiguity. All four documents serve as the single source of truth for their domain; the PRD defers to these specs for mechanical detail.

**Status:** Ready to execute. All 6 design decisions are locked in [`docs/open_questions_resolved.md`](../../docs/open_questions_resolved.md).

---

## In Scope

- `docs/stat_system.md` — stat list, ranges, budget, modifier formula, derived values, power-score check
- `docs/combat_mechanics.md` — full round structure, clash resolution, fatigue, morale, edge cases, log format
- `docs/skill_system.md` — trigger condition catalogue, effect type catalogue, schema, power-tier framework, sharing rules
- `docs/tournament_rules.md` — Swiss pairing algorithm, tiebreaker chain, advancement criteria, playoff seeding, bracket structure

## Out of Scope

- Writing any C# code
- Defining individual characters or skills (Phase 4)
- Unity integration notes
- Visual/UI design

---

## Files to Read Before Starting Each Task

| Task | Files to Read | Why |
|------|--------------|-----|
| All | [`PRD.md`](../../PRD.md) | Source of truth for all stat definitions, formulas, and system descriptions |
| All | [`docs/open_questions_resolved.md`](../../docs/open_questions_resolved.md) | Locked decisions every spec must reflect |
| stat_system | [`docs/references/balancing_research.md`](../../docs/references/balancing_research.md) § Stat Budget Methodology | Budget, cap, and modifier derivation |
| stat_system | [`docs/references/dominions6_mechanics.md`](../../docs/references/dominions6_mechanics.md) § Stat Ranges and Budget | Real stat-range calibration reference |
| combat_mechanics | [`docs/references/dominions6_mechanics.md`](../../docs/references/dominions6_mechanics.md) § Fatigue, Morale, Combat Resolution | Fatigue penalty curve, morale check structure, combat roll framework |
| combat_mechanics | [`docs/references/balancing_research.md`](../../docs/references/balancing_research.md) § Automated Combat Balance | Dice/stat ratio guidance, fatigue/morale as balancing knobs |
| skill_system | [`docs/references/balancing_research.md`](../../docs/references/balancing_research.md) § Skill Design | Passive scoping rules, trigger categories, max-uses practice, power tiers |
| tournament_rules | [`docs/references/balancing_research.md`](../../docs/references/balancing_research.md) § Tournament Format | Swiss round count, tiebreaker methods, same-group separation |

---

## Output Files

| File | Description |
|------|-------------|
| `docs/stat_system.md` | Stat definitions, ranges, budget rule, modifier formula, derived stats, power-score check |
| `docs/combat_mechanics.md` | Full combat spec: initiative, clash resolution, damage, fatigue, morale, edge cases, log format |
| `docs/skill_system.md` | Skill type spec: trigger catalogue, effect catalogue, schema, power tiers, sharing rules |
| `docs/tournament_rules.md` | Tournament rules: Swiss algorithm, tiebreakers, advancement, playoff bracket, seeding |

---

## Tasks

### Task 1 — Write `docs/stat_system.md`

Write this spec first. All other specs reference stat names and the modifier formula.

**Required sections and content:**

#### 1.1 Stat Definitions

Document all six stats as a table. For each stat:

| Stat | Type | Role in combat |
|------|------|----------------|
| `hp` | flat pool | Eliminated at 0; does not use the modifier formula |
| `strength` | modifier stat | Attack power, damage roll |
| `agility` | modifier stat | Initiative (who acts first each round) |
| `balance` | modifier stat | Stability (clash defence), fatigue recovery, fatigue gain reduction |
| `morale` | flat pool | Surrender resistance pool; degrades during combat; collapses at 0 |
| `fatigue_rate` | direct value | Base fatigue points gained per round before balance reduction |

Distinguish clearly: `hp` and `morale` are pools (not modifier-based). `strength`, `agility`, and `balance` feed the modifier formula. `fatigue_rate` is a direct integer, not a modifier stat.

#### 1.2 Stat Ranges and Budget

```
Stat range:        1–20 per stat
Total budget:      60 points across all six stats
Per-stat hard cap: 16
```

Document the reasoning constraint: the 60-point total with an average of 10 means the baseline character has exactly +0 modifier on all three modifier stats — a natural anchor. The 16 cap prevents any modifier stat from exceeding +3, bounding the max per-stat modifier contribution.

#### 1.3 Modifier Formula

```
modifier = floor((stat - 10) / 2)
```

Publish the full modifier table for the constrained range:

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

Note: stats 17–20 are valid range values but are forbidden by the per-stat cap. Document their modifier values for completeness (17–18 = +3, 19–20 = +4/+5) so the formula is unambiguous if a skill temporarily pushes a stat above cap.

#### 1.4 Derived Stats

Document how each game formula derives its inputs from stats:

```
strength_modifier     = floor((strength - 10) / 2)
agility_modifier      = floor((agility - 10) / 2)
balance_modifier      = floor((balance - 10) / 2)
initiative_modifier   = agility_modifier                 (used to compare initiative each round)
fatigue_recovery_rate = floor(balance / 5)               (fatigue points recovered per round)
effective_fatigue_gain = fatigue_rate - floor(balance / 5)  (net fatigue gained per round; minimum 0)
```

Note: `effective_fatigue_gain` can reach 0 if balance is high enough relative to fatigue_rate — document that this is a valid, non-negative outcome (a character that generates no net fatigue per round).

#### 1.5 HP Range Guidance

HP is not subject to the modifier formula but is part of the 60-point budget. Since HP functions as a flat pool (not a modifier), a point of HP budget spent on HP has a different mechanical value than a point spent on a modifier stat. Document the design intent:

- HP budget range for the 64-character roster: 20–50 HP (suggested designer guidance, not a hard engine constraint)
- HP below 10 is not recommended — characters become one-shot at very low HP pools, which produces degenerate match lengths

#### 1.6 Power-Score Sanity Check

```
power_score = sum of floor((stat - 10) / 2) for the three modifier stats only
              (strength, agility, balance)
```

Flag any character with `power_score > +6` for balance review. At the 60-point budget, a character spending the maximum on all three modifier stats (16/16/16 = 48 points, leaving 12 for hp + morale + fatigue_rate) achieves a power score of +9 — above the intended ceiling. The +6 flag catches the likely-broken configurations without blocking all trade-off builds.

**Spec clarification — scope is three modifier stats, not six:** `docs/open_questions_resolved.md Q1` references "all six floor((stat-10)/2) modifiers." This spec narrows scope to the three modifier stats (strength, agility, balance) because applying the modifier formula to pool stats (hp, morale, fatigue_rate) produces a figure that cancels out against itself under a fixed budget. With a 60-point total and six stats averaging 10, every point moved into a modifier stat necessarily lowers a pool stat by the same amount, keeping the six-stat sum near zero regardless of configuration — the check would never fire. The three-modifier-stat sum is the meaningful signal: it measures combat-roll advantage directly. This is a deliberate spec clarification, not a contradiction of Q1's intent.

**Acceptance:** All six stats documented with type and role. Modifier table covers 1–16 at minimum. All derived stats documented with exact formulas. HP range guidance present. Power-score check formula present with flag threshold.

---

### Task 2 — Write `docs/combat_mechanics.md`

The most detailed spec. Work section by section, then review for internal consistency.

#### 2.1 Match Structure

A **match** is a contest between two characters. A match consists of **rounds**. Each **round** consists of two **exchanges** (each character attacks once, in initiative order). A match ends when any end condition is met.

**End conditions (check at end of each round, in this order):**
1. A character's HP reaches 0 → that character is eliminated; the other wins.
2. A character's morale reaches 0 → that character automatically concedes; the other wins.
3. A morale check fails → the conceding character loses; the other wins.
4. Both characters reach end condition 1 in the same round → call it a draw; both lose (tournament: neither advances, both receive a loss).
5. Match reaches **round 30** without a winner → sudden death: the character with higher HP wins; on exact HP tie, the character with higher morale wins; on both ties, resolve with a coin flip (d2). Document this cap explicitly to prevent infinite match loops.

#### 2.2 Initiative

At the start of each round, determine which character acts first.

```
acting_first = character with higher agility_modifier
```

On a tie (equal agility_modifier), resolve with a d2 (1 = Character A, 2 = Character B). Re-roll each tied round — do not carry the result forward.

Document that initiative is recalculated every round. If a skill or status effect temporarily modifies agility, it affects initiative in the round it applies.

#### 2.3 Clash Resolution

The acting character launches one attack against the defending character.

**Step 1 — Roll attack power and stability:**
```
attack_power = d6 + strength_modifier(attacker) − fatigue_penalty(attacker)
stability    = d6 + balance_modifier(defender)
margin       = attack_power − stability
```

**Fatigue penalty to attack:**
```
fatigue_penalty = floor(accumulated_fatigue / 10)
```
(−1 per 10 fatigue, rounded down — derived from Dom6 mechanics adapted to d6 scale; confirmed in `docs/references/dominions6_mechanics.md § Fatigue § Penalties`)

**Step 2 — Determine outcome by margin:**

| Margin | Outcome | Effect |
|--------|---------|--------|
| ≥ 4 | **Clean hit** | Full damage roll; defender morale −1 |
| 1–3 | **Glancing hit** | Half damage roll (round down, minimum 1); defender morale unchanged |
| ≤ 0 | **Absorbed** | Attacker gains +5 fatigue immediately; defender takes 1 damage; defender morale unchanged |

Document the minimum damage floor: `max(1, damage)` applies to all outcomes. A character can never deal 0 damage on any outcome.

#### 2.4 Damage Roll

On a hit (clean or glancing):
```
damage = d6 + strength_modifier(attacker)
damage = max(1, damage)
```

Apply in full on a clean hit. Halve (round down, minimum 1) on a glancing hit:
```
final_damage = max(1, floor(damage / 2))   # glancing hit only
```

Apply to defender's current HP:
```
defender.current_hp = defender.current_hp − final_damage
```

On an absorbed clash: defender takes exactly 1 damage (no roll; no modifier; no halving).

#### 2.5 Fatigue

**Accumulation per round (for each character):**
1. At the start of each round, each character gains their `effective_fatigue_gain` fatigue:
   ```
   effective_fatigue_gain = max(0, fatigue_rate − floor(balance / 5))
   ```
2. If a character threw an absorbed clash this round, add +5 fatigue immediately on top of the round gain.
3. There is no passive per-round fatigue recovery — `floor(balance / 5)` reduces *gain* at the accumulation step, not as a separate recovery.

**Design decision — fatigue only accumulates, never drains passively:** The PRD describes a two-step model (gain `fatigue_rate` per round, then recover `floor(balance/5)` per round). This spec collapses those two steps into a single `effective_fatigue_gain`. The two models are equivalent only when `fatigue_rate ≥ floor(balance/5)`. When `floor(balance/5) > fatigue_rate` (a very high-balance character), the PRD's two-step model would allow accumulated fatigue to drain each round — including fatigue gained from absorbed clashes — meaning the character could passively recover between rounds. This spec intentionally rejects that behavior: **accumulated fatigue never decreases passively within a match**. Fatigue gained from absorbed clashes is permanent until the match ends. Only the `fatigue_reduce` skill effect can lower accumulated fatigue mid-match. This is a deliberate design change from the PRD's loose description, made to prevent high-balance builds from negating the absorbed-clash penalty over multiple rounds.

**Fatigue penalty to attack rolls:**
```
fatigue_penalty = floor(accumulated_fatigue / 10)
```
Applied in the clash resolution formula above. Fatigue does not penalise stability (defence) rolls — only attack power.

**Fatigue cap:** No hard cap is specified for ChmoxoGame. If a character accumulates fatigue beyond what produces a penalty greater than their maximum attack power, their effective attack power is floored at `d6 + 0` (the die roll still applies; only the strength modifier and fatigue penalty interact). Document this minimum: attack_power is never below 1 (minimum d6 result is always 1; modifiers and penalties can reduce the bonus to any negative value, but the die result stands).

**Reset:** Fatigue resets to 0 between matches. Fatigue does not reset between rounds within a match.

#### 2.6 Morale

Morale is a pool, not a modifier. It starts at the character's base `morale` stat value and can only decrease within a match.

**Morale degradation triggers (applied at end of attacker's exchange):**
- Clean hit dealt to a character: that character loses 1 morale.
- Glancing hit: no morale loss.
- Absorbed: no morale loss.

**Low-HP morale penalty (applied once per round, at end of round after both exchanges):**
- If a character's current HP is below 30% of their base HP: that character loses 1 additional morale.
  ```
  low_hp_threshold = floor(base_hp × 0.30)
  ```

**Within-exchange resolution order (apply in this sequence for each exchange):**
1. Roll initiative (round start only) and determine acting order.
2. Attacker rolls clash: apply damage and morale degradation to defender.
3. Evaluate active skill triggers for both characters against current game state — apply any effects immediately.
4. Roll morale check for the defender only (the character who just received the attack).
5. If defender concedes: match ends. If not, proceed to second exchange (roles swap).
6. After both exchanges: apply low-HP morale penalty to any character below threshold. Roll morale check for the attacker (who defended in the second exchange). Update fatigue totals.

**Skill evaluation before morale check (step 3 before step 4):** This ordering means a `morale_restore` skill triggered by a `morale_below` condition can fire *before* the morale check in the same exchange, potentially saving the character. This is intentional — skills should be able to respond to damage within the exchange that caused the threshold to be crossed.

**Morale check (after each exchange, for the character who just defended):**
```
morale_roll  = current_morale + d6
difficulty   = 3 + d6

if difficulty > morale_roll → character concedes (match loss)
```

Document the probability table from the PRD for reference:

| Current morale | Approximate fail chance per round |
|---|---|
| ≥ 8 | ≤ 3% |
| 6 | ~17% |
| 4 | ~42% |
| 2 | ~72% |
| 0 | auto-concede (no roll needed) |

**Morale collapse:**
- If `current_morale ≤ 0`: the character automatically concedes without a morale roll. This is checked before the morale roll step.

**Reset:** Morale resets to the character's base `morale` stat between matches. Morale does not reset between rounds within a match.

#### 2.7 Edge Cases

| Case | Resolution |
|------|-----------|
| Both characters reach HP 0 in the same round | Draw — both receive a match loss in the tournament |
| Both characters fail their morale check in the same round | Draw — both receive a match loss |
| Match reaches round 30 with no winner | Sudden death: higher HP wins; tie → higher morale wins; tie → d2 flip |
| Negative strength_modifier + high fatigue causes attack_power < 0 | Attack_power is the formula result; margin may still be ≥ 4 if defender also rolls poorly |
| Skill temporarily raises a stat above the per-stat cap of 16 | The modifier formula still applies; the cap only constrains the base stat at character creation |
| Both characters have equal agility_modifier | d2 flip each round; outcome is independent across rounds |

#### 2.8 Round Log Format

Every round must produce a log entry with this structure:

```
Round N | Initiative: [Name] (AGI X) acts first
  [Attacker] clashes [Defender]
    Attack: {d6} + {str_mod} (STR) − {fat_pen} (FAT) = {attack_power}
    Stability: {d6} + {bal_mod} (BAL) = {stability}
    Margin: {margin} → {CLEAN HIT | GLANCING HIT | ABSORBED}
  Damage: {d6} + {str_mod} (STR) = {damage_roll} → applied: {final_damage}
  [Defender] HP: {before} → {after} | Morale: {before} → {after}
  [Attacker] Fatigue: {accumulated}
  Morale check — [Defender]: {current_morale} + {d6_roll} = {morale_roll} vs 3 + {d6_roll} = {difficulty} → {HOLDS | CONCEDES}
--- (repeat for second exchange with roles reversed) ---
  [low-HP morale penalty if applicable]
  End of Round {N} | [A] HP: {x}/{base} FAT: {y} MOR: {z} | [B] HP: {x}/{base} FAT: {y} MOR: {z}
```

All values must be explicit — no aggregated summaries.

**Acceptance:** All five sections present (match structure, initiative, clash resolution, fatigue, morale). Edge case table present. Round log format specified. End conditions cover infinite-match prevention (round 30 cap). All formulas traceable to open_questions_resolved.md or PRD decisions.

---

### Task 3 — Write `docs/skill_system.md`

#### 3.1 Skill Types

Two types: **passive** and **active**. Each character has exactly one skill.

#### 3.2 Passive Skills

Passive skills apply a permanent modifier to a stat or calculation. They are evaluated at every relevant calculation step without any trigger condition or per-match limit.

**Scoping rules (from `docs/references/balancing_research.md § Skill Design`):**
- Unconditional passives must modify **secondary or supporting stats** (fatigue cap, morale floor, HP pool). They must not modify primary attack/damage rolls unconditionally.
- Conditional passives (apply only when a game-state condition is met) may modify primary stats (attack roll, damage). The condition is the throttle — no explicit per-match cap.
- Passives do not grant additional attack actions or change the turn economy.

**Implementation note for Phase 2:** The engine evaluates passive skills at the relevant calculation step. A passive that modifies `strength_modifier` is applied when `attack_power` is calculated. A passive that modifies `fatigue_rate` is applied when `effective_fatigue_gain` is calculated.

#### 3.3 Active Skills

Active skills have a **trigger condition** and an **effect**. They are evaluated by the engine each round against current game state.

**Trigger condition categories:**

| Category | Definition | Evaluation point | ChmoxoGame examples |
|----------|-----------|-----------------|---------------------|
| **Threshold-based** | Triggers when a tracked value crosses a boundary (HP%, morale value, fatigue level) | End of each exchange or round | "HP drops below 30%", "Morale below 5", "Fatigue above 30" |
| **Counter/accumulator** | Triggers after N qualifying events within a match | After each qualifying event | "Every 3rd round", "After 3rd clean hit dealt" |
| **Round-based** | Triggers on a fixed round number or at match start | Start or end of specific round | "On round 5", "On round 1 (combat opener)" |

**Trigger evaluation rules:**
- Threshold skills: the trigger fires the **first time** the condition is met in a match, unless `max_uses > 1` is specified.
- Counter skills: the counter advances at most once per round (not once per exchange) to prevent double-firing within a round.
- Round-based skills: trigger on the exact round; if the match ends before that round, the skill never fires.

**Evaluation timing relative to morale check:** Active skill triggers are evaluated **after clash resolution and before the morale check** within each exchange (see `combat_mechanics.md` section 2.6, within-exchange resolution order). A skill with a `morale_below` trigger can therefore fire in the same exchange that caused the morale threshold to be crossed, and its `morale_restore` effect applies before the morale check rolls — giving the character a chance to survive. Document this ordering explicitly so Phase 2 implements the trigger loop before the morale check call, not after.

**Effect types (exhaustive list for Phase 2 implementation):**

| Effect ID | What it modifies | Example value |
|-----------|-----------------|---------------|
| `attack_roll_bonus` | Added to `attack_power` for one exchange | `+5` |
| `damage_bonus` | Added to `damage` roll for one exchange | `+3` |
| `morale_restore` | Adds to `current_morale` immediately | `+15` |
| `hp_restore` | Adds to `current_hp` immediately (capped at base HP) | `+5` |
| `fatigue_reduce` | Subtracts from `accumulated_fatigue` immediately | `−20` |
| `stat_modifier_bonus` | Temporarily adds to a stat modifier for N rounds | `{stat: "strength", bonus: +2, duration: 2}` |
| `extra_exchange` | Grants an additional attack exchange this round | N/A |
| `morale_damage` | Deals morale damage to opponent immediately | `−5` |

Phase 2 should implement only the effect types used in the skill catalogue (Phase 4). Do not implement effects not yet defined.

**Max-uses constraint:**
- Active skills that produce a **guaranteed effect** at a common threshold must specify `max_uses: 1`.
- Threshold-based skills that may never fire in a short or lopsided match do not require a max-uses cap — the trigger condition is the throttle.
- The engine tracks `uses_remaining` per active skill per match and resets it between matches.

#### 3.4 Skill Definition Schema

```json
{
  "id": "surge",
  "name": "Surge",
  "type": "active",
  "trigger": {
    "category": "threshold",
    "condition": "hp_percent_below",
    "value": 30
  },
  "effect": {
    "attack_roll_bonus": 5,
    "damage_bonus": 3
  },
  "max_uses": 1
}
```

Passive skill schema:
```json
{
  "id": "relentless",
  "name": "Relentless",
  "type": "passive",
  "effect": {
    "fatigue_rate_multiplier": 0.5
  }
}
```

**Required fields:** `id` (unique string), `name` (display string), `type` ("active" or "passive").
**Active-only fields:** `trigger` (object with `category`, `condition`, `value`), `max_uses` (int; omit if unlimited).
**All skills:** `effect` (object; one or more effect keys from the effect type list).

#### 3.5 Trigger Condition Catalogue

Document every valid trigger condition string with its resolution rule:

| Condition ID | Category | Resolves true when |
|---|---|---|
| `hp_percent_below` | threshold | `current_hp < floor(base_hp × value / 100)` |
| `hp_percent_above` | threshold | `current_hp > floor(base_hp × value / 100)` |
| `morale_below` | threshold | `current_morale < value` |
| `fatigue_above` | threshold | `accumulated_fatigue > value` |
| `every_nth_round` | counter | `round_number % value == 0` |
| `after_nth_clean_hit_dealt` | counter | `clean_hits_dealt_this_match >= value` |
| `after_nth_clean_hit_received` | counter | `clean_hits_received_this_match >= value` |
| `on_round` | round-based | `round_number == value` |
| `on_round_1` | round-based | `round_number == 1` (opening-round burst) |

Phase 4 skill definitions may only use condition IDs from this catalogue. New conditions require updating this spec before use.

#### 3.6 Power-Tier Classification

After the simulation suite (Phase 5), classify each skill by win-rate delta (measured as: same character, skill active vs. skill absent, 1,000 matches per matchup):

| Tier | Win-rate impact when triggered | Action |
|------|-------------------------------|--------|
| S | > +10% | Narrow scope or reduce magnitude |
| A | +5–10% | Target tier; most skills should land here |
| B | +1–5% | Acceptable; consider widening trigger |
| C | < +1% | Widen trigger or increase magnitude |

This classification is a Phase 5 output. Document the framework here so Phase 4 content creation can design toward tier A.

#### 3.7 Skill Sharing Rules

- Skills may be shared between characters (minimum 40 distinct skills for the 64-character roster).
- A skill should not appear on two characters with overlapping stat archetypes (i.e., similar distributions across the six stats), to prevent duplicate gameplay patterns.
- The engine must not assume unique skills per character — skill lookup is always by `skill.id`.

**Acceptance:** Both skill types documented with scoping rules. All trigger categories and effect types listed with engine-resolution rules. Schema for both types present. Trigger condition catalogue documented with resolution formulas. Power-tier framework documented. Sharing rules noted.

---

### Task 4 — Write `docs/tournament_rules.md`

#### 4.1 Tournament Structure Overview

```
64 characters
  └─ Group Stage (Swiss)
        4 groups × 16 characters
        5 rounds per group
        Top 8 per group advance → 32 characters
  └─ Playoff Bracket (Single Elimination)
        Round of 32  →  16
        Round of 16  →   8
        Quarterfinals →   4
        Semifinals   →   2
        Final        →   1 Champion
```

#### 4.2 Group Stage — Swiss Format

**Configuration:** 4 groups of 16 characters. 5 rounds per group.

**Pairing algorithm (per round within a group):**
1. Sort characters in the group by current win total (descending).
2. Within each win-total tier, sort by Buchholz Cut 1 score (descending) as a secondary sort key to produce stable pairings across repeated records.
3. Pair characters top-down within each win tier. If a tier has an odd number of characters, the unpaired character drops to the next tier for pairing.
4. Two characters who have already been paired in the current group stage must not be paired again. If the top-down pass produces a repeat pairing, swap the lower-ranked character with the next available unpaired character in the same tier.
5. If no valid pairing without a repeat is possible in a given tier, pair across adjacent tiers (the lowest character of the higher tier pairs with the highest character of the lower tier).

**Bye rule (even groups — not typically triggered):**
If a group has an odd number of characters (e.g., due to withdrawal), one character receives a bye each round:
- Award the bye to the lowest-ranked character who has not yet received one.
- A bye counts as a match win for standing purposes.
- No character receives more than one bye in the group stage.

**Advancement criteria:**
- Characters with 4 or 5 wins after 5 rounds advance automatically.
- Characters with 3 wins are ranked and the top finishers by tiebreaker advance until 8 total advance from the group.
- Characters with 2 or fewer wins are eliminated.

If exactly 8 characters have 4+ wins: advance them all; no tiebreaker needed.
If fewer than 8 have 4+ wins: apply tiebreaker chain to 3-win characters to fill remaining slots.
If more than 8 have 4+ wins: apply tiebreaker chain among 4+ win characters to cut to 8.

#### 4.3 Tiebreaker Chain

Apply in order; move to next criterion only if still tied after the current one.

**Criterion 1 — Head-to-head:**
If the tied characters faced each other in the group stage, the winner of that match ranks higher. Only applicable when exactly two characters are tied; skip if three or more are tied and have not all faced each other.

**Criterion 2 — Buchholz Cut 1 (Median-Buchholz):**
```
buchholz_score(character) = sum of final win totals of all opponents faced
                             − min(final win total of all opponents faced)
```
Higher Buchholz Cut 1 score ranks higher. "Final win total" means the opponent's win count at the conclusion of the 5 rounds.

**Criterion 3 — Total damage dealt:**
Sum of all final_damage values dealt across all rounds of all group stage matches. Higher total ranks higher. Damage from absorbed clashes (fixed 1 damage) is included. Damage dealt to opponents in matches the character lost is included. **Damage from drawn matches is included** — the damage occurred regardless of match outcome, and the tiebreaker rewards aggressive play across all contested matches.

This chain produces a definitive ranking — damage dealt is always unique across sufficient matches, so no true tie survives all three criteria. If a true tie somehow remains after all three criteria (statistically near-impossible in practice), resolve with a d2 flip between the tied characters.

#### 4.4 Group Seeding

**Method:** Constrained random seeding.

**Algorithm:**
1. Shuffle all 64 characters randomly.
2. Assign characters to groups in shuffle order: 1st → Group A, 2nd → Group B, 3rd → Group C, 4th → Group D, 5th → Group A, etc.
3. After assignment, check: does any group contain more than 2 characters with the same archetype label?
4. If yes: swap the violating character with a randomly selected character in another group that has fewer than 2 of that archetype. Repeat the check.
5. Repeat steps 3–4 until all groups satisfy the constraint or a maximum of 100 swap attempts is reached. If 100 attempts are exceeded, log a warning and accept the best assignment found.

The archetype label is the `archetype` field on the character record. The constraint is a soft quality guideline, not a hard invariant; the fallback ensures seeding always completes.

#### 4.5 Playoff Bracket — Structure and Seeding

**32-character single-elimination bracket.** 4 quadrants of 8.

**Seeding from group stage:**
- Each group produces 8 advancers ranked 1st–8th by Swiss standing + tiebreaker.
- Group A advancers fill Quadrant 1 (bracket positions 1–8).
- Group B advancers fill Quadrant 2 (positions 9–16).
- Group C advancers fill Quadrant 3 (positions 17–24).
- Group D advancers fill Quadrant 4 (positions 25–32).

Within each quadrant, seed by group finish rank: 1st-place advancer gets the top seed in the quadrant, 8th-place gets the bottom seed.

**Same-group separation guarantee:** Two characters from the same group are placed in the same quadrant, meaning the earliest they can meet in playoffs is the **quarterfinals** (when quadrants merge).

**Bracket match generation:**
- Round of 32: position 1 vs. 32, 2 vs. 31, 3 vs. 30, ... 16 vs. 17 (within quadrant order mapped to full bracket)
- Winners advance; losers are eliminated.
- Bracket is fixed after seeding — no re-seeding between playoff rounds.

#### 4.6 Match Result Record

Document the required fields for every match result (group stage and playoff):

```json
{
  "match_id": "group_a_r1_m1",
  "round_type": "group_stage",
  "group": "A",
  "round_number": 1,
  "character_a": "ayane_01",
  "character_b": "miori_03",
  "winner": "ayane_01",
  "outcome": "hp_eliminated",
  "rounds_played": 7,
  "final_hp_winner": 22,
  "final_hp_loser": 0,
  "total_damage_dealt_a": 103,
  "total_damage_dealt_b": 78,
  "skills_triggered": ["surge"],
  "draw": false,
  "log_ref": "output/logs/group_a_r1_m1.txt"
}
```

`outcome` values: `"hp_eliminated"`, `"morale_collapse"`, `"morale_check_failed"`, `"round_cap_hp"`, `"round_cap_morale"`, `"round_cap_flip"`, `"draw"`.

`total_damage_dealt_a` and `total_damage_dealt_b` are required for Criterion 3 tiebreaker calculation and must be present in every record, including matches the character lost.

**Acceptance:** Tournament structure documented end-to-end. Swiss pairing algorithm is step-by-step with repeat-pairing handling. Advancement criteria cover all edge cases (exactly 8, fewer than 8, more than 8 with 4+ wins). Tiebreaker chain is three criteria in order with exact formulas. Seeding is step-by-step with archetype constraint and fallback. Playoff quadrant assignment is explicit. Match result schema includes all fields needed for tiebreaker calculation.

---

### Task 5 — Cross-Reference Check

After all four specs are written, verify internal consistency:

| Check | What to verify |
|-------|---------------|
| Stat names | `combat_mechanics.md` uses identical stat names to `stat_system.md` (`strength`, `agility`, `balance`, `morale`, `hp`, `fatigue_rate`) |
| Modifier formula | Every formula in `combat_mechanics.md` that derives a modifier cites `floor((stat-10)/2)` consistently |
| Effective fatigue gain | `combat_mechanics.md` consolidates the PRD's two-step "gain then recover" into a single-step reduction; note this simplification explicitly in `combat_mechanics.md` |
| Skill effect types | Every effect type in `skill_system.md` maps to a calculation step documented in `combat_mechanics.md` |
| Tiebreaker data | `tournament_rules.md` Criterion 3 requires `total_damage_dealt` in the match result; verify `combat_mechanics.md` computes damage in a way that is trivially summable |
| Morale check | Verify both `combat_mechanics.md` and `skill_system.md` reflect the decided exchange order: clash → skill triggers → morale check. Skills fire before the morale check in the same exchange. |
| Open questions coverage | Every decision in `docs/open_questions_resolved.md` appears in at least one spec. No spec contradicts a resolved decision. |

Document any discovered inconsistency in an **Implementation Notes** section appended to the affected spec, not as a new document.

**Acceptance:** All checks pass with no unresolved contradictions. Every resolved decision from `open_questions_resolved.md` is traceable to a spec section.

---

## Validation Commands

These are document-level checks (no code yet). Run after all four specs are complete:

```bash
# Confirm all four output files exist
ls docs/stat_system.md docs/combat_mechanics.md docs/skill_system.md docs/tournament_rules.md

# Confirm no "TBD" or "TODO" markers remain (case-insensitive)
grep -ri "tbd\|todo\|open question" docs/stat_system.md docs/combat_mechanics.md docs/skill_system.md docs/tournament_rules.md

# Confirm all six stat names appear in combat_mechanics.md
grep -i "strength\|agility\|balance\|morale\|hp\|fatigue_rate" docs/combat_mechanics.md

# Confirm modifier formula is cited at least once per spec
grep -c "floor" docs/stat_system.md docs/combat_mechanics.md docs/skill_system.md
```

---

## Acceptance Criteria Checklist

**Output files:**
- [ ] `docs/stat_system.md` exists and covers all 6 sections (definitions, ranges, budget, modifier formula, derived stats, power-score check)
- [ ] `docs/combat_mechanics.md` exists and covers all 8 sections (match structure, initiative, clash resolution, damage, fatigue, morale, edge cases, log format)
- [ ] `docs/skill_system.md` exists and covers all 7 sections (skill types, passive rules, active rules, schema, trigger catalogue, power-tier framework, sharing rules)
- [ ] `docs/tournament_rules.md` exists and covers all 6 sections (structure overview, Swiss format, tiebreaker chain, group seeding, playoff bracket, match result schema)

**Decision coverage:**
- [ ] Q1 (stat budget 60, cap 16): reflected in `stat_system.md`
- [ ] Q2 (skills may be shared, 40-skill minimum): reflected in `skill_system.md`
- [ ] Q3 (tiebreaker chain): reflected in `tournament_rules.md` exactly as resolved
- [ ] Q4 (same-group quadrant separation): reflected in `tournament_rules.md`
- [ ] Q5 (constrained random seeding): reflected in `tournament_rules.md` with algorithm
- [ ] Q6 (1–20, budget 60, cap 16): reflected in `stat_system.md`

**Internal consistency:**
- [ ] No spec contains "TBD" or open-ended placeholders
- [ ] All formulas are closed-form (no undefined variables)
- [ ] Skill effect types have a corresponding calculation step in `combat_mechanics.md`
- [ ] Match result schema includes all fields required by the tiebreaker logic
- [ ] Edge case table in `combat_mechanics.md` covers the infinite-loop prevention case (round 30 cap)

---

## Risks and Assumptions

| Risk | Mitigation |
|------|-----------|
| Combat mechanics spec becomes inconsistent with PRD formulas during expansion | Use the PRD formulas as the base; note any intentional changes in an "Implementation Notes" section with explicit reasoning |
| Effective fatigue gain consolidation diverges from PRD's two-step model for high-balance characters | This is a deliberate design decision (see Task 2, section 2.5): fatigue never drains passively. The spec documents the intent explicitly; Phase 2 must not implement the PRD's two-step version. |
| Skill trigger condition catalogue may be incomplete for Phase 4 content | Catalogue covers common patterns; Phase 4 authors must update `skill_system.md` with any new condition IDs before use |
| Swiss pairing algorithm edge cases (odd-tier sizes, all-repeat scenario) are non-trivial | Task 4 specifies step-by-step pairing with an explicit fallback; Phase 2 must not simplify the pairing algorithm without revisiting this spec |

---

## Dependencies

- All four tasks (1–4) are independent of each other and can be executed in parallel. Task 1 (stat_system) should be read first by agents writing combat_mechanics, since the formula definitions originate there.
- Task 5 depends on Tasks 1–4 completing.
- Phase 2 engine coding depends on Phase 1 completing with the acceptance criteria checklist fully checked.
