# Feed Fat Coty — offline backup notes

- **Live URL:** https://feed-fat-coty.grok.me/
- **Backup path:** `/workspace/game-backups/feed-fat-coty/`
- **Captured:** Saturday, Nov 14, 2026, 11:11 PM America/New_York
- **Grok App Builder project id** (from the published HTML): `01a0c0bf-5a46-7372-86e9-48e12dc37a3d`
  - The published Final Bite build carries this same project id. That may be a platform quirk or a shared/forked project; it is recorded here as found, not assumed.
- **How to play locally:** from this folder, run `python3 -m http.server` and open `http://127.0.0.1:8000/`. Paths are root-absolute (`/assets/...`, `/sprites/...`), so the server must be started in this directory, not a parent.

## Capture status

- HTML, JS, CSS, images, favicon, PWA icon, and web manifest were saved from the public site.
- Google Fonts (Fredoka 500/600/700 and Nunito 500/700/800) were downloaded as woff2 and wired through `/fonts/fonts.css`. The rewritten `index.html` points at that local sheet. `index.original.html` is the verbatim live HTML.
- **No source maps.** Tried `/assets/index-B3Zw3Vin.js.map`, `/assets/routes-RAQbOpAo.js.map`, and `/assets/styles-Cm19nz0V.css.map` (all HTTP 404). The bundles have no `sourceMappingURL` comment. No `src-from-maps/` directory was created.
- **No audio files.** Sound is synthesized at runtime with the Web Audio API (oscillators + noise buffers).
- **Local test (this capture):** served with `python3 -m http.server` equivalent, every referenced local asset returned HTTP 200, and headless Chrome loaded the title screen with a painted canvas, no console errors, and no on-screen load error. Gameplay art (diner background, Coty, food tray) rendered.

## Online-only pieces

- `https://grok.com/grok-app-builder/extensions.js` (project id above). This is the “Created with Grok / Remix” badge and App Builder chrome. It is left pointing at grok.com. Offline, the request fails and the badge will be missing; the game itself does not depend on it.
- Framework plumbing in `assets/index-B3Zw3Vin.js` mentions `/_serverFn/` (TanStack Start / Grok server functions) and allows `grok.com` / `localhost` origins. The game route module does not call those endpoints. Gameplay and scoring work offline.
- Best score is stored in `localStorage` under `feed-fat-coty-v2`.

## File list

| File | Size | Bytes |
|---|---:|---:|
| `__grok/icon-180.png` | 2.1 KiB | 2,100 |
| `__grok/manifest.webmanifest` | 308 B | 308 |
| `assets/index-B3Zw3Vin.js` | 391.8 KiB | 401,236 |
| `assets/routes-RAQbOpAo.js` | 29.1 KiB | 29,796 |
| `assets/styles-Cm19nz0V.css` | 25.3 KiB | 25,917 |
| `favicon.svg` | 814 B | 814 |
| `fonts/1590d3ec-X7n64b87HvSqjb_WIi2yDCRwoQ_k7367_DWs89XyHw.woff2` | 8.6 KiB | 8,852 |
| `fonts/18bbd1b5-X7n64b87HvSqjb_WIi2yDCRwoQ_k7367_DWg89XyHw.woff2` | 4.5 KiB | 4,576 |
| `fonts/4857e6a1-XRXV3I6Li01BKofIOuaBXso.woff2` | 12.8 KiB | 13,096 |
| `fonts/5465e622-XRXV3I6Li01BKofIMeaBXso.woff2` | 20.3 KiB | 20,776 |
| `fonts/7d961a66-XRXV3I6Li01BKofIOOaBXso.woff2` | 28.2 KiB | 28,928 |
| `fonts/9abf3bd2-XRXV3I6Li01BKofIO-aBXso.woff2` | 34.8 KiB | 35,588 |
| `fonts/a4a694ae-X7n64b87HvSqjb_WIi2yDCRwoQ_k7367_DWu89U.woff2` | 29.0 KiB | 29,732 |
| `fonts/ff573f56-XRXV3I6Li01BKofINeaB.woff2` | 38.2 KiB | 39,128 |
| `fonts/fonts.css` | 8.5 KiB | 8,730 |
| `index.html` | 5.3 KiB | 5,388 |
| `index.original.html` | 5.6 KiB | 5,688 |
| `og.jpg` | 251.1 KiB | 257,129 |
| `sprites/coty-eat.png` | 2.16 MiB | 2,260,321 |
| `sprites/coty-fat.png` | 2.17 MiB | 2,280,013 |
| `sprites/coty-huge.png` | 2.29 MiB | 2,405,324 |
| `sprites/coty-idle.png` | 2.04 MiB | 2,144,299 |
| `sprites/coty-sick.png` | 2.19 MiB | 2,300,486 |
| `sprites/coty-vomit.png` | 2.14 MiB | 2,247,157 |
| `sprites/food-1.png` | 70.2 KiB | 71,874 |
| `sprites/food-10.png` | 57.7 KiB | 59,117 |
| `sprites/food-11.png` | 65.9 KiB | 67,497 |
| `sprites/food-12.png` | 43.8 KiB | 44,843 |
| `sprites/food-13.png` | 62.1 KiB | 63,633 |
| `sprites/food-14.png` | 60.7 KiB | 62,136 |
| `sprites/food-15.png` | 68.3 KiB | 69,945 |
| `sprites/food-16.png` | 70.4 KiB | 72,126 |
| `sprites/food-2.png` | 59.6 KiB | 61,045 |
| `sprites/food-3.png` | 59.3 KiB | 60,699 |
| `sprites/food-4.png` | 62.9 KiB | 64,410 |
| `sprites/food-5.png` | 61.1 KiB | 62,586 |
| `sprites/food-6.png` | 42.8 KiB | 43,869 |
| `sprites/food-7.png` | 42.2 KiB | 43,197 |
| `sprites/food-8.png` | 45.9 KiB | 47,011 |
| `sprites/food-9.png` | 55.0 KiB | 56,369 |
| `sprites/fx-1.png` | 29.0 KiB | 29,693 |
| `sprites/fx-2.png` | 68.0 KiB | 69,683 |
| `sprites/fx-3.png` | 74.6 KiB | 76,345 |
| `sprites/fx-4.png` | 28.6 KiB | 29,242 |
| `sprites/tesla-diner.jpg` | 551.4 KiB | 564,630 |
| `x-banner.jpg` | 46.3 KiB | 47,401 |
| **Total (46 files)** | **15.57 MiB** | **16,322,733** |

