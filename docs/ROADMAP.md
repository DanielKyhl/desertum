# Desertum — Roadmap (Tower Defense + Strategy Campaign)

*Written 14 Dec 2026. The tactics version is a separate track later on (Phase 7).*

## How we work
- **You:** decide, playtest, and approve each gate. Nothing moves to the next phase without your OK.
- **Claude:** writes the code (Godot/GDScript), the art (SVG + Blender scripts) and the design docs, and runs parallel agents when work splits cleanly.
- **Gates (🚦):** a checkpoint where you review and say yes, change it, or no.
- **Everything lives in the `desertum` GitHub repo:** docs in `/docs`, the game in `/game`, raw art sources in `/art_src` (Git LFS).

---

## Phase 0 — Setup *(≈ 1 session)*
1. Clone `desertum` to a folder on your PC and move the session there.
2. Create the Godot 4.8 project: Compatibility renderer, 1920×1080, GDScript.
3. Folder structure, `.gitignore`, and Git LFS for art and audio files.
4. Move the existing docs in, and archive the outdated desert-era canon.

🚦 **Gate 0:** the project opens in Godot, and the first commit is on GitHub.

## Phase 1 — Lore bible *(≈ 1–2 sessions)*
Turn the approved brainstorm into canon. Three agents work in parallel, then Claude merges their docs:
- **World:** the tidally locked planet, the twilight band, the climate zones, and the crystal lattice (the science and how it is mined).
- **Peoples and faith:** the listener faith and its rituals, the native cultures, the ruling family and its secret deal, and the Empire (what it is, why it needs the crystal, how it rules).
- **Cast:** the protagonist, the antagonists (with real motives), the Remembered heroes, and what the title means.
- **Story spine:** the route from the dark edge to the capital at the "eternal dawn", act by act, plus the ending.
- **Intro comic script:** panel by panel.

🚦 **Gate 1:** you approve the lore bible, and names are final.

## Phase 2 — Game design *(≈ 1–2 sessions)*
Again in parallel, then merged:
- **Battle systems:** the 4 rebel tower lines (tied to the factions and the faith), the damage model, the enemy roster, bosses, powers and heroes in battle.
- **Campaign layer:** the twilight-band map, choosing regions, choice events (consecrate or salvage), consequences, and whether a Remembered hero can fall permanently.
- **Screens and flow:** title, campaign map, hideout/hero screen, pre-battle, battle HUD, results, comics.
- **Content list:** how many regions, levels, enemies and towers for the first full version.

🚦 **Gate 2:** you approve the design, and it is frozen for the prototype.

## Phase 3 — Grey-box prototype *(≈ 2–3 weeks)*
One playable level with **placeholder shapes**, no real art yet. The point is to prove it's fun.
- A path, build plots and the ring build menu
- 4 tower lines with tiers 1–3 and selling
- 5 enemy types, including a flyer and an armoured one
- Waves, calling waves early, gold and lives
- 1 hero and 2 powers
- Win/lose screens and 2× speed
- A bare-bones campaign map with 2 nodes and 1 choice event

🚦 **Gate 3:** you play it. Is it fun? We tune the balance until it is.

## Phase 4 — Art style lock *(≈ 1 week, can overlap with Phase 3)*
- Style tests: one tower in 3 tiers, 2 enemies, 1 hero, one patch of terrain, and one UI panel
- 2–3 style variations, for example more painterly vs cleaner
- The final style guide: palettes per region, line weight, scale rules

🚦 **Gate 4:** you pick the art style.

## Phase 5 — Vertical slice *(≈ 4–6 weeks)*
A short "real game" you could show anyone:
- Intro comic, title screen and campaign map
- **3 finished levels** in the first region, in the final art style
- Hero, towers to tier 4 with one specialist branch, and 2–3 choice events
- Sound effects and music, plus saving and loading
- The full menu flow

🚦 **Gate 5:** is this the game we want to make in full? *(The big decision point.)*

## Phase 6 — Full production *(months)*
- Region by region: each region needs a tileset, its levels, new enemies, a boss and story events.
- Playtest after every region; balance passes; achievements; difficulty modes.
- Share builds with friends for playtesting: a Windows .exe zip, or itch.io as a private/restricted page.
- **Not targeting Steam for now.** We'll reconsider once friends have played it.

## Phase 7 — Tactics prototype *(optional, anytime after Gate 3)*
- One tactics mission using the same lore, art style and characters, to compare.
- If it wins, the lore, art and story assets carry over.

---

## Immediate next steps
1. **You:** confirm the GitHub username and where on your PC the project folder should live.
2. **Claude:** Phase 0 setup.
3. **Claude + agents:** Phase 1 lore bible, for your review.
