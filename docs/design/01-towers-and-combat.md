# 01 — Towers and Combat

*Owns: the damage formula, the four tower lines, tiers, tier-4 branches, abilities, powers, economy and build plots. Follows `00-decisions.md` and `docs/lore/`. Written 14 Dec 2026.*

**Units:** pixels at 1920×1080; rate = seconds between attacks. The HUD shows range in words: **Short** ≤ 250, **Average** 251–300, **Long** 301–360, **Very long** > 360.

---

## 1. Damage

```
damage = base × (1 − effective defence) × flesh factor × (1 + bonuses)
```

| Type | Effective defence | Flesh factor | Hits flyers |
|---|---|---|---|
| **Kinetic** | armour % | 1 | yes |
| **Resonance** | damping % | **0.5 vs flesh**, 1 vs machines | yes |
| **Explosive** | **half** of armour % | 1 | **no** |
| **Crushing** (powers and two abilities) | none | 1 | no |

**Rules**
1. Every enemy is tagged **flesh** or **machine**. 02 sets the tag, armour and damping.
2. Armour and damping cap at **80%**. The only immunity is the **releasing rite**: machines near a living licensed listener take 0 resonance.
3. **Bonuses add together**, then multiply once.
4. Armour shred applies *before* explosive halves armour.
5. Round to the nearest whole number. The minimum is **1** unless immune.
6. **Slows don't stack;** the strongest applies. **Bosses** take half of every slow, root and stun duration.
7. **Towers have no HP.** Enemies affect towers only by **jamming** them (no fire for a few seconds). 02 decides who jams; 03's Edvin clears jams.

| Attacker | Target | Sum | Result |
|---|---|---|---|
| Cairn Blind, 12 kinetic | Heavy trooper, 50% armour | 12 × 0.5 | **6** |
| Halu's Circle, 28 resonance | Walker, machine, 20% damping | 28 × 0.8 | **22** |
| Halu's Circle, 28 resonance | Trooper, flesh, 0% damping | 28 × 0.5 | **14** |
| Halu's Circle, 28 resonance | Walker beside a licensed listener | immune | **0** |
| Cutter's Mortar, 26 explosive | Walker, 40% armour | 26 × (1 − 0.20) | **21** |
| Cutter's Mortar | Survey drone (flyer) | can't target | **—** |
| Dusk Watch, 20 kinetic, lamped (+25%) | Heavy trooper, 50% armour | 20 × 0.5 × 1.25 | **13** |

---

## 2. Build plots: the barren marks

**Why plots are fixed.** The Warding may only raise a weapon where **no one is kept**. Before battle, a listener sounds the ground with a tuning rod. Where the rock answers nothing, a Kalvai cutter chisels three notches in a ring around a hearth-dust handprint. That **barren mark** is the only place a tower may stand. A gun over a seat would shake the kept with every shot, and the faith forbids striking stone in anger.

**Why more later:** the dark edge is packed with graves; sunward lie empty rock and Ordinate concrete.

| Act | Plots per battle |
|---|---|
| I | 8, 8, 9 |
| II | 9, 10, 10, 10 |
| III | 11, 11, 12, 11 (+1 in 3.4 if the guild masters are pardoned) |
| IV | 12, 12, 13, 13 |
| V | 13, 13, 14, 14 |

