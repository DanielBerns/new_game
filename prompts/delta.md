# Review, Gap Analysis, and Improved Specification 📘🎮

Below is a structured review of your game prompt, highlighting ambiguities and gaps, followed by a refined, production-ready specification you can hand to designers, engineers, and AI/bot authors.

---

## 1) High-Level Summary ✅

- A multiplayer strategy game on a finite hex grid.
- Players control territories (contiguous zones), produce and manage varied warrior types, and aim to defeat opponents by capturing/eliminating their Chiefs.
- Discrete time steps with simultaneous decisions.
- Real-time dashboard for monitoring battles and states.
- Players are scripted bots communicating with a central server.

---

## 2) Issues, Ambiguities, and Missing Details 🚩

- Map/Hex System
  - Hex orientation (pointy-top vs flat-top) not defined.
  - Coordinate system unspecified (axial/cube), affecting pathfinding and visibility logic.
  - Terrain types and movement costs absent.
  - “Limited flat world” unclear: wrap-around? edges? map symmetry?

- Players/Spawns/Balance
  - “Equal start” says equal hex count, but not equal resource distribution or terrain fairness.
  - Number of players and max capacity unspecified.
  - Spawn spacing and fairness constraints not defined.

- Time and Simulation
  - “Real-time map” vs “discrete steps” ambiguity; step duration, deadlines, and latency handling missing.
  - Order locking, conflict resolution, and tie-breaking rules not defined.
  - Determinism and RNG seeding unspecified (critical for bots and replays).

- Units/Warriors
  - Warrior stats, costs, build times, and upgrade rules not provided.
  - Stack limits per hex, ZOC (zone-of-control), and collision rules missing.
  - Retreat, interception, and simultaneous movement into the same hex not defined.
  - Chief rules unclear (kill vs capture vs both), respawn? protection? loss consequences.

- Combat/Visibility
  - Combat system unspecified (resolution algorithm, AoE, focus fire, multi-unit battles).
  - Fog of war and scout vision radius unclear; LOS blockers not defined.

- Resources/Economy
  - Resource types, generation rates, buildings, storage caps, and upkeep not defined.
  - Production system (queues, factory limits, per-zone vs global) unspecified.
  - Upgrades/tech tree unspecified.

- Territory/Control
  - How territory changes hands; capture rules for hexes; consolidation and disconnects.
  - Frontier definition (frontline) algorithm not defined.

- Networking/API for Scripts 🤖
  - Protocol (REST/WebSocket), message schema, tick cadence, deadlines, and error codes missing.
  - Observability within fog-of-war vs global info not defined.
  - Anti-cheat/sandboxing and determinism not specified.

- Victory/Match Lifecycle
  - Victory tie-breakers, stalemate rules, time limits, overtime, surrender, and elimination transitions missing.
  - Post-elimination zone handling and unit conversions (neutral? captured?) not defined.

- Dashboard/UX
  - What is visible under fog-of-war in dashboard? Spectator mode? Replays?

- Technical & Operational
  - Performance constraints (map size, max units), tick rate, replay determinism, persistence, logging.
  - Internationalization/localization, accessibility not addressed.

---

## 3) Proposed Improved Specification (MVP+) 🛠️

This spec aims for clarity, feasibility, and deterministic simulation suitable for AI scripting.

### 3.1 Vision and Core Loop
- Vision: Fast, tactical, deterministic hex-warfare with clear information constraints and meaningful territory control.
- Core Loop:
  1) Expand and secure resource nodes.
  2) Produce and upgrade units.
  3) Scout, plan, and execute coordinated offensives.
  4) Eliminate or capture enemy Chiefs.

### 3.2 Game Settings
- Match types: 2–6 players.
- Time step: 1 server tick = 1 second (configurable: 0.5–2.0s).
- Match duration hard cap: 45 minutes (configurable).
- Map sizes: Small (40x40 hexes), Medium (60x60), Large (80x80).

### 3.3 Map and Hex System
- Orientation: Pointy-top hexes.
- Coordinates: Axial (q, r). Distance: hex_distance = (|dq| + |dr| + |dq + dr|)/2.
- Terrain Types:
  - Plains: move cost 1.
  - Hills: move cost 2, +10% defense.
  - Forest: move cost 2, +20% defense, -1 vision for non-Scout.
  - City/Facility: move cost 1, production slots, capture points.
  - Impassable: cannot enter.
- World bounds: Finite, no wrap-around.
- Generation:
  - Symmetrical ring-based placement for spawns.
  - Resource nodes mirrored by sectors to ensure fairness.
- Frontier definition: Player frontier = controlled hexes adjacent to non-controlled hexes.

### 3.4 Territory and Control
- Control:
  - A hex is controlled by the last player to have an uncontested unit occupying it at end of tick.
  - Facilities/resources require 2 consecutive uncontested ticks to flip control.
- Disconnected zones remain controlled; supply penalties apply (see 3.7).

### 3.5 Resources and Economy
- Resource Types:
  - Materials (M): used for most unit/build costs.
  - Fuel (F): used for mechanized/armored movement and production.
  - Intel (I): used for upgrades and special abilities.
