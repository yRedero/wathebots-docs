# Wathe Bots — Human Scenarios, Deduction & Implementation Blueprint

> **Goal:** Make bots feel like real, thinking, imperfect players on a luxury murder-mystery train — not random-walking NPCs and not omniscient aimbots. Every scenario below includes **what happens in-game** and **how to implement it cleanly** on top of our existing `BotMemory`, `BotPersonality`, `TrainNavGrid`, `Steering`, and `RoleBehavior` stack.

---

## 0. Current Baseline vs. Redero's Core 4 Items

| # | Requirement | Current State | Implementation Upgrade Needed |
|---|---|---|---|
| 1 | **Sitting in groups + instant sneak-back peace sign** | `NavTargets.sitOn` + `SIT_LOUNGE` + `Steering.triggerPeaceSign()` exist | Prefer seats **near other seated/idle bots** (bar/lounge clusters), face toward the group when seated, and add an **immediate listener** in `BotController` so whenever a nearby player in FOV crouches 2× at the bot, the bot turns and sneaks back within `6–14` ticks. |
| 2 | **Avoid holding items** | Only `KillerBehavior` holsters the knife | Add a universal **`holsterToEmptyHand()`** helper in `BotController` (runs on spawn, after using a key/item, and during idle/walking). Bots keep an empty main hand unless actively unlocking a door (`keys` mode), eating/drinking for a task, or drawing a weapon for an attack/shot. |
| 3 | **Process-of-elimination reasoning** | `BotMemory` tracks sightings + timestamps | Add **`CarCensus`** / `lastSeenX` tracking in `BotMemory`: track *who* was seen recently and *where* along the train X-axis. If a killer sweeps from one end to the other and has seen 7/8 living players, deduce the unseen player(s) are likely at the **unvisited end** of the train and route there. |
| 4 | **1-on-1 isolation unease & reaction-time showdown** | Killers check witnesses; vigilantes only shoot suspects | Add **`IsolationAlert`** in `BotMemory` / `BotController`: when a bot is alone with **just 1 other player** (no third player seen/heard within `14b`), raise alertness: turn head toward them, keep distance, shorten reaction delay. If a vigilante and killer meet 1-on-1, outcome depends on **FOV, sound cue, and personality reaction speed** (`SHARP` vs `SLOW`). |

---

## A. Spatial & Elimination Deduction (Thinking Like a Real Player)

### A1. Process of Elimination — "Where is the missing person?"
- **In-game:** A killer (or a sharp vigilante) walks from the rear lounge toward the front bar, passing 7 of 8 living players. They deduce that the remaining unseen passenger must be alone in an unvisited car at the far end of the train — and head straight there.
- **Implementation:**
  - In `BotMemory`, maintain `Map<UUID, Long> lastSeenTick` and `int visitedCarMask` (bitmask of ~24-block train segments visited in the last 45 s).
  - `KillerBehavior.pickHuntTarget()`: if no isolated target is nearby, check `alivePlayers - recentlySeenInCrowd`. If 1–2 players haven't been seen in >25 s, pick a waypoint in the **least-recently-visited car segment** (`TrainNavGrid.randomSocialSpotInXRange(segMinX, segMaxX)`).
  - Imperfection: low-`skill` / distracted killers occasionally forget to check a car or re-check an already-visited lounge.

### A2. Fresh Corpse vs. Skeleton Corpse — "Am I late?"
- **In-game:** A bot walks into a car and sees a `PlayerBodyEntity`.
  - **Fresh body** (no skeleton yet): the killer was *just here*! High urgency — bot glances rapidly down the adjacent hallway, flees toward a crowd, or (as vigilante) checks the nearest exit direction.
  - **Decomposed / skeleton body** (`age >= GameConstants.TIME_TO_DECOMPOSITION`): the murder happened a while ago. If nobody has reported it yet, the bot pauses briefly, feels uneasy, and moves on instead of panicking blindly.
- **Implementation:**
  - Read `PlayerBodyEntity` age/decomposition state in `BotMemory.scan()` (verify exact field/age in `reference/wathe`).
  - Cross-reference `BotReportBus` (`knownReportedBodies` set). Store `BodyObservation(bodyId, pos, isSkeleton, alreadyDiscovered, seenTick)`.
  - Feed `isFresh && !alreadyDiscovered` into utility scoring (`SURVIVE_FLEE` / `INVESTIGATE_BODY` / `VIGILANTE_SWEEP`).

