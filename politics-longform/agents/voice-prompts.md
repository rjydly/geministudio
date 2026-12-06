# Veus — guia pràctica (VoiceStudio local, sense claus d'API)

Tot això és **gratis, local i sense compte**. Cap clau, cap facturació, cap Google AI Studio.

El catàleg complet és a **`voices.json`**: cada personatge té un `design` curt (atributs per a OmniVoice), un `design_voxcpm2` llarg (text lliure) i un **perfil de veu** complet (`voice`, `prosody`, `signature`, `avoid`, `sample_lines`).

---

## 1. Instal·lar VoiceStudio

1. Descarrega l'instal·lador des de `voicestudio.sh/download` (versió **Stable**). Windows, macOS (Apple Silicon, 13.3+) o Linux.
2. L'instal·lador **no està signat**: a Windows surt *SmartScreen* → **Més informació → Executa igualment**; al Mac, **clic dret → Obre**.
3. Primera arrencada: obre el **Launchpad**, comprova backend i carpetes. Deixa l'app oberta mentre baixa models.
4. **Catalogue** → tria motor → **Install** → espera que l'estat digui *ready*. `Ctrl+E` (⌘E) canvia de motor.
5. Comprova que l'API local respon (opcional):

```bash
curl localhost:3900/health
```

---

## 2. Dissenya una veu

Barra lateral → **Voice**. A dalt, canvia **From audio** per **By design**.
(La guia antiga en deia "Voice design"; el que compta és la pestanya **By design**.)

### Si el personatge parla en anglès (OmniVoice, el motor per defecte)

Al camp **Describe your voice** va el `design` de `voices.json`: **atributs separats per comes**, un sol valor per categoria.

| Categoria | Valors |
|---|---|
| gender | `male`, `female` |
| age | `child`, `teenager`, `young adult`, `middle-aged`, `elderly` |
| pitch | `very low pitch`, `low pitch`, `moderate pitch`, `high pitch`, `very high pitch` |
| style | `whisper` |
| accent | `american`, `british`, `australian`, `canadian`, `indian`, `chinese`, `korean`, `portuguese`, `russian`, `japanese` + ` accent` |

Exemple que ja funciona:

```
male, elderly, low pitch, american accent
```

> ⚠️ OmniVoice només ha entrenat el *voice design* en **anglès i xinès**. Per a castellà, usa VoxCPM2.

### Si el personatge parla en castellà (VoxCPM2)

**Catalogue → VoxCPM2 → Install** (un clic, pes de diversos GB, 48 kHz, 30 idiomes amb castellà).

**Describe your voice** accepta **text lliure i diverses clàusules**. Aquí no hi va el `design` curt sinó el `design_voxcpm2`, que descriu físicament la veu:

```
a Spanish man in his early fifties, deep resonant baritone with a slightly veiled chest tone,
firm consonants and open vowels with a soft Madrid accent, long subordinate sentences delivered
at a slow stately pace, deep audible breath before each institutional phrase, uniformly low volume
with a slight crescendo into the closing words, a long pause before "España"
```

Ajusta **una dimensió alhora** (edat, pes, to, ritme, accent, energia) i mantén la mateixa *seed* mentre compares versions properes. Quan t'agradi: **Save design profile** amb un nom clar (`sanchez-ES-v1`).

---

## 3. Taula per enganxar (les 15 veus del cast)

`design` = el que s'enganxa a OmniVoice. Si fas servir VoxCPM2, enganxa-hi el `design_voxcpm2` de `voices.json` (més llarg i més precís).

