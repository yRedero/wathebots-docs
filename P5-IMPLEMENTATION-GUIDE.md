# Wathe Bots — P5 Implementation Guide (Agent Handoff Blueprint)

> **Audience:** Autonomous coding agent implementing **Phase P5 (Speech, Conversation, Always-On STT & Social-Deduction Reasoning)** in `yRedero/wathebots`.
> **Baseline Commit:** `604f671` (P4b complete: distributed Ollama `gemma3:4b`, Kokoro 16-voice 3D OpenAL TTS, Whisper PTT STT, `SpeechCoordinator`/`SpeechNlu`, initial `[ACTION:...]` loop).
> **Companion Specs (authoritative decisions):** `P5-SPEECH-SPEC.md` (v2), `ROADMAP.md`, `SCENARIOS-AND-REASONING.md`.
> **Status:** Ready to execute sequentially **P5a → P5b → P5c → P5d → P5e → P5f** once Redero gives the go-ahead. Verify each phase on `run-server` (RCON + autoshot) before starting the next.

---

## 1. Hard Invariants & Project Policies (Read First)

Do **not** violate any of these rules while implementing P5:

1. **Runtime stack:** Minecraft `1.21.1`, Fabric Loader `>=0.16.0`, Yarn mappings, Java `21`, Fabric API, WATHE `1.4.1`, Carpet `1.4.147`, Cardinal Components API.
2. **Thread safety (critical):**
   - **Never** read `World` / `BlockState` / entities or call `EntityPlayerActionPack`, `canSee`, or `BotController` mutations off the main server thread.
   - HTTP calls (`ClientLlmWorker`, `ClientTtsPlayer`, `ClientSttCapture`), audio capture, and WAV/PCM decoding run off-thread; marshal results back via `server.execute(...)` (server) or `client.execute(...)` (client / OpenAL render thread).
3. **No `Wathe:Extended` dependency:** All role checks must use vanilla WATHE APIs (`Role#canUseKiller()`, `Role#isInnocent()`, `GameWorldComponent#getAllKillerTeamPlayers()`).
4. **No role/goal leakage into LLM prompts or distributed client workers:**
   - Remember: LLM jobs execute on **players' clients** (Ollama). Never put literal role names (`KILLER`, `VIGILANTE`), internal goal enums, task priorities, teammate IDs, or unshown inventories into `LlmJobPayload` or `MemoryDigest`.
   - `MemoryDigest` must be structurally observation-only. Role differences express themselves through **server-side strategy** (disclosure mode, `stance`, `allowedActions`, private memory), not secret prompt leaks.
5. **Redero's locked v2 decisions:**
   - **Always-on VAD** (`sttMode = "vad"`) is the flagship default STT mode; PTT (`V`) stays as fallback; wake word is deferred.
   - **German / non-English localization** is deferred post-playtest (keep `PhraseBank` keyed by language so `"de"` drops in later with zero refactor).
   - **Server-hosted LLM** is deferred to backlog (not in P5a–P5e).
   - **Leak guard** catches **unbacked** role vocabulary only—witnesses who genuinely saw a knife/gun/corpse are allowed to say so. *When* and *to whom* they reveal it is governed by Feature I (game theory), not censorship.
   - **STT max clip length:** `12 s` default, configurable up to `20 s`.
   - **`SpeechIntentPayload`:** Delete outright (dead code from removed template renderer; bot-to-bot reports use `BotMemory` + `BotReportBus`).
   - **Barge-in ducking:** Strictly **one-directional**—player speech ducks nearby bot voices, and P0 screams duck *other bot voices*, but a bot voice/scream **never** interrupts or mutes the player's mic capture/transmission.

---

## 2. Current Codebase Map (Verified Ground Truth)

Every hook referenced in this guide exists in `src/main/java/redero/wathebots/`:

| File | Current Role | P5 Changes |
|---|---|---|
| `WatheBots.java` | Server init (`BotConfig.load`, `SpeechPayloads.init`, `WatheGameBridge.init`, `BotsCommand.register`, `END_SERVER_TICK` → `BotRegistry.tick()`) | Register `ServerMessageEvents.CHAT_MESSAGE` for typed-chat parity (P5a). |
| `config/BotConfig.java` | `config/wathebots.json` (`speechLanguage`, `speechLlmTimeoutTicks=80`, `speechMaxConcurrentJobs=4`, `speechRequireLlm=true`, `botNames`, `realNames`) | Add P5 server config keys (§3.2). |
| `client/ClientVoiceConfig.java` | `config/wathebots-client.json` (LLM/TTS/STT endpoints, `ttsVoices`, `ttsVolume`, `showSubtitles`) | Add P5 client config keys (§3.3). |
| `net/SpeechPayloads.java` | Registers S2C (`SpeechIntentPayload`, `LlmJobPayload`, `BotUtterancePayload`) & C2S (`SpeechCapabilityPayload`, `SpeechResultPayload`, `PlayerSpeechPayload`); tracks `LLM_CLIENTS`, `TTS_CLIENTS` | Delete `SpeechIntentPayload`; extend existing records; add `SpeechRosterPayload` S2C + worker busy map (§3.1). |
| `speech/SpeechCoordinator.java` | Single-lane round-robin LLM dispatch, 7 s per-bot cooldown, silent drop on cap/no-LLM, `[ACTION:...]` parse, `sanitize()`, `summarizeClues()` | Refactor into queue-backed coordinator + `SpeechScheduler` + `DialogueSession` + `MemoryDigest` + pre-gated actions + leak guard + worker failover. |
| `speech/SpeechNlu.java` | Substring name priority (`-1000`), English keyword check (`isAccusation`/`isGreeting`), always dispatches 1–2 parallel urgent LLM jobs | Rewrite as router: `NameResolver` + intent classifier + `A.8` testimony + `Lane S / Lane C` routing + low-confidence clarification. |
| `client/ClientLlmWorker.java` | 2-thread pool, stateless 1-shot prompt (`max_tokens=64`, `3800 ms` timeout), no `keep_alive` | Multi-turn `messages[]`, 3 mode prompts, `keep_alive: "15m"`, pre-gated action rules, `workerBusy` signal. |
| `client/ClientSttCapture.java` | Single-thread PTT-only `TargetDataLine` (16 kHz mono, 8 s cap), sends `isWhisper=false` always, no `prompt`/confidence | Rewrite for always-on VAD + 300 ms pre-roll + sustained-energy gate + echo filter + PTT/toggle + Whisper params + confidence. |
| `client/ClientTtsPlayer.java` | Single-thread Kokoro HTTP / `espeak-ng` CLI, voice = `Math.floorMod(voiceSeed, voices.size())` | 2-thread pool, prosody `speed`/gain, gender/name-stable voice selection. |
| `client/SpatialAudioEngine.java` | OpenAL 3D sources (`MAX_ACTIVE_SOURCES=6`), live entity position tracking | Listener 2-voice cap + queue (max 3), per-speaker self-overlap replacement, one-directional ducking & barge-in fade. |
| `client/WatheBotsClient.java` | `V` PTT keybind, `:11434` 10 s TCP probe, chat-HUD subtitles | Soft-mute keybind, HUD subtitle overlay + mic indicator, `SpeechRosterPayload` receiver, `workerBusy` heartbeat. |
| `bot/BotController.java` | `tickAmbientLook()` (L1245), `checkOpenExteriorDoorCuriosity()` (L1290), `onHallwayYield()` (L1327), `currentAreaName()` (L1351), `applyLlmFollow/GotoLandmark/BackAway` (L1357–1404), `tickLlmDirective()` (L1406) | Hash-seeded ambient timers, provisional conversation focus lock, `applyLlmStopFollow` / `applyLlmLeadToClue`, live-FOV & activity helpers. |
| `bot/BotMemory.java` | `sightings`, `seenKillers`, `credibility`, `trust`, `cleanSightings`, `visitedSegments`, `clues` (cap 12), `pairs` (cap 16), `investigatedBodies`, `knownVigilante*`, `canConfideIn()` | Add `recentDialogue` / `hearsay` helpers, live-visible snapshot accessor, `isBodySkeleton` / exit-retrace / pair exposure helpers for `MemoryDigest`. |
| `bot/BotPersonality.java` | 7 float traits + `Quirk` + `GaitStyle` + `summary()` | Add `naturalTraits()`, `firstWordsDelayTicks(UUID)`, `talkativeness()`, `speechCooldownTicks()`. |
| `bot/BotReportBus.java` | `emitScream`, `announceBodyFound`, `reportSighting` | Route through `SpeechScheduler` priorities (`P0`/`P2`) + `Feature I` disclosure policy (P5f). |
| `command/BotsCommand.java` | `/wathebots speech status`, `/wathebots say`, `/wathebots hear`, `/wathebots memory`, `/wathebots debugclues` | Add `/wathebots speech transcript [name]`, `/wathebots speech test <name> <text>`, expanded `speech status`. |

