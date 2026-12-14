# Wathe Bots — Roadmap & Status

Legend: ⬜ todo · 🔄 in progress · ✅ done · ⏸ blocked/noted

## P0 — Bodies (spawn & selection proof)
- ✅ Project scaffold (Gradle 8.14.3, Loom 1.13, MC 1.21.1, Yarn build.3, Java 21)
- ✅ Deps resolve: Fabric API 0.116.17, Wathe 1.4.1 (Modrinth Maven), Carpet 1.4.147 (Modrinth Maven), CCA 6.1.1 (Ladysnake)
- ✅ Reference material in project: `reference/wathe`, `reference/carpet`, `reference/carpet-wiki`, `libs/*.jar`
- ✅ `BotRegistry` — two-phase spawn queue (`SpawnRequest` + chunk kick + `findStandingSpot`), `EntityPlayerMPFake.createFake`, `PlayerManager.remove` despawn
- ✅ `/wathebots spawn|fill|remove|list|reload` commands (`BotsCommand`)
- ✅ Spawn placement (`MapVariablesWorldComponent.getSpawnPos()` with `readyArea` / player-centroid fallbacks)
- ✅ Carpet rule `allowListingFakePlayers` at startup
- ✅ Config file load (`config/wathebots.json`)
- ✅ **Runtime verification of Fix #2** — 8/8 bots spawned immediately on cold start with zero warnings and stayed alive 35+s (previous deaths were at ~13s). Real root cause discovered: `run-server/The Harpy Express` had vanilla underground terrain (solid granite/deepslate/stone, 9.3 MB `r.-2.-1.mca`), not the void-map train (4.2 MB in `autoshot-profile/saves/`). Replaced `run-server/The Harpy Express` with a clean copy.
- ✅ **Harden P0 before P1:**
  - ✅ Switched `fabric.mod.json` `"environment"` from `"server"` → `"*"` (so integrated SP / autoshot live mode loads the mod)
  - ✅ Added `.requires(s -> s.hasPermissionLevel(2))` to `/wathebots` root literal
  - ✅ Prune removed/disconnected bots in `BotRegistry.tick()` (verified live when Carpet disconnected suffocated bots)
  - ✅ Replaced deprecated `BlockState#isSolid()` in `findStandingSpot` with `getCollisionShape(world, pos).isEmpty()` and kicked the 3×3 chunk neighborhood
- ✅ **Polish P0:** `findStandingSpot` inverted to prefer `y = baseY` (then `baseY-1`, `baseY+1`, …) across rings before climbing up to `y+7` (note: near the east wall `(-871, 0, -325)` some columns still land at `y=3`)
- ✅ **Proof:** 12 bots moved into `readyArea` (`X: [-1016.5, -812.5], Y: [-1, 3], Z: [-363.75, -357.25]`, 35 blocks north of `spawnPos` `(-872.5, 0, -323)`), `/wathe:start wathe:murder wathe:harpy_express_night` fired `ON_FINISH_INITIALIZE` → **2 killers, 2 vigilantes, 8 civilians**, all `IN_GAME` on the active train (`92, 122, -535`), `Train reset successful.`, zero errors.
- ✅ **Spawn-location follow-up for P1:** `randomSpawnPoint()` now spawns bots directly inside `readyArea` (falling back to `spawnPos`, then player centroid) — `/wathebots fill 8` makes the lobby immediately startable with no manual `/tp`.

## P1 — Movement
- ✅ `Steering` — lookAt + forward/sprint/jump via `EntityPlayerActionPack`, per-tick (ActionPack auto-ticked by Carpet mixin)
- ✅ Stuck detection (delta-ε window → jump → backoff + strafe → re-target)
- ✅ `NavTargets` — wander targets inside `playArea`, biased along train axis, snapped to collision-free floor
- ✅ Door interaction — `AllowPlayerOpenLockedDoor` listener (bots → `true`) + `findClosedDoorAhead` triggering `ActionType.USE`
- ✅ Lobby behavior: stay inside `readyArea`, mild idle look-around
- ✅ **Proof:** `/wathebots fill 8` spawned 8/8 at `y=1` inside `readyArea` (`-917..-913, -363..-359`), `/wathe:start` started immediately (rolled `secret_murder`), and all 8 bots roamed actively along the train axis between T+10s and T+25s (`X: 34..57, Z: -537..-534, Y: 122..123`).

## P2 — Roles & actions
- ✅ `WatheGameBridge` skeleton — 4 `GameEvents` listeners + `AllowPlayerOpenLockedDoor` wired to `BotController`
- ✅ `WatheActions` — fake `ServerPlayNetworking.Context`, stab/shoot injection
  - ✅ **Fairness guard enforced:** `tryStab` checks held knife + cooldown (receiver only checks range)
  - ✅ `GunShootPayload.Receiver` checks `WatheItemTags.GUNS`, cooldown, derringer `USED`, and distance `< 65.0`
- ✅ `BotMemory` + sight system (LOS `canSee` checks, held-knife/gun sightings, suspect TTL, unseen `PlayerBodyEntity` tracking)
- ✅ `InnocentBehavior` (wander / flee knife holders / walk to & inspect bodies)
- ✅ `KillerBehavior` (buy knife via `tryBuy`, skip teammates except FFA modes, stalk, reaction delay, stab, walk-away)
- ✅ `VigilanteBehavior` (only fires at LOS-verified suspects in `BotMemory`, aim delay, fallback to alert passenger)
- ✅ Shop usage via `PlayerShopComponent.tryBuy` (`WatheActions.shopIndexOf(item)` looks up `GameConstants.SHOP_ENTRIES` dynamically)
- ✅ Body reaction (walk to `PlayerBodyEntity`, look down briefly, mark investigated)
- ✅ **Proof:** Live 12-bot `wathe:murder` round played itself end-to-end with zero errors:
  - `Nathaniel` (killer) stabbed `Ursula` → `Jack` (vigilante) saw the knife & shot `Nathaniel`
  - `ignatius` (killer) stabbed `susanna` → `Zelda` (vigilante) saw the knife & shot `ignatius`
  - Round ended cleanly (`game stopping`) and all 12 bots reset to `[LOBBY]`
- ✅ **Pacing follow-up (done in P3):** Killers wait out a 20–40s scatter grace period, keep knives holstered in crowds, and use witness checks + `crazy`-gated framing.

