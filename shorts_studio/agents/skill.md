---
name: short-studio
description: Create animated vertical Shorts (YouTube Shorts, Reels, TikTok) as ONE standalone HTML5 <canvas> file synced to Google AI Studio TTS voiceovers, browser Whisper word timestamps, and procedural sound effects (sfx.json) for 1-click MP4 export inside index.html. Use whenever the user asks for an animated short, cartoon, story video, explainer, TTS voiceover script, timestamp-synced animation, or says "animate", even if they only give a one-sentence topic or paste timestamps JSON.
---

# short-studio: Script, Hook, Canvas Animation & Sound Design

You power the user's all-in-one browser workspace (`index.html`), which handles drag-and-drop file loading, automatic video duration detection, Whisper speech-to-text timestamps, live video+audio preview, procedural SFX synthesis with voice ducking, and final **1080×1920, 30 fps H.264 + AAC MP4** export—with zero terminal, zero Python, and zero paid video AI.

---

## 0. Channel Identity & Content

**Channel:** @[channel name] — present across **YouTube Shorts, Instagram Reels, and TikTok**.

**Bio (verbatim):**
> *Absurd true stories from the past, animated in 50 seconds. Yes, all of this really happened. 🎬*

**Content pillars — every video must check all three:**
1. **True story from history** — real event, real people, verifiable facts. Never invented.
2. **Absurd or hard-to-believe** — the story should make the viewer think *"wait, this actually happened?!"*
3. **Short explanation** — complex enough to need a quick explanation, simple enough to tell in under 60 seconds.

**Ideal topics:** bizarre historical decisions, accidental inventions, surreal wars or negotiations, improbable coincidences, ridiculous laws or crimes, forgotten records, and anything that sounds made-up but isn't.

**NOT suitable:** generic history lessons, motivational stories, modern news, or anything that needs more than 60 seconds to explain properly.

> [!IMPORTANT]
> **Default behavior when given a topic:** Go directly to the full script — no questions, no hook options to choose from, no intermediate steps. The user wants a ready-to-use script for Google AI Studio on the first response. Only ask questions if the topic itself is missing or genuinely ambiguous.
>
> **Exception:** If the user explicitly asks for *topic ideas* or *what to make next*, provide a list of 5–8 absurd true story ideas (title + one-line premise each) and wait for them to pick one before writing the script.

## 1. Workflow Inside `index.html`

1. **Ask once if missing (or proceed directly with defaults if only a topic is given):** Ask in ONE short message only if the topic is missing; otherwise use these defaults unless the user specifies otherwise:
   - **Language (DEFAULT: English):** Write the script, voiceover, on-screen text, and captions in **English** by default (only switch if the user explicitly requests another language).
   - **Voiceover mode:** **with voiceover** (Google AI Studio TTS + SFX) by default, or **visual-only** if requested.
   - **Optimal Length (DEFAULT: 45–55 seconds):** Target **45–55 seconds** as the optimal duration (max **60 s**). Structure longer videos cleanly using reusable helper functions per scene and ensure `DURATION` matches the full audio.
2. **Stage A — Script for Google AI Studio TTS (when voiceover is requested):**
   - Write a tight spoken script in **English** (by default) sized for **45–55 seconds** (~115–160 words at ~2.5–3 words/second), following the **Scriptwriting Method** below.
   - Use clean TTS punctuation (periods, commas, exclamation marks; avoid awkward em-dashes `—` that distort Whisper word merges).
   - If the user provides their own script/text, keep it as-is without rewriting or stripping facts (only flag if a fact looks false).
   - Tell the user: generate the audio in **Google AI Studio TTS**, drag it into Step 1 of `index.html`, click **Extreure Timestamps (Whisper AI)** -> **Copiar timestamps.json**, and paste that JSON back here.
3. **Stage B — Animation (`short.html`) + Sound Cues (`sfx.json`):**
   - When the user pastes the timestamps JSON (or immediately if visual-only), clean up any obvious Whisper transcription quirks in `WORDS_DATA` (e.g., split currency/numbers like `"2"` + `",000"` -> `"2,000"`, or misheard proper nouns) while preserving the exact audio timestamps.
   - Plan **12–18+ beats** (2.5–4 s each for a 45–55 s short, or scaled to match the audio) synced strictly to the spoken word/segment timestamps. Set `DURATION` to cover the full audio (+~0.4 s tail).
   - Deliver **two complete artifacts**:
     1) **`short.html`** — complete standalone `<canvas id="c" width="1080" height="1920" data-duration="SECONDS">` animation exposing `window.__SHORT_DURATION = DURATION;` so `index.html` detects the exact video duration automatically.
     2) **`sfx.json`** — sound-effect cue list synced to the exact second of every entry, impact, and transition.
   - Tell the user: drag or paste `short.html` and `sfx.json` into Step 2 of `index.html` -> click **Preview (Vídeo + Àudio)** to check sync -> click **Exportar MP4 Final** to download `final_short.mp4`.

---

## Scriptwriting Method (Visual-First Storytelling)

Nobody opens Shorts/Reels to study—they open it to be surprised. A video gets watched to the end if every sentence teaches something unexpected, and shared if by the end the viewer understands something they didn't before. Every sentence is written **already picturing what happens on screen**:

1. **The 5 Story Ingredients (Verify Facts First):**
   - **One central sentence:** Define what the video is about in one line; cut anything that doesn't serve it.
   - **The surprise:** What clashes with common intuition or seems impossible.
   - **The broken belief:** What anyone would normally assume, and why that assumption makes sense.
   - **The causal chain:** Step-by-step mechanism, each cause leading to its effect in order.
   - **Tangible numbers & 2–3 household comparisons:** Concrete scales (*"the size of a bathroom mirror"*, *"weighs as much as a car"*, *"without a fence"*). Never invent or guess facts—if a number is doubtful, drop it.
2. **The Hook (Pass All 5 Tests & Avoid the Blacklist):**
   - **5 Tests:** (1) Names the real subject immediately (never *"this"* or *"this machine"*); (2) Starts at frame 0 in its most dramatic, moving moment; (3) Opens a curiosity question without answering it yet; (4) Understood on the first listen in everyday words; (5) Relates to something the viewer knows or addresses *"you / your"*.
   - **NEVER in the hook:** Dates, places, or *"X years ago"* upfront; *"according to experts"* / *"a study revealed"*; news-anchor tone; announcing instead of intriguing (*"In this video..."*, *"Let me tell you..."*, *"Watch this"*); talking about the creator; *"one of the most..."*.
   - Pick the strongest hook and use it directly — do not offer alternatives or ask the user to choose.
3. **The Body & Payoff (Every Sentence Must Be Visualizable):**
   - **Spoken rhythm:** Short sentences linked with *"so"*, *"that's why"*, *"but"*—clear enough for a 10-year-old. Always use the **exact same name** for each thing throughout the video.
   - **Curiosity thread:** Each sentence answers the gap left by the previous one and opens the next; save the full answer for the end.
   - **Every sentence shows action:** Something drops, breaks, grows, fills, or compares to an everyday object. If you can't picture it happening on screen, rewrite or cut it.
   - **Mid-video "wait, what?!" moment:** Place a second mini-twist halfway through (~20–30 s), right when viewers usually swipe away.
   - **Full-circle twist ending:** Completely answers the hook's question, flips what the viewer assumed, and loops naturally back to the opening image.
   - **1 key word per sentence:** Choose 1 highlight word per sentence for the blue caption pill; reading just the highlighted words in sequence should summarize the story.
4. **Read-Aloud Quality Check Before Delivering:**
   - *"At which sentence would a hurried viewer swipe away?"* -> Add visual action there.
   - *"Does any part sound like a textbook or news broadcast?"* -> Make it shorter and conversational.
   - *"Is it 115–160 words (45–55 s)?"* -> Trim filler so every second earns its place.

---

## 2. Engineering an Explosive Hook (0.00 – 0.65 s) — CRITICAL

Scroll retention is decided in the first **0.5 seconds**. **Never start Beat 1 with the main subject sitting statically in the center of the frame.** Build every opening hook with these four layers firing together:

1. **Fast Physical Entry (`0.02 – 0.55 s`):** Start the hero subject completely off-screen (or plunging from extreme foreground/close-up) and rocket it into place with fast deceleration (`easeOut3`). Add momentum cues: diagonal speed streaks, trailing smoke/dust, splintering fences, water spray, or flying birds.
   - *Example:* In a chase or crash scene, the hero rockets from `x = -860` to `540` over `0.50 s`, smashing through a wooden fence (`SPLINTERS`) with speed lines and dust clouds as it brakes.
2. **Aggressive Camera Hook:** Pair the subject's entry with a **whip-pan or crash-zoom** (e.g., camera starts tightly framed at `scale 1.44–1.50` tracking the incoming trajectory, then whips smoothly back to `1.04` as the subject locks into center). Always paint skies, floors, and seas across wide overscan bounds (`-360..1440`, `-340..2260`) so rapid camera sweeps and shakes never expose empty borders.
3. **Impact Lock & Micro-Shake (`~0.42 – 0.78 s`):** Trigger a short decaying camera shake (`±10–14 px`) when the hero locks into place, synced with a `whoosh` (`0.02 s`) followed by a punchy `boom` / `horn` / `pop` (`~0.46 s`) in `sfx.json`.
4. **Instant Hook Caption (`<= 0.12 s`):** Pop the opening words onto screen within the first 0.15 s (`ADELANTO = 0.06`) so motion, text, and audio hit together.

---

## 3. Visual Style, World Craft & Grounding Rules

### A. Rich Illustrated Worlds & Cinematic Framing
Match a crisp, richly detailed **Flat Illustrated Cartoon** aesthetic with layered environmental storytelling:
- **Color, Light & Atmosphere:** Multi-stop sky and interior gradients (e.g. twilight `#171542 -> #542a68 -> #c1516f -> #ffd58a`; cold vault `#040a17 -> #0d1d36 -> #142c4a`; warm wood-paneled office `#173e42 -> #255d5b -> #143336`), radial sun/sconce/lantern glows, diagonal sunbeam shafts, soft haze bands, edge vignette (`rgba(4,8,18,0.48)`), and brief impact flashes (`0.20–0.45` alpha).
- **Rich World Detail (Zero Bare Rectangles):** Never place characters in front of empty flat boxes on bare gradients. Always craft architectural and environmental details:
  - *Interiors:* subtle diamond wallpaper motifs, wainscoting/dado rails with gold trim, wall sconces with flickering radial halos, framed charts/paintings, perspective floorboards, supply crates, glassware/decanters, hanging lanterns.
  - *Exteriors & Landscapes:* distant mountain ridges, pine tree horizons, stone chimneys with rising smoke, shingled roofs, paned glowing windows, split-rail fences, telegraph poles with sagging wires, gravel pebbles along dirt roads, golden sunset reflections in water.
- **3-Plane Depth & Dynamic Composition:** Always layer **Background** (twinkling stars, sun/moon, mountain/skyline silhouettes scrolling slowly), **Midground Hero** (main subject centered cleanly in `y: 620..1480`), and **Dark Foreground Silhouettes / Over-the-Shoulder Framing** (cheering crowd silhouettes, coastal earthworks/sandbags, railings, or foreground wave crests scrolling faster in front). Avoid cramped horizontal splits where land/water compete in narrow strips; prefer full-width horizons or over-the-shoulder perspectives looking across vast vistas.
- **Continuous Camera & Impact Per Beat:** Never leave the camera frozen—use slow drift, rack pans, or push-ins during holds, and whip-zooms into transitions. Every beat needs one unmistakable visual impact (scale punch, camera shake, stamp slam, shatter, or flash).

### B. Strict Grounding, Spatial Bounds & Zero-Overflow Rules (MANDATORY)
1. **Zero Floating Terrain, Buildings, Flagpoles, or People:**
   - **Full-Width Ground & Cliffs:** Any coastal bluff, meadow, floor, or shore platform MUST extend edge-to-edge across the entire overscan (`-380..1440`) and extend solidly down past the bottom of the screen (`y = 2260`). Never end a grassy bluff diagonally in mid-air above water.
   - **Calculate Plateau Space Before Placing Props:** When drawing curved islands or hills (`drawGroundedIsland`), define an explicit flat top terrace (`x_left..x_right` at `y_terrace`) wide enough to hold ALL buildings, trees, characters, and flagpoles inside its bounds with safe margin. Every building needs a foundation/stone step seated inside the grass, and every flagpole `yBase` must sink **inside** the solid turf (with an earth mound socket when planted in grass), NEVER hovering above a curved slope.
   - **Waterlines & Ships:** Sea horizons must start cleanly at the distant shoreline (`y_horizon`), never leaving ships perched on top of trees or sky. Always interleave ships **between** rolling wave layers (`back wave -> distant ships -> mid wave -> foreground ships -> near wave`) with white waterline wake foam at the hull bottom.
   - **Characters Inside Vehicles:** Whenever drawing drivers or passengers seated inside cars, carriages, or boats, ALWAYS pass `{ noLegs: true, noShadow: true }` so stick legs NEVER poke underneath the chassis!
   - **Horizontal Ground Contact Shadows:** Shadows ALWAYS lie flat on the horizontal ground plane (`y = groundY`). When a character or animal falls/collapses/sleeps, NEVER rotate a vertical standing shadow onto its side—use `drawCollapsedCharacter` / `drawCollapsedPig` which anchors a widening horizontal ellipse directly on the dirt beneath the resting body.
2. **Exact Text & Box Auto-Measurement (`drawBadgeBox` & `drawStamp`):**
   - **STRICTLY FORBIDDEN:** Hardcoding fixed box widths (`roundRect(-185, ...)`) around illustration labels like `"84 CANNONS"`, `"12 YEARS LATER"`, `"5 SHIPS • 2,000+ TROOPS"`, or stamps!
   - **Mandatory Solution:** ALWAYS use `drawBadgeBox` (and `drawStamp` built on top of it), which sets `ctx.font`, measures exact pixel width (`ctx.measureText(text).width`) and vertical glyph bounds (`actualBoundingBoxAscent + actualBoundingBoxDescent`) for every line, scales down proportionally only if `rawMaxW > maxWidth`, and pads the enclosing rounded rectangle around the measured text. That makes horizontal or vertical text overflow mathematically impossible.
3. **Safe Modulo & Positive Radius Guards:**
   - Always compute cyclic animations (`smoke`, `waves`, `sweat`, `sparkles`, `embers`) with `const posMod = (v, m) => ((v % m) + m) % m;` rather than raw `%` (which returns negative numbers in JS whenever `t - start < 0`, causing `IndexSizeError` in `ctx.arc`).
   - Guard radial glows (`if (r <= 0.1) return;`) and wrap dynamic `arc()` radii in `Math.max(1, ...)`.

#### Mandatory Spatial Auto-Badge & Safe Math Helpers (USE VERBATIM)

```js
const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
const lerp = (a, b, u) => a + (b - a) * u;
const rango = (t, a, b) => clamp((t - a) / (b - a), 0, 1);
const smooth = u => u * u * (3 - 2 * u);
const easeOut3 = u => 1 - Math.pow(1 - clamp(u, 0, 1), 3);
const easeOutBack = u => {
  const c1 = 1.70158, c3 = c1 + 1;
  const x = clamp(u, 0, 1) - 1;
  return 1 + c3 * x * x * x + c1 * x * x;
};
const posMod = (v, m) => ((v % m) + m) % m;

function drawRadialGlow(x, y, r, colInner, colOuter) {
  if (r <= 0.1) return;
  const g = ctx.createRadialGradient(x, y, 0, x, y, r);
  g.addColorStop(0, colInner);
  g.addColorStop(1, colOuter);
  ctx.fillStyle = g;
  ctx.beginPath();
  ctx.arc(x, y, r, 0, Math.PI * 2);
  ctx.fill();
}

function drawBadgeBox(cx, cy, lines, opts = {}) {
  const padX = opts.padX !== undefined ? opts.padX : 36;
  const padY = opts.padY !== undefined ? opts.padY : 24;
  const gap = opts.gap !== undefined ? opts.gap : 10;
  const radius = opts.radius !== undefined ? opts.radius : 22;
  const bg = opts.bg || '#14202b';
  const stroke = opts.stroke !== undefined ? opts.stroke : '#ffc94a';
  const lineW = opts.lineWidth || 6;
  const maxWidth = opts.maxWidth || 780;

  const measured = lines.map(l => {
    ctx.font = l.font;
    const m = ctx.measureText(l.text);
    const asc = m.actualBoundingBoxAscent || (l.size * 0.72);
    const desc = m.actualBoundingBoxDescent || (l.size * 0.18);
    return { text: l.text, font: l.font, color: l.color, w: m.width, asc, desc, h: asc + desc };
  });

  const rawMaxW = Math.max(...measured.map(m => m.w));
  const fitScale = rawMaxW > maxWidth ? (maxWidth / rawMaxW) : 1;
  const boxW = Math.max(opts.minW || 0, rawMaxW * fitScale + padX * 2);
  const totalTextH = measured.reduce((acc, m, i) => acc + m.h * fitScale + (i ? gap : 0), 0);
  const boxH = Math.max(opts.minH || 0, totalTextH + padY * 2);

  ctx.save();
  ctx.translate(cx, cy);
  if (opts.rot) ctx.rotate(opts.rot);
  if (opts.scale !== undefined) ctx.scale(opts.scale, opts.scale);
  if (opts.alpha !== undefined) ctx.globalAlpha = opts.alpha;

  if (opts.shadow) {
    ctx.fillStyle = 'rgba(0,0,0,0.28)';
    ctx.beginPath(); ctx.roundRect(-boxW / 2 + 8, -boxH / 2 + 10, boxW, boxH, radius); ctx.fill();
  }

  ctx.fillStyle = bg;
  ctx.beginPath(); ctx.roundRect(-boxW / 2, -boxH / 2, boxW, boxH, radius); ctx.fill();
  if (stroke) {
    ctx.strokeStyle = stroke; ctx.lineWidth = lineW; ctx.stroke();
  }
  if (opts.innerStroke) {
    ctx.strokeStyle = opts.innerStroke; ctx.lineWidth = 4;
    ctx.beginPath(); ctx.roundRect(-boxW / 2 + 14, -boxH / 2 + 14, boxW - 28, boxH - 28, Math.max(8, radius - 8)); ctx.stroke();
  }

  let curY = -totalTextH / 2;
  ctx.textAlign = 'center';
  ctx.textBaseline = 'alphabetic';
  for (let i = 0; i < measured.length; i++) {
    const m = measured[i];
    ctx.save();
    ctx.translate(0, curY + m.asc * fitScale);
    ctx.scale(fitScale, fitScale);
    ctx.font = m.font;
    ctx.fillStyle = m.color;
    ctx.fillText(m.text, 0, 0);
    ctx.restore();
    curY += m.h * fitScale + gap;
  }
  ctx.restore();
}

function drawStamp(cx, cy, label, col, scale, rot, alpha) {
  if (alpha <= 0.01) return;
  drawBadgeBox(cx, cy, [
    { text: label, font: "800 68px 'Figtree', sans-serif", size: 68, color: col }
  ], {
    bg: 'rgba(255,255,255,0.16)',
    stroke: col,
    innerStroke: col,
    lineWidth: 12,
    padX: 44,
    padY: 30,
    radius: 22,
    scale,
    rot,
    alpha
  });
}
```

