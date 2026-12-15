# OpenMontage

> Traducción del [README en inglés](README.md), que es la fuente de verdad. Si ambos difieren, manda el inglés.

**El primer sistema de producción de vídeo agéntico y de código abierto.** [openmontage.video](https://openmontage.video) · [GitHub](https://github.com/calesthio/OpenMontage) · Licencia: [GNU AGPLv3](LICENSE) · Traducciones: [Português (Brasil)](README_pt-BR.md), [简体中文](README_zh-CN.md)

OpenMontage convierte un asistente de código con IA en un estudio completo de producción de vídeo. Describe lo que quieres en lenguaje corriente y el agente se encarga de la investigación, el guion, la generación de assets, el montaje y la composición final. Funciona con Claude Code, Cursor, Copilot, Windsurf y Codex: cualquier asistente capaz de leer archivos y ejecutar código. Los archivos de configuración por plataforma (`CLAUDE.md`, `CURSOR.md` + `.cursor/rules/`, `COPILOT.md` + `.github/copilot-instructions.md`, `CODEX.md`, `.windsurfrules`) remiten a la [`AGENT_GUIDE.md`](AGENT_GUIDE.md) compartida (guía de operación y contrato del agente) y a [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) (referencia de arquitectura).

La capacidad que lo distingue: además de vídeos basados en imágenes, OpenMontage hace **vídeo de verdad** en flujos gratuitos o de código abierto. El agente construye un corpus a partir de metraje de archivo gratuito y archivos abiertos, recupera clips de movimiento reales, los monta en una línea de tiempo y renderiza una pieza terminada. No es el truco de animar un puñado de fotos y llamarlo vídeo.

Escala declarada por el proyecto: más de 10 pipelines de producción, más de 100 herramientas, más de 60 integraciones de proveedores y más de 700 archivos de skills y conocimiento de producción. Son cifras del propio proyecto; el inventario vivo son el registro de herramientas y `pipeline_defs/`.

## Empieza con un vídeo que ya te encanta

Pega un **vídeo de YouTube, un Short, un Reel, un TikTok o un clip local**. El agente analiza la transcripción, el ritmo, las escenas, los fotogramas clave y el estilo, y devuelve 2 o 3 conceptos diferenciados, una ruta honesta de herramientas, estimaciones de coste y una muestra antes de la producción completa:

```text
"Here's a YouTube Short I love. Make me something like this, but about quantum computing."
```

El plan dice qué conserva de la referencia (ritmo, estilo de gancho, estructura, tono), qué cambia (tema, tratamiento visual, enfoque, narración), cuánto costará con la duración buscada antes de generar ningún asset, y qué aspecto tendrá de verdad con las herramientas disponibles hoy.

## Inicio rápido

Requisitos previos: Python 3.10+, FFmpeg, Node.js en una rama con parches de seguridad (22.23.4+, 24.22.1+ o 26.12.1+; `.node-version` selecciona 22.23.4) y un asistente de código con IA.

```bash
git clone https://github.com/calesthio/OpenMontage.git
cd OpenMontage
make setup
```

Abre el proyecto en tu asistente y dile lo que quieres, por ejemplo «Make a 60-second animated explainer about how neural networks learn», o para la ruta de metraje real: «Make a 75-second documentary montage about city life in the rain. Use real footage only, no narration, elegiac tone, with music.»

El agente investiga con búsqueda web en directo, genera imágenes, escribe y narra el guion con dirección de voz, encuentra música libre de derechos, incrusta subtítulos palabra por palabra y renderiza, sujeto a las barreras de aprobación y la autorrevisión de la sección de gobernanza.

La instalación manual sin `make`, el apaño de npm en Windows, la lista completa de claves de API opcionales y la generación local gratuita con GPU están en el archivo de detalle de instalación. Todas las claves son opcionales: más claves, más herramientas.

Para un agente que opera este repositorio, el contrato es: leer `AGENT_GUIDE.md` y después `PROJECT_CONTEXT.md`; no improvisar el flujo, porque el trabajo real pasa por `pipeline_defs/`, las skills de dirección de etapa en `skills/pipelines/` y el descubrimiento de herramientas mediante el registro; comprobar el envoltorio real de capacidades antes de prometer nada; y tratar cada petición de vídeo como un problema de selección de pipeline (elegir pipeline, leer el manifiesto, leer la skill de la etapa y solo entonces usar las herramientas).

## Qué consigues con cero claves de API

| Capacidad | Herramienta gratuita | Qué hace |
|---|---|---|
| Narración | Piper TTS | Texto a voz sin conexión |
| Archivo abierto | Archive.org + NASA + Wikimedia Commons | Metraje de archivo, material educativo, textura documental |
| Archivo extra | Pexels + Unsplash + Pixabay | Metraje e imágenes de archivo; las claves de desarrollador son gratis |
| Composición (React) | Remotion | Escenas de imagen animadas con spring, tarjetas de texto y datos, gráficos, subtítulos palabra por palabra al estilo TikTok, TalkingHead |
| Composición (HTML/GSAP) | HyperFrames | Tipografía cinética, promos de producto, reels de lanzamiento, bloques de registro, web a vídeo, animación de personajes con rig en SVG |
| Posproducción | FFmpeg | Codificación, incrustado de subtítulos, mezcla de audio, etalonaje |
| Subtítulos | Integrado | Subtítulos con sincronía palabra por palabra |

El entorno de renderizado se elige en la propuesta y queda bloqueado como `render_runtime`; cambiarlo en silencio es una violación de la gobernanza. Remotion es la opción por defecto para explicativos basados en datos y para la pila de escenas en React ya existente; HyperFrames lo es para encargos cargados de motion graphics que se expresan con naturalidad en HTML + GSAP, incluida la salida de rig SVG/GSAP de la pipeline `character-animation`. La matriz de decisión completa está en `skills/core/hyperframes.md`.

Tres rutas casi gratuitas:

- **Vídeo basado en imágenes:** Piper narra el guion, las imágenes aportan lo visual y Remotion las anima en un montaje cuidado.
- **Animación de personajes en local:** rigs en SVG, bibliotecas de poses y líneas de tiempo de GSAP renderizados por HyperFrames en `projects/<project-name>/renders/final.mp4`.
- **Vídeo con metraje real:** la pipeline de montaje documental construye un corpus consultable por CLIP a partir de Archive.org, la NASA, Wikimedia Commons y fuentes opcionales de clave gratuita como Pexels y Unsplash, y monta metraje real en movimiento hasta obtener un vídeo terminado. Para esta ruta pide un **documentary montage**, un **tone poem** o un **stock-footage collage**, y di explícitamente **use real footage only**.

Los prompts de arranque por nivel de presupuesto, los vídeos de escaparate con sus técnicas y costes, y `make demo` están en el archivo de detalle de ejemplos; [`PROMPT_GALLERY.md`](PROMPT_GALLERY.md) reúne más prompts probados con costes esperados.

## Backlot: el storyboard vivo

Backlot es un tablero local que se rellena solo mientras corre una pipeline: las etapas se encienden, el guion aterriza como página de guion cinematográfico, las fichas de escena parpadean mientras se generan los assets, y cada decisión de proveedor y cada céntimo gastado quedan en la pared. Se abre automáticamente al arrancar una producción y lo deriva todo de los archivos de proyecto que la pipeline ya escribe, sin configuración ni informes.

La generación de assets se detiene en una hoja de contactos escena por escena (tomas, prompts, coste por asset, puntuaciones de calidad), para aprobar las imágenes antes del render. Las barreras creativas esperan hasta que respondes en el chat; el tablero muestra qué está pendiente y por qué. La biblioteca lista todas las producciones de la máquina, con lo que está en directo primero, y **REPLAY RUN** reproduce una producción terminada desde sus marcas de tiempo, navegable de principio a fin. Comandos e interioridades: el archivo de detalle de instalación y [`backlot/README.md`](backlot/README.md).

## Pipelines

Cada pipeline es un flujo completo de la idea al vídeo terminado. `pipeline_defs/` es la lista autorizada; las principales son:

| Pipeline | Qué produce | Ideal para |
|---|---|---|
| Animated Explainer | Explicativo con investigación, narración, imágenes y música | Contenido educativo, tutoriales, desgloses de temas |
| Animation | Motion graphics, tipografía cinética, secuencias animadas | Redes sociales, demos de producto, conceptos abstractos |
| Avatar Spokesperson | Vídeos de presentador guiados por avatar | Comunicación corporativa, formación, anuncios |
| Character Animation | Actuación de personajes con rig SVG/GSAP | Escenas de dibujos, producción local y gratuita |
| Cinematic | Tráiler, teaser y montajes guiados por la atmósfera | Películas de marca, teasers, promoción |
| Clip Factory | Lote de clips cortos ordenados por relevancia desde una fuente larga | Reaprovechar contenido largo para redes sociales |
| Documentary Montage | Montaje temático cortado de un corpus indexado por CLIP de metraje gratuito y archivos abiertos (Pexels, Archive.org, NASA, Wikimedia, Unsplash) | Videoensayos, piezas de atmósfera, vídeo con metraje real sin API de generación de pago |
| Hybrid | Metraje de origen más imágenes de apoyo generadas con IA | Enriquecer metraje existente con gráficos |
| Localization & Dub | Subtitular, doblar y traducir vídeos existentes | Distribución multilingüe |
| Podcast Repurpose | Momentos destacados de pódcast en vídeo | Marketing de pódcast, audiogramas |
| Screen Demo | Grabaciones de pantalla y recorridos de software cuidados | Demos de producto, tutoriales, documentación |
| Talking Head | Vídeos de ponente guiados por metraje | Presentaciones, vlogs, entrevistas |

Todas siguen el mismo flujo:

```text
research -> proposal -> script -> scene_plan -> assets -> edit -> compose
```

Cada etapa tiene una skill de dirección: un archivo de instrucciones en markdown para ejecutarla. El agente lee la skill, usa las herramientas, se autorrevisa, guarda el estado en un punto de control y pide aprobación humana en los puntos de decisión creativa.

La investigación web es una etapa de primera clase: antes de escribir una sola palabra de guion, el agente busca en YouTube, Reddit, Hacker News, medios de comunicación y fuentes académicas (entre 15 y 25 o más búsquedas, según el proyecto) y cita datos, preguntas del público, enfoques en tendencia y referencias visuales en un informe estructurado.

## Cómo funciona

Arquitectura agent-first: no hay orquestador en código, el asistente de código con IA es el orquestador. Lee el manifiesto de la pipeline (YAML: etapas, herramientas, criterios de revisión, barreras de éxito), lee la skill de dirección de la etapa (Markdown: cómo ejecutarla), llama a las herramientas de Python, se autorrevisa contra el esquema, el playbook y las comprobaciones de calidad, guarda el estado como JSON reanudable con registro de decisiones y foto del coste, presenta para aprobación, pasa una barrera de validación previa a la composición (promesa de entrega, riesgo de pase de diapositivas, gobernanza del renderizador), renderiza con Remotion, HyperFrames o FFmpeg según la gramática visual, y ejecuta la autorrevisión posterior (ffprobe, extracción de fotogramas, análisis de audio, verificación de la promesa). El vídeo final solo se presenta si la autorrevisión pasa.

Python aporta las herramientas y la persistencia. Las decisiones creativas, la lógica de orquestación, los criterios de revisión y los estándares de calidad viven en manifiestos YAML y skills en Markdown legibles, inspeccionables y personalizables.

Estructura del repositorio: `tools/` (herramientas registradas: `video/` con más de 20 proveedores de generación más composición, unión y corte; `audio/` con más de 10 proveedores de voz más música, mezcla y mejora; `graphics/` con más de 15 proveedores de imágenes más diagramas, fragmentos de código y matemáticas; `enhancement/`, `analysis/`, `avatar/`, `subtitle/`), `pipeline_defs/` (manifiestos YAML), `skills/` (`pipelines/`, `creative/`, `core/`, `meta/`), `schemas/` (más de 20 JSON Schemas), `styles/` (playbooks de estilo visual), `remotion-composer/` (motor React/Remotion), `lib/` (configuración, puntos de control, cargador de pipelines) y `tests/` (pruebas de contrato, QA de integración, arnés de evaluación). `docs/ARCHITECTURE.md` es la referencia técnica completa.

Arquitectura de conocimiento en tres capas: Capa 1, `tools/` + `pipeline_defs/`, qué existe; Capa 2, `skills/`, cómo quiere OpenMontage que se use; Capa 3, `.agents/skills/`, conocimiento técnico profundo de tecnologías externas. Cada herramienta declara de qué skills de la Capa 3 depende.

## Proveedores, estilos y salida

Cada capacidad admite alternativas gratuitas o locales junto a API premium en la nube, sin dependencia de un proveedor: el selector puntuado ordena a los proveedores y elige la mejor opción. Las categorías cubren generación de vídeo (Kling, Seedance, Veo, Runway, Grok, MiniMax, WAN/Hunyuan/CogVideo/LTX en local, archivo), generación de imágenes (FLUX, Imagen, GPT Image, Seedream, Recraft, difusión local, archivo), texto a voz (ElevenLabs, Google, OpenAI, Piper y otros), música y efectos (Suno, ElevenLabs), y herramientas siempre gratuitas de posproducción, mejora, análisis y avatar con sincronía labial. Las tablas completas de proveedores y los perfiles de salida por plataforma (YouTube 16:9 y 4K, Shorts/Reels/TikTok 1080x1920, feed de Instagram 1080x1080, LinkedIn, cinematográfico 2560x1080) están en el archivo de detalle de proveedores; [`docs/PROVIDERS.md`](docs/PROVIDERS.md) manda en instalación, precios y planes gratuitos.

Los playbooks de estilo de `styles/` definen el lenguaje visual (tipografía, paletas de color, estilos de movimiento, perfiles de audio, reglas de calidad) y se aplican de forma coherente a todos los assets generados. Los nombrados en este README son **Clean Professional** (corporativo, educativo, SaaS), **Flat Motion Graphics** (redes sociales, TikTok, startups) y **Minimalist Diagram** (análisis técnicos, arquitectura); `styles/` es la lista autorizada.

La compatibilidad con LLM locales mediante Ollama y LM Studio está anunciada como «próximamente», no es una capacidad actual; hasta que llegue, la orquestación necesita uno de los asistentes de código de arriba.

## Gobernanza de la producción

- **Las barreras de aprobación humana se exigen, no se sugieren.** La propuesta, el guion, el plan de escenas, los assets generados y la publicación se detienen a esperar el visto bueno; el escritor de puntos de control rechaza una etapa con barrera marcada como completada sin aprobación registrada, y todo punto de control sustituido se archiva para que el rastro de auditoría sobreviva a las revisiones. La revisión se hace visualmente en el tablero de Backlot.
- **Validación previa a la composición:** bloquea el render si se incumple la promesa de entrega (por ejemplo, un vídeo «guiado por el movimiento» con un 80 % de imágenes fijas), si la puntuación de riesgo de pase de diapositivas es crítica o si falta la familia de renderizador, antes de desperdiciar tiempo de GPU.
- **Autorrevisión posterior al render:** validación con ffprobe, fotogramas extraídos en 4 posiciones para detectar negros y superposiciones rotas, análisis de audio en busca de silencios y saturación, verificación de la promesa de entrega y comprobación de subtítulos. Si falla, el vídeo no se presenta.
- **Puntuación del riesgo de pase de diapositivas:** 6 dimensiones (repetición, imágenes decorativas, movimiento débil, intención de plano, dependencia excesiva de la tipografía, afirmaciones cinematográficas sin respaldo).
- **Inspección del material de origen:** el metraje aportado se sondea (resolución, códec, canales de audio, duración) y se convierte en implicaciones de planificación antes de cualquier decisión creativa; nunca se alucina contenido a partir de los nombres de archivo.
- **Selección puntuada de proveedores:** 7 dimensiones con pesos de ajuste a la tarea 30 %, calidad de salida 20 %, funciones de control 15 %, fiabilidad 15 %, eficiencia de coste 10 %, latencia 5 % y continuidad 5 %. El ganador, su puntuación y todas las alternativas quedan registrados. El contexto suelto del encargo (por ejemplo, «corto animado al estilo Pixar con consistencia de personajes») se normaliza en señales de intención y estilo que el puntuador entiende, y la salida del selector expone las `agent_skills` del proveedor elegido para leer la skill de la Capa 3 adecuada antes de escribir los prompts.
- **Rastro de auditoría de decisiones:** selección de proveedor, estilo o playbook, música, voz, familia de renderizador y cualquier alternativa de respaldo o rebaja quedan registrados con alternativas, confianza y razonamiento, y persisten a lo largo de todas las etapas.
- **Controles de presupuesto:** estimar antes de ejecutar, reservar antes de la llamada, conciliar el gasto real después; modos `observe` (solo seguimiento), `warn` (registra los excesos) y `cap` (límite estricto); aprobación por acción por encima de un umbral (0,50 USD por defecto); tope de presupuesto total de 10 USD por defecto, configurable.

## Contribuir, pruebas y comunidad

Cómo añadir una herramienta o una pipeline, los comandos de prueba y las vías de comunidad y contacto están en el archivo de detalle de ejemplos.

## Detail Files

Ábrelos con `muse.read` cuando la tarea lo pida:

- `~/workspace/custom-skills/video/openmontage-readme-setup-and-keys.md` — requisitos previos completos, instalación manual para macOS/Linux y Windows, cada clave de API opcional de `.env` y qué desbloquea, generación local con GPU, comandos de comprobación de capacidades y de Backlot. Ábrelo al instalar, reparar un entorno o decidir qué claves añadir.
- `~/workspace/custom-skills/video/openmontage-readme-providers-and-output.md` — tablas completas de proveedores por categoría, herramientas de posproducción, mejora, análisis y avatar, detalle de los motores de composición y perfiles de salida por plataforma. Ábrelo al elegir proveedor o perfil de renderizado; `docs/PROVIDERS.md` del repositorio manda sobre precios y disponibilidad.
- `~/workspace/custom-skills/video/openmontage-readme-examples-and-contributing.md` — los ocho vídeos de escaparate con técnicas, costes y enlaces; prompts de arranque por nivel de presupuesto; cómo añadir una herramienta o una pipeline; pruebas y vías de comunidad. Ábrelo para un ejemplo trabajado, un prompt de arranque o los pasos de contribución.
- `~/workspace/custom-skills/video/openmontage-preflight-and-tools.md` — comprobación previa y menú de proveedores para `AGENT_GUIDE.md`. Ábrelo antes de la comprobación previa o al presentar capacidades y opciones de instalación.
- `~/workspace/custom-skills/video/openmontage-composition-runtimes.md` — selección del entorno de renderizado y escenas de Remotion para `AGENT_GUIDE.md`. Ábrelo en la propuesta al elegir entorno o diseñar escenas de Remotion.
- `~/workspace/custom-skills/video/openmontage-styles-and-layer3.md` — playbooks de estilo y búsqueda de skills de la Capa 3 para `AGENT_GUIDE.md`. Ábrelo al elegir playbook.
