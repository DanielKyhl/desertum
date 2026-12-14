# 06 — Towers and Enemies

*Systems and combat design. Agrees with 00-canon.md, follows doc 05's art rules and fits doc 07's heroes. "The Empire" is a placeholder; bosses are named by role because doc 04 names characters. All unit and tower names are working names.*

---

## 1. Damage model

Four damage types. Enemies have two armour stats: **Plate** and **Ablative**.

| Type | Comes from | Reduced by |
|---|---|---|
| **Kinetic** | Rifles, blades, hammers | Plate |
| **Thermal** | Lens beams, steam, fire, Burning | Ablative |
| **Explosive** | Mortars, mines, rockets | Half of Plate |
| **True** | Shaped charges, Builder relics, Bleed (doc 07), a few abilities | Nothing |

**Formula:** `damage taken = base damage × (1 − R)`. R is Plate for kinetic, Ablative for thermal, Plate ÷ 2 for explosive, and 0 for true.

- **Armour tiers** (both stats): None 0%, Light 30%, Medium 50%, Heavy 70%. Bosses can reach 80%.
- **Shred** effects subtract points (for example −20 Plate), never going below 0.

**Why, in the fiction.** The Empire's real wars, light-years away, are fought against energy weapons, so its troops wear **ablative film**: a white ceramic skin that flakes away as it soaks up heat, shrugging off focused sunlight. Bullets are a primitive threat it never planned for. Plate is heavy, so only some units wear it, and it stops only half of a blast's shrapnel.

**Reading it:** mirror-white gloss means Ablative, so shoot it; matt grey slabs mean Plate, so burn or blast it. Icon colours: kinetic brass, thermal orange, explosive red, true white.

## 2. Why build plots are fixed

Ashar's sand shifts and can't take a tower's weight or a mortar's recoil. But the Builders left **footings** everywhere: survey pads, pylon stumps and foundation rings, still as hard as the day they were poured. Before each battle, scouts find the footings around the position and carve a sun mark on each one; sappers clear and sandbag them. In the valley and city, terrace walls and house foundations do the same job.

Doc 05's plot art (a sandstone ring with a carved sun mark) shows exactly this. Doc 05 sets plot counts (7 in L1, rising to 16).

## 3. The four rebel tower lines

**General rules (as in Kingdom Rush):**
- Build from the ring menu. Selling refunds 100% before wave 1, then 60%.
- After tier 3, a tower can become one of two **specialists** (tier 4). Each has 2–3 abilities bought in battle, with 3 ranks costing 150 / 200 / 250 gold unless noted.
- A branch unlocks when you win the level where its ally joins, so it's first usable in the next level.

**Art progression:** tier 1 is crude clan gear (cloth, rope, sandstone, brass); tier 2 is sturdier local craft; tier 3 bolts on scavenged imperial plates daubed with rust-red paint, so it still reads warm. Rebel towers never show blue light. Specialists wear their ally's materials.

### 3.1 Rifle line (ranged; tall and thin)

**Who and what:** clan hunters with long bolt-action rifles.
**Stats:** long range, fast fire, single target, **kinetic**, **air and ground**.

| Tier | Name | Cost | Look: silhouette, colours, detail |
|---|---|---|---|
| 1 | Rifle Nest | 70 | Sandbagged lookout on timber stilts, two veiled riflemen; sand and ochre; a brass water flask swinging from a pole |
| 2 | Wind-Tower Post | +110 | Sandstone wind-tower, rifles poking from slits; terracotta; a spinning brass weather vane |
| 3 | Glass-Eye Bastion | +160 | Taller tower half-clad in bolted imperial plates; one huge looted scope, re-glassed amber |

**Branch A: Veil Snipers** (desert clans, after L4; 250 gold)
Very long range, slow fire, always shoots the strongest enemy in range. **Changes play:** built far back, it kills elites and sets up kills for other towers.
- **Hunter's Mark:** marked targets take +15 / 25 / 35% damage from every source for 5 s.
- **Through-Shot:** bullets pierce 1 / 2 / 3 extra enemies, rewarding long straight roads.
- **Long Watch:** +20 / 35 / 50% range.
- *Look:* thin wind-tower topped by a cloth hide and a prone sniper; ochre and deep red; cracked imperial visors strung up as trophies.

