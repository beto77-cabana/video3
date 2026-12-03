# Informe Técnico de Producción — Video Ep. 2 «Pizarrón»

**Video:** `10-Repositorios-Que-Reemplazan-Tu-Vida-Digital-En-Alquiler_1080p.mp4`
**Duración:** 5:47 (346,87 s) · 1920×1080 · 24 fps · H.264 + AAC · 175 MB
**Fecha de producción:** 3 de diciembre de 2026
**Propósito de este informe:** entregar al especialista toda la información sobre cómo fue
producido el video, los problemas conocidos (con mediciones), sus causas raíz y un plan de
arreglo/mejora priorizado.
**Estado general:** el video está completo y se reproduce de punta a punta, pero tiene un
defecto principal reportado por el solicitante: **los subtítulos no están sincronizados con
la voz** (desfases medidos de +2,5 s a ~4 s en distintos puntos). Ese desincronizado también
afecta parcialmente a los elementos visuales, porque ambos comparten la misma fuente de
tiempos. Detalle en §7 y §8.

---

## 1. Resumen ejecutivo

- El video es un **listicle educativo de código abierto** (10 repos de GitHub que
  reemplazan suscripciones pagas), producido **100 % por programación**: no hubo edición
  manual en software de video. Cada fotograma es una imagen dibujada por código
  (Python + Pillow) y la composición es un grafo de filtros de FFmpeg. Ni un solo clic
  en Premiere/DaVinci.
- El **estilo visual** imita el lenguaje de un video de referencia del canal «Alberto IA»
  (fondo de pizarrón negro, tipografía manuscrita, cajas con bordes «a mano», capturas
  reales de GitHub, revelado progresivo). El estilo se extrajo analizando 25 fotogramas
  del video de referencia con un modelo de visión.
- La **voz es TTS** (sintética), la **música es un colchón sintetizado** por osciladores
  FFmpeg, y los **subtítulos se queman** en el último pase de encoding.
- **Defecto principal (§7.1):** la sincronización de subtítulos se estimó (alineación por
  párrafo + reparto proporcional de palabras) porque **ni el TTS ni el ASR del stack
  devuelven marcas de tiempo por palabra** (verificado). Desfases medidos: **+2,5 s** a
  mitad del video y **~4 s** en una frontera de párrafo. Tres vías de arreglo
  (A/B/C) en §8, con pasos concretos.
- Todo el pipeline es **reproducible con scripts** (§6, §9): corregir solo los subtítulos
  cuesta un re-encode de ~8 min; re-sincronizar subtítulos + visuales, ~25 min.

---

## 2. Qué tipo de video es

- **Categoría:** listicle educativo tecnológico / «repos open source que reemplazan
  suscripciones», orientado a YouTube (formato vertical de narración: hook → regla →
  cuenta regresiva TOP 10→1 → verdad incómoda → menciones → CTA).
- **Estilo visual:** «pizarrón digital» — fondo negro con grano y viñeta, texto
  manuscrito (fuente LXGW WenKai), cajas y flechas dibujadas «a mano» con jitter
  determinista, colores semánticos (rojo = gasto/problema, cian = técnico/estructura,
  verde = victoria/ahorro, blanco = estructura, amarillo = destacado, violeta =
  reflexión), capturas reales de GitHub sobre tarjetas blancas, doodles (nube, candado,
  enchufe, laptop, terminal, documento, navegador).
- **Estructura (15 escenas):**

| # | Escena | Tiempo en video | Estados |
|---|--------|-----------------|---------|
| 1 | Hook: «Tu vida digital en alquiler» (factura mensual → $68/mes → +$800/año tachado) | 0:00–0:26 | 5 |
| 2 | Regla de oro del auto-hospedaje (caja verde, checks, plug→lock) | 0:26–0:44 | 3 |
| 3–12 | TOP 10→1: Stirling-PDF, Ghost, Firefly III, Audiobookshelf, Navidrome, Vaultwarden, Paperless-ngx, Home Assistant, Jellyfin, Nextcloud | 0:44–4:53 | 5 c/u |
| 13 | La verdad incómoda: dinero vs tiempo (+ caja violeta «¿cuándo la nube oficial?» + terminal docker) | 4:53–5:11 | 3 |
| 14 | Menciones honoríficas (Activepieces, Umami, Metabase) | 5:11–5:24 | 2 |
| 15 | Cierre + CTA «Suscríbete» + `docker compose up -d` | 5:24–5:47 | 3 |

