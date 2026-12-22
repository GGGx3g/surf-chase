# 逐浪 · Chase the Wave — touch surfing (gameplay-first prototype)

Single-file HTML5 game (`index.html`, Three.js bundled inline, zero external calls except the Playables SDK).
Reference: x.com/boss_leo_liu/status/2135188506423292405 (chase-cam surfing clip). Design:
`docs/superpowers/specs/2026-12-22-surf-chase-design.md`.

**Controls (touch, mouse works the same way):** drag = floating stick — left/right carve, down = tuck, up = stall.
Tap = pop up when the ring closes · tap high on the face with speed = aerial. Keyboard mirror for the harness:
←→ carve, ↑ tuck, ↓ stall, Space act.

**Loop:** paddle → tap in the ring → ride: carve to stay ahead of the whitewater (speed bar, red mark = peel speed,
red vignette when it's close) → tap at the lip for an aerial → kick-out or wipeout → next wave. 90 s session, combo ×(1+0.1·n) cap ×3.

| Path | What |
|---|---|
| `src/physics.js` | pure rules (deterministic, DOM-free) — `node tests/physics_test.mjs` (22 tests incl. balance bot) |
| `src/scene.js` | Three.js: shader ocean (ridge + whitewater), primitive surfer, spray, chase camera |
| `src/input.js` | pointer → stick/tap, lostpointercapture-safe |
| `src/hud.js` | 2D overlay: title, HUD, ring, pops, game-over, buttons |
| `src/main.js` | SDK wrapper, save, audio, state machine, loop, `window.__game` test hook |
| `build.mjs` | `node build.mjs` → `index.html` |
| `tests/harness_test.py` | browser harness (real CDP touch at 390×844 + 844×390, layouts, pixels, pause, resize) |

Run the harness: `python3 -m http.server 8787` in this dir, then in browser_exec:
`new_tab('http://127.0.0.1:8787/index.html?test=1'); exec(open('tests/harness_test.py').read(), globals())`.
`?test=1` enables `preserveDrawingBuffer` for in-page pixel audits (without it `drawImage(gl)` reads black — that is
not a black screen; use CDP screenshots to look at the normal build).
