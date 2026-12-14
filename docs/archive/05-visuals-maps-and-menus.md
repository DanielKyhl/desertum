# 05 — Visuals, Maps and Menus

*Art direction, the four regions, all 17 maps, the war table, menus and comics. This doc agrees with 00-canon.md. Levels are called by their canon descriptors; doc 04 picks the final names. Written 13 Dec 2026.*

---

## 1. Art direction

### Camera
- **Fixed and orthographic (no perspective), looking down 50° below the horizon**, facing straight ahead. It's like viewing a model town from a balcony: you see both the fronts and the roofs.
- Circles on the ground (range rings, plots, shadows) are drawn as **ellipses 0.77 times as tall as they are wide**.
- **Blender camera:** orthographic, rotation X 40° / Y 0° / Z 0°, orthographic scale 30, so 1 unit = 64 px in a 1920 px render. The sun comes from the upper left. This camera never changes.

### Line, shading and texture
- **Outlines at 1080p:**
  - units: 3 px outside, 1.5 px inside
  - towers and buildings: 4 px outside, 2 px inside
  - props: 3 px outside, 1.5 px inside
  - ground: no outlines at all, so units stand out
- **Two inks instead of black:**
  - warm `#1E140E` for local things
  - cold `#121822` for imperial things
- **Shading:**
  - a flat base colour
  - one shadow tone (two in deep folds)
  - one highlight on the top-left edges
  - gradients only in skies, haze and glows
- **Every sprite is lit from the upper left**, because towers and enemies appear on every map. Each map sets its own mood in three ways:
  - a colour tint (Godot `CanvasModulate`)
  - additive light sprites
  - separate cast-shadow sprites, which can be short at noon and long at dusk
- **Texture:** no photos, noise or brush textures. Use a few hand-placed vector marks, such as ripples or cracks, kept under 10% contrast. Units have no texture; rebel cloth may have stripes.
- **Recolourable SVGs:** each prop uses a small set of named colours: base, shade, highlight and ink. That lets Claude re-colour a whole kit for another act by swapping the hex codes.

### Scale at 1920×1080
People are drawn about 1.5× larger than buildings would make them, so a house is only about 2.5 soldiers tall.

| Thing | Size on screen |
|---|---|
| Build plot | A 128 × 98 px ellipse: a ring of sandstone blocks with a carved sun mark |
| Tower | 128 px wide at the base; about 140, 165 and 190 px tall at tiers 1, 2 and 3 |
| Path | 104–116 px wide, never narrower than 96 px |
| Rebel soldier / hero | 44 px / 60 px tall |
| Imperial infantry | 48 px tall |
| Fast enemy / heavy walker | 28–36 px / 100–130 px |
| Boss | 220–320 px |
| Exit objective | 200–260 px |

### Readability rules
1. **Silhouettes first.**
   - Every unit and tower must be recognisable as a solid black shape at half size.
   - Every enemy type has one unique silhouette feature.
   - Each tower line keeps its outline at every tier:
     - ranged: tall and thin
     - barracks: low and wide, with a gate
     - special: rounded
     - artillery: squat
2. **Warm against cold.**
   - Rebels are warm: sand `#D9B77E`, ochre `#C68A2E`, rust `#9A4528`, brass `#B8893A` and teal cloth `#2E7D78`.
   - The Empire is cold: white `#DCE1E6`, grey `#9AA3AD`, steel `#5D6875` and dark steel `#2B323C`, with blue-white light `#A8DCFF` that appears on imperial things only.
   - Shape backs up colour for colour-blind players: imperial shapes are straight-edged and identical, while rebel shapes are soft and hand-made.
3. **Enemies pop off the ground.**
   - The ground is muted and mid-toned.
   - At least 40% of each imperial unit is dark steel, so it stands out on bright sand.
   - Imperial lights glow at night.
   - Every unit has a soft shadow under it.
4. **Paths keep 35–60% brightness in every act.** At night, darken the ground around the path, never the path itself.
5. **Imperial banners are rigid panels that never move, while rebel cloth always moves.**
6. **Keep clear of other franchises.** No white armour with black visors. No wedge-shaped warships; imperial ships are long, flat slabs. No four-legged or chicken-legged walkers, no glowing swords and no sand-worms.

