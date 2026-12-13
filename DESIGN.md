# Wathe Bots — Design

**Goal:** fake players that fill WATHE lobbies on a dedicated server and actually *play* the murder-mystery game — with personalities varied enough that they feel like imperfect humans, not AI.

**Brief (from redero):** dedicated server he owns · smart bots with randomized fallibility · no chat/voice requirement for v1 · new Fabric mod under `~/projects/mods/wathebots`.

## Architecture decision

**In-server fake players on Carpet** (not external Mineflayer bots):
- Carpet is already embedded in the Harpy Express pack; `/player`-style fakes are full `ServerPlayer` subclasses → WATHE selects, roles, keys, shops, weapons all work through the same code paths (verified in `RESEARCH.md` §1–2).
- One JVM: the bot brain can read game state (CCA components) and trigger actions (payload receivers, CCA) directly — no plugin-messaging reverse engineering.
- Works on dedicated server, LAN and SP alike.

Tradeoff accepted: we write the movement/behavior AI ourselves. Mitigation: Carpet's `EntityPlayerActionPack` gives vanilla-physics movement (input fields written per tick), and the train is a corridor graph — steering + door waypoints is tractable.

## Module layout

```
redero.wathebots/
├── WatheBots.java               # ModInitializer: wiring, server tick event
├── config/
│   └── BotConfig.java           # JSON config (config/wathebots.json): name pool,
│                                #   personality ranges, door mode, debug flags
├── bot/
│   ├── BotRegistry.java         # name → BotController; spawn/fill/remove; tick dispatch
│   ├── BotController.java       # per-bot state machine + brain tick (the "driver")
│   ├── BotPersonality.java      # randomized traits + seeded Random (see below)
│   ├── BotMemory.java           # sightings, body reports, last-known positions
│   └── movement/
│       ├── Steering.java        # ActionPack-driven move-toward-target + stuck handling
│       └── NavTargets.java      # waypoint selection: cars, doors, shop, lobby
├── role/
│   ├── RoleBehavior.java        # interface: onGameStart / tick / onSighting / onBody ...
│   ├── InnocentBehavior.java
│   ├── KillerBehavior.java
│   └── VigilanteBehavior.java
├── game/
│   ├── WatheGameBridge.java     # GameEvents listeners; role/state reads; phase enum
│   └── WatheActions.java        # stab/shoot/buy injection (fake Context → receivers)
└── command/
    └── BotsCommand.java         # /wathebots ...
```

## Core pieces

### 1. Spawning (`BotRegistry`)
- `EntityPlayerMPFake.createFake(name, server, pos, yaw, pitch, OVERWORLD, GameType, false)` → then `placeNewPlayer` happens inside createFake (async profile fetch) — registry resolves the `EntityPlayerMPFake` instance once it appears in the player list (or via name lookup after a tick).
- Spawn point: `MapVariablesWorldComponent.getReadyArea()` center (or `getSpawnPos()`), scattered inside the box.
- Names: pool from config (train/passenger-themed), no collisions with online players or existing bots.
- Carpet rules to set at startup (via `CarpetSettings`/carpet command): `allowListingFakePlayers true` (so they show in tab list like real players).

### 2. Personality (`BotPersonality`)
Seeded per bot at spawn; all traits 0..1, sampled from config ranges:

| Trait | Drives |
|---|---|
| `aggression` | killer: kill frequency/target boldness; innocent: fight-back vs flee |
| `caution` | flee distance, door-hovering, suspicious-player spacing |
| `curiosity` | wander radius, car-hopping frequency, body-investigation urge |
| `skill` | stab timing, gun accuracy (miss = shoot past/wall), shop efficiency |
| `steadiness` | inverse error rate: reaction delays, wrong turns, "distracted" moments |
| `socialness` | (v2+) huddle tendency, chat frequency |

Plus discrete quirks (1–2 per bot): `RUNNER` (flees very far), `LOOTER` (shops constantly), `SLOW` (long reaction delays), `NOSY` (follows people, peeks rooms), `CALM` (rarely flees). Quirks multiply/override trait effects → two killers with same role but different *feel*.

