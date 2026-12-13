# API Notes — WATHE Integration (1.4.1, MC 1.21.1)

Source: `~/projects/mods/wathebots/reference/wathe` (Mojmap names in repo — **remapped to Yarn** for our build; both given where they differ).

## Lifecycle (GameFunctions + GameEvents)

```
startGame(world, mode, effect, time)
  └ counts players INSIDE readyArea (bots count!) → minPlayerCount check → status STARTING
initializeGame
  ├─ GameEvents.ON_GAME_START.invoker().onGameStart(dev.doctor4t.wathe.api.GameMode)
  ├─ role assignment (ScoreboardRoleSelectorComponent), keys, items, money
  └─ GameEvents.ON_FINISH_INITIALIZE.invoker().onFinishInitialize(World, GameWorldComponent)
...round...
finalizeGame
  ├─ GameEvents.ON_GAME_STOP.invoker().onGameStop(GameMode)
  ├─ cleanup (modes, scoreboard, drops)
  └─ GameEvents.ON_FINISH_FINALIZE.invoker().onFinishFinalize(World, GameWorldComponent)
```

All four are Fabric array-backed `Event<...>` with OR-free sequential invocation — register listeners any time.
Listener signatures (verified via javap on the remapped jar):

| Event | Callback params |
|---|---|
| `ON_GAME_START` | `(dev.doctor4t.wathe.api.GameMode)` |
| `ON_FINISH_INITIALIZE` | `(net.minecraft.world.World, GameWorldComponent)` |
| `ON_GAME_STOP` | `(dev.doctor4t.wathe.api.GameMode)` |
| `ON_FINISH_FINALIZE` | `(net.minecraft.world.World, GameWorldComponent)` |