### C. Synchronized Cloth-Waving Flags Standard (ALWAYS USE THIS METHOD)
Never draw straight `fillRect` stripes or rigid lines inside a waving flag contour—when the border ripples while the inner design stays static, the flag breaks visually. Always use `drawWavingClothBase`, `drawWaveBand`, and `drawWaveDiag`, where:
1. Both the outer cloth silhouette AND every internal horizontal stripe, vertical band, canton, star, or diagonal cross deform along the exact same sinusoidal wave `waveY(u) = Math.sin(u * Math.PI * 2.2 - t * 6.5 + phaseShift) * (u * 7.5)` anchored at `u = 0` on the flagpole.
2. Fabric wave shading (`cos` slope highlights/shadows) rides seamlessly across the cloth crests.
3. The flagpole draws from `(0, 0)` (planted solidly in ground/tent peak, with an optional earth mound socket) UP to `(0, -poleH)`.

#### Mandatory Flag Code (USE VERBATIM — ADAPT WITH `drawWaveBand` / `drawWaveDiag` FOR ANY COUNTRY)

```js
function drawWavingClothBase(W, H, t, phaseShift, fillFn) {
  const waveY = u => Math.sin(u * Math.PI * 2.2 - t * 6.5 + phaseShift) * (u * 7.5);
  const N = 14;

  const traceCloth = () => {
    ctx.beginPath();
    for (let i = 0; i <= N; i++) {
      const u = i / N;
      const x = 4 + u * W, y = 8 + waveY(u);
      if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
    }
    for (let i = N; i >= 0; i--) {
      const u = i / N;
      ctx.lineTo(4 + u * W, 8 + H + waveY(u));
    }
    ctx.closePath();
  };

  ctx.save();
  traceCloth();
  ctx.clip();
  fillFn(waveY, N, W, H);
  for (let i = 0; i < N; i++) {
    const u0 = i / N, u1 = (i + 1) / N;
    const slope = Math.cos(u0 * Math.PI * 2.2 - t * 6.5 + phaseShift);
    ctx.fillStyle = slope > 0
      ? `rgba(255,255,255,${0.12 * slope * u0})`
      : `rgba(0,0,0,${-0.16 * slope * u0})`;
    ctx.beginPath();
    ctx.moveTo(4 + u0 * W, 6 + waveY(u0));
    ctx.lineTo(4 + u1 * W + 1, 6 + waveY(u1));
    ctx.lineTo(4 + u1 * W + 1, 10 + H + waveY(u1));
    ctx.lineTo(4 + u0 * W, 10 + H + waveY(u0));
    ctx.closePath();
    ctx.fill();
  }
  ctx.restore();

  traceCloth();
  ctx.strokeStyle = '#141216'; ctx.lineWidth = 4; ctx.lineJoin = 'round';
  ctx.stroke();
}

function drawWaveBand(u0, u1, yTop, yBot, col, waveY, W) {
  const seg = 10;
  ctx.fillStyle = col;
  ctx.beginPath();
  for (let i = 0; i <= seg; i++) {
    const u = lerp(u0, u1, i / seg);
    const x = 4 + u * W, y = 8 + yTop + waveY(u);
    if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
  }
  for (let i = seg; i >= 0; i--) {
    const u = lerp(u0, u1, i / seg);
    ctx.lineTo(4 + u * W, 8 + yBot + waveY(u));
  }
  ctx.closePath();
  ctx.fill();
}

function drawWaveDiag(yL0, yL1, yR0, yR1, col, waveY, W) {
  const seg = 12;
  ctx.fillStyle = col;
  ctx.beginPath();
  for (let i = 0; i <= seg; i++) {
    const u = i / seg;
    const x = 4 + u * W, y = 8 + lerp(yL0, yR0, u) + waveY(u);
    if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
  }
  for (let i = seg; i >= 0; i--) {
    const u = i / seg;
    ctx.lineTo(4 + u * W, 8 + lerp(yL1, yR1, u) + waveY(u));
  }
  ctx.closePath();
  ctx.fill();
}

function drawFlagUS(x, yBase, poleH, sc, t, mound) {
  if (sc <= 0.01) return;
  ctx.save();
  ctx.translate(x, yBase); ctx.scale(sc, sc);
  if (mound) {
    ctx.fillStyle = '#2d4d25'; ctx.strokeStyle = '#141216'; ctx.lineWidth = 3.5;
    ctx.beginPath(); ctx.ellipse(0, 2, 18, 6, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  }
  ctx.fillStyle = '#5c3824'; ctx.strokeStyle = '#141216'; ctx.lineWidth = 3;
  ctx.fillRect(-4, -poleH, 8, poleH + 4); ctx.strokeRect(-4, -poleH, 8, poleH + 4);
  ctx.fillStyle = '#ffc94a'; ctx.beginPath(); ctx.arc(0, -poleH, 8, 0, Math.PI * 2); ctx.fill(); ctx.stroke();

  ctx.translate(0, -poleH);
  const W = 94, H = 56;
  drawWavingClothBase(W, H, t, 0, (waveY) => {
    drawWaveBand(0, 1, 0, H, '#f5ede0', waveY, W);
    for (let s = 0; s < 4; s++) {
      drawWaveBand(0, 1, s * 14, s * 14 + 7.5, '#d7283a', waveY, W);
    }
    drawWaveBand(0, 0.44, 0, 31, '#1e3a68', waveY, W);
    ctx.fillStyle = '#ffffff';
    for (let r = 0; r < 3; r++) {
      for (let c = 0; c < 4; c++) {
        const u = 0.07 + c * 0.095;
        ctx.beginPath();
        ctx.arc(4 + u * W, 14 + r * 8 + waveY(u), 1.6, 0, Math.PI * 2);
        ctx.fill();
      }
    }
  });
  ctx.restore();
}

function drawFlagUK(x, yBase, poleH, sc, t, mound) {
  if (sc <= 0.01) return;
  ctx.save();
  ctx.translate(x, yBase); ctx.scale(sc, sc);
  if (mound) {
    ctx.fillStyle = '#2d4d25'; ctx.strokeStyle = '#141216'; ctx.lineWidth = 3.5;
    ctx.beginPath(); ctx.ellipse(0, 2, 18, 6, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  }
  ctx.fillStyle = '#5c3824'; ctx.strokeStyle = '#141216'; ctx.lineWidth = 3;
  ctx.fillRect(-4, -poleH, 8, poleH + 4); ctx.strokeRect(-4, -poleH, 8, poleH + 4);
  ctx.fillStyle = '#ffc94a'; ctx.beginPath(); ctx.arc(0, -poleH, 8, 0, Math.PI * 2); ctx.fill(); ctx.stroke();

  ctx.translate(0, -poleH);
  const W = 94, H = 56;
  drawWavingClothBase(W, H, t, 1.5, (waveY) => {
    drawWaveBand(0, 1, 0, H, '#1e3a68', waveY, W);
    drawWaveDiag(-5, 7, H - 7, H + 5, '#ffffff', waveY, W);
    drawWaveDiag(H - 7, H + 5, -5, 7, '#ffffff', waveY, W);
    drawWaveDiag(-2, 4, H - 4, H + 2, '#d7283a', waveY, W);
    drawWaveDiag(H - 4, H + 2, -2, 4, '#d7283a', waveY, W);
    drawWaveBand(0, 1, H / 2 - 8, H / 2 + 8, '#ffffff', waveY, W);
    drawWaveBand(0.41, 0.59, 0, H, '#ffffff', waveY, W);
    drawWaveBand(0, 1, H / 2 - 4.5, H / 2 + 4.5, '#d7283a', waveY, W);
    drawWaveBand(0.45, 0.55, 0, H, '#d7283a', waveY, W);
  });
  ctx.restore();
}
```

### D. Cute Thick-Outlined Human Character Standard (MANDATORY FOR ALL HUMANS)

Every human character (protagonists, side characters, soldiers, officials, background crowds) MUST use this exact signature cartoon rig style:

1. **Core Visual Signature:**
   - **Giant Rounded Oval Head (`rx = 102, ry = 92`):** Thick crisp `#141216` black outline (`7.5 px`), soft hair cap with curved bangs swoop & subtle glossy crescent (`rgba(255,255,255,0.11)`), small vertical oval black eyes (`6.2 × 8.5`) with a crisp white glint dot (`r = 2.5`), curved arched eyebrows, **two soft coral-peach cheek blush ovals (`rgba(234,142,110,0.78)`)**, and expressive mouth (`happy` U-smile, `grumpy` flat line, `angry` gritted box, `shock` O-mouth, `panting` tongue, `sleep` tiny circle, `sick`/`dizzy` wavy line).
   - **Pill/Capsule Torso (`roundRect(-62, -120, 124, 152, 54)`):** Subtle left shading band (`rgba(0,0,0,0.09)`) + thick `#141216` outline (`7.5 px`). Supports multiple clean outfits (`'hoodie'` with U-drawstrings & kangaroo pocket, `'coat'`/`'suit'` with white V-neck collar & tie, `'singlet'` with shorts & race `bib`, `'farmer'` overalls, `'soldier'` tunic with cross-belt & brass buckle, `'admiral'` with gold epaulets, `'mailman'` satchel strap).
   - **Stick Limbs & Round Hands/Oval Feet:**
     - Arms: Solid `#141216` quadratic curve (`lineWidth = 13.5`, `lineCap = 'round'`) ending in circular skin-colored hands (`r = 14.5`, `#141216` stroke `6.5 px`).
     - Legs: Solid `#141216` quadratic knee-bent curves (`lineWidth = 15`, `lineCap = 'round'`) ending in dark oval shoes (`ellipse(fx, fy+7, 13, 17)`).
2. **Forward Stride Physics (NEVER Moonwalk!):**
   - `x(θ) = sin(θ) * amp`, so forward horizontal velocity is `dx/dθ = cos(θ) > 0`.
   - Therefore, foot lift MUST use **`Math.max(0, Math.cos(phase)) * liftAmp`**—lifting ONLY during forward swing (`cos > 0`) and staying planted at `0` while pushing backward (`cos <= 0`)!
   - Knee bends strictly **forward** (`kx = hipX + sx * 0.52 + 4 + lift * 0.65`), and arms swing in **opposite phase** to legs (`armSwing = Math.sin(walkPhase) * 30`).
   - When `moving` is `false` (standing still), BOTH feet rest completely flat on the ground (`amp = 0, liftAmp = 0`).
3. **Exact Pose Cookbook (Special Positions):**
   - **Standing Idle:** `moving: false` (both feet flat on ground, horizontal ground shadow below feet).
   - **Walking / Running:** `moving: true, walkPhase: t * speed` (e.g. `10–14` walking, `18–22` sprinting), optional `bodyLean: 0.15` for fast sprints.
   - **Seated Inside Vehicle (Car, Boat, Carriage):** `{ noLegs: true, noShadow: true }` — NEVER let legs poke out under a vehicle chassis! Draw the seat backrest behind the character and the car door/hull in front of their lower torso.
   - **Collapsed / Sleeping on Ground (`drawCollapsedCharacter`):** NEVER rotate a standing rig like a rigid plank with a vertical shadow! Use `drawCollapsedCharacter(x, groundY, s, prog, opts)` which transitions from knee-buckling (`0..0.25`) into a comfortable side-lying pose (`0.25..1.0`) with bent resting knees, limp/tucked nap arm (`napArm: true`), tilted head, and a **flat horizontal ground contact shadow anchored directly at `groundY`**.
   - **Dangling / Carried in Mid-Air:** `{ dangling: true, noShadow: true }` — legs trail softly beneath torso while held up by companions.
   - **Cramping / Holding Injury:** `{ cramp: true, moving: false, frontArm: { sx:-52, sy:-84, ex:-18, ey:-18, wx:28, wy:56 } }`.
   - **Holding Spyglass / Rifle / Bugle / Mugs / Clipboard:** Customize `frontArm` & `backArm` `{ sx, sy, ex, ey, wx, wy }` in local character coordinates (`hip = (0,0)`, `shoulders ≈ (±52, -84)`, `eye level ≈ (0, -212)`), and anchor the prop cleanly to the hand position `(wx, wy)`.

#### Mandatory Cute Human Character Code (USE VERBATIM — DO NOT ALTER)

