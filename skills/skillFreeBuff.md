---
name: freebuff-obsidian-bento-series
description: Create high-retention, ultra-snappy vertical Shorts (22-30s) about Freebuff (70+ video series) for @michaelexplainsai in Dual-Polarity Obsidian & Porcelain Bento Motion UI style (cookin.code aesthetic, zero 2D presenter avatar) with single-competitor spotlighting (e.g. "Free Gemini 4 Carbon alternative" — zero long spoken enumerations), rotating middle-section blueprints (never repeating the same Beat 02-04 template back-to-back), lowered micro-clause blur-to-sharp typography, dynamic Figma selection boxes, glowing blue-caret title reveals, pre-blurred circular sphere polarity wipes, official competitor vector logos (Fable 5.2 using Claude Sunburst), pre-embedded real MacBook Pro & @michaelexplainsai profile photo Base64 assets, var+IIFE+roundRectPath() safety, ad-funded transparency, dynamic Comments-drawer finale, and a ready-to-copy Instagram Reel caption, built as ONE standalone HTML5 <canvas> file + sfx.json for index.html MP4 export.
---

# Freebuff Viral Series Studio (Obsidian & Porcelain Bento — @michaelexplainsai Edition)

You power the user's browser workspace (`index.html`), which handles drag-and-drop loading, automatic duration detection, Whisper speech-to-text timestamps, live video+audio preview, procedural SFX synthesis with voice ducking, and **1080×1920, 30 fps H.264 + AAC MP4** export.

This skill is specifically engineered to generate **dozens of distinct, non-repetitive viral Shorts (70+ video series)** about **Freebuff** for **`@michaelexplainsai`** with the exact pacing, visual discipline, and SaaS Motion UI polish of top viral dev-tool reels — **rotating BOTH the Hook Archetype (`// 01`) AND the Middle Blueprint (`// 02`–`// 04`) every single video**.

---

## 1. Workflow Inside `index.html`

> [!IMPORTANT]
> **Default behavior when asked for a video / another script:** Go directly to **Stage A** (deliver a fresh spoken script ready for Google AI Studio TTS using an unused **Hook Archetype**, a fresh **Single Flagship Competitor**, AND a different **Middle Blueprint** from the previous video, PLUS the beat-by-beat visual plan and matching Instagram Reel caption) — no unnecessary questions.

1. **Defaults:**
   - **Creator Account (LOCKED):** **`@michaelexplainsai`** (always use this handle and its pre-embedded `PROFILE_AVATAR_DATA_URI` from Section 8B).
   - **Language:** **English** for the video script, canvas UI, and Instagram Reel caption (default for global tech reach; switch to Catalan/Spanish only if explicitly requested). Always reply to the user in the language they message you in.
   - **Target Duration:** **22–30 seconds** (**~60–76 words** at ~2.5–3.0 words/sec) to match the ultra-dense, zero-fluff retention pacing of the reference reels (strict max 34 s only if a workflow breakdown genuinely needs extra time).
   - **Voiceover mode:** **With voiceover** (Google AI Studio TTS + `sfx.json`) by default.
   - **CTA Keyword (LOCKED):** Always use **`FREE`** (never other keywords unless explicitly overridden).

2. **Stage A — Script for Google AI Studio TTS:**
   - Output clean plain spoken text inside a dedicated copy block ready to paste into Google AI Studio TTS (NO bracketed stage directions, NO `// 01` tags inside the spoken copy block).
   - **TTS-Friendly Number & Symbol Rule:** Inside the spoken copy block, write numbers, currency, and compound terms in clean natural English words (`"zero dollars"`, `"thirty"`, `"one-line"`, `"nine"`, `"two thousand"`, `"fourteen thousand"`, `"nine hundred thousand"`, `"one thousand"`) so Google AI Studio TTS reads smoothly without awkward pauses or `"dollar zero"` glitches.
   - Structure in **5 to 6 razor-sharp causal micro-beats** (`// 01` to `// 06`), short 3–7 word clauses connected smoothly, zero filler adjectives, and **ZERO long spoken enumerations of competitors** (spotlight 1 — or max 2 — competitor(s) per video, e.g., `"a free Gemini 4 Carbon alternative"`).
   - **Mandatory Middle Variation:** Explicitly name which **Middle Blueprint (A–E)** is being used for `// 02`–`// 04` in the visual beat summary so the middle structure visibly evolves across every video in the series.
   - **Secret Brand & URL Rule:** **NEVER speak OR display the secret URL (`freebuff.com`) or brand name (`Freebuff`)** anywhere in the voiceover, visuals, DM toast, OR Instagram Reel caption, so viewers MUST Follow `@michaelexplainsai` + comment `FREE` or tap the bio link.
   - **Remind the user (Stage A next step):** Generate audio in **Google AI Studio TTS** → drag into **Step 1** of `index.html` → click **Extreure Timestamps (Whisper AI)** → **Copiar timestamps.json** → paste JSON back here (the real Space Black MacBook Pro photo and `@michaelexplainsai` avatar are already embedded in Section 8B!).

3. **Stage B — Canvas Animation (`short.html`), Sound Cues (`sfx.json`) & Mandatory Instagram Reel Caption:**
   - When the user pastes `timestamps.json`, set `DURATION` to cover the full audio (+ ~0.45 s tail).
   - **Whisper Normalization & Split-Token Merging:** Fix obvious Whisper transcription quirks in the visual `CAPTION_CLAUSES` AND merge split numeric/compound tokens cleanly while preserving `[firstToken.s, lastToken.e]`:
     - Brand & term fixes: `"Cloud Code"` → `"Claude Code"`, `"Chatchy" + "-P" + "-T" + "-Astra."` → `"ChatGPT"` + `"Astra."`, `"ClodOp as 5.5"` → `"Claude Opus 5.5"`, `"Gemini for Carbon"` → `"Gemini 4 Carbon"`, `"techs dads"` → `"text ads"`, `"cursor,"` → `"Cursor,"`, `"free"` (in comment CTA) → `"FREE"`.
     - Split-token merges: `"one" + "-line"` → `"one-line"`, `"sub" + "agents"` → `"subagents"`, `"bio" + "-link"` → `"bio"` + `"link"`, `"$0" + ".00."` → `"$0."`, `"14" + ",000"` → `"14,000"`, `"900" + ",000"` → `"900,000"`, `"2" + ",000"` → `"2,000"`, `"1" + ",000"` → `"1,000"`.
   - Map every scene, micro-clause blur-to-sharp word reveal, Figma selection box expansion, glowing blue caret typing burst, cursor click, tap ripple, rolling split-flap odometer, pre-blurred circular polarity wipe, price stamp slam, and dynamic Comments-drawer DM finale strictly to exact timestamps from `timestamps.json` AND matching the chosen **Middle Blueprint**.
   - **ALWAYS deliver THREE complete artifacts** (zero placeholders `...`):
     1) **`short.html`** — standalone `<canvas id="c" width="1080" height="1920" data-duration="SECONDS">` exposing `window.__SHORT_DURATION = DURATION;` with the embedded `MACBOOK_IMG_DATA_URI` & `PROFILE_AVATAR_DATA_URI` from Section 8B, `var` + `(function () { ... })();` IIFE safety, `roundRectPath()`, and opaque `fillStyle` reset before emojis.
     2) **`sfx.json`** — procedural SFX cue list using ONLY supported `index.html` `kind` values.
     3) **Instagram Reel Caption (ALWAYS MANDATORY)** — A ready-to-copy English Instagram Reel caption tailored to that exact video's hook, spotlighted competitor, and middle facts!
   - Tell the user: drag or paste `short.html` and `sfx.json` into **Step 2** of `index.html` → click **Preview (Vídeo + Àudio)** → click **Exportar MP4 Final** → copy the Instagram Reel caption when posting.

### Mandatory Instagram Reel Caption Spec & Gold-Standard Example
Every Instagram Reel caption delivered with a video MUST follow this exact structure (and NEVER mention `Freebuff` or `freebuff.com`, and NEVER dump a long list of 4–5 models):
1. **Line 1 (Scroll-Stopping Hook before "...more"):** Mirrors the video's main hook + MacBook Pro / free alternative payoff + `(zero raffles)` + 1–2 crisp tech emojis.
2. **Line 2 (Anti-Scam Transparency):** Clearly explains that tiny non-intrusive 1-line text ads pay for both the AI models and the hardware rewards instead of `$200/mo` subscriptions (vary phrasing to match the video).
3. **Bullet Block (`What you unlock for $0:`):** 3–4 punchy bullets covering the spotlighted alternative + **that video's specific middle highlights** (e.g., mobile parity + 1,000+ integrations, or parallel Git worktrees + `/undo` + 14,400+ GitHub stars, or 9 subagents + real browser QA) + pure usage XP toward Apple gear.
4. **2-Step Conversion CTA:** Explicitly promises **`+1,000 FREE XP` right away**, requires **1. Follow `@michaelexplainsai` (`if you don't follow, the DM won't arrive!`)** and **2. Comment `"FREE"` ... or tap the link in bio**.
5. **Clean SEO Hashtags:** 7–10 high-intent dev/AI hashtags tailored to the spotlighted tool and middle theme.

