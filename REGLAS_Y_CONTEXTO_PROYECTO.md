# Reglas, Estándares y Contexto del Proyecto de Tesis (MDF → MEF)

> **Propósito de este documento:** Servir como memoria técnica y guía de reglas obligatorias para cualquier nueva conversación (chat) en este espacio de trabajo (`c:\tesis\fem 1dimension`), garantizando continuidad total al pasar del **Método de Diferencias Finitas (MDF — `v1.1`)** al **Método del Elemento Finito (MEF)**.

---

## 1. Estado Actual del Proyecto (`v1.1` Publicado)

- **Repositorio GitHub (Público):** `https://github.com/danielolmedo-commits/tesis-diferencias-finitas-mef`
- **Sitio Web en Línea (GitHub Pages):** `https://danielolmedo-commits.github.io/tesis-diferencias-finitas-mef/`
- **Etiquetas (Tags) de Respaldo:**
  - `v1.0-base-videos`: Versión base con las 4 cápsulas teóricas iniciales.
  - `v1.1`: Versión completa del módulo de **Diferencias Finitas** (Fases 1, 2 y 3 terminadas, 3 pizarrones de demostración con voz y elementos que viajan, modo oscuro en pantalla completa corregido y **0 emojis**).
- **Archivos Principales Existentes:**
  - `modulo_diferencias_finitas_videos.html`: Módulo interactivo principal de Diferencias Finitas (`v1.1`) con 4 cápsulas conceptuales + 3 pizarrones de demostración matemática paso a paso.
  - `modulo_diferencias_finitas.html`: Versión original sin videos (`v1.0`), **congelada como referencia** (no modificar salvo instrucción explícita).
  - `index.html`: Redirección automática de GitHub Pages hacia el módulo activo.
  - `videos/build_series.py`, `videos/capsula_01..04.py`: Generadores Manim de las 4 cápsulas conceptuales.
  - `videos/build_demos_fase3.py`, `videos/scene_helpers.py`, `videos/video_common.py`: Generadores Manim + Typst + Edge-TTS de los 3 pizarrones de demostración algebraica paso a paso.
  - `simulador.html`, `simulador2.html`, `fem_1d.py`: Prototipos iniciales 1D de calor, potencial eléctrico y elementos finitos.

---

## 2. Reglas de Estilo Visual e Interfaz (Obligatorias)

1. **Cero Emojis (`0 Emojis`) en toda la Interfaz:**
   - **Prohibido** usar emojis o pictogramas decorativos (`💡`, `🧪`, `🔊`, `🎯`, `⚡`, `🔥`, `🌙`, `☀️`, `🟠`, `🔵`, `📌`, `🌉`, `▶`, `⏸`, `↺`, `✓`, etc.) en títulos, botones, leyendas, tarjetas o textos.
   - Para indicadores de color en leyendas, usar círculos CSS limpios (`<span style="display:inline-block;width:10px;height:10px;border-radius:50%;background:#f59e0b;margin-right:5px;vertical-align:middle;"></span>`).
   - Para íconos de tarjetas teóricas, usar numeración académica formal (`1.1`, `2.1`, `4.4`, etc.).

2. **Tema Claro Suave + Modo Oscuro con Pantalla Completa Protegida:**
   - Mantener la paleta clara suave (`--bg: #e9eef5`, `--card: #f8fafc`) y el botón de cambio a **Modo oscuro** (`html[data-theme="dark"]`).
   - **Regla crítica de CSS para videos en Modo Oscuro:** Incluir siempre el bloqueo de filtro en `:fullscreen` para que el navegador no invierta el pizarrón oscuro a blanco al maximizar un video:
     ```css
     html[data-theme="dark"] video:fullscreen,
     html[data-theme="dark"] video:-webkit-full-screen,
     html[data-theme="dark"] :fullscreen video,
     html[data-theme="dark"] :-webkit-full-screen video {
         filter: none !important;
         background-color: #090d16 !important;
     }
     ```