**Ring menu** (matches 04's HUD):
- **Empty mark:** N Blind, E Stone, S Blast, W Ward, each with its cost. First click previews; second click builds.
- **Built tower:** Upgrade (N), Sell (S), Rally (W, Ward Line only).
- **Tier 3:** Upgrade splits into Consecrated (left) and Salvaged (right). A locked branch shows a padlock and the choice that opens it.
- **Tier 4:** 2–3 ability discs, three level pips each, bought in order.

**Selling:** **100% before wave 1** is called, **60% after**, of everything spent, abilities included.

**Rally points:** the flag can sit on any road within 180 px of the Ward Line. Moving it is free. Each warden blocks one ground enemy, never flyers. Respawn takes 10 s; regen is 5% of max HP per second after 3 s out of combat. Called fighters and the hero block the same way.

---

## 3. Economy

| Act | I | II | III | IV | V |
|---|---|---|---|---|---|
| Starting gold | 260 (1.3: 300) | 400 | 550 | 700 | 850 |

- **Gold per kill (rule for 02):** max HP ÷ 10, minimum 3. Add +25% for flyers and for enemies with 40%+ armour or damping. Bosses pay 150–400.
- **Wave budget:** bounties over a battle total about **2–3× the starting gold**.
- **Call early:** the timer runs 25 s. Calling pays **1 gold per second left**, and **both power cooldowns advance by the same number of seconds.**
- **Interest: none.** Gold is for the field, not the purse; to the Nuuvai, waste is shameful.
- **Keeping:** each point takes **20 gold off every Consecrated tier-4 purchase** (max 4). The salvage count has no gold effect.

| Story choice | Effect on numbers |
|---|---|
| Broken Rig, Salvage | Hunter's Blind tier 1 costs 80 ("recruits cost more"); +2 bonus stars ("early tech") |
| Name at the Fires, Embrace | Every tier 1 costs −10 |
| Guild Masters to the crews | Blast Crew tiers 1–3 cost −10% |
| Singing Seat, Salvage | Salvaged branches +10% damage from 4.2 on |
| Silencing Works, Seize | Salvaged tier-4 purchases −15% in 5.2–5.4 |

---

## 4. The four tower lines

**Art rule.** Consecrated branches add felt, bronze and bone white, with lilac light from **vein selm** (cloudy crystal grown on no one). Salvaged branches bolt stripped Ordinate steel around a **grave-grown lattice core**. The rebels smash the cyan lenses and paint over the grid emblems in ochre, so cores glow **hot white with a lilac flicker**. Cyan still only means the Ordinate.

**Every Salvaged branch: "Released."** Inside a licensed listener's rite radius, a Salvaged tower deals **−50% damage** and its abilities pause. The rite calms grave-selm, whoever holds it. 02 must show the radius.

### 4.1 Hunter's Blind — Nuuvai hunters
*Fast, single target, hits air.*

| Tier | Name | Visual |
|---|---|---|
| 1 | **Hide Blind** | A half-buried indigo felt dome with a slit; one hunter's chest lamp glows through it |
| 2 | **Cairn Blind** | The dome raised on a basalt cairn, frost-white fur trim, two hunters |
| 3 | **Dusk Watch** | A tall layered dome painted with pale face-lines, three hunters, lamps in a row like eyes |

| Tier | Cost (total) | Damage | Rate | Range | Targets |
|---|---|---|---|---|---|
| 1 | 70 (70) | 5–8 kinetic | 0.8 | 280 | 1, ground + air |
| 2 | 110 (180) | 10–14 | 0.7 | 300 | 1, ground + air |
| 3 | 160 (340) | 16–24 | 0.6 | 320 | 1, ground + air |

**Consecrated: The Lamp Watch** (260; total 600). An elder hunter on a high ice-cut platform, rifle as tall as she is, one great bronze lamp throwing a copper cone onto the road. A slow long shot that makes everyone else hit harder: 45–65 kinetic, rate 1.2, range 400.

| Ability | L1 | L2 | L3 |
|---|---|---|---|
| **Lamp Mark:** every 3rd shot lamps the target; it takes extra damage from all sources for 4 s | 200: +15% | 150: +25% | 150: +35%, 6 s |
| **Pinning Shot:** every 12 s, hits the fastest enemy in range and pins it | 200: 80, 1.5 s | 150: 130, 2 s | 150: 180, 2.5 s, every 9 s |

**Salvaged: The Glasseye Nest** (300; total 640). The dome roofed with Corps plate, a captured repeater on a tripod, a lattice optic strapped on with rawhide, snow heaped on the core housing. A stream of fire split between 2 targets: 12–16 kinetic, rate 0.2, range 330.
**Drawback, "Heat-song":** after 6 s of firing the core screams and the crew packs it with snow: **2 s of silence.**

| Ability | L1 | L2 | L3 |
|---|---|---|---|
| **Drum Feed:** longer firing before the scream | 200: 8 s | 150: 10 s | 150: 12 s, cools in 1.5 s |
| **Lattice Lock:** the optic tracks drones | 250: +30% vs flyers | 150: +50% | 150: +70%, first hit roots a flyer 1 s |

### 4.2 Ward Line — Hessai militia
*Three blockers with a movable rally flag.*

| Tier | Name | Visual |
|---|---|---|
| 1 | **Field Picket** | A reed lean-to gatehouse; wardens in dun wraps with hoes, one-sided brims all facing one way |
| 2 | **Brim Wall** | A dry-stone pen with a bronze water-bell; rust-red round shields and spears |
| 3 | **Terrace Gate** | A small terraced gatehouse, green banners printed with field-dust handprints, halberds |

| Tier | Cost (total) | Warden HP | Armour | Damage | Rate |
|---|---|---|---|---|---|
| 1 | 70 (70) | 50 | 0% | 2–4 kinetic | 1.0 |
| 2 | 110 (180) | 100 | 15% | 4–7 | 1.0 |
| 3 | 160 (340) | 160 | 30% | 8–12 | 1.0 |

**Consecrated: The Hearth Ward** (240; total 580). Water-council elders with tall cairn-shaped shields, bone-white bands on every brim, a listener's bell above the gate. Self-healing crowd holders: 240 HP, 40% armour, 14–20 kinetic, double regen.

| Ability | L1 | L2 | L3 |
|---|---|---|---|
| **Water-Bell:** every 10 s, heals wardens, called fighters and the hero within 150 px | 200: 40 | 150: 70 | 150: 100, and clears slows |
| **One Brim:** wardens stand shoulder to shoulder | 200: each holds 2 enemies | 150: holding 2, they take −15% | 200: each holds 3 |

**Salvaged: The Plated** (280; total 620). Militia in stripped Corps plate, square shoulders over round Hessai bodies, collar tags hammered flat, brimmed hats worn over helmets, white shield emitters. The hardest wall, played actively: 400 HP, 60% armour, 22–30 kinetic.
**Drawback, "Carrying silence":** they kill in dead men's plate, and no listener tends them mid-battle. **No regen, no healing from any source, 16 s respawn.**

| Ability | L1 | L2 | L3 |
|---|---|---|---|
| **Lattice Shield:** a barrier that recharges after 12 s untouched | 200: absorbs 80 | 150: 140 | 150: 200 |
| **Breach Rush:** moving the flag makes wardens charge the first enemy they meet | 200: 60 damage, knockback 40 px | 150: 100 | 150: 140, 1 s stun |

### 4.3 Listening Stone — Ulenna listeners
*Struck vein-selm plays its tone into anything built on crystal. Resonance, slows machines, hits air.*

| Tier | Name | Visual |
|---|---|---|
| 1 | **Sounding Post** | A novice in a bone-white stole beside a waist-high lilac post, striking a bronze rod |
| 2 | **Halu's Circle** | Three posts in a ring; a barefoot listener kneels, palms on stone |
| 3 | **Deep Stone** | A tall six-sided column, an old deep listener and two humming novices; three rings pulse out |

| Tier | Cost (total) | Damage | Rate | Range | Machine slow |
|---|---|---|---|---|---|
| 1 | 100 (100) | 10–18 resonance | 1.5 | 260 | 20%, 1.5 s |
| 2 | 160 (260) | 22–34 | 1.5 | 280 | 25%, 1.5 s |
| 3 | 240 (500) | 40–60 | 1.5 | 300 | 30%, 1.5 s |

**Consecrated: The Namesinger** (300; total 800). A namesinger with open arms on a raised stone, the column wound with indigo name-strips, slow gold-lilac rings. The answer to licensed listeners and enemy support: 70–100 resonance, range 320, machine slow 40%.

| Ability | L1 | L2 | L3 |
|---|---|---|---|
| **The Answering:** out-sings the releasing rite in her range | 250: rite-protected machines take 50% | 150: 75% | 200: the rite does nothing in range |
| **Hush:** every 15 s, silences enemy healing, shields, rites and jamming in range | 200: 3 s | 150: 5 s | 150: 7 s |
| **Held Note:** every 12 s, roots all machines in range | 200: 1 s | 150: 1.5 s | 150: 2 s |

**Salvaged: The Borrowed Choir** (340; total 840). A breaker emitter dish caged over a grave-core and wired to the listener's rod; he kneels with his back to it. The beam is jagged white. It deals 22 resonance every 0.25 s and chains to 1 more machine within 100 px at 50%. Range 300, machine slow 30%.
**Drawback, "Discord":** the faithful won't sing beside a stripped core. **Consecrated towers within 220 px fire 25% slower.**

| Ability | L1 | L2 | L3 |
|---|---|---|---|
| **Chord:** more chain jumps | 200: 2 | 150: 3 | 150: 4, at 75% |
| **Overwrite:** every 20 s, writes a false order into the strongest non-boss machine in range; it walks back up the road | 250: 3 s | 150: 4 s, crushing 30 per s to enemies it passes | 200: 5 s, every 15 s |

### 4.4 Blast Crew — Kalvai cutters
*Artillery splash, ground only.*

| Tier | Name | Visual |
|---|---|---|
| 1 | **Powder Crew** | Two cutters in aprons and goggles with a squat carved-stone mortar |
| 2 | **Cutter's Mortar** | A bronze-banded mortar on a block emplacement, a pulley crane swinging charges |
| 3 | **Guild Battery** | Twin mortars under a columned hall front, forearm guards scored with tallies |

| Tier | Cost (total) | Damage | Rate | Range | Splash |
|---|---|---|---|---|---|
| 1 | 125 (125) | 8–16 explosive | 3.0 | 250 | 70 |
| 2 | 180 (305) | 20–32 | 3.0 | 260 | 75 |
| 3 | 260 (565) | 36–56 | 3.0 | 280 | 85 |

**Consecrated: The Oath Cutters** (320; total 885). A guild master at a stepped platform with a hand-cut great mortar carved *barren rock only*, ochre banners. Big blasts and road control: 60–90 explosive, range 300, splash 100.

| Ability | L1 | L2 | L3 |
|---|---|---|---|
| **Barren Seam:** every 15 s, splits 120 px of road for 6 s; ground enemies on it are slowed and take crushing damage | 200: 40%, 15 per s | 150: 50%, 20 per s | 150: 60%, 25 per s, 8 s |
| **True Cut:** every 14 s, a shaped charge hits the most armoured enemy in range, ignoring all armour | 250: 150 | 150: 250 | 200: 350 |

**Salvaged: The Breaker** (360; total 925). A captured tracked breaker rig, the machine that cuts graves. Its cab is torn off, crew in ear-wraps ride it, and lilac cracks spread in the ground. A sonic pulse: 80–120 explosive, range 280, splash 110, and machines hit are stunned 0.5 s.
**Drawback, "The Screaming":** every pulse deals **8 damage to your own wardens, called fighters and hero** within the splash +40 px (20 per second during Full Scream).

| Ability | L1 | L2 | L3 |
|---|---|---|---|
| **Shatter:** enemies hit lose armour for 6 s | 200: −15% | 150: −25% | 150: −35% |
| **Full Scream:** every 25 s, the whole range pulses for 2 s | 250: 60 per s | 200: 80 per s | 200: 100 per s, 3 s |
| **Remote Charges** (Edvin's): every 20 s, lays a road charge | 200: 120, max 3 | 150: 180 | 150: 240, max 4 |

---

## 5. Branch unlocks

- **Line unlocks:** 1.1 brings Hunter's Blind and Listening Stone (Lirra's tutorial). Ward Line arrives in 1.2. Blast Crew arrives in 1.3, with the walked-out crews at the Round Door.
- **Tier caps:** 1.1 allows tier 2; the rest of Act I allows tier 3. **Tier 4 opens in Act II.**
- **Each line has one deciding choice** (04's pairing, confirmed). Consecrate unlocks the Consecrated branch; Salvage unlocks the Salvaged one. The other branch stays locked until the campaign is finished.
- **Default: before its own choice, a line follows the Broken Rig.** The Warding's first decision sets how the rebellion arms until each people faces its own site. The branch is **provisional** (a dashed disc).
  - **If the deciding choice matches,** the branch becomes permanent and its **first ability level is free** in every battle.
  - **If it differs,** the provisional branch locks and the chosen one takes over from the next battle.

| Line | Deciding choice | Provisional from | Decided from |
|---|---|---|---|
| Hunter's Blind | **Broken Rig** (after 1.1) | — | 2.1 |
| Listening Stone | **Singing Seat** (before 4.2) | 2.1 | 4.2 |
| Ward Line | **Silencing Works** (before 5.2) | 2.1 | 5.2 |
| Blast Crew | **Blank Seats** (after 3.3) | 3.1 | 3.4 |

All four lines have a branch from the start of Act III.

---

## 6. Powers

Both unlock in 1.1, each with a one-line tip: Call the Warding before wave 2, Rockfall before wave 4. Each act changes art and sound, not rules; numbers scale by act.

- **Call the Warding:** 2 fighters appear on the road and block for **15 s**. **Cooldown 15 s.**
- **Rockfall:** 3 stones land over 1 s in a 120 px circle, each with a 60 px splash of **crushing** damage (no flyers). **Cooldown 75 s.**

| Act | Fighter HP / damage | Damage per stone | Call the Warding | Rockfall |
|---|---|---|---|---|
| I Rime | 60 / 3–5 | 40–60 | Nuuvai lamp-hunters with ice spears | **Icefall:** blue cornices cut loose from the basalt |
| II Thaw | 80 / 4–7 | 55–80 | Hessai mill youth with sluice-poles | **Dam-break:** an ice dam bursts across the road |
| III Quarry | 110 / 6–9 | 70–100 | Walked-out Kalvai crews with picks | **Scarp-fall:** cutters blow a cliff face |
| IV Stair | 140 / 8–12 | 90–130 | Listening-house wardens and pilgrims | **Stair-slide:** boulders rolled down the switchbacks |
| V Imareth | 180 / 10–15 | 110–160 | Lower Terraces rebels, Velle's quarter | **Terrace-fall:** city rebels topple a terrace wall |

---

## 7. The star tree

Five trees of five upgrades, bought in order. Costs are **1-1-2-2-2 = 8 per tree, 40 in total**, out of 57 campaign stars. **Reset is free and instant.**

| Rank | Hunter's Blind | Ward Line | Listening Stone | Blast Crew | Powers |
|---|---|---|---|---|---|
| 1 (1★) | **Waste Nothing:** Blinds sell for 90%, so you can reposition | **Long Flag:** rally circle +50%; wardens hurry to a new flag | **Tuning Rods:** chain to 1 more machine at 50% | **Survey Charges:** each Blast Crew lays one free mine (60) before wave 1 | **Three Spears:** 3 fighters, who throw spears at flyers |
| 2 (1★) | **Choose the Prey:** set targeting per Blind to First, Strongest or Flyers | **Water-Councils:** 7 s respawn, double regen | **Clear Tone:** the slow also hits flesh, at half strength | **Fuse Craft:** shells fly 40% faster; runners get hit | **Loosened Stone:** Rockfall cooldown 60 s |
| 3 (2★) | **Cold Patience:** a Blind idle for 3 s opens with a triple-damage shot | **Herders' Slings:** idle wardens sling 4–6 at ground and air within 120 px | **Counter-Song:** rite-protected machines take 25% from Stones | **Shaped Charge:** explosive ignores 75% of armour | **Held Ground:** fighters last 20 s and can be re-rallied |
| 4 (2★) | **Steel-Biter:** every 4th shot ignores armour | **Shared Water:** when a warden falls, the others heal 30% | **The Core Lets Go:** a slowed machine that dies pulses 20 to machines within 80 px | **Aftershock:** blasts crack the road, slowing 25% for 3 s | **Rubble:** Rockfall leaves rubble, slowing 40% for 5 s |
| 5 (2★) | **Through-Shot:** shots carry on to the enemy behind for 50% | **The Line Does Not Break:** when the last warden falls, all three return at half HP (once per wave) | **Deep Listener:** every 20 s, Stones stun machines in range 1.5 s | **Cluster:** shells split into 3 blasts at 40% | **Second Call:** Call the Warding holds 2 charges |

The Plated ignore Water-Councils' regen and Shared Water (carrying silence).

---

## 8. Balance for the first three battles

**Reference enemies the numbers assume** (02 owns final stats):

| Anchor | HP | Defence | Tag | Bounty |
|---|---|---|---|---|
| Act I trooper | 40 | 0% | flesh | 4 |
| Heavy trooper | 120 | 50% armour | flesh | 15 |
| Survey drone (flyer) | 50 | 0% | machine | 6 |
| Light walker | 300 | 40% armour, 20% damping | machine | 38 |
| Growth | HP about ×1.35 per act | | | |

| | 1.1 The Screaming Field | 1.2 The Ice Bridge | 1.3 The Round Door |
|---|---|---|---|
| Waves / lanes | 6 / 1 | 8 / 1 (the bridge) | 10 / 2, merging at the door |
| Plots | 8 | 8 | 9 |
| Start gold | 260 | 260 | 300 |
| Lines / tier cap | Blind, Stone / 2 | + Ward / 3 | + Blast / 3 |
| Bounties (enemy HP ≈ ×10) | ~520 | ~950 | ~1,400 |
| Teaches | build, upgrade, resonance vs machines | blocking and the flag on a chokepoint | splash, and splitting defence across lanes |
| Opening | Sounding Post + 2 Hide Blinds (240) | Field Picket at the bridge + 2 Hide Blinds (210) | Powder Crew + Hide Blind + Field Picket (265) |
| Expected final build | 2 Cairn Blinds, Halu's Circle, Sounding Post (720) | Dusk Watch, Terrace Gate, Halu's Circle, Cairn Blind (1,120) | Guild Battery, Dusk Watch, Terrace Gate, 2 Halu's Circles, Hide Blind (1,595) |

**Check (1.1, wave 1).** The opening deals about 21 damage per second to troopers (two Blinds 16, the Post 4.7). A trooper walking about 40 px per second spends about 7 s in range, so wave 1 (about 8 troopers) falls without powers.

**Tuning rules**
1. Each tier roughly doubles damage per second for about +50–60% gold.
2. Salvaged runs 20–30% above Consecrated in raw damage, before its drawback.
3. Ability levels cost 150–250 and are the late-game gold sink.
4. No battle should need a particular branch for 3★.