## P3 — Personality & fallibility
- ✅ `BotPersonality` traits (`aggression`/`caution`/`curiosity`/`skill`/`steadiness`/`socialness`/`crazy`) + seeded `Random` + quirks (`RUNNER`/`SLOW`/`NOSY`/`CALM`/`SHARP`/`PARANOID`)
- ✅ `/wathebots personality <name>` command
- ✅ Witness report & gossip bus (`BotReportBus`): grounded knife/body reports + fabricated framing accusations from crazy killers, chat broadcast toggle (`enableChatReports`), trust/sway rolls into nearby bots' `BotMemory`
- ✅ Stealth killers: 0-witness rule (keep knife holstered in crowds), `crazy`-gated 1-witness kill + immediate witness framing
- ✅ Fallible vigilantes: `skill`-driven accuracy roll (`WatheActions.tryShootMiss` with sound/muzzle/cooldown), confidence-gated firing on rumors/body-proximity suspicions (real false-suspect & backfire drama)
- ✅ Innocent polish: personality-scaled flee distance, body inspection + reporting nearby suspects, natural pauses / huddling near other passengers
- ✅ Auto-reboard lobby (`autoReboardLobby`): after a round finishes and WATHE drops players at `spawnPos`, bots automatically navigate back into `readyArea` (with 18s fallback step-aboard) so multi-round loops never break
- ✅ **Proof:** Built green first try; `/wathebots personality Tommy` works; live 12-bot round confirmed stealth killers held knives holstered in a crowded train; after `/wathe:stop`, all **12/12 bots re-boarded back into `readyArea`** (`-916..-912, 0, -362..-358`) within 23s.
- ⬜ Keys-mode doors (hold room key, hotbar+use) as config alternative
- ✅ Killer-team recognition handling (`GameWorldComponent.getAllKillerTeamPlayers()`, disabled in FFA modes `secret_murder` / `loose_ends`)
- ✅ **Proof:** side-by-side watch test (`autoshot` live, round `harpy-p0`):
  - `p3_ready_area_bots.jpg` confirmed HUD **`Players boarded: 8 / 9`**
  - `p3_in_game_train.jpg` / `p3_in_game_train_after.jpg` showed bots actively roaming the mahogany bar car with distinct skins (`09:53` → `09:41`)
  - Caught & fixed bar-counter hopping: stuck strike #1 in `Steering` now strafes around furniture instead of jumping, and `NavTargets.snapToFloor` requires full-top floor blocks (`isSideSolidFullSquare`)

## Remaining P3.5 — Make Bots Actually Play Like Humans (highest priority before P4)

> **Core shift (redero, 2026-12-13):** Random wandering with simple obstacle feelers looks bad on a luxury train packed with custom non-full blocks and real player collision. Replace blind randomness with **real collision-aware navigation**, **mood/mission awareness**, **reason-driven utility choices**, and **organic social micro-interactions** — while keeping bots intentionally imperfect (they have an idea and a pattern, not omniscient aimbot perfection).
>
> **Deep-dive companion doc:** see **`SCENARIOS-AND-REASONING.md`** for 20+ concrete human-like deduction, social-etiquette, killer mind-game, and fallibility scenarios with exact Java/WATHE implementation blueprints (group sitting, instant sneak-back mirroring, empty-hand etiquette, process-of-elimination hunting, 1-on-1 isolation stand-offs, fresh vs. skeleton corpse reasoning, blackout panic, time pressure, etc.).

### 1. Known immediate bugs to fix first
- ⬜ **Stand-up → instant re-sit loop:** a bot was seen standing up from a chair and immediately sitting back down on it. Fix: add `seatCooldownTicks` (e.g. `120–240` ticks) + `lastSeatPos` exclusion in `BotController` so after `bot.stopRiding()`, the bot ignores that seat (and delays sitting again) while it walks away.
- ⬜ **Visual re-check of bar-counter & hallway fixes:** run a short `autoshot` live pass inside the bar car and sleeper hallways (`tp 48 123 -535 90 10`) to confirm: no counter hopping, no through-wall sitting/clicking, smooth head interpolation, and tight-hallway yielding.

### 2. Real collision-aware pathfinding & custom non-full blocks (hybrid async A\*)
Simple forward steering + 42°/76° feelers fails because WATHE's luxury train is full of **custom non-full collision blocks** (bar stools, couches, coffee/bar tables, railings, slim partitions, recessed doorways) and **assigned rooms behind specific doors**.
- ⬜ **Build an immutable train navigation grid (`TrainNavGrid`):**
  - Sample walkable cells inside `playArea` on the main thread once per round (after `Train reset successful.`) into a compact immutable byte/bit snapshot — **never** call `world.getBlockState` off-thread.
  - Mark a cell **walkable** only when:
    - Floor (`y - 1`) has full top support (`isSideSolidFullSquare`) or is a legitimate stair/slab step (not void, not a bar table/couch top).
    - Feet (`y`) and head (`y + 1`) collision shapes are clear — **inspect actual `VoxelShape` bounding boxes** (not just `isFullCube`/`isEmpty`) so slim railings, chair backs, table legs, and bar edges are properly blocked instead of clipped into.
    - Closed doors (`DoorPartBlock` / `DoorBlock`) are flagged as **door-portal nodes** (high cost if closed, impassable if `doorMode: "keys"` and the bot lacks the matching key/lockpick).
    - Tight 1-block corridors are tagged with a `corridor` flag (used by hallway-yielding and passing logic).
    - Penalize cells adjacent to furniture (`MountableBlock`, tables) slightly so bots naturally walk down the **center of aisles** instead of scraping chairs.
- ⬜ **Async A\* pathfinder (`AsyncPathfinder`):**
  - Bounded background worker pool (1–2 threads) computes A\* paths on the immutable `TrainNavGrid` snapshot.
  - Main thread submits `PathRequest(start, goal, ownedKeys)` and polls the `CompletableFuture<List<BlockPos>>`; when ready, simplifies collinear waypoints and feeds them to `Steering` one waypoint at a time.
  - Never move `EntityPlayerActionPack`, `canSee`, world reads, or payload receivers off the main thread.
- ⬜ **Room awareness (know their own room & door):**
  - Read the bot's assigned `KEY` item lore (`DataComponentTypes.LORE` first line) at round start → locate the matching `SmallDoorBlockEntity` whose `getKeyName()` equals it → register that door and room interior as the bot's **home room** waypoint.
  - Bots can now deliberately walk *to their own room*, open their own door with their key, step inside, close/linger, or flee back to their room when scared!

