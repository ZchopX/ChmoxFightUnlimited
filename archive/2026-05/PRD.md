# ChmoxoGame — Product Requirements Document

**Version:** 0.1  
**Date:** 2026-05-21  
**Status:** Draft

---

## 1. Executive Summary

ChmoxoGame is a fully automated tournament battle simulator. 64 unique female characters compete in a structured tournament — Swiss-format group stages followed by a single-elimination playoff bracket — with all combat resolved by the game engine. The player observes; they do not intervene. The aesthetic and competitive spirit draw from the anime *Keijo!!!!!!* (Hip Whip Girl). Combat mechanics are D&D-inspired: dice rolls with stat weighting, fatigue accumulation, and morale degradation.

This repository contains **game logic design documentation and the core combat/tournament engine**. The Unity visual layer is a future phase.

---

## 2. Mission and Principles

**Mission:** Deliver a deterministic-but-surprising automated tournament experience where character identity (stats + one skill) creates meaningful match variety and emergent drama.

**Principles:**
- **Stats matter more than luck.** Randomness adds texture; it does not override the stat gap.
- **One skill per character.** Complexity lives in variety across 64 characters, not in per-character ability bloat.
- **Transparency over magic.** Combat resolution must be explainable by a readable log — every outcome traceable to a stat, roll, or skill trigger.
- **Design for the skeleton first.** Logic before visuals. The engine must be Unity-agnostic until integration begins.

---

## 3. Target Users

| User | Description |
|------|-------------|
| Primary | Player who launches a tournament, watches it unfold, and follows the bracket narrative |
| Secondary | Designer/developer tuning character stats and skill balance |

> **Assumption:** Single-player only. No multiplayer, no online features in scope.

---

## 4. MVP Scope

### In Scope
- 64 character definitions (stats + skill + archetype label)
- Combat resolution engine (turn-based, automated)
- Swiss group stage manager (4 groups × 16 characters)
- Playoff bracket manager (Round of 32 through Final)
- Match log output (text-based, human-readable)
- Skill system: passive and rule-triggered active skills
- Fatigue and Morale subsystems

### Out of Scope (this repo)
- Unity integration or any visual rendering
- Sound, animation, UI/UX
- Player-controlled combat
- Online features, leaderboards, save/load persistence
- Procedural character generation
- Localization

---

## 5. User Stories

| # | Story | Acceptance Criteria |
|---|-------|---------------------|
| U1 | As a player, I want to start a full 64-character tournament and receive a champion. | Tournament runs to completion without errors; one champion declared. |
| U2 | As a player, I want to read a match log and understand why a character won or lost. | Every round in the log shows: attacker, defender, roll result, damage, HP remaining, status effects. |
| U3 | As a player, I want to see the bracket update after each group stage round. | Standings update correctly after each match; 32 characters advance. |
| U4 | As a designer, I want to define a character in a single data file. | Adding a new character requires editing only one file/record with no code changes. |
| U5 | As a designer, I want to define a skill as either a passive or a trigger-condition rule. | Skill fires at correct conditions; passive applies every applicable calculation. |
| U6 | As a player, I want to follow a specific character through the bracket. | Character's full match history is retrievable by name/ID. |

---

## 6. Architecture and Technical Patterns

```
ChmoxoGame/
├── docs/               # Design documentation (this PRD, combat spec, character bible)
├── data/
│   └── characters/     # One JSON/YAML per character (or single roster file)
├── engine/
│   ├── combat.cs       # Combat round resolution
│   ├── stats.cs        # Stat definitions, modifiers, derived values
│   ├── skills.cs       # Skill registry and trigger evaluation
│   ├── fatigue.cs      # Fatigue accumulation and penalty curves
│   ├── morale.cs       # Morale degradation and recovery rules
│   └── tournament/
│       ├── swiss.cs    # Swiss pairing and standing logic
│       └── bracket.cs  # Playoff bracket management
├── output/
│   └── logs/           # Match logs, bracket snapshots
└── PRD.md
```

**Patterns:**
- Engine modules are **pure logic** — no Unity dependencies. Designed for later wrapping in a Unity MonoBehaviour or service layer.
- Character data is **data-driven** (JSON or ScriptableObjects in Unity later). No character hardcoded in engine code.
- Skills are registered in a **skill registry** and resolved by the engine via condition evaluation — no switch/case per character.

> **Assumption:** Initial implementation language is C# (Unity-compatible). Logic modules can be prototyped as standalone C# console projects before Unity integration.

---

## 7. Feature Breakdown

### 7.1 Character System

