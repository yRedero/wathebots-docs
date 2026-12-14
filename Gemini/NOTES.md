# Wathe Bots — P5B2 Hotfix & Social Play Implementation Notes

- **Base commit:** `3185d17` (`yRedero/wathebots` `master`)
- **Target:** Fabric `1.21.1` / Yarn `1.21.1+build.3` / Java `21` / WATHE `1.4.1` / Carpet `1.4.147`
- **No new Gradle dependencies** added. `run-server/`, autoshot profile, and WATHE classes untouched.
- **Delivery note:** GitHub PR creation was unavailable from the build sandbox (no `gh` CLI or GitHub credentials), so this bundle ships:
  1. `code/src/main/java/redero/wathebots/...` — all **21 full replacement/new Java files** (19 modified + 2 new) mirroring the exact repo tree.
  2. `p5b2-changes.patch` — unified `git diff` against `3185d17` (includes the 2 new files).
  3. `NOTES.md` — this handoff sheet.

### Quick Apply into `~/projects/mods/wathebots`

```bash
# Option A — patch directly onto 3185d17
git apply --check p5b2-changes.patch && git apply p5b2-changes.patch

# Option B — copy full replacement tree directly
cp -r code/src .
```

---

## Confirmed User Preferences (Item 8 — Phrase HUD)

Redero answered the §10 UX questions before code generation:
1. **Default speaker scope:** Player's own STT transcript **only** by default (`showPhraseHud = true`, `phraseHudShowBots = false`). Players can turn bot phrases ON in `config/wathebots-client.json` (`"phraseHudShowBots": true`).
2. **Stacking & placement:** **Stacked by default** (`phraseHudMaxLines = 3`, configurable to `1` for single-line), centered **just above the hotbar** (`bottomY = screenH - 58`, WATHE `TimeRenderer` band).
3. **Chat echo:** Kept `sttChatEcho = true` (satisfies §11 `[STT]` chat echo check; configurable to `false`) and preserved `showSubtitles = true` for bot chat subtitles.

---

## File Inventory (21 files: 19 modified, 2 NEW)

| File | Status | Spec Items |
|---|---|---|
| `client/ClientVoiceConfig.java` | Modified | 1, 7, 8 |
| `client/PhraseHudRenderer.java` | **NEW** | 8 |
| `client/ClientSttCapture.java` | Modified | 1, 8, audit fix |
| `client/ClientLlmWorker.java` | Modified | 7 |
| `client/WatheBotsClient.java` | Modified | 1, 8 |
| `net/SpeechPayloads.java` | Modified | 8 (`HudTestPayload`) |
| `command/BotsCommand.java` | Modified | 8 (`/wathebots hudtest`) |
| `speech/PersuasionEngine.java` | **NEW** | 7 |
| `speech/NameResolver.java` | Modified | 2, audit fixes |
| `speech/SpeechNlu.java` | Modified | 2, 7, audit fix |
| `speech/SpeechCoordinator.java` | Modified | 2, 7 |
| `speech/PhraseBank.java` | Modified | 6, 7 |
| `nav/TrainNavGrid.java` | Modified | 3, 6 |
| `nav/AsyncPathfinder.java` | Modified | 3 |
| `bot/movement/Steering.java` | Modified | 3, 5 |
| `game/WatheActions.java` | Modified | 5 |
| `bot/BotRegistry.java` | Modified | 2, 4 |
| `bot/BotController.java` | Modified | 3, 4, 5, 6, 7 |
| `role/KillerBehavior.java` | Modified | 4, 5 |
| `role/InnocentBehavior.java` | Modified | 6 |
| `role/VigilanteBehavior.java` | Modified | 5, 6 |

---

## Item-by-Item Summary

