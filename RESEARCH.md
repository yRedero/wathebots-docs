# Wathe Bots — Research Findings

Everything below was verified in source: WATHE `1.4.1-1.21.1` (github.com/doctor4t/Wathe, cloned in `~/projects/mods/wathebots/reference/wathe`) and Carpet `1.4.147` (github.com/gnembon/fabric-carpet, cloned in `reference/carpet`). Pack: Harpy Express 1.4.1 (Modrinth `harpy-express`), MC 1.21.1, Fabric.

## 1. Does WATHE accept fake players? — YES

### Player selection has no reality filter
`game/GameFunctions.java` → `getReadyPlayerList()`:
```java
serverWorld.getPlayers(p -> readyArea.contains(p.getPos()))
```
Every `ServerPlayerEntity` standing inside the ready-area box becomes a game participant. No `isReal()`, no connection check, nothing.

### Everything downstream is player-object based
- Role assignment: `cca/ScoreboardRoleSelectorComponent` (dividend/weight logic) → roles stored in `GameWorldComponent` (world CCA component) as `HashMap<UUID, Role>`; read via `GameWorldComponent.KEY.get(world).getRole(player)`.
- Teleports, inventory clears, key/letter distribution (MapEffects), shop balances (`PlayerShopComponent`), moods (`PlayerMoodComponent`) — all operate on `ServerPlayerEntity` + Cardinal Components.
- The `player.getClass().equals(ServerPlayerEntity.class)` check in `Wathe.java` (~L139) is **only** in `executeSupporterCommand` (a command-source guard for the supporters-lock feature), NOT in the game path. Subclassed fake players (Carpet's `EntityPlayerMPFake extends ServerPlayer`) are safe.

### Precedent
**Wathe: Extended** (github.com/rezelyn/Wathe-Extended) ships "Add Fake Players" / "Remove Fake Players" creative items that spawn Carpet bots — the pattern is known to work with this game.

## 2. WATHE action surface (what a bot must trigger)

Weapons/shop/notes are **C2S custom payloads** registered in `Wathe.java` via `ServerPlayNetworking.registerGlobalReceiver(...)`:

| Payload | Receiver logic | Bot strategy |
|---|---|---|
| `KnifeStabPayload(int target)` | entity-by-id lookup, distance ≤ 3 check, `GameFunctions.killPlayer(target, true, player, KNIFE)`, stab sound, knife cooldown | Call receiver directly with fake `ServerPlayNetworking.Context` |
| `GunShootPayload(int target)` | main hand must be in `WatheItemTags.GUNS` + cooldown check; derringer USED component; backfire chance on innocent kills; muzzle-flash S2C to trackers | Same — direct call (bot needs gun in main hand) |
| `StoreBuyPayload(int index)` | one-liner: `PlayerShopComponent.KEY.get(player).tryBuy(index)` | Call CCA directly, no payload needed |
| `NoteEditPayload(l1..l4)` | `PlayerNoteComponent.setNote(...)` | CCA directly |
| `AttackUsePayload` | `((AttackUseItem) mainHand).triggerAttackUseServer(player)` | CCA/item directly |
| `TaskCompletePayload` | client-only (mood arrow) | ignore |

`ServerPlayNetworking.Context` is a small interface (`player()`, `server()`) — trivially implementable for a fake player, so the *official* receiver code runs unmodified.

### Kills
`GameFunctions.killPlayer(victim, ...)` sets victim to **SPECTATOR** game mode (not hardcore dead) and spawns a `PlayerBodyEntity` at the death spot. Bodies are discoverable in-world → bots can "find bodies".

## 3. WATHE game lifecycle & API

### Official addon events — `api/event/GameEvents.java`
- `ON_GAME_START(GameMode)` / `ON_GAME_STOP(GameMode)`
- `ON_FINISH_INITIALIZE(world, GameWorldComponent)` — after roles/keys/items distributed
- `ON_FINISH_FINALIZE(world, GameWorldComponent)`

### Other addon events (`api/event/`)
- `AllowPlayerOpenLockedDoor(player) -> boolean` — checked in `SmallDoorBlock.onUse` (room doors) and `TrainDoorBlock.onUse` (car doors, also opened when train speed == 0). **A listener returning true for bots = bots never get stuck at locked doors.** (Door key logic: main-hand KEY item whose lore first line equals the door's keyName, or lockpick.)
- `AllowPlayerDeath`, `AllowPlayerPunching`, `CanSeePoison`, `ShouldDropOnDeath`

### CCA components of interest (`cca/`)
- `GameWorldComponent` (world): `isRunning()`, `GameStatus` enum, `getRole(player)`, `isInnocent()`, `canUseKillerFeatures()`, `getGameMode()`, `getBackfireChancePerInnocentKill()`
- `MapVariablesWorldComponent` (world): `readyArea` (Box), `playArea` (Box), `playAreaOffset`, `spawnPos`, `spectatorSpawnPos`, `resetTemplateArea` — **the train's geometry, readable at runtime**
- `PlayerShopComponent` (player): `balance`, `tryBuy(index)`, `addToBalance`
- `PlayerVariablesComponent`: `innocentKills` (backfire tracking)
- `PlayerMoodComponent`, `PlayerNoteComponent`, `PlayerPoisonComponent`, `PlayerPsychoComponent`
- `TrainWorldComponent`: train `speed`
- `AutoStartComponent`: counts readyArea players ≥ minPlayerCount for autostart

### Game modes (`api/WatheGameModes.java`)
`wathe:murder` (Killer/Vigilante/Innocent), `discovery`, `loose_ends`, `secret_murder` (10% secret chance). Role dividend default 5 → e.g. 12 players = 2K/2V/8I.

## 4. Carpet fake-player internals (1.4.147)

### Spawning — `carpet/patches/EntityPlayerMPFake.java`
```java
public static boolean createFake(String username, MinecraftServer server, Vec3 pos,
        double yaw, double pitch, ResourceKey<Level> dimensionId,
        GameType gamemode, boolean flying)
```
- Resolves/creates offline UUID (`CarpetSettings.allowSpawningOfflinePlayers`, default true)
- Async profile fetch → `new EntityPlayerMPFake(...)` (**extends ServerPlayer** — a full subclass)
- `placeNewPlayer(new FakeClientConnection(PacketFlow.SERVERBOUND), ...)` → real entry in the player list
- Snaps to position, sets STEP_HEIGHT 0.6, changes gamemode, broadcasts
- `EntityPlayerMPFake extends ServerPlayer` → every `instanceof ServerPlayerEntity` check in WATHE passes

### Control — `carpet/helpers/EntityPlayerActionPack.java`
`player.getActionPack()` (via `ServerPlayerInterface`) with a fluent API:
`setForward/setStrafing` (float −1..1), `look(yaw, pitch)` / `look(Direction)` / `lookAt`, `setSprinting`, `setSneaking`, `jump`, `use`/`attack` (with retry semantics mimicking `MinecraftClient.handleInputEvents`), `hotbar(slot)`, `mount/dismount`, `stop`.
- **Movement is full vanilla physics**: the pack writes the player's input fields (`zza`/`xxa`) every tick; bots walk/sprint/jump/collide like real players.
- Ticked automatically from `carpet/mixins/ServerPlayer_actionPackMixin.java` — no manual ticking needed.
- Commands mirror it: `/player <name> move|sprint|look|use|hotbar|jump|...`

### Useful extras
- `carpet.script.utils.Tracer` — server-side raytrace utility (line-of-sight checks)
- Carpet rules: `allowListingFakePlayers` (tab-list visibility, default false), `allowSpawningOfflinePlayers` (default true)
- Wiki clone: `reference/carpet-wiki/` (see `List-of-Carpet-extensions.md`, `Current-Available-Settings.md`)

## 5. Dependency coordinates (for build.gradle)

| Dep | Coordinate | Repo |
|---|---|---|
| Fabric API | `net.fabricmc.fabric-api:fabric-api:0.116.17+1.21.1` | fabricmc |
| WATHE | `maven.modrinth:wathe:1.4.1-1.21.1` | **Modrinth Maven** (`https://api.modrinth.com/maven`) — Ladysnake Maven has metadata but 404 files for 1.4.1 |
| Carpet | `maven.modrinth:carpet:1.4.147` | Modrinth Maven |
| CCA | `org.ladysnake.cardinal-components-api:cardinal-components-{base,entity,world,scoreboard}:6.1.1` | Ladysnake Maven (`https://maven.ladysnake.org/releases`) |
| Yarn | `1.21.1+build.3` | — |
| Loom / Gradle | `1.13-SNAPSHOT` / `8.14.3` | proven combo from WATHE's own build |

CCA 6.1.1 is also embedded inside `wathe.jar` (`META-INF/jars/`) — declared explicitly for compilation, same as Wathe-Extended does.

Local jar copies (offline/reference): `libs/fabric-carpet-1.4.147+v240613.jar`, `libs/wathe-1.4.1-1.21.1.jar`.