# Dominions 6 — Mechanics Reference

Extracted from Dom6manual.pdf for use in ChmoxoGame design.
Values marked [UNCONFIRMED] could not be verified from the manual text.

---

## Fatigue

### Accumulation

**Combat units (melee):**
- Each time a unit attacks, it gains fatigue equal to its current **Encumbrance** value.
- Units with multiple wielded weapons gain +1 encumbrance per weapon after the first, which feeds directly into fatigue per attack.
- Dancing weapons (magic floating weapons) attack independently and do **not** cause fatigue to their owner.

**Spellcasters:**
- Casting a spell costs the listed spell fatigue value.
- For each skill level the caster exceeds the spell's minimum path requirement, the fatigue cost is divided by (1 + excess skill levels). Specifically: 1 extra skill level = 1/2 fatigue; 2 extra = 1/3; 3 extra = 1/4; and so on.
- In addition to spell fatigue, casters incur fatigue equal to their **base Encumbrance + 2 × Encumbrance of any armor worn** per spell cast. This armor penalty is NOT reduced by skill level bonuses.
- The Magic dominion scale reduces all spellcasting fatigue by 10% per scale level; Drain scale increases it by 10% per level.

**Other fatigue sources:**
- Fatigue damage from spells, clouds, and special attacks adds directly to a unit's fatigue total rather than reducing hit points.
- Cold damage may cause freezing: a frozen unit takes an additional 2d6 fatigue per round until it thaws.
- Profuse bleeding causes 10 fatigue per round (plus HP damage).
- Elemental resistances give double protection against fatigue-type damage (e.g., Shock Resistance 5 reduces fatigue from thunder by 10).

### Penalties

| Fatigue Level | Penalty |
|---|---|
| Per 10 points (rounded down) | −1 Defense |
| Per 20 points (rounded down) | −1 Attack |
| 100+ | Unconscious — cannot attack or defend |
| 200+ | Each additional fatigue damage beyond 200 deals hit point damage instead |

These penalties apply to both attack rolls and defense rolls in the melee and missile resolution formulas (see Combat Resolution).

For missile defense, the formula is:
`Defender roll: DRN + (shield parry × 2) − (Fatigue / 20)`

Armor-defeating hits are also influenced by fatigue:
- Protection roll of 3 → armor defeating hit against targets with 50+ fatigue
- Protection roll of 4 → armor defeating hit against targets with 100+ fatigue
- Unconscious/immobilized units count as having **100 fatigue** for armor-defeating purposes.

**Poison interaction:** A poisoned unit's attack and defense are reduced by 25% for every dose equal to its full HP, capped at 50% penalty. This is separate from the fatigue penalty system.

### Cap and Overflow

- Hard cap: **200 fatigue maximum**.
- At 100 fatigue: unit falls **unconscious** (cannot act). Each round while unconscious, the unit recovers 5 fatigue until it drops below 100 and regains consciousness.
- At 200 fatigue: further fatigue damage deals 1 HP per 50 fatigue points inflicted. If fewer than 50 fatigue points are inflicted on a unit already at 200, the chance of taking 1 HP damage is (fatigue points inflicted × 2)%.

### Reset

- The manual does not explicitly state whether fatigue resets between battles. [UNCONFIRMED]
- Within a battle, fatigue does not reset between rounds — it accumulates throughout the entire engagement.
- Unconscious units recover 5 fatigue per round while unconscious.
- Certain spells (Reinvigoration, Relief) reduce fatigue mid-battle.
- Using a magic gem restores fatigue [UNCONFIRMED — exact amount not stated in the manual; the text says gems can "reduce fatigue"].

### Stats That Resist or Reduce Fatigue Gain

- **Low Encumbrance:** The primary stat controlling fatigue gain per attack. Unencumbered units (Enc 0) gain 0 fatigue from attacking.
- **Encumbrance** is listed on every unit's stat block (abbreviated `Enc`). Typical values: light/naked = 0–3; medium armor = 4–6; heavy armor = 6+.
- **Magic scale** reduces spellcasting fatigue by 10% per level.
- **Elemental resistances** halve fatigue damage from matching damage types.
- **Life Drain** attacks restore fatigue: a hit reduces the attacker's fatigue by `damage × 2` (up to the target's max HP at 150% + 10).

---

## Morale

### What Morale Represents

Morale is tracked at the **squad level**, not the individual unit level. The squad's effective morale is the **average of all member unit morale ratings**, then modified by leadership, formation, dominion, and other bonuses.

### Triggers for Morale Checks

A squad checks morale if any of the following occur (at most once per turn):
1. The squad has suffered **"heavy losses"** since the last check AND total casualties are at least 20%.
   - "Heavy losses" = 1 wound per every 2 squad members. A "wound" = taking damage that reduces a unit to 80% or less of its normal HP. Once below 80%, every additional hit (even for 1 HP) also counts.
