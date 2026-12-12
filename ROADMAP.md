# NABS Development Roadmap

## Vision
A miniature medieval Total War-style tactical strategy game with the physics-driven sandbox of Totally Accurate Battle Simulator. A smaller, well-commanded army should be able to beat a larger army. Retain the top-down dot-based presentation and standalone sandbox.

## Current baseline
- v0.10: 22 unit types, morale, stamina, formation cohesion, shields, cavalry, elevation, friendly fire and siege mechanics.
- v0.10.1: 12 battlefields, including five grand maps, zoom/pan/minimap, balanced demo deployment and scalable navigation.

- v0.11: selectable Sandbox/General modes, command either army, live and paused orders, individual/box/type/army selection and command indicators.

## Planned releases
| Version | Scope | Status |
| --- | --- | --- |
| 0.11 | General mode: live selection and move, attack, hold and retreat orders; preserve autonomous sandbox mode | Complete |
| 0.12 | Adaptive formations, automatic local squads, coordinated movement | Complete |
| 0.13 | Intelligent enemy generals: flanking, defensive positioning and tactical reactions | Complete |
| 0.13.1 | Edge-based demo army deployment on all maps | Complete |
| 0.13.2 | Context-driven general decisions, commitment and tactical memory | Complete |
| 0.13.3 | Group-centric tactical AI overhaul: persistent battalions, wings, delegated tactics and coordinated operations | Next |
| 0.14 | Battlefield objectives and reinforcements | Planned |
| 0.15 | Castle construction and custom map editor | Planned |
| 0.16 | Army customization and saved armies | Planned |
| 0.17 | Factions and unique troops | Planned |
| 0.18 | Campaign world map, territories and army movement | Planned |
| 0.19 | Economy, recruitment and diplomacy | Planned |
| 1.0 | Integrated kingdom conquest with tactical battles | Planned |

## Development process (standing instruction)
After **every update**, return to this roadmap: record the actual changes, version, commit, tests, known issues and next step. Show the updated roadmap or relevant remaining milestones in the release check-in. Revisit the battlefield maps as a regression checkpoint after each update as well: verify placement, terrain, pathfinding, camera and minimap, including large maps. Do not expand scope arbitrarily or mark untested work as verified. Preserve existing sandbox behavior, mobile usability, and performance; test and refine each wave before moving on.

Build combat and tactical systems before campaign systems. Keep Sandbox, General and Campaign as distinct modes sharing the same simulation engine.

## Release log
- v0.10.1 — Grand Battlefields; final commit `5053176`. All 12 maps passed initial simulated checks; five new maps passed 10-second simulations and balanced deployment checks. Actual mobile/browser performance remains unverified. The 300-unit cap remains.
- Roadmap recorded following the v0.10.1 update. Next: v0.11 General mode.

- v0.11 — General Mode; implementation commit `60cdf28`. Added move, targeted attack, attack-move, hold, retreat, auto, selection and command overlays; preserved camera, minimap and autonomous sandbox. Mocked canvas simulation: all 12 maps tested in both modes, with deployment, movement, hold, auto, camera and finite-state checks. Separate grassland test verified movement arrival, target selection and retreat/auto order assignment. Live browser/mobile interaction, sustained pathfinding performance and tactical balance remain unverified; enemy uses existing autonomous AI, advanced battalions deferred to 0.12. Next: 0.12 advanced formations and battalions.

- v0.12 — Contextual formations; final implementation commit `bb618a8`. Persistent automatic local same-role cohorts, threat-facing lines, terrain-aware narrow columns, soft cohesion, melee release, ranged/support screening, limited cavalry flank steering, role-layered command destinations and shared march pace. Toggle Smart formations to disable. All 12 maps ran 10-second Sandbox simulations; earlier pass also exercised General Mode movement, hold, auto and camera on all maps. Focused checks passed line formation, close-combat release, choke columns, command role layering and shared pace. Browser/mobile playtesting, full battle balance, and guaranteed traversal of every choke remain unverified. Named player battalions, saved control groups and manual formation presets/rotation are not implemented; keep as a potential v0.12.1 follow-up before v0.13. Next major milestone: intelligent enemy generals.