---

## 3. Target Architecture & Wire/Config Contracts

### 3.1 End-to-End Pipeline

```
┌────────────────────────────────── CLIENT ──────────────────────────────────┐
│  Mic (Always-On VAD + 300ms pre-roll | PTT V | Toggle)  ──► Whisper :8178  │
│  + Roster initial_prompt biasing + Echo-bleed filter + Avg-logprob conf    │
└────────────────────────────────────┬───────────────────────────────────────┘
                                     │ C2S PlayerSpeechPayload (or Server CHAT)
                                     ▼
┌────────────────────────────────── SERVER ──────────────────────────────────┐
│  SpeechNlu (Router)                                                        │
│   ├─ NameResolver (exact → prefix → alias/phonetic → fuzzy → facing)       │
│   ├─ AddressingMode: DIRECT | DIRECT_BYSTANDERS | GROUP | AMBIENT          │
│   ├─ Intent: ALIBI | WITNESS | SUSPECT | ACCUSER | REQUEST | GREETING | …  │
│   ├─ A.8 Mention-Triggered Testimony (live-FOV check → sighting memory)    │
│   └─ Provisional Focus Lock on Primary Responder (immediate gaze + stop)   │
│                                                                            │
│   ├──► Lane S (Ambient/Reactive/Offline) ──► PhraseBank (anti-repeat)      │
│   │         └─► SpeechScheduler (P0..P4, 3/10s budget, dequeue validity)   │
│   │                                                                        │
│   └──► Lane C (Player Conversation / Accusation Defense)                   │
│             ├─ DialogueSession (server-side turn history, focus lock)      │
│             ├─ MemoryDigest (observation-only, live-FOV, redacted)         │
│             ├─ Pre-gated AllowedActions + Stance (Feature I)               │
│             └─ Idle-preferred Client LLM Dispatch (+1 retry failover)      │
└──────────────────────────┬─────────────────────────▲───────────────────────┘
       S2C LlmJobPayload   │                         │ C2S SpeechResultPayload
                           ▼                         │
┌────────────────────────────────── CLIENT (1 Worker) ───────────────────────┐
│  ClientLlmWorker (multi-turn messages[], keep_alive=15m, mode prompts)     │
└────────────────────────────────────────────────────────────────────────────┘
                           │ (Server: validate [ACTION], LeakGuard, sanitize,
                           │  record in DialogueSession + nearby bot memory)
                           ▼ S2C BotUtterancePayload (nearby clients)
┌────────────────────────────────── CLIENT (All Nearby) ─────────────────────┐
│  ClientTtsPlayer (2-thread Kokoro + speed prosody + voice registry)        │
│   └─► SpatialAudioEngine (cap 2 voices, no self-overlap, 1-way ducking)    │
│  + HUD Subtitles (works TTS-off) + Echo-suppression ring buffer            │
└────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 `SpeechPayloads.java` Wire Contracts

Implement these exact payload changes cleanly (note: client & server share the same jar):

1. **DELETE `SpeechIntentPayload`** completely (remove record, `PayloadTypeRegistry.playS2C().register(...)`, and `broadcastIntent(...)`).
2. **`SpeechCapabilityPayload` (C2S)** — add `boolean workerBusy`:
   ```java
   public record SpeechCapabilityPayload(boolean hasLlm, boolean hasTts, boolean workerBusy) implements CustomPayload
   ```
   Track `Map<UUID, Boolean> LLM_WORKER_BUSY = new ConcurrentHashMap<>()` on server so dispatch prefers idle workers.
3. **`SpeechRosterPayload` (S2C, NEW)** — sent on player join and on `ON_FINISH_INITIALIZE`:
   ```java
   public record SpeechRosterPayload(List<String> names, String language) implements CustomPayload
   ```
   Used by `ClientSttCapture` to build Whisper's `initial_prompt` (`names` capped at 32 entries, each ≤32 chars).
4. **`PlayerSpeechPayload` (C2S)** — extend with `source` and `confidence`:
   ```java
   public record PlayerSpeechPayload(
       String transcript,   // max 256 chars
       boolean isWhisper,   // true when Shift held or quiet-voice whisper
       byte source,         // 0=VAD, 1=PTT, 2=TOGGLE, 3=CHAT
       float confidence     // 0.0..1.0 (1.0 for CHAT / unknown)
   ) implements CustomPayload
   ```
5. **`LlmJobPayload` (S2C)** — replace `recentClues` with structured P5 fields:
   ```java
   public record LlmJobPayload(
       String requestId,       // <=64
       String speakerUuid,     // <=40
       String speakerName,     // <=32
       String personaTag,      // <=128 (natural-language adjectives, NOT raw floats!)
       byte mode,              // 0=CONVERSATION, 1=REACTION, 2=REPORT
       String tone,            // <=24 (casual|alert|scream|whisper|gaslight|curious|accusation)
       String intent,          // <=24 (QUESTION_ALIBI|QUESTION_WITNESS|...|NONE)
       String stance,          // <=16 (WITNESS|ACCUSER|DEFENDER|VOUCHER|NEUTRAL)
       int allowedActionsMask, // bitmask of server-approved [ACTION:...] options
       int sessionId,          // 0 if one-shot
       String subject,         // <=64 (interlocutor or event subject)
       String detail,          // <=192 (Area, live context, roster snippet)
       String digest,          // <=640 (MemoryDigest natural-language lines)
       List<String> history,   // <=6 entries, each "U|<text>" or "A|<text>" (<=180 chars each)
       String heardPrompt,     // <=256 (empty for non-reply)
       String language         // <=16
   ) implements CustomPayload
   ```
   **AllowedActions bitmask constants** (shared in `SpeechPayloads`):
   - `ACT_GOTO_CAR = 1 << 0`
   - `ACT_FOLLOW = 1 << 1`
   - `ACT_STOP_FOLLOW = 1 << 2`
   - `ACT_LEAD_TO_CLUE = 1 << 3`
   - `ACT_SUSPECT = 1 << 4`
   - `ACT_VOUCH = 1 << 5`
   - `ACT_BACK_AWAY = 1 << 6`
6. **`BotUtterancePayload` (S2C)** — add `sessionId`, `voiceId`, and `prosodyFlags`:
   ```java
   public record BotUtterancePayload(
       String speakerUuid,
       String speakerName,
       String voiceId,      // <=32 (empty = fallback to voiceSeed hash)
       int voiceSeed,
       String tone,
       String text,         // <=240
       double x, double y, double z,
       float maxRange,
       int sessionId,       // 0 = ambient/non-session
       byte prosodyFlags    // bit0=lowMood, bit1=priorityP0, bit2=whisper
   ) implements CustomPayload
   ```

### 3.3 `BotConfig.java` (`config/wathebots.json`) New Keys

Add with safe defaults (Gson automatically populates defaults when loading existing files if initialized on the fields):

```java
// --- P5 speech & conversation ---
public double speechHearRange = 22.0;
public int speechNameFuzziness = 1;
public Map<String, List<String>> speechNameAliases = new HashMap<>();
public int speechMaxUtterancesPerWindow = 3;
public int speechWindowTicks = 200;              // 10s
public int speechRoundStartSilenceTicks = 1800;  // 90s settling phase
public boolean speechLlmForAmbient = false;      // optional 25% Lane-S promotion
public boolean speechLeakGuard = true;           // unbacked role-vocab net
public boolean speechLeakGuardHardcore = false;  // off by default per Redero
public int speechSessionIdleTicks = 1200;        // 60s
public int speechMaxTurns = 8;
public boolean speechEnableChatInput = true;     // typed chat -> SpeechNlu
```
Note: `speechRequireLlm` remains `true`, now meaning *"Lane C requires LLM (else Lane-S shrug); Lane S never requires LLM."*

### 3.4 `ClientVoiceConfig.java` (`config/wathebots-client.json`) New Keys

```java
// --- P5 STT (always-on VAD flagship) ---
public String sttMode = "vad";              // "vad" (default) | "ptt" | "toggle"
public float sttVadThreshold = 0.02f;       // RMS floor (auto-calibrated upward if noisy)
public int sttVadMinSpeechMs = 250;         // minimum voiced frames to ignore key clicks
public int sttVadTrailingSilenceMs = 800;   // pause duration that closes a segment
public int sttVadPreRollMs = 300;           // circular buffer prepended to avoid clipping names
public String sttWakeWord = "";             // empty = disabled (future shared-room option)
public String sttMicDevice = "";            // substring match against AudioSystem mixer/line
public float sttMicGain = 1.0f;             // 0.5..3.0 software pre-amp
public int sttMaxSeconds = 12;              // default 12, clamp [4..20]
public String sttWhisperModifier = "shift"; // held with PTT for isWhisper=true
public float sttConfidenceFloor = 0.35f;    // below -> mumbled clarification turn
public String llmKeepAlive = "15m";         // prevents Ollama mid-round cold unload
// --- P5 TTS & Audio ---
public float ttsSpeedAlert = 1.15f;
public float ttsSpeedScream = 1.25f;
public float ttsSpeedWhisper = 0.80f;
public int ttsMaxConcurrentVoices = 2;      // within 16 blocks
```

---

## 4. Phase-by-Phase Implementation Blueprint

---

### Phase P5a — Scheduler, Two-Lane Split, Offline PhraseBank, Round-Start Stagger, Audio Cap & Chat Parity

**Goal:** Eliminate the round-start chatter flood, make the train talk naturally even with 0 LLM clients (`droppedNoLlm=0`, `laneS>0`), cap overlapping client audio, and wire typed chat into `SpeechNlu`.

#### Step P5a.1 — Create `speech/PhraseBank.java`
- Server-side procedural phrase bank, keyed by `(String lang, String eventKey, String archetypeOrTone)`.
- Maintain a per-bot `Map<UUID, Deque<String>> recentLines` (cap 12) so a bot never repeats a line while alternatives exist.
- Selection helper: `PhraseBank.pick(BotController speaker, String eventKey, String tone, String subject, String area)`.
  - Support lightweight placeholder substitution: `{subject}`, `{area}` (with fallback `"around here"` if blank).
  - Flavor by `speaker.personality.quirk` (`PARANOID`, `CALM`, `NOSY`, `RUNNER`) and `tone`.
- Populate **~250–350 natural, terse spoken English lines** (6–14 words max, voice-chat cadence, zero robotic narration) across these event keys:
  - `SMALL_TALK_VOUCHED`, `SMALL_TALK_SUSPECT`, `SMALL_TALK_STRANGER`
  - `HEARD_SOUND_LOUD` (gunshot/scream/crowbar), `HEARD_SOUND_SUBTLE` (footstep/door)
  - `BODY_FOUND_FRESH`, `BODY_FOUND_SKELETON`
  - `REPORT`, `FRAME`, `SCREAM`
  - `DOOR_JAMMED_OPEN`, `HALLWAY_EXCUSE`, `SIT_TOGETHER`, `FRESH_AIR`, `MOOD_EAT_DRINK`, `MOOD_SLEEP`
  - `GREETING`, `CONVERSATION_SHRUG` (*"Hm? Yeah… maybe."*, *"Not really sure, honestly."*)
  - `ROUND_START`, `ENDGAME`, `NAME_OVERHEARD` (*"Did someone say my name?"*), `BYSTANDER_MURMUR` (*"What did he say?"*, *"Wait, what?"*)
- Structure the bank as `Map<String, Map<String, List<String>>>` keyed by `lang` (`"en"` populated now; unknown langs fall back to `"en"`).

#### Step P5a.2 — Create `speech/SpeechScheduler.java`
Replaces ad-hoc `LAST_SPOKE_TICK` + drop-on-full logic in `SpeechCoordinator`.

- **Priority enum:**
  - `P0_INTERRUPT` — screams, fresh body reports, urgent accusations, player `DIRECT` address while bot is mid-utterance. Bypasses per-bot cooldown and global budget; globally capped at **1 per 40 ticks (2 s)**.
  - `P1_CONVERSATION` — Lane-C replies. Never dropped on budget overflow; delays until next slot.
  - `P2_REACTIVE` — heard sounds, open exterior doors, body reactions, hallway excuses, `A.8` testimony. TTL `20 s` (400 ticks).
  - `P3_TOPIC` — D.4 conversation starters. TTL `45 s` (900 ticks).
  - `P4_AMBIENT` — idle smalltalk, train flavor, round-start murmur. TTL `90 s` (1800 ticks).
- **Sliding global window:** `Deque<Long> recentBroadcastTicks` pruning entries older than `cfg.speechWindowTicks` (default 200 ticks = 10 s).
  - Steady state budget: `cfg.speechMaxUtterancesPerWindow` (default 3 per 10 s).
  - **Lobby phase:** budget `1 per 400 ticks` (20 s), P4 only (unless player directly addresses a bot → P1).
  - **Round-start settling phase** (`now - roundStartTick < cfg.speechRoundStartSilenceTicks`, default 90 s): P4 budget halved (`max(1, budget / 2)`), **and enforce `15 s` (300 ticks) minimum gap between any two `ROUND_START` / first utterances**.
- **Per-bot cooldown:** `long cooldown = Math.round(20.0 * (4.0 + 8.0 / Math.max(0.15f, bot.personality.socialness)))` ticks (social bots ~14 s, quiet bots ~57 s); `P0` and `P1` exempt.
- **Speaker rotation:** Track `Map<UUID, Long> lastSpokeTick` and sort same-priority queued jobs by oldest `lastSpokeTick` first so one chatty bot doesn't monopolize the train.
- **Topic deduplication:** `Map<String, Long> recentTopicKey` (`clueType + ":" + subject`) — reject duplicate `P2..P4` jobs within `600 ticks` (30 s) unless flagged as a `response` (Lane C or bystander murmur).
- **Queue eviction:** Bounded queue (capacity 24). When full, evict oldest `P4` → `P3` → `P2`; never evict `P0`/`P1`.
- **CRITICAL — Dequeue-time spatial/context validity check:**
  - Every queued `ScheduledJob` stores `String originArea`, `Vec3d originPos`, and `boolean requireNearbyListener`.
  - When popped in `SpeechScheduler.tick(MinecraftServer server, long now)`:
    1. Drop if bot dead/spectator or `now - createdTick > priority.ttlTicks`.
    2. For `HALLWAY_EXCUSE`, `DOOR_JAMMED_OPEN`, `SIT_TOGETHER`: drop if `bot.bot.squaredDistanceTo(originPos) > 6.0 * 6.0` (prevents saying *"Excuse me"* alone in a different cabin 10 s later!).
    3. For `SMALL_TALK*` / `P3_TOPIC`: drop if no living player/bot is within `10` blocks anymore.
    4. For `Lane S` jobs: emit `BotUtterancePayload` immediately via `SpeechCoordinator.broadcastLaneS(...)` (or promote 25% to LLM only when `cfg.speechLlmForAmbient && !SpeechPayloads.llmClients().isEmpty()`).
    5. For `Lane C` jobs: dispatch to `SpeechCoordinator.dispatchLlmJob(...)`.
- **Lifecycle hooks:**
  - Call `SpeechScheduler.onRoundStart(now)` from `WatheGameBridge` (`ON_FINISH_INITIALIZE`).
  - Call `SpeechScheduler.clear()` on `ON_GAME_STOP` / `BotRegistry.stop()`.
  - Call `SpeechScheduler.tick(server, now)` inside `BotRegistry.tick()`.

#### Step P5a.3 — Destroy Round-Start Timer Alignment (`BotController.java` + `BotPersonality.java`)
- In `BotPersonality.java`, add:
  ```java
  /** Round-start first-words stagger: 20s–160s, social/nosy early, calm/cautious late. */
  public int firstWordsDelayTicks(UUID botId) {
      int hashJitter = Math.floorMod(botId.hashCode(), 20 * 50); // 0..50s deterministic spread
      float baseSec = (quirk == Quirk.CALM || socialness < 0.35f) ? 85f : 25f;
      baseSec += (1.0f - socialness) * 35f;
      return Math.min(20 * 160, Math.max(20 * 20, Math.round(baseSec * 20f) + hashJitter));
  }
  ```
- In `BotController.onFinishInitialize()`:
  - Seed `nextSocialTalkTick = age + personality.firstWordsDelayTicks(bot.getUuid())` (instead of letting all 8 bots hit `tickAmbientLook` on tick ~120 together!).
  - Seed `nextIdleLookTick = age + 20 + Math.floorMod(bot.getUuid().hashCode(), 90)`.
- Migrate `BotController` (`tickAmbientLook`, `checkOpenExteriorDoorCuriosity`, `onHallwayYield`) and `BotReportBus` (`emitScream`, `announceBodyFound`, `reportSighting`) to enqueue through `SpeechScheduler.enqueueLaneS(...)` with proper priorities (`SCREAM`/`REPORT`/`BODY_FOUND_FRESH` → `P0`; `DOOR_JAMMED_OPEN`/`HALLWAY_EXCUSE`/`BODY_FOUND_SKELETON` → `P2`; `SMALL_TALK` → `P4`).

#### Step P5a.4 — Client Voice Cap, Self-Overlap Guard & Ducking (`SpatialAudioEngine.java`)
- **No self-overlap:** Before creating a new OpenAL source for `speakerId`, if `ACTIVE` already has a source with the same `speakerId`, stop and delete that older source/buffer immediately (so a P0 scream interrupts the bot's own casual line instead of double-voicing!).
- **Simultaneous voice cap (`ttsMaxConcurrentVoices`, default 2 within 16 blk):**
  - Count active sources within `16.0` blocks of `client.player`.
  - If `>= cap` and incoming is **not** `P0`: enqueue into a `Deque<PendingAudio>` (max size 3; drop oldest non-P0 on overflow) and drain inside `SpatialAudioEngine.tick(client)` as active sources finish.
  - If incoming **is** `P0`: play immediately and apply **40% ducking** (`gain *= 0.6f`) to all other active bot sources until the P0 source finishes.

#### Step P5a.5 — Typed-Chat Parity (`WatheBots.java` + `SpeechNlu.java`)
- In `WatheBots.onInitialize()`, register `ServerMessageEvents.CHAT_MESSAGE.register((message, sender, params) -> ...)`:
  - Check `BotConfig.get().speechEnableChatInput`, `sender != null`, `sender.isAlive()`, `!sender.isSpectator()`.
  - Extract raw text (`message.getContent().getString().trim()`); ignore if length `< 2` or starts with `/`.
  - Enforce a 7 s (140-tick) per-player cooldown map so chat spam doesn't flood bots.
  - Call `SpeechNlu.onPlayerSpeech(sender, text, false, SpeechSource.CHAT, 1.0f)`.
- Update `/wathebots hear <player> <text>` in `BotsCommand.java` to call the exact same `SpeechNlu.onPlayerSpeech(..., SpeechSource.CHAT, 1.0f)` method.

#### P5a Acceptance Criteria & RCON Verification
1. Start an 8-bot round (`run-server`, **0 LLM clients connected**).
2. Run `/wathebots speech status` at T+10s, T+30s, T+90s:
   - `droppedNoLlm=0`, `laneS > 0`.
   - Zero bots speak before T+20s; ≤3 utterances per 10 s window during first 90 s; no two opening lines within 15 s.
3. Type a chat message in lobby (or run `/wathebots hear <player> Hey everyone`): nearest bot reacts cleanly.
4. Trigger 3 overlapping events near a client: `SpatialAudioEngine` plays at most 2 simultaneously within 16 blk, zero self-overlap.

---

### Phase P5b — `NameResolver`, Addressing Modes, Mention-Triggered Testimony (`A.8`), Bystanders, Gossip & Whisper Biasing

**Goal:** Bots reliably hear their own names (even with Whisper typos), distinguish direct address from group/ambient speech, volunteer witness testimony when *any* passenger's name is spoken (`A.8`), and whisper stealthily.

#### Step P5b.1 — Create `speech/NameResolver.java`
Covers **all living, non-spectating `ServerPlayerEntity`s** (bots AND human players).

```java
public record ResolvedNames(
    AddressingMode mode,               // DIRECT, DIRECT_BYSTANDERS, GROUP, AMBIENT
    @Nullable ServerPlayerEntity primaryAddressed, // non-null if DIRECT / DIRECT_BYSTANDERS
    List<ServerPlayerEntity> allMentioned,         // every resolved player in transcript
    boolean hadNearMiss,                           // fuzzy distance == 2 unresolved token (for telemetry)
    String nearMissToken
) {}
```

**6-stage resolution pipeline (first confident hit per token/bigram wins):**
1. **Normalize:** lowercase, NFKD strip diacritics, replace punctuation (`'`, `.`, `,`, `?`, `!`) with spaces, collapse whitespace. Keep raw tokens AND adjacent bigrams (catches `"otto line"` → `"ottoline"`!).
2. **Exact token/bigram match** against roster lowercase names.
3. **Unambiguous prefix match (≥3 chars):** e.g., `"viv"` → `Vivian`, `"nat"` → `Nathaniel`, `"ben"` → `Benjamin`, accepted **only** if exactly one living player starts with that prefix.
4. **Alias & phonetic table:**
   - Pre-populate hand-curated aliases + common Whisper mishearings for all 48 vintage `BotConfig.botNames` (e.g., `Ottoline` → `["otto","ottie","ottoline","ottilia","otto line"]`; `Boris` → `["morris","doris","boris"]`; `Nellie` → `["nell","nelly","nellie"]`; `Georgie` → `["george","georg","georgie"]`; `Ursula` → `["erula","ursula"]`; `Xiomara` → `["simona","ziomara","xiomara"]`; `Otis` → `["odis","otter","otis"]`; `Wilhelmina` → `["wilma","mina","willa"]`, etc.).
   - Merge `BotConfig.get().speechNameAliases` overrides on top.