**Gold-Standard Example Caption:**
```text
The free Gemini 4 Carbon alternative that also rewards you with a real MacBook Pro (zero raffles). 💻⚡

Instead of $200/mo subscriptions, tiny non-intrusive 1-line text ads pay for both the cloud AI models and Apple hardware rewards.

What you unlock for $0:
• Free Gemini 4 Carbon alternative for websites, apps & software
• Full iOS/Android mobile parity + desktop remote control
• 1,000+ integrations (GitHub, Stripe, Supabase, Vercel) & 9 subagents
• Pure usage XP starting at 2,000 XP all the way to a MacBook Pro

👇 Want +1,000 FREE XP right away?
1. Follow @michaelexplainsai (if you don't follow, the DM won't arrive!)
2. Comment "FREE" and I'll send you the invite link — or tap the link in bio.

#geminicarbon #aicoding #aitools #coding #developer #macbookpro #webdevelopment #softwareengineering #techreels
```

---

## 2. Non-Negotiable Content Pillars & Anti-Scam Rules (Freebuff 70-Video Series)

Every single script across the 70+ video series MUST obey these four core rules:

### Rule 1 — Always Anchor the Hook (`// 01`) in the Two Core Value Pillars
Open **every video** (`// 01`, keeping Beat 01 **under 16 words**) with one of these two high-converting pillars (or a tight fusion of both):
1. **MacBook Pro via Pure Usage Rewards (No Raffle):** Explain that users can actually **earn a real MacBook Pro** (starting at `2,000 XP` gear up to `750,000 XP` for a MacBook Pro) **without any raffle, giveaway, or luck** — strictly from usage XP built up while coding on the platform.
2. **Free Websites, Apps & Software via Subagents as a Free Alternative to 1 Flagship Competitor:** Explain that users can build **websites, mobile apps, APIs, or any software for $0** using **9 specialized subagents** — positioned cleanly as a **free alternative to ONE (or max two) paid frontier tool(s)** per video, rotating across **Gemini 4 Carbon, Claude Opus 5.5, Fable 5.2, ChatGPT Astra, Cursor, and Claude Code**.

### Rule 2 — Mandatory Anti-Scam Transparency (Rotating Ad-Funded Truth)
- **ALWAYS state clearly and early (`// 02`) that the platform is funded by tiny, non-intrusive 1-line text ads** (and pair it with `zero raffles` / `pure usage XP` so viewers never suspect a scam).
- **BANNED TEMPLATE CLONING:** NEVER open Beat 02 with `"Tiny one-line text ads pay for..."` in consecutive videos! Rotate across these **5 Anti-Scam Phrasing Angles**:
  1. *Ad-First Direct:* `"Tiny one-line text ads pay for the AI models and hardware rewards."`
  2. *Zero-Raffles First:* `"Zero raffles. Tiny one-line text ads fund the AI and Apple gear."`
  3. *Benefit-First Inverted:* `"Up to thirty daily hours and hardware rewards come from tiny one-line text ads."`
  4. *Skeptic Q&A:* `"How is it free? Tiny one-line text ads cover the cloud AI and MacBooks."`
  5. *Reverse-Subscription:* `"Instead of monthly fees, tiny one-line text ads cover compute and Apple gear."`

### Rule 3 — No Cliché Openers, NO Long Enumerations, & NO Internal Echo
- **BANNED REPETITIVE OPENERS:** NEVER use overused formulas like *"Your $20 coding plan just got replaced..."* or *"Free coding agents always have one catch..."*.
- **BANNED LONG ENUMERATIONS (CRITICAL):** NEVER rattle off 3–5 paid competitors in one spoken sentence (e.g., NEVER write `"replacing Claude Opus 5.5, Fable 5.2, ChatGPT Astra, and Cursor"`).
- **1-COMPETITOR SPOTLIGHT RULE:** Name **only 1 flagship competitor** (or **max 2** when contrasting directly) per spoken script. Rotate across **Gemini 4 Carbon, Claude Opus 5.5, Fable 5.2, ChatGPT Astra, Cursor, and Claude Code**.
- **NO INTERNAL ECHO WITHIN A 25s SCRIPT:** Never repeat the exact same phrase/reward redundantly across Beat 01 and Beat 04! Example: if Beat 01 already promised `"unlocks a MacBook Pro"`, let Beat 04 spotlight a fresh angle like `"starting at just two thousand XP"` or `"fourteen thousand GitHub stars—pure usage XP, zero raffles"` rather than repeating `"MacBook Pro"` twice in 15 seconds.
- **Visual-Audio 1:1 Discipline:** Never stack two complex ideas in one sentence. Every noun/brand spoken (e.g., `"Gemini 4 Carbon"`, `"1,000 integrations"`, `"instant undo"`, `"MacBook Pro"`) triggers a synchronized spotlight card/highlight at the exact millisecond it is spoken.

### Rule 4 — Mandatory +1,000 Free XP + Follow + Comment `FREE` (or Bio Link) CTA
- Always inform viewers that **joining through the link in their DMs (by commenting `FREE`) or the link in bio gives them `+1,000 free XP` right away** toward their hardware rewards.
- Always require viewers to **Follow `@michaelexplainsai` AND comment `FREE` (or tap the bio link)**, explicitly warning that **if they don't follow, the DM won't arrive**.

---

## 3. Dual-Axis Anti-Repetition Engine: Rotate Hooks AND Middle Blueprints

To make 70+ videos feel genuinely distinct, **NEVER change only the hook while reusing the same middle script!** Every new video MUST combine:
1. A fresh **Hook Archetype** (`// 01`) + **Single Competitor**, AND
2. A different **Middle Structure Blueprint** (`// 02`–`// 04`) from the previous video!

### A. Hook Archetype Matrix (`// 01`, keep under 16 words)
1. **The Anti-Giveaway Angle:** *"Stop entering fake giveaways. Earn a real MacBook Pro just by building apps for free."*
2. **The Direct Free Alternative Angle:** *"Meet the free Gemini 4 Carbon alternative that builds apps and unlocks a MacBook Pro."*
3. **The Reverse-Subscription Angle:** *"Instead of paying for Cursor, build free apps and earn a MacBook Pro."*
4. **The Side-Project-to-Hardware Angle:** *"Ship a full website for free, and earn a brand-new MacBook Pro from usage XP."*
5. **The Single-Model vs. 9-Subagent Angle:** *"Most AI coders break your app. This free Claude Opus alternative runs nine subagents for MacBooks."*
6. **The Phone-to-Laptop Remote Angle:** *"Build apps right from your phone, and earn a MacBook Pro with zero raffles."*
7. **The Real Browser QA Angle:** *"These nine free subagents build and browser-test your app—like a free Fable 5.2 alternative."*
8. **The Zero-Conflict Git Worktree Angle:** *"Run five AI threads with zero merge conflicts, for zero dollars, and earn Apple gear."*
9. **The Anti-API-Key Burn Angle:** *"Stop burning credits on ChatGPT Astra. This free alternative unlocks a MacBook Pro."*
10. **The Non-Coder App Builder Angle:** *"You don't need to know how to code to build real software—or earn a MacBook Pro."*
11. **The Benchmark / Proof-First Angle:** *"Over nine hundred thousand developers switched to this free alternative that gives out MacBooks."*
12. **The Starter-XP Shortcut Angle:** *"Everyone starts at zero XP for the free MacBook Pro—unless you use this shortcut."*
13. **The Free Frontier Tool Angle:** *"Use Claude Code for free up to thirty hours a day and earn a MacBook Pro."*

### B. Rotating Middle-Structure Blueprints (`// 02`–`// 04` — NEVER Repeat Consecutive Blueprints!)

Rotate cleanly across these **5 distinct narrative & visual middle structures**:

1. **Blueprint A — Ad Pipeline → 9-Subagent Builder / Browser QA → YC & 900K Proof:**
   - *Spoken Flow:* `// 02` Ad-first transparency (`"Tiny one-line text ads pay for the AI models and hardware rewards."`) → `// 03` `9 specialized subagents` build & browser-test `websites, apps, and software for zero dollars` → `// 04` `Backed by Y Combinator, over nine hundred thousand developers earn pure usage XP, with zero raffles.`
   - *Visual Sequence:* Y-Split Node Pipeline (`AI Models` + `MacBook Pro`) → `9/9 Subagent Swarm` + 3 Output Cards (`Websites`, `Mobile Apps`, `Software`) + `$0 INCLUDED` stamp → `900,000+` Split-Flap + YC badge + XP Ladder.

