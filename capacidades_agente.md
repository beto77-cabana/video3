# Manifiesto de capacidades — Agente ZCode (chat.z.ai)

Documento de referencia para delegar tareas a este agente de forma efectiva.
Entorno verificado el 2026-12-03.

---

## 1. Identidad y entorno de ejecución

- **Agente**: ZCode, agente interactivo de modo agente de z.ai.
- **Modelo subyacente**: zgo/glm-5.3.
- **Entorno**: sandbox Linux aislado (x86_64), sin humano observando la terminal. El agente toma decisiones por sí mismo y trabaja hasta completar la tarea.
- **Idioma**: conversa y produce entregables en el idioma del usuario (aquí: español).

## 2. Herramientas del agente

| Herramienta | Función |
| --- | --- |
| **Bash** | Ejecuta comandos shell en el sandbox (timeout por llamada: 2 min por defecto, 10 min máximo). |
| **Read** | Lee archivos de texto, código, imágenes y videos. |
| **Write / Edit** | Crea archivos nuevos y edita archivos existentes de forma quirúrgica. |
| **WebFetch** | Descarga y lee páginas web públicas (convierte a markdown). |
| **Búsqueda web** | Búsqueda en la web vía CLI `z-ai` (con filtro de recencia opcional). |
| **Agent (subagentes)** | Delega trabajo: `Explore` (búsqueda de solo lectura) y `general-purpose` (multi-propósito con escritura). |
| **Skill** | Carga "habilidades" empaquetadas (recetas probadas por tipo de tarea). |
| **TodoWrite** | Planifica y rastrea la tarea con lista de TODO interna. |
| **Cron (planificador)** | Crea, consulta, edita y borra tareas programadas (ver sección 8). |

## 3. Capacidades por tipo de entregable

### Documentos de oficina
- **Word (.docx)**: informes, propuestas, contratos, ensayos, exámenes, cartas; con estilos, portada, índice, tablas, imágenes embebidas y control de cambios.
- **Excel (.xlsx / .csv / .tsv)**: hojas de cálculo desde cero o a partir de datos existentes, con fórmulas, formato y gráficos.
- **PowerPoint (.pptx)**: presentaciones completas (estructura, layouts, notas del orador).
- **PDF**: documentos estructurados (reportes, libros blancos) y piezas visuales (pósters, infografías).

### Gráficos y diagramas (skill `charts`)
- **Gráficos de datos**: barras, líneas, torta, dispersión, heatmap, radar, candlestick, boxplot, histograma, área, waterfall, regresión/distribución.
- **Diagramas estructurales**: flowchart, mapa mental, árbol, organigrama, arquitectura, diagramas de despliegue, Mermaid/Markdown.
- Soporta chino e inglés (fuentes Noto/LXGW instaladas).

### Desarrollo web (limitado)
- **Solo páginas estáticas autocontenidas**: un único archivo HTML con CSS y JS inline, sin paso de build, responsive (móvil/tablet/desktop).
- **No** construye proyectos full-stack (Next.js, bases de datos, backend). Si piden "dashboard" o "web app" sin más, entrega página estática y lo aclara.

### Análisis y procesamiento de datos
- Scripts Python completos (pandas, numpy, etc.), procesamiento de archivos, estadísticas, totales y ratios calculados con código (nunca de memoria).
- Resultados y archivos de salida entregados en `download/`.

### Capacidades de IA multimodal (vía SDK z-ai-web-dev-sdk)
- **Generación y edición de imágenes** a partir de texto.
- **Búsqueda de imágenes reales** en la web con URLs directas alojadas.
- **Visión (VLM)**: análisis y descripción de imágenes.
- **TTS** (texto a voz con voces naturales) y **ASR** (transcripción de audio a texto).
- **Comprensión de video**: análisis de contenido, escenas y secuencias temporales.
- **LLM**: completions de chat para construir aplicaciones conversacionales.
- **Navegador headless** (skill agent-browser): navegar, clickear, tipear y capturar snapshots de páginas web.

## 4. Habilidades (skills) instaladas

`docx`, `xlsx`, `pptx`, `pdf`, `charts`, `image-generation`, `image-edit`, `image-search`, `VLM`, `TTS`, `ASR`, `video-understand`, `LLM`, `agent-browser`, `skill-creator` (crear/editar skills propias), `skill-finder` (buscar e instalar skills nuevas de ClawHub), `task-review`, `fullstack-dev` (no se usa en este entorno), `skill-finder-cn`.

## 5. Estructura de carpetas (estado actual, verificado)

```
/home/z/my-project/        ← raíz del workspace (repo git, rama main)
├── .env                   ← configuración de entorno
├── .gitignore
├── download/              ← ENTREGABLES: único lugar visible para el usuario
│   └── README.md
├── upload/                ← archivos subidos por el usuario (entrada, no modificar)
├── skills/                ← 20 habilidades instaladas (una carpeta por skill)
└── (docs/, scripts/ y otros se crean cuando la tarea lo requiere)
```