5. **Fuzzy Levenshtein fallback:** distance `<= Math.max(1, Math.min(cfg.speechNameFuzziness, name.length() / 4))` **with margin rule**: accept only if the second-best roster candidate is at least `+2` edits farther away. If a token has edit distance `<= 2` without meeting the margin rule, set `hadNearMiss = true` and increment `unresolvedNames` in `SpeechCoordinator` telemetry.
6. **Contextual facing boost:** If an ambiguous match narrows down to 2 candidates and **exactly one** of them is within `4.0` blocks and facing the speaker (within 65° yaw), resolve to that candidate.

**Group keywords (case-insensitive):** `"hey everyone"`, `"hey guys"`, `"everybody"`, `"everyone"`, `"listen up"`, `"yo all"`, `"you guys"`, `"all of you"`.

#### Step P5b.2 — Earshot, 2× Overheard Name Reaction & Whisper Mode
- Normal earshot: `cfg.speechHearRange` (default `22.0` blk).
- Whisper earshot: `cfg.speechHearRange / 2.75` (`8.0` blk).
- **Special 2× range name reaction (`A.3`):** If `primaryAddressed` is a bot at distance `(earshot, earshot * 2.0]` (e.g., 22–44 blk normal), it does **not** answer via Lane C, but immediately calls `steering.face(speaker.getEyePos())` and enqueues a `P2` Lane-S line (`NAME_OVERHEARD`, e.g., *"Did someone say my name?"*) with 30 s cooldown.
- **Named whisper (`isWhisper == true`):** Responder replies with `tone = "whisper"`, `prosodyFlags |= PROSODY_WHISPER`, reduced `maxRange = 9.0f`, and higher willingness for `[ACTION:FOLLOW]`.

