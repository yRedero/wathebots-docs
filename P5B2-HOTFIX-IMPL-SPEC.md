# P5B2 — Hotfix / Tactics / Persuasion: Implementation Spec

| | |
|---|---|
| **For** | Gemini Neon (writes the code — no machine access) |
| **From** | Claude (integrates, builds, verifies on `run-server`, autoshot evidence) |
| **Date** | 2026-12-14 |
| **Base commit** | `yRedero/wathebots` @ **`3185d17`** (master, clean, pushed) |
| **Repos** | Both **public**: `github.com/yRedero/wathebots` (code) + `github.com/yRedero/wathebots-docs` (this doc + all prior specs/reports) |

---

## 0. How to use this doc

Items 1–7 restate **Gemini's own hotfix/tactics/persuasion spec** (received via chat 2026-12-14); item 8 is **Redero's add-on** (phrase-by-phrase speech HUD). This doc maps every symbol in that spec onto the **actual code at `3185d17`**.

> **Rule of conflict:** where Gemini's original wording and this doc disagree about a symbol, name or location, **this doc wins** — the original spec was written partly from memory and references a handful of things that don't exist under those names. Read §1 first.

**Context docs** (in the docs repo, all readable): `DESIGN.md`, `P5-SPEECH-SPEC.md`, `P5-IMPLEMENTATION-GUIDE.md`, `ROADMAP.md`, `SCENARIOS-AND-REASONING.md`, `HANDOFF-2026-12-14.md` (previous handoff — you can ignore its §0 box manifest; you have the repos directly now).

### Code map (all paths under `src/main/java/redero/wathebots/`)

| Area | Files (LOC) |
|---|---|
| Client voice | `client/ClientSttCapture` (194), `ClientVoiceConfig` (87), `ClientLlmWorker` (127), `ClientTtsPlayer` (125), `WatheBotsClient` (166), `SpatialAudioEngine` (217) |
| Speech/NLU | `speech/SpeechNlu` (601), `speech/NameResolver`, `speech/SpeechCoordinator`, `speech/SpeechScheduler`, `speech/PhraseBank` |
| Nav | `nav/TrainNavGrid` (838), `nav/AsyncPathfinder` (320), `nav/NavGridManager` (77) |
| Bot core | `bot/BotController` (1476), `bot/BotMemory` (403), `bot/BotPersonality` (85), `bot/BotRegistry` (405), `bot/BotReportBus`, `bot/movement/Steering` (690) |
| Roles/game | `role/KillerBehavior` (469), `role/VigilanteBehavior` (103), `role/InnocentBehavior` (263), `role/RoleBehavior` (14), `game/WatheActions` (344), `game/WatheGameBridge` (82) |

Line numbers below are **approximate at `3185d17`** — trust method names over line numbers.

---

## 1. Spec ↔ code delta table — READ FIRST

Things in the original spec that differ from reality:

| # | Spec says | Code actually has | What to do |
|---|---|---|---|
| D1 | `ClientVoiceConfig` missing 4 fields | ✅ correct — none of `showSttFeedback` / `sttAutoWhisperByRms` / `sttMicDevice` / `llmKeepAlive` exist | add them (§3) |
| D2 | Whisper bug: RMS `< 0.03` auto-whispershrinks earshot 22→8 | `ClientSttCapture.java:168`: `whisper = WHISPER_HINT.get() \|\| meanRms(rawPcm) < 0.035f`; earshot literals in `SpeechNlu.java:272`: `isWhisper ? 9.0f : 24.0f` | same bug, real numbers: gate the RMS half behind `sttAutoWhisperByRms` (default **false** → Shift-only) |
| D3 | `NameResolver.AddressingMode` | `NameResolver.Mode` (enum `DIRECT / GROUP / AMBIENT`); accessors `resolved.mode()`, `.primary()`, `.mentioned()` | use real names |
| D4 | `electGroupResponder` weight `socialness * 24.0` | ✅ exact — `SpeechNlu.java:~362` | change `24.0` → `9.0` |
| D5 | "AMBIENT never triggers a reply" | a nearest-bot fallback **already exists** (`SpeechNlu.java:~290–305`: sort listeners by distance, ≤10 blk → up to 2 responders) | the real culprit is D2 (earshot shrink). Item 2's facing-promotion becomes a **refinement** (55° cone / question heuristic), not zero-to-one |
| D6 | `F_EXTERIOR` / `FRESH_AIR` grid flags | only `F_ROOF = 32` exists (`TrainNavGrid.java:60`); roof band rule: `pos.getY() >= minY + 8 → "roof"` (`TrainNavGrid.java:~431`) | `isSuspiciousExterior()` derives from `F_ROOF` + the y-band; flatcar exclusion verified against the live grid (§8) |
| D7 | `CarCensus` unvisited-segment tracking | **paper concept only** (`SCENARIOS-AND-REASONING.md` scenario 3, never implemented) | `STALK_ISOLATED` uses `BotMemory.latestSighting()` recency/position instead |
| D8 | `KillerBehavior.tickRoofAmbush` | the roof state machine lives in **`BotController`**: `startRoofRoute()` (~L788), `tickRoofRoute()` (~L830), `RoofPhase` enum (`NONE / APPROACH_INSIDE / OPEN_DOOR / … / AMBUSH_LEDGE`), fields `roofRoute / roofPhase / roofTimerTicks / roofForceOpen / roofAmbushOnly`; current timeouts `AMBUSH_LEDGE ? 900 : 600` ticks | cap/timeout/strike changes patch **BotController**; strategy selection lives in **KillerBehavior** |
| D9 | `cleanSightingsOf` / `lastSightingOf` | `BotMemory.getCleanSightings(uuid)` / `latestSighting(uuid) → Optional<Sighting>` | use real names |
| D10 | AsyncPathfinder has no diagonal corner-cut check | a basic one exists (`AsyncPathfinder.java:~234`: "no corner cutting on diagonals (checked at source and destination level)" — orthogonal flags ≠ 0) | **upgrade** it: both cardinals walkable AND non-door AND non-corridor + edge-midpoint clear (§5) |
| D11 | `WatheActions.selectEmptyHand` doesn't exist | it exists (`WatheActions.java:51`: first empty hotbar slot 0–8, fallback excludes KNIFE/GUNS/KEY/CROWBAR/LOCKPICK) but has **no stow-to-inventory, no offhand clear, no per-tick gate** | extend into `enforceEmptyHand` (§7) |
| D12 | Bot subtitles → HUD | subtitles currently go to **chatHud**: `WatheBotsClient.java:~77–95` (`BotUtterancePayload` receiver → `[Speaker] text` with tone colors) | item 8 renders above the hotbar instead/in addition (§10) |
| D13 | LLM endpoint confusion (`:11434` vs `:8080`) | config default **is** `http://localhost:11434/v1/chat/completions`, model `gemma3:4b`; Redero's play profile also points there | no endpoint change; **model → `qwen3:8b`** (Redero approved) + `keep_alive` in the worker body (§3, §9) |
| D14 | `WatheItemTags.GUNS`, `PlayerShopComponent.tryBuy`, `SHOP_ENTRIES` | ✅ all real, already wired: `WatheActions.tryBuy` (~L294) uses `GameConstants.SHOP_ENTRIES` + `PlayerShopComponent.KEY` | reuse as-is |
| D15 | `BotMemory.reportSuspicion / addClue` signatures | ✅ exact: `reportSuspicion(uuid, reason, conf, untilTick)` (L183), `addClue(type, subject, detail, tick, confidence)` (L108) | reuse as-is |
| D16 | `llmInvestigatePos/Ticks` new | already exist in `BotController` (~L108) | reuse for shoot-order tracking |

---

## 2. Ground rules