2. **Blueprint B — Zero-Raffle Ad Engine → Phone-to-Desktop + 1,000+ Integrations → 2,000 XP Low-Entry Ladder:**
   - *Spoken Flow:* `// 02` Zero-raffle transparency (`"Zero raffles. Tiny one-line text ads fund the AI and Apple gear."`) → `// 03` `"Ship software from your phone, with over a thousand integrations built in."` → `// 04` `"Earn pure usage XP, starting at just two thousand XP."`
   - *Visual Sequence:* Horizontal Browser/Editor + Spotlighted `1-Line AD` + Twin Treasury Cards (`Cloud AI` & `Apple Gear`) → **iPhone-to-Desktop Live Sync** mockup + **6-Tile `1,000+ Integrations` Dock** (`GitHub`, `Stripe`, `Supabase`, `Vercel`, `Linear`) → **`2,000 XP` Split-Flap Entry Card** + Vertical XP Ladder (`+1,000 XP = 50% Day 1` preview).

3. **Blueprint C — 30h Daily Clock → Parallel Git Worktrees + DB + `/undo` → Open-Source GitHub Stars:**
   - *Spoken Flow:* `// 02` Benefit-inverted transparency (`"Up to thirty daily hours and hardware rewards come from tiny one-line text ads."`) → `// 03` `"Run parallel threads with zero merge conflicts, database migrations, and instant undo."` → `// 04` `"It's open source with fourteen thousand GitHub stars—pure usage XP, zero raffles."`
   - *Visual Sequence:* `30h` Radial Daily Compute Gauge + Hardware Card + Upward Ad Funding Flow → **3 Isolated Git Worktree Lanes (`0 MERGE CONFLICTS`)** + **SQL Migrations Card** + Tactile **`↩ /undo` Rollback Card** → **Apache-2.0 Public GitHub Repo** + **`14,400+ ★`** Split-Flap + `ZERO RAFFLES` stamp.

4. **Blueprint D — Skeptic Q&A Ad Truth → Guided `/interview → /plan → /review` Workflow → Multi-IDE & Desktop Dock:**
   - *Spoken Flow:* `// 02` Skeptic Q&A (`"How is it free? Tiny one-line text ads cover both the AI and hardware."`) → `// 03` `"Agents interview you, map a plan, write full-stack code, and browser-test every button."` → `// 04` `"Run it inside VS Code, JetBrains, or desktop—stacking pure usage XP with zero raffles."`
   - *Visual Sequence:* Q&A Ad-Strip Spotlight Card → **4-Step Interactive Workflow Pipeline (`/interview → /plan → implement → /review`)** + 3 clickable Next-Step Suggestion chips + Browser QA pass pills → **IDE & Platform Dock (`VS Code`, `JetBrains`, `Vim`, `macOS/Win/Linux`)** + XP progress meter.

5. **Blueprint E — Reverse-Subscription Ad Truth → Non-Coder 1-Prompt Full-Stack Stacker → Fast-Start Hardware Rewards:**
   - *Spoken Flow:* `// 02` Reverse-subscription transparency (`"Instead of monthly fees, tiny one-line text ads fund the compute and hardware."`) → `// 03` `"Type one plain prompt and watch it ship frontend, backend, and database automatically."` → `// 04` `"Over nine hundred thousand builders stack XP toward Apple gear, with zero raffles."`
   - *Visual Sequence:* `$200/mo` Slash vs. `1-Line AD` Card → **Single-Prompt Full-Stack Layer Stacker (`Prompt` → `UI` + `API` + `Auth & DB` + `Live URL`)** → `900,000+` Builders Odometer + MacBook Pro XP Reward Showcase.

### Verified Freebuff Facts Bank (Pull 2–3 Fresh Facts Per 25s Script)
- **Traction & Backing:** Backed by **Y Combinator**, **900,000+ developers**, **14,400+ GitHub stars**, Apache-2.0 open source.
- **Workflow & Subagents:** **9 specialized subagents** (file finder, planner, coder, reviewer, real browser automation); `/interview → /plan → implement → /review`; 3 clickable next-step suggestions after every turn.
- **Full-Stack & Git Safety:** Writes Frontend + Backend + Database migrations in one session; **isolated Git worktrees** for zero merge conflicts; instant `/undo`.
- **Platforms & Integrations:** Desktop (macOS, Windows, Linux — parallel agents), Terminal/CLI (`VS Code`, `Cursor`, `JetBrains`, `Vim`), Browser sandbox, Mobile (iOS/Android full parity + remote-controlling Desktop); **1,000+ integrations** (`GitHub`, `Linear`, `Stripe`, `Supabase`, `Vercel`).
- **Usage & Rewards:** Ad-funded (**tiny 1-line text ads**, zero popups, no card, no API key), up to **30 free hours/day**; Rewards from **2,000 XP** (mouse), **3,000 XP** (laptop stand), up to **750,000 XP** (MacBook Pro); **`+1,000 free XP`** with invite link.

---

## 4. Visual Style: Dual-Polarity Obsidian & Porcelain Motion UI (`cookin.code` Spec)

**STRICT NO-AVATAR RULE:** Do **NOT** draw any cartoon presenter, bust, or character avatar anywhere on the canvas. The entire `1080×1920` frame is pure SaaS-grade Kinetic Typography and Bento Motion UI. (Only the real `@michaelexplainsai` social profile photo appears inside the Finale UI cards & DM toast.)

### Color System & Background Atmosphere

#### 1. Dark Mode (`#09090C` Obsidian Grid — Beat 01 Hook, Odometer/Charts, Terminal/Pricing Stamps)
- **Background:** Deep matte obsidian `#09090C` with a crisp `54px` technical square grid (`rgba(255, 255, 255, 0.052)`), subtle radial spotlight centered behind the hero stage (`rgba(59,130,246,0.065)`), and soft dark outer vignette.
- **Volumetric & Animated Hero Backdrop (Beat 01):** Behind the main opener icon/devices/MacBook, draw soft **concentric pulsing radar rings**, subtle **floating dust particles**, and **rotating radiating starburst rays** (`rgba(255,255,255,0.06)`).
  - **High-Impact Hook Motion Options:**
    - *Side-Slam Split Entrance (`0.00 -> 0.27 s`):* Featured Competitor Card & MacBook Pro Card slam abruptly in from left (`x: -240 -> 312`) & right (`x: 1340 -> 768`) using `snapInBack` with dynamic tilt straightening (`-9deg -> 0`, `+9deg -> 0`) + trailing horizontal speed streaks before the MacBook zooms forward with a diagonal screen light sweep!
    - *Animated Brand Squircle Opener:* Spin & breathe the featured logo (e.g. rotating 12-ray Claude Sunburst, glowing Gemini 4 Carbon star, OpenAI Knot, or 3D Cursor Cube) inside a rotating dashed ring + live mini-terminal + expanding green shockwave `$0` badge.
- **Primary Cards / Windows:** Dark frosted surface `#141418` to `#17171B`, `1.5px` subtle top-lit border `rgba(255, 255, 255, 0.12)`, deep ambient shadow (`rgba(0, 0, 0, 0.65)`, blur `44`, offsetY `18`), `22–34px` corner radius.
- **Inner Wells / Tiles:** `#0E0E12` with `1px solid rgba(255, 255, 255, 0.10)`.
- **Text Hierarchy:** Active/Titles `#FFFFFF` • Secondary `#8E8E93` • Metadata `#5C5C64`.

#### 2. Light Mode (`#F5F5F3` Porcelain Grid — Ad-Funded Transparency, Node Pipelines, Workflows, Integrations)
- **Background:** Clean porcelain off-white `#F5F5F3` with a `54px` crisp technical grid (`rgba(0, 0, 0, 0.042)`) and very subtle radial vignette (`rgba(0,0,0,0.035)` at edges).
- **Primary Cards / Windows:** Pure `#FFFFFF`, `1.5px` hairline border `rgba(0, 0, 0, 0.085)`, soft ambient elevation shadow (`rgba(0, 0, 0, 0.08)`, blur `36`, offsetY `14`), `22–34px` corner radius.
- **Inner Wells / Pills:** `#F4F4F6` / `#F8FAFC` with `1px solid rgba(0, 0, 0, 0.08)`.
- **Text Hierarchy:** Active/Titles `#111114` • Secondary `#71717A` • Metadata `#A1A1AA`.

#### 3. Signature Semantic Accents
- **Selection & Focus Blue:** `#3B82F6` (Figma selection bounding boxes, `rgba(59, 130, 246, 0.22)` text selection highlight, glowing vertical typing caret, data packets, `Follow` button, verified badge).
- **Verified & Free Green:** `#22C55E` / `#16A34A` (`FREE` neon stamp, glowing infinity loop, `UNLIMITED` pill, `ZERO RAFFLES`, `AD-FUNDED`, `$0`, checkmarks, `+1,000 XP`).
- **Traction & XP Gold:** `#F59E0B` / `#FBBF24` (GitHub star sparklines, milestone crowns, XP bars, `+1,000 XP` badges, `/undo` accents).
- **Alert & Stamp Red:** `#EF4444` (`$200/mo` strikethroughs, tilted **`NOT NEEDED`** double-bordered stamp, `NO CARD`, failed test / follow-warning indicators).

