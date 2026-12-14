# 04 — Campaign and Screens

*Owns: the campaign map, how choice events are shown, the star tree, all screens and menus, the battle HUD, saving. Follows `00-decisions.md` and `docs/lore/04-story-spine.md`. Written 14 Dec 2026.*

**New names:** **the Coat** (Crown-mark display), **Standing Orders** (story-modifier strip), **Chronicle** (comic replay menu), and the hub sites **Fire Cave, Stilt Mill, Cutters' Hall, Waystation, Customs House**.

---

## 1. Campaign map

**The strip**
- One painted strip, **9600 × 1080** (five 1920-wide sections, one per act), dark on the left, dawn on the right. Drag or scroll sideways; the camera opens on the current battle.
- A stitched copper thread links the 19 nodes in fixed order.
- Painting rules from `01-world.md`: shadows point left (darkward), clouds streak left, plants lean right.
- **The sun** is a screen-space layer pinned to the right edge. Its height follows the camera's x position: a glow below the horizon (Act I), a red rim (II), the disc on the skyline (III), clearly up (IV), the fixed dawn over the Mirror (V). Scroll back left and it sinks again.

**Reveal:** only reached acts are painted. Beyond the current act the strip ends in a **rolled-up cloth edge**. After each act-end interlude the cloth unrolls (3 s) to show the next region. There is no preview, so the climbing sun stays a reward.

**Liberation:** each region starts painted over by an **Ordinate overlay**: a grey survey grid, cyan pylons, white tailings and grey banners. Win a battle and the overlay peels back around its node: warm colour returns, a lamp lights, plants straighten. At act end the region is clear and a beacon lights on the next ridge. A battle won at a price keeps a mark: a bone sash (a fall) or a cold lamp (a departure).

| Node state | Look | Click |
|---|---|---|
| Hidden | Rolled cloth | — |
| Locked | Dark basalt disc, number carved | Tooltip "Win 2.1 first" |
| Available | Copper rim, pulsing ember, small Warding banner | Pre-battle |
| At risk | As available, plus a **red sash ribbon** | Pre-battle with banner |
| Won | Lit lamp, 1–3 copper star notches; bone dot for a Veteran clear | Replay for stars |
| Choice card | Card icon on the thread | Hover recalls the choice |

Replays never change story flags and use the current roster (the fallen stay gone, fixed heroes stay fixed).

```
+--------------------------------------------------------------------------------+
| [Slot 1 · Normal]                                        ★ 24/57   [⚙]         |
|   ~~ aurora ~~           <<< darkward clouds                 ________          |
|      (1.1)★★★----(1.2)★★-----(1.3)◉~~~~~~~~~~~~~~~~~~~~~~~  | rolled |  ·sun  |
|   cairn field     ice bridge     cave refuge    [card]       | cloth  |  glow  |
|   [grid peeled: warm]            [grey grid still]           |________|        |
| +-THE COAT---------------------+                        +------------------+   |
| | ring · ◆ ◇ ◇ ◇ · ledger: —   |                        |   WAR TENT  ▶    |   |
| +------------------------------+                        +------------------+   |
+--------------------------------------------------------------------------------+
```

---

## 2. Choice events

**When:** "after X" cards play straight after X's results screen. "Before X" cards play when node X is clicked, before the pre-battle screen. The Name at the Fires and the Ledger play at act end, before the interlude.

**Card:** opens over the darkened map. The left 60% is one comic panel with slow parallax. The right 40% holds the title, scene text (60 words or fewer), one spoken line and **2–3 options**. The first click selects an option and expands its tags; **Decide** confirms. The card then flips to a one-line aftermath and autosaves. Choices cannot be undone.