**Branch B: Codebreakers** (the imperial defector, after L7; 275 gold)
The defector turns imperial command codes on their owners. Weak bullets; its job is controlling machines. **Changes play:** enemy drones become your resource, and it protects nearby towers.
- **Hijack:** every 15 / 12 / 9 s, takes over a drone or gunship for 6 s. It fights its own side, then crashes onto the road (explosive damage).
- **Dead Air:** enemies in range can't disable towers, heal or unload troops. *(1 rank, 200 gold)*
- **False Recall:** non-boss enemies in range turn back for 2 / 3 / 4 s (20 s cooldown).
- *Look:* captured imperial sensor mast splashed with red handprints; dish antenna; a hand-painted sun over the imperial crest.

### 3.2 Barracks line (blockers; low and wide, with a gate)

**Who and what:** clan warriors with spear and shield. Three soldiers each block one enemy. They respawn in 10 s, heal when not fighting, and hold a **rally point** you can move within a circle.
**Stats:** melee, medium attack speed, **kinetic**, **ground only**.

| Tier | Name | Cost | Look |
|---|---|---|---|
| 1 | Warband Tent | 70 | Low tent camp behind a thorn fence with a cloth gate; ochre and red; a sun-disc banner |
| 2 | Guard Hall | +110 | Squat stone hall with a carved gate; a bronze gong that rings on respawn |
| 3 | Sun Gate | +160 | Gatehouse with a salvaged imperial blast door painted with a red sun; soldiers in looted plate painted ochre |

**Branch A: Shaft Gang** (miners and rail workers, after L6; 250 gold)
Three huge miners with hammers and rail-iron shields: very high HP, slow, and each blocks 2 enemies. **Changes play:** one tower plugs a whole choke point.
- **Trench:** dug across the road at the rally point; crossing enemies are slowed 25 / 35 / 45%.
- **Tremor:** every 15 s, stuns enemies around the rally point for 1 / 1.5 / 2 s.
- **Rail-Iron Shields:** each miner blocks 3 and gains +20 Plate. *(1 rank, 250 gold)*
- *Look:* corrugated-iron shed, a mine-cart rail running out through its gate; amber headlamps; a dented safety lamp.

**Branch B: Alley Knives** (city underground, after L13; 275 gold)
Four quick, fragile fighters, hidden until they strike; their first hit does triple damage. Huge rally range. **Changes play:** hit-and-run anywhere on the road, softening armour for other towers. Not a wall.
- **Back Ways:** moving the rally point moves them there instantly. *(1 rank, 150 gold)*
- **Cut the Straps:** hits strip 10 / 20 / 30 Plate for 6 s.
- **Vanish:** a fighter about to die slips away and returns at full health 4 s later (once per 20 s each).
- *Look:* low shop front whose shutter is the gate; slim figures in dark-red hoods and copper half-masks; a lantern that dims while they hide.

### 3.3 Lens line (special damage; rounded)

**Who and what:** solar engineers aiming hand-ground lenses and brass mirrors. The beam **heats up the longer it stays on one target**, reaching 3× damage after 3 s, and resets when it switches.
**Stats:** medium range, continuous beam, **thermal** (ignores Plate), **air and ground**.

**Dusk and night (L9–L16 in doc 05):** every Lens tower carries **sun-cells**, brass-and-glass batteries charged by day. In the dark they drive an arc lamp that the same lens focuses. Stats don't change; the towers glow amber, which helps on dark maps.

| Tier | Name | Cost | Look |
|---|---|---|---|
| 1 | Burning Glass | 100 | Big round lens on a drum-shaped stand, cranked by a crewman in a wide sun hat; wood and brass; a squat sun-cell under the drum |
| 2 | Mirror Array | +160 | Round stone base ringed with angled mirrors feeding a central lens; the mirrors flash in turn before each beam |
| 3 | Sun Furnace | +240 | Sandstone dome with a mirror dish, run hotter by looted grey coolant pipes; a rack of glowing amber sun-cells |