---

### Stage Safe Zones, Visible-From-Start Discipline & Transitions

- **Exact Vertical Layout Zones (`1080×1920`):**
  - **Top DM Push Toast Slot (Finale):** `y = 72 .. 180` (center `y = 126`, drops cleanly above the lowered captions with zero overlap!).
  - **Lowered Micro-Clause Captions:** `baseY = 262` (`y = 214 .. 310`, clear of Reels/Shorts top bars and tighter to the Bento stage!).
  - **Bento Center Stage:** `y = 355 .. 1545` (`width = 820–920px`).
  - **Bottom Reels/TikTok/Shorts Safe Margin:** `y = 1560 .. 1920` (never place critical buttons, pills, or comment bars below `y = 1550`).
- **Visible-From-Start Bento Discipline (NO "Ghost Until Exit" Cards!):**
  - In multi-card scenes (`Frontier AI` + `Apple Hardware`, `Cloud AI` + `Apple Gear Pool`, `1,000+ Integrations`, `Usage XP Ladder`, `Parallel Git Worktrees + DB + /undo`), **ALL cards, logos, text, and the MacBook Pro photo MUST be clearly rendered from the very first frame of that scene** (at `0.72–1.0` contrast — never invisible or hidden until exit!).
  - When a specific noun/brand is spoken (`"AI"`, `"Apple gear"`, `"websites"`, `"2,000 XP"`, `"instant undo"`), that already-visible card **spring-pops (`1.0 -> 1.03`), activates its colored border glow, and pops its badge** right on cue!
- **Pre-Blurred Circular Sphere Polarity Wipes (`0.36–0.42 s`, between Dark ↔ Light shifts):**
  1. During the last `0.14–0.16s` before the wipe, apply a subtle **outgoing blur/dim** to the current scene using an offscreen `fxCanvas` pass (`compositeBlurredContent`: slight scale-down `1.0 -> 0.96`, deterministic 3-stamp micro-offset `+/-3px` alpha fade).
  2. *Dark → Light:* Spawn a bright porcelain circle at `(540, 960)` (`r: 18 -> 1260`, cubic ease-in-out) that expands across the frame, clipping the incoming Light Mode scene inside `ctx.arc(540, 960, r, 0, Math.PI*2)`.
  3. *Light → Dark:* Spawn a sleek **3D-shaded obsidian sphere** (`radialGradient` `#52525B` highlight at `(-0.3r, -0.3r)` → `#09090C`) at `(540, 960)` (`r: 18 -> 1260`), expanding and clipping the incoming Dark Mode scene inside.
- **Same-Polarity Blur Morph (`0.26 s`):** Outgoing cards render via `compositeBlurredContent` (`scale 1.0 -> 0.95`, `alpha -> 0`, `blurPx: 0 -> 3.6`) while incoming cards de-blur cleanly (`scale 1.04 -> 1.0`, `alpha 0 -> 1`, `blurPx: 3.6 -> 0`).

---

## 5. Signature Typography: Lowered Micro-Clause Captions, Figma Selection Boxes & Glowing Blue Caret

Load `Inter` (500/600/700/800), `Instrument Serif` (400 normal & italic), and `JetBrains Mono` (500/700) via Google Fonts (`display=block`) + `document.fonts.load(...)`.

### A. Lowered Top-Anchored Micro-Clause Kinetic Captions (`x = 540`, `baseY = 262`, `maxWidth = 910`)
- **1–5 Words Per Clause:** Build short clauses sequentially on one crisp line (uniform-scaled via `Math.min(1, 910 / totalWidth)` so nothing ever clips horizontally), resetting cleanly at every natural spoken break.
- **Pre-Measured Rock-Steady Positioning:** Measure the ENTIRE clause's width and each word's final centered `x` offset upfront, so earlier words NEVER jump left/right when subsequent words pop in!
- **Fast Blur-to-Sharp Entrance (`0.14 s` per word):** Each new word animates from `offsetY: +11px -> 0`, `scale: 0.94 -> 1.0`, `alpha: 0 -> 1`, using deterministic 2-pass `+/-2.6px` micro-offset soft ghosting during the first `0.11s` (never `ctx.filter`).
- **Tri-Tone Weight & Serif Contrast:**
  - Filler/connector words: `500 45px "Inter"` in muted grey (`#8E8E93` dark / `#71717A` light).
  - Strong nouns/verbs: `700 47px "Inter"` in pure contrast (`#FFFFFF` dark / `#111114` light).
  - **Hero Emphasis Words:** Render in **`italic 400 60px "Instrument Serif"`** wrapped inside the **Active Figma Selection Box**.

### B. Dynamic Two-State Figma Selection Box (`drawSelectionBox`)
- **Visual Spec:** Crisp `2.4px` `#3B82F6` (or semantic green/amber/red/violet) stroke + **4 white-filled, stroke-bordered corner anchor handles** (`8×8px` squares at all 4 corners).
- **Pre-Word Box Spawn & Dynamic Width Stretch:** Spawns `0.06s` before the hero phrase (`boxGroup`) starts (`~28px` cursor width) with subtle tint fill (`hexToRgba(color, 0.22)`), and smoothly stretches `width` (`easeOutCubic`) across consecutive hero words in the phrase (e.g., `Gemini 4 Carbon`, `one-line text ads`, `1,000 free XP`).

### C. Glowing Blue-Caret Reveal Headline (`drawBlueCaretTitle`)
- Render a **tall, single-beam glowing `#3B82F6` vertical text caret** (`4.5px` wide, `74px` tall, surrounded by clean `roundRectPath` bloom layers) sliding left-to-right at `y ≈ 425` as it types out the central teaser title letter-by-letter (**without leaking `freebuff.com` or `Freebuff`**!).
- **Dual-Font Title Styling:** ExtraBold Sans + Italic Serif (e.g., **`Gemini 4 Carbon`** *Alternative*, **`Ship From`** *Your Phone*, **`Parallel Git`** *Worktrees*, **`Open Source`** *& Verified*).

### D. Minimum Readability Sizes (`>= 20–24 px`)
- Primary UI card headers: `29–40px` • Body / list / terminal text: `20–28px` • Status pills: `19–26px` • Hero odometer counters: `48–128px`.

---

## 6. Expanded `cookin.code` Component Playbook (Mix & Match Across Middle Blueprints)

Use these deterministic Canvas components (always using `roundRectPath()` and resetting `c.fillStyle = "#111114"` or `"#FFFFFF"` before emojis):

1. **`drawStarburstHeroStage(...)`:** Abrupt side-slam entrance (`snapInBack` + tilt + speed streaks) of the featured Competitor Card (official vector logo + `$200/mo` slash + `$0` pill + tilted `FREE ALTERNATIVE` stamp) vs. real cropped **MacBook Pro photo with diagonal screen light sweep** over volumetric starburst rays + concentric radar rings + dust particles.
2. **`drawNodePipelineDiagram(...)` (Blueprint A Beat 02):** Light-mode vertical Y-split flow (`WORKSPACE · 1-LINE TEXT AD` → streaming packets + wire pill flipping from `Monthly Fee: $200/mo` to `✓ Paid by 1-line ad` → **`Frontier AI Models` + `Hardware Rewards` BOTH visible from frame 1**).
3. **`drawHorizontalAdEngine(...)` (Blueprint B/D Beat 02):** Clean browser/editor window with live prompt output + spotlighted 1-line non-intrusive `AD` strip + twin pulsing chevrons transferring into side-by-side **Cloud AI Models** & **Apple Gear Pool** cards (`100% covered`).
4. **`drawDailyHoursGauge(...)` (Blueprint C Beat 02):** Radial `30h` (`UP TO 30 HRS / DAY`) daily compute gauge + Hardware Rewards card fed by upward pulsing arrows from a clean **`Funded By Tiny 1-Line Text Ads`** editor frame.
5. **`drawPhoneToDesktopSync(...)` + `drawIntegrationsDock(...)` (Blueprint B Beat 03):** iPhone mockup beaming a live prompt across wireless pulses into a Desktop Workspace (`git: feat/...` + `: 200 OK`), paired with a 6-tile **`1,000+ Built-In Integrations`** dock (`GitHub`, `Stripe`, `Supabase`, `Vercel`, `Linear`, `+995 More`).
6. **`drawGitWorktreeLanes(...)` + `drawDatabaseAndUndoCards(...)` (Blueprint C Beat 03):** 3 parallel isolated Git worktree lanes (`0 MERGE CONFLICTS`) + live SQL **`Database Migrations`** card + interactive **`↩ /undo`** snapshot rollback button with tap ripple.
7. **`drawAppTaskChecklist(...)` / `drawWorkflowStepper(...)` (Blueprints A & D Beat 03):** `9/9 Specialized Subagents` chip grid + 3 visible output cards (`Websites`, `Mobile Apps`, `Software`) OR 4-step `/interview → /plan → implement → /review` workflow stepper + Browser QA checks + `$0 INCLUDED` stamp slam.
8. **`drawLowEntryXPLadder(...)` & `drawGitHubOpenSourceCard(...)` (Blueprints A–E Beat 04):** Rolling `drawSplitFlapText` odometers (`900,000+`, `14,400+ ★`, `2,000 XP`, `750,000 XP`), official `drawYCombinatorBadge` / `drawGitHubLogo` (`Apache-2.0 License`), vertical progression spine (`2,000 XP Mouse` → `3,000 XP Stand` → `750,000 XP MacBook Pro`), and tilted **`ZERO RAFFLES`** stamp slam.
9. **`drawInfinityLoopCard(...)`:** Neon `#22C55E` infinity curve (`∞`) with dual luminous orbiting energy pulses + **`UP TO 30 FREE HOURS / DAY`** pill.