Coty pose sprites are large (~2.0–2.3 MiB, ~1152×1427–1472 PNG). Food sprites are ~125–229 px; the diner backdrop `sprites/tesla-diner.jpg` is 1792×1008.

## Code read (from `assets/routes-RAQbOpAo.js`)

The app is a React SSR shell (TanStack Router) with a canvas 2D game. `requestAnimationFrame` drives `Game.frame` → `update(dt)` + `draw()`, with dt clamped to 0.1s (`p = 0.1`).

### Loop and phases

Phases: `boot` → `start` (assets loaded, waiting for first pointer) → `playing` → `sick` (1.25s) → `vomiting` (2.15s) → `toofull` (1.55s, awards the round) → `playing` again via `resetRound()`.

`start()` binds pointer events, calls `load()`, and starts the rAF loop. The first pointer down calls `begin()`, which unlocks audio and enters `playing`.

### Mechanics

- Drag a snack to Coty’s mouth (drop within 1.65× the mouth radius). The food then “flies” in and `swallow()` runs.
- Only the **craving** snack scores a combo. A correct feed adds combo, awards `25 * min(combo, 8)` points, plus 50 if combo ≥ 4. A wrong snack scores 5, resets combo, and shows “not that” / “combo bust”.
- The craving window starts at **5.6s** and tightens each round: `max(3.05, 5.6 - (rounds - 1) * 0.32)`. If the timer hits zero, combo resets (“cooled off”) and a new craving is picked. The HUD “HE WANTS” bar is `comboTime / comboMax`.
- A round ends after **10 bites** (`bitesNeeded = 10`, not raised later). Then the sick → vomit → too-full sequence plays. Round bonus is `bestCombo * 30`, plus **150** for a perfect round (no misses). `baseFat` increases by 0.16 each round (Coty stays visually fatter). Foods reshuffle.
- Poses: `idle`, `fat` (displayFat > 0.4), `huge` (> 0.78), `eat` (mouth open), `sick`, `vomit`.

### Foods (16)

| id | label | sprite |
|---|---|---|
| burger | Cheeseburger | `/sprites/food-1.png` |
| pizza | Pizza | `/sprites/food-2.png` |
| taco | Taco | `/sprites/food-3.png` |
| donut | Donut | `/sprites/food-4.png` |
| fries | Fries | `/sprites/food-5.png` |
| soda | Soda | `/sprites/food-6.png` |
| ice-cream | Ice cream | `/sprites/food-7.png` |
| chicken | Fried chicken | `/sprites/food-8.png` |
| hotdog | Hot dog | `/sprites/food-9.png` |
| cake | Cake | `/sprites/food-10.png` |
| chips | Chips | `/sprites/food-11.png` |
| milkshake | Milkshake | `/sprites/food-12.png` |
| burrito | Burrito | `/sprites/food-13.png` |
| cookie | Cookie | `/sprites/food-14.png` |
| pretzel | Pretzel | `/sprites/food-15.png` |
| onion-rings | Onion rings | `/sprites/food-16.png` |

Plus FX sprites `fx-1`…`fx-4` and Coty poses `coty-{idle,eat,fat,huge,sick,vomit}.png?v=4`. The diner background is `/sprites/tesla-diner.jpg?v=1`.

## “Could not load the diner”

**Where it is set:** `Game.load()` in `assets/routes-RAQbOpAo.js`. The `catch` of the big `Promise.all` of image loads does:

```js
this.loadError = e instanceof Error ? e.message : `Could not load the diner`
```

The HUD then renders `loadError` in a centered overlay (`n.loadError && … children: n.loadError`).

**What actually throws:** helper `v(src)` creates an `Image`, and `onerror` rejects with `Error("Failed to load " + src)`. `load()` waits on diner + 6 Coty poses + 16 foods + 4 FX images. If **any** of those 27 files fail, the catch runs.

**What you would see:**

- If a specific image 404s or is blocked, the overlay text is `Failed to load /sprites/…` (the real `Error.message`), **not** the diner phrase.
- `Could not load the diner` is only the fallback when the rejection is not an `Error` instance. It is also the comment-level name for “the boot-time art pack failed.”

**Best guess at why this exists / when it would fire:** the live files all exist and loaded cleanly in this backup (diner 1792×1008, poses ~2 MiB each). The most likely real-world triggers are a missing or not-yet-uploaded sprite during publish, a path typo, or a browser/`onerror` on one of the six very large Coty PNGs (about 13.6 MiB together). There is no load timeout in this game (unlike Final Bite). A CORS problem is unlikely on the same origin. In this local backup, `loadError` was null and the diner painted.

---

*Backup is the published, minified build — not the Grok App Builder editable source.*
