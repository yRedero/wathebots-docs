# API Notes — Carpet Fake Players (1.4.147)

Source: `~/projects/mods/wathebots/reference/carpet` · Wiki: `reference/carpet-wiki`

## Spawning

```java
// carpet.patches.EntityPlayerMPFake
public static boolean createFake(String username, MinecraftServer server, Vec3 pos,
        double yaw, double pitch, ResourceKey<Level> dimensionId,
        GameType gamemode, boolean flying)
```
- Returns immediately `true`; the player is placed **asynchronously** (profile fetch on server thread): `placeNewPlayer(new FakeClientConnection(SERVERBOUND), instance, cookie)` → `loadPlayerData` → `snapTo(pos)` → STEP_HEIGHT 0.6 → gamemode → broadcasts.
- To get the instance afterwards: `server.getPlayerList().getPlayerByName(name)` (a tick later) — or track `PlayerList` add events.
- UUID: offline-mode UUID from name (`UUIDUtil.createOfflinePlayerUUID`) when `allowSpawningOfflinePlayers` (default **true**); real profile fetched when name resolves.
- `EntityPlayerMPFake extends ServerPlayer` — full subclass, real `FakeClientConnection`, appears in `getPlayers()`, `PlayerLookup`, scoreboards, CCA entity components, everything.
- Removal: `/player <name> kill` + despawn, or `player.remove(RemovalReason.DISCARDED)`; Carpet's PlayerCommand has `remove`/`kill`/`respawn`/`shadow`.
- `createShadow(server, player)` — mirror of a real player (for spectator cam), not needed for us.

## ActionPack (the control surface)

```java
// via carpet.fakes.ServerPlayerInterface
EntityPlayerActionPack ap = ((ServerPlayerInterface) player).getActionPack();
```
Fluent, queued per tick, **ticked automatically** (`ServerPlayer_actionPackMixin` on `ServerPlayer.tick`):

| Method | Effect |
|---|---|
| `setForward(float -1..1)` / `setStrafing(...)` | movement input (written to player input fields `zza`/`xxa` → **vanilla physics**) |
| `look(float yaw, float pitch)` / `look(Direction)` / `lookAt(...)` | rotation |
| `setSprinting(boolean)` / `setSneaking(boolean)` | with proper start/stop events |
| `jump()` (ActionType.JUMP) | `jumpFromGround()` when onGround |
| `use(...)` / `attack(...)` | block/entity interaction with client-like retry semantics |
| `hotbar(int slot)` | held-slot switch (`ClientboundSetHeldSlotPacket` to the fake) |
| `mount/dismount`, `stop()` | vehicle / clear queue |

Notes:
- Actions are **queued** (`actions` / `pendingActions` EnumMaps) and applied on the fake's tick — set inputs continuously for walking, one-shot for use/attack/hotbar.
- `use`/`attack` mirror `MinecraftClient.handleInputEvents` ordering (attack-then-use retry) — so `hotbar(key)` + `use` opens doors like a real client click.
- Movement while a stuck detection matters: read `player.getX/Y/Z` deltas yourself.

## Commands (mirror of ActionPack, for manual testing)
`/player <name> spawn|remove|kill|respawn|wakeUp|shadow|mount|dismount|sneak|unsneak|sprint|...|move <x z>|look <yaw pitch>|use|attack|hotbar <n>|jump|stop`

## Settings & rules
- `allowSpawningOfflinePlayers` (default true) — offline UUIDs for fake names
- `allowListingFakePlayers` (default **false**) — show fakes in the multiplayer/tab list → **set true** so bots look like players
- Set via carpet rules: `CarpetSettings` fields directly (server side) or `/carpet allowListingFakePlayers true`

## Line-of-sight helper
`carpet.script.utils.Tracer` — static raytrace utilities used by scarpet (`rayTrace` etc.). For bot sight checks a plain vanilla `world.clip(new Box(...))`/`ServerWorld.rayTrace` or `Tracer.rayTraceBlocks`-style call works; simplest robust option: `level.clip(new Frustum/Box)` + distance, or entity `hasLineOfSight` (LivingEntity#canSee).

## Gotchas
- Fake players don't send chat/movement packets — anything client-driven (held slot display for *other* clients) is synthesized by Carpet's broadcasts; mostly invisible in practice.
- `FakeClientConnection` has no real socket: inbound custom payloads can't arrive from "the client" — **that's why we call WATHE's receivers directly** instead of packet-injecting.
- Name → profile fetch is async; spawn, wait a tick, then resolve by name.
- STEP_HEIGHT 0.6 → bots step over slabs/carpet edges like players (train floors are fine).