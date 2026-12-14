# 02 — Enemies and Bosses

*Owns the enemy roster, stats, introduction schedule, wave rules, act hazards and bosses. Damage formula and economy belong to `01-towers-and-combat.md`; balance together. Written 14 Dec 2026.*

---

## 1. Design rules

### 1.1 Readability
- **The Ordinate is cold:** slate grey `#5E6670`, steel blue, white and cyan core-light `#5FD3E0`. The only warm colour on any Ordinate unit is Askett's **conscript-red** band.
- **Square against round:** Ordinate units are tall, square-shouldered and straight-edged; natives are rounded.
- **Collar tags:** every Ordinate soldier wears a numbered steel tag at the throat, drawn as a bright white rectangle.
- **One detail per unit,** never shared.
- **Chartered units** keep warm native colours but wear a **grey sash** and a white grid armband. Warm plus grey means "one of ours, working for them".

### 1.2 Classes
| Class | Visual tell | Weak to | Resists |
|---|---|---|---|
| **Troop** | Greatcoats, visor slits, collar tags | Kinetic (light) or Explosive (armoured) | Resonance: flesh takes half before damping |
| **Machine** | A **visible cyan selm core** that pulses as it moves | **Resonance** | Kinetic (most are armoured) |
| **Support** | A tool held high (rod, mast) | Focus fire: low HP, high value | Nothing; makes others stronger |

- **Cyan means resonance works.** The only exception is a **Released** machine (see Licensed Listener), whose core turns grey-lilac.
- **Flyers** ignore wardens (Ward Line blockers) and cannot be hit by Explosive.

### 1.3 Seats by size
| Size | Seats | Units |
|---|---|---|
| Small | 1 | conscript, trooper, drone, skiff rider, listener, engineer, militia, shock squad man, damper team |
| Medium | 2 | column hauler, Residency guard |
| Large | 3 | walker, drone carrier |
| Huge | 5 | breaker rig |
| Boss | 10+ | see each boss |

### 1.4 Conventions
HP is at Normal (Casual ×0.8, Veteran ×1.2). Armour cuts Kinetic (Explosive ignores half of it); damping cuts Resonance. Speed in px/s at 1080p: Very slow 20, Slow 28, Medium 40, Fast 55, Very fast 75. Gold assumes tier-1 towers cost about 70–125.

---

## 2. The roster (14 units)

| # | Unit | Class | HP | Armour | Damping | Speed | Seats | Gold | First |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Conscript | Troop | 40 | 0% | 0% | Medium | 1 | 4 | 1.1 |
| 2 | Corps Trooper | Troop | 130 | 50% | 0% | Slow | 1 | 12 | 1.1 (late) |
| 3 | Survey Drone | Machine, flyer | 50 | 0% | 0% | Fast | 1 | 6 | 1.2 |
| 4 | Skiff Rider | Machine | 90 | 20% | 10% | Very fast | 1 | 10 | 2.1 |
| 5 | Licensed Listener | Support (Chartered) | 160 | 0% | 0% | Slow | 1 | 25 | 2.2 |
| 6 | Assay Engineer | Support | 90 | 10% | 0% | Medium | 1 | 12 | 2.3 |
| 7 | Column Hauler | Machine | 700 | 60% | 0% | Slow | 2 | 30 | 2.4 (in boss) |
| 8 | Chartered Militia | Troop (Chartered) | 70 | 10% | 0% | Fast | 1 | 6 | 3.1 |
| 9 | Breaker Rig | Machine | 1500 | 40% | 20% | Very slow | 5 | 90 | 3.3 |
| 10 | Shock Squad (3 men) | Troop | 80 each | 30% | 0% | Medium | 1 each | 8 each | 3.4 |
| 11 | Walker | Machine | 950 | 70% | 20% | Slow | 3 | 55 | 4.1 |
| 12 | Drone Carrier | Machine | 1100 | 50% | 10% | Very slow | 3 | 65 | 4.4 |
| 13 | Residency Guard | Troop (elite) | 600 | 60% | 40% | Slow | 2 | 40 | 5.1 |
| 14 | Damper Team | Troop (disrupter) | 110 | 20% | 0% | Fast | 1 | 18 | 5.2 |

**1. Conscript.** Many come from other conquered worlds.
- **Look:** narrow grey greatcoat, square collar, one pale-blue visor slit, long rifle. **Detail:** a homeworld scarf, washed grey, under an oversized collar tag.
- **Behaviour:** none. The baseline.

