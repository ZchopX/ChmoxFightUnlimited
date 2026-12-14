# Skill System Specification

**Version:** 1.0  
**Phase:** 1 — Design Finalization  
**Source decisions:** `docs/open_questions_resolved.md` Q2  
**Depends on:** `docs/stat_system.md`, `docs/combat_mechanics.md`, PRD.md §11–§12

---

## 1. Skill Types

Every character has **exactly one skill**. Skills are either **passive** or **active**. No character has zero skills or more than one.

---

## 2. Passive Skills

Passive skills apply a permanent modifier to a stat or calculation. They are evaluated at every relevant calculation step throughout the match. They have no trigger condition and no per-match limit.

### Scoping rules

Passive skills are divided into **unconditional** and **conditional** passives.

**Unconditional passives** (always active, no condition):
- Must modify **secondary or supporting stats** only: `fatigue_rate`, `morale` pool floor, `hp` pool, `fatigue_rate_multiplier`.
- Must **not** modify primary attack/damage rolls unconditionally.
- Must **not** grant additional attack actions or change the turn economy.

**Conditional passives** (apply only when a game-state condition is met):
- May modify primary stats: `strength_modifier` bonus, `attack_power` bonus, `damage` bonus.
- The condition is the throttle — no explicit per-match limit is required.
- Example: "while `current_hp < 50%`, gain +1 to `strength_modifier`."

### Engine evaluation

Passive skills are evaluated at the relevant calculation step, not at a fixed event point. A passive that modifies `strength_modifier` is re-evaluated each time `attack_power` is calculated. A passive that modifies `fatigue_rate` is applied when `effective_fatigue_gain` is calculated at the start of each round.

---

## 3. Active Skills

Active skills have a **trigger condition** and an **effect**. The engine evaluates active skill trigger conditions each exchange against current game state.

### Trigger condition categories

| Category | Definition | Evaluation point |
|----------|-----------|-----------------|
| **Threshold-based** | Triggers when a tracked value crosses a boundary (HP%, morale value, fatigue level) | After each exchange |
| **Counter/accumulator** | Triggers after N qualifying events within a match | After each qualifying event |
| **Round-based** | Triggers on a fixed round number or at match start/end | Start or end of specified round |

### Trigger evaluation rules

- **Threshold skills:** The trigger fires the first time the condition is met in a match, unless `max_uses > 1` is specified. Once `max_uses` is exhausted, the skill will not fire again even if the condition is re-met.
- **Counter skills:** The counter advances at most once per round (not once per exchange) to prevent double-firing within a round.
- **Round-based skills:** Trigger on the exact specified round. If the match ends before that round, the skill never fires.

### Evaluation timing relative to morale check

Active skill triggers are evaluated **after clash resolution and before the morale check** within each exchange. This corresponds to step 3 of the within-exchange resolution order in `combat_mechanics.md §6`.

A skill with a `morale_below` trigger can fire in the same exchange that caused the morale threshold to be crossed. Its effect (e.g., `morale_restore`) applies before the morale check rolls — giving the character a chance to survive that exchange. Phase 2 must implement the trigger evaluation loop at step 3, before the morale check at steps 4–5.

### Effect types

The exhaustive list of effect types for Phase 2 implementation:

| Effect ID | What it modifies | Example value | Timing |
|-----------|-----------------|---------------|--------|
| `attack_roll_bonus` | Added to `attack_power` for the current exchange | `+5` | Applies to the exchange it fires in |
| `damage_bonus` | Added to `damage_roll` for the current exchange | `+3` | Applies to the exchange it fires in |
| `morale_restore` | Adds to `current_morale` immediately (capped at base morale) | `+15` | Immediate |
| `hp_restore` | Adds to `current_hp` immediately (capped at base HP) | `+5` | Immediate |
| `fatigue_reduce` | Subtracts from `accumulated_fatigue` immediately (minimum 0) | `−20` | Immediate |
| `stat_modifier_bonus` | Temporarily adds to a stat modifier for N rounds | `{stat: "strength", bonus: +2, duration: 2}` | Applies from the next round start |
| `extra_exchange` | Grants an additional attack exchange this round | — | After the current round's standard two exchanges |
| `morale_damage` | Deals morale damage to opponent immediately | `−5` | Immediate; can trigger opponent morale check |

**Implementation scope:** Phase 2 implements only the effect types listed above. Do not implement effects not defined here. Phase 4 (character/skill content creation) may propose new effect types; those require updating this spec before engine implementation.

### Max-uses constraint

- Active skills that produce a **guaranteed effect** at a common or frequently triggered threshold must specify `max_uses: 1` to prevent repeated firing.
- Threshold-based skills that may never fire in a short or lopsided match do not require a max-uses cap — the trigger condition is the throttle.
- The engine tracks `uses_remaining` per active skill per match and resets it between matches. When `uses_remaining` reaches 0, the skill does not fire even if the trigger condition is met.

---

## 4. Skill Definition Schema

### Active skill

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

### Passive skill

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

### Field reference

**Required fields (all skills):**
- `id` — unique string identifier; used by the engine for all skill lookups. The engine must never assume unique skills per character — skill lookup is always by `skill.id`.
- `name` — display string for UI and logs.
- `type` — `"active"` or `"passive"`.
- `effect` — object; one or more effect keys from §3 (active) or §2 (passive) effect lists.

**Active-only fields:**
- `trigger` — object with `category` (string), `condition` (condition ID from §5), and `value` (integer or string as required by condition).
- `max_uses` — integer; omit entirely if unlimited.

---

## 5. Trigger Condition Catalogue

All valid trigger condition IDs with their resolution rules. Phase 4 skill definitions may only use condition IDs from this table. New conditions require a spec update before use.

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

---

## 6. Power-Tier Classification

After the simulation suite runs in Phase 5, classify each skill by win-rate delta:

**Measurement method:** Same character, skill active vs. skill absent (replaced with a neutral no-op), 1,000 matches per matchup across all opponents in the Phase 5 test matrix.

| Tier | Win-rate impact when triggered | Action |
|------|-------------------------------|--------|
| S | > +10% | Narrow scope or reduce magnitude |
| A | +5–10% | Target tier; most skills should land here |
| B | +1–5% | Acceptable; consider widening trigger |
| C | < +1% | Widen trigger or increase magnitude |

This classification is a **Phase 5 output**. It is documented here so Phase 4 content creation can design toward tier A. Skills that land in tier S should be considered for rework before the tournament roster is finalised.

---

## 7. Skill Sharing Rules

Skills may be shared between characters. The minimum distinct skill target for the 64-character roster is **40 distinct skills**.

**Constraint on shared skills:** A skill should not appear on two characters with overlapping stat archetypes (i.e., similar distributions across the six stats). Shared skills are acceptable when the two characters have meaningfully different stat profiles — the same skill fires in different matchup contexts and produces different outcomes, maintaining character identity without requiring a fully unique skill list.

**Engine requirement:** The engine must not assume unique skills per character. All skill lookups by the engine use `skill.id`. A roster can validly have two different characters referencing the same `skill.id`.

---

## References

- `docs/open_questions_resolved.md` Q2 (skills may be shared; 40-skill minimum)
- `docs/combat_mechanics.md §6` (within-exchange resolution order; skill evaluation timing)
- `docs/references/balancing_research.md § Skill Design`
- PRD.md §11 (Skill System), §12 (Skill Catalogue Framework)
