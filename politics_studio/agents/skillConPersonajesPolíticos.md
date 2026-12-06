---
name: political-cartoon-studio
description: Create satirical political explainer videos (YouTube Shorts 9:16 and longform 16:9) as ONE standalone HTML5 canvas file synced to a LOCAL open-source TTS voice (VoiceStudio / Piper, no API keys, no Google AI Studio), with real photos injected safely via window.__IMAGES, a library of recognisable politician caricatures (Trump, Musk, Putin, Sánchez, Feijóo, Abascal, Rufián…), Whisper word timestamps and procedural SFX for 1-click MP4 export. Use whenever the user asks for a stickman political video, a satirical explainer, a caricature of a politician, a parody voice, or says "política", "stickman", "parodia".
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

- **Shape follows the frame**, because `fit: 'cover'` crops: 3:4 for portraits, 16:9 for screenshots, square for round crops (`radius` = half the side).
- ~1200 px per side minimum. The studio re-encodes to WebP at **max 1400 px**, so a photo will not hold up as a full-frame background in 4K, only as an insert or an `alpha` background layer.
- Give the **literal credit** to paste into Pas 0, not the file name.
- If the user asks an AI (AI Studio, Gemini…) to find the photos, take **file names and sources as text**; the user downloads the files and drags them in. Never a URL inside the code.
- The manifest is a contract: if you move a coordinate later, update the row.

---

## 4. The cast: recognisable in 15 % of the frame

Full character sheets live in **`agents/cast.md`**, and the locked Spanish cast functions live verbatim in **§6 (`CAST_ES`)**. The method is the **rule of 3**:

1. **Exactly three traits** per character — never five. E.g. Trump = *quiff + long red tie + permanent scowl*. Keep the clean stickman face (`drawCuteHead`) untouched — avoid adding micro-details (under-eye lines, eyelashes, crow's feet, lapel pins or speckles); stick to 2–3 bold flat shapes with `#141216` strokes.
2. **Silhouette test:** shrink the drawing to 15 % and look at it. If you cannot name the character from the shape alone, one of the three traits is too small or too generic.
3. **One prop** that the character is never without (podium, chainsaw, rocket, long table, folder).

Implementation in the rig:
- **For Sánchez, Feijóo, Abascal and Rufián:** ALWAYS call the verbatim `CAST_ES` functions from §6 (`drawSanchez`, `drawFeijoo`, `drawAbascal`, `drawRufian`) with `standingY(groundY, s, legLen)` — **never** invent a different face, hair, beard or suit for them per video.
- **For any other character:** `drawCuteHead` covers hair/hat/glasses/mustache/expression; `drawCuteCharacter` covers outfit and body. Add **one** simple custom overlay function per character (`drawTrumpHair`, etc.) drawn right after the head, and reuse it in every scene. Never redraw a character from scratch per video.

Default stage layout: 1–3 characters maximum per beat, at `s ≈ 0.62–0.85`, feet on `y = 1480` (`standingY(1480, s, legLen)`), captions at `y ≈ 360`.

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

Every human — protagonist, minister, bodyguard, journalist, crowd — uses this exact rig. It is the visual identity of the channel: giant oval head, capsule