**Branch A: Builder Resonator** (desert clans, after L4; 300 gold)
The clans' keepers wake a relic from the Builder station taken in L4, which they only half understand. No beam; it hums, slowing and weakening everything near it. **Changes play:** a support tower you build your best towers around.
- **Shatter Pulse:** every 10 s, true damage in range, and strips all Ablative for 4 / 5 / 6 s.
- **Harmonic Link:** up to 1 / 2 / 3 nearby towers deal +15% damage.
- **Stillness:** enemies in range are slowed 15 / 25 / 35%.
- *Look:* squat, seamless dark-bronze capsule circled by three slowly turning stone rings; clan ribbons; faint amber light inside.

**Branch B: Steam Kiln** (valley folk, after L9; 300 gold)
Valley engineers pipe canal water through the furnace and fire superheated steam. **Changes play:** area denial instead of one target, and combos with artillery.
- **Steam Bank:** leaves a cloud on the road for 4 / 6 / 8 s. It deals thermal damage over time, and enemies inside can't shoot or disable towers.
- **Thermal Shock:** scalded enemies take +15 / 25 / 35% explosive damage, as hot armour cracks.
- **Blowback:** pushes enemies back along the road (18 s cooldown). *(1 rank, 200 gold)*
- *Look:* round terracotta boiler fed by a canal pipe, wrapped in steam; a brass whistle that shrieks when it fires.

### 3.4 Mortar line (artillery; squat, with a big barrel)

**Who and what:** clan gunners lobbing mining charges traded from the badlands.
**Stats:** long range, slow, area splash, **explosive**, **ground only**.

| Tier | Name | Cost | Look |
|---|---|---|---|
| 1 | Clay Mortar | 120 | Fat iron-banded tube on a clay platform; terracotta and iron; fuses smoking in a pot |
| 2 | Brass Mortar Pit | +200 | Bigger brass mortar in a sandbagged pit; a gunner ramming in the shell |
| 3 | Thunderpot Battery | +300 | Heavy mortar on a turntable with looted imperial recoil cylinders; a rangefinder on a tripod |

**Branch A: Blasting Crew** (miners and rail workers, after L6; 300 gold)
Stops shelling and buries charges in the road instead. **Changes play:** you decide where enemies blow up, and can time it yourself.
- **Charge Field:** keeps 3 / 4 / 5 hidden charges on the road in range, re-laid every 6 s. Each explodes when stepped on.
- **Shaped Charges:** the enemy who triggers a charge takes true damage.
- **Plunger:** tap the tower to fire every charge at once for +50% damage (25 s cooldown). *(1 rank, 200 gold)*
- *Look:* short, fat launcher tube on a rail cart; leather hard hats; a hand-cranked plunger and red-striped fuse reels.

**Branch B: Rocket Rack** (freed prisoners, after L7; 300 gold)
Ex-prisoners rebuild stolen imperial munitions into rocket racks: **the only artillery that hits flyers.** **Changes play:** splash spread over many targets, and an answer to air.
- **Salvo:** every 8 s, fires 4 / 6 / 8 rockets at different targets.
- **Air Burst:** rockets explode beside flyers and splash nearby flyers.
- **Fire Payload:** impacts leave burning ground for 3 / 4 / 5 s.
- *Look:* squat scrap-rail frame holding a grid of tubes painted with rust-orange prison tally marks; broken shackles welded on.

## 4. Active powers

Both unlock in L1 when doc 05's signal fire is lit (waves 4 and 7). Calling a wave early advances both cooldowns by the seconds skipped.