### A3. Exit-Direction Retracing ("Who just came from where the body is?")
- **In-game:** Bot A passes Bot B walking *out* of the sleeper car. Five seconds later, Bot A enters the sleeper car and discovers a **fresh** body. Bot A connects the dots: *"B was just coming from here!"* and raises suspicion on B.
- **Implementation:**
  - `BotMemory` already stores `Sighting(playerId, pos, tick, ...)`.
  - When a bot discovers a **fresh, previously-unreported body** at `bodyPos`, scan `sightings` from the last `10–15 s` for any player whose `pos` was within `10–14` blocks of `bodyPos` (and not standing in a big group).
  - Call `reportSuspicion(playerId, "left_crime_scene", 0.55f..0.75f, ...)` scaled by `curiosity` / `steadiness` (can produce realistic false accusations if an innocent just happened to walk out!).

### A4. Last-Seen-Together ("Paired Disappearance")
- **In-game:** Bot A sees Clara and Arthur walk together into the rear sleeper car. Later, Clara's body is found (or Clara disappears from the living list) while Arthur walks out alone. Bot A raises suspicion on Arthur.
- **Implementation:**
  - In `BotMemory.scan()`, when two players are observed within `4.5b` of each other with no one else nearby, record a lightweight `PairObservation(uuidA, uuidB, tick)` (keep last 6 pairs, TTL 60 s).
  - When `victimUuid` is discovered dead (body seen), look up recent `PairObservation`s involving `victimUuid` → add moderate suspicion (`0.45f..0.65f`) to the partner.

### A5. Locked-Room / Key-Owner Awareness
- **In-game:** A bot knows which room belongs to their key. If they find their *own* room door unexpectedly open or jammed, or see someone coming out of their private room, they get suspicious (`PARANOID` bots especially).
- **Implementation:**
  - At round start (`ON_FINISH_INITIALIZE`), read the bot's `WatheItems.KEY` lore line 1 → look up the matching `DoorBlockEntity` in `TrainNavGrid` (`doorKeys` map) → store `homeDoorPos` on `BotController`.
  - If a bot sees an unfamiliar player exit `homeDoorPos` (within `3b`) or finds it jammed, add a mild suspicion entry.

---

## B. Close-Quarters Tension, Hearing & Reflexes

### B1. 1-on-1 Isolation Unease (The Stand-Off)
- **In-game:** You're alone in a sleeper hallway or quiet lounge with **one** other person. Real players immediately get tense: they keep the other person in view, maintain a 2.5–4b buffer, don't turn their back blindly, and stay ready to run or draw.
- **Implementation:**
  - In `BotController.tickInGame()`, compute `nearbyAliveCount` (players seen in FOV or heard within `12b` in the last `4 s`).
  - When `nearbyAliveCount == 1`:
    - Set `tenseWithUuid = thatPlayer`.
    - **Innocent:** smoothly glance back at `tenseWithUuid` every `25–50` ticks, subtly maintain `>= 2.8b` spacing, shorten knife-flee reaction time by 40%.
    - **Vigilante:** keep `tenseWithUuid` closer to screen center; if `tenseWithUuid` suddenly sprints *toward* them or pulls a knife, trigger an immediate **reflex showdown**!
    - **Killer:** recognizes a 0-witness opportunity — may wait 1–2s to see if the other person turns their back before drawing the knife.

### B2. Vigilante vs. Killer Reflex Showdown (Who Reacts Faster?)
- **In-game:** In a tight room where a killer pulls a knife (or steps up behind a vigilante who *hears* footsteps/door click and whips around), neither side has instant aimbot perfection — who lives depends on **FOV, sound reaction, and `BotPersonality` speed (`skill` / `SHARP` vs `SLOW`)**.
- **Implementation:**
  - `KillerBehavior` already has a `reactionTicks` wind-up (`8–26t` scaled by `skill`/`SHARP`/`SLOW`) with the knife visibly drawn **before** `tryStab`.
  - `VigilanteBehavior` has `aimTicks` (`14–34t` scaled by `skill`/`SHARP`/`SLOW`, shortened by ~35% if already in `IsolationAlert`!) + `hitChance()` roll (`tryShoot` vs `tryShootMiss`).
  - Add a **turn-around reflex** when a vigilante hears a close sound (`< 4b`: door open, footstep sprint, knife draw) behind them: `steering.face(soundPos)` with `ALERT_TURN_SPEED`, so `BotMemory.scan()` catches the killer on-screen if they're fast enough!

