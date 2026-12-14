# 03 — Heroes

*Follows `00-decisions.md` and the lore docs. Written 14 Dec 2026. Numbers are a first pass.*

**Scale:** a basic Act I trooper has about 60 HP; an Act V walker about 1,200 HP.

---

## 1. Hero rules

### 1.1 Controls
- **Select:** click the hero or their portrait, or press **H**.
- **Move:** click walkable ground. The hero walks there and holds it.
- **Fight:** heroes auto-attack, and **block** ground enemies like a Ward Line warden. Most block 1; Orro and Imrahel block 2; Haavo blocks 3.
- **Ultimate:** the ember button on the portrait, or **Q**, then click a target. It glows when ready, and starts each battle half-charged.
- **Regeneration:** 2% HP per second after 4 s unhurt.
- **Respawn:** a downed hero is "wounded" and respawns at the post after 18 s (levels 1–3), 16 s (4–6), 14 s (7–9) or 12 s (10). The exception is a fall-risk hero (section 5).

### 1.2 Control is optional
- Every map has a **hero post**: a cairn hung with white cloth, placed where the hero is most useful. The hero starts there.
- An unmoved hero holds the post, blocks, attacks and fires both skills alone. **The passive and skills carry about three quarters of a hero's value**; the ultimate is a bonus. Orro and Haavo are best left alone; Velle rewards moving.

### 1.3 Kit structure and damage
- **Kit:** a passive (full form at L10); Skills A and B, which fire automatically on their own cooldowns (3 ranks each); and an ultimate the player triggers (3 ranks, rank 1 free).
- **Damage:** resonance (Lirra, Imrahel's ultimate) is strong on machines and halved on flesh. Explosive (Orro, Velle's charges) ignores half of armour and cannot hit flyers. Everything else is kinetic.

---

## 2. The six Remembered

### 2.1 Base stats
| Hero | Role | HP L1 → L10 | Armour | Damage per hit | Attack time | Range | Speed | Blocks | Hits air |
|---|---|---|---|---|---|---|---|---|---|
| **Lirra** | stops machines, heals | 220 → 480 | 10% | 14–20 resonance | 1.2 s | 210 | 100 | 1 | yes |
| **Orro** | owns a chokepoint | 340 → 760 | 30% | 20–30 kinetic | 1.4 s | melee | 80 | 2 | no |
| **Ruuna** | kills what matters, far off | 200 → 440 | 10% | 45–65 kinetic | 2.0 s | 330 | 110 | 1 | yes |
| **Haavo** | a wall | 480 → 1,100 | 55% | 12–18 kinetic | 1.0 s | melee | 75 | 3 | no |
| **Edvin** | makes towers better | 240 → 520 | 20% | 16–24 kinetic | 0.9 s | 220 | 95 | 1 | yes |
| **Velle** | goes anywhere, strips armour | 260 → 560 | 15% | 15–22 kinetic | 0.7 s | melee | 140 | 1 | no |

Damage rises about 8% per level. Melee reach is 60 px; speed is in px/s.

### 2.2 Lirra, the listener
| Slot | Name | Effect (rank 1 / 2 / 3) | Cooldown | Animation |
|---|---|---|---|---|
| Passive | **Counter-tone** | Machines in her range shielded by a licensed listener's rite take **half** resonance damage, not none. L10: towers in her range too. | — | Her bars ring faintly against the rite. |
| A | **Wrong Note** | Scrambles machines within 120 px of the toughest machine in range: shots miss and they move 40% slower for 3 / 4 / 5 s. Bosses: 1 s. | 14 s | Two bars struck together; cyan cores stutter lilac. |
| B | **Hearth Hum** | When an ally within 150 px drops below 60%, heals her and soldiers there for 40 / 70 / 100 over 3 s. | 12 s | Staff planted, eyes closed, a warm ring rolls out. |
| Ult | **The Stilling** | Machines in a 220 px circle freeze for 4 / 5 / 6 s and take +30% resonance damage. Troops there are slowed 30%. | 70 s | Every bar sounds at once; the selm lights in a lilac ring. Her 1.1 deed. |