### 3. Reason-driven AI (Utility / Intent System — replace randomness)
Every action a bot takes should have an **understandable human reason** (logged via `/wathebots memory <name>` for playtesting & tuning), not an arbitrary RNG coin flip.
- ⬜ **Explicit `BotIntent` / utility scorer:** evaluate candidate intents every ~15–40 ticks and pick the highest-scoring one (plus small personality-seeded noise so bots stay unpredictable and fallible):
  - `SURVIVE_FLEE` — threat spotted nearby (knife holder, gunshot, just witnessed a kill) → **sprint** away toward a crowded car or home room **because scared**.
  - `GATHER_SOCIAL` *(default high priority when mood is healthy!)* — socializing is the heart of the game mode. When mood is safe and nothing urgent is happening, prefer **gathering in social hubs** (lounge/bar car) near small groups (2–4 players, respectful ~2–3b spacing).
  - `NONSENSE_ROLEPLAY` *(adds charm & humanity)* — low-stakes playful activities when relaxed:
    - **Pretend to be bartender:** stand behind the bar counter facing patrons, occasionally glancing between them and nodding.
    - **Lounge & eat/drink:** sit on a couch/bar stool (`MountableBlock`, respecting `seatCooldownTicks`), glance around at people entering/exiting.
    - **Look out window:** stand near a glass car window watching the scenery go by.
    - **Follow a friend:** briefly tag along with a player they have high clean-sighting trust for.
  - `FULFILL_MISSION` *(moderate/low priority — driven by mood, not obsessive!)* — read `PlayerMoodComponent`:
    - While mood is high (`> GameConstants.MID_MOOD_THRESHOLD`, 0.55): ignore missions most of the time; keep socializing.
    - As mood drops below `0.55` (and especially toward `DEPRESSIVE_MOOD_THRESHOLD` 0.20): urgency rises steadily so bots seek out their actual train task (sleep in their room bed, go outside briefly, drink/eat task) to recover mood.
  - `INVESTIGATE_BODY` — driven by `curiosity` / `NOSY` quirk; cautious bots may peek and leave quickly, brave/nosy ones walk closer and look down.
  - `KILLER_HUNT` / `KILLER_PANIC_ESCAPE` / `KILLER_BLEND_IN`:
    - **Before killing:** stalk an isolated target, blend in with the crowd, keep knife hidden.
    - **After killing:** choose exit style based on risk & `steadiness`/`caution` — **sprint away immediately** if scared or a witness was near (looks genuinely guilty/human!), vs **walk calmly away** into the crowd if composed and unseen.
    - **Deliberate imperfection:** occasionally misjudge timing, hesitate, pick a slightly suboptimal escape route, or forget to check one angle (never play like an omniscient solver).
- ⬜ **Role/mood/game-theory balance pass (playtest-driven):**
  - Track simple round stats in logs (avg round duration, kills per round, witness kills, false vigilante shots, mood deaths/low-mood count) so each tuning pass is measurable.

### 4. Micro social interactions (non-verbal, works with chat disabled!)
Because **in-game text chat is disabled during WATHE rounds**, body language is how players *actually* communicate!
- ⬜ **Sneak-tap greeting ("peace sign"):** when approaching a friendly/neutral player (or after a player crouch-spams at the bot!), briefly crouch 2–3 times (`setSneaking(true/false)` rhythm) with a ~20–40t pattern.
- ⬜ **Head nod / head shake:** subtle pitch nod (yes/agree/greeting) or yaw shake (no/suspicious/backing off) when interacting or watching someone.
- ⬜ **Look-at-newcomer:** when a player walks into the same car, nearby idle/seated bots smoothly turn their head to glance at them for ~1–2s (huge for making the train feel alive!).
- ⬜ **Suspicion body language:** when a bot suspects someone (from `BotMemory` / `BotReportBus`), stare slightly longer, subtly keep extra distance, or quietly step back toward another trusted player.
- ⬜ **Hallway passing polish:** extend `checkHallwayYield()` to also recognize open doorways as safe step-aside recesses and prevent both bots from yielding simultaneously when meeting a real human player (bots should always yield politely to humans!).

### 5. Already fixed in P3.5 (2026-12-13)
- ✅ **Keys-mode doors (`doorMode: "keys"`):** gated `AllowPlayerOpenLockedDoor` on `!"keys".equalsIgnoreCase(doorMode)`, and `Steering.tryEquipDoorKey` reads `SmallDoorBlockEntity#getKeyName()`, matches `WatheItems.KEY` lore line 1 (or `LOCKPICK`), and backs off if locked without the key. Default remains `"event"`.
- ✅ **Multi-round soak check:** verified 2 consecutive rounds on `run-server` with zero manual `/tp` (Round 1 → `/wathebots memory Jack` = `sightings=11 suspects=0 lowCred=0` → `/wathe:stop` → **12/12 auto-reboarded into `readyArea`** → Round 2 started immediately with 2K/2V/8C).
- ✅ **Fixed through-wall interactions, knife visibility & hallway yielding:**
  - `NavTargets.sitOn` and `findClosedDoorAhead` now require unobstructed `world.raycast` LOS (`hasClearBlockSight`), reach `<= 1.65` for seats, and `Steering` only clicks doors once facing within `28°`.
  - `WatheActions.tryStab` enforces `GameWorldComponent#canUseKillerFeatures`, and `KillerBehavior` keeps the knife drawn briefly (`12–20` ticks) after stabbing before holstering so kills don't look unarmed.
  - `Steering.checkHallwayYield`: in tight corridors (walls on both sides), one of two head-on players deterministically steps sideways against the wall/door recess and waits (`28–46` ticks) so the other can pass cleanly.

## P4 — Social & Conversation (v1 = grounded reasoning + in-world cues; LLM/TTS deferred post-v1)

> **Design principle:** Every line a bot says must be **grounded in what it actually knows** (`BotMemory`, own role, own recent position/witnesses, active rumors on `BotReportBus`). Bots should argue, vouch, deflect, accuse, and get swayed — *never* hallucinate omniscient facts or dump raw debug text.
>
> **⚠️ IMPORTANT (redero, 2026-12-13): In-game text chat is disabled during WATHE rounds!** The gossip/report bus (`BotReportBus`), grounded `SpeechEvent`s, and optional LLM layer are still essential — they are the *brain* for what bots say and believe — but the primary **player-facing output** during real rounds should be **Simple Voice Chat / TTS (P4c)** and/or **in-world cues** (pointing, nodding, fleeing, body inspection, huddling). Keep text chat output behind `enableChatReports` (default `false` in production, `true` only for debugging/testing or servers that enable chat).