- v0.13 — AI Generals; final code commit `6d62698`. Both sides use a shared strategic layer in Sandbox, only the opposing army in General Mode. Configurable Balanced, Aggressive, Defensive, Opportunistic and Random personalities; AI generals toggle; battle analysis, local squad orders, reserves and conditional release, counter-flank, regroup, support positioning, attack-move and live strategic readouts. Plans refresh every 2.4 simulation seconds; both sides plan from a common snapshot without stat bonuses. Tests: all 12 maps ran 10-second aggressive/defensive simulations and 15-second balanced simulations, camera drawing and finite-state checks; verified distinct offensive/defensive orders in controlled test, both human-side ownership cases and AI disabled. Full-length battle outcomes, long-duration terrain traversal, tactical effectiveness and mobile browser performance remain unverified. Next: v0.14 objectives and reinforcements; named player battalions remain optional follow-up.

- v0.13.1 — Edge deployment; code commit `bdf5cd7`. Demo armies deploy near opposite map ends, with a shared collision- and terrain-aware placement routine. All 12 maps verified: full original intended rosters (34, 68 or 80 per side), no starting overlap, furthest unit center within 26% of its own edge on standard maps, 24% on XL plains/rivers, 19% on fortress/forest and 16% on mountain. Three-second simulated battles, drawing and exact redeployment passed on all 12 maps. Manual placement unchanged; live browser testing still outstanding. Next: v0.14 objectives and reinforcements.

- v0.13.2 — Context-driven generals; code commit `490e1c6`. Replaced fixed-priority doctrine selection with context scoring: troop composition, relative strength and ranged firepower, terrain/barriers, high ground, pike counters, rear threats, health and morale. Personality weights, 8–13 second minimum plan age before routine switching, emergency overrides, recent combat-result memory, stagnation penalties and persistent terrain-scored cavalry wings. Regrouping uses a fixed rally point; dismounted units are reclassified. Live readout explains the chosen doctrine. All 12 maps passed up to 20 simulated seconds with balanced generals; controlled scenarios verified cavalry flank vs exposed archers, avoiding flank vs pike-heavy army, differing personality decisions, and preserved human control. Some symmetric scenarios legitimately chose the same doctrine. Full-length strategy effectiveness, actual siege breakthrough success and live mobile performance remain unverified. Next: v0.14 objectives and reinforcements.

## v0.13.3 design direction — group-centric command
- User preference: a more segmented, larger-scale tactical hierarchy inspired by Bannerlord, with several independently controlled squadrons of the same or different types. Groups, not individual soldiers, are the fundamental tactical unit.
- Army general assigns intent and objectives to wings/task forces; wing logic coordinates several persistent battalions; battalion AI chooses local behaviors, formation, facing, pace and targets; individual AI handles combat and physics.
- Groups have stable IDs, membership, role, formation, position, cohesion, morale and orders. Preserve player-defined groups and automatic grouping; allow selecting one or multiple groups. Do not force every unit of a type into a single formation.
- Detailed implementation waves are defined below and supersede the preliminary wave outline. No gameplay implementation yet.
- Equal AI capabilities on both sides; player orders protected. Avoid rigid scripted strategy cycles. Keep per-frame work localized, and review the roadmap/maps after each update.

### Mixed-composition battalions (user design requirement)
- Battalion roles must emerge from actual composition, not a rigid unit-type label. Allow heterogeneous infantry (shields, berserkers, swordsmen, pikes, etc.), mixed ranged (archers, crossbows, etc.) and compatible combined-arms groups. Keep homogeneous groups valid too.
- Calculate continuous capability traits from living members: aggression, protection, reach, ranged pressure, mobility, anti-cavalry, durability, morale, support and siege capability. Weight by relevant combat contribution and count/health; avoid letting a single specialist determine the whole group's doctrine.
- Example: mostly berserkers with a minority of shields uses shields as a forward screen during approach and fights aggressively once contact/openings occur; mostly shields with a few berserkers holds ground and uses berserkers for localized counterattacks. Mixed archers/crossbows use differing ranges and reload behavior; mixed melee/ranged keeps a protective front and firing lanes, with role-sensitive positions and threat response.
- Reassess capabilities after casualties, dismounts, reinforcements, morale changes and terrain constraints. Maintain stable membership and objectives unless a deliberate split/merge is warranted. Give the player tools to compose groups; automatic demo/AI grouping should build sensible mixed and specialist formations. Battalion intent and local formation behavior should be distinct from individual combat AI.

