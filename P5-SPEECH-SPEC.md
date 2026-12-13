# P5 — Speech & Conversation Spec

> **Status:** DRAFT v2 — all §9 questions answered by Redero & folded in; **nothing built yet**, plan-tuning only until he says go · **Date:** 2026-12-13
> **Trigger:** Redero's brief after the P4b night batch — *"for STT it really is unfinished and I would like many more options."*
> **Scope:** Everything between *"a human opens their mouth (or types)"* and *"a bot hears it, understands it, decides whether to answer, remembers the exchange, and answers like a person"* — plus the bot-side chatter that makes the train feel alive when nobody is talking.
> **Companion docs:** `ROADMAP.md` (P0–P4b history), `DESIGN.md` §Distributed Client-Side Speech Architecture, `SCENARIOS-AND-REASONING.md`, `SERVER-GUIDE.md`, `CLIENT-GUIDE.md`.

---

## 0. Redero's brief (verbatim, the five pillars)

1. **They can hear their name and respond to it** — "because I just can't talk with them."
2. **Separate the LLM from actual smalltalk** — smalltalk is what bots do to *simulate* it; when the **player** talks with them they should be able to **answer freely**.
3. **More talking points in general** — e.g. asking if they saw something; the LLM can access their **memories**, but **not their goal or role** (otherwise players find out who the killer is very fast).
4. **Don't have them all talk at the same time when the round starts.**
5. Document it, expand on it, make it a very long list in detail. ← *this file*

Pillars 1–4 became Features **A–D** below. Pillar 5 is honored by the audit (§0.1), the self-driven expansions (Features **E–H**), the cross-cutting tables (§7), and the phasing (§8).

> **Review round (2026-12-13, Redero):** all seven open questions (§9) answered and folded in. The review added two things of its own: **A.8 mention-triggered testimony** (his always-listening vision — any spoken name summons witness memory) and **Feature I — game theory & social-deduction reasoning** ("this is the part that makes the game actually intriguing"). **Nothing is built yet** — plan-tuning only until he says go.

---

## 0.1 Current-state audit (ground truth, read from code on 2026-12-13)

The pipeline today, end to end:

```
[client] V (PTT) → ClientSttCapture (16 kHz PCM, ≤8 s) → whisper-server :8178 /inference
        → PlayerSpeechPayload{transcript, isWhisper} ──────────────► [server]
[server] SpeechNlu.onPlayerSpeech: earshot filter (22 blk / 8 blk) → clue PLAYER_SAID
         → accusation/greeting keyword check → sort listeners (named bot −1000 priority)
         → SpeechCoordinator.requestSpeech(responder, tone, "PLAYER_CONVERSATION", …, urgent)
         → LlmJobPayload round-robin to ONE opted-in client
[client] ClientLlmWorker: system+user prompt (stateless, max_tokens=64, 3.8 s timeout)
         → SpeechResultPayload{requestId, text} ────────────────────► [server]
[server] SpeechCoordinator.onLlmResult: strip [ACTION:…] → sanitize → broadcast
         BotUtterancePayload to clients within maxRange
[client] SpatialAudioEngine → Kokoro TTS (voiceSeed = speakerUuid.hashCode()) → OpenAL 3D
```

**Confirmed gaps (each one is a spec item below):**