Cada escena de herramienta (3–12) tiene 5 estados de revelado: (1) título + captura del
repo, (2–3) viñetas (2 blancas + 1 cian + check verde), (4) diagrama de 3 pasos con
doodles y flechas, (5) banda de impacto («IMPACTO: $X USD / AÑO»).
Total: **66 estados**, **122 subtítulos**, **10 capturas reales de GitHub** (tomadas el
3/12/2026 con navegador headless).

---

## 3. Cómo se hizo — pipeline completo (8 etapas)

```
[Video de referencia] ──visión──> catálogo de estilo
[Guion] ──TTS──> narracion.wav ──detección de pausas──> timing.json (15 párrafos)
[GitHub] ──headless──> 10 capturas PNG
timing + capturas ──motor de dibujo PIL──> 66 estados PNG ──+ manifest.json
timing + guion ──reparto proporcional──> subs.srt (122 cues)
estados ──zoompan+xfade──> 15 segmentos ──concat──> master.mp4
master + narración + subs + música ──ffmpeg──> MP4 FINAL
```

### Etapa 0 — Análisis del video de referencia
Se extrajeron 25 fotogramas a intervalos regulares del video original del canal y se
analizaron con un modelo de visión (GLM) para extraer: paleta y semántica de colores,
estructura de paneles, tipo de transiciones, ubicación de subtítulos y ritmo de
revelado. Resultado: la «gramática visual» que implementa el motor de dibujo.

### Etapa 1 — Guion (dos archivos)
- `download/guion_pizarron_ep2_voz.txt` — lo que dice la voz: **15 párrafos, 911
  palabras**, 342,67 s de locución al leerlo con TTS.
- `download/guion_pizarron_ep2_produccion.txt` — especificación visual escena por escena
  (cajas, viñetas, diagramas, bandas de impacto).

### Etapa 2 — Voz (TTS)
`upload/narracion.wav` — **24 kHz, mono, 16-bit, 342,67 s**, generada con el TTS del
stack (`z-ai tts`, voz sintética GLM). Un solo archivo continuo con las 911 palabras.

### Etapa 3 — Mapa de tiempos (la etapa con el problema de fondo)
`scripts/ep2_timing.py` → `assets_ep2/timing.json`
1. RMS por ventanas de 20 ms; umbral = percentil 97 de la energía × 0,06.
2. Se detectan **92 silencios ≥ 0,45 s**.
3. Frontera *esperada* de cada párrafo = duración total × (palabras acumuladas ÷ 911).
4. La frontera esperada se «imanta» al silencio más cercano (tolerancia ±6 s).
Resultado: `{p0: [0.00, 25.06], p1: [25.06, 43.14], …, p14: [323.00, 342.67]}` en
segundos de audio. **Limitación crítica:** este método estima; puede elegir la pausa
equivocada y no tiene información de tiempo por palabra (ver §7.1).

### Etapa 4 — Capturas de repos
`agent-browser` (Chromium headless 158, viewport 1920×1080, espera de 2,5 s por página)
→ 10 PNG de las páginas de GitHub (Stirling-PDF, Ghost, Firefly III, Audiobookshelf,
Navidrome, Vaultwarden, Paperless-ngx, Home Assistant, Jellyfin, Nextcloud). Verificadas
las 10 con el modelo de visión.