### v0.13.3 implementation roadmap (approved direction; work pending)
| Wave | Scope | Acceptance criteria | Status |
| --- | --- | --- | --- |
| 1 | Persistent mixed battalion model and group UI: stable IDs, explicit membership, automatic spatial grouping, group creation/selection, unit-level opt-out; preserve redeployment | Mixed and homogeneous groups persist; multiple groups of same role; no unit duplicated, lost or assigned across teams; all 12 maps retain edge deployments | Complete |
| 2 | Composition intelligence: continuous aggression, protection, reach, ranged pressure, mobility, anti-cavalry, resilience, support and siege capability; current strength, cohesion, morale | Berserker-majority vs shield-majority groups have distinct tendencies; traits recalculate after casualties/dismounts; minority specialists do not dictate entire doctrine | Complete |
| 3 | Adaptive internal formations: role-aware slots, mixed ranged spacing, shield screens, pike front, assault openings, line/column/wedge/square/ring; terrain-aware movement and group pace | Troops preserve identity, avoid obstacles, narrow at crossings, permit individual combat; formations reform when safe; mixed ranged engage at appropriate ranges | Pending |
| 4 | Independent battalion commanders: evaluate local threats, support, attack, hold, screen, skirmish, flank, intercept, withdraw, regroup; persistent intent and change thresholds | Two same-composition groups can behave differently given different situations; group decisions don't oscillate; direct player orders remain authoritative | Pending |
| 5 | Army-level orchestration: assign sectors/wings/task forces, assess enemy group threats and opportunities, protect rear, maintain reserves, distribute compatible objectives | General delegates group objectives instead of repeatedly micromanaging individual units; multiple squads perform simultaneous distinct missions; both sides use equal capabilities | Pending |
| 6 | Combined-arms operations and dynamic adaptation: readiness/contact-triggered attacks, coordinated flanks, reserves, support requests, counter-tactics, controlled split/merge and rally | Attack phases follow conditions, not elapsed-time scripts; failed flank can be canceled; mixed groups react to changing composition and local losses; no artificial forced strategy diversity | Pending |
| 7 | Observability, optimization and regression: group overlays, intent/reason and cohesion readout, bounded caches, staggered updates, spatial query improvements where profiling supports them | All 12 maps tested in both modes; seeded focused scenarios and full battles; player ownership, reset, pathfinding, terrain, camera and minimap verified; benchmark 300 units and larger counts separately; retain cap unless benchmarks support raising it | Pending |

Implementation cadence: keep simulation/individual combat at the current 60 Hz; group intelligence approximately 0.4–0.8 s and general strategy approximately 2–3 s (staggered evaluations; tune from profiling). Avoid a new parallel AI stack: migrate existing general/squad code in stages and remove superseded logic after parity checks. Version remains v0.13.3 across these waves until integrated release. After each wave, test, audit, record commit and limitations, revisit map regressions and update this roadmap. Do not mark browser/mobile tests as passed if unavailable. Do not progress to v0.14 until core behavior passes. Larger-scale 1,000–2,000 units is a future goal, not a guaranteed v0.13.3 deliverable.

- v0.13.2 UI follow-up — In-game Roadmap popup; code commit `fe9784d`. Header button opens a native dialog with the broad version list, completed/next/planned indicators, and a link to the detailed plan. Loads ROADMAP.md when available with bundled fallback. Battle simulation pauses while the modal is open and returns to its previous state when closed. Mocked DOM checks passed for rendering, parsing, open and pause/resume; all 12 maps passed deployment and short simulation/drawing regression checks. Live browser appearance and touch interaction remain unverified. No AI changes or version bump; v0.13.3 remains next.

- v0.13.3 Wave 1 — commit `9365ce8`: persistent mixed battalion registry, spatial compatible-role grouping, custom mixed groups, individual opt-out, whole-group selection and redeployment persistence. All 12 maps verified membership integrity, spawn terrain/edge checks, exact group reset and short Sandbox/General simulation/draw. Focused custom infantry/ranged group and solo opt-out checks passed. Legacy general still delegates by role subsets pending Waves 4–5; live browser interaction unverified. Next Wave 2.

- v0.13.3 Wave 2 — commit `a9b2034`: health-weighted continuous capability traits (aggression, protection, reach, ranged pressure, mobility, anti-cavalry, durability, support, siege, strength, morale, cohesion and pace), group readout and initial trait-based formation tendencies. New manual placements can join nearby automatic groups without altering custom groups. All 12 maps passed short Sandbox/General simulation, edge/terrain and camera checks. Focused 6 berserkers/2 shields: aggression 78, protection 32; inverse composition: aggression 40, protection 69. After berserker casualties: aggression 21/protection 88. Dismount updated mounted fraction. Initial test scale mismatch corrected and retest passed. No stat bonuses. Legacy role-subset general remains until Waves 4–5. Next Wave 3.
