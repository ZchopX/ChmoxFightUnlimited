# Chmox Fight — Combat MVP

**Status:** MVP design specification · December 2026  
**Deliverable:** A standalone, observable AI-versus-AI combat prototype.  
**Scope:** Two fighter selections, one arena, the fight itself, and its result.

## 1. What we are making

Chmox Fight is an anime sports game about adult female athletes competing in a fictional professional pool-based contact sport. Two athletes face each other on a narrow platform above a pool. They try to outread, outmaneuver and ultimately knock each other into the water using body and hip attacks, timely defence and signature techniques.

The sport is taken seriously. The athletes have personality, distinctive techniques and competitive spirit. Anime effects can exaggerate their movements, but they are physical athletes, not supernatural combatants.

In this MVP, **the player chooses two athletes and watches them fight automatically**. The match must look and behave like a real Chmox Fight battle, even though neither athlete is controlled by a human yet.

The objective is to build the combat foundation and make it easy to test AI behaviour, move interactions, character differences, battle visuals and numerical balance. It is not to build the collection or management game around it.

## 2. Prototype experience

The entire playable flow is:

```mermaid
flowchart TD
    A[Select two fighters] --> B[Start match]
    B --> C[Opening and face-off]
    C --> D[Regulation battle]
    D -->|Pool elimination| G[Result]
    D -->|Time expires| E[Rush]
    E -->|Pool elimination| G
    E -->|Time expires| F[Judges' decision]
    F --> G
    G -->|Rematch| B
    G -->|Change fighters| A
```

### Fighter selection

A simple portrait screen displays the available athletes. Select Fighter A and Fighter B, then press **Fight**. Show their names, portraits and a short description of their fighting styles. Allow mirror matches for testing, even if they are not appropriate for the final game's fiction.

### Battle screen

One colorful pool arena, two recognizable anime athletes, a clear view of the platform edges, a match timer, Focus indicators and an indication of each athlete's stability or launch vulnerability. No manual battle buttons are required in this build. The observer can pause, resume, restart or return to selection.

### Result

Show the winner, victory method (pool elimination or judges), match duration and a compact summary of the fight. Offer rematch and return to selection. Results have no persistent rewards or progression.

## 3. How a fight unfolds

### 3.1 Opening

The athletes enter their starting positions near the centre, face one another and begin with full Focus and no accumulated damage. A short pose or sporting exchange establishes their identity. The match clock starts when both can act.

### 3.2 Exchanges

Combat is continuous and real-time, not turn-based. The two athletes make independent decisions. They can initiate a body attack, hip attack, upper defence, lower defence, signature skill or wait for an opening. An attack has a recognizable preparation, a committed contact phase and recovery.

An athlete may anticipate an attack and guard, react to its telegraph, attack first, or risk committing to a competing attack. Correctly reading the category and timing the guard conserves Focus and reduces the impact. Poor timing, the wrong guard or an ill-timed attack can leave her exposed.

When a hit lands, the target loses stability and moves toward her own end of the platform. The attacker closes the resulting distance automatically when legal. The athletes resume their exchanges at fighting distance without returning to the centre. Position accumulated through earlier exchanges remains important.

### 3.3 Dramatic clashes

If both athletes commit to the same attack category within its clash window, a dramatic strength contest replaces the ordinary exchange. They struggle against one another until one gains the advantage. The winning athlete delivers an impact whose severity depends on the margin of victory. The fight then resumes, unless the impact sends someone into the pool.

### 3.4 Finish

An athlete knocked out of the platform's valid area loses immediately. Damage alone does not end the fight: it makes later displacement and launch more dangerous. If neither athlete is eliminated during regulation (initial target: two minutes), Rush begins. Impacts become stronger and defence consumes Focus faster. Rush lasts approximately thirty seconds. If both remain on the platform, judges award the result using effective combat impact rather than opaque style scoring.

The original match duration targets are starting configurations, not calibrated requirements.

## 4. Core fighting rules

### Arena and automatic positioning

- Underlying gameplay uses one axis, even if the scene and camera are three-dimensional. Each athlete faces the other and has an edge behind her.
- There is no free movement, jumping, circling, manual retreat or movement button.
- Normal strikes require fighting distance. Knockback creates separation; automatic closing steps restore fighting distance without erasing the displacement advantage. Athletes cannot freely cross through each other.
- Position and elimination are calculated by combat logic, not by ragdoll physics or visual animation alone.

### Attacks and defence

| Action | Role in battle |
|---|---|
| Body/breast attack | Normally the quicker, safer physical strike, with less commitment and impact. |
| Hip attack | Normally the heavier strike, with more commitment and stronger damage/knockback. |
| Upper/body defence | Protects against body attacks when correctly timed. |
| Lower defence | Protects against hip attacks when correctly timed. |
| Active skill | One recognizable character-specific technique, governed by explicit availability and timing rules. |
| Wait/release defence | Creates time to recover Focus, observe the opponent and choose another action. |