### B3. Footstep, Door-Slam & Blackout Audio Cues
- **In-game:**
  - **Sprinting footsteps behind you:** if someone sprints right behind a bot (`< 6b`), cautious/paranoid bots glance over their shoulder.
  - **Door opening nearby:** seated/idle bots glance toward a door that just opened in their car (makes the car feel alive).
  - **Blackout (`WorldBlackoutComponent`):** when the lights cut out, innocents either **freeze in place**, **crouch-hide in a corner**, or **sprint toward the nearest crowd/known safe buddy** (driven by `caution`/`CALM`/`RUNNER`); killers gain boldness and hunt aggressively during the darkness!
- **Implementation:**
  - Check `WorldBlackoutComponent.KEY.get(world).isBlackoutActive()` (verify method name in `reference/wathe`) inside `BotController` / behaviors.
  - Broadcast lightweight local noises via `BotRegistry.broadcastNoise(...)` for: gunshots (done), crowbar door-jamming, sprinting within `6b`, and nearby door toggles (`8b`).

### B4. Gunshot Aftermath — "Run Toward or Away?"
- **In-game:** A gunshot echoes from two cars over.
  - `RUNNER` / high-`caution` innocents move *away* from the sound or stay huddled with their group.
  - `NOSY` / high-`curiosity` innocents and **vigilantes** walk *toward* the sound (cautiously, pausing at doorways) to see who's holding a smoking gun or lying dead.
  - Killers either avoid the area or casually approach from the opposite direction to blend in.
- **Implementation:**
  - Extend `BotController.hearNoise(pos, reason, loudness)`: switch behavior by `reason` (`"gunshot"`, `"crowbar"`, `"door"`, `"sprint"`) + `role` + `personality`.

---

## C. Social Etiquette & Non-Verbal Language (Chat-Free Expression)

### C1. Group Sitting & Social Circles in the Bar / Lounge
- **In-game:** Instead of 8 bots sitting in 8 random disconnected corners, social bots naturally gravitate toward **occupied lounges** (bar stools along the mahogany bar, couches across from each other in the dining/lounge cars), sit down together, and smoothly turn their heads toward whoever is speaking/moving or entering the car.
- **Implementation:**
  - In `NavTargets.findNearbySeat(...)`, score candidate unoccupied `MountableBlock` seats higher when another seated/lingering player is within `2.5–6.0` blocks (weighted by `personality.socialness`; low-`socialness` / killers slightly prefer solo corner seats).
  - While `seated`, `tickAmbientLook()` alternates between looking at the nearest player in the group and glancing toward the nearest doorway when someone enters.

### C2. Instant Sneak-Back Peace Sign (Mirroring Human Players)
- **In-game:** A human player walks up to a bot and crouch-spams 2–3 times ("I'm friendly!"). The bot looks at them and **immediately sneaks back** 2–3 times!
- **Implementation:**
  - Track per-nearby-player crouch transitions (`wasSneaking` → `isSneaking`) inside `BotMemory` or a tiny `GreetingTracker` in `BotController` (checked every ~4 ticks for players within `6b` in FOV).
  - If a player crouches ≥2 times within 30 ticks while facing the bot (and isn't suspected as a killer!), immediately call `steering.face(player.getEyePos())` + `steering.triggerPeaceSign()` (with a `120t` cooldown per player so it doesn't loop forever).
  - Bonus: a **killer** may *fake* a peace sign back to lower a human player's guard!

### C3. Empty-Hand Etiquette (Avoid Holding Random Items)
- **In-game:** Real players don't walk around clutching a room key, crowbar, or revolver in broad daylight unless they're using it — holding an item looks robotic or immediately exposes a role.
- **Implementation:**
  - Add `WatheActions.selectEmptyHand(ServerPlayerEntity bot)` (selects the first empty hotbar slot `0..8`, or a harmless non-weapon/non-key slot if none empty).
  - Call it in `BotController.onFinishInitialize()`, after door `USE` completes (`doorCooldownTicks == 15`), after eating/drinking, and whenever `VigilanteBehavior` isn't actively aiming at a suspect (currently vigilantes never put their gun away after aiming!).