**2. Corps Trooper.** The Settlement Corps' regulars.
- **Look:** the conscript made blocky with steel-blue plate and a square pauldron. **Detail:** "4-SC" stencilled in white across the chest.
- **Behaviour:** the armour lesson; Blast Crews answer it.

**3. Survey Drone.** The Rime's watchers.
- **Look:** a flat white hexagonal disc, three sensor fins, cyan core. **Detail:** a turning lens that sweeps a pale cone on the ground.
- **Behaviour:** flies its own straight air lane. Blinks ground it.

**4. Skiff Rider.** The Thaw's river patrol.
- **Look:** a standing rider on a narrow hover-skiff trailing spray, cyan core in the tail. **Detail:** a long white pennant with one blue square.
- **Behaviour:** very fast; crosses water lanes closed to other ground units. When the skiff dies, the rider **dismounts** as a conscript at half HP.

**5. Licensed Listener.** An Echo-school priest paid to bless the cuts; the faithful hate them most.
- **Look:** tall and stooped in Imarai cream and copper with the grey sash and a bronze tuning rod. **Detail:** a white grid pin where the amber district pin used to be.
- **Behaviour: the releasing rite.** Every 12 s it kneels for 2 s and strikes the rod. Every machine within 2.5 tiles becomes **Released**: its core turns grey-lilac, a thin grey thread links it to the listener, and it is **immune to Resonance until the listener dies.** No time limit, no cap.
- **Counter:** killing the listener snaps every thread at once. A blocked listener cannot kneel, so it Releases nothing new. Listeners never fight.

**6. Assay Engineer.**
- **Look:** a short white work coat over grey, a backpack welding rig with a mast. **Detail:** a hand-lamp that flashes cyan while repairing.
- **Behaviour:** walks behind machines. Every 8 s it repairs one machine within 2 tiles (25 HP/s for 4 s) and clears slows. It cannot repair a machine currently taking Resonance, which rewards keeping Stones on target.

**7. Column Hauler.** The Corps' armoured truck.
- **Look:** a long, low six-wheeled box, slatted armour, core glowing through the grille. **Detail:** a grid emblem on a rear door that swings open when it dies.
- **Behaviour:** releases 4 conscripts (Acts II–III) or 3 troopers (IV–V) when destroyed.

**8. Chartered Militia.** Guild masters' crews, charter-house guards, villagers paid in ration chits.
- **Look:** Kalvai ochre aprons or Imarai copper coats, grey sash, Ordinate rifles. **Detail:** the grid armband on the left arm, where a mourning band would go.
- **Behaviour: local paths.** Only militia use the side trails (dashed footpaths), arriving where towers may not reach. **They break:** once half a group is dead, survivors under 50% HP leave the map, cutting no seats and paying half gold. They are not fanatics.

**9. Breaker Rig.** The machine that makes the seats scream.
- **Look:** a tall tracked tower with stacked dishes, core visible through ribbed vents. **Detail:** cut seats hanging in cargo nets on its flanks, glinting lilac.
- **Behaviour: cutting stops.** A rig that reaches a roadside cairn stops 4 s and **cuts 1 seat on the spot.** At the exit it cuts 5. While cutting it stuns wardens within 1.5 tiles for 1 s.

**10. Shock Squad.** Three men sent to break the line.
- **Look:** short, wide troopers with round-topped riot shields, the only rounded Ordinate shape. **Detail:** baton tips arcing white-blue.
- **Behaviour:** they **seek wardens** and ignore towers. Batons deal triple damage to wardens and heroes and stun for 0.5 s per hit. Bombard them before they reach the line.

**11. Walker.** Heavy armour.
- **Look:** a box on reverse-jointed legs, three troopers tall, core in an open chest cage. **Detail:** a stencilled kill-tally of white squares on one leg.
- **Behaviour:** stomps every adjacent warden each 4 s. Only two or more wardens can block it; a lone warden is pushed aside. Resonance and Velle's armour-break answer it. (A scripted walker appears once in 1.1.)

**12. Drone Carrier.** A mobile hangar.
- **Look:** a broad tracked platform with six square drone cradles. **Detail:** an antenna whose white light blinks faster before each launch.
- **Behaviour:** launches 2 survey drones every 10 s (max 6 alive). Slowed by Resonance, it launches half as often; in a Blink, not at all.

**13. Residency Guard.** The governor's guard, Act V's elite.
- **Look:** ankle-length white greatcoats, tower shields with the grid emblem, wide-visored helms. **Detail:** the shield grid is inlaid with cyan lines that light while the shield is up.
- **Behaviour: shield wall.** Absorbs the first 4 ranged hits of any type; restores after 8 s unhit. Melee and Explosive go around it.

