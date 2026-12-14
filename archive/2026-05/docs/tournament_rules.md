# Tournament Rules Specification

**Version:** 1.0  
**Phase:** 1 — Design Finalization  
**Source decisions:** `docs/open_questions_resolved.md` Q3, Q4, Q5  
**Depends on:** `docs/combat_mechanics.md`, PRD.md §13–§14

---

## 1. Tournament Structure Overview

```
64 characters
  └─ Group Stage (Swiss format)
        4 groups × 16 characters
        5 rounds per group
        Top 8 per group advance → 32 characters total
  └─ Playoff Bracket (Single Elimination)
        Round of 32  →  16
        Round of 16  →   8
        Quarterfinals →   4
        Semifinals   →   2
        Final        →   1 Champion
```

All matches use the combat rules defined in `docs/combat_mechanics.md`. Group stage and playoff matches use identical combat rules; tournament context (group, round number) affects standing calculations only.

---

## 2. Group Stage — Swiss Format

### Configuration

- 4 groups of 16 characters each.
- 5 rounds per group.
- Top 8 characters from each group advance to the playoff bracket.

### Win total definition

A character's **win total** counts only match wins. Losses and draws both contribute 0 to the win total.

| Match outcome | Winner's win total | Loser's win total |
|---|---|---|
| Normal win (HP/morale/check) | +1 | +0 |
| Draw (both eliminated same round) | +0 | +0 |
| Bye | +1 (no match played) | — |

A drawn match does not advance either character's win total. Both characters who drew are treated identically to a loss for standing purposes — their win count is unchanged. Draws do count toward Buchholz Cut 1 (both characters faced each other; the opponent's final win total is used regardless of the draw outcome) and toward Criterion 3 (damage dealt in drawn matches is included).

### Pairing algorithm (per round within a group)

Run this algorithm at the start of each round to produce pairings:

1. **Sort** all characters in the group by current win total (descending). Characters with more wins sort higher.
2. **Secondary sort** within each win-total tier: sort by Buchholz Cut 1 score (descending) to produce stable pairings across characters with identical records.
3. **Pair top-down** within each win tier: pair 1st with 2nd, 3rd with 4th, etc. If a win tier has an odd number of characters, the unpaired character at the bottom of that tier carries into the next tier for pairing.
4. **Repeat-pairing check:** Two characters who have already faced each other in the current group stage must not be paired again. If the top-down pass produces a repeat pairing, swap the lower-ranked character of the repeat pair with the next available unpaired character in the same tier.
5. **Cross-tier fallback:** If no valid non-repeat pairing is possible within a tier, pair the lowest character of the higher tier with the highest character of the lower tier (cross-tier pairing). This should be rare; it preserves competitive integrity over strict same-tier enforcement.

### Bye rule

