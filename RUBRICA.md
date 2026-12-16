# Rúbrica de evaluación — Supuesto práctico UF1843

La calificación máxima es de **10 puntos**: los apartados **1 a 8 valen 1 punto cada uno** y el apartado **9 vale 2 puntos**. Se puede conceder puntuación parcial cuando el resultado es correcto solo en parte y **0 puntos** cuando no hay evidencia suficiente. Se admiten soluciones equivalentes que cumplan el objetivo, aunque utilicen otros selectores o valores adecuados.

| Apartado | Puntuación completa | Puntuación parcial |
| --- | --- | --- |
| **1. Fondo del `body`** | El fondo general usa `var(--bg-purple)` y se ve el morado definido en `:root`. | Aplica el color morado correcto con un valor fijo, o usa la variable en una zona limitada sin cubrir el fondo general. |
| **2. Texto alternativo de la captura** | La imagen `hero-product-ui.png` tiene un `alt` breve que describe la interfaz de Slack mostrada en móvil y escritorio, sin repetir texto irrelevante. | El `alt` no está vacío y menciona Slack o una interfaz, pero omite información esencial o es excesivamente genérico. |
| **3. Anchura del logo** | El logo de la navegación no supera los `250px` de ancho, también cuando hay espacio suficiente; se puede comprobar en el inspector. | Existe un límite de tamaño, pero supera los `250px`, se aplica al elemento equivocado o solo funciona en algunos tamaños de pantalla. |
| **4. Tamaño del título principal** | El título del `header` usa una unidad relativa, como `rem`, y resulta claramente más legible que los `16px` iniciales, también en escritorio. | Usa una unidad relativa pero el tamaño sigue siendo demasiado pequeño, o mejora el tamaño usando una unidad absoluta. |
| **5. Contraste del botón «Pruébalo gratis»** | El texto del botón con fondo blanco usa un color oscuro y legible, por ejemplo `var(--bg-purple)`. | Cambia el rosa inicial, pero el nuevo color aún ofrece poco contraste o afecta solo a parte del texto. |
| **6. Grosor de todos los botones** | Todos los elementos `<button>` reciben `font-weight: 700`. | Aplica el grosor a algunos botones, pero no a todos, o usa un valor cercano sin llegar a `700`. |
| **7. Distribución de la navegación** | `.navbar` coloca el logo y los iconos en una fila, separados hacia los extremos y alineados en el eje vertical. | Consigue una o dos de esas tres condiciones, pero falta al menos una. |
| **8. Iconos de redes sociales** | Los cuatro iconos del `footer` se muestran en una fila y se distribuyen con separación visible. | Los coloca en una fila, pero quedan juntos sin separación adecuada; o separa algunos iconos sin resolver toda la lista. |
| **9. Cabecera en pantallas amplias (2 puntos)** | **1 punto:** la regla se aplica mediante una media query a partir de `768px`. **1 punto:** el texto del `header` queda a la izquierda y la captura de Slack a la derecha, uno al lado del otro. | **0,5 puntos** por cada uno de los dos requisitos que esté parcialmente conseguido. |
| **TOTAL** | **10 puntos** | |

## Aplicación

Se evalúa el resultado en el navegador y el código que lo produce. Para los apartados **3** y **9**, conviene comprobar también una anchura de escritorio; para el **3**, el inspector permite verificar el ancho calculado aunque la diferencia visual sea discreta. El apartado **2** se valora por la utilidad del texto alternativo, no por coincidir literalmente con el ejemplo de la rama de solución.

En los apartados **1 a 8**, la puntuación completa es **1 punto** y la parcial es **0,5 puntos**.
