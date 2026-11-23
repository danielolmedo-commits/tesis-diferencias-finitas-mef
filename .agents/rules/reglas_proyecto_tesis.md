---
description: Reglas obligatorias de estilo académico (0 emojis), diseño de interactivos, videos Manim 1080p60 con voz y contexto del proyecto de tesis (Diferencias Finitas v1.1 -> Método del Elemento Finito).
---

# Reglas del Proyecto de Tesis: Diferencias Finitas (MDF) y Elemento Finito (MEF)

Consulta siempre el documento raíz `REGLAS_Y_CONTEXTO_PROYECTO.md` al iniciar tareas nuevas en este espacio de trabajo (`c:\tesis\fem 1dimension`).

## Reglas Clave Obligatorias

1. **Cero Emojis (`0 Emojis`) en Interfaces y Textos HTML:**
   - Nunca utilices emojis ni pictogramas (`💡`, `🧪`, `🔊`, `🎯`, `⚡`, `🔥`, `🌙`, `☀️`, `🟠`, `🔵`, `📌`, `🌉`, `▶`, `⏸`, `↺`, `✓`, etc.) en los archivos HTML del proyecto.
   - Usa círculos CSS para indicadores de color en leyendas y numeración académica (`1.1`, `2.1`, `4.4`) en tarjetas.

2. **Preservación de Módulos Terminados:**
   - `modulo_diferencias_finitas_videos.html` (`v1.1` MDF con videos) y `modulo_diferencias_finitas.html` (`v1.0` MDF sin videos) están terminados y publicados en GitHub Pages (`https://danielolmedo-commits.github.io/tesis-diferencias-finitas-mef/`). No los modifiques ni sobrescribas salvo instrucción explícita del usuario.

3. **Estándar de Interactivos y Modo Oscuro:**
   - Constructores geométricos paso a paso en **2 columnas lado a lado** (`1.85fr` SVG grande a la izquierda sin espacios muertos, `1fr` explicación a la derecha con botones `← Anterior` / `Siguiente →` abajo, sin pestañas redundantes arriba).
   - Todo laboratorio interactivo debe incluir un banner superior de propósito, mostrar el sistema matricial junto con la **solución numérica resuelta** y permitir proyectarla en la malla/estructura.
   - En Modo Oscuro (`html[data-theme="dark"]`), incluir siempre `video:fullscreen, video:-webkit-full-screen { filter: none !important; background-color: #090d16 !important; }` para que los videos en pantalla completa no se inviertan a blanco.

4. **Estándar de Videos de Demostración (Manim 1080p60 + Typst + Edge-TTS):**
   - Dos voces (`es-CO-GonzaloNeural` y `es-CO-SalomeNeural`) con pronunciación pausada de subíndices (`"sub... í"`, validada con `validate_subscript_pronunciation`).
   - Animación algebraica con **elementos que viajan** en arcos suaves (`path_arc`) entre la malla/estructura, las ecuaciones y la matriz, más botones de salto temporal (`seekDemoVideo`) junto al reproductor.
   - En Typst usar `partial` (no `diff`) para derivadas parciales, evitar paréntesis exteriores altos en fracciones, y en Manim hacer `FadeIn` de cualquier recuadro contenedor (`fill_opacity=0.14..0.18`) **antes** de transformar ecuaciones hacia adentro para nunca opacar ni tapar fórmulas.
