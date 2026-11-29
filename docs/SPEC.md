# Chocobos Reborn — spec

Gameplay inventory. Implement from this file and the JUnit tests. Everything is
FF7-authentic where FF7 defines it; Chocobos Reborn lore fills the gaps. Nothing is
taken from other chocobo mods — items, art, names and mechanics are FF7's or ours.

(Rebuilt 2026-09-16 from the code and README after the original file was lost to
another session's `docs/` rewrite; sections after "Riding" are reconstructed.)

## Colors

FF7 terrain rules: Green crosses mountains, Blue crosses rivers, Black both, Gold
everything (mountains, any water, fire) and Gold flies. White, Purple (End) and
Flame (Nether) are ours; Pink / Red and the saucer dyes were removed 2026-09-16.

| Color | Tribe | Land | Water | HP | Terrain / extra |
|---|---|---|---|---|---|
| Yellow | wild pad-runner | 20 | 10 | 30 | — |
| Green | Sprout / mountain | 27 | 10 | 30 | climbs, step 2 |
| Blue | Stone / river | 27 | 50 | 30 | walks on shallow water (≤ 3 deep), rider water breathing |
| White | Clock-pattern echo (missed Black roll) | 35 | 45 | 40 | climbs + shallow water |
| Black | Claw | 40 | 20 | 40 | climbs + shallow water, rider night vision |
| Gold | Spindle | 50 | 45 | 50 | climbs, any water (ocean), flies (air 80, ~1.5x ground pace; sprint dives), fire immune, slow self-heal, rider water breathing + night vision |
| Purple ("End Chocobo") | Void / End islands | 45 | 40 | 50 | end-stone flecked; climbs, any water, rider water breathing + slow falling (no flight) |
| Flame ("Nether Chocobo") | Spark / Ember Wastes (Nether) | 40 | 10 | 50 | red with lava mottling; fire immune, walks on lava, rider fire resistance |

Speeds are ×100 (0.20 land for Yellow). Purple spawns wild on end stone in the
End's outer biomes (`chocobo_end` biome modifier, `checkSpawn`) and breeds true by
inheritance (a Purple parent passes Purple half the time; no nut changes it).
`ChocoboColor` holds the table; `deepWater()` / `lavaWalk()` / `climb()` /
`waterWalk()` / `fly()` drive `ChocoboEntity.canStandOnFluid` / `onClimbable` /
`travel`.

## Size

Adult 3.25 m to the crest, hitbox 1.75 × 3.25, seat 1.92 m and 0.36 m behind centre, on the saddled mesh's seat (the mesh is authored
at 2.25 and scaled by `ADULT_H / mesh height` in the renderer). Chicobo stages at
25 / 50 / 75 % of player height (`ChocoboEntity.getAgeScale`), same mesh scaled.
Saddled birds render the second mesh `chocobo_saddled` (saddle, bridle, reins
baked in).

## Grades and wild spawn

`ChocoboGrade`: Poor, Average, Good, Great, Wonderful. Wild yellows roll a grade at
spawn (`ChocoboEntity.WildGrade.roll`): on ordinary ground Great is the best; only
birds that spawn on snow or ice (cold pads) can roll Wonderful (~12 %).
`neoforge:add_spawns` in all Overworld biomes, heavier in cold biomes, Flame in
the Nether. Chocobo Lure: tempt goal + glowing on wild birds within 32 blocks of a
holder.

## Taming

A Gysahl Green handed to a wild bird tames it with a 1-in-3 chance per feed
(`mobInteract`). Tame birds say "kweh"; wild or hurt birds "wark".

Commands (`ChocoboEntity.Command`, synced for the screen): **Follow** (vanilla follow-owner;
the only birds `RaceManager.bringBirds` takes to and from the Square), **Stay** (vanilla
ordered-to-sit) and **Wander** (no follow; strolls within `WANDER_RANGE` 24 blocks of where
it was told, and leading or riding it moves that spot). Set from tabs on the equipment
screen (`ChocoboInventoryMenu.clickMenuButton`, button id = ordinal) or a plain right-click,
which switches Stay on and off and goes back to Follow or Wander, whichever was set. Each
order plays its own kweh (`kweh_follow` / `kweh_stay` / `kweh_wander`) with an action-bar line.

