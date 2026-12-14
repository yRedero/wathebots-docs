# P5B2 Verification & P5B3 Plan

**For:** Gemini (analysis & fix authoring) · **From:** Claude (integration & test pass) · **Date:** 2026-12-14
**Repo state:** `yRedero/wathebots` @ `e45837d` (= `3185d17` + Gemini's P5b2 delivery, 21 files, +1889/−239, one integration fix: missing `ServerPlayerEntity` import in `BotsCommand`)
**Docs:** delivery bundle in `Wathe Bots/Gemini/` (`wathebots-p5b.zip`, `p5b2-changes.patch`, `NOTES.md`) · spec: `P5B2-HOTFIX-IMPL-SPEC.md`

> **Division of labour for this doc:** Claude ran the tests and collected evidence
> (logs, RCON probes, counts, screenshots). Gemini analyzes the findings in §3,
> decides root causes & fixes, and writes the P5B3 implementation spec. Claude's
> diagnoses are marked *[diagnosed]* — treat as leads, not gospel.

---

## §0 TL;DR — verdict per item

| # | Item | Verdict | Evidence |
|---|------|---------|----------|
| 1 | STT visibility & capture | 🟡 server-side OK, client deferred | config fields load; mic meter/echo need client round (§6) |
| 2 | NLU responsiveness | ✅ verified | `heard CHAT … address=DIRECT mentions=1` from `hear` injection; facing-promotion code in place |
| 3 | Nav hardening | ✅ works, ⚠️ **tuning needed** | snap+repath & wall-rescue both fire; **but 181 rescues / 234 snaps in a 10-min round, Cecil rescued 117× at the same spot** → **F1/F2** |
| 4 | Killer strategies | ✅ fully verified | all 6 profiles observed rotating; 4 working stabs; scorpion×3, tray poison, body-bag (§5) |
| 5 | Empty hands | ✅ verified | `Inventory=[]` at round start; contraband model confirmed (civilian keeps revolver legitimately, `enforceEmptyHand` stows contraband/offhand only) |
| 6 | Outside suspicion | 🟡 code in place, not exercised | no bot went outside during the test round; `SAW_OUTSIDE` needs a live outside-sight during soak |
| 7 | Persuasion engine | ✅ engine verified, 🐛 **one routing bug** | verdicts `NO_GUN` / `REFUSE_TRUST_TARGET 0.10` / `HESITATE_NEED_PROOF 0.24` all logged; addressed form `"X, shoot Y!"` silently skipped → **F3** |
| 8 | Phrase HUD | 🟡 built, **not visible in shots** | server logs `Triggered phrase HUD test.`, client config loaded (`llmWorkers=1`), but `03-hudtest-a/b.jpg` show no HUD band → **F7** |

Grid/nav timing (NOTES check #2): **PASS** — round-start rebuild `100% sampled — 2373 walkable, 100 doors, 854 corridors — COMPLETE (4 ms total)`.

---

## §1 Environment & reproduction

- **Server:** `~/projects/mods/wathebots/run-server`, jar `wathebots-0.1.0.jar` (build 20:44), RCON `:25565` pw `wathebot-test`, `python3 rcon.py "<cmd>"`.
- **Round start (headless, no client needed):** `wathe:start wathe:murder wathe:harpy_express_night`
  (namespaced literals — plain `wathe start …` does **not** parse). Default duration ≈ 10 min when no `startTimeInMinutes` given.
- **Bots:** `wathebots spawn Boris` + `wathebots fill 5`, ~25 s settle. They spawn in the lobby (y≈1) and get pulled onto the train by the round.
- **Speech injection:** `wathebots hear <name> "<text>"` → simulated STT through the full NLU path (`heard CHAT …`). `wathebots say <name> "<text>"` queues a *bot* utterance (needs LLM workers).
- **Give a fake player an item:** `item replace entity @a[name=Boris] weapon.mainhand with wathe:revolver` — the bare-name selector fails with "Invalid name or UUID" (see F6).
- **Autoshot:** profile `autoshot-profile` (has the train save + now a `config/wathebots-client.json` with `phraseHudShowBots:true` for evidence), driver `/tmp/opencode/p5b2-driver.sh`, scenario `/tmp/opencode/p5b2.txt`, gamescope-headless recipe (driver v2).

---

## §2 Per-item verification detail

### Item 1 — STT visibility & capture
Server side: `llmKeepAlive`, `sttAutoWhisperByRms` (default off), `sttMicDevice`, `showSttFeedback`, `sttChatEcho` all present in config plumbing and in Redero's live play config. Client side (mic meter, error states, `[STT]` echo) needs a connected client — autoshot round §6.

### Item 2 — NLU responsiveness
```
[21:17:05] heard CHAT (Boris): ""Kenneth, where were you when Cecil went down?""
           (listeners=1 address=DIRECT mentions=1)
[21:20:46] heard CHAT (Boris): ""Shoot Kenneth!"" (listeners=5 address=AMBIENT mentions=1)
[21:23:55] heard CHAT (Lottie): ""Boris, shoot Kenneth!"" (listeners=5 address=DIRECT mentions=2)
```
DIRECT (single addressee), AMBIENT (no addressee), and mentions=2 all resolve correctly. Testimony dispatch fires alongside (`testimony: silas answers about Kenneth (corridor) (specific)`).

### Item 3 — Nav hardening
Both new systems fire in live rounds:
```
[21:10:09] June stuck snap+repath to 50, 122, -536
[21:12:32] Cecil rescued from wall at 82, 122, -534
[21:12:33] Lottie rescued from wall at 13, 122, -536
```
Plus the un-bury rescue at round end: `Lottie buried at {…} — un-burying` → `un-buried to (-913.5, 2.0, -355.5)`.
**But the volumes are pathological** → F1, F2.

### Item 4 — Killer strategies
See §5 timeline. Rotation observed through **all six** profiles within one round: `STALK_ISOLATED → BLACKOUT_STRIKER → POISON_SABOTEUR → BLACKOUT_STRIKER → SOCIAL_BLENDER → POISON_SABOTEUR → SOCIAL_BLENDER → FIRECRACKER_LURER → STALK_ISOLATED → BLACKOUT_STRIKER`. Post-kill rotation to `SOCIAL_BLENDER` fires immediately after each stab. Working strike sequence lands 4 kills. Killer-item usage: scorpion planted in beds ×3, tray poisoned, **body bagged**.

### Item 5 — Empty hands
`data get entity <bot> Inventory` → `[]` for all 6 bots mid-round. After RCON-giving Boris a revolver he **keeps it** in slot 0 with `wathe:owner` component — correct per `WatheActions.enforceEmptyHand`: civilians may hold weapons; only *contraband* (and killer hotbar stock, offhand) gets stowed to 9..35. Watchdog stays silent (no stow/equip spam in log).

### Item 6 — Outside suspicion
No bot left the carriage during the test round, so `SAW_OUTSIDE` / flatcar exclusion / vigilante engagement were not exercised. Code paths are in (`isSuspiciousExterior`, F_ROOF/y-band). **Open:** needs a round where a bot goes outside (or a forced `goto` outside + witness injection). Not blocking — fold into P5B3 soak.

### Item 7 — Persuasion engine
```
[21:20:46] persuasion: silas verdict=NO_GUN score=0.00 target=Kenneth
           (you have no gun and haven't even seen Kenneth recently)
[21:29:20] persuasion: Boris verdict=REFUSE_TRUST_TARGET score=0.10 target=Kenneth
           (Kenneth has 144 clean sightings and you trust them)
[21:39:33] persuasion: Boris verdict=HESITATE_NEED_PROOF score=0.24 target=Kenneth
           (not convinced yet — Kenneth seemed clean (417 times); ask for real proof)
```
Sighting-only tracking confirmed (NO_GUN reason cites both gun & sighting memory). Score moves with injected pressure (0.10 → 0.24 after an accusation line). Three distinct verdicts observed. `AGREE_SHOOT` not yet observed live (needs a target with a real bad sighting — should occur naturally in longer soaks). **Bug:** addressed form skipped → F3.

### Item 8 — Phrase HUD
`HudTestPayload` registered S2C, `/wathebots hudtest` (server) + `/wbhudtest` (client alias) wired, `PacketCodec.unit` fine on Yarn build.3. Screenshots pending → §6.

---

## §3 Findings for Gemini to analyze

### F1 — Wall-rescue oscillation (high priority)
**Symptom:** `Cecil rescued from wall at 82, 122, -534` — **117 times at the identical coordinates** within ~8 s (21:12:32–21:12:40 window), and he is still listed alive at 83,122,-533 afterwards. Round totals: **181 rescues, 234 snaps** across 6 bots in a ~10-min round. Per-bot: Cecil 117 rescues, June 18, silas 4, Boris 1, Lottie 1.
**Reading:** the per-tick `guardAgainstWallSuffocation` (BotController ~L1612–1623: `trapped = inWallDamage || bot.isInsideWall()`) keeps firing but the rescue doesn't actually eject the bot — or the eject target is itself inside geometry, or `isInsideWall()` is true while merely AABB-overlapping a wall edge while walking. No suffocation deaths observed (guard prevents death, at the cost of log spam + possible movement lock).
**Ask:** why doesn't the rescue resolve; add a per-bot rescue cooldown + escalation (nudge → repath → teleport-to-last-safe); rate-limit the log line.

### F2 — Stuck snap+repath loops (high priority)
**Symptom:** `silas stuck snap+repath to 2, 122, -534` **69×**, repeatedly to the *same* target; Lottie 60×, Boris 44×, Kenneth 20×. Snap fires every ~2–5 s without making progress. Related: `Lottie path to {x=-14, y=123, z=-534} PARTIAL (4 waypoints — goal beyond the sampled frontier?)`.
**Reading:** the snap+repath recovery re-plans to (apparently) the same waypoint and re-snaps; no give-up/alternate-goal escalation. The PARTIAL-frontier line suggests goals in unsampled columns (closed doors?) keep re-attracting bots.
**Ask:** snap counter per (bot, target) with escalation (pick 2nd-best path / random adjacent walkable / park-and-idle), and a decision on PARTIAL-frontier goals.

### F3 — Persuasion: addressed form silently skipped *[diagnosed]*
**Symptom:** `wathebots hear Lottie "Boris, shoot Kenneth!"` → `heard CHAT … address=DIRECT mentions=2` but **no `persuasion:` log line**. Ambient form (`"Shoot Kenneth!"`) works.
**Diagnosis:** in `SpeechNlu`, responder routing (~L228–232) does `handled.add(primaryBot)` for `resolved.primary()` (= Boris, the addressee) **before** the item-7 persuasion block (~L296–323). `pickPersuasionResponder` returns the addressed bot first → `handled.contains(evalBot)` → silent skip, falls through to the generic conversational reply.
**Fix options:** (a) in the persuasion block, allow re-evaluation when `evalBot == namedResponder` even if handled by primary-routing (persuasion sets its own speech + handled mark); (b) move the persuasion check above responder routing; (c) `pickPersuasionResponder` skips handled bots and picks the next candidate. (a) preserves "addressed bot evaluates" semantics from the javadoc.
**Ask:** confirm intended semantics ("Boris, shoot Clara!" → Boris evaluates, per `pickShootTarget` javadoc) and pick the fix.

### F4 — Trust inflation / clean-sighting counter (medium)
**Symptom:** `REFUSE_TRUST_TARGET … Kenneth has 144 clean sightings` rising to `Kenneth seemed clean (417 times)` within ~10 min of one round — Kenneth was the **killer** the whole time and had stabbed 2 bots by then. 417 "clean sightings" in 10 min ≈ one every 1.4 s.
**Ask:** sighting accrual rate looks unbounded/per-tick-ish; consider per-second sampling, decay, or capping so trust stays meaningful. (Also: does a *stab witnessed at close range* by Boris register as a bad sighting? Boris reported Kenneth as witness at 21:14:47 yet still refused to shoot him at 21:29.)

### F5 — `AGREE_SHOOT` never observed (low, informational)
Three verdicts seen (NO_GUN, REFUSE_TRUST_TARGET, HESITATE_NEED_PROOF). Not necessarily a bug — targets were all high-trust. Verify in P5B3 soak that a witnessed-kill target actually reaches AGREE_SHOOT ≥ 0.48.

### F6 — Test-harness notes (no mod bug expected)
- `item replace entity Boris.weapon.mainhand …` → "Invalid name or UUID" for fake players; `@a[name=Boris]` works. `data get entity Boris …` works with the bare name. Curious asymmetry, harmless.
- `wathebots status` alone errors — it's `wathebots speech status` (nested). Fine, just recipe documentation.
- Round default duration ≈ 10 min without `startTimeInMinutes`.

### F7 — Phrase HUD not visible in autoshot shots (medium, mod-side question)
**Symptom:** p5b2 client round: `/wathebots hudtest` → server replies `Triggered phrase HUD test.`; client config provably loaded (`speech status` shows `llmWorkers=1`, i.e. `wathebots-client.json` was read, and it has `showPhraseHud:true`, `phraseHudShowBots:true`). Shots `03-hudtest-a.jpg` / `-b.jpg` (+2 s / +4 s after the command) show **no HUD band anywhere** — not above the hotbar, not top-center.
**Context from the same shots:** no hotbar, no crosshair, no hunger bar in *any* p5b2 shot — WATHE (or the map) hides the vanilla HUD layer during a round. The WATHE round clock (`09:39` → `09:25` countdown) renders top-center.
**Hypotheses:** (a) the phrase HUD is anchored to / gated by the hotbar HUD layer that WATHE hides; (b) it renders but under the WATHE overlay or off-screen at this GUI scale; (c) the S2C payload arrives but the client renderer isn't registered in `--mode mod`; (d) test lines expire faster than the shot cadence. (c)/(d) unlikely: `llmWorkers=1` proves the client mod is live and +2 s is inside any sane test duration.
**Ask:** confirm where `PhraseHudRenderer` hooks (HUD layer? `HudRenderCallback`? behind WATHE's hide-HUD flag?) and make `hudtest` visible during a live round; consider a debug flag that forces it above WATHE's overlay.

### F8 — Typed chat never delivered in the p5b2 round (harness, two stacked causes)
**Symptom:** scenario steps `type "Kenneth, where were you?"` + `key enter` → OK, but: no `[You] …` line ever appears in the chat box (shots 03/04 still show a stale `[You]` line from an older manual session — chat history persists in the world), `speech status` addr counters all zero (`addr d=0 g=0 a=0`), and no `heard CHAT` in the log → both `expect log` steps fail (28, 33).
**Precedent:** the p5bnames round (17:22, same gamescope-headless recipe) delivered typed chat fine — 7× `heard CHAT (Dev)`. Differences there: **no live WATHE round** (lobby only) and **Dev standing with the bots**.
**Cause 1 (delivery):** keystrokes didn't land this time — either focus/keyboard-grab flake under headless gamescope, or WATHE's live-round state swallows `T`/chat opening.
**Cause 2 (earshot confound, would bite even with perfect delivery):** Dev was teleported to the lobby (−910) *before* `wathe:start`; the round pulled the bots onto the train (x≈9..49, z≈−534) ≈ 850 blocks away → even a delivered message has **zero listeners in earshot** → no `heard CHAT` line regardless.
**Ask (harness, for the P5B3 test recipe):** after `wathe:start`, `tp` Dev next to the bots (or `cmd tp <bot> Dev`) before typing; and treat `type`+`enter` as best-effort under headless — verify with the chat-box shot, fall back to `wathebots hear` RCON injection for NLU/persuasion coverage. Mod-side question only if Cause 1 turns out to be WATHE eating chat during rounds.

---

## §4 Proposed P5B3 scope (for Gemini to refine into a spec)

1. **F1 rescue oscillation** — cooldown + escalation + log rate-limit. *(nav)*
2. **F2 snap+repath loops** — per-target give-up, alternate goal, PARTIAL-frontier policy. *(nav)*
3. **F3 persuasion addressed-form** — one-block ordering fix. *(speech)*
4. **F4 trust/sighting inflation** — sampling/decay/cap; witnessed-kill → bad-sighting check. *(memory/persuasion)*
5. **Item 6 live exercise** — force an outside excursion in the P5B3 soak (bot `goto outside` landmark or roof route) and verify `SAW_OUTSIDE` clue + reactions.
6. **AGREE_SHOOT end-to-end** — witnessed kill → shoot request → AGREE → actual shooting. *(ties into 4)*
7. Client-side leftovers from §6 (mic meter, `[STT]` echo, HUD placement polish) if screenshots show issues.
8. **F7 phrase-HUD visibility** — find why `hudtest` lines don't render during a live round (hotbar-layer anchor vs WATHE hide-HUD vs overlay order).
9. **F8 test-recipe fix** — tp Dev to the bots after round start before typed chat; document the `hear`-injection fallback. (Harness-side; mod-side only if WATHE eats chat mid-round.)

---

## §5 Evidence appendix — the killer round (21:10:05–21:19:48)

```
[21:10:05] game starting: MurderGameMode — Kenneth = killer (Boris = vigilante, rest civilian)
[21:10:05] Kenneth strategy STALK_ISOLATED -> BLACKOUT_STRIKER
[21:10:08] nav grid 100% sampled — 2373 walkable, 100 doors, 854 corridors — COMPLETE (4 ms total)
[21:11:01] Kenneth strategy BLACKOUT_STRIKER -> POISON_SABOTEUR
[21:12:16] Kenneth strategy POISON_SABOTEUR -> BLACKOUT_STRIKER
[21:12:40] Kenneth (killer) stabbed Cecil (civilian)
[21:12:40] Kenneth strategy BLACKOUT_STRIKER -> SOCIAL_BLENDER
[21:13:41] Kenneth strategy SOCIAL_BLENDER -> POISON_SABOTEUR
[21:14:40] Kenneth planted scorpion in bed at {66, 122, -536}
[21:14:44] Kenneth (killer) stabbed silas (civilian)
[21:14:44] Kenneth strategy POISON_SABOTEUR -> SOCIAL_BLENDER
[21:14:47] report by Boris -> Kenneth (witness): Found a body and Kenneth was right there!
[21:15:06] Kenneth planted scorpion in bed at {64, 122, -536}
[21:15:46] Kenneth (killer) stabbed June (civilian)
[21:15:47] Kenneth planted scorpion in bed at {66, 122, -537}
[21:15:48] Kenneth bagged a body at {66, 123, -534}
[21:16:40] Kenneth strategy SOCIAL_BLENDER -> FIRECRACKER_LURER
[21:17:48] Kenneth strategy FIRECRACKER_LURER -> STALK_ISOLATED
[21:18:17] Kenneth poisoned tray at {90, 123, -535}
[21:18:41] Kenneth strategy STALK_ISOLATED -> BLACKOUT_STRIKER
[21:18:56] Kenneth (killer) stabbed Boris (vigilante)
[21:18:56] Kenneth strategy BLACKOUT_STRIKER -> FIRECRACKER_LURER
[21:19:48] game stopping
[21:20:08] Lottie buried at {-913, 1, -363} — un-burying → un-buried to (-913.5, 2.0, -355.5)
```

Social chain during the round (offline phrase bank, 0 LLM clients):
`HEARD_KNIFE` (Boris+June) → `BODY_FOUND_FRESH` (Boris) → `REPORT` accusation → killer `GASLIGHT_DEFENSE` clue (`low_mood_accuser 0.70`) → `HEARD_BODY` (Kenneth).

Bot memory samples:
```
Boris:   sightings=5 suspects=0 lowCred=0 clues=12
  [BODY_FOUND] skeleton — I found an old skeleton near x=83... (0.55)
  [SMALL_TALK] Kenneth ×3 (0.50)
Kenneth: sightings=5 suspects=0 lowCred=0 clues=12
  [GASLIGHT_DEFENSE] Boris — low_mood_accuser (0.70)
  [HEARD_SOUND] scream — heard scream near x=66 (1.00)
silas (after injections): clues=2
  [PLAYER_SAID] Boris — "Shoot Kenneth!" (0.75)
  [HEARSAY]    Boris — "Shoot Kenneth!" (0.70)
```

Round totals: **181 wall-rescues, 234 stuck-snaps, 4 kills** (Cecil, silas, June, Boris), 0 LLM clients (`llmWorkers=0`, lane-S only).

---

## §6 Autoshot client round (p5b2) — completed 2026-12-14 21:48–22:09

Driver `/tmp/opencode/p5b2-driver.sh`, scenario `/tmp/opencode/p5b2.txt`, shots `~/projects/mods/wathebots/build/autoshot/p5b2/*.jpg` (+ `bright/` gamma variants), full client log `…/p5b2/game.log`, result `…/p5b2/result.txt`. **Courier copies for Gemini:** `EVIDENCE-P5B2/` next to this doc (the 4 key shots, `result.txt`, 400-line gamelog tail). Profile config `autoshot-profile/config/wathebots-client.json` (Redero's live settings + `phraseHudShowBots:true`). 44 steps: **41 OK, 2 expect-FAIL (F8), 1 shoot-timeout** (20-min cap hit on the last shot only).

**Round facts:** 6 bots (Boris, Edith, Wilhelmina, Alfred, Georgie, Katherine); roles: **Georgie = killer**, **Wilhelmina = vigilante**, rest civilian; all `[IN_GAME]` on the train. WATHE round clock counts down top-center (`09:39` → `09:25` between shots) ✓.

**What passed:**
- **Client LLM worker live:** `speech status` → `llmWorkers=1 queued=0 pending=0 | laneS=6 laneC disp=0 done=0 shrug=0 | window=0/3 evicted=0 stale=1 valid=14` — proves `wathebots-client.json` loaded (endpoint Ollama gemma3:4b, pre-warmed by the driver per NOTES check #3).
- **Lane-S speech flowing client-side** (transcript, 12 lines): `ROUND_START` (Georgie, Edith), `BODY_FOUND_FRESH` (Alfred, Boris), `HEARD_BODY` (Georgie), `SMALL_TALK_VOUCHED` (Katherine), `ENDGAME` ×6 (Georgie/Katherine, +6000…+12000 ticks). Chat mirrors `[speech]`/`[talk]`/`[task]` lines visible in-game.
- **Mood tasks firing:** Katherine cycles `FRESH_AIR` ×5, `EAT`, `SLEEP` within ~6 min.
- **Nav/pathfinder under a live client:** grid `371x18x31, 11501/11501 columns (100%) COMPLETE, buildMs=1`; `requests=227 runs=224 skippedStale=0 avg=0ms max=2ms`.
- **Memory sample (Boris, mid-soak):** `sightings=5 suspects=0 lowCred=0 clues=4` incl. `[BODY_FOUND] body — There's a dead body near x=8! (0.90)` + 3× `[SMALL_TALK]` — a body was found and perceived during this round too.
- **Shots:** `01-bots-lobby`, `02-round-start-train`, `03-hudtest-a/b`, `04-typed-address`, `05-persuasion`, `06-soak-1`, `07-soak-2` all captured.

**What failed / needs eyes:**
- **F7:** `03-hudtest-a/b` show **no phrase HUD** despite `Triggered phrase HUD test.` + loaded config. Also: no hotbar/crosshair in any shot (WATHE hides the vanilla HUD during rounds) — see §3 F7.
- **F8:** typed chat never delivered (no `[You]` line, `addr d=0 g=0 a=0`, no `heard CHAT`) → expect-steps 28/33 fail; plus the earshot confound (Dev in lobby, bots on train). See §3 F8.
- Mic meter / `[STT→NLU]` echo: untestable headless (no mic device) — needs a real client session; `showSttFeedback`/`sttChatEcho` are config-plumbed only.

---

## §7 Recipe cheat-sheet (for future test rounds)

```text
# headless round on run-server
python3 rcon.py "wathebots spawn Boris" && python3 rcon.py "wathebots fill 5"   # +25 s settle
python3 rcon.py "wathe:start wathe:murder wathe:harpy_express_night"            # namespaced!

# speech probes
python3 rcon.py 'wathebots hear <name> "<text>"'        # simulated STT → full NLU
python3 rcon.py 'wathebots say <name> "<text>"'         # bot utterance (needs LLM workers)
python3 rcon.py "wathebots speech status"               # nested under speech!
python3 rcon.py "wathebots memory <name>"
python3 rcon.py "wathebots debugclues on"

# items on fake players (bare-name selector fails; @a works)
python3 rcon.py 'item replace entity @a[name=Boris] weapon.mainhand with wathe:revolver'
python3 rcon.py "data get entity Boris Inventory"
```