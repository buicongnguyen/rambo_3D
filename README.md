# RAMBO 3D — Operation Nightfall

**Play:** https://buicongnguyen.github.io/rambo_3D/

A three.js / Blender solo action game with seven stages, three levels per stage, eleven weapons, and playable motorcycles, jeeps and tanks. The first operation uses a compact 44 × 69 m map, with 12 soldiers and two relay guards on Normal. Start with a rifle and four arcing frag grenades; secure the relay and extract without needing to clear every patrol. Equipment and enemy density expand across the first three missions. Later stages begin with a 164 m zigzag approach, followed by a 202 m O loop with a choice of two arms or a 301 m U expedition, then a 372 m S or mirrored S finale (including 45-degree variants). Square maps measure 136 × 136 metres, or 196 × 196 metres for diagonal S routes. Small destructible trees divide the road arms; all routes remain tank-accessible. Approach the relay to secure it automatically, on foot or in a vehicle. Response guards walk out of nearby Blender-authored barracks in staggered waves. Clear the counterattack and follow the tactical map to extraction; once the relay response is defeated, eliminating the last hostile brings Vale to your position. See [relay houses and automatic securing](docs/RELAY_HOUSES.md). Level three of each stage ends with command bosses: helicopters, climbing spiders, laser tanks, four-gun humanoids, rocket-and-gun humanoids or twin-launcher missile trucks. Existing bosses also have an independent light gun. The last two stages are harder. The IRON SOVEREIGN six-legged walker joins the stage 6 and 7 finales (Normal and above), and the SKY WRAITH attack helicopter leads stage 7.

The chapter outline, mission rules and playtest results are in the [campaign story and logic plan](docs/CAMPAIGN_STORY_AND_LOGIC.md).

## Rescue squad and recovered treasure

Approach cyan prison doors to free soldiers automatically. About half the cells hold women prisoners, recognisable by an auburn braid and an ivory tunic. Once freed, a woman fights as a commando with a ponytail and the same cyan marks, and the save remembers which allies are women. Up to three allies follow you. They engage any enemy they can see within 18 m on their own and otherwise cover your line of fire, using their own ammunition. They wear cyan identification marks. They travel with your vehicle and return on later missions after extraction. Rescue stops are optional and allies are protected support, keeping the arcade mission simple.

The opening has an early M249 cache with 60 bonus rounds. Collect banknotes (10 credits), gold (25) and rescue diamonds (75). Each successful mission is graded with up to three stars: complete it, meet the route’s par time or free a prisoner, and finish with at least 50% health. Every star banks 10 bonus credits. The debrief itemises banknotes, gold and diamonds before banking, and each level keeps its best grade on the stage cards. The briefing quartermaster sells three permanent Field Kit ranks, each giving +10 starting shield and +1 frag per mission, for 100 / 200 / 300 credits. It also sells one-mission weapon supply drops: shotgun 40, M249 70, grenade launcher 90, anti-armor missile 120 and laser 180 credits. These are delivered at every deployment until a mission is won. Enemies still drop a package one time in three. Half of those drops are olive ammo boxes with a brass belt, a third are shields and a sixth are medical kits. An ammo box refills a special weapon and also restocks a boarded jeep (+10 rounds) or tank (+4 shells). Difficulty-scaled special-ammo rewards are unchanged. See the [rescue design, balance and verification plan](docs/RESCUE_SQUAD_PLAN.md).

## Wardrobe, light and air

Pick Ghost's body in the quartermaster's Wardrobe: the commando or the commando woman. Six outfits unlock with campaign stars and only change your look: sailor (3 stars), pirate captain (6), sun knight (12), áo dài with nón lá (18), golden star (27) and battle robot (40). Unlocks are kept when you start a new campaign. The outfits are built in Blender for this rig (`art/build_disguises.py`), and `disguises.glb` loads only when an outfit is worn. On phones, the 2.5D renderer loads only the sprite sheet of the look you wear.

