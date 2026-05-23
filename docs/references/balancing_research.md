# Balancing Research Reference

Web research findings for ChmoxoGame design decisions.
Sources cited inline.

---

## Stat Budget Methodology

### Observed Stat Ranges in Battle Simulators and Tactical RPGs

The following data comes from games where stats feed directly into automated or AI-driven combat — the same design context as ChmoxoGame.

#### Battle Brothers

Core combat stats per unit: HP, Fatigue, Resolve (morale), Initiative, Melee Skill, Melee Defence. All stats operate on a flat numeric scale with no derived modifier step.

| Stat | Weak recruit | Good recruit | Late-game target |
|---|---|---|---|
| HP | 50 | 60–70 | 80+ (frontliner) |
| Melee Skill | 50 | 55–62 | 80+ |
| Melee Defence | 5 | 10–15 | 25+ |
| Fatigue | 90 | 100+ | 120+ |
| Resolve | 35 | 40–45 | 55+ |

Enemy equivalents: Orc Warriors run ~70 Melee Skill and 200+ HP with near-zero Defence — the game intentionally makes their high-offence/low-evasion profile readable as a distinct archetype. The developer blog states **"there are no dump stats"** — every stat contributes to a combat outcome, which prevents any single stat from trivialising others.
Source: [Battle Brothers Developer Blog — Character Stats](https://battlebrothersgame.com/character-stats/); community stat benchmarks via [Steam Community discussions](https://steamcommunity.com/app/365360/discussions/).

**Unit budget system:** Battle Brothers uses a numeric Party Strength score `(level − 1) × 2 + 10` per brother to set encounter difficulty budgets for enemies. Individual enemy "strength values" fill that pool, making the budget a first-class design mechanic even though it is not exposed as a point-buy to the player.

#### XCOM 2

Soldier stats: HP, Aim, Will, Mobility, Dodge. Aim and HP are class-specific and progression-locked; Will is randomly assigned per level.

| Class | Rookie Aim | Colonel Aim | Range |
|---|---|---|---|
| Sharpshooter | 65 | 91 | +26 |
| Ranger | 65 | 80 | +15 |
| Grenadier | 65 | 75 | +10 |
| Specialist | 65 | 80 | +15 |

Classes with the highest Aim (Sharpshooter, +26 progression) have fewer utility perks. The design trades the dominant-stat risk off against ability breadth rather than hard-capping individual stats.
Source: [XCOM 2 Wiki — Stats](https://xcom2.wiki.fextralife.com/Stats); [XCOM 2 class analysis via vigaroe.com](http://www.vigaroe.com).

#### Fire Emblem: Three Houses

Nine stats per unit at Level 1 (HP, Str, Mag, Dex, Spd, Lck, Def, Res, Cha). Observed total stat sums across 10 characters:

| Archetype | Total at Lv1 | Notes |
|---|---|---|
| Yuri (balanced) | 91 | Highest base total |
| Edelgard (physical lord) | 87 | High Str/Def |
| Lysithea (glass-cannon mage) | 67 | Lowest total; highest Magic base (11) |
| Felix (swordsman) | 74 | |
| Dedue (tank) | 74 | Highest Def, lowest Spd |

The spread across archetypes is ~25 points (67–91). Units with lower base totals receive higher percentage stat growth rates per level, enforcing approximate convergence over time. Stat caps per class (unpromoted cap ~20, promoted ~25) prevent any single stat from being stacked indefinitely.
Source: [Serenes Forest — Three Houses base stats](https://serenesforest.net/three-houses/characters/base-stats/); [FEUniverse — Stat Deflation, Growths, Medians](https://feuniverse.us/t/stat-deflation-growths-medians-talking-crunch-and-game-balance/25347).

#### Darkest Dungeon

Six hero combat stats: Max HP, Dodge, Protection (PROT), Speed, Accuracy modifier, Crit Chance, Damage. No shared point budget — archetypes are differentiated by role:

| Class | HP (Lv0) | Dodge | Speed | Damage |
|---|---|---|---|---|
| Leper (tank) | 35 | 0 | 2 | 8–16 |
| Antiquarian (support) | 17 | 5 | 7 | 3–5 |
| Jester (skirmisher) | 23 | 15 | 8 | 5–9 |
| Plague Doctor (debuffer) | 22 | 13 | 8 | 4–9 |

HP and damage scale inversely to Dodge and Speed — there is no unit with high values in all categories. The design uses **specialization trade-offs** as an implicit budget constraint without a stated total.
Source: [Darkest Dungeon Official Wiki — Heroes](https://darkestdungeon.wiki.gg/wiki/Heroes_(Darkest_Dungeon)).

### Preventing One Dominant Stat — Battle Simulator Methods

Across all four games, single-stat dominance is prevented by one or more of:

1. **Role-based ceilings** (XCOM 2, Fire Emblem): classes with the highest values in one combat stat have lower caps or fewer perks in others — tradeoffs are structural, not just budgetary.
2. **No-dump-stat design** (Battle Brothers): every stat serves a distinct function in the combat loop with no overlapping redundancy.
3. **Specialization trade-offs** (Darkest Dungeon): extreme values in one stat correlate with floor values in others; the correlation is part of the archetype identity.
4. **Hard per-stat caps** (Fire Emblem): class caps prevent stacking a single stat past the ceiling regardless of total budget.

### Power Score / Modifier Total

ChmoxoGame uses `floor((stat-10)/2)` as a modifier, following D&D convention. With a budget of 60 across six stats and an average of 10 per stat, the expected modifier total is 0 at perfectly even distribution. Characters concentrating budget into combat-relevant stats will have a positive modifier total. This sum serves as a per-character power-score sanity check — analogous to Battle Brothers' Party Strength value.

### Recommendation for ChmoxoGame

Battle simulator data shows functional budgets range from ~67 (Fire Emblem glass cannon) to ~91 (balanced lord) across nine stats, and from ~250 cumulative (Darkest Dungeon support) to ~350 (Darkest Dungeon tank) across their scale. Normalised to ChmoxoGame's six-stat, 1–20 system:

- **Total stat budget: 60 points** — consistent with the low end of observed totals for a primarily combat-focused stat set, where every stat directly impacts fight outcomes (narrower role than Fire Emblem's nine-stat model which includes magic and luck).
- **Per-stat cap: 16** — prevents the XCOM pattern where class differentiation produces a +26 gap in one stat, which would be decisive on every roll in ChmoxoGame's simpler formula.
- **Audit check:** sum all six `floor((stat-10)/2)` modifiers. Flag any character with a total above +6 for review; that level of positive modifier concentration corresponds to a higher effective power band than intended.

---

## Automated Combat Balance

### The Dice/Stat Ratio Problem

The core tension in automated (no player input) combat is that randomness must be high enough to prevent pure determinism—where the higher-stat character always wins—while remaining low enough that stats are the dominant predictor. This is ChmoxoGame's stated design principle.

**d20 false granularity.** A single d20 roll has a standard deviation of ~5.77. Any modifier of ±1 to ±2 shifts win probability by only ~5–10 percentage points, meaning a character with a +5 attack advantage over its opponent still loses roughly 30% of individual attack rolls to pure chance. This is the "high variance" problem noted in D&D community analysis. Source: [Blood and Spectacles – The False Granularity of the D20](https://bloodandspectacles.blogspot.com/2017/03/wargame-design-false-granularity-of-d20.html); [D&D Beyond forums – High Variance Dice](https://www.dndbeyond.com/forums/d-d-beyond-general/general-discussion/65210-high-varience-dice).

**Academic analysis (Analog Game Studies, 2024):** "Roll to Hit: Comparative Mathematical Probability in Tabletop Role-Playing Games" (December 2024) documents that with a +5 modifier vs. AC 15, success probability is 60%; a character with no modifier has 30% success against the same DC. The modifier closes or opens a 30-percentage-point gap per roll—meaningful, but not decisive on any single attack. Source: [Analog Game Studies – Roll to Hit](https://analoggamestudies.org/2024/12/roll-to-hit-comparative-mathematical-probability-in-tabletop-role-playing-games/).

**Practical dice/stat ratio recommendation:**
Per-roll modifier impact should be roughly **1–3 percentage points per +1 modifier on a d20**. With D&D's floor((stat-10)/2) formula a stat of 16 gives +3, shifting hit probability by ~15 pp versus a stat-10 baseline. Over a multi-round combat this compounds: across 10 attack rolls a +3 attacker will land ~1.5 more hits than a baseline attacker, which translates to ~0.75 expected extra d6 damage per stat point of advantage above the midpoint. This is a manageable upset window—upsets remain possible but stat gaps above 4 points in a combat-relevant stat become decisive over full-length fights. If upsets feel too frequent, reduce dice size (d12 or 2d6 instead of d20 for attack resolution); if stat gaps feel deterministic, increase dice size.

### Fatigue and Morale as Balancing Knobs

**Battle Brothers** is the most detailed public implementation of both mechanics in turn-based automated combat:
- Fatigue penalizes Initiative at a 1:1 ratio: every point of accumulated fatigue lowers initiative by 1, meaning fatigued units act later each round and lose effective turns.
- Morale has six states. Each state applies a multiplicative modifier to relevant stats (e.g., Confident = +10% to combat stats). Dropping to the "Fleeing" state applies a −1000 initiative penalty (acts last), cancels defensive stances, and is treated as a functional loss condition.
Sources: [Battle Brothers Wiki – Combat Mechanics](https://battlebrothers.fandom.com/wiki/Combat_Mechanics); [Battle Brothers Wiki – Morale](https://battlebrothers.fandom.com/wiki/Morale); [Battle Brothers Developer Blog – Character Stats](https://battlebrothersgame.com/character-stats/).

**Design implication for ChmoxoGame:** Fatigue_rate as a stat that controls how quickly Fatigue accumulates, and Morale as a degrading multiplier, replicates the Battle Brothers model closely. The key balancing knobs are:
- **Fatigue threshold:** At what accumulated fatigue value do attack/damage penalties kick in? Setting this at 50% of maximum Fatigue before penalties begin means short fights are largely unaffected, while long fights heavily punish high-Fatigue_rate characters—rewarding defensive or fast-closing builds.
- **Morale collapse threshold:** A morale value of 0 triggering match loss (your current design) mirrors the "Fleeing" collapse mechanic in Battle Brothers, where the collapse is functionally irreversible once triggered.

### Simulation Test Methodology

**Monte Carlo / repeated simulation approach:** Run N simulated matches between each pair of character archetypes, record win rates, and measure whether observed win-rate differences are statistically significant. For a confidence interval of ±3% at 95% confidence, the required sample size is approximately:

    n = (1.96² × 0.5 × 0.5) / 0.03² ≈ 1,068 matches per matchup

Rounding up, **1,000–2,000 matches per matchup** provides reliable win-rate estimates. Source: statistical formula documented in [arXiv – Exploring the Difficulty of Estimating Win Probability: A Simulation Study](https://arxiv.org/pdf/2406.16171).

**Practical test matrix for ChmoxoGame:**
1. Create archetype characters that stress-test extremes: a "glass cannon" (max Strength/Agility, floor HP/Morale), a "tank" (max HP/Balance, floor Strength), a "marathon fighter" (low Fatigue_rate, moderate everything else).
2. Run 1,000 simulated matches for each archetype pair.
3. Flag any matchup where one side wins >65% of matches as a balance issue requiring stat adjustment.
4. Confirm that a stat gap of ≤6 total budget points between two characters of similar archetype keeps win rates in the 45–55% range (close to coin-flip territory), consistent with ChmoxoGame's stated design goal.

Source: methodology described in [arXiv – Simulation-Driven Balancing of Competitive Game Levels with RL](https://arxiv.org/pdf/2503.18748); [ResearchGate – Monte-Carlo Simulation Balancing](https://www.researchgate.net/publication/221345863_Monte-Carlo_simulation_balancing).

---

## Skill Design

### Scoping Passive Skills to Avoid Dominant Strategies

Passive traits in battle simulators fall into two categories observed across Darkest Dungeon and Battle Brothers:

1. **Always-active unconditional modifiers** — flat stat bonuses that apply every round with no conditions (e.g., Battle Brothers' *Strong*: +10 Fatigue capacity; Darkest Dungeon's *Tough*: +10% Max HP). These are safe because their magnitude is small and they affect a secondary stat, not a primary attack/damage roll directly.
2. **Conditional modifiers** — apply only when a specific combat condition is met (e.g., Darkest Dungeon's *Clutch Hitter*: +5% Crit if HP < 50%; Battle Brothers' *Determined*: starts combat at Confident morale). These can have higher magnitude because they may never fire in a short or one-sided fight.

The practical scoping rule from both games: **unconditional passives should modify secondary or supporting stats** (Fatigue cap, morale floor, HP pool); **primary combat stats** (attack roll, damage) should only be modified conditionally. This prevents an unconditional passive from being the dominant pick across all matchups.

Additional constraints confirmed in both games:
- Conditional passives fire every time their condition is met — no per-match caps on conditional traits. The condition itself is the throttle.
- Passives do not grant new attack actions or turn economy. They modify existing calculations only.

Sources: [Darkest Dungeon Official Wiki — Quirks](https://darkestdungeon.wiki.gg/wiki/Quirks_(Darkest_Dungeon)); [Battle Brothers Dev Blog — Traits](https://battlebrothersgame.com/dev-blog-18-character-traits-and-backgrounds/).

### Active Skill Trigger Condition Categories

All four battle simulator / tactical RPG sources confirm the same three trigger categories. The table below maps them to ChmoxoGame examples with confirmed real-game analogues:

| Category | Definition | Real-game example | ChmoxoGame example | Balance note |
|---|---|---|---|---|
| **Threshold-based** | Triggers when a tracked value crosses a boundary | DD: *Daredevil* (+15 Dodge if HP < 25%); DD: *Fairweather Fighter* (+20% DMG if HP ≥ 99%); BB: *Survivor* (90% survival chance at 0 HP) | "Activates when HP drops below 30%" | May never fire in short or lopsided fights — magnitude can be higher |
| **Counter/accumulator** | Triggers after N qualifying events | Slay the Spire: *Pen Nib* (every 10th attack deals double); *Nunchaku* (every 10 attacks, +1 Energy) | "Activates every 3rd successful hit" | Scales with fight length; watch for double-firing in the same round |
| **Round/time-based** | Triggers at a fixed round or combat start | DD: *On Guard* (+4 SPD, +5 Dodge round 1); BB: *Impatient* (acts first round 1) | "Activates on round 5 if still active" | Deterministic; rewards endurance builds |

Sources: [Darkest Dungeon Wiki — Quirks](https://darkestdungeon.wiki.gg/wiki/Quirks_(Darkest_Dungeon)); [Battle Brothers Dev Blog — Traits](https://battlebrothersgame.com/dev-blog-18-character-traits-and-backgrounds/); [Slay the Spire Wiki — Relics](https://slaythespire.wiki.gg/wiki/Relics_List).

**Counter-based triggers and double-firing:** If a counter-based skill uses "each attack roll" as the counter, a character attacking multiple times in one round could trigger it twice. Mitigations used in real games: clamp the counter to advance at most once per turn (Slay the Spire's accumulator relics), or require the trigger event to be from the *opponent* (reducing self-controlled trigger rate).

**Predictability note (Into the Breach):** The GDC 2019 postmortem for Into the Breach documents a hard rule: every effect is fully predictable before an action is confirmed — no hidden roll-based conditional triggers. ChmoxoGame's design principle ("every outcome traceable to a stat, roll, or skill trigger") is directionally consistent with this, though ChmoxoGame does use dice and therefore inherits some probabilistic outcomes. Source: [GDC 2019 — Into the Breach Design Postmortem](https://www.gdcvault.com/play/1025772/-Into-the-Breach-Design).

### Max-Uses Constraints

**Confirmed in at least one battle simulator with an explicit mechanic.** Darkest Dungeon implements a `.per_battle_limit X` parameter in skill configuration files that hard-caps how many times an active ability can fire in a single encounter. Abilities with powerful guaranteed effects carry this cap; conditional abilities (that may never fire) do not. The game also documents a `.per_turn_limit` variant, with a developer caveat that it only reliably enforces limits for self/ally-targeting skills — an implementation detail relevant to ChmoxoGame's engine design.

Darkest Dungeon II shifted from per-battle caps to **per-turn cooldowns** (typically 1-turn), which the developers cited as reducing the "hold the big skill for the right moment" cognitive load. For ChmoxoGame's automated combat, per-battle caps are simpler to implement and audit than cooldown timers because there is no player timing decision to preserve.

**Recommendation:** Once-per-match limit for any active skill with a guaranteed-effect (fires reliably at a common threshold). No cap needed for threshold-based skills that may never trigger in short or lopsided fights.

Source: [Darkest Dungeon Official Modding Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=819597757); [Steam Workshop — Cooldowns mod discussion](https://steamcommunity.com/sharedfiles/filedetails/?id=2821140553).

### Power-Tier Classification

No battle simulator surveyed uses a published numerical power-tier system — tiers are community-derived by playing the game, not embedded in design tooling. However, the structure used in community tier lists (Battle Brothers trait tiers, Darkest Dungeon quirk tiers) consistently classifies by **match impact in a typical fight**, not by theoretical maximum. A trait that fires rarely but swings a fight when it does (BB: *Survivor*) sits in a higher tier than a trait with the same theoretical upside that requires an unusual game state.

**Recommended four-tier classification for ChmoxoGame skills:**

| Tier | Criteria | Action if skill lands here |
|---|---|---|
| **S** | Win-rate impact >+10% when triggered; no clear counter | Narrow scope or reduce magnitude |
| **A** | Win-rate impact +5–10%; conditional, has counters | Target tier; most skills should land here |
| **B** | Win-rate impact +1–5%; situational, rarely decisive | Acceptable; consider widening trigger condition |
| **C** | Win-rate impact <1%; skill may never meaningfully fire | Widen trigger condition or increase magnitude |

Measure empirically: run the 1,000-match simulation with the skill active vs. without (all else equal) and record the win-rate delta. This is the same methodology Battle Brothers' community uses to evaluate traits, and it makes the classification auditable and roster-wide consistency checkable by non-subjective means.

Source: [Raider King — Battle Brothers Traits Tier List](https://raiderking.com/battle-brothers-best-traits-tier-list/) (community methodology reference).

---

## Tournament Format

### Swiss Round Count for 16 Players

The standard formula for the minimum rounds needed in a Swiss tournament is:

    rounds_min = ceil(log2(player_count))

For 16 players: ceil(log2(16)) = ceil(4) = **4 rounds**.

Four rounds guarantee exactly one undefeated player (4-0) and produce a distribution of: 1× 4-0, 4× 3-1, 6× 2-2, 4× 1-3, 1× 0-4. This creates a clear top cutoff at 3 wins, but produces tied records at every other tier.

**5 rounds is strongly recommended in practice.** Magic: The Gathering tournament rules (MTR Appendix E) recommend 4–5 rounds for 9–16 players depending on format, with 5 rounds preferred for competitive events because it reduces the chance of an undeserved top finish from favourable early pairings and provides more tiebreaker data. Multiple Swiss calculator sites and the lichess.org forum confirm the community consensus: "five rounds creates reliable tiebreakers and reduces the chance of a lucky pairing producing an upset champion."
Sources: [MTR Appendix E – Magic Judges Blog](https://blogs.magicjudges.org/rules/mtr-appendix-e/); [lichess.org forum – How do you calculate the number of rounds for a Swiss tournament?](https://lichess.org/forum/general-chess-discussion/how-do-you-calculate-the-number-of-rounds-for-a-swiss-tournament); [joinstriveon.com – Swiss Tournament Bracket Generator](https://joinstriveon.com/blog/swiss-tournament-bracket-generator).

**For ChmoxoGame's 16-player groups:** 4 rounds produces a clean 3W/3L cutoff if a 3-1 record advances (top 5 of 16). 5 rounds produces a clean top-8 advance from a 16-player pool (players with 4+ wins). Given the goal is to advance 8 of 16 from each group to a 32-player playoff, **5 rounds per group** is recommended.

### Tiebreaker Methods

#### Buchholz (Sum of Opponents' Scores)

**Definition:** Sum of the final Swiss scores of every opponent you faced. A player who beat strong opponents (who went on to win more matches) has a high Buchholz score.

**Trade-offs:**
- Strength: rewards a tough schedule; widely understood; FIDE standard for chess.
- Weakness: vulnerable to early-round pairing luck. A player seeded against a cluster of weak opponents in rounds 1-2 is permanently penalised even if their later-round performance is strong. The Buchholz Wikipedia article calls this "strong dependence on extreme opponents' scores, which can distort tie-break rankings."
- Mitigation: **Median-Buchholz** (Buchholz Cut 1) discards the single worst opponent score, reducing distortion from bye-rounded opponents and first-round blowouts.

Source: [Wikipedia – Buchholz System](https://en.wikipedia.org/wiki/Buchholz_system); [Wikipedia – Tie-breaking in Swiss-system Tournaments](https://en.wikipedia.org/wiki/Tie-breaking_in_Swiss-system_tournaments).

#### Sonneborn–Berger (Weighted Opponent Score)

**Definition:** Sum of the final scores of every opponent you defeated (and half the score of every opponent you drew with). Opponents you lost to are not counted.

**Trade-offs:**
- Strength: rewards quality wins; a player who beat strong opponents directly scores higher than one who only beat weak opponents with the same win total. Harder to game through scheduling.
- Weakness: results depend on how well your defeated opponents performed in subsequent rounds, which is outside your control. Chess arbiter Harry Golombek recommends Sonneborn-Berger as the primary tiebreaker, used as a second criterion after initial Buchholz fails to separate.
- Context: most appropriate for round-robins; less robust in Swiss because many opponents are never faced directly.

Source: [Wikipedia – Tie-breaking in Swiss-system Tournaments](https://en.wikipedia.org/wiki/Tie-breaking_in_Swiss-system_tournaments); [Sydney Academy of Chess – Tiebreak System](https://sydneyacademyofchess.com.au/tiebreak-system).

#### Opponent Match-Win % (OMW%)

**Definition:** Average win percentage of all opponents faced, with a floor of 33% (to prevent bye-heavy records from cratering a player's tiebreaker). This is the standard tiebreaker in Magic: The Gathering competitive play.

**Trade-offs:**
- Strength: normalises for schedule strength without depending on other players' absolute record totals; more stable in variable-length events.
- Weakness: the 33% floor creates an artificial distortion in small fields and can compress the meaningful variance of the tiebreaker in a 16-player pool.

Source: [TCGPlayer – How to Read Standings in an MTG Tournament](https://www.tcgplayer.com/content/article/How-to-Read-Standings-in-a-MTG-Tournament-The-Basics/9defa014-9753-42a1-9528-a1dfceb94d29/).

#### Head-to-Head Result

**Definition:** If two tied players faced each other in the Swiss rounds, the player who won that specific match is ranked higher.

**Trade-offs:**
- Strength: maximally direct and legible.
- Weakness: only applicable when the tied players actually played each other; useless when three or more players are tied at the same record and did not all face each other (the typical scenario after 4–5 Swiss rounds in a 16-player pool).

**Recommended tiebreaker chain for ChmoxoGame Swiss groups:** Head-to-head (if applicable) → Buchholz Cut 1 (Median-Buchholz) → Total damage dealt (as a game-specific tiebreaker that rewards aggressive play and fits the simulation context).

### Bye Rules for Odd Player Counts

If a group has an odd number of players, one player receives a bye each round. Standard practice:
- The bye is awarded to the lowest-ranked player who has not yet received one (minimises impact on competitive standings).
- The bye is typically scored as a win (1 point), though some formats award a half-point bye to reduce the value of receiving one.
- No player should receive more than one bye in the same Swiss stage.

Source: [joinstriveon.com – Swiss Tournament Bracket Generator](https://joinstriveon.com/blog/swiss-tournament-bracket-generator); [Wikipedia – Swiss-system Tournament](https://en.wikipedia.org/wiki/Swiss-system_tournament).

ChmoxoGame's four groups of 16 are even-numbered, so byes are not required in the group stage. If wildcards or substitutions reduce a group to 15, apply the above standard: one bye per round to the lowest-ranked unseeded player, scored as a win.

### Same-Group Separation in Playoff Seeding

**Standard practice: yes, separate same-group players in the playoff bracket when possible.** Swiss seeding of pre-ranked players for a single-elimination bracket mirrors the approach for standard tournament seeding: "if it is desired for top-ranked participants to meet in the last rounds, the pattern must start them in different brackets." This prevents two players who already played each other in the group stage from meeting again in the first round of playoffs.

In practice, for ChmoxoGame's top-32 playoff seeded from four groups: seed the #1 finisher from each group into different quadrants of the bracket (seeds 1, 2, 3, 4 go to quarters 1, 2, 3, 4 respectively), and fill in #2–#8 finishers from each group within those quadrants in Swiss-score order, ensuring intra-group rematches cannot occur until at least the quarterfinals.

Source: [Wikipedia – Swiss-system Tournament](https://en.wikipedia.org/wiki/Swiss-system_tournament); [Battlefy Help Center – Swiss Brackets](https://help.battlefy.com/en/articles/2616663-swiss-brackets).

---

*Research compiled May 2026. All web sources accessed via search results; direct URL citations are provided inline.*