Each character is defined by:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `name` | string | Display name |
| `archetype` | string | Flavor label (e.g. "Striker", "Ironwall") — no mechanical effect |
| `hp` | int | Hit Points — character is eliminated at 0 |
| `strength` | int | Governs attack power in the clash |
| `agility` | int | Governs initiative — who strikes first each round |
| `balance` | int | Governs stability (clash defence) and fatigue resistance |
| `morale` | int | Starting morale value; degrades during combat |
| `fatigue_rate` | int | How quickly fatigue accumulates per round |
| `skill` | SkillRef | Reference to one skill definition |

**Stat ranges:** 1–20 per stat. Total budget: 60 points per character. Per-stat cap: 16. Characters may have high peaks in 1–2 stats and below-average in others to create identity.

---

### 7.2 Combat System

#### Overview
Combat is turn-based and fully automated. Each **round** consists of two **exchanges** (each character attacks once). A match ends when one character's HP reaches 0 or morale collapses (see Morale).

#### Initiative
At the start of each round, the character with the higher Agility modifier strikes first. On a tie, resolve with a d2 flip.

`initiative_modifier = floor((agility - 10) / 2)`

#### Clash Resolution
Every attack connects — the question is how effectively. Each character rolls attack power against the defender's stability:

```
attack_power = d6 + strength_modifier(attacker)
stability    = d6 + balance_modifier(defender)
margin       = attack_power - stability
```

Modifiers are derived: `modifier = floor((stat - 10) / 2)`

| Margin | Outcome | Effect |
|--------|---------|--------|
| ≥ 4 | **Clean hit** | Full damage roll |
| 1 – 3 | **Glancing hit** | Half damage roll (round down, min 1) |
| ≤ 0 | **Absorbed** | Attacker gains +5 fatigue (over-commitment); defender takes 1 damage |

#### Damage Roll (on a hit)
```
damage = d6 + strength_modifier(attacker)
damage = max(1, damage)
```
Applied in full on a clean hit; halved (min 1) on a glancing hit.

#### Fatigue
- Each round, each character gains `fatigue_rate` fatigue points.
- At the end of each round, each character recovers `floor(balance / 5)` fatigue passively.
- Fatigue applies a penalty to attack power rolls only: `-1` per 10 fatigue accumulated.
- Balance reduces fatigue gain: effective gain = `fatigue_rate - floor(balance / 5)`.
- An absorbed clash adds +5 fatigue to the attacker immediately.
- Fatigue does **not** reset between rounds within a match. It resets between matches.

#### Morale
Morale is a **surrender resistance** stat, not a combat modifier. It does not affect attack or stability rolls. Instead, at the end of every round a morale check is rolled — fail it and the character concedes.

**Morale degradation** (reduces the current morale pool):
- `-1` per **clean hit** received
- `0` per **glancing hit** — partial blows don't shake confidence
- `0` on an **absorbed** clash — defender held their ground, no morale loss
- `-1` per round if HP is below 30% of max

**Morale check** (end of every round):
```
morale_roll = current_morale + d6
difficulty   = 3 + d6

if difficulty > morale_roll → character concedes (counts as a loss)
```

**Fail probability at key morale levels (threshold = 3):**

| Current morale | Fail chance per round | Reached after N clean hits (from morale 12) |
|---|---|---|
| ≥ 8 | ≤ 3% | 0–4 hits |
| 6 | 17% | 6 hits |
| 4 | 42% | 8 hits |
| 2 | 72% | 10 hits |
| 0 | auto-concede | 12 hits |

- Morale reaching 0 triggers automatic concession without a roll.
- Morale does **not** reset between rounds within a match. It resets between matches.

#### Round Log Format (per round)
```
Round 3 | Initiative: [Ayane] (AGI 16) acts first
  [Ayane] clashes [Miori]
  Attack: 4 + 2 (STR) = 6 | Stability: 3 + 1 (BAL) = 4 | Margin: +2 → GLANCING HIT
  Damage: 5 + 2 (STR) = 7 → halved = 3
  Miori HP: 28 → 25 | Morale: 18 → 17
  Morale check — Miori: 17 + 4 = 21 vs 3 + 2 = 5 → HOLDS
  Fatigue — Ayane: 12 | Miori: 9
```

---

### 7.3 Skill System

Each character has exactly one skill. Skills are either **passive** or **active**.

#### Passive Skills
- Apply a permanent modifier to a stat or calculation.
- Evaluated at every relevant calculation step.
- Examples:
  - *Iron Hips*: Balance effectively +3 for dodge threshold calculation.
  - *Relentless*: Fatigue accumulates at half rate.
  - *Berserker*: +2 Strength modifier when HP < 50%.

