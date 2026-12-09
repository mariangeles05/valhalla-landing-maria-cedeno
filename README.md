# Valhalla - Landing page

Landing page para Valhalla, una startup de Medellín que audita la calidad y la seguridad del software de pymes latinoamericanas. El sitio es una sola página hecha solo con HTML y CSS, sin JavaScript.

- **Nombre completo:** María de los Ángeles Cedeño Castillo
- **Clan:** tesla
- **Cohorte:** 8 plus
- **Repositorio:** https://github.com/mariangeles05/valhalla-landing-maria-cedeno
- **Sitio publicado:** https://mariangeles05.github.io/valhalla-landing-maria-cedeno/

## Capturas

- Móvil (375 px): pendiente de agregar
- Escritorio (1440 px): pendiente de agregar
- Validador W3C: pendiente de agregar

## Tecnologías

- HTML5 semántico
- CSS3: variables, Flexbox, Grid y media queries (mobile-first)
- Google Fonts (Inter)
- Git, GitHub y GitHub Pages

## Estructura

```
valhalla-landing-maria-cedeno/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   └── icons/
└── README.md
```

## Decisiones técnicas

**1. Etiquetas semánticas en lugar de `div`.**
Usé `header`, `nav`, `main`, `section` y `footer` para que la estructura de la página tenga sentido sin ver el diseño, y para que los lectores de pantalla puedan saltar entre secciones. Hay un solo `h1` (el título del hero), un `h2` en cada sección y `h3` dentro de servicios y testimonios. Las preguntas frecuentes usan `details` y `summary` porque ya abren y cierran sin JavaScript y funcionan con el teclado. Cada testimonio es un `article` y la frase del cliente va en un `blockquote`, porque es una cita.

**2. Grid o Flexbox según la sección.**
Usé Grid para dividir Nosotros, Cómo funciona y Preguntas en dos columnas: en celular son una sola columna y en pantallas grandes basta con `grid-template-columns: 1fr 1fr`. Usé Flexbox para lo que va en una sola fila: el header (logo a un lado y menú al otro), cada servicio con su ícono, el formulario, los indicadores y las tarjetas del carrusel.

**3. Menú y carrusel sin JavaScript.**
El menú del celular funciona con un checkbox oculto y un `label` que hace de botón de hamburguesa: cuando el checkbox está marcado (`:checked`), el CSS muestra el menú con el selector `~`. El checkbox no tiene `display: none`, para que se pueda usar con el teclado. El carrusel es una fila de tarjetas con `overflow-x: auto` y `scroll-snap-type`, así cada tarjeta encaja al deslizar. Las flechas del diseño se reemplazaron por 3 indicadores, que son enlaces a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`, y el testimonio seleccionado se pinta de verde con `:target`.

## Flujo de trabajo con Git

- `main`: versión publicada en GitHub Pages.
- `develop`: rama de integración.
- `feature/html-structure` y `feature/mobile-styles`: una rama por cada parte del trabajo.
- Commits con Conventional Commits en inglés (`feat:`, `fix:`, `refactor:`, `style:`, `docs:`, `chore:`).
- Cada rama se integró con un Pull Request.

## Plus realizados
- **Plus A: sección de precios con Tailwind CSS v3.4.17 por CDN.** Elegí Tailwind y no Bootstrap porque, con `preflight: false`, Tailwind solo afecta los elementos que usan sus clases, así que el resto de la página se ve igual que antes de agregarlo. Bootstrap aplica su reset (Reboot) a toda la página aunque solo se use en una sección, y habría tenido que corregir esas diferencias en mi CSS. Configuré los colores, la fuente y los radios del sistema de diseño en `tailwind.config` con `theme.extend`.
- **Plus B: prompts documentados en PROMPTS.md.**

## Uso de IA

Sí. Usé IA (Claude) como guía durante el simulacro: para entender cada paso, para explicar conceptos (etiquetas semánticas, `:checked`, `scroll-snap`, `alt` en imágenes decorativas) y para revisar errores en mi código. **Plus B:** prompts documentados en PROMPTS.md.

## Retos encontrados y cómo los resolví

- **"Inicio" y "Volver arriba" no subían.** El header es sticky y siempre está visible, así que el navegador no desplazaba la página al ir a `#home`. Lo resolví moviendo el `id="home"` del header al `body`.
- **El menú no tomaba estilos en escritorio.** Había escrito la clase `nav_list` con un solo guion bajo y en el CSS era `nav__list`. La corregí para que coincidieran.
- **Una etiqueta mal cerrada.** Escribí `</diyv>` en vez de `</div>` en el encabezado de testimonios. La corregí para que el HTML sea válido.
- **Pull Request a la rama equivocada.** Uní un Pull Request a `main` en vez de a `develop`. Lo resolví sincronizando `develop` con `main` y seguí el flujo normal.
- **Imágenes en GitHub Pages.** Nombré todos los archivos en minúscula y sin espacios ni tildes, porque GitHub Pages distingue mayúsculas y minúsculas.