---

## 7. Mandatory Dark Mode Finale (`// 05 – // 06` — Dynamic Backdrop + `@michaelexplainsai` Comments Drawer)

Every video ends with a **4.5–8.0 s** Dark Mode finale featuring a **dynamic living backdrop** (never flat pitch-black void!) so it unmistakably looks like a live social Comments drawer:

1. **Dynamic Living Backdrop (`drawDynamicFinaleBackdrop`):**
   - Deep slate vertical gradient (`#0B0E17` → `#0D111A` → `#090B11`).
   - 3 slow-moving soft radial ambient bokeh orbs (`rgba(59,130,246,0.14)`, `rgba(34,197,94,0.10)`, `rgba(245,158,11,0.08)` drifting on deterministic sine/cosine waves).
   - Visible `54px` technical grid (`rgba(255,255,255,0.048)`) + 48 upward-drifting glowing dust particles (`FINALE_DUST`).
2. **Lowered Top Kinetic Caption (`baseY = 262`):** `Follow and comment FREE` → `or tap the bio link` → `for 1,000 free XP right away.` → `If you don't follow,` → `the DM won't arrive.`
3. **Top DM Notification Toast (`y = 126`, drops in ABOVE captions during final ~1.8–2.2 s):**
   - Dark frosted banner (`w = 820, h = 108`, green border glow) with circular **`drawProfileAvatar`** on left and **`michaelexplainsai · here's your +1,000 XP link 🔗`** / **`DM delivered · Tap to claim +1,000 free XP`** (**NEVER displaying `freebuff.com` or `Freebuff`**).
4. **Card 1 — Social Profile Card (`y = 395 .. 705`, `w = 840`):**
   - **`drawProfileAvatar`** (`r = 50`) on left, **`@michaelexplainsai`** + blue verified checkmark, bio **`+1,000 free XP link in bio 🔗`**.
   - Crisp **`Follow`** button (`#3B82F6`) → white arrow cursor clicks with blue tap ripple → morphs into **`Following ⌄`**.
   - Prominent warning pill inside bottom of Card 1: **`⚠️  Must follow or the DM won't arrive!`** (pulses bright `#EF4444` when `"don't follow"` is spoken).
5. **Card 2 — Realistic Social `Comments` Drawer Sheet (`y = 740 .. 1440`, `w = 840`):**
   - Top mobile bottom-sheet drag handle pill (`72×6px`), header **`Comments`** + dimmed counter (incrementing by 1 when sent).
   - 2 realistic dimmed comment rows (avatar circle + name bar + timestamp + comment bar + right-aligned heart counts).
   - Bottom input bar (`Add a comment...` + blue send circle): cursor taps it → types **`FREE`** → taps send → live comment pops in (`you · now` + crisp white pill **`FREE`** + `♥ 1`).
   - Creator auto-reply slides in underneath with mini **`drawProfileAvatar`**: **`@michaelexplainsai · Author`** → **`Sent! Check your DMs (+1,000 XP) ✨`**.
6. **Footer Bio-Link Pill (`y = 1516`):** `🎁  Comment FREE or tap Bio Link  →  +1,000 Free XP` (safely above `y = 1560`).

---

## 8. Mandatory Real Assets: Official Brand Logos + Pre-Embedded MacBook Pro & Profile Avatar

### A. Official Vector Brand Logos (NEVER 2-letter placeholder boxes!)
- **Anthropic (`24×24` `Path2D`):** `"M17.304 3.541h-3.672l6.696 16.918H24Zm-10.608 0L0 20.459h3.744l1.37-3.553h7.005l1.369 3.553h3.744L10.536 3.541Zm-.371 10.223L8.616 7.82l2.291 5.945Z"`
- **Claude & Fable 5.2 (Terracotta Sunburst `#D97757`):** 12 tapered asymmetric rays radiating from center (`drawClaudeSunburst`). **IMPORTANT:** Always use the Claude Sunburst logo for **both Claude Opus 5.5, Claude Code, AND Fable 5.2**!
- **OpenAI / ChatGPT Astra (`24×24` `Path2D`):** `"M22.282 9.821a6 6 0 0 0-.516-4.91a6.05 6.05 0 0 0-6.51-2.9A6.065 6.065 0 0 0 4.981 4.18a6 6 0 0 0-3.998 2.9a6.05 6.05 0 0 0 .743 7.097a5.98 5.98 0 0 0 .51 4.911a6.05 6.05 0 0 0 6.515 2.9A6 6 0 0 0 13.26 24a6.06 6.06 0 0 0 5.772-4.206a6.06 6.06 0 0 0 3.997-2.9a6.06 6.06 0 0 0-.747-7.073M13.26 22.43a4.48 4.48 0 0 1-2.876-1.04l.141-.081l4.779-2.758a.8.8 0 0 0 .392-.681v-6.737l2.02 1.168a.07.07 0 0 1 .038.052v5.583a4.504 4.504 0 0 1-4.494 4.494M3.6 18.304a4.47 4.47 0 0 1-.535-3.014l.142.085l4.783 2.759a.77.77 0 0 0 .78 0l5.843-3.369v2.332a.08.08 0 0 1-.033.062L9.74 19.95a4.5 4.5 0 0 1-6.14-1.646M2.34 7.896a4.5 4.5 0 0 1 2.366-1.973V11.6a.77.77 0 0 0 .388.677l5.815 3.354l-2.02 1.168a.08.08 0 0 1-.071 0l-4.83-2.786A4.504 4.504 0 0 1 2.34 7.872zm16.597 3.855l-5.833-3.387L15.119 7.2a.08.08 0 0 1 .071 0l4.83 2.791a4.494 4.494 0 0 1-.676 8.105v-5.678a.79.79 0 0 0-.407-.667m2.01-3.023l-.141-.085l-4.774-2.782a.78.78 0 0 0-.785 0L9.409 9.23V6.897a.07.07 0 0 1 .028-.061l4.83-2.787a4.5 4.5 0 0 1 6.68 4.66zm-12.64 4.135l-2.02-1.164a.08.08 0 0 1-.038-.057V6.075a4.5 4.5 0 0 1 7.375-3.453l-.142.08L8.704 5.46a.8.8 0 0 0-.393.681zm1.097-2.365l2.602-1.5l2.607 1.5v2.999l-2.597 1.5l-2.607-1.5Z"`
- **Cursor (`466.73×532.09` `Path2D`):** `"M457.43,125.94L244.42,2.96c-6.84-3.95-15.28-3.95-22.12,0L9.3,125.94c-5.75,3.32-9.3,9.46-9.3,16.11v247.99c0,6.65,3.55,12.79,9.3,16.11l213.01,122.98c6.84,3.95,15.28,3.95,22.12,0l213.01-122.98c5.75-3.32,9.3-9.46,9.3-16.11v-247.99c0-6.65-3.55-12.79-9.3-16.11h-.01ZM444.05,151.99l-205.63,356.16c-1.39,2.4-5.06,1.42-5.06-1.36v-233.21c0-4.66-2.49-8.97-6.53-11.31L24.87,145.67c-2.4-1.39-1.42-5.06,1.36-5.06h411.26c5.84,0,9.49,6.33,6.57,11.39h-.01Z"`
- **Google Gemini & Gemini 4 Carbon (`24×24` `Path2D`):** `"M12 1.5C12.3 7.4 16.6 11.7 22.5 12C16.6 12.3 12.3 16.6 12 22.5C11.7 16.6 7.4 12.3 1.5 12C7.4 11.7 11.7 7.4 12 1.5Z"` (blue→purple→pink gradient).
- **GitHub (`24×24` `Path2D`):** `"M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"`
- **Y Combinator:** `#F26522` rounded square + white geometric `Y`.

### B. Pre-Embedded Real MacBook Pro & `@michaelexplainsai` Profile Avatar (NEVER External `https://` URLs!)
External `<img src="https://...">` URLs break `index.html` MP4 canvas export via CORS tainting. **Always embed these exact verified Base64 Data URIs directly inside `short.html`** using `var`:

```js
    var MACBOOK_IMG_DATA_URI = "data:image/webp;base64," +
      "UklGRpQUAABXRUJQVlA4WAoAAAAQAAAA3wEAIQEAQUxQSK0DAAABBlrY/5+NrKSTtY322La1tnd7bF3atm3d2TaKY9s2k3aYdoL/Pxft9jSd7Gy/o//vFxETQB0w1n/NKdNmnH96qxsQkZ8/a3rptMqnVjqFmen/7hXBU0LnmqRqcikREVdOzBTiXjRlrykhMjEThz2tqlOZmTYfZGirQn3ogvOeFT5JEaxUcJ2cvrj85DENq4CFt/xScAWRpJVJUSeXfnvbY0eMirohpzfZrqSgTi9FsTU7PtL0MefkiiKo50vXf2njWISt/fC/flDvF8XsfCO6ti46Qf1f2A+Niaz1nvQkAMh1lusRpd/gygCCznuDI4rulgEGpX1mRK2TCVAo79Kj6cAWgQK6J6KWmzCQ724WTUkLBiKXRJe5IqJy6Nq7G42VhNcKdJk9FOyTx4EVUXtbQEhG0shbihJba77ugSueQlcirfzX96MMukbdVAAX7ZMX4NobXznlP+U/5b8eFXjvHgry8GJwjbjWlthKZDxwxVO9fSXSyn/Kfz0rJeG1N7hk4Y7R4OJUHFztT0zClsgfqIPLWqGBq+W0QdiS/NZa6Eol0JXp9pWG19trYUs07q+DK5fU0LW38p/yn6pKpttXuttXRiUjiS6ri0Za+U/5T/lvNSD+CrrWehdd/Y9pEdgittC1d66bl3FkXmJrwqMOuBIZD11pdMVT6FrjdXQZRzeBi/bOCXTlu33llP+U/5T/lP+U/5T/usewpfy32rPCxIHJPZ4tB5d8bT1w0b0xcMmHB6Hr1yMH1VKsIXyDG9jgfvvlYUDeTwcbg46/bsMBA4moPxH1q9RgIi5PRDFt+5t//aU2iUwRwFBS069ke3//Wt1fiIhLiYhumuz57NWqCJAomSkQXIv3uyKAtnADdAt44VvASxK2BB3E4PKnZCW23L0W+AJahT22+cEDlixcM3TA6Y0CV+3fLYjpW79vw8q3Hx2lUf+T" +
      "G31QSSczWiOihouKUkg8iUBmElrZoZflPeFUUYBFuo5LRI4IXIeIXL/18Y31cjR440v/aKy4qWyrE5Ys2oU6uSPD8u0CM7c2NZfaba1N1Ej5x/ccpWsV6htN5ekziGhm6ezS+Xd+68lQfPv9TKc025FfpeyrpdkO/WqkZsu+Sl87IhTp517PZtKPHDhvATMvuS192ByaNX3noVr4I2d/7MoQpHvXppMmT+qETg4/3olNVByvMMEzrs/JMLz/zl1r8qSJY3St7LCJMa1mjUXfeNUTvx05Uaubx4bu8YqQ1ft05xFaqABWUDggwBAAADCiAJ0BKuABIgE+USSORKOmIZao3YhgBQS0tyhapSZwa/8acx/0x+TteXrfk+ojaofGiU0LXfD5Nl70wxtrNuZmSKqinbPztTlIoOyFrsk4oAtfAlGhzS0M+wjKvgUvYTOBCL/90o2ivJfEfV4qGtfsIyEzGKVumFzBPnj2Z2O7wtnUZixq+or2LiMm0Jspqrey2g+EjylTyeCb+/tg0xEr6MXyZjDXruPkFSXCS8/V8+ViSYHuXD5Txq/9x2d6jWVjmOIXEscJNI3ivp7+pXNMCMuTBpRgbwRG9qePFeNJG1KwXf1b14OKLvs+voOvKozETSec4B6ZYxij3B1O9YHD1ON98CQ23tWfhbdDf86bK8hucPEgpxTYsRCWtm0JUDm6wreHbJUGx+uXBaIwjGbHykVVmk8FlURE+e/3oSBLhSWQViSL+6SxlKdu/tLihE4pNhTb5Z9jQtxcxyt9BXfg62z9e8EJ5IuyeoXAnyvBobO4dAnSSto5JkxRLpIuca4PlMCnqIwSP5avZNWBZY0yszip65YGjAZctkPhuobpbGEW1ClXri5043I5lkwV4PbwczFmV2CNjYrJ6NLZ+4QFAhaLl+Guamz5Kjfg1xPIfBYm5vnWb/Qg/LpO4FNGJW3RHaIKWifm2fswLmqhyWmH4dtd4jifcbzozaUwe7SH" +
      "HYcdPYX5WmS3Ie2CpHL//IXd7F+0A4i31z5xPjNWnmVBCyHDaRZAGhnNKIHkyefsuyX/JRUUGm1bBjNzl+pmFpEo83tEsYwYDxg9oVFxQRn1ePJBI8ebgeRSiDEYPKGG35E9tcXjx4Q+l384mFEbR+4DjQXcPeTjqieA4lBAccE7S0YXsXX6bJPoaz2AuFgeN9DXN8w1aX4dkwtpa32wuprPliIjMtCE1Z+PV5FQfj6x91oEBhpsdF5f9wq6Cl66UVGsjUB5yCT8CnwzKx55nHFYOCO8nmmrLGsVJxCy5LffaTbbRzIQu56JUqTG7S8puhWKeuk6tNnOfVIhVMAJ5UUxRWQvwcDmOPdwEgzq9AftHkborqkSuLZFywQpAL0YZZk13pManLHBoRcyBtUEb1auqHOlf7323WvuyAMAEAkm22GTArkFdMj62mlOdllq0JxxP/QMFI+BLQBSZCs2sGW1PLEnEAvg/W3cBck2+7pjOG9pOMyEuzD+/27BKMYxb7oSzut90VPKqVwEhEpBVSf0hApj+KN9hneVwi3AG+oreBMcLY34m0wTy2rKEofFXOjcqxAUhCOG8AaGpHgBvyoR2k34YmwE4OOO5RUEBWht7v87ANaxg4/jSBfcHUCJ0BOiZz8rUjbkEfWfDX2j+lvniCEo2cxE3zUE0zGbSD0teaqEDY9FDcx/KoAG9XCtXqs4MJSijUE03OzTxH2nJ0sXRORh0Fu/4ULfM5aikNcRLrZSqNlq4xuAeHFAR2KCzC3Dk5TiGP6pONrI2AIS9n2aJJiPJAxOWEGT/zgYOcBf60Hg+u43RTZe/GQ8Yo/NoinQ++k5tjBjakUAKUZJZFL2FVoImdMW+z50a8/+vwH7qZx3Di9bhzCOCVNJhnwWHX8OeVV+NwGdBNAKMq7x9tLCL3GS/xDQGDbrlI8tzS0edArcUUJf9FyjqRUpj7pXO068v+3GMctGkS7XcaPAgSmcyn8KB1FGpz1ch3cb" +
      "U2rtFoqcf8wGuKlhAW7ZXyI9SQI788pRaoGBHvHzRdtpoE+UB3ZPACgynAAA/v02cp7W9xDn/B1peZDHvM6a4g1usE+s7sx1EeZuni2fJurE09Oj4B31CxXrF0zF+XtC/uQJu7Y4U5AY6VcRaGbJh813FOsV1/zofNLlS7KQG0LL4TABEQ2q9IMw/ZAJtiSc96ldLaf0RisrbcXKXXE5c7F2lIFlP67ocn9Ffkx7Q3VZhl9lsPzLyykQCPfDDfz2DfCrY1Iaq9OWEvpa7FTRPANIDOiPkEmAHKEP793S3xVxCw/P9NKk0BHQOl1C9/JaEZf4DRueYkQsUFsnhENHWzyMEutTkPu7wvjuB5V/7SHuvvhBoOlqhT1DzJ43SagB7TaQZqkJxKNekNe2au7WKFueYtfPKnbJtrUsw0JKkoh5OSWniilwSf6B3mgMubwLzf5LIoxTa3E5Gj5lr0vgXIS0FN1VMbVBiGvAs3nbOroUhAC9FpAeadPLDP+fcQAenYUIUzkI+9iDhbPDCi07aH3dR3QuxVYYEluUCaBw2w1w49Sc9jy/3Hy4vy74LOjoy5ZLTra6XnjIaPgviu+MAZEjrlAGO2xmSlABepWLAKQhnZ1Ja29bVsixYrS6KuGMetKZoTYKA2nJHbOgtIGRFs8Nmo5PRf17cYV04P3eHYpfsCv2ED0YugGs9Z42pAAdal5RUvqhLNUC37AlOGvTyxi7MMm3sUmPvEWPZoARjafIPdarpLViDCRgk69F61mG7P0JAncO5nvHh3zOH5NoI556xQfosSGNVEyBMgX7wKQ8m8vm6ElFKKTrmuQ3f9zo0/xKlJWJNZvbOnXUfAAaHBblD1hkeG6znnUVSojS1PI/k0Mq0Qp18U7djp+wTidZ8okrO7eBUwtbOPupaq55Fk/KhP7+Rs2iFGUVU3LA/7L/t0RCSN6I8Tv8M87Zjv/aHqQwYTGdBzXjrSK2RdB6HSPI+d1IO0JOwlcO010Q" +
      "kKO2wslBi5GYb/8pylckOn5fULyC9pTG0J8ygcTFxGZARx1SpwjJdCtQBUJ83g4fu97rWmEepGwGnAIB7zG65WtwG9Nh7KUBhouOZYMQBL3aMtVQQGyt6ZF4SU+NpGwPf/4xe/Xg1VlLFSfbWeCt9V0YSJQX2E6cEjUHlV80Kn1Ekup2u4ei/XnO1OF12JQMBw5zn+L5/BvM6oyAmMgdtbt/kiI9JYK5R4S8UXrY9Inva4Ct6vaoGbB7nxSRIK+XIGv2lVt9hi1jV4l8scIdo7KFtIEraKf2C7kiWyUEEXVMji2WwvcXvlYymouaI6LUdPQYyb32bryQtvDFIcIfLmdIF322uf/UwK9V/XXlbvHVV0bQE7TqYm0vbHuJw/PKl9LKRbLuyzhCAgtIfOPJiS8WtLdBAr83/9Y3Uwko7VZEcQ7CHRQuNYPXA6zV9535KmXTYJ+co+DzTLNelsFSKgVxQRJNTMJsRe0UCszc5UktPEc9mY+vdbZyfftKfLHC4dk5QJuqhRWLJiZsBdoHq5MDPCSvjdpRACiL+/I2gFysUCqttaLR1eeCZPL93xSB+5zaokqrA6DEayDVSrh8RLzOJpGwFOzgFh9GkDUqN3edCZPQBgmRXPZwiSOz8KIudX69Pasdxq6N1YkJdfMUvlNLWOq6y2B1L0/Vun6IpvnMwND4GDeQLapiLxWQVJ82eXYKEX19RSRvWXOvZs3MbTeXC2syhqslmnRjrhxLnC1w0yzqy0SjY1GrsXQaF75wAnlNbi4vNUZQZSfd+AL2VKJxyg9X5TnJF+265yjHW2PkK/bEo8UqPb9tMMeN1+n2uR9ujsX/1LPWNwFowr8VpuhdXCXSYf2vLEb1Ht+Zmr1H7k03qczRx9rrj7kC27iZSqtDZzQZLbX5NptgXtI18tk0mFmorYNa+Zqg9xAZpvmLNddFZgcuXdNquuxJKCdkY0cNZDCiuQbvz1ocBxta2luE0OBYvjpqWmQaCzMn" +
      "7qPspFAuYog5NpGpd2nJyNEnjiZOxJ0uxzaRdkJa+7wJwmrh6eG9Rur4D6GABRozs3g+LT7rHLkCjySrRZDMHMwEmL5Ik9cTL+TVn1CFxN9Y4faB3NUlzpAvzXdOSwzDw0AOEqgDw5U5LwRTxu9XU8j4ZvJXTSC1raWgJLzvrMH698OSTt8lL6oXWjufohS7UKf3qmaknbbj9erMmyOpiggG3YlxHBSQcc1MZpvhtvO95TphC2YrFRkPuslsVme1bReNo7WxDFzcoCrFoBYy3P78LTg+Pwhhfcs9OHACOAv9D7BsmqzbhkDIEfpXXNnZbWHAIutvfU2jYGdjfWUwByQZ/4cZfTM5Fy4173x9yM4QLmlgpbyOHA5Eqa0T3xC9SqCk2R2Ha8PJECFyIQDJmVmnLUNkzV7bynf5ChtRgWkVJ/3vmG8NS04q/ANUx/K6TAyIYM9F7hkwe/j19iM/mzwhIe8J6BH06Tg+z3iUcOFbFHywAYjDfw2ufkIZE8BJ2AlMIy5RUJVCOjfVWxmx8yXV5mx1qVWl1ti8QN0vBRsNZr2Y08n1OkCsCliVBej9jh/x3uzHkcAfohXs2AszJapPkbQv5ij4XHwFZ8a2nFd8nJcmG6ly9LzcHTJTWazV5kFaPnO6F16IrGxVbZ5iKZWXEgwhrivko56WJZHzZlPWGhvcXtPusfZyV9JA5C8pgLk1UUHUrtLt6G7Pip5bCR7YIiTK4GbR2PPTW1cii8BBSXSAJQIKSEp87ST8Jc3KkWIWprEVcnFSz1f/iyRklebK8ojU0a3L2yDcZ8dOrDLSAOdfdqJymQCdS7c/KUjIcYleZpCZmfKbKFI/AsAHOh+g6iU5lUizOZ7DZQRDJ1fs/qbsf6Qn0t9U9ixZuDvg+PwNXbzgZrjwgLgJ+RTq+/loDSViwbGpwpTaGfBcvsL37c/ZHuHm19UZRimg7sbh4qKf7LIywn/je1jiEg2QPISy2Fcz57bxFCSTu9tW" +
      "vWvLuRytsSRHp/UKvSmhtqwUcB0hah740hZuFSZVHtCr8uXrZeh3GSOsZ6goeL6buSaNFr9eBywiHMEo22XIx6iIlg7ih+GsLU6+CfGrvwB1IBXWNMEktmAvKFEgnaaSm4juJ2kcIU7Txu/kat3H1C4nU7va4LA1FbbFdL3gVqQQcY+VIX9UUtwQ0i6RJEuSotOR4ONwkWVNf/FnSCcY1GJ+QI8+GQrjyvQIHLgJ+hlKrkDzu5/Ecy4LPZpFWXtf3LhDdwcb5Kw8yEkXPwmJ5F8VdyKVELPahDgGad+RK4Cq41kLCKThW0Mcv6Fua/0gWnqsR6N2ff5r7s9Nh7Rz2w52MwusOSdGaTFehi1vXrfQtPjlxp3pXtyIeJrqa154FpSyc0Wwqlih1bZ0WzEaGRQ+24LBhjHIUyNNt7XbUnt6ELSEIeGgw0196b/7sp83Ii+9J8DoDojp4Mc3x++67UIpeQsug8mk9BWHRPoiHq3lEX0huLZBQiMUA8Eye4s0x0WYL6eeG4bmrBqEilfPQ1FJTZwBNTatqOjtxVRZEoOoe9Dh56uHET/WOUEo65cVN+S3tnv5mr6krWGH/B9puyU6E97Niyd/+VPR9QPrL9Np+ZnfeEFzEvQCf6egJbMVfBHufZd3cec9dvwmzGGKR1zMX8KiQcwgZkkncG0sw1eqXwQNalVLZ0kwtbgvm1Nar8eLRUtO+JWmi6IaoYkemxMSJQ29asv1n/vWVAcmdPpSWbCEXWkie8Yt7GHsEieFdDxfevk1B9rze0U4vCBtN/ez4QWspTV0PQ9RPil7YrItBNovmW5Zd6Fd6FJ8uA2KVPB+PwF6wiZuUFGiQk1pmWtDAknSBDy+eZI9sZceiz8rGlGDf8o+IKQuXpmbqPJWPzJ7isA/lNPH7gJUJgrPs5qtJWAQUu+Bx+C9ozcuZfu0C9NAQ0H/yGV4yu4+NubFIoJnpp/XXVl7GlayzETNqJInmYPHFfpePdDUSRGj" +
      "j1duoK6JWGrhoPLZUd6dlx7oJG8KXZAAAAA=";

    var PROFILE_AVATAR_DATA_URI = "data:image/jpeg;base64," +
      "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";

    var PROFILE_AVATAR_DATA_URI = "data:image/jpeg;base64," +
      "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";

    // Corner flood-fill white-background stripper + tight crop
    var macProcessedCanvas = null;
    function processMacbookImage(img) {
      var iw = img.naturalWidth || img.width;
      var ih = img.naturalHeight || img.height;
      if (!iw || !ih) return null;
      var oc = document.createElement("canvas");
      oc.width = iw;
      oc.height = ih;
      var octx = oc.getContext("2d");
      octx.drawImage(img, 0, 0);
      var id = octx.getImageData(0, 0, iw, ih);
      var d = id.data;
      var visited = new Uint8Array(iw * ih);
      var q = new Int32Array(iw * ih);
      var head = 0, tail = 0;

      var isBg = function (idx) {
        var p = idx * 4;
        if (d[p + 3] < 18) return true;
        return d[p] > 236 && d[p + 1] > 236 && d[p + 2] > 236;
      };
      var push = function (idx) {
        if (!visited[idx] && isBg(idx)) {
          visited[idx] = 1;
          q[tail++] = idx;
        }
      };
      for (var x = 0; x < iw; x++) { push(x); push((ih - 1) * iw + x); }
      for (var y = 0; y < ih; y++) { push(y * iw); push(y * iw + (iw - 1)); }
      while (head < tail) {
        var idx = q[head++];
        d[idx * 4 + 3] = 0;
        var px = idx % iw, py = (idx - px) / iw;
        if (px > 0) push(idx - 1);
        if (px < iw - 1) push(idx + 1);
        if (py > 0) push(idx - iw);
        if (py < ih - 1) push(idx + iw);
      }
      octx.putImageData(id, 0, 0);

      var minX = iw, minY = ih, maxX = -1, maxY = -1;
      for (var yy = 0; yy < ih; yy++) {
        for (var xx = 0; xx < iw; xx++) {
          if (d[(yy * iw + xx) * 4 + 3] > 12) {
            if (xx < minX) minX = xx; if (xx > maxX) maxX = xx;
            if (yy < minY) minY = yy; if (yy > maxY) maxY = yy;
          }
        }
      }
      if (maxX < minX || maxY < minY) return oc;
      var cw = maxX - minX + 1, ch = maxY - minY + 1;
      var cropped = document.createElement("canvas");
      cropped.width = cw;
      cropped.height = ch;
      cropped.getContext("2d").drawImage(oc, minX, minY, cw, ch, 0, 0, cw, ch);
      return cropped;
    }

    var macSrc = MACBOOK_IMG_DATA_URI || (typeof localStorage !== "undefined" ? localStorage.getItem("short_macbook_data_uri") : "") || "";
    var macImg = new Image();
    if (macSrc) {
      macImg.onload = function () {
        macProcessedCanvas = processMacbookImage(macImg);
        if (!window.__hfControlled) renderAt(lastT);
      };
      macImg.src = macSrc;
    }

    var avatarReady = false;
    var avatarImg = new Image();
    avatarImg.onload = function () {
      avatarReady = true;
      if (!window.__hfControlled) renderAt(lastT);
    };
    avatarImg.src = PROFILE_AVATAR_DATA_URI;

    function drawProfileAvatar(c, cx, cy, r) {
      c.save();
      c.beginPath();
      c.arc(cx, cy, r, 0, Math.PI * 2);
      c.clip();
      if (avatarReady) {
        c.drawImage(avatarImg, cx - r, cy - r, r * 2, r * 2);
      } else {
        var g = c.createRadialGradient(cx, cy, r * 0.1, cx, cy, r);
        g.addColorStop(0, "#EF4444");
        g.addColorStop(1, "#18181B");
        c.fillStyle = g;
        c.fillRect(cx - r, cy - r, r * 2, r * 2);
      }
      c.restore();
      c.save();
      c.strokeStyle = "rgba(255,255,255,0.22)";
      c.lineWidth = 2;
      c.beginPath();
      c.arc(cx, cy, r, 0, Math.PI * 2);
      c.stroke();
      c.restore();
    }
```

