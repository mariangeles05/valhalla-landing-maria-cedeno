# Uso de IA

Usé Claude como apoyo durante el simulacro para entender conceptos y revisar errores.

## Prompt 1
**Objetivo:** entender por qué el botón del menú usa `span`.
**Prompt:** "te pregunto por qué está span en el punto 2.2"
**Técnica:** pregunta directa sobre una parte concreta del código (contexto + tarea).
**Qué respondió:** los tres `span` vacíos son las rayas de la hamburguesa dibujadas con CSS, el cuarto es el nombre del botón para lectores de pantalla, y dentro de un `label` solo va contenido en línea, por eso no se usa `div`.
**Qué conservé o cambié:** conservé la estructura porque entendí la regla del `label` y puedo explicarla.

## Prompt 2
**Objetivo:** saber si los íconos necesitan texto alternativo.
**Prompt:** "en los de cómo funciona los alt no deberían tener información?"
**Técnica:** pregunta de verificación sobre accesibilidad.
**Qué respondió:** los íconos son decorativos porque el título ya dice lo mismo; `alt=""` evita que el lector de pantalla repita la información.
**Qué conservé o cambié:** dejé `alt=""` en los íconos y en los avatares, y un `alt` descriptivo en la foto de Nosotros.

## Prompt 3
**Objetivo:** elegir framework para el Plus A.
**Prompt:** "qué me recomiendas mejor tailwind o bootstrap"
**Técnica:** pedir una comparación con criterios.
**Qué respondió:** Tailwind con `preflight: false` solo afecta los elementos con sus clases; el reset de Bootstrap afecta toda la página.
**Qué conservé o cambié:** elegí Tailwind por esa razón.

## Reflexión
La IA me dijo que con `&` solo en el enlace de Google Fonts el validador marcaba error, y después corrigió que no era así: `&display=swap` también es válido. Lo detecté al preguntar si esas líneas eran necesarias. Aprendí a verificar las respuestas en lugar de copiarlas directo.