| id | Personatge | Motor | Design (OmniVoice) | To | Ritme | El que el fa reconeixible |
|---|---|---|---|---|---|---|
| `trump` | Donald Trump | OmniVoice | `male, elderly, low pitch, american accent` | 85–115 Hz | 95–120 ppm | Comença fort i acaba en murmuri; fragments de 4–7 paraules; `believe me` |
| `musk` | Elon Musk | OmniVoice | `male, middle-aged, low pitch, american accent` | 100–125 Hz | 110–140 ppm | Frase a mitges, `so, uh`, planor de podcast |
| `putin` | Vladimir Putin | OmniVoice | `male, elderly, low pitch, russian accent` | 95–120 Hz | 70–90 ppm | Quasi xiuxiueig, pauses de fins a 2,5 s |
| `zelensky` | Volodymyr Zelensky | OmniVoice | `male, middle-aged, high pitch, russian accent` | 120–160 Hz | 150–175 ppm | Ràpid i cansat; sospir abans de la broma |
| `xi` | Xi Jinping | OmniVoice | `male, elderly, low pitch, chinese accent` | 90–115 Hz | 65–85 ppm | Comunicat llegit; tot baixa; silenci com a resposta |
| `macron` | Emmanuel Macron | VoxCPM2 | `a French man in his late forties, clear tenor voice, French accent, precise and slightly impatient delivery` | 120–150 Hz | 130–150 ppm | Frase llarga amb subordinades i sospir final |
| `milei` | Javier Milei | VoxCPM2 | `an Argentine man in his mid fifties, high energy rapid-fire voice, nasal tone, Buenos Aires accent, shouty` | 140–200 Hz | 190–220 ppm | Número repetit tres cops i crit al mot clau |
| `netanyahu` | Benjamin Netanyahu | VoxCPM2 | `an Israeli man in his mid seventies, deep calm voice, slow formal delivery, slight accent` | 100–125 Hz | 85–100 ppm | Pausa teatral; pregunta i la contesta ell |
| `sanchez` | Pedro Sánchez | VoxCPM2 | `a Spanish man in his early fifties, deep resonant voice, Madrid accent, solemn slow delivery` | 85–110 Hz | 90–110 ppm | Pausa llarga i `España` al final |
| `feijoo` | Alberto Núñez Feijóo | VoxCPM2 | `a Spanish man in his mid sixties, warm low voice, Galician accent, calm avuncular delivery` | 95–120 Hz | 95–115 ppm | Frase que s'atura, `hombre`, cap conclusió |
| `abascal` | Santiago Abascal | VoxCPM2 | `a Spanish man in his early fifties, sharp dry voice, Basque accent, clipped declamatory delivery` | 110–135 Hz | 100–120 ppm | Clàusules tallades amb pausa i `señores` |
| `yolanda` | Yolanda Díaz | VoxCPM2 | `a Spanish woman in her early fifties, bright clear voice, Galician accent, fast earnest delivery` | 140–175 Hz | 165–190 ppm | `Es que` + empatia + cop final, sense aire |
| `montero` | María Jesús Montero | VoxCPM2 | `a Spanish woman in her late fifties, precise dry voice, Andalusian accent, rapid ministerial delivery` | 150–185 Hz | 170–195 ppm | Xifres encadenades; `los datos son los datos` |
| `puente` | Óscar Puente | VoxCPM2 | `a Spanish man in his mid fifties, dry sarcastic voice, Castilian accent, fast ironic delivery` | 110–135 Hz | 130–150 ppm | Parany, pausa i ganivet; mai crida |
| `alvise` | Alvise Pérez | VoxCPM2 | `a Spanish man in his mid thirties, raspy fast voice, Madrid accent, aggressive broadcast delivery` | 150–200 Hz | 185–215 ppm | Revelació sense aire; `nadie lo va a decir` |

Les mateixes dades són a `voices.json` i, dins del studio, al desplegable **PAS 1 → Personatge**, amb **📋 Copiar descripció de veu** (el `design`) i **📋 Copiar perfil complet** (tot el brief: timbre, prosòdia, muletilles, què evitar i línies de prova).

---

## 3b. El perfil complet (què és cada camp i com s'usa)

Cada veu de `voices.json` té, a més del `design`:

| Camp | Què hi ha | Per a què serveix |
|---|---|---|
| `design_voxcpm2` | Paràgraf de text lliure: timbre, ressonància, articulació, dinàmica, pauses, emoció | **Enganxar-lo a VoxCPM2 → Describe your voice**. És el prompt de disseny més precís |
| `voice` | `summary`, `timbre`, `pitch_hz`, `pace_wpm`, `articulation`, `breath`, `dynamics`, `pauses`, `emotion`, `recording` | Fixar el personatge: dos vídeos del mateix polític han de sonar igual |
| `prosody` | Regles d'actuació ("comença fort i acaba en murmuri", "pausa abans del nom") | **Llegeix-les abans d'escriure el diàleg**: el guió s'ha d'escriure per a aquesta manera de dir-lo |
| `signature` | Muletilles i frases fetes | Han d'aparèixer al guió (2–3 per bloc), no inventar-ne de noves |
| `avoid` | Errors que fan la veu genèrica | Comprovar-ho abans de donar el guió per bo |
| `tone_notes` | Què transmet | To global del personatge |
| `sample_text` | 10–15 s de mostra | Generar-la i desar-la per fixar el timbre (vegeu §4) |
| `sample_lines` | Tres línies: neutra, pic i remat | Provar la veu dissenyada abans de gravar el guió sencer |