### 3. Movement (`Steering`)
- Every N ticks (staggered per bot, ~4–10t): pick target (waypoint), then per-tick: `lookAt(target)` + `setForward(1)` + `setSprinting(dist > threshold && !sneaky)` + jump handling.
- **Stuck detection:** position delta < ε over ~30t → jump; still stuck → back up 10t → new waypoint.
- **Doors:** `AllowPlayerOpenLockedDoor` listener returns true for bots (config `doors.mode: event|keys`, default `event`). With `keys` mode (P3): bot holds its room key, walks to door, `lookAt` door + `hotbar(key)` + `use`.
- **Car graph (v1 simple):** `playArea` box from `MapVariablesWorldComponent` → wander targets = random points inside playArea, biased along the train's long axis; car-door positions discovered by scanning for `TrainDoorBlock`/`SmallDoorBlock` along the axis at init (or hardcoded per-map later). Bots naturally distribute across cars because targets are random within the whole area.
- No A* in v1: corridors + steering + stuck-jump is enough; upgrade path = waypoint graph per map.

### 4. Game integration (`WatheGameBridge`, `WatheActions`)
- `GameEvents.ON_FINISH_INITIALIZE` → phase IN_GAME: each bot reads `GameWorldComponent.getRole(bot)` → attaches `RoleBehavior`.
- `ON_GAME_START` / `ON_GAME_STOP`, `ON_FINISH_FINALIZE` → phase transitions, brain reset.
- **Action injection** — implement `ServerPlayNetworking.Context` over the fake player and call the *official* receivers:
```java
new KnifeStabPayload.Receiver().receive(
    new KnifeStabPayload(target.getEntityId()),
    new BotContext(bot, server));          // player() → bot, server() → server
```
  **Knife caveat (verified in `KnifeStabPayload.java`):** the receiver only checks `distanceTo <= 3.0` — it does *not* verify that the attacker holds a knife or that the knife is off cooldown. Bot AI must enforce both.
  **Gun:** `GunShootPayload.Receiver` checks `WatheItemTags.GUNS` in main hand, cooldown, derringer `USED`, and `distanceTo < 65.0`.
  **Shop:** `PlayerShopComponent.KEY.get(bot).tryBuy(index)` directly (indices are global in `GameConstants.SHOP_ENTRIES`, not per-map: 0=knife 100, 1=revolver 300, 2=grenade 350, 3=psycho 300, 4=poison 100, 5=scorpion 50, 6=firecracker 10, 7=lockpick 50, 8=crowbar 25, 9=body_bag 200, 10=blackout 200, 11=note×4 10).
- **Sight system:** every ~20t, bot ray-traces (Carpet `Tracer` or vanilla) at visible players within ~24b → `BotMemory.sighting(observer, target, pos, time, heldItemTag)`. Weapons are visible items in hands → "Clara held a revolver" is legitimate knowledge. Role knowledge: own role + (if WATHE reveals fellow killers — verify in `ScoreboardRoleSelectorComponent`/role announcement) killer team.

