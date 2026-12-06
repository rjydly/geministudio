# Cast — fitxes dels personatges

Regla d'or: **3 trets, 1 objecte, 1 silueta.** Si a 15 % de mida no s'identifica, el tret és massa petit o massa genèric.

Tots els personatges usen el rig verbatim de `skill.md` §6 (`drawCuteCharacter` + `drawCuteHead`). Cada fitxa indica els paràmetres del rig i, si cal, **un sol** overlay custom dibuixat just després del personatge.

> **Avis legal, a la fitxa i al vídeo:** aquestes són caricatures de ficció. Cap frase dels guions és una cita real. Tots els personatges són paròdia i el vídeo porta `PARODIA · voz generada por IA`.

---

## Com llegir una fitxa

```
RIG      skinCol / hairCol / bodyCol / trimCol / outfit / hat / expr / glasses / mustache
OVERLAY  funció extra (cabell, barba, cella) dibuixada damunt del cap
PROP     l'objecte que mai no deixa anar
VEU      engine + design (copiar tal qual a VoiceStudio)
BORDÓ    tic verbal que va al guió (mai a la veu)
NO       el que no s'ha de fer mai amb aquest personatge
```

---

# Internacional (vídeos en anglès)

## 1. Donald Trump — `trump`

- **3 trets:** floc daurat pentinat endavant · corbata vermella llarguíssima · celles enfadades permanents.
- **Silueta:** el floc i la corbata sobreïxen del cos; és l'única silueta del cast amb una diagonal daurada a dalt.
- **RIG:** `skinCol:'#f6c9a0'`, `hairCol:'#e8c46a'`, `bodyCol:'#1b2436'`, `trimCol:'#c62828'`, `outfit:'suit'`, `expr:'grumpy'`.
- **OVERLAY:** `drawTrumpQuiff` — el·lipse daurada `#e8c46a` girada `-0.25` a `(x+22s, y-284s)` + un bucle cap enrere; contorn `#141216` 7 px.
- **PROP:** faristol amb dos micros.
- **VEU:** `omnivoice` · `male, elderly, low pitch, american accent`
- **BORDÓ:** superlativa cada frase, s'interromp a si mateix, acaba amb *"believe me"*, *"tremendous"*, *"we'll see"*.
- **NO:** no dibuixar-lo gras de caricatura cruel, ni amb símbols de partit, ni fent jocs sobre salut o família.

## 2. Elon Musk — `musk`

- **3 trets:** cabell fosc curt i pla · samarreta negra sota jaqueta · postura encorbada mirant el mòbil.
- **Silueta:** cap lleugerament inclinat endavant + braços baixos cap al mòbil.
- **RIG:** `skinCol:'#f2cdae'`, `hairCol:'#2b2118'`, `bodyCol:'#1a1a1c'`, `trimCol:'#3a3a40'`, `outfit:'hoodie'`, `expr:'happy'`, `lookY:1`.
- **OVERLAY:** cap.
- **PROP:** coet de joguina / el mòbil amb què tuiteja.
- **VEU:** `omnivoice` · `male, middle-aged, low pitch, american accent`
- **BORDÓ:** frases a mig fer, pauses `"uh…"`, i de cop una afirmació absurda dit amb to mort.
- **NO:** no fer-lo semblar un dolent de còmic; el gag és el coet, no la persona.

## 3. Vladimir Putin — `putin`

- **3 trets:** cabell gris arrere · ulls molt petits i fixos · taula llarguíssima.
- **Silueta:** espatlles rectes, braços enganxats al cos, cap quiet.
- **RIG:** `skinCol:'#f0d2b8'`, `hairCol:'#9aa0a6'`, `bodyCol:'#20242c'`, `trimCol:'#3d4450'`, `outfit:'suit'`, `expr:'grumpy'`.
- **OVERLAY:** celles molt baixes (dues línies gruixudes).
- **PROP:** taula de 6 metres amb un sol got.
- **VEU:** `omnivoice` · `male, elderly, low pitch, russian accent`
- **BORDÓ:** parla baix, pauses llargues, mai puja el to: l'amenaça és el silenci.
- **NO:** cap referència a malalties, ni imatges bèl·liques reals, ni víctimes.