### Etapa 5 — Motor visual (generación de los 66 estados)
`scripts/ep2_pizarron.py` (+ motor base `scripts/make_pizarron.py`) → 66 PNG
1920×1080 en `assets_ep2/piz2/`.
- Fondo: negro (RGB 7,9,13) + ruido gaussiano σ=4,5 + viñeta radial + blur leve.
- Tipografía: **LXGW WenKai** Medium/Regular (manuscrita; es una fuente de sistema en
  `/usr/share/fonts/truetype/lxgw-wenkai/`).
- Trazos «a mano»: polilíneas con jitter pseudoaleatorio de **semilla fija**
  (reproducibilidad exacta entre renders).
- Captura del repo: recorte fijo (0,60,1060,627) del screenshot → 586×313 px,
  atenuada 14 % hacia oscuro y desvanecida en el borde inferior, sobre tarjeta blanca
  con esquinas redondeadas (imita el tratamiento del video de referencia).
- El manifiesto `assets_ep2/manifest.json` lista los 66 estados con su duración
  (fracción del párrafo × LEAD/TAIL: +1,2 s de aire inicial, +3,0 s finales).

### Etapa 6 — Subtítulos
`scripts/ep2_subs.py` → 122 cues (`assets_ep2/subs.srt`). Reglas de corte: fin de
frase (`. ; :`) con ≥4 palabras o corte forzado a las 9 palabras; la duración de cada
cue se reparte **proporcionalmente a su cantidad de palabras dentro del rango del
párrafo**, desplazado +1,2 s (LEAD). **Este reparto proporcional es la segunda causa
del desincronizado** (§7.1).

### Etapa 7 — Ensamblado (FFmpeg)
`scripts/ep2_build.py`, tres fases:
1. **Segmentos:** por cada escena, sus estados (PNG) entran a `zoompan`
   (z = 1 + 0,00035·n, deriva sutil tipo Ken Burns) y se encadenan con
   `xfade` de 0,3 s → 15 segmentos H.264 CRF 19 (24 fps, yuv420p).
   Semántica de xfade usada: `offset` = **inicio** de la transición (ver §7.3).
2. **Concat:** los 15 segmentos se unen con el demuxer concat con `-c copy` (corte duro
   entre escenas, como el original) → `assets_ep2/master.mp4` (solo video, 346,71 s).
3. **Pase final (un solo encode):** master + filtros:
   - `subtitles` (libass) quemando el SRT — fuente LXGW WenKai, tamaño 10 en PlayResY
     288 (≈37 px reales), centrado abajo (MarginV 5), contorno oscuro;
   - narración: `aresample=48000` + `adelay=1200ms` (el LEAD);
   - música: `aevalsrc` (4 senos: 110/110,7/164,81/220 Hz con LFOs lentos),
     `lowpass=420 Hz`, ganancia fija 0,11, fade in/out;
   - `amix` narración + música → salida AAC 192 kbps; fade de video al final.
   Resultado: MP4 final 346,87 s, CRF 19 preset `faster`, `+faststart`.

### Etapa 8 — Verificación (también automatizada)
`ffprobe` (duración/códecs), `volumedetect` (música sola a -47,5 dB al inicio; voz+música
a -22,7 dB), ASR del tramo final del propio MP4 (la transcripción coincide con el guion
hasta la última frase: cierre íntegro), 13 fotogramas + chequeos dirigidos con el modelo
de visión (todos los paneles limpios; una «imagen doblada» reportada resultó ser un frame
normal de crossfade — verificado el antes y el después), y las mediciones de desincronizado
de §7.1 con `scripts/ep2_medir_desync.py`.

---

## 4. Stack tecnológico

| Tecnología | Uso | Detalle |
|---|---|---|
| Python 3 + Pillow (PIL) | Dibujo de los 66 estados | trazos con jitter determinista, tipografía, composición |
| Python + numpy | Análisis de audio (RMS/silencios) | ventanas de 20 ms |
| FFmpeg / ffprobe | Ensamblado completo | zoompan, xfade, concat demuxer, subtitles (libass), aevalsrc, amix, adelay, h264 |
| agent-browser (Chromium headless 158) | Capturas de GitHub | viewport 1920×1080 |
| z-ai CLI (SDK GLM) | TTS (voz), ASR (verificación y mediciones), visión (QA visual) | **sin timestamps por palabra en ASR** (verificado) |
| LXGW WenKai | Tipografía manuscrita | fuente de sistema |
| Bash + scripts Python | orquestación | todo persistido en `scripts/` |

