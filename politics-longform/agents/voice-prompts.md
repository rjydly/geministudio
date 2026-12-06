# Veus — guia pràctica (VoiceStudio local, sense claus d'API)

Tot això és **gratis, local i sense compte**. Cap clau, cap facturació, cap Google AI Studio.

---

## 1. Instal·lar VoiceStudio (Windows)

1. Descarrega l'instal·lador des de `voicestudio.sh/download` (secció Windows).
2. L'instal·lador **no està signat**: Windows mostrarà *SmartScreen*. Fes **Més informació → Executa igualment**.
   Alternativa si no vols instal·lar res a Windows: escriu a `voicestudio.sh/download` la versió **Docker** o la de **Linux/WSL2**.
3. Primer arrencada: l'app prepara el seu propi Python i baixa els models que triïs al **Model Catalogue**.
4. Comprova que l'API local respon (opcional):

```bash
curl localhost:3900/health
```

---

## 2. Dissenya una veu

**Model Catalogue → motor → Use**, i després **Voice design**.

### Si el personatge parla en anglès (OmniVoice, el motor per defecte)

Voice design accepta **atributs separats per comes**. Un sol valor per categoria:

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

**Model Catalogue → VoxCPM2 → Install** (un clic, pes de diversos GB, 48 kHz).

Voice design accepta **una frase lliure**:

```
a Spanish man in his early fifties, deep resonant voice, Madrid accent, solemn slow delivery
```

VoxCPM2 suporta 30 idiomes, **castellà inclòs**. En CPU va lent (minuts per frase): amb GPU va bé.

---

## 3. Taula per enganxar (les 15 veus del cast)

| id | Personatge | Motor | Design (copiar literalment) |
|---|---|---|---|
| `trump` | Donald Trump | OmniVoice | `male, elderly, low pitch, american accent` |
| `musk` | Elon Musk | OmniVoice | `male, middle-aged, low pitch, american accent` |
| `putin` | Vladimir Putin | OmniVoice | `male, elderly, low pitch, russian accent` |
| `zelensky` | Volodymyr Zelensky | OmniVoice | `male, middle-aged, high pitch, russian accent` |
| `xi` | Xi Jinping | OmniVoice | `male, elderly, low pitch, chinese accent` |
| `macron` | Emmanuel Macron | VoxCPM2 | `a French man in his late forties, clear tenor voice, French accent, precise and slightly impatient delivery` |
| `milei` | Javier Milei | VoxCPM2 | `an Argentine man in his mid fifties, high energy rapid-fire voice, nasal tone, Buenos Aires accent, shouty` |
| `netanyahu` | Benjamin Netanyahu | VoxCPM2 | `an Israeli man in his mid seventies, deep calm voice, slow formal delivery, slight accent` |
| `sanchez` | Pedro Sánchez | VoxCPM2 | `a Spanish man in his early fifties, deep resonant voice, Madrid accent, solemn slow delivery` |
| `feijoo` | Alberto Núñez Feijóo | VoxCPM2 | `a Spanish man in his mid sixties, warm low voice, Galician accent, calm avuncular delivery` |
| `abascal` | Santiago Abascal | VoxCPM2 | `a Spanish man in his early fifties, sharp dry voice, Basque accent, clipped declamatory delivery` |
| `yolanda` | Yolanda Díaz | VoxCPM2 | `a Spanish woman in her early fifties, bright clear voice, Galician accent, fast earnest delivery` |
| `montero` | María Jesús Montero | VoxCPM2 | `a Spanish woman in her late fifties, precise dry voice, Andalusian accent, rapid ministerial delivery` |
| `puente` | Óscar Puente | VoxCPM2 | `a Spanish man in his mid fifties, dry sarcastic voice, Castilian accent, fast ironic delivery` |
| `alvise` | Alvise Pérez | VoxCPM2 | `a Spanish man in his mid thirties, raspy fast voice, Madrid accent, aggressive broadcast delivery` |

Les mateixes dades són a `voices.json` i, dins del studio, al desplegable **PAS 1 → Personatge** amb el botó **📋 Copiar descripció de veu**.

---

## 4. Fixa la veu per sempre (el truc important)

Una veu **dissenyada** balla una mica entre generacions. Per tenir sempre **exactament** la mateixa veu:

1. Dissenya la veu.
2. Genera **una mostra de 10–15 s** amb el text de prova de `voices.json` (`sample_text`).
3. Exporta-la com a WAV.
4. A partir d'aquí, fes-la servir com a **clipping de referència** (clone) per a totes les generacions.

La mostra és sintètica i l'has creat tu → no hi ha consentiment de tercers. El timbre queda fixat i no depèn del prompt.

---

## 5. Regla absoluta: no clonis persones reals

Ni Trump, ni Sánchez, ni ningú. Ho prohibeixen els termes d'OmniVoice i de VoiceStudio (cal el consentiment del propi parlant), i a Espanya la veu està protegida per la LO 1/1982. La **caricatura** (descriure una veu) és legal; el **clon** d'una veu real no ho és.

Si necessites una veu molt concreta: **grava't tu** fent la teva imitació (10 s) i clona **la teva**. El consentiment és teu.

---

## 6. Generar l'àudio del vídeo

1. Escriu el guió (ES o EN, **mai català**).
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
