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
- Proposed waves: (1) group model and selection, (2) wing/task-force allocation and delegated behavior, (3) dynamic formation layouts and terrain positions, (4) context-driven multi-group operations with readiness/phase conditions, (5) regroup, split/merge and reserves/counter-tactics, (6) all-map and full-length performance/balance tests. No gameplay implementation yet.
- Equal AI capabilities on both sides; player orders protected. Avoid rigid scripted strategy cycles. Keep per-frame work localized, and review the roadmap/maps after each update.

### Mixed-composition battalions (user design requirement)
- Battalion roles must emerge from actual composition, not a rigid unit-type label. Allow heterogeneous infantry (shields, berserkers, swordsmen, pikes, etc.), mixed ranged (archers, crossbows, etc.) and compatible combined-arms groups. Keep homogeneous groups valid too.
- Calculate continuous capability traits from living members: aggression, protection, reach, ranged pressure, mobility, anti-cavalry, durability, morale, support and siege capability. Weight by relevant combat contribution and count/health; avoid letting a single specialist determine the whole group's doctrine.
- Example: mostly berserkers with a minority of shields uses shields as a forward screen during approach and fights aggressively once contact/openings occur; mostly shields with a few berserkers holds ground and uses berserkers for localized counterattacks. Mixed archers/crossbows use differing ranges and reload behavior; mixed melee/ranged keeps a protective front and firing lanes, with role-sensitive positions and threat response.
- Reassess capabilities after casualties, dismounts, reinforcements, morale changes and terrain constraints. Maintain stable membership and objectives unless a deliberate split/merge is warranted. Give the player tools to compose groups; automatic demo/AI grouping should build sensible mixed and specialist formations. Battalion intent and local formation behavior should be distinct from individual combat AI.