Sistema: sandbox Linux x86_64. Sin GPU usada (todo es CPU). Sin software de edición
de video: **el video es código de punta a punta.**

---

## 5. Estructura de datos

- `assets_ep2/timing.json` — `{p0: [inicio, fin], …, p14: [...]}` en segundos de audio
  (15 párrafos). **Alimenta subtítulos Y duración de estados visuales** (por eso el
  desincronizado se percibe en ambos).
- `assets_ep2/manifest.json` — lista ordenada de 66 estados:
  `[{"name": "h00_1", "dur": 5.711}, …]` (duración en segundos de video, ya con
  LEAD/TAIL).
- `assets_ep2/subs.srt` — 122 cues (espejo en `download/…_1080p.srt`).
- `assets_ep2/transcripcion_completa.json` — transcripción ASR del audio original
  (por chunks, sin tiempos).
- Convención de nombres de estados: `{h|r|t|v|m|c}{párrafo:02d}_{estado}` —
  h=hook, r=regla, t=tool, v=verdad, m=menciones, c=cierre.

---

## 6. Inventario de archivos

**Scripts (todos en `/home/z/my-project/scripts/`):**

| Script | Rol |
|---|---|
| `ep2_timing.py` | detección de pausas → `timing.json` (etapa 3) |
| `ep2_pizarron.py` | genera los 66 estados PNG + `manifest.json` (etapa 5); datos de las 10 herramientas en el dict `TOOLS` |
| `make_pizarron.py` | motor de dibujo base (wobble/chalk_box/doodles/fondo) — fue del prototipo |
| `ep2_subs.py` | genera `subs.srt` (etapa 6) |
| `ep2_build.py` | ensambla: `segmentos` \| `concat` \| `final` (etapa 7) |
| `ep2_medir_desync.py` | mide desfase cue↔voz en 3 puntos via ASR (usado para §7.1) |
| `asr_por_chunks.py` | transcripción del audio por fragmentos (turno anterior) |
| `build_pizarron.py`, `make_scenes.py`, `assemble_demo.sh` | prototipos de estilo (no del final) |

**Assets persistentes (`/home/z/my-project/assets_ep2/`, 157 MB):**
`piz2/` (66 estados PNG) · `seg/` (15 segmentos mp4) · `master.mp4` (video sin
subtítulos, 346,71 s — **clave para re-quemar subtítulos sin rehacer nada**) ·
`assets/repo_*.png` (10 capturas GitHub) · `timing.json`, `manifest.json`, `subs.srt`,
`transcripcion_completa.json` · hojas de contacto de verificación (jpg).

**Entregables (`/home/z/my-project/download/`):**
MP4 final · SRT espejo · `youtube_metadata_ep2.txt` (títulos, descripción con capítulos,
links, tags, notas de publicación) · guiones (voz y producción) ·
`ep2_pipeline_especialista.zip` (kit: scripts + datos + capturas, ~2,4 MB) · este informe.

**Inputs:** `upload/narracion.wav` (voz TTS).

**Prototipos de estilo previos (en `download/`):** `demo_estilo_pizarra.mp4` (22 s),
`demo_pizarron_v2.mp4` (59 s) — iteraciones de diseño aprobadas antes del final.

---

## 7. Problemas conocidos (con medición y causa raíz)

### 7.1 ⚠️ PRINCIPAL — Subtítulos desincronizados con la voz
**Síntoma reportado:** los subtítulos no coinciden con lo que se habla.
**Mediciones (hechas hoy, `scripts/ep2_medir_desync.py`, ASR sobre ventanas del MP4):**