**14. Damper Team.** Silencing technicians from the Works, using the tech that erases seats.
- **Look:** grey ribbed baffle-cloaks, a backpack coil. **Detail:** a quiver of white spikes with cyan tips.
- **Behaviour: damper spike.** Throws a spike into a tower within 1.5 tiles of its path (12 s cooldown): the tower is **jammed for 6 s**, with no attacks or abilities. Spikes never damage or destroy. Blocked teams cannot throw.

---

## 3. Bosses

All bosses ignore instant kills, stuns over 1 s and Released status, and each has a title card and a Book of the Kept entry.

### 3.1 Act I: the Screamer (1.3, The Round Door)
- **Who:** Heavy Breaker HB-01, sent to cut the keeping-field under the Listening Wall. The Nuuvai name it. Haavo holds the gate against its escort.
- **Look:** a breaker rig grown to a tracked cathedral of dishes, its core the size of a door. **Detail:** a white cut line painted down the Listening Wall ahead of it.
- **Stats:** 4000 HP, 50% armour, 20% damping, Very slow. Cuts **all remaining seats** at the Round Door.

| Phase | Trigger | Behaviour | Counterplay |
|---|---|---|---|
| Advance | Start | Screams every 12 s: Listening Stones within 3 tiles jammed 4 s, wardens within 1.5 tiles stunned 1 s | Stones far back; Blasts and Blinds take the first half |
| Vent | 60% | Drops 4 troopers every 20 s; armour falls to 30% | Wardens on troopers, every tower on the rig |
| Anchor | 30% | Stops at the white line, core fully exposed (0% damping). Every 10 s for 30 s it cuts **2 seats** | All Resonance; the hero's ultimate |

**Story:** when it dies, the Wall's hum returns, and the beacons start answering.

### 3.2 Act II: the Relief Column (2.4, The Fog Causeway)
- **Who:** the relief detachment of the 4th Settlement Column, bound for the walled fort. Askett is only a radio voice.
- **Look:** three linked vehicles, headlights cutting cyan cones through fog. **Detail:** the lead tractor's plough blade, scraped bright.

| Vehicle | HP / Armour / Damping | Behaviour |
|---|---|---|
| Lead Tractor | 2500 / 60% / 10% | Pushes wardens aside; sets the pace |
| Gun Carriage | 1800 / 50% / 10% | Every 10 s shells the strongest tower in range: jammed 5 s |
| Troop Hauler | 1500 / 60% / 0% | Drops 4 conscripts every 25 s; releases 6 when destroyed |

- **Seats:** 12 if the tractor reaches the exit. Kill order is the player's choice: guns to save towers, or hauler to stop infantry.
- **The captured gun:** a dug-in imperial gun is a map tower the player can crew for gold. If Edvin is the hero, he crews it free (his story beat).
- **Withdrawal:** when two vehicles die or the column drops below 35% total HP, Askett orders a retreat. Smoke rises and the survivors reverse off the map; the battle runs to its last wave.

### 3.3 Askett I (3.2, The Cliff Town)
- **Who:** Field Commander Dren Askett, who killed Tharo, leading from the front.
- **Look:** broad and square in heavy dark-grey armour, conscript-red armband, visor open. **Detail:** a family photo-tag welded inside the visor, shown on his title card. *"Column. Forward in order."*
- **Stats:** 5000 HP, 60% armour, 30% damping, Slow. Cuts **10 seats.**

| Phase | Trigger | Behaviour | Counterplay |
|---|---|---|---|
| Column order | Start | Walks with 6 troopers: within 2 tiles they gain +20% armour and cannot be slowed. Rifles wardens from 3 tiles | Blast the escort first |
| Mark and shell | 65% | Every 14 s marks your best tower; 3 s later a mortar jams it 8 s and hits wardens in the circle | Pull wardens out of red circles |
| Retreat in good order | 35% | Smoke, a 4-trooper rear guard, and he walks back off the map | Kill the rear guard. The card warns he cannot be killed here |

### 3.4 Askett II (4.3, The Pass Gate)
- **Look:** the same armour plus a commander's cloak and a square rank plate. *"Hold the road. Then we all go home."*
- **Stats:** 8000 HP, 60% armour, 30% damping, Slow. Cuts **12 seats.**

