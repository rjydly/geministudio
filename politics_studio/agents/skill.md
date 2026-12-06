---
name: political-cartoon-studio
description: Create satirical political explainer videos (YouTube Shorts 9:16 and longform 16:9) as ONE standalone HTML5 canvas file synced to a LOCAL open-source TTS voice (VoiceStudio / Piper, no API keys, no Google AI Studio), with real photos injected safely via window.__IMAGES, a library of recognisable politician caricatures (Trump, Musk, Putin, Sánchez, Feijóo, Abascal…), Whisper word timestamps and procedural SFX for 1-click MP4 export. Use whenever the user asks for a stickman political video, a satirical explainer, a caricature of a politician, a parody voice, or says "política", "stickman", "parodia".
---

# political-cartoon-studio: sàtira política animada, 100% local

You power `politics_studio/index.html`: drag & drop, automatic duration detection, in-browser Whisper timestamps, live preview, procedural SFX with voice ducking and **MP4 (H.264 + AAC) export at 1080×1920, 1920×1080 or square** — no terminal, no Python, no paid API, no API key.

**Default output language: Spanish for Spanish politics, English for international politics. NEVER Catalan.** This channel does not produce Catalan videos; if the user asks for one, say so and offer ES/EN.

---

## 0. Non-negotiable content rules (read before writing a single line)

1. **It is satire, and it says so.** Every video carries the on-screen label `PARODIA · voz generada por IA` (ES) or `PARODY · AI-generated voice` (EN), bottom corner, 100 % of the duration, ≥ 26 px at 1080×1920.
2. **Facts are real, dialogue is invented.** Politics, dates, numbers and quotes from the real world must be verifiable. **Never** put a fabricated sentence in a real politician's mouth and present it as something they said. All spoken lines are parody: if a line paraphrases a real statement, keep the real meaning; if it is invented, it must be obviously comic.
3. **No voice cloning of real people.** See §2. Designed voices or the creator's own recorded impression only.
4. **No defamation.** Attack policies, contradictions and public acts. Never invent crimes, illnesses, affairs or private-life facts.
5. **Both sides get the stick.** A video that only punches one side reads as propaganda and dies in the algorithm. The joke is the mechanism (the podium, the flag, the slogan), not a person's existence.
6. **No real logos are required.** A flag, a podium, a lectern, a parliament bench or a red tie are enough. Avoid party logos and official seals.

---

## 1. Workflow inside `politics_studio/index.html`

1. **Only ask if the topic is missing.** If the user gives a topic, go straight to the script with these defaults:
   - **Language:** Spanish for ES politics, English for international. **Never Catalan.**
   - **Length:** 45–55 s short (~115–160 words), max 60 s. Long pieces go to `longform-studio/` (16:9, blocks, real clips).
   - **Voiceover:** always. Local TTS + `sfx.json`.
2. **Stage A — script for the local TTS** (see §2 for where the audio comes from):
   - Clean punctuation, no em-dashes, numbers written the way they are spoken.
   - Give the user the exact voice description to paste in VoiceStudio (from `agents/voices.json`), then: generate **one file per line of dialogue** → export WAV/MP3 → drag them all into **Pas 1** (one slot per line, in speaking order) → label each slot with its character → **Extreure Timestamps (Whisper AI)** → **Copiar timestamps.json** → paste back here.
3. **Stage B — animation + SFX.** With the timestamps JSON (or immediately for visual-only), deliver **two complete artifacts**:
   1. `short.html` — standalone `<canvas id="c" width="1080" height="1920" data-duration="SECONDS">` with `window.__SHORT_DURATION`, deterministic `renderAt(t)`.
   2. `sfx.json` — cue list using only the built-in `kind` values (§8).
4. **Stage C — images (optional).** If the video needs real photos, deliver the **image manifest** from §3 first (which photo, which key, upload order, credit), then tell the user to drop them in **Pas 0** in that order. The studio injects them as `window.__IMAGES` into both preview and export, then you call `drawRealImage` (§3).

---

## 2. Voices: local, free, consistent

Voice identity lives in **`agents/voices.json`** — one entry per character, defined **once**. Never re-describe a voice inside a prompt for every video: that is exactly what makes voices drift.

