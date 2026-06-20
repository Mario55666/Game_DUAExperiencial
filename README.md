# Catálogo de Juegos Educativos · DUA-Experiencial · IDC

Catálogo interactivo de mecánicas de juego para diseñar actividades de aprendizaje gamificadas en el **Instituto de Diseño y Comunicación (IDC)**, bajo el enfoque **DUA-Experiencial** (Diseño Universal para el Aprendizaje + ciclo experiencial de Kolb).

No es un repertorio de juegos para entretener: es una **herramienta de decisión pedagógica**. Para cada mecánica indica cuándo conviene usarla y cuándo no, según el objetivo de aprendizaje, el nivel cognitivo (Bloom), la fase de la experiencia y el tipo de error que ataca.

## Regla que lo gobierna

**No todo contenido se convierte en cualquier juego.** Primero se define qué debe aprender el estudiante y qué error probable hay que corregir; recién entonces se elige la mecánica que mejor lo logra. Elegir un juego por vistoso, y no por su ajuste al objetivo, es el antipatrón central que este catálogo busca evitar.

## Contenido del catálogo

El archivo `Catalogo_Juegos_DUA_IDC.html` es un único archivo autónomo (offline, sin servidor) que incluye:

- **Introducción** al objetivo y al criterio de selección.
- **19 fichas de juego** con buscador en vivo y filtros por familia y nivel de Bloom. Cada ficha indica: qué enseña, contenido ideal, error que ataca, fase, cuándo NO usarla y notas de construcción.
- **Código base copiable** en 18 de las 19 fichas: HTML + CSS + JavaScript autónomo, con la retroalimentación de error de 5 pasos ya incorporada.
- **Matriz objetivo → juego recomendado.**
- **Reglas de combinación y antipatrones.**
- **Secuencia recomendada por fase** (una mecánica por cada etapa del ciclo).
- **Checklist de selección interactivo** con barra de progreso.

## Las 19 mecánicas

Organizadas por familia y objetivo de aprendizaje:

| Familia | Juego | Fase | Nivel Bloom |
|---|---|---|---|
| Recuperación léxica | Definición-decisión | Definición | Comprender |
| Recuperación léxica | Anagrama conceptual | Refuerzo | Recordar |
| Recuperación léxica | Sopa de letras conceptual | Refuerzo | Recordar |
| Recuperación léxica | Ahorcado / «salva la palabra» | Refuerzo | Recordar |
| Recuperación léxica | Flashcards (tarjetas de repaso) | Refuerzo | Recordar |
| Comprensión por contraste | ¿Cuál es cuál? / discriminación | Análisis | Analizar |
| Asociación | Memory (parejas) | Definición | Recordar/Comprender |
| Asociación | Emparejamiento / líneas de conexión | Análisis | Comprender |
| Análisis de relaciones | Mapa de conexiones / árbol / espina | Análisis | Analizar |
| Clasificación | Drag-and-drop a contenedores (sorting) | Definición | Comprender/Aplicar |
| Contrarreloj | Trivia con temporizador / ruleta | Refuerzo | Recordar/Aplicar |
| Contraste | Verdadero/Falso razonado · Mito vs. Hecho | Definición | Comprender |
| Secuencia | Secuenciador / línea de tiempo | Aplicación | Aplicar |
| Aplicación y decisión | Simulador ramificado / caso vivo | Simulador | Aplicar |
| Aplicación y decisión | Dilema profesional / ¿qué harías? | Activación | Comprender/Analizar |
| Evaluación y priorización | Matriz de priorización (2×2) | Cierre | Evaluar |
| Evaluación y priorización | Ranking / votación / top 3 | Cierre | Evaluar |
| Transferencia | Constructor / lienzo (pitch guiado) | Cierre | Crear |
| Transferencia | Misión / reto aplicado / mini-brief | Cierre | Aplicar/Crear |

> Nota: la ficha **Ranking / top 3** aún no incluye código base; las otras 18 sí.

## Secuencia recomendada por fase

Para una unidad completa, no se eligen juegos sueltos sino una secuencia que recorre el ciclo:

| Fase | Objetivo | Mecánica recomendada |
|---|---|---|
| 1 · Activación | Provocar, enganchar | Dilema profesional |
| 2 · Definición | Diferenciar conceptos | Definición-decisión / ¿Cuál es cuál? |
| 3 · Simulador | Aplicar, decidir | Simulador ramificado / Matriz 2×2 |
| 4 · Refuerzo | Consolidar léxico | Anagrama / Flashcards |
| 5 · Transferencia | Crear evidencia | Constructor de pitch |

## Reglas duras de construcción

Todo código del catálogo cumple estas restricciones, heredadas del skill `gamificacion-dua-idc`:

- **Un solo archivo HTML**, con CSS y JavaScript embebidos. Funciona sin conexión.
- **Sin `localStorage` ni `sessionStorage`**: el estado vive solo en memoria durante la sesión.
- **Sin jQuery, sin AJAX a servidor, sin plantillas comerciales.** JavaScript puro.
- **Feedback de error en 5 componentes**: Pausa → Pista → Dato → Contexto → Reintento. Nunca un «game over» que castigue.
- **Arrastre siempre con alternativa táctil** (tap-origen → tap-destino), por accesibilidad.
- **Animaciones solo con `transform` y `opacity`**, respetando `prefers-reduced-motion`.

## Cómo usar el código base

1. Abre `Catalogo_Juegos_DUA_IDC.html` en un navegador.
2. Filtra o busca la mecánica que se ajusta a tu objetivo y al error que quieres atacar.
3. Expande la ficha y pulsa **Copiar** en el panel de código.
4. Pega el fragmento en tu actividad. Incluye el helper `showFeedback` y los estilos necesarios.
5. Edita los datos del juego (términos, casos, pares) por los de tu sesión.
6. Si usas varias instancias en una misma página, renombra los IDs para evitar colisiones.
7. Valida con `node --check` antes de publicar.

Cada fragmento está encapsulado en una IIFE para no contaminar el espacio global ni chocar con otros juegos de la misma actividad.

## Checklist de selección

Antes de cerrar una actividad, conviene verificar:

- Cada juego se eligió por objetivo/nivel/error, no por vistosidad.
- El set cubre al menos comprender → aplicar → reforzar (no solo recordar).
- Los juegos de recuerdo (anagrama/sopa) van después de la comprensión.
- Hay como máximo 1–2 juegos de alto estímulo (timer/ruleta).
- Ningún juego deja la nota al azar.
- Cada juego tiene feedback de 5 componentes ante el error.
- Mecánicas de arrastre con fallback táctil (tap-origen → tap-destino).
- Metáforas apropiadas para el contexto educativo.

El catálogo incluye este checklist en versión interactiva, con casillas marcables y barra de progreso.

## Limitaciones conocidas

- Los fragmentos del catálogo usan estilo plano (sin collage digital ni canvas de partículas). Para actividades con identidad visual completa, conviene partir de los HTML autónomos por sesión, no de los fragmentos.
- La validación se hace con `jsdom`, que no ejecuta geometría real (`getBoundingClientRect` devuelve ceros) ni gestos de puntero. Las mecánicas con arrastre, líneas SVG o flip 3D deben probarse además en un navegador real, sobre todo en móvil.

## Créditos

Mg. Mario Quiroz Martinez — Unidad didáctica Investigación e Innovación Tecnológica · Instituto de Diseño y Comunicación.