```
+----------------------------------------------------------------------+
| +-------------------------------+  THE BLANK SEATS                    |
| | [panel: stacked blank seats,  |  Quiet stone, names wiped.          |
| |  Lirra's hand on one]         |  Lirra: "Blank or not, they were    |
| |                               |  someone."                          |
| |                               |  [Consecrate: rebury them]          |
| |                               |   Ember · Unlocks Consecrated Blast |
| |                               |   Crew · +Keeping · SASH: Orro 3.4  |
| |                               |  [Salvage: Edvin's charges]         |
| +-------------------------------+   Crown lean 2/3 · +1 salvage       |
|                                                       [ DECIDE ]      |
+----------------------------------------------------------------------+
```

**Consequence tags (always shown)**

| Tag | Look | Meaning |
|---|---|---|
| Crown mark | Solid gold ring (Tharo's seal) | Adds a Crown mark |
| Crown lean n/3 | Hollow ring and counter | Counts toward the salvage mark (3 of 4 salvage sites = 1 mark) |
| Ember | Copper flame | Leans toward Ending B |
| Fall risk | Red sash: "Orro at risk in 3.4" | Creates or removes a risk |
| Departure | Cold lamp: "Ruuna leaves" | A hero leaves for good |
| Branch | Tower icon: "Unlocks Salvaged — Blast Crew" | Opens a tier-4 branch |
| Play | Plain text: "+1 build plot in 3.4" | Battle effect |

- Only characters' *reactions* (who is angry, who approves) stay hidden; the story plays them out.
- The Ledger card adds one red line: *"Confess locks out the Crown ending. This cannot be changed."*
- The throne-hall choice (Ending A) uses the same card, shown only when A is unlocked.

**Recommended branch pairing (01 owns and confirms):** Broken Rig → Hunter's Blind, Blank Seats → Blast Crew, Singing Seat → Listening Stone, Silencing Works → Ward Line.

**Crown marks: visible (recommended).** They show as **the Coat** in the map's bottom-left: Tharo's ring (always), the ledger slate (if hidden), Vardt's terms (if kept), and four pip slots, gold per mark. The hover text is neutral, *"Things Imrahel carries"*, with no score and no good/evil labels.
- **Why visible:** it matches the open fall-risk rule. Ending A needs 4+ marks *and* a hidden ledger, so it should be a deliberate path. And watching the coat fill up *is* the theme: becoming the father.
- A "Hide the Coat" setting exists for blind play; the card tags stay.

---

## 3. The war tent

The war tent is the Warding's command felt: an indigo felt enclosure pitched **inside** whichever building the column holds. The war table (intro panel 16), lamp and hangings stay the same; the room behind them changes.

| Act | Site | Look | Story detail |
|---|---|---|---|
| I | **Fire Cave**, under the Listening Wall | Basalt, round stone door, the wall's hum | Imrahel's wanted poster, after the interlude |
| II | **Stilt Mill** | Wet timber, turning wheel, red rim-light through slats | Mennar's letters, or their ash |
| III | **Cutters' Hall** | Rock-cut columns, white dust in light shafts | The data core, then the slate |
| IV | **Waystation** on the Pilgrim Stair | Walled stone, humming niche seat, long gold shadows | Ammaro's rod in a corner |
| V | **Customs House** at the Cordon | Captured Ordinate office: grey grid walls half hidden by felt, smashed cyan lamps | Appears after 5.1; until then the Waystation stays, with Imareth seen through the door |

**Tabs**

| Tab | Content |
|---|---|
| **Heroes** | Portrait cards with name-sash, level, XP bar and status: Ready, Wounded (out for the act), At risk next battle, Fallen, Left. Skill points as 03 defines. The fallen stay in the row, greyed, without a sash. |
| **Upgrades** | The **star tree**: 5 trees (4 tower lines + 1 powers tree) × 5 ranks. Ranks cost 1-1-2-2-2, so **40 buys everything, of 57 stars possible** (values in 01). Free, instant reset. Ranks 1–4 are stats or economy; rank 5 always adds a mechanic (01 sets the values). **Keeping** and the **salvage count** show beside the star total; 01 decides what Keeping buys. |
| **Book of the Kept** | **Enemies:** grey-grid pages styled as Ordinate field manuals. Unlocked on first sighting; silhouette, stats in words (Armour: Heavy), seats cut, one tip. **Towers:** felt pages per line, with tiers, both branches and abilities; a locked branch shows the choice that opens it. **People:** cast bios that update only as the story reveals things. **The Fallen:** Tharo, Neeva, Ammaro and any fallen Remembered: sash, deed, place. No stats. |
| **Settings** | The same panel as the title screen (section 9). |

---

## 4. Pre-battle screen

```
+-------------------------------------------------------------------------------+
| 3.4  THE OLD GALLERIES                               Quarry Lands · sun 2°    |
|!! ORRO MAY FALL HERE. You consecrated the Blank Seats, so he seals the      !!|
|!! gallery by hand. He falls if he is downed during the sealing countdown.   !!|
| [portrait] ORRO: "When the last cart's in, I bring the roof down.            |
|            Keep them off me till then."                                       |
| [mini-map: entrances, exit]      STANDING ORDERS: +1 build plot (masters)     |
| Waves 12 · Seats 20 · New: [Breaker Rig]                                      |
| CHOOSE ONE REMEMBERED                                                         |
| [Lirra 7] [Orro 6 ⚠] [Haavo 8] [Edvin 6] [Ruuna — left] [Velle — not yet]    |
| passive / skill / skill / ultimate of the selected hero                       |
|                                         [ BACK ]       [ TAKE THE FIELD ]     |
+-------------------------------------------------------------------------------+
```

**Briefing:** a portrait and 1–3 lines (text with a murmured voice under the hum), plus the "held, and why" line in small print.

| Act | Speaker per battle |
|---|---|
| I | 1.1 Lirra (radio) · 1.2 Ruuna · 1.3 Ammaro |
| II | 2.1 Marisel · 2.2 Lirra · 2.3 Edvin (intercepted radio) · 2.4 Edvin |
| III | 3.1 Orro · 3.2 Tovan · 3.3 Edvin · 3.4 Orro |
| IV | 4.1 Velle · 4.2 Lirra (Ammaro if she is away) · 4.3 Haavo · 4.4 Tovan |
| V | 5.1 Velle · 5.2 Edvin · 5.3 Lirra · 5.4 Haavo (Lirra if he fell) |

- **Fall-risk banner:** alert red, full width, at the top, and it cannot be dismissed. It names the hero, **why** they are at risk (the choice) and **what** makes them fall, using 03's rule. The hero's card also gets a ⚠.
- **Standing Orders** lists active story modifiers, e.g. "Protect the Quiet", "Askett surrenders a wave earlier", "Lirra is away".
- **New enemies** appear as grey-grid chips that open their Book entry.
- **Hero pick:** one row of cards. Unavailable heroes are greyed, with the reason shown. The last hero used is preselected.
- **Fixed heroes (1.1 Lirra, 5.4 Imrahel):** the row collapses to one large card stamped **"The story chooses"**. For 5.4: *"Imrahel takes the field himself."*

---

## 5. Battle HUD

```
+--------------------------------------------------------------------------------+
|[SEATS ▮ 20][GOLD ● 265][WAVE 3/12 ▸Call]        [ASKETT ▬▬▬▬▬▬▬]  [1×|2×][❚❚]|
| objective: Hold until the column is through (0:42)                             |
|  ◈⟨12s⟩  grey-grid wave marker at entrance                                     |
|   └ preview: 6× Trooper, 2× Walker                                             |
|                         [Blind]                                                |
|                   [Ward]  ( )  [Stone]  ring menu      path ......> EXIT       |
|                         [Blast]                                                |
| +------+ [ULT◔]  +------------------------------------------------+            |
| | HERO | ▬▬ HP   | LISTENING STONE II · Resonance ≋ · Dmg Medium   |            |
| | sash | [WARD◔] | Rate Slow · Range Long · Slows machines         |            |
| +------+ [ROCK◔] | [Upgrade 160]  [Sell 84]                        |            |
+--------------------------------------------------------------------------------+
```

| Element | Behaviour |
|---|---|
| **Seats** (top-left) | A selm-seat icon and a number from 20. A cracked seat flies from the exit to the counter, which shakes; big enemies show −2 or −3. |
| **Gold** | Copper coin, tabular figures. |
| **Wave counter** | "Wave 3/12". **▸Call** appears while the next timer runs (reward per 01). |
| **Wave markers** | A grey-grid icon at each entrance with a timer ring; a winged variant for flyers, a heavy one for bosses. **First click** previews the wave (silhouettes, counts, weakness icons). **Second click** calls it early. |
| **Powers** (bottom-left) | **Call the Warding** and **Rockfall**: basalt discs with cooldown sweeps; icons change per act. Click, then click a target. Esc cancels. |
| **Hero portrait** | Click to select, then click the ground to move. Shows HP and a respawn timer. **ULT** has a cooldown ring. |
| **Speed / pause** (top-right) | 1×/2× toggle. Pause menu: Resume, Restart, Book, Settings, Quit to map. |
| **Boss bar** (top-centre) | Grey grid with the name, shown only while a boss is on the field. |
| **Objective line** | Scripted battles only (sealing countdown, gate timer). |

**Ring build menu:** click a plot and four discs open, each with its cost: N Blind, E Stone, S Blast, W Ward. The first click previews the range and a ghost tower; the second builds.
- **Built tower:** Upgrade (N), Sell (S), Rally (W, Ward Line only).
- **At tier 3,** Upgrade splits into the two branch discs. A locked branch shows a padlock and the choice that opens it.
- **At tier 4,** 2–3 ability discs with level pips.
- Options you can't afford are desaturated, with the cost in red.

**Info panel** (bottom-centre, while something is selected): name, tier, people, damage-type icon, and stats **in words** (Damage, Rate, Range), plus one line on its job. The "Show exact stats" setting swaps in numbers.

**Readability rules**
1. Cyan and grey grid **only** ever mean the Ordinate.
2. Red **only** means loss: seats cut, fall risk, can't afford.
3. No floating damage numbers. Enemy bars have steel frames, allied bars copper.
4. Damage types are shape plus colour, never colour alone.
5. **HUD safe zones** that levels keep paths, plots and exits out of: top-left 560×110, top-right 260×100, bottom-left 620×190, bottom-centre 760×150.
6. Text is at least 22 px at 100% size.
7. One popup at a time; the battle pauses under it.
8. The hero's sash is the only white on a native unit.
9. **Keys:** Space pause, F speed, Q/W powers, R ultimate, H hero, Esc cancel.

---

## 6. Results screen

- **Win, "The field holds":** saved seats fill one by one, and cut seats show cracked. Stars strike in with a selm hum: 3★ 18+, 2★ 6–17, 1★ 1–5. Then the hero's XP bar (catch-up shown as "+ catch-up") and level-ups, new Book entries, and **Replay / Continue**.
- **Hearing** (03's conditions): the screen dims and a tuning bar strikes. The hero's name appears in native script on a bone sash and voices repeat it. Then: **"Lirra has been Heard."** From then on the sash is drawn on the portrait and the unit.
- **Fall:** the hum cuts to 1 s of silence. The portrait shows without its sash: *"Orro has fallen. His sash will be buried with him."* The fall is **committed when the player presses Continue**. Replay is offered plainly: *"Replay the battle to try to save him."* The warning was open, so keeping the fall is the player's choice.
- **Defeat, "The field is cut":** Retry, Change hero, or Map. One tip links to the Book entry of the enemy that cut the most seats. XP is kept as 03 sets.
- **Continue** goes to the map: the liberation peel plays, then any "after" choice card.

---

## 7. Title screen and comics

**Title screen:** intro panel 15, the selm column with its dark core, with drifting dust, a copper glow from the right and the Listening Wall's hum. Menu: **Continue, Campaign (3 slots), Chronicle, Settings, Credits, Quit**.
- **On first launch** the game boots straight into the intro, and panel 15 dissolves into the live title screen (the same art).
- **New campaign** plays panel 16 and cuts to the pre-battle screen for 1.1.

**The comic player (Godot).** One `ComicPlayer` scene (CanvasLayer → Control) driven by resources:
- **`ComicSequence`** holds pages. **`ComicPage`** sets the layout (full-bleed, 2-stack, wide plus strip, 3-strip, shards).
- **`ComicPanel`** holds up to 3 art layers with parallax factors 0.3 / 0.6 / 1.0, a pan from and to, zoom, duration, captions, SFX, music cue, and an optional **condition flag** (`ledger_hidden`, `fallen:orro`).
- **Motion:** Tweens move each layer by pan × factor. Pages build up panel by panel, and earlier panels dim to 70%.
- **Captions are live text,** so they can be translated and resized. Narration sits in an indigo felt box, speech in bone balloons, radio in jagged boxes, and Ordinate voices in grey-grid boxes with a cyan edge. Captions fade in, with no typewriter effect.
- **Controls:** click, Space or Enter advances; right-click goes back; auto-advance is a toggle. **Skip** means holding Esc or the Skip button for 1 s (a ring fills), so it never fires by accident. Shake and flash follow the accessibility settings.

| Page | Panels | Layout and motion |
|---|---|---|
| 1 | 1 | Full bleed; slow pan up from the Mirror to the terraces |
| 2 | 2 | Push in on the rod strike; the hum rises |
| 3 | 3 + 4 | Wide palace panel over a thin strip of Liseth alone |
| 4 | 5 | Four tilted shards, fast; the broadsheet last |
| 5 | 6 | The ships' front layer descends past the camera |
| 6 | 7 + 8 | Tall door-slit panel, then a hard cut to the gate. Panel 8 is silent except for the ring cracking |
| 7 | 9 + 10 | Two stacked panels; fire crosses the gutter |
| 8 | 11 | Pan **left** (darkward); grade copper to indigo |
| 9–11 | 12, 13, 14 | Lamp flicker; three-strip montage; the screaming, with shake if enabled |
| 12 | 15 (+16) | Title card; panel 16 plays on New campaign |

**The same player runs** the four interludes (the Act III version is picked by the ledger flag), a template **sash burial panel** added to the next interlude after a fall, interlude Hearings, the 5.4 revenge cutscene and both endings.

**Chronicle** replays every sequence seen so far, in story order.

---

## 8. UI art style

| Native material | Used for |
|---|---|
| **Dyed felt** (indigo, ochre, rust), stitched edges | Panels, tabs, choice cards, narration |
| **Carved basalt** | Buttons, nodes, power discs; pressed = carved deeper |
| **Copper** | Frames, rivets, gold counter, bars |
| **Bone** | Text plates, selected state, sashes, balloons |

**Imperial UI:** slate panels ruled with an 8 px grey grid, white type and a cyan accent line. It is used **only** for enemy-related elements: wave markers, previews, the boss bar, Book enemy pages, Ordinate voices and the Customs House walls.

**Fonts** (Google Fonts, all under the **SIL Open Font License 1.1**: free to embed; ship `OFL.txt` with the game; never sell the fonts on their own)

| Font | Used for |
|---|---|
| **Marcellus** | Headings and titles |
| **Alegreya Sans** | UI body text, balloons, and numbers (tabular figures via a Godot FontVariation) |
| **Alegreya** | Narration and Book text |
| **IBM Plex Sans Condensed** | Imperial labels |
| **IBM Plex Mono** | Imperial numbers and ID tags |

Sash script and SFX lettering are drawn as art.

**Colours**

| Side | Colours | Use |
|---|---|---|
| Native | Felt indigo `#1B1F3B`, basalt `#1E2226`, ochre `#A86A3D`, rust `#9C4A2F`, copper `#B5653A`, gold `#F4B860`, bone `#EDE6D6`, selm lilac `#CFC6F2` | All native UI |
| Alert | Red `#C2452D` | Loss and fall risk only |
| Imperial | Steel `#5E6670`, steel blue `#4A6A8A`, white `#F4F6F8`, core cyan `#5FD3E0` | Ordinate elements only |

**Damage icons** (shape first; Okabe-Ito colourblind-safe colours)

| Type / defence | Icon |
|---|---|
| Kinetic | Triangular blade, bone |
| Resonance | Three nested arcs, reddish purple `#CC79A7` |
| Explosive | Eight-point burst, vermillion `#D55E00` |
| Armour | Shield, steel |
| Damping | Slashed arcs, steel |

**Sound cues:** native UI sounds are organic (stone tick, felt thump, copper chime, mallet on build, a selm swell per star). Ordinate cues are synthetic (a two-tone beep for incoming waves). A seat cut is a low crack and a hum cut short; a fall is the hum stopping, then 1 s of silence.

---

## 9. Saving and settings

**Save slots**
- **3 slots.** Each card shows act, last battle, stars, difficulty, playtime and an ending icon. Deleting needs a confirmation.
- **Files:** `user://slot_N.json`, with a version field. Each save writes a temp file and renames it, so a crash never corrupts a save.
- **What's saved:** stars and best seats, every choice, Crown marks, ledger state, salvage count, Keeping, hero levels, XP and statuses, the star tree, Book unlocks, difficulty, and sequences seen.
- **Settings** live separately, in `user://settings.cfg`.

**Autosave**
- **Between battles:** after every results screen, choice card and interlude.
- **Between waves:** the moment each wave is called. It stores towers, gold, seats, the hero, cooldowns, the wave index and surviving enemies (path progress, HP).
- **Continue** offers "Resume 3.2 at wave 5", Restart, or Map. There are no manual saves.

**Ironman (optional, chosen at campaign start):** hero falls are saved instantly and cannot be undone by replaying. Off by default.

**Difficulty**
- Changeable from the map between battles. Stars count on all modes.
- **Fall rules are the same in every mode,** because they are story.

| Mode | Enemy HP | Other |
|---|---|---|
| Story | ×0.7 | Soldiers and heroes +20% HP |
| Normal | ×1.0 | — |
| Veteran | ×1.3 | Bone dot on won nodes |

**Settings:** audio (master, music, SFX, hum, voice); display; gameplay (difficulty, exact stats, auto-advance comics, hide the Coat). **Accessibility:** colourblind-safe icons are always on, with an optional hatched health-bar mode; text size 100 / 125 / 150%; screen shake on/off; reduce flashes (Blinks); rebindable keys.

---

## 10. Screen flow

```
 first launch ─► INTRO (p1–14) ─► TITLE (p15 live)
                                   │ Continue / Campaign(slot) / Chronicle / Settings / Quit
            new slot ─► panel 16 ──┼─────────────────────────► PRE-BATTLE 1.1
                                   ▼
 CAMPAIGN MAP ◄──────────────────────────────────────────────┐
   ├─► WAR TENT [Heroes | Upgrades | Book of the Kept | Settings] ─► map
   ├─► node ─► ("before X" CARD) ─► PRE-BATTLE ─► BATTLE ⇄ PAUSE
   │                                               │ defeat: retry / hero / map
   │                                               ▼
   │                                RESULTS (Hearing / Fall)
   │                                               ▼
   │                  ("after X" CARD) ─► liberation peel ──────┘
   └─ act end: CARD ─► INTERLUDE ─► cloth unrolls ─► map, next act

 5.4 RESULTS ─► revenge cutscene ─► throne hall [Ending A card if unlocked]
             ─► ENDING A or B ─► credits ─► TITLE (Chronicle + ending)
```