3. **Diseño de Constructores Geométricos e Interactivos Paso a Paso:**
   - **Layout lado a lado (2 columnas):** Gráfica SVG amplia a la izquierda (`1.85fr`, con `viewBox` ajustado sin espacios muertos laterales) y tarjeta de explicación paso a paso a la derecha (`1fr`).
   - **Navegación limpia:** Usar únicamente botones `← Anterior` y `Siguiente →` en el pie de la tarjeta derecha (sin duplicar botoneras `1..N` en la parte superior).
   - **Banner de propósito:** Todo laboratorio interactivo debe abrir con un recuadro claro que explique **cuál es el fin físico y matemático del interactivo** y cómo llega el método desde la malla/elementos hasta el sistema matricial y su solución numérica.
   - **Solución visible:** Mostrar siempre tanto el armado del sistema matricial ($[K]\{u\} = \{F\}$ o $[A]\{u\} = \{b\}$) como la columna de la **solución numérica resuelta** y la opción de proyectarla directamente sobre los nodos/elementos.

---

## 3. Reglas para Videos Matemáticos (Manim 1080p60 + Typst + Edge-TTS)

1. **Narración a Dos Voces y Pronunciación Matemática:**
   - Alternar voces neurales (`es-CO-GonzaloNeural` y `es-CO-SalomeNeural`) con música ambiental suave de fondo.
   - **Regla de subíndices en voz:** Nunca escribir `y_i` o `u_{1,1}` crudo en el texto de narración; escribir siempre con pausa explícita `"ye sub... í"`, `"Te sub... í más uno coma jota"`, `"u sub... uno coma uno"`, y validar con `validate_subscript_pronunciation()`.

2. **Animación Algebraica con «Elementos que Viajan»:**
   - Las demostraciones matemáticas no deben aparecer como bloques estáticos de texto: los términos deben **viajar visualmente en arcos suaves** (`TransformFromCopy` o `ReplacementTransform` con `path_arc`) desde los nodos/elementos de la malla hacia la ecuación, cruzar el signo `$=$` al despejar, fusionarse al sumar términos semejantes y viajar hacia las filas de la matriz global.
   - Acompañar cada video de demostración en el HTML con **3 botones de salto temporal** (`seekDemoVideo('idVideo', segundos)`) a la derecha del reproductor para saltar directamente a cada paso de la deducción.

3. **Prevención de Traslapes y Cajas Opacas en Manim / Typst:**
   - **Typst:** Usar `partial` (nunca `diff`) para derivadas parciales (`$ frac(partial^2 T, partial x^2) $`). No envolver fracciones de Taylor en paréntesis exteriores altos; usar `$ frac(h^2, 2) y''_i $` y controlar `height` y `max_width` en `load_svg()`.
   - **Encabezados (`build_header`):** Auto-escalar siempre el ancho del título para que jamás se encime con la etiqueta (pill) de la esquina superior derecha.
   - **Orden Z (Z-order) en recuadros finales:** Nunca agregar un `RoundedRectangle` con `fill_opacity` alto dentro del mismo `self.play()` que un `TransformFromCopy`, porque Manim puede dibujarlo encima del texto y opacarlo. Hacer siempre `FadeIn` del recuadro **antes** con `fill_opacity` bajo (`0.14–0.18`) y luego transformar las fórmulas encima.
   - **Verificación visual obligatoria:** Después de renderizar cualquier video nuevo, extraer fotogramas clave con `ffmpeg` e inspeccionarlos visualmente antes de dar por bueno el render.

---

## 4. Flujo de Trabajo y Versionado en Git / GitHub

- Mantener `.gitignore` excluyendo `.venv/` y `videos/_build_series/` (archivos temporales de compilación), pero **versionando** los scripts `.py`, los `.html` y los videos `.mp4` finales en `videos/`.
- Antes de cambios mayores, crear o actualizar etiquetas (`git tag -a v1.x ...`) para poder regresar a cualquier punto estable.