- **Shines in** machine-heavy battles: 1.1 (fixed), 2.3, 4.4, 5.2.
- **Fall risk:** 4.2 The Listening House, if the Singing Seat was salvaged.

### 2.3 Orro, the cutter
| Slot | Name | Effect (rank 1 / 2 / 3) | Cooldown | Animation |
|---|---|---|---|---|
| Passive | **Set and Wait** | Standing still, he buries a charge on the path within 150 px every 6 s (max 3; 5 at L10). Stepped on: 60 explosive in 60 px. | — | He tamps a charge; his cracked lamp splits its beam over it. |
| A | **Undercut** | The ground cracks under the largest group within 180 px: 40 / 70 / 100 explosive and a 1 s stun. | 15 s | Saw slammed edge-down; a crack races along the path. |
| B | **Shoring Cut** | When 4+ enemies are near, rubble drops ahead of him, holding ground enemies 3 / 4 / 5 s (bosses 1 s). | 20 s | He saws a prop timber; the overhang drops. |
| Ult | **The Gallery Comes Down** | Target 240 px of path. After a 2 s rumble it collapses: 300 / 450 / 600 explosive, then a 40% slow for 8 s. | 90 s | Dust trickles, the beam shakes, the ground drops into grey cloud. His deed. |

- **Shines on** narrow ground maps: 2.4, 3.1, 3.2. He has no anti-air.
- **Fall risk:** 3.4 The Old Galleries, if the Blank Seats were consecrated or the guild masters pardoned.

### 2.4 Ruuna, the hunter
| Slot | Name | Effect (rank 1 / 2 / 3) | Cooldown | Animation |
|---|---|---|---|---|
| Passive | **Night Eye** | Reveals hidden enemies within 350 px for towers to shoot. L10: her whole side of the map at each wave start. | — | She lifts her eye band; revealed enemies get a frost outline. |
| A | **One Breath** | An aimed shot at the highest-HP enemy in range: 120 / 180 / 250 kinetic, ignoring 50% of armour. | 12 s | Stillness, a breath cloud, a long white flash. |
| B | **Cold Trail** | The fastest enemy in range is slowed 35% and revealed for 4 / 5 / 6 s. | 16 s | A flicked bone dart leaves a frost trail. |
| Ult | **Long Night** | She leaves the field for 8 s and fires 5 / 6 / 7 shots at the highest-HP enemies **anywhere**: 150 kinetic each, ignoring 50% of armour. | 75 s | She pulls her hood up and goes prone; the screen edges dim. |

- **Shines in** fog and flyer battles: 1.2, 2.2, 2.4, 4.4. Weak in melee.
- **Fall risk:** **none.** She never falls. She **leaves** after the first executed prisoner, and her slot shows an empty hook where her coat hung.

### 2.5 Haavo, the guard
| Slot | Name | Effect (rank 1 / 2 / 3) | Cooldown | Animation |
|---|---|---|---|---|
| Passive | **The Gate Panel** | Blocks 3 at once, and takes 25% less damage (35% at L10) from enemies he blocks. | — | The scratched Saveth crest always faces the road. |
| A | **Stand Here** | When 3+ enemies are near, all ground enemies within 140 px (ranged too) attack only him for 3 / 4 / 5 s. Not bosses. | 12 s | Shield grounded with a crash; a bellow. |
| B | **Not Twice** | When an ally within 160 px drops below 30%, he steps in front: they take 50% less damage for 4 s. | 18 / 15 / 12 s | He strides across, panel raised. |
| Ult | **Hold the Gate** | For 8 / 10 / 12 s he cannot be moved or drop below 1 HP, blocks **every** ground enemy that reaches him, and returns 20% of melee damage. | 80 s | A gold outline of the palace gate spreads across the path. His 1.3 deed. |

- **Shines on** single lanes with heavy ground waves: 1.3, 3.2, 4.1. Weak against flyers.
- **Fall risk:** 4.3 The Pass Gate, **by default**. He is safe only if the ledger was confessed *and* Mennar answered.