## 4. Volodymyr Zelensky — `zelensky`

- **3 trets:** barba curta · samarreta oliva · cara cansada.
- **Silueta:** cos prim, samarreta arrugada, cap alt.
- **RIG:** `skinCol:'#eec9a6'`, `hairCol:'#3a2a1e'`, `bodyCol:'#55613a'`, `trimCol:'#3f4a2b'`, `outfit:'singlet'`, `expr:'panting'`.
- **OVERLAY:** barba curta (`#4a3324`) cobrint la mandíbula.
- **PROP:** armilla o tassa de cafè.
- **VEU:** `omnivoice` · `male, middle-aged, high pitch, russian accent`
- **BORDÓ:** ràpid, frases curtes, humor sec sota pressió.
- **NO:** cap mofa de la guerra ni de víctimes civils. El gag ha de ser diplomàtic, no bèl·lic.

## 5. Xi Jinping — `xi`

- **3 trets:** cabell negre pentinat endavant · vestit fosc amb corbata vermella curta · expressió totalment neutra.
- **Silueta:** postura simètrica perfecta, mans sobre la falda.
- **RIG:** `skinCol:'#f2cfa8'`, `hairCol:'#171310'`, `bodyCol:'#1a2130'`, `trimCol:'#b3242a'`, `outfit:'suit'`, `expr:'sleep'` → canviar a `'happy'` només al gag final.
- **OVERLAY:** cap.
- **PROP:** faristol amb dos fulls perfectament alineats.
- **VEU:** `omnivoice` · `male, elderly, low pitch, chinese accent`
- **BORDÓ:** molt lent, repetició burocràtica, el silenci com a resposta.
- **NO:** res sobre repressió violenta, ètnia o drets humans presentat com a broma: això no és sàtira, és un problema.

## 6. Emmanuel Macron — `macron`

- **3 trets:** cabell fosc pentinat enrere · vestit blau sense corbata · mà al pit en parlar.
- **Silueta:** figureta estilitzada, una mà sempre a l'alçada del pit.
- **RIG:** `skinCol:'#f4d2b4'`, `hairCol:'#221a14'`, `bodyCol:'#1f3358'`, `trimCol:'#dfe7f5'`, `outfit:'coat'`, `expr:'happy'`.
- **OVERLAY:** cap.
- **PROP:** faristol amb la bandera francesa darrere.
- **VEU:** `voxcpm2` · `a French man in his late forties, clear tenor voice, French accent, precise and slightly impatient delivery`
- **BORDÓ:** to de professor, *"franchement"*, *"c'est stratégique"*, acaba amb un sospir.
- **NO:** res sobre la seva vida privada.

## 7. Javier Milei — `milei`

- **3 trets:** cabell llarg salvatge · patilles · motoserra.
- **Silueta:** el cabell esclata cap als costats; la motoserra trenca el rectangle.
- **RIG:** `skinCol:'#f3d0ae'`, `hairCol:'#4a3423'`, `bodyCol:'#141418'`, `trimCol:'#2e2e34'`, `outfit:'hoodie'`, `expr:'angry'`.
- **OVERLAY:** `drawMileiMane` — tres el·lipses de cabell desordenades a dalt i dues patilles gruixudes.
- **PROP:** motoserra (mai engegada cap a una persona: sempre cap a un pressupost).
- **VEU:** `voxcpm2` · `an Argentine man in his mid fifties, high energy rapid-fire voice, nasal tone, Buenos Aires accent, shouty`
- **BORDÓ:** metralladora de paraules, el número repetit tres cops, crit al mot clau.
- **NO:** cap burla de la gent pobra que diu representar.

## 8. Benjamin Netanyahu — `netanyahu`