| # | Finding | Evidence | Spec item |
|---|---------|----------|-----------|
| G1 | **No real name targeting.** `SpeechNlu` sorts listeners with `lower.contains(b.name)` — substring only, no fuzzy/phonetic matching, no aliases, no "who said my name?" reaction, no group address. A name that Whisper mishears ("Nelly" → "Nellie" is fine, but "Ottoline" → "Otto line" is not) is silently lost. | `SpeechNlu.java:116-119` | A |
| G2 | **One lane for everything.** Smalltalk, sounds, door curiosity, hallway excuses, reports, screams AND player replies all go through the same `requestSpeech` → LLM dispatch. With zero LLM clients online: `droppedNoLlm++` and **silence** (the template renderer was removed in `4ba0fb3`). Live status showed `droppedNoLlm=63`. | `SpeechCoordinator.java:113-117`, live RCON | B |
| G3 | **Stateless one-shot prompts.** `ClientLlmWorker` builds a single system+user message per job; no dialogue history, no follow-ups, no memory of the conversation itself. "Answer freely" is impossible when every sentence is generated from scratch. | `ClientLlmWorker.java:69-98` | C |
| G4 | **Memory access is a raw dump.** `summarizeClues()` sends the last 4 clues as `TYPE:subject(detail)` (≤256 chars) — internal enum names, no natural language, no redaction policy, no age weighting. Role/goal leakage is only prevented by luck (clue types happen not to carry roles) — there is no *rule*. | `SpeechCoordinator.java:330-341` | D |
| G5 | **No scheduling.** Rate limiting = one 7 s per-bot cooldown (`BOT_SPEECH_COOLDOWN_TICKS`) + a concurrent-job cap that **silently drops** (no queue). Urgent jobs bypass cooldown entirely. `tickAmbientLook()` gives every bot a social timer that starts ticking at round start → timers align → **round-start flood**. | `SpeechCoordinator.java:33,104-111`, `BotController.tickAmbientLook` | E |
| G6 | **`isWhisper` is never true.** `ClientSttCapture` always sends `new PlayerSpeechPayload(text, false)` → the 8-block whisper earshot range is dead code. | `ClientSttCapture.java` (send site) | F |
| G7 | **STT is bare-bones.** PTT-only, hardcoded default mic, 8 s hard cap, no VAD, no wake word, no language param, no confidence, no biasing prompt (Whisper doesn't know bot names or WATHE vocabulary), `sttUseVoiceChat` config flag exists but capture always uses the default `TargetDataLine`. | `ClientSttCapture.java`, `ClientVoiceConfig.java:43-47` | F |
| G8 | **Typed chat doesn't feed the system.** Only STT transcripts reach `SpeechNlu`; a player typing in chat (or a keyboard-only tester) gets nothing. | no chat receiver | G |
| G9 | **`SpeechIntentPayload` is dead code.** Registered S2C, zero senders, zero receivers after the template-renderer removal. | grep: no refs outside `SpeechPayloads.java` | H / §7.2 |
| G10 | **No question understanding.** Intent classification = `isAccusation` (keyword list) + `isGreeting` (prefix list); everything else is tone `"curious"`. "Did you see anything?" gets the same treatment as "cool train". | `SpeechNlu.java:72-76` | D |
| G11 | **Voice overlap uncontrolled.** No cap on simultaneous bot voices near the listener; every utterance broadcasts and plays immediately. Contributes to the round-start wall of noise. | `SpatialAudioEngine`, `broadcastUtterance` | H |
| G12 | **No server-side LLM option.** LLM lives only on opted-in clients; a solo server player without Ollama gets `droppedNoLlm` forever. | `SpeechCoordinator.java:113` | §7.5 |

---

## Feature A — Hearing their name & responding to it *(brief point 1)*

**Goal:** Redero can walk up to Boris and say *"Boris, where were you?"* — and **Boris** turns around and answers, while Nellie nearby glances over but stays quiet (or mutters about it later).

### A.1 `NameResolver` (server-side, new class `speech/NameResolver.java`)

Built fresh per round (or lazily per transcript), covering **all living, non-spectating `ServerPlayerEntity`s** — bots *and* real players, since bots talk to players by name and vice versa.

Matching pipeline, in order, first hit wins:

1. **Normalize:** lowercase, strip punctuation/diacritics, collapse whitespace. Also normalize the transcript's common Whisper artifacts (trailing periods, `"oh"` → `"o"` false starts are *kept* — see A.4).
2. **Exact token match** against full names.
3. **Short-form / prefix match:** first syllable or ≥3-char prefix ("Viv" → Vivian, "Nat" → Nathaniel) — only if unambiguous among the roster (no two names share the prefix).
4. **Alias table:** per-name aliases generated once at spawn and stored on `BotPersonality`/registry:
   - hand-curated for the 48 configured `botNames` (e.g. Ottoline → otto, ottie, ottilia; Georgie → george, georg; Nellie → nell, nelly);
   - **phonetic variants** for typical Whisper mishearings (Boris → morris, boris'; Ursula → ursula, erula; Xiomara → simona, ziomara; Otis → odis, otter);
   - optional player-supplied overrides in `config/wathebots.json` (`"nameAliases": { "Vivian": ["viv","vivi"] }`).
5. **Fuzzy fallback:** Levenshtein distance ≤ `max(1, len/4)` against every roster name, accepted only if the second-best candidate is ≥2 edits away (margin rule prevents "Boris"/"Morris"-style coin flips).
6. **Contextual boost:** if exactly one listener is within 4 blocks **and facing the speaker**, an ambiguous/weak match resolves to them (people get addressed by whoever is standing in front of them).

### A.2 Addressing modes (result of resolution, drives routing in Feature B)

| Mode | Detection | Behavior |
|------|-----------|----------|
| `DIRECT` | one bot/player name resolved | That bot is the **primary responder** regardless of distance-sort; must still be within earshot (A.3). Faces speaker, steps toward if far. |
| `DIRECT+BYSTANDERS` | `DIRECT` + other listeners in earshot | Primary answers; bystanders get *reaction rolls* (A.5). |
| `GROUP` | "hey everyone", "hey guys", " everybody", "listen up", "yo all" (keyword set) | All listeners in earshot hear it; **one speaker elected** (closest + highest socialness + not the most recent speaker); others react/listen. |
| `AMBIENT` | no name, no group keyword | Treated as overheard speech: memory clue for everyone in earshot, low-probability Lane-S reaction (B.4), gossip material (A.6). |

### A.3 Earshot rules for names

- A named bot only *answers* if within `speechHearRange` (default 22 blk, config) — you can't answer from the next car over.
- **But** hearing your name is special: a named bot **outside** earshot range (up to 2× range) still gets the *reaction*: turn head toward the speaker, and if `debugClues`/close enough, a Lane-S line — *"Did someone say my name?"* / *"Who's talking about me?"*
- Whispered speech (`isWhisper=true`, see F.2): 8 blk earshot, and a **named whisper** is the stealth channel — the responder answers in whisper tone (quiet TTS volume, leans in, `[ACTION:FOLLOW]` becomes likely).

### A.4 Whisper-mishearing tolerance

- The alias table (A.1.4) is the first line of defense.
- Additionally: **F.4's `initial_prompt` biasing** on the Whisper side (feed roster names + WATHE vocabulary as the prompt hint) should cut mishearings at the source.
- Last resort: if resolution fails but the transcript contains a token within fuzzy distance 2 of a name, log it (`/wathebots speech status` gets a `unresolvedNames` counter) so we can extend alias tables from real data.

### A.5 Bystander reactions (the "why did everyone look at me" layer)

When `DIRECT+BYSTANDERS` or `GROUP`, each non-responding listener rolls once:

- **Turn & watch:** face the speaker (free, always).
- **Murmur:** Lane-S line from a small bank — *"What did he say?"*, *"Someone called out…"*, *"Yeah, what?"* — probability scaled by `curiosity + NOSY quirk`.
- **Repeat/gossip:** if the bystander didn't fully hear it (out of *their* earshot but saw the speaker talking), they may relay to someone else later: *"I think the player was asking something… about Boris?"* → `HEARSAY` clue (A.6).
- **Swayed attention:** a bystander within 6 blk of the *primary responder* may interject with a one-liner if the conversation runs >8 s without them (conversation-focus release, C.4).

### A.6 Gossip chains

New clue type `HEARSAY{subject=origin speaker, detail=what was relayed, confidence=decay}`:

- Speech overheard by bot X (AMBIENT mode) becomes X's clue; if X later talks to Y (Lane S or C), the prompt digest may include *"you heard X say something about Z earlier"* → the LLM can relay it, with confidence decayed per hop (0.75 → 0.5 → …).
- Bots weight hearsay by the *teller's* credibility in their own `BotMemory` (already modeled — just wire it in).
- This makes "asking if they saw something" (brief point 3) socially contagious: one honest answer propagates.

### A.7 Bots using names too

- The LLM prompt (Feature D digest) includes the **roster snippet** (already exists: `Players=…`) plus *who is near whom* — so bots can address each other: *"Nellie, weren't you two in the dining car?"*
- `SpeechNlu` runs the **same NameResolver on bot utterances** flowing through `BotReportBus`/Lane S, so a bot naming another bot updates the *listener's* memory (`MENTIONED` clue) — accusations spoken aloud actually land.

### A.8 Mention-triggered testimony *(Redero review)*

Any spoken name is a **witness summons**, not just an address. When a transcript contains a resolved name — bot *or* player — even in AMBIENT mode ("where's Boris?" said to nobody in particular), every listener with sighting memory of that person gets a testimony roll:

- **Respond:** the listener with the freshest relevant sighting may answer unprompted: *"Last I saw him he was heading toward the dining car."* / *"Him? He was in the bar with me the whole time."*
- **Exposure cost (game theory — Feature I):** saying *where* you last saw X also reveals where **you** were. The bot weighs this: trusted listener or safe alibi → specific answer; exposed location (e.g. you were near the body) → vague (*"around somewhere near the back…"*) or silence.
- **Mentioned but unknown:** no listener remembers the named person → nobody answers (optionally one NOSY murmur: *"Who's that?"*).
- **Self-mention:** the named bot answering about *itself* stays the Lane-C alibi path (D.3 `QUESTION_ALibi`).
- Scheduler class P2 (reactive); **one testimony per name per 30 s window** so two witnesses don't pile on simultaneously — the second becomes a corroboration event (I.4).

---

## Feature B — Two lanes: simulated smalltalk vs. real conversation *(brief point 2)*

**Goal:** Ambient bot chatter is *simulation* — cheap, personality-flavored, always available, never blocks on an LLM. Player-directed speech is *conversation* — the LLM lane, with history, memory, and free answers. The two never steal each other's budget.

### B.1 Lane definitions

| | **Lane S — Simulated** | **Lane C — Conversational** |
|---|---|---|
| Source | Bot-initiated: ambient look, sounds, doors, reports, screams, topic prompts (E) | Player-initiated: DIRECT/GROUP address, question, typed chat (G) |
| Generator | **Procedural phrase bank** (server-side, no LLM required) | **Distributed client LLM** (existing worker, upgraded) |
| Context | event + personality + area + mood (tiny) | full memory digest + dialogue history + roster + landmarks |
| Latency budget | instant (0 ms) | ≤ 2.5 s target, 4 s hard |
| `[ACTION:]` | rare scripted actions (head nod, step closer) | full action vocabulary (GOTO_CAR, FOLLOW, SUSPECT, VOUCH, BACK_AWAY) |
| Fallback | none needed — *is* the fallback | LLM timeout/offline → Lane-S "conversational shrug" (*"Hm? Yeah… maybe."*) so the player is never ignored |
| Rate class | P3/P4 in the scheduler (E) | P1 (only interrupts/screams outrank) |

### B.2 The phrase bank (server-side, new `speech/PhraseBank.java`)

- Keyed by `(event, tone, area?, mood?, personality archetype?)` → weighted lists of 5–15 natural lines each.
- Selection: weighted random with **anti-repeat memory** (last N lines per bot/per event stored, excluded while alternatives exist) and personality flavoring (PARANOID says *"…was that a door?"*, CALM says *"Probably nothing."*).
- Coverage targets (initial inventory, ~250–350 lines total):
  - `SMALL_TALK` (seated/idle, per counterpart relationship: vouched / suspect / stranger)
  - `HEARD_SOUND` (crowbar, footstep, door, firecracker, scream — loud vs. subtle)
  - `BODY_FOUND`, `REPORT`, `SCREAM` (already partly templated in `BotReportBus`)
  - `DOOR_JAMMED_OPEN`, `HALLWAY_EXCUSE`, `SIT_TOGETHER`, `FRESH_AIR`, `EAT/DRINK/SLEEP` mutterings
  - `GREETING` (responding to a player greeting without burning an LLM call)
  - `CONVERSATION_SHRUG` (Lane-C fallback lines)
  - `ROUND_START` opening lines (staggered, see E.4)
  - `ENDGAME` tension lines (few bodies left, late round)
- German variants where `speechLanguage=de` (bank is per-language; the LLM lane already takes `language`) — **deferred post-playtest per review Q2**; the structure is per-language from day one, so German slots in later without rework.
- **This restores offline dignity:** `droppedNoLlm=63` becomes `laneS=63` — the train always talks.

### B.3 Routing rules (`SpeechNlu` becomes a real router)

```
transcript arrives
 ├─ NameResolver → DIRECT / GROUP / AMBIENT           (Feature A)
 ├─ intent classify → QUESTION / ACCUSATION / GREETING / REQUEST / STATEMENT / OTHER   (D.3)
 ├─ is chat? (source=CHAT → always conversational-eligible)
 └─ route:
     DIRECT|GROUP|CHAT|QUESTION  → Lane C (primary responder; GROUP → elected speaker)
     AMBIENT + question-mark     → Lane C for nearest bot *only if* within 8 blk AND facing speaker
     AMBIENT otherwise           → memory clue for all + Lane-S reaction roll (A.5) + gossip seed (A.6)
     ACCUSATION (any mode)       → Lane C for the accused (defense/gaslight) AND responder lane for the accuser's listener
```

- `maxResponders` stays 1–2 for Lane C, but **only one per Lane-C job burst** unless the player is within 10 blk (existing rule) — the rest go A.5.

### B.4 What makes Lane S feel *simulated on purpose* (and that's fine)

- Lane S lines are short, reactive, and never answer questions — they're texture.
- They still write clues (`SMALL_TALK`, `HEARSAY`) so the deduction layer benefits identically to LLM lines.
- Optional config `speechLlmForAmbient` (default **false**): when an LLM client *is* online, a fraction (default 25%) of Lane-S events may be "promoted" to LLM phrasing for richness — promotion goes through the scheduler (E) so it can't flood.

### B.5 Dialogue sessions (the backbone of "answer freely")

New server-side `speech/DialogueSession.java`, keyed by `(botUuid, playerUuid)`:

- **Open:** first Lane-C reply to that player.
- **Turns:** every subsequent exchange appends `{speaker, text, tick}` to the session (canonical history lives **server-side**, because LLM jobs round-robin across *different* client workers — worker-local history would be useless; the history rides in the job payload, §7.2).
- **Focus lock:** while a session is active and < 45 s idle, the bot: faces the player, ignores Lane-S promotions, suppresses its own ambient chatter, and other bots avoid Lane-C interrupts (only P0 screams/reports barge in).
- **Close:** 45–90 s idle, player leaves earshot, bot's task urgency fires (killer needs to move!), or a natural closer fires (*"Well. See you around."* — Lane S closer line, chosen by the LLM as the final conversational turn).
- **Re-engage:** a closed session keeps a 60 s "warm" tail — returning to the topic within the tail gets *"Back to what you were saying…"* context instead of a cold start.
- **Max length:** 8 turns → bot wraps up naturally (prevents infinite loop with a chatty player).
- Session state feeds the digest (D.2: *"you and Nellie were just discussing where Lionel was"*).

---

## Feature C — *(merged into B.5 as sessions; this section keeps the letter C for the LLM-side upgrades)*

### C.1 `ClientLlmWorker` upgrades

- **History-aware prompt:** job payload carries `history[]` (last ≤6 turns, §7.2); worker renders it as real `role: user/assistant` messages (player turns = user, bot turns = assistant) instead of one flat user blob. Ollama/gemma3 handles this natively.
- **Per-mode system prompts:** three variants — `CONVERSATION` (answer freely, may ask back, 1–2 sentences), `REACTION` (short reactive line), `REPORT` (witness statement style). Selected by `tone`/lane in the payload.
- **Length by mode:** conversation replies may run 6–28 words (today's hard 6–18 + 64-token cap clips follow-up questions); `max_tokens` 96 for conversation, 64 for reactions.
- **Ask-back permission:** explicit prompt rule — *"You may ask the player ONE short question back if it genuinely helps (e.g. 'where?' or 'who?'). Never more."* This is what makes conversations feel two-way instead of Q&A vending machine.
- **Keep-alive:** `HttpClient` with HTTP/2 keep-alive + pre-warmed connection on capability advertisement (first job today pays TCP+TLS setup); target p50 < 1.2 s on the RX 9070 XT (gemma3:4b warm = 215 ms per the P4b notes).
- **Queue visibility:** worker reports `busy/idle` back in the capability heartbeat so the server can prefer idle workers (today: blind round-robin).

### C.2 Multi-answer etiquette

- If two bots are both valid Lane-C responders (player within 10 blk), they answer **sequentially, not simultaneously**: second responder waits for the first's utterance + 1.5–3 s, and its prompt includes *"Nellie just answered you: '…'"* so it can build on it instead of repeating.

---

## Feature D — Talking points, memory access & role redaction *(brief point 3)*

**Goal:** The LLM knows what the bot *experienced* — sightings, sounds, bodies, conversations, moods — and can answer *"Did you see anything?"*, *"Where have you been?"*, *"What do you think happened?"* from real memory. It never learns the **role, goal, or task system**, so a slipped word can't out the killer.

### D.1 `MemoryDigest` builder (new `speech/MemoryDigest.java`, replaces `summarizeClues`)

Converts `BotMemory` into ≤8 natural-language lines (≤600 chars), age-ordered, e.g.:

```
You remember:
- ~2 min ago: you saw Nellie walking toward the dining car, empty-handed.
- ~4 min ago: you heard a door jam open near the back gangway (x=-880).
- Earlier: a body — Lionel — lay in cabin 5; you checked it, no clue noted.
- You've been through: bar, dining. Not yet: cabins, front car.
- You feel: a bit hungry, sleepy.
- Boris told you he was in the bar car the whole time (you half believe him).
```

Sources mapped (all from existing `BotMemory` fields — no new perception needed):

| Memory | Digest line | Age weight |
|--------|-------------|-----------|
| `sightings` (name, pos, holdingKnife/Gun, tick) | "you saw X …" (+ *empty-handed* only when the sighting was clean **and** the item scan was actually performed) | strong < 3 min, fading to 10 min |
| `pairs` | "you saw X and Y together near …" | same |
| `HEARD_SOUND` clues | "you heard …" | strong < 2 min |
| `investigatedBodies` / body clues | "you checked the body …" | medium |
| `visitedSegments` | cars-visited list | whole round |
| `SMALL_TALK` / `HEARSAY` / `PLAYER_SAID` clues | "X told you …" (+ trust flavor: *half believe / barely*) | medium |
| mood component (eat/drink/sleep/fresh-air need) | "you feel …" | live |
| current area (`currentAreaName`) | implied by header line | live |

### D.2 **Redaction policy — the anti-killer-leak rulebook**

**Principle:** the digest is built from *observations*, never from *state*. One uniform pipeline for every role; the role enum, goal, task priority, and killer-item inventory **never enter the prompt at all**.

Per-source rules:

| Source | Exposed? | Rule |
|--------|----------|------|
| `sightings` | ✅ | Observable by definition. **Knife/gun flag:** expose `holdingKnife=true` only if the sighting passed the on-screen LOS check (it does — `isInFieldOfView` + `canSee`); otherwise phrase as "you didn't get a good look at their hands". |
| `seenKillers` (suspicion map) | ⚠️ PARTIAL | Never *"you suspect Boris"*. Only if backed by an exposed observation: *"something felt off about Boris"* / *"you keep thinking about Boris"*. Pure internal suspicion (e.g. from `reportSuspicion` bookkeeping) stays hidden. |
| `trust` / `credibility` floats | ❌ hidden as numbers | Converted to **adjectives** in clue lines only (*half believe him*). |
| `cleanSightings`, vouch bookkeeping | ❌ | Surfaces only as behavior ("you trust her"), not data. |
| `knownVigilante*` | ⚠️ PARTIAL | Only if the gun was actually *seen* on-screen (it always is — vigilante ID comes from visible gun) → expose as observation: *"you saw Grace holding a gun at some point"*. |
| **Own actions as killer** (crowbar jam, poison, scorpion, body bag, firecracker) | ⚠️ FIRST-PERSON EVENTS ONLY | The killer bot's own item usage writes clues like any other event: *"you went back to your cabin"*, *"you were near Lionel's bed for a while"*. Phrased as **what you did**, never **why**. No "you have the crowbar" line — the crowbar is in the inventory, and inventories aren't digested. (A killer *can* still slip — that's the fallibility we want; the leak guard below catches the worst.) |
| Role/goal/task enums, `BotPhase` internals, task priorities | ❌ NEVER | Structural: `MemoryDigest` simply has no accessor for them. |
| `visitedSegments` | ✅ | "You've been through bar, dining" — symmetric for all roles. |

**Output leak guard (post-generation, extends existing `sanitize()`):**

- Scan the generated line for role vocabulary: `killer, murderer, murder, stab, knife, my job, my role, the gun, my item, crowbar, poison, scorpion, body bag` — **unless** the bot has a matching *exposed* observation (saw a knife, heard the jam, etc.) in the digest that justifies the word.
- Violation handling: one rewrite attempt (re-prompt: *"Say it again as an innocent passenger would"*) → else drop to Lane-S shrug. Counter in `speech status` (`leakGuardHits`).
- Config `speechLeakGuard` (default on): catches **unbacked** role vocabulary only. The stricter hardcore variant (also stripping *witnessed* knife mentions from public lines) exists as config but ships **off**.
- **Decision (Redero review):** *bots say whatever they want.* A civilian who saw the knife says so — publicly if it feels right; a killer doesn't rat out a teammate-knife he glimpsed. Which is exactly the intriguing part: **when and to whom a bot reveals what it knows is game theory, not censorship** → Feature I. The guard stays a safety net against prompt-leakage ("…because I'm the killer"), never a speech censor.

### D.3 Question-intent classification (extends `SpeechNlu`)

Regex/keyword classifier producing one of:

| Intent | Examples | Answer source |
|--------|----------|---------------|
| `QUESTION_ALibi` | "where were you?", "what'd you do?" | digest: visitedSegments + own clues |
| `QUESTION_WITNESS` | "did you see anything?", "seen anything weird?" | digest: sightings/sounds/bodies — **honest answer from memory**, including *"nothing, I've been in the bar all night"* |
| `QUESTION_SUSPECT` | "who do you think did it?", "anyone suspicious?" | suspicion-adjective lines (D.2 PARTIAL) + hearsay |
| `QUESTION_ACCUSER` | "did you kill…?", addressed accusation | defense/gaslight path (exists) + digest alibi |
| `REQUEST_*` | "follow me", "check the dining car", "come with me" | `[ACTION:]` lane (exists) — now with session context |
| `GREETING` / `SMALLTALK` | "hey", "crazy train, huh" | Lane C short reply (or Lane S if AMBIENT-far) |
| `QUESTION_OTHER` | everything else | free-form LLM with full digest |

The classified intent is passed in the job payload (`intent` field) so the prompt can steer (*"They asked what you saw. Answer from your memory."*).

### D.4 Talking-point catalog (bot-initiated conversation starters)

Beyond answering, bots **proactively** open topics through the scheduler (E) when idle-ish and near a player or another bot. Each topic = `(trigger context, prompt template, memory requirement, sample lines)`:

1. **"Did you see anything?"** — after a body/report, ask the nearest player/bot (witness sweep).
2. **"Where were you?"** — mutual alibi exchange after a kill window.
3. **"You come with?"** — vouched pair proposes sticking together (alibi building; feeds `recordVouch` both ways).
4. **Rumor mill** — relay your strongest clue to the nearest non-source (*"Silas said he heard something by the cabins"*).
5. **"You okay?"** — mood check when counterpart looks low-mood (sleep-deprived/hallucinating flavor).
6. **Train flavor** — *"Feels like we're picking up speed"*, creaks/roar ambience lines (no memory needed; pure texture, lowest priority).
7. **Car tour guide** — pointing out the bar/dining/cargo to a follower.
8. **"Anything strange?"** — open witness question, mid-round.
9. **Accusation exchange** — two bots with overlapping suspicion on the same person compare notes (trust-gated).
10. **Defense** — responding to being suspected (exists via gaslight; extended to social suspicion, not just accusations).
11. **"You sleep at all?"** — sleep-talk/bed-head callbacks.
12. **Food/drink invite** — *"Grab something to eat?"* → both move to dining (alibi + mood fulfillment synergy).
13. **Fresh air** — cargo-car invitation when mood is low.
14. **Endgame tension** — *"Down to who, what…?"* when few players remain.
15. **Name-check** — *"Wait, were you in cabin 5 earlier?"* (uses pairs/sightings).

Topics fire only when: scheduler budget allows (E), no active Lane-C session with someone else (B.5 focus), and the target is in earshot + (mostly) in FOV. Personality gates: NOSY opens witness questions, SOCIAL opens invites, CALM/PARANOID rarely initiate but answer well.

### D.5 Forgetting & honesty

- Digest lines carry age; the prompt instructs: *"If your memory is old or thin, say so — you don't have to know everything."*
- Bots with empty digests answer *"Honestly? I've just been sitting here."* — which is both true and good alibi texture.
- Clue cap stays 12; digest takes the 8 most relevant (recency × confidence × intent-match — a witness question prioritizes sighting/sound clues over smalltalk clues).

---

## Feature E — Chatter scheduling *(brief point 4: no round-start flood)*

**Goal:** The train murmurs instead of shouting. Priority decides *what* gets said; budget decides *when*; jitter decides *who*.

### E.1 `SpeechScheduler` (new `speech/SpeechScheduler.java`, replaces the drop-on-full logic)

- `requestSpeech` enqueues a `SpeechJob{priority, bot, …}` into a bounded priority queue instead of dropping at the cap.
- **Priority classes:**
  - **P0 — Interrupt:** scream, body report, urgent accusation, player DIRECT address while bot is mid-utterance. Bypasses cooldowns & budget (capped at 1 per 2 s globally).
  - **P1 — Conversational:** Lane-C replies (B).
  - **P2 — Reactive:** heard sound, door curiosity, body-found, hallway, report follow-ups.
  - **P3 — Topic:** D.4 conversation starters.
  - **P4 — Ambient:** idle smalltalk, train flavor, round-start murmur.
- **Global budget:** max `speechMaxUtterancesPerWindow` (default **3 per 10 s**) across all classes; P4/P3 yield to P0–P2; queue evicts oldest P4 when full (P0–P2 evict P2-oldest, never the reverse).
- **Per-bot cooldown:** existing 7 s → `20 * (4 + 8/socialness)` ticks (social bots talk more, calm bots less), P0 exempt.
- **Speaker rotation:** among eligible bots for a topic/event, pick least-recent-speaker (round-robin exists for *workers*, add one for *speakers*).
- **Topic dedupe:** no two bots on the same `(clueType, subject)` within 30 s unless the second is a *response* (Lane C / A.5 reaction).
- **Queue instead of silence:** `droppedNoLlm` splits into `laneS` (served by phrase bank) / `queued` / `evicted` / `noLlmFallbackShrug` — all visible in `speech status`.

### E.2 Lane-S vs Lane-C in the scheduler

- Lane-S jobs are generated **synchronously** at event time but *played* through the budget — an event 40 s ago that lost its slot is **stale-dropped** (TTL per class: P2 20 s, P3 45 s, P4 90 s), not played late out of context.
- Lane-C jobs reserve their slot immediately (player is waiting) but still respect the 3-per-10s window by *delaying* rather than dropping (a 2 s late answer is fine; a missing one is not).

### E.3 Coordinated bursts (the good kind of talking)

- **Report cascade:** body found → P0 reporter → up to 2 P1/P2 reactions (staggered 1.5–4 s) → then budget resumes. Capped, sequenced, dramatic — instead of 6 simultaneous screams.
- **Scream:** victim P0, nearest panicked bot may P0-echo once, everyone else reacts via A.5 murmurs (Lane S, cheap).

### E.4 Round start (the actual fix for the brief)

- **Staggered first words:** every bot's social/ambient timers get a per-bot offset seeded from `uuid.hashCode()` (fixes the aligned-timer problem in `tickAmbientLook` at the source) **plus** a round-start opening delay: `firstWordsDelay = 20–160 s`, personality-scaled (early-bird archetypes 20–60 s, late bloomers 90–160 s).
- **Phase-aware rates:**
  - *Boarding/lobby (pre-round):* near-silent; optional 1–2 boarding murmur lines total (P4, budget 1/20 s).
  - *Settling (round start + 90 s):* P4 budget halved; mostly movement noise, footsteps, door sounds — the train wakes up before the people do.
  - *Steady state:* full budget.
- **No two opening lines within 15 s** of each other (speaker rotation + window).

### E.5 Client-side audio budget (companion to E.1)

- `SpatialAudioEngine` gets a **simultaneous-voice cap** near the listener: default **2** concurrent bot voices within ~16 blk; queued utterances play after the current one (max queue 3, older dropped) — G11.
- **Ducking:** a P0 utterance within 8 blk lowers other voices 40% for its duration.
- **Barge-in (player):** when the player starts speaking (PTT/VAD/chat) while a bot voice is within 6 blocks, that bot's voice fades out (~300 ms) — etiquette: you can talk over bots, they don't talk over you. **Decision (review): ducking is strictly one-directional.** A P0 scream ducks *other bot voices*, but never cuts the player's capture or transmission — an eaten word is a lost transcript, the worst failure mode of the whole loop.

---

## Feature F — STT itself: capture quality & input modes *(expansion of "STT is unfinished")*

### F.1 Input modes — always-on is the flagship *(Redero decision)*

**The vision:** the mic is simply *always listening*. Speech is detected and segmented locally, transcribed, and sent; the **server** then decides who could hear it and what happens (name check → Feature A, mention testimony → A.8, routing → B.3). No key press between "I have something to say" and the bots hearing it.

Pipeline: mic (always open) → **local VAD gate** (RMS threshold + ~0.8 s trailing-silence segmentation) → whisper transcription per segment → `PlayerSpeechPayload{source=VAD}`.

> **VAD** = Voice Activity Detection: a cheap local loudness/speech classifier that decides *speech vs. silence*, so only real speech segments ever get transcribed.

| Mode | Trigger | Status |
|------|---------|--------|
| **Always-on VAD** | automatic speech detection | **Flagship default** (`sttMode: "vad"`) |
| **PTT** | hold `V` | Fallback for noisy rooms / precise control |
| **Toggle** | tap `V` | Optional middle ground |
| **Wake word** | *"hey harpy"* etc. gates processing | Later option — filters real-life table talk in shared rooms |
| **Chat** | typed message (G.1) | Keyboard parity & testing |

Design notes:
- **VAD gates *before* whisper, not after:** silence fed to whisper hallucinates ("[BLANK_AUDIO]", transcribed music/TV). The RMS gate means only speech reaches the model; the existing bracket-strip in `SpeechNlu` stays as belt-and-braces.
- Segments are sentence-sized → the clip cap (F.2) rarely matters in VAD mode.
- Noise calibration: `sttVadThreshold`, plus auto-calibration during the first seconds of the round.
- Perceived latency: end-of-sentence → transcript → bot answer ≈ 2–3.5 s total — like standing in a room with people.

### F.2 Capture fixes

- **`isWhisper` actually set:** when captured mic volume/AGC gain is low *or* the player holds `Shift` while pressing PTT (config: whisper modifier key) → `isWhisper=true` → 8 blk earshot + whisper-tone answers (A.3). Fixes G6.
- **Mic device selection:** `sttMicDevice` (substring match against `AudioSystem` line names) instead of the hardcoded default `TargetDataLine`; `sttMicGain` (0.5–3.0 software pre-amp) + simple noise gate (RMS floor).
- **Duration:** today's hard cap is **8 s** (`MAX_BYTES`) — longer utterances are clipped mid-sentence before whisper ever sees them. **Decision:** default **12 s**, configurable up to **20 s**. With always-on VAD segmentation (F.1) sentences arrive as short segments anyway, so the cap mainly protects PTT users asking long questions (*"so where were you when everything went down in the dining car?"*). WAV header supports any length.
- **Simple Voice Chat stream:** implement the `sttUseVoiceChat` flag (tap SVC's mic stream when the mod is present, else standalone line) — or drop the flag if SVC integration is deferred to P5e. Decision: **defer to P5e**, flag documented as not-yet-effective.
- **Pre-warm:** open the whisper HTTP connection pool at world join; first transcription today includes connect overhead.

### F.3 Whisper server parameters

- `language`: pass `speechLanguage` (server config) or `auto`; `ggml-base.en` forces English — document that **de** support needs `ggml-base.multilingual` (voice stack side, not mod code).
- `temperature_fallback` on, `entropy_thold`/`logprob_thold` tuned, `condition_on_previous_text=false` (kills hallucination loops across files), `no_speech_thold` up.
- **Suppress bracketed hallucinations client-side too** (today only `[...]`/`(...)` whole-string check in `SpeechNlu`): strip leading/trailing `(music)`, `[BLANK_AUDIO]`, `♪…♪` tokens before sending.

### F.4 Name & vocabulary biasing (the single biggest name-recognition win)

- Send whisper `initial_prompt` (or `prompt` param) built from **live roster + WATHE vocabulary**:
  `"The Last Voyage of the Harpy Express. Passengers: Vivian, Beatrice, Boris, Nellie, Edith, Lionel, Ottoline… crowbar, vigilante, knife, poison, scorpion, body bag, dining car, bar car, cabins, gangway, roof."`
- Roster is pushed to the client on capability advertisement / round start (new small payload field or reuse `SpeechCapabilityPayload` extension) so biasing always matches the current round.
- Expected effect: "Ottoline" stops becoming "Otto line"; "Boris" stops becoming "Boris'".

### F.5 Confidence & quality signals

- whisper-server can return per-token logprobs → client computes mean confidence → `PlayerSpeechPayload.confidence`.
- `confidence < 0.35` → NLU treats transcript as **mumbled**: named-bot resolution still attempted, but Lane-C answers get a *"What was that?"* clarification turn (session-aware, C/B.5) instead of a confident non-sequitur.
- Shown in `/wathebots speech status` (last-5 transcripts with confidence — also a debug goldmine for alias tables, A.4).

### F.6 Latency budget

- Capture stop → transcript: target **< 1.5 s** local (273 ms measured on CPU for short clips; 8–20 s clips scale).
- End-to-end (mouth → bot voice): STT 1.5 s + NLU ~0 + LLM 1.2 s + TTS 0.3 s ≈ **~3 s** — acceptable "voice chat with a person" feel; scheduler E.2 guarantees the slot.

---

## Feature G — Typed-chat parity *(expansion; also the test harness)*

### G.1 Chat as speech input

- New client receiver on `ClientChatMessageEvent` (or server-side `ServerMessageEvents` — **server-side preferred**, zero client requirement): during a round, a player's chat message → `SpeechNlu.onPlayerSpeech(player, text, isWhisper=false, source=CHAT)`.
- Filters: length ≥ 2, not a command, not spam (same 7 s per-player cooldown as bots), chat-disabled-rounds caveat (WATHE disables chat during rounds → chat parity mainly serves **lobby/test/admin** use and voice-off players; document it).
- `/wathebots hear <text>` (exists) becomes a thin alias over the same path — one code path, tested by three entry points.

### G.2 Why this matters beyond convenience

- **Testing:** every P5 acceptance criterion below can be exercised via RCON `hear`/chat without a mic — autoshot-scriptable.
- **Accessibility:** voice-off clients get the full conversation system through chat + subtitles (H.2).

---

## Feature H — Voice output experience *(expansion)*

### H.1 Voice identity & prosody

- **Stable voices:** `voiceSeed = speakerUuid.hashCode()` is stable per fake-player UUID — good; but `fillreal`/re-spawn changes UUIDs. Add a **name→voice registry** persisted server-side (`config/wathebots-voices.json`: name → Kokoro voice + seed) so Boris sounds like Boris across rounds even after re-spawn; fallback to hash for unknown names.
- **Prosody by tone:** Kokoro `speed` + client-side pitch/volume per tone — `alert` (+15% speed), `scream` (+25%, louder), `whisper` (−20%, volume ×0.5), `casual` (baseline), `gaslight` (indignant: +10%). Mood modifier: low-mood speaker −5% speed.
- **Gender-ish voice fit:** optional name→voice-preflex table in the registry (af_/bf_ vs am_/bm_ families) so Wilhelmina doesn't get `bm_lewis` by hash accident.

### H.2 Subtitles (upgrade the existing `showSubtitles`)

- Every `BotUtterancePayload` renders a HUD line even **without TTS** (text-only mode = free accessibility + no-GPU clients): `Vivian: "Was that the dining car door?"` with tone color (casual white / alert gold / scream red / whisper gray), distance-based fade, 6 s lifetime, max 3 stacked, scroll-back in chat-log style optional.
- Player's own STT transcript echoes briefly (what did the bots just hear?) — confidence < 0.35 shows it dimmed.
- This also **replaces `SpeechIntentPayload`** as the client-visible intent channel: utterances are the source of truth (G9 cleanup — see §7.2).

### H.3 Half-duplex etiquette (client)

- Bot voice within 6 blk + player opens PTT → bot ducks (E.5).
- Player TTS-off + bot TTS-on: subtitles carry it. Bot TTS-off + player TTS-on: unchanged.
- Optional `speechVoiceChatRoute` (P5e stretch): route bot utterances through **Simple Voice Chat** as positioned senders instead of raw OpenAL (P4c idea) — only when SVC present, never a dependency (policy rule from 2026-12-12 applies).

### H.4 Stretch (documented, not scheduled)

- Head-turn/jaw animation sync while speaking (Carpet fake-player pose hooks exist via `Steering.face`).
- Emote gestures on `[ACTION:]` (raise hand on FOLLOW, point on GOTO_CAR).

---

## Feature I — Game theory & social-deduction reasoning *(Redero: "this is the part that makes the game actually intriguing")*

**The idea:** every bot holds two kinds of knowledge — what it **observed** (the digest, Feature D) and what it **knows privately** (role, goal, what it did, what it noticed but never said). Every utterance is a decision about moving private knowledge into public knowledge, at some social cost. This feature is the reasoning layer on top of the existing trust/credibility/suspicion machinery — Werewolf/Salem-style information asymmetry, played out in voice.

### I.1 The disclosure decision

Before any bot-initiated or reactive utterance about *information* (not texture), the bot picks a **disclosure mode**:

| Mode | What happens | When chosen |
|------|--------------|-------------|
| **PUBLIC** | said to everyone in earshot (scheduler P2/P3, full `maxRange`) | strong observation, low exposure risk, or wants the group to act |
| **CONFIDE** | said only to one trusted listener (`canConfideIn` already gates this; range shrinks to ~8 blk, whispered tone) | medium-strength info, listener trust ≥ 0.5, or public would expose own alibi gap |
| **VAGUE** | true but unlocatable: *"around somewhere near the back…"*, *"evening-ish"* | the truth reveals where **the bot** was and it doesn't want that known |
| **SILENCE** | kept internal (clue stays in memory, may surface later or via A.8 testimony) | weak info, high exposure, low socialness, or mid-conversation-focus |

Weights: fear/mood (spooked bots report faster but vaguer), listener trust × credibility, own exposure (does naming X's location name mine?), personality (NOSY reports publicly, PARANOID confides selectively, CALM waits to be asked).

### I.2 The witness & killer dilemma matrix

The cases Redero gestured at — each row is a *tendency*, variance comes from personality + mood + exposure:

| Situation | Civilian instinct | Killer instinct | Notes |
|-----------|-------------------|-----------------|-------|
| Saw X kill / saw body+killer | Report — public if bold, confide if scared | — | Fear of "next" pushes reporting; fear of not being believed pushes confiding |
| Was **with** X when it happened | Vouch for X — but that also pins own location | Same dilemma, reversed stakes | Mutual-alibi pairs form naturally; vouching costs exposure both ways |
| Saw **Y** (innocent) with a knife earlier | Accuse Y | **Deflect:** accuse Y first, or quietly vouch-ish | Deflection is the killer's best offensive move |
| Saw **fellow-killer Z** do something incriminating | — | **Don't rat out the teammate** — silence or vague | Needs teammate knowledge → I.3 |
| Accused by the player | Alibi from digest (cars visited, who saw me where) + defend/gaslight | Same tools, different truthfulness | Gaslight path exists (`SpeechNlu`); now fed by real memory |
| Two civilians were together | Cross-vouch ("we were both in the bar") | Killer exploits: vouches for an innocent to look clean | `recordVouch` both directions already models this |
| Witnessed kill but looked away / unclear | Honest uncertainty: *"I think… maybe Boris?"* | Exploits uncertainty to muddy | D.5 forgetting/honesty feeds this |
| Vigilante saw a killer | Points / shoots | Vigilante-vs-killer tension | Gun sightings already perceived |

### I.3 The teammate-knowledge question *(investigation item)*

"Killers don't rat out teammates" presumes killers know who their teammates are. Two paths:

1. **WATHE tells them** — check the mod API (`api/wathe-integration.md`, role component): does the killer role receive partner identity at round start? If yes → private `teammateId` flag, never spoken directly, only *behaved on* (no-rat-out rule above, subtle protection).
2. **Inference fallback** (if WATHE doesn't say): a bot that saw another bot with a knife/contraband **on-screen, twice** develops a private `probablyOneOfUs` flag → same behavioral rules. This also gives *civilian* bots a creepy "I think Boris is one of them" private belief that surfaces only through behavior (protecting, not accusing).

Either way it's **private state → behavior**, never digest content (D.2 redaction holds: no teammate lines in prompts, at most adjective flavor — *"you and Boris… click"*).

### I.4 Belief updates for listeners

Testimony changes what listeners believe — extending existing `trust`/`credibility`/`reportSuspicion`:

- **Corroboration:** two independent witnesses agreeing on the same fact (A.8 testimony + report, or two Lane-C answers) → large trust boost for the *fact*, mutual credibility bump.
- **Contradiction:** testimony conflicts with the listener's own sighting → suspicion *of the teller* ("he was there too… or was he?"), credibility drop.
- **Over-eager accuser:** accuses without any observable backing (leak-guard class violations double as this signal) → credibility penalty (existing `penalizeCredibility`).
- **Consistency over time:** the same alibi repeated stays credible; shifting alibis decay.

### I.5 Deception budget

Bots may lie (gaslight/deflect/vague-as-lie), bounded by:
- **Personality:** devious archetypes lie more (new quirk weight, or reuse of NOSY/PARANOID inverses);
- **Risk model:** a lie contradicted by public info (someone else saw the "bar alibi" elsewhere) → caught → `penalizeCredibility(0.4)` (exists) + the rumor spreads;
- **Plausibility rule** in the LLM prompt: *"if you deflect or lie, it must stay consistent with what others could verify."*

### I.6 Stance hints in the job payload

`LlmJobPayload` gains `stance` ∈ {WITNESS, ACCUSER, DEFENDER, VOUCHER, NEUTRAL} — derived from the bot's memory state at dispatch time — so the prompt steers tone (*"You witnessed something. Decide: say it publicly, tell one person, or let it go."*). The disclosure-mode decision (I.1) is made **server-side** (weights + roll); the LLM executes the *phrasing*, not the strategy. Strategy stays auditable in `/wathebots speech transcript`.

### I.7 Phasing

- **P5c** gets the foundation for free: digest = observable-only knowledge, leak guard = unbacked-vocab net, trust/credibility already exist.
- **P5f (post-playtest tuning):** full I.1–I.6 — tuned by watching real rounds, not guessed up front. Exactly the layer to iterate on once conversations feel right.

---

## 7. Cross-cutting changes

### 7.1 New/changed classes

| Class | Kind | Purpose |
|-------|------|---------|
| `speech/NameResolver.java` | new | A.1–A.4 name matching, aliases, addressing modes |
| `speech/PhraseBank.java` | new | B.2 simulated lines (per language) |
| `speech/DialogueSession.java` | new | B.5 per-(bot,player) turn history & focus |
| `speech/MemoryDigest.java` | new | D.1–D.2 redacted natural-language memory |
| `speech/SpeechScheduler.java` | new | E.1–E.4 priorities, budgets, stagger |
| `speech/SpeechNlu.java` | rewrite | router: addressing + intent + lanes + chat source |
| `speech/SpeechCoordinator.java` | refactor | queue-backed dispatch, session/history plumbing, leak guard, lane stats |
| `client/ClientLlmWorker.java` | upgrade | C.1 history-aware prompts, modes, keep-alive |
| `client/ClientSttCapture.java` | upgrade | F.1–F.5 modes, mic, whisper params, confidence |
| `client/SpatialAudioEngine.java` | upgrade | E.5 voice cap, ducking, barge-in |
| `client/WatheBotsClient.java` | upgrade | H.2 subtitles, roster biasing feed |
| `bot/BotPersonality.java` | extend | alias table, talkativeness archetypes, firstWordsDelay seed |
| `net/SpeechPayloads.java` | extend | §7.2 |

### 7.2 Payload changes

| Payload | Change |
|---------|--------|
| `LlmJobPayload` | `+ history[]` (≤6 turns, packed `name\|text` strings), `+ digest` (≤600 chars, replaces `recentClues`), `+ intent` (D.3 enum), `+ sessionId`, `+ mode` (CONVERSATION/REACTION/REPORT). `recentClues` field dropped (digest supersedes). |
| `PlayerSpeechPayload` | `+ source` (PTT/CHAT/VAD), `+ confidence` (float), `isWhisper` finally meaningful (F.2). |
| `BotUtterancePayload` | `+ sessionId` (0 = ambient), `+ prosody` (byte flags) — subtitles + ducking read it. |
| `SpeechCapabilityPayload` | `+ workerBusy` (C.1), roster push rides a new tiny `SpeechRosterPayload` S2C on round start (F.4 biasing). |
| `SpeechIntentPayload` | **removed** (dead code, G9). Clarified in review: it was only ever a rendering hint for the removed client-side template renderer — bot-to-bot reports flow through `BotMemory` clues + `BotReportBus`, never through this payload. **Delete outright**, no compat shim. Subtitles ride `BotUtterancePayload`. |

### 7.3 Server config (`config/wathebots.json`) — new keys

```jsonc
{
  "speechHearRange": 22.0,          // A.3 (whisper range = /2.75, fixed)
  "speechNameFuzziness": 1,         // A.1.5 max edit distance
  "speechNameAliases": {},          // A.1.4 overrides
  "speechMaxUtterancesPerWindow": 3,// E.1
  "speechWindowTicks": 200,         // E.1 (10 s)
  "speechRoundStartSilenceTicks": 1800, // E.4 settling phase (90 s)
  "speechLlmForAmbient": false,     // B.4 promotion
  "speechLeakGuard": true,          // D.2
  "speechSessionIdleTicks": 1200,   // B.5 (60 s)
  "speechMaxTurns": 8,              // B.5
  "speechLanguage": "en",           // exists
  "speechLlmTimeoutTicks": 80,      // exists
  "speechMaxConcurrentJobs": 4,     // exists (now = queue drain width)
  "speechRequireLlm": true          // exists → now means "Lane C requires LLM; Lane S never does"
}
```

### 7.4 Client config (`config/wathebots-client.json`) — new keys

```jsonc
{
  "sttMode": "vad",                 // F.1 vad (flagship default)|ptt|toggle
  "sttVadThreshold": 0.02,          // F.1
  "sttWakeWord": "",                // F.1 (empty = off)
  "sttMicDevice": "",               // F.2
  "sttMicGain": 1.0,                // F.2
  "sttMaxSeconds": 12,              // F.2
  "sttWhisperModifier": "shift",    // F.2
  "sttConfidenceFloor": 0.35,       // F.5
  "ttsSpeedAlert": 1.15,            // H.1
  "ttsMaxConcurrentVoices": 2,      // E.5
  "showSubtitles": true             // exists → H.2 behavior
}
```

### 7.5 Commands & telemetry

- `/wathebots speech status` — extended: per-lane counters (`laneS`, `laneC dispatched/completed/shrug`), queue depth + evictions, `leakGuardHits`, `unresolvedNames`, active sessions, last-5 transcripts w/ confidence, worker busy/idle.
- `/wathebots speech transcript [name]` — dump a bot's dialogue sessions + digest as the LLM would see it (redaction audit tool — **the** tool for verifying D.2).
- `/wathebots speech test <name> <text>` — inject a fake transcript through the full NLU path (RCON-testable, G.2).
- `/wathebots hear <text>` — kept, now an alias (G.1).
- `/wathebots say <name> <text>` — kept (admin utterance).
- Telemetry log line per utterance at `debugClues`: `[speech] VIVIAN lane=C tone=alert intent=QUESTION_WITNESS sess=3 leak=ok 1.4s`.

### 7.6 Optional: server-hosted LLM (G12)

- `speechServerLlmEndpoint` + `speechServerLlmModel` in server config: when set, the server itself calls an OpenAI-compatible endpoint (same worker code, server-side copy) instead of requiring client workers. Solo-server players without Ollama get full Lane C. Client workers remain preferred when present (distributed = the whole P4b point).
- **Decision (review): deferred to backlog** — there is one server and at least one client worker is always available; this only becomes viable if/when the mod is **published** to other people. Not in P5e anymore.

---

## 8. Phasing & acceptance criteria

### P5a — Scheduler + lanes + offline smalltalk *(fixes brief #2 partially, #4 fully)*
`SpeechScheduler`, `PhraseBank`, lane split, round-start stagger (E.4), timer-hash offsets, client voice cap (E.5), chat parity (G.1).

**Accept:**
- [ ] 8-bot round start: **≤3 utterances per 10 s** for the first 90 s; first bot speaks ≥20 s in; no two openings within 15 s (verified via `speech status` + log timestamps).
- [ ] Zero LLM clients online → bots still make ambient smalltalk, reactions, reports (Lane S); `droppedNoLlm` = 0, `laneS` > 0.
- [ ] ≤2 concurrent bot voices within 16 blk (ear test / audio log).
- [ ] Typed chat message in lobby → nearest bot reacts.

### P5b — Names & addressing *(brief #1)*
`NameResolver`, aliases, addressing modes, bystander reactions, gossip clues, `isWhisper` fix, whisper `initial_prompt` biasing (F.4), roster push.

**Accept:**
- [ ] Say *"Boris, where were you?"* (PTT + chat) 5× → Boris is primary responder ≥4×, faces speaker, answers via Lane C (or shrug when no LLM).
- [ ] Misheard variants ("Morris", "Boris'") resolve to Boris ≥3/5 with biasing on.
- [ ] Named bot 30 blk away (out of earshot, in 2× range) turns head / murmurs "did someone say my name?".
- [ ] GROUP address ("hey everyone") → exactly one responder.
- [ ] `speech status` shows `unresolvedNames` only for genuinely new names.

### P5c — Conversation & memory *(brief #2 fully, #3)*
`DialogueSession`, history-aware `ClientLlmWorker`, `MemoryDigest` + redaction, question intents (D.3), talking-point catalog (D.4), leak guard, `speech transcript` command.

**Accept:**
- [ ] Three-turn conversation works: *"Did you see anything?"* → memory-based answer → follow-up *"Who else was near the bar?"* → coherent answer referencing the same sighting (history verified in transcript dump).
- [ ] `speech transcript <killer-bot>` after a kill round: **zero** role/goal/task strings; killer's own actions appear only as first-person events.
- [ ] Leak guard: forced role-vocab line ("…because I'm the killer") rewritten/dropped ≥4/5 (test hook: `speech test`).
- [ ] Bot answers *"Where were you?"* with cars-visited truth matching `/wathebots memory`.
- [ ] Focus lock: during an active session, bot produces no ambient Lane-S line (log-verified).

### P5d — Always-on STT *(brief #1 quality; flagship per review)*
F.1–F.6 with **always-on VAD as the default mode**: continuous capture, local speech gating, segment transcription, roster biasing, confidence, mic selection/gain.

**Accept:**
- [ ] Mic live by default: speak a sentence → auto-segmented, transcribed, routed; bots answer without any key press.
- [ ] Silence produces **zero** sends over a 2-minute quiet stretch (no hallucination spam in `speech status`).
- [ ] PTT `V` still works as fallback; toggle available.
- [ ] 15 s PTT question transcribes fully (12 s default cap, no mid-sentence clip).
- [ ] Mumble (confidence <0.35) → clarification turn, not confident non-sequitur.
- [ ] Mouth-to-voice end-to-end ≤ 4 s p50 on the test machine.
- [ ] *(Deferred post-playtest: German round — `speechLanguage=de` + multilingual whisper model + German phrase bank.)*

### P5e — Voice experience
H.1 voice registry + prosody, H.2 subtitle upgrade, H.3 one-directional ducking/barge-in, SVC route decision, H.4 stretch notes. (§7.6 server-hosted LLM **moves to backlog** per review Q3 — only matters if the mod gets published.)

**Accept:**
- [ ] Same bot, same voice across two rounds (re-spawn included).
- [ ] TTS-off client: subtitles readable, tone-colored, ≤3 stacked.
- [ ] Player speaks while a bot talks within 6 blk → bot fades out; a bot scream (P0) ducks other bot voices but **never** cuts the player's capture/transmission (one-directional ducking).

### P5f — Game-theory tuning *(post-playtest; no acceptance gate, iterate by watching rounds)*

I.1–I.6 in full: disclosure-mode decisions (public/confide/vague/silence), the witness & killer dilemma matrix, teammate-knowledge investigation (I.3), listener belief updates (I.4), deception budget (I.5), stance hints (I.6). The foundation lands for free in P5c (digest = observable-only knowledge, leak guard, trust/credibility already exist) — P5f is the layer tuned against real rounds, not guessed up front.

---

## 9. Open questions → **answered** (Redero review, 2026-12-13)

All seven answered; what each decision changed in this spec:

1. **Wake word → always-on listening is the real answer.** Redero doesn't want a key press at all: STT should *always* transcribe what the player says, and the **server** checks who could hear it and what it means — a name triggers the name check (Feature A), and if a bot remembers that person it may answer with where it last saw them (→ **A.8 mention-triggered testimony**). Wake word demoted to a later option for shared rooms (real-life table talk). **Spec changes:** F.1 rewritten (always-on VAD = flagship default, VAD gates *before* whisper), A.8 added, P5d re-scoped to "Always-on STT".
2. **German → later.** No other language focus until playtesting is fun and done. **Spec changes:** B.2 German variants marked deferred (structure stays per-language), P5d acceptance item moved to deferred note.
3. **Server-hosted LLM → backlog.** One server exists and a client worker is always available; only viable if the mod gets **published**. **Spec changes:** §7.6 marked deferred, removed from P5e scope + acceptance.
4. **Leak guard → bots say whatever they want.** A civilian who saw the knife says so; a killer doesn't rat out a teammate-knife. *When and to whom a bot reveals what it knows is **game theory**, not censorship.* **Spec changes:** D.2 guard = unbacked-vocab safety net only (hardcore variant exists as config, ships off), and the whole idea grew into **Feature I** (disclosure decisions, dilemma matrix, teammate knowledge, deception budget) — Redero suggested expanding it, I.3 flags the teammate-knowledge investigation.
5. **STT max length → 12 s default, 20 s configurable** (elaborated in F.2: today's cap is 8 s and clips mid-sentence; with always-on VAD, sentences arrive as short segments anyway, so the cap mainly protects long PTT questions).
6. **`SpeechIntentPayload` → delete outright.** (Elaborated: it was only ever a rendering hint for the removed client-side template renderer — bot-to-bot reports flow through `BotMemory` clues + `BotReportBus`, never through this payload. Redero's "reports between bots should stay" concern is about that clue/report machinery, which is untouched.) **Spec changes:** §7.2 clarified, no compat shim.
7. **Barge-in → ducking only, one-directional** (elaborated in H.3: a P0 scream ducks *other bot voices*; it must never cut the player's capture, because an eaten word is a lost transcript — the worst failure mode of the loop). **Spec changes:** H.3 decision recorded, P5e acceptance updated.

---

*End of P5 spec. Implementation order: P5a → P5e (then P5f tuning by watching rounds); each phase lands on `run-server` first, RCON-verified via `speech test`/`speech status`, then a full autoshot round before the next phase. **Build order starts when Redero says go.***