### 2.6 Edvin Kask, the defector
| Slot | Name | Effect (rank 1 / 2 / 3) | Cooldown | Animation |
|---|---|---|---|---|
| Passive | **Field Repair** | Towers within 200 px: +10% attack speed, and disables wear off twice as fast. L10: +15%, 260 px. | — | Amber cable-light runs from his wrist slate to each tower. |
| A | **Captured Turret** | A stripped Ordinate turret (up to 1 / 1 / 2 at once) for 12 / 15 / 18 s: 12 kinetic per 0.5 s, 200 px, hits air. | 20 s | A tripod unfolds from his back case; its blue core turns amber. |
| B | **Patch Job** | Clears disables on towers within 220 px. The busiest of them gets +40 / 55 / 70% attack speed for 6 s. | 14 s | He taps the slate on his bandaged wrist; an amber arc jumps to the tower. |
| Ult | **Turned Gun** | Click a machine to take it over for 8 / 10 / 12 s: it walks back along the path, attacking its own side. Bosses take 300 resonance instead. | 85 s | Its core snaps from cyan to amber, and it swings round. His 2.4 deed. |

- **Shines on** tower-dense maps and against convoys: 2.4, 3.3, 4.4. Weak alone in the open.
- **Fall risk:** 5.2 The Silencing Works, if the player chose to shut it down.

### 2.7 Velle, the smuggler
| Slot | Name | Effect (rank 1 / 2 / 3) | Cooldown | Animation |
|---|---|---|---|---|
| Passive | **Over the Rooftops** | Moves of 300+ px go by line over the roofs: 3× speed, untouchable. L10: first attack after landing deals double. | — | The hooked line whips out; pass-tags clink. |
| A | **Cut the Straps** | Strips 50% of armour from the most armoured enemy in range (25% on bosses) for 6 / 8 / 10 s. | 10 s | She darts past; a steel-blue plate clangs to the road. |
| B | **Pass-Tag Charge** | Sticks a charge on an enemy. After 3 s it bursts: 80 / 130 / 180 explosive in 80 px. | 18 s | A stolen pass-tag slapped on; a red blink. |
| Ult | **Through the Drains** | Click anywhere: she resurfaces there at once. Enemies within 180 px lose all armour for 5 s and take 120 explosive. | 60 / 55 / 50 s | A grate lifts; three charges pop in a ring at the target. |

- **Shines in** armoured, multi-lane battles: 4.1, 4.3, 5.3. Weak against flyers.
- **Fall risk:** 5.1 The Cordon, if Mennar's letters were burned.

---

## 3. Imrahel, the commander (5.4 only)

Played once, so each skill does one thing, with a one-line tooltip. **No levels:** every rank is full.

| HP | Armour | Damage per hit | Attack time | Range | Speed | Blocks | Respawn |
|---|---|---|---|---|---|---|---|
| 650 | 35% | 34–46 kinetic (pistol), hits air | 1.1 s | 240 | 110 | 2 | 15 s |

| Slot | Name | Tooltip | Effect | Cooldown | Animation |
|---|---|---|---|---|---|
| Passive | **Tharo's Ring** | "Those near him fight harder." | Towers and Warding soldiers within 220 px deal +15% damage; soldiers also get +20% armour. | — | The cracked ring on its cord glints when an ally in range strikes. |
| A | **Mark the Target** | "He picks the target. The towers obey." | Marks the enemy within 400 px that would cut the most seats. Every tower in range switches to it, and it takes +25% damage for 6 s. | 12 s | He points the pistol like a war-table marker; a brass pin hangs over the target. |
| B | **Learned in the Dark** | "An aimed shot at those who bless the cut." | Shoots a licensed listener, else an officer, else the highest-HP enemy: 140 kinetic, ignoring 50% of armour. It stops a listener's rite for 4 s. | 8 s | Two-handed and steady, as he learned in the Rime. |
| Ult | **Ruv Ussar, the Ember in the Dark** | "Raise the ring. Everyone still with you answers." | See below. No target needed. | 120 s | He lifts Tharo's ring into the low dawn sun, and it burns like an ember. |