The body-versus-hip distinction is the initial design hypothesis. Individual characters may vary in timing, power and other move properties. Basic attacks should not require an offensive stamina resource. Startup, commitment and recovery must be tested as the main limits on attack spam.

### Focus and stability

**Focus** is the universal defensive resource. Newly entered correct defence is most effective; holding defence consumes Focus, diminishing its effectiveness as Focus falls. Releasing defence restores it over time. A well-timed guard may negate an impact, but does not automatically grant a guaranteed counterattack. Guarding indefinitely must not be a winning strategy by default.

**Stability** describes resistance to being displaced or launched. Damage increases vulnerability to later impacts. An athlete close to the edge and already weakened should be in serious danger, but still capable of fighting back. Do not make her controls or basic attack responsiveness collapse simply because she has taken damage.

For this prototype, use a single accumulated weakening value and derive launch vulnerability from it; a separate lethal HP system is not needed. This is a reversible implementation choice, not a final stat-system decision.

### Action states and resolution

The engine must distinguish ready, attack startup, contact/commitment, recovery, defence, hit reaction/knockback, automatic re-engagement, active skill, clash and defeated states (these may be represented as combined states or independent flags).

Initial rules for cases not fully specified in the main design:

- Committed attacks cannot be freely cancelled into defence; damage can interrupt an attack before its contact. Recovery and displacement temporarily limit available actions.
- Same-category overlapping contacts trigger one clash, with neither normal hit applied a second time. Different-category simultaneous contacts are resolved from the same pre-impact state; both may land. Earlier non-simultaneous impacts can interrupt later attacks.
- Changing guard does not repeatedly refresh its strongest timing benefit without cost or a meaningful reset. Make guard transitions and their timing configurable.
- Skills obey the same spatial, timing and interruption framework. Their individual effects and activation conditions belong to character definitions.
- Process impacts and elimination consistently before phase-end judging. Resolve simultaneous elimination or equal judge scores as draws in the initial sandbox. A draw must be an explicit, logged result, not a hung match.

These are provisional sandbox rules; they provide an unambiguous initial implementation without committing the final game to them.

### Clash and signature skills

A clash combines character clash strength, relevant combat state and rapid tapping performance. Because both athletes are automated, their controllers generate simulated tap inputs with configurable human-plausible rates and variation. The combat engine resolves those inputs using the same rules intended for later human tapping. Do not replace clashes with a flat random win roll.

Each fighter has one active skill. Examples for testing could be an especially powerful committed hip technique or a timed counter-oriented technique. Skills should feel like athletic signatures with anime visual metaphors, not magical projectiles or unrelated minigames.

The engine should also accept a passive support effect, as in the full combat design. Use one simple test effect and a configurable loadout outside the main menu; support selection, support character art and progression are not required. Run baseline balance tests without supports as well.

### Rush and judging

Rush changes only the intended combat parameters: stronger hit effects and faster Focus drain during defence. Its presentation should clearly communicate urgency.

Use a transparent initial judging rule based on cumulative effective stability damage inflicted. No points merely for attempting or animating an attack. Equal scores produce a draw. Log the score breakdown. The final judging formula and all weights remain subject to testing.

## 5. The athletes

Build two distinct fighters first; a third is desirable if affordable. They should be original, adult anime athletes with recognizable silhouettes, expressions and fighting identities. They are reusable test characters, not a commitment to the launch roster or the tutorial protagonist.

| Suggested test fighter | Identity and combat tendency |
|---|---|
| A — Technical athlete | Quick body attacks, economical defence, good timing and measured pressure. |
| B — Power athlete | Committed hip attacks, threatening displacement and strong clash potential. |
| C — Counter athlete (optional) | Focus management, defensive reads and punishment of premature commitments. |

These are internal design profiles, not player-facing character classes or final character concepts. Appearance must not automatically determine strength.

Store move timings, attack power, stability resistance, Focus capacity/drain/recovery, clash strength, skill rules and AI parameters as editable definitions. Distinguish the athlete's mechanical strengths from her controller's decision-making competence. A researcher must be able to give two athletes identical AI policies, or give one athlete different policies, without redesigning her kit.

## 6. Battle AI

Both athletes use the same legal action interface that future human controls will use. AI requests actions; it does not directly set damage, Focus, position or outcomes.

Each controller observes legal, perceivable battle information: its own condition, opponent position, visible telegraphs and recovery, defensive state, arena danger, remaining time and observable previous behaviour. It must not read future random outcomes or an opponent's private queued intentions. Reaction delay, recognition errors, decision frequency and simulated tapping competence are independently configurable.

Begin with understandable rule-based policies. A pressure-oriented AI initiates attacks; a cautious AI conserves Focus and looks for openings; a balanced AI mixes both. Their choices should depend on context rather than a fixed repeating sequence. No machine-learning system or external LLM is necessary for the first build.