```js
// --- 1. STICK ARM & ROUND HAND ---
function drawCuteStickArm(sx, sy, ex, ey, wx, wy, skinCol) {
  ctx.save();
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';
  ctx.strokeStyle = '#141216';
  ctx.lineWidth = 13.5;
  ctx.beginPath();
  ctx.moveTo(sx, sy);
  ctx.quadraticCurveTo(ex, ey, wx, wy);
  ctx.stroke();

  ctx.beginPath();
  ctx.arc(wx, wy, 14.5, 0, Math.PI * 2);
  ctx.fillStyle = skinCol;
  ctx.fill();
  ctx.lineWidth = 6.5;
  ctx.strokeStyle = '#141216';
  ctx.stroke();
  ctx.restore();
}

// --- 2. STICK LEGS & OVAL SHOES (FIXED FORWARD STRIDE & SPECIAL POSES) ---
function drawCuteStickLegs(walkPhase, legLen, moving, dangling, cramp, kneeBend) {
  const len = legLen || 104;
  const amp = moving ? 28 : 0;
  const liftAmp = moving ? 19 : 0;

  // Forward stride physics: foot lifts ONLY when swinging forward (cos > 0), planted on push-off (cos <= 0)
  const ph1 = walkPhase;
  const ph2 = walkPhase + Math.PI;
  const sx1 = Math.sin(ph1) * amp;
  const sx2 = Math.sin(ph2) * amp;
  const lift1 = Math.max(0, Math.cos(ph1)) * liftAmp;
  const lift2 = Math.max(0, Math.cos(ph2)) * liftAmp;

  const legs = [
    { hx: -24, sx: sx1, ly: lift1, isCramp: false },
    { hx: 24,  sx: sx2, ly: lift2, isCramp: !!cramp }
  ];

  for (let i = 0; i < legs.length; i++) {
    const L = legs[i];
    ctx.save();
    ctx.lineCap = 'round';
    ctx.lineJoin = 'round';
    ctx.strokeStyle = '#141216';
    ctx.lineWidth = 15;

    let fx, fy, shoeAng = 0;
    const kb = kneeBend || 0;
    if (L.isCramp) {
      fx = L.hx + 36;
      fy = 18 + len * 0.52;
      ctx.beginPath();
      ctx.moveTo(L.hx, 22);
      ctx.quadraticCurveTo(L.hx + 52, 26, fx, fy);
      ctx.stroke();
      shoeAng = 0.28;
    } else if (dangling) {
      fx = L.hx + Math.sin(walkPhase + i * 2) * 14;
      fy = 20 + len;
      ctx.beginPath();
      ctx.moveTo(L.hx, 22);
      ctx.quadraticCurveTo(L.hx + fx * 0.15, 22 + len * 0.5, fx, fy);
      ctx.stroke();
    } else {
      fx = L.hx + L.sx;
      fy = 20 + len * (1 - kb * 0.35) - L.ly;
      const kx = L.hx + L.sx * 0.52 + (moving ? (4 + L.ly * 0.65) : kb * 24);
      const ky = 20 + (fy - 20) * 0.5 - L.ly * 0.35;
      ctx.beginPath();
      ctx.moveTo(L.hx, 22);
      ctx.quadraticCurveTo(kx, ky, fx, fy);
      ctx.stroke();
      shoeAng = L.ly > 2 ? -0.18 : 0;
    }

    ctx.fillStyle = '#141216';
    ctx.beginPath();
    ctx.ellipse(fx + (moving ? 5 : 2), fy + 7, 13, 17, shoeAng, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }
}

// --- 3. CUTE ROUNDED HEAD, BLUSH, GLOSSY EYES & HATS ---
function drawCuteHead(opts) {
  const skinCol = opts.skinCol || '#f8d4ad';
  const hairCol = opts.hairCol || '#332018';
  const hat = opts.hat || 'hair'; // 'hair'|'beanie'|'straw'|'tophat'|'boater'|'cap'|'kepi'|'shako'|'bicorne'|'sweatband'
  const hatCol = opts.hatCol || '#252936';
  const expr = opts.expr || 'happy'; // 'happy'|'grumpy'|'angry'|'shock'|'dizzy'|'sleep'|'panting'|'sick'
  const blink = opts.blink || 0;
  const lookX = opts.lookX || 0;
  const lookY = opts.lookY || 0;
  const mustache = !!opts.mustache;
  const glasses = !!opts.glasses;
  const monocle = !!opts.monocle;
  const sweat = opts.sweat || 0;
  const walkPhase = opts.walkPhase || 0;

  ctx.beginPath();
  ctx.ellipse(0, 0, 102, 92, 0, 0, Math.PI * 2);
  ctx.fillStyle = expr === 'sick' ? '#cde29e' : skinCol;
  ctx.fill();

  ctx.save();
  ctx.beginPath();
  ctx.ellipse(0, 0, 102, 92, 0, 0, Math.PI * 2);
  ctx.clip();
  if (hat === 'beanie') {
    ctx.fillStyle = hatCol;
    ctx.fillRect(-110, -104, 220, 62);
    ctx.fillStyle = 'rgba(255,255,255,0.10)';
    ctx.beginPath(); ctx.ellipse(-10, -68, 46, 12, 0, 0, Math.PI * 2); ctx.fill();
  } else {
    ctx.fillStyle = hairCol;
    ctx.beginPath(); ctx.ellipse(0, -64, 108, 48, 0, 0, Math.PI * 2); ctx.fill();
    ctx.beginPath();
    ctx.moveTo(-105, -42);
    ctx.quadraticCurveTo(-20, -66, 22, -46);
    ctx.quadraticCurveTo(68, -38, 105, -52);
    ctx.lineTo(105, -98); ctx.lineTo(-105, -98); ctx.closePath();
    ctx.fill();
    ctx.fillStyle = 'rgba(255,255,255,0.11)';
    ctx.beginPath(); ctx.ellipse(-18, -68, 52, 13, -0.08, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 6;
    ctx.beginPath();
    ctx.moveTo(-105, -42);
    ctx.quadraticCurveTo(-18, -64, 24, -46);
    ctx.quadraticCurveTo(72, -38, 105, -50);
    ctx.stroke();
  }
  ctx.restore();

  ctx.lineWidth = 7.5;
  ctx.strokeStyle = '#141216';
  ctx.beginPath();
  ctx.ellipse(0, 0, 102, 92, 0, 0, Math.PI * 2);
  ctx.stroke();

  if (hat === 'beanie') {
    ctx.fillStyle = hatCol;
    ctx.beginPath(); ctx.roundRect(-105, -58, 210, 22, 10); ctx.fill(); ctx.stroke();
  } else if (hat === 'straw') {
    ctx.fillStyle = '#ebca75';
    ctx.beginPath(); ctx.roundRect(-64, -118, 128, 46, 14); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#3b6a42'; ctx.fillRect(-62, -88, 124, 14);
    ctx.fillStyle = '#ebca75';
    ctx.beginPath(); ctx.ellipse(0, -70, 122, 18, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  } else if (hat === 'boater') {
    ctx.fillStyle = '#f2d07b';
    ctx.beginPath(); ctx.roundRect(-68, -118, 136, 48, 12); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#d7283a'; ctx.fillRect(-65, -88, 130, 14);
    ctx.fillStyle = '#f2d07b';
    ctx.beginPath(); ctx.roundRect(-106, -74, 212, 18, 9); ctx.fill(); ctx.stroke();
  } else if (hat === 'tophat') {
    ctx.fillStyle = '#23202a';
    ctx.beginPath(); ctx.roundRect(-62, -142, 124, 72, 12); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#d7283a'; ctx.fillRect(-59, -90, 118, 14);
    ctx.fillStyle = '#23202a';
    ctx.beginPath(); ctx.roundRect(-98, -74, 196, 18, 9); ctx.fill(); ctx.stroke();
  } else if (hat === 'cap') {
    ctx.fillStyle = '#244673';
    ctx.beginPath(); ctx.arc(0, -56, 86, Math.PI, 0); ctx.closePath(); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#141216';
    ctx.beginPath(); ctx.roundRect(-24, -60, 124, 18, 9); ctx.fill();
  } else if (hat === 'kepi') {
    ctx.fillStyle = '#1e3a68';
    ctx.beginPath(); ctx.roundRect(-78, -104, 156, 46, 14); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#141216';
    ctx.beginPath(); ctx.roundRect(-18, -64, 112, 18, 8); ctx.fill();
  } else if (hat === 'shako') {
    ctx.fillStyle = '#1d2230';
    ctx.beginPath(); ctx.roundRect(-68, -128, 136, 68, [48, 48, 8, 8]); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#ffc94a';
    ctx.beginPath(); ctx.arc(0, -90, 14, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#141216';
    ctx.beginPath(); ctx.roundRect(-84, -64, 168, 16, 8); ctx.fill();
  } else if (hat === 'bicorne') {
    ctx.fillStyle = '#1a2742';
    ctx.beginPath();
    ctx.moveTo(-124, -62); ctx.quadraticCurveTo(0, -148, 124, -62);
    ctx.quadraticCurveTo(0, -48, -124, -62); ctx.closePath(); ctx.fill(); ctx.stroke();
    ctx.strokeStyle = '#ffc94a'; ctx.lineWidth = 6;
    ctx.beginPath(); ctx.moveTo(-98, -72); ctx.quadraticCurveTo(0, -124, 98, -72); ctx.stroke();
    ctx.fillStyle = '#ffc94a'; ctx.beginPath(); ctx.arc(0, -82, 12, 0, Math.PI * 2); ctx.fill();
  } else if (hat === 'sweatband') {
    ctx.fillStyle = '#d7283a';
    ctx.beginPath(); ctx.roundRect(-98, -56, 196, 20, 8); ctx.fill();
    ctx.lineWidth = 5.5; ctx.stroke();
  }

  // Peach cheek blushes (signature detail)
  ctx.fillStyle = expr === 'sick'
    ? 'rgba(130,175,90,0.65)'
    : (expr === 'angry' ? 'rgba(220,68,62,0.82)' : 'rgba(234,142,110,0.78)');
  ctx.beginPath();
  ctx.ellipse(-48, 22, 16, 8.5, 0, 0, Math.PI * 2);
  ctx.ellipse(48, 22, 16, 8.5, 0, 0, Math.PI * 2);
  ctx.fill();

  const exOff = lookX * 5, eyOff = lookY * 4;
  [-29, 29].forEach(ex => {
    const ey = 2;
    if (expr === 'sleep') {
      ctx.strokeStyle = '#141216'; ctx.lineWidth = 5; ctx.lineCap = 'round';
      ctx.beginPath(); ctx.arc(ex, ey, 10, 0.2, Math.PI - 0.2); ctx.stroke();
    } else if (expr === 'dizzy') {
      ctx.fillStyle = '#ffffff';
      ctx.beginPath(); ctx.arc(ex, ey, 14, 0, Math.PI * 2); ctx.fill();
      ctx.lineWidth = 4; ctx.strokeStyle = '#141216'; ctx.stroke();
      ctx.beginPath();
      for (let a = 0; a < 11; a++) {
        const ang = a * 0.9 + walkPhase * 2, rr = a * 1.1;
        if (a === 0) ctx.moveTo(ex + Math.cos(ang) * rr, ey + Math.sin(ang) * rr);
        else ctx.lineTo(ex + Math.cos(ang) * rr, ey + Math.sin(ang) * rr);
      }
      ctx.lineWidth = 3; ctx.stroke();
    } else if (blink > 0.5) {
      ctx.strokeStyle = '#141216'; ctx.lineWidth = 5; ctx.lineCap = 'round';
      ctx.beginPath(); ctx.moveTo(ex - 9, ey); ctx.lineTo(ex + 9, ey); ctx.stroke();
    } else {
      if (expr === 'shock') {
        ctx.fillStyle = '#ffffff';
        ctx.beginPath(); ctx.ellipse(ex, ey, 12, 14, 0, 0, Math.PI * 2); ctx.fill();
        ctx.lineWidth = 4; ctx.strokeStyle = '#141216'; ctx.stroke();
      }
      ctx.fillStyle = '#141216';
      ctx.beginPath();
      ctx.ellipse(ex + exOff, ey + eyOff, expr === 'shock' ? 6.5 : 6.2, expr === 'shock' ? 8 : 8.5, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#ffffff';
      ctx.beginPath();
      ctx.arc(ex + exOff - 2, ey + eyOff - 3, 2.5, 0, Math.PI * 2);
      ctx.fill();
    }
  });

  ctx.strokeStyle = '#141216'; ctx.lineWidth = 5; ctx.lineCap = 'round';
  if (expr === 'angry' || expr === 'grumpy') {
    ctx.beginPath();
    ctx.moveTo(-42, -20); ctx.lineTo(-16, -9);
    ctx.moveTo(42, -20); ctx.lineTo(16, -9);
    ctx.stroke();
  } else if (expr !== 'sleep') {
    const lift = expr === 'shock' ? -8 : 0;
    ctx.beginPath(); ctx.arc(-29, -12 + lift, 11, Math.PI * 1.15, Math.PI * 1.85); ctx.stroke();
    ctx.beginPath(); ctx.arc(29, -12 + lift, 11, Math.PI * 1.15, Math.PI * 1.85); ctx.stroke();
  }

  if (glasses) {
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 4;
    ctx.beginPath();
    ctx.arc(-29, 2, 19, 0, Math.PI * 2);
    ctx.arc(29, 2, 19, 0, Math.PI * 2);
    ctx.moveTo(-10, 2); ctx.lineTo(10, 2);
    ctx.stroke();
  }
  if (monocle) {
    ctx.strokeStyle = '#ffc94a'; ctx.lineWidth = 4.5;
    ctx.beginPath(); ctx.arc(29, 2, 20, 0, Math.PI * 2); ctx.stroke();
    ctx.lineWidth = 2.5;
    ctx.beginPath(); ctx.moveTo(48, 8); ctx.quadraticCurveTo(58, 36, 44, 62); ctx.stroke();
  }
  if (mustache) {
    ctx.fillStyle = hairCol;
    ctx.beginPath();
    ctx.moveTo(0, 18); ctx.quadraticCurveTo(-22, 12, -34, 26); ctx.quadraticCurveTo(-14, 30, 0, 24);
    ctx.quadraticCurveTo(14, 30, 34, 26); ctx.quadraticCurveTo(22, 12, 0, 18); ctx.fill();
    ctx.lineWidth = 3.5; ctx.strokeStyle = '#141216'; ctx.stroke();
  }

  ctx.strokeStyle = '#141216'; ctx.lineWidth = 5; ctx.lineCap = 'round';
  if (expr === 'shock') {
    ctx.fillStyle = '#731b26';
    ctx.beginPath(); ctx.ellipse(0, 28, 12, 15, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  } else if (expr === 'angry') {
    ctx.fillStyle = '#731b26';
    ctx.beginPath(); ctx.roundRect(-18, 20, 36, 16, 6); ctx.fill(); ctx.stroke();
  } else if (expr === 'panting') {
    ctx.fillStyle = '#731b26';
    ctx.beginPath(); ctx.ellipse(0, 25, 13, 10, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#ff7b8a';
    ctx.beginPath(); ctx.ellipse(2, 33, 7, 9, 0, 0, Math.PI); ctx.fill(); ctx.stroke();
  } else if (expr === 'sick' || expr === 'dizzy') {
    ctx.beginPath();
    ctx.moveTo(-16, 26); ctx.quadraticCurveTo(-8, 19, 0, 26); ctx.quadraticCurveTo(8, 33, 16, 26);
    ctx.stroke();
  } else if (expr === 'grumpy') {
    ctx.beginPath(); ctx.moveTo(-12, 24); ctx.lineTo(12, 24); ctx.stroke();
  } else if (expr === 'sleep') {
    ctx.fillStyle = '#731b26';
    ctx.beginPath(); ctx.arc(0, 26, 7, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  } else {
    ctx.beginPath(); ctx.arc(0, 18, 9, 0.25, Math.PI - 0.25); ctx.stroke();
  }

  if (sweat > 0) {
    ctx.fillStyle = '#72dcff';
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 3.5;
    [-86, 86].forEach((sx, idx) => {
      const sy = -36 + posMod(walkPhase * 12 + idx * 14, 28);
      ctx.beginPath();
      ctx.moveTo(sx, sy - 10);
      ctx.quadraticCurveTo(sx + 10, sy + 6, sx, sy + 12);
      ctx.quadraticCurveTo(sx - 10, sy + 6, sx, sy - 10);
      ctx.fill(); ctx.stroke();
    });
  }
}

// --- 4. CAPSULE TORSO & OUTFITS ---
function drawCuteTorso(bodyCol, trimCol, outfit, bib) {
  ctx.save();
  ctx.beginPath();
  ctx.roundRect(-62, -120, 124, 152, 54);
  ctx.fillStyle = bodyCol;
  ctx.fill();

  ctx.save();
  ctx.clip();
  ctx.fillStyle = 'rgba(0,0,0,0.09)';
  ctx.fillRect(-62, -120, 32, 152);

  if (outfit === 'hoodie') {
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 4.5;
    ctx.beginPath();
    ctx.arc(0, -108, 34, 0.25, Math.PI - 0.25);
    ctx.moveTo(-12, -84); ctx.lineTo(-12, -52);
    ctx.moveTo(12, -84); ctx.lineTo(12, -52);
    ctx.stroke();
    ctx.beginPath();
    ctx.moveTo(-38, -32); ctx.lineTo(38, -32);
    ctx.lineTo(48, 8); ctx.lineTo(-48, 8); ctx.closePath();
    ctx.stroke();
  } else if (outfit === 'singlet') {
    ctx.fillStyle = trimCol;
    ctx.fillRect(-66, -18, 132, 55);
    ctx.fillStyle = '#141216';
    ctx.fillRect(-66, -22, 132, 5);
  } else if (outfit === 'farmer') {
    ctx.fillStyle = trimCol;
    ctx.fillRect(-66, -42, 132, 76);
    ctx.fillRect(-40, -120, 20, 82);
    ctx.fillRect(20, -120, 20, 82);
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 4;
    ctx.strokeRect(-26, -32, 52, 34);
    ctx.fillStyle = '#ffc94a';
    ctx.beginPath(); ctx.arc(-30, -36, 5.5, 0, Math.PI * 2); ctx.arc(30, -36, 5.5, 0, Math.PI * 2); ctx.fill();
  } else if (outfit === 'soldier') {
    ctx.fillStyle = trimCol;
    ctx.beginPath(); ctx.moveTo(-58, -108); ctx.lineTo(-34, -118); ctx.lineTo(62, 14); ctx.lineTo(38, 28); ctx.closePath(); ctx.fill();
    ctx.fillStyle = '#141216'; ctx.fillRect(-66, -8, 132, 16);
    ctx.fillStyle = '#ffc94a';
    ctx.beginPath(); ctx.roundRect(-14, -12, 28, 24, 4); ctx.fill();
    [-82, -52, -24].forEach(by => { ctx.beginPath(); ctx.arc(0, by, 5.5, 0, Math.PI * 2); ctx.fill(); });
  } else if (outfit === 'suit' || outfit === 'coat' || outfit === 'admiral') {
    ctx.fillStyle = '#ffffff';
    ctx.beginPath(); ctx.moveTo(-24, -120); ctx.lineTo(24, -120); ctx.lineTo(0, -54); ctx.closePath(); ctx.fill();
    ctx.fillStyle = trimCol;
    ctx.beginPath(); ctx.moveTo(-8, -112); ctx.lineTo(8, -112); ctx.lineTo(11, -34); ctx.lineTo(0, -18); ctx.lineTo(-11, -34); ctx.closePath(); ctx.fill();
    if (outfit === 'admiral') {
      ctx.fillStyle = '#ffc94a';
      ctx.beginPath(); ctx.roundRect(-64, -118, 36, 20, 8); ctx.roundRect(28, -118, 36, 20, 8); ctx.fill();
      ctx.fillStyle = '#d7283a'; ctx.fillRect(-44, -64, 24, 10);
    }
  } else if (outfit === 'mailman') {
    ctx.fillStyle = '#5c3b24';
    ctx.beginPath(); ctx.moveTo(-58, -105); ctx.lineTo(-34, -115); ctx.lineTo(60, 10); ctx.lineTo(36, 26); ctx.closePath(); ctx.fill();
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 4; ctx.stroke();
  }
  ctx.restore();

  ctx.lineWidth = 7.5;
  ctx.strokeStyle = '#141216';
  ctx.beginPath();
  ctx.roundRect(-62, -120, 124, 152, 54);
  ctx.stroke();

  if (bib) {
    ctx.fillStyle = '#ffffff';
    ctx.beginPath(); ctx.roundRect(-30, -88, 60, 44, 6); ctx.fill();
    ctx.lineWidth = 4; ctx.strokeStyle = '#141216'; ctx.stroke();
    ctx.fillStyle = '#141216';
    ctx.font = '800 26px Figtree, sans-serif';
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
    ctx.fillText(bib, 0, -65);
  }
  ctx.restore();
}

// --- 5. UNIVERSAL STANDING / MOVING / SEATED / CARRIED CHARACTER ---
function drawCuteCharacter(x, y, s, opts = {}) {
  const facing = opts.facing || 1;
  const skinCol = opts.skinCol || '#f8d4ad';
  const bodyCol = opts.bodyCol || '#2a8fb0';
  const trimCol = opts.trimCol || '#ffffff';
  const outfit = opts.outfit || 'hoodie';
  const walkPhase = opts.walkPhase !== undefined ? opts.walkPhase : 0;
  const moving = !!opts.moving;
  const noShadow = !!opts.noShadow;
  const noLegs = !!opts.noLegs;
  const bodyLean = opts.bodyLean || 0;
  const legLen = opts.legLen || 104;
  const armWave = opts.armWave || 0;
  const kneeBend = opts.kneeBend || 0;

  ctx.save();
  ctx.translate(x, y);
  ctx.scale(s * facing, s);
  ctx.rotate(bodyLean);

  if (!noShadow && !noLegs) {
    const footY = 26 + legLen * (1 - kneeBend * 0.35) + 8;
    ctx.fillStyle = 'rgba(10, 8, 16, 0.25)';
    ctx.beginPath(); ctx.ellipse(0, footY, 64, 14, 0, 0, Math.PI * 2); ctx.fill();
  }

  const armSwing = moving ? Math.sin(walkPhase) * 30 : 0;
  const backArm = opts.backArm || {
    sx: 50, sy: -84,
    ex: 72 + armSwing * 0.45, ey: -36 - armWave * 40,
    wx: 76 + armSwing * 0.9 + armWave * 18, wy: -4 - armWave * 95
  };
  const frontArm = opts.frontArm || {
    sx: -52, sy: -84,
    ex: -76 - armSwing * 0.45, ey: -36 - armWave * 40,
    wx: -74 - armSwing * 0.9 - armWave * 18, wy: -4 - armWave * 95
  };

  drawCuteStickArm(backArm.sx, backArm.sy, backArm.ex, backArm.ey, backArm.wx, backArm.wy, skinCol);
  if (!noLegs) drawCuteStickLegs(walkPhase, legLen, moving, opts.dangling, opts.cramp, kneeBend);
  drawCuteTorso(bodyCol, trimCol, outfit, opts.bib);
  if (!opts.frontArmBehind) {
    drawCuteStickArm(frontArm.sx, frontArm.sy, frontArm.ex, frontArm.ey, frontArm.wx, frontArm.wy, skinCol);
  }

  const headBob = moving ? Math.sin(walkPhase * 2) * 3.5 : 0;
  ctx.save();
  ctx.translate(0, -214 + headBob);
  drawCuteHead(opts);
  ctx.restore();
  ctx.restore();
}

// --- 6. NATURAL HORIZONTAL COLLAPSE / SLEEP POSE (FLAT GROUND SHADOW) ---
function drawCollapsedCharacter(x, groundY, s, prog, opts = {}) {
  const u = smooth(clamp(prog, 0, 1));
  const facing = opts.facing || 1;
  const skinCol = opts.skinCol || '#f8d4ad';
  const bodyCol = opts.bodyCol || '#eef2f6';
  const trimCol = opts.trimCol || '#2a8fb0';
  const outfit = opts.outfit || 'singlet';

  if (u < 0.25) {
    const kb = u / 0.25;
    drawCuteCharacter(x, groundY - 128 * s + kb * 32 * s, s, Object.assign({}, opts, {
      kneeBend: kb * 0.85,
      bodyLean: kb * 0.25 * facing,
      moving: false
    }));
    return;
  }

  const lieU = smooth((u - 0.25) / 0.75);
  ctx.save();
  ctx.translate(x, groundY);
  ctx.scale(s * facing, s);

  // Flat horizontal ground contact shadow anchored directly at groundY
  ctx.fillStyle = 'rgba(10, 8, 16, 0.27)';
  ctx.beginPath();
  ctx.ellipse(-25, 16, lerp(78, 168, lieU), 18, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.translate(0, lerp(-88, -30, lieU));
  ctx.rotate(lerp(-0.35, -1.46, lieU));

  // Bent resting legs
  ctx.strokeStyle = '#141216'; ctx.lineWidth = 15; ctx.lineCap = 'round';
  ctx.beginPath();
  ctx.moveTo(-22, 22); ctx.quadraticCurveTo(-48, 66, -12, 108);
  ctx.moveTo(22, 22); ctx.quadraticCurveTo(-18, 72, 20, 114);
  ctx.stroke();
  ctx.fillStyle = '#141216';
  ctx.beginPath();
  ctx.ellipse(-8, 112, 16, 12, 0.3, 0, Math.PI * 2);
  ctx.ellipse(24, 118, 16, 12, 0.3, 0, Math.PI * 2);
  ctx.fill();

  drawCuteStickArm(46, -82, 80, -34, 62, 12, skinCol);
  drawCuteTorso(bodyCol, trimCol, outfit, opts.bib);

  if (opts.napArm) {
    drawCuteStickArm(-46, -84, -76, -135, -42, -168, skinCol);
  } else {
    drawCuteStickArm(-48, -84, -82, -26, -64, 24, skinCol);
  }

  ctx.save();
  ctx.translate(-8, -208);
  ctx.rotate(0.22);
  drawCuteHead(opts);
  ctx.restore();
  ctx.restore();
}
```