**Ruv Ussar, the culmination:**
1. **The towers and soldiers:** every tower gets +35% attack speed for 12 s, and every Warding soldier is fully healed.
2. **The living Remembered** run in, act once and leave: Lirra stills the biggest machine group (5 s), Orro collapses the densest ground group (300 explosive), Ruuna fires four 200-kinetic shots, Haavo holds the path by the exit (10 s), Edvin turns the strongest machine (8 s), Velle strips all armour round the biggest group (6 s).
3. **The fallen** answer in the hum: per fallen hero, a resonance wave runs down every path for 80 damage (half on flesh), their name briefly shown in native script.
4. **Ruuna, if she left,** does not answer. Her place stays empty.

**Other rules:**
- **The Name at the Fires:** if embraced, the soldiers shout "Ruv Ussar!"; if refused, they hum and only Lirra says it, quietly. Same gameplay.
- **Askett** is never killed in battle. At 0 HP he is **broken**, and the revenge cutscene follows.
- **Imrahel cannot fall;** when downed, he respawns.

---

## 4. Progression

- **Levels 1–10,** kept across battles.
- **Skill points:** each level from 2 to 9 gives 1. That makes 8, exactly enough for 3 + 3 skill ranks and ultimate ranks 2–3.
- **Rank gates:** skill rank 2 needs L4, rank 3 needs L7; ultimate rank 2 needs L5, rank 3 needs L9.
- **Level 10** unlocks the passive's full form.
- **Free reset** in the war tent.

| Level | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| Total XP | 300 | 750 | 1,350 | 2,100 | 3,000 | 4,100 | 5,400 | 6,900 | 8,600 |

**XP sources:**
- **Combat:** 1 XP per 10 damage dealt; Lirra's healing counts.
- **A win:** Act I 150, II 250, III 350, IV 450, V 550, plus 50 per star.
- **Camp XP:** heroes who sat out get 40% of the win award, which keeps the bench alive.

**Catch-up:** a hero's level at the start of a battle is compared with the battle's **expected level**. All XP from that battle, camp XP included, gets **×2 if below, ×1 if equal, ×0.5 if above.** Hero select shows the badge.

| Battle | 1.1 | 1.2–1.3 | 2.1–2.2 | 2.3–2.4 | 3.1–3.2 | 3.3–3.4 | 4.1–4.2 | 4.3–4.4 | 5.1–5.2 | 5.3 |
|---|---|---|---|---|---|---|---|---|---|---|
| Expected | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |

**Late joiners** start **one level below** the expected level of their first battle, so catch-up applies at once. Their points are pre-spent, and can be reset.

| Hero | Lirra | Ruuna | Haavo | Edvin | Orro | Velle |
|---|---|---|---|---|---|---|
| First battle | 1.1 | 1.2 | 1.2 | 2.3 | 3.1 | 4.1 |
| Starts at | L1 | L1 | L1 | L3 | L4 | L6 |

**Returning heroes** (Lirra after 4.1, the gravely wounded) keep their level.

---

## 5. Falling in battle

### 5.1 The rule
A hero can fall **only in their fall-risk battle, and only if a story choice put them at risk.** There, **the at-risk hero is fixed** by the story. Ruuna and Imrahel never fall.

### 5.2 The red banner
An oxblood band across the top of the pre-battle screen, with the hero's sash icon:
> **ORRO MAY FALL HERE.**
> You chose to consecrate the Blank Seats, so Orro will seal the gallery by hand.
> If he is downed, he will not get up on his own. Hold the ground around him until he is carried out. The fallen do not return.

**Middle lines for the others:**
- **Lirra:** "You salvaged the Singing Seat, so only Lirra shields the chamber."
- **Haavo:** "Askett is at the gate, and Haavo will not let him through twice."
- **Velle:** "You burned Mennar's letters, so Velle opens the Cordon alone."
- **Edvin:** "You chose to shut down the Works, so Edvin goes into the control hall."

**After the third fall,** the banner reads "[NAME] MAY BE GRAVELY WOUNDED HERE" and ends "...or be out for the rest of the act."