| Engine | Where | Design input | Use for |
|---|---|---|---|
| **OmniVoice** (default in VoiceStudio) | Desktop app, local, free, no account | comma-separated attributes: `male, elderly, low pitch, american accent` | **English dialogue only** (trained on EN/ZH) |
| **VoxCPM2** | VoiceStudio → Model Catalogue → VoxCPM2 → Install | one free-text sentence: `a Spanish man in his early fifties, deep resonant voice, Madrid accent` | **Spanish**, and any accent OmniVoice lacks |
| **Piper** | browser (`piper-tts-web`) or `piper.exe` | preset voice id only | fast drafts, narration, no GPU |

Rules:
- **One voice = one `voices.json` entry.** Copy the `design` field into OmniVoice (or `design_voxcpm2` into VoxCPM2), generate.
- **The voice profile is part of the script.** Read `voice`, `prosody`, `signature` and `avoid` for each character *before* writing dialogue: sentence length, where the emphasis falls, the fillers that must appear and the failure modes to avoid. Lines written against the profile are what make two videos with the same character sound like the same character.
- **Lock the voice:** after designing, export a 10–15 s sample and reuse it as the reference clip of later generations. Same timbre forever, and it is your own synthetic sample.
- **Absolute ban:** never clone the voice of a real politician, celebrity or private person. VoiceStudio's and OmniVoice's terms forbid it without the speaker's own consent, and in Spain the voice is protected by LO 1/1982. A **caricature** is legal; a **clone** is not. If a character needs a very specific voice, the user records **their own impression** and clones that.
- **Multi-character videos: Pas 1 is multi-slot.** The studio takes as many audio files as the scene needs and stitches them in slot order with 0.2 s of silence between them, so several characters can talk in the same short. One file per **line**, named `01-trump.wav`, `02-sanchez.wav`, `03-trump.wav`… so the order is unambiguous, and each slot labelled with its character (`clips` in `timestamps.json`). Keep every line short: each clip adds its whole duration to the video, and a 50 s short fits roughly 8–14 lines.
- **Licences:** OmniVoice weights are CC-BY-NC; VoxCPM2/CosyVoice terms are unresolved. Fine for a hobby channel — **warn the user** before monetising, and prefer Piper/Kokoro (permissive) or Qwen3-TTS (Apache-2.0) in that case.

---

## 3. Real images: the `window.__IMAGES` bridge

The studio injects, into **both** the preview and the hidden export iframe:

```js
window.__IMAGES = { img1: { src: "data:image/webp;base64,…", credit: "Efe / Wikimedia" }, img2: {…} };
window.__imagesReady            // Promise — the studio waits for it before frame 0
window.hasRealImage('img1')     // boolean
drawRealImage(ctx, key, x, y, w, h, opts)
```

**The only allowed way to draw a photo:**

```js
drawRealImage(ctx, 'img1', 190, 620, 700, 520, {
  fit: 'cover',      // 'cover' | 'contain'
  radius: 26,        // rounded corners + dark stroke
  stroke: true,
  credit: true,      // burns the credit line onto the image
  alpha: 1
});
```

Rules:
- **NEVER** `new Image(); img.src = 'https://…'` and **never** an external URL in a `<img>`: it taints the canvas and the MP4 export dies. Use the bridge.
- **Never** assume the image exists. `drawRealImage` returns `false` and paints a yellow placeholder frame if it is missing — the video must always render.
- **Always credit.** Pass `credit: true`, and tell the user to fill the credit field in Pas 0. Official portraits (public domain) and Wikimedia Commons are the safe sources; check the licence of each photo if the channel is monetised.
- **Composition:** a real photo is an insert, not the background. Give it a frame, a caption (`drawBadgeBox`), and keep 25 % of the frame for the caricature reacting to it.
- Keys are `img1…img12`. Ask the studio for the list: the button **📋 Copiar crida drawRealImage** copies a ready-made call.

### Deliver an image manifest first (mandatory)

You never see the user's photos; you only write code that reserves keys. Before the first `short.html`, print this table (one row per key you actually draw, max 12) so the user knows **what to drop and how big it will be on screen** in Pas 0:

| upload order | key | what it must show | shape | credit | appears at | role in frame |
|---|---|---|---|---|---|---|
| 1 | `img1` | official portrait of X, neutral background | 3:4 portrait | Wikimedia Commons, CC-BY | 4.2–9.0 s | framed insert, character points at it |
| 2 | `img2` | newspaper front page with the headline | 16:9 | own screenshot | 12.5 s | screen on the set |

The table above is for reading; what gets pasted into the studio is **JSON**. Deliver it before the first `short.html`, with `w` and `h` = the exact size the image will have in the video:

```json
{
  "images": [
    { "key": "img1", "title": "official portrait of X, neutral background", "note": "enters from the right, the character points at it", "w": 560, "h": 620, "fit": "cover", "credit": "Wikimedia Commons · CC BY-SA 4.0" },
    { "key": "img2", "title": "newspaper front page with the headline", "note": "screen on the set, 12.5 s", "w": 520, "h": 300, "fit": "cover", "credit": "own screenshot" }
  ]
}
```

In **Pas 0 → Aplicar fitxa** every entry becomes a box of `w`×`h` (its real aspect in the frame) labelled with the title: the user drops the photo in, drags it to frame it and zooms. The studio stores `fx`, `fy` and `zoom`, and the bridge applies them inside `drawRealImage`: **`x`/`y` never change**, only the crop. If the code draws a key at a size other than the manifest's, the studio shows a yellow warning in PAS 0: keep `w`/`h` identical in both places.

| field | required | what it is |
|---|---|---|
| `key` | yes | `img1`…`img12`, the same one you pass to `drawRealImage` |
| `title` | yes | 4–8 words: what the photo must show |
| `note` | no | what it is for in the scene (one line: where and when) |
| `w`, `h` | yes | size in px **inside the video** (1080×1920) |
| `fit` | no | `cover` (crops, default) or `contain` |
| `credit` | yes | literal text burned onto the image |

Manifest rules:
- **`key` and size must match the code.** If `drawRealImage` draws `img1` at `560×620`, the manifest says `560×620`. A manifest that disagrees with the code is worse than none.
- **Never put `x`/`y` in it:** position belongs to the code, the manifest only describes the window.
- **With no manifest, upload order rules:** the first file becomes `img1`, the second `img2`. With a manifest, the `key` rules.
- One row = one photo. If a shot does not exist yet, still list it with the recommended source (official portrait, Wikimedia Commons) and mark it **missing**.
- Never invent a key you do not draw, and never draw a key that is not in the manifest. No photos needed? Write **No images** and do not call `drawRealImage`.
- Shape follows the frame, because `fit: 'cover'` crops: 3:4 for portraits, 16:9 for screenshots, square for round crops (`radius` = half the side).
- ~1200 px per side minimum. The studio re-encodes to WebP at **max 1400 px**, so a photo will not hold up as a full-frame background in 4K, only as an insert or an `alpha` background layer.
- Give the **literal credit** to paste into Pas 0, not the file name.
- If the user asks an AI (AI Studio, Gemini…) to find the photos, take **file names and sources as text**; the user downloads the files and drags them in. Never a URL inside the code.
- The manifest is a contract: if you move a coordinate later, update the row.

---

## 4. The cast: recognisable in 15 % of the frame

Full character sheets live in **`agents/cast.md`**. The method is the **rule of 3**:

1. **Exactly three traits** per character — never five. E.g. Trump = *quiff + long red tie + permanent scowl*.
2. **Silhouette test:** shrink the drawing to 15 % and look at it. If you cannot name the character from the shape alone, one of the three traits is too small or too generic.
3. **One prop** that the character is never without (podium, chainsaw, rocket, long table, folder).

Implementation in the rig: `drawCuteHead` covers hair/hat/glasses/mustache/expression; `drawCuteCharacter` covers outfit and body. Add **one** custom overlay function per character (`drawTrumpHair`, `drawSanchezBeard`, `drawAbascalCollar`) drawn right after the head, and reuse it in every scene. Never redraw a character from scratch per video.

Default stage layout: 1–3 characters maximum per beat, at `s ≈ 0.62–0.85`, feet on `y = 1480`, captions at `y ≈ 360`.

---

## 5. Visual style, world craft & grounding