#### Step P5b.3 — Implement `A.8` Mention-Triggered Testimony
Whenever `allMentioned` is non-empty (even in `AMBIENT` mode—e.g., player mutters *"Where's Boris?"* to nobody in particular):
1. Check per-mentioned-UUID 30 s testimony cooldown (`LAST_TESTIMONY_TICK`). If on cooldown, skip (second bot can corroborate later in Feature I, never pile on simultaneously).
2. For each mentioned player `M` (excluding the speaker themselves):
   - **Self-mention:** If `M` is the directly addressed bot itself, route through normal Lane-C (`QUESTION_ALIBI`) instead of A.8.
   - **Live-FOV shortcut (critical immersion check!):** Check if any listener bot currently sees `M` in FOV within `14` blocks right now (`bot.memory.isCurrentlyVisible(M.getUuid(), now)`). If yes, that listener wins immediately with high priority (*"He's right over there."* + `steering.face(M.getEyePos())`).
   - **Sighting memory search:** Otherwise, find the listener bot in earshot (not `M`) with the **freshest** `BotMemory.Sighting` of `M` (`now - sighting.tick <= 20 * 180`, 3 min).
   - **Exposure-cost check (foundation for Feature I):** If `listener.role.canUseKiller()` and the sighting was near an investigated fresh body within 30 s, roll between vague Lane-C deflection or silence. Otherwise enqueue a `P2` Lane-C testimony job (if LLM online) or Lane-S sighting line with `subject = M.getName()`, `detail = "mentioned_testimony"`.
   - Record `LAST_TESTIMONY_TICK.put(M.getUuid(), now)`.