---

## 9. Technical Canvas Rules for `short.html`

1. **Auto-Detectable Duration Metadata (REQUIRED):**
   - `<canvas id="c" width="1080" height="1920" data-duration="SECONDS"></canvas>`
   - `var DURATION = SECONDS;`
   - `window.__SHORT_DURATION = DURATION;`
2. **CRITICAL — `var` + `(function () { ... })();` Redeclaration Safety:**
   - Wrap the entire `<script>` inside a classic IIFE `(function () { ... })();` and use **`var`** (never top-level `const`/`let`) for all script-level constants, assets (`MACBOOK_IMG_DATA_URI`, `PROFILE_AVATAR_DATA_URI`), helpers, and state. This guarantees ZERO `SyntaxError: Identifier '...' has already been declared` even if a host workspace reloads or double-evaluates `<script>`.
3. **CRITICAL — `roundRectPath()` Open-Path Safety (ZERO Unreset `roundRect` Calls!):**
   - In Chromium's HTML5 Canvas implementation, **native `ctx.roundRect()` appends to the current open path WITHOUT calling `beginPath()`**, and `ctx.save()` / `ctx.restore()` NEVER reset the current path!
   - **MANDATORY RULE:** Always define `function roundRectPath(c, x, y, w, h, r) { c.beginPath(); c.roundRect(x, y, w, h, r); }` and use **`roundRectPath(...)`** exclusively everywhere!