Match a crisp **flat illustrated cartoon** with layered environmental storytelling:
- **Colour & light:** multi-stop gradients (press room `#101a2b → #1c2c44 → #2f4668`, rally `#3a1d2b → #7a2e3a → #d97a4a`, parliament `#1a2230 → #2b3a4f`), radial glows behind the hero, diagonal sunbeams, vignette `rgba(4,8,18,0.48)`.
- **Rich worlds, zero bare rectangles:** press-room podium with microphones and a wall of TV logos (neutral squares — no real logos), flags, benches, marble columns, teleprompters, cables on the floor, water bottles, notebooks, photographers' silhouettes. A character never stands in front of an empty gradient.
- **3 planes:** background (skyline/parliament wall, slow drift) · midground hero (`y: 620..1480`) · dark foreground silhouettes (photographers, backs of heads, a railing).
- **Continuous camera:** slow push-in, whip-pan into transitions, impact shake on the punchline. Never a frozen camera for more than 1.5 s.

### Grounding rules (mandatory)
1. **Full-width ground:** every floor/platform spans `-380..1440` and continues below `y = 2260`. No floating podiums, no diagonal cliff endings.
2. **Seated characters** (cars, benches, podiums): `{ noLegs: true, noShadow: true }`.
3. **Shadows are horizontal**, anchored at `groundY`. Never rotate a standing shadow.
4. **Text boxes:** always `drawBadgeBox` / `drawStamp` (auto-measured). Hardcoded box widths are forbidden.
5. **Safe modulo** for every cyclic animation: `posMod(v, m)`, and guard glow radii (`if (r <= 0.1) return`).

### Captions (Casa style, adapted)
- Fixed zone: `x: 140..940`, `y ≈ 360`, centred at `x = 540`. Never over a face.
- `Figtree 700 74 px`, cream `#f3ead8`, outline `#14202b` 12 px, spoken words dimmed `#8796a3`.
- **Max 1 highlighted word per block**, in the teal pill `#2a8fb0`.
- 2–4 words per block, max 22 characters, never mix two sentences in one block.
- `ADELANTO = 0.06` so words pop slightly before the voice.

### Parody badge (mandatory, every video)
Bottom-left, all duration: `drawBadgeBox(300, 1770, [{text:'PARODIA · voz generada por IA', font:"700 30px Figtree, sans-serif", size:30, color:'#ffc94a'}], {bg:'rgba(10,14,22,0.72)', stroke:'rgba(255,201,74,0.65)', padX:18, padY:10, radius:12, lineWidth:3})`.

---

## 6. The character rig (USE VERBATIM — DO NOT ALTER)

Every human — protagonist, minister, bodyguard, journalist, crowd — uses this exact rig. It is the visual identity of the channel: giant oval head, capsule torso, stick limbs, thick `#141216` outline, peach blush.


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
---

## 7. Technical rules for `short.html`

1. **Duration metadata (all three, exact):**
   - `<canvas id="c" width="1080" height="1920" data-duration="50"></canvas>`
   - `const DURATION = 50;`
   - `window.__SHORT_DURATION = DURATION;`
2. **Pure deterministic `renderAt(t)`:** frames depend only on `t`. Precompute random arrays with a seeded `rng(seed)`; never call `Math.random()` inside `renderAt`; no CSS animations; no external assets.
3. **Canvas ratio must match the export resolution** chosen in the studio (1080×1920 for Shorts, 1920×1080 for a horizontal cut). The studio scales the canvas to the output, so a 9:16 canvas exported as 16:9 comes out stretched.
4. **Offscreen crossfade:** keep a hidden `1080×1920` `bufCanvas`; during 0.3 s overlaps swap `ctx` inside `try { … } finally { ctx = mainCtx; }` and composite with `globalAlpha`.
5. **Complete code only:** full `<!doctype html>` … `</html>`, zero `...` placeholders.
6. **Images:** read them only through `window.drawRealImage` (§3).
7. **`document.fonts.load('700 74px "Figtree"')`** at startup so the first frame is already measured with the real font.

### Skeleton