### 5. Role behaviors (state machines)
**Innocent:** wander cars (curiosity) → huddle near other innocents when co-located (socialness) → on sighting a *weapon in hand* or a body: flee (caution) / investigate (curiosity) / report in chat (v2) → occasional shop visit if balance > 0 → frozen panic when killer revealed nearby.
**Killer:** pick target = isolated innocent, weighted by aggression & last-known-position memory → stalk (maintain distance ~caution) → within 2.5b & LOS: reaction delay ~ (1−skill)·40t → stab via receiver → walk away casually, mix into crowd → shop with MONEY_PER_KILL. Miss chance from skill (stab anyway → victim survives? no: receiver always kills if in range — miss = *don't* stab / stab a wall / target escapes around corner).
**Vigilante:** same hunting loop but gun: accuracy roll from skill (miss → shoot at wall/floor behind target, real backfire risk if target innocent... wait, backfire only when *innocent shoots innocent* — vigilante shooting killer is safe; vigilante shooting innocent = gun drop + mood 0 + possible backfire. Bots must not shoot blindly: only fire with LOS + target confidence).

### 6. Commands (`/wathebots`, op level 2)
```
/wathebots spawn <name> [x y z]     spawn one bot (default: ready area)
/wathebots fill <n>                 spawn n bots with random names into ready area
/wathebots remove <name|all>
/wathebots list                     bots + state + role + personality summary
/wathebots personality <name>       show traits/quirks
/wathebots pause|resume <name|all>  freeze/unfreeze AI (bots still physical)
/wathebots reload                   re-read config
```
Config file `config/wathebots.json`: name pool, trait ranges, quirk weights, door mode, tick rates, debug logging.

## Phases

| Phase | Content | Done when |
|---|---|---|
| **P0 Bodies** | scaffold, spawn/fill/remove, ready-area placement, tab visibility, selection proof | bots get roles & survive a round idling |
| **P1 Movement** | steering, stuck handling, wander in playArea, doors (event mode) | bots roam the train plausibly, no wall-grinding |
| **P2 Roles** | role behaviors, stab/shoot injection, shop, memory/sight | full round plays out: kills happen, bodies found, vigilante fires |
| **P3 Personality** | traits+quirks tuning, fallibility, body reactions, key-mode doors | bots feel like different players; watch-test vs real player |
| **P4 Social** | chat accusations from memory, (later LLM personas, TTS) | bots argue in chat grounded in sightings |

## Risks / open items
1. **Movement quality** — biggest risk; step-teleports look fake, physics-walking can grind walls. Prototype in P1, tune stuck handling.
2. **Fake-player edge cases** — Simple Voice Chat with fake players (silent, hopefully no warnings), tab skins (default profiles; texture injection later), name-card rendering client-side.
3. **Killer-team recognition** — verify whether fellow killers are knowable in-game (role announcement / mood) so killer bots don't stab each other. (Worst case: killers avoid stabbing players whose *name* they've seen another killer stab.)
4. **Shop indexes** — verified in `GameConstants.SHOP_ENTRIES` (global static list, not per-map). See §4 above.
5. **Ladysnake Maven 1.4.1 gap** — worked around via Modrinth Maven; keep `libs/` jar copies.
6. **Autostart interplay** — `AutoStartComponent` counts readyArea players; bots in the box make autostart fire at lower real-player counts — that's a *feature* (fill → autostart works).
7. **Offline-mode / real-profile name casing** — Carpet's `OldUsersConverter` resolves matching Mojang profiles (seen in `run-server/server.log`: `florence` and `ernest` logged in lowercase). Use lowercase keys in `BotRegistry` (already done) and consider display-name consistency.
8. **Environment & permissions** — `fabric.mod.json` uses `"environment": "*"` (same jar runs on dedicated server & client) and `BotsCommand` enforces `.requires(s -> s.hasPermissionLevel(2))`.

## Distributed Client-Side Speech & Action Architecture (P4b — CPU-Only Server Friendly)

Because personal servers often lack a GPU and WATHE disables text chat during rounds, **server and clients split the work cleanly**:

1. **Server — Clue Buffer, `SpeechCoordinator` & `SpeechNlu` (zero GPU, zero audio bandwidth):**
   - `BotMemory` maintains a rolling list of structured `Clue` records (`type`, `subject`, `detail`, `tick`, `confidence`) plus per-player `trust` and `credibility`.
   - `SpeechNlu` processes incoming player STT transcripts (`PlayerSpeechPayload` C2S) and always dispatches urgent replies from 1–2 nearest bots (prioritizing bots addressed by name).
   - `SpeechCoordinator` dispatches compact `LlmJobPayload` requests round-robin to **one** opted-in LLM client (including the bot's current wagon from `TrainNavGrid.describeArea`, persona, and recent clues).
2. **Distributed LLM Phrase + `[ACTION:...]` Generation (1 opted-in client per line):**
   - Clients auto-probe `localhost:11434` every 10s (`WatheBotsClient`) and advertise `llm=true` via `SpeechCapabilityPayload` automatically (default model: `gemma3:4b`, ~215 ms warm).
   - When replying to a player, the LLM can append a structured action directive (`[ACTION:GOTO_CAR=bar|dining|cabins|outside|front|back]`, `[ACTION:FOLLOW]`, `[ACTION:SUSPECT=<Name>]`, `[ACTION:VOUCH=<Name>]`, `[ACTION:BACK_AWAY]`).
   - Server strips `[ACTION:...]` before TTS, validates it against role fairness & trust rules on the server thread (`BotController.applyLlmGotoLandmark` / `applyLlmFollow`), and broadcasts `BotUtterancePayload` to nearby clients.
   - No template fallback spam: if no LLM client is online, bots play silently.
3. **Local Client-Side Multi-Voice 3D TTS & STT (`ClientTtsPlayer`, `SpatialAudioEngine`, `ClientSttCapture`):**
   - Each client synthesizes audio locally via **Kokoro-82M** (`/v1/audio/speech`, 16+ distinct male & female voices selected deterministically via `voiceSeed`) and plays it through **3D positional OpenAL** (`AL10`) anchored to the bot's live entity position (compatible with **Sound Physics Remastered**).
   - Hold **`V`** (Push-to-Talk) to capture 16 kHz mono WAV locally → `whisper.cpp` `/inference` (`ggml-base.en.bin`) → `PlayerSpeechPayload`.