| Punto | Cue del SRT | Realidad medida (ASR) | Desfase |
|---|---|---|---|
| ~30 s | «…que reemplazan casi toda esa factura» @29,58 s | la ventana [25,6–41,6 s] ya empieza en «La regla es simple…» → la frase del cue se había dicho antes | **~3–4 s** (frontera de párrafo mal imantada) |
| ~300 s | «Tú eres el equipo técnico.» @300,43 s | «equipo» se habla ≈302,9 s | **cue ~2,5 s adelantado** |
| ~150 s | cue con «anuncios» @150,50 s | la voz aún estaba en «escanea tu colección…» | **>2 s** (no appeared en la ventana) |

**Causa raíz (tres capas):**
1. **No existen marcas de tiempo por palabra en ningún punto del pipeline.** El TTS no
   las devuelve al generar y el ASR del stack tampoco (respuesta del ASR verificada:
   solo `{created, id, request_id, text, usage}`). Toda la sincronización es una
   *estimación*, no una medición.
2. **Alineación por párrafo frágil:** la frontera esperada (proporción de palabras)
   se imanta al silencio más cercano con tolerancia ±6 s; confunde pausas
   intra-párrafo con fronteras reales (caso ~30 s: eligió el silencio de ~25,1 s
   cuando el real estaba ~21–22 s).
3. **Reparto proporcional dentro del párrafo:** asume velocidad de locución constante;
   el TTS lee listas y nombres propios a otra velocidad (caso ~300 s y ~150 s).

**Impacto adicional:** `timing.json` también define la duración de los estados visuales,
así que el revelado de elementos en pantalla hereda parte del mismo desfase (aunque es
mucho menos perceptible: un panel se adelanta/atrasa ~1–4 s, mientras el texto de sub
se compara palabra a palabra).

### 7.2 Estados visuales con desfase heredado
Misma fuente de tiempos que §7.1 (fracciones por estado dentro del rango del párrafo).

### 7.3 Corrimiento estructural de xfade (+0,3 s por transición)
`xfade` interpreta `offset` como **inicio** de la transición; el cálculo de offsets
asumía fin. Consecuencia: dentro de cada escena, el estado k (k≥2) se hace totalmente
visible 0,3 s después de lo planificado (acumula hasta +1,2 s en escenas de 5 estados).
Corrección trivial: restar `X` a cada offset o sumar 0,3 s a la duración del primer
estado. Verificado empíricamente (diagnóstico del «frame doble»: era el crossfade).

### 7.4 Deriva de cuantización de frames
Cada segmento se redondea a frames de 24 fps → master mide 346,71 s vs 346,87
planificados (0,16 s en total). Despreciable pero documentado.

### 7.5 Audio
- Música: **un único drone** (4 senos + lowpass), ganancia fija 0,11, **sin ducking**
  bajo la voz — monótono para 6 min.
- Voz: mono 24 kHz re-muestreada a 48 k; **sin normalización de sonoridad** (YouTube
  normaliza a −14 LUFS; no se midió LUFS al entregar).

### 7.6 Subtítulos: calidad de corte
El corte forzado a 9 palabras ignora comas → a veces parte sintagmas
(«…aplicas reconocimiento / óptico de caracteres…»). Sin tope de caracteres por línea.

### 7.7 Animación
Todo aparece por crossfade de 0,3 s; el video de referencia transmite que los trazos
«se van dibujando». El motor ya dibuja por elementos → falta el revelado temporal fino
(§8-P2).

### 7.8 Peso del archivo
175 MB (~6,7 Mbps) para contenido mayormente estático, por CRF 19 + preset `faster`.
CRF 22 daría ~60–90 MB sin pérdida visible.

### 7.9 Otros
Capturas de GitHub congeladas al 3/12/2026 (las estrellas cambian); sin miniatura
dedicada (hay propuesta de diseño en `youtube_metadata_ep2.txt`); sin capítulos
embebidos en el MP4; subtítulos solo quemados (el SRT existe aparte, sin pista soft).

---

## 8. Plan de mejoras propuesto (priorizado, para el especialista)

