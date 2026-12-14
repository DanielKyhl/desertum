# Design Decisions — approved 14 Dec 2026

*Phase 2 base. Every design doc must agree with this and with the signed-off lore in `docs/lore/` (especially `03-cast.md` and `04-story-spine.md`). Use the genre numbers in `docs/02-kingdom-rush-breakdown.md` as a balance reference; design your own.*

## Core
- **Genre:** Kingdom Rush-style tower defense battles, plus a campaign map between battles.
- **Engine:** Godot 4.8, 1920×1080, a lightweight Compatibility renderer.
- **Art:** clean vector art with bold outlines. Give every unit and tower a silhouette, colours and one memorable detail.
  - **Natives:** warm colours (indigo felt, ochre, rust, copper, bone white).
  - **Ordinate:** slate grey, steel blue, white, cyan core-light.

## 1. Seats, not lives ✅
- Each map's exit leads to something sacred (a keeping-field, a shrine, the Sounding Halls).
- Every enemy that gets through **cuts seats** (graves). A battle starts with **20 seats**.
- Stars are scored on seats saved: 3★ = 18+, 2★ = 6–17, 1★ = 1–5.
- Big enemies cut more seats than small ones.

## 2. Damage model ✅
| Type | Source | Strong vs | Weak vs |
|---|---|---|---|
| Kinetic | bullets, blades | troops | armour |
| Resonance | tuned selm vibration | **machines** (crystal cores) | flesh (half damage) |
| Explosive | charges, mortars | groups and armour (ignores half of armour) | cannot hit flyers |

- **Enemy defences:** armour % (reduces kinetic damage) and damping % (reduces resonance damage).

## 3. The four tower lines ✅
| Line | People | Role |
|---|---|---|
| Hunter's Blind | Nuuvai | ranged, fast single target, hits air |
| Ward Line | Hessai militia | barracks: 3 blockers, movable rally point |
| Listening Stone | Ulenna listeners | resonance damage, slows machines |
| Blast Crew | Kalvai cutters | artillery splash, ground only |

- **Tiers 1–3,** then **tier 4 branches into Consecrated or Salvaged.** ✅
  - **Consecrated** is faith and tradition.
  - **Salvaged** is stripped imperial tech: strong, with a cost or drawback.
  - The campaign's consecrate/salvage choices decide which branches are unlocked.
  - Each branch has 2–3 abilities, bought during battle.

## 4. Enemies
- About **14 Ordinate types**: troops, machines (weak to resonance) and support.
- **Licensed listeners** perform the "releasing rite": nearby machines are immune to resonance until the listener is killed.
- **Bosses follow the story spine:** Askett three times (3.2, 4.3, 5.4), plus act bosses.

## 5. Heroes ✅
- **1 Remembered per battle,** unless the story fixes one.
- **Kit:** 1 passive, 2 automatic skills and 1 ultimate the player triggers.
- **Levels persist,** with catch-up XP.
- **Open fall-risk warnings:** a red banner before any battle where a hero can fall.
- **Imrahel** is the fixed hero in 5.4.

## 6. Powers
- **Call the Warding** (reinforcements) and **Rockfall** (area strike). Each act gives them new flavour (e.g. an ice-dam break in the Thaw, city rebels in Imareth).

## 7. Campaign ✅
- **Fixed linear order** of battles, following the 19 battles in `04-story-spine.md`.
- **Map:** a painted strip of the twilight band, dark on the left and dawn on the right.
- **Choice events** appear as comic cards between battles.
- **Star upgrade tree:** permanent upgrades, free reset, no grinding.

## 8. Screens
Title → campaign map → war tent (heroes, upgrades, the **Book of the Kept** encyclopedia) → pre-battle (hero pick, fall-risk banner) → battle → results → back to the map. The intro comic plays on first launch.

## Doc ownership
| Doc | Owns |
|---|---|
| 01-towers-and-combat.md | Damage formula, the 4 tower lines, tiers, both tier-4 branches, abilities, powers, economy (gold, costs), build-plot rules |
| 02-enemies-and-bosses.md | Enemy roster, stats, intro schedule per battle, all bosses |
| 03-heroes.md | Hero kits for the 6 Remembered and Imrahel, progression, falls in battle |
| 04-campaign-and-screens.md | Campaign map, choice-event presentation, meta tree, all screens and menus, battle HUD, saving |