| | **Call to Arms** (reinforcements) | **Buried Charges** (area strike) |
|---|---|---|
| In-world | A signal fire calls fighters from camp. Who comes changes as allies join: clan riders (Act I), miners (II), valley militia (III), townsfolk (IV). | Before each battle, sappers bury mining charges along the roads. You choose which to fire. |
| Use | Tap the road: 2 fighters appear and block | Tap the road: 3 blasts in a cluster |
| Base | 2 fighters, 50 HP, 2–4 damage, last 15 s; 12 s cooldown | 3 × 30–45 true damage; 80 s cooldown |
| Upgrades | Muster Yard (section 8) | Sapper Hut (section 8) |

## 5. Enemy roster

**Speed** (pixels per second at 1080p): Slow 30, Medium 45, Fast 70, Very fast 90. **Lives** = lives lost if it gets through.
**Imperial look:** at least 40% dark steel, white plates, blue-white lights, straight edges. **Collaborators** (the traitor's loyalists) wear local brass half-covered by imperial kit: a uniform caught mid-betrayal.

| # | Name | Role | Look | Plate / Ablative | Speed | Lives | Intro |
|---|---|---|---|---|---|---|---|
| 1 | Levy Trooper | Basic | Hunched greatcoat, flat helmet, thin blue eye-slit; serial number on the back | — / — | Medium | 1 | L1 |
| 2 | Pacer | Fast | Lanky runner leaning forward in leg braces; blue knee pistons | — / — | Very fast | 1 | L1 |
| 3 | Bulwark | Armoured | Squat trooper behind a full-height slab shield that shows dents | Medium / — | Slow | 1 | L2 |
| 4 | Mirrorcoat | Heat-shielded | Tall, hooded; mirror-white scale coat over dark steel; a sweeping glint | — / Heavy | Medium | 1 | L2 |
| 5 | Spotter Drone | Flyer | Dark disc on four rotors, white rim; one swivelling blue lens | — / — | Fast | 1 | L3 |
| 6 | Field Medic | Healer (infantry) | Tall pack of white canisters; misting wand; blue ring emblem | — / Light | Medium | 1 | L3 |
| 7 | Longarm | Ranged; shoots soldiers and heroes | Thin trooper with a rifle taller than himself; barrel glows before firing | Light / Light | Medium | 1 | L6 |
| 8 | Ram | Brute; hits every soldier in front | Gorilla-shaped exo-frame with piston forearms; blue chevrons on the fists | Heavy / — | Slow | 2 | L6 |
| 9 | Blinder | Disabler: a flare-and-smoke shell blinds a tower's crew for 6 s (12 s cooldown) | Short trooper with a drum launcher; trailing white smoke | Light / — | Medium | 1 | L7 |
| 10 | Crawler | Ground spawner: unloads 4 Levies at half HP and on death | Slab-sided tracked carrier; rear ramp edged with blue lights | Medium / Medium | Slow | 2 | L8 |
| 11 | Treader | Walker: too big to block, steps over soldiers | Low, wide hull on six short insect legs; blue searchlight | Heavy / Medium | Slow | 3 | L9 |
| 12 | Welder Drone | Repair: fixes machines and drones | Small drone with two welding arms; constant spark shower | — / — | Medium | 1 | L9 |
| 13 | Glazier | Support: sprays allies with film (+30 Ablative for 8 s) | Twin tanks on the back, wide nozzle; shimmering mist | Light / Medium | Medium | 1 | L10 |
| 14 | Drop Barge | Flying spawner: lowers 3 Levies every 8 s | Long flat slab hull, one line of lights; troop pods hanging like seed pods | Medium / — | Slow | 3 | L11 |
| 15 | Glaive Gunship | Heavy flyer; shoots soldiers | Narrow slab hull, hanging gun pod; two turning blue engine rings | Light / Medium | Medium | 2 | L11 |
| 16 | Leech Drone | Disabler: clamps onto a tower and shuts it down until shot off | Spider-like drone with a pulsing blue core | — / Light | Fast | 1 | L12 |
| 17 | Bluesash Watch | Collaborator basic | Old city-watch brass scale coat, imperial helmet, blue sash; spear | Light / — | Medium | 1 | L13 |
| 18 | Ivory Guard | Elite: shield blocks its first 8 hits; immune to slows | White enamel over dark steel, tower shield, halberd; helm with one vertical blue slit | Heavy / Medium | Medium | 2 | L14 |
| 19 | Bluesash Rifles | Collaborator ranged; shoots soldiers | Same coat; long local rifle with an imperial scope; kneels to fire | Light / Light | Medium | 1 | L15 |
| 20 | Gilded Guard | Collaborator elite: on death, nearby collaborators speed up 30% for 5 s | The traitor's household: gilt brass over imperial plate, crested helm, curved greatsword | Heavy / Light | Medium | 2 | L16 |

Acts: L1–4 is Act I, L5–8 Act II, L9–12 Act III, L13–17 Act IV.

**Disabler rule:** towers are never destroyed. A disabled tower is obvious (a smoke cloud, or a drone clamped on). The hero, Codebreakers and Steam Kiln all counter disablers.

## 6. Bosses

Every boss costs 20 lives (an instant loss) and ignores Hijack, False Recall and slows over 30%. HP is for Normal difficulty.

### L4: the Act I column commander, in the Assessor (3,000 HP; Plate Medium, Ablative Light)
- **Visual:** a moving watchtower on wide tracks with a lantern-like cab; a blue fan of scanning light; a tax-tally drum spinning on its side.
- **Phases:** (1) rolls forward, planting a beacon every 12 s that calls 4 Levies. (2) At 60% it stops and sweeps a beam across the soldiers in front. (3) At 25% it vents coolant and its Ablative rises to 70%.
- **Counterplay:** shoot the beacons (low HP); pull the rally point back when it stops; finish it with rifles and mortars.

### L8: the Act II depot commander, aboard the Depot Hauler (engine 4,000 HP; each car 1,200)
- **Visual:** a long armoured ore train with blue floodlights and a huge plough on the front.
- **Mechanics:** runs along the rail spur and can't be blocked. Three cars are separate targets: a **gun car** (disables a tower for 8 s), a **troop car** (unloads Bulwarks) and a **crane car** (repairs the others). The engine takes 80% less damage until all three are destroyed.
- **Counterplay:** pick the order (troop car if your road is weak, crane car if not). Mortar splash hits several cars; Blasting Crew charges work on the rails.

### L12: the Act III imperial general, in the Wader (8,000 HP; Plate Heavy, Ablative Medium)
- **Visual:** a command walker on six spindly stilt legs, wading the reservoir like a water insect; a sensor mast that blinks blue before it calls fire.
- **Phases:** (1) the mast tags a tower; 5 s later an orbital beam disables towers in that area for 10 s. (2) At 50% it launches 2 Welder Drones that repair it. (3) At 20% it sheds armour (both drop to Light) and sprints.
- **Counterplay:** Codebreakers' Dead Air stops the tagging; kill the welders fast; hold a blocking line near the exit. Doc 04's floodgate choice changes the map, not the boss.

### L16: the traitor, in the Throne Engine (10,000 HP, then 1,500 on foot)
- **Visual:** a tracked imperial engine dressed as a royal carriage: gold leaf, a canopied throne, the murdered house's banners, cold steel showing through the gilt.
- **Phases:** (1) the traitor watches from a balcony while Gilded Guard waves attack; destroy his 3 banner pylons to bring him down. (2) He rides the road; every 20 s the engine slams its ram, stunning nearby soldiers, and calls Gilded Guards. (3) At 25% he abandons it and runs for the exit, very fast but fragile.
- **Counterplay:** artillery on the pylons; spread soldiers against the slams; keep a barracks by the exit for the chase.

### L17: the Empire's commander on Ashar, in the Sovereign Frame (15,000 HP)
- **Visual:** a humanoid war suit three times a Ram's height, blue light in every seam, a mantle of hanging cables; the Spire behind it.
- **Phases:** (1) climber cars descend to doc 05's climber dock every 25 s with Ivory Guard squads. A car can be shot on the way down, killing its squad. (2) The Frame walks the road; every 15 s an orbital beam burns a long, telegraphed strip, disabling every tower on it for 8 s. (3) At 30%, adaptive armour flips between Heavy Plate (matt grey) and Heavy Ablative (mirror white) every 10 s.
- **Counterplay:** rifles and rockets on the climber cars; spread towers so one strip can't cripple you; mixed damage, with the Resonator and Alley Knives stripping both armours.

## 7. Introduction schedule

The last column is the one idea each level teaches; the rest of the row supports it. Hero entries follow doc 07: hero 1 from L1, and a guest hero performs their deed on each odd level from L5 to L13.

| L | New enemies | Tower unlocks | Powers / heroes | The one new idea |
|---|---|---|---|---|
| 1 | Levy, Pacer | All four lines, T1 | Both powers; hero 1 | Build, block, move the rally point, call waves early |
| 2 | Bulwark, Mirrorcoat | All T2 | — | Armour: Plate vs Ablative |
| 3 | Spotter Drone, Field Medic | All T3 | — | Priority targets: flyers skip soldiers, medics undo damage |
| 4 | — | — | — | **Boss:** the Assessor (plus the Builder emitter map tower) |
| 5 | **Breather:** none | Veil Snipers, Builder Resonator | Guest hero | Specialists and buying abilities |
| 6 | Longarm, Ram | — | Hero 2 | Your soldiers are now the target |
| 7 | Blinder | Shaft Gang, Blasting Crew | Guest hero | Towers can be disabled |
| 8 | Crawler | Codebreakers, Rocket Rack | Hero 3 | **Boss:** the Depot Hauler; things that unload troops |
| 9 | Treader, Welder Drone | — | Guest hero | Unblockable machines that get repaired |
| 10 | Glazier | Steam Kiln | Hero 4 | Enemies that change their own armour |
| 11 | Drop Barge, Glaive Gunship | — | Guest hero | Air assault (the hardest regular level) |
| 12 | Leech Drone | — | Hero 5 | **Boss:** the Wader; disablers you must shoot off |
| 13 | **Breather:** Bluesash Watch | — | Guest hero | Collaborators: a basic unit in new clothes, no new mechanic |
| 14 | Ivory Guard | Alley Knives | Hero 6 | Elites with hit-blocking shields |
| 15 | Bluesash Rifles | — | — | Ranged pressure on every lane |
| 16 | Gilded Guard | — | — | **Boss:** the Throne Engine and the chase |
| 17 | — | — | — | **Final boss:** no new enemies; tests everything |

## 8. Persistent upgrades: the Workshops

**In-world:** every star is a victory people talk about, bringing recruits, tools and craftsmen to the rebellion's workshops. The war table's Upgrades ledger (doc 05) lists six of them.

- **Funding:** stars only, from first-time results (51 max: 17 levels × 3). No repeatable currency, no grinding.
- **Cost:** 6 workshops × 5 upgrades, bought in order for 1, 1, 2, 2, 2 stars: 48 in total. Three-starring everything buys it all; a typical player (around 40 stars) has to choose.
- **Reset:** free, any time, full refund.
- **Rule:** at least two upgrades per workshop change how something plays, not just its numbers.

| Workshop | 1 (1★) | 2 (1★) | 3 (2★) | 4 (2★) | 5 (2★) |
|---|---|---|---|---|---|
| **Gunsmiths** (Rifle) | +10% fire rate | +10% range | Cored rounds: ignore 15 Plate | Spotters: +50% damage to flyers | Rifles sell for 80%, not 60% |
| **Armoury** (Barracks) | +15% soldier HP | Respawn 10 s → 7 s | Hobble: blocked enemies slowed 20% | +30% rally range | Shield Wall: soldiers ignore their first hit after respawning |
| **Lens Grinders** (Lens) | Heat-up 3 s → 2 s | +10% range | Glare: beam splashes 30% to enemies beside the target | Keep Heat: switching targets keeps half the heat | −10% Lens cost |
| **Powder Works** (Mortar) | +15% splash radius | Fast fuses: shells land 30% sooner | Concussion: hits slow 25% for 1 s | Scatter: 1 in 4 shells splits into 3 bomblets | −10% Mortar cost |
| **Sapper Hut** (Buried Charges) | −10 s cooldown | +1 blast | Blasts stun 1 s | Burning ground after the blast | Second detonation 3 s later |
| **Muster Yard** (Call to Arms) | +30% HP | 3 fighters | Carbines: fighters shoot, including at flyers | +5 s duration | Cooldown 12 s → 9 s |

## 9. Vertical slice balance sheet (L1–L3)

20 lives per level. Call early: +1 gold per second skipped. Ranges in pixels at 1080p. The currency stays "gold" (doc 05's brass-coin icon fits).

**Towers (T1 / T2 / T3)**

| Line | Cost | Damage per hit | Interval | Range | Notes |
|---|---|---|---|---|---|
| Rifle | 70 / +110 / +160 | 4–6 / 7–11 / 11–16 kinetic | 0.8 / 0.7 / 0.6 s | 200 / 220 / 240 | Air and ground |
| Barracks | 70 / +110 / +160 | 1–3 / 3–5 / 6–9 kinetic | 1.0 s | Rally 180 | 3 soldiers; HP 50 / 90 / 140; Plate 0 / 15 / 30 |
| Lens | 100 / +160 / +240 | 5 / 9 / 14 per second, heating to ×3 | Beam | 170 / 185 / 200 | Air and ground |
| Mortar | 120 / +200 / +300 | 10–18 / 20–34 / 32–55 explosive | 3.0 s | 220 / 240 / 260 | Splash radius 60; ground only |

**Enemies**

| Enemy | HP | Plate | Ablative | Speed | Gold | Lives |
|---|---|---|---|---|---|---|
| Levy Trooper | 35 | 0 | 0 | 45 | 4 | 1 |
| Pacer | 25 | 0 | 0 | 90 | 5 | 1 |
| Bulwark | 130 | 50 | 0 | 30 | 12 | 1 |
| Mirrorcoat | 80 | 0 | 70 | 45 | 10 | 1 |
| Spotter Drone | 40 | 0 | 0 | 70 | 7 | 1 |
| Field Medic | 70 | 0 | 30 | 45 | 10 | 1 (heals allies within 90 px by 15 HP every 4 s) |

**Levels**

| Level | Start gold | Waves | Contents |
|---|---|---|---|
| L1 | 260 | 8 | Levies and Pacers; final wave 16 Levies + 6 Pacers |
| L2 | 320 | 9 | Adds Bulwarks (wave 2) and Mirrorcoats (wave 4); the causeway collapses after wave 6 (doc 05) |
| L3 | 400 | 10 | Adds Drones (wave 3) and Medics (wave 5); the last wave mixes all six |

**Slice boss:** doc 05's slice plan includes one boss. Build the Assessor and end L3's last wave with it at 1,500 HP until L4 exists.

**Map features from doc 05**

| Feature | Numbers |
|---|---|
| L3 boulders | 150 true damage in a 70 px circle; one use each |
| L4 Builder emitter | Repair for 150 gold; then every 6 s, 120 true damage to one air or ground target within 320 px |
| L6 ore cart, L8 munitions stacks | 100 / 300 explosive to everything hit |
| L7 floodlights, L9 sluice | 40% / 50% slow |
| L14 wall gun | Seize for 200 gold; then every 8 s, 90 explosive in a 90 px circle |

**Sanity checks**
- **Rifle Nest vs Bulwark:** 2.5 damage per hit, about 40 s per kill. A Clay Mortar does 10.5 plus splash; a Burning Glass ignores the plate.
- **Burning Glass vs Mirrorcoat:** 1.5–4.5 damage per second, against a Rifle Nest's 6.25. The rifle wins: the mirror image of the Bulwark lesson.
- **L1 economy:** 260 gold buys two or three T1 towers. Kills and early calls add about 350 more: enough to fill the 7 plots, with one or two at T2.