## Greens (FF7 training)

`ChocoboGreen`: Gysahl, Krakka, Tantal, Pahsana, Curiel, Mimett, Reagan, Sylkis.
Each feed adds speed / stamina / intelligence / cooperation points (0–100) until
the bird is sated on that green (per-green satiety: 40 / 40 / 40 / 30 / 30 / 24 /
16 / 12 feeds). Speed training raises mounted speed up to +35 %, stamina training
adds to max stamina, intelligence makes dashes cheaper; total training also lifts
the effective grade one step per 120 points (`gradeFromTraining`).

Feeding (any green, owned bird): +stat points, +20 stamina, heals 3 if hurt, a
chicobo grows faster (vanilla `ageUp`), and the owner sees an action-bar line with
the bird's totals and feeds left. Owned training feeds wait 5 minutes
(`TRAIN_COOLDOWN_TICKS` 6000) between greens; satiety is a second gate (one feed
of each kind back per in-game day). Creative/instabuild skips the wait. Wild
Gysahl tames do not start the clock. Gysahl alone also heals a wild-tame bird 5
and tames.

## Nuts (FF7 mating)

`ChocoboNut`: Pepio, Luchile, Saraha, Lasan, Pram, Porov, Carob, Zeio. A nut fed to
an owned adult puts it in love; both parents need a nut and opposite sexes
(`canMate`). Chicobo colour: `Ff7Line` / `BreedRules` / `BreedingOdds`:

1. Two Good-or-better Yellows + Carob → Green or Blue (50/50).
2. Green + Blue + Carob, both Great or better → Black on a hit, White on a miss.
3. Wonderful Black + Wonderful Yellow + Zeio → Gold on a hit. Gold never without Zeio;
   Gold without Zeio passes on Yellow.

**Race wins are required (FF7), counted per class.** Each stage counts only the ranked
first places the parents won in its class (`BreedRules.stageClass`): Green / Blue
Class C, Black Class B, Gold Class A. A win counts for the class the bird is in when it
wins (`ChocoboEntity.recordFirstPlace`, the same win that earns promotion points; the
promoting win counts for the class it leaves); below-class, unranked and duel wins never
reach it, and Class S wins count toward no stage. `ChocoboEntity.winsInClass` (synced,
saved as `WinsByClass` {C, B, A}); lifetime `raceWins` is kept as before.
`BreedingOdds.minWinsEach(class)` = ceil(5 x bar / 36) per parent: C 5, B 8, A 10, or
the roll is impossible. `BreedingOdds.chance(winsA, winsB, minEach, guarantee)` then
climbs from 25 % at 2 x minEach to certain at `guaranteeWins(class)` = 2 x ceil(8 x
bar / 36) combined: C 16, B 24, A 32 (8 per parent in Class C is one sprint short of
promotion). The bases (`BASE_WINS_EACH` 5, `BASE_GUARANTEE_EACH` 8, `REFERENCE_BAR` =
Class C's 36) live in `BreedingOdds`. Handing a Carob or Zeio to a bird that lacks the
wins shows `chocobosreborn.nut.needs_wins` with the class and its wins there. Save
format 5 shares an older bird's lifetime wins over the classes it has reached, lowest
first, capped at C 9 / B 14 / A 18 (`RaceScoring.migratedWinsByClass`), the rest to its
current class; old ledger records convert the same way. A missed roll inherits a parent's
colour at random, except Green + Blue + Carob with the wins and grades, which hatches White on a
miss. A Green + Blue pair short of the wins or below Great changes nothing: a parent's colour, as for any
other pair (`BreedingOdds.qualifies`, `Ff7Line.resolve`).

Chicobo born grade = parents' born-grade average (+1 with Zeio). Born stats (`BreedGenes`):
each parent offers its blood (born stat + a tenth of its greens, `blood`); the chicobo lands
between the two (`childGene`: a lean toward the middle, a -12..+12 wobble, lifted to its
grade floor), plus the nut's gift (tier 1 Pepio .. 6 Porov, 7 Carob, 8 Zeio, to speed and
stamina; half, rounded down, to intelligence and cooperation). One chicobo in eight sparks one
stat (+5, leaning toward the stronger parent); a born stat above 96 needs that spark and both
parents offering 85 or more. Chicobo sex random; grows through three stages.