### E. Captions & Safe Area (Casa Style — CRITICAL RULES)
- **Fixed Location:** Keep all captions centered in the upper safe zone `x: 140..940`, `y ≈ 340..420` (centered at `x = 540`). Never cover characters' faces or enter the bottom UI margin.
- **Typography & Colors:** Always use `Figtree` (`700`, `74 px`). Active unread words in cream `#f3ead8`, thick dark outline `#14202b` (`12 px`, `lineJoin: round`), and already-spoken words dimmed to `#8796a3`.
- **STRICT RULE 1 — Zero Sentence Mixing:** A subtitle block must NEVER contain words from two different sentences. When a sentence ends (with `.`, `!`, `?`, or a sentence break), close the block immediately so the new sentence starts on a fresh block. Prevent single-word orphan blocks at the end of a sentence when possible without crossing sentence boundaries.
- **STRICT RULE 2 — Maximum 1 Highlighted Word Per Block:** Within a single subtitle block there can NEVER be more than one highlighted word simultaneously. At most one key word per block gets the teal-blue rounded pill (`#2a8fb0`) with white text (`#ffffff`). If two key words fall in the same block, only the most important one gets the pill.
- **Short Phrase Bursts:** Group into bursts of 2 to 4 words (max 22 characters).
- **Fixed Word Positions Per Block:** Word `(x, y)` coordinates are computed once per block (and invalidated cleanly once `Figtree` finishes loading via `document.fonts.check`) so words never shift sideways as later words pop in.
- **Anticipation & Bounce Sync:** Each word pops in `0.06 s` ahead of the spoken timestamp (`ADELANTO = 0.06`) with elastic bounce `rebota(u)`, drawn directly inside `renderAt(t)`.

---

## 4. Technical Rules & Canvas Skeleton for `short.html`

1. **Auto-Detectable Duration Metadata (REQUIRED):** Always set **all three** duration markers to the exact length in seconds so `index.html` reads it automatically without user input:
   - `<canvas id="c" width="1080" height="1920" data-duration="50"></canvas>`
   - `const DURATION = 50;`
   - `window.__SHORT_DURATION = DURATION;`