### Item 1 — STT Visibility & Mic Diagnostics
- **`ClientVoiceConfig.java`:** Added `showSttFeedback = true`, `sttChatEcho = true`, `sttAutoWhisperByRms = false`, `sttMicDevice = ""` (alongside `llmModel = "qwen3:8b"`, `llmKeepAlive = "15m"`, and Item 8 fields).
- **`ClientSttCapture.java`:**
  - `openMicLine(cfg)` matches `cfg.sttMicDevice` case-insensitively against `AudioSystem.getMixerInfo()` (`TargetDataLine.Info`), logs chosen mixer at INFO, and falls back to the system default mixer if unset/not found.
  - Added `tickHud(MinecraftClient)` called every client tick from `WatheBotsClient`: while PTT is held, renders a live rolling-RMS actionbar meter `● Listening [▮▮▮▯▯]` (or `● Whispering [...]` when Shift is latched).
  - Explicit actionbar errors on every failure path: `🎤 No microphone found`, `Clip too short`, `Whisper offline (:port?)`, `Nothing heard` (including common Whisper silence hallucinations like `"Thank you."` / `"[BLANK_AUDIO]"`).
  - Gated RMS auto-whisper behind `cfg.sttAutoWhisperByRms` (default `false` — fixes audit bug #4 where quiet mics got stuck in 8-block whisper radius).
  - On non-empty transcript: shows actionbar `🎤 "…"`, optional `[STT]` chat echo (`cfg.sttChatEcho`), and pushes to `PhraseHudRenderer.pushPlayerTranscript(text, isWhisper)`.

### Item 2 — Bot Speech Responsiveness & `3185d17` Audit Fixes
- **`NameResolver.java`:**
  - Removed ambiguous aliases `"may"` (Mabel) and `"lot"` (Lottie).
  - Fixed multi-mention `DIRECT` vs `GROUP`: `"Boris, shoot Clara!"` resolves as `DIRECT` to `Boris` (mentions `[Boris, Clara]`); only escalates to `GROUP` on group keywords (`everyone`, `guys`, `anyone`, …) or co-address patterns (`"Boris and Vivian"` / `"Boris, Vivian, …"`).
  - Added comma-trailing vocative rule (`"Where were you, Boris?"` → `DIRECT` to `Boris`).
  - Added `pickContextual(...)` tie-breaker on fuzzy margin ties before populating `nearMissTokens`.
- **`SpeechNlu.java`:**
  - `AMBIENT` facing-aware promotion: promotes to `DIRECT` if a listener is within `9` blocks in a `55°` forward cone (`dot >= 0.574`), or within `12` blocks for question-like utterances; preserves nearest 1–2 listener fallback.
  - Lowered `electGroupResponder` socialness bias from `24.0` → `9.0`.
  - Added `hasLlmClients()` guard so Lane-C never stalls waiting on a nonexistent client LLM worker.
  - Under `BotConfig.get().debugClues`, echoes `[STT→NLU] mode=… target=… listeners=…` to the speaker and logs at INFO.
- **`SpeechCoordinator.java`:** Gated conversational LLM lane on `!SpeechPayloads.llmClients().isEmpty()` so offline-LLM turns fall straight through to `PhraseBank` without waiting 4 s.
- **`BotRegistry.java`:** Calls `SpeechPayloads.broadcastRoster(server)` when a spawned bot comes online so Whisper's `initial_prompt` stays fresh mid-session.

### Item 3 — Pathfinding Wall-Clip & Suffocation Hardening
- **`TrainNavGrid.java`:**
  - Added `byte[] neighborMasks` (8-bit N/NE/E/SE/S/SW/W/NW mask) built on the server thread via `computeNeighborMasks(world)` right before `computeComponents()`.
  - `isEdgeMidpointClear(...)` sweeps a `0.58×1.72` player AABB at the midpoint between `(x,y,z)` and `(nx,ny,nz)` at both foot levels (ignoring `DoorPartBlock`), preventing corner/railing/thin-wall clipping.
  - Added `neighborMask`, `neighborBit`, and `canCrossHorizontal`. Updated `computeComponents()` to enforce the mask + strict no-corner-cutting diagonals (both cardinals `F_WALKABLE` and neither `F_DOOR` nor `F_CORRIDOR`).
- **`AsyncPathfinder.java`:** Checks `grid.canCrossHorizontal(...)` for all horizontal steps and strict diagonals (`F_WALKABLE` on both cardinals, neither `F_DOOR` nor `F_CORRIDOR`).
- **`Steering.java`:** On `stuckStrikes >= 2`, snaps bot to `grid.nearestWalkable(bot.getBlockPos(), 4)` center, logs `[wathebots] {} stuck snap+repath to {}`, clears waypoints, and invokes `onRequestRepath`.
- **`BotController.java`:** Added per-tick `guardAgainstWallSuffocation()` (skipped while `roofPhase != NONE`): checks `inWall` damage, `bot.isInsideWall()`, and grounded non-walkable cell collision; teleports cleanly to `grid.nearestWalkable(feetPos, 4)` center (fallback `findBreathableSpot`), clears waypoints/goal, and logs `[wathebots] {} rescued from wall at {}`.

### Item 4 — Killer Strategy Variety & Roof Ambush Fix
- **`KillerBehavior.java`:**
  - Implemented 6-profile `KillerStrategy` enum: `STALK_ISOLATED`, `POISON_SABOTEUR`, `BLACKOUT_STRIKER`, `FIRECRACKER_LURER`, `SOCIAL_BLENDER`, `ROOF_AMBUSH`.
  - Personality-weighted rotation every `45–75 s` and immediately after a kill.
  - `ROOF_AMBUSH` strictly capped: `0%` weight if `caution > 0.6`, `0%` if `BotRegistry.countActiveRoofAmbushers() >= 1`, and capped at `<= 5–10%` base weight otherwise (plus a runtime cap check before starting).
  - `STALK_ISOLATED` uses `BotMemory.latestSighting()` recency rather than omniscient target lookup.
- **`BotRegistry.java`:** Added `countActiveRoofAmbushers()`.
- **`BotController.java`:**
  - Added `RoofPhase.AMBUSH_STRIKE` and a `22 s` (`440t`) ambush timeout that aborts cleanly and notifies `kb.onRoofAmbushFinished(this)`.
  - Fixed `AMBUSH_LEDGE → AMBUSH_STRIKE`: equips knife with `requestHoldItem(24)` + `WatheActions.equipFromInventory`, steps inward off the ledge toward the victim, executes `WatheActions.tryStab` within `2.6` blocks, holsters (`enforceEmptyHand(bot, true)`), and retreats.
  - Allowed killer exterior-door curiosity when not actively stalking or ambushing.

### Item 5 — Empty Hands Everywhere (Especially Killers)
- **`WatheActions.java`:**
  - Added `isContraband(ItemStack)`, `enforceEmptyHand(ServerPlayerEntity bot, boolean isKiller)` (clears offhand, moves contraband from hotbar `0..8` to main inventory `9..35`, selects an empty hotbar slot), and `equipFromInventory(ServerPlayerEntity bot, Predicate<ItemStack>)` (pulls stowed items from `9..35` into a hotbar slot on demand).
  - Updated every action method (`tryStab`, `tryShoot`, `tryShootMiss`, `tryCrowbarDoor`, `tryUseFirecracker`, `tryBagBody`, `tryPoisonTray`, `tryPlaceScorpion`) to call `equipFromInventory(...)` so stowed items remain fully usable.
  - `tryBuy` immediately invokes `enforceEmptyHand(bot, true)` after purchase.
- **`BotController.java`:** Added `allowHeldItemTicks`, `requestHoldItem(int ticks)`, and per-tick `tickEmptyHandGuard()` (holsters on window expiry and immediately whenever contraband — or any item for a killer — is held outside a window, with a `200t` watchdog log under `debugClues`).
- **`Steering.java`:** `tryEquipDoorKey` uses `equipFromInventory` and calls `onEquipKey` (`requestHoldItem(12)`).
- **`KillerBehavior.java` & `VigilanteBehavior.java`:** Explicitly open short hold windows (`10–16t`) around attacks/gadgets and call `enforceEmptyHand` afterward.

### Item 6 — Civilian Outside / Roof Suspicion
- **`TrainNavGrid.java`:** Added `isOnRoof(BlockPos)` (`F_ROOF` or `y >= minY + 8`) and `isSuspiciousExterior(BlockPos)` (flags roof + narrow exterior ladder/vestibule ledges while explicitly excluding legitimate civilian `outsideAnchors` flatcar cells).
- **`BotController.java`:** Added `checkOutsideSuspicion()` (non-killers only, `22`-block FOV + `canSee`, `600t` per-target cooldown): logs `SAW_OUTSIDE` clue (`0.90f` roof / `0.78f` ledge), raises suspicion, applies `-0.45` trust & `-0.45` credibility, and broadcasts via `BotReportBus.reportSighting`.
- **`InnocentBehavior.java`:** Backs away from and reports visible `SAW_OUTSIDE` suspects within `10` blocks.
- **`VigilanteBehavior.java`:** Engages visible `isSuspiciousExterior` suspects if `aggression >= 0.50` or confidence `>= 0.90`.
- **`PhraseBank.java`:** Added offline fallback lines for `SAW_OUTSIDE`.

### Item 7 — Natural Conversation & Deterministic `PersuasionEngine`
- **`PersuasionEngine.java` (NEW):**
  - `ShootVerdict` enum: `NO_GUN`, `AGREE_SHOOT`, `HESITATE_NEED_PROOF`, `REFUSE_TRUST_TARGET`, `REFUSE_SUSPECT_SPEAKER`.
  - `isShootRequest(String)` regex (`shoot|kill|take out|gun down|blast|off with`) + `pickShootTarget(...)` (second mentioned name when addressed, or sole mentioned name).
  - Deterministic `evaluateShootRequest(...)` (no RNG): scores `targetSuspicion`, `speakerTrust`, `speakerCredibility`, `cleanSightings`, `aggression`, `caution`, `PARANOID`/`CALM` quirks, plus a `60 s` multi-turn pressure contagion map (`LAST_PRESSURE`) against threshold `0.48f`.
- **`SpeechNlu.java`:** Intercepts direct/group shoot requests, evaluates via `PersuasionEngine`, invokes `listener.applyLlmShootOrder(target, now)` on `AGREE_SHOOT`, and dispatches `PERSUASION_<VERDICT>` to `SpeechCoordinator`.
- **`BotController.java`:** Added `applyLlmShootOrder(ServerPlayerEntity target, long now)` — sets suspicion `0.95` and navigates strictly to `memory.latestSighting(targetId)` (or `"bar"` landmark if never sighted — zero omniscient live-position reads!).
- **`ClientVoiceConfig.java` & `ClientLlmWorker.java`:** Switched default `llmModel` to `"qwen3:8b"`, added `llmKeepAlive = "15m"`, sent `"think": false` for `qwen3*` models + `<think>...</think>` stripping, and added the `PERSUASION_*` prompt rule so the LLM only voices the engine's verdict without emitting `[ACTION:...]` tags.
- **`SpeechCoordinator.java` & `PhraseBank.java`:** Registered all 5 `PERSUASION_*` clue types in `CONVERSATIONAL_CLUE_TYPES` and added offline fallback phrases for each.

### Item 8 — Phrase-by-Phrase Speech HUD Above the Hotbar
- **`PhraseHudRenderer.java` (NEW):**
  - Registered via `HudRenderCallback.EVENT`, renders centered just above the hotbar (`bottomY = screenH - 58`), stacking up to `cfg.phraseHudMaxLines` (default `3`, oldest on top).
  - Splits utterances on `.!?…` and ~48-char word wraps, staggers drops by `800 ms`, `4.0 s` lifetime with `900 ms` fade-out and subtle translucent pill background + drop shadow.
  - Exposes `pushPlayerTranscript`, `pushBotUtterance` (gated by `cfg.phraseHudShowBots`, default `false`), and `runHudTest()` (enqueues mixed-tone multi-phrase demo lines).
- **`SpeechPayloads.java`, `BotsCommand.java`, `WatheBotsClient.java`:**
  - **Command shadowing fix:** Instead of registering a client-side root literal `"wathebots"` (which in Fabric Client Command API v2 swallows server `/wathebots fill|spawn|...` with `UnknownArgument`), `/wathebots hudtest` is registered on the server in `BotsCommand.java` and sends S2C `SpeechPayloads.HudTestPayload` to the caller (or all connected clients when invoked from RCON!). A non-colliding client-only alias `/wbhudtest` is also registered in `WatheBotsClient.java`.

---

## Things for Claude to Double-Check on Build & Live Test

1. **Compile check (`./gradlew build`):** This sandbox has no JDK/Gradle, so all 21 Java files were verified via static brace/import/signature inspection against `3185d17`. Double-check `BotController.java` (`bot.getRecentDamageSource()`, `bot.isInsideWall()`) and `SpeechPayloads.HudTestPayload` (`PacketCodec.unit(...)`) against Yarn `1.21.1+build.3` during the first compile.
2. **Nav grid build time (`computeNeighborMasks`):** Runs once per map build on the server thread. Check `nav` rebuild log timing on Harpy Express to make sure the midpoint AABB sweep stays well under a couple hundred ms; if a door/step transition feels overly strict on stairs or vestibule sills, check `fy + 0.08` clearance in `TrainNavGrid.isEdgeMidpointClear`.
3. **Qwen3 cold-start latency:** `ClientLlmWorker` HTTP timeout is `4500 ms`. On first load before Ollama warms `qwen3:8b`, the first prompt may exceed `4.5 s` until `keep_alive: "15m"` holds it in VRAM/RAM; consider pre-warming Ollama or bumping timeout to `6500 ms` if needed on slower GPUs.
4. **HUD Y-offset vs WATHE `TimeRenderer`:** `PhraseHudRenderer` currently anchors at `bottomY = screenH - 58`. During autoshot verification with `/wathebots hudtest`, verify visually that stacked 3-line phrases sit cleanly above the hotbar and do not overlap WATHE's clock/mood widgets (tweak `bottomY` by ±6–10 px if needed).
5. **Empty-hand watchdog (`debugClues`):** Run a 5-minute round with `/wathebots debugclues on` and grep `latest.log` for `[wathebots][watchdog]` to verify zero unintended holds across both killers and innocents.