### C4. Subtle Body Language for Suspicion & Trust
- **In-game:** Because chat is disabled, you can *read* a bot's attitude from how it moves:
  - **Trusted buddy** (high `cleanSightings`): bot relaxes, greets with a peace sign, sits near them, may tag along for a car.
  - **Suspected player** (medium confidence): bot **stares slightly longer** when they pass, subtly steps back `1–2` blocks if they get close, gives a quick **head shake** (small left-right yaw oscillation), and refuses to follow them into an empty room.
  - **Confirmed threat** (saw knife): sprints away toward a group, glancing back once.
- **Implementation:**
  - Add `Steering.triggerHeadShake()` and `Steering.triggerHeadNod()` (20-tick micro-animations layered on `desiredYaw`/`desiredPitch`).
  - Trigger them from `InnocentBehavior` / `VigilanteBehavior` based on `BotMemory.suspicionConfidence(...)`.

### C5. Playful "Nonsense" Luxury-Train Activities
- **In-game:** When mood is healthy and no threat is known, bots feel like real bored passengers hanging out:
  - **Pretend bartender:** stand behind the bar counter (`x=46..50, z=-534`), facing the stools, smoothly looking between seated patrons and occasionally nodding.
  - **Window gazing:** stand next to a glass window looking outside at the snowy landscape for 4–8 s.
  - **Snack/drink break:** walk up to a `DrinkTrayBlock` / beverage counter, look at it briefly, grab/consume if `EAT`/`DRINK` task is active.
- **Implementation:**
  - Tag 1–2 "bar counter behind" spots and window-adjacent cells during `TrainNavGrid` sampling (or detect `DrinkTrayBlock` / glass panes nearby) and include them as low-weight `NONSENSE_ROLEPLAY` candidates in the utility scorer.

---

## D. Killer Mind Games, Economy & Deception

### D1. Alibi Building ("Be Seen in the Crowd")
- **In-game:** A smart killer doesn't lurk in empty hallways for 3 minutes straight — that screams "killer". Between hunts, they deliberately walk into the bar/lounge, sit on a stool, crouch-greet a civilian, and *then* slip out when someone leaves alone.
- **Implementation:**
  - Give `KillerBehavior` an explicit `BLEND_IN` phase (30–60 s after round start and 20–45 s after a kill) where the killer runs the **exact same social/sitting/peace-sign loop** as an innocent, with knife holstered.

### D2. Faking a Mood Task
- **In-game:** Killers don't actually lose mood (`MoodType` isn't `REAL`), yet a clever killer occasionally walks onto the cargo flatcar ("getting fresh air") or enters a cabin so anyone watching thinks they're just doing civilian tasks — and it's also a great place to ambush someone doing `Task.OUTSIDE`!
- **Implementation:**
  - Add a ~15% chance during `KillerBehavior` `BLEND_IN` to pick `ActivityGoal.FRESH_AIR` (walk to the flatcar, linger 5–8 s, and check if an isolated civilian is already there).

### D3. Full Killer Shop & Item Usage
- **In-game:** Killers spend their starting money (100) + passive income + kill bounties (100/kill) purposefully:
  - **`KNIFE` (100):** primary stealth weapon (always bought first if missing).
  - **`CROWBAR` (25):** crack open an exterior vestibule door (`z=-539/-533`) → emit `"crowbar"` noise via `BotRegistry.broadcastNoise` → access the outside pane + ladder → roof (`y=127`) to bypass crowded cars or drop behind a target.
  - **`LOCKPICK` (50):** unlock cabin doors in `keys` mode to reach a sleeping/hiding target.
  - **`BLACKOUT` (200):** trigger right before entering a car with 2–3 people so witnesses can't see the stab, then escape in the dark.
  - **`FIRECRACKER` (10):** drop in a hallway/lounge to lure `NOSY` passengers *away* from the car the killer actually wants to strike in (noise baiting!).
  - **`BODY_BAG` (200):** high-`caution` killers who have 200+ balance after a clean kill can bag the corpse so it's never found.
  - **`PSYCHO_MODE` (300):** high-`crazy` killers late in the round go all-in.
  - **`POISON_VIAL` (100) / `SCORPION` (50):** *(stretch)* poison a `BeveragePlateBlockEntity` / bed in a quiet car when unseen.