**Old saves.** `ChocoboEntity.SAVE_FORMAT` 5. A bird converts once on load
(`RaceScoring.convertedClassPoints`): before format 2, old first-place marks become points
of nine (1 -> 3, 2 -> 6, Class S -> 9) and a bird with no born stats rolls a wild bloodline
from its birth grade; before format 3, points of nine are rescaled x4 onto the 36 ladder
(Class S -> 36); before format 4, points of 36 scale to the per-class bar (C 36 / B 54 /
A 72); before format 5, lifetime wins are shared out per class
(`RaceScoring.migratedWinsByClass`, see Nuts). The almanac ledger rescales a record saved
without the current `Ladder` mark and shares out the wins of one saved without `WinsByClass`.

## Riding

`getControllingPassenger` = the rider when saddled. The rider fights from the saddle:
the bird is not pickable for its driver and ignores damage from its passengers. Dash = sprint (stamina drains
server-side in `tickRidden`), recover when cruising or standing. Jump key = hop,
or flap on Gold (look up while moving to climb; sprint key = dive at the same rate;
no dash while airborne).
Water walkers stand on water (`canStandOnFluid`, shallow unless `deepWater`),
climbers climb walls (`onClimbable`), Flame stands on lava. Sneak submerges a water
bird; sneak-dismount only on solid ground (fliers stay mounted in the air, water-walkers
on water). The bird is not pickable for its driver unless sneaking, so clicks reach
blocks. Sneak with an empty hand opens equipment. Flight: `getFlyingSpeed` + `travel`
(hold / climb / dive / flap).

## Whiskerwind (Chocobo Square)

Own dimension `chocobosreborn:square`: a void world. `SquareBuilder`, `VillagePlan` and
`VillageDistrict` lay the village on an organic sky island of radius 69 centred at (0,-72)
(`PADDOCK_VERSION` 14 rebuilds; every position is in `VillageLayout`): plaza and arrival
medallion, chocobo fountain with a little gold saucer at the statue's feet, market stalls,
eight cottages, the inn and bell tower, stable yard, windmill, race hall, the race arch
with the overlook over the void, the winners' board, the ranch, the nest barn and chicobo
nursery, the jockey lounge, a pond with a dock, an orchard, a gysahl bed by Sage Wynn,
signposts, and a shrine islet. Ten townsfolk (`TownRole.RESIDENT_*`, `TownRoutineGoal`)
keep a day (home, work, the fountain, the inn) and line the overlook to cheer when a heat
is called; the inn bell rings the calls and the start (`TownLife`). Each course is its own circuit island built on first use at
`RaceTrack.centerX/Z()`: one row per class (z 700 + 900 per class), courses 0-5 in columns
x = (column - 2.5) x 820, course 6 and up alternating west / east of them (`RaceTrack.columnOf`),
room for `MAX_COURSES_PER_CLASS` (12) a class, islands up to `MAX_ISLAND_RADIUS` (385). The dimension is a true void (`the_void` biome, no layers), natural
spawns are cancelled (`RaceManager.onFinalizeSpawn`), blocks cannot be broken or placed by
players (`onBreak` / `onPlace`, creative operators excepted), and untamable town birds
(`ChocoboEntity.townBird`) live in three patches: the ranch flock, a saddled pair in the
stable yard and chicobos in the nursery that never grow. Nothing there hurts anyone: race birds and
town birds are invulnerable (`ChocoboEntity.isInvulnerableTo`) and so is a visiting player
(`RaceManager.onInvulnerabilityCheck`, anything short of `BYPASSES_INVULNERABILITY`), a
burning rider is put out, and a visitor who goes over the edge is set down in the paddock
(`RaceScoring.squareVisitorFallRescue`; a racer below y 50 is put back on the road by the
session). Music: the village theme loops in Whiskerwind, the course loop
during a heat (`client/RaceMusic`). Sky: `client/SquareSky`, the Tribal Power day / night
panoramas over the void with a real day cycle.

