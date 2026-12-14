# 02 — Kingdom Rush: How It Works

*Researched 13 Dec 2026 across KR1 (2011), Frontiers, Origins, Vengeance, Alliance and **Kingdom Rush 6: Genesis TD** (out 24 Sep 2026). Numbers are KR1 unless marked otherwise. Use this to study the **mechanics**; their names, art and levels are not ours to copy.*

---

## 1. The meta loop (outside of battle)

**World map**
- Stages are nodes along a route, and beating one unlocks the next.
- KR1 has 12 campaign stages. Beating the finale opens bonus stages.

**Stars**
- A stage starts with 20 lives.
- 18+ lives left = 3★, 6–17 = 2★, 1–5 = 1★. Your best result is kept.

**Challenge modes** (each adds +1★, so 5★ max per stage)
- **Unlock:** a 3★ Campaign clear.
- **Heroic:** 6 hard waves, 1 life, star upgrades capped.
- **Iron:** 1 huge wave, 1 life, only 1–3 tower types allowed.
- **Genesis adds:** Blitz (3 waves, 2.5× gold, faster enemies), Hero Party (4 heroes, no spells), Spell Rush, and Classic Rush.

**Difficulty**
- Casual / Normal / Veteran set enemy HP to ×0.8 / ×1.0 / ×1.2. Casual also gives your units +20% HP.
- You can switch difficulty any time from the map.
- **Impossible** was added later: +10% enemy speed and up to about 2.5× HP.

**Replay hooks**
- Missing stars and challenge stars
- Higher difficulties
- Gems (kept even if you lose)
- Achievements

## 2. Permanent progression

**KR1 star tree**
- 6 trees (4 towers + 2 spells) of 5 upgrades each, bought in order.
- Buying everything costs 65★ out of 130 available, and a full reset is free.
- Upgrade types:
  - **Stat boosts**
  - **Economy:** −10% build cost; archer refund raised from 60% to 90%
  - **New mechanics:** armour piercing, a double-damage chance, true-damage thorns, slow

**Genesis tree**
- 4 tower trees of 7 upgrades. After 2 upgrades each tree branches A/B, and you can switch branches.
- The final upgrade unlocks a tower **Ultimate**.
- Points come from **campaign progress, not grinding**.

**Heroes**
- **KR1:** levels 1→10 *inside* a battle, then resets.
- **Frontiers onward:** levels persist, and you spend skill points.
- **Origins:** adds a hero ultimate button.
- **Genesis:** catch-up XP (×2 if the hero is behind, ×0.5 if ahead). A patch cut the XP needed for max level by 40%.

**Gems / consumables**
- Gems drop from "carrier" enemies.
- They buy bombs, freezes, +5 lives, +500 gold and a screen nuke.

## 3. The tower system — the heart of the game

**Four archetypes, each with a clear job**

| Archetype | Role | Damage | Hits air? |
|---|---|---|---|
| Archer (ranged) | Fast, cheap, single target | Physical | Yes |
| Barracks | 3 soldiers that **physically block** the road | Physical (melee) | No |
| Mage | Slow, heavy hits, armour-ignoring | Magic | Yes |
| Artillery | Area splash | Explosive (ignores half of armour) | No |

**Build plots**
- Fixed spots (8 on stage 1).
- Tap a plot and a **ring menu** of 4 tower icons appears. One tap previews the range circle and stats; a second tap builds.
- The same ring handles **upgrade / sell / rally point**.

**Costs and tiers**
- Archer/Barracks cost 70, then +110, then +160 (340 total for tier 3). Mage starts at 100, Artillery at 125.
- At **tier 3 each tower branches into 1 of 2 specialists** (230–400 gold).
- Each specialist has 2–3 **abilities bought in battle** (3 levels, 150–300 gold each). These soak up late-game gold.

**Selling:** 100% refund before wave 1, 60% after.

**Barracks details:** soldiers respawn in 10 s and regenerate out of combat. The **rally flag** can be moved within a range circle, so you choose where enemies get stopped.

**Map towers:** some stages have unique towers built into the map.

**How later games changed it**
- **Vengeance/Alliance/Genesis:** many more tower types, and you **pick a loadout of 5** before each stage.
- **Vengeance's mistake:** it switched to straight-line upgrades with no branch, and fans missed the mid-level choice.

## 4. Combat model

**Damage formula:** `damage × (1 − protection)`
- Physical is reduced by **armour %**.
- Magic is reduced by **magic resist %**.
- Explosive is reduced by **half of armour**.
- True and poison damage ignore both.
- Example: 14 physical vs 80% armour = 2 damage.

**Enemy roles to design around**
- **Movement:** fast runners, tunnellers (skip part of the path), flyers (skip soldiers).
- **Defence:** armoured, magic-resistant, shields that block N hits, dodges vs melee.
- **Support:** healers, regenerators, spawners/necromancers.
- **Threats to your units:** debuffers, ranged units that shoot soldiers, brutes that shred soldiers.
- **Bosses:** scripted attacks, immune to instant-kill.

**Lives cost:** each enemy costs a set number of lives if it gets through.

**Paths**
- Multiple entrances
- Split paths that merge near the exit
- Specific enemies assigned to specific lanes
- Map events that open new lanes