2. The squad has **4 or fewer units remaining** and at least one took damage this round.
3. The squad is **near a Fear-causing monster** (e.g., an Abomination with Fear +10).
4. The squad has been **frightened** by a magic effect.
5. Additional triggers exist [UNCONFIRMED — the TOC mentions several; the full list was cut off].

**Army-level rout:** Once an army has taken **75% of its total hit point value** in casualties, it automatically routs. Mounts count for only 25% of HP toward this total; Province Defence units and Slaves similarly reduced (25% and 50% respectively).

### Morale Check Mechanics

```
Morale roll: squad morale + DRN + survivor bonus (0–5)
Fear roll:   14 + DRN
```

If the **fear roll exceeds the morale roll**, the squad routs. The "fear roll" applies to all morale checks, not just fear effects.

The survivor bonus ranges from 0–5 and reflects how many of the original squad is still alive (the manual does not give the exact table for each value [UNCONFIRMED]).

### Morale Bonuses (Additive Modifiers)

- **Friendly dominion:** +1
- **Home province** (province where recruited): +1
- **Commander leadership bonus:** variable (click Leadership attribute in-game to see exact value)
  - Leadership 10: −1 per squad; −1 per squad beyond first (5 squads = −5 total)
  - Leadership 50: no penalty for 1–2 squads; −1 per squad above 2
  - Leadership 100: +1 for up to 3 squads; −1 per squad above 3
  - Leadership 150: +2 for up to 4 squads; −1 if fifth squad added
  - Leadership 200: +3 for all five squads
  (These bonuses are based on the **base** leadership rating, not experience-boosted leadership)
- **Inspirational ability** on commander: +1 per level (can be negative)
- **Standard ability** in squad: +X (only the highest standard in the squad counts)
- **Sparse line formation:** −1 morale
- **Skirmish formation:** −1 morale
- **Mixing undisciplined units** with normal: entire squad treated as undisciplined, −1 morale
- **Mixing undead with living:** −1 morale
- **Mixing demons with normal units:** −1 morale
- **Berserk (going berserk):** unit fights until dead, does not rout; triggered by wound + passing morale check vs. 12
- **Frightened:** morale lowered by up to 5 points; does not force an automatic check
- **Fear effect:** forces check; base check vs. 10; Fear +10 forces check vs. 12 (every +5 Fear = +1 to check difficulty)
- **Magic bonus to morale:** ranges from −10 to +1; recovers by +1 approximately every 2 rounds if negative; a positive bonus lasts the entire battle

**Mindless units** have a fixed morale of **50** and never rout as long as a suitable commander is present. Without a commander, they suffer mindless dissolution (33% chance per turn of vanishing).

### Morale Collapse Mechanics

**Squad rout:** The entire squad flees toward the map edge and exits the battlefield. Routing units continue taking ongoing damage (poison, burning, bleeding, etc.) once they leave the map — they may die before finding help. A routed unit that exits to an enemy-controlled province is destroyed.

**Army rout:** Triggered automatically at 75% HP casualties. Survivors scatter to adjacent provinces; a commander must collect them.

**Mounted unit rout:** If a mount breaks from a fear effect, the rider is thrown off and both rout separately. Normal army rout checks affect the rider only; the rider flees together with the mount.

**Mindless units:** Cannot rout; dissolve instead.

**Magic beings and undead:** Subject to banishment; may break individually from magic fear effects (fail easy morale check) rather than forcing the whole squad to rout.

### Mid-Battle Morale Recovery

- The morale magic bonus recovers by +1 approximately every 2 rounds if it is negative.
- A positive morale bonus lasts for the entire battle.
- There is no general mid-battle HP-based morale recovery mechanism stated in the manual.

---

## Combat Resolution

### DRN System

All rolls in Dominions 6 use the **DRN (Dominions Random Number)**: an open-ended 2d6 roll. If either die shows a 6, subtract 1 from that die and re-roll it, adding to the total. This can repeat indefinitely, making very large results possible (though rare).

A lowercase **drn** = one open-ended d6.