Entry: the Chocobo Pocketwatch (`ChocoboPocketwatchItem`: riding an owned saddled
bird it comes too; on foot `enterSquareOnFoot`), or the Farmhand / Esther in the
Overworld (foot or saddle); owned awake birds within 16 blocks follow
(`RaceManager.bringBirds`). Return gate, Esther on foot, or the pocketwatch send you
home (birds follow again).

Courses (`RaceTrack`, `TrackSpline`): twelve per class, six sprints and six grands prix (every count derives from the table: `ofClass`, `sprintsOf`, `grandsPrixOf`).
Sprint or grand prix is the lap count alone (`isSprint` = 1 lap, `isGrandPrix` = 3-5 laps).
Points by distance (`RaceScoring.winPoints`, `RaceTrack.winPoints`): a ranked win is worth
round(4 x heat length / the class's shortest sprint), so every sprint is 4 and a grand prix
scores by its heat; the first-place purse is the class base (6 / 12 / 24 / 48) x points / 4. Sprints are one long lap
(1150-1620 blocks, >= 120 s at 9 b/s, longer up the classes); grands prix are 3, 4 or 5
laps of a short circuit (298-610 blocks, the most laps on the shortest lap), a heat
1.17-1.44x the class's shortest sprint, so 5 or 6 points. Since the swap, courses 0-2 of each class are grands prix (5 / 4 / 3 laps) and 3-5
sprints; courses 6-8 are the new sprints and 9-11 the new grands prix (5 / 4 / 3). Kart style: a `Shape` template (straights, sweepers, hairpins, chicanes, hills) as a closed
spline scaled to the lap length, dressed in a `Theme` (four per class: meadow /
orchard / shore / farmland, canyon / river / snow / savanna, cavern / jungle / nether /
mushroom, skyway / keep / end / deep dark; the fourth of each arrived with the 48-course
plan)
with striped corner kerbs, rails, a chequered start line and painted grid under the
gantry, a yellow arrow just past it, warning posts before terrain, margins of themed
decoration and an infield grandstand on the start straight where the crowd
(`RaceSession.spawnFans`) stands.
Features across the direct line: BOOST strips (every class; `boost_pad` block, +55%
for 50 ticks; five on a sprint's long lap, three on a grand prix's short one, each on a corner exit), WATER
(river birds walk it), RIDGE (3-5 blocks; climbers go over), LAVA (Nether bird and
Gold), MUD bogs (everyone -55%), each terrain feature with a detour road outside
(since 1.1.9 a bird on the direct line of a feature it suits runs x1.3 there, x1.4 on a
ridge top, `RaceScoring.suitedPace`; a racing climber goes up its ridge face at 2.4 blocks a
tick, lands on top and keeps its pace through the air; `ShortcutGameTests` holds every water,
ridge and lava feature on every course to a gain over its detour)
(`DETOUR_INNER..DETOUR_OUTER`). C boosts only, B one terrain feature, A two (A_INFERNO three) plus a bog,
S three or four. Where a feature sits decides what a colour is worth, so the spans are
placed, not free-hand: `RaceTrack.detourCost` measures the blocks a detour-taker gives
away (swing out, round, swing back) and every feature sits on a level stretch of a bend
that puts that near `detourTarget()` (2 % of a lap, 13-28 blocks), spread round the lap,
clear of the bunched field off the grid, with the bog always the cheapest thing to go
round. `CourseBalanceTest` and `CourseIslandTest` hold it. Lap progress is the nearest centre-line sample, so
both routes credit progress; `RacerGoal` lifts for hairpins, takes the detour when
its bird does not suit the feature (C birds sometimes blunder into bogs), lines up for a
boost strip's lane (`RacerProfile.boostAim`), passes on the side with room, parks off the
line once finished, and spends its own bird's stamina bar (`RacerProfile.wantsDash`: never
into the lock, a final push, no look at the player).
`RaceCourseLayout` stamps the island, features, detours, stand and lists chunks;
`RaceSession` force-loads them for the heat. `CourseMapDumpTest` draws every course to
`build/track_maps/`.