- **Java 21, Fabric 1.21.1 (Yarn mappings)**, dedicated server + client in one jar. Existing deps only: fabric-api, carpet, the WATHE jar (`libs/wathe-1.4.1-1.21.1.jar`), gson. **No new dependencies.**
- Block-state reads on the **server thread** (grid sampling pattern in `TrainNavGrid`); workers read arrays lock-free.
- Style: follow the surrounding code — `LOGGER` per class (`LoggerFactory.getLogger("wathebots…")`), `static final` constants at top, records for payloads, `Locale.ROOT` in `String.format`.
- **Vanilla-WATHE invariant:** the mod must never break a WATHE-only client/server; everything new is additive or gated by config/`WatheBots` presence. WATHE classes are *referenced*, never modified.
- Don't reformat untouched code; don't rename existing public members (add overload instead if needed).
- Carpet fake players: no inbound socket — WATHE actions are invoked via payload receivers with `BotContext` (see `WatheActions` javadoc).

---

## 3. Item 1 — STT visibility & capture *(client-only)*

**Files:** `client/ClientVoiceConfig.java`, `client/ClientSttCapture.java`, `client/ClientLlmWorker.java` (+ `WatheBotsClient.java` only if wiring demands).

### 3.1 Config (`ClientVoiceConfig`)
Add four fields with these defaults (Gson round-trip already works):

```java
public boolean showSttFeedback = true;   // mic meter + error states + [STT] echo
public boolean sttAutoWhisperByRms = false; // RMS heuristic OFF by default → Shift-only whisper
public String  sttMicDevice = "";        // substring match against mixer line names; "" = default
public String  llmKeepAlive = "15m";     // Ollama keep_alive sent in every worker request
```

### 3.2 Mic device selection (`ClientSttCapture`)
Currently opens `AudioSystem.getLine(TargetDataLine)` on the default mixer (~L83). Before that: enumerate `Mixer.Info` → `TargetDataLine.Info` lines; pick the first whose line name **contains** `sttMicDevice` (case-insensitive); log the chosen device once per capture start; fall back to default with a warn if the substring matches nothing.

### 3.3 Live mic meter
While PTT is held (the existing per-client-tick `noteWhisperModifier` hook point), compute `meanRms` over the rolling buffer and show on the **actionbar**:

```
● Listening [▮▮▮▯▯]
```

5 segments, filled proportionally to RMS (tune scale so normal speech ≈ 3–4 bars). Gated by `showSttFeedback`. Clear the actionbar when capture ends.

### 3.4 Explicit error states (all gated by `showSttFeedback`, shown as actionbar or short chat line)
| Condition | Message |
|---|---|
| No `TargetDataLine` available / open fails | `🎤 No microphone found` |
| `audio.length < MIN_BYTES` (~0.33 s, existing constant L36) | `Clip too short` |
| Whisper HTTP unreachable / non-2xx / timeout (existing 2 s/5 s timeouts) | `Whisper offline (:8178?)` — include the endpoint port |
| Transcript empty after trim, or matches common whisper hallucinations (`"you", "thanks for watching", "subtitles by…"` etc.) | `Nothing heard` |

### 3.5 Whisper heuristic fix
`ClientSttCapture.java:168` becomes:

```java
boolean whisper = WHISPER_HINT.get()
        || (ClientVoiceConfig.get().sttAutoWhisperByRms && meanRms(rawPcm) < 0.035f);
```

### 3.6 `[STT]` local chat echo
On successful transcription, echo the final transcript to local chat: `[STT] <text>` (dark-gray tag), gated by `showSttFeedback`.