Each stage starts in daylight at level 1 and reaches dusk by its finale. The last finale, Mire Crossing, is fought at night by moonlight, with a light on the hero. Each biome also has its own motes in the air: snow, embers, blowing sand, pollen, city dust, tremor dust or fireflies. The plan and evaluation behind this are in [the November 2026 AAA plan](docs/AAA_PLAN_2026_11.md).

## Campaign

| Stage          | Terrain and combat                                                               |
| -------------- | -------------------------------------------------------------------------------- |
| White Horizon  | Broad ice patches, sliding momentum and snow-covered pine trees                  |
| Cinderfall     | Erupting volcano: every 9 s, two falling rocks with 3 s warning rings hurt either side |
| Dune Lifeline  | Sand traps reduce movement to one quarter speed                                  |
| Canopy Hold    | Dense jungle with destructible trees and explosive fuel drums                    |
| Citadel Dawn   | Buildings, barricades, flanking streets and extra patrols                        |
| Faultline Zero | Periodic dust plumes and 1–2-second earthquake freezes for ground enemies        |
| Mire Crossing  | Muddy water holes gradually sink and slow the player; move out to recover        |

Tap a stage card in the briefing, or continue your saved level. Changing stages starts at that stage's first level when you deploy; credits, Field Kit ranks and rescued allies carry over, while per-level upgrades restart. Re-selecting your current stage keeps your saved level. Each completed level offers an upgrade. Campaign progress saves between levels, not during combat. Old three-mission saves migrate to the expanded campaign start while keeping the best score.

| Difficulty | Base health | Soldiers | Bosses in each stage finale | How soldiers fight |
| ---------- | ----------: | -------: | --------------------------: | ------------------ |
| Easy       |         230 |       1× |                           1 | Slow gunner reactions (1.1 s), loose aim, slower fire, no callouts or flanking |
| Normal     |         150 |       1× |                           1 | Call out your position within 6 m; 20% of riflemen flank from stage 3 |
| Hard       |         150 |       2× |                           2 | Lead half your movement, 10 m callouts, 35% flank, faster fire |
| Crazy      |         150 |       4× |                           4 | Lead three quarters of your movement, 14 m callouts, half flank, fastest fire |

Every shot still shows its 0.6 s warning ring on every difficulty. Leading is capped at 6 m, so changing direction always beats it.

From stage 3, pushing down the road triggers an ambush halfway to the relay. A squad bursts in from both flanks at least 22 m ahead, with a radio warning. From stage 5 there are two ambushes, at about a third and two thirds of the way. Squad size follows the difficulty soldier multiplier.

The simulation runs at a fixed 60 Hz. On 120/144 Hz displays every frame is drawn between the last two simulation steps, so movement stays smooth instead of stepping.

After the opening raid (12 soldiers) and second mission (24 soldiers plus one tank), then the first finale (64 soldiers plus two tanks), patrols contain four times the original infantry population: 96–128 soldiers per normal stage level, with 32 additional soldiers in city levels. Regular enemy tanks add 3–5 more targets. Hard doubles these populations and Crazy quadruples them (640 soldiers plus 20 tanks in the city finale). Infantry fire two-round spreads; regular tanks combine heavy rockets and a light gun. The tactical balance pass gives the rifle 28 damage and M249 10 damage at 30 rounds/s; rockets and laser retain their heavy-target role. Difficulty also scales relay reinforcements. Every finale boss must be destroyed before extraction opens. Command bosses expose weak points during their downtime, taking 1.5× damage while landed or resting, while their guns cool, while the laser vents or while launchers reload. Below half health they enrage and attack 30% faster; the boss bar glows gold when a weak point is exposed and red when enraged.

The late-stage bosses are adapted from Steel Front and scaled to this game's 150 HP commando:

- **SKY WRAITH:** circles you at 13 m and alternates two attacks.
  - A three-ring ROCKET RAIN: 30 damage, 2 s warning.
  - A GUN RUN: seven small rings burst in sequence down a line through your position, 14 damage each. Step sideways to escape.
  - It then hovers low for 2.6 s, exposed.
- **IRON SOVEREIGN:** locks three aim lines for 0.9 s, then fires one 16-damage shell down each. Every third volley it overheats and opens its vents for 2.4 s, exposing its core. If you fall after securing the relay, **RETRY FROM RELAY** restarts at the relay with your health, ammunition, treasure, rescued allies and cleared patrols restored, and the counterattack begins again.

## Controls

| Input              | Action                                 |
| ------------------ | -------------------------------------- |
| WASD / arrows      | Move or drive                          |
| Mouse + left click | Aim and fire                           |
| Hold Space         | Assisted aim and fire                  |
| Hold B / BLAST     | Aim and fire at a safe explosive store |
| Shift while moving | Dodge                                  |
| E                  | Interact, board or exit                |
| R                  | Reload                                 |
| Q / SWAP WEAPON    | Cycle collected weapons / tank cannon  |
| F / TURBO          | Fire two weapons together for 3s       |
| Escape             | Pause / resume                         |

Mobile has a Tank-style analog movement joystick (drag gently to walk, farther to run; release to stop), a PAUSE button and round, icon-labelled action buttons. A large FIRE button sits in the corner, with RELOAD, DODGE and SWAP on an inner arc and TURBO, BLAST and USE (board, exit or use) on an outer arc. Every control meets the 44 px touch target, and none overlaps another control or a HUD panel. Motorcycles use your own weapons. Jeeps (mounted shotgun) and tanks (1,680 armor, 16 explosive cannon shells) add their mounted gun to your collected weapons: Q / SWAP WEAPON cycles mounted gun → collected weapons → mounted gun. Boarding, picking up weapons or ammunition, and running dry always switch to the strongest weapon that still has ammunition, mounted or carried. Limited grenades are never auto-equipped while a gun has ammunition. Personal magazines/reserves and mounted ammunition remain separate across swaps and exits; shells cannot be reloaded, and an empty mounted gun falls back to a personal weapon. Relays and prison rescues activate automatically in vehicles too. Exit your vehicle to extract. Moving tanks and jeeps crush infantry, with the normal fall/fade and score; stationary contact and soldiers behind solid cover do not award kills. Armored enemies and bosses cannot be run over.

The motorcycle, jeep and tank appear in guarded roadside bays around 13%, 40% and 67% of the route. Sniper, rocket and laser caches also have nearby defenders drawn from the existing patrol quota. Small multi-hit trees replace rock and concrete barriers in both graphics modes; destroy them to open shortcuts. Buildings still block movement and gunfire. Long, indestructible concrete walls enclose all four map edges in every level. Tanks crush small trees at half movement speed until their hull clears the tree footprint, then recover normal speed; bikes and jeeps must shoot through or go around. Nearby BOARD / EXIT / objective hints appear for one second, while E and the mobile USE / EXIT button remain available. From the first finale onward, each deployment scatters nine purple weapon crates, six green medical crates and five blue shield crates along accessible roadsides. Walk or drive nearby to collect them. Green supplies heal the player and repair the occupied vehicle; full health/armor leaves supplies available. Blue crates add 40 personal shield points up to 80. Shields absorb personal damage before health and remain stored while vehicle armor takes hits. Shoot red fuel drums or marked EXPLOSIVE crates for outward fireballs, sparks, debris and chain explosions. Damage falls off over a 5.5-metre radius: nearby soldiers can be killed, and players and vehicle armor can be damaged. Walls and buildings block blast damage. Trees can be shot or blasted apart. Enemy helicopters fly and land to rearm behind cover; spiders climb across obstacles and pause to rest; laser tanks telegraph a locked 3.2-metre-wide beam. Gunships and spiders fire frequent light volleys, then a slower heavy salvo with three warned 3.4-metre blast zones. Leave the warning rings or use solid cover.