| Phase | Trigger | Behaviour | Counterplay |
|---|---|---|---|
| The square | Start | 8 troopers surround him; while 4 stand, ranged towers cannot target him | Blast Crews break the square |
| Peak guns | 70% | A tower is jammed 8 s every 15 s | **Letters answered:** Mennar's codes stop the guns after one salvo. **Burned:** they fire until he is below 40%, with a 3 s warning ring |
| The gate | 50% | Charges the gate and seeks the strongest blocker; if Haavo is the hero, they duel | Keep seats above Haavo's fall threshold (03) |
| Stripped | 25% | Vardt strips him of office by radio: aura ends, rank plate torn off, +30% speed and damage | Burst; ultimates |

**Story:** at 0 HP he kneels and his men drag him away. He survives for Act V.

### 3.5 Act V: the Deep Borer and Auvel (5.3, The Sounding Halls)
- **Who:** the Assay's survey borer, climbing from shafts beside the Remembered's galleries, while **Auvel** performs the releasing rite over it.
- **Look:** a long segmented borer, a ring-cutter crown dusted lilac, a cyan core per segment. **Detail:** survey numbers stencilled down its length like a ruler.
- **Stats:** 9000 HP, 50% armour, 40% damping. Cuts **10 seats** if it reaches Neeva's gallery.

| Phase | Trigger | Behaviour | Counterplay |
|---|---|---|---|
| The rite | Start | The borer is Released. Auvel stands at the shaft head and cannot be harmed | Hold him with wardens or the hero for 6 s: he is **taken** to the Hush, the rite breaks and damping drops to 0% |
| Tunnelling | Ongoing | Travels underground between 3 shaft heads, surfacing 12 s at each and jamming Stones within 2 tiles for 4 s | Cover every shaft head |
| Last gallery | 30% | Drills straight for Neeva's gallery: 25 s timer | Everything |

**Story:** taking Auvel alive matches the spine and keeps him for Ending A. If 04 makes 5.3 a cutscene, the borer moves to 5.2 without Auvel.

### 3.6 Askett III (5.4, The Palace Gate) — Imrahel fixed
- **Look:** dented armour, red band, a pale square where the rank plate was. *"I've no quarrel with your dead, boy."*
- **Stats:** 12000 HP, 60% armour, 40% damping, Slow. Cuts **all remaining seats.**

| Phase | Trigger | Behaviour | Counterplay |
|---|---|---|---|
| The column | Waves 1–12 | His voice orders every type the player has met | Everything learned |
| The commander | Wave 13 | Takes the field; within 3 tiles of Imrahel he targets only Imrahel | Use Imrahel as bait |
| Last order | 50% | 4 Residency guards march from the gate; gate guns jam 2 towers 8 s | Wardens on guards |
| Where Tharo fell | 20% | Digs in on the marked flagstone: stationary, 50% damage reduction, cuts **1 seat every 5 s** | Every ultimate and power |

- **Dead on the Ice:** if the dead were returned under truce, his column lays down arms a wave early: wave 12 is skipped.
- At 0 HP he drops to one knee, visor open, and the revenge cutscene plays.

---

## 4. Introduction schedule

One new concept per battle. Bosses bring nothing else new, except the haulers inside the 2.4 boss.

| Battle | New | Notes |
|---|---|---|
| 1.1 Screaming Field | **Conscripts**, troopers in the last 2 waves | Tutorial: Kinetic vs armour. Lirra's ultimate freezes a scripted walker. Drain gusts on |
| 1.2 Ice Bridge | **Survey drones** | Drones cross the crevasse; ground units must use the bridge |
| 1.3 Round Door | **BOSS: the Screamer** | Act I finale |
| 2.1 Mill Ford | **Skiff riders** | Fog banks; sluice gates |
| 2.2 Grave Island | **Licensed listeners** | Auvel performs the first rite in the intro |
| 2.3 Pump Dam | **Assay engineers** | **Breather:** short waves, few machines |
| 2.4 Fog Causeway | **BOSS: the Relief Column** | Haulers join the roster |
| 3.1 Junction | **Chartered militia** | Side trails; blasting schedule on |
| 3.2 Cliff Town | **BOSS: Askett I** | He retreats |
| 3.3 Lip of the Cut | **Breaker rigs** | Roadside cairns |
| 3.4 Old Galleries | **Shock squads** | They hunt the wardens holding the tunnel; Orro may fall |
| 4.1 Gorge Bridge | **Walkers** | Velle joins; her armour-break answers them |
| 4.2 Listening House | **Breather:** no new enemy | Blinks on. Consecrated seat jams drone targeting; salvaged seat boosts nearby towers |
| 4.3 Pass Gate | **BOSS: Askett II** | Hardest battle before the finale |
| 4.4 Firebase | **Drone carriers** | The airfield's last stand |
| 5.1 Cordon | **Residency guards** | The Works' drone on |
| 5.2 Silencing Works | **Damper teams** | Shutting down or seizing the Works lifts the drone |
| 5.3 Sounding Halls | **BOSS: Deep Borer and Auvel** | Taking a unit alive |
| 5.4 Palace Gate | **FINAL: Askett III** | Nothing new; tests everything |