Racer contact, kart bumps (`RacerContact`): racers are solid to each other during a heat, and any bird a
player rides is solid outside one (a ridden bird is a vehicle, which vanilla never pushes);
(vanilla pushing stays off). Birds touch when their centres are under 1.6 blocks apart and
within 1.5 in height. Running into a bird's tail (it sits in the 50-degree cone ahead) bounces
the rear bird back and costs it 10 % + half the closing speed of its pace, capped at 25 %,
fading out over 15 ticks; the bird in front only gets a nudge on along its own line (at most
0.06 blocks a tick). Side by side, both push themselves apart square to their heading
(0.12 + 0.6 x the closing speed, plus a push out of any overlap) and both keep their pace.
Head-on, both take the rear-end. Weight 1, +0.5 dashing, +0.5 on a boost pad: every effect
scales with 2 x other / (self + other). A tick's shove is capped at 0.45 blocks a tick, never
carries a bird past lane 4.5 (half a block inside the rail), and off the road band (a detour or
connector) there is no sideways shove. Solid means racing, not held and not a ghost: birds on the
grid and during a set-back hold, finished AI parking in lane -3.5, finished or forfeited riders,
and a set-back bird for 2 s after its hold and until it is clear of everyone go through the
field. Each bird is resolved by the side that simulates it: the server for AI birds, the driving
client for a rider's own bird (it leads the remote birds by its round trip plus the lerp,
`RacerContact.leadTicks`).

A rider's own bird is the rider's to move (`RiderAuthority`): the server takes each move the
rider's client sends unless it is impossible (over the speed bank, a step over 10 blocks, through
a wall, or ending inside a block) and replays it only for its side effects, so a disagreement
about a step edge is no longer a snap back. When the server moves a ridden bird (a set-back, the
grid), it numbers the move and drops the rider's moves sent from the old place until the client
answers. The other racers are drawn from tick-stamped frames the server sends every tick, one
batched packet per player (`RaceFrameSender`), played back a short adaptive delay behind
(`PlayoutClock`, `FrameBuffer`); `-Dchocobosreborn.framePlayback=false` on either side goes back to
vanilla's lerp and `-Dchocobosreborn.vanillaRiderMovement=true` to vanilla's move checks. Every
set-back writes a `Race rescue:` line to the server log with its reason, and a client logs
`Race frames stalled` when the frames stop for over 250 ms mid-race.

The AI goes round a bird ahead in its lane on the side with room
(both sides boxed in: it matches the pace ahead), keeps clear of a bird alongside, and a leader
may drift up to a block (x skill) to cover the inside from a chaser, once, then not again for
4 s. Skill is the profile's line hold: a C bird reacts late and misses the bird ahead about one
time in three; S birds and the rivals race clean.

Ranked heats run on a timetable (`HeatSchedule`): one per class on every five-minute
mark of game time (entrants see the timer on the action bar; a title announces the
transport, a settle period and a five-second title countdown precede GO). The first rider to see Esther picks the course
(`CourseSelectScreen`, `RacePayloads`); later riders of that class or higher join, each taking
an AI racer's stall (six in all). Esther announces to the whole Square at two minutes
and one minute and counts the last ten seconds; riders not in the saddle at the mark
are dropped. The field is filled with AI (`RacerProfile` by class, driven by
`RacerMoveControl` at rider scale, each with a kin jockey in the saddle; in two ranked
heats in three (`RaceClass.RIVAL_CHANCE`, rolled when the heat is posted and saved with it; a stake on a
rival who sits out goes back) a named pair: Risika and Ahmi in C, Teiyo (Black) and
Jolo (Blue in B, White in A, Gold in S) from B, paced off the best rider's own bird, land
speed included, by `RaceScoring.rivalPaceAbs`; field birds run their class's land speed and
keep a quarter of their colour's edge, `RaceScoring.fieldLandSpeed`; the ladder is simulated
in `RaceSimTest`); promotion takes 36 points in C, 54 in B, and 72 in A, with no demotion; prizes GP + greens / nuts for a finished
course. Rook takes bets only for ranked heats. A rider’s waiting stake follows their entry; a spectator’s
waiting stake attaches to the next ranked grid while they are in Whiskerwind. Pending stakes are
stored in player data and can be cancelled by sneak-clicking Rook. Active stakes are recorded in
Square data for crash refunds. Rook never pays more than
the purse (`RaceScoring.maxStake` = purse / odds, at most 16; a pending stake over the heat's cap is handed back
when it attaches), a lost bet pays nothing, and only a heat nobody at all finished scratches
(`scratchRefundsLeftoverBets`). On graceful server stop, a still-running rider’s own stake is
refunded. No racing in armour.

