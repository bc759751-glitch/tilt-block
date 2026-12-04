# 秘味魔坊 v1.2「許哭逃出廚房」 status (2026-12-05, Hacker)
Spec: docs/gdd-v1.2-escape.md (v1.2 + v1.2.1 §1.1 photo-based cat corrections). v1.1 sources snapshot: notes/v1.1-snapshot-pre-story/.

## v1.2.1 (Gamer acceptance follow-up)
Two fixes; no GitHub push.

**Economy (stage 1 unchanged; stage 3 menus not lowered — energy alone hit the target):**
- Big stage 3 small-clear energy: 12 → 25 (`STORY.smallEnergy = [0, 12, 12, 25]`).
- Big stage 2 big-clear energy: 40 → 60 (`STORY.bigEnergy = [0, 40, 60, 40]`).
- The fallback (drop the main dishes of big-stage-3 stages 8–10 by one level) was **not used**.

**許哭 art:**
- On a 390×844 phone, painted height (ear/head top to paws or box bottom) is **75.3 px** in both the boxed opening pose and standing/climbing poses (target ≥ 70 px). Scale is a shared `CAT_SCALE = 0.92`.
- Ears are smaller, with rounder tips, and sit farther apart on the sides of the head (photo-checked; photos stay in `ref-xuku-private/` and are not in any output).
- Zoom crop of the stage: `notes/story-v1.2/xuku-zoom.png`.

### v1.2.1 results (notes/story-v1.2/final-run-v121.log)
| Suite | Result |
|---|---|
| test.js | 51/51 (40 original + 11 story, including the new energy-table test) |
| sim.js classic | PASS |
| sim.js story (50 seeds, 3 s/action) | see table below; 0 stuck |
| e2e-v1 | 25/25 |
| e2e-ads | 20/20 |
| e2e-feel | 4/4 |
| e2e-story | 10/10 (now also asserts cat height ≥ 70 px on mobile; stage pixel change mobile 1→5 12.5%, 5→10 9.7%, 1→10 16.8%) |

Simulation medians (minutes), 50/50 finished every row:

| Big stage | No ads | With ads |
|---|---:|---:|
| 1 | 12.2 (10.9–13.7) | 13.2 |
| 2 | 21.6 | 22.7 |
| 3 | 58.9 (max 77.7) | 30.5 (was 32.1 in v1.2; same ballpark) |

Stage 1 no-ad median still inside 12–25. Stage 3 no-ad median 58.9 ≤ 60. With-ads stage 3 stays around the previous 32-minute level.

Release: `release/spellbistro-web-v1.2.html` = `release/web/index.html`, **164,898 bytes**, sha256 `adbf4c12290410aa1162a8e29f7ac8b42cfda6b2312ff642aea57c7738e94b2d`; 0 `__SPELLBISTRO__`, 0 external URLs, no images. v1.0 artifacts restored with `notes/story-v1.2/restore-v1.0.sh` (95,568 bytes).

## Earlier v1.2 notes
Spec: docs/gdd-v1.2-escape.md (v1.2 + v1.2.1 §1.1 photo-based cat corrections). v1.1 sources snapshot: notes/v1.1-snapshot-pre-story/.

## Changed / new files
- logic.js: story engine (STORY_DATA menu table 3×10, startStory/setMode, storyMenu/Readiness/Deliver/Ack/Replay/Stuck/Progress); unlockedChains uses the big stage in story mode; 60% spawn bias; side dish; story timers in tick/pause/resume; restore() keeps/sanitises `story`. Classic numbers unchanged.
- story-art.js (new): vector 許哭 (GDD v1.2.1 palette #EBC093/#D29A66/#F7E2C6, eyes #C8893A, nose #E8999B, pads #F2A1A8, ~25% tabby marks, box pose) + 3 rooms (kitchen box stack/window, pantry 3 locks + key shards + rope ladder, cellar 10 runes + door).
- index.html: story layout (stage 36% / 64px menu strip / 52px-cell board with shrunk generator row / icon toolbar), drag/tap delivery to the menu, 5 cat poses + box pose, escape 2.5 s + title card + result card, story menu (replay, language, classic mode), classic → story entry in the almanac, `?mode=classic|story`, dev hooks `story()`, `stageState()`, `storyServe()`, `switchMode()` (stripped in release).
- i18n.js: story strings (zh-TW/en). build.js: inlines story-art.js. sim.js: story simulation (`node sim.js story` runs only it).
- test.js: +10 story tests (original 40 unchanged). e2e/e2e-story.js (new). e2e/browser.js: contexts default to classic mode unless `{storyMode: true}`. e2e/e2e-v1.js: blocked-storage profile opens `?mode=classic`.

## Results (final run: notes/story-v1.2/final-run.log)
| Suite | Result |
|---|---|
| test.js | 50/50 (40 original + 10 story) |
| sim.js classic | PASS (unchanged asserts) |
| sim.js story | stage 1 no ads: 50/50 finish, median 12.2 min (10.9–13.7), 0 stuck; stages 1→3 with ads: 50/50 finish, median 13.2 / 22.7 / 32.1 min; no ads: stage 3 median 176.8 min (energy-bound) |
| e2e-v1 | 25/25 |
| e2e-ads | 20/20 |
| e2e-feel | 4/4 |
| e2e-story | 10/10 (stage pixel change mobile 1→5 6.8%, 5→10 6.2%, 1→10 11.3%) |

Release: release/spellbistro-web-v1.2.html = release/web/index.html, 164,303 bytes, sha256 5e4bbca5c9813a3dceca40ee24221c0da76152e8987f5a7f117084f408205b82; 0 `__SPELLBISTRO__`, 0 external URLs, no images. (build 1.2 all also wrote crazygames/poki v1.2 zips — test-only, not requested.)
test.js rebuilds v1.0 artifacts with current sources; notes/story-v1.2/restore-v1.0.sh restores them (95,568 bytes, matches v1.1 status).

## Interpretations / open points
- Stage 2/3 menus: GDD gives only anchors (64 / 96 Lv.1 at stage 10); curve scaled to GDD time estimates; ✦ dishes kept at Lv.3–5 (altar limit), so stage 3's top dish is D5✦ not D6✦.
- 60% bias: generators are player-picked, so it applies to taps on an off-menu generator (60% become a needed chain).
- ✦ accepts any flavor. Side dish = craving logic, appears after 2 deliveries from stage 6, +5 energy, 90 s.
- Replaying a cleared stage keeps already unlocked chains; no second chest.
- Sim bot is near-optimal (3 s/action); real players will be slower, so stage 1 likely lands mid-target.
- The GDD file currently looks truncated after §1.1 (§2 header followed by §8 text) — implemented from the full earlier version.

## Not verified
Real phones, iOS Safari, actual audio output/vibration, real portal ads; Gamer's visual sign-off of the cat.
Photos in ref-xuku-private/ are reference only: not embedded anywhere; must not be pushed.