### P4a — Grounded rule-based chat & social reasoning (build first, always works offline)
This layer is both the default experience (zero external deps, zero latency) and the fallback when no LLM backend is configured.

- ⬜ **Structured speech events (`SpeechEvent`):** replace raw ad-hoc strings in `BotReportBus` with typed events:
  - `SAW_KNIFE(suspect, location)` — firsthand knife sighting
  - `FOUND_BODY(victim, nearbySuspect?, location)` — body discovery (with optional proximity suspect)
  - `FRAME_ACCUSATION(witness, victim)` — crazy-killer bluff claiming the witness did it
  - `VOUCH(target)` — "I was just with Clara, she didn't do it" (from recent clean `BotMemory` sightings with no knife)
  - `DEFEND_SELF(accuser)` — bot responds when accused ("Wasn't me, I was back by the bar")
  - `FOLLOW_UP(suspect, reason)` — corroborating or doubting another bot's report ("Wait, I saw Arthur heading there too" / "I doubt that")
  - `SMALL_TALK` — rare, low-key lobby/round chatter ("Anyone else hear that?", "Quiet night")
- ⬜ **Conversation state & natural pacing (`BotChatScheduler`):**
  - **Typing delay:** queue outgoing lines for `15–55` ticks (scaled by message length + `SLOW`/`SHARP` quirk) so bots don't reply instantaneously on the same tick.
  - **Global & per-bot rate limits:** max ~1 bot line per `2–3s` server-wide, per-bot cooldown `10–15s`, and hard cap on reactions per event (1–2 bots respond, never all 11 dogpiling).
  - **Deduplication:** don't repeat the same accusation twice unless new evidence arrives.
- ⬜ **Listening to real players (`ServerMessageEvents.CHAT_MESSAGE`):**
  - Parse player chat for: bot/player names, accusation keywords (`knife`, `killer`, `sus`, `saw`, `killed`, `body`, `did it`), vouch keywords (`safe`, `clear`, `with me`, `innocent`), and questions (`where`, `who`).
  - Route parsed claims into `BotReportBus` as a real-player report so bots can **respond to human players** (defend themselves, vouch, push suspicion, or update `BotMemory` with a trust roll).
  - **Real-player credibility:** humans can lie too! Bots trust real players using the same `steadiness`/`PARANOID` sway model rather than blindly obeying.
- ⬜ **Role-aware deception (killers):**
  - When a killer is accused, deflect toward the nearest recent witness or last player seen near a body (using `BotMemory`), or deny calmly (`CALM` / high `steadiness`) vs aggressively (`aggression` / high `crazy`).
  - Fellow killers may subtly vouch for each other or stay quiet instead of piling on — *unless* `crazy` is high or the mode is FFA (`secret_murder` / `loose_ends`).
- ⬜ **Template bank with personality voice:**
  - Multiple phrasings per `SpeechEvent` tagged by tone (`calm`, `panicked`, `aggressive`, `skeptical`, `brief`) selected via `BotPersonality` traits/quirks so `Hazel` doesn't sound like `Tommy`.
- ✅ **Reputation / credibility & clean-sighting vouching:** `BotMemory` tracks per-player `credibility` (drops when caught holding a knife) and `cleanSightings` (resists swaying against someone repeatedly seen unarmed); `BotReportBus` scales incoming rumors by both.
- ✅ **Config default:** `enableChatReports` switched to `false` by default (since in-game chat is disabled during WATHE rounds).
- ✅ **Debug command:** `/wathebots memory <name>` dumps sightings, active suspects, and low-credibility count.
- ⬜ **Proof (P4a):** scripted 12-bot round + 1 human player produces a readable, natural chat thread: report → vouch/doubt → self-defense → reaction to a human player's accusation, with zero spam bursts.

### P4b — Distributed Client-Side LLM & SpeechIntent Protocol *(CPU-only server friendly)*
Adds rich, free-form dialogue without requiring a GPU on the server (see `DESIGN.md` §Distributed Client-Side Speech Architecture).

- ⬜ **Structured `Clue` & `SpeechIntent` packet format:**
  - Server builds compact `SpeechIntent` payloads (`botId`, `persona`, `mood`, `language`, `event`, `clues[]`) from `BotMemory` clues.
- ⬜ **Distributed client-side LLM worker pool:**
  - Opted-in clients with local Ollama / llama.cpp advertise capability; server assigns each `SpeechIntent` round-robin to 1 client (`3–4 s` timeout → instant `TemplateChatBrain` fallback).
  - Server validates/sanitizes returned text (strip prefixes, clamp length, block internal IDs/leaks) before broadcasting to all clients.
- ⬜ **Local client-side TTS (every client renders its own):**
  - Each client receives `{ botId, voiceProfile, text, worldPos }` and plays local TTS (Piper/Kokoro → 3D positioned OpenAL or optional Simple Voice Chat) — zero audio bandwidth through the server.
  - Same `wathebots` jar via optional client entrypoint; gracefully disabled for players without local LLM/TTS.

### P4c — Voice chat / TTS *(deferred — post-v1 stretch)*
- ⬜ Optional soft integration with **Simple Voice Chat API** (already present in the Harpy Express pack, *never* a hard dependency).
- ⬜ External TTS sidecar (e.g., Piper/Kokoro local HTTP returning 48kHz mono PCM) → injected through SVC plugin sender positioned at the bot's entity coordinates.
- ⬜ Only enable when `voice.enabled: true` and SVC plugin loads; fail silently otherwise.

### P4d — Compatibility & long-term polish
- ⬜ **Wathe:Extended compatibility pass (reference only, never a dependency):** verify all bot code paths rely on `Role#canUseKiller()` / `Role#isInnocent()` and `GameEvents` so custom roles don't crash or misbehave if Extended happens to be installed.
- ⬜ **Per-map car/room naming:** optional lookup table so chat reports can say `"near the bar"` / `"in the lounge"` instead of generic `"back there"`.
- ⬜ **Debug/inspect commands:** `/wathebots memory <name>` (dump recent sightings, suspicions, credibility) and `/wathebots say <name> <text>` (for testing chat reactions).