Duels: Sable (`TownRole.DUEL`, `DuelDesk`): a rider posts a challenge (course of their
class + 0..32 GP stake capped at the course purse, taken up front); the next rider on a saddled bird accepts;
`RaceSession` with the two riders alone on the centre stalls (no AI field), unranked;
the winner takes the pot and no purse is paid (two riders would always place first and second).

Trading: Pell (`TownRole.BROKER`, `TradeDesk`): ride an owned bird up and click to
offer (sneak = gift); the next rider's offer swaps owners; a player on foot claims a
gift.

Stalls (`RaceShops`, `TownRole`): Sage Wynn greens, Bilo nuts, Tack saddles + lures,
the Fair (Almanac, Pocketwatch, fireworks, leads), Marl GP Exchange. Fans wave during
heats. Music: `client/RaceMusic`. Advancements `square`, `first_place`, `class_s`
from `SquareAdvancements`.

## Equipment

`ChocoboEntity` container: saddle, armour, saddlebags + 15 bag slots
(`ChocoboInventoryMenu` / `ChocoboInventoryScreen`; sneak + empty hand or the
inventory key while riding). Armour (`ChocoboArmorItem`): leather 3, iron 5,
diamond 11, netherite 13 armour points; iron and diamond have their own meshes
(`chocobo_armor_*`), netherite shows diamond's, leather none (gold was dropped: its
plating bled the breed colour). Armoured birds cannot
race. Saddlebags (`SaddlebagsItem`): 15 slots, come off only when empty, named on an
anvil. Everything drops on death.

## Chocobo Farm

Jigsaw structure `chocobosreborn:chocobo_farm` (`tools/write_farm_structure.py`):
barn, paddock with two wild yellows, gysahl patch, a Stablehand (Gysahl + seeds
stall) and a Farmhand at the gate who sends you to the Square on foot or saddled.
Biome tag `has_structure/chocobo_farm`: plains, sunflower plains, meadow, savannas,
cherry grove; `random_spread` 34/12.

## Advancements

root, tame (Wark!), ride, hatch, green_or_blue, black, gold, lure, farm from
vanilla triggers; square / first_place / class_s impossible-triggers awarded in
code (`tools/write_datapack.py`).

## Items

8 greens, 8 nuts, Gysahl seeds (crop `gysahl_green`), Chocobo Lure, GP, Chocobo
Saddle, Chocobo Almanac (illustrated guide + "My Chocobos" ledger pages with rename,
`ledger/`), Chocobo Pocketwatch (Whiskerwind and back), Chocobo Whistle (calls Follow birds
from any distance or dimension, `race/ChocoboWhistle`), four Chocobo Armors, Saddlebags,
Square Gate and Boost Pad blocks (Square-internal, no recipe), Wild Gysahl (placed by other mods' worldgen,
none by this mod), spawn eggs (8 colours + kin). Loot: seeds from grass (global loot
modifier); the gysahl crop drops only Gysahl and seeds. Nothing else in the wild: every
other green and every nut is Whiskerwind stock or a race prize. Tooltips
`chocobosreborn.tip.*`.

## Assets

Bird: `tools/fresh_ship.py` (see HANDOFF.md), meshes `chocobo`, `chocobo_saddled`,
`chocobo_armor_iron`, `chocobo_armor_diamond`, eight breed atlases each
(`tools/repaint_atlases.py` re-derives them; End / Nether show feathers carry the
vanilla end stone / lava textures inside `art/masks`). Kin: Tribal Power skins. Calls:
synthesised (`tools/wark_candidates.py`). Music: Ahmi's Suno tracks. Items, blocks and the almanac GUI:
`tools/pixel_items.py` (`meshy_icons.py` is legacy and refuses to run without `--legacy`).