### P0 — Arreglar la sincronización (subs + visuales)

**Opción A — Forced alignment (la más correcta).** Instalar localmente WhisperX
(precisión word-level, ideal con GPU), `stable-ts` (funciona bien en CPU) o `aeneas`
(DTW texto↔audio, muy liviano). Alinear `upload/narracion.wav` contra el texto del
guion → timestamps por palabra → regenerar `subs.srt` (cortes por puntuación, §8-P1) y
recalcular `manifest.json` usando los rangos *reales* de cada párrafo → re-ensamblar.
Si solo se cambian los subtítulos: `python3 scripts/ep2_build.py final` (~8 min sobre
`assets_ep2/master.mp4`). Si se re-timean estados: segmentos+concat+final (~25 min).

**Opción B — Sin tooling nuevo, conserva la voz actual.** Cortar `narracion.wav` en
los 15 párrafos por silencio y **verificar cada corte por ASR** (que el fragmento n
empiece con «Número n: …» / su frase inicial correcta); corregir `timing.json` con los
15 puntos verificados; refinar el reparto intra-párrafo con las sub-frases ya
transcritas. Reduce el error a <1 s típico, pero mantiene estimación interna.

**Opción C — Reconstruir con tiempos exactos por diseño (cambia la voz).** Regenerar
la TTS **oración por oración** (~30 archivos); cada duración se mide con `ffprobe`
→ subtítulos y estados con precisión de ms por construcción, sin alinear nada.
Riesgos: consistencia de voz entre llamadas TTS y pausas mecánicas entre oraciones
(mitigar: pausa mínima de 150–250 ms y verificación por ASR en lote).

**Recomendación:** A si el especialista puede instalar tooling; C si quiere además
«resetear» la línea de tiempo completa; B como parche rápido sin dependencias.
En cualquiera: aplicar también la corrección de xfade (§7.3) y re-medir con
`ep2_medir_desync.py` extendido a ~10 puntos.

### P1 — Percepción
- `loudnorm` (two-pass, −14 LUFS) sobre la voz; música con `sidechaincompress`
  (ducking) en vez de ganancia fija.
- Corte de cues por puntuación completa (`. , ; :`) con tope ~45 caracteres y máx. 2
  líneas; reutilizar la lógica de `ep2_subs.py`.
- Miniatura con la gramática visual existente (propuesta en `youtube_metadata_ep2.txt`).
- Capítulos embebidos en el MP4 (ffmetadata + `-map_metadata`), además de la descripción.

### P2 — Producción
- **Animación de trazo** (el salto de calidad más visible): (i) estados intermedios
  por elemento — el motor ya lo soporta, solo hay que agregar estados más finos;
  (ii) revelado parcial de cada trazo (dibujar los segmentos del `wobble`
  progresivamente); (iii) migrar el render a Remotion/Excalidraw-animate si se quiere
  movimiento fluido real.
- Música por secciones (hook tenso → cuerpo neutro → cierre cálido).
- CRF 22 → ~60–90 MB.
- Versionar capturas (fecha en esquina; re-capturar antes de publicar).

---

## 9. Cómo regenerar / iterar (matriz de costos)

| Quiero cambiar… | Editar | Ejecutar | Costo |
|---|---|---|---|
| Solo subtítulos | `subs.srt` (o `ep2_subs.py`) | `python3 scripts/ep2_build.py final` | ~8 min |
| Timing de escenas + subs | `timing.json` (o `ep2_timing.py`), luego `ep2_pizarron.py`, `ep2_subs.py` | regenerar estados + `segmentos` + `concat` + `final` | ~25 min |
| Texto/panel de una herramienta | dict `TOOLS` en `ep2_pizarron.py` | `python3 scripts/ep2_pizarron.py && python3 scripts/ep2_build.py segmentos && python3 scripts/ep2_build.py concat && python3 scripts/ep2_build.py final` | ~20 min |
| Música / mezcla | filtros en `ep2_build.py::build_final` | `python3 scripts/ep2_build.py final` | ~8 min |
| Capturas de un repo | `agent-browser open … && screenshot` | re-ensamblar escena afectada | ~15 min |