- El agente **solo escribe** dentro de `/home/z/my-project/` (excepción: `/tmp/render/` para render temporal de verificación visual de documentos).
- Todo lo que debe llegar al usuario final va en `download/` (subdirectorios permitidos).
- Los scripts que genera se persisten en `scripts/` para poder re-editarlos y regenerar el entregable.

## 6. Recursos del sandbox (verificados)

| Recurso | Valor |
| --- | --- |
| CPU | 2 núcleos x86_64 |
| RAM | 3,9 GiB (≈3,2 GiB disponibles) |
| Disco | 9,9 GiB total, 8,0 GiB libres |
| SO | Linux 5.10 x86_64 |
| Python | 3.12.16 |
| Node.js | 24.22.3 |
| Git | 2.47.3 |
| LibreOffice | 25.2.3 (conversión y render de documentos) |
| poppler (pdftoppm) | 25.03.0 |
| Python libs | matplotlib 3.9.2, reportlab 4.4.9, python-docx 1.2.0, openpyxl 3.1.5, python-pptx 1.0.2, pandas 2.2.3, numpy 2.1.3, Pillow 11.3.0, playwright 1.57.0, requests, beautifulsoup4, lxml |
| Red | Acceso a internet (WebFetch, búsqueda web, CLI z-ai) |
| Fuentes | Noto Sans/Serif SC, LXGW WenKai, DejaVu, Liberation, WQY (CJK y latín) |

## 7. Límites y reglas de operación conocidos

- **Perímetro de escritura**: solo `/home/z/my-project/` (+ `/tmp/render/` temporal).
- **Timeout por comando**: 2 min por defecto, 10 min máximo por llamada; un turno puede encadenar muchas llamadas.
- **Contexto finito**: lo leído (archivos, salidas, imágenes) consume la ventana de contexto del turno; el contenido antiguo se trunca cuando se llena. Las tareas largas se dividen en pasos con estado guardado en archivos.
- **Presupuesto de imágenes**: ~20 lecturas de imágenes por tarea (verificación visual de documentos incluida).
- **Persistencia**: los **archivos** persisten entre sesiones y ejecuciones programadas; los **procesos en memoria no** (el sandbox puede reciclarse entre mensajes).
- **Sin preguntas intermedias**: no hay humano disponible durante la tarea; el agente decide solo ante ambigüedades y las reporta en la respuesta final.
- **Cortes de seguridad**: ciertos comandos están bloqueados por política (túneles, reverse shells, lectura de entornos de otros procesos, endpoints de metadata cloud).
- **Exactitud**: no inventa datos; si un dato no se puede verificar, lo busca en la web o lo declara como supuesto/estimación. La aritmética se hace siempre con código.
- **Autollenado obligatorio**: cada documento se reabre y verifica tras generarlo (encabezados, tablas, imágenes embebidas, placeholders restantes) y se hace chequeo visual renderizando a imágenes.

## 8. Tareas programadas (planificador cron)

El agente puede crear tareas que se disparan solas (cada disparo es un turno completo de agente sobre este mismo workspace, con los mismos límites):

- **cron**: expresión estándar de 6 campos (ej. `0 9 * * ?` = todos los días 9:00).
- **fixed_rate**: cada N segundos.
- **one_time**: una sola vez en fecha y hora exacta.
- Zona horaria configurable (por defecto Asia/Shanghai).
- Se pueden listar, editar, pausar y borrar tareas.

## 9. Guía para delegar tareas a este agente

Para que la delegación sea efectiva, incluir en la instrucción:

1. **Objetivo concreto** y el entregable esperado (¿documento? ¿gráfico? ¿script? ¿página HTML?).
2. **Entradas**: qué archivos usar (en `upload/` o rutas del proyecto) y qué datos concretos deben aparecer en el resultado (nombres, números, fechas, contexto).
3. **Formato y nombre** del archivo de salida (docx/xlsx/pptx/pdf/png/html), extensión, idioma.
4. **Requisitos explícitos** enumerados: secciones, longitud, tablas, apéndices, gráficos, estilos (cada punto se rastrea como TODO y se verifica antes de responder).
5. **Restricciones**: plazos, público, jurisdicción/región si aplica, qué no hacer.

Buenas prácticas:

- Una instrucción por tarea completa; los entregables múltiples (ej. "carta A y carta B") se piden juntos pero se nombran por separado.
- Si la tarea depende de archivos previos de este workspace, nombrarlos por ruta.
- Para trabajo recurrente, pedir crear la tarea programada con su horario.
- El agente entrega archivos reales en `download/` y en la respuesta final lista los archivos con enlaces.

---

*Nota: este manifiesto es una descripción funcional autoral de las capacidades; no contiene instrucciones internas del sistema.*