#### Active Skills
- Have a **trigger condition** and an **effect**.
- Evaluated each round by the engine against current game state.
- Fire at most once per match (unless specified otherwise in the skill definition).
- Examples:
  - *Surge* — trigger: `HP < 30%`, effect: `+5 to next attack roll, +3 damage`.
  - *Second Wind* — trigger: `morale < 5`, effect: `restore 15 morale, +2 HP`.
  - *Rhythm Strike* — trigger: `every 3rd round`, effect: `attack twice this round`.

#### Skill Definition Schema
```json
{
  "id": "surge",
  "name": "Surge",
  "type": "active",
  "trigger": { "condition": "hp_percent_below", "value": 30 },
  "effect": { "attack_roll_bonus": 5, "damage_bonus": 3 },
  "max_uses": 1
}
```

> **Open question:** Can two characters with the same skill exist in the roster, or must all 64 skills be unique?

---

### 7.4 Tournament Structure

#### Group Stage (Swiss)

- 4 groups, 16 characters each.
- Characters are seeded into groups (random or designed seeding — TBD).
- Each group runs Swiss pairings: characters with the same win/loss record are paired each round.
- **Advancement:** characters with record 3-0, 3-1, or 3-2 advance. Eliminated at 3 losses.
- Top 8 per group advance = **32 characters into playoffs**.
- Maximum rounds per group: 5 (enough to produce clear 3W or 3L outcomes for all).

> **Open question:** Tiebreaker rule when more than 8 characters in a group reach 3 wins — use total damage dealt? Head-to-head result?

#### Playoff Bracket (Single Elimination)

| Round | Remaining |
|-------|-----------|
| Round of 32 | 32 → 16 |
| Round of 16 | 16 → 8 |
| Quarterfinals | 8 → 4 |
| Semifinals | 4 → 2 |
| Final | 2 → 1 Champion |

- Seeding into the bracket from group stage: rank by group finish (1st-8th per group).
- Bracket is fixed after seeding — no re-seeding between rounds.

> **Open question:** Should group winners be separated in the bracket (avoid same-group rematch until later rounds)?

---

## 8. Technology Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Game engine | Unity (C#) | Single project from the start — see architecture note below |
| Logic engine | C# (plain `.cs` files in Unity) | Lives under `Assets/Scripts/Engine/`; no MonoBehaviour dependencies |
| Character data | JSON | Loaded from `Assets/StreamingAssets/data/` at runtime |
| Documentation | Markdown | This repo until Unity project is created |
| Reference material | Dominions 6 manual (PDF) | `.agent/references/Dom6manual.pdf` — parse for fatigue/morale/precision mechanics |

### Architecture Decision — Single Unity Project

All engine logic (combat, stats, skills, fatigue, morale, tournament) is written as **plain C# classes with no Unity API dependencies** and placed under `Assets/Scripts/Engine/`. Display and animation code lives separately under `Assets/Scripts/UI/`.

This replaces the earlier approach of a separate `.NET` class library compiled to a `.dll`. Reasons:
- Solo project; the end target is always Unity — a separate repo adds toolchain complexity with no benefit.
- Plain `.cs` files in Unity are identical to standalone C# — same logic, same formulas, no rewriting required.
- Unity batch mode (`-batchmode -nographics`) supports headless simulation runs for the Phase 5 balance suite without opening the editor.

**Constraint:** Engine classes must not import any `UnityEngine` namespace. This keeps them portable and unit-testable outside the editor if needed.

---

## 9. Security and Configuration

Not applicable for MVP (local, single-player, no network, no user auth).

Character data files should be validated on load — malformed stat values or missing skill references should throw a descriptive error, not a silent default.

---

## 10. Data Contracts

### Character Record (JSON)
```json
{
  "id": "ayane_01",
  "name": "Ayane",
  "archetype": "Counter-Striker",
  "stats": {
    "hp": 85,
    "strength": 14,
    "agility": 16,
    "balance": 10,
    "morale": 12,
    "fatigue_rate": 4
  },
  "skill": "surge"
}
```

### Match Result Record
```json
{
  "match_id": "group_a_r1_m1",
  "round_type": "group_stage",
  "group": "A",
  "character_a": "ayane_01",
  "character_b": "miori_03",
  "winner": "ayane_01",
  "rounds": 7,
  "final_hp_winner": 22,
  "skills_triggered": ["surge"],
  "log_ref": "logs/group_a_r1_m1.txt"
}
```

---

## 11. Success Criteria