Requisitos para regenerar fuera del sandbox: Python 3 + Pillow + numpy, FFmpeg con
libass, fuente LXGW WenKai, los 10 PNG de repos (incluidos en el zip del kit). El
`master.mp4` sin subtítulos está en `assets_ep2/` para iterar SOLO el quemado de subs.

---

## 10. Limitaciones del entorno (importante para reproducir)

- El trabajo se hizo en un sandbox Linux **reciclable**: `/tmp` es volátil; por eso todo
  lo crítico está respaldado en `/home/z/my-project/assets_ep2/` (157 MB) y en el
  kit `download/ep2_pipeline_especialista.zip` (~2,4 MB: scripts + JSONs + SRT +
  capturas + guiones).
- El ASR/TTS/visión del stack se usan vía CLI `z-ai`; el ASR **no devuelve timestamps**
  (verificado §7.1) — si el especialista elige la Opción A, el alineador debe ser
  una herramienta local (WhisperX/stable-ts/aeneas), no este ASR.
- Las cifras del video: estrellas y precios capturados el 3/12/2026; Netflix
  ($19,99) y Dropbox ($9,99) verificados en fuentes oficiales ese día; el resto son
  precios de lista públicos (documentado en `youtube_metadata_ep2.txt`).
- La voz es sintética: si el video se publica en YouTube, hay que marcar
  «Contenido alterado o sintético» (no afecta monetización; es obligatorio).

---

## 11. Apéndice A — Mediciones crudas del desincronizado (ASR de ventanas del MP4)

**t≈30 s** — cue @29,58 s: «…que reemplazan casi toda esa factura».
Ventana [25,6–41,6 s] transcrita: *«La regla es simple: si el servicio es solo software
corriendo en un servidor, ese servidor puede ser el tuyo y uno privado cuesta menos de
diez dólares…»* → la voz ya pasó el texto del cue cuando este recién aparecía.

**t≈150 s** — cue @150,50 s (contiene «anuncios»).
Ventana [146,5–162,5 s]: *«…escanea tu colección en segundos, crea listas de
reproducción inteligentes y funciona con casi cualquier reproductor del mercado.
Spotify Familiar cuesta…»* → «anuncios» aún no se había dicho en la ventana.

**t≈300 s** — cue @300,43 s: «Tú eres el equipo técnico.»
Ventana [296,4–312,4 s]: *«Deja de pagar con dinero, pero pagas con tiempo. Tú
configuras, actualizas y respaldas. Tú eres el equipo técnico. Si tu servidor…»* →
«equipo» cae ≈302,9 s → cue ~2,5 s adelantado.

Respuesta del ASR del stack (estructura verificada): `created, id, request_id, text,
usage` — sin marcas de tiempo.

## 12. Apéndice B — Comandos de regeneración completa

```bash
# 0) prerrequisitos: python3, Pillow, numpy, ffmpeg (con libass), fuente LXGW WenKai
# 1) tiempos por párrafo (o reemplazar timing.json por salida de forced alignment)
python3 scripts/ep2_timing.py
# 2) 66 estados + manifiesto (~45 s)
python3 scripts/ep2_pizarron.py
# 3) subtítulos (122 cues)
python3 scripts/ep2_subs.py
# 4) ensamblado: 15 segmentos (~10 min) + concat + pase final (~8 min)
python3 scripts/ep2_build.py segmentos
python3 scripts/ep2_build.py concat
python3 scripts/ep2_build.py final
# 5) medir desincronizado en 3 puntos (extender a ~10 tras el arreglo)
python3 scripts/ep2_medir_desync.py
```

*Informe producido por el agente Z.ai — pipeline, mediciones y verificaciones
automatizadas incluidas. Los tiempos del §2 provienen de `timing.json`; el video final
mide 346,87 s (ffprobe).*