---

## 5. Wave design

| Act | Waves | Max types per wave | Max machines per wave | Units per wave |
|---|---|---|---|---|
| I | 6–8 | 2 | 1 (scripted) | 6–14 |
| II | 8–10 | 3 | 2 | 10–18 |
| III | 10–12 | 3 | 3 | 12–22 |
| IV | 12–14 | 4 | 4 | 14–26 |
| V | 12–15 (5.4: 15) | 5 | 5 | 16–30 |

**Threat mix rules**
- **One question per wave** (armour, air, speed or support), plus at most one secondary threat.
- **Air never dominates:** flyers are at most 25% of a wave's HP, and never a whole wave after Act II.
- **Support needs bodies:** at most 1 support per 6 other units, 2 listeners or 3 engineers per wave, always walking behind something they help.
- **One rig per wave,** and the wave after a rig is light.
- **Seat budget:** before Act IV no wave carries more than 12 seats, so one leak never ends a battle alone.
- **The last wave** is the biggest and uses only enemies seen earlier in that battle.

**Incoming-wave icons.** Each entrance shows a grey square with the white grid emblem and a countdown ring; tap to preview, tap again to call early (01 owns the bonus).

| Mark on the square | Meaning |
|---|---|
| Plain grid | Troops only |
| Cyan dot | Machines |
| Two wing strokes | Flyers |
| Lilac rod | Licensed listener: expect Released machines |
| Ochre corner | Militia: watch the side trails |
| Grey spike | Damper team |
| Red band | Askett |
| Unique silhouette | Other boss |

In fog, the countdown ring stays hidden until 10 s remain.

---

## 6. Act hazards and variants

Each act has one hazard affecting both sides and one enemy variant. Hazards debut mildly in the act's first battle.

| Act | Hazard | How it works | Variant |
|---|---|---|---|
| **I The Rime** | **Drain gusts** | Every 40–60 s the cold Drain blows against the advance: ground enemies slowed 20%, flyers 40%, for 6 s. The land helps while the player learns | **Rime kit:** white snow capes; conscripts +10 HP |
| **II The Thaw** | **Fog banks** | Enemies inside fog can be targeted only by towers within 2 tiles; otherwise only silhouettes and headlights show. Ruuna and a Hunter's Blind ability reveal locally. **Sluice gates** flood a ford once per wave: skiffs slowed, troops pushed back 2 tiles | **River patrol:** skiffs come in pairs |
| **III The Quarry Lands** | **Blasting schedule** | A siren, a marked white zone, and 5 s later a blast stuns everything in it for 3 s (wardens too) and damages troops. Rally points can lure enemies in | **Licensed crews:** Kalvai militia who throw small charges at wardens |
| **IV The Ember Stair** | **Blinks** | Ishe flares, telegraphed 5 s ahead by the aurora: for 6 s radios die, flyers are **grounded** (wardens and Blasts can hit them), carriers cannot launch, and Askett's aura fails | **Mountain troops:** troopers with ropes who skip one switchback |
| **V Imareth** | **The Works' drone** | In grey-ringed zones near the stacks, Resonance damage is cut 20% | **Cordon dress:** conscripts in white; troopers +10% armour |

---

## 7. What other docs must match

- **01 Towers:** Ward Line soldiers are **wardens**. Hunter's Blinds need a "listeners first" target priority and a fog-reveal ability. Damper spikes and boss shelling **jam** towers, never destroy them. Grounded flyers in a Blink can be hit by Explosive. Resonance is halved against troops before damping.
- **03 Heroes:** Edvin's repair clears damper spikes; Ruuna's reveal lifts fog; Velle's armour-break works on walkers and Askett; Lirra's ultimate freezes the 1.1 walker; Imrahel's kit must survive Askett seeking him; Haavo's 4.3 fall threshold is counted in seats.
- **04 Campaign:** the Letters choice sets the 4.3 peak guns; Dead on the Ice skips wave 12 in 5.4; every unit and boss gets a Book of the Kept entry with a tip.