| Criterion | Measure |
|-----------|---------|
| Tournament completes | Full 64-character tournament runs to one champion without errors |
| Combat is legible | Match log provides full round-by-round trace; developer can verify any outcome manually |
| Stats matter | Win rate correlation with stat total > 0.6 across 100 simulated tournaments |
| Skills fire correctly | Each skill triggers exactly at its defined condition across 1000 match simulations with 0 false positives/negatives |
| Group stage integrity | Exactly 32 characters advance per tournament; no character with 3 losses advances |
| Data-driven characters | New character added via data file alone, zero engine code changes required |

---

## 12. Implementation Phases

### Phase 0 — Research (Current)
Extract the knowledge needed to make informed design decisions before writing specs or content.

- [ ] Parse Dom6 manual (`.agent/references/Dom6manual.pdf`) → extract: fatigue system, morale system, combat precision/attack resolution, stat ranges and budget approach. Output: `docs/references/dominions6_mechanics.md`
- [ ] Web research → stat budget methodology for turn-based games, balancing automated combat simulators, passive/active skill design, tournament bracket balancing. Output: `docs/references/balancing_research.md`
- [ ] Resolve all 6 open questions (see section 15) using research findings

### Phase 1 — Design Finalization
Produce decision-complete specs that the engine can be built directly from.

- [x] PRD (this document)
- [ ] Combat mechanics spec — exact formulas, edge cases, all subsystems (fatigue, morale, morale collapse). Output: `docs/combat_mechanics.md`
- [ ] Stat system spec — confirmed ranges, budget rule, modifier curve. Output: `docs/stat_system.md`
- [ ] Skill system spec — trigger condition catalogue, effect types, schema. Output: `docs/skill_system.md`
- [ ] Tournament rules spec — Swiss pairing algorithm, tiebreakers, playoff seeding. Output: `docs/tournament_rules.md`

### Phase 2 — Engine Core
Built against a small set of mock characters (no real roster needed yet).

- [ ] Stat and modifier system
- [ ] Combat round resolver (attack, dodge, damage)
- [ ] Fatigue subsystem
- [ ] Morale subsystem
- [ ] Skill registry and trigger evaluator
- [ ] Match log writer
- [ ] Mock character set (8–10 characters covering stat extremes and all skill trigger types)

### Phase 3 — Tournament Engine
- [ ] Swiss pairing algorithm
- [ ] Group standing tracker
- [ ] Playoff bracket generator and manager
- [ ] Full tournament runner (end-to-end)

### Phase 4 — Content Creation
Define all 64 characters and their skills once the engine is proven.

- [ ] Skill catalogue — all skill definitions in JSON. Output: `data/skills.json`
- [ ] Character roster — all 64 character stat sheets in JSON. Output: `data/characters.json`
- [ ] Balance audit — verify stat totals, skill power distribution across roster

### Phase 5 — Validation
- [ ] Unit tests for combat resolution
- [ ] Simulation suite (1000 tournaments) for balance checks
- [ ] Stat/skill tuning based on simulation results

### Phase 6 — Unity Integration (future repo / future phase)
- [ ] Port engine to Unity project
- [ ] Wrap logic in MonoBehaviour / service layer
- [ ] Visual layer, animation, UI

---

## 13. Future Considerations

- **Character progression:** stat growth or skill unlocks across a "season" of tournaments.
- **Audience system:** morale effects tied to crowd reaction (Keijo-appropriate flavor).
- **Injury system:** characters who barely advance carry penalties into playoffs.
- **Draft mode:** player picks characters for their "stable" before the tournament.
- **Multiple tournament formats:** double elimination, round robin.

---

## 14. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Stat imbalance makes outcomes predictable | High | High | Simulation suite in Phase 4; budget cap on total stats per character |
| Skills too complex to trigger correctly in automation | Medium | Medium | Strict skill schema; unit test every skill trigger condition |
| Group stage tiebreakers are contentious | Medium | Low | Define tiebreaker rule before coding the Swiss manager |
| Dom6 manual parsing is time-consuming | Low | Low | Extract only relevant mechanics (fatigue, morale, precision) — skip lore and strategy content |
| Unity migration breaks logic engine | Medium | Medium | Keep engine in pure C# with no Unity API dependencies until Phase 5 |

---

## 15. Open Questions

1. Should total stat budget be capped per character to enforce balance parity?
2. Can two characters share the same skill, or are all 64 skills unique?
3. Tiebreaker rule for group stage when more than 8 characters reach 3 wins in a group.
4. Should group winners be bracket-separated to prevent same-group rematches early in playoffs?
5. Initial group seeding: random or designed (e.g., seed by archetype/stat to ensure group variety)?
6. What is the stat value range and baseline? (Suggested: 1–20 per stat, ~60 total budget per character.)