### How the art stays serious
- **Proportions:** units are about 4.5 heads tall (Kingdom Rush's are nearer 3), and their faces are mostly veiled or helmeted.
- **Colour:** saturation stays under about 70%. Strong colour is kept for fire, imperial light and rebel cloth.
- **Lighting:** long shadows and rim light at dusk, pools of light at night.
- **Animation:** heavy and grounded, with almost no squash and stretch. The dead fall and fade, with no gore.
- **No joke props.** Small quiet touches are fine, such as a wind chime or a dog that follows the hero. A victory is shown by a raised banner, not confetti.

---

## 2. The four regions

**How a map is built**
- **Layers, from back to front:**
  1. horizon strip
  2. ground
  3. paths
  4. props, buildings and units (sorted by height on screen)
  5. effects
  6. light
  7. HUD
- **Horizon strip:** the top ~130 px of every map is a distant view. **The Spire always appears here, about 70% of the way across**, which matches the war table, where the capital sits in the top-right corner.
- **Kit budget:** each act has one shared kit of about 90 pieces. On top of that, each map adds only:
  - 1 landmark
  - 1 objective, in 3 damage states that change as you lose lives
  - 1 horizon strip
  - up to 4 unique props

  That comes to about 500 environment pieces for all 17 maps.
- **The Spire:** a single straight, dark thread with a vast stepped Builder base. At dusk its top stays gold after the ground goes dark. At night, the lights of climber cars crawl up it.
- **Time of day:** the campaign moves from noon, through dusk and a night of fires, to dawn at the Spire. The progression is symbolic.

### Act I — The Deep Desert (L1–L4)
| | |
|---|---|
| **Palette** | `#F3E7CA` sky haze · `#E8C68A` dune light · `#D4A35F` dune · `#B07A45` dune shade · `#A0553A` red rock · `#6B3A2A` deep shade · `#EFEDE4` salt |
| **Time & weather** | Harsh noon (L1–L2), early afternoon (L3), mid-afternoon with dust wind (L4); glare, heat shimmer, short shadows |
| **Spire** | A 1–2 px hairline, half lost in the haze |
| **Occupation & imperial props** | Almost none: a tax-column sled wreck, a survey beacon, a single sensor pylon, and one prefab outpost at L4 |
| **Ground / paths** | Ground: three dune-sand tiles, cracked hardpan, salt crust, canyon floor, Builder paving. Paths: wheel-rutted track, footpath, salt-block causeway, canyon gravel |
| **Props** | Striped tents, a well with a wooden sweep, water jars, kneeling pack animals (designed with doc 04), drying rugs, hearth stones, cairns, salt blocks, carts, prayer-cloth poles, a sun-disc shrine, a bleached ribcage, Builder fragments |
| **Foliage & rocks** | Thorn bushes, dry grass, palms (at wells only), boulders, wind-carved pillars, cliff pieces |
| **Signature** | Black-and-ochre striped tents with teal trim under a white-hot sky |

### Act II — The Badlands (L5–L8)
| | |
|---|---|
| **Palette** | `#E9B97A` amber sky · `#D98C4F` mesa light · `#B5643A` mesa · `#6E3B36` violet-brown shade · `#4A4148` slag · `#5C5A5E` rail iron · `#C9A27E` dust haze |
| **Time & weather** | Late afternoon (L5–L6), golden hour (L7), red sunset (L8); dust haze, smoke, long shadows |
| **Spire** | 3–5 px wide, with a sunlit glint and tiny moving lights |
| **Occupation & imperial props** | Clearly present: the ore railway and its trestles, ore trains, sensor pylons, prefab barracks, fences, floodlight masts, checkpoints, cargo containers, drone racks, the first rigid banners |
| **Ground / paths** | Ground: red clay, scree, slag, mine dirt. Paths: the imperial rail line, a wooden cart track, a mesa switchback, a town street |
| **Props** | A timber-and-brass headframe over the mine shaft, ore carts, cable pylons, row houses with wind-towers, a riveted water tower, an ore crusher, lanterns, pit props, a signal mast, explosive crates, a handcar, a workers' shrine |
| **Foliage & rocks** | Shrubs, dead trees, mesa cliffs, balancing rocks, slag heaps |
| **Signature** | A ruler-straight white railway slicing through red mesas |

### Act III — The River Valley (L9–L12)
| | |
|---|---|
| **Palette** | `#3B4A6B` dusk sky · `#E88A5A` horizon glow · `#6F8A4A` terrace green · `#C9A548` crop gold · `#3E7088` river · `#8C7B6A` wet stone · `#2F3346` violet shade |
| **Time & weather** | Just after sunset (L9), the deep-blue twilight after sunset (L10–L11), late twilight with lightning but no rain (L12); haze over the water, first lamps lit |
| **Spire** | 10–24 px wide, its top still gold, with the capital glowing at its base |
| **Occupation & imperial props** | Watchtowers on stilts, notices claiming crops for the Empire, pumps clamped onto the aqueducts, checkpoints on the bridges, steel sluice gates bolted onto the dam |
| **Ground / paths** | Ground: terrace grass, irrigated mud, furrows, flagstones, water. Paths: terrace stairs, towpaths, aqueduct walkways, bridge spans |
| **Props** | Domed farmhouses, a waterwheel, sluice gates, crop bundles, a granary, a dovecote, reed boats, drying nets, aqueduct arches, lanterns, orchard trees, hay carts |
| **Foliage & rocks** | Date palms, reeds, crop rows, olive-like trees, mossy stones |
| **Signature** | Green terraces stepping down to a glittering river under an orange-to-blue sky |

### Act IV — Talmesh, the Occupied Capital (L13–L17)
| | |
|---|---|
| **Palette** | `#141A2E` night sky · `#4E5670` moonlit stone · `#C9763E` fire-lit sandstone · `#FFB04A` firelight · `#8E3420` ember · `#0E1018` deep shade · `#E9A48C` dawn rose (L17) |
| **Time & weather** | Night with fires (L13–L15), the darkest hour before dawn (L16), dawn (L17); smoke and embers, clearing at L17 |
| **Spire** | A pillar 60–200 px wide (L13–L15), about 250 px (L16), and part of the map itself at L17 |
| **Occupation & imperial props** | Everywhere: metal plating over the old walls, banners on every dome, searchlight towers, drone docks, armoured gates, roadblocks, landing pads, scaffolding around the Spire |
| **Ground / paths** | Ground: sandstone flags, mosaic, cobbles, rubble, marble. Paths: awning-covered streets, avenues, a rubble ramp, a colonnade |
| **Props** | Domed houses with wind-towers, dyed awnings, market stalls, dry fountains, carved arches, balconies, lantern strings, burning carts, rebel barricades, toppled royal statues, laundry lines, brass sun discs |
| **Foliage & rocks** | Courtyard palms, potted plants, hedges, burnt trees |
| **Signature** | Domes black against fire, sweeping searchlights, and the Spire towering overhead, strung with lights |

---

## 3. Level map sheet

| Level | Entrances | Plots | Flyers |
|---|---|---|---|
| L1 Nomad well camp | 1 | 7 | – |
| L2 Salt flats crossing | 1, splits in two | 8 | – |
| L3 Canyon refuge | 1, splits in two | 9 | First drones |
| L4 Builder ruins *(boss)* | 2 | 10 | Yes |
| L5 Rail cutting *(easier)* | 1 | 9 | A few |
| L6 Mining town | 2 | 11 | Yes |
| L7 Labour camp | 2 | 11 | Yes |
| L8 Imperial depot *(boss)* | 2 + an air lane | 12 | Yes |
| L9 Terraced village | 2 | 12 | Yes |
| L10 The aqueduct | 2, one splits into a high and a low lane | 12 | Yes |
| L11 River bridges *(hardest)* | 3 + a boat landing | 14 | Yes |
| L12 The great dam *(boss)* | 2 | 13 | Yes |
| L13 Outer districts *(easier)* | 2 | 12 | A few |
| L14 The breach | 3 | 14 | Yes |
| L15 Grand bazaar | 2, then 3 | 14 | Yes |
| L16 The palace | 3 | 15 | Yes |
| L17 The Spire's foot *(final boss)* | 3 + a climber-car dock | 16 | Yes |

How to read the entries below:
- Path lengths are given for each lane.
- Flyers travel in a fixed line from their own marked entry point to the objective.
- In the sketches, `[P]` is a build plot.

### Act I
**L1 Nomad well camp** *(tutorial)*
- **Landmark:** the clan's stone well, with a wooden sweep and palms, ringed by striped tents.
- **Paths:** one entrance (the tax column's track) and one S-bend road, about 2,600 px.
- **Feature:** a signal fire on a rock. It is lit at wave 4 and unlocks the reinforcements power; wave 7 unlocks the area strike.
- **Objective:** the well.
- **Mood:** a home under attack in blinding light.

```
 ~~~~~~~~~~~~~~~ far dunes ~~~~~~~~~~~~~~~~~~~~~~ |  <- Spire, hairline
        tents            [P]            [P]
   .------------------------------------------<== ENTRY (tax track)
   |      [P]                tents
   |                                 rock + signal fire
   '--------------------.
     [P]        [P]      \
       tents              '---------------> WELL
                     [P]          [P]      palms
```

**L2 Salt flats crossing**
- **Landmark:** a dark causeway of stacked salt blocks across a white salt pan.
- **Paths:** one entrance that splits in two and merges again at the exit:
  - the causeway, about 1,900 px
  - the crust route, about 2,600 px
- **Feature:** after wave 6 the causeway collapses into brine. From then on every enemy takes the long route.
- **Objective:** the gully the caravan escapes through. The caravan is painted on the horizon and shrinks a little each wave, so it works as a progress bar.
- **Mood:** exposed, with nowhere to hide.

**L3 Canyon refuge**
- **Landmark:** homes carved into the cliff, with curtained doorways.
- **Paths:** one entrance that splits around a rock pillar and merges again, about 2,500 px.
- **Feature:** the first enemy drones cross from the rim. Two boulder piles on the rim can each be dropped once onto the lane below.
- **Objective:** the cave mouth.
- **Mood:** shade at last, and a people gathering.

**L4 Builder ruins** *(act boss)*
- **Landmark:** a vast, half-buried Builder dome, split open.
- **Paths:** two entrances that merge in the central plaza, about 2,800 px each.
- **Feature:** an ancient Builder weapon. Pay gold to repair it and it becomes a slow, heavy tower that's part of the map (doc 06 sets the numbers).
- **Objective:** the inner chamber.
- **Mood:** awe.

### Act II
**L5 Rail cutting** *(easier)*
- **Landmark:** an imperial railway trestle bridge high across a deep cut through a mesa.
- **Paths:** one entrance and a long zigzag road down into the cut, about 3,200 px.
- **Feature:** an empty ore train roars through every few waves after a warning, hurting every unit on the track, whichever side it's on.
- **Objective:** the rebels' explosive charges, which blow up the trestle when you win.
- **Mood:** striking back.

**L6 Mining town**
- **Landmark:** a timber-and-brass headframe over the mine shaft.
- **Paths:** two entrances that meet at the square, about 3,000 px.
  - The north entrance is a zigzag road down the mesa.
  - The east entrance is the rail road, which splits around the ore sheds.
- **Feature:** tap to send an ore cart down a slope onto the north lane. It's ready again each wave.
- **Objective:** the miners' hall.
- **Mood:** a working town that has chosen a side.

```
 ~~~~~~~~~~ mesa skyline ~~~~~~~~~~~~~~~~~~~~~~~ |  <- Spire, thin line
      N ENTRY (switchback)               HEADFRAME
         \\       [P]          [P]        (cart release)
    [P]   \\ <==== ore-cart incline ======
           \\                 [P]
   [P]      \\       .--- ore sheds ---.    [P]
  MINERS' <== SQUARE <                 <=== E ENTRY
   HALL     [P]      '------- [P] -----'    (rail road)
      [P]      water tower     [P]       [P]
```

**L7 Labour camp**
- **Landmark:** rows of prefab huts and watchtowers.
- **Paths:** two entrances that merge in the yard, about 3,000 px.
- **Feature:** two captured floodlights. Swing a beam onto a lane to slow the enemies in it.
- **Objective:** the camp gate, with prisoners streaming out through it.
- **Mood:** grim.

**L8 Imperial depot** *(act boss)*
- **Landmark:** a hangar, a crane and stacks of containers.
- **Paths:** two ground entrances that merge in the yard, about 3,200 px, plus an air lane from the drone dock.
- **Feature:** three ammunition stacks. Each can be blown up once.
- **Objective:** the loading yard, where rebel carts leave as they're filled.
- **Mood:** a red sky.

### Act III
**L9 Terraced village**
- **Landmark:** a great waterwheel and a domed granary.
- **Paths:** two entrances, the terrace stairs and the canal towpath, which merge in the square, about 3,000 px.
- **Feature:** open the sluice to flood the towpath for 8 s and slow everything on it.
- **Objective:** the granary.
- **Mood:** gentle farmland, with fires on the horizon.

**L10 The aqueduct**
- **Landmark:** a junction tower where three aqueducts meet.
- **Paths:** two entrances, about 3,200 px. One of them splits into a road under the arches and a high lane along the top of the water channel.
- **Feature:** soldiers can't reach the high lane, so only towers can hit enemies there.
- **Objective:** the valve house that controls the capital's water.
- **Mood:** quiet.

**L11 River bridges** *(hardest level)*
- **Landmark:** three ancient stone bridges, with the rebel army crossing them by torchlight.
- **Paths:** three entrances that weave between canal islands to the main bridge, about 3,000 px each.
- **Feature:** every few waves, imperial gunboats land troops at a jetty in the middle of the map.
- **Objective:** the gate at the main bridge.
- **Mood:** urgent.

**L12 The great dam** *(act boss)*
- **Landmark:** a vast curved Builder dam, with imperial steel gates bolted onto it.
- **Paths:** two entrances that meet at the control house, about 3,400 px.
  - One runs along the top of the dam.
  - One climbs the spillway stairs from the valley.
- **Feature:** a floodgate wheel for the moral choice in doc 04. Opening it floods the valley lane once, but visibly drains the city's water. If doc 04 makes the choice part of the story only, the wheel becomes a hazard that can be used once.
- **Objective:** the control house.
- **Mood:** heavy, lit by lightning.

```
 ~~~~~~~~~~~~~~~~~~ RESERVOIR ~~~~~~~~~~~~~~~~~~~~~  Spire reflected
 ~~~~  <<<<<<<<<<< flyers cross the water <<<<<<<<<<<<<< ~~~~
 ====================================================== DAM CREST
   CONTROL <==========================================<== A ENTRY
   HOUSE  ^  [P]     [P]     [P]      [P]     [P]
 =========|============================================
   [P]    |  spillway stairs        FLOODGATE WHEEL (O)   [P]
          '=========<===========.
     [P]          [P]            \      [P]      [P]
   B ENTRY ===>==================='  valley road (floods)
      [P]                 [P]
```

### Act IV
**L13 Outer districts** *(easier)*
- **Landmark:** crowded mudbrick tenements around a domed public cistern.
- **Paths:** two entrances that merge at the cistern square, about 2,800 px.
- **Feature:** two barricades. Drag one across an alley to close that shortcut for one wave.
- **Objective:** the cistern square.
- **Mood:** the city's poor rising up.

**L14 The breach**
- **Landmark:** a fallen stretch of the city wall that forms a ramp of rubble.
- **Paths:** three entrances that merge at the breach, about 2,800 px.
- **Feature:** an imperial gun on the wall shells a marked area. Pay gold and rebel fighters inside the city seize it, turning it into a rebel tower.
- **Objective:** the breach.
- **Mood:** chaos, with searchlights sweeping the smoke.

**L15 Grand bazaar**
- **Landmark:** the great covered market dome.
- **Paths:** two entrances that wind between the stalls to the central square, about 2,600 px.
- **Feature:** at wave 8 the Empire blows open a sealed covered street, which adds a third entrance.
- **Objective:** the fountain square.
- **Mood:** burning streets.

**L16 The palace**
- **Landmark:** the palace gateway and courtyards of the commander's childhood home, now covered in imperial steel.
- **Paths:** three entrances through linked courtyards, about 3,000 px.
- **Feature:** two steel shutters open and close in turn, sending enemies down a different route. Warning lights show when they will switch.
- **Objective:** the throne-hall doors, where the traitor is trapped.
- **Mood:** personal.

**L17 The Spire's foot** *(final boss)*
- **Landmark:** the Spire's Builder base, wrapped in imperial scaffolding.
- **Paths:**
  - three avenues meet at the base gate, about 3,000 px
  - climber cars bring elite troops down the Spire to a dock
  - flyers drop from above
- **Feature:** the sun rises during the battle and the Spire's shadow sweeps across the map.
- **Objective:** the base gate.
- **Mood:** the end of the night.

```
                    ||  <- the thread rises out of frame
    CLIMBER       __||__
    DOCK (C)     / ANCHOR \        [P]       sunrise ->
   [P]  \\      |  GATE X  |   [P]
   [P]   \\=====>   ^^   <==========.  [P]
     [P]          ||  [P]           \\
 W ===>=====>=====++=====<===========<== E
   [P]   [P]      ^^   [P]   [P]   [P]
      [P]   [P]   ||     [P]   [P]
                S ENTRY
```

---

## 4. The main screen: the rebel war table

**The idea.** The level select is a hand-drawn chart of Ashar on a table in the rebels' command post, seen from almost straight above.
- The far desert is in the bottom-left corner, and the capital and Spire are in the top-right.
- The 17 levels are marked on a route that climbs diagonally between them.

**How liberation shows**
1. Occupied land is shaded grey, and each level not yet won has a steel pin with a small, stiff imperial flag.
2. When you win a level, the commander's gloved hand pulls out the pin and plants a rebel cloth flag.
3. Colour then spreads out from that spot, and an ink line draws itself to the next level.
4. Winning a whole act floods its region with colour.

**Levels and stars.** Each level is a brass disc with its number on it. The next level to play glows. Three small suns under each disc fill with gold for the stars you've earned.

**Buttons.** Each button is an object on the edge of the table, with a cloth label:

| Button | Object |
|---|---|
| Heroes | Carved figures |
| Upgrades | A ledger |
| Encyclopedia | A field journal |
| Settings | A brass plate |

**The command post changes each act:**

| Act | Room around the table | Light |
|---|---|---|
| I | A canyon cave | Oil lamps |
| II | A miners' hall | Lanterns |
| III | A farmhouse | Dusk window, then candles |
| IV | A captured imperial office | Moonlight and firelight; the Spire visible through a window |

```
+----------------------------------------------------------------------------+
| canyon wall . oil lamp . hanging rug                 [star dish 23/51]     |
|  +----------------------------------------------------------------------+  |
|  | //////////////// occupied: grey hatching, steel pins ///  (16)-(17) | [Settings]
|  | ///////////////////////////////////////  (13)-(14)-(15)   SPIRE    |  |
|  | //////////////////////////////  (11)-(12)    CAPITAL               |  |
|  | /////////////////////  (9)-(10)                                    |  |
|  | ////////////  (7)-(8)                                              |  |
|  |          (5)*(6)    <- next node glows; colour wash ends here      |  |
|  |    (3)-(4)    liberated: colour, cloth pennants                     |  |
|  | (1)-(2)  far desert                                                 |  |
|  +----------------------------------------------------------------------+  |
|  [Heroes: figurines]      [Upgrades: ledger]      [Encyclopedia: journal]  |
+----------------------------------------------------------------------------+
```

---

## 5. Menus and other screens

**Title screen.** The commander stands on a dune at dawn, seen from behind, with the Spire's hairline catching the light far off on the horizon. The logo is carved into sandstone.

```
 TITLE --new--> INTRO COMIC --.
   |                          v
   '--continue-----------> WAR TABLE <---------------------------------.
                            |     |                                    |
  Heroes / Upgrades / <-----'     | tap a level node                   |
  Encyclopedia / Settings         v                                    |
                          PRE-BATTLE SCROLL: name, briefing with       |
                          commander portrait, map, stars, mode,        |
                          HERO PICK -> "To battle"                     |
                                  v                                    |
           PAUSE <-------->    BATTLE ----quit-------------------------|
                          .-------+--------.                           |
                       VICTORY          DEFEAT --war table ------------|
                    stars, rewards        '--retry--> BATTLE           |
                          |                                            |
            act boss won? +--> INTERLUDE COMIC ------------------------|
                          '--> liberation animation -------------------'
   after L17: ENDING COMIC -> CREDITS -> TITLE (post-game backdrop)
```

### What the interface is made of

| Material | Used for | Colours |
|---|---|---|
| Carved dark wood | Frames | `#2B1A10`, `#4A2E1C` |
| Brass | Buttons and rims | `#B8893A`, highlight `#E8C46A` |
| Dyed cloth | Panels | Indigo `#2C3E66`, teal `#2E7D78`, ochre `#C68A2E` |
| Parchment | Text areas | `#E9DCC0` |
| Cold steel | Enemy info: wave previews and enemy cards | (the imperial colours) |

**Fonts.** All of these are free Google Fonts under the SIL Open Font License, which lets you ship them in a commercial game as long as the licence text is included.

| Use | Font |
|---|---|
| Titles | Cinzel |
| Body text and captions | Alegreya, Alegreya Sans |
| Numbers on the battle screen | Barlow Semi Condensed |
| Imperial text | Rajdhani |
| Labels on the war table | IM Fell English SC |
| Other languages | Noto Sans |

### Battle screen
```
+------------------------------------------------------------------------------+
| [lives 20] [gold 265] [wave 3/12]                            [2x] [pause]    |
|                                                       ((horn)) <- entrance   |
|                    [ranged]                              timer ring          |
|          [barracks] (plot) [special]      ring build menu                    |
|                  [artillery]                                                 |
| (HERO) [power 1] [power 2]                              [new enemy card ->]  |
+------------------------------------------------------------------------------+
```

| Where | What |
|---|---|
| Top left | Lives, gold and the wave counter, on a wooden strip |
| Top right | 2× speed and pause |
| At each entrance | A brass ring with a timer showing the next wave. Tap once to preview it, twice to call it early |
| Bottom left | The hero portrait, then the two power buttons |
| Bottom right | A card for each new enemy type |

**The build menu.** Tap a build plot and four brass buttons appear around it, one for each tower line, each with its cost. Tap a button once to preview the tower and its range, and again to build it. On a built tower, the same ring offers upgrade, sell and the rally flag.

---

## 6. Comics

### How they play
- Each page is built from a few standard layouts: one big panel, three wide strips, one large panel plus two small, or a grid of four.
- Panels slide in one at a time in reading order.
- Each panel is split into 2–4 layers that drift at slightly different speeds, which gives a gentle sense of depth. The view also zooms in a little or pans across.
- Captions sit in boxes:
  - parchment boxes for the commander
  - steel boxes for imperial voices
- Players tap to move on, and can step back or skip. Skip needs a one-second hold, so nobody skips by accident.

### How comic art differs from game art
- Figures are bigger, with realistic proportions and faces you can read.
- There is more detail and stronger light and shadow.
- The camera can do things the game camera can't, such as close-ups and low angles.
- It uses the same inks and the same palette as each act, so it still feels like the same game.

---

## 7. Production plan for the first playable (L1–L3 and the war table)

The order below gets one corner of L1 looking finished before anything else is made in bulk.

| # | What | About how many images |
|---|---|---|
| 1 | Style test: colours, outlines and sizes checked in Godot | 6 |
| 2 | Battle-screen buttons and markers | 32 |
| 3 | Act I ground and paths | 29 |
| 4 | Act I props, rocks and plants | 55 |
| 5 | Backgrounds and the Spire | 5 |
| 6 | Landmarks and objectives for L1–L3 | 18 |
| 7 | Towers: 4 lines × 3 tiers, with animation frames | about 50 |
| 8 | Units: soldier, hero, 6 enemies and a boss, built from separate parts | about 110 parts |
| 9 | Effects | about 60 |
| 10 | War table | about 28 |
| 11 | Menus | about 20 |
| 12 | Opening comic (if time allows) | about 36 |

**Total:** about 410 images, or 450 with the comic. L4 reuses the Act I set.