**Probability table (chance of beating opponent's DRN by a given margin):**

| Difference | Hit Chance |
|---|---|
| −10 | 3% |
| −5 | 14% |
| 0 | 46% |
| +1 | 54% |
| +5 | 82% |
| +10 | 95% |

At equal stats (difference = 0), the attacker has a **46%** chance of beating the defender's roll.

### Melee Attack Roll

```
Attack roll:  attacker's Attack attribute + DRN − fatigue penalty
Defense roll: defender's Defense attribute + DRN − fatigue penalty
```

- Fatigue penalty to attack: −1 per 20 fatigue (rounded down).
- Fatigue penalty to defense: −1 per 10 fatigue (rounded down).
- If the attack roll exceeds the defense roll, a hit is scored.

**Shield interaction:** A hit is a shield hit unless the attack beats the **combined value of target's defense + shield's Parry value + DRN**. If it is a shield hit, the shield's Protection is added to the protection roll.

Example from the manual: A Heavy Infantry unit with base defense 10, +1 from sword, −2 from armor, −1 from shield = effective defense 8; with shield Parry 4, total defense to avoid a clean hit = 12.

### Damage Calculation

```
Damage roll:     attacker's Strength + weapon Damage attribute + DRN
Protection roll: defender's Protection attribute + DRN (+ shield Protection if a shield hit)
```

Net damage = Damage roll − Protection roll. If negative, no damage is dealt.

**Weapon type modifiers to damage:**
- **Two-handed weapons:** add 125% of Strength to damage.
- **Piercing weapons:** reduce target's Protection by 15% before calculation. Armor-Piercing ability reduces it by 50%; these stack for a total 65% reduction.
- **Slashing weapons:** deal 25% more damage **after** Protection is deducted. Blunt weapons: 25% more **before** Protection on head hits; 25% toward shield destruction.
- **Underwater:** slashing/blunt weapons take an attack penalty equal to weapon length; piercing weapons do not.

**Armor-defeating hits:** A very low protection roll bypasses 25% of Protection:
- Protection roll of 2 → always armor defeating
- Protection roll of 3 → armor defeating vs. targets with 50+ fatigue
- Protection roll of 4 → armor defeating vs. targets with 100+ fatigue

### Precision and Missile Hit Chance

For missile combat:
```
Attacker roll: DRN + (size points in target square) / 2 + 2 (if magic weapon)
Defender roll: DRN + (shield parry × 2) − (fatigue / 20)
```

**Deviation:** If the range from attacker to target is greater than `Precision / 2 − 2`, the missile deviates. Deviation amount = `range × 1.25 / Precision`. Deviation direction is randomly distributed on a bell curve.

For **spells**, Precision is the sum of the mage's Precision attribute and the spell's Precision rating. Spells have their own listed Precision value in the spell tables (abbreviated `Pre`).

### Hit Locations

- 50% chance: torso
- 20% chance: arms
- 20% chance: legs
- 10% chance: head

To score a head hit: `attacker size + weapon length ≥ target size`. Requirement is reduced by 1 for torso hits, by 2 for arm hits. Some monsters (dragons, lizards) are lower-slung: two steps easier to reach. Four-footed beings (elephants, wolves): one step easier.

### Critical Hits / Armor-Defeating

No traditional "crit" system. Instead, a very low **protection roll** triggers an armor-defeating hit that bypasses 25% of Protection. High fatigue on the defender dramatically increases the chance of these near-crit outcomes.

### Melee Attack Sequence (Order of Resolution)

1. Determine target unit/mount
2. Early strikeback effects (Awe, Gorgon gaze, etc.) — attack aborted if attacker immobilized
3. Check for **Repel** — abort attack if repelled
4. Strikeback effects (Slimer, Sight Vengeance, Horror Mark)
5. **Attack and Defence rolls** — if miss, abort
6. **Damage and Protection rolls** (including shield protection if a shield hit)
7. Defensive abilities (Mirror Image, Luck, Mossbody, etc.)
8. **Deal damage** to target and any hit shields

---

## Stat Ranges and Budget

### Design Approach

Dominions 6 uses **fixed stat blocks per unit type** — there is no point-buy system for individual units at recruitment. Pretender god creation uses a point budget (450 points for pretenders, 400 for disciples), but regular units have fixed, preset stats determined by the developer.

Unit stats scale loosely with gold cost and faction identity. There is no hard cap documented in the manual on individual stats, but practical values follow consistent patterns observable in the stat blocks.

### Concrete Unit Examples

**Stat abbreviations:** HP = hit points, Prot = armor protection, MR = magic resistance, Mor = morale, Str = strength, Att = attack, Def = defense, Prec = precision, Enc = encumbrance, CS = combat speed, MM = map movement.

---

**Fir Bolg Militia** (Fomoria, basic light infantry)
`Gold 10, Res 5, Rec 11`
`HP 13, Prot 4, MR 13, Mor 9, Str 11, Att 10, Def 14, Prec 10, Enc 5, CS 12, MM 16`
Weapon: Bronze Spear

---

**Ulm Archer** (Ulm, basic ranged infantry)
`Gold 10, Res 6, Rec 9`
`HP 12, Prot 4, MR 8, Mor 11, Str 11, Att 10, Def 11, Prec 11, Enc 3, CS 13, MM 18`
Weapon: Short Sword, Short Bow

---

**Ulm Iron Warrior** (Ulm, medium/heavy infantry)
`Gold 14, Res 13, Rec 18`
`HP 14, Prot 13, MR 8, Mor 13, Str 13, Att 12, Def 9, Prec 10, Enc 5, CS 11, MM 14`
Weapon: Maul

---

**Ulm Steel Warrior** (Ulm, elite infantry, capital-only)
`Gold 28, Res 17, Rec 31`
`HP 15, Prot 13, MR 8, Mor 14, Str 13, Att 13, Def 13, Prec 10, Enc 5, CS 11, MM 14`
Weapon: Great Sword

---

**Vanjarl of Vanheim** (elite magical cavalry commander, referenced in the manual's own attack example)
`Gold 440, Res 18, Rec 2`
`HP 15, Prot 13, MR 17, Mor 14, Str 13, Att 14, Def 22, Prec 14, Enc 4, CS 13, MM 14`
Magic: A2G1B1H2; Weapon: Broad Sword, Javelin; Mount: Fay Horse

---

**Fomorian Giant** (giant unit, sacred, capital-only)
`Gold 75, Res 37, Rec 37`
`HP 64, Prot 14, MR 15, Mor 14, Str 24, Att 11, Def 12, Prec 8, Enc 5, CS 15, MM 18`
Weapon: Bronze Spear, Javelin

---

**Golem** (summoned construct via Astral ritual level 6)
`HP 85, Prot 6, MR 18, Mor 50, Str 25, Att 8, Def 7, Prec 7, Enc 0, CS 10, MM 22`
Special: Inanimate, Magic, Mindless, Piercing/Slashing Resistance; Magic Leadership 40

---

**Abomination** (Astral level 9 summoned monster — among the most powerful units)
`HP 266, Prot 5, MR 20, Mor 18, Str 20, Att 15, Def 8, Prec 8, Enc 1, CS 6, MM 16`
Special: Regen 10%, Fear +10, Darkvision 100; Weapons: Life Drain Tentacle ×3, Gaze of Death

---

### Observed Stat Ranges

| Stat | Weak (militia) | Average (trained soldier) | Elite (named hero/monster) | Notes |
|---|---|---|---|---|
| HP | 5–15 | 10–20 | 15–266 | Golems/constructs at high end |
| Prot | 0–5 | 8–15 | 13–22 | Armor-dependent; constructs low |
| MR | 8–10 | 10–14 | 15–20 | Scales with magic affinity |
| Morale | 9–10 | 11–13 | 14–18 (50 for mindless) | Mindless = always 50 |
| Str | 9–11 | 10–13 | 13–25 | Giants/golems at high end |
| Att | 8–10 | 10–12 | 13–15 | Very high is rare (Abomination 15) |
| Def | 7–10 | 9–13 | 14–22 | Vanjarl 22 is exceptional |
| Prec | 5–10 | 10–12 | 13–15 | |
| Enc | 2–5 | 3–6 | 0–6 | Inanimate/undead often 0 |

### Point-Buy and Budgeting

- Regular units: no player-facing point budget. Stats are fixed at design time per unit type.
- **Pretender creation:** 450 points (pretenders), 400 (disciples). Points allocated across physical form, magic paths, dominion strength, and scales.
  - Scales: each click costs or refunds 40 points.
  - Magic paths: first level in a new path costs 10 points [UNCONFIRMED — exact per-level costs not confirmed in the pages read]; higher levels cost more.
- **XP-based stat growth** (all units): stats improve at fixed XP thresholds:

| XP | Att | Def | Prec | Str | HP | Enc | MR | Morale | Ldr | RP |
|---|---|---|---|---|---|---|---|---|---|---|
| 15 | +1 | +1 | +1 | — | — | — | — | +1 | +25 | +1 |
| 50 | +1 | +1 | +1 | — | — | — | — | +1 | +50 | +1 |
| 100 | +1 | +1 | +1 | +1 | +1 | — | — | +1 | +50 | +1 |
| 200 | +1 | +1 | +1 | — | +1 | −1 | — | +1 | +50 | +1 |
| 400 | +1 | +1 | +1 | +1 | +1 | — | +1 | +1 | +50 | +1 |

(Enc reduction at 200 XP means the unit becomes less fatigued per attack — this is a significant mechanical benefit.)

### Diminishing Returns and Hard Caps

- The manual documents no diminishing returns on individual combat stats (Attack, Defense, Strength, etc.) at the unit design level.
- Fatigue has a hard cap of 200.
- The morale magic bonus has a documented range of −10 to +1.
- Magic resistance is not capped in the manual text; in practice, 50 resistance = complete immunity to matching damage type.
- Leadership bonuses from experience are based on **base** leadership, not experience-boosted leadership — so experience does not compound the morale bonus from leadership.
- Life Drain cannot raise a unit above 150% of its maximum HP + 10.
