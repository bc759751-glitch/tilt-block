# Spellbistro v1.1 feel upgrade

- Generator taps now show a 220 ms press and rebound. Dishes travel along a 380 or 460 ms arc, then squash and rebound before the landing ring and chain-colored stardust. The board reserves the destination immediately. At most six dishes fly at once, and excess dishes appear directly in their cells. A full board triggers a short generator shake.
- Dragging tracks the pointer with a raised dish and a 35% origin ghost. Valid merge targets get a gold frame. Empty drops snap into place, and invalid drops slide back.
- Merges now show convergence, a pop, a flash, particles, and a floating level label. Merge pitch rises by level, and supported mobile browsers get vibration. Unsealing adds four shards, and new merge bubbles pop in beside the merged dish and float.
- Buttons rebound on release. Delivery animates the dish, check mark, flying coin amount, and rolling counter. Enchanting animates the dish into the altar and back with its flavor aura. Reduced-motion mode uses fades for the new effects.
- The development hooks remain available in `index.html`, with `activeFlights()` added for Playwright. The browser suite samples the live flight path and checks drag alignment, delivery, rapid taps, and reduced motion at 1280×720 and 390×844.

## Build

`node build.js 1.1 web` produced `release/spellbistro-web-v1.1.html` and refreshed `release/web/index.html`. The v1.0 packages and `publish/index.html` match the pre-feel build. The v1.1 standalone file has zero `__SPELLBISTRO__` tokens, zero literal external URLs, and zero external script references.

| Standalone web file | Bytes |
| --- | ---: |
| v1.0 | 95,568 |
| v1.1 | 110,167 |
| Increase | 14,599 |

`logic.js` matches the pre-feel snapshot byte for byte. SHA-256 is `b733fb1829e1bb2102c6e12073323686ebabebe41810485f8b26fbfd669e261f`.

## Verification (re-run on box by Hacker, 2026-12-04 ~19:50 UTC+8)

| Command | Result |
| --- | --- |
| `node test.js` | 40/40 passed |
| `node sim.js` | PASS (3.70x no-ad / 2.12x with-ad, 0 deadlocks) |
| `node e2e/e2e-v1.js` | 25/25 passed |
| `node e2e/e2e-ads.js` | 20/20 passed |
| `node e2e/e2e-feel.js` | 4/4 passed, 9 consecutive runs after test fix |

Test fixes (test only, game unchanged): e2e-feel used `L.create(stamp, 1)` which triggered the offline-reward modal; now `L.create(stamp, stamp)`. It also sometimes seeded a board whose first spawn is Lv.2; now picks a stamp whose first spawn is Lv.1 (same approach as e2e-v1).
Captures: notes/feel-v1.1/{desktop-16x9,mobile}-{flight,landing}.png