- Generation:
  - Resource Nodes on-map yield per tick when connected by supply to a controlled Facility.
  - Base Facility starts with 2 production slots; additional Facilities add +1 slot each.
- Storage cap: 5000 each (configurable); overflow lost.
- Upkeep:
  - Mechanized and Armored consume Fuel upkeep every 10 ticks; missing upkeep applies a -25% speed debuff.

### 3.6 Units (Warriors)
- Global rules:
  - Stack cap per hex: 10 total units; overflow attempts fail to enter.
  - Each unit has: HP, Attack, Defense, Move Points (MP/tick), Vision, Cost (M/F/I), Build Time (ticks).
  - No ranged combat in MVP (optional in future).
- Types:
  - Light Infantry:
    - HP 60, ATK 10, DEF 6, MP 2, Vision 2
    - Cost: 40M, Build: 3 ticks
    - Cheap backbone, no upkeep
  - Scout:
    - HP 40, ATK 6, DEF 4, MP 3, Vision 4 (ignores -1 forest penalty)
    - Cost: 50M 10I, Build: 3 ticks
    - Provides vision; lower combat value
  - Armored:
    - HP 120, ATK 20, DEF 16, MP 1, Vision 2
    - Cost: 120M 40F, Build: 6 ticks, Upkeep: 4F/10 ticks
    - High strength, slow
  - Mechanized:
    - HP 90, ATK 18, DEF 12, MP 2, Vision 2
    - Cost: 140M 60F, Build: 6 ticks, Upkeep: 6F/10 ticks
    - Versatile and strong
  - Special Forces:
    - HP 80, ATK 14, DEF 10, MP 2, Vision 3
    - Cost: 80M 30I, Build: 5 ticks
    - +10% attack when fighting in enemy-controlled hex
  - Chief:
    - HP 150, ATK 12, DEF 12, MP 1, Vision 2
    - Cost: free at start; unique; cannot be rebuilt
    - If killed: player eliminated
    - If captured (see 3.8): immediate elimination
- Upgrades (MVP Optional):
  - Tier 1 (cost 200I, 10 ticks): +10% ATK/DEF for one chosen class.
  - Tier 2 (cost 300I, 15 ticks): +1 MP for Scouts OR +10% DEF in Hills/Forest for Infantry classes.

### 3.7 Movement and Supply
- Movement:
  - MP spent per hex = terrain move cost; minimum 1.
  - Entering an enemy-occupied hex triggers combat (see 3.9).
  - Simultaneous movement into same empty hex: highest initiative wins (initiative = unit MP this tick + tie-break by lowest unit ID).
  - Zone of Control: Adjacent enemy units impose +1 move cost when entering/leaving their adjacent hexes (does not stack across multiple units).
- Supply:
  - A hex is “in supply” if connected via contiguous controlled hexes to any Facility.
  - Out-of-supply penalties: -1 MP (min 1), -20% ATK, cannot receive repairs/reinforcements.

### 3.8 Chief Rules and Victory Conditions
- Victory:
  - Eliminate all opposing Chiefs (via kill or capture).
  - Capture: Chief is captured if surrounded on all 6 adjacent hexes at end of tick by enemy-controlled hexes and at least one enemy unit is co-located; immediate elimination.
  - Simultaneous eliminations: If last two players eliminate each other’s Chiefs in same tick, match is a draw unless tie-breaker is enabled (see 3.13).

### 3.9 Combat Resolution
- Battle Grouping:
  - All units in a hex at end-of-movement phase are grouped by team; if opposing teams present, combat occurs.
- Round:
  - Each side’s effective strength S = sum over units: (ATK) * terrain_attack_modifier + adjacency_support
  - Defense pool D = sum over units: DEF * terrain_defense_modifier
  - Damage to side A = max(1, floor((S_B * R) - D_A_modifier))
  - R = random factor in [0.95, 1.05], seeded deterministically (see 3.12).
  - Damage distributed proportionally by unit max HP; excess rolls to next unit.
  - Combat repeats until one side has no units or max 3 rounds per tick (to limit time).
- Modifiers:
  - Hills +10% DEF; Forest +20% DEF (except Scouts ignore vision penalty only).
  - Flank bonus: if enemy-controlled hex is adjacent to 3+ hexes controlled by attacker, +10% ATK.
- Post-combat:
  - Surviving units that initiated entry occupy the hex if enemies are removed.
  - Chiefs cannot retreat automatically.

### 3.10 Production and Construction
- Facilities:
  - Each Facility has N production slots; Base starts with 2; captured Facilities add +1.
  - Queue per Facility; one unit per slot builds concurrently.
- Build rules:
  - Costs paid upfront; on insufficient storage, order rejected.
  - Build completes at end of tick when timer hits 0; unit spawns in the Facility hex (adheres to stack cap).
- Repairs:
  - Units auto-repair +5 HP per 5 ticks if in-supply and not engaged that tick.

### 3.11 Visibility and Fog of War
- Visibility radius = unit Vision; blocked only by Impassable terrain.
- Scouts ignore Forest vision penalty (others -1 in Forest).
- Players see:
  - All controlled hexes and any hex visible by any friendly unit.
  - Aggregates at frontiers in dashboard: friendlies by type count; enemies only if visible.
- Hidden info:
  - Enemy queues, resources, and unseen units are hidden.

### 3.12 Determinism, RNG, and Ticks
- Tick cadence: fixed server tick (default 1s).
- RNG:
  - Seeded per match: seed = hash(match_id).
  - Random draws per battle: hash(seed, tick, hex_q, hex_r, engagement_index).
- Order deadlines:
  - Orders must arrive at least 100 ms before tick boundary; late orders apply next tick.
- Order of operations each tick:
  1) Lock orders
  2) Validate/clip orders
  3) Movement resolution
  4) Combat resolution
  5) Capture/control updates
  6) Production/repair/upkeep
  7) Visibility update
  8) State broadcast

### 3.13 Victory, Draws, and Tie-Breakers
- Default win: last remaining player with a living Chief.
- Hard time limit: if reached:
  - Tie-breaker score = Chiefs alive (weight 1000) + total Facilities (weight 50) + total units alive (weight 1) + total resources (0.1).
  - Highest score wins; tie on score => draw.

### 3.14 Bot/API Specification (MVP)
- Transport: WebSocket for real-time; REST fallback for initialization.
- Authentication: Token per player; scoped to match_id.
- Server-to-bot messages (JSON):
  - match_start: map seed, config, your_player_id
  - state_tick: tick_id, your_visible_state, last_orders_status
  - match_end: result, summary
- Bot-to-server messages:
  - submit_orders: tick_target, orders[]
- Orders:
  - Move: {unit_id, dest_q, dest_r}
  - Produce: {facility_id, unit_type}
  - Disband: {unit_id}
  - SetRally: {facility_id, q, r}
- Validation:
  - Illegal orders rejected with error code and reason.
- Rate limits: 50 orders/tick; total payload < 64KB/tick.

### 3.15 Dashboard and Spectator
- Player view:
  - Fog-of-war respected; unit counts at frontier summarized.
  - Map layers: control, visibility, production queues, resource overlay.
  - Event feed: combats, captures, unit completions, Chief status.
- Spectator:
  - Post-match replays only, or admin live with full-vision toggle.

### 3.16 Performance, Limits, and Anti-Cheat
- Limits:
  - Max units/player: 300
  - Max facilities/player: 10
  - Max map cells: 6400
- Anti-cheat:
  - Server-authoritative simulation; sandboxed bot connections; deterministic logs.
- Replays:
  - Full deterministic replay from seed + orders log.

### 3.17 Localization and Accessibility
- Text keys externalized; UTF-8 throughout.
- Colorblind-friendly palettes for control/teams.
- Keyboard navigation and zoom options in dashboard.

### 3.18 Configuration Summary (Editable)
- Tick duration, map size, resource node density, stack cap, upkeep rates, tie-breaker weights.

---

## 4) Example Data Schemas (Concise) 📦

- State tick (partial):
  - tick_id
  - you: {resources: {M,F,I}, facilities[], units[]}
  - visible_hexes: [{q,r, terrain, owner_id?, enemy_unit_counts?}]
  - events: [{type, at:{q,r}, details}]

- Orders (sample):
  - {type:"Move", unit_id:"u123", dest_q:10, dest_r:-3}
  - {type:"Produce", facility_id:"f12", unit_type:"Armored"}

- Error codes:
  - ORD-001 InvalidDestination
  - ORD-002 StackCapExceeded
  - ORD-003 InsufficientResources
  - ORD-004 LateSubmission
  - ORD-005 NotVisibleOrOwned

---

## 5) Edge Cases and Clarifications 🧪

- Simultaneous entry into hex with defender:
  - If defender remains after combat, attackers that failed to dislodge return to prior hex (if available) or stay and stack if cap allows; if neither, they are displaced back and marked “disrupted” (-1 MP next tick).
- Chief on Facility:
  - Chiefs do not block production but count toward stack cap.
- Disconnected supply:
  - Supply recalculated after movement and control updates each tick.
- Multiple combats:
  - Max 3 rounds per hex per tick to cap runtime.
- Elimination:
  - Upon Chief death/capture: all units and facilities transfer to neutral; any co-located enemy unit may capture facilities next tick.

---

## 6) MVP vs Future Enhancements 🚀

- MVP:
  - Systems defined above.
- Future:
  - Ranged units, artillery, air recon.
  - Weather affecting movement/vision.
  - Diplomacy/alliances.
  - Tech branches and commander abilities.
  - Terrain destruction and buildable roads.

---

## 7) I want to 👍

- Remove ambiguity with precise, deterministic rules.
- Provide fair map generation and balanced starts.
- Define a complete economy, unit roster, combat, supply, and visibility system.
- Supply a clear tick order and bot API for scripted players.
- Include dashboard requirements, replay support, and operational constraints.

