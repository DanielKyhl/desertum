# Game Design

*Phase 2 of the [roadmap](../ROADMAP.md). Status: **draft, awaiting your approval (Gate 2)**.*

| Doc | What's in it |
|---|---|
| [00-decisions.md](00-decisions.md) | The design choices you approved (seats, damage model, Consecrated/Salvaged, open fall warnings, linear order) |
| [01-towers-and-combat.md](01-towers-and-combat.md) | Damage formula, build plots, economy, the 4 tower lines and their tier-4 branches, powers, the star tree, opening balance |
| [02-enemies-and-bosses.md](02-enemies-and-bosses.md) | 14 Ordinate units, 7 boss fights, the enemy intro schedule for all 19 battles, waves, regional hazards |
| [03-heroes.md](03-heroes.md) | Kits for the 6 Remembered and Imrahel, progression, how heroes fall |
| [04-campaign-and-screens.md](04-campaign-and-screens.md) | Campaign map, choice cards, war-tent hubs, battle HUD, results, comics, saving, settings, fonts |

## Made consistent across docs
- **Jammed:** towers are never destroyed, only **jammed** for a few seconds (by damper spikes, boss shelling and the like).
- **The star tree:** 5 trees (4 tower lines + powers) × 5 ranks = **40 stars**, of 57 possible.
- **"Released":** a licensed listener's rite does two things inside its radius. Machines become immune to resonance, and Salvaged towers deal −50% damage.
- **Branch unlocks:** each consecrate/salvage choice decides one tower line.
  - Broken Rig → Hunter's Blind
  - Blank Seats → Blast Crew
  - Singing Seat → Listening Stone
  - Silencing Works → Ward Line
  
  Tier 4 opens in Act II. Until its own choice happens, a line uses a provisional branch set by the Broken Rig choice.

## Open decision for you
**When is a hero's fall final?**
- **A. Instantly (harsh):** the fall saves at once, and restarting can't undo it. This is how 03 is written.
- **B. On Continue (forgiving):** the results screen offers "Replay the battle to try to save them". The fall becomes permanent only when you press Continue. This is how 04 is written.