- **3 trets:** cabell gris pentinat enrere amb entrada · vestit fosc · posat de conferència de premsa.
- **Silueta:** cap alt, espatlles amples, mans sobre el faristol.
- **RIG:** `skinCol:'#eec9a4'`, `hairCol:'#8b8b8f'`, `bodyCol:'#1b2333'`, `trimCol:'#2d3a52'`, `outfit:'suit'`, `expr:'grumpy'`.
- **OVERLAY:** arrugues del front (dues línies).
- **PROP:** faristol amb dos micros i bandera.
- **VEU:** `voxcpm2` · `an Israeli man in his mid seventies, deep calm voice, slow formal delivery, slight accent`
- **BORDÓ:** *"ladies and gentlemen"*, pregunta retòrica que ell mateix respon.
- **NO:** res sobre conflictes amb víctimes reals. Si el tema és la guerra, no es fa.

---

# Espanya (vídeos en castellà)

## 9. Pedro Sánchez — `sanchez`

- **3 trets:** barba d'un dia · vestit blau marí sense corbata · faristol de Moncloa amb bandera.
- **Silueta:** molt alt, espatlles rectes, cap lleugerament inclinat endavant.
- **RIG:** `skinCol:'#f2cba6'`, `hairCol:'#241a12'`, `bodyCol:'#1c2f52'`, `trimCol:'#dfe7f5'`, `outfit:'suit'`, `expr:'happy'`.
- **OVERLAY:** `drawStubble` — el·lipse semitransparent `rgba(40,28,20,0.45)` a la mandíbula.
- **PROP:** faristol amb el logo del govern (genèric: un escut buit) i dues banderes.
- **VEU:** `voxcpm2` · `a Spanish man in his early fifties, deep resonant voice, Madrid accent, solemn slow delivery`
- **BORDÓ:** veu greu, pauses llargues, *"con seriedad"*, *"con rigor"*, acaba amb *"España"*.
- **NO:** res sobre la seva dona, el seu físic o temes judicials personals.

## 10. Alberto Núñez Feijóo — `feijoo`

- **3 trets:** ulleres · barba grisa curta · somriure conciliador.
- **Silueta:** ulleres + barba; el cap sembla més ample que el dels altres.
- **RIG:** `skinCol:'#f2cfae'`, `hairCol:'#8a7f74'`, `bodyCol:'#202a3a'`, `trimCol:'#3a4a63'`, `outfit:'suit'`, `expr:'happy'`, `glasses:true`.
- **OVERLAY:** barba grisa `#9a9187` a la mandíbula.
- **PROP:** carpeta de documents amb el títol *"PLAN"*.
- **VEU:** `voxcpm2` · `a Spanish man in his mid sixties, warm low voice, Galician accent, calm avuncular delivery`
- **BORDÓ:** lent, conciliador, *"hombre"*, *"lo que digo es que"*, no acaba la frase.
- **NO:** res sobre la seva edat com a insult; el gag és la carpeta buida.

## 11. Santiago Abascal — `abascal`

- **3 trets:** barba grisa ben retallada · vestit fosc amb corbata verda · mentó alt.
- **Silueta:** cap alt, corbata curta i ampla, posture declamatòria.
- **RIG:** `skinCol:'#f0cca8'`, `hairCol:'#6f665e'`, `bodyCol:'#1b2230'`, `trimCol:'#2f6b46'`, `outfit:'suit'`, `expr:'angry'`.
- **OVERLAY:** barba `#7d766c` curta i quadrada.
- **PROP:** bandera d'Espanya gran darrere seu (sempre dues, mai una).
- **VEU:** `voxcpm2` · `a Spanish man in his early fifties, sharp dry voice, Basque accent, clipped declamatory delivery`
- **BORDÓ:** retòric, tallat, pauses dramàtiques entre cada clàusula.
- **NO:** res sobre immigració amb grups concrets ni sobre la seva família.

## 12. Yolanda Díaz — `yolanda`