⚠️ Note `dev.doctor4t.wathe.api.GameMode` (MURDER / DISCOVERY / …, has `minPlayerCount`, `defaultStartTime`) — **not** `net.minecraft.world.GameMode` (Yarn's enum). Same simple name, different worlds.

## Components we read

### GameWorldComponent (world)
```java
GameWorldComponent game = GameWorldComponent.KEY.get(serverWorld);
Role role = game.getRole(PlayerEntity);        // or getRole(UUID)
HashMap<UUID, Role> roles = game.getRoles();   // full role table
GameMode game.getGameMode();                   // wathe GameMode
GameWorldComponent.GameStatus game.getStatus(); // WAITING/STARTING/PLAYING/...
```
→ Bot role read happens in `ON_FINISH_INITIALIZE` (roles assigned before it fires).

### MapVariablesWorldComponent (world)
```java
Box getReadyArea();          // lobby box — spawn scatter + autostart count region
Box getPlayArea();           // train interior — wander targets
PosWithOrientation getSpawnPos();          // player spawn
PosWithOrientation getSpectatorSpawnPos();
Box getResetTemplateArea();  // map reset region
Vec3i getPlayAreaOffset();
```
`Box` = `net.minecraft.util.math.Box`, public final fields `minX/Y/Z`, `maxX/Y/Z`, plus `getCenter()`, `getBottomCenter()`, `contains(Vec3d)`. No size getters — compute from fields.

### Role (api)
```java
Identifier identifier();  // e.g. wathe:innocent / :killer / :vigilante / :detective ...
int color();
boolean isInnocent();
boolean canUseKiller();   // ← the real "is a killer" test (detective-ish roles too)
MoodType getMoodType();
int getMaxSprintTime();
boolean canSeeTime();
```

### PlayerShopComponent (player, CCA entity)
`tryBuy(int index)` — one-liner buy; index = slot in the map's store list. (P2.)

### Others seen
`PlayerMoodComponent`, `PlayerNoteComponent`, `PlayerPoisonComponent`, `PlayerPsychoComponent`, `PlayerVariablesComponent` (money?), `ScoreboardRoleSelectorComponent`, `TrainWorldComponent`, `WorldBlackoutComponent`, `AutoStartComponent`, `GameTimeComponent`, `GameRoundEndComponent`.

## Events — doors

```java
// dev.doctor4t.wathe.api.event.AllowPlayerOpenLockedDoor
Event<AllowPlayerOpenLockedDoor> EVENT = createArrayBacked(..., listeners -> player -> {
    for (listener : listeners) if (listener.allowOpen(player)) return true;  // OR-semantics!
    return false;
});
boolean allowOpen(PlayerEntity player);   // Yarn: net.minecraft.entity.player.PlayerEntity
```
Any listener returning `true` opens the door → register `player -> BotRegistry.isBot(player)` and locked train/room doors open for bots without keys. (TrainDoorBlock additionally opens on speed==0; SmallDoorBlock/room doors need key lore or lockpick **or** this event.)

## Network payloads (action injection targets)

`dev.doctor4t.wathe.network.*` — every payload has a `Receiver` (server-side, registered via `ServerPlayNetworking.registerGlobalReceiver` in `Wathe.java`):

| Payload | Purpose | Notes for bots |
|---|---|---|
| `KnifeStabPayload` | stab | receiver checks distance ≤3 blocks (+ LOS-ish); needs knife in hand? (verify per receiver) |
| `GunShootPayload` | fire gun | main hand must hold item in `GUNS` item tag; per-gun cooldown; backfire when shooting innocent-adjacent cases; derringer/muzzle-flash handling |
| `GunDropPayload` | drop gun | after failed shoot |
| `AttackUsePayload` | generic use | |
| `StoreBuyPayload` | shop buy | alternative to direct `PlayerShopComponent.tryBuy` |
| `NoteEditPayload` | notes | |
| `AnnounceWelcomePayload` / `AnnounceEndingPayload` / `ShootMuzzleS2CPayload` / `TaskCompletePayload` | S2C / misc | not injection targets |

**Injection pattern** (fake players have no inbound packets — `FakeClientConnection` is server-side only):
```java
// implement ServerPlayNetworking.Context over the bot:
//   player()  → bot (ServerPlayerEntity)
//   server()  → MinecraftServer
//   sender()/responseSender() → bot.networkHandler (or no-op)
new KnifeStabPayload(target.getEntityId()).receiver().receive(payload, botContext);
```
(Exact receiver access: `Wathe` registers them; either call the payload's receiver instance directly or replicate the receiver body — decide in P2 by reading `Wathe.java` registration block.)

## Yarn mapping cheat-sheet (what bit us)

| Mojmap (WATHE/Carpet sources) | Yarn (our build) |
|---|---|
| `ServerPlayerEntity` | `net.minecraft.server.network.ServerPlayerEntity` |
| `ServerLevel` | `net.minecraft.server.world.ServerWorld` |
| `PlayerList` | `net.minecraft.server.PlayerManager` |
| `PlayerList#getPlayer(String)` | `PlayerManager#getPlayer(String)` (exact match — do own case-insensitive scan) |
| `PlayerList#getPlayers()` | `PlayerManager#getPlayerList()` |
| `Level` / `Level.OVERWORLD` | `net.minecraft.world.World` / `World.OVERWORLD` (`RegistryKey<World>`) |
| `Entity` (`world.entity`) | `net.minecraft.entity.Entity` |
| `Player`/`PlayerEntity` | `net.minecraft.entity.player.PlayerEntity` (no separate Player interface in Yarn 1.21) |
| `GameType` | `net.minecraft.world.GameMode` (enum: SURVIVAL, CREATIVE, …) |
| `Vec3` | `net.minecraft.util.math.Vec3d` |
| `DisconnectionDetails` (newer) | `DisconnectionInfo(Text)` (1.21.1) |
| `world.getRandom()` | returns `net.minecraft.util.math.random.Random` — **does NOT extend java.util.Random** |
| `server.getGameTime()` | `server.getOverworld().getTime()` → **long** |
| brigadier arg types | plain strings/ints: use `com.mojang.brigadier.arguments.*` directly (no net.minecraft wrappers for word/int) |

## Carpet spawn (remapped signature, verified)

```java
public static boolean createFake(String username, MinecraftServer server, Vec3d pos,
        double yaw, double pitch, RegistryKey<World> dimension, GameMode gamemode, boolean flying);
```
Async placement → resolve via own name scan a tick later. Removal: `PlayerManager.remove(ServerPlayerEntity)` (clean vanilla disconnect path; Carpet's `/player kill` only kills the entity, dead body stays in tab list).