## P5 — Speech & Conversation *(the "talk to your bots" phase — full spec: `P5-SPEECH-SPEC.md`, build blueprint: `P5-IMPLEMENTATION-GUIDE.md`)*
Redero's brief after the P4b night batch: bots should hear their names and answer, smalltalk (simulated) must be separated from real conversation (LLM), the LLM should access bot memories without role/goal leaks, and the round-start chatter flood goes. Review round 2026-12-13: all 7 open questions answered & folded in — always-on listening (VAD) is the flagship STT mode, any spoken name summons witness testimony (A.8), and the disclosure/game-theory layer became **Feature I** ("the part that makes the game actually intriguing"). **P5a built & verified 2026-12-14** (commit `7835e55`); P5b–P5f still ahead.

- ✅ **P5a — Scheduler + lanes + offline smalltalk** *(built 2026-12-14, `7835e55`)*:
  - ✅ `SpeechScheduler` — priority classes P0–P4 with TTLs, lobby budget (400 t gate for P2+ before round start), 1-per-400 t lobby pacing, dequeue-time **spatial/context validity** (6-blk proximity keys, 10-blk listener for SMALL_TALK/HEARSAY/P3 → `valid=` drops), speaker rotation by oldest `lastSpokeTick`, topic dedupe 600 t, queue cap 24 evicting P4→P2, per-bot cooldown `20·(4+8/socialness)` clamped at 0.15, opening stagger ≥300 t **including P0 openings**, 90 s settling phase halving the P4 budget, 3/10 s window budget
  - ✅ `PhraseBank` rewrite — lang-keyed banks (`"en"` populated, unknown → `en`), **254 lines / 31 keys**, `(text, weight, quirk, tone)` entries, `{subject}`/`{area}` placeholders, per-(speaker,key) anti-repeat (cap 3) **+ global cross-speaker net** (cap 16)
  - ✅ Round-start stagger — `WatheGameBridge` → `SpeechScheduler.onRoundStart()`, per-bot FIRST_WORDS bands (early-bird 20–60 s / late-bloomer 90–160 s, uuid-hashed), gate covers **all** quiet social submissions
  - ✅ Client voice cap — `BotUtterancePayload.priority` on the wire; P0 bypasses the 2-voice proximity cap and **ducks other voices 40 %** until it ends (gain restore, double-record guard); self-overlap replacement (a speaker's new line kills their own older source); FIFO queue flush on tick
  - ✅ Chat parity — `ServerMessageEvents.CHAT_MESSAGE` hook gated by `speechEnableChatInput`; `/wathebots speech test <player> <text>`, `transcript [name]` filter, `hear` routed through `Source.CHAT`
  - ✅ `BotConfig` guide keys — `speechHearRange=22`, `speechNameFuzziness`, `speechNameAliases`, `speechEnableChatInput`, `speechLeakGuard(+Hardcore)`, `speechSessionIdleTicks`, `speechMaxTurns`, `speechLanguage`
  - ✅ Dead code out — `SpeechIntentPayload` + `broadcastIntent` deleted; transcript ring buffer + `/wathebots speech status|transcript` in
  - ✅ **Proof (3 headless rounds, `llmWorkers=0` throughout):** first utterance +492 t (24.6 s, was +233 t pre-fix); openings land at exact ≥300 t stagger incl. a P0 scream; window max 3/3; **zero cross-bot duplicates** within the net; `valid=` drops firing; `{subject}` substitution + alert-tone picks confirmed live ("Clara! Knife — it was a knife, Clara!"); chat-parity smoke: `speech test` → 2 Lane-C greeting replies (nearest + name-addressed bot)
- ⬜ **P5b — Names & addressing:** `NameResolver` (exact/short-form/alias/phonetic/fuzzy matching), DIRECT/GROUP/AMBIENT addressing modes, **mention-triggered testimony (A.8)** — any spoken name makes listeners with sighting memory answer with where they last saw that person (with exposure cost), bystander reactions + `HEARSAY` gossip chains, `isWhisper` fix (8-blk whisper earshot finally live), whisper `initial_prompt` roster/vocabulary biasing.
- ⬜ **P5c — Conversation & memory:** `DialogueSession` (server-side turn history riding in `LlmJobPayload`, focus lock, natural closers), history-aware `ClientLlmWorker` (multi-turn, ask-back, per-mode prompts), `MemoryDigest` with **redaction policy** (observations only — never role/goal/task; killer's own actions as first-person events), question-intent classification, 15-topic talking-point catalog, output leak guard (unbacked role-vocab only — witnesses may say what they saw), `/wathebots speech transcript` redaction-audit command.
- ⬜ **P5d — Always-on STT (flagship):** mic always listening — local VAD gate before whisper, auto-segmented speech → transcribed → server routes (name check, testimony, conversation); PTT `V` stays as fallback, toggle optional, wake word later; mic device+gain, 12 s default cap (20 s max), whisper params (hallucination strip, no-prev-context), confidence signal + clarification turns, latency budget (mouth→voice ≤4 s p50). German deferred post-playtest.
- ⬜ **P5e — Voice experience:** name→voice registry (stable Kokoro voices across re-spawns), tone prosody, subtitle upgrade (works TTS-off), one-directional barge-in ducking (never eats the player's words), optional SVC routing, `SpeechIntentPayload` dead-code removal. (Server-hosted LLM → backlog; only matters if the mod gets published.)
- ⬜ **P5f — Game-theory tuning (post-playtest):** Feature I in full — disclosure decisions (public/confide/vague/silence), witness & killer dilemma matrix, teammate-knowledge investigation, listener belief updates (corroboration/contradiction), deception budget, stance hints in the job payload. Foundation lands free in P5c; tuned by watching real rounds.

## Testing infrastructure
- ✅ Local test server (`run-server/`): pack mods + wathebots, real Harpy Express void-map world (RCON, `serverctl.sh`)
- ✅ Autoshot pass for visual verification (`harpy-p0` PASS, 17/17 steps, screenshots verified)

## Session log
- **2026-12-12 (away session 1):** research complete (WATHE + Carpet source), architecture decided (Carpet fake players + in-server brain), project scaffolded, docs written, first builds green.
- **2026-12-12 (evening):** P0 code written — BotConfig, BotRegistry (createFake + PlayerManager.remove despawn), BotController (phase tracking), WatheGameBridge (4 lifecycle events + door event), /wathebots commands. Yarn-vs-Mojmap mapping pitfalls fixed (javap-verified signatures against the remapped jars); `api/wathe-integration.md` written incl. mapping cheat-sheet. Next: local test server + Harpy Express world extraction, then P1 movement.
- **2026-12-12 (night, away session 2):** local test server up (`run-server/`: RCON, serverctl.sh, Harpy Express world); `/wathebots fill 8` spawns 8 named bots but all suffocate on cold start. Root cause proven: Carpet `createFake` places the player asynchronously (profile-fetch callback) while the target chunks are still loading → bot falls through phantom air, embeds in the floor once chunks appear (region-NBT dump: train floor top = y=0, furniture columns around spawnPos). Fix #1 (upward scan + getChunk kick) insufficient — scan sees unloaded chunks as air. Fix #2 (two-phase spawn: SpawnRequest queue, per-tick chunk kick, ring-scan findStandingSpot, CHUNK_WAIT fallback) built green, deployed to the autoshot round only. Autoshot live harness validated (world open, tp, KWin screenshots); gotchas: live mode lacks run.py's world pre-copy (manual copy into round saves/), explicit `--timeout` kills a live game, and `environment: "server"` in fabric.mod.json means the mod never loads on the integrated client server → `/wathebots` unknown there (open decision: `"*"` vs server-only). **Paused by redero** before runtime-verifying fix #2; full report: `STATUS-2026-12-12.html`.
- **Policy (redero, 2026-12-12):** Wathe:Extended is reference/precedent only — never a dependency, never build onto it; it may or may not be present when playing. All bot code paths must work on vanilla WATHE alone.
- **2026-12-13 (P0 hardening & root cause):** Hardened P0 (`environment: "*"`, op-level-2 command guard, disconnected-bot pruning, `getCollisionShape` standing scan, 3×3 chunk kick), rebuilt green. Cold-start test initially still suffocated — `blockdump.py` revealed `run-server/The Harpy Express` contained vanilla underground terrain (granite/deepslate/stone) instead of the void-map train. Replaced with a clean copy from `autoshot-profile/saves/The Harpy Express`, restarted, `/wathebots fill 8` → **8/8 online immediately, 0 warnings, 8/8 alive past 35s.**
- **2026-12-13 (autoshot pass + P4 plan):** Ran `autoshot live` (round `harpy-p0`, 17/17 PASS) — confirmed **`Players boarded: 8 / 9`** on the HUD and bots roaming the bar car with varied skins. Caught & fixed bar-counter hopping (`Steering` strike #1 strafes instead of jumping, `NavTargets.snapToFloor` requires `isSideSolidFullSquare`), rebuilt green, deployed to `run-server/mods/`. Expanded `ROADMAP.md` with remaining P3 polish and an in-depth P4 Social plan (P4a grounded template chat + player-chat listening + credibility, P4b pluggable async LLM persona layer, P4c optional SVC TTS, P4d compatibility & debug commands). **Next session starts at:** Remaining P3 polish (quick bar-car `autoshot` check + `doorMode: "keys"` + multi-round soak), then P4a.
- **2026-12-13 (afternoon — nav stack + critique):** Sanity round on the test server (12 bots, Jack+Alfred killers, ~12 min healthy round) → **Jack+Beatrice suffocated post-stop** (wall-pinning after `resetPlayer` lobby teleport, not reset-clone burial) → seat re-sit guard shipped (`5f49cd`). Then the **P3.5 nav stack**: `TrainNavGrid` (incremental column sampling of `playArea`, 5 ms/10-tick budget, door portal nodes with key names, standable-partial + step rules, ASCII dump), `AsyncPathfinder` (2 daemon workers, A* octile, door/key gating, generation-based staleness), `NavGridManager` (rebuild on `ON_FINISH_INITIALIZE`), `Steering` waypoint following with stubborn-waypoint failsafe, `BotController.moveTo()`/`onPathResult()` + **un-bury/suffocation guard** (camera-in-block sampling → emergency teleport), `/wathebots nav [y]` + `nav rebuild`. **Redero critique (11 items)** recorded verbatim + annotated → **`CRITIQUE-2026-12-13.md`** (identity hiding, segment starts, weapon ritual, gaits, **jump disabled** → grid step constants tightened to 0.6, corpse-state reasoning, strict on-screen LOS, gap-center targeting, pacing, crowbar/roof route, killer time pressure).
- **2026-12-13 (nav PARTIAL solved + cutaway layout & roof route confirmed):**
  - Added `/wathebots nav probe <x> <z0> <z1>` and connected-component labeling (`computeComponents()`, `randomReachableFrom()`) in `TrainNavGrid` (`a9c82de`, pushed to `yRedero/wathebots`). `PARTIAL` paths dropped from **29/29 → 3** (0 from civilians/vigilante after `COMPLETE`; build time **1 ms**).
  - **Redero cutaway screenshots (9 top-down images) + answers clarified exact map mechanics:**
    1. **Thin/panel blocks (e.g. `x=130` ebony panel):** look solid to naive `isEmpty()` sampling even though a `0.6`-wide player hitbox fits through. Next nav upgrade: **actual `0.6×1.8` player-AABB fit check** in `TrainNavGrid` (with slight lateral offset inside the cell) so bots recognize passable thin-panel gaps instead of marking them `#`.
    2. **Cargo/flatcar ("get some fresh air"):** walkable for **everyone** — low priority when mood is healthy, higher priority when mood drops (low mood triggers hallucinations).
    3. **Roof route (killer crowbar → outside pane → ladder → roof):** killer buys `WatheItems.CROWBAR` (25), jams open an exterior gangway door (`z=-539/-533`), walks on the thin-looking outside pane (wide collision box), climbs the adjacent ladder to `y=127`. Tag exterior pane/ladder/roof as `F_EXTERIOR`/`F_ROOF` and exterior doors as `F_EXTERIOR_DOOR` — passable by killers with a crowbar, **and** by curious non-killers once the door is jammed open.
  - **Next implementation step:** (a) player-AABB fit check in `TrainNavGrid` for thin panels + `F_EXTERIOR`/`F_ROOF`/`F_EXTERIOR_DOOR` flags, (b) wire `KillerBehavior` to use `TrainNavGrid.randomReachableFrom` / `moveTo()`, (c) check `PlayerMoodComponent` in `reference/wathe` for active task detection (fresh air / sleep / drink).
- **2026-12-13 (playtest bugs noted — cabin 5 beds, head-height panels, flatcar fall, locked-inside button):**
  - Cabin 5: bots can get stuck walking into the opposite side of beds and head-height (`y+1`) `ebony_panel` overhangs — audit `TrainNavGrid` bed/panel `headBox` clearances next.
  - Outside carriage fall-off: fixed immediately with a **ledge guard** in `Steering` (don't step onto a column with no floor support within `y..y-1`).
  - Trapped inside another player's cabin: exiting from inside requires pressing the **custom button on the side of the door** (not the door itself) — needs `reference/wathe` block check + inside-door-button interaction in `Steering`/`NavTargets`.
- **2026-12-13 (evening — major AI, roof & protocol batch, commits `f65c892..5d8aa3b+`):**
  - ✅ Mood tasks fulfilled: `FRESH_AIR`, `EAT`, `DRINK`, and `SLEEP` (own cabin discovered via `WatheItems.KEY` lore → `TrainNavGrid.findDoorByKeyName`).
  - ✅ Active killer items: `CROWBAR` exterior door-jam, `FIRECRACKER` distraction drop, `BODY_BAG` corpse cleanup, `POISON_VIAL` food/drink tray poisoning, `SCORPION` bed trapping.
  - ✅ Verified live roof & ledge ambush route: `TrainNavGrid.RoofRoute` (`insideStand → doorPos → outsideStand → ladderBase → roofEdge → roofGangway → roofCenter`) bypasses outer `iron_trapdoor` + `stainless_steel_branch` bars into the wide clear center strip (`z=-537..-535`). `/wathebots roof <name> [ambush]` enforces killer role + crowbar/25-coin requirement and passed live RCON tests (`REACHED ROOF CENTER`, zero falling).
  - ✅ Trust & social polish: per-player `trust` score (bots never confide a quiet report to the suspect themselves), `BotReportBus.emitScream` & `announceBodyFound`, seated/idle small-talk + head nod/shake, tight-hallway passing phrases, killer-item & heard-sound clues, exterior-door curiosity, vigilante item/scream reactions, cabin-exit `WatheButtonBlock` fallback, paired-disappearance clues (`PairObservation`).
  - ✅ P4b protocol foundation: `SpeechPayloads` (`SpeechIntentPayload` S2C, `SpeechCapabilityPayload` C2S, `SpeechResultPayload` C2S) + expanded `/wathebots memory <name>` clue readout.
- **2026-12-13 (night — full P4b distributed LLM + Kokoro 16-voice 3D TTS + Whisper STT + `[ACTION:...]` loop, commits `94a2911..cbdc52f`):**
  - ✅ Server `SpeechCoordinator` (round-robin LLM dispatch, urgent player-reply reservation, sanitization) + `SpeechNlu` (always replies to nearby player speech, gaslight killer defense, roster/wagon context) + `/wathebots speech status`, `/wathebots say`, `/wathebots hear`.
  - ✅ Client zero-config auto-detection (`WatheBotsClient` hot-reloads `wathebots-client.json` on join & probes `:11434` every 10s; removed template fallback completely).
  - ✅ Upgraded local voice stack (`wathebots-voice start|stop|status`): **Ollama `gemma3:4b`** (`215 ms` warm on RX 9070 XT), **Kokoro-82M v1.0** (`16` distinct male/female voices in `~225–270 ms` + 3D OpenAL `SpatialAudioEngine` compatible with Sound Physics Remastered), and **`whisper.cpp` `whisper-server`** (`ggml-base.en.bin`, `273 ms` CPU STT on `V` Push-to-Talk).
  - ✅ LLM-to-gameplay `[ACTION:...]` bridge: dynamic wagon landmarks in `TrainNavGrid` (`bar`, `dining`, `cabins`, `outside`, `front`, `back`) + validated server execution for `GOTO_CAR`, `FOLLOW`, `SUSPECT`, `VOUCH`, and `BACK_AWAY`.
  - ✅ Separated user documentation into `CLIENT-GUIDE.md` and `SERVER-GUIDE.md`.
  - **Next:** In-game multi-round playtest polish & cabin 5 bed/panel edge-case checks.
- **2026-12-13 (night — P4b verification audit + P5 speech spec):**
  - ✅ **Verification pass over the whole night batch** (`fd66911..604f671`, 24 commits): git tree clean & pushed, no `src/*.java` newer than the 19:44 build, jar `4243696d…` consistent across `build/libs`, `run-server/mods` and the Modrinth profile; server live since 18:53 with 5 bots in the lobby. Flags: `run-autoshot/harpy-p0` jar stale (pre-probe, only matters on rerun) and the running server predates the final 19:44 build. Live `speech status`: `llmWorkers=0 … droppedNoLlm=63` — no LLM client was connected, which seeded the P5 findings.
  - ✅ **Full speech-stack code audit** (`ClientSttCapture` → `SpeechNlu` → `SpeechCoordinator` → `ClientLlmWorker` → `BotUtterancePayload`/TTS, `BotMemory`, `SpeechPayloads`): 12 concrete gaps catalogued (G1–G12) — no real name targeting, single LLM lane for everything (silence without workers), stateless one-shot prompts, raw clue dump without redaction rules, no scheduling (aligned `tickAmbientLook` timers = round-start flood), `isWhisper` always false, bare-bones STT, no chat parity, dead `SpeechIntentPayload`, no question understanding, uncontrolled voice overlap, no server-side LLM option.
  - ✅ **Redero's P5 brief** (5 points: name hearing/answering, smalltalk-vs-conversation separation, memory-backed talking points without role leaks, no round-start flood, document & expand) → **`P5-SPEECH-SPEC.md`** written: Features A–H (NameResolver & addressing, two-lane PhraseBank/conversation split, DialogueSessions + MemoryDigest redaction policy + leak guard, SpeechScheduler priorities & stagger, STT modes/biasing/confidence, chat parity, voice identity/prosody/subtitles), payload/config/command tables, P5a–P5e phasing with acceptance criteria, 7 open questions.
  - ✅ **Review round — all 7 questions answered & folded in (spec v2):** always-on listening is the flagship STT mode (VAD gates before whisper, server routes; wake word demoted), any spoken name summons witness testimony (**A.8**), German deferred post-playtest, server-hosted LLM → backlog (only if published), leak guard = unbacked-vocab net only ("bots say whatever they want" → grew **Feature I: game theory** — disclosure modes, witness/killer dilemma matrix, teammate knowledge, deception budget), 12 s STT cap, `SpeechIntentPayload` deleted outright, barge-in ducking strictly one-directional. New phasing: P5d re-scoped "Always-on STT", **P5f game-theory tuning** added post-playtest. **Nothing built yet — Redero: plan-tuning only until he says go.**
  - **Next:** P5a implementation (scheduler + phrase bank + round-start stagger) — *starts when Redero says go.*
- **2026-12-14 (P5a build & verification, commit `7835e55`):**
  - ✅ **Redero's authoritative `P5-IMPLEMENTATION-GUIDE.MD`** (664 lines) reconciled against the in-progress build: gaps A–D (dequeue-time spatial validity, lobby budget, 0.15 cooldown clamp, speaker rotation) were already coded; gaps E–H closed same day (PhraseBank lang layer + global anti-repeat + tone/`{area}`, wire `priority` through payload → ClientTtsPlayer → SpatialAudioEngine with P0 bypass + 40 % ducking + self-overlap replacement, `speechEnableChatInput` gate, `speech test`/`transcript [name]` commands, `BODY_FOUND_FRESH` rename). Guide-vs-spec conflict resolved: scheduler's FIRST_WORDS bands stay (spec v2 decision), no `BotPersonality` change.
  - ✅ **Three headless round tests** on `run-server` (`wathe:start wathe:murder wathe:harpy_express_night`, 8 bots, zero LLM clients): round 1 exposed the +233 t early utterance (Ivy) and cross-bot duplicates → firstWords gate widened to all quiet social jobs + global anti-repeat net; round 2 (post-fix) clean but an opening P0 scream and a reaction landed 1 t apart → `noteWindow` now records openings **before** the P0 early return; round 3 final: first words +492 t, openings at exact ≥300 t stagger, window ≤3/3, zero duplicates, `valid=` drops live, settling flip at +1852 t.
  - ✅ **Chat-parity smoke:** `/wathebots speech test Wilhelmina "hey Wilhelmina, you seen Delia anywhere?"` → Delia (nearest) **and** Wilhelmina (name-addressed) both replied via Lane C greeting within the same tick — NLU listener sort + name priority confirmed. Autoshot mode-A track (`chatparity`, profile `autoshot-profile`) for the real typed-chat packet path; first attempt crashed in wathe's `MidnightConfig` first-write (no pre-seeded config in the bare round folder) → rerun with `--profile`.
  - ✅ **Packet-level chat proof (autoshot mode A, round `chatparity`, 22/22 steps):** both paths land in `SpeechNlu`'s `CHAT_MESSAGE` hook — `chat hey` (the `ServerboundChatPacket` typing+Enter sends) → `[wathebots] heard CHAT (Dev): "hey" (listeners=6)`, and the real chat screen (`type "hi there"` + Enter) → `"hi there" (listeners=6)`; with zero LLM workers both degrade to the Lane-C shrug line, window counted 2/3. Env: every mode-A run since 07:04 hung in `glfwSwapBuffers` because the KDE session was **locked** (`ScreenSaver.GetActive → true`, KWin stops repainting) — workaround `gamescope --backend headless` (Xvfb absent); plain `autoshot live` remains correct on an unlocked desktop.
  - ✅ **Harness gap closed (autoshot `7ca93e9`):** keybindings could be pressed but no text typed; added `type "<text>"` (characters into the open screen's focused widget, opens chat when none) and `chat "<text>"`. The offline dev client refuses to *open* chat at all (profile chat flag), which is why the `chat` step exists — `key t` alone produces no screen, while `key e` opens the creative inventory fine.
  - Full write-up: **`P5A-REPORT-2026-12-14.html`**.
  - **Next:** P5b — Names & addressing (`NameResolver`, DIRECT/GROUP/AMBIENT, mention-triggered testimony A.8, whisper earshot).
- **2026-12-14 (afternoon — P5b names & addressing, autoshot round `p5bnames`):**
  - ✅ `NameResolver` live: DIRECT (single addressee), GROUP, AMBIENT all resolve from typed chat; misheard names (`Morris` → Boris) and 26-blk overheard reactions (`name-overheard`) verified; 7× `heard CHAT (Dev)` in one round.
- **2026-12-14 (evening — P5b2 Gemini hotfix batch: integration + verification):**
  - ✅ **Integrated** Gemini's P5b2 delivery (8 items: STT visibility, NLU responsiveness, nav hardening, killer strategies, empty hands, outside suspicion, `PersuasionEngine`, phrase-by-phrase speech HUD) — 21 files +1889/−239 on top of `3185d17`, one compile fix (missing import in `BotsCommand`); mod repo `e45837d`, docs repo `a423d*` (`Wathe Bots/Gemini/` bundle).
  - ✅ **Headless verification on `run-server`** (full `wathe:start wathe:murder wathe:harpy_express_night` round, 6 bots): nav grid 100% sampled in 4 ms; all **6 killer strategy profiles** observed rotating (STALK_ISOLATED/BLACKOUT_STRIKER/POISON_SABOTEUR/SOCIAL_BLENDER/FIRECRACKER_LURER), 4 working stabs, scorpion ×3, tray poison, body bagged; witness report chain (`HEARD_KNIFE` → `BODY_FOUND_FRESH` → REPORT → `GASLIGHT_DEFENSE`); empty-hands contraband model confirmed; **persuasion verdicts** `NO_GUN` / `REFUSE_TRUST_TARGET 0.10` / `HESITATE_NEED_PROOF 0.24`; NLU `heard CHAT` DIRECT/AMBIENT/mentions ✓.
  - ✅ **Client round (autoshot `p5b2`, gamescope-headless):** `llmWorkers=1` (Ollama gemma3:4b), lane-S transcript + ENDGAME lines + mood tasks live, pathfinder avg 0 ms / max 2 ms over 227 requests.
  - 🐛 **Open findings → `P5B2-VERIFY-P5B3-PLAN.md`** (evidence + asks for Gemini): **F1** wall-rescue oscillation (Cecil 117× same spot), **F2** stuck snap+repath loops (silas 69×), **F3** persuasion addressed-form silently skipped (`handled`-set ordering in `SpeechNlu`), **F4** clean-sighting/trust inflation (417 in 10 min), **F7** phrase HUD invisible in live-round shots, **F8** typed-chat delivery + earshot confound in the test recipe.
  - ⏭ **Next:** P5B3 spec by Gemini from that plan; then the small **dev-unlock side-mod** (WATHE supporter-gated commands: `Wathe.isSupporter` mixin + dispatcher `requires` sweep + `GameWorldComponent.lockedToSupporters=false`) — designed, build deferred.