#### Step P5b.4 — Bystander Reactions (`A.5`) & Gossip Chains (`A.6`, `A.7`)
- **Bystander roll (`A.5`):** For each non-primary bot in earshot during `DIRECT_BYSTANDERS` or `GROUP`:
  - Always `steering.face(speaker.getEyePos())` (free, makes the room feel alive).
  - Roll murmur probability: `0.15f + 0.35f * curiosity + (quirk == NOSY ? 0.25f : 0f)`. If triggered, enqueue a `P4` Lane-S `BYSTANDER_MURMUR` (1.5–4 s delayed so it doesn't collide with the primary responder).
- **Hearsay clues (`A.6`):**
  - On `AMBIENT` speech or overheard bot utterance (`A.7`), listeners record `memory.addClue("HEARSAY", speakerName, snippet, now, 0.70f * listener.memory.getCredibility(speakerId))`.
  - Run `NameResolver` on finalized **bot utterances** in `SpeechCoordinator.onLlmResult` / `broadcastLaneS` so when Bot A accuses Bot B aloud, nearby bots record `MENTIONED` / `HEARSAY` clues against Bot B (with credibility decay).

#### Step P5b.5 — Roster Push (`SpeechRosterPayload`) & Whisper `initial_prompt` Biasing (`F.4`)
- On player join and `ON_FINISH_INITIALIZE`, server collects all living player + bot names and broadcasts `SpeechRosterPayload(names, cfg.speechLanguage)` to all connected clients.
- `WatheBotsClient` caches `static volatile List<String> cachedRosterNames` and `cachedLanguage`.
- `ClientSttCapture.transcribeAndSend(...)` appends a `prompt` multipart form field to the Whisper `/inference` POST:
  ```
  The Last Voyage of the Harpy Express. Passengers: Vivian, Beatrice, Boris, Nellie, ...
  Terms: crowbar, vigilante, knife, poison, scorpion, body bag, dining car, bar car, cabins, gangway, roof, lounge.
  ```
- Fix `isWhisper` in `ClientSttCapture`: check if `Shift` (`GLFW_KEY_LEFT_SHIFT` / `RIGHT_SHIFT`, matching `cfg.sttWhisperModifier`) was held during PTT, OR mean capture RMS is below `0.035f` (soft voice heuristic) → send `isWhisper = true`.

#### P5b Acceptance Criteria & RCON Verification
1. `/wathebots speech test <player> "Boris, where were you?"` 5× → `Boris` is primary responder ≥4/5, turns to speaker.
2. `/wathebots speech test <player> "Morris, did you see anyone?"` → resolves to `Boris` via phonetic alias.
3. Place `Boris` 30 blk away → `/wathebots speech test <player> "Boris!"` → `Boris` turns toward speaker and triggers `NAME_OVERHEARD`.
4. `/wathebots speech test <player> "Hey everyone, stay together"` → exactly 1 elected responder; nearby bystanders face speaker.
5. Mention a recently seen bot (`"Where is Vivian?"`) in AMBIENT mode → a witness bot with sighting memory answers with where it saw Vivian (or *"right over there"* if visible).

---

### Phase P5c — `DialogueSession`, History-Aware `ClientLlmWorker`, `MemoryDigest` Redaction, Pre-Gated Actions & Leak Guard

**Goal:** Real multi-turn free conversation grounded in redacted bot memory, zero speech-vs-action contradictions, zero role leaks, 15 proactive talking points, and full transcript/redaction debugging.

#### Step P5c.1 — Create `speech/DialogueSession.java`
Canonical conversation history lives **server-side** (because LLM jobs round-robin across different client workers!).

- Key: `record SessionKey(UUID botId, UUID playerId) {}` + monotonic `int sessionId`.
- State fields:
  - `Deque<Turn> turns` (`record Turn(boolean isPlayer, String speakerName, String text, long tick) {}`, max 12 stored, last 6 serialized into `LlmJobPayload.history`).
  - `long lastActivityTick`, `long closedTick` (for 60 s warm-tail re-engage), `int turnCount`, `boolean provisional` (opened immediately on `SpeechNlu` dispatch before LLM returns!).
- **Provisional focus lock (instant latency masking):**
  - The moment `SpeechNlu` selects a primary responder, open/touch `DialogueSession` and call `responder.enterConversationFocus(speaker.getUuid(), 20 * 6)` on `BotController`:
    - Immediately stops wandering (`steering.stop()`), locks `steering.face(speaker.getEyePos())`, suppresses Lane-S ambient lines, and optionally triggers a subtle head nod/tilt.
  - When the reply arrives, extend focus lock for `45 s` idle (or until player leaves earshot, `turnCount >= cfg.speechMaxTurns` (8), or bot hits urgent survival/flee/killer-escape state).
- **Second-human preemption:** If Player B sends a `P0` or explicit `DIRECT` address to a bot currently in session with Player A, close/pause Session A and switch focus to Player B cleanly.
- **Sequential multi-responder (`C.2`):** When a player speaks within 10 blk of 2 bots, dispatch **only 1** primary Lane-C job immediately. Store a `PendingSecondary(botId, playerId, transcript, delayTicks=30..60)`. Once Primary's utterance completes, feed `PrimaryName + " just replied: \"" + primaryText + "\""` into Secondary's `detail` and dispatch Secondary—so Bot 2 builds on Bot 1 instead of repeating/overlapping!

#### Step P5c.2 — Create `speech/MemoryDigest.java` (Redacted Natural Language)
Replaces `SpeechCoordinator.summarizeClues()`. **Structurally has NO access to `bot.role`, `BotPhase` internals, task priorities, or `bot.bot.getInventory()`.**

Output budget: **≤8 lines, ≤640 chars**, ordered by live state → intent-relevant memories → recency:

```
Right now: in bar car, sitting. Visible nearby: Nellie, Arthur. Alone=no.
You remember:
- ~1 min ago: you saw Nellie walk toward the dining car, empty-handed.
- ~2 min ago: you saw Arthur leave the sleeper car right before a fresh body was found there.
- ~3 min ago: you saw Clara and Arthur together near the cabins.
- ~4 min ago: you heard a loud door jam near the back gangway.
- Visited cars: bar, dining. Not yet: cabins, front.
- Boris told you he was in the bar (you half believe him).
- You feel: a bit hungry.
```

**Required digest feeds (bridging `SCENARIOS-AND-REASONING.md` into P5c):**
1. **`Right now:` header:** `bot.currentAreaName()`, activity (`sitting` / `walking` / `checking a body` / `in a blackout`), currently visible players in FOV (`<=12 blk`, fixes the *"Boris is right over there"* gap), and `1-on-1 alone with <Name>` if `nearbyAliveCount == 1`.
2. **Sightings (`BotMemory.sightings`):** Format relative age (`just now` / `~1 min ago` / `~3 min ago`). Only say `"holding a knife"` or `"holding a gun"` if the sighting's `holdingKnife`/`holdingGun` flag is true (already FOV+LOS gated in `BotMemory.scan()`).
3. **Fresh vs. Skeleton corpses (`A2`):** Format body clues as `"a fresh body (just happened)"` vs `"an old skeleton body"`.
4. **Exit-direction retracing (`A3`) & Paired disappearances (`A4`):** Surface `left_crime_scene` clues and `BotMemory.pairs` entries as plain English (*"you saw X and Y together earlier"*).
5. **Suspicion (`seenKillers`) — PARTIAL redaction:** Never emit `"you suspect X"` from internal bookkeeping; only emit `"something felt off about X"` when backed by an exposed observation/hearsay clue.
6. **Trust/credibility — ADJECTIVES ONLY:** Convert floats to words (`>=0.75` `"you trust them"`, `0.45..0.74` `"you half believe them"`, `<0.45` `"you barely believe them"`). Never print raw floats!
7. **Peace-sign clue (`C2`):** When `BotController` mirrors a player's crouch-greet, record a lightweight `"PEACE_GREET"` clue so the digest can say `"<Name> gave you a friendly crouch-greet earlier"`.
8. **Own killer actions:** Only appear if recorded as neutral first-person movement/location clues (*"you were in cabin 5 earlier"*), never mentioning killer items or intent.
9. **Intent weighting:** Sort candidates by `recency * confidence * intentBoost` (e.g., `QUESTION_WITNESS` boosts sightings/sounds/bodies; `QUESTION_ALIBI` boosts `visitedSegments` and recent places).

#### Step P5c.3 — Natural-Language `BotPersonality.naturalTraits()`
Add to `BotPersonality.java`:
```java
public String naturalTraits() {
    List<String> t = new ArrayList<>();
    t.add(switch (quirk) {
        case RUNNER -> "jumpy";
        case SLOW -> "laid-back";
        case NOSY -> "nosy";
        case CALM -> "calm";
        case SHARP -> "observant";
        case PARANOID -> "paranoid";
    });
    if (caution > 0.65f) t.add("cautious");
    else if (aggression > 0.65f) t.add("blunt");
    if (socialness > 0.65f) t.add("chatty");
    else if (socialness < 0.35f) t.add("reserved");
    return String.join(", ", t);
}
```
Pass `speaker.personality.naturalTraits()` into `LlmJobPayload.personaTag` instead of `summary()`.

#### Step P5c.4 — Question-Intent Classifier (`SpeechNlu.java`)
Classify every incoming transcript into `SpeechIntent`:
- `QUESTION_ALIBI`: `"where were you"`, `"what were you doing"`, `"where have you been"`, `"what'd you do"`
- `QUESTION_WITNESS`: `"did you see"`, `"seen anything"`, `"hear anything"`, `"notice anything"`, `"what happened"`, `"where is"`, `"where's"`
- `QUESTION_SUSPECT`: `"who do you think"`, `"who did it"`, `"anyone suspicious"`, `"who's sus"`, `"trust"`
- `QUESTION_ACCUSER`: accusation keywords + addressed bot mentioned
- `REQUEST_ACTION`: `"follow"`, `"come with"`, `"check"`, `"go to"`, `"wait here"`, `"stop following"`, `"stay here"`, `"show me"`
- `GREETING`: `"hi"`, `"hey"`, `"hello"`, `"yo "`
- `QUESTION_OTHER`: contains `?` or question starter (`who/what/where/when/why/did/are/have`)
- `STATEMENT`: default

#### Step P5c.5 — Pre-Gated `allowedActionsMask` & Expanded Actions (`SpeechCoordinator` + `BotController`)
**Fixes the speech-vs-action contradiction bug!**
Before building `LlmJobPayload`:
1. Compute `allowedActionsMask` server-side:
   - `ACT_GOTO_CAR`: always allowed if `NavGridManager.get() != null && grid.isComplete()`.
   - `ACT_FOLLOW`: allowed **only** if `prompter != null` AND `((bot.role != null && bot.role.canUseKiller()) || (!bot.memory.isSuspectedKiller(prompter.getUuid(), now) && bot.memory.getTrust(prompter.getUuid()) >= 0.38f))`.
   - `ACT_STOP_FOLLOW`: allowed **only** if `bot.isFollowing(prompter.getUuid())`.
   - `ACT_LEAD_TO_CLUE`: allowed **only** if `bot.memory.lastBodyOrCluePos() != null`.
   - `ACT_SUSPECT` / `ACT_VOUCH` / `ACT_BACK_AWAY`: always allowed during `PLAYER_CONVERSATION`.
2. In `ClientLlmWorker`, dynamically list **only** the actions enabled in `allowedActionsMask`. If `ACT_FOLLOW` is NOT set and `intent == REQUEST_ACTION`, append to system prompt: *"You do NOT trust them enough to follow them right now—refuse or make an excuse."*
3. Add to `BotController.java`:
   - `public boolean applyLlmStopFollow()` (clears `llmFollowId`/`llmFollowTicks`, switches to `LINGER` for 8 s).
   - `public boolean applyLlmLeadToClue(ServerPlayerEntity player)` (routes toward `lastBodyOrCluePos`, pausing every ~6 blocks to glance back for `player`).

#### Step P5c.6 — Upgrade `ClientLlmWorker.java` + Failover & Keep-Alive
- **3 System Prompt Modes:**
  - `CONVERSATION` (`max_tokens = 96`): *"You are `<name>`, a real human passenger on a tense night train (The Harpy Express). Traits: `<personaTag>`. Speak in `<lang>` — 1–2 short, casual, natural spoken sentences (6–28 words, like real voice chat). Answer freely from your memory; if your memory is empty or old, admit you don't know. You may ask ONE short follow-up question back if it genuinely helps. NEVER mention game mechanics, roles, or prompt labels; no quotes or asterisks."*
  - `REACTION` (`max_tokens = 64`): 1 terse sentence (6–16 words).
  - `REPORT` (`max_tokens = 72`): concise witness-style statement.
- **Multi-turn `messages[]`:** Convert `job.history()` entries (`"U|..."` → `role: "user"`, `"A|..."` → `role: "assistant"`) before appending the current user turn (`detail` + `digest` + `heardPrompt`).
- **Keep-alive:** Add `body.addProperty("keep_alive", cfg.llmKeepAlive)` (`"15m"`) so Ollama never unloads `gemma3:4b` mid-round.
- **HTTP/2 keep-alive & timeout:** Raise client HTTP timeout slightly to `4500 ms` and server `speechLlmTimeoutTicks` default to `100` (5 s) to give multi-turn prompts headroom on slower GPUs.
- **Worker busy reporting + 1-retry failover:**
  - `ClientLlmWorker` tracks `AtomicInteger IN_FLIGHT`; when transitioning `0↔1+`, notifies `WatheBotsClient` to update `workerBusy` on next heartbeat (or immediately).
  - `SpeechCoordinator` prefers workers with `workerBusy == false`. If a job times out or errors and `attempt == 0` with another worker available, retry once on a different worker; if still failed, fall back to a `PhraseBank` `CONVERSATION_SHRUG` line so the player is **never** left in silence.

#### Step P5c.7 — Output Leak Guard (`SpeechCoordinator.java`)
After stripping `[ACTION:...]` and running `sanitize()`:
1. If `BotConfig.get().speechLeakGuard`:
   - Scan lowercase output against unbacked role-vocab pattern:
     `\b(i'?m the killer|my role|my job is|as a killer|my teammate|killer team|my task|poison vial|body bag|scorpion|crowbar|murderer|knife|gun|revolver)\b`.
   - For observational words (`knife`, `gun`, `revolver`, `crowbar`, `poison`, `body bag`, `scorpion`): **allow** if the job's `digest` actually contains that word (witnesses may speak freely about what they saw!).
   - For meta/self-outing phrases (`i'm the killer`, `my role`, `my job`, `killer team`, `my task`): **always block**.
   - On hit: increment `leakGuardHits`. If `rewriteAttempts == 0`, re-dispatch once with appended instruction `"Say it again naturally as an innocent passenger without mentioning roles or secret items."`; on second hit, drop to `CONVERSATION_SHRUG`.

#### Step P5c.8 — 15-Topic Talking-Point Catalog (`D.4`) & Commands (`BotsCommand.java`)
- Add a lightweight `TopicTrigger` evaluator called periodically from `BotController.tickAmbientLook()` (when not in active session, not fleeing, and near another player/bot) that proposes one of the 15 `D.4` topics (witness sweep after body, mutual alibi exchange, stick-together invite, rumor mill, mood check, train flavor, car tour, accusation exchange, food/drink invite, fresh air invite, endgame tension, name-check) as a `P3_TOPIC` job to `SpeechScheduler`.
- **Commands (`BotsCommand.java`):**
  - `/wathebots speech status` — print: `llmWorkers=<n>(idle=<m>) pending=<p> queue=<q> evicted=<e> laneS=<ls> laneC=<lc>/<comp>/<shrug> leakGuardHits=<lg> unresolvedNames=<un> sessions=<s> lastStt=[...]`.
  - `/wathebots speech transcript [botName]` — dump active `DialogueSession` turns + the exact `MemoryDigest.build(bot, ...)` string (primary redaction-audit tool!).
  - `/wathebots speech test <playerName> <text>` — inject synthetic transcript through the full `SpeechNlu` router from RCON.

#### P5c Acceptance Criteria & RCON Verification
1. Multi-turn test: run 3 sequential `/wathebots speech test` lines (`"Boris, did you see anything?"` → `"Who else was near the bar?"` → `"Wait here for a second"`): verify history in `/wathebots speech transcript Boris` and coherent follow-up + `STOP_FOLLOW`/`WAIT_HERE`.
2. Redaction audit: after a killer bot kills someone, run `/wathebots speech transcript <killerBot>` → **0 occurrences** of role/goal/task/inventory strings.
3. Leak guard test: verify forced `"I'm the killer"` string is rewritten/shrugged ≥4/5 and `leakGuardHits` increments.
4. Contradiction test: set low trust on a test player, say `"Follow me"` → bot refuses verbally AND does not follow (never says `"Sure!"` while running away).

---

### Phase P5d — Always-On VAD STT (Flagship), Capture Quality & Whisper Tuning

**Goal:** Hands-free always-listening mic with zero first-syllable clipping, zero speaker-bleed feedback loops, zero quiet-room hallucinations, plus PTT fallback and confidence-aware clarification.

#### Step P5d.1 — Rewrite `ClientSttCapture.java` for Always-On VAD + Pre-Roll
- **Audio thread lifecycle:** Start automatically on world join when `cfg.enableStt && "vad".equalsIgnoreCase(cfg.sttMode)` (and stop cleanly on disconnect).
- **Device selection & gain:**
  - If `cfg.sttMicDevice` is non-empty, iterate `AudioSystem.getMixerInfo()` for substring match (case-insensitive) that supports 16 kHz / 16-bit / mono `TargetDataLine`; fall back to default line.
  - Apply `cfg.sttMicGain` (`0.5..3.0`) per 16-bit sample with signed short clamping (`[-32768, 32767]`).
- **VAD state machine (20 ms frames = 320 samples = 640 bytes at 16 kHz):**
  - **Auto noise-floor calibration:** During the first `3 s` after opening the line (or when re-enabling mic), measure median background RMS; set effective threshold = `Math.max(cfg.sttVadThreshold, ambientRms * 2.4f)`.
  - **`IDLE`:** Write every 20 ms frame into a **circular pre-roll ring buffer** of `cfg.sttVadPreRollMs` (default 300 ms = 15 frames). When frame RMS exceeds threshold, count consecutive voiced frames.
  - **`VOICED_CONFIRM`:** Require `>= cfg.sttVadMinSpeechMs` (default 250 ms = 12 frames) of sustained energy before committing to `RECORDING` (filters out keyboard clacks, desk bumps, mouse clicks!). Once confirmed:
    1. Copy the 300 ms pre-roll buffer + confirm frames into segment `ByteArrayOutputStream`.
    2. Trigger **one-directional barge-in ducking**: notify `SpatialAudioEngine.onPlayerStartedSpeaking()` to fade out nearby (<6 blk) bot voices over 300 ms.
  - **`RECORDING`:** Append frames until either:
    - `cfg.sttVadTrailingSilenceMs` (800 ms) of consecutive below-threshold frames elapse, OR
    - total bytes hit `SAMPLE_RATE * 2 * clamp(cfg.sttMaxSeconds, 4, 20)` (default 12 s).
  - **Soft mute toggle:** Register keybind `key.wathebots.stt_mute` (default `M` or unbound/configurable) + expose `ClientSttCapture.state()` (`MUTED | LISTENING | HEARING | TRANSCRIBING`) for a subtle corner HUD badge in `WatheBotsClient`.
- **PTT (`V`) & Toggle modes:** Retain full support when `sttMode` is `"ptt"` or `"toggle"`, sharing the exact same mic selection, gain, `sttMaxSeconds` (12 s / 20 s max), and Whisper sender.

#### Step P5d.2 — Bot-TTS Echo-Bleed Filter (Critical for Always-On VAD)
- Maintain a client-side `Deque<PlayedLine>` (`text`, `timestampMs`, `distanceSq`) of the last 6 `BotUtterancePayload` lines played within 14 blocks in the last 4.5 seconds.
- When Whisper returns a transcript in `VAD` mode, compute normalized word Jaccard overlap against each recent `PlayedLine`. If overlap `>= 0.72` (or exact substring match of ≥4 words), discard as speaker echo and log at debug (`[wathebots-stt] dropped TTS echo`).

#### Step P5d.3 — Whisper `/inference` Parameters & Confidence Extraction (`F.3`–`F.5`)
- Update multipart form POST to `cfg.sttEndpoint`:
  - `file`: WAV bytes (`speech.wav`)
  - `response_format`: `"verbose_json"` (falls back gracefully to plain `json` `text` field if another server ignores it)
  - `prompt`: cached roster + WATHE vocabulary string from `SpeechRosterPayload`
  - `language`: cached server `speechLanguage` (default `"en"`)
  - `temperature`: `"0.0"`
  - `temperature_inc`: `"0.2"`
  - `no_speech_thold`: `"0.6"`
  - `entropy_thold`: `"2.4"`
  - `logprob_thold`: `"-1.0"`
  - `condition_on_previous_text`: `"false"` (kills cross-clip hallucination loops!)
- **Client-side cleanup:** Strip leading/trailing bracketed/parenthesized hallucinations (`[BLANK_AUDIO]`, `(music)`, `(sighing)`, `♪...♪`) and drop if empty after stripping.
- **Confidence calculation:** From `verbose_json` `segments[]`, average `avg_logprob` (typically `0.0` best to `-1.5` worst) and map to `[0, 1]` via `clamp((float) Math.exp(meanAvgLogprob), 0.0f, 1.0f)` (default `0.85f` if absent).
- **Pre-warm connection:** Send a tiny lightweight HTTP HEAD/GET probe on world join to establish keep-alive.
- **Server-side mumble handling (`SpeechNlu.java`):** If `confidence < 0.35f` (or `transcript.length() <= 3` and not a known greeting/name), still attempt `NameResolver`, but send `intent = "MUMBLED_CLARIFY"` to Lane C so the responder naturally says *"Wait, what was that?"* instead of hallucinating a confident answer.

#### P5d Acceptance Criteria
1. Join with default config (`sttMode="vad"`): speak `"Boris, where were you?"` without pressing any key → first syllable `"Boris"` preserved (thanks to 300 ms pre-roll) → Boris answers within ≤4 s p50.
2. Stay silent for 2 minutes (including light keyboard typing): **0** transcripts sent in `/wathebots speech status`.
3. Play bot TTS over speakers/open headphones: echo filter prevents bot-replies-to-self loop.
4. Switch to `ptt` and speak a 14 s question (`sttMaxSeconds=16`): full transcript arrives unclipped.
5. Inject synthetic `confidence=0.20` transcript via test command → bot asks for clarification.

---

### Phase P5e — Voice Identity, Prosody, Upgraded Subtitles, One-Directional Ducking & Dead-Code Cleanup

**Goal:** Bots keep consistent gender-appropriate voices across rounds, speak with emotional pacing, display clean HUD subtitles even with TTS off, respect one-directional barge-in ducking, and remove dead P4b code.

#### Step P5e.1 — Persistent Name → Voice Registry (`config/wathebots-voices.json`)
- Server-side `speech/VoiceRegistry.java`:
  - Loads/saves `config/wathebots-voices.json` (`Map<String, String>` mapping lowercase passenger name → Kokoro voice ID).
  - Pre-seed gender-appropriate defaults for all 48 vintage `BotConfig.botNames` using the 16 Kokoro voices:
    - Female voices: `af_heart, af_bella, af_nicole, af_sarah, af_sky, bf_emma, bf_isabella, bf_alice`
    - Male voices: `am_adam, am_fenrir, am_michael, am_puck, am_eric, bm_george, bm_fable, bm_lewis`
  - For unknown names (`fillreal` Mojang usernames), deterministically assign a voice by `name.toLowerCase().hashCode()` and persist it so re-spawns keep the same voice.
  - Populate `BotUtterancePayload.voiceId` from `VoiceRegistry.voiceFor(speakerName)`.

#### Step P5e.2 — `ClientTtsPlayer.java` Concurrency & Prosody
- Change `Executors.newSingleThreadExecutor` → `Executors.newFixedThreadPool(2, ...)` so 2 nearby voices synthesize concurrently instead of queueing behind each other.
- Pass `"speed"` in the Kokoro `/v1/audio/speech` JSON body based on `utterance.tone()` and `utterance.prosodyFlags()`:
  - `"scream"` → `cfg.ttsSpeedScream` (`1.25f`)
  - `"alert"` → `cfg.ttsSpeedAlert` (`1.15f`)
  - `"gaslight"` → `1.10f`
  - `"whisper"` → `cfg.ttsSpeedWhisper` (`0.80f`) + volume `*= 0.5f`
  - `"casual"` / default → `1.0f`
  - If `(prosodyFlags & PROSODY_LOW_MOOD) != 0` → subtract `0.05f`.

#### Step P5e.3 — Dedicated Subtitle Overlay (`WatheBotsClient.java`)
- Upgrade `showSubtitles` from raw chat-HUD spam (`getChatHud().addMessage`) to a clean bottom-center **HUD subtitle overlay** (`HudRenderCallback.EVENT`) that works **even when `enableTts = false`**:
  - Render up to **3 stacked lines**, 6 s lifetime, smooth fade-out in last 1 s, dimmed slightly by distance.
  - Color speaker name by tone: `scream` RED, `accusation/gaslight` GOLD, `alert` YELLOW, `curious` AQUA, `whisper` DARK_GRAY/ITALIC, `casual` WHITE.
  - Briefly echo the player's own sent STT transcript (`You: "..."`, dimmed if `confidence < 0.35`) for 3.5 s so the player sees exactly what bots heard.

#### Step P5e.4 — One-Directional Barge-In Ducking (`SpatialAudioEngine.java`)
- Add `SpatialAudioEngine.onPlayerStartedSpeaking()`:
  - For every active bot OpenAL source within `6.0` blocks of `client.player`, mark `fadingOut = true` and ramp `AL_GAIN` linearly to `0.0` over `300 ms` (6 client ticks), then stop/delete.
- **Verify one-directional invariant:** `SpatialAudioEngine` playing a `P0` scream ducks *other bot OpenAL sources* by 40%, and **never** calls any method on `ClientSttCapture`.

#### Step P5e.5 — Delete Dead Code
- Confirm `SpeechIntentPayload` is 100% deleted from `SpeechPayloads.java` and zero references remain anywhere in `src/`.

#### P5e Acceptance Criteria
1. Despawn & respawn `Boris` across two rounds → identical Kokoro `voiceId` in logs/audio.
2. Disable TTS (`enableTts=false`) → clean HUD subtitles appear (≤3 stacked, tone-colored, auto-fade).
3. Start speaking while a bot talks 3 blk away → bot voice smoothly fades out in ~300 ms; trigger a bot scream while speaking → player transcript still completes cleanly.

---

### Phase P5f — Game-Theory & Social-Deduction Reasoning (`Feature I`, Post-Playtest Tuning)

**Goal:** Turn bot speech from reactive Q&A into genuine social deduction (disclosure choices, teammate protection, corroboration/contradiction belief updates, deception risk). Implement after P5a–P5e playtesting feels natural.

#### Step P5f.1 — Server-Side Disclosure Decision (`speech/DisclosurePolicy.java`)
Before emitting any *informational* utterance (sighting, body, A.8 testimony, accusation, vouch), compute:
- `enum DisclosureMode { PUBLIC, CONFIDE, VAGUE, SILENCE }`
- Inputs (all server-side):
  - `strength` (`0..1`: fresh knife/body = `0.95`, hearsay = `0.45`)
  - `exposureCost` (`0..1`: high if naming the location reveals the bot was alone near a fresh body or is a killer near its own kill site)
  - `bestListenerTrust` (`max(trust * credibility)` among non-suspect listeners in earshot)
  - `moodFear` (`1.0 - mood`, higher when stressed)
  - `personality` (`NOSY` biases `PUBLIC`, `PARANOID` biases `CONFIDE`, `CALM` biases `SILENCE`/`VAGUE`)
- Effects:
  - `PUBLIC`: full `maxRange`, normal tone.
  - `CONFIDE`: pick highest-trust non-suspect listener within 8 blk, set `tone = "whisper"`, `maxRange = 9.0f`, `prosodyFlags |= PROSODY_WHISPER`.
  - `VAGUE`: pass `detail = "Answer vaguely without pinning down your exact car/time"` into `LlmJobPayload`.
  - `SILENCE`: keep clue in `BotMemory` only (may surface later if directly asked).

#### Step P5f.2 — Teammate-Knowledge Investigation (`I.3`)
- Verify `GameWorldComponent.KEY.get(world).getAllKillerTeamPlayers()` in `BotController` (already used in `KillerBehavior`!).
- In team modes (not `secret_murder` / `loose_ends`), store private `Set<UUID> privateTeammates` on `BotController` (never exposed to `MemoryDigest`!).
- **No-rat-out rule:** If a killer bot observes or is asked about someone in `privateTeammates`, `DisclosurePolicy` forces `SILENCE` or `VAGUE` / subtle deflection instead of accusing them.
- **Inference fallback (FFA / non-team modes):** If a bot sees another bot holding a knife/contraband twice on-screen without being attacked, set private `probablyOneOfUs` for similar cautious behavior.

#### Step P5f.3 — Listener Belief Updates (`I.4`) & Deception Budget (`I.5`)
Extend `BotMemory` + `SpeechNlu` / `BotReportBus`:
- **Corroboration:** Two independent witnesses report/testify the same suspect or sighting location within 45 s → boost suspicion confidence `+0.25` (capped `0.95`) and bump both tellers' `credibility` `+0.10`.
- **Contradiction:** Teller claims *"I was in the bar"* (or *"X was in the bar"*), while listener has a fresh sighting (<40 s) placing that person in a different car (`|dx| > 22`) → drop teller's `credibility` `-0.35`, add suspicion `"contradicted_alibi"` (`0.55f`), and record clue `"CAUGHT_LYING"`.
- **Unbacked over-eager accuser:** Multiple accusations from the same player with zero corroboration → decay `credibility` `-0.15` per extra accusation.
- **Stance hints (`I.6`):** Map server-side state to role-neutral `LlmJobPayload.stance`:
  - `WITNESS` (has firsthand sighting/body clue to share)
  - `ACCUSER` (high-confidence suspicion + `PUBLIC`/`CONFIDE` chosen)
  - `DEFENDER` (currently accused or questioned on alibi)
  - `VOUCHER` (high clean-sighting count on mentioned player)
  - `NEUTRAL` (default)
  Keep `stance` + `DisclosureMode` logged at `debugClues` (`[speech] VIVIAN lane=C stance=WITNESS disc=CONFIDE ...`) so game-theory tuning is fully auditable.

---

## 5. Build, Deploy & Verification Workflow

For **every** phase (P5a → P5f), follow this exact loop before advancing:

1. **Compile:**
   ```bash
   ./gradlew build
   ```
   Confirm `build/libs/wathebots-0.1.0.jar` compiles cleanly with zero warnings on modified files.
2. **Deploy to test server & profile:**
   Copy `build/libs/wathebots-0.1.0.jar` to `run-server/mods/` (and the client/autoshot mods folder when testing client-side changes in P5a/P5c/P5d/P5e). Restart `run-server`.
3. **RCON Smoke & Phase Acceptance Tests:**
   - `/wathebots debugclues on`
   - `/wathebots fill 8` → `/wathe:start wathe:murder wathe:harpy_express_night`
   - Exercise phase-specific `/wathebots speech status`, `/wathebots speech test <player> "<utterance>"`, `/wathebots speech transcript <bot>`, and `/wathebots memory <bot>`.
4. **Update Docs:**
   - Check off completed phase items in `ROADMAP.md` and `P5-SPEECH-SPEC.md` §8 acceptance criteria.
   - Only move to the next sub-phase once all acceptance checkboxes for the current sub-phase pass cleanly.