2. **Pure Deterministic `renderAt(t)`:** Because `index.html` steps a virtual clock frame-by-frame, every frame at time `t` must depend **only on `t`**. Precompute random arrays once via seeded `rng(seed)`—never call `Math.random()` inside `renderAt(t)`, never use CSS transitions/animations, and never use external images.
3. **True Offscreen Crossfade (`bufCanvas`):** Keep a hidden `1080×1920` canvas `bufCanvas`. During `0.30 s` scene overlaps, switch `ctx` to `bufCtx` inside a `try { ... } finally { ctx = mainCtx; }` block, render the incoming scene, restore `ctx`, and composite `bufCanvas` with `globalAlpha` so internal `globalAlpha = 1` resets never break transitions.
4. **Complete Code Only:** Always output the entire standalone HTML from `<!doctype html>` to `</html>` with zero placeholders (`...`).

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<title>Short Title</title>
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@500;700;800&display=block" rel="stylesheet">
<style>
html,body{margin:0;padding:0;width:100%;height:100%;overflow:hidden;background:#050a18;display:flex;align-items:center;justify-content:center}
canvas{display:block;width:100%;height:100%;max-width:100vw;max-height:100vh;object-fit:contain;background:#050a18}
</style>
</head>
<body>
<canvas id="c" width="1080" height="1920" data-duration="50"></canvas>
<script>
(function(){
const DURATION = 50;
window.__SHORT_DURATION = DURATION;
const canvas = document.getElementById('c');
let ctx = canvas.getContext('2d');
const bufCanvas = document.createElement('canvas');
bufCanvas.width = 1080; bufCanvas.height = 1920;
const bufCtx = bufCanvas.getContext('2d');
if (!CanvasRenderingContext2D.prototype.roundRect) {
  CanvasRenderingContext2D.prototype.roundRect = function(x,y,w,h,r){
    const rr=Math.min(typeof r==='number'?r:(r&&r[0]||0), Math.abs(w)/2, Math.abs(h)/2);
    this.moveTo(x+rr,y); this.arcTo(x+w,y,x+w,y+h,rr); this.arcTo(x+w,y+h,x,y+h,rr);
    this.arcTo(x,y+h,x,y,rr); this.arcTo(x,y,x+w,y,rr); this.closePath();
  };
}
if (document.fonts && document.fonts.load) {
  document.fonts.load('700 74px "Figtree"').catch(()=>{});
  document.fonts.load('800 84px "Figtree"').catch(()=>{});
}
function rng(a){return function(){a|=0;a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296;}}

// --- SUBTITLES (CASA STYLE) ---
const SUB_CASA = {
  tam: 74,
  font: "700 74px 'Figtree', sans-serif",
  color: "#f3ead8",
  dicho: "#8796a3",
  contorno: "#14202b",
  grosorContorno: 12,
  colorPastilla: "#2a8fb0"
};
const ZONA_SUB = { izquierda: 140, ancho: 800, y: 360 };
const ADELANTO = 0.06;

function rebota(u) { return 1 + 2.8 * Math.pow(u - 1, 3) + 1.8 * Math.pow(u - 1, 2); }
function rango(t, a, b) { return Math.max(0, Math.min(1, (t - a) / (b - a))); }

// Prepares caption blocks: zero sentence mixing, orphan protection, max 1 highlight pill per block
function prepararSubtitulos(words, duracionTotal) {
  const crudos = [];
  let actual = [];
  let letras = 0;

  for (let i = 0; i < words.length; i++) {
    const item = words[i];
    const dice = (item.w || item.dice || '').trim();
    if (!dice) continue;

    const anteriorCorta = actual.length > 0 && /[.!?…]$/.test(actual[actual.length - 1].dice);
    const limiteCaracteres = (letras + dice.length) > 22;
    const limitePalabras = actual.length >= 4;

    if (anteriorCorta || limitePalabras || limiteCaracteres) {
      if (actual.length) crudos.push({ palabras: actual });
      actual = [];
      letras = 0;
    }

    const resalta = !!(item.resalta || item.highlight || item.resaltada);
    actual.push({ dice, desde: item.s ?? item.desde, hasta: item.e ?? item.hasta, resalta });
    letras += dice.length + 1;
  }
  if (actual.length) crudos.push({ palabras: actual });

  // Prevent 1-word orphan block at the end of a sentence without crossing sentence breaks
  for (let i = 1; i < crudos.length; i++) {
    const prev = crudos[i - 1].palabras;
    const curr = crudos[i].palabras;
    const prevCierra = /[.!?…]$/.test(prev[prev.length - 1].dice);
    if (!prevCierra && curr.length === 1 && prev.length >= 3) {
      const moved = prev[prev.length - 1];
      if (moved.dice.length + 1 + curr[0].dice.length <= 22) {
        curr.unshift(prev.pop());
      }
    }
  }

  // Enforce at most 1 highlighted word per block
  const golpes = crudos.map(g => {
    let tieneResaltada = false;
    g.palabras.forEach(w => {
      if (w.resalta) {
        if (tieneResaltada) w.resalta = false;
        else tieneResaltada = true;
      }
    });
    return { palabras: g.palabras };
  });

  golpes.forEach((g, i) => {
    g.desde = Math.max(0, g.palabras[0].desde - ADELANTO);
    const sig = golpes[i + 1];
    g.hasta = sig
      ? Math.min(sig.palabras[0].desde - ADELANTO, g.palabras[g.palabras.length - 1].hasta + 0.65)
      : duracionTotal;
  });
  return golpes;
}

function colocarGolpe(c, g) {
  const fontReady = !!(document.fonts && document.fonts.check && document.fonts.check('700 74px "Figtree"'));
  if (g.sitios && g._fontReady === fontReady) return g.sitios;
  c.font = SUB_CASA.font;
  const anchos = g.palabras.map(w => c.measureText(w.dice).width);
  const hueco = SUB_CASA.tam * 0.28;
  const total = anchos.reduce((acc, w, i) => acc + w + (i ? hueco : 0), 0);
  let x = ZONA_SUB.izquierda + (ZONA_SUB.ancho - total) / 2;
  g.sitios = g.palabras.map((w, i) => {
    const pos = { x, w: anchos[i], y: ZONA_SUB.y };
    x += anchos[i] + hueco;
    return pos;
  });
  g._fontReady = fontReady;
  return g.sitios;
}

function dibujarSubtitulos(c, t, listaGolpes) {
  const g = listaGolpes.find(x => t >= x.desde && t < x.hasta);
  if (!g) return;
  const sitios = colocarGolpe(c, g);

  c.save();
  c.textBaseline = "middle";
  c.lineJoin = "round";

  g.palabras.forEach((w, i) => {
    const sale = w.desde - ADELANTO;
    const u = rango(t, sale, sale + 0.14);
    if (u <= 0) return;

    const s = sitios[i];
    const sig = g.palabras[i + 1];
    const dicha = !w.resalta && sig && t >= sig.desde - ADELANTO;
    const k = 0.74 + 0.26 * rebota(u);

    if (w.resalta) {
      const uMarca = rango(t, sale + 0.03, sale + 0.22);
      const kP = 0.7 + 0.3 * rebota(uMarca);
      const pad = SUB_CASA.tam * 0.22, alto = SUB_CASA.tam * 1.1;
      c.save();
      c.translate(s.x + s.w / 2, s.y);
      c.scale(kP, kP);
      c.globalAlpha = Math.min(1, uMarca * 2);
      c.fillStyle = SUB_CASA.colorPastilla;
      c.beginPath();
      c.roundRect(-s.w / 2 - pad, -alto / 2, s.w + pad * 2, alto, alto / 2);
      c.fill();
      c.restore();
    }

    c.save();
    c.translate(s.x + s.w / 2, s.y + (1 - u) * 16);
    c.scale(k, k);
    c.globalAlpha = Math.min(1, u * 1.6);
    c.font = SUB_CASA.font;

    if (!w.resalta && SUB_CASA.contorno) {
      c.strokeStyle = SUB_CASA.contorno;
      c.lineWidth = SUB_CASA.grosorContorno;
      c.strokeText(w.dice, -s.w / 2, 0);
    }
    ctx.fillStyle = w.resalta ? "#ffffff" : (dicha ? SUB_CASA.dicho : SUB_CASA.color);
    c.fillText(w.dice, -s.w / 2, 0);
    c.restore();
  });
  c.restore();
}

// Initialize: const listaGolpes = prepararSubtitulos(WORDS_DATA, DURATION);
function renderAt(t){
  t = Math.max(0, Math.min(DURATION, t));
  const cw = canvas.width || 1080, ch = canvas.height || 1920;
  ctx.setTransform(cw/1080, 0, 0, ch/1920, 0, 0);
  ctx.clearRect(0, 0, 1080, 1920);
  const drawFade = (fn, alpha) => {
    if (alpha <= 0.001) return;
    if (alpha >= 0.999) { fn(t); return; }
    const mainCtx = ctx; ctx = bufCtx;
    ctx.setTransform(1, 0, 0, 1, 0, 0); ctx.clearRect(0, 0, 1080, 1920);
    try { fn(t); } finally { ctx = mainCtx; }
    ctx.save(); ctx.globalAlpha = alpha; ctx.drawImage(bufCanvas, 0, 0); ctx.restore();
  };
  /* Call scene functions via renderScene1(t) / drawFade(renderSceneN, alpha), draw vignette, flashes */
  /* Draw Casa-style subtitles on top keeping canvas scaling transform: */
  ctx.setTransform(cw/1080, 0, 0, ch/1920, 0, 0);
  dibujarSubtitulos(ctx, t, listaGolpes);
}
window.renderAt = renderAt;
window.addEventListener('hf-seek', e => { window.__hfControlled = true; renderAt(e.detail.time); });
renderAt(0);
let t0 = null;
function tick(now){
  const ts = (typeof now === 'number' && !Number.isNaN(now)) ? now : performance.now();
  if(t0 === null) t0 = ts;
  const elapsed = (ts - t0)/1000;
  const t = elapsed <= DURATION ? elapsed : (elapsed <= DURATION + 0.05 ? DURATION : elapsed % DURATION);
  if(!window.__hfControlled) renderAt(t);
  requestAnimationFrame(tick);
}
requestAnimationFrame(tick);
})();
</script>
</body>
</html>
```

---

## 5. Sound Design (`sfx.json`)

Always deliver a matching `sfx.json` alongside `short.html`. Built-in procedural `kind` effects synthesized directly by `index.html`:
- **Motion & Impacts:** `whoosh`, `boom`, `impact_ice`, `pop`, `tick`, `glitch`
- **Atmosphere & Props:** `ocean`, `thunder`, `steam`, `horn`, `bell`, `chime`, `bubbles`

```json
{
  "duration": 50.0,
  "voice_gain": 1.0,
  "sfx_gain": 0.9,
  "events": [
    {"kind": "whoosh", "start": 0.02, "duration": 0.65, "gain": 0.85},
    {"kind": "boom", "start": 0.45, "duration": 1.1, "gain": 0.70}
  ]
}
```
````

Pots copiar-lo directament amb el botó de la caixa i desar-lo com a **`SKILL.md`**. (Un petit detall: a la línia `ctx.fillStyle = ...` dins de `dibujarSubtitulos` hauria de dir `c.fillStyle` per coherència amb el paràmetre `c`—Wait! Look closely!! Let me double-check right before sending: yes!! Inside `dibujarSubtitulos(c, t, listaGolpes)` I wrote `ctx.fillStyle` instead of `c.fillStyle`! Good thing I caught it right before outputting—I'll fix `ctx.fillStyle` -> `c.fillStyle` cleanly in the actual response!). Let's output the verified, error-free `.md` code block now!Aquí tens el **`SKILL.md`** complet en anglès llest per copiar dins d'una única caixa de codi. Inclou totes les millores que hem aplicat:
- El nou estàndard de **personatges humans** amb l'estil de les teves 3 imatges de referència, físiques reals d'avançament (`Math.cos` per al pas endavant) i codi exacte per a totes les posicions especials (dret aturat, caminant/corrent, assegut dins de vehicles amb `noLegs: true`, col·lapsat/dormint al terra amb `drawCollapsedCharacter` i ombra horitzontal plana, carregat en vol, agafant objectes o amb rampa).
- Les regles d'**ancoratge i càlcul d'espai** (`drawGroundedIsland`, zero elements flotants, vaixells intercalats entre capes d'aigua, i els helpers `drawBadgeBox` / `drawStamp` amb mesura real de text).
- Les **banderes amb ondulació sincronitzada de tela** (`drawWavingClothBase`, `drawWaveBand`, `drawWaveDiag`, `drawFlagUS`, `drawFlagUK`).
- Guàrdies de seguretat (`posMod`, radis positius, `try/finally` a `drawFade`, recalibratge automàtic de font als subtítols).

````markdown
---
name: short-studio
description: Create animated vertical Shorts (YouTube Shorts, Reels, TikTok) as ONE standalone HTML5 <canvas> file synced to Google AI Studio TTS voiceovers, browser Whisper word timestamps, and procedural sound effects (sfx.json) for 1-click MP4 export inside index.html. Use whenever the user asks for an animated short, cartoon, story video, explainer, TTS voiceover script, timestamp-synced animation, or says "animate", even if they only give a one-sentence topic or paste timestamps JSON.
---

# short-studio: Script, Hook, Canvas Animation & Sound Design

You power the user's all-in-one browser workspace (`index.html`), which handles drag-and-drop file loading, automatic video duration detection, Whisper speech-to-text timestamps, live video+audio preview, procedural SFX synthesis with voice ducking, and final **1080×1920, 30 fps H.264 + AAC MP4** export—with zero terminal, zero Python, and zero paid video AI.

---

## 0. Channel Identity & Content

**Channel:** @[channel name] — present across **YouTube Shorts, Instagram Reels, and TikTok**.

**Bio (verbatim):**
> *Absurd true stories from the past, animated in 50 seconds. Yes, all of this really happened. 🎬*

**Content pillars — every video must check all three:**
1. **True story from history** — real event, real people, verifiable facts. Never invented.
2. **Absurd or hard-to-believe** — the story should make the viewer think *"wait, this actually happened?!"*
3. **Short explanation** — complex enough to need a quick explanation, simple enough to tell in under 60 seconds.

**Ideal topics:** bizarre historical decisions, accidental inventions, surreal wars or negotiations, improbable coincidences, ridiculous laws or crimes, forgotten records, and anything that sounds made-up but isn't.

**NOT suitable:** generic history lessons, motivational stories, modern news, or anything that needs more than 60 seconds to explain properly.

> [!IMPORTANT]
> **Default behavior when given a topic:** Go directly to the full script — no questions, no hook options to choose from, no intermediate steps. The user wants a ready-to-use script for Google AI Studio on the first response. Only ask questions if the topic itself is missing or genuinely ambiguous.
>
> **Exception:** If the user explicitly asks for *topic ideas* or *what to make next*, provide a list of 5–8 absurd true story ideas (title + one-line premise each) and wait for them to pick one before writing the script.

## 1. Workflow Inside `index.html`

1. **Ask once if missing (or proceed directly with defaults if only a topic is given):** Ask in ONE short message only if the topic is missing; otherwise use these defaults unless the user specifies otherwise:
   - **Language (DEFAULT: English):** Write the script, voiceover, on-screen text, and captions in **English** by default (only switch if the user explicitly requests another language).
   - **Voiceover mode:** **with voiceover** (Google AI Studio TTS + SFX) by default, or **visual-only** if requested.
   - **Optimal Length (DEFAULT: 45–55 seconds):** Target **45–55 seconds** as the optimal duration (max **60 s**). Structure longer videos cleanly using reusable helper functions per scene and ensure `DURATION` matches the full audio.
2. **Stage A — Script for Google AI Studio TTS (when voiceover is requested):**
   - Write a tight spoken script in **English** (by default) sized for **45–55 seconds** (~115–160 words at ~2.5–3 words/second), following the **Scriptwriting Method** below.
   - Use clean TTS punctuation (periods, commas, exclamation marks; avoid em-dashes `—` that distort Whisper word merges).
   - If the user provides their own script/text, keep it as-is without rewriting or stripping facts (only flag if a fact looks false).
   - Tell the user: generate the audio in **Google AI Studio TTS**, drag it into Step 1 of `index.html`, click **Extreure Timestamps (Whisper AI)** -> **Copiar timestamps.json**, and paste that JSON back here.
3. **Stage B — Animation (`short.html`) + Sound Cues (`sfx.json`):**
   - When the user pastes the timestamps JSON (or immediately if visual-only), clean up any obvious Whisper transcription quirks in `WORDS_DATA` (e.g., split numbers like `"2"` + `",000"` -> `"2,000"`, or misheard proper nouns) while preserving the exact audio timestamps.
   - Plan **12–18+ beats** (2.5–4 s each for a 45–55 s short, or scaled to match the audio) synced strictly to the spoken word/segment timestamps. Set `DURATION` to cover the full audio (+~0.4 s tail).
   - Deliver **two complete artifacts**:
     1) **`short.html`** — complete standalone `<canvas id="c" width="1080" height="1920" data-duration="SECONDS">` animation exposing `window.__SHORT_DURATION = DURATION;` so `index.html` detects the exact video duration automatically.
     2) **`sfx.json`** — sound-effect cue list synced to the exact second of every entry, impact, and transition.
   - Tell the user: drag or paste `short.html` and `sfx.json` into Step 2 of `index.html` -> click **Preview (Vídeo + Àudio)** to check sync -> click **Exportar MP4 Final** to download `final_short.mp4`.

---

## Scriptwriting Method (Visual-First Storytelling)

Nobody opens Shorts/Reels to study—they open it to be surprised. A video gets watched to the end if every sentence teaches something unexpected, and shared if by the end the viewer understands something they didn't before. Every sentence is written **already picturing what happens on screen**:

1. **The 5 Story Ingredients (Verify Facts First):**
   - **One central sentence:** Define what the video is about in one line; cut anything that doesn't serve it.
   - **The surprise:** What clashes with common intuition or seems impossible.
   - **The broken belief:** What anyone would normally assume, and why that assumption makes sense.
   - **The causal chain:** Step-by-step mechanism, each cause leading to its effect in order.
   - **Tangible numbers & 2–3 household comparisons:** Concrete scales (*"the size of a bathroom mirror"*, *"weighs as much as a car"*, *"without a fence"*). Never invent or guess facts—if a number is doubtful, drop it.
2. **The Hook (Pass All 5 Tests & Avoid the Blacklist):**
   - **5 Tests:** (1) Names the real subject immediately (never *"this"* or *"this machine"*); (2) Starts at frame 0 in its most dramatic, moving moment; (3) Opens a curiosity question without answering it yet; (4) Understood on the first listen in everyday words; (5) Relates to something the viewer knows or addresses *"you / your"*.
   - **NEVER in the hook:** Dates, places, or *"X years ago"* upfront; *"according to experts"* / *"a study revealed"*; news-anchor tone; announcing instead of intriguing (*"In this video..."*, *"Let me tell you..."*, *"Watch this"*); talking about the creator; *"one of the most..."*.
   - Pick the strongest hook and use it directly — do not offer alternatives or ask the user to choose.
3. **The Body & Payoff (Every Sentence Must Be Visualizable):**
   - **Spoken rhythm:** Short sentences linked with *"so"*, *"that's why"*, *"but"*—clear enough for a 10-year-old. Always use the **exact same name** for each thing throughout the video.
   - **Curiosity thread:** Each sentence answers the gap left by the previous one and opens the next; save the full answer for the end.
   - **Every sentence shows action:** Something drops, breaks, grows, fills, or compares to an everyday object. If you can't picture it happening on screen, rewrite or cut it.
   - **Mid-video "wait, what?!" moment:** Place a second mini-twist halfway through (~20–30 s), right when viewers usually swipe away.
   - **Full-circle twist ending:** Completely answers the hook's question, flips what the viewer assumed, and loops naturally back to the opening image.
   - **1 key word per sentence:** Choose 1 highlight word per sentence for the blue caption pill; reading just the highlighted words in sequence should summarize the story.
4. **Read-Aloud Quality Check Before Delivering:**
   - *"At which sentence would a hurried viewer swipe away?"* -> Add visual action there.
   - *"Does any part sound like a textbook or news broadcast?"* -> Make it shorter and conversational.
   - *"Is it 115–160 words (45–55 s)?"* -> Trim filler so every second earns its place.

---

## 2. Engineering an Explosive Hook (0.00 – 0.65 s) — CRITICAL

Scroll retention is decided in the first **0.5 seconds**. **Never start Beat 1 with the main subject sitting statically in the center of the frame.** Build every opening hook with these four layers firing together:

1. **Fast Physical Entry (`0.02 – 0.55 s`):** Start the hero subject completely off-screen (or plunging from extreme foreground/close-up) and rocket it into place with fast deceleration (`easeOut3`). Add momentum cues: diagonal speed streaks, trailing smoke/dust, splintering fences, water spray, or flying birds.
   - *Example:* In a chase or crash scene, the hero rockets from `x = -860` to `540` over `0.50 s`, smashing through a wooden fence (`SPLINTERS`) with speed lines and dust clouds as it brakes.
2. **Aggressive Camera Hook:** Pair the subject's entry with a **whip-pan or crash-zoom** (e.g., camera starts tightly framed at `scale 1.44–1.50` tracking the incoming trajectory, then whips smoothly back to `1.04` as the subject locks into center). Always paint skies, floors, and seas across wide overscan bounds (`-360..1440`, `-340..2260`) so rapid camera sweeps and shakes never expose empty borders.
3. **Impact Lock & Micro-Shake (`~0.42 – 0.78 s`):** Trigger a short decaying camera shake (`±10–14 px`) when the hero locks into place, synced with a `whoosh` (`0.02 s`) followed by a punchy `boom` / `horn` / `pop` (`~0.46 s`) in `sfx.json`.
4. **Instant Hook Caption (`<= 0.12 s`):** Pop the opening words onto screen within the first 0.15 s (`ADELANTO = 0.06`) so motion, text, and audio hit together.

---

## 3. Visual Style, World Craft & Grounding Rules

### A. Rich Illustrated Worlds & Cinematic Framing
Match a crisp, richly detailed **Flat Illustrated Cartoon** aesthetic with layered environmental storytelling:
- **Color, Light & Atmosphere:** Multi-stop sky and interior gradients (e.g. twilight `#171542 -> #542a68 -> #c1516f -> #ffd58a`; cold vault `#040a17 -> #0d1d36 -> #142c4a`; warm wood-paneled office `#173e42 -> #255d5b -> #143336`), radial sun/sconce/lantern glows, diagonal sunbeam shafts, soft haze bands, edge vignette (`rgba(4,8,18,0.48)`), and brief impact flashes (`0.20–0.45` alpha).
- **Rich World Detail (Zero Bare Rectangles):** Never place characters in front of empty flat shapes on bare gradients. Always craft architectural and environmental details:
  - *Interiors:* subtle diamond wallpaper motifs, wainscoting/dado rails with gold trim, wall sconces with flickering radial halos, framed charts/paintings, perspective floorboards, supply crates, glassware/decanters, hanging lanterns.
  - *Exteriors & Landscapes:* distant mountain ridges, pine tree horizons, stone chimneys with rising smoke, shingled roofs, paned glowing windows, split-rail fences, telegraph poles with sagging wires, gravel pebbles along dirt roads, golden sunset reflections in water.
- **3-Plane Depth & Dynamic Composition:** Always layer **Background** (twinkling stars, sun/moon, mountain/skyline silhouettes scrolling slowly), **Midground Hero** (main subject centered cleanly in `y: 620..1480`), and **Dark Foreground Silhouettes / Over-the-Shoulder Framing** (cheering crowd silhouettes, coastal earthworks/sandbags, railings, or foreground wave crests scrolling faster in front). Avoid cramped side-by-side splits where land/water compete in narrow strips; prefer full-width horizons or over-the-shoulder perspectives looking across vast vistas.
- **Continuous Camera & Impact Per Beat:** Never leave the camera frozen—use slow drift, rack pans, or push-ins during holds, and whip-zooms into transitions. Every beat needs one unmistakable visual impact (scale punch, camera shake, stamp slam, shatter, or flash).

### B. Strict Grounding, Spatial Bounds & Zero-Overflow Rules (MANDATORY)
1. **Zero Floating Terrain, Buildings, Flagpoles, or People:**
   - **Full-Width Ground & Cliffs:** Any coastal bluff, meadow, floor, or shore platform MUST extend edge-to-edge across the entire overscan (`-380..1440`) and extend solidly down past the bottom of the screen (`y = 2260`). Never end a grassy bluff diagonally in mid-air above water.
   - **Calculate Plateau Space Before Placing Props:** When drawing curved islands or hills, define an explicit flat top terrace (`x_left..x_right` at `y_terrace`) wide enough to hold ALL buildings, trees, characters, and flagpoles inside its bounds with safe margin. Every building needs a foundation/stone step seated inside the grass, and every flagpole `yBase` must sink **inside** the solid turf (with an earth mound socket when planted in grass), NEVER hovering above a curved slope.
   - **Waterlines & Ships:** Sea horizons must start cleanly at the distant shoreline (`y_horizon`), never leaving ships perched on top of trees or sky. Always interleave ships **between** rolling wave layers (`back wave -> distant ships -> mid wave -> foreground ships -> near wave`) with white waterline wake foam at the hull bottom.
   - **Characters Inside Vehicles:** Whenever drawing drivers or passengers seated inside cars, carriages, or boats, ALWAYS pass `{ noLegs: true, noShadow: true }` so stick legs NEVER poke underneath the chassis!
   - **Horizontal Ground Contact Shadows:** Shadows ALWAYS lie flat on the horizontal ground plane (`y = groundY`). When a character or animal falls/collapses/sleeps, NEVER rotate a standing vertical shadow onto its side—use `drawCollapsedCharacter` which anchors a widening horizontal ellipse directly on the dirt beneath the resting body.
2. **Exact Text & Box Auto-Measurement (`drawBadgeBox` & `drawStamp`):**
   - **STRICTLY FORBIDDEN:** Hardcoding fixed box widths (`roundRect(-185, ...)`) around illustration labels like `"84 CANNONS"`, `"12 YEARS LATER"`, `"5 WARSHIPS • 2,000+ TROOPS"`, or stamps!
   - **Mandatory Solution:** ALWAYS use `drawBadgeBox` (and `drawStamp` built on top of it), which sets `ctx.font`, measures exact pixel width (`ctx.measureText(text).width`) and vertical glyph bounds (`actualBoundingBoxAscent + actualBoundingBoxDescent`) for every line, scales down proportionally only if `rawMaxW > maxWidth`, and pads the enclosing rounded rectangle around the measured text. This guarantees horizontal or vertical text overflow is mathematically impossible.
3. **Safe Modulo & Positive Radius Guards:**
   - Always compute cyclic animations (`smoke`, `waves`, `sweat`, `sparkles`, `embers`) with `const posMod = (v, m) => ((v % m) + m) % m;` rather than raw `%` (which returns negative numbers in JS whenever `t - start < 0`, causing `IndexSizeError` in `ctx.arc`).
   - Guard radial glows (`if (r <= 0.1) return;`) and wrap dynamic `arc()` radii in `Math.max(1, ...)`.

#### Mandatory Spatial Auto-Badge & Safe Math Helpers (USE VERBATIM)

```js
const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
const lerp = (a, b, u) => a + (b - a) * u;
const rango = (t, a, b) => clamp((t - a) / (b - a), 0, 1);
const smooth = u => u * u * (3 - 2 * u);
const easeOut3 = u => 1 - Math.pow(1 - clamp(u, 0, 1), 3);
const easeOutBack = u => {
  const c1 = 1.70158, c3 = c1 + 1;
  const x = clamp(u, 0, 1) - 1;
  return 1 + c3 * x * x * x + c1 * x * x;
};
const posMod = (v, m) => ((v % m) + m) % m;

function drawRadialGlow(x, y, r, colInner, colOuter) {
  if (r <= 0.1) return;
  const g = ctx.createRadialGradient(x, y, 0, x, y, r);
  g.addColorStop(0, colInner);
  g.addColorStop(1, colOuter);
  ctx.fillStyle = g;
  ctx.beginPath();
  ctx.arc(x, y, r, 0, Math.PI * 2);
  ctx.fill();
}

function drawBadgeBox(cx, cy, lines, opts = {}) {
  const padX = opts.padX !== undefined ? opts.padX : 36;
  const padY = opts.padY !== undefined ? opts.padY : 24;
  const gap = opts.gap !== undefined ? opts.gap : 10;
  const radius = opts.radius !== undefined ? opts.radius : 22;
  const bg = opts.bg || '#14202b';
  const stroke = opts.stroke !== undefined ? opts.stroke : '#ffc94a';
  const lineW = opts.lineWidth || 6;
  const maxWidth = opts.maxWidth || 780;

  const measured = lines.map(l => {
    ctx.font = l.font;
    const m = ctx.measureText(l.text);
    const asc = m.actualBoundingBoxAscent || (l.size * 0.72);
    const desc = m.actualBoundingBoxDescent || (l.size * 0.18);
    return { text: l.text, font: l.font, color: l.color, w: m.width, asc, desc, h: asc + desc };
  });

  const rawMaxW = Math.max(...measured.map(m => m.w));
  const fitScale = rawMaxW > maxWidth ? (maxWidth / rawMaxW) : 1;
  const boxW = Math.max(opts.minW || 0, rawMaxW * fitScale + padX * 2);
  const totalTextH = measured.reduce((acc, m, i) => acc + m.h * fitScale + (i ? gap : 0), 0);
  const boxH = Math.max(opts.minH || 0, totalTextH + padY * 2);

  ctx.save();
  ctx.translate(cx, cy);
  if (opts.rot) ctx.rotate(opts.rot);
  if (opts.scale !== undefined) ctx.scale(opts.scale, opts.scale);
  if (opts.alpha !== undefined) ctx.globalAlpha = opts.alpha;

  if (opts.shadow) {
    ctx.fillStyle = 'rgba(0,0,0,0.28)';
    ctx.beginPath(); ctx.roundRect(-boxW / 2 + 8, -boxH / 2 + 10, boxW, boxH, radius); ctx.fill();
  }

  ctx.fillStyle = bg;
  ctx.beginPath(); ctx.roundRect(-boxW / 2, -boxH / 2, boxW, boxH, radius); ctx.fill();
  if (stroke) {
    ctx.strokeStyle = stroke; ctx.lineWidth = lineW; ctx.stroke();
  }
  if (opts.innerStroke) {
    ctx.strokeStyle = opts.innerStroke; ctx.lineWidth = 4;
    ctx.beginPath(); ctx.roundRect(-boxW / 2 + 14, -boxH / 2 + 14, boxW - 28, boxH - 28, Math.max(8, radius - 8)); ctx.stroke();
  }

  let curY = -totalTextH / 2;
  ctx.textAlign = 'center';
  ctx.textBaseline = 'alphabetic';
  for (let i = 0; i < measured.length; i++) {
    const m = measured[i];
    ctx.save();
    ctx.translate(0, curY + m.asc * fitScale);
    ctx.scale(fitScale, fitScale);
    ctx.font = m.font;
    ctx.fillStyle = m.color;
    ctx.fillText(m.text, 0, 0);
    ctx.restore();
    curY += m.h * fitScale + gap;
  }
  ctx.restore();
}

function drawStamp(cx, cy, label, col, scale, rot, alpha) {
  if (alpha <= 0.01) return;
  drawBadgeBox(cx, cy, [
    { text: label, font: "800 68px 'Figtree', sans-serif", size: 68, color: col }
  ], {
    bg: 'rgba(255,255,255,0.16)',
    stroke: col,
    innerStroke: col,
    lineWidth: 12,
    padX: 44,
    padY: 30,
    radius: 22,
    scale,
    rot,
    alpha
  });
}
```

### C. Synchronized Cloth-Waving Flags Standard (ALWAYS USE THIS METHOD)
Never draw straight `fillRect` stripes or rigid lines inside a waving flag contour—when the border ripples while the inner design stays static, the flag breaks visually. Always use `drawWavingClothBase`, `drawWaveBand`, and `drawWaveDiag`, where:
1. Both the outer cloth silhouette AND every internal horizontal stripe, vertical band, canton, star, or diagonal cross deform along the exact same sinusoidal wave `waveY(u) = Math.sin(u * Math.PI * 2.2 - t * 6.5 + phaseShift) * (u * 7.5)` anchored at `u = 0` on the flagpole.
2. Fabric wave shading (`cos` slope highlights/shadows) rides seamlessly across the cloth crests.
3. The flagpole draws from `(0, 0)` (planted solidly in ground/tent peak, with an optional earth mound socket) UP to `(0, -poleH)`.

#### Mandatory Flag Code (USE VERBATIM — ADAPT WITH `drawWaveBand` / `drawWaveDiag` FOR ANY COUNTRY)

```js
function drawWavingClothBase(W, H, t, phaseShift, fillFn) {
  const waveY = u => Math.sin(u * Math.PI * 2.2 - t * 6.5 + phaseShift) * (u * 7.5);
  const N = 14;

  const traceCloth = () => {
    ctx.beginPath();
    for (let i = 0; i <= N; i++) {
      const u = i / N;
      const x = 4 + u * W, y = 8 + waveY(u);
      if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
    }
    for (let i = N; i >= 0; i--) {
      const u = i / N;
      ctx.lineTo(4 + u * W, 8 + H + waveY(u));
    }
    ctx.closePath();
  };

  ctx.save();
  traceCloth();
  ctx.clip();
  fillFn(waveY, N, W, H);
  for (let i = 0; i < N; i++) {
    const u0 = i / N, u1 = (i + 1) / N;
    const slope = Math.cos(u0 * Math.PI * 2.2 - t * 6.5 + phaseShift);
    ctx.fillStyle = slope > 0
      ? `rgba(255,255,255,${0.12 * slope * u0})`
      : `rgba(0,0,0,${-0.16 * slope * u0})`;
    ctx.beginPath();
    ctx.moveTo(4 + u0 * W, 6 + waveY(u0));
    ctx.lineTo(4 + u1 * W + 1, 6 + waveY(u1));
    ctx.lineTo(4 + u1 * W + 1, 10 + H + waveY(u1));
    ctx.lineTo(4 + u0 * W, 10 + H + waveY(u0));
    ctx.closePath();
    ctx.fill();
  }
  ctx.restore();

  traceCloth();
  ctx.strokeStyle = '#141216'; ctx.lineWidth = 4; ctx.lineJoin = 'round';
  ctx.stroke();
}

function drawWaveBand(u0, u1, yTop, yBot, col, waveY, W) {
  const seg = 10;
  ctx.fillStyle = col;
  ctx.beginPath();
  for (let i = 0; i <= seg; i++) {
    const u = lerp(u0, u1, i / seg);
    const x = 4 + u * W, y = 8 + yTop + waveY(u);
    if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
  }
  for (let i = seg; i >= 0; i--) {
    const u = lerp(u0, u1, i / seg);
    ctx.lineTo(4 + u * W, 8 + yBot + waveY(u));
  }
  ctx.closePath();
  ctx.fill();
}

function drawWaveDiag(yL0, yL1, yR0, yR1, col, waveY, W) {
  const seg = 12;
  ctx.fillStyle = col;
  ctx.beginPath();
  for (let i = 0; i <= seg; i++) {
    const u = i / seg;
    const x = 4 + u * W, y = 8 + lerp(yL0, yR0, u) + waveY(u);
    if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
  }
  for (let i = seg; i >= 0; i--) {
    const u = i / seg;
    ctx.lineTo(4 + u * W, 8 + lerp(yL1, yR1, u) + waveY(u));
  }
  ctx.closePath();
  ctx.fill();
}

function drawFlagUS(x, yBase, poleH, sc, t, mound) {
  if (sc <= 0.01) return;
  ctx.save();
  ctx.translate(x, yBase); ctx.scale(sc, sc);
  if (mound) {
    ctx.fillStyle = '#2d4d25'; ctx.strokeStyle = '#141216'; ctx.lineWidth = 3.5;
    ctx.beginPath(); ctx.ellipse(0, 2, 18, 6, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  }
  ctx.fillStyle = '#5c3824'; ctx.strokeStyle = '#141216'; ctx.lineWidth = 3;
  ctx.fillRect(-4, -poleH, 8, poleH + 4); ctx.strokeRect(-4, -poleH, 8, poleH + 4);
  ctx.fillStyle = '#ffc94a'; ctx.beginPath(); ctx.arc(0, -poleH, 8, 0, Math.PI * 2); ctx.fill(); ctx.stroke();

  ctx.translate(0, -poleH);
  const W = 94, H = 56;
  drawWavingClothBase(W, H, t, 0, (waveY) => {
    drawWaveBand(0, 1, 0, H, '#f5ede0', waveY, W);
    for (let s = 0; s < 4; s++) {
      drawWaveBand(0, 1, s * 14, s * 14 + 7.5, '#d7283a', waveY, W);
    }
    drawWaveBand(0, 0.44, 0, 31, '#1e3a68', waveY, W);
    ctx.fillStyle = '#ffffff';
    for (let r = 0; r < 3; r++) {
      for (let c = 0; c < 4; c++) {
        const u = 0.07 + c * 0.095;
        ctx.beginPath();
        ctx.arc(4 + u * W, 14 + r * 8 + waveY(u), 1.6, 0, Math.PI * 2);
        ctx.fill();
      }
    }
  });
  ctx.restore();
}

function drawFlagUK(x, yBase, poleH, sc, t, mound) {
  if (sc <= 0.01) return;
  ctx.save();
  ctx.translate(x, yBase); ctx.scale(sc, sc);
  if (mound) {
    ctx.fillStyle = '#2d4d25'; ctx.strokeStyle = '#141216'; ctx.lineWidth = 3.5;
    ctx.beginPath(); ctx.ellipse(0, 2, 18, 6, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  }
  ctx.fillStyle = '#5c3824'; ctx.strokeStyle = '#141216'; ctx.lineWidth = 3;
  ctx.fillRect(-4, -poleH, 8, poleH + 4); ctx.strokeRect(-4, -poleH, 8, poleH + 4);
  ctx.fillStyle = '#ffc94a'; ctx.beginPath(); ctx.arc(0, -poleH, 8, 0, Math.PI * 2); ctx.fill(); ctx.stroke();

  ctx.translate(0, -poleH);
  const W = 94, H = 56;
  drawWavingClothBase(W, H, t, 1.5, (waveY) => {
    drawWaveBand(0, 1, 0, H, '#1e3a68', waveY, W);
    drawWaveDiag(-5, 7, H - 7, H + 5, '#ffffff', waveY, W);
    drawWaveDiag(H - 7, H + 5, -5, 7, '#ffffff', waveY, W);
    drawWaveDiag(-2, 4, H - 4, H + 2, '#d7283a', waveY, W);
    drawWaveDiag(H - 4, H + 2, -2, 4, '#d7283a', waveY, W);
    drawWaveBand(0, 1, H / 2 - 8, H / 2 + 8, '#ffffff', waveY, W);
    drawWaveBand(0.41, 0.59, 0, H, '#ffffff', waveY, W);
    drawWaveBand(0, 1, H / 2 - 4.5, H / 2 + 4.5, '#d7283a', waveY, W);
    drawWaveBand(0.45, 0.55, 0, H, '#d7283a', waveY, W);
  });
  ctx.restore();
}
```

### D. Cute Thick-Outlined Human Character Standard (MANDATORY FOR ALL HUMANS)

Every human character (protagonists, side characters, soldiers, officials, background crowds) MUST use this exact signature cartoon rig style:

1. **Core Visual Signature:**
   - **Giant Rounded Oval Head (`rx = 102, ry = 92`):** Thick crisp `#141216` black outline (`7.5 px`), soft hair cap with curved bangs swoop & subtle glossy crescent (`rgba(255,255,255,0.11)`), small vertical oval black eyes (`6.2 × 8.5`) with a crisp white glint dot (`r = 2.5`), curved arched eyebrows, **two soft coral-peach cheek blush ovals (`rgba(234,142,110,0.78)`)**, and expressive mouth (`happy` U-smile, `grumpy` flat line, `angry` gritted box, `shock` O-mouth, `panting` tongue, `sleep` tiny circle, `sick`/`dizzy` wavy line).
   - **Pill/Capsule Torso (`roundRect(-62, -120, 124, 152, 54)`):** Subtle left shading band (`rgba(0,0,0,0.09)`) + thick `#141216` outline (`7.5 px`). Supports multiple clean outfits (`'hoodie'` with U-drawstrings & kangaroo pocket, `'coat'`/`'suit'` with white V-neck collar & tie, `'singlet'` with shorts & race `bib`, `'farmer'` overalls, `'soldier'` tunic with cross-belt & brass buckle, `'admiral'` with gold epaulets, `'mailman'` satchel strap).
   - **Stick Limbs & Round Hands/Oval Feet:**
     - Arms: Solid `#141216` quadratic curve (`lineWidth = 13.5`, `lineCap = 'round'`) ending in circular skin-colored hands (`r = 14.5`, `#141216` stroke `6.5 px`).
     - Legs: Solid `#141216` quadratic knee-bent curves (`lineWidth = 15`, `lineCap = 'round'`) ending in dark oval shoes (`ellipse(fx, fy+7, 13, 17)`).
2. **Forward Stride Physics (NEVER Moonwalk!):**
   - `x(θ) = sin(θ) * amp`, so forward horizontal velocity is `dx/dθ = cos(θ) > 0`.
   - Therefore, foot lift MUST use **`Math.max(0, Math.cos(phase)) * liftAmp`**—lifting ONLY during forward swing (`cos > 0`) and staying planted at `0` while pushing backward (`cos <= 0`)!
   - Knee bends strictly **forward** (`kx = hipX + sx * 0.52 + 4 + lift * 0.65`), and arms swing in **opposite phase** to legs (`armSwing = Math.sin(walkPhase) * 30`).
   - When `moving` is `false` (standing still), BOTH feet rest completely flat on the ground (`amp = 0, liftAmp = 0`).
3. **Exact Pose Cookbook (Special Positions):**
   - **Standing Idle:** `moving: false` (both feet flat on ground, horizontal ground shadow below feet).
   - **Walking / Running:** `moving: true, walkPhase: t * speed` (e.g. `10–14` walking, `18–22` sprinting), optional `bodyLean: 0.15` for fast sprints.
   - **Seated Inside Vehicle (Car, Boat, Carriage):** `{ noLegs: true, noShadow: true }` — NEVER let legs poke out under a vehicle chassis! Draw the seat backrest behind the character and the car door/hull in front of their lower torso.
   - **Collapsed / Sleeping on Ground (`drawCollapsedCharacter`):** NEVER rotate a standing rig like a rigid plank with a vertical shadow! Use `drawCollapsedCharacter(x, groundY, s, prog, opts)` which transitions from knee-buckling (`0..0.25`) into a comfortable side-lying pose (`0.25..1.0`) with bent resting knees, limp/tucked nap arm (`napArm: true`), tilted head, and a **flat horizontal ground contact shadow anchored directly at `groundY`**.
   - **Dangling / Carried in Mid-Air:** `{ dangling: true, noShadow: true }` — legs trail softly beneath torso while held up by companions.
   - **Cramping / Holding Injury:** `{ cramp: true, moving: false, frontArm: { sx:-52, sy:-84, ex:-18, ey:-18, wx:28, wy:56 } }`.
   - **Holding Spyglass / Rifle / Bugle / Mugs / Clipboard:** Customize `frontArm` & `backArm` `{ sx, sy, ex, ey, wx, wy }` in local character coordinates (`hip = (0,0)`, `shoulders ≈ (±52, -84)`, `eye level ≈ (0, -212)`), and anchor the prop cleanly to the hand position `(wx, wy)`.

#### Mandatory Cute Human Character Code (USE VERBATIM — DO NOT ALTER)

```js
// --- 1. STICK ARM & ROUND HAND ---
function drawCuteStickArm(sx, sy, ex, ey, wx, wy, skinCol) {
  ctx.save();
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';
  ctx.strokeStyle = '#141216';
  ctx.lineWidth = 13.5;
  ctx.beginPath();
  ctx.moveTo(sx, sy);
  ctx.quadraticCurveTo(ex, ey, wx, wy);
  ctx.stroke();

  ctx.beginPath();
  ctx.arc(wx, wy, 14.5, 0, Math.PI * 2);
  ctx.fillStyle = skinCol;
  ctx.fill();
  ctx.lineWidth = 6.5;
  ctx.strokeStyle = '#141216';
  ctx.stroke();
  ctx.restore();
}

// --- 2. STICK LEGS & OVAL SHOES (FIXED FORWARD STRIDE & SPECIAL POSES) ---
function drawCuteStickLegs(walkPhase, legLen, moving, dangling, cramp, kneeBend) {
  const len = legLen || 104;
  const amp = moving ? 28 : 0;
  const liftAmp = moving ? 19 : 0;

  // Forward stride physics: foot lifts ONLY when swinging forward (cos > 0), planted on push-off (cos <= 0)
  const ph1 = walkPhase;
  const ph2 = walkPhase + Math.PI;
  const sx1 = Math.sin(ph1) * amp;
  const sx2 = Math.sin(ph2) * amp;
  const lift1 = Math.max(0, Math.cos(ph1)) * liftAmp;
  const lift2 = Math.max(0, Math.cos(ph2)) * liftAmp;

  const legs = [
    { hx: -24, sx: sx1, ly: lift1, isCramp: false },
    { hx: 24,  sx: sx2, ly: lift2, isCramp: !!cramp }
  ];

  for (let i = 0; i < legs.length; i++) {
    const L = legs[i];
    ctx.save();
    ctx.lineCap = 'round';
    ctx.lineJoin = 'round';
    ctx.strokeStyle = '#141216';
    ctx.lineWidth = 15;

    let fx, fy, shoeAng = 0;
    const kb = kneeBend || 0;
    if (L.isCramp) {
      fx = L.hx + 36;
      fy = 18 + len * 0.52;
      ctx.beginPath();
      ctx.moveTo(L.hx, 22);
      ctx.quadraticCurveTo(L.hx + 52, 26, fx, fy);
      ctx.stroke();
      shoeAng = 0.28;
    } else if (dangling) {
      fx = L.hx + Math.sin(walkPhase + i * 2) * 14;
      fy = 20 + len;
      ctx.beginPath();
      ctx.moveTo(L.hx, 22);
      ctx.quadraticCurveTo(L.hx + fx * 0.15, 22 + len * 0.5, fx, fy);
      ctx.stroke();
    } else {
      fx = L.hx + L.sx;
      fy = 20 + len * (1 - kb * 0.35) - L.ly;
      const kx = L.hx + L.sx * 0.52 + (moving ? (4 + L.ly * 0.65) : kb * 24);
      const ky = 20 + (fy - 20) * 0.5 - L.ly * 0.35;
      ctx.beginPath();
      ctx.moveTo(L.hx, 22);
      ctx.quadraticCurveTo(kx, ky, fx, fy);
      ctx.stroke();
      shoeAng = L.ly > 2 ? -0.18 : 0;
    }

    ctx.fillStyle = '#141216';
    ctx.beginPath();
    ctx.ellipse(fx + (moving ? 5 : 2), fy + 7, 13, 17, shoeAng, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }
}

// --- 3. CUTE ROUNDED HEAD, BLUSH, GLOSSY EYES & HATS ---
function drawCuteHead(opts) {
  const skinCol = opts.skinCol || '#f8d4ad';
  const hairCol = opts.hairCol || '#332018';
  const hat = opts.hat || 'hair'; // 'hair'|'beanie'|'straw'|'tophat'|'boater'|'cap'|'kepi'|'shako'|'bicorne'|'sweatband'
  const hatCol = opts.hatCol || '#252936';
  const expr = opts.expr || 'happy'; // 'happy'|'grumpy'|'angry'|'shock'|'dizzy'|'sleep'|'panting'|'sick'
  const blink = opts.blink || 0;
  const lookX = opts.lookX || 0;
  const lookY = opts.lookY || 0;
  const mustache = !!opts.mustache;
  const glasses = !!opts.glasses;
  const monocle = !!opts.monocle;
  const sweat = opts.sweat || 0;
  const walkPhase = opts.walkPhase || 0;

  ctx.beginPath();
  ctx.ellipse(0, 0, 102, 92, 0, 0, Math.PI * 2);
  ctx.fillStyle = expr === 'sick' ? '#cde29e' : skinCol;
  ctx.fill();

  ctx.save();
  ctx.beginPath();
  ctx.ellipse(0, 0, 102, 92, 0, 0, Math.PI * 2);
  ctx.clip();
  if (hat === 'beanie') {
    ctx.fillStyle = hatCol;
    ctx.fillRect(-110, -104, 220, 62);
    ctx.fillStyle = 'rgba(255,255,255,0.10)';
    ctx.beginPath(); ctx.ellipse(-10, -68, 46, 12, 0, 0, Math.PI * 2); ctx.fill();
  } else {
    ctx.fillStyle = hairCol;
    ctx.beginPath(); ctx.ellipse(0, -64, 108, 48, 0, 0, Math.PI * 2); ctx.fill();
    ctx.beginPath();
    ctx.moveTo(-105, -42);
    ctx.quadraticCurveTo(-20, -66, 22, -46);
    ctx.quadraticCurveTo(68, -38, 105, -52);
    ctx.lineTo(105, -98); ctx.lineTo(-105, -98); ctx.closePath();
    ctx.fill();
    ctx.fillStyle = 'rgba(255,255,255,0.11)';
    ctx.beginPath(); ctx.ellipse(-18, -68, 52, 13, -0.08, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 6;
    ctx.beginPath();
    ctx.moveTo(-105, -42);
    ctx.quadraticCurveTo(-18, -64, 24, -46);
    ctx.quadraticCurveTo(72, -38, 105, -50);
    ctx.stroke();
  }
  ctx.restore();

  ctx.lineWidth = 7.5;
  ctx.strokeStyle = '#141216';
  ctx.beginPath();
  ctx.ellipse(0, 0, 102, 92, 0, 0, Math.PI * 2);
  ctx.stroke();

  if (hat === 'beanie') {
    ctx.fillStyle = hatCol;
    ctx.beginPath(); ctx.roundRect(-105, -58, 210, 22, 10); ctx.fill(); ctx.stroke();
  } else if (hat === 'straw') {
    ctx.fillStyle = '#ebca75';
    ctx.beginPath(); ctx.roundRect(-64, -118, 128, 46, 14); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#3b6a42'; ctx.fillRect(-62, -88, 124, 14);
    ctx.fillStyle = '#ebca75';
    ctx.beginPath(); ctx.ellipse(0, -70, 122, 18, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  } else if (hat === 'boater') {
    ctx.fillStyle = '#f2d07b';
    ctx.beginPath(); ctx.roundRect(-68, -118, 136, 48, 12); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#d7283a'; ctx.fillRect(-65, -88, 130, 14);
    ctx.fillStyle = '#f2d07b';
    ctx.beginPath(); ctx.roundRect(-106, -74, 212, 18, 9); ctx.fill(); ctx.stroke();
  } else if (hat === 'tophat') {
    ctx.fillStyle = '#23202a';
    ctx.beginPath(); ctx.roundRect(-62, -142, 124, 72, 12); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#d7283a'; ctx.fillRect(-59, -90, 118, 14);
    ctx.fillStyle = '#23202a';
    ctx.beginPath(); ctx.roundRect(-98, -74, 196, 18, 9); ctx.fill(); ctx.stroke();
  } else if (hat === 'cap') {
    ctx.fillStyle = '#244673';
    ctx.beginPath(); ctx.arc(0, -56, 86, Math.PI, 0); ctx.closePath(); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#141216';
    ctx.beginPath(); ctx.roundRect(-24, -60, 124, 18, 9); ctx.fill();
  } else if (hat === 'kepi') {
    ctx.fillStyle = '#1e3a68';
    ctx.beginPath(); ctx.roundRect(-78, -104, 156, 46, 14); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#141216';
    ctx.beginPath(); ctx.roundRect(-18, -64, 112, 18, 8); ctx.fill();
  } else if (hat === 'shako') {
    ctx.fillStyle = '#1d2230';
    ctx.beginPath(); ctx.roundRect(-68, -128, 136, 68, [48, 48, 8, 8]); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#ffc94a';
    ctx.beginPath(); ctx.arc(0, -90, 14, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#141216';
    ctx.beginPath(); ctx.roundRect(-84, -64, 168, 16, 8); ctx.fill();
  } else if (hat === 'bicorne') {
    ctx.fillStyle = '#1a2742';
    ctx.beginPath();
    ctx.moveTo(-124, -62); ctx.quadraticCurveTo(0, -148, 124, -62);
    ctx.quadraticCurveTo(0, -48, -124, -62); ctx.closePath(); ctx.fill(); ctx.stroke();
    ctx.strokeStyle = '#ffc94a'; ctx.lineWidth = 6;
    ctx.beginPath(); ctx.moveTo(-98, -72); ctx.quadraticCurveTo(0, -124, 98, -72); ctx.stroke();
    ctx.fillStyle = '#ffc94a'; ctx.beginPath(); ctx.arc(0, -82, 12, 0, Math.PI * 2); ctx.fill();
  } else if (hat === 'sweatband') {
    ctx.fillStyle = '#d7283a';
    ctx.beginPath(); ctx.roundRect(-98, -56, 196, 20, 8); ctx.fill();
    ctx.lineWidth = 5.5; ctx.stroke();
  }

  // Peach cheek blushes (signature detail)
  ctx.fillStyle = expr === 'sick'
    ? 'rgba(130,175,90,0.65)'
    : (expr === 'angry' ? 'rgba(220,68,62,0.82)' : 'rgba(234,142,110,0.78)');
  ctx.beginPath();
  ctx.ellipse(-48, 22, 16, 8.5, 0, 0, Math.PI * 2);
  ctx.ellipse(48, 22, 16, 8.5, 0, 0, Math.PI * 2);
  ctx.fill();

  const exOff = lookX * 5, eyOff = lookY * 4;
  [-29, 29].forEach(ex => {
    const ey = 2;
    if (expr === 'sleep') {
      ctx.strokeStyle = '#141216'; ctx.lineWidth = 5; ctx.lineCap = 'round';
      ctx.beginPath(); ctx.arc(ex, ey, 10, 0.2, Math.PI - 0.2); ctx.stroke();
    } else if (expr === 'dizzy') {
      ctx.fillStyle = '#ffffff';
      ctx.beginPath(); ctx.arc(ex, ey, 14, 0, Math.PI * 2); ctx.fill();
      ctx.lineWidth = 4; ctx.strokeStyle = '#141216'; ctx.stroke();
      ctx.beginPath();
      for (let a = 0; a < 11; a++) {
        const ang = a * 0.9 + walkPhase * 2, rr = a * 1.1;
        if (a === 0) ctx.moveTo(ex + Math.cos(ang) * rr, ey + Math.sin(ang) * rr);
        else ctx.lineTo(ex + Math.cos(ang) * rr, ey + Math.sin(ang) * rr);
      }
      ctx.lineWidth = 3; ctx.stroke();
    } else if (blink > 0.5) {
      ctx.strokeStyle = '#141216'; ctx.lineWidth = 5; ctx.lineCap = 'round';
      ctx.beginPath(); ctx.moveTo(ex - 9, ey); ctx.lineTo(ex + 9, ey); ctx.stroke();
    } else {
      if (expr === 'shock') {
        ctx.fillStyle = '#ffffff';
        ctx.beginPath(); ctx.ellipse(ex, ey, 12, 14, 0, 0, Math.PI * 2); ctx.fill();
        ctx.lineWidth = 4; ctx.strokeStyle = '#141216'; ctx.stroke();
      }
      ctx.fillStyle = '#141216';
      ctx.beginPath();
      ctx.ellipse(ex + exOff, ey + eyOff, expr === 'shock' ? 6.5 : 6.2, expr === 'shock' ? 8 : 8.5, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#ffffff';
      ctx.beginPath();
      ctx.arc(ex + exOff - 2, ey + eyOff - 3, 2.5, 0, Math.PI * 2);
      ctx.fill();
    }
  });

  ctx.strokeStyle = '#141216'; ctx.lineWidth = 5; ctx.lineCap = 'round';
  if (expr === 'angry' || expr === 'grumpy') {
    ctx.beginPath();
    ctx.moveTo(-42, -20); ctx.lineTo(-16, -9);
    ctx.moveTo(42, -20); ctx.lineTo(16, -9);
    ctx.stroke();
  } else if (expr !== 'sleep') {
    const lift = expr === 'shock' ? -8 : 0;
    ctx.beginPath(); ctx.arc(-29, -12 + lift, 11, Math.PI * 1.15, Math.PI * 1.85); ctx.stroke();
    ctx.beginPath(); ctx.arc(29, -12 + lift, 11, Math.PI * 1.15, Math.PI * 1.85); ctx.stroke();
  }

  if (glasses) {
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 4;
    ctx.beginPath();
    ctx.arc(-29, 2, 19, 0, Math.PI * 2);
    ctx.arc(29, 2, 19, 0, Math.PI * 2);
    ctx.moveTo(-10, 2); ctx.lineTo(10, 2);
    ctx.stroke();
  }
  if (monocle) {
    ctx.strokeStyle = '#ffc94a'; ctx.lineWidth = 4.5;
    ctx.beginPath(); ctx.arc(29, 2, 20, 0, Math.PI * 2); ctx.stroke();
    ctx.lineWidth = 2.5;
    ctx.beginPath(); ctx.moveTo(48, 8); ctx.quadraticCurveTo(58, 36, 44, 62); ctx.stroke();
  }
  if (mustache) {
    ctx.fillStyle = hairCol;
    ctx.beginPath();
    ctx.moveTo(0, 18); ctx.quadraticCurveTo(-22, 12, -34, 26); ctx.quadraticCurveTo(-14, 30, 0, 24);
    ctx.quadraticCurveTo(14, 30, 34, 26); ctx.quadraticCurveTo(22, 12, 0, 18); ctx.fill();
    ctx.lineWidth = 3.5; ctx.strokeStyle = '#141216'; ctx.stroke();
  }

  ctx.strokeStyle = '#141216'; ctx.lineWidth = 5; ctx.lineCap = 'round';
  if (expr === 'shock') {
    ctx.fillStyle = '#731b26';
    ctx.beginPath(); ctx.ellipse(0, 28, 12, 15, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  } else if (expr === 'angry') {
    ctx.fillStyle = '#731b26';
    ctx.beginPath(); ctx.roundRect(-18, 20, 36, 16, 6); ctx.fill(); ctx.stroke();
  } else if (expr === 'panting') {
    ctx.fillStyle = '#731b26';
    ctx.beginPath(); ctx.ellipse(0, 25, 13, 10, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
    ctx.fillStyle = '#ff7b8a';
    ctx.beginPath(); ctx.ellipse(2, 33, 7, 9, 0, 0, Math.PI); ctx.fill(); ctx.stroke();
  } else if (expr === 'sick' || expr === 'dizzy') {
    ctx.beginPath();
    ctx.moveTo(-16, 26); ctx.quadraticCurveTo(-8, 19, 0, 26); ctx.quadraticCurveTo(8, 33, 16, 26);
    ctx.stroke();
  } else if (expr === 'grumpy') {
    ctx.beginPath(); ctx.moveTo(-12, 24); ctx.lineTo(12, 24); ctx.stroke();
  } else if (expr === 'sleep') {
    ctx.fillStyle = '#731b26';
    ctx.beginPath(); ctx.arc(0, 26, 7, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  } else {
    ctx.beginPath(); ctx.arc(0, 18, 9, 0.25, Math.PI - 0.25); ctx.stroke();
  }

  if (sweat > 0) {
    ctx.fillStyle = '#72dcff';
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 3.5;
    [-86, 86].forEach((sx, idx) => {
      const sy = -36 + posMod(walkPhase * 12 + idx * 14, 28);
      ctx.beginPath();
      ctx.moveTo(sx, sy - 10);
      ctx.quadraticCurveTo(sx + 10, sy + 6, sx, sy + 12);
      ctx.quadraticCurveTo(sx - 10, sy + 6, sx, sy - 10);
      ctx.fill(); ctx.stroke();
    });
  }
}

// --- 4. CAPSULE TORSO & OUTFITS ---
function drawCuteTorso(bodyCol, trimCol, outfit, bib) {
  ctx.save();
  ctx.beginPath();
  ctx.roundRect(-62, -120, 124, 152, 54);
  ctx.fillStyle = bodyCol;
  ctx.fill();

  ctx.save();
  ctx.clip();
  ctx.fillStyle = 'rgba(0,0,0,0.09)';
  ctx.fillRect(-62, -120, 32, 152);

  if (outfit === 'hoodie') {
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 4.5;
    ctx.beginPath();
    ctx.arc(0, -108, 34, 0.25, Math.PI - 0.25);
    ctx.moveTo(-12, -84); ctx.lineTo(-12, -52);
    ctx.moveTo(12, -84); ctx.lineTo(12, -52);
    ctx.stroke();
    ctx.beginPath();
    ctx.moveTo(-38, -32); ctx.lineTo(38, -32);
    ctx.lineTo(48, 8); ctx.lineTo(-48, 8); ctx.closePath();
    ctx.stroke();
  } else if (outfit === 'singlet') {
    ctx.fillStyle = trimCol;
    ctx.fillRect(-66, -18, 132, 55);
    ctx.fillStyle = '#141216';
    ctx.fillRect(-66, -22, 132, 5);
  } else if (outfit === 'farmer') {
    ctx.fillStyle = trimCol;
    ctx.fillRect(-66, -42, 132, 76);
    ctx.fillRect(-40, -120, 20, 82);
    ctx.fillRect(20, -120, 20, 82);
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 4;
    ctx.strokeRect(-26, -32, 52, 34);
    ctx.fillStyle = '#ffc94a';
    ctx.beginPath(); ctx.arc(-30, -36, 5.5, 0, Math.PI * 2); ctx.arc(30, -36, 5.5, 0, Math.PI * 2); ctx.fill();
  } else if (outfit === 'soldier') {
    ctx.fillStyle = trimCol;
    ctx.beginPath(); ctx.moveTo(-58, -108); ctx.lineTo(-34, -118); ctx.lineTo(62, 14); ctx.lineTo(38, 28); ctx.closePath(); ctx.fill();
    ctx.fillStyle = '#141216'; ctx.fillRect(-66, -8, 132, 16);
    ctx.fillStyle = '#ffc94a';
    ctx.beginPath(); ctx.roundRect(-14, -12, 28, 24, 4); ctx.fill();
    [-82, -52, -24].forEach(by => { ctx.beginPath(); ctx.arc(0, by, 5.5, 0, Math.PI * 2); ctx.fill(); });
  } else if (outfit === 'suit' || outfit === 'coat' || outfit === 'admiral') {
    ctx.fillStyle = '#ffffff';
    ctx.beginPath(); ctx.moveTo(-24, -120); ctx.lineTo(24, -120); ctx.lineTo(0, -54); ctx.closePath(); ctx.fill();
    ctx.fillStyle = trimCol;
    ctx.beginPath(); ctx.moveTo(-8, -112); ctx.lineTo(8, -112); ctx.lineTo(11, -34); ctx.lineTo(0, -18); ctx.lineTo(-11, -34); ctx.closePath(); ctx.fill();
    if (outfit === 'admiral') {
      ctx.fillStyle = '#ffc94a';
      ctx.beginPath(); ctx.roundRect(-64, -118, 36, 20, 8); ctx.roundRect(28, -118, 36, 20, 8); ctx.fill();
      ctx.fillStyle = '#d7283a'; ctx.fillRect(-44, -64, 24, 10);
    }
  } else if (outfit === 'mailman') {
    ctx.fillStyle = '#5c3b24';
    ctx.beginPath(); ctx.moveTo(-58, -105); ctx.lineTo(-34, -115); ctx.lineTo(60, 10); ctx.lineTo(36, 26); ctx.closePath(); ctx.fill();
    ctx.strokeStyle = '#141216'; ctx.lineWidth = 4; ctx.stroke();
  }
  ctx.restore();

  ctx.lineWidth = 7.5;
  ctx.strokeStyle = '#141216';
  ctx.beginPath();
  ctx.roundRect(-62, -120, 124, 152, 54);
  ctx.stroke();

  if (bib) {
    ctx.fillStyle = '#ffffff';
    ctx.beginPath(); ctx.roundRect(-30, -88, 60, 44, 6); ctx.fill();
    ctx.lineWidth = 4; ctx.strokeStyle = '#141216'; ctx.stroke();
    ctx.fillStyle = '#141216';
    ctx.font = '800 26px Figtree, sans-serif';
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
    ctx.fillText(bib, 0, -65);
  }
  ctx.restore();
}

// --- 5. UNIVERSAL STANDING / MOVING / SEATED / CARRIED CHARACTER ---
function drawCuteCharacter(x, y, s, opts = {}) {
  const facing = opts.facing || 1;
  const skinCol = opts.skinCol || '#f8d4ad';
  const bodyCol = opts.bodyCol || '#2a8fb0';
  const trimCol = opts.trimCol || '#ffffff';
  const outfit = opts.outfit || 'hoodie';
  const walkPhase = opts.walkPhase !== undefined ? opts.walkPhase : 0;
  const moving = !!opts.moving;
  const noShadow = !!opts.noShadow;
  const noLegs = !!opts.noLegs;
  const bodyLean = opts.bodyLean || 0;
  const legLen = opts.legLen || 104;
  const armWave = opts.armWave || 0;
  const kneeBend = opts.kneeBend || 0;

  ctx.save();
  ctx.translate(x, y);
  ctx.scale(s * facing, s);
  ctx.rotate(bodyLean);

  if (!noShadow && !noLegs) {
    const footY = 26 + legLen * (1 - kneeBend * 0.35) + 8;
    ctx.fillStyle = 'rgba(10, 8, 16, 0.25)';
    ctx.beginPath(); ctx.ellipse(0, footY, 64, 14, 0, 0, Math.PI * 2); ctx.fill();
  }

  const armSwing = moving ? Math.sin(walkPhase) * 30 : 0;
  const backArm = opts.backArm || {
    sx: 50, sy: -84,
    ex: 72 + armSwing * 0.45, ey: -36 - armWave * 40,
    wx: 76 + armSwing * 0.9 + armWave * 18, wy: -4 - armWave * 95
  };
  const frontArm = opts.frontArm || {
    sx: -52, sy: -84,
    ex: -76 - armSwing * 0.45, ey: -36 - armWave * 40,
    wx: -74 - armSwing * 0.9 - armWave * 18, wy: -4 - armWave * 95
  };

  drawCuteStickArm(backArm.sx, backArm.sy, backArm.ex, backArm.ey, backArm.wx, backArm.wy, skinCol);
  if (!noLegs) drawCuteStickLegs(walkPhase, legLen, moving, opts.dangling, opts.cramp, kneeBend);
  drawCuteTorso(bodyCol, trimCol, outfit, opts.bib);
  if (!opts.frontArmBehind) {
    drawCuteStickArm(frontArm.sx, frontArm.sy, frontArm.ex, frontArm.ey, frontArm.wx, frontArm.wy, skinCol);
  }

  const headBob = moving ? Math.sin(walkPhase * 2) * 3.5 : 0;
  ctx.save();
  ctx.translate(0, -214 + headBob);
  drawCuteHead(opts);
  ctx.restore();
  ctx.restore();
}

// --- 6. NATURAL HORIZONTAL COLLAPSE / SLEEP POSE (FLAT GROUND SHADOW) ---
function drawCollapsedCharacter(x, groundY, s, prog, opts = {}) {
  const u = smooth(clamp(prog, 0, 1));
  const facing = opts.facing || 1;
  const skinCol = opts.skinCol || '#f8d4ad';
  const bodyCol = opts.bodyCol || '#eef2f6';
  const trimCol = opts.trimCol || '#2a8fb0';
  const outfit = opts.outfit || 'singlet';

  if (u < 0.25) {
    const kb = u / 0.25;
    drawCuteCharacter(x, groundY - 128 * s + kb * 32 * s, s, Object.assign({}, opts, {
      kneeBend: kb * 0.85,
      bodyLean: kb * 0.25 * facing,
      moving: false
    }));
    return;
  }

  const lieU = smooth((u - 0.25) / 0.75);
  ctx.save();
  ctx.translate(x, groundY);
  ctx.scale(s * facing, s);

  // Flat horizontal ground contact shadow anchored directly at groundY
  ctx.fillStyle = 'rgba(10, 8, 16, 0.27)';
  ctx.beginPath();
  ctx.ellipse(-25, 16, lerp(78, 168, lieU), 18, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.translate(0, lerp(-88, -30, lieU));
  ctx.rotate(lerp(-0.35, -1.46, lieU));

  // Bent resting legs
  ctx.strokeStyle = '#141216'; ctx.lineWidth = 15; ctx.lineCap = 'round';
  ctx.beginPath();
  ctx.moveTo(-22, 22); ctx.quadraticCurveTo(-48, 66, -12, 108);
  ctx.moveTo(22, 22); ctx.quadraticCurveTo(-18, 72, 20, 114);
  ctx.stroke();
  ctx.fillStyle = '#141216';
  ctx.beginPath();
  ctx.ellipse(-8, 112, 16, 12, 0.3, 0, Math.PI * 2);
  ctx.ellipse(24, 118, 16, 12, 0.3, 0, Math.PI * 2);
  ctx.fill();

  drawCuteStickArm(46, -82, 80, -34, 62, 12, skinCol);
  drawCuteTorso(bodyCol, trimCol, outfit, opts.bib);

  if (opts.napArm) {
    drawCuteStickArm(-46, -84, -76, -135, -42, -168, skinCol);
  } else {
    drawCuteStickArm(-48, -84, -82, -26, -64, 24, skinCol);
  }

  ctx.save();
  ctx.translate(-8, -208);
  ctx.rotate(0.22);
  drawCuteHead(opts);
  ctx.restore();
  ctx.restore();
}
```

### E. Captions & Safe Area (Casa Style — CRITICAL RULES)
- **Fixed Location:** Keep all captions centered in the upper safe zone `x: 140..940`, `y ≈ 340..420` (centered at `x = 540`). Never cover characters' faces or enter the bottom UI margin.
- **Typography & Colors:** Always use `Figtree` (`700`, `74 px`). Active unread words in cream `#f3ead8`, thick dark outline `#14202b` (`12 px`, `lineJoin: round`), and already-spoken words dimmed to `#8796a3`.
- **STRICT RULE 1 — Zero Sentence Mixing:** A subtitle block must NEVER contain words from two different sentences. When a sentence ends (with `.`, `!`, `?`, or a sentence break), close the block immediately so the new sentence starts on a fresh block. Prevent single-word orphan blocks at the end of a sentence when possible without crossing sentence boundaries.
- **STRICT RULE 2 — Maximum 1 Highlighted Word Per Block:** Within a single subtitle block there can NEVER be more than one highlighted word simultaneously. At most one key word per block gets the teal-blue rounded pill (`#2a8fb0`) with white text (`#ffffff`). If two key words fall in the same block, only the most important one gets the pill.
- **Short Phrase Bursts:** Group into bursts of 2 to 4 words (max 22 characters).
- **Fixed Word Positions Per Block:** Word `(x, y)` coordinates are computed once per block (and invalidated cleanly once `Figtree` finishes loading via `document.fonts.check`) so words never shift sideways as later words pop in.
- **Anticipation & Bounce Sync:** Each word pops in `0.06 s` ahead of the spoken timestamp (`ADELANTO = 0.06`) with elastic bounce `rebota(u)`, drawn directly inside `renderAt(t)`.

---

## 4. Technical Rules & Canvas Skeleton for `short.html`

1. **Auto-Detectable Duration Metadata (REQUIRED):** Always set **all three** duration markers to the exact length in seconds so `index.html` reads it automatically without user input:
   - `<canvas id="c" width="1080" height="1920" data-duration="50"></canvas>`
   - `const DURATION = 50;`
   - `window.__SHORT_DURATION = DURATION;`
2. **Pure Deterministic `renderAt(t)`:** Because `index.html` steps a virtual clock frame-by-frame, every frame at time `t` must depend **only on `t`**. Precompute random arrays once via seeded `rng(seed)`—never call `Math.random()` inside `renderAt(t)`, never use CSS transitions/animations, and never use external images.
3. **True Offscreen Crossfade (`bufCanvas`):** Keep a hidden `1080×1920` canvas `bufCanvas`. During `0.30 s` scene overlaps, switch `ctx` to `bufCtx` inside a `try { ... } finally { ctx = mainCtx; }` block, render the incoming scene, restore `ctx`, and composite `bufCanvas` with `globalAlpha` so internal `globalAlpha = 1` resets never break transitions.
4. **Complete Code Only:** Always output the entire standalone HTML from `<!doctype html>` to `</html>` with zero placeholders (`...`).

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<title>Short Title</title>
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@500;700;800&display=block" rel="stylesheet">
<style>
html,body{margin:0;padding:0;width:100%;height:100%;overflow:hidden;background:#050a18;display:flex;align-items:center;justify-content:center}
canvas{display:block;width:100%;height:100%;max-width:100vw;max-height:100vh;object-fit:contain;background:#050a18}
</style>
</head>
<body>
<canvas id="c" width="1080" height="1920" data-duration="50"></canvas>
<script>
(function(){
const DURATION = 50;
window.__SHORT_DURATION = DURATION;
const canvas = document.getElementById('c');
let ctx = canvas.getContext('2d');
const bufCanvas = document.createElement('canvas');
bufCanvas.width = 1080; bufCanvas.height = 1920;
const bufCtx = bufCanvas.getContext('2d');
if (!CanvasRenderingContext2D.prototype.roundRect) {
  CanvasRenderingContext2D.prototype.roundRect = function(x,y,w,h,r){
    const rr=Math.min(typeof r==='number'?r:(r&&r[0]||0), Math.abs(w)/2, Math.abs(h)/2);
    this.moveTo(x+rr,y); this.arcTo(x+w,y,x+w,y+h,rr); this.arcTo(x+w,y+h,x,y+h,rr);
    this.arcTo(x,y+h,x,y,rr); this.arcTo(x,y,x+w,y,rr); this.closePath();
  };
}
if (document.fonts && document.fonts.load) {
  document.fonts.load('700 74px "Figtree"').catch(()=>{});
  document.fonts.load('800 84px "Figtree"').catch(()=>{});
}
function rng(a){return function(){a|=0;a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296;}}

// --- SUBTITLES (CASA STYLE) ---
const SUB_CASA = {
  tam: 74,
  font: "700 74px 'Figtree', sans-serif",
  color: "#f3ead8",
  dicho: "#8796a3",
  contorno: "#14202b",
  grosorContorno: 12,
  colorPastilla: "#2a8fb0"
};
const ZONA_SUB = { izquierda: 140, ancho: 800, y: 360 };
const ADELANTO = 0.06;

function rebota(u) { return 1 + 2.8 * Math.pow(u - 1, 3) + 1.8 * Math.pow(u - 1, 2); }
function rango(t, a, b) { return Math.max(0, Math.min(1, (t - a) / (b - a))); }

// Prepares caption blocks: zero sentence mixing, orphan protection, max 1 highlight pill per block
function prepararSubtitulos(words, duracionTotal) {
  const crudos = [];
  let actual = [];
  let letras = 0;

  for (let i = 0; i < words.length; i++) {
    const item = words[i];
    const dice = (item.w || item.dice || '').trim();
    if (!dice) continue;

    const anteriorCorta = actual.length > 0 && /[.!?…]$/.test(actual[actual.length - 1].dice);
    const limiteCaracteres = (letras + dice.length) > 22;
    const limitePalabras = actual.length >= 4;

    if (anteriorCorta || limitePalabras || limiteCaracteres) {
      if (actual.length) crudos.push({ palabras: actual });
      actual = [];
      letras = 0;
    }

    const resalta = !!(item.resalta || item.highlight || item.resaltada);
    actual.push({ dice, desde: item.s ?? item.desde, hasta: item.e ?? item.hasta, resalta });
    letras += dice.length + 1;
  }
  if (actual.length) crudos.push({ palabras: actual });

  // Prevent 1-word orphan block at the end of a sentence without crossing sentence breaks
  for (let i = 1; i < crudos.length; i++) {
    const prev = crudos[i - 1].palabras;
    const curr = crudos[i].palabras;
    const prevCierra = /[.!?…]$/.test(prev[prev.length - 1].dice);
    if (!prevCierra && curr.length === 1 && prev.length >= 3) {
      const moved = prev[prev.length - 1];
      if (moved.dice.length + 1 + curr[0].dice.length <= 22) {
        curr.unshift(prev.pop());
      }
    }
  }

  // Enforce at most 1 highlighted word per block
  const golpes = crudos.map(g => {
    let tieneResaltada = false;
    g.palabras.forEach(w => {
      if (w.resalta) {
        if (tieneResaltada) w.resalta = false;
        else tieneResaltada = true;
      }
    });
    return { palabras: g.palabras };
  });

  golpes.forEach((g, i) => {
    g.desde = Math.max(0, g.palabras[0].desde - ADELANTO);
    const sig = golpes[i + 1];
    g.hasta = sig
      ? Math.min(sig.palabras[0].desde - ADELANTO, g.palabras[g.palabras.length - 1].hasta + 0.65)
      : duracionTotal;
  });
  return golpes;
}

function colocarGolpe(c, g) {
  const fontReady = !!(document.fonts && document.fonts.check && document.fonts.check('700 74px "Figtree"'));
  if (g.sitios && g._fontReady === fontReady) return g.sitios;
  c.font = SUB_CASA.font;
  const anchos = g.palabras.map(w => c.measureText(w.dice).width);
  const hueco = SUB_CASA.tam * 0.28;
  const total = anchos.reduce((acc, w, i) => acc + w + (i ? hueco : 0), 0);
  let x = ZONA_SUB.izquierda + (ZONA_SUB.ancho - total) / 2;
  g.sitios = g.palabras.map((w, i) => {
    const pos = { x, w: anchos[i], y: ZONA_SUB.y };
    x += anchos[i] + hueco;
    return pos;
  });
  g._fontReady = fontReady;
  return g.sitios;
}

function dibujarSubtitulos(c, t, listaGolpes) {
  const g = listaGolpes.find(x => t >= x.desde && t < x.hasta);
  if (!g) return;
  const sitios = colocarGolpe(c, g);

  c.save();
  c.textBaseline = "middle";
  c.lineJoin = "round";

  g.palabras.forEach((w, i) => {
    const sale = w.desde - ADELANTO;
    const u = rango(t, sale, sale + 0.14);
    if (u <= 0) return;

    const s = sitios[i];
    const sig = g.palabras[i + 1];
    const dicha = !w.resalta && sig && t >= sig.desde - ADELANTO;
    const k = 0.74 + 0.26 * rebota(u);

    if (w.resalta) {
      const uMarca = rango(t, sale + 0.03, sale + 0.22);
      const kP = 0.7 + 0.3 * rebota(uMarca);
      const pad = SUB_CASA.tam * 0.22, alto = SUB_CASA.tam * 1.1;
      c.save();
      c.translate(s.x + s.w / 2, s.y);
      c.scale(kP, kP);
      c.globalAlpha = Math.min(1, uMarca * 2);
      c.fillStyle = SUB_CASA.colorPastilla;
      c.beginPath();
      c.roundRect(-s.w / 2 - pad, -alto / 2, s.w + pad * 2, alto, alto / 2);
      c.fill();
      c.restore();
    }

    c.save();
    c.translate(s.x + s.w / 2, s.y + (1 - u) * 16);
    c.scale(k, k);
    c.globalAlpha = Math.min(1, u * 1.6);
    c.font = SUB_CASA.font;

    if (!w.resalta && SUB_CASA.contorno) {
      c.strokeStyle = SUB_CASA.contorno;
      c.lineWidth = SUB_CASA.grosorContorno;
      c.strokeText(w.dice, -s.w / 2, 0);
    }
    c.fillStyle = w.resalta ? "#ffffff" : (dicha ? SUB_CASA.dicho : SUB_CASA.color);
    c.fillText(w.dice, -s.w / 2, 0);
    c.restore();
  });
  c.restore();
}

// Initialize: const listaGolpes = prepararSubtitulos(WORDS_DATA, DURATION);
function renderAt(t){
  t = Math.max(0, Math.min(DURATION, t));
  const cw = canvas.width || 1080, ch = canvas.height || 1920;
  ctx.setTransform(cw/1080, 0, 0, ch/1920, 0, 0);
  ctx.clearRect(0, 0, 1080, 1920);
  const drawFade = (fn, alpha) => {
    if (alpha <= 0.001) return;
    if (alpha >= 0.999) { fn(t); return; }
    const mainCtx = ctx; ctx = bufCtx;
    ctx.setTransform(1, 0, 0, 1, 0, 0); ctx.clearRect(0, 0, 1080, 1920);
    try { fn(t); } finally { ctx = mainCtx; }
    ctx.save(); ctx.globalAlpha = alpha; ctx.drawImage(bufCanvas, 0, 0); ctx.restore();
  };
  /* Call scene functions via renderScene1(t) / drawFade(renderSceneN, alpha), draw vignette, flashes */
  /* Draw Casa-style subtitles on top keeping canvas scaling transform: */
  ctx.setTransform(cw/1080, 0, 0, ch/1920, 0, 0);
  dibujarSubtitulos(ctx, t, listaGolpes);
}
window.renderAt = renderAt;
window.addEventListener('hf-seek', e => { window.__hfControlled = true; renderAt(e.detail.time); });
renderAt(0);
let t0 = null;
function tick(now){
  const ts = (typeof now === 'number' && !Number.isNaN(now)) ? now : performance.now();
  if(t0 === null) t0 = ts;
  const elapsed = (ts - t0)/1000;
  const t = elapsed <= DURATION ? elapsed : (elapsed <= DURATION + 0.05 ? DURATION : elapsed % DURATION);
  if(!window.__hfControlled) renderAt(t);
  requestAnimationFrame(tick);
}
requestAnimationFrame(tick);
})();
</script>
</body>
</html>
```

---

## 5. Sound Design (`sfx.json`)

Always deliver a matching `sfx.json` alongside `short.html`. Built-in procedural `kind` effects synthesized directly by `index.html`:
- **Motion & Impacts:** `whoosh`, `boom`, `impact_ice`, `pop`, `tick`, `glitch`
- **Atmosphere & Props:** `ocean`, `thunder`, `steam`, `horn`, `bell`, `chime`, `bubbles`

```json
{
  "duration": 50.0,
  "voice_gain": 1.0,
  "sfx_gain": 0.9,
  "events": [
    {"kind": "whoosh", "start": 0.02, "duration": 0.65, "gain": 0.85},
    {"kind": "boom", "start": 0.45, "duration": 1.1, "gain": 0.70}
  ]
}
```