```html
<!doctype html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<title>Title</title>
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@500;700;800&display=block" rel="stylesheet">
<style>html,body{margin:0;height:100%;background:#050a18;overflow:hidden}canvas{display:block;width:100%;height:100%;object-fit:contain}</style>
</head>
<body>
<canvas id="c" width="1080" height="1920" data-duration="50"></canvas>
<script>
(function(){
const DURATION = 50;
window.__SHORT_DURATION = DURATION;
const canvas = document.getElementById('c');
let ctx = canvas.getContext('2d');
// …rig helpers (verbatim)…
// WORDS_DATA = [{w:'word', s:0.12, e:0.42, resalta:true}, …]  ← from timestamps.json
const listaGolpes = prepararSubtitulos(WORDS_DATA, DURATION);
function renderAt(t){
  t = Math.max(0, Math.min(DURATION, t));
  ctx.clearRect(0, 0, 1080, 1920);
  // scene(t) …
  dibujarSubtitulos(ctx, t, listaGolpes);
  drawParodyBadge();
}
window.renderAt = renderAt;
window.addEventListener('hf-seek', e => renderAt(e.detail.time));
requestAnimationFrame(function tick(now){ renderAt(now / 1000 % DURATION); requestAnimationFrame(tick); });
})();
</script>
</body>
</html>
```

---

## 8. Sound design (`sfx.json`)

Built-in procedural `kind` values synthesised by the studio:
`whoosh`, `boom`, `impact_ice`, `pop`, `tick`, `glitch`, `ocean`, `thunder`, `steam`, `horn`, `bell`, `chime`, `bubbles`.

```json
{
  "duration": 50.0,
  "voice_gain": 1.0,
  "sfx_gain": 0.85,
  "events": [
    { "kind": "whoosh", "start": 0.02, "duration": 0.55, "gain": 0.8 },
    { "kind": "boom", "start": 0.48, "duration": 1.1, "gain": 0.65 },
    { "kind": "pop", "start": 6.20, "duration": 0.18, "gain": 0.5 }
  ]
}
```

Rules: one `whoosh` per scene change, one `boom`/`horn` per punchline, `tick` for lists, `chime` for the reveal. **Never** leave a beat without its impact cue. Voice stays at `1.0`; SFX at `0.75–0.9` so the parody voice is always intelligible.

---

## 9. Writing political satire that works

1. **The mechanism is the joke.** Pick one concrete absurdity of the system: the two lecterns, the flag count, the slogan, the teleprompter, the "I have a document" routine, the summit where nothing happens. Show the ritual, not the person's face.
2. **Escalation in three beats.** Beat 1: the normal ritual. Beat 2: the ritual grows (more flags, more microphones, a longer table). Beat 3: the ritual eats itself. That is the 45 s structure.
3. **Real number, absurd frame.** One verifiable figure per video (a budget, a percentage, a date) placed next to something ridiculous — that contrast is the whole genre.
4. **Voice as parody, not as proof.** The character's verbal tics (Trump's superlatives, Sánchez's "con seriedad", Abascal's declamation) go in the **script**, not in an impression of the timbre.
5. **Hook (0–0.6 s):** start mid-crisis, subject already on stage, caption within 0.12 s. Never "In this video…". Never a date first.
6. **Ending:** the loop — the last line repeats the opening image with the roles flipped.
7. **Never:** fabricated quotes, invented scandals, insults about families, religion, health, ethnic origin or sexual orientation. Those get the channel struck and are not funny.

---

## 10. Pre-delivery checklist

- [ ] Language is **ES or EN** (never Catalan) and matches the cast.
- [ ] `PARODIA · voz generada por IA` (or `PARODY · AI-generated voice`) drawn every frame.
- [ ] Every character uses the verbatim rig + exactly 3 traits from `cast.md`; silhouette passes at 15 %.
- [ ] Voice comes from `voices.json` (`design` / `design_voxcpm2` copied into VoiceStudio; `prosody` + `signature` applied to the dialogue); no re-description, no real-person clone.
- [ ] Photos only via `drawRealImage(ctx, key, …)` with `credit: true`; placeholder path tested.
- [ ] Image manifest delivered before the code (`key` · title · `w`×`h` · credit, matching the code).
- [ ] `DURATION` + `data-duration` + `window.__SHORT_DURATION` set; canvas ratio matches the export size.
- [ ] `renderAt(t)` deterministic, seeded RNG, no `Math.random()`, no external URL.
- [ ] `sfx.json` with one cue per scene change and per punchline.
- [ ] Facts verifiable, quotes clearly parody, no defamation.