4. **CRITICAL — Opaque `fillStyle` Reset Before Emojis:**
   - Before drawing any emoji (`🌐`, `📱`, `⚡`, `🎁`, `🔗`, `✨`, `⚠️`, `★`) via `c.fillText(...)`, ALWAYS reset `c.fillStyle = "#111114"` or `"#FFFFFF"` (100% alpha!). If `c.fillStyle` still holds a translucent container tint (e.g. `#3B82F61A`), Skia/Canvas renders the emoji pale/whitish at 10% opacity!
5. **Deterministic Offscreen Blur-Morph (`fxCanvas` + `compositeBlurredContent`):**
   - Use a second `1080×1920` offscreen canvas `fxCanvas` to stamp outgoing/incoming scenes once and composite 3 deterministic micro-offset passes (`-blurPx`, `0`, `+blurPx`) during `0.14–0.16s` pre-blur wipes and `0.26s` same-polarity blur morphs — avoiding `ctx.filter` and preventing internal card transparency artifacts.
6. **Pure Deterministic `renderAt(t)`:**
   - Every frame at time `t` MUST depend **only on `t`**. Precompute `darkGridCanvas`, `lightGridCanvas`, `finaleBaseCanvas`, and seeded particles once at startup using `mulberry32(seed)`.
   - **NEVER call `Math.random()` inside `renderAt(t)`**, never use `ctx.filter`, never use CSS animations/transitions, and never use external `https://` `<img>` URLs.
   - Always validate generated `<script>` with `node --check` (including double-eval check) if a JS runtime is available.
7. **Font Cache Invalidation & Polyfills:**
   - Include `roundRect` polyfill, `bufCanvas` (`1080×1920`), `fontsVersion` + `textWidthCache.clear()` cache invalidation when Google Fonts finish loading, `window.renderAt = renderAt;`, `hf-seek` listener (`window.__hfControlled = true; renderAt(e.detail.time);`), and `requestAnimationFrame(tick)` loop.
8. **Complete Standalone HTML Only:** Always output the full `short.html` from `<!doctype html>` to `</html>` with zero `...` omissions.

---

## 10. Sound Design (`sfx.json`) — Supported Procedural Kinds Only

Always deliver a matching `sfx.json` alongside `short.html` synced to exact timestamps. Use **ONLY** `index.html`'s built-in procedural `kind` values:
- `whoosh` — side-slam entrances, pre-blur circular sphere polarity wipes, card morphs, light-sweep banners, DM toast slide-down
- `pop` — pool/spotlight card activations, glass pills, micro-clause hero snaps, comment bubbles, `Follow` click
- `tick` — glowing blue-caret letter typing, terminal keystrokes, rolling split-flap odometer ticks, cursor clicks, `/undo` button taps, bar chart waves
- `glitch` — subagent swarms, parallel Git worktrees launching, integration dock cascades, terminal runs
- `boom` — MacBook Pro starburst reveal, major XP milestones, `FREE` / `FREE ALTERNATIVE` / `$0 INCLUDED` stamp slams
- `impact_ice` — sharp `$200/mo` red strikethroughs, `NO CARD` / `ZERO RAFFLES` snaps
- `chime` / `bell` — checks passed, `30h` gauge fills, `0 MERGE CONFLICTS`, `Follow` confirmed, `+1,000 XP` / DM sent
- `steam` / `horn` / `thunder` / `ocean` / `bubbles` — optional atmospheric effects

```json
{
  "duration": 25.55,
  "voice_gain": 1.0,
  "sfx_gain": 0.85,
  "events": [
    {"kind": "whoosh", "start": 0.00, "duration": 0.24, "gain": 0.72},
    {"kind": "impact_ice", "start": 0.65, "duration": 0.22, "gain": 0.68},
    {"kind": "boom", "start": 1.48, "duration": 0.32, "gain": 0.74},
    {"kind": "boom", "start": 2.80, "duration": 0.34, "gain": 0.76},
    {"kind": "whoosh", "start": 3.50, "duration": 0.40, "gain": 0.85},
    {"kind": "chime", "start": 4.10, "duration": 0.34, "gain": 0.66},
    {"kind": "glitch", "start": 8.90, "duration": 0.26, "gain": 0.54},
    {"kind": "whoosh", "start": 13.02, "duration": 0.36, "gain": 0.86},
    {"kind": "bell", "start": 14.41, "duration": 0.50, "gain": 0.74},
    {"kind": "impact_ice", "start": 17.55, "duration": 0.28, "gain": 0.76},
    {"kind": "whoosh", "start": 18.54, "duration": 0.26, "gain": 0.74},
    {"kind": "bell", "start": 21.30, "duration": 0.55, "gain": 0.74},
    {"kind": "chime", "start": 23.99, "duration": 0.55, "gain": 0.72}
  ]
}
```