Exemple (Trump, resumit):

```json
"voice": {
  "summary": "Miting: entra fort, s'ho creu del tot, i deixa caure el final.",
  "timbre": "Greu i rascat, ressonància de pit, nas pinçat a les vocals llargues.",
  "pitch_hz": "85–115 Hz de base; pics a 135–150 Hz a les llistes.",
  "pace_wpm": "95–120, amb aturades freqüents.",
  "dynamics": "Fort→fluix dins de la mateixa frase."
},
"prosody": ["Cada clàusula comença fort i acaba en un murmuri.", "Repeteix l'adjectiu dues vegades."],
"signature": ["believe me", "tremendous"],
"avoid": ["to educat i polit", "ritme constant i monòton"]
```

Regla pràctica: **una veu = una entrada de `voices.json`**. No es re-descriu la veu a cada vídeo; es copia el camp que toqui.

---

## 4. Fixa la veu per sempre (el truc important)

Una veu **dissenyada** balla una mica entre generacions. Per tenir sempre **exactament** la mateixa veu:

1. Dissenya la veu i desa-la amb **Save design profile**.
2. Genera **una mostra de 10–15 s** amb el `sample_text` de `voices.json`.
3. Exporta-la com a WAV.
4. A partir d'aquí, fes-la servir com a **clip de referència** (*From audio*) per a totes les generacions. També pots exportar la mostra amb `curl` contra l'API local (`localhost:3900`, `response_format: "wav"`).

La mostra és sintètica i l'has creat tu → no hi ha consentiment de tercers. El timbre queda fixat i no depèn del prompt.

---

## 5. Regla absoluta: no clonis persones reals

Ni Trump, ni Sánchez, ni ningú. Ho prohibeixen els termes d'OmniVoice i de VoiceStudio (cal el consentiment del propi parlant), i a Espanya la veu està protegida per la LO 1/1982. La **caricatura** (descriure una veu) és legal; el **clon** d'una veu real no ho és.

Si necessites una veu molt concreta: **grava't tu** fent la teva imitació (10 s) i clona **la teva**. El consentiment és teu.

---

## 6. Generar l'àudio del vídeo

1. Escriu el guió (ES o EN, **mai català**) amb la prosòdia del personatge en ment.
2. Genera'l amb la veu del personatge (una línia per personatge si n'hi ha més d'un).
3. Exporta **WAV o MP3, mono**.
4. Arrossega'l a **PAS 1** de `politics-longform/index.html` (un àudio per bloc, ~30 s) → **Transcriure Tots els Àudios (Whisper AI)** → **Copiar Transcripció Completa**.
5. Enganxa el JSON al xat perquè es generi l'animació.

---

## 7. Alternativa sense instal·lar res: Piper

- **Al navegador:** `piper-tts-web` (ONNX Runtime Web). Veus predefinides `es_ES`, `en_US`, `en_GB`. Zero instal·lació, offline, ràpid (~7× temps real amb 1 fil).
- **A Windows:** `piper.exe -m ca_ES-upc_ona-medium.onnx -f out.wav` (o qualsevol veu d'`es_ES`/`en_US`).
- Qualitat clara però plana: perfecte per narrador i per provar ràpid, no per fer veu de personatge.

## 8. Llicències (si algun dia monetitzes)

| Motor | Pesos | Monetitzar? |
|---|---|---|
| OmniVoice | CC-BY-NC | ❌ no |
| VoxCPM2 / CosyVoice 3 | termes no resolts al catàleg de VoiceStudio | ⚠️ revisa-ho |
| Qwen3-TTS | Apache-2.0 | ✅ sí (a Windows, fora de VoiceStudio) |
| Kokoro-82M | Apache-2.0 | ✅ sí (a VoiceStudio només via MLX, Apple Silicon) |
| Piper | MIT / CC-BY per veu | ✅ sí (amb atribució) |

Si el canal es monetitza, la combinació neta és **Piper o Kokoro per narració** i **Qwen3-TTS** per personatges.