## 5. Waves and economy
- **Gold:** start with 265 (stage 1). Kills pay gold.
- **Wave indicators:** skull icons at each entrance with a timer; a winged skull warns of flyers. Tap once to preview what's coming, tap again to call it.
- **Call early:** +1 gold per second left on the timer, *and* all spell cooldowns advance by the same amount. This is the main risk/reward lever.
- **Wave counts:** 7–20 waves per stage (KR1), 5–15 (Vengeance).

## 6. Heroes and active powers
- **Heroes:** select the hero, tap the ground to move. They auto-attack, block like soldiers, fire skills automatically, and respawn after about 15 s. Later games field 2 heroes.
- **Spells (KR1):**
  - **Meteor strike:** true damage, 80 s cooldown.
  - **Reinforcements:** 2 temporary soldiers, 10 s cooldown.
  - Both unlock *during* stage 1, as a tutorial.
- **Spells (Genesis):** pick 3 from a pool.

## 7. Encyclopedia, achievements, tone
- **Encyclopedia:** an entry fills in the first time you meet an enemy, with stats and a tip. A tip also appears after a defeat.
- **Achievements:** 74 in KR1, including silly ones (click a sheep 8 times and it explodes).
- **Tone:** humour, clickable map props and pop-culture easter eggs. The lead designer calls these a key differentiator.

## 8. UI/UX patterns
- **Simple stat labels:** Range: Short / Average / Long and Fire rate: Fast instead of raw numbers.
- **Mobile-first input:** big plots, ring menus, tap to preview / tap to confirm.
- **Minimal on-screen info:** no floating damage numbers, just small health bars plus hit and death animations.
- **One-screen battlefield:** each battlefield fits on one screen.
- **Distinct look:** a wood-and-iron UI style. Genesis tried a different UI, got backlash, and went back to it.

## 9. Pacing
- **One new concept per stage,** each setting up the next.
- **Rhythm:** stage 5 is a deliberate breather and stage 11 is the hardest. The finale adds no new enemies; it tests everything.
- **Tower unlocks:** specialist towers unlock gradually between stages 4 and 10.
- **Size:** 12–18 campaign stages at launch, roughly doubled by later updates.
- **Length:** 10–30 min per stage. There was no fast-forward for years, a common complaint.

## 10. Monetisation and what fans complain about
- **Paid heroes and towers inside a paid game** is the series' biggest source of resentment. Alliance's in-app purchases were called "grating".
- **Genesis:** on Steam (~$20) every reward unlocks with stars; on mobile ($6.99) those rewards are in-app purchases.
- **Other complaints:**
  - Linear upgrades (Vengeance)
  - A "tacked-on" skill tree and dominant air units (Alliance)
  - Grindy per-tower XP, scrapped in Genesis
  - Long stages with no mid-stage save
  - Hero micromanagement becoming a chore

## 11. Why it feels good
- **Readable art:** chunky, with a distinct silhouette for every enemy.
- **Easy to learn, hard to master** (co-founder Pablo Realini).
- **Constant small decisions:** spells, early calls, rally flags and the hero keep you busy, not watching.
- **Visible progress:** you watch your "destruction machine" grow as each tower tier visibly changes.
- **Difficulty:** a fair but steep curve, with optional mastery on top.

---

## Design pillars worth keeping
1. Four readable archetypes with clear counters: physical vs magic, single vs area, ground vs air
2. Blocking melee units + movable rally points, so the road itself is something you control
3. Fixed build plots, so level design and trade-offs matter
4. A late branch choice + in-battle ability purchases, giving a long gold sink and a mid-level decision
5. Call-early for gold and spell cooldown, as a speed lever for skilled players
6. Next-wave previews + first-encounter enemy cards
7. Stars scored on lives, plus challenge remixes of the same map, for cheap replayability
8. A cheap, fully resettable upgrade tree funded by progress, not grinding
9. Failing still moves you forward (gems kept on a loss)
10. One new concept per stage, with breathers

## Pitfalls to beat them on
- **Monetisation:** pick one model and be clear about it. No paid towers or heroes inside a paid game.
- **No grinding:** use catch-up XP or global upgrades.
- **Every upgrade should change how you play,** never a straight-line stat bump.
- **Balance threat types** so no single enemy type (e.g. air) dominates.
- **Add 2× speed and autosave between waves.**
- **Keep hero control optional** and the UI minimal.

---

## Our baseline feature list (vertical slice)
Built from the above. This is what the first playable needs:
- [ ] World map with 3 stage nodes, unlocks and 1–3★ ratings
- [ ] Battle scene: path(s), fixed build plots, ring build menu, range preview
- [ ] 4 tower lines × 3 tiers (branches later), sell for 60%
- [ ] Barracks soldiers that block, with a rally flag
- [ ] Damage types + armour/magic resist
- [ ] 6 enemy types (basic, fast, armoured, magic-resistant, flyer, healer) + 1 boss
- [ ] Wave system with entrance indicators, preview, call-early bonus
- [ ] 1 hero (click to move, auto-attack, 2 skills)
- [ ] 2 active powers (area strike + reinforcements)
- [ ] Gold, lives, win/lose screens, 2× speed
- [ ] Save file (stars per stage)