Separate AI testing from balance testing: run the same fighter under different policies, different fighters under the same policy, and mirrored encounters with sides swapped. This helps identify whether a win comes from a stronger kit or better decisions.

## 7. Make it look like Chmox Fight

The prototype needs one recognizable poolside competitive venue and readable athlete animation, not an elaborate asset library. The minimum animation set covers idle/ready, both attacks, both defences, hit reactions, knockback, closing step, clash struggle, active skill, pool elimination and victory/defeat.

Reuse animation structures where appropriate, but show enough individuality in poses, timing, expressions and signature moves that the athletes do not feel interchangeable. Swimsuits, lively colors, expressive anime faces, impact effects and brief competitive reactions establish the sport's tone. Keep the camera focused on athletic action; avoid obscene or humiliating framing.

Clashes and Rush deserve stronger audiovisual treatment, and a decisive pool knockout should have a satisfying payoff. No long cinematics that conceal actionable states or block the real-time flow. A visual hit must correspond to the actual simulated hit. The final 2D/3D/hybrid production pipeline is not chosen by this document.

## 8. Implementation and balance testing

Use one combat engine for both the rendered match and accelerated/headless simulations. Rendering consumes combat state and events; AI controllers submit actions to the engine. Neither rendering nor the controller is the authority on the outcome. Prefer deterministic event ordering, seeded randomness and data-driven character/balance definitions. No network or backend is needed.

The developer/researcher must be able to run a specified matchup with chosen AI policies, configurations and random seeds, replay a recorded action sequence, and execute batches without rendering. A local configuration file and command-line or developer-only runner are sufficient; no elaborate analytics UI is required.

Record match outcome and duration, victory method, action counts, hits/blocks by category, Focus consumption, stability damage, knockback, clashes and their margins, skill use, judge scores and abnormal terminations. Export machine-readable match summaries and an optional detailed timestamped event log. Ensure rendered and headless runs with identical configuration and input sequence produce the same result.

The researcher will determine numerical values, tune AI and test for dominant attacks, endless guarding, excessive clashes, ineffective defence, side bias, character imbalance, match length and skill impact. Keep the provisional rules and parameters accessible for experiments instead of embedding balance constants in animations or UI.

## 9. Definition of done

| Requirement | Acceptance check |
|---|---|
| Playable prototype | Select two fighters, start an AI battle, observe a valid result, rematch or change fighters. |
| Combat completeness | Both attacks and guards, Focus, stability, positioning, commitment, clashes, skills, elimination, Rush and judging operate. A simple support effect is testable. |
| Rules consistency | Tests cover correct/wrong defence, Focus exhaustion and recovery, hit interruption, simultaneous contacts, edge elimination, clash resolution and phase expiry. No illegal actions or double-applied hits. |
| AI autonomy | Both fighters make legal decisions independently, react to state and can finish a match without human input. Distinct test policies produce observably different behaviour. |
| Presentation | The match reads as a colorful anime pool sport; attacks and impacts are distinguishable, clashes dramatic, elimination clear and visuals synchronized with mechanics. |
| Simulation | Headless batches finish, export usable results and reproduce outcomes from identical configurations, seeds and action sequences. |
| Scope discipline | No dependency on accounts, purchases, progression, story or online services. |

This MVP can establish mechanical correctness, visual readability and preliminary balance. It cannot establish that human timing, player skill expression or manual combat is fun; those require a subsequent human-controlled prototype. Do not declare the combat design proven solely from AI win rates.

## 10. Scope boundary and document authority

**Not included:** tutorial or tournament campaign, training school or club hub, avatar creation, character acquisition, upgrades, costumes/equipment, relationship systems, economy, gacha, matchmaking, real online PvP or manual controls. None of these are cancelled in the full-game vision; they are simply not part of this first combat build.

Implementation sequence: core fight and two athletes → autonomous controllers and fight setup → visual presentation → remaining combat mechanics and diagnostic/batch testing. A rough working match should exist before spending significant time on final-looking assets.

This specification narrows the first build and supersedes broader prototype/MVP scope proposals for this build only. Product identity and confirmed combat decisions remain governed by the existing design repository. Provisional resolution rules, example fighters, judging details and AI policies introduced here are editable test assumptions, not permanent design decisions.

**Repository references:** `VISION.md`; `design/COMBAT_SYSTEM.md`; `design/COMBAT_RESOURCES_AND_TIMING.md`; `design/COMBAT_STATS.md`; `design/CLASH_SYSTEM.md`; `design/CHARACTER_SYSTEM.md`; `design/SUPPORT_SYSTEM.md`; `presentation/BATTLE_PRESENTATION.md`; `technical/COMBAT_ARCHITECTURE.md`; `technical/TESTING_AND_SIMULATION.md`; `production/PROTOTYPE_PLAN.md`.