- **Implementation:**
  - Expand `KillerBehavior.considerShopPurchases()` (base already shipped in `484ae36`) with actual item-execution states: `USE_CROWBAR_DOOR`, `DROP_FIRECRACKER`, `BAG_BODY`.

### D4. Panic Escape vs. Composed Walkaway
- **In-game:** After a kill, two killers behave completely differently:
  - **Low-`steadiness` / risky kill (witness nearby):** sprints away immediately around the next corner (looks guilty if someone sees them sprinting!).
  - **High-`steadiness` / `CALM` clean kill:** holsters knife after 12–20 ticks, walks calmly out the door, and sits down at the bar 10 seconds later.
- **Implementation:**
  - Already seeded in `KillerBehavior` (`panicSprint = cooldownWalkAwayTicks > 140 && steadiness < 0.55f`); extend so panic escape explicitly picks a `randomSocialSpotFrom` **at least 25 blocks away** from the kill site.

### D5. Time Pressure (Late-Round Urgency)
- **In-game:** If only 90 seconds remain on `GameTimeComponent` and 6 civilians are still alive, a killer shouldn't patiently wait 40 seconds for a perfect 0-witness moment — they get desperate, take riskier 1-witness stabs, or pop `BLACKOUT` / `PSYCHO_MODE`.
- **Implementation:**
  - Read `GameTimeComponent.KEY.get(world).getTime()` in `KillerBehavior`: when remaining time `< 120s`, scale down `cooldownWalkAwayTicks`, increase `willingToRiskOneWitness` threshold, and prioritize `BLACKOUT` / `PSYCHO_MODE`.

---

## E. Human Fallibility & Realistic Mistakes

Bots should **have a plan and a pattern**, never play optimally like a chess engine:
1. **Tunnel vision while seated/socializing:** while sitting and facing a friend, a bot's FOV cone doesn't cover the doorway behind them — a killer can slip past or strike nearby unnoticed.
2. **Double-take / hesitation:** `SLOW` or low-`steadiness` bots occasionally pause an extra 0.5–1.5 s before fleeing or shooting, or glance the wrong way first on a distant sound.
3. **Wrong-person suspicion:** seeing an innocent sprint away from a gunshot or leave a car with a fresh body can trigger a genuine false accusation or a nervous vigilante shot (with real WATHE gun-drop & backfire consequences!).
4. **Memory decay:** sightings older than ~45–60 s fade out, so bots don't maintain a perfect whole-round ledger of every player's movements.
5. **Suboptimal routing & personal quirks:** varied `GaitStyle` (forward vs. casual strafe-walk, sprint frequency, turn speed) so spectators can't tell bot from human by movement uniformity alone.

---

## F. Recommended Implementation Order (Next Sessions)

1. **Quick wins (high feel, low code):**
   - Universal **empty-hand etiquette** (`selectEmptyHand` in `BotController` + `VigilanteBehavior` holstering gun when not aiming).
   - **Instant sneak-back peace sign** mirroring when a player crouches at a bot.
   - **Group-aware seat selection** (prefer seats near other seated/idle players in bar/lounge).
2. **Spatial & 1-on-1 reasoning:**
   - **1-on-1 isolation unease** (`IsolationAlert` + vigilante/killer reflex showdown + close-sound turn-around).
   - **Process-of-elimination car census** (track seen players & visited X-segments → hunt unseen players at the far end).
   - **Corpse-state inference** (fresh vs. skeleton `PlayerBodyEntity` + exit-direction retracing + paired disappearance).
3. **Full mood & killer depth:**
   - Remaining mood tasks (`SLEEP` in own cabin bed via `homeDoorPos`, `EAT`/`DRINK` at bar/trays) + `WorldBlackoutComponent` reactions.
   - Killer `CROWBAR` exterior door-jamming + `"crowbar"` noise broadcast + `FIRECRACKER` distraction + late-round `GameTimeComponent` time pressure.
4. **Polish & playtest tuning:**
   - `GaitStyle` per personality, head nod/shake micro-animations, lobby re-boarding pathfinding (doorway waypoints so bots don't snag entering the lobby train), and `autoshot` + human playtest passes.