- **3 trets:** cabell fosc llarg · arracades grans · gesticula amb les dues mans.
- **Silueta:** cabell fins a les espatlles + braços oberts.
- **RIG:** `skinCol:'#f4cdb0'`, `hairCol:'#2a1d16'`, `bodyCol:'#e8e2d6'`, `trimCol:'#7a5c4a'`, `outfit:'coat'`, `expr:'happy'`.
- **OVERLAY:** cabell llarg (`roundRect` als costats del cap).
- **PROP:** micròfon de mà, mai faristol.
- **VEU:** `voxcpm2` · `a Spanish woman in her early fifties, bright clear voice, Galician accent, fast earnest delivery`
- **BORDÓ:** ràpid, càlid, *"es que"*, empatia primer i després el cop.
- **NO:** res sobre el seu aspecte físic; el gag és el gest.

## 13. María Jesús Montero — `montero`

- **3 trets:** serrell recte · ulleres · carpeta de dades.
- **Silueta:** serrell marcat + carpeta a la mà.
- **RIG:** `skinCol:'#f2cbae'`, `hairCol:'#241a14'`, `bodyCol:'#243044'`, `trimCol:'#c9d3e3'`, `outfit:'coat'`, `expr:'grumpy'`, `glasses:true`.
- **OVERLAY:** serrell recte (rectangle arrodonit sota el cabell).
- **PROP:** gràfic de barres imprès que sempre puja.
- **VEU:** `voxcpm2` · `a Spanish woman in her late fifties, precise dry voice, Andalusian accent, rapid ministerial delivery`
- **BORDÓ:** metralladora de xifres, *"los datos son los datos"*, *"solvente"*.
- **NO:** cap broma sobre el seu accent.

## 14. Óscar Puente — `puente`

- **3 trets:** cabell curt gris · barba · mig somriure irònic.
- **Silueta:** cap lleugerament girat, cella aixecada.
- **RIG:** `skinCol:'#eec9a6'`, `hairCol:'#77706a'`, `bodyCol:'#1d2838'`, `trimCol:'#34435c'`, `outfit:'suit'`, `expr:'grumpy'`.
- **OVERLAY:** barba curta `#847c73`.
- **PROP:** mòbil (el tuit és l'escena).
- **VEU:** `voxcpm2` · `a Spanish man in his mid fifties, dry sarcastic voice, Castilian accent, fast ironic delivery`
- **BORDÓ:** *"yo solo digo una cosa"*, sarcasme mort, trampa i rematada.
- **NO:** res sobre la seva salut.

## 15. Alvise Pérez — `alvise`

- **3 trets:** barba · gorra · mòbil gravant-se a si mateix.
- **Silueta:** gorra + mòbil a la mà estesa.
- **RIG:** `skinCol:'#f1cdab'`, `hairCol:'#2b1f16'`, `bodyCol:'#2a2f38'`, `trimCol:'#4a515c'`, `outfit:'hoodie'`, `expr:'angry'`, `hat:'cap'`, `hatCol:'#22303f'`.
- **OVERLAY:** barba curta `#3a2a1e`.
- **PROP:** mòbil en vertical amb el cercle de gravació vermell.
- **VEU:** `voxcpm2` · `a Spanish man in his mid thirties, raspy fast voice, Madrid accent, aggressive broadcast delivery`
- **BORDÓ:** accelerat, cada frase és una revelació, energia de càmera de mà.
- **NO:** cap acusació concreta contra una persona real: el gag és el format, no la difamació.

---

## Plantilla per afegir un personatge nou

```md
## N. Nom Cognoms — `id`
- **3 trets:** … · … · …
- **Silueta:** què es veu a 15 %.
- **RIG:** skinCol / hairCol / bodyCol / trimCol / outfit / expr / glasses / mustache
- **OVERLAY:** funció + forma.
- **PROP:** …
- **VEU:** `omnivoice|voxcpm2` · `design exacte`
- **BORDÓ:** tic verbal al guió.
- **NO:** línia vermella.
```

Després afegeix l'entrada a `voices.json` amb el mateix `id` i el mateix `design`.
