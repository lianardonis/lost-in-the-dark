# Lost in the Dark

Juego de supervivencia en una isla, inspirado en *Lost in Blue*: dos náufragos (y más adelante un niño, Kido) tienen que sobrevivir, explorar la isla del Proyecto Dramah, descubrir sus misterios y encender el faro para escapar.

## Cómo jugar

Abre `index.html` en Chrome (doble clic). Es un único archivo con todo el juego dentro; no hace falta instalar nada.

Controles principales: flechas o WASD para moverte, **E** acción, **Q** hablar, **F** esperar, **I** mochila, **M** mapa y diario.

## Estructura

- `index.html` — el juego completo (HTML, CSS y JavaScript en un solo archivo).
- `backups/` — copias de seguridad de versiones anteriores.

## Dónde está cada cosa en el código

Busca estos textos con Ctrl+F dentro de `index.html`:

| Busca | Qué es |
|---|---|
| `ISLA_SEED` | Número de la isla (cambia el mapa de las partidas nuevas) |
| `function genMap` | Generación de la isla |
| `const LB2=` | Distribución de zonas al estilo Lost in Blue 2 |
| `const COOK=[` | Recetas de cocina |
| `function cookSteps` / `function cookVary` | Minijuegos de cada receta |
| `function craftSteps` / `function craftVary` | Minijuegos de fabricación |
| `const THIN=` | Cantidad de recursos en la isla |
| `cap=()=>` | Tamaño de la mochila |
| `const STYLES=` / `const FACES=` | Peinados y rasgos de la cara |
| `function dTopics` | Temas y respuestas de las charlas de la hoguera |
| `function templeTraps` | Trampas de los templos |
| `/* ---------- retos narrativos` | Retos para conseguir obsidiana, flotadores y garfio |

## Partidas guardadas

Se guardan en el navegador (3 huecos), no en el repositorio.