If a group has an odd number of characters (e.g., due to withdrawal):
- Award the bye to the lowest-ranked character who has not yet received one.
- A bye counts as a match win for standing purposes (no match is played; the character's win total increases by 1).
- No character may receive more than one bye in the group stage.
- A bye does not contribute to the byed character's damage total (Criterion 3 of the tiebreaker chain).

### Advancement criteria

After 5 rounds:
- Characters with **4 or 5 wins** advance automatically if total advancers ≤ 8.
- Characters with **3 wins** are ranked by the tiebreaker chain (§3) and the top finishers fill remaining slots until exactly 8 advance.
- Characters with **2 or fewer wins** are eliminated.

**Edge cases:**
- **Exactly 8 with 4+ wins:** Advance all 8; no tiebreaker needed.
- **Fewer than 8 with 4+ wins:** All 4+ win characters advance; apply tiebreaker chain to 3-win characters to fill remaining slots.
- **More than 8 with 4+ wins:** Apply tiebreaker chain among 4+ win characters to cut to exactly 8.

---

## 3. Tiebreaker Chain

Apply criteria in order. Move to the next criterion only if still tied after the current one.

### Criterion 1 — Head-to-head

If the tied characters faced each other in the group stage, the winner of that match ranks higher.

**Applicability:** Only applicable when exactly two characters are tied and they have faced each other. Skip if three or more characters are tied and they have not all faced each other (a round-robin among three tied characters is required for head-to-head to apply cleanly to a three-way tie; if not all pairs have faced each other, skip to Criterion 2).

### Criterion 2 — Buchholz Cut 1 (Median-Buchholz)

```
buchholz_score(character) = (sum of final win totals of all opponents faced)
                            − (minimum final win total among all opponents faced)
```

"Final win total" is the opponent's win count at the conclusion of all 5 rounds (not the win count at the time they were faced).

Higher Buchholz Cut 1 score ranks higher. This metric rewards having faced stronger opponents, with the weakest opponent's result dropped to reduce distortion from uneven early-round pairings.

### Criterion 3 — Total damage dealt

```
damage_score(character) = sum of all final_damage values dealt across all rounds
                          of all group stage matches
```

**Included in the sum:**
- Damage from clean hits, glancing hits, and absorbed clashes (fixed 1 damage per absorbed clash).
- Damage dealt in matches the character lost.
- **Damage from drawn matches** — the damage occurred regardless of match outcome; the tiebreaker rewards aggressive play across all contested matches.

Higher total damage dealt ranks higher.

### Fallback

This three-criterion chain produces a definitive ranking in nearly all cases — total damage dealt is unique across sufficient matches. If a true tie somehow remains after all three criteria (statistically near-impossible in practice), resolve with a **d2 flip** between the two tied characters. If more than two characters remain tied, eliminate them in sequence: d2 between the first two, then d2 between the winner and the next tied character, etc.

---

## 4. Group Seeding

**Method:** Constrained random seeding.

### Algorithm

1. Shuffle all 64 characters randomly (uniform random permutation).
2. Assign characters to groups in shuffle order: position 1 → Group A, position 2 → Group B, position 3 → Group C, position 4 → Group D, position 5 → Group A, ... (round-robin over groups in order).
3. **Archetype check:** After assignment, check each group: does any group contain more than 2 characters with the same `archetype` field value?
4. If yes: identify a violating character (one of the 3+ same-archetype characters). Randomly select a character in another group that currently has fewer than 2 of that archetype. Swap the two characters between their groups.
5. Repeat the check. Continue swapping until all groups satisfy the constraint (no group has more than 2 of any single archetype) or until **100 swap attempts** have been made.
6. If 100 attempts are exceeded, log a warning and accept the best assignment found (fewest violations).

**Archetype field:** The `archetype` field on each character record is the sole input to the constraint check. The engine does not perform stat analysis during seeding.

**Fallback rationale:** The fallback ensures seeding always completes. The constraint is a soft quality guideline to ensure each group has archetype variety; it is not a hard invariant.

---

## 5. Playoff Bracket — Structure and Seeding

### Structure

**32-character single-elimination bracket** divided into 4 quadrants of 8 characters each.

```
Quadrant 1 (positions 1–8):   Group A advancers
Quadrant 2 (positions 9–16):  Group B advancers
Quadrant 3 (positions 17–24): Group C advancers
Quadrant 4 (positions 25–32): Group D advancers
```

### Seeding from group stage

Each group produces 8 advancers ranked 1st–8th by Swiss standing (win total) + tiebreaker chain.

- Group A's 1st-place advancer → bracket position 1 (top seed of Quadrant 1)
- Group A's 8th-place advancer → bracket position 8 (bottom seed of Quadrant 1)
- Group B fills positions 9–16 in the same rank order.
- Groups C and D fill positions 17–24 and 25–32 respectively.

### Same-group separation guarantee

All advancers from the same group are placed in the same quadrant. Two characters from the same group are therefore in the same quadrant and **cannot meet before the quarterfinals** (when quadrants merge). This is the same-group separation requirement from `docs/open_questions_resolved.md Q4`.

### Bracket match generation

**Round of 32 (first playoff round):** Within each quadrant, pair by seed: position 1 vs. position 8, position 2 vs. position 7, position 3 vs. position 6, position 4 vs. position 5. Across the full bracket: position 1 vs. 32, 2 vs. 31, 3 vs. 30, ..., 16 vs. 17.

Winners advance; losers are eliminated. The bracket is fixed after seeding — **no re-seeding between playoff rounds**.

---

## 6. Match Result Record

Every match (group stage and playoff) must produce a structured result record. All fields are required.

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

### Field definitions

| Field | Type | Description |
|-------|------|-------------|
| `match_id` | string | Unique identifier; format: `{group}_{round_type}_r{round}_m{match_num}` |
| `round_type` | string | `"group_stage"` or `"playoff"` |
| `group` | string | Group letter (`"A"`, `"B"`, `"C"`, `"D"`); `null` for playoff matches |
| `round_number` | int | Round within group (1–5) or playoff round number |
| `character_a` | string | Character ID |
| `character_b` | string | Character ID |
| `winner` | string | Character ID of winner; `null` on draw |
| `outcome` | string | One of the outcome values below |
| `rounds_played` | int | Number of complete rounds before match ended |
| `final_hp_winner` | int | Winner's remaining HP at match end; `null` on draw |
| `final_hp_loser` | int | Loser's remaining HP at match end; `null` on draw |
| `total_damage_dealt_a` | int | Total `final_damage` dealt by character_a across all rounds |
| `total_damage_dealt_b` | int | Total `final_damage` dealt by character_b across all rounds |
| `skills_triggered` | array | List of `skill.id` values that fired at least once in the match |
| `draw` | boolean | `true` if match ended in a draw |
| `log_ref` | string | Path to the full round-by-round log file |

### Outcome values

| Outcome | Trigger |
|---------|---------|
| `hp_eliminated` | A character's HP reached 0 |
| `morale_collapse` | A character's morale reached 0 (auto-concede) |
| `morale_check_failed` | A character failed a morale check roll |
| `round_cap_hp` | Round 30 reached; higher HP wins |
| `round_cap_morale` | Round 30 reached; HP tied; higher morale wins |
| `round_cap_flip` | Round 30 reached; HP and morale tied; d2 flip |
| `draw` | Both characters eliminated or both conceded in same round |

**`total_damage_dealt_a` and `total_damage_dealt_b` are required on every record**, including matches that end in a draw and matches the character lost. These fields are the input to Criterion 3 of the tiebreaker chain. Omitting them makes tiebreaker calculation impossible.

---

## References

- `docs/open_questions_resolved.md` Q3 (tiebreaker chain), Q4 (bracket separation), Q5 (constrained seeding)
- `docs/combat_mechanics.md` — match outcomes and damage calculation
- `docs/references/balancing_research.md § Tournament Format`
- PRD.md §13 (Tournament Structure), §14 (Tiebreaker and Seeding Rules)