### 3.7 `keep_alive` (`ClientLlmWorker`)
Add `"keep_alive": cfg.llmKeepAlive` to the JSON request body. Also change the **default** `llmModel` in `ClientVoiceConfig` to `qwen3:8b` (Redero's approved upgrade; endpoint stays `:11434`).

**Acceptance:** config persists across restart; meter animates while holding PTT; killing whisper.cpp shows `Whisper offline`; short tap shows `Clip too short`; `[STT]` echo appears; worker request body contains `keep_alive`.

---

## 4. Item 2 — NLU responsiveness *(server)*

**Files:** `speech/SpeechNlu.java` (+ small helper if needed).

### 4.1 Facing-aware AMBIENT promotion (refines D5)
In the AMBIENT branch (~L290), before the plain nearest-bot fallback: promote to a Lane-C reply when **either**
- the nearest bot is ≤ **9 blk** AND within a **~55° cone** of the speaker's facing (dot product of look vector vs. direction-to-bot ≥ cos 55° ≈ 0.574), **or**
- the transcript looks question-like (contains `?` or starts with `who/what/where/when/why/how/anyone/hello/hey`) AND nearest bot ≤ **12 blk**.

Keep the existing nearest-1–2 fallback as the final resort.

### 4.2 Group election weight
`SpeechNlu.java:~362`: `b.personality.socialness * 24.0` → `* 9.0` (distance dominates; socialness only breaks near-ties).

### 4.3 LLM worker guard
Before dispatching an LLM job, check `llmWorkers >= 1` (the count already surfaced in the `Speech:` status line); if zero, skip LLM phrasing and use the offline phrase fallback instead of queueing into the void.

### 4.4 `[STT→NLU]` debug echo
When `cfg.debugClues` is on, send the speaker a line (chat or actionbar via the existing utterance-payload path):

```
[STT→NLU] mode=DIRECT target=Boris listeners=4
```

(`mode` = `resolved.mode()`, `target` = `resolved.primary()` name or `—`, `listeners` = earshot listener count.)

**Acceptance:** "hey" spoken 8 blk away facing a bot gets a reply; group speech elects the *nearest* bot; `debugClues` shows the echo line; no LLM dispatch when no worker is registered.

---

## 5. Item 3 — Nav hardening *(server)*

**Files:** `nav/TrainNavGrid.java`, `nav/AsyncPathfinder.java`, `bot/movement/Steering.java`, `bot/BotController.java`.

### 5.1 Grid: edge-midpoint AABB sweep + neighbor bitmask
`TrainNavGrid` currently marks cells `F_WALKABLE` from the feet-cell rule and does a basic orthogonal check for height edges (`computeComponents`, ~L215). Add:
- For every pair of adjacent cells with a height/diagonal relationship, sweep a **player AABB (0.6 × 1.8)** at the **edge midpoint** (the crossing point between the two cells, at both foot levels). If the box intersects a non-passable block, the edge is impassable.
- Store an **8-bit neighbor passability mask** per cell (N/NE/E/SE/S/SW/W/NW), built during sampling. Expose `byte neighborMask(int x, int y, int z)`.

### 5.2 Pathfinder: strict diagonals
Upgrade the basic check at `AsyncPathfinder.java:~234`: a diagonal `dx≠0 && dz≠0` step is allowed only if
1. both cardinal neighbors `(dx,0)` and `(0,dz)` are `F_WALKABLE` (or `F_DOOR` per existing gating),
2. **neither** cardinal is `F_DOOR` or `F_CORRIDOR`,
3. the edge-midpoint sweep (§5.1) says the crossing is clear (use the neighbor mask).

### 5.3 Steering: nav-clamped stuck recovery
Current recovery (~L33 doc, fields `stuckAnchor/stuckWindowTicks/stuckStrikes` L63–65): strike 1 = strafe slide, strike 2 = backoff + re-target. Change strike ≥ 2 to: **snap to `grid.nearestWalkable(bot.getBlockPos(), 4)`** (teleport/nudge to the nearest walkable cell center) and **repath** from there, instead of blind backoff. Keep strike 1 as-is.

### 5.4 Suffocation rescue
New `BotController.guardAgainstWallSuffocation()`, called every tick from `tickInGame()` (~L331):
- If the bot's feet cell is inside a non-passable block (use grid mask / block collision check) **or** the bot is taking `inWall`/`generic` damage while not moving: teleport to `grid.nearestWalkable(bot.getBlockPos(), 4).toCenterPos()`, `steering.holdStill()`, log `[wathebots] {name} rescued from wall at {pos}`.
- Cheap guard: only run the block check when `bot.isTouchingGround()` or damage-tick detected, to avoid per-tick block reads for everyone. (Grid mask lookup is array-read — fine per tick.)

**Acceptance:** 12-bot soak round on `run-server`: zero wall-suffocation deaths, no corner-cut clips visible in screenshots, stuck-recovery log shows snap+repath, rescue log appears at least once when forced (tp a bot into a wall via RCON).

---

## 6. Item 4 — secret_murder roof ambush & killer strategies *(server)*

**Files:** `role/KillerBehavior.java`, `bot/BotController.java` (roof FSM), `game/WatheActions.java` (hold windows from §7).

### 6.1 Global roof-ambush cap
- `BotRegistry` (or `BotController` static): `countActiveRoofAmbushers()` = bots with `isAmbushingLedge()` (existing, BotController ~L816) **or** `roofAmbushOnly` route active.
- Strategy picker: if `countActiveRoofAmbushers() >= 1` → `ROOF_AMBUSH` never selected.
- In FFA weight terms: ≤ **5–10 %** base weight; **0 %** when `personality.caution > 0.6`.

### 6.2 Clean 22 s ambush timeout
`BotController.tickRoofRoute()` (~L845): `int maxTicks = roofPhase == RoofPhase.AMBUSH_LEDGE ? 900 : 600;` → ambush phase gets **440 ticks (22 s)** with a **clean abort**: `abortRoofRoute()` + strategy rotation tick (so the killer doesn't immediately re-pick ROOF_AMBUSH) + log.

### 6.3 Working strike sequence (AMBUSH_LEDGE)
When a target has **LOS** from the ledge within **3.8 blk**:
1. enter `AMBUSH_STRIKE` (new `RoofPhase` value or a sub-state flag),
2. `WatheActions.requestHoldItem(KNIFE, 24)` (§7 windows) to equip the knife,
3. step **inward** past the ledge (away from the wall, onto the roof walkable cell),
4. `WatheActions.tryStab(bot, target)` when ≤ **2.6 blk** (existing `STAB_RANGE = 3.0` covers it; keep the tighter gate),
5. holster (re-select empty hand) + escape (back toward ladder/gangway).
No LOS within the window → fall through to the existing timeout abort.

### 6.4 Six `KillerStrategy` profiles
New enum (in `role/` or nested in `KillerBehavior`):

| Strategy | Behavior sketch | Personality weighting |
|---|---|---|
| `STALK_ISOLATED` | hunt players whose **latest sighting is stale/far** (D7 — no CarCensus; use `memory.latestSighting(uuid)` recency + distance clustering) | high `crazy`, low `caution` |
| `POISON_SABOTEUR` | buy POISON_VIAL via `WatheActions.tryBuy` when balance allows; poison drinks/plates | high `skill` |
| `BLACKOUT_STRIKER` | buy BLACKOUT; strike during/after blackout window | high `aggression` |
| `FIRECRACKER_LURER` | buy FIRECRACKER(s); noise-masking kills | high `curiosity` |
| `SOCIAL_BLENDER` | stay in crowds, talk in Lane-C, kill the moment the group splits | high `socialness`, quirk `NOSY`/`CALM` |
| `ROOF_AMBUSH` | §6.1–6.3 | low `caution` (≤0.6 gate) |

- **Rotation:** every **45–75 s** (randomized) or immediately **after a kill**; re-weight by `BotPersonality` each rotation; log `[wathebots] {name} strategy {old} → {new}`.
- Persist current strategy per killer bot; expose getter for debugClues/status line.

### 6.5 Door curiosity for killers
`BotController.checkOpenExteriorDoorCuriosity()` (~L1311) currently skips killers. Allow killers whose current strategy ≠ `STALK_ISOLATED` (and not mid-ambush) to use it — they legitimately patrol exterior doors.

**Acceptance:** two+ roof-capable killers → only one on the roof at a time (RCON/log count); ambush aborts ≤ 22 s when no target; strike sequence visible in a live round (knife equip → step → stab → holster); all six strategies observed across rounds; rotation logs fire.

---

## 7. Item 5 — Empty hands everywhere *(server)*

**Files:** `game/WatheActions.java`, `bot/BotController.java`, call-sites in `role/*` + `speech/SpeechNlu` (hold windows).

### 7.1 `WatheActions.enforceEmptyHand(ServerPlayerEntity bot, boolean isKiller)`
1. If any hotbar slot 0–8 is empty → select it, done (existing `selectEmptyHand` behavior).
2. Else **stow contraband**: move knife/guns/key/crowbar/lockpicks/shop items from hotbar into inventory slots **9..35** (first free), then re-select the freed hotbar slot.
3. Clear the **offhand** if it holds a weapon/contraband (move to inventory too).
4. `isKiller` variant: same, but a knife in hand is allowed **only** while a hold window is active (§7.2).

### 7.2 Hold windows in `BotController`
```java
private int allowHeldItemTicks;   // > 0 → gate skips re-stowing
public void requestHoldItem(int ticks) { allowHeldItemTicks = Math.max(allowHeldItemTicks, ticks); }
```
- Decrement per tick in `tickInGame()`/`tickLobby()`; when it hits 0 → `enforceEmptyHand(bot, isKiller)`.
- Window sizes: **stab 16 t** (approach) / **12 t** (strike), **vigilante aim 10 t**, **door open 12 t**, **eat/drink 14 t**.
- Per-tick gate: while `allowHeldItemTicks == 0`, cheap check "is selected stack contraband?" → if yes, `enforceEmptyHand`. (Array reads only — no block access.)

### 7.3 Post-buy stow
At the end of `WatheActions.tryBuy` (~L294): `enforceEmptyHand(bot, isKiller)` immediately after `shop.tryBuy(idx)` succeeds (bought item lands in inventory, hand stays empty).

### 7.4 Watchdog
When `cfg.debugClues`: if a bot holds contraband > **200 t** with no active window → `[wathebots][watchdog] {name} held {item} for {n}t without window` (once per 2000 t per bot).

**Acceptance:** RCON inventory dump after `tryBuy` shows empty selected slot; stab sequence shows knife equip → re-stow within window; watchdog silent in a soak round except intentional windows.

---

## 8. Item 6 — Outside suspicion *(server)*

**Files:** `nav/TrainNavGrid.java`, `bot/BotController.java` (scan), `bot/BotMemory.java` (if helper needed), `role/InnocentBehavior.java` / `role/VigilanteBehavior.java` (reactions).

### 8.1 `TrainNavGrid.isSuspiciousExterior(BlockPos pos)`
- Suspicious when the cell carries **`F_ROOF`** (D6) **or** `pos.getY() >= roofMinY` where `roofMinY` follows the existing band rule `minY + 8` (`TrainNavGrid.java:~431`).
- **Flatcar exclusion:** cells on the flatcar/exterior walkway segment that are `F_WALKABLE` **and not** `F_ROOF` are *legit* exterior (bots patrol there via `checkOpenExteriorDoorCuriosity`). Verify against the live grid on `run-server` before finalizing the y-bound; document the chosen constant.

### 8.2 `SAW_OUTSIDE` clue
In the bot scan loop (`BotController` tick where players are scanned/FOV-checked — `BotMemory` has the FOV helper): when a bot sees **another player** at a suspicious exterior position:
```java
memory.addClue("SAW_OUTSIDE", other.getName().getString(),
        "seen on roof/ledge at " + pos.toShortString(), now,
        onRoof ? 0.90f : 0.78f);          // ledge = slightly lower confidence
memory.adjustTrust(other.getUuid(), -0.45f);
memory.penalizeCredibility(other.getUuid(), 0.45f);
```
(Per-speaker cooldown so one glance doesn't stack — reuse the `LAST_NAME_OVERHEARD`-style map pattern, ~600 t.)

### 8.3 Reactions
- **Civilians:** back away (increase follow distance from the suspect for ~30 s) and **report** via `BotReportBus` (murmur/testimony: "X was up on the roof!").
- **Vigilantes:** engage (approach/stare/accuse) when `personality.aggression` ≥ threshold (~0.5) or the clue confidence ≥ 0.9.

**Acceptance:** tp a bot onto the roof via RCON → nearby bot logs `SAW_OUTSIDE` conf 0.90, trust drop visible in memory summary; flatcar walker triggers **nothing**; vigilante approaches the roof-sitter.

---

## 9. Item 7 — PersuasionEngine ("shoot Boris!") *(server + LLM phrasing)*

**Files:** **new** `speech/PersuasionEngine.java`, `speech/SpeechNlu.java` (detection + wiring), `bot/BotController.java` (`applyLlmShootOrder`), `client/ClientLlmWorker.java` (phrasing prompt).

### 9.1 Detection (SpeechNlu)
Transcript matches a shoot-request pattern — verbs: `shoot / kill / take out / gun down / blast / off with` — **and** `resolved.mentioned()` yields exactly one target name. Then evaluate per-listener (or per elected responder).

### 9.2 `PersuasionEngine.evaluateShootRequest(...)` — server-side decision
```java
public enum ShootVerdict { NO_GUN, AGREE_SHOOT, HESITATE_NEED_PROOF,
                           REFUSE_TRUST_TARGET, REFUSE_SUSPECT_SPEAKER }
```
Inputs (all from `BotMemory`, no GPS omniscience):
- **speaker**: `getTrust`, `getCredibility`
- **target**: `suspicionConfidence`, `isSuspectedKiller`, `getCleanSightings`, `latestSighting` recency
- **responder**: `personality` (aggression/caution/socialness) + `quirk` modifiers (`PARANOID` more agreeable to accusations, `CALM` needs more proof, …)

Score → verdict: **≥ 0.48 → `AGREE_SHOOT`**; target trust high (≥ ~0.6) & no suspicion → `REFUSE_TRUST_TARGET`; speaker themselves suspected (`isSuspectedKiller(speaker)`) → `REFUSE_SUSPECT_SPEAKER` (unless target suspicion is very high); middle band → `HESITATE_NEED_PROOF`; responder holds no gun & target unseen recently → `NO_GUN`.

### 9.3 `AGREE_SHOOT` → `BotController.applyLlmShootOrder(target, now)`
Track the target via **sighting memory only**: `memory.latestSighting(target)` position + tick; if stale (> ~30 s) treat as "last seen near …" and investigate that spot (`llmInvestigatePos/Ticks` already exist, ~L108). **No** reading the target's live coordinates.

### 9.4 Multi-turn follow-up
A second shoot-request for the same target within ~60 s **raises** `reportSuspicion(target, "pressing", …)` on the responder (pressure contagion) and re-evaluates.

### 9.5 LLM phrasing only
The verdict + a short `reasonHint` (e.g. `"target has 2 clean sightings"`) go into the existing Lane-C LLM job; `ClientLlmWorker`'s prompt is extended so the LLM **only phrases the reason** into the bot's reply — the decision is never the LLM's. Model: `qwen3:8b` (§3.7).

**Acceptance:** RCON: say "shoot Boris!" near a bot → verdict logged; `AGREE_SHOOT` → bot investigates the **last-sighted** position; suspected speaker → `REFUSE_SUSPECT_SPEAKER`; LLM reply contains phrasing but verdict identical across two runs (deterministic core).

---

## 10. Item 8 — Phrase-by-phrase speech HUD above the hotbar *(client)*

**Redero's request (verbatim):** *"Make the stt lines that you personally speak visible above the hotbar in the same status as the time clock for killers, dropping the lines phrase by phrase."*

**Style anchor:** WATHE's own `dev.doctor4t.wathe.client.gui.TimeRenderer` (+ `ScrollingDigit`) — same screen zone, same clean look. **Current state (D12):** bot subtitles render into **chatHud** (`WatheBotsClient.java:~77–95`, tone-colored `[Speaker] text`).

> Note on ambiguity: "the stt lines that you personally speak" could mean (a) the **bots'** spoken lines or (b) **Redero's own mic transcripts**. The spec covers **both feeds** through one renderer — Claude will confirm with Redero; whichever he meant works, and both can coexist.

### 10.1 Renderer
New client HUD element (Fabric `HudRenderCallback` or `FabricClientHudElement`): a small centered stack **above the hotbar** (same vertical band WATHE's clock uses), max **3 lines**, oldest on top. Each line: `[Speaker] text` with the existing tone colors (reuse the switch in `WatheBotsClient:~81`), subtle drop-shadow, fade-out after **~4 s**.

### 10.2 Phrase-by-phrase dropping
- **Bot lines:** `BotUtterancePayload` already arrives per utterance. Split `utterance.text()` into phrases on sentence punctuation (`.!?…`) with a max chunk ~48 chars; drop chunks **staggered ~0.8 s** (a tiny client-side queue), each chunk living its own 4 s lifetime.
- **Player STT lines:** on successful transcription (§3.6), push the same way with speaker `You` (accent color, e.g. GREEN).

### 10.3 Config
```java
public boolean showPhraseHud = true;  // HUD above hotbar; chat subtitles stay as-is (showSubtitles)
```
(If Redero prefers HUD *instead of* chat, one boolean flips it — implement chat suppression behind `showSubtitles` independently.)

### 10.4 Debug inject (for autoshot — no mic, no bots needed)
Client command `/wathebots hudtest` cycles 3–4 canned lines through the queue (mixed tones, multi-phrase) so the HUD can be screenshotted deterministically.

**Acceptance:** `/wathebots hudtest` shows staggered phrases above the hotbar, TimeRenderer-style placement; live bot speech appears there phrase by phrase; own mic transcript appears as `You`; ≤3 lines on screen, clean fade.

---

## 11. Consolidated acceptance checklist (Claude verifies on `run-server`)

| Item | Check |
|---|---|
| 1 | 4 config fields persist · meter animates on PTT · `Whisper offline` on killed whisper · `Clip too short` on tap · `[STT]` echo · `keep_alive` in worker body |
| 2 | Facing-promotion replies to 8-blk ambient · group election picks nearest (weight 9) · `[STT→NLU]` echo under `debugClues` · no dispatch at `llmWorkers=0` |
| 3 | 12-bot soak: 0 suffocation deaths · no corner-cut clips · snap+repath log · forced wall-tp → rescue log |
| 4 | 1 roof ambusher max · 22 s clean abort · strike sequence (equip→step→stab→holster) · all 6 strategies seen · rotation logs |
| 5 | Post-buy empty hand (inventory dump) · stab window equip/restow · watchdog silent in soak |
| 6 | Roof-sitter → `SAW_OUTSIDE` 0.90 + trust −0.45 · flatcar walker clean · vigilante engages |
| 7 | "shoot Boris!" → verdict log · sighting-only tracking · suspect-speaker refuse · deterministic verdict |
| 8 | `/wathebots hudtest` screenshot · live phrases staggered above hotbar · `You` line from mic |

Plus the standing invariant: **vanilla WATHE round with the mod installed but bots absent still works** (smoke check each build).

---

## 12. Delivery format & integration

**Gemini delivers** (files/text back to Redero, he copies them in):
1. **Full replacement files** mirroring the source tree: `code/src/main/java/redero/wathebots/...` for every touched/new file (new files clearly flagged), **or** unified diffs against `3185d17` — full files preferred.
2. **`NOTES.md`**: per item — what changed, insertion points, known risks, anything Claude should double-check.

**Claude's integration protocol:**
- Clean checkout of `3185d17` → apply files → `./gradlew build` → fix compile fallout myself (small, expected) → commit **per feature area** (8 commits) → deploy `build/libs/wathebots-0.1.0.jar` → `run-server/mods/` → RCON-verify per §11 → full secret_murder rounds → autoshot round (driver v2, gamescope-headless) → HTML report in the docs repo.
- Anything missing/broken gets patched locally; noted in NOTES.md so Gemini can follow up.

**Priority if time-boxed:** `1 + 2 + 8` (voice side — playable soonest) → `5` (hands) → `3` (nav) → `7` (persuasion) → `4` (killer) → `6` (suspicion).

**Do not touch:** `run-server/` scripts, autoshot profile, docs repo (except this file's home).