## Bullet Storm combat

Press **F** or tap **TURBO**, then hold FIRE: two different weapons shoot together for three seconds. Each consumes its own magazine and reload reserve. Weapon swapping pauses during the burst; collected pickups trigger automatic strongest-weapon selection afterward. Turbo has a 14-second cooldown. **Tuned Weapons** unlocks auxiliary guns on all vehicles and adds 0.4 seconds per rank (maximum five seconds); at rank three, vehicles can fire three guns. **Light Kit** shortens Turbo cooldown by 0.75 seconds per rank to a minimum of eight seconds. Exiting, boarding, defeat and restarting cleanly end a burst.

Bullet tracers are compact rounded rounds at half the previous length and width. Both sides use orange bodies, yellow tips and a small red tail, including on snow; player cores are brighter yellow and incoming rounds are deeper orange. Killing shots throw infantry along the bullet's direction, with stronger hits throwing farther; obstacles stop the fallen body. Small blood marks fade with the corpse. Rocket-killed enemy tanks separate into pieces of their Blender models that arc, fall and fade. Trees burst into green dust, leaves and wood fragments. All transient effects have fixed lifetimes and population caps.

See [environment interaction details and validation](docs/ENVIRONMENT_INTERACTIONS.md) for perimeter walls, explosive stores, timed hints and tank tree crushing.

See [the implementation and improvement plan](docs/BULLET_STORM.md) for scope, upgrade rules and suggested next additions.

## Game feel

Kills land with a brief hit-stop, blasts and heavy hits shake the camera, and floating damage numbers show the damage actually dealt: amber for rear hits, grey for armour deflections, gold for kills. The crosshair flashes on hits and kills. A red arc around your soldier points toward each damage source, and a pulse warns below 30% health. Chained kills call out DOUBLE KILL through ONE-MAN ARMY. Enemy tanks wear desert paint and rescued allies wear cyan bandanas, so neither is mistaken for your own. All sound is synthesized with Web Audio, with no audio files:
- **Weapons:** each weapon has its own small voice, and the tank cannon has a heavy one.
- **Other combatants:** enemy and ally gunfire is quieter, fades with distance and pans left or right.
- **Cues:** explosions have a layered thump and rumble. Treasure, supplies and rescues each have a chime, and warning beeps sound before rockfalls and boss salvos.
- **Stingers:** short cues of 2 seconds or less play on deploy, victory, defeat, every fourth chained kill, each boss kill and when command bosses arrive.
- **Background music:** each stage has its own arrangement of one original heroic theme. It climbs, struggles, then resolves on a rising cadence, a brave soldier's march home.
  - White Horizon is a snare march with bells.
  - Cinderfall drives on taiko drums.
  - Dune Lifeline uses desert plucks and frame drums.
  - Canopy Hold has a jungle flute and bongos.
  - Citadel Dawn has a city backbeat.
  - Faultline Zero is built on heavy timpani.
  - Mire Crossing turns the theme to a triumphant major key.
  - The briefing plays the title arrangement, and finales switch to a faster, drum-heavy version when the command bosses arrive.
  - Each 16-bar theme (about 30–40 s) is rendered once, off the main thread, so music costs almost nothing per frame.
  - **Adaptive layers:** stage themes play as two stems that loop in sync.
    - The base stem is melody, strings and bass.
    - The combat stem is the drums, a driving bass line and brass stabs. It rises within about half a second when alerted enemies close in, shots are fired or you are spotted. It settles over a few seconds once things go quiet.
  - Below 35% health the music is muffled, as it is during a slow-motion kill.

**Cinematic beats.**

- When command bosses arrive, play holds for about 2.6 seconds. Letterbox bars slide in and the camera pans to the bosses while their names and a one-line counter tip appear, then it pans back. Any key or tap skips to the pan back.
- The final kill of a finale boss fight, or the mission's last hostile, plays at quarter speed for 1.5 seconds while the camera leans toward it. The debrief then appears.
- A relay retry skips the intro.

**Two renderers.** PCs draw every soldier, vehicle and boss as a full 3D rig. Phones and tablets (Settings → View: AUTO) use a light **2.5D** renderer: each actor is a camera-facing sprite baked in Blender from its real model in 8 directions, with walk and fallen frames. On a crowded Crazy city map this cut draw calls from 343 to 101 and render CPU time from 6.7 ms to 1.0 ms per frame. Gameplay is identical, because the simulation still runs on the real rigs. Choose 3D or 2.5D in Settings on any device.

**Settings** open from the briefing tile or the pause screen: **Sound effects** and **Music** switches, a LOW / HIGH **Graphics detail** toggle and **Reduce camera motion**. The briefing's SOUND button turns sound and music on or off together. On the pause screen, Restart and Mission Briefing ask for a second tap, and the help line matches your input: keys on a keyboard, touch controls on a phone. Enable *Reduce camera motion* to turn off shake, animated banners, the intro camera pan and slow motion (the boss name card still shows). On portrait phones the camera pulls back so riflemen and rocket troops stay on screen.

A guide arrow circles your soldier and points to the next goal: yellow to the relay, orange to the nearest guard, red to a command boss, green to extraction. For the relay and extraction it follows the mission road, and the current objective shows the remaining distance. Radio messages, tactical hints, interaction prompts and the boss bar share one feed at the top of the screen, so nothing covers your soldier. The cyan identity ring is drawn on the ground under the avatar, widening around an occupied vehicle.

![Before and after the stylized pass](docs/aaa-gameplay.png)

## Run and build

Use Node.js 22.18 or newer (tests use native TypeScript stripping):

```sh
npm ci
npm run dev
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

Production output is `dist`; `npm run preview` serves it. Low graphics limits resolution, shadows, decoration and effects. Terrain mechanics, enemies and controls stay the same. Browser tests using software rendering do not establish frame rates on physical phones or PCs.

## Blender

44 original GLB models and their editable `.blend` sources are committed. Five headless generators share the stylized kit in `art/style.py`: chunky toy-like forms, soft bevels, saturated paint and one tiny painted-light ramp per file. Regenerate with:

```powershell
$blender = "C:/tools/blender/blender-5.2.5-windows-x64/blender.exe"  # Blender 5.2.5 LTS, shared install
foreach ($script in "build_assets", "build_relay_house", "build_rescue_kit", "build_ruin_wall", "build_infantry_kit", "build_ui_icons") {
  & $blender --background --factory-startup --python-exit-code 1 --python "art/$script.py"
}
```

The authoring scripts are the reproducible source. Regeneration replaces manual gallery edits; work on a copy for hand-authored variants. Models use articulated rigid joints for procedural motion, rather than skinned or motion-captured animation. The model library is about 4.2 MB, with a checked 5.5 MB budget, per-model triangle budgets for instanced crowds and scenery, and named-material contracts for runtime liveries. `build_ui_icons.py` renders the debrief and quartermaster icons (stars, credits, treasure, upgrades and supply weapons) from the same kit and GLBs into `public/ui`. See [the stylized AAA art, look and feel pass](docs/AAA_ART_AND_FEEL.md).

![Stylized Blender model library](docs/aaa-models.png)

## Publishing

SSH remote: `git@github.com:buicongnguyen/rambo_3D.git`. Pushing `main` runs unit tests, builds the game, runs browser tests and publishes to GitHub Pages. Relative asset URLs support `/rambo_3D/`. The repository and game are public.

See [campaign expansion plan and behavior](docs/CAMPAIGN_EXPANSION.md), [vehicle and weapon details](docs/VEHICLES_WEAPONS.md), and the [original design plan](docs/3D_GAME_PLAN.md). Historical review documents describe earlier releases.

Built separately from `buicongnguyen/rambo_game`. Models, story and synthesized effects are authored for this unofficial prototype; it includes no film assets or commercial soundtrack. Local co-op, physical controller integration and Android packaging remain future work.

The [routes, supplies and boss plan](docs/ROUTES_SUPPLIES_BOSSES.md) records design choices, review and validation.

The [square expedition plan](docs/SQUARE_EXPEDITIONS.md) describes the current S, mirrored S, L and U layouts, permanent terrain and guarded equipment encounters.

The current [O loops and command bosses plan](docs/LOOPS_COMMAND_BOSSES.md) documents route progression, Blender art, combat tuning and release validation.

## Compact rounds and balance

The M249 fires 30 rounds/second at 10 damage per round, with a 120-round belt and a 2.8-second reload: approximately 37% less sustained damage than the previous release. The rifle deals 28 per shot. Enemy tanks resist 80% of ordinary bullet damage; rockets, grenades, explosive stores and laser bypass that resistance. Sniper retains 70% damage against armor, flame 15%, and gas 10%. Enemy tank shells deal 36 damage and light guns 8 (both doubled), with a 0.8-second main-gun warning. Damaged enemies respond out to 42 metres instead of remaining inactive under long-range fire.

Hold **B** on PC or **BLAST** on mobile to use the current gun against a visible explosive store. An orange ground ring marks the target; selection favors crowds and excludes blocked shots, insufficient range and chains inside a safety buffer around the player or occupied vehicle. Ordinary mouse aiming remains available. Small depot squads reuse existing infantry slots. Explosion kill counts and metallic armor feedback make the consequences clear. Every defeated enemy has a one-in-three chance of leaving a single health (+15), shield (+20), or ammunition package. Ammo restores a magazine to owned special weapons, up to four reserve magazines. Enemy loot expires after 45 seconds and is capped at 48 packages for performance. The six roadside medical crates, shields, 1,680 playable tank armor and sixteen cannon shells remain available.

See the [combat review and balance plan](docs/TACTICAL_COMBAT_REVIEW.md) for source comparisons, measured causes, implementation and validation.

## Short missions and tactical flanking

Q / SWAP selects your starter frag grenade. Aim its amber landing ring with the mouse; mobile FIRE targets nearby enemies. The real projectile arc clears low crates and is blocked by tall cover. Enemies use forward vision cones, turn gradually, and investigate last seen/heard positions instead of tracking you through walls. Gunfire reveals you locally. Attack infantry from behind for 1.75× direct bullet damage; regular tank rear armor admits at least 65% of bullet damage. Bosses have no rear bonus. The HUD reports enemy sight and the minimap shows enemy facing.

See [progression and flanking](docs/PROGRESSION_AND_FLANKING.md) for equipment unlocks, specific rules, and validation. This replaces the previous starter kit and loot-frequency rules in the historical balance notes.

## Enemy infantry roles

Knife rushers chase after alarm; long-sword soldiers telegraph a broad sweep; knife throwers strafe and launch visible spinning blades; rocket troops warn with a locked orange aiming line. Riflemen remain the majority. Roles replace existing patrol slots and appear gradually across the first three missions. The first two stages stay gentle. From stage 3, two more sword soldiers join every block of 20. From stage 5, ninjas replace rushers:

- about 2.7× rifleman speed (5.1 m/s)
- a zig-zag approach that is hard to track
- a 0.42 s katana swing
- only 58 HP, so they go down fast once you hit them Cover, sidestepping and recovery windows give the starter rifle and dodge useful counters. Easy/Normal allow one infantry rocket aiming or airborne at a time; Hard/Crazy allow two.

See the [enemy infantry evaluation and plan](docs/ENEMY_INFANTRY_PLAN.md) for exact balance, sources, Blender assets, attack rules and validation.