### 5.3 Last Stand
**Triggers:** the at-risk hero is downed, or their story condition fails (table below). The hero kneels, unable to act, inside a **140 px ring** with a **20 s countdown**.
- A **rescue bar** fills while no enemy is in the ring: **8 s** with an allied soldier inside, **16 s** without. Enemies pause it; it never drains.
- **Powers help:** Call the Warding brings carriers, and Rockfall clears the ring.

**What decides it: the rescue bar must fill before the countdown ends.**
- **Saved:** the hero gets up at 30% HP and cannot fall later in that battle.
- **Not saved:** they fall, and the battle goes on without a hero.

| Hero | Story condition that also starts Last Stand | Twist |
|---|---|---|
| Orro | Downed during the 60 s sealing | If the seal completes before he is saved, he is under the rock. |
| Lirra | An enemy reaches the seat chamber | The ring forms at the chamber door. |
| Haavo | Gate below 50% while Askett is on the field | The bar cannot fill while Askett is in the ring. |
| Velle | The Cordon gate closes before the quarter rises | The ring forms at the gate. |
| Edvin | The control hall is breached before shutdown | Finishing the shutdown does not save him. |

### 5.4 The cap
- **At most 3 Remembered fall per campaign.**
- After that, failing Last Stand means **gravely wounded: out for the rest of the act**.

### 5.5 When a hero falls
- **In battle:** one held note. The hero bows their head and the sash slips to the ground; the portrait becomes a folded sash.
- **When a fall is final (decided 14 Dec 2026):** by default the results screen offers "Replay the battle to try to save them", and the fall is committed only when the player presses **Continue**. An optional **Ironman** setting (chosen at campaign start) saves the fall instantly; restarting cannot undo it.
- **Results screen:** *"Orro fell at the Old Galleries."*
- **Next interlude, the Giving:** two panels. The sash is given to the stone with them, and a namesinger sings the name. UI copy: **"Orro is kept."** At every later Hearing, the fallen names are spoken into the hum first.
- **Book of the Kept:** their page gains a sash ribbon, with where they fell, their deed and their last line.
- **Hero select:** their slot becomes an empty stone seat holding the folded sash.
- **XP:** half their total XP is shared among the living Remembered, without catch-up: "What they taught us."

---

## 6. Hero select screen

Each slot shows portrait, level, catch-up badge, one line and the **name-sash**: bone white, name in dark native script, a small **deed mark** at its tail. **Not yet Heard:** bare shoulder. **At risk:** red edge.

| Hero | Portrait pose | One-line description | Deed mark | Heard after |
|---|---|---|---|---|
| **Lirra** | Staff upright, a tuning bar lifted to her ear; the bars glint like blades. | "Her tones scramble machines and steady the wounded." | A walker frozen mid-step | 1.1 |
| **Orro** | Crouched over a charge, the split lamp beam cutting the frame. | "Set him at a narrow place and the ground turns against them." | A broken arch | 3.4 |
| **Ruuna** | Lean profile, rifle along her arm, eye band lifted, breath frosting. | "She finds what hides, and kills what matters, from far away." | A folded map | 1.2 |
| **Haavo** | Front-on behind the scratched gate panel, chin down. | "Nothing passes him. He has done this before." | A gate, one door shut | 1.3 |
| **Edvin** | Slate in his bandaged hand, a rewired turret at his feet. | "He turns the Ordinate's machines, and makes your towers fire faster." | A gun turned backwards | 2.4 |
| **Velle** | Mid-swing on the hooked line, coat flaring, pass-tags mid-clink. | "Goes anywhere in a moment, and leaves their armour behind." | A line of small figures | 4.1 |
| **Imrahel** *(5.4, locked)* | Facing the gate, the cracked ring raised on its cord. | "The commander takes the field himself." | **No sash:** listeners choose the Remembered, and he has no say. | — |

---

## 7. What other docs must match

- **01 Towers:** wardens and Warding troops count as allied soldiers; towers can be **jammed** (01 and 02 term); Rockfall clears a Last Stand ring.
- **02 Enemies:** hidden and tower-disabling enemies; Lirra's exception to the rite; Askett "broken", never killed, in 5.4.
- **04 Campaign:** at-risk heroes fixed; a hero post per map; falls commit on Continue (Ironman: instantly); catch-up badges; Giving